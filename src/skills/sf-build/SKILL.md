---
name: sf-build
description: Implement planned work test-first, using configured ticket status for progress and updating living docs with the change. Use after the design PR is merged and build readiness is confirmed.
---
# /sf-build — make it, test-first

If this skill observes concrete current-session friction, follow the shared
[recording guidance](../sf-retro/recording.md). Record and notify once per event, suggest `/sf-retro` at most
once for that event, and do not start it without the user's agreement.

For any requirements or ticket record operation, follow the shared
[tracker protocol](../sf-tracker/SKILL.md).

## Gate
- Read `.ai-software-factory/config.json` and verify `readiness.build` for both requirements and tickets using the
  [tracker protocol](../sf-tracker/SKILL.md). Stop on incomplete setup, missing/ambiguous mappings, unavailable
  status reads, or any unaccepted value.
- Confirm the repository design PR is merged. Accepted tracker statuses do not substitute for the design review.
  If it is open or its state cannot be verified, stop and report that blocker.
- The repository `design.md` and `plan.md` must have Status `agreed`. These document statuses do not substitute
  for tracker readiness or the merged design PR.

## Before starting
- Create or switch to `feature/<change>` from the up-to-date default branch.
- Read `CONTRIBUTING.md`, `docs/coding-standards.md`, `docs/domain.md` and the lint config. If the standards docs
  don't exist, tell the human and offer `/sf-docs` first; otherwise follow the code's existing conventions.
- Run the existing test suite once and note the baseline (what already fails, if anything).

## Loop
Select the next ticket whose dependencies are complete and whose current tracker status is accepted for build.
Use ticket records as the only source of task progress; do not check off tasks in `plan.md`.
- **One task:** start one `developer` subagent (or `doc-writer` for a doc task).
- **A parallel group:** start one subagent per task **at the same time**. Only tasks in the same parallel group,
  touching different files, may run together.

Brief each subagent with: the task text, the requirement/AC IDs, the relevant part of `design.md`, the standards
to follow, and the exact "done when" command.

If the named worker or delegation is unavailable, report it and ask whether to carry out the same tasks
sequentially in the main session or stop. Do not claim parallel execution or relax the gate or testing rules.

When they report back:
1. Check each report: tests written first and seen failing, then passing; relevant suite run.
2. Run the full suite yourself once per batch — parallel work can conflict.
3. If a ticket status needs to change to start or complete work, show the proposed status and destination and
   get explicit approval before updating it. Verify and report the resulting status and link. Do not tick tasks
   in `plan.md`.
4. If a subagent reports a blocker, a plan change, or a deviation from design: **stop** and explain it to the human.
   If requirements or design must change, update those docs first (change-log line), then adjust the plan. Those
   doc changes go in this branch, so the code PR shows them.

## Keep docs true
- Doc-impact tasks are part of the plan — do them, don't defer them.
- If implementation reveals something no doc says (an edge case, a constraint, a new config key, a renamed term),
  update the right doc now: `docs/domain.md`, `docs/architecture.md`, `CONTRIBUTING.md`, or the change's own docs.
- Never edit `openwiki/`; it regenerates.

## Finish
All planned work is complete, the required ticket updates are approved and recorded, and final checks pass →
suggest `/sf-test`.
