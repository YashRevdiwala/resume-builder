# Presentation

**Purpose:** sidebar UI, resume preview, responsive layout, A4 print output.

**Key file:** `styles.css`

**Layout**
- `:root` variables, font presets (`body.font-*`), sidebar, `.resume` and its sections.
- `@media print` near the end, then breakpoints at 992px and 600px.

**Depends on:** classes emitted by `script.js` renderers and declared in `index.html`.

**Gotchas**
- Print repeats font sizes and gaps with `!important`; change screen and print rules together.
- `.job`, `.project-card`, `.skill-group`, `.edu-item` avoid page breaks.
- `.no-print` and `.social-float-bar` are hidden in print.
