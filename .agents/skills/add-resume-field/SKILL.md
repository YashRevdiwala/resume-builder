---
name: add-resume-field
description: Add a data field or a whole resume section. Use when the JSON shape must grow (new key, list or section).
---
## Steps
1. Add to `data.json` and `getFallbackData()`.
2. Render it in the matching `render*`; for a section add `render<Name>` and call it from `renderResumeView()`.
3. Add its input in the matching `render*Editor`; reuse `updateListField` / `updateHeaderField`.
4. For a new section also:
   - `index.html`: `#section-<name>` with `#<name>-container`, accordion with `#<name>-editor-list`, add button, `toggle-<name>` checkbox
   - `script.js`: `render<Name>Editor` called from `renderSidebarEditors()`, branch in `addNewListItem()`
   - `script.js`: toggle entry in `loadSavedPreferences()` and key in `resetToDefault()`
   - `styles.css`: screen rule, print font size, page-break rule
5. Default missing keys so older saved data still renders.
6. Update `docs/ai/DATA_MODEL.md`.

## Checklist
- [ ] Works with old `resume_builder_data` in localStorage
- [ ] Add, move, delete, toggle, export and import work
- [ ] Print preview correct
- [ ] New values escaped or set via `textContent`

## Don't
- Copy the unescaped `innerHTML` pattern
- Special-case move/delete unless the list is nested
