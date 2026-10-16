# Release Process

This page explains how I use branches and tags for each release. For how releases fit into the month, see [Development Process](Development-Process)

## Versions

Each monthly iteration ships one release, named after the iteration's year.month.release-date

| Version | Meaning |
|---------|---------|
| `2026.10.30` | Release for the October 2026 iteration |
| `2026.09.30` | Release for the September 2026 iteration  |

## Branches and Tags

- `main` is where all work lands.
- `release/<year>.<month>` (for example `release/2026.10`) is cut from `main` at feature freeze. Only fixes go in after that.
- A tag like `2026.10.30` marks exactly what went live.

## Example

1. At the start of endgame, I create the branch `release/2026.10` from `main`.
2. I publish a preview from that branch and test it against the Definition of Done in [Development Process](Development-Process).
3. Fixes for critical issues go into both `main` and `release/2026.10`, and I test again.
4. When the preview runs a few days with no critical issues, I tag `2026.10.30`.
5. I deploy the `2026.10.30` tag to [scorecard.rkkoranteng.com](https://scorecard.rkkoranteng.com/) and publish the release notes.
6. If a critical bug turns up later, I fix it on the release branch (and in `main`), tag `year.month.release-date`, and deploy that.

## Release Checklist

- [ ] All plan items in the milestone meet the Definition of Done
- [ ] No open `important` bugs in the milestone
- [ ] Preview tested in Chrome, Edge, Firefox, Safari, and on a phone
- [ ] Release tagged
- [ ] Site deployed and smoke-tested (each scorecard loads, scores, and copies a summary)
- [ ] Release notes published as a GitHub release
- [ ] Iteration plan and [Roadmap](Roadmap)

## Rolling Back

If a release breaks the site, I redeploy the previous tag right away, then fix forward with a patch release.
