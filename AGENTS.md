# Resume Builder

Static, client-side resume editor: HTML, CSS, vanilla JS. No backend, package manager or build.

## Stack and commands
- Run: `python -m http.server 8000`, open `http://localhost:8000`
- JS syntax: `node --check script.js`
- JSON syntax: `node -e "JSON.parse(require('fs').readFileSync('data.json'))"`
- Lint, typecheck, test, build: none configured

## Layers
- `index.html`: static DOM, sidebar controls, inline handlers
- `script.js`: load, state, render, edit, import/export, persistence
- `styles.css`: screen, responsive and print presentation
- `data.json`: default resume content; mirrored by `getFallbackData()` in `script.js`

## Code rules
- Search for an existing handler, renderer, class or CSS variable before adding one.
- One job per function; follow the `render*` / `update*` split.
- Validate external input (imported/raw JSON, localStorage, URLs) where it enters.
- Handle errors as nearby code does: `try/catch`, `console.warn`/`console.error`, visible UI message.
- Match the surrounding style; name new constants instead of repeating magic numbers or strings.

## Never
- Add a backend, framework, dependency or build step without a stated, justified need.
- Put unescaped user/imported values into `innerHTML`, attributes or `href`; existing code does, do not copy it.
- Add secrets, dead or commented-out code.
- Change `data.json` without the matching change in `getFallbackData()`.
- Rewrite whole files or reformat unrelated code.

## Workflow
1. Read `docs/ai/INDEX.md`, then only the module doc, rule file and skill the task needs.
2. Search to locate code; read line ranges of large files (`script.js`, `styles.css`).
3. If a skill in `.agents/skills/` matches, follow it.
4. Plan in 3-5 lines: files to change and why.
5. Make minimal, targeted edits.
6. Run the relevant checks and a browser smoke test; say what was not run.
7. Sync context (below).
8. Reply briefly: changed files and context files updated.

## Context sync
A task is incomplete until context is current. Edit only affected lines.
- New module: `docs/ai/modules/<name>.md` + one line in INDEX. Changed module: its doc.
- Schema or storage key: `DATA_MODEL.md`. Global handler: `API_REFERENCE.md`.
- New convention: `CONVENTIONS.md` + matching rule file.
- Workflow repeated 2+ times without a skill: propose one.
- Debt found or fixed: `KNOWN_ISSUES.md`.
- Append `YYYY-MM-DD | area | what | files` to `CHANGELOG.md` (keep 30; older become monthly summaries).
- Code beats docs: fix the doc. Stay within caps (this file 80; INDEX, rules 60; module, skill 40).
