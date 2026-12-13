# Release: v1.1 (reward screen)

## Rollback rule

**One red check or one lost task, and we go back to v1.0.**

## The versions

| Version | Tag | Commit | What it is |
|---|---|---|---|
| v1.0 | `v1.0` | `2bd1626` | the board before the reward screen |
| v1.1 | `v1.1` | `90182c5` | the `reward-screen` branch: R15-R18 and the R6 fix |

## Where they live now

| Address | Version | Put there by |
|---|---|---|
| https://termidytest-pixel.github.io/my-board/ | v1.1 | `27a25dd`, the merge of pull request #8 |
| https://termidytest-pixel.github.io/my-board/beta/ | v1.1 | `beta/` folder, first added in `ba91ff9`, back in `d007ca2` after the drill |

`/beta/` is now the same as the main address. It is a copy of the v1.1 files: `index.html`, `app.js`, `style.css`,
`games/` and `tests/`.

## Saved tasks

Both addresses are on the same site, so they share one browser storage (`myboard.tasks` and `myboard.habits`). v1.1
saves tasks the same way v1.0 does, so v1.0 reads them fine after a rollback. But a task that v1.1 loses stays lost:
going back to v1.0 does not bring it back.

Keep a recent **Export CSV** file. If a task goes missing, use **Import CSV** to bring it back.

## Checks

The live test pages, where every row must be green:

- https://termidytest-pixel.github.io/my-board/tests/tests.html: v1.1, 25 of 25
- https://termidytest-pixel.github.io/my-board/beta/tests/tests.html: v1.1, 25 of 25

GitHub Pages lets browsers keep a file for 10 minutes. Right after a release or a rollback, a test page can run on
old files and show the old version's results: after v1.1 went to the main address, the page first showed v1.0's 17
of 17. Wait 10 minutes, or add something to the address, like `?check=1`, and check that the number of checks is the
one you expect: 25 for v1.1, 17 for v1.0.

## How to roll back to v1.0

Going back means putting v1.0 on the main address and taking `/beta/` down, because it holds v1.1 too.

1. On `main`, revert the merge of pull request #8. It is a merge, so it needs `-m 1`: `git revert -m 1 27a25dd`.
   This puts the v1.0 board files back at the main address.
2. Take the beta down by reverting the commit that brought `beta/` back: `git revert d007ca2`. `/beta/` shows "not
   found" afterwards. It does not switch to v1.0.
3. Push: `git push`. GitHub Pages rebuilds in about a minute.
4. Check the main address's test page shows **17 of 17** and no red rows. Use `?check=1` to fetch a fresh copy.
5. Wait 10 minutes before you count the rollback as done. Until then, a browser can still use the v1.1 files it
   already has, or a mix of v1.0 and v1.1 files, and can still lose a task.
6. If a task was lost, import your latest CSV on v1.0.
7. Write down here what went wrong: which check was red or which task was lost.

To bring v1.1 back after a rollback, revert the rollback commits, newest first, then push. Merging `reward-screen`
again does not work: git already counts it as merged.

## Release log

- **12 December 2026:** v1.1 published at `/beta/` (pull request #9, `640d89b`). Main address stayed on v1.0.
  Live checks: v1.0 17 of 17, v1.1 25 of 25.
- **12 December 2026, rollback drill:** reverting `ba91ff9` (`927fed6`) took `/beta/` down in about a minute. Every
  beta file showed "not found", and the main address stayed on v1.0 with 17 of 17 green. Reverting the rollback
  (`d007ca2`) brought v1.1 back to `/beta/` with 25 of 25 green. The preview pane still showed the cached v1.1
  board at `/beta/` right after the rollback: that is the 10-minute wait.
- **12 December 2026:** v1.1 on the main address (pull request #8, `27a25dd`). Live check: 25 of 25, once the
  browser's cached v1.0 test file had expired.
