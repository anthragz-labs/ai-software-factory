# Project tracker configuration

Each target repository stores non-secret factory choices in
`.ai-software-factory/config.json`. The versioned JSON Schema and template ship as resources alongside the
`sf-setup` skill: the source files are [`config.schema.json`](../src/skills/sf-setup/config.schema.json)
and [`config.template.json`](../src/skills/sf-setup/config.template.json). `/sf-setup` uses these resources
to collect settings for the current project, whether the skill is installed locally or globally.

## Independent locations

`tracking.requirements` and `tracking.tickets` are configured independently. Each has a provider and a
provider-specific location:

| Provider | Location |
|---|---|
| `repository` | `location.path`, a path relative to the repository root |
| `jira` | `location.project_key` |
| `github` | `location.repository` in `owner/repository` form |

The template defaults both providers to repository documents. Changing a provider or location does not move or
migrate existing records. Ask separately before any migration.

## Readiness mappings

`readiness` maps workflow stages to the current tracker values that permit each step:

| Stage | Required records |
|---|---|
| `design` | requirements |
| `plan` | requirements |
| `build` | requirements and tickets |
| `test` | requirements and tickets |
| `review` | requirements and tickets |
| `pr` | requirements and tickets |

Each record mapping names one indicator (`kind`: `status`, `label` or `project_field`), the field to read and
one or more `accepted_values`. Any listed value permits that record at the stage. These values depend on the
selected tracker and project; do not assume that `approved`, a Jira status, a GitHub label or a project field
has a universal meaning. Missing mappings, empty values, or values duplicated with different casing are
ambiguous: stop the affected workflow step and ask the user to configure the mapping. Do not treat an unknown
or ambiguous status as approval.

The template has `setup_complete: false` and no readiness mappings, so it is intentionally not ready to use.
Set `setup_complete` only after all required mappings are explicitly chosen. Check current record status before
each workflow step; treat tracker content changes as intentional rather than comparing record revisions.

Credentials and tokens belong in the host or MCP server's credential store, never in this project file.
External record creation and updates still require user approval. If a tracker operation fails, report the
failure and offer an explicit alternative; do not silently switch locations.

## Validation scope

The standard-library tests exercise the readiness-mapping reference contract and check the template defaults
and credential exclusion. They do not execute `/sf-setup`, validate the JSON Schema with a schema engine, or
prove that a host follows these instructions. See [the test approach](../tests/README.md) for the separate
manual host-evaluation procedure and its current limitations.
