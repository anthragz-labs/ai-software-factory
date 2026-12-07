# <Change name> — Plan

**Status:** draft | agreed | done
**Design PR:** <link when available>
**Code branch:** feature/<change>
**Requirements:** <configured record ID/link or repository path> · **Design:** design.md
**Tickets:** <configured ticket location and record links>

Ticket statuses live only in the configured ticket location. Do not add a separate progress checklist here.

## Stories
### S1 — <thin vertical slice> (R1, AC1, AC2)
- **T1** <task>
  - Files:
  - Tests first: `<behaviour_under_condition>` (unit)
  - Ticket: <ID/link>
  - Depends on: <task IDs or ticket links>
  - Done when: `<command>` passes
- **T2** Update `docs/architecture.md`: <what> (doc impact)
  - Ticket: <ID/link>

### S2 — …

### Final
- **Tn** Full test suite, lint, type-check, build all pass
  - Ticket: <ID/link>

## Parallel groups
| Group | Tasks | Why safe to run together |
|---|---|---|
| G1 | T1, T3 | no shared files, no dependency |

## Traceability
| AC / risk | Task(s) |
|---|---|

## Test coverage
<!-- Filled in by /sf-test. -->

## Follow-ups
<!-- Accepted review findings and ideas for later. -->

## Change log
- YYYY-MM-DD — created
