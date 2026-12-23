# Browser interface

No server or remote API. `index.html` and generated editor markup call these globals in `script.js`.

## Editing
- `updateHeaderField(field, value)`
- `updateListField(section, index, field, value)`
- `updateBulletsField(index, value)`
- `updateOpenSourceField(index, field, value)`
- `addNewListItem(section)`, `moveItem(section, index, direction)`, `deleteItem(section, index)`

## Appearance
- `updatePrimaryColor(color)`, `updateFontPreset(preset)`
- `updateLayoutProperty(cssVar, val, indicatorId, displayVal)`
- `toggleSection(sectionId, show)`, `toggleAccordion(button)`

## Data and actions
- `handleRawJsonInput(json)`, `importJSONFile(event)`, `exportJSON()`, `copyJSONToClipboard()`
- `resetToDefault()`, `setPrintTitle()`
- `copyEmail()`, `writeEmail()`, `callNow()`
