# Known issues

## Security
- Editable/imported values reach `innerHTML` and `value="..."` unescaped (all `render*` functions): stored XSS via imported JSON; quotes truncate inputs.
- `linkedin`, `github`, open source `link` become `href` without protocol checks.

## Bugs
- `importJSONFile()` calls `updateRawJsonTextarea()` after `handleRawJsonInput()`, which hides the parse error: bad imports fail silently.
- `handleRawJsonInput()` assigns `resumeData` before rendering; wrong-shaped valid JSON leaves broken state until reload.
- File input is not cleared, so re-importing the same file does nothing.
- Copy actions have no clipboard failure handling.

## Stale personal data (previous owner, Samarth Sheth)
- Fallback values in `copyEmail()`, `writeEmail()`, `callNow()`, `setPrintTitle()`, `renderSummary()`.
- `index.html` canonical URL points to `samarth-sheth.github.io`.

## Duplication and debt
- `data.json` and `getFallbackData()` have drifted: `skills` (7 vs 6 groups) and `experience` differ.
- Summary paragraph is hardcoded in `renderSummary()`, not in data.
- Name, title and experience years are repeated in `index.html` title/meta.
- Inline styles in `index.html` and `renderOpenSource()`; print rules rely on `!important`.
- Leftover `// ... existing code ...` comment in `script.js`.
- `README.md` has no run instructions.
- No schema validation, tests, lint or typecheck.
