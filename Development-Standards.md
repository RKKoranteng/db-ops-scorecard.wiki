This document outlines how the **Database Ops Scorecard (D.O.S)** project is developed and maintained. It is intended to clarify expectations, preserve code quality, and communicate the guiding principles behind how this platform evolves.

- [Purpose of These Standards](#Purpose-of-These-Standards)
- [Development Philosophy](#Development-Philosophy)
- [Branching & Workflow](#Branching--Workflow)
- [Tech & Scope](#tech--scope)
- [Code Style](#code-style)
- [UX & Product Intent](#ux--product-intent)
- [Documentation & Changes](#documentation--changes)
- [Contributing](#contributing)

## Purpose of These Standards
These standards exist to:
* Maintain consistency and clarity in the codebase
* Protect the simplicity and intent of the platform
* Ensure changes remain aligned with the product vision
* Set expectations for future collaboration

They are not meant to introduce bureaucracy, but to keep the project clean, focused, and sustainable.

## Development Philosophy

- Keep it **simple, static, and fast**.
- Prefer **clarity over cleverness.**
- Everything should be **easy to read and reason about**, even months later.
- **This is a small product**, not a framework playground.

If a change makes the project heavier, harder to understand, or deviates from its core purpose, it is likely out of scope.

## Branching & Workflow
This project follows a **trunk-based workflow.**
- `main` is the single long-lived branch and always represents the current stable version.
- All work (even solo changes) is done in short-lived branches and merged into `main` via Pull Request.

Example branch naming:
- `feature/improve-score-labels`
- `bugfix/fix-mobile-layout`
- `docs/update-wiki-copy`

This ensures every change is intentional, reviewable, and traceable.

Releases are tagged from `main`:
- `2025.11-r1`, `2025.11-r2`, etc.

The project CHANGELOG and release naming adhere to [Calendar Versioning](https://calver.org/).

## Tech & Scope

- HTML/CSS/Vanilla JavaScript only
- No frameworks (React, Vue, etc.)
- No build tools (Webpack, Vite, etc.)
- No runtime backend – it should run as static files on any static host (GitHub Page).

If a feature requires a backend or a heavy framework, it's likely out of scope for this project.

## Code Style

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

## UX & Product Intent

The app is meant to:

1. Ask a short set of questions about DB operations.
2. Produce a clear, honest reliability score.
3. Highlight strengths/gaps by category.
4. Offer a simple CTA to connect if more help is needed.

So:
- Keep the UI clean and distraction-free.
- Avoid extra flows that pull users away from that core path.
- Don't add tracking, analytics, or intrusive prompts.

## Documentation & Changes

When I make changes, I try to:

- Update the `CHANGELOG` or inline comments accordingly.
- Keep commit messages short and descriptive:
  - `add: scoring thresholds`
  - `fix: mobile layout of results`
  - `ref: update tagline hover behavior`
  - `del: old footer class`

## Contributions
At this time, external contributors may:
- ✅ Report bugs
- ✅ Report documentation errors
- ✅ Request new features

Not currently accepted without approval:
- ❌ Direct code modifications
- ❌ Large structural changes
- ❌ Architectural refactors

All contributions must align with the philosophy and scope of the platform.

If you **report a bug**, I'll expect a short explanation of::
- `Title`
- `Current Behavior`
- `Expected Behavior`

If you **submit a feature/enhancement** request, I'll expect a short explanation of:
- `Title`
- `User Story`
- `Acceptance Criteria`

If you **report documenation typo/issue**, I'll expect a short explanation of:
- `Title`
- `Current Documentation Issue` and URL/page(s) impacted