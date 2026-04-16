# Syllabus Honor Code Validation

A TypeScript validation<sup>[1](#ref-1)</sup> that pulls Canvas syllabus data from a course and checks its honor code section against intended language.

## How It Works

The TypeScript extension I develop has a suite of validations intended to check the content of the syllabus, report mismatches, and give the learning designer a button to press to fix the discrepancy, if possible. When Unity Environmental University recently changed their undergraduate honor code, I created a new validation that found the honor code table row in the syllabus, checked it against an array of key phrases from the old honor code language and threw a fail state if all of those phrases were found in the text content. This validation is gated based on the level the course is in to prevent the honor code language from being incorrectly updated in grad courses.

```ts
let honorCodeTable: HTMLTableElement | undefined = undefined;
const syllabus = await bp.getSyllabus();
const parser = new DOMParser();
const parsedSyllabus = parser.parseFromString(syllabus, "text/html");
const tables = parsedSyllabus.querySelectorAll("table");
const course = new Course(bp.rawData);

// UG check: flag any table that has old language, or mentions honor code without the new link
if (course.isUndergrad()) {
  for (const table of tables) {
    const hasOldLanguage = table.textContent?.includes(ugSearchString);
    const hasHonorCodeText = table.textContent?.toLowerCase().includes("honor code");
    const hasNewLink = table.innerHTML.includes(ugHonorCodeLinkPhrase);

    if (hasOldLanguage || (hasHonorCodeText && !hasNewLink)) {
      honorCodeTable = table;
    }
  }

  return testResult(!honorCodeTable, {
    failureMessage: "Syllabus honor code section is missing or has incorrect language/link.",
    notFailureMessage: "Honor code table is up to date.",
    userData: { parsedSyllabus, honorCodeTable, course } as HonorCodeUserData,
  });
}

// The test passes if the honor code table is not undefined(it found that textContent includes the searchString)
return testResult(honorCodeTable !== undefined, {
  failureMessage: "Syllabus contains incorrect honor code language",
  notFailureMessage: "Honor code table is up to date.",
  userData: { parsedSyllabus, honorCodeTable, course } as HonorCodeUserData,
});
```

If the fail state is reached, the validation then gives the user a button to click to fix the honor code language. This system is set up to keep the learning design in the loop to avoid failure.

```ts
/* Code truncated for clarity and to remove Unity specific information */

const { course }: HonorCodeUserData = results.userData;
let honorCodeTd: HTMLTableCellElement | undefined = undefined;
const ugNewSyllabusHtml: string = "Unity honor code html";

// honorCodeTd is found again to ensure no false

honorCodeTd.innerHTML = ugNewSyllabusHtml;

// Remove fixed heights from the table and all its tr/td elements so the
// table resizes naturally after the shorter honor code content is inserted.
for (const el of [honorCodeTable, ...Array.from(honorCodeTable.querySelectorAll("tr, td"))]) {
  (el as HTMLElement).style.removeProperty("height");
  el.removeAttribute("height");
}

try {
  await bp.changeSyllabus(parsedSyllabus.body.innerHTML);
  return testResult(true, {
    notFailureMessage: "Syllabus honor code section updated successfully!",
  });
} catch (e) {
  return testResult(false, {
    failureMessage: `Could not update syllabus: ${e}`,
  });
}
```

## Tools & Technologies

- TypeScript
- Canvas API
- DOMParser

## Impact

This validation defines the structure and display of HTML syllabus content, checks for outdated language, and fixes it. This is a repeatable process that ensures text content is accurate across all 75+ undergraduate courses. The validation creates a durable fix to the problem because even if a course doesn't run for one term, the validation will be there to catch the inconsistency next time the course runs.

## Glossary

<a id="ref-1"></a> 1. **Validation** - Used within our learning technology team at Unity Environmental University to mean a test learning designers can trigger in the extension that checks data or a setting in a Canvas course and notifies them of a pass or fail, and if possible, gives them a button to click to fix the thing if it fails the test.
