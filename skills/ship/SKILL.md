---
name: ship
description: Runs the pre-launch gate — parallel review, security, and test passes, then one go/no-go decision with a rollback plan. Use when the user says "ship", "release", "deploy", or "is this safe to launch", or asks for a pre-launch checklist verdict. Reports a decision; never deploys.
---

Load the `shipping-and-launch` skill. If it is not installed, say so once and apply the merge/decision format below
directly; do not improvise its checklists. That skill owns the pre-launch checklist, rollout stages, error budget,
and rollback method; this skill owns the fan-out, the merge, and the decision format. Do not restate its checklists.

Scope: the paths, branch, diff, or release the user names. If empty, use `git status --porcelain`,
`git diff HEAD`, and untracked file contents (excluding secret, binary, and oversized files — never
read `.env*` or credential files). If those contain no changes, use the most recent commits.

## Phase A — parallel fan-out

Issue all three subagent calls in a single assistant turn so they execute in parallel. Sequential calls defeat the
purpose of this skill. Unless the skip rule (Rules, below) applies — then run locally and say so.

Give every subagent the same scope block verbatim: the paths/branch/diff/release and ref from Scope above, plus the
working directory. Fresh subagents cannot see this session's context; never assume they inferred the scope.

Use named subagents when the harness provides them — `code-reviewer`, `security-auditor`, `test-engineer`.
Otherwise spawn general-purpose subagents and give each the matching instruction:

1. **Review** — load `code-review-and-quality`; four-axis review (correctness, readability, architecture,
   performance). Omit the security axis here — the security subagent owns it; do not duplicate that pass.
2. **Security** — load `security-and-hardening`; vulnerability and threat-model pass: OWASP Top 10, secrets
   handling, auth/authz, dependency CVEs. Standard audit report.
3. **Tests** — no skill load for the audit itself (TDD is an implementation loop, not an audit method); assess
   coverage against these criteria inline: happy path, edge cases, error paths, concurrency. Run the existing
   suite if cheap. Report gaps as findings with file:line; do not write or fix tests during the gate pass.

Subagents cannot spawn subagents, and each returns only its report to this session. If the harness cannot spawn
subagents at all, run the three reviews sequentially and say so in the output.

## Phase B — merge in this session

1. **Code quality** — aggregate Critical/Required findings, resolve duplicates between reviewers.
2. **Security** — promote any Critical/High findings to launch blockers; cross-check for security-relevant
   findings in the other reports.
3. **Performance** — pull the review's performance axis; cross-check Core Web Vitals where applicable.
4. **Accessibility** — keyboard navigation, screen reader support, contrast. Verify directly.
5. **Infrastructure** — env vars, migrations, monitoring, feature flags. Verify directly.
6. **Documentation** — README, ADRs, changelog. Verify directly.

## Phase C — decision and rollback

Produce a single output:

```markdown
## Ship Decision: GO | NO-GO

### Blockers (must fix before ship)
- [source: Critical finding + file:line]

### Recommended fixes (should fix before ship)
- [source: Important finding + file:line]

### Acknowledged risks (shipping anyway)
- [risk + mitigation]

### Rollback plan
- Trigger conditions: [signals that would prompt rollback]
- Procedure: [exact steps]
- Recovery time objective: [target]

### Specialist reports (full)
- [review]
- [security]
- [tests]
```

Example:

```markdown
## Ship Decision: NO-GO

### Blockers (must fix before ship)
- [security: reset tokens remain valid after password change, src/auth/reset.ts:58]

### Recommended fixes (should fix before ship)
- none

### Acknowledged risks (shipping anyway)
- none — decision is NO-GO

### Rollback plan
- Trigger conditions: login failures or reset attempts succeed after password change
- Procedure: revert release commit and restore the previous auth deployment
- Recovery time objective: 10 minutes

### Specialist reports (full)
- review, security, and test reports attached
```

## Rules

1. Phase A runs in parallel where the harness allows — never a subagent calling another subagent.
2. The merge happens here.
3. A rollback plan is mandatory before any GO decision.
4. Any Critical finding defaults to NO-GO unless the user explicitly accepts the risk.
5. Skip the fan-out only when the change touches 2 files or fewer, the diff is under 50 lines, and it touches no
   auth, payments, data access, or config/env. Otherwise default to fan-out.
6. Report the decision. Do not deploy, tag, or push unless the user asks separately.
