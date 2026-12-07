# Tracker and retrospective — Requirements

**Status:** agreed
**Owner:** not yet specified
**Related:** design and plan not yet written

## Problem

The factory's workflow records requirements and plans in repository documents, but the user also needs
compatibility with Jira and GitHub Issues. The user also wants to identify friction and recurring problems
across the entire development conversation, not just coding sessions.

## Outcome

During project setup, users can choose independently where to track requirements and tickets. Design remains
in the repository and is reviewed in a PR. Users can learn from difficult interactions throughout the SDLC
and choose how to handle retrospective findings one at a time.

## Users and systems affected

- People using the factory with a repository, Jira or GitHub Issues.
- Claude Code and GitHub Copilot users running the factory skills.

## What changes

### ADDED

- **R1** — Offer separate project-setup tracking choices for requirements and tickets, including repository
  documents, Jira and GitHub Issues. Default both choices to repository documents.
- **R2** — Provide a retrospective capability covering the full SDLC conversation, including understanding,
  coding practices, prolonged back-and-forth and explicit user frustration.
- **R3** — Suggest a retrospective when clear friction arises, but run it with the user's agreement.
- **R4** — Present retrospective findings and proposed improvements in a table, including whether each belongs
  globally or in the repository. Support working through findings one at a time, including taking an action,
  choosing an alternative or ignoring a finding.
- **R5** — Retrospective improvement proposals may include new Markdown documents and updates to agent
  instructions, such as repository-local coding guidance or global tooling preferences.
- **R6** — Use the current conversation by default for a retrospective; other accessible sessions may be
  explicitly selected. Obtain approval before applying each selected retrospective action, including global
  instruction changes.
- **R7** — Obtain user approval before creating or updating tracker records, and surface failures.
- **R9** — Create, read and update requirements and tickets in the selected locations, including acceptance
  criteria, dependencies and status, with traceable links.
- **R10** — Allow tracking choices to be changed explicitly without silently migrating existing records.
- **R11** — Report inaccessible or incomplete retrospective history and ground findings in specific available
  evidence. Show content and destination and obtain approval before sharing externally.
- **R12** — After implementation, archive the design as a historical record of the design for that implementation;
  it is not a living description of the system.
- **R14** — Before a workflow step, check that the relevant requirements and tickets have the status required
  for that step. Treat external updates as intentional; do not compare record revisions or detect content changes.
- **R15** — If a selected tracker is unavailable or cannot perform a required operation, stop the affected
  operation, report the problem, offer an alternative and let the user decide whether to switch.
- **R16** — For each retrospective finding, show supporting evidence, a proposed action, global or repository
  scope and the reason for that scope. Let the user act, choose an alternative, defer or ignore each finding.
  If there are no supported findings, say so.
- **R18** — Team-designated reviewers approve the linked requirements and tickets. The factory checks their
  current status to determine readiness; it does not maintain a separate approval or revision baseline.
- **R19** — On tracker failure, offer a temporary alternative or an explicit change of configured location.
  Leave existing records in place unless migration is separately approved.
- **R20** — Present retrospective findings in the conversation first. Write new Markdown or update local or
  global guidance only for an action the user approves, except for automatic recording in the global retro
  tracker described in R22.
- **R21** — Suggest a retrospective only on concrete evidence of friction, without repeatedly interrupting
  the user or claiming access to unavailable conversation history.
- **R22** — Automatically record identified current-session friction in a global retro tracker and inform the
  user that items are outstanding. Store concise evidence and a session reference when available, rather than
  a full transcript. Record when a participating skill or host can observe friction; disclose when automatic
  capture is unavailable, and allow on-demand review of accessible current-session history. Reviewing items
  and applying proposed improvements remain subject to user agreement. Use one tracker per user home without
  an override; Windows and WSL may therefore have separate trackers.
- **R23** — Support requesting installation of the factory in natural language, offering project-local or
  global installation, with global recommended. Use the specified trusted factory source, ask for the target
  host and scope, and review existing-file conflicts. Installation makes the skills available and is typically
  performed once per chosen installation scope and environment. Windows and WSL global installations are
  separate: installing in one does not imply availability in the other. After installation, prompt the user
  to run `/sf-setup`.
- **R24** — Provide `/sf-setup` to guide tracking choices and configuration for the current project; it can
  be run separately in each repository, whether the skills are installed globally or locally.

### MODIFIED

- **R8** — Was: requirements, design and plan are repository documents reviewed together in a docs-only spec PR.
  Now: requirements and tickets live in their independently selected locations; design remains in the repository
  and is reviewed in a PR that can reference the selected requirements and tickets.
- **R13** — Was: a merged spec PR gates implementation. Now: reviewers approve the linked requirements and
  tickets with the design, and implementation starts only once those records are approved and the design PR
  is merged.
- **R17** — Was: build progress is tracked in the repository plan checklist. Now: track ticket progress in the
  chosen ticket location throughout build and review, without a second independent repository checklist.

### REMOVED

- None agreed yet.

### Constraints

- Preserve the existing repo-only workflow unless a change is agreed.
- Design remains in the repository and is reviewed in a PR before implementation.

## Acceptance criteria

```gherkin
Scenario: AC1 Choose independent tracking locations
  Given a user is setting up the factory for a project
  When they select locations for requirements and tickets
  Then each can independently use repository documents, Jira or GitHub Issues
  And both default to repository documents

Scenario: AC2 Work with selected locations
  Given requirements and tickets have configured locations
  When the factory creates, reads or updates records
  Then it uses the appropriate selected location and maintains traceable links
  And records can represent acceptance criteria, dependencies and status
  And each external create or update requires user approval

Scenario: AC3 Review the design and linked records
  Given requirements and tickets are in their selected locations
  When the design is reviewed
  Then the design is in a repository PR referencing the requirements and tickets
  And team-designated reviewers approve the records
  And the factory checks the current status of the linked records
  And implementation starts only after record approval and design PR merge

Scenario: AC4 Check readiness before a workflow step
  Given requirements or tickets have a status that does not permit the next step
  When the factory attempts that step
  Then it stops and reports the status that prevents progress
  And it treats external content updates as intentional without comparing revisions

Scenario: AC5 Track implementation progress
  Given implementation is underway
  When ticket progress changes during build or review
  Then progress is tracked in the chosen ticket location
  And no second independent repository checklist is required

Scenario: AC6 Recover from tracker failure
  Given a selected tracker is unavailable or cannot perform a required operation
  When the operation is attempted
  Then the operation stops and the failure and alternatives are presented
  And the user may select a temporary alternative or a configuration change
  And existing records are not migrated without separate approval

Scenario: AC7 Run an evidence-backed retrospective
  Given the user agrees to run a retrospective
  When the available conversation history is examined
  Then the current conversation is the default and other sessions are used only if explicitly selected
  And inaccessible or incomplete history is disclosed
  And a table presents each supported finding, evidence, action, scope and scope rationale
  And no unsupported finding is invented to fill the table

Scenario: AC8 Choose retrospective actions one at a time
  Given a retrospective table is presented
  When the user chooses a finding
  Then they may approve its action, select an alternative, defer it or ignore it
  And no local or global file is written without approval for that action
  Except for automatic minimal recording in the global retro tracker
  And external sharing requires approval after showing the content and destination

Scenario: AC9 No evidence-backed findings
  Given the available history contains no supported retrospective findings
  When the retrospective is run
  Then it reports that no supported findings were found
  And it does not invent improvements or make changes

Scenario: AC10 Suggest a retrospective
  Given the available conversation contains concrete evidence of friction
  When the factory identifies friction during the current session
  Then it records concise evidence and an available session reference in the global retro tracker
  And it informs the user of outstanding items without repeatedly interrupting
  And it discloses when the host cannot automatically capture friction
  And it runs only with the user's agreement

Scenario: AC11 Archive the design
  Given the design has served its implementation
  When the change is archived after implementation
  Then the design is retained as a historical record rather than a living system guide

Scenario: AC12 Install and configure the factory
  Given a user requests installation of the factory
  When the factory source, target host and installation scope are chosen
  Then project-local and global options are offered, with global recommended
  And Windows and WSL installations are treated as separate and verified in each intended environment
  And existing-file conflicts are reviewed rather than silently overwritten
  And the user is prompted to run /sf-setup after installation
  And /sf-setup guides the project's tracking choices and configuration
```

## Non-functional requirements

| Area | Requirement |
|---|---|
| Performance | Not yet agreed. |
| Security & privacy | Approval is required for external tracker writes, each selected retrospective action and external sharing; show shared content and destination. Automatic global retro records contain concise evidence rather than a full transcript. |
| Accessibility | Not yet agreed. |
| Observability | Not yet agreed. |
| Compatibility | Jira, GitHub Issues, Claude Code and GitHub Copilot are in scope; details are not yet agreed. |

## Out of scope

- Automatic migration of existing tracker records without separate approval.
- Automatic retrospective improvement edits or external sharing without approval; minimal retro tracker
  recording is the agreed exception.

## Assumptions

No unverified assumptions accepted.

## Open questions

None.

## Prototypes

None.

## Change log

- 2026-12-07 — Created draft from the initial request; key decisions remain open.
- 2026-12-07 — Recorded install-time tracking choice and retrospective trigger, table and one-at-a-time workflow.
- 2026-12-07 — Recorded independent tracking choices, repo-based design PR, tracker-write approval and
  retrospective history and action approval.
- 2026-12-07 — Recorded tracker capabilities, linked-record approval, explicit configuration changes,
  retrospective evidence and privacy, and post-implementation design archival.
- 2026-12-07 — Recorded change detection, explicit tracker-failure alternatives, retrospective item actions
  and progress tracking in the chosen ticket location.
- 2026-12-07 — Recorded approval baselines, fallback choices and retrospective persistence and suggestion
  safeguards; drafted acceptance criteria.
- 2026-12-07 — Recorded that team-designated reviewers approve linked records and their decisions are recorded.
- 2026-12-07 — Requirements agreed.
- 2026-12-07 — Agreed an exception for automatic minimal current-session friction records in a global retro
  tracker, with an outstanding-items notification; proposed improvement actions still require approval.
- 2026-12-07 — Agreed host-dependent capture limits and on-demand review of accessible session history.
- 2026-12-07 — Replaced approval-baseline and change-detection requirements with per-step status checks;
  external content updates are treated as intentional.
- 2026-12-07 — Added natural-language installation with global or project scope and guided `/sf-setup`.
- 2026-12-07 — Agreed that installation uses a specified trusted source, asks for host and scope, and reviews
  existing-file conflicts.
- 2026-12-07 — Clarified that installation makes skills available, while `/sf-setup` configures each project.
- 2026-12-07 — Agreed one global retro tracker per user home without a path override.
- 2026-12-07 — Confirmed separate Windows and WSL installations and retro trackers.
