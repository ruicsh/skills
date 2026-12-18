---
name: build
description: Implements `tasks/plan.md` one task at a time under test-driven discipline, with one commit per task. Use when the user says build/build auto for an existing plan, "implement the next task", or "work through the plan". Not for plain compile or "build the project" requests. Use when a plan or spec already exists and the work must land as verified, individually committed slices.
---

Load the `incremental-implementation` and `test-driven-development` skills. If either is not installed, say so once
and proceed without it; never improvise its content. TDD covers changes with behavioral impact; for docs, config,
and static content it does not apply, so say so in the commit instead of inventing a test.

Commit through the `commit` skill, one commit per task.

## Modes

- **build** — implement the next pending task, then stop.
- **build auto** — create the plan if needed, take one approval, then implement every task without stopping between them.

Autonomous mode is not faster per task — it runs the same test-driven loop. It only removes the human stepping
between tasks. Anything the user says other than `auto` or `all` means single-task.

## Plan

Both modes work from `tasks/plan.md`: tasks as unchecked boxes, each with acceptance criteria. The `plan` skill owns
that file and its format — load it rather than writing a plan yourself. A task is done when its box is checked and its
commit has landed.

## Default: one task

If `tasks/plan.md` is missing or stale (its `Source spec:` path or `Spec hash:` does not match the spec at hand —
the `plan` skill owns this check), load the `plan` skill; if it does not match and the plan skill does not resolve
it, stop and ask before reusing it. If loading the plan skill generated a new `tasks/plan.md`, commit it separately
before taking the task (the `plan` skill: build lands the plan as its own commit before execution). Then take the
next unchecked task and:

1. Read the task's `Acceptance:` line.
2. Load relevant context: existing code, patterns, types.
3. Baseline, adaptive: if `Acceptance: none` or the project has no test suite, skip suite/build checks and say so
   in the report — never invent a test. Otherwise run the test suite; if it is not green, stop and report — never
   build on a red baseline.
4. Run the RED/GREEN loop from `test-driven-development` for the expected behavior (skip for `Acceptance: none`).
5. Run the full test suite for regressions (when a suite applies, per step 3).
6. Run the build to verify compilation (when a build command exists and the task touches code).
7. Check the task's box in `tasks/plan.md`.
8. Commit only the files this task touched plus `tasks/plan.md`, using the `commit` skill, then stop.

## Autonomous: the whole plan

Every task still earns a passing test and its own commit. Verification never gets dropped.

1. **Require a spec.** Spec locations are the ones the `plan` skill accepts (that skill is the single source — do
   not re-enumerate them here). A README does not count. If none exists, load the `plan` skill, which resolves
   requirements via `interview-me` and writes the spec via `spec-driven-development` — do not invent requirements.
2. **Establish a clean baseline.** Run `git status --porcelain`. If uncommitted changes exist outside planning
   artifacts (spec files at the locations the `plan` skill accepts, plus `tasks/plan.md`), stop and ask the user
   how to handle them. Run the test suite too if one exists; if it is red, stop and report. If no suite exists,
   record that and proceed — TDD tasks create tests as their acceptance requires.
3. **Plan if needed.** Load the `plan` skill when `tasks/plan.md` is missing or stale (path/`Spec hash:` mismatch,
   per the `plan` skill). Do not write the plan inline, and do not plan from the chat history alone.
4. **Single checkpoint.** Present the plan and wait for an unambiguous affirmative. Hedge answers are not approval.
   Commit a generated `tasks/plan.md` separately, before execution starts.
5. **Execute in dependency order.** Run the same loop as the single-task mode for each task. Stage only the files
   that task touched plus its status update — never `git add -A`. One commit per task, so any point is a clean
   rollback.
6. **Stop and ask** instead of pushing through when:
   - a test cannot be made to pass, or the build breaks without an obvious fix → load `debugging-and-error-recovery`
   - the spec is ambiguous, or the task needs a decision the spec does not cover
   - the task is wrong or too large for the plan → update `tasks/plan.md`, re-present the changed plan, wait
   - the task is high-risk or irreversible (auth, permissions, payments, destructive migrations, deploys, secrets,
     anything `git revert` cannot undo) → load `doubt-driven-development` and get explicit sign-off

   Resume with `build auto` after the blocker is resolved.
7. **Summarize:** tasks completed, tests added, commits made, anything skipped or flagged.

Example:

```text
Task: T1 — Add reset-token expiry validation
RED: reset.test.ts fails for expired and valid tokens
GREEN: reset.ts validates expiry and both tests pass
Commit: fix(auth): reject expired reset tokens
Plan: T1 checked
```
