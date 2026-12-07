---
name: sf-review
description: Review a change's branch with parallel reviewer subagents, each looking through one lens (correctness, security, tests, standards, docs fidelity), then merge and rank the findings. Use after /sf-test, or to review any branch or PR.
---
# /sf-review — right, safe, and true to the docs

If this skill observes concrete current-session friction, follow the shared
[recording guidance](../sf-retro/recording.md). Record and notify once per event, suggest `/sf-retro` at most
once for that event, and do not start it without the user's agreement.

For any requirements or ticket record operation, follow the shared
[tracker protocol](../sf-tracker/SKILL.md).

Before reviewing, verify `readiness.review` for the configured requirements and ticket records using the
[tracker protocol](../sf-tracker/SKILL.md). Stop if setup, mappings or current accepted statuses are missing,
ambiguous or unavailable. Confirm the design PR is merged and read ticket progress from the configured ticket
location; do not rely on a plan checklist.

## 1. Scope
Diff of the current branch against the default branch (or the range the human gives). Find the change folder so
reviewers can check the code against the configured requirements record, repository design, plan and ADRs.

## 2. Fan out — in parallel
Start one `reviewer` subagent per lens, all at the same time:

If the `reviewer` worker or delegation is unavailable, report it and ask whether to review the same lenses
sequentially in the main session or stop. Disclose the loss of independent review and do not claim parallel
execution.

| Lens | Looks for |
|---|---|
| Correctness | logic errors, edge cases, error handling, concurrency, resource cleanup |
| Security | input validation, authz, injection, secrets, sensitive data in logs, new dependencies |
| Tests | every AC covered, meaningful assertions, names describe behaviour and match assertions, no skipped/weakened tests |
| Standards | `CONTRIBUTING.md`, `docs/coding-standards.md`, lint rules, naming, simplicity, dead code |
| Docs fidelity | code matches requirements, design and ADRs; every **Doc impact** row actually done; new or renamed terms in `docs/domain.md`; new config keys and integrations in `CONTRIBUTING.md` signposts; nothing in `openwiki/` hand-edited |

Skip a lens only with a reason (e.g. no security surface touched).

## 3. Merge
Combine findings, remove duplicates, rank: **blocker** (must fix), **major** (should fix), **minor**, **nit**.
Each finding: file:line, issue, suggested fix, which lens found it.

## 4. Decide with the human
- Blockers/majors → add as tasks in `plan.md`, back to `/sf-build`.
- The human may accept minors/nits as follow-ups → `plan.md` under **Follow-ups**.
- Nothing blocking → suggest `/sf-pr`.
