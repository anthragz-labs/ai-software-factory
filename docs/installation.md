# Install the AI Software Factory

The factory is a set of Markdown skills, optional worker-agent profiles and repository instructions. It has no
runtime dependency. Install it project-locally to share it with one repository or globally to make skills
available across projects in one host environment.

This repository is the source of the factory, not a project that needs the factory installed or configured.
The steps below target a separate repository and/or a host's global directories. Installing global skills
may also make them discoverable while working on this source, but using them here is not required.

## Request installation in natural language

Installation does not depend on `/sf-setup` already being installed. You can ask an AI assistant:

> Install the AI Software Factory from `<trusted source>` for `<host>` with a `<global or project-local>`
> installation. Recommend global. First inspect existing files and show conflicts; do not overwrite or merge
> them without my approval. Verify discovery, then prompt me to run `/sf-setup`.

The source must be a path or URL you trust and specify. If you have not specified one, the assistant must ask;
it must not pick a repository found by a search. The current factory checkout can be used only after you confirm
it is the intended source.

Ask for the target host and scope before installing. Global is recommended; project-local is available when you
want the files shared with that repository. Review all same-path conflicts before copying. Do not use
overwrite/force options or merge existing instructions without showing the differences and receiving approval.
After installation, verify the host discovery path and run `/sf-setup` separately for each project.

## Supported locations

Use the native skill directory for the selected host. `$HOME` means the home directory of the environment where
that host runs.

| Host | Project-local skills | Global skills |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| GitHub Copilot CLI | `.github/skills/` | `~/.copilot/skills/` |
| GitHub Copilot in VS Code | `.github/skills/` | `~/.copilot/skills/` |

Copilot CLI also recognizes `.claude/skills/` and `.agents/skills/` for project skills; `.github/skills/` is
the shared project location for CLI and VS Code. The factory source stores its skills in `src/skills/`.
Copy the contents of that folder, preserving each skill directory and its supporting resources, into the
selected destination. In particular, keep the `config.schema.json` and `config.template.json` files beside
`sf-setup/SKILL.md`.

Worker-agent profiles are optional and host-specific:

| Host | Project-local agents | Global agents |
|---|---|---|
| Claude Code | `.claude/agents/` | `~/.claude/agents/` |
| GitHub Copilot CLI | `.github/agents/` | `~/.copilot/agents/` |
| GitHub Copilot in VS Code | `.github/agents/` | `~/.copilot/agents/` |

The same profiles in `src/agents/` can be copied to either host's agent directory as `.md` files. Their
frontmatter uses Claude Code tool names that Copilot documents as aliases for its tool groups. The instructions
are shared, but actual tool availability and restrictions depend on the host. Skills can be installed without
workers; if delegation or a named worker is unavailable, the affected skill asks whether to continue
sequentially or stop. An instruction not to write is not a security boundary: workers with shell access can
execute commands, so review their permissions and activity.

Repository instructions are project-scoped and separate from skill installation. For a project-local skill
install, or when opting in a project after a global skill install, copy the factory source
`factory-instructions.md` to the target repository root as `AGENTS.md`. The source has a neutral name so it is
not automatically loaded as repository instructions while working on the factory itself.

Copilot supports `AGENTS.md` directly. Claude Code uses `CLAUDE.md`: for a Claude Code project install, also
create a root `CLAUDE.md` containing `@AGENTS.md` so Claude loads the same instructions. Inspect both target
files and any other existing host instruction files before writing; show conflicts and differences and obtain
approval before replacing or merging any existing instructions. A global skills install alone does not change
any project's instructions or tracking configuration; install project instructions separately when wanted.

Official references: [Claude Code skills](https://code.claude.com/docs/en/skills), [Claude Code subagents](https://code.claude.com/docs/en/sub-agents), [Copilot CLI skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills), [VS Code Agent Skill locations](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference), [Copilot custom agents](https://docs.github.com/en/copilot/concepts/customizations/custom-agents), [VS Code custom agent locations](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference), and [Copilot repository instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions).

## Review conflicts before copying

Set the source and destination for the chosen host and scope. Inspect every destination file that already exists
and compare its contents with the source. Show the conflict list and differences first. Stop for the user's
decision on each conflict; do not overwrite it or merge project-specific instructions silently. Only copy
non-conflicting files after the source, host and scope are confirmed. Never copy a factory `config.json` into a
project; `/sf-setup` creates or updates that project-specific file after the user reviews the proposed choices.

For a project install in PowerShell, a destination might be:

```powershell
$kit = (Resolve-Path "C:\path\to\ai-software-factory").Path
$repo = (Resolve-Path "C:\path\to\your\repo").Path
$skillSource = Join-Path $kit "src\skills"
$skillTarget = Join-Path $repo ".github\skills" # Copilot CLI or VS Code
$instructionSource = Join-Path $kit "factory-instructions.md"
$instructionTarget = Join-Path $repo "AGENTS.md"
```

For Claude Code, use `.claude\skills` below `$repo` instead. For global install, use the selected host's
`~\.claude\skills` or `~\.copilot\skills` directory. Before copying, map every source file to its destination,
list existing destination files, and compare them. Do not run copy operations while unresolved conflicts
remain. Never use `-Force` to bypass a conflict.

Copy each `sf` and `sf-*` directory from `$skillSource` to the chosen skill target, including all files within
each directory. Optionally copy each individual `.md` profile from `src\agents` unchanged into the selected
host's agent target; both Copilot CLI and VS Code accept `.md` agent files. Create missing target directories
as needed; do not replace unrelated files. Review each
same-path conflict and copy only when the user has approved its resolution.

For project instructions, include the instruction source-to-target mapping in that conflict review. For Claude
Code also review the proposed `CLAUDE.md` import and any existing `CLAUDE.md`; create or merge it only after
the applicable conflicts are approved. Preserve existing project instructions. Installing these instructions
is a separate choice for each project, including after a global skills install.

Install global skills separately in each intended environment. A Windows install under the Windows user home
does not install skills in WSL's Linux user home. If Windows and WSL share a project directory, project-local
files may be visible in both, but verify discovery in each host environment.

## Verify discovery and configure each project

Start a fresh host session in the selected environment. Record any unavailable discovery or agent capability;
do not report an unavailable check as passing.

### Claude Code

1. Start Claude Code from the target repository.
2. Confirm `/sf` and `/sf-setup` appear in skill discovery.
3. Ask `/sf` to report the next stage without making changes.
4. If workers were installed, confirm one worker is listed and use it for a read-only lookup.

### GitHub Copilot CLI

1. Start Copilot CLI in the target repository.
2. Run `/skills list` and `/skills get sf`; check that `/sf-setup` is also available.
3. Ask Copilot to use `/sf` and report the next stage without making changes.
4. If skills were added during the session, run `/skills reload` and check again.
5. If workers were installed, open `/agent` and confirm `explorer` is listed. Return to the main agent and ask
   it to delegate a read-only lookup to `explorer`; check the actual delegated call and result.

### GitHub Copilot in VS Code

1. Open the target repository and start a new chat using the Copilot harness.
2. Confirm the Agent Skills are discovered and ask the agent to invoke `/sf` without making changes.
3. Confirm `/sf-setup` and its bundled schema/template resources are accessible.
4. If workers were installed, open **Chat: Open Customizations**, select **Agents**, and confirm `explorer` is
   listed without errors. In a new Copilot-harness chat, ask for a read-only lookup delegated to `explorer`;
   check the actual delegated call and result.

For each host, check the worker's actual tools and activity as well as discovery. If the profile or delegation
is unavailable, report it rather than claiming success. Copilot CLI custom subagents do not receive project
custom instructions by default, so provide relevant constraints in the delegated task.

In each intended target repository, run `/sf-setup` to choose requirements and ticket locations and configure
readiness mappings. Review and approve the proposed `.ai-software-factory/config.json` before it is saved.
Setup only writes that configuration; it does not install project instructions, create tracker records or
migrate existing ones. Global installation supplies the skills; it does not configure projects.

## First use in an unfamiliar repository

Run `/sf-docs` to document the repository's guides and `/sf-define` in harvest mode to establish its domain
vocabulary. Then use `/sf` to determine the right stage for a change.

## Update or remove

To update, compare the selected host's installed skill and agent files with the new source, show conflicts and
wait for approval before replacing or merging any existing file. Preserve user configuration, project
instructions, and tracker records. Reload Copilot CLI skills with `/skills reload`, or start a fresh host
session.

To remove the factory, remove only the factory-provided `sf` and `sf-*` skill directories and the individual factory
agent files from the selected host locations. Remove only factory guidance that was added to project
instruction files. Do not delete whole `.claude`, `.github`, `.copilot`, `.agents` or home directories, and do
not delete project configuration, tracker records or retrospective history.
