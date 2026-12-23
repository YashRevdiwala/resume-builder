applies to: `index.html`, `script.js`, `styles.css`

- Reuse existing renderers, handlers, classes and CSS variables.
- Change an inline handler and its function together.
- Keep rendering and state in `script.js`; layout and print in `styles.css`.
- New markup: set user values with `textContent`/`value`, or escape before templating.
- Allow only `http:`, `https:`, `mailto:`, `tel:` in generated links.
- New styles go in `styles.css`, not `style=` attributes.
- After a state change: render, then `saveToLocalStorage()`.
- Do not re-render the editors on keystrokes (focus is lost).
- Keep the 992px and 600px breakpoints and print output working.
- Stay dependency-free.
- Naming and format: `../CONVENTIONS.md`.
