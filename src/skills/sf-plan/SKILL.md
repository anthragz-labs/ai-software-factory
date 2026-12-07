---
name: sf-plan
description: Turn agreed requirements and design into testable tasks and tickets in the configured tracker, with dependencies and traceable links. Use after design is agreed.
---
# /sf-plan — the pieces and their order

If this skill observes concrete current-session friction, follow the shared
[recording guidance](../sf-retro/recording.md). Record and notify once per event, suggest `/sf-retro` at most
once for that event, and do not start it without the user's agreement.

Before planning, resolve the configured requirements record and check `readiness.plan.requirements` using the
[shared tracker protocol](../sf-tracker/SKILL.md). Stop if setup is incomplete, the mapping is missing or
ambiguous, or the current status is not accepted. The repository design document must also be agreed.

For any requirements or ticket record operation, follow the shared
[tracker protocol](../sf-tracker/SKILL.md).

## 1. Plan the work

Write or update `docs/changes/<change>/plan.md` from [template](template.md). This document captures the
breakdown and dependencies; it is not a second progress tracker.

1. **Stories** — thin vertical slices a user or caller could notice, each tied to requirement and AC IDs.
   Anything bigger than about a day gets split.
2. **Tasks and tickets** — under each story, define tasks small enough to finish and verify in one go:
   - what to build or change, and the files it touches
   - the tests that prove it (unit / integration), named by behaviour
   - dependencies on other tasks and tracker records
   - "done when": the command that must pass
   Create or update a ticket for each planned work item in the configured ticket location, using
   [ticket-template.md](ticket-template.md) for repository records or equivalent fields in Jira/GitHub.
   Include acceptance criteria, dependencies, current status and a link to the requirements record. Check for an
   existing ticket before creating one. Show each proposed record and destination; get approval before each
   create or update.
3. **Doc tasks** — include one ticket per affected row in the design's **Doc impact** table. Place each in the story
   whose code makes the doc untrue, so the doc changes in the same PR as the code.
4. **Progress** — store ticket IDs/links in the plan, but do not add checkboxes or maintain task status here.
   Ticket status in the configured location is the only progress record.
5. **Parallel groups** — tasks with no dependency on each other **that touch different files**. Each group can go
   to several `developer` subagents at once. Tasks sharing a file are never in the same group.
6. **Order** — riskiest and most uncertain first. Include final suite, lint, type-check and build tickets where
   applicable.
7. **Traceability** — every AC and every high risk maps to at least one ticket and its test criteria. List gaps
   and fix them.

After approved ticket operations, add their IDs and links to the repository design and requirements records.
Before the design review PR, confirm the design references the selected requirements and ticket records. The
tracker protocol governs capability checks, approvals, failures and status mapping.

Show the human the stories, tickets, dependencies, parallel groups and anything uncertain. When they agree, set
the plan document Status `agreed`. That status is not tracker readiness or team approval.

## 2. Prepare for design review

Do not raise a separate spec PR that acts as approval for the plan. Review the design in a repository PR that
links the selected requirements and tickets. Team-designated reviewers approve those records in their configured
trackers. `/sf-pr` prepares the design-review PR; implementation remains blocked until it is merged and current
record statuses meet the `build` readiness mappings.
