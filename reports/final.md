# Final measurements: week of 7 December 2026

## 1. Checks on the live site

**25 of 25 checks pass** at https://termidytest-pixel.github.io/my-board/tests/tests.html, measured on
13 December 2026 at 02:55 UTC with v1.1 on the main address.

**12 of them are new this week.** `tests/tests.js` had 13 checks on Monday 7 December (last changed in `a6fb8f3`,
4 December) and has 25 now:

| Requirement | New checks |
|---|---|
| R8 | 1 |
| R9 | 1 |
| R12 | 1 |
| R13 | 1 |
| R15 | 4 |
| R16 | 1 |
| R17 | 2 |
| R18 | 1 |
| **Total** | **12** |

## 2. Work done: by hand and in the weekly review

| Counted | Work done |
|---|---|
| By hand, day 9 (search in VS Code) | **28** |
| Weekly review (`reports/week.md`) | **27** |

The difference is t-0102: it is in `data/sample-week.csv` twice, with the due date written two ways. A search finds
both rows. The weekly review counts unique, not-deleted tasks, so it counts t-0102 once.

## 3. Time for the weekly review

| Who | Time |
|---|---|
| By hand | **about 2 minutes 10 seconds**: about 10 seconds for the search, about 2 minutes to find why it said 28, not 27 |
| Claude | **about 5 minutes** |

The two times measure different jobs. The hand time is for the Work done count only. Claude's time is for the whole
review in `reports/week.md`: done, overdue and open counts for every category, and the habit streaks, with a way to
check each number. It runs from the start of the "Weekly review from sample data" session (01:10:41 UTC on
13 December) to the commit of `reports/week.md` (`c4e1495`, 01:15:30 UTC). Opening pull request #6 took about one
more minute.
