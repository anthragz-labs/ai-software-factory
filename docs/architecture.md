# Architecture

The AI Software Factory is a runtime-free set of Markdown skills, repository guidance and test fixtures used
through AI coding assistant hosts. It instructs those hosts to work with project records and a per-user
retrospective file; the factory itself is not a deployed service.

## Context (C4 level 1)

People invoke factory workflows through a supported AI assistant host. The host loads the installed skill files
and uses its own filesystem and tracker tools to follow them.

```mermaid
flowchart LR
  person[Developer] --> host[AI coding assistant host]
  host --> factory[AI Software Factory skills]
  factory --> project[(Project repository)]
  factory --> tracker[Configured requirements and ticket tracker]
  factory --> retro[(User-home retro Markdown file)]
  host --> history[Accessible conversation history]
```

| Actor / system | Relationship |
|---|---|
| Developer | Chooses workflow stages, approves record writes and improvement actions. |
| AI assistant host | Loads skills, provides conversation context and exposes filesystem or tracker tools. |
| Project repository | Holds project configuration, design, plan, tests and any repository-backed tracker records. |
| Configured tracker | Holds requirements and tickets independently in repository documents, Jira or GitHub Issues. |
| User-home retro file | Holds minimal, redacted current-session friction for later review; it is separate per user home. |
| Conversation history | Supplies the current session by default; other sessions are considered only when explicitly selected. |

## Containers (C4 level 2)

There are no deployable containers or factory runtime services. These are logical parts of the instruction kit,
not independent applications:

```mermaid
flowchart TB
  subgraph kit[AI Software Factory — Markdown kit]
    skills[Workflow skills and shared protocols]
    guides[Repository and installation guides]
    fixtures[Deterministic tests and host-evaluation scenarios]
  end
  host[AI assistant host] --> skills
  skills --> config[(Project config and repository records)]
  skills --> external[Configured external tracker]
  skills --> retro[(User-home retro file)]
```

| Logical component | Technology | Responsibility | Location |
|---|---|---|---|
| Workflow skills and protocols | Markdown | Guide staged requirements, design, planning, delivery and retrospective actions. | `src/skills/` in this source; installed in the host's supported skill directory. |
| Worker profiles | Markdown | Define optional workers using tool names documented by Claude Code and Copilot. | `src/agents/` in this source; installed separately in the selected host's agent directory. |
| Source-checkout instructions | Markdown | Direct contributors to work on the source without requiring the factory workflow. | `AGENTS.md`, imported by `CLAUDE.md`; not installed into consumer projects. |
| Project instruction template | Markdown | Supplies project guidance without being auto-loaded as factory repository instructions. | `factory-instructions.md`; installed as `AGENTS.md`, with a `CLAUDE.md` import for Claude Code. |
| Project configuration and repository records | JSON and Markdown | Select tracker locations and readiness mappings; retain design, plans, tests and optional repository records. | Repository root and `docs/`. |
| Host-evaluation fixtures | JSON and Python `unittest` | Check fixture shape and document reproducible manual host scenarios; they do not execute skills. | `tests/`. |
| User-home retro tracker | Markdown | Preserve concise, redacted friction notes and approved dispositions. | `~/.ai-software-factory/retro.md`, resolved in the active user's home. |

## Integration boundaries

| External system | Direction | Protocol | Owned by | Notes |
|---|---|---|---|---|
| AI assistant host and skill loader | User and host provide prompts/context; skills provide instructions. | Host-specific skill discovery and invocation. | Host vendor and user | Claude Code and Copilot use different skill and agent locations. Discovery, tool access and delegation require host-specific verification. |
| Project filesystem | Skills read configuration and project docs; writes require user approval. | Host filesystem tools. | Project team | `.ai-software-factory/config.json` contains non-secret choices. Do not silently migrate records. |
| Requirements and ticket trackers | Skills read current records/status and, after approval, create or update records. | MCP preferred; an available host tool or CLI is used only after explicit user choice. | Project team and tracker provider | Requirements and tickets are independently configured for repository documents, Jira or GitHub Issues. Credentials stay in the host or MCP credential store. |
| User-home retro tracker | Participating skills append minimal friction notes and later read/update dispositions after approval. | Host filesystem tools. | User | No path override or background monitor; Windows and WSL homes are separate. Concurrent writes are not guaranteed safe. |
| Conversation history | Current conversation is read by default; other sessions only when selected. | Host history capabilities. | Host and user | Disclose missing or summarized history; do not claim complete coverage. |

## Deployment

There is no service deployment. Install the Markdown skills into the selected host's project-local or global skill
directory, then run `/sf-setup` separately for each project. Global installations are environment-specific;
Windows and WSL user homes are separate. See the [installation guide](installation.md) for verified host paths,
conflict review and discovery checks.

## Key decisions

- Keep the factory runtime-free; execute workflows through host-discovered Markdown skills.
- Keep project tracking choices in `.ai-software-factory/config.json`, separate from credentials.
- Keep one global retro tracker per active user home and disclose host, history and concurrency limitations.
