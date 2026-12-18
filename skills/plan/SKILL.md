---
name: plan
description: Turns a spec into `tasks/plan.md` — ordered tasks with acceptance criteria, sized for the `build` skill. Use when the user asks to plan a specified change, break a spec into tasks, or asks for the steps for scoped work spanning multiple files or sessions. Writes the plan only; never implements.
---

Load `planning-and-task-breakdown` for the decomposition. This skill owns the **output format**; that skill owns the
method. Do not restate its heuristics, and do not write code, tests, or source changes. If it (or any skill this
skill loads) is not installed, say so once and proceed without it; never improvise its content.

The result is consumed by the `build` skill. Read its expectations before writing: unchecked boxes, acceptance criteria
per task, dependency order.

## Plan

1. **Require a spec.** Accept only `SPEC.md`, a root-level `SPEC-<change>.md`, `docs/SPEC.md`, or a file under `spec/`.
   A README does not count. No spec: load `interview-me` to resolve requirements one question at a time, then
   `spec-driven-development` to write it. Do not invent requirements and do not plan from a chat summary alone.
2. **Read read-only.** Existing code, patterns, types, tests, and build/test commands. No edits in this phase.
3. **Decompose** per `planning-and-task-breakdown`, in dependency order.
4. **Flag risk.** Any task touching auth, permissions, payments, destructive migrations, deploys, or secrets is marked
   high risk. Say so in the plan instead of letting `build` hit it mid-flight. Load `doubt-driven-development` for
   high-risk plans.
5. **Write `tasks/plan.md`,** recording `Source spec:` and `Spec hash:` (SHA-256 of the spec file) at the top,
   then present it and stop. On macOS/Linux use `shasum -a 256 <spec>`; on Windows use
   `(Get-FileHash -Algorithm SHA256 <spec>).Hash`.

If `tasks/plan.md` exists, reuse it only when both its `Source spec:` path and `Spec hash:` match the current spec
file (recompute the hash; a legacy plan without a hash counts as stale). Otherwise ask before replacing it.

Do not commit on your own. `build` lands the plan as its own commit before execution. Commit only when the user
explicitly asks, then use the `commit` skill.

## Format

```
Source spec: <path>
Spec hash: <sha256 of the Source spec file>

# <Change title>

- [ ] T1 — <imperative title>
  - Acceptance: <observable outcome a test or command can check>
  - Files: <expected paths>
  - Risk: normal | high — <reason>
```

Example:

```
Source spec: spec/password-reset.md
Spec hash: <sha256 of the Source spec file>

# Password reset

- [ ] T1 — Add reset-token expiry validation
  - Acceptance: Expired tokens return 410 and valid tokens return 200
  - Files: src/auth/reset.ts, src/auth/reset.test.ts
  - Risk: high — authentication and account access
```

Rules:

- One task must be implementable, testable, and verifiable in a single focused session. Split anything larger.
- Acceptance criteria are observable. "Works correctly" is not a criterion.
- Mark tasks with no behavioral surface (docs, config, static content) as `Acceptance: none — no test applies`.
  `build` must not invent a test for them.
- Name shared prerequisites first; note where tasks are independent enough to run in parallel.
- No time estimates, no owner columns, no task counts that pad the list.
- Keep the plan short enough to read in one screen. Prefer 3-7 tasks over 20.
