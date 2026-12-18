# skills

Personal agent skills by [ruicsh](https://github.com/ruicsh).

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
| [`coding-style-angular`](./skills/coding-style-angular/SKILL.md) | Personal Angular coding conventions on top of `angular-developer` — standalone components, signals, RxJS, Signal Forms, testing, and feature structure. |
| [`coding-style-react`](./skills/coding-style-react/SKILL.md) | Personal React coding conventions on top of `react-best-practices` — components, hooks, JSX, state/context, testing, and feature structure. |

Typical order: `skill-router` (pick an entry point) → `plan` → `build` → `review` → `ship` → `commit`.

Angular and React overlays: see the `skill-router` rows.

Skills live in `skills/<name>/SKILL.md`. Group related skills under a category (`skills/<category>/<name>/SKILL.md`) when the set grows.

## Install

```bash
npx skills add https://github.com/ruicsh/skills
```

Install a single skill:

```bash
npx skills add https://github.com/ruicsh/skills --skill commit
```

### Always-on skills

Four skills load on every session, not on demand: `skill-router`, `terse-voice`, `minimal-change`, `coding-style`. The `skills` CLI only makes skills discoverable; always-on wiring is manual per harness. Install once, globally, for the harnesses you use (canonical store `~/.agents/skills`):

```bash
npx skills add ruicsh/skills -g -a opencode claude-code github-copilot -y
```

#### Copilot

Symlink each skill as an instruction file (Copilot does not resolve `@` imports in home-level `copilot-instructions.md`, so `*.instructions.md` symlinks are the mechanism):

```bash
COPILOT_INSTRUCTIONS="${COPILOT_HOME:-$HOME/.config/copilot}/instructions"
mkdir -p "$COPILOT_INSTRUCTIONS"
for s in skill-router terse-voice minimal-change coding-style; do
  ln -sfn ~/.agents/skills/$s/SKILL.md "$COPILOT_INSTRUCTIONS/$s.instructions.md"
done
copilot instruction list  # verify all four are listed
```

#### OpenCode

Add the four skill files to the `instructions` array in `opencode.json`:

```jsonc
"instructions": [
  "~/.agents/skills/skill-router/SKILL.md",
  "~/.agents/skills/terse-voice/SKILL.md",
  "~/.agents/skills/minimal-change/SKILL.md",
  "~/.agents/skills/coding-style/SKILL.md"
]
```

#### Claude

Add `@` imports for the four skill files to `CLAUDE.md`:

```markdown
@~/.agents/skills/skill-router/SKILL.md
@~/.agents/skills/terse-voice/SKILL.md
@~/.agents/skills/minimal-change/SKILL.md
@~/.agents/skills/coding-style/SKILL.md
```

## Dependencies

`minimal-change` adapts the reuse ladder from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT).

Angular's official skill is installed with:

```bash
npx skills add https://github.com/angular/skills --skill angular-developer
```

React's standard skill is installed with:

```bash
npx skills add vercel-labs/agent-skills@react-best-practices
```

These skills build on skills from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills). Who uses what:

- `plan` — `planning-and-task-breakdown` (always), `spec-driven-development` + `interview-me` (no spec yet), `doubt-driven-development` (high-risk plans)
- `build` — `incremental-implementation` + `test-driven-development` (always), `debugging-and-error-recovery` (red build/test), `doubt-driven-development` (high-risk tasks)
- `review` — `code-review-and-quality` (always), `security-and-hardening` (nontrivial security), `performance-optimization` (performance relevant)
- `ship` — `shipping-and-launch` (always); review and security subagents load `code-review-and-quality` and `security-and-hardening` respectively (the test subagent audits against inline criteria, no skill load)
- `coding-style-angular` — `angular-developer` (always)
- `coding-style-react` — `react-best-practices` (always)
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
