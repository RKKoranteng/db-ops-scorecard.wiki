This project uses a simple trunk-based workflow. 

* `main` is the trunk — always the source of truth (stable, production branch)

* Contributors never push directly to `main`.

* They create short-lived branches from `main`, e.g.:
  * `feature/badge`
  * `bugfix/footer-layout`
  * `docs/readme-typos`

* All PRs go into main.

* I control quality via:
  * Branch protection on `main`
  * Required PR review

* I mark "release moments" with tags and optionally GitHub Releases:
  * `2025.11.-r1`
  * `2025.11.-r2`

The branching is straightforward, and versioning is achieved via tags, not permanent branches.