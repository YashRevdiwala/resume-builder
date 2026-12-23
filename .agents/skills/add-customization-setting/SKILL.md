---
name: add-customization-setting
description: Add a theme or layout control (slider, select, toggle). Use when a new appearance option must persist.
---
## Steps
1. Add the `--` variable with its default in `:root` of `styles.css` and use it.
2. Add the control in the Theme & Layout accordion of `index.html`, default matching step 1.
3. Slider: call `updateLayoutProperty()`; ids `slider-<name>`, `val-<name>`.
4. Add the entry to `layoutProps` in `loadSavedPreferences()`.
5. Add the storage key removal to `resetToDefault()`.
6. Apply it in `@media print` if it affects the resume.
7. Add the key to `docs/ai/DATA_MODEL.md`.

## Checklist
- [ ] Value survives reload
- [ ] Reset restores the default
- [ ] Print preview reflects it

## Don't
- Assume `updateLayoutProperty()` finds any slider: it derives `slider-` + variable name minus `base-`
- Invent a new storage prefix
