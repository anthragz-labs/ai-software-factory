# Factory install and update — Design

**Status:** agreed
**Requirements:** [#1](https://github.com/anthragz-labs/ai-software-factory/issues/1)
**ADRs:** none

## Linked records

- Requirements: [#1](https://github.com/anthragz-labs/ai-software-factory/issues/1)
- Tickets: [#3](https://github.com/anthragz-labs/ai-software-factory/issues/3),
  [#4](https://github.com/anthragz-labs/ai-software-factory/issues/4),
  [#5](https://github.com/anthragz-labs/ai-software-factory/issues/5),
  [#6](https://github.com/anthragz-labs/ai-software-factory/issues/6),
  [#7](https://github.com/anthragz-labs/ai-software-factory/issues/7),
  [#8](https://github.com/anthragz-labs/ai-software-factory/issues/8),
  [#9](https://github.com/anthragz-labs/ai-software-factory/issues/9),
  [#10](https://github.com/anthragz-labs/ai-software-factory/issues/10),
  [#11](https://github.com/anthragz-labs/ai-software-factory/issues/11),
  [#12](https://github.com/anthragz-labs/ai-software-factory/issues/12),
  [#13](https://github.com/anthragz-labs/ai-software-factory/issues/13),
  [#14](https://github.com/anthragz-labs/ai-software-factory/issues/14),
  [#15](https://github.com/anthragz-labs/ai-software-factory/issues/15),
  [#16](https://github.com/anthragz-labs/ai-software-factory/issues/16); see [plan.md](plan.md)
  for their dependencies.
- Design PR: not yet created
- Related follow-up: [#2](https://github.com/anthragz-labs/ai-software-factory/issues/2)
  tracks further GitHub Project setup guidance separately.

## Approach

Keep the factory runtime-free. A user asks their assistant to install from a trusted source;
the assistant follows `docs/installation.md`, confirms the source, and installs the selected
host's skills and agents. A small non-secret installation record supports later natural-language
updates and conflict detection. `/sf-setup`, run separately in each project, uses its bundled
instruction template to make additive project changes and offers plain-language readiness
suggestions based on actual tracker choices. Existing tracker decisions and user content remain
protected. Host discovery and platform-specific behavior must be verified, not assumed.

## Options considered

| Option | Trade-off | Chosen? |
|---|---|---|
| Host-guided installation with one small record per installation | Extends the existing Markdown workflow and supports safe updates, but depends on host tools and verification. | Yes |
| Standalone installer/updater invoked by the assistant | More deterministic file operations, but adds a runtime and cross-platform maintenance. | No |
| Host-guided comparison without a record | Smaller initial change, but cannot reliably distinguish local edits or identify removed factory files. | No |
| Bundle the canonical project template with `/sf-setup` | Makes it available in a global install without maintaining duplicate templates. | Yes |
| Keep both root and skill-local copies of the template | Preserves the old location, but copies can drift. | No |

## Components and contracts

| Component / area | Change | Requirements |
|---|---|---|
| `docs/installation.md` and first-time entry points | Keep the guide as the bootstrap procedure; confirm the user-selected source before fetching, select the host and scope, and install all factory skills and agents. Support natural-language install and update requests without assuming skills are already installed. | R1, R4, R6, R10, R11, R12, R13, R14, R18 |
| Installation record and update procedure | Record the source, host, scope and last-installed hashes of factory-owned files. Compare source, record and installed files; protect conflicts and ask before removing upstream-deleted files. | R2, R7, R9, R11, R12, R15, R16 |
| `/sf-setup` and bundled instruction template | Move the canonical `factory-instructions.md` content into the skill as a supporting resource; update references. Create missing project instruction files and add a recognizable factory section without replacing existing content. Add the Claude import when needed, preserving existing content. Ask on conflicts. | R3, R8, R11, R15, R17 |
| Setup tracker and readiness interaction | Discover available fields and values, explain readiness in plain language, present a compact set of suggested rules for approval or adjustment, and ask for verified values if discovery is unavailable. | R5 |
| Readiness schema and shared tracker protocol | Allow a selected GitHub Project identifier in a project-field readiness mapping; resolve that project explicitly. Preserve existing mappings and stop on ambiguity rather than silently selecting or migrating. | R5, R8 |
| Project folders | Create only workflow folders needed for the chosen project and tracker; preserve existing files. Determine exact paths from the existing workflow and configured repository locations during implementation planning. | R3, R8, R17 |
| Validation and guides | Add focused checks and documented host acceptance scenarios; update setup and installation guidance to describe the actual behavior and limitations. | R4, R6, R9, R14, R18 |

### API / interface changes

- First install starts with an ordinary assistant request and a user-confirmed repository source.
  The assistant follows the installation guide, not `/sf-setup`, to bootstrap the factory.
  It uses existing authorized access and never requests credentials in chat.
- The default installation is reusable in the active host environment. Preserve the existing
  project-local installation option. Install all factory-provided skills and agents for the
  selected host, retaining skill supporting resources.
- A later natural-language update resolves the recorded source's current default branch. The
  assistant shows the planned additions, updates, conflicts and upstream removals and reports
  completed work, unresolved items and any reload or manual discovery steps.
- `/sf-setup` reviews existing project instructions and configuration. It creates missing files,
  adds a delimited factory section to an existing `AGENTS.md`, and preserves text outside that
  section. An existing or conflicting factory section requires user review; never replace the
  whole file. For Claude Code, add the `AGENTS.md` import when needed without replacing existing
  `CLAUDE.md` content. Reruns do not duplicate guidance or silently change tracker settings.
- Setup shows suggested readiness rules together, explains what each permits, and lets the user
  accept or change them before saving. For GitHub Project fields, discover projects and field
  options, ask when selection is ambiguous, and store the confirmed project identifier. If
  discovery or access fails, explain the failure, request user-verified choices and do not mark
  setup complete with missing or ambiguous rules.

### Data changes (schema, migrations, existing data)

- Store one small local, non-secret installation record per host and installation scope in the
  active user's factory directory. Distinguish separate project-local installations. Record only
  the confirmed source, installation identity and relative factory-owned paths with their
  last-successfully-installed SHA-256 hashes; do not record credentials or URL secrets.
- For a known file, compare its current hash with its recorded baseline before replacing it.
  Unknown existing files, missing or locally changed known files, and inconsistent records
  require review. Never infer ownership of unrelated files. A file removed upstream is retained
  until the user approves its removal.
- Persist baselines only for successfully applied changes. If a file changes but its baseline
  cannot be saved, report partial progress; on retry treat the mismatch as a conflict rather
  than guessing. Design writes and record replacement to avoid presenting an incomplete
  operation as successful.
- Add an optional GitHub Project identifier to relevant `project_field` readiness mappings.
  Existing version-1 configurations remain valid without it. A legacy mapping may be used when
  its project field resolves unambiguously; otherwise stop and ask. Do not silently rewrite
  existing configurations or migrate tracker records. Update the schema and all consumers
  together; older installed consumers that cannot read the new field must fail explicitly.
- Factory updates do not alter project configuration, project instructions, tracker records or
  retrospective history. Project changes remain a separate `/sf-setup` action.

### Configuration (every source and environment affected)

- Project tracker choices and readiness mappings remain in `.ai-software-factory/config.json`.
  The optional project identifier belongs to the affected mapping; requirements and ticket
  mappings remain independent. Tracker credentials remain in the host or credential store.
- Installation metadata is local to the active user and installation. Global and project-local
  scopes and different hosts must not overwrite one another's records. Windows and WSL have
  separate homes and must be treated as separate environments.
- Readiness discovery uses the configured provider and selected location. Use the existing
  tracker capability and explicit-fallback protocol; report unsupported operations or access
  failures rather than inventing project fields or accepted values.
- Source, host, home directory, platform, filesystem permissions and network/credential
  availability affect execution. No new environment-variable override or service is proposed.

## Decisions

| Decision | Why | ADR |
|---|---|---|
| Keep installation host-guided and runtime-free | Smallest continuation of the existing installation guide; no separate program to maintain. | none |
| Bundle one canonical template with `/sf-setup` | Installed skills retain supporting resources, so setup need not rely on a source checkout. | none |
| Use a local hash baseline and conservative conflict recovery | Distinguishes known factory files from local edits and retains uncertain content. | none |
| Store a confirmed GitHub Project identifier per relevant mapping | Avoids ambiguity without requiring all stages or record types to use the same project. | none |

## Risks

Score = likelihood (1–3) × impact (1–3). High ≥ 6.

| ID | Risk (cause → consequence) | L | I | Score | Mitigation | Verified by |
|---|---|---:|---:|---:|---|---|
| K1 | Host-specific loading or agent formats differ → installed content is not usable. | 3 | 3 | 9 | Verify supported host/OS combinations; report manual checks and unsupported capabilities. | Host acceptance matrix |
| K2 | Interrupted writes or incorrect ownership detection → customization or unrelated content is lost. | 2 | 3 | 6 | Hash baselines, path containment checks, explicit conflict/removal approval, safe record writes and partial-progress reporting. | Filesystem integration tests |
| K3 | Multiple projects expose the same field → the wrong readiness value is used. | 2 | 3 | 6 | Store confirmed project identity; reject ambiguity and preserve legacy config without silent migration. | Tracker integration scenarios |
| K4 | Missing template resource or repeated setup → incomplete or duplicated project guidance. | 2 | 2 | 4 | Bundle the canonical resource; check it before writing and identify the factory section. | Setup integration scenarios |
| K5 | Tracker discovery is unavailable → setup guesses a readiness rule or reports false completion. | 2 | 3 | 6 | Explain access/capability failures, use verified choices and block incomplete setup. | Discovery failure scenarios |

## Test strategy

| Requirement / AC / risk | Unit | Integration | Notes |
|---|---|---|---|
| R1, R4, R10, R11, R13; AC1, AC10–AC11, AC13 | Source confirmation and install-plan scenarios | Fresh install from a synthetic source, permission and authentication failure | Never expose credentials or assume preinstalled skills. |
| R2, R7, R9, R12, R15–R16; AC3, AC7, AC9, AC12, AC15–AC16; K2 | Baseline comparison: new, unchanged, edited, missing and removed files | Repeat update, user approvals, record-write and partial-write failures, path and unrelated-file protection | The throwaway prototype passed five synthetic checks; it did not test production filesystem safety. |
| R3, R8, R17; AC2, AC8, AC17; K4 | Template and managed-section cases | Missing/existing instructions, conflicting sections, Claude import, rerun and existing config | Verify additive behavior and selected tracker folder needs. |
| R5; AC4–AC5; K3, K5 | Suggested rules, schema and ambiguity cases | Discoverable, unavailable and multiple-project trackers; legacy and new mappings | Confirm only actual or user-verified choices are saved. |
| R6, R14, R18; AC6, AC14, AC18; K1 | Result and partial-status scenarios | Claude Code, Copilot CLI and VS Code host discovery; Windows, macOS, Linux and Windows/WSL where available | Record tested combinations and limitations; do not claim untested support. |

The current checkout does not contain the `tests/` tree referenced by its guides. Establish
focused, executable checks as part of the change and document their actual commands; host
acceptance scenarios are separate from synthetic tests.

## Doc impact

| Living doc | What changes |
|---|---|
| `docs/domain.md` | None identified; existing readiness mapping terminology remains applicable. |
| `docs/architecture.md` | Document installation metadata, bundled template, setup behavior and project selection while retaining the runtime-free boundary. |
| `CONTRIBUTING.md` | Update source/template locations, setup and validation signposts to match the changed workflow. |
| `README.md` | Explain first-time installation, updates and project setup. |
| `docs/coding-standards.md` | None identified. |
| `docs/installation.md` | Update bootstrap, conflict, update, discovery and recovery instructions. |
| `docs/configuration.md` | Explain optional project selection and legacy mapping behavior. |

## Rollout and rollback

Release the guide, skills, bundled resource, worker profiles and updated tracker protocol
together. Existing installations without a baseline are treated conservatively; obtain approval
for conflicts rather than assuming ownership. Existing version-1 project configurations remain
usable when unambiguous. Confirm host discovery after reload where needed.

On failure, report completed changes and recovery steps. Do not delete user files, project
configuration or tracker data as a rollback. A rollback of factory-owned content must review
conflicts and update or reconcile its installation record; no automatic destructive rollback is
assumed.

## Prototype

On 2026-12-07 an isolated throwaway prototype tested SHA-256 baseline classification with
synthetic files: five tests passed for install/repeat, upstream update, local and unknown-file
conflicts, upstream removal, and interrupted file/record writes. The temporary branch and
worktree were removed. The prototype did not verify real host discovery, supported OS
combinations, atomic production writes, symlinks or other production filesystem safety.

## Change log

- 2026-12-07 — Created draft from agreed requirements, design discussion and prototype findings.
- 2026-12-07 — User agreed the design; team review remains outstanding.
