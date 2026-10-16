# Development Process

## Roadmap

The [Roadmap](https://github.com/RKKoranteng/db-ops-scorecard/wiki/Roadmap) looks out about 12 months and sets the themes and features I plan to work on.

## Iterations

Work happens in monthly iterations. An iteration starts on a Monday and ends on a Friday, so lengths vary a bit. Each one should end with a working release on [scorecard.rkkoranteng.com](https://scorecard.rkkoranteng.com/). Planned work is tracked in [Iteration Plans](https://github.com/RKKoranteng/db-ops-scorecard/wiki/Iteration-Plans), and highlights go in the release notes.

## Planning

Before each iteration, I pick the features and bugs to work on next, mostly from the roadmap and from issues.

## Definition of Done

A plan item is done when it meets every check:

- [ ] Tested in Chrome, Edge, Firefox, Safari, and on a phone
- [ ] Works with a keyboard only
- [ ] Works with a screen reader
- [ ] Nothing the user enters is stored or sent
- [ ] Scoring checked for best-case and worst-case answers (if scoring changed)
- [ ] Wiki docs updated
- [ ] Release notes updated

## Inside an Iteration

| Week | Focus |
|------|-------|
| First | Clean up debt from the last iteration, fix critical issues, finish planning |
| Middle | Work the plan |
| Last (Endgame) | Feature freeze, test against the Definition of Done, update docs, publish a preview |
| Next iteration, first week | Watch the preview, fix critical issues, then release |

## Triage

Every issue gets a label and, if I'm going to do it, a milestone. The milestone tells you when a fix or feature will ship.

| Label | Meaning |
|-------|---------|
| `bug` | Something doesn't work as expected |
| `important` | Fixed before other bugs |
| `plan-item` | Feature work planned for an iteration |
| `question-idea` | Suggestion for a new or better scorecard question |
| `backlog` | Good idea, not scheduled yet |

## Weekly

Once a week I triage new issues, update the iteration plan, and check off finished work. The goal at the end of an iteration is zero open items in its milestone. Anything left moves to the next iteration or the backlog.

## Endgame

The last week of an iteration is for wrapping up. No new features go in. I test every plan item against the Definition of Done, fix critical bugs, and publish a preview build. If the preview runs a few days without a critical issue, it goes live and the release notes are published.
