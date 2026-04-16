# Academic Integrity Module Delivery

A one-button automation that delivers academic integrity content from a single source template into Canvas blueprint courses, replacing a manual process for 75+ courses per term.

## How It Works

Unity Environmental University's web extension injects a button into a Canvas course settings page that, when clicked, opens a window giving the user options on handling the process of creating a Blueprint<sup>[1](#ref-1)</sup> course from the DEV<sup>[2](#ref-2)</sup> of the course. My addition adds a button that, when clicked, uses Canvas API calls to pull a module and a few pages from a separate template course into the blueprint course. The button conditionally renders based on course type and manages its own disabled state during the async process.

```tsx
<Col sm={3}>
  {currentBp?.isUndergrad && (
    <Button
      id={"academicIntegrityButton"}
      onClick={() => academicIntegritySetup({ currentBp, setIsRunningIntegritySetup })}
      disabled={isRunningIntegritySetup || !currentBp || isCloningBp}
      aria-label={"Setup Academic Integrity in New BP"}
      title="Set up the Academic Integrity content in the BP. This may take a while to complete. You can change tabs but closing or refreshing this tab may cause issues."
    >
      {academicIntegrityText}
    </Button>
  )}
</Col>
```

This process uses the Canvas content migration<sup>[3](#ref-3)</sup> to put the module and pages in the course. The extension then puts the two independent pages into a pre-existing module in the course. The button displays loading while the process runs, to prevent user confusion. The process is designed to show a JavaScript alert if any failure in the process occurs.

## Tools & Technologies

- TypeScript
- React
- Canvas API

## Impact

I built this to automate a process that learning designers would otherwise have to do manually for each of the 75 courses that run each term, ensuring the content is delivered consistently across all courses from a single source template course. I designed the interface with user feedback in mind specifically because the process takes a minute to finish, so learning designers needed to know that it was still running and if any errors occurred in the process.

## Glossary

<a id="ref-1"></a> 1. **Blueprint** - A setting in a Canvas course that, when turned on, allows other courses to be connected to that course and have their content populated based on changes made to that blueprint course.<br>
<a id="ref-2"></a> 2. **DEV** - Unity Environmental University-specific term/naming convention for the course that exists as a 'master' course. For example, DEV_EXAM100 persists regardless of term. For a term, BP_EXAM100 is created based on the content in DEV_EXAM100. The courses that the students will be in are then associated with BP_EXAM100.<br>
<a id="ref-3"></a> 3. **Canvas Content Migration** - This is accessed in Canvas by clicking "Import Course Content" on the settings page of a course, but in the API they call it content migration.
