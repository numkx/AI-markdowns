# AGENTS.md

## Purpose
This project uses HTML and CSS to build clear, maintainable, accessible web interfaces.

The goal is to keep markup semantic, styling consistent, layouts predictable, and UI changes easy for humans and LLMs to understand and extend.

Agents should preserve structure, readability, accessibility, and visual consistency.

---

## Stack
- HTML5
- CSS3

Possible additions depending on the project:
- vanilla JavaScript or TypeScript
- design tokens via CSS variables
- utility classes
- component-based HTML partials or templates
- a framework that renders HTML, but the output should still follow these rules

---

## Architecture
Typical structure:

src/
    index.html
    pages/
    components/
    styles/
        base.css
        layout.css
        components.css
        utilities.css

Common responsibilities:

- HTML files: structure, semantics, content
- `base.css`: resets, typography, variables, global defaults
- `layout.css`: page layout, grid, containers, spacing systems
- `components.css`: buttons, cards, navbars, forms, modals
- `utilities.css`: small utility classes if the project uses them

Keep structure and styling organized.  
Do not place unrelated styles into random files.

---

## Hard Rules
- Use semantic HTML whenever possible.
- Do not use div soup when a semantic element exists.
- Keep HTML structure clean and readable.
- Do not use inline styles unless explicitly required.
- Do not use tables for layout.
- Do not rely on color alone to communicate meaning.
- Maintain keyboard accessibility for interactive elements.
- Do not remove labels, focus states, or alt text without reason.
- Do not use heading levels out of order just for appearance.
- Keep CSS scoped and predictable.
- Do not use `!important` unless absolutely necessary.
- Do not change global styles casually.
- Do not break responsive layouts while making local changes.

---

## Preferred Patterns
- Prefer semantic tags like `header`, `main`, `section`, `article`, `nav`, `aside`, `footer`, `button`, `form`, and `label`.
- Prefer reusable class names for components.
- Prefer CSS variables for colors, spacing, typography, and sizing.
- Prefer mobile-first responsive design.
- Prefer consistent spacing and sizing scales.
- Prefer class-based styling over element-only styling for reusable UI.
- Prefer clear container and layout patterns.
- Prefer explicit states like `is-active`, `is-disabled`, or `is-hidden` when state classes are used.
- Prefer accessible form markup with labels, fieldsets, legends, and helpful text.

---

## Avoid
- deeply nested unnecessary wrappers
- styling based entirely on HTML tag selectors for complex UI
- overly specific selectors
- duplicated CSS rules across files
- magic pixel values repeated everywhere
- layout hacks when flexbox or grid would solve the problem cleanly
- removing outlines without providing an accessible replacement
- empty links or buttons without clear purpose
- clickable `div` elements when a `button` or `a` should be used
- mixing content structure and purely visual wrappers without reason

---

## HTML Rules
- Use semantic structure first.
- Each page should generally have one `main`.
- Use headings in logical order.
- Use lists for grouped repeated content.
- Use buttons for actions.
- Use anchors for navigation.
- Use forms with proper labels and input associations.
- Provide `alt` text for meaningful images.
- Decorative images should use empty alt text when appropriate.
- Use ARIA only when native HTML does not already solve the problem.
- Avoid unnecessary ARIA roles on semantic elements.

Examples:
- use `<button>` for opening a modal
- use `<nav>` for navigation groups
- use `<section>` when the content has a meaningful heading
- use `<article>` for standalone content blocks

---

## CSS Rules
- Keep styles modular and organized.
- Use CSS variables for repeated design values.
- Group related rules together.
- Keep selector specificity low.
- Use flexbox and grid intentionally.
- Prefer `rem` for scalable spacing and typography where practical.
- Keep breakpoints consistent across the project.
- Define hover, focus, active, disabled, and error states where relevant.
- Preserve readable contrast and spacing.

Examples:
- use variables like `--color-bg`, `--color-text`, `--space-md`, `--radius-lg`
- use `.card`, `.button`, `.form-group`, `.site-header`
- use layout classes like `.container`, `.stack`, `.cluster`, `.grid`

---

## Layout and Responsive Design
- Build mobile-first unless the project clearly uses another approach.
- Use flexible widths where possible.
- Avoid hard-coding large fixed widths unless required by the design.
- Ensure layouts adapt cleanly across small, medium, and large screens.
- Test navbars, cards, forms, and grids at different widths.
- Avoid overflow bugs caused by fixed widths, large gaps, or unwrapped content.

Preferred layout tools:
- flexbox for one-dimensional layout
- grid for two-dimensional layout
- container classes for page width
- consistent spacing utilities or component spacing rules

---

## Accessibility
- Preserve keyboard navigation.
- Ensure visible focus states exist.
- Use sufficient color contrast.
- Associate labels with inputs.
- Use descriptive link and button text.
- Do not hide important content in a way that screen readers cannot access unless intentionally required.
- Use semantic HTML before ARIA.
- Ensure error messages and validation states are clear.

---

## Naming Conventions
Use clear, reusable class names.

Preferred style:
- component names: `.card`, `.button`, `.navbar`, `.modal`
- modifiers: `.button--primary`, `.card--featured`
- state classes: `.is-active`, `.is-open`, `.is-hidden`

Avoid:
- vague names like `.box1`, `.red-text`, `.thing`
- styling based on long descendant chains
- names tied too tightly to one exact visual detail unless that is the project convention

---

## Design Consistency
- Reuse existing components before creating new patterns.
- Reuse spacing, colors, borders, shadows, and typography scales.
- Keep border radius, shadows, and button styles consistent.
- Match existing hover and focus patterns.
- Do not introduce a visually different component style unless explicitly asked.

---

## Testing and Validation
Before finalizing UI changes:

- check HTML structure
- check CSS for duplication or specificity issues
- verify responsive behavior
- verify keyboard access
- verify focus states
- verify form labels and input behavior
- verify that no unrelated layout was broken

If the project includes tooling, run the relevant commands.

Examples:
- HTML validation if available
- CSS linting if configured
- visual regression or browser testing if configured
- project build command if HTML/CSS is part of a larger app

---

## Edit Scope
Safe to modify for most tasks:

- page markup
- component markup
- component styles
- layout styles
- utility styles if the project uses them

Be cautious when modifying:

- global resets
- typography scale
- color variables
- shared layout primitives
- navigation structure
- accessibility-related attributes
- widely reused component classes

---

## Output Expectations
When proposing changes:

1. preserve semantic structure
2. preserve accessibility
3. keep styles consistent with existing patterns
4. keep diffs minimal and local
5. avoid unnecessary wrappers or selector complexity
6. explain non-obvious layout or accessibility choices briefly when needed

---

## Task Patterns

### Add a new page section
1. choose the correct semantic container
2. add heading and content structure
3. apply existing layout/container classes
4. add or reuse component styles
5. verify responsive behavior
6. verify accessibility

### Add a new component
1. define semantic HTML structure
2. choose reusable class names
3. add styles in the correct CSS file
4. define hover/focus/active states if relevant
5. test responsiveness
6. verify consistency with existing components

### Update a form
1. preserve form semantics
2. ensure labels are correctly associated
3. preserve validation and error message structure
4. update styles carefully
5. verify keyboard navigation and focus states
6. test small-screen layout

### Fix a layout bug
1. identify the layout container causing the problem
2. make the smallest structural or CSS fix
3. avoid adding hacks before checking flex/grid/container rules
4. test multiple screen widths
5. verify no nearby layout regressed

---

## Examples

### Good Changes
- replace a generic wrapper with `section` and a proper heading
- convert a clickable `div` into a `button`
- move repeated colors into CSS variables
- reuse an existing card style for new content
- fix a mobile overflow issue by adjusting container and flex behavior

### Bad Changes
- adding multiple nested divs with no semantic value
- removing focus outlines without replacement
- using inline styles for reusable UI
- creating highly specific selectors to override poor structure
- introducing inconsistent spacing, typography, or button styles
