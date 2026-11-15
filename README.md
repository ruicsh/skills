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
| [`commit`](./commit/SKILL.md) | Commit the working tree as logical Conventional Commits. |
| [`review`](./review/SKILL.md) | Review changes across correctness, readability, architecture, security, and performance without editing files. |

## Dependencies

`review` builds on skills from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills):

- [`code-review-and-quality`](https://github.com/addyosmani/agent-skills) — always loaded by `review`
- [`security-and-hardening`](https://github.com/addyosmani/agent-skills) — loaded for nontrivial security review
- [`performance-optimization`](https://github.com/addyosmani/agent-skills) — loaded when performance is relevant

Install them alongside this bundle:

```bash
npx skills add addyosmani/agent-skills --skill code-review-and-quality --skill security-and-hardening --skill performance-optimization
```

## License

MIT — see [LICENSE](./LICENSE).
