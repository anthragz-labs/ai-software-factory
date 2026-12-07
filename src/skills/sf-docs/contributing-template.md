# Contributing / developer guide

## Setup
<!-- Prerequisites, install, services needed locally (DB, containers), how to run. -->

## Workflow
1. `/sf-requirements` → requirements in the configured tracker
2. `/sf-design` → `design.md` + ADRs in `docs/adr/`
3. `/sf-plan` → `plan.md` and linked tickets, then a **design-review PR**
4. After that PR merges and configured records are ready: `/sf-build` on `feature/<change>`, then `/sf-test`,
   `/sf-review` and a code PR

Docs first, then code. Business terms: `docs/domain.md`. System shape: `docs/architecture.md`.
Code-level detail: `openwiki/` (generated — don't edit).

## Signposts

### Configuration
Sources, highest precedence first:
| # | Source | Example | Notes |
|---|---|---|---|
| 1 | Environment variables | | |
| 2 | Profile-specific file | `application-<profile>.properties` | |
| 3 | Base file | `application.properties` | |
| — | Secrets | | where they come from |

| Environment | Profile | Notable overrides |
|---|---|---|

### Code map
| Capability | Entry points | Folders |
|---|---|---|

### Integrations
| System | Client code | Config keys | Notes |
|---|---|---|---|

## Branches and commits
- Design review: `design/<change>` · Code: `feature/<change>` · Fixes: `fix/<short-name>`
- Commits: <convention, e.g. Conventional Commits>

## Testing
| What | Command |
|---|---|
| All unit tests | |
| Integration tests | |
| One test | |
| Coverage | |

- Unit tests live in … and are named by behaviour.
- Integration tests live in … and need …

## Quality checks
| Check | Command |
|---|---|
| Lint | |
| Format | |
| Type-check | |
| Build | |

## ADRs
Copy `adr-template.md` from the installed `sf-design` skill, take the next number, Status `proposed`; set `accepted` when agreed.
Never edit an accepted ADR — write a new one that supersedes it.
