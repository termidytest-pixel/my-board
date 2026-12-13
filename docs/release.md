# Release: v1.1 (reward screen) as a beta

## Rollback rule

**One red check or one lost task, and we go back to v1.0.**

## The versions

| Version | Tag | Commit | What it is | Where it lives |
|---|---|---|---|---|
| v1.0 | `v1.0` | `2bd1626` | `main` before the reward screen | the main address: https://termidytest-pixel.github.io/my-board/ |
| v1.1 | `v1.1` | `90182c5` | the `reward-screen` branch: R15-R18 and the R6 fix | the beta: https://termidytest-pixel.github.io/my-board/beta/ |

The main address stays on v1.0. The beta is a copy of the v1.1 files in the `beta/` folder: `index.html`, `app.js`,
`style.css`, `games/` and `tests/`.

## Before you try the beta

The main address and `/beta/` are on the same site, so they share one browser storage (`myboard.tasks` and
`myboard.habits`). A task the beta loses is lost on the main board too, and going back to v1.0 does not bring it back.

Before you open the beta, press **Export CSV** on the main board and keep the file. If a task goes missing, use
**Import CSV** on v1.0 to bring it back.

## Checks

- Before release: `tests/tests.html` is green on v1.0 (17 of 17) and on v1.1 (25 of 25).
- After release: open both of these. Every row is green:
  - https://termidytest-pixel.github.io/my-board/tests/tests.html (v1.0)
  - https://termidytest-pixel.github.io/my-board/beta/tests/tests.html (v1.1)

## How to roll back

The main address never left v1.0, so going back means taking the beta down:

1. Revert the commit that added `beta/` on `main` and push: `git revert <commit>`, then `git push`.
2. GitHub Pages rebuilds and `/beta/` is gone. The main address is unchanged.
3. If a task was lost, import the CSV you exported before trying the beta.
4. Write down here what went wrong: which check was red or which task was lost.
