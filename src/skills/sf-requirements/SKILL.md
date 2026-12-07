---
name: sf-requirements
description: Interview the human in rounds to define requirements, check code evidence, settle domain terms and prototype to unblock. Write requirements to the configured tracker. Use when starting a change or requirements change.
---
# /sf-requirements — the why and the what

If this skill observes concrete current-session friction, follow the shared
[recording guidance](../sf-retro/recording.md). Record and notify once per event, suggest `/sf-retro` at most
once for that event, and do not start it without the user's agreement.

Goal: a shared, written understanding of **why** this change matters and **what** must be true when it's done.
Implementation choices belong in `/sf-design` — unless one is forced now (see Decisions).

For any requirements or ticket record operation, follow the shared
[tracker protocol](../sf-tracker/SKILL.md).

## 1. Set up
- Read `.ai-software-factory/config.json` and confirm setup is complete. If it is missing, invalid or incomplete,
  stop and offer `/sf-setup`.
- Pick a short kebab-case change name for the repository's design folder.
- Resolve the requirements provider and location from `tracking.requirements`. If a matching record already
  exists, read and update that record; do not create a duplicate.
- For repository tracking, create or update `docs/changes/<change>/requirements.md` from [template](template.md).
  For Jira or GitHub, create or update the configured record using the same requirement fields; do not create a
  duplicate requirements file in the repository.
- Read `docs/domain.md`, `docs/architecture.md` and any recent ADRs touching this area.
- Restate the request in two sentences and confirm it.
- Before each create or update, show the full proposed content and destination and wait for the user's approval.
  Follow the [shared tracker protocol](../sf-tracker/SKILL.md).

## 2. Ask in rounds
Treat the change as a tree of decisions. Each round, ask **only the frontier**: questions whose prerequisites are
already settled. Hold back questions that depend on answers you don't have yet.

Format each round as a numbered list:

> **1. Who can trigger a refund?**
> Context in a sentence or two; options if useful.
> → *Recommended:* only store managers, because …

Phrase each question so that "yes" accepts the recommendation. The human can answer several at once
("1 yes, 2 no — …, 3 yes").

After each round, record the answers in the selected requirements record immediately, then work out the new
frontier.

Lenses to find questions: who exactly (every user type, API clients, jobs)? what's observable, including errors and
empty states? how much/how often? what if it fails halfway? what existing behaviour or data must not break?
how would we test it? Is this the real need, or is there a smaller change — or a way not to build it?

## 3. Look things up, don't ask
Never ask the human what the code can tell you. Send `explorer` subagents for facts (existing behaviour,
callers, data, config, tests) — several at once. Don't wait for them: ask the frontier questions that don't depend
on the lookup now, and hold back only the ones that do.

If a named worker or delegation is unavailable, report it and ask whether to do that work sequentially in the
main session or stop. Apply the same task boundaries and do not claim parallel execution. A prototype still
requires the isolated worktree described in the `prototyper` profile.

## 4. Settle the language as you go
- If the human uses a term that conflicts with `docs/domain.md`, or a vague word where a precise one exists, say so
  and propose the precise term.
- Test relationships between terms with concrete edge cases ("can an Order exist without a Customer?").
- If the human's description of current behaviour contradicts the code, point it out with evidence.
- When a term is settled, add or update its entry in `docs/domain.md` **now**, using the format in
  the installed `sf-define` skill's `SKILL.md` (Status `confirmed`, with name and date).

## 5. Decisions
Distinguish a **constraint** from a **choice**:
- *Constraint* ("we must use Azure Service Bus — org standard") → record it as a requirement. No ADR.
- *Choice* ("Service Bus or SQS?") → offer an ADR **only if all three hold**: it's costly to reverse, a future reader
  would find it surprising without an explanation, and it's a real trade-off between alternatives.
  Draft it in `docs/adr/` from the installed `sf-design` skill's `adr-template.md`, Status `proposed`; the human decides;
  set `accepted` when they agree. Link it from requirements.

## 6. Prototype to unblock
When talk can't settle a question ("what would this look like?", "is it feasible?"), offer a prototype. If agreed,
start a `prototyper` subagent with the exact question, constraints and a time box. Keep probing other branches
meanwhile. Show the human the finding; record it under **Prototypes**.

## 7. Write requirements as a change
Describe what this change **adds, modifies or removes** relative to how the system behaves today, in the
ADDED / MODIFIED / REMOVED sections. For MODIFIED, state the old and the new behaviour.
Acceptance criteria are Given/When/Then, each testable, covering happy path, edge cases and failures. Capture
dependencies, status and traceable links in the selected requirements record. Use the repository template only
when the repository is the configured requirements provider.

## 8. Finish only when nothing is assumed
Stop when the frontier is empty — every branch visited, nothing silently assumed. Then read back a short summary
and ask the human to confirm you share the same understanding. On confirmation, show the proposed status update
and get approval before writing it. A user confirmation does not count as a team's reviewer approval. Report the
record ID/link and its current status, then suggest `/sf-design` only when the configured design readiness
mapping is satisfied.
