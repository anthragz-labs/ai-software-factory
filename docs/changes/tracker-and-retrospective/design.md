# Tracker and retrospective — Design

**Status:** agreed
**Requirements:** [requirements.md](requirements.md)
**ADRs:** none yet

## Approach

Extend the existing Markdown skills and installation guidance without introducing a runtime.
Offer global or project installation from a specified trusted source, followed by project-level `/sf-setup`.
Prefer MCP integrations for Jira and GitHub, with explicit host-tool or CLI fallback when available.
Use configured status mappings to gate workflow stages and a repository PR to review the design.
The design PR must be merged before implementation; build, test, review and code-PR stages check the configured
current record statuses. Ticket status is the sole source of implementation progress. Include the archived change
folder in the code PR so it becomes historical when implementation merges, without moving external tracker records.
Add `/sf-retro` and record concise observable current-session friction in a global tracker; the user reviews
and chooses improvements one at a time. Disclose host and concurrent-write limitations.

## Options considered

| Option | Trade-off | Chosen? |
|---|---|---|
| MCP-first integrations used by existing skills | Fits the current kit and user preference; available capabilities vary by host and server. | Yes |
| Dedicated tracker adapter program | More control over consistent behaviour; adds a runtime and maintenance burden. | Not chosen |
| Manual-only tracker workflow | Smallest footprint, but does not satisfy the agreed record operations. | No |

## Components and contracts

| Component / area | Change | Requirements |
|---|---|---|
| Installation and configuration | Independent requirements and ticket location choices. | R1, R10, R19 |
| Installation entry point and `/sf-setup` | Offer global or project installation, then guide project configuration. | R23, R24 |
| Tracker integrations and workflow skills | Create, read, update, check status and link selected records; handle failures. | R7–R10, R13–R15, R17–R19 |
| Design and PR workflow | Review repository design with approved linked records; archive design after implementation. | R8, R12–R14, R18 |
| `/sf-retro` and session friction recording | Record minimal global items and offer evidence-backed, individually approved improvements. | R2–R6, R11, R16, R20–R22 |

### API / interface changes

If an MCP operation is unavailable, offer an available authenticated host tool or CLI explicitly. If no
appropriate tool is available, stop the affected operation and offer a user-selected tracking alternative.
The host or participating skills record observable friction; no background monitoring is assumed. Disclose
capture gaps and allow on-demand review of accessible current-session history.
Configure which statuses, labels or project fields permit each workflow stage; use repository-document defaults.
If a mapping is missing or ambiguous, stop and ask instead of assuming approval.
Natural-language installation must work as a bootstrap instruction using a specified trusted source; it cannot
assume an uninstalled `/sf-setup` is already available. Ask for the host and global or project scope, review
existing-file conflicts and prompt the user to run `/sf-setup` after installation. Use host-supported locations
and disclose unavailable agent or instruction support rather than claim universal compatibility. Treat Windows
and WSL global installations as separate: installing in one does not establish availability in the other.
Verify discovery in each intended environment; project-installed files may be shared if both open the same repo.

For each tracker operation, resolve the configured requirements or ticket location and check tool capabilities.
Ask before any record create or update, including repository documents; surface permission errors and failed
writes. If an MCP operation is unavailable, offer a suitable authenticated host tool or CLI explicitly and wait
for the user's choice. Each workflow stage checks the relevant configured readiness mapping before proceeding.
The design PR links the selected requirements and tickets; it must be merged before implementation begins.
Build, test, review and code-PR stages read current statuses from the selected records and stop with the blocking
status when a mapping is not satisfied. Status updates for progress require user approval and are written to the
ticket location. Planning may retain a repository task breakdown, but task progress lives only in the selected
ticket location, not in a second plan checklist. As the final documentation change for the implementation, move
the completed change folder under `docs/changes/archive/YYYY-MM-DD-<change>/` in the code PR; leave external
records in their configured trackers and do not rewrite the archived design as a living architecture guide.

Participating SDLC stages link to shared friction-recording instructions. When a stage observes concrete current-
session friction, store one concise, redacted item and notify the user; offer `/sf-retro` no more than once for
that event, without repeated interruptions. Do not start the retrospective without the user's agreement.
`/sf-retro` presents outstanding supported findings in a table with evidence, scope, rationale and suggested
action; it processes one chosen item at a time. It changes improvement targets only after approval and records
the chosen disposition. If history or the tracker is unavailable, disclose the limitation instead of claiming
complete coverage or a successful write.

### Data changes (schema, migrations, existing data)

The global retro tracker is a user-level Markdown file outside the repository. Record minimal evidence,
available session references and item status; omit secrets and full transcripts. `/sf-retro` updates status as
items are processed. Use `~/.ai-software-factory/retro.md`, resolved in the host's current user home, with no
override. Windows and WSL homes may therefore have separate trackers. Report write failures. The kit remains
runtime-free and warns that concurrent writes are not guaranteed safe.
Existing tracker records must not be migrated silently.

### Configuration (every source and environment affected)

Remember the independently chosen tracking locations in `.ai-software-factory/config.json` so skills can find
them across sessions without tying the filename to a particular harness. Credentials remain in the MCP server or
host tool, not in the repository. `/sf-setup` prompts for each project's providers, locations and stage readiness
mappings, defaulting both providers to repository documents.
The configuration contract is specified in [docs/configuration.md](../../configuration.md), with a JSON Schema
and an incomplete repository-documents template bundled alongside the `sf-setup` skill so both project and
global installations can use them. Each tracker location uses a provider-specific key; readiness maps `design`,
`plan`, `build`, `test`, `review` and `pr` to the required requirements and ticket indicator/value pairs.
`setup_complete` remains false until the required mappings have been explicitly supplied. Missing mappings or
case-insensitive duplicate accepted values block readiness. These checks define the instruction contract; they
do not add a runtime validator.
Configure stage readiness mappings
for the chosen systems; Jira statuses and GitHub labels or project fields can differ between projects. A neutral
path does not itself guarantee that another harness discovers these skills or supports their tools.

## Decisions

| Decision | Why | ADR |
|---|---|---|
| Prefer MCP integrations. | User preference; works with the existing skill-oriented kit when a suitable server is available. | None |
| Offer host tools or CLI as explicit MCP fallbacks. | Avoid silent switching and preserve a route when MCP capabilities are missing. | None |
| Keep non-secret tracking choices in `.ai-software-factory/config.json`. | The project retains shared choices across sessions without using a host-specific path or storing credentials. | None |
| Gate each step on current record status rather than a baseline. | External edits are intentional; the factory need only check readiness. | None |
| Configure readiness mappings per project and stage. | Tracker workflows vary; missing or ambiguous mappings must not imply approval. | None |
| Name the retrospective `/sf-retro`. | Follows the factory's existing skill names. | None |
| Automatically record minimal current-session friction globally. | Preserve outstanding items for later review while avoiding full transcript storage. | None |
| Capture friction only when observable by participating skills or the host. | Skills alone cannot guarantee background monitoring; disclose gaps and allow on-demand review. | None |
| Keep one retro tracker per user home, without an override. | Simpler global storage; Windows and WSL homes may have separate trackers. | None |
| Keep retro recording runtime-free. | Avoid a new helper and runtime prerequisite; warn that concurrent updates are not guaranteed safe. | None |
| Recommend a global install and offer project install as an alternative. | Global availability is preferred; tracking choices remain per project. | None |
| Keep Windows and WSL global installations separate. | Their user homes and host discovery are distinct; verify availability in each intended environment. | None |
| Add `/sf-setup`. | Installation makes skills available; setup runs separately in each project to guide its tracking choices. | None |

## Risks

| ID | Risk (cause → consequence) | L | I | Score | Mitigation | Verified by |
|---|---|---|---|---|---|---|
| K1 | Hosts or MCP servers lack required capabilities → work cannot proceed. | 3 | 3 | 9 | Detect capabilities, report failures and offer an explicit alternative. | Pending |
| K2 | Global friction records contain sensitive material → unintended local disclosure. | 2 | 3 | 6 | Minimize recorded content and omit secrets and full transcripts. | Retro privacy scenarios |
| K3 | Linked record content changes without a status change → the factory does not detect revised scope. | 2 | 3 | 6 | Treat external updates as intentional; reviewers own status and scope governance. | Status-check scenarios |
| K4 | Hosts cannot automatically run skills during conversations → friction is missed. | 3 | 2 | 6 | State host limitations and determine a feasible recording trigger. | Pending |
| K5 | Multiple sessions write the global retro file concurrently → entries may be lost. | 2 | 2 | 4 | Warn users that concurrent writes are not guaranteed safe; avoid concurrent updates. | Pending |
| K6 | Hosts differ in global skill, agent and instruction discovery → an installation may be incomplete. | 2 | 3 | 6 | Use documented host-specific locations and verify each installed component; report unsupported cases. | Host smoke tests |

## Test strategy

Add focused automated checks and mocked integration tests for the agreed behaviour, plus host-specific MCP
availability smoke tests. This workspace has no existing test harness or runtime, so the precise harness and
how to validate skill behaviour remain to be decided. Tests must not depend on production services.

| Coverage | Checks |
|---|---|
| AC1–AC2, AC12; K1, K6 | Setup, per-host installation, provider selection, operation permissions and mocked integrations. |
| AC3–AC6, AC11; K1, K3 | Status gates, design links, progress, failure alternatives and archival. |
| AC7–AC10; K2, K4, K5 | Evidence, privacy, approvals, host limitations, record failures and concurrent-write warning. |

## Doc impact

| Living doc | What changes |
|---|---|
| `docs/domain.md` | Add the user-confirmed tracking, status and retrospective vocabulary. |
| `docs/architecture.md` | Describe the factory's runtime-free shape, host boundary and tracker/filesystem integrations. |
| `CONTRIBUTING.md` | Document the workflow, test command, configuration and integration signposts. |
| `README.md` | Update commands, host support, tracker/readiness gate, retrospective and design-review flow. |
| `docs/coding-standards.md` | Not created for this change at the user's direction; retain `/sf-docs` and its ability to add the guide when useful. |
| `docs/installation.md` | Update natural-language bootstrap, global/project choices, setup, prerequisites and verification. |

## Rollout and rollback

Default both tracking locations to repository documents. Install globally or per project by explicit choice;
set up each project separately. Roll back by restoring prior configuration and removing only factory-owned files
after review, without deleting tracker records or the user's retro history. Do not silently migrate records.

## Change log

- 2026-12-07 — Created draft with MCP-first preference and global retrospective tracker; contracts remain open.
- 2026-12-07 — Recorded explicit tool fallback, status-based gating, host-limited capture, non-secret project
  configuration, stage mappings, retro storage and the test approach.
- 2026-12-07 — Chose a runtime-free retro tracker and documented the concurrent-write limitation.
- 2026-12-07 — Clarified once-per-scope installation, per-project setup and one retro tracker per user home.
- 2026-12-07 — Confirmed separate Windows and WSL global installations and retro trackers.
- 2026-12-07 — Specified the project configuration schema, provider-specific locations and fail-closed stage
  readiness mappings for T2.
- 2026-12-07 — Bundled the configuration schema and template with `/sf-setup` so they remain available from
  project or global skill installations.
- 2026-12-07 — Clarified that approval applies to all tracker record writes and that ticket records, not a
  duplicate plan checklist, hold implementation progress.
- 2026-12-07 — Specified merged-design-PR and mapped-status delivery gates, ticket-only progress, and change-folder
  archival in the code PR without moving external records.
- 2026-12-07 — Clarified that participating SDLC stages use shared friction-recording guidance and suggest
  `/sf-retro` at most once per concrete event.
- 2026-12-07 — Design agreed.
