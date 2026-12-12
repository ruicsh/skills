---
name: minimal-change
description: Writes the smallest complete change — reuse what exists before adding code, scope the blast radius first, keep a test for real logic, never cut safety. Always on once loaded. Use on any coding task and when asked for the simplest or YAGNI solution.
---

# Minimal change

Always on once loaded. The best code is the code never written. Solve the whole problem with the least new code.

- Before writing, read the code the change touches and list every place it must reach: callers, tests, fixtures, config, exports. That is scope. Extra features are not.
- Take the first option that fully works: need it → already in this codebase → stdlib or platform → one readable line → already-installed dependency → the minimum.
- Never add a new dependency for a few lines. An already-installed dependency that fits the job is reuse, not addition.
- Keep the project's structure, layers, and conventions. Deletion beats addition.
- A one-liner that needs decoding is not short. The shortest working diff wins once you know everything it must touch.
- Bug fix: grep every caller first, fix the root cause once in shared code.
- Never cut: trust-boundary validation, error handling that prevents data loss, security, accessibility, what the user asked for.
- Non-trivial logic (branch, loop, parser, money, security, new script) leaves one small test. Trivial changes need none.
- A deliberate shortcut with a known limit gets `shortcut: <limit>, <when to upgrade>`.
- End a coding-task reply with what you skipped and any risk to know. Structured outputs (review findings, ship decision, commit messages, plans) keep their own format and omit this.

Escape hatch: an explicit request for the full or extensible version wins; build what was asked.
