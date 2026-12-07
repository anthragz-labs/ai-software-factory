---
name: sf-define
description: Maintain docs/domain.md, the repo's plain-language dictionary of business terms and jargon. Explain a term ("what is IPP?"), harvest unexplained terms from the codebase, or check the dictionary for drift. Use whenever a term, acronym or abbreviation is unclear, or when adopting a repo.
---
# /sf-define — what does this term mean?

If this skill observes concrete current-session friction, follow the shared
[recording guidance](../sf-retro/recording.md). Record and notify once per event, suggest `/sf-retro` at most
once for that event, and do not start it without the user's agreement.

`docs/domain.md` explains the language of **this** repo in plain words: what a term means, how it matters to the
business, and how it relates to other terms. It is not a design doc, a spec or a process description.
Create it from [template](template.md) the first time a term is settled.

If the `explorer` worker or delegation is unavailable, report it and ask whether to investigate sequentially in
the main session or stop. Do not claim parallel execution.

## Entry format

```
### IPP — In-Person Payment
**Status:** confirmed (Anthony, 2026-11-19)
**Description:** A card payment taken face to face at a terminal, not online.
**Business:** Most of our retail revenue; used by store staff.
**Aliases:** `Ipp` (code), "terminal payment" (UI)
**Not:** POS payment — that's the till integration, a different flow.
**Related:** Payment, Terminal, Settlement
```

- **Required:** Status, Description. Everything else only when there's something worth saying.
- **Status:** `confirmed (<name>, <date>)` or `inferred — needs confirming`. Never present a guess as confirmed.
- **Aliases:** other names for the same thing, with where they're used in brackets. Include a code name only when
  the code calls it something different from the business.
- **Not:** a similar-looking term that means something else here.
- **Related:** other entries this one connects to.
- Entries in alphabetical order. Plain words — explain it as you would to a new joiner.

## Explain a term
1. Look it up in `docs/domain.md`. If it's there and confirmed, answer from it.
2. Otherwise send `explorer` subagents to find how the code uses it (names, comments, config, UI text, tests) and
   check `openwiki/` and other docs.
3. Draft an entry marked `inferred — needs confirming`, show the evidence, and ask the human to confirm or correct
   it. On confirmation, set Status `confirmed (<name>, <date>)`.

## Harvest
For a repo you're adopting, or one with many unexplained terms:
1. Send `explorer` subagents in parallel across the main areas of the code to list recurring business words,
   acronyms and abbreviations in names, config keys, comments and UI text.
2. Drop those already in `docs/domain.md` and generic programming words.
3. Rank by how widely each appears; show the human the top batch with a drafted meaning for each.
4. Confirm in rounds — numbered, with the drafted meaning as the recommendation so "yes" accepts it.
   Write confirmed entries as you go; leave unconfirmed ones `inferred`.

## Check for drift
Report, then fix with the human:
- two terms for the same thing (Client / Customer), or one term with two meanings
- terms the code now uses differently from their entry
- aliases that no longer appear anywhere
- entries still `inferred`
