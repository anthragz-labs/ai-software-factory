# Contributing

The factory is a runtime-free set of Markdown skills, repository guides and host-evaluation fixtures. Most
changes update a skill under `src/skills/` and its directly related docs or tests. Worker profiles under
`src/agents/` use tool names documented by both Claude Code and Copilot; see the
[installation guide](docs/installation.md) for host-specific installation and verification.

## Working on the factory

This repository is the factory's source, not a project that must be configured to use the factory. Contributors
do not need to run `/sf-setup` or use the `sf-*` stages to make changes here. Those stages are the product
installed for use in other repositories.

Discuss the intended behavior, make focused changes to the source and related guidance, and run the relevant
tests below. Review changes before publishing them. The source under `src/` is separate from host discovery
locations. An independently installed global factory may still be available, but is not required here.

## Configuration and integrations

- Consumer project choices and stage readiness mappings: [`docs/configuration.md`](docs/configuration.md) and
  the target project's `.ai-software-factory/config.json`.
- Host locations, project/global installation, Windows/WSL separation and discovery checks:
  [`docs/installation.md`](docs/installation.md).
- Requirements and tickets are independently configured for repository documents, Jira or GitHub Issues.
  Skills prefer available MCP operations; any host-tool or CLI fallback requires the user's choice. Ask before
  record writes and keep credentials in the host or MCP credential store.
- Retrospective friction is stored in `~/.ai-software-factory/retro.md` under the active user's home. Only
  participating skills or available host capabilities can observe events; Windows and WSL may have separate
  files, and concurrent writes are not guaranteed safe.

## Project map

| Area | Contents |
|---|---|
| `src/skills/` | Workflow instructions and bundled configuration resources. |
| `src/agents/` | Shared Claude Code and Copilot worker profiles. |
| `AGENTS.md`, `CLAUDE.md` | Source-checkout instructions, not consumer workflow instructions. |
| `factory-instructions.md` | Project instruction template, installed as `AGENTS.md`. |
| `docs/changes/` | Active design and plan, plus repository-backed requirements; shipped history is under `archive/`. |
| `docs/adr/` | Significant decisions, when ADRs are raised. |
| `docs/domain.md` | Confirmed project vocabulary. |
| `docs/architecture.md` | Factory context and integration boundaries. |
| `tests/` | Deterministic fixture checks and manual host-evaluation scenarios. |
| `openwiki/` | Generated code-level detail when present; do not edit by hand. |

## Tests

The deterministic checks use Python's standard library; no package installation is required. From the repository
root, run:

```powershell
python -m unittest discover -s tests
```

These checks validate fixture structure and contracts only. They do not execute skills or prove host behavior.
See [`tests/README.md`](tests/README.md) for the manual host-evaluation procedure and current capability
limitations. No application build, lint or type-check command is defined for this Markdown-based kit.
