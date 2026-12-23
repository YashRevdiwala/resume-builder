# Conventions

## JavaScript (`script.js`)
- Global `let` state (`resumeData`, `defaultData`); plain `function` declarations; direct DOM APIs.
- 2-space indent, double quotes, no semicolons, trailing commas.
- camelCase names: `render<Section>`, `render<Section>Editor`, `update<Thing>`.
- Markup is built with template literals, `.map().join("")`, assigned to `innerHTML` (unsafe, see `KNOWN_ISSUES.md`).
- Deep clone with `JSON.parse(JSON.stringify(x))`.

## DOM and CSS
- kebab-case IDs/classes: `section-<name>`, `<name>-container`, `<name>-editor-list`, `toggle-<name>`, `slider-<name>`, `val-<name>`.
- Inline `on*` handlers bind events.
- Theme and layout values are `--` custom properties in `:root`; resume text sizes are `calc(var(--base-font-size) * n)`.
- `.no-print` hides an element from print.

## Not present
- No TypeScript, modules, linter, formatter config, tests or logging library.
