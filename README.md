# skills

Personal agent skills by [ruicsh](https://github.com/ruicsh).

## Install

```bash
npx skills add https://github.com/ruicsh/skills
```

Install a single skill:

```bash
npx skills add https://github.com/ruicsh/skills --skill commit
```

## Skills

| Skill | Description |
| --- | --- |
| [`skill-router`](./skills/skill-router/SKILL.md) | Route a request to the matching skill or workflow. |
| [`plan`](./skills/plan/SKILL.md) | Turn a spec into `tasks/plan.md` — ordered tasks with acceptance criteria, ready for `build`. |
| [`build`](./skills/build/SKILL.md) | Implement a plan task-by-task under TDD, one commit per task. |
| [`commit`](./skills/commit/SKILL.md) | Commit the working tree as logical Conventional Commits. |
| [`review`](./skills/review/SKILL.md) | Review changes across correctness, readability, architecture, security, and performance without editing files. |
| [`ship`](./skills/ship/SKILL.md) | Fan out to review, security, and test passes, then merge them into one go/no-go decision with a rollback plan. |
| [`terse-voice`](./skills/terse-voice/SKILL.md) | Reply style: terse, answer first, every technical fact kept. |
| [`minimal-change`](./skills/minimal-change/SKILL.md) | Write the smallest complete change — reuse first, scope the blast radius, never cut safety. Always on once loaded. |
| [`coding-style`](./skills/coding-style/SKILL.md) | Terse, explicit coding style — destructuring, single-object args, named types, no nested calls, dumb returns. TypeScript/JavaScript primary; other languages take the principles. Always on once loaded. |

Typical order: `skill-router` (pick an entry point) → `plan` → `build` → `review` → `ship` → `commit`.

Skills live in `skills/<name>/SKILL.md`. Group related skills under a category (`skills/<category>/<name>/SKILL.md`) when the set grows.

## Dependencies

`minimal-change` adapts the reuse ladder from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT).

These skills build on skills from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills). Who uses what:

- `plan` — `planning-and-task-breakdown` (always), `spec-driven-development` + `interview-me` (no spec yet), `doubt-driven-development` (high-risk plans)
- `build` — `incremental-implementation` + `test-driven-development` (always), `debugging-and-error-recovery` (red build/test), `doubt-driven-development` (high-risk tasks)
- `review` — `code-review-and-quality` (always), `security-and-hardening` (nontrivial security), `performance-optimization` (performance relevant)
- `ship` — `shipping-and-launch` (always); review and security subagents load `code-review-and-quality` and `security-and-hardening` respectively (the test subagent audits against inline criteria, no skill load)
- `skill-router` — additionally routes to `code-simplification`, `api-and-interface-design`, `frontend-ui-engineering`, `git-workflow-and-versioning`

Install every addyosmani dependency in one command:

```bash
npx skills add addyosmani/agent-skills --skill planning-and-task-breakdown --skill spec-driven-development --skill interview-me --skill doubt-driven-development --skill incremental-implementation --skill test-driven-development --skill debugging-and-error-recovery --skill code-review-and-quality --skill security-and-hardening --skill performance-optimization --skill shipping-and-launch --skill code-simplification --skill api-and-interface-design --skill frontend-ui-engineering --skill git-workflow-and-versioning
```

`impeccable` (used by `skill-router` for UI work) installs separately from [pbakaus/impeccable](https://github.com/pbakaus/impeccable):

```bash
npx skills add pbakaus/impeccable
```

## License

MIT — see [LICENSE](./LICENSE).
