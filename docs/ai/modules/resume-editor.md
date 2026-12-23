# Resume editor

**Purpose:** load state, render preview and editors, mutations, customization, import/export, persistence.

**Key file:** `script.js`; entry is the `DOMContentLoaded` listener.

**Sections, top to bottom**
- Load and `initializeResumeBuilder()`
- Preview renderers: `renderResumeView()` and `render*`
- Editor renderers: `renderSidebarEditors()` and `render*Editor`
- State updates and list actions
- Accordion, preferences, contact actions
- Raw JSON, import/export, reset
- `getFallbackData()` at the end

**Depends on:** DOM IDs in `index.html`, schema in `../DATA_MODEL.md`.

**Gotchas**
- `opensource` is special-cased in move/delete/add (nested `published`).
- Storage keys are listed twice: `loadSavedPreferences()` and `resetToDefault()`.
- `resetToDefault()` reloads the page.
