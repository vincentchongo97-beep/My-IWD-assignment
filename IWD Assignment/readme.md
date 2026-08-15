Student Name: Vincent Chongo
Student ID: 1707534908
GitHub Repository: https://github.com/vincentchongo97-beep/My-IWD-assignment.git

HTML Website Development Assignment

Question 1: Website Creation

I created a **personal portfolio website** for myself as a Software Engineering student at ICU.
The site is built entirely with semantic HTML5 with a small internal `<style>` block for
readability, since the assignment states external CSS/JS is not *required*, not that basic
styling is forbidden. The content is organized into six clear sections:

- About — introduction, photo, and a short bio
- Skills — a table of technical skills plus lists of strengths and my learning path
- Projects — featured work, including a luxury-brand website I built previously
- Education — my university and program details
- Media — placeholder video and audio elements
- Contact — a working-structure contact form and address block

The site uses 34 distinct HTML elements (well above the 25 required) and 19 distinct
attributes (above the 15 required), listed in the tables below.

Elements used (34)

`html`, `head`, `meta`, `title`, `style`, `body`, `header`, `h1`, `span`, `nav`, `ul`, `li`,
`a`, `main`, `section`, `article`, `h2`, `figure`, `img`, `figcaption`, `p`, `strong`, `em`,
`blockquote`, `time`, `table`, `caption`, `thead`, `tr`, `th`, `tbody`, `td`, `h3`, `ol`,
`details`, `summary`, `hr`, `aside`, `mark`, `dl`, `dt`, `dd`, `video`, `source`, `audio`,
`form`, `label`, `input`, `select`, `option`, `textarea`, `button`, `address`, `br`, `footer`,
`abbr`, `small`

Attributes used (19)

`lang`, `charset`, `name`, `content`, `id`, `class`, `href`, `aria-label`, `src`, `alt`,
`width`, `height`, `title`, `cite`, `datetime`, `colspan`, `scope`, `type`, `controls`,
`poster`, `action`, `method`, `for`, `placeholder`, `required`, `rows`, `target`, `rel`, `value`



Question 2: HTML Elements

1. Which 5 elements did you find most challenging to implement and why?

- `<table>` — Getting `<thead>`, `<tbody>`, `scope`, and `colspan` to line up correctly took
  a few tries; it's easy to break the row/column structure.
- `<details>`/`<summary>` — Understanding that this creates a native disclosure widget without
  any JavaScript was new to me.
- `<video>`/`<audio>` — Handling the `<source>` fallback text and the difference between
  `controls` and `poster` attributes required checking documentation.
- `<form>` — Coordinating `<label for="">` with matching `id` attributes so labels are properly
  linked to inputs.
- `<dl>`/`<dt>`/`<dd>` — This description-list pattern is less common than `<ul>`/`<ol>`, so
  the semantics (term vs. description) took a moment to get right.

2. How did you use semantic elements to structure your content?

I used `<header>` for the site banner and navigation, `<nav>` for the menu links, `<main>` to
wrap all primary content, `<section>` to divide the page into About/Skills/Projects/Education/
Media/Contact, `<article>` for self-contained pieces of content (my bio, each project), `<aside>`
for a tangential note, and `<footer>` for the closing copyright and back-to-top link. This gives
the document an outline a screen reader or search engine can understand without relying on
generic `<div>`s.

3. Which element was most useful for organizing your layout and why?

`<section>` was the most useful. Each `<section>` maps directly to one topic on the page, so the
overall page structure reads like a table of contents, and it made it simple to link to each part
using anchor `id`s in the navigation.



Question 3: HTML Attributes

1. Which 3 attributes were essential for making your website functional?

- `href` — without it, none of the navigation links or the anchor jumps (`#about`, `#skills`,
  etc.) would work.
- `id` — needed so the navigation links have something to jump to, and so `<label for="">`
  can connect to its input.
- `src` — required for the image, video, and audio elements to actually load their media.

2. How did you use the `class` and `id` attributes differently?

I used `id` for **unique** targets — each section has one `id` used once, for anchor navigation
and for linking form labels to their inputs. I used `class` for **reusable** styling hooks, like
`.highlight` (applied to a few pieces of gold-colored text) and `.badge` (applied to the
"Featured" tag), which could be reused on multiple elements if needed.

3. Which attribute helped improve user experience the most and why?

`alt` on the `<img>` element, alongside `required` on the form inputs. `alt` ensures the site
remains accessible to users relying on screen readers or with images disabled, and `required`
gives immediate, native browser feedback if someone tries to submit the contact form without
filling in their name or email.



Question 4: Development Process

1. How did you plan your website structure before coding?

I started by listing the content I wanted to present about myself (about, skills, projects,
education, contact), then sketched a simple outline of sections in that order before writing any
markup — treating each section as its own semantic block.

2. What was your approach to testing and debugging your HTML?

I opened the file directly in a browser after each major addition, checked that anchor links
scrolled to the right section, and used the browser's "View Page Source" and developer console
to catch unclosed tags or mismatched `id`/`for` pairs.

3. What challenges did you face and how did you overcome them?

The main challenge was keeping the element count and attribute variety high without the page
feeling cluttered. I solved this by choosing elements that had a genuine content purpose (like
`<details>` for expandable project info, or `<dl>` for the education entry) rather than adding
tags just to hit the numbers.



Question 5: Git & GitHub Implementation

1. What Git commands did you use during development?


git init
git add .
git commit -m "Initial commit: base HTML structure"
git commit -m "Add skills and projects sections"
git commit -m "Add contact form and footer"
git remote add origin [Your Repository URL]
git branch -M main
git push -u origin main


2. How many commits did you make and what was your commit message strategy?

I made incremental commits after each meaningful section was completed (structure, then
content sections, then the form/footer), using short, present-tense messages describing what
was added — e.g. "Add skills and projects sections" — so the commit history reads as a clear
changelog of the site's development.

3. Why is version control important for web development projects?

Version control lets me track exactly what changed and when, revert to a working version if
something breaks, and keep a backup of my work outside my local machine. It's also what makes
collaboration possible — an instructor or teammate can review the full history of a project
rather than just the final result.



Question 6: Code Quality & Best Practices

1. How did you ensure your HTML was valid and error-free?

I kept tags properly nested and closed, used lowercase tag/attribute names consistently, gave
every `<img>` an `alt` attribute, and checked the page in the browser to confirm nothing rendered
incorrectly.

2. What best practices did you follow for writing clean, readable code?

- Consistent indentation for nested elements
- Semantic tags instead of generic `<div>`s wherever a meaningful element existed
- Descriptive `id`/`class` names (`about`, `skills`, `highlight`, `badge`)
- Comments avoided in favor of self-explanatory section names

3. How would you improve your website if you had more time?

I'd add real project screenshots, expand the CSS into a separate stylesheet for a more polished
visual design, add basic JavaScript for form validation feedback, and make the layout fully
responsive with media queries for mobile devices.
