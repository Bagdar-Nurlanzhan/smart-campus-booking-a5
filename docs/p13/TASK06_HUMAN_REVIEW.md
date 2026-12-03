# Task #06: Perform human code review (record)

Author: Nurlanzhan Bagdar (assisted by Claude, Claude Sonnet 5.5, Claude Code).
Reviewer: BKJN1 (human teammate).
PR: [Bagdar-Nurlanzhan/smart-campus-booking-a5#1](https://github.com/Bagdar-Nurlanzhan/smart-campus-booking-a5/pull/1), "test: pin AC3-over-AC4 precedence and negative-start range check".
Merge commit on `main`: `10d41c9`. Commits reviewed: `0987fbe`, then `ab114b8` (after the author's fixes).

## The five steps required by the task

| # | Required step | What happened |
|---|---|---|
| 1 | Reviewer reads the diff and the acceptance criteria | The PR description lists criteria AC-1..AC-4 (tests only, 43 tests pass, lint and typecheck pass, expected strings come from the rules, not from code output). The reviewer ran the branch locally. |
| 2 | Reviewer checks behavior, security, readability, test coverage | Behavior: 43 tests pass; swapping the blocked and overlap rules makes T29 fail (42 passed, 1 failed), so T29 protects the rule order. Security: no product code changed. Readability and coverage: the two comments below. |
| 3 | At least two substantive comments or questions | Two inline comments (table below). |
| 4 | Author answers and updates the branch | Both comments answered in the PR; fixes pushed in `ab114b8`. |
| 5 | Decision with justification | **Approve** by BKJN1 after the author's replies and fixes. |

## Review comments and author responses

| # | Comment (reviewer) | Valid? | Author response and change |
|---|---|---|---|
| 1 | T30 used `now: -5`. It is irrelevant (the range check runs first) and silently depends on negative current times being accepted; a later 0-1440 validation of the current time would break T30 for an unrelated reason. | Yes. Reproduced: T30 passes with the fixture default. | Removed `now: -5` from T30 (`ab114b8`). No current-time validation was added: separate rule, out of scope. |
| 2 | Naming: three different AC numberings (this repo's AGENTS.md, the shared practice list, the PR's own AC-1..AC-4). "AC3 must win over AC4" is correct for this repo but may look inverted to someone using the practice list. | Yes. | T29 and the section comment now name the rules ("blocked-room rule is checked before the overlap rule") and keep the AC labels only as a reference to AGENTS.md. T30 renamed from "AC1" to "range". Test logic unchanged. |

## Verification after the merge

`npm run check` on `main` at `10d41c9`: lint, typecheck, 43 tests and build all pass (exit 0). Raw output: `evidence/task06-review/01-main-check.txt`.
Product diff of the PR: 1 file, 16 lines added, tests only.

## Gate checklist

| Gate | Status |
|---|---|
| Diff focused, no secrets or unrelated changes | yes (1 test file) |
| Required tests pass, evidence visible | yes (`evidence/task06-review/01-main-check.txt`) |
| Reviewer questions answered | yes (2 of 2) |
| Human reviewer approved | **yes** (BKJN1, on `ab114b8`) |

Unlike PR #3 (AI reviewer only, see REPORT.md section 8), this PR satisfies the human-approval gate.

## Notes
- A first copy of this PR was opened as BKJN1/smart-campus-booking-a5#10 and closed without merge; the review happened on the PR in this repository.
- Not done on purpose: validation of the current time (0-1440), raised in comment 1 as a possible future rule.
