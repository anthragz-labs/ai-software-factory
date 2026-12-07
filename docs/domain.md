# Domain language

Plain-language meanings of the business terms, acronyms and jargon used in this repo.
Maintained with `/sf-define`. Entries are in alphabetical order; only Status and Description are required.
`inferred` entries are educated guesses from the code — treat them with care until someone confirms them.

### Friction event
**Status:** confirmed (user, 2026-12-07)
**Description:** A specific, observable problem during an AI-assisted work session that slows or blocks progress,
such as a failed operation or repeated correction. Ordinary clarification or disagreement alone is not friction.
**Business:** Lets the factory preserve concise evidence for later review without monitoring an entire conversation.
**Related:** Retro tracker item, Retrospective finding

### Readiness mapping
**Status:** confirmed (user, 2026-12-07)
**Description:** A project setting that names the tracker field and accepted values required for a particular
workflow stage.
**Business:** Determines whether work may proceed based on the current state of the linked records, not a
universal meaning of a label such as “approved.”
**Related:** Requirements record, Ticket

### Requirements record
**Status:** confirmed (user, 2026-12-07)
**Description:** The selected repository, Jira or GitHub record that contains the agreed needs and acceptance
criteria for a change.
**Business:** Provides the shared statement of what a change must achieve.
**Related:** Ticket, Readiness mapping

### Retro tracker item
**Status:** confirmed (user, 2026-12-07)
**Description:** A concise, redacted note about one observed friction event, with a session reference when
available, saved in the user's global Markdown tracker for later review.
**Business:** Preserves a minimal reminder without storing a full transcript; it is not an approved improvement.
**Related:** Friction event, Retrospective finding

### Retrospective finding
**Status:** confirmed (user, 2026-12-07)
**Description:** An evidence-backed proposal for improving how work is done. It includes a suggested action, the
global or repository scope where it belongs, and the reason for that scope.
**Business:** Turns observed friction into a reviewable improvement; it is not itself the friction event.
**Related:** Friction event, Retro tracker item

### Ticket
**Status:** confirmed (user, 2026-12-07)
**Description:** A work item in the selected tracker, with implementation details, dependencies and progress
status.
**Business:** Connects planned work to requirements and is the single source of implementation progress.
**Related:** Requirements record, Readiness mapping
