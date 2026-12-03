# Task #06: Perform human code review (record)

Task #06 requires, in order: (1) the reviewer reads the diff and the acceptance criteria; (2) checks behavior, security, readability and test coverage; (3) leaves at least two substantive comments or questions; (4) the author answers and updates the branch if needed; (5) a decision (approve / request changes / reject) is recorded with a justification.

The review was done in **both directions** between the two team members:

| | PR | Author | Human reviewer | Decision |
|---|---|---|---|---|
| A | [BKJN1/smart-campus-booking-a5#9](https://github.com/BKJN1/smart-campus-booking-a5/pull/9) "Extract MAX_DURATION_MINUTES constant (#8)" | BKJN1 (Argin Bekezhan) | Bagdar-Nurlanzhan (Nurlanzhan Bagdar) | Approve, with written rationale |
| B | [Bagdar-Nurlanzhan/smart-campus-booking-a5#1](https://github.com/Bagdar-Nurlanzhan/smart-campus-booking-a5/pull/1) "test: pin AC3-over-AC4 precedence and negative-start range check" | Bagdar-Nurlanzhan | BKJN1 | Approve, with written rationale (added in a second approving review) |

AI assistance: Claude (Claude Sonnet 5.5, Claude Code) helped the authors; it was not a reviewer and posted no approval.

## A. We reviewed PR #9 (Bagdar-Nurlanzhan as reviewer)

| # | Step | Evidence |
|---|---|---|
| 1 | Read the diff and criteria | The review cites AC-A..AC-E of issue #8 (grep, sweep, mutation) and the diff of `src/lib/booking.ts`. |
| 2 | Behavior, security, readability, tests | Review body: behavior (pure refactor, 4 literals replaced, 0 differences in the 525,642-combination sweep); tests (`npm run check` passes, mutation 119 fails 9 tests); security (input and dependencies untouched); readability (constant documented, only place with the number). |
| 3 | At least two substantive comments | Two inline comments on `src/lib/booking.ts`: (1) a question: the constant is not exported, so tests keep the literal 120, is that intentional? (2) a nit: the template line became long (~120 chars); extract a local variable and confirm the text is byte-identical. |
| 4 | Author answers and updates | Both threads answered by BKJN1. Comment 1: intentional, "Design note" added to the PR description, no code change. Comment 2: accepted, `maxBookingEnd` extracted in `54a553a`, sweep still 0 differences, 41 tests pass. |
| 5 | Decision with justification | **Approve** with a written rationale (behavior, tests, security, readability). Merged by the author as `a91d374`. |

## B. BKJN1 reviewed PR #1 (our follow-up test PR)

Commits reviewed: `0987fbe`, then `ab114b8` (after the author's fixes). Merge commit on `main`: `10d41c9`.

| # | Step | Evidence |
|---|---|---|
| 1 | Read the diff and criteria | The PR description lists review criteria AC-1..AC-4 (tests only, 43 tests pass, lint and typecheck pass, expected strings come from the rules). The reviewer ran the branch locally. |
| 2 | Behavior, security, readability, tests | Behavior and tests: 43 tests pass locally; swapping the blocked and overlap rules makes T29 fail (42 passed, 1 failed), so T29 protects the order. Readability: comment 2. Test quality: comment 1. Security: not in the first review, stated in the second approving review ("no product code, dependency or input handling changed"). |
| 3 | At least two substantive comments | Two inline comments (table below). |
| 4 | Author answers and updates | Both answered in the PR; fixes pushed in `ab114b8`. |
| 5 | Decision with justification | BKJN1 **approved** on `ab114b8` after the replies (2026-12-03 18:02 UTC, empty body). At 18:13 UTC BKJN1 submitted a second approving review with the written justification: "Decision: Approve (on ab114b8)", behavior (tests-only, 43 pass, T29 fails when the rules are swapped), security, readability and tests (both comments fixed in `ab114b8`). |

| # | Comment (reviewer) | Valid? | Author response and change |
|---|---|---|---|
| 1 | T30 used `now: -5`. It is irrelevant (the range check runs first) and silently depends on negative current times being accepted; a later 0-1440 validation of the current time would break T30 for an unrelated reason. | Yes. Reproduced: T30 passes with the fixture default. | Removed `now: -5` from T30 (`ab114b8`). No current-time validation was added: separate rule, out of scope. |
| 2 | Naming: three different AC numberings (this repo's AGENTS.md, the shared practice list, the PR's own AC-1..AC-4). "AC3 must win over AC4" is correct for this repo but may look inverted to someone using the practice list. | Yes. | T29 and the section comment now name the rules ("blocked-room rule is checked before the overlap rule") and keep the AC labels only as a reference to AGENTS.md. T30 renamed from "AC1" to "range". Test logic unchanged. |

Verification after the merge: `npm run check` on `main` at `10d41c9`: lint, typecheck, 43 tests and build pass (exit 0). Raw output: `evidence/task06-review/01-main-check.txt`. Product diff of PR #1: 1 file, 16 lines added, tests only.

## Independent coverage review: do we cover every criterion?

| Criterion | PR #9 (A) | PR #1 (B) | Verdict |
|---|---|---|---|
| 1. Reviewer reads diff and criteria | covered | covered | covered |
| 2. Behavior, security, readability, test coverage | all four named in the review body | all four: behavior, readability, test coverage in the first review; security in the second approving review | covered |
| 3. At least two substantive comments or questions | 2 inline, both led to a documented answer or change | 2 inline, one led to a code change, one to renames | covered |
| 4. Author answers and updates the branch | 2 answers, commit `54a553a` | 2 answers, commit `ab114b8` | covered |
| 5. Decision with justification | approve with a written rationale | approve with a written rationale (second approving review, 18:13 UTC; the first approval at 18:02 UTC had an empty body) | covered |

Method: the review data was read from the public GitHub API (`/pulls/{n}/reviews`, `/pulls/{n}/comments`) and the PR pages, not from memory.

### Gaps found and closed
The first version of this check found two gaps in review B: the approval had an empty body (step 5) and security was not stated (step 2). BKJN1 closed both under their own account with a second approving review on PR #1 (2026-12-03 18:13 UTC), verified through the public API (`/pulls/1/reviews`, body length 351). Both reviews, A and B, now cover all five steps.

## Notes
- A first copy of PR B was opened as BKJN1/smart-campus-booking-a5#10 and closed without merge; the review happened on the PR in this repository.
- Not done on purpose: validation of the current time (0-1440), raised in comment B1 as a possible future rule.
- Whether the two review threads of PR #1 are marked "resolved" in the GitHub UI was not checked (it is not in the REST API); both were answered in the threads.
