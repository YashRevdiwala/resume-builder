# App shell

**Purpose:** static structure, sidebar controls, preview mount points, page metadata.

**Key file:** `index.html`

**Contents**
- `aside.sidebar`: quick actions, reset, eight accordions (theme, header, skills, experience, projects, open source, education, data).
- `main#resume-content`: `#header-container` and six `#section-*` blocks (profile, skills, experience, projects, opensource, education).
- `.social-float-bar`: copy email, write email, call.

**Depends on:** `styles.css`, `script.js` globals.

**Gotchas**
- IDs are referenced by `script.js`; rename both sides together.
- Control defaults (`value=`, labels) duplicate `:root` in `styles.css`.
- Title and meta tags hardcode profile text.
