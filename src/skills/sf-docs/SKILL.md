---
name: sf-docs
description: Create or refresh the repo's living guides — README, CONTRIBUTING (developer guide with signposts to config, code and integrations), docs/architecture.md (C4 levels 1–2, deployment) and coding standards — by surveying what the code actually does. Use when setting up a repo, when these are missing or stale, or before building in an unfamiliar repo.
---
# /sf-docs — the guides everyone works from

If this skill observes concrete current-session friction, follow the shared
[recording guidance](../sf-retro/recording.md). Record and notify once per event, suggest `/sf-retro` at most
once for that event, and do not start it without the user's agreement.

These describe how the repo **actually** works, not an ideal. Every `developer`, `tester` and `reviewer` follows
them. They are hand-maintained at the level of shape and signposts; code-level detail belongs to `openwiki/`
(generated) — link to it rather than repeating it. Business language belongs in `docs/domain.md` (`/sf-define`).

If a named worker or delegation is unavailable, report it and ask whether to do that work sequentially in the
main session or stop. Apply the same task boundaries and do not claim parallel execution.

## 1. Survey — in parallel
Read `openwiki/` first if it exists. Then send `explorer` subagents, one per question:
- Stack, package managers, layout; how to install, build and run locally.
- How tests are organised and run: unit, integration, a single test, coverage. **Run them**; record what works.
- **Configuration:** every config source and its precedence (files, profiles, environment variables, secret
  stores), which profile each environment uses, where secrets come from.
- **Code map:** for each capability, its entry points (routes, queue consumers, scheduled jobs, UI) and folders.
- **Integrations:** each external system or service, the client code that talks to it, and its config keys.
- **Shape and deployment:** the system's containers/services, what it talks to, where and how it's deployed.
- Lint / format / type-check tools and config; CI pipeline steps.
- Conventions in practice: naming, structure, error handling, logging, dependency injection, commits.

## 2. Write or update — in parallel
One `doc-writer` subagent per document, using the templates here:
- `README.md` — what it is, quick start, how to run tests. ([readme-template](readme-template.md))
- `CONTRIBUTING.md` — the developer guide, including **signposts**: configuration, code map, integrations.
  ([contributing-template](contributing-template.md))
- `docs/architecture.md` — C4 level 1 (context) and level 2 (containers) as diagrams-as-code, plus deployment and
  integration boundaries. ([architecture-template](architecture-template.md))
- `docs/coding-standards.md` — conventions observed, each with an example to copy.
  ([coding-standards-template](coding-standards-template.md))
- Lint / format config — **propose** changes only; never loosen rules to make code pass.

Existing docs: keep what's still true, fix what's wrong, mark anything you couldn't verify.

## 3. Confirm
Summarise what changed and every conflict found (e.g. README says `npm test`, CI runs `pnpm test:ci`;
config the docs don't mention). Ask which is right; fix the docs to match.
