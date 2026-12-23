---
name: update-resume-content
description: Change resume text (contacts, skills, jobs, projects, education). Use when asked to edit profile content, not app behaviour.
---
## Steps
1. Edit the value in `data.json`.
2. Make the same edit in `getFallbackData()` at the end of `script.js`.
3. If name, title, location or experience years changed, update title and meta tags in `index.html`.
4. If the headline claims changed, check the hardcoded paragraph in `renderSummary()`.
5. If contact details changed, check `signature.html`.
6. Run the checks in `docs/ai/rules/testing.md`.
7. Tell the user to click Reset if their browser holds saved edits (this discards them; export JSON first).

## Checklist
- [ ] `data.json` parses and matches the fallback for edited keys
- [ ] Preview shows the change
- [ ] Resume still fits the intended page count in print preview

## Don't
- Invent employers, dates or metrics
- Change keys or shape (use `add-resume-field`)
