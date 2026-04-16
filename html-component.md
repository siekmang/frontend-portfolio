# Reusable HTML Component

HTML code snippet designed to fit an existing Canvas theme and address specific use cases that pre-existing snippets failed to address.

## What I Built

After a third party built out a new Canvas theme for the institution, they left a handful of reusable snippets of HTML that could be employed in course pages, assignments, and discussions. After using them for a while, I noticed learning designers were identifying ways in which the snippets didn't cover all of our needs. To address that, I used their snippets to reverse engineer which css classes and attributes were tied to which visual elements and created some HTML snippets to satisfy needs that were currently unfulfilled. One such example is a simple box that was intended to solve the issue of learning materials being forced into accordions. That is a good solution when you have 2 or more groups of learning materials, but if you only have 1 group, a dropdown accordion is not a good aesthetic choice and costs the viewer an unnecessary click.

```html
<div class="scaffold-media-box cbt-content" data-context-menu="insert delete" data-canhavechild="true">
  <div class="cbt-callout-box" style="display: grid;">
    <h3 style="margin: 0 0 18px 0;">Header</h3>
    <div style="background-color: #6699331a; margin: 12px 0; padding: 22px 12px 16px 12px;">
      <ul>
        <li>Learning materials here.</li>
      </ul>
    </div>
  </div>
</div>
```

![Image of a green-tinted box surrounded by white background with a green border. Black bold text reads header, while a bulleted text below reads 'Materials here.'](img/lm-box.png)

## Tools & Technologies

- HTML
- Canvas LMS

## Impact

I built these snippets, based on needs vocalized by the learning designers, to match the page layout to the complexity of the content. It was designed with a specific use case in mind, but is not specific enough that it is prevented from being used in other contexts.
