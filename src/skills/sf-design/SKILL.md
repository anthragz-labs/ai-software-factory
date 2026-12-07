---
name: sf-design
description: Work out how to implement agreed requirements in the existing codebase — talk options through with the human, ratify significant decisions as ADRs, record risks, and list which living docs the change affects. Writes docs/changes/<change>/design.md. Use after requirements are agreed, or when a design decision needs revisiting.
---
# /sf-design — the how

If this skill observes concrete current-session friction, follow the shared
[recording guidance](../sf-retro/recording.md). Record and notify once per event, suggest `/sf-retro` at most
once for that event, and do not start it without the user's agreement.

Before drafting a design, resolve the configured requirements record and check
`readiness.design.requirements` using the [shared tracker protocol](../sf-tracker/SKILL.md). Stop if setup is
incomplete, the mapping is missing or ambiguous, or the current record status is not accepted. Do not infer
readiness from an external content change.

For any requirements or ticket record operation, follow the shared
[tracker protocol](../sf-tracker/SKILL.md).

If a named worker or delegation is unavailable, report it and ask whether to do that work sequentially in the
main session or stop. Apply the same task boundaries and do not claim parallel execution.

## 1. Understand the ground
Read the current requirements record from its configured location. Keep the design in
`docs/changes/<change>/design.md` in the repository. Read `docs/architecture.md`, `docs/domain.md`, relevant
ADRs and `openwiki/` pages for the area. Then send
`explorer` subagents **in parallel**, one question each, for example:
- Where does this behaviour live today? Entry points, callers and callees two levels each way.
- What patterns does the codebase already use for similar things (prior art)?
- What depends on the code we'd touch: public APIs, data, config (all sources and profiles), other services?
- What tests exist here and how are they run?

## 2. Talk it through — in rounds
Ask in rounds over the frontier, numbered, each with a recommended answer, exactly as `/sf-requirements` does.
- Present 2–3 viable approaches with one-line trade-offs and recommend one. Always include the smallest change
  that satisfies the requirements.
- Map each approach to the requirement IDs it satisfies.
- If an approach is uncertain, offer a `prototyper` spike before deciding.
- Keep using and settling terms in `docs/domain.md` as in `/sf-requirements`.

## 3. Ratify decisions
Offer an ADR **only if all three hold**: costly to reverse, surprising to a future reader without explanation, and a
real trade-off between alternatives. Draft it in `docs/adr/` from [adr-template.md](adr-template.md)
(next number, Status `proposed`); set `accepted` only when the human agrees. Smaller decisions go in the design
doc's decision table.

## 4. Doc impact
Decide which **living docs** this change will make untrue, and what each needs to say afterwards:
- `docs/domain.md` — new or changed terms
- `docs/architecture.md` — new components, integrations, deployment changes
- `CONTRIBUTING.md` — setup steps, config sources, code map, integration signposts
- `README.md`, `docs/coding-standards.md` — if affected

Write "none" when nothing changes — that's the common case. `/sf-plan` turns each entry into a task.

## 5. Write the design doc
Create or update `docs/changes/<change>/design.md` from [template](template.md). Link ADRs; don't repeat them.
Link the selected requirements record. Add ticket IDs and links when `/sf-plan` creates or confirms them; ensure
the repository design references both record types before the design PR is reviewed. Do not change external
record statuses as part of drafting the design.
If design shows a requirement is wrong or infeasible, tell the human — requirement changes need their agreement —
then update the selected requirements record first, with the approval required by the tracker protocol. Do not
create a local duplicate when requirements are tracked externally.

## 6. Finish
Summarise: approach, linked records, ADRs, top risks and doc impact. When the human agrees, set the repository
design document Status `agreed`, add a change-log line and suggest `/sf-plan`. This agreement is not a substitute
for team review or approval of the linked tracker records.
