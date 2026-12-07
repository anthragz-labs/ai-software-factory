---
name: sf-setup
description: Configure this project's requirements and ticket tracking locations, providers, and workflow readiness mappings.
---
# /sf-setup — configure this project

If this skill observes concrete current-session friction, follow the shared
[recording guidance](../sf-retro/recording.md). Record and notify once per event, suggest `/sf-retro` at most
once for that event, and do not start it without the user's agreement.

Configure the current repository only. This skill changes project configuration; it does not create, update,
move or migrate tracker records.

## Before changing configuration

1. Confirm the repository root and locate `.ai-software-factory/config.json`.
2. Read the adjacent `config.schema.json` and `config.template.json` skill resources. If either is missing,
   stop and explain that the factory files must be installed before setup.
3. If an existing configuration is malformed or has an unsupported schema version, report the error and stop;
   do not replace it.
4. If configuration already exists, summarize its current choices. Change only what the user explicitly asks
   to change. Never infer that changing a location authorizes a record migration.

## Choose tracking locations

Ask separately where requirements and tickets should live. Each can independently use:

- `repository`, with a repository-relative `location.path`;
- `jira`, with a `location.project_key`; or
- `github`, with a `location.repository` in `owner/repository` form.

Default both providers to repository documents when the user has not selected otherwise. Do not silently
substitute another provider when a chosen integration is unavailable. Credentials and tokens stay in the
host or MCP server's credential store; never put them in the project configuration.

Changing a provider or location changes where future workflow operations look. Existing records stay where they
are unless the user separately approves a migration. Do not create, edit, move or delete tracker records in
this setup step.

## Configure readiness

Collect a readiness mapping for each required stage in `config.schema.json`:

- `design` and `plan` require a requirements mapping.
- `build`, `test`, `review` and `pr` require both requirements and tickets mappings.

For each mapping, ask which indicator to inspect (`status`, `label` or `project_field`), the field name and the
accepted values. Accepted values are alternatives; exact duplicates that differ only by case are ambiguous.
Do not assume generic values such as `approved` or infer a missing mapping from the provider. If a mapping is
missing, empty or ambiguous, explain that the affected workflow step must stop until the user configures it.
Do not mark setup complete while required mappings are missing.

## Review and save

1. Build the proposed configuration using the schema and template. Keep `schema_version` at the supported
   version and set `setup_complete` to `true` only when every required mapping is explicit and valid.
2. Show the proposed providers, locations and readiness mappings. Explain that existing records will not be
   migrated. Ask the user to confirm before writing the configuration.
3. Save only `.ai-software-factory/config.json`. Do not modify tracker records or credentials.
4. Report the exact saved path and any validation or write failure. Never claim success if the file was not
   written and checked. On failure, leave the prior configuration intact and offer a retry or a user-selected
   alternative; do not silently change locations.

The configured stage mappings describe which current tracker values permit each step. Workflow skills must
check current record status before proceeding; they must not compare revisions or treat a missing or ambiguous
mapping as approval.
