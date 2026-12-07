# Tracker and retrospective — Plan

**Status:** agreed
**Spec PR:** not opened; this workspace currently has no Git metadata
**Code branch:** unavailable; the `AGENTS.md` bootstrap exception permits implementation of the factory itself here
**Requirements:** [requirements.md](requirements.md)
**Design:** [design.md](design.md)

## Stories

The factory remains a Markdown-based kit: the test harness is a development dependency, not a factory runtime.
Commands below are proposed for the new test harness and must be established by T1 before downstream tasks use
them. Host-dependent checks must report unavailability rather than be represented as passing.

### S1 — Prove the workflow can be exercised (AC1–AC12; K1, K2, K3, K4, K6)

- [x] **T1** Establish a test approach for the instruction-based skills and tracker boundaries.
  - Files: new `tests/` harness and fixtures; test instructions in `CONTRIBUTING.md`.
  - Tests first: validate a scenario manifest and fixtures for mocked tracker operations and tool failures.
    Keep those deterministic contract/structure checks distinct from behavioural evaluations in a real host.
  - Depends on: —
  - Done when: `python -m unittest discover -s tests` runs the deterministic checks, and the host-evaluation
    procedure records reproducible prompts, expected outcomes and unavailable capabilities. Do not claim that
    checking Markdown or scenario manifests proves agent behaviour.
  - Approved constraint: this workspace has no controlled host evaluator or mock-MCP injection capability.
    Use deterministic manifest/fixture validation and document manual host evaluation; report unavailable
    behavioral checks rather than claiming them as passing.

### S2 — Install once, configure each project (R1, R10, R23–R24; AC1, AC12; K6)

- [x] **T2** Design and validate the neutral configuration contract for separate providers, locations and
  stage-status mappings; document missing/ambiguous mappings and credentials exclusion.
  - Files: `.claude/skills/sf-setup/config.schema.json`,
    `.claude/skills/sf-setup/config.template.json`, `docs/configuration.md` and tests under `tests/`.
  - Tests first: `rejects_missing_or_ambiguous_stage_mapping`, `keeps_credentials_out_of_project_configuration`.
  - Depends on: T1.
  - Done when: `python -m unittest discover -s tests` passes and the contract covers repo, Jira and GitHub.
- [x] **T3** Add `/sf-setup` to configure the current repository and explicitly change choices without silently
  migrating records.
  - Files: `.claude/skills/sf-setup/`, `.claude/skills/sf/SKILL.md`, and tests/host-evaluation fixtures.
  - Tests first: `sets_independent_tracking_locations`, `preserves_records_when_changing_locations`.
  - Depends on: T2.
  - Done when: `python -m unittest discover -s tests` passes and setup host evaluation succeeds or is explicitly
    recorded as unavailable under the approved T1 constraint.
- [x] **T4** Add a natural-language installation bootstrap for a trusted source, project/global scope and
  target host; compare conflicts, verify discovery, and prompt for `/sf-setup`.
  - Files: `docs/installation.md`, `AGENTS.md`, installation entry-point material and `tests/`.
  - Tests first: `does_not_overwrite_unreviewed_conflicts`, `distinguishes_windows_and_wsl_global_installs`.
  - Depends on: T1.
  - Done when: `python -m unittest discover -s tests` passes and available target-host smoke checks are recorded;
    unavailable discovery checks remain explicitly reported, not marked as passing.

### S3 — Use the selected records through review and build (R7–R10, R12–R15, R17–R19; AC2–AC6, AC11; K1, K3)

- [x] **T5** Define shared tracker operation instructions: MCP-first capability checks, explicit fallback,
  approval before external writes, supported fields, links and visible failures.
  - Files: `.claude/skills/sf-tracker/SKILL.md`, tracker-using stage skills and tests/host-evaluation fixtures.
  - Tests first: `asks_before_tracker_write`, `offers_explicit_fallback_when_capability_missing`,
    `reports_failed_tracker_write`.
  - Depends on: T2.
  - Done when: `python -m unittest discover -s tests` passes and mocked-provider scenarios are evaluated or
    explicitly recorded as unavailable under the approved T1 constraint.
- [x] **T6** Update requirements, design and planning stages to use selected record locations and status
  mappings; maintain design links and avoid a second independent task checklist.
  - Files: `.claude/skills/sf-requirements/`, `.claude/skills/sf-design/`, `.claude/skills/sf-plan/`,
    their templates and `tests/`.
  - Tests first: `links_external_records_to_design`, `stops_when_required_status_is_not_ready`.
  - Depends on: T3, T5.
  - Done when: `python -m unittest discover -s tests` passes and repo-only and mixed-provider flows are evaluated
    or explicitly recorded as unavailable under the approved T1 constraint.
- [x] **T7** Update build, test, review, PR and router stages to use selected ticket progress and status,
  gate implementation on approved records and merged design PR, and archive the design after implementation.
  - Files: `.claude/skills/sf-build/`, `.claude/skills/sf-test/`, `.claude/skills/sf-review/`,
    `.claude/skills/sf-pr/`, `.claude/skills/sf/`, `.claude/skills/sf-docs/contributing-template.md`,
    `docs/changes/tracker-and-retrospective/design.md` and `tests/`.
  - Tests first: `gates_build_on_status_and_design_merge`, `tracks_progress_in_selected_location`,
    `archives_design_after_implementation`.
  - Depends on: T6.
  - Done when: `python -m unittest discover -s tests` passes and affected stages are evaluated with both repo-only
    and external tracker fixtures or explicitly recorded as unavailable under the approved T1 constraint.

### S4 — Learn from friction throughout the cycle (R2–R6, R11, R16, R20–R22; AC7–AC10; K2, K4)

- [x] **T8** Define runtime-free recording of observable friction in the per-user-home tracker, including
  minimal evidence, notification, write failures, host limitations and the concurrent-write warning.
  - Files: `.claude/skills/sf-retro/recording.md`, `tests/`.
  - Tests first: `test_friction_cases_cover_privacy_failures_and_capture_limits`; fixture cases cover redacted
    recording, visible write failure, host capture limits and concurrent-write limitations.
  - Depends on: T1.
  - Done when: `python -m unittest discover -s tests` passes and current-session capture is evaluated in each
    available host or explicitly recorded as unavailable under the approved T1 constraint.
- [x] **T9** Add `/sf-retro` with an evidence-backed table and one-at-a-time action, alternative, defer and
  ignore choices; ask before improvement edits or external sharing.
  - Files: `.claude/skills/sf-retro/`, `.claude/skills/sf/SKILL.md`, `tests/`.
  - Tests first: `test_retrospective_cases_cover_findings_no_evidence_and_individual_actions`; fixture cases
    cover evidenced findings, no findings, one-at-a-time decisions and approval before edits.
  - Depends on: T8.
  - Done when: `python -m unittest discover -s tests` passes and a real-host retrospective is evaluated or
    explicitly recorded as unavailable under the approved T1 constraint.
- [x] **T10** Connect observable-friction recording and non-repeating suggestions to participating SDLC stages.
  - Files: `.claude/skills/sf*/SKILL.md`, `.claude/skills/sf-retro/recording.md` and `tests/`.
  - Tests first: `test_sdlc_friction_case_requires_a_single_evidence_based_suggestion`.
  - Depends on: T7, T9.
  - Done when: `python -m unittest discover -s tests` passes and limitations of each supported host are recorded;
    host behavior unavailable under the approved T1 constraint is reported.

### S5 — Keep living guides true

- [x] **T11** Define agreed tracking, status and retrospective terms in `docs/domain.md`; if creating the missing
  dictionary requires broader scope, stop and agree it first.
  - Files: `docs/domain.md`.
  - Depends on: T2, T9.
  - Done when: terms match requirements and design and are reviewed.
- [x] **T12** Document affected integration boundaries in `docs/architecture.md`; agree scope first because the
  guide is currently missing.
  - Files: `docs/architecture.md`.
  - Depends on: T5, T9.
  - Done when: the agreed architecture impact is documented and reviewed.
- [x] **T13** Update `CONTRIBUTING.md` for test, configuration and integration signposts; T1 creates only the
  necessary test instructions if the guide is absent.
  - Files: `CONTRIBUTING.md`.
  - Depends on: T1, T3, T5.
  - Done when: documented commands and locations match the implementation.
- [x] **T14** Update `README.md` for installation, setup, tracking, review gate and retro.
  - Files: `README.md`.
  - Depends on: T4, T7, T9.
  - Done when: command table and flow match the implemented workflow.
- [x] **T15** Review whether `docs/coding-standards.md` needs changes; agree scope first if creating the missing
  guide is necessary.
  - Files: `docs/coding-standards.md` only if needed.
  - Depends on: T7, T9.
  - Done when: the decision and any directly required updates are documented.
  - Decision: user chose not to create the guide for this change and asked to retain `/sf-docs` and its ability
    to create it when useful.

### Final

- [x] **T16** Run all relevant tests and available host smoke evaluations; verify documentation, traceability,
  configuration and rollback instructions.
  - Files: test results and coverage recorded in this plan or the chosen ticket location.
  - Depends on: T10–T15.
  - Done when: `python -m unittest discover -s tests` passes, all available host evaluations are recorded,
    required lint/type-check/build commands are run if applicable, and unavailable checks are explicitly reported.
    No check is claimed to pass merely because it was unavailable.

## Parallel groups

Tasks may run together only if their eventual file lists do not overlap; shared test files must be split or
serialized.

| Group | Tasks | Why safe |
|---|---|---|
| G1 | T4, T8 | Independent after T1; separate instruction and test files. |
| G2 | T3, T5 | Independent after T2 if shared references and tests are kept in separate files. |
| G3 | T11, T12 | Independent documentation files after their prerequisites. |
| G4 | T13, T14, T15 | Independent documentation files after their prerequisites. |

## Traceability

| Acceptance criterion / high risk | Tasks |
|---|---|
| AC1 | T2, T3 |
| AC2 | T2, T5, T6 |
| AC3 | T6, T7 |
| AC4 | T2, T6, T7 |
| AC5 | T7 |
| AC6 | T3, T5 |
| AC7–AC9 | T8, T9 |
| AC10 | T8, T10 |
| AC11 | T7 |
| AC12 | T3, T4 |
| K1 | T1, T5, T6, T7 |
| K2 | T8, T9 |
| K3 | T2, T6, T7 |
| K4 | T8, T9, T10 |
| K6 | T1, T4 |

## Test coverage

| Task | Deterministic coverage | Host evaluation |
|---|---|---|
| T1 | `python -m unittest discover -s tests` validates scenario-fixture fields, explicit mock operation outcomes and unavailable-capability reporting. | Not run: this workspace has no controlled host evaluator or mock-MCP injection capability. Prompts and expected observations are recorded in `tests/fixtures/host-evaluations.json`. |
| T2 | `python -m unittest discover -s tests` checks independent repository defaults, credential exclusion, and complete, missing and case-insensitively ambiguous readiness mappings; Python parses the schema and templates as JSON. | Not run: configuration behavior must be evaluated in a host after `/sf-setup` exists. |
| T3 | `python -m unittest discover -s tests` verifies the setup scenario definitions are present; the skill explicitly requires confirmation, preserves records and handles only project configuration. | Not run: controlled host evaluation and mock-MCP injection are unavailable. |
| T4 | `python -m unittest discover -s tests` verifies scenario coverage for conflict review and Windows/WSL separation; JSON fixtures parse. | Not run: target-host discovery checks are unavailable in this workspace. The installation guide records host-specific paths and verification steps. |
| T5 | `python -m unittest discover -s tests` verifies write-approval, explicit-fallback and failed-write scenario definitions; shared tracker instructions are linked from the current requirements/design/planning/build/test/review/PR skills. | Not run: mocked-provider behavior cannot be exercised without the unavailable host/MCP evaluator. |
| T6 | `python -m unittest discover -s tests` verifies configured-location, readiness-gate and ticket-link scenario definitions; the planning template stores ticket links without checkbox progress. | Not run: repo-only and mixed-provider host flows are unavailable here. |
| T7 | `python -m unittest discover -s tests` verifies design-merge gating, ticket-status progress and change-folder archival scenario definitions; affected skills no longer use a second progress checklist. | Not run: repo-only and external-tracker host flows are unavailable here. |
| T8 | `python -m unittest discover -s tests` verifies fixture scenarios for redacted recording, visible write failure, capture disclosure and concurrent-write limitations. | Not run: current-session capture requires a host evaluator, unavailable in this workspace. |
| T9 | `python -m unittest discover -s tests` verifies scenarios for evidence-backed findings, no findings, unavailable evidence, one-at-a-time choices and external-sharing approval. | Not run: real-host retrospective behavior is unavailable in this workspace. |
| T10 | `python -m unittest discover -s tests` verifies a participating-stage scenario for one redacted record and at most one retro suggestion per concrete event; shared recording guidance is linked from workflow skills. | Not run: stage-triggered host behavior is unavailable in this workspace. |
| T11 | `docs/domain.md` contains only the six tracker/retrospective terms approved by the user, in plain language and alphabetical order. | Not applicable: glossary meaning reviewed and confirmed by the user. |
| T12 | `docs/architecture.md` documents the user-approved narrow context, logical components and integration boundaries, explicitly stating there is no deployable factory runtime. | Not applicable: scope was reviewed and approved by the user. |
| T13 | `CONTRIBUTING.md` lists the current workflow, tracker/configuration and installation signposts, project map, and exact deterministic test command/limitations. | Not applicable: documentation reviewed against the current skills and guides. |
| T14 | `README.md` command table and flow describe the design-review merge/status gate, configured trackers, setup, retro, host support and archive behavior. | Not applicable: documentation reviewed against the current skills and installation guide. |
| T15 | The coding-standards guide was assessed and not created for this change; README marks it optional and `/sf-docs` remains available. | Not applicable: decision confirmed by the user. |
| T16 | Final run: `python -m unittest discover -s tests` — 16 tests passed; JSON schemas/templates and all scenarios parse; docs, traceability and rollback guidance reviewed. | Not run: all host/MCP behavior and installation checks remain unavailable in this workspace; fixture tests do not prove skill behavior. |

## Follow-ups

- No Git checkout is available; implementation is proceeding under the `AGENTS.md` bootstrap exception. Do not
  initialize or replace Git metadata without the user's direction.
- Missing domain, architecture and contributor guides may need separately agreed scope; do not silently create
  unrelated documentation.

## Change log

- 2026-12-07 — Created draft plan; pending human agreement and a Git checkout for the spec PR.
- 2026-12-07 — Plan agreed; a Git checkout is still needed for the spec PR.
- 2026-12-07 — Human approved a T1 alternative for the unavailable mock-MCP host evaluator: deterministic
  scenario/fixture checks plus a manual host-evaluation procedure, with behavioral checks reported unavailable.
- 2026-12-07 — Applying the `AGENTS.md` bootstrap exception; implementation proceeds in this non-Git workspace.
- 2026-12-07 — Completed T1 with deterministic scenario-fixture checks and manual host-evaluation guidance;
  host behavior remains unevaluated because mock-MCP injection is unavailable.
- 2026-12-07 — Completed T2 with the versioned project configuration schema, repository defaults and
  fail-closed stage readiness mapping contract.
- 2026-12-07 — Completed T3 with `/sf-setup` and router discovery; host behavior remains unevaluated under the
  approved T1 limitation.
- 2026-12-07 — Completed T4 with a natural-language bootstrap, host-specific installation paths, conflict
  review guidance and separate Windows/WSL verification; host smoke checks remain unavailable here.
- 2026-12-07 — Completed T5 with a shared MCP-first tracker protocol, explicit fallback and write-approval
  requirements, and links from the tracker-using stages; provider behavior remains unevaluated.
- 2026-12-07 — Completed T6 with configured requirement lookup, readiness checks, linked ticket records and
  progress tracking in the configured ticket location.
- 2026-12-07 — Completed T7 with mapped-status and merged-design-PR gates, ticket-only progress, a design-review
  PR workflow and approved archival in the code PR; host behavior remains unevaluated.
- 2026-12-07 — Completed T8 with shared privacy-first friction-recording instructions and explicit write,
  capture and concurrency limitations; host behavior remains unevaluated.
- 2026-12-07 — Completed T9 with the evidence-backed `/sf-retro` workflow, one-at-a-time approved dispositions,
  failure disclosure and external-sharing safeguards; host behavior remains unevaluated.
- 2026-12-07 — Completed T10 by linking participating skills to shared privacy-aware friction recording and
  limiting each concrete event to one suggestion; host behavior remains unevaluated.
- 2026-12-07 — Completed T11 with the user-confirmed glossary terms for requirements, tickets, readiness and
  retrospectives; no broader repository harvest was performed.
- 2026-12-07 — Completed T12 with the user-approved narrow architecture scope, logical factory components and
  host/tracker/filesystem boundaries; no speculative deployment details were added.
- 2026-12-07 — Completed T13 with workflow, configuration, integration, project-map and test signposts in
  `CONTRIBUTING.md`; documented that fixture tests do not prove host behavior.
- 2026-12-07 — Completed T14 with the configured tracker workflow, design-review gate, host support limits,
  setup and retrospective guidance in `README.md`.
- 2026-12-07 — Completed T15 per user direction: no coding-standards guide was added; the optional `/sf-docs`
  capability remains intact.
- 2026-12-07 — Completed T16: 16 deterministic tests passed and docs/configuration/traceability were reviewed.
  Host and MCP behavior remains explicitly unavailable; no build, lint or type-check command applies to this
  runtime-free Markdown kit.
