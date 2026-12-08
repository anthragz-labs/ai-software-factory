# Factory install and update — Plan

**Status:** agreed
**Design PR:** [#22](https://github.com/anthragz-labs/ai-software-factory/pull/22)
**Code branch:** to be selected
**Requirements:** [#1](https://github.com/anthragz-labs/ai-software-factory/issues/1) · **Design:** [design.md](design.md)
**Tickets:** GitHub Issues in `anthragz-labs/ai-software-factory`; sub-issues of #1.

Ticket statuses live only in GitHub. Task identifiers below are planning references, not ticket IDs.
Each proposed ticket requires individual approval.

## Stories

The stories below are delivery slices within the requirements issue, not additional tracker parents.
Tests named below are new, focused standard-library checks unless identified as host acceptance.
The Markdown instructions are executed by assistant hosts, not by an application runtime: synthetic
checks do not prove that a host follows them. Record actual host results and unavailable combinations
separately.

### S1 — Install a reusable factory (R1, R4, R6, R9–R11, R13–R15, R18; AC1, AC6, AC9–AC11, AC13–AC15, AC18)

- **T1 — Establish host and filesystem safety scenarios**
  - Files: `tests/test_install_safety.py`, `tests/README.md`.
  - Tests first: `rejects_paths_outside_the_target`, `preserves_unowned_and_locally_changed_files`,
    `retains_removed_files_without_approval`, `reports_interrupted_record_writes`.
  - Cover symlinks, containment, interrupted file and baseline writes, per-file approval and retry
    with temporary directories; distinguish simulated checks from actual host behavior.
  - Ticket: [#3](https://github.com/anthragz-labs/ai-software-factory/issues/3). Depends on: none.
  - Done when: `python -m unittest discover -s tests -p test_install_safety.py` passes.
- **T2 — Specify safe first installation**
  - Files: `docs/installation.md`, `tests/test_install_bootstrap.py`.
  - Tests first: `confirms_source_before_fetch`, `installs_only_factory_skills_and_agents`,
    `preserves_supporting_resources`, `reports_access_and_permission_failures_without_secrets`.
  - Describe natural-language bootstrap, selected host and scope, existing authorized access,
    separate environment identities and initial non-secret SHA-256 baselines.
  - Ticket: [#4](https://github.com/anthragz-labs/ai-software-factory/issues/4). Depends on: T1.
  - Done when: `python -m unittest discover -s tests -p test_install_bootstrap.py` passes.
- **T12 — Update the README** (doc impact)
  - Files: `README.md`.
  - Explain first-time installation, updates and separate project setup without promising unverified
    host behavior.
  - Ticket: [#14](https://github.com/anthragz-labs/ai-software-factory/issues/14). Depends on: T4, T6, T9.
  - Done when: `python -m unittest discover -s tests` passes and links and workflow are reviewed.

### S2 — Update an installation without losing local work (R2, R6–R7, R9, R11–R12, R14–R16, R18; AC3, AC6–AC7, AC9, AC11–AC12, AC14–AC16, AC18)

- **T3 — Specify conservative updates and recovery**
  - Files: `docs/installation.md`, `tests/test_install_update.py`.
  - Tests first: `updates_from_recorded_default_branch`, `asks_for_each_conflict_and_removal`,
    `reports_current_installation`, `reports_partial_progress_and_retry_conflict`,
    `leaves_project_data_untouched`.
  - Cover unknown, missing, changed and removed files, path safety, successful baseline persistence,
    inconsistent records and partial failures. Never infer ownership or claim completion on failure.
  - Ticket: [#5](https://github.com/anthragz-labs/ai-software-factory/issues/5). Depends on: T1, T2.
  - Done when: `python -m unittest discover -s tests -p test_install_update.py` passes.
- **T4 — Verify discovery and report host limitations**
  - Files: `docs/installation.md`, `tests/test_host_scenarios.py`, `tests/README.md`.
  - Tests first: `distinguishes_verified_from_manual_discovery`,
    `reports_reload_and_unavailable_capabilities`.
  - Define and execute available Claude Code, Copilot CLI and VS Code host scenarios across the
    supported OS/environment matrix. Record exact verified combinations, steps, failures and
    unavailable combinations; do not present untested combinations as verified.
  - Ticket: [#6](https://github.com/anthragz-labs/ai-software-factory/issues/6). Depends on: T2, T3.
  - Done when: `python -m unittest discover -s tests -p test_host_scenarios.py` passes and the
    applicable host acceptance results are recorded in `tests/README.md`.
- **T5 — Align the installation guide** (doc impact)
  - Files: `docs/installation.md`.
  - Reconcile bootstrap, update, conflict, discovery and recovery instructions into one consistent
    end-to-end guide, including the separation from project setup.
  - Test: review the guide against T2–T4 scenarios and the agreed design.
  - Ticket: [#7](https://github.com/anthragz-labs/ai-software-factory/issues/7). Depends on: T2, T3, T4.
  - Done when: `python -m unittest discover -s tests -p test_install*.py` passes and the guide
    review is recorded in the ticket.

### S3 — Prepare a project without replacing its content (R3, R8, R17; AC2, AC8, AC17)

- **T6 — Bundle project instructions and make setup additive**
  - Files: `src/skills/sf-setup/SKILL.md`, `src/skills/sf-setup/factory-instructions.md`,
    `factory-instructions.md`, `tests/test_project_instructions.py`.
  - Tests first: `creates_missing_instructions_from_bundled_template`,
    `preserves_text_outside_factory_section`, `asks_about_conflicting_factory_section`,
    `adds_claude_import_once`, `stops_if_template_is_missing`.
  - Move the canonical template rather than keeping two copies. Preserve existing configuration
    and instructions on reruns, and report conflicts before writes.
  - Ticket: [#8](https://github.com/anthragz-labs/ai-software-factory/issues/8). Depends on: none.
  - Done when: `python -m unittest discover -s tests -p test_project_instructions.py` passes.
- **T7 — Prepare only needed workflow folders**
  - Files: `src/skills/sf-setup/SKILL.md`, `tests/test_setup_folders.py`.
  - Tests first: `creates_folders_needed_for_selected_trackers`,
    `does_not_create_unused_tracker_folders`, `preserves_existing_files`.
  - Derive paths from actual workflow and configured repository locations; cover GitHub and
    repository-backed combinations. Do not assume optional ADR or archive folders are required.
  - Ticket: [#9](https://github.com/anthragz-labs/ai-software-factory/issues/9). Depends on: T6.
  - Done when: `python -m unittest discover -s tests -p test_setup_folders.py` passes.
- **T11 — Update contributor guidance** (doc impact)
  - Files: `CONTRIBUTING.md`.
  - Update the source/template map and signpost actual setup, test and host-acceptance procedures.
  - Ticket: [#13](https://github.com/anthragz-labs/ai-software-factory/issues/13). Depends on: T4, T6, T9.
  - Done when: `python -m unittest discover -s tests` passes and the documented commands are verified.

### S4 — Configure understandable, unambiguous readiness (R5, R8; AC4–AC5, AC8)

- **T8 — Resolve the selected Project in readiness mappings**
  - Files: `src/skills/sf-setup/config.schema.json`, `src/skills/sf-tracker/SKILL.md`,
    `tests/test_project_readiness.py`.
  - Tests first: `resolves_confirmed_project`, `rejects_ambiguous_legacy_mapping`,
    `accepts_unambiguous_legacy_mapping`, `fails_explicitly_for_unsupported_project_identifier`.
  - Add the optional project identifier compatibly with version 1; keep requirements and ticket
    mappings independent and do not silently migrate existing settings.
  - Ticket: [#10](https://github.com/anthragz-labs/ai-software-factory/issues/10). Depends on: none.
  - Done when: `python -m unittest discover -s tests -p test_project_readiness.py` passes.
- **T9 — Discover and suggest readiness choices**
  - Files: `src/skills/sf-setup/SKILL.md`, `tests/test_readiness_setup.py`.
  - Tests first: `suggests_only_discovered_or_verified_values`,
    `asks_before_saving_compact_rules`, `asks_for_project_when_ambiguous`,
    `blocks_completion_when_discovery_or_choices_are_incomplete`,
    `preserves_existing_settings_on_rerun`.
  - Explain rules in plain language and follow the tracker capability and explicit-fallback protocol.
  - Ticket: [#11](https://github.com/anthragz-labs/ai-software-factory/issues/11). Depends on: T7, T8.
  - Done when: `python -m unittest discover -s tests -p test_readiness_setup.py` passes.
- **T10 — Update architecture** (doc impact)
  - Files: `docs/architecture.md`.
  - Describe metadata, bundled template, setup, project selection and the runtime-free boundary.
  - Ticket: [#12](https://github.com/anthragz-labs/ai-software-factory/issues/12). Depends on: T3, T6, T8, T9.
  - Done when: `python -m unittest discover -s tests` passes and the document is reviewed against
    the implemented behavior.
- **T13 — Update configuration guidance** (doc impact)
  - Files: `docs/configuration.md`.
  - Explain optional Project selection, legacy ambiguity, discovered values and fallback behavior.
  - Ticket: [#15](https://github.com/anthragz-labs/ai-software-factory/issues/15). Depends on: T8, T9.
  - Done when: `python -m unittest discover -s tests -p test_project_readiness.py` passes and
    examples are checked against the schema.

The design identifies no changes for `docs/domain.md` or `docs/coding-standards.md`.
T5 covers the separate installation-guide doc-impact row.

### Final

- **T14 — Run the complete validation and record limitations**
  - Files: `tests/README.md` for validation results if needed.
  - Run the full suite, review host acceptance evidence and verify every AC and high-risk mitigation.
    Record failed or unavailable host checks rather than claiming success. Run any existing lint,
    type-check or build command if one is introduced or discovered; currently none is defined.
  - Ticket: [#16](https://github.com/anthragz-labs/ai-software-factory/issues/16). Depends on: T5, T9, T10, T11, T12, T13.
  - Done when: `python -m unittest discover -s tests` passes, applicable lint/type-check/build
    commands pass, and the host matrix and any unverified combinations are recorded.

## Parallel groups

Groups describe tasks that can run concurrently once their dependencies are complete; tasks sharing
a file or depending on one another never appear in the same group.

| Group | Tasks | Why safe to run together |
|---|---|---|
| G1 | T1, T6, T8 | Independent safety, setup and readiness work; distinct files. |
| G2 | T2, T7 | T1 and T6 complete; installation and setup touch distinct files. |
| G3 | T3, T9 | T2, T7 and T8 complete; update and readiness touch distinct files. |
| G4 | T4, T13 | T3 and T9 complete; host evaluation and configuration guidance touch distinct files. |
| G5 | T5, T10, T11, T12 | Their prerequisites are complete and each touches a different living doc. |
| G6 | T14 | Final validation follows all implementation and doc tasks. |

## Traceability

| AC / high risk | Tasks and test evidence |
|---|---|
| AC1, AC10–AC11, AC13 | T2 bootstrap and access tests; T4 host acceptance |
| AC2, AC8, AC17 | T6–T7 additive setup tests; T9 readiness rerun test |
| AC3, AC7, AC9, AC12, AC15–AC16; K2 | T1 filesystem safety and T3 update/recovery tests |
| AC4–AC5; K3, K5 | T8 Project/legacy tests; T9 discovery and confirmation tests |
| AC6, AC14, AC18; K1 | T2–T4 failure/discovery scenarios and recorded host matrix |
| All ACs and K1–K3, K5 | T14 final validation and explicit coverage review |

## Test coverage

Independent requirements-based verification is performed by `/sf-test` after the build.

## Follow-ups and uncertainties

- The existing Project's `Status` option is `Todo`. The user approved correcting the configured
  build ticket mapping from `To do` to `Todo`; do not change a ticket's status to force readiness.
- The new sub-issues were automatically added to the existing GitHub Project with status `Todo`.
  The available GitHub MCP operations do not provide Project-field assignment, and the authenticated
  CLI has only read Project scope; future Project writes need a capable route and authorization.
- Exact project folder paths must be derived and verified in T7. Real host and OS availability,
  permissions, and actual discovery results remain unknown until T4.
- Each test command targets a proposed new test file; the current checkout has no `tests/` tree.
  Synthetic checks are not a substitute for real host execution.
- Issue #2 is an independent follow-up, not the parent for these tasks.

## Change log

- 2026-12-07 — Created draft plan for discussion; ticket creation and team design review are pending.
- 2026-12-07 — User agreed the breakdown and approved the `Todo` build-readiness mapping correction;
  individual tickets and the completed plan remain to be approved.
- 2026-12-07 — User approved all tickets; created and linked them under #1 and marked the plan agreed.
