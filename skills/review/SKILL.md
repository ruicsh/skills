---
name: review
description: Reviews code changes across correctness, readability, architecture, security, and performance. Use when asked to review a diff or PR without modifying files.
---

Load the `code-review-and-quality` skill. If it is not installed, say so once and apply the five axes below directly; do not improvise its other content.

Review only — do not edit, stage, commit, or otherwise modify files. Report findings and let the user apply fixes.

Scope: the paths or diff the user names. If empty, review staged and unstaged changes plus untracked files (`git status --porcelain`, `git diff HEAD`, and untracked contents — `git diff` alone misses new files).

Read beyond the diff: open the files the change touches, then its callers, tests, config, and exports. A changed signature, field, or return shape can break untouched code that the diff never shows. Flag those breakages even when the broken file is outside the diff.

Cover all five axes:

1. **Correctness** — Matches the spec? Edge cases handled? Tests adequate?
2. **Readability** — Clear names? Straightforward logic? Well organized?
3. **Architecture** — Follows existing patterns? Clean boundaries? Right abstraction level?
4. **Security** — Input validated? Secrets safe? Auth checked? Load `security-and-hardening` for anything nontrivial.
5. **Performance** — Unbounded operations? N+1 queries? Load `performance-optimization` when relevant.

Label each finding Critical / Required / Optional / Nit and cite `file:line`.

Format: one line per finding — `location` — problem — fix. No preamble, no recap, no restating the diff. Group under the axis it belongs to, findings first, summary last only if asked.

Example:

```markdown
### Correctness
- `src/auth/reset.ts:42` — Critical — Expired reset tokens remain accepted — Check expiry before the token lookup succeeds.

### Security
- `src/auth/reset.ts:58` — Required — The reset response reveals whether an account exists — Return a generic response for all account states.
```
