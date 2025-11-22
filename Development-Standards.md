This project is currently built and maintained by **Richard (RKKoranteng LLC)**. These standards describe how I work on the Database Ops Scorecard and what you can expect from the codebase. They’re here so that:
- The project stays simple and maintainable.
- Future contributors understand the intent behind the code and structure.

---

## Table of Contents

- [1. Overall Philosophy](#1-overall-philosophy)
- [2. Branch & Git Workflow](#2-branch--git-workflow)
- [3. Tech & Scope](#3-tech--scope)
- [4. Code Style](#4-code-style)
- [5. UX & Product Intent](#5-ux--product-intent)
- [6. Documentation & Changes](#6-documentation--changes)
- [7. Future Contributions](#7-future-contributions)


## 1. Overall Philosophy

- Keep it **simple, static, and fast**.
- Prefer clarity over cleverness.
- Everything should be easy to read and reason about, even months later.
- This is a small product, not a framework playground.

If a change makes the app feel heavier or more complex than it needs to be, I’ll probably say no.

---

## 2. Branch & Git Workflow

Right now this is mostly a **solo trunk-based workflow**:

- `main` is the only long-lived branch.
- I create short-lived branches for work, then merge back into `main` via PR (even if I’m the only one reviewing it).

Examples:
- `feature/add-copy-summary-button`
- `bugfix/fix-footer-alignment`
- `docs/update-readme`

Releases are tagged from `main`:
- `2025.11-r1`, `2025.11-r2`, etc.

The project CHANGELOG and release naming adhere to [Calendar Versioning](https://calver.org/).

---

## 3. Tech & Scope

- **HTML/CSS/Vanilla JavaScript only**
- No frameworks (React, Vue, etc.)
- No build tools (Webpack, Vite, etc.)
- No runtime backend – it should run as static files on any static host (GitHub Page).

If a feature requires a backend or a heavy framework, it's likely out of scope for this project.

---

## 4. Code Style

### HTML
- Semantic where reasonable (`<main>`, `<footer>`, headings in order).
- No inline styles; use `style.css`.
- Class names describe purpose, not just appearance:
  - Good: `results-actions`, `cta-btn`, `category-title`
  - Avoid: `blue-text`, `big-box`, `left-col`

### CSS
- Single stylesheet: `css/style.css`.
- Reuse existing patterns and colors:
  - Accent: `#478ac9`
  - Background highlight: `#E9F2FA`
  - Text: `#111827`, `#4b5563`
- Keep it responsive using the existing media query structure.
- No CSS frameworks or preprocessors.

### JavaScript
- One file: `js/app.js`.
- Use `const`/`let`, no `var`.
- Small, focused functions.
- Minimum global state (only what’s necessary for scoring and UI).
- No external libraries or dependencies.

---

## 5. UX & Product Intent

The app is meant to:

1. Ask a short set of questions about DB operations.
2. Produce a clear, honest reliability score.
3. Highlight strengths/gaps by category.
4. Offer a simple CTA to connect if more help is needed.

So:
- Keep the UI clean and distraction-free.
- Avoid extra flows that pull users away from that core path.
- Don't add tracking, analytics, or intrusive prompts.

---

## 6. Documentation & Changes

When I make non-trivial changes, I try to:

- Update the README or inline comments accordingly.
- Keep commit messages short and descriptive:
  - `add: scoring thresholds`
  - `fix: mobile layout of results`
  - `ref: update tagline hover behavior`
  - `del: old footer class`

If you **report a bug**, I'll expect a short explanation of::
- `Title`
- `Current Behavior`
- `Expected Behavior`

If you **submit a feature/enhancement** request, I'll expect a short explanation of:
- `Title`
- `User Story`
- `Acceptance Criteria`

---

## 7. Future Contributions

Even though this is currently a solo project, I’m open to:

- Bug fixes
- Typos and documentation improvements
- Small UX tweaks
- Low-risk code improvements that match this style

Larger features or architecture changes should be discussed in an issue first.

---

In short: simple, readable, static, and focused on one job—helping teams quickly understand the reliability health of their database operations.
