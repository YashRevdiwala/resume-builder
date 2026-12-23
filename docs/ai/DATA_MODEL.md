# Data model

Source: `data.json`. Copy: `getFallbackData()` in `script.js`. All leaves are strings. No validator.

| Key | Shape |
| --- | --- |
| `header` | `{ name, title, phone, email, location, linkedin, github }` |
| `skills[]` | `{ label, values }` (`values` comma-separated) |
| `experience[]` | `{ company, location, role, date, bullets[] }` |
| `projects[]` | `{ name, meta, desc }` |
| `opensource` | `{ community[], published[] }`, items `{ name, link, desc }` |
| `education[]` | `{ institution, degree, date }` |

- `date` in `experience[]` drives the summary's years: `Mon YYYY - Mon YYYY` or `Mon YYYY - Present`.
- `opensource` may be absent; section hides when both arrays are empty.
- Sidebar edits `opensource.published` only; `community` is editable through raw JSON.

## localStorage
| Key | Value |
| --- | --- |
| `resume_builder_data` | full resume JSON; overrides defaults |
| `resume_primary_color` | hex colour |
| `resume_font_preset` | `serif-headings`, `sans-serif`, `serif`, `mono` |
| `resume_layout_<css-var>` | `base-font-size`, `line-height`, `page-padding`, `section-gap`, `job-gap` |
| `resume_visibility_<section-id>` | `"true"` / `"false"` |
