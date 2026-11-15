---
name: build
description: Implements a task plan one task at a time under test-driven discipline, with one commit per task. Use when the user says "build", "build auto", "implement the next task", or "work through the plan". Use when a plan or spec already exists and the work must land as verified, individually committed slices.
---

Load the `incremental-implementation` and `test-driven-development` skills. TDD covers changes with behavioral
impact; for docs, config, and static content it does not apply, so say so in the commit instead of inventing a test.

Commit through the `commit` skill, one commit per task.

## Modes

- **build** — implement the next pending task, then stop.
- **build auto** — create the plan if needed, take one approval, then implement every task without stopping between them.

Autonomous mode is not faster per task — it runs the same test-driven loop. It only removes the human stepping
between tasks. Anything the user says other than `auto` or `all` means single-task.

## Plan

Both modes work from `tasks/plan.md`: tasks as unchecked boxes, each with acceptance criteria. `auto` generates it
when missing. A task is done when its box is checked and its commit has landed.

## Default: one task

Take the next unchecked task from `tasks/plan.md`, then:

1. Read its acceptance criteria.
2. Load relevant context: existing code, patterns, types.
3. Run the test suite. If it is not green, stop and report — never build on a red baseline.
4. Run the RED/GREEN loop from `test-driven-development` for the expected behavior.
5. Run the full test suite for regressions.
6. Run the build to verify compilation.
7. Commit only the files this task touched, using the `commit` skill.
8. Check the task's box in `tasks/plan.md` and stop.

## Autonomous: the whole plan

Every task still earns a passing test and its own commit. Verification never gets dropped.

1. **Require a spec.** Accept only `SPEC.md`, a root-level `SPEC-<change>.md`, `docs/SPEC.md`, or a file under
   `spec/`. A README does not count. If none exists, stop and ask the user to load the `spec-driven-development`
   skill first — do not invent requirements.
2. **Establish a clean baseline.** Run `git status --porcelain`. If uncommitted changes exist outside planning
   artifacts (`SPEC*.md`, `docs/SPEC.md`, `spec/*`, `tasks/plan.md`), stop and ask the user how to handle them.
   Run the test suite too. If it is red, stop and report.
3. **Plan if needed.** If `tasks/plan.md` is missing, load `planning-and-task-breakdown` to generate it and record
   `Source spec: <path>` at the top. Reuse an existing plan only when that line matches the selected spec;
   otherwise ask before replacing it.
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
