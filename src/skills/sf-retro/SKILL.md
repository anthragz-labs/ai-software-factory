---
name: sf-retro
description: Review accessible current-session history and outstanding global friction items, then process supported findings one at a time with user approval.
---
# /sf-retro — learn from friction

For automatic recording of observable current-session friction, follow
[recording guidance](recording.md). Recording an item does not start this retrospective; run it only when the
user explicitly agrees.

## 1. Establish the available evidence

- Use the current conversation by default. Read other sessions only when the user explicitly selects them.
- Read outstanding entries from `~/.ai-software-factory/retro.md`, resolved in the active user's home. Windows
  and WSL may have separate files; there is no path override.
- Say which conversation history and tracker were accessible. Do not claim complete history if context is
  summarized, missing or unavailable.
- If the tracker cannot be read, report that failure and continue only with accessible conversation evidence.
  Do not silently use another location.

## 2. Present supported findings

Deduplicate evidence from the selected sources and show a table with one row per supported finding:

| Item | Specific evidence | Proposed action | Scope | Why this scope |
|---|---|---|---|---|

Use only observed facts; redact secrets and omit full transcripts. Keep evidence concise and link a session or
tracker item when available. Scope must be global or repository-local, with a reason that matches the proposed
target. Do not invent findings to fill the table.

If the accessible history and tracker contain no supported findings, say so and make no changes. If either
source is unavailable, state that limitation instead of presenting an incomplete review as exhaustive.

## 3. Process one item at a time

For the selected finding, offer to apply the proposed action, choose an alternative, defer it, or ignore it. Do
not batch actions or proceed to another finding until the current item has a confirmed disposition.

Before any improvement or external sharing:

1. Show the complete proposed change or shared content and its destination.
2. Ask for explicit approval of that specific action. A request to review the finding is not approval to edit or
   share.
3. Perform only the approved action, then verify and report the result. If it fails, report the failure without
   claiming success.

Before updating the retro tracker, show the item's proposed disposition and the target
`~/.ai-software-factory/retro.md` entry, and get approval. Record `applied`, `deferred` or `ignored` only after
the corresponding choice is confirmed. If the tracker write fails, report that the disposition was not saved.
Do not silently switch locations or retry by creating another tracker.

After each confirmed disposition, return to the remaining findings and ask which one to handle next. Never apply
an unselected suggestion or change global or repository guidance without approval.
