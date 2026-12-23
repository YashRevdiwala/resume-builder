# Architecture

- `index.html` declares sidebar controls and preview mount points, loads `styles.css`, then `script.js`.
- Fonts come from Google Fonts; no other external runtime resource.

## Startup (`script.js`)
1. `DOMContentLoaded` fetches `data.json`.
2. On any failure (including invalid JSON) uses `getFallbackData()` and shows `#fallback-notification`.
3. `initializeResumeBuilder()`: saved localStorage data replaces defaults, then preferences, preview, editors, raw JSON box.

## Edit flow
- Inline handler → `update*` / `moveItem` / `deleteItem` / `addNewListItem` → mutate `resumeData` → `renderResumeView()` → `saveToLocalStorage()`.
- Add, delete and move also call `renderSidebarEditors()`; typing does not (keeps focus).

## Output
- Print PDF: `setPrintTitle()` then `window.print()`; layout from `@media print`.
- JSON export/copy/import: Data Manager panel.

## Outside the app
- `signature.html`: standalone email-signature snippet, not loaded by the app; contact details are hardcoded.
