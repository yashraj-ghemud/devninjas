<p align="center">
  <img src="./.github/readme-assets/signal.gif" alt="Animated signal / product visual for devninjas" width="100%" />
</p>

<h1 align="center">devninjas</h1>

<p align="center"><strong>Small front-end prototype for a learning platform branded 'DevNinja' / 'EduNexus'. Repository contains a static single-page UI (index.html, style.css) and a client-side JS class (app.js) that models application state (sections: hub, ai-tutor, skills, vr, collaborate), loading/particle systems, accessibility toggles and JSON-style in-memory data for tutors/subjects. Several files are truncated in the supplied dossier and there are no backend, build, or test artifacts.</strong></p>

<p align="center"><code>REPO//SIGNAL</code> · <code>SIGNAL / PRODUCT</code> · <code>LOOPING README EXPERIENCE</code></p>

## Live signal

| Lens | Readout |
| --- | --- |
| Portfolio lane | **SIGNAL / PRODUCT** |
| Code surface | **4** tracked files observed |
| Primary materials | **Markdown, JavaScript, HTML, CSS** |
| Verification | **0** test-related files observed |

> A moving scan of the project surface. The animated frame above is a lightweight visual signature; the sections below remain the source of truth for implementation details.

## Motion map

`SIGNAL` → `SHAPE` → `RELEASE`

Use the animated banner as the first signal, then move into the implementation dossier. The recommended next step is to verify the documented setup command against the repository scripts before extending the project.

<details open>
<summary><strong>Open the full project dossier</strong></summary>

> Small front-end prototype for a learning platform branded 'DevNinja' / 'EduNexus'. Repository contains a static single-page UI (index.html, style.css) and a client-side JS class (app.js) that models application state (sections: hub, ai-tutor, skills, vr, collaborate), loading/particle systems, accessibility toggles and JSON-style in-memory data for tutors/subjects. Several files are truncated in the supplied dossier and there are no backend, build, or test artifacts.

## Overview

Provides a client-side interactive learning UI scaffold: loading screen, particle background, navigation between hub/AI tutor/skills/VR/collaboration sections, and in-memory content like subjects and tutor personalities. Appears to be an early-stage static front-end prototype rather than a complete product.

## Key capabilities

- Client-side app state modeled by EduNexus class with sections and accessibility settings (app.js)
- Loading screen with progress bar and animated logo (index.html + CSS)
- Particle background system / visual layers (index.html + CSS)
- Navigation for Hub, AI Tutor, Skills, VR, Collaborate (index.html)
- In-memory AI tutor and subjects dataset with features and difficulty levels (app.js)
- CSS design tokens and color system for consistent theming (style.css)
- Placeholders for accessibility toggles (high contrast, large text, reduced motion, screen reader, voice commands)

## Technology

- Vanilla JavaScript (ES6 class in app.js)
- HTML5 (index.html)
- CSS with design tokens (style.css)
- Font Awesome (CDN) and Google Fonts (CDN)
- Static assets referenced (SVGs, icons) — not present in dossier

## Repository structure

The following top-level files and directories were observed in the repository:

- `README.md`
- `app.js`
- `index.html`
- `style.css`

## Getting started

The inspected repository does not expose a complete, conventional dependency manifest or reproducible startup command. Start by reviewing the top-level files and any existing project notes before extending or rebuilding the project.

## Configuration

Single-page static front-end. A single JS class (EduNexus in app.js) initializes state, loads in-memory data, binds event listeners, and controls UI sections declared in index.html. Styling is driven by a CSS token-based stylesheet (style.css). No server-side code, no build system, and no packaging indicated in the repository excerpt.

## Development and quality notes

- No dedicated test files were identified in the audited tree.
- No continuous-integration configuration was identified during the audit.

### Current improvement opportunities

- Restore/complete truncated files: finish app.js and index.html so code is syntactically complete and runnable (search for incomplete lines in app.js and index.html fragments)
- Add a README with project purpose, run instructions and list of missing assets
- Add package.json (even if minimal) for tooling and to record metadata; add scripts for lint/build/serve
- Add missing static assets referenced in app.js (avatars like friendly-robot.svg) and in HTML/CSS
- Add a minimal Content-Security-Policy meta tag and set Subresource Integrity (SRI) on CDN resources where possible
- Add basic accessibility attributes and semantic elements in index.html (aria labels, roles on interactive elements, focus management for nav buttons)
- Add a simple CI workflow that runs linting on PRs (.github/workflows/lint.yml)

## Contributing

Before submitting changes, keep the implementation aligned with the existing project structure, add or update relevant tests where the project supports them, and describe any configuration changes in the pull request.

</details>

---

<p align="center"><sub>README motion system · visual layer by RepoSignal · implementation details remain project-specific</sub></p>
