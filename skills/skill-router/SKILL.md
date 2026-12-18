---
name: skill-router
description: Routes a request to the matching skill. Use at the start of a task, when the work changes shape, or when asked which skill or workflow applies. Use when requirements are unclear, when a change crosses planning, implementation, review, or release stages, or when you need to decide between similar skills.
---

# Skill router

Pick one entry per task. Load the skill with the `skill` tool. Re-route when the task changes shape.

| Intent | Skills |
| --- | --- |
| Feature / new functionality | `spec-driven-development`, then `plan`, then `build` (single-task; `build` loads `incremental-implementation` + `test-driven-development`) |
| Angular overlay | `angular-developer`, then `coding-style-angular` (plus `coding-style` and `minimal-change`), beside the intent entry — never in place of it |
| React overlay | `react-best-practices`, then `coding-style-react` (plus `coding-style` and `minimal-change`), beside the intent entry — never in place of it |
| Planning / task breakdown | `plan` (writes `tasks/plan.md`; delegates method to `planning-and-task-breakdown`) |
| Execute an existing plan or spec | `build` |
| Bug, failing test, unexpected behavior | `debugging-and-error-recovery` |
| Code review | `review` (wraps `code-review-and-quality`) |
| Refactor / simplify | `code-simplification` |
| API or interface design | `api-and-interface-design` |
| UI work | `impeccable`, then `frontend-ui-engineering` |
| Security-sensitive change | `security-and-hardening` |
| Performance issue | `performance-optimization` |
| Release / deploy | `ship` (fan-out, then go/no-go + rollback). `shipping-and-launch` holds the checklist alone. |
| Requirements gathering | `interview-me` |
| Unfamiliar codebase or high-stakes change | `doubt-driven-development` |
| Commit / split a working tree | `commit` |
| Branch / versioning / changelog | `git-workflow-and-versioning` |

## Rules

- Load every skill a row names when the row applies, in the order shown (subject to the loading budget below).
- Two rows can apply at once. Load both, but not overlapping reviewers in one pass — `ship` already fans out to a review subagent, so skip a separate `review` alongside it.
- Prefer the specific skill over the generic one. The router picks the entry point, not the whole plan.
- Do not load a skill that cannot change the current step's behavior.
- Companions, not entries: load `minimal-change` + `coding-style` beside the entry skill on coding, build, and
  review tasks. Load `terse-voice` only when the user asks for terse style; once loaded it stays loaded.
- Precedence: the entry skill's structured output (review findings, ship decision, commit message, plan format)
  wins over companion closers and phase lines (e.g. `minimal-change`'s skipped/risk ending, `terse-voice` phase
  lines are omitted inside those formats). Safety rules (`minimal-change` never-cut-safety, boundary validation)
  win over brevity and style. Project lint/config wins over `coding-style` (its escape hatch).
- Missing skill: if a named skill is not installed, say so once, load the rest of the row, and proceed without it.
  Never improvise a missing skill's content.
- Loading budget: entry + companions + at most two more domain skills at a time. If a third applies, sequence it
  — load it at the next phase or re-route — instead of stacking all. Subagent contexts (`ship` fan-out) are
  separate budgets; each subagent loads only its own skill.
