---
name: sf-tracker
description: Shared rules for reading, creating, updating, and checking requirements and ticket records in the configured tracker.
---
# Tracker operations

If a tracker operation exposes concrete current-session friction, follow the shared
[recording guidance](../sf-retro/recording.md). Record and notify once per event, suggest `/sf-retro` at most
once for that event, and do not start it without the user's agreement.

Use this protocol whenever an SDLC skill reads or changes requirements or ticket records. It applies to
repository documents, Jira and GitHub Issues.

## Resolve the configured tracker

1. Read `.ai-software-factory/config.json` and confirm its schema version and `setup_complete` flag.
2. Resolve requirements and tickets independently from `tracking.requirements` and `tracking.tickets`.
   Use only the configured provider and location for each record type.
3. Before a workflow step, load that step's required readiness mappings. Missing, empty or ambiguous mappings
   stop the affected step; never guess a provider, status, label or project field.
4. Do not compare record revisions or infer that external content changed unexpectedly. Use current record
   status and treat content updates as intentional.
5. Keep credentials in the host or MCP server. Never ask the user to paste a credential into project config
   or a tracker record.

If setup is incomplete or invalid, stop and direct the user to `/sf-setup`. Do not create a replacement
configuration or silently switch locations.

## Check capabilities and choose a tool

Prefer an available MCP operation for the configured provider. Before relying on it, confirm that it supports
the exact needed operation and fields, including record reads, creates or updates, status, acceptance criteria,
dependencies and links where applicable.

If the MCP operation is absent or insufficient:

1. State which capability is missing and which operation cannot proceed.
2. Identify an available authenticated host tool or CLI only if one is actually available for the configured
   tracker and operation.
3. Present that fallback and its destination to the user; wait for an explicit choice before using it.
4. If no suitable fallback exists, stop the affected operation. Offer a temporary alternative or an explicit
   configuration change. Do not migrate existing records unless separately approved.

Never silently fall back to another provider, location, CLI or credential source.

## Read and write records

Reading a record does not require write approval. Before creating or updating any tracker record, including a
repository document:

1. Show the destination and the complete proposed content or changes.
2. Identify the record type and relevant title, description, acceptance criteria, dependencies, status and
   links.
3. Ask the user to approve that specific create or update.
4. Perform only the approved operation. Do not add unapproved fields or make a second write.
5. Verify the operation response and report the resulting record identifier, status and traceable link.

Do not claim a record was created or updated until the tracker confirms it. If an operation fails, report the
failure and its destination, do not produce a success-shaped response, and offer an explicit retry or
user-selected alternative. Leave existing records in place unless migration is separately approved.

## Check readiness before a workflow step

Use the stage's configured mapping to read the current value for each required record type. Any one configured
`accepted_values` entry may permit the step. Use the provider's actual field semantics; do not assume that a
status, label or project field named `approved` has a universal meaning.

If the record is missing, its mapped value cannot be read, its status is not accepted, or its mapping is missing
or ambiguous, stop and state which record and current value prevent progress. Do not make a status change to
force readiness. Continue only after a user-selected, confirmed record update or an explicit configuration
change.
