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
| [`coding-style`](./skills/coding-style/SKILL.md) | Terse, explicit coding style in any language — destructuring, single-object args, named types, no nested calls, dumb returns. TypeScript examples where language-specific. Always on once loaded. |

Typical order: `skill-router` (pick an entry point) → `plan` → `build` → `review` → `ship` → `commit`.

Skills live in `skills/<name>/SKILL.md`. Group related skills under a category (`skills/<category>/<name>/SKILL.md`) when the set grows.

## Dependencies

`minimal-change` adapts the reuse ladder from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT).

`plan` builds on skills from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills):

- [`planning-and-task-breakdown`](https://github.com/addyosmani/agent-skills) — always loaded by `plan`
- [`spec-driven-development`](https://github.com/addyosmani/agent-skills) — loaded when no spec exists yet
- [`interview-me`](https://github.com/addyosmani/agent-skills) — loaded when requirements are ambiguous
- [`doubt-driven-development`](https://github.com/addyosmani/agent-skills) — loaded for high-risk plans

`build` builds on skills from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills):

- [`plan`](./skills/plan/SKILL.md) — loaded when `tasks/plan.md` is missing or stale
- [`incremental-implementation`](https://github.com/addyosmani/agent-skills) — always loaded by `build`
- [`test-driven-development`](https://github.com/addyosmani/agent-skills) — always loaded by `build`
- [`debugging-and-error-recovery`](https://github.com/addyosmani/agent-skills) — loaded when a test or build will not go green
- [`doubt-driven-development`](https://github.com/addyosmani/agent-skills) — loaded before high-risk or irreversible tasks

`review` builds on skills from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills):

- [`code-review-and-quality`](https://github.com/addyosmani/agent-skills) — always loaded by `review`
- [`security-and-hardening`](https://github.com/addyosmani/agent-skills) — loaded for nontrivial security review
- [`performance-optimization`](https://github.com/addyosmani/agent-skills) — loaded when performance is relevant

`ship` builds on skills from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills):

- [`shipping-and-launch`](https://github.com/addyosmani/agent-skills) — always loaded by `ship`
- [`code-review-and-quality`](https://github.com/addyosmani/agent-skills) — given to the review subagent
- [`security-and-hardening`](https://github.com/addyosmani/agent-skills) — given to the security subagent
- [`test-driven-development`](https://github.com/addyosmani/agent-skills) — given to the test subagent

Install them alongside this bundle:

```bash
npx skills add addyosmani/agent-skills --skill planning-and-task-breakdown --skill spec-driven-development --skill interview-me --skill incremental-implementation --skill test-driven-development --skill debugging-and-error-recovery --skill doubt-driven-development
```

Install the review dependencies:

```bash
npx skills add addyosmani/agent-skills --skill code-review-and-quality --skill security-and-hardening --skill performance-optimization
```

Install the ship dependencies:

```bash
npx skills add addyosmani/agent-skills --skill shipping-and-launch --skill code-review-and-quality --skill security-and-hardening --skill test-driven-development
```

## License

MIT — see [LICENSE](./LICENSE).
