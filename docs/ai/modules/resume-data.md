# Resume data

**Purpose:** default profile shown and restored by Reset.

**Key files:** `data.json`; copy in `getFallbackData()` (`script.js`).

**Schema:** `../DATA_MODEL.md`

**Gotchas**
- Saved `resume_builder_data` overrides `data.json`; click Reset to see edits to defaults.
- Fallback is used when fetch fails (e.g. `file://`) and currently differs (`../KNOWN_ISSUES.md`).
- Saved data from before a schema change lacks new keys.
