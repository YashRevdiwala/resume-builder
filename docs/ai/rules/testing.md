applies to: `index.html`, `script.js`, `styles.css`, `data.json`

- No test framework or test files exist; do not add one for a small change.
- JS changed: `node --check script.js`.
- Data changed: run the JSON check in `AGENTS.md`; compare with `getFallbackData()`.
- Smoke test over the local server: affected editor control updates the preview, survives reload, Reset restores.
- Browser console must show no errors.
- Layout or print changed: check print preview (A4) and widths below 992px and 600px.
- Report checks not run.
