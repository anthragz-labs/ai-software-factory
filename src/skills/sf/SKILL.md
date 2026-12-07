---
name: sf
description: Entry point to this repo's SDLC. Works out where a change stands and runs the right stage. Use when starting any change, when asked "what's next", or when unsure which /sf-* skill applies.
---
# /sf — where are we, what's next

If this skill observes concrete current-session friction, follow the shared
[recording guidance](../sf-retro/recording.md). Record and notify once per event, suggest `/sf-retro` at most
once for that event, and do not start it without the user's agreement.

## Stages

| # | Skill | Question it answers | Output |
|---|---|---|---|
| any | `sf-setup` | Configure this project's tracking locations and readiness mappings |
| 1 | `sf-requirements` | **Why** and **what**? | Requirements in the configured tracker, ADRs, `docs/domain.md` terms |
| 2 | `sf-design` | **How**, in this codebase? | `docs/changes/<c>/design.md`, ADRs |
| 3 | `sf-plan` | In what pieces and order? | `docs/changes/<c>/plan.md` and linked tickets |
| — | *design review* | Is the design and plan ready to implement? | design-review PR merged and configured records accepted |
| 4 | `sf-build` | Make it, test-first | code + tests + living-doc updates |
| 5 | `sf-test` | Does it meet every acceptance criterion? | independent tests |
| 6 | `sf-review` | Is it right, safe, and true to the docs? | ranked findings |
| 7 | `sf-pr` | Ship it | code PR; change folder archived in the PR |
| any | `sf-define` | What does this term mean? | `docs/domain.md` |
| any | `sf-docs` | Are the project guides current? | README, CONTRIBUTING, architecture, standards |
| any | `sf-retro` | What can we learn from concrete friction? | evidence-backed findings processed one at a time with approval |

## Workers (subagents)
| Agent | Does | Writes | Parallel? |
|---|---|---|---|
| `explorer` | Answers one question about the code with evidence | nothing | yes, many at once |
| `prototyper` | Throwaway prototype on its own branch/worktree | its own branch only | yes |
| `doc-writer` | Updates one doc to match decisions | docs only | yes, one per doc |
| `developer` | Implements one plan task, test-first | code + tests | yes, if tasks touch different files |
| `tester` | Tests from requirements, not from the code | tests only | yes |
| `reviewer` | Reviews a diff through one lens | nothing | yes, one per lens |

Subagents can't talk to the human. Anything needing the human's input stays in the main conversation.

## Working out the next step
1. Read `.ai-software-factory/config.json`. If setup is incomplete or invalid, direct the user to `/sf-setup`;
   never guess a provider, location or readiness mapping.
2. List active change folders under `docs/changes/`, excluding `archive/`. If several exist, ask which to resume.
   If none and the human described something new → `sf-requirements`.
3. Resolve the requirements and ticket records from their configured locations. If the requirements record does
   not exist, route to `/sf-requirements`. Before a stage, check its configured readiness mapping with the shared
   [tracker protocol](../sf-tracker/SKILL.md); if a mapping or current status is missing, ambiguous or not
   accepted, stop and report the blocking record and value.
4. Route by repository artifacts and reviewed state:
   - requirements ready for design, design missing or `draft` → `sf-design`
   - design agreed, requirements ready for planning, plan missing or `draft` → `sf-plan`
   - plan agreed and no design-review PR exists → `/sf-pr` design-review mode
   - design-review PR is open → report that team review is pending
   - design-review PR merged and `readiness.build` accepts current records → `sf-build`
   - build work complete and `readiness.test` accepts current records → `sf-test`
   - tests complete and `readiness.review` accepts current records → `sf-review`
   - review clear and `readiness.pr` accepts current records → `/sf-pr` code mode
   - code PR merged → verify the merged PR contains the archived change folder; archived folders are not active work
5. Use ticket statuses, not plan checkboxes, to decide what work is complete. A plan or design `Status: agreed`
   is not tracker approval or a substitute for the merged design-review PR.
6. Tell the human where things stand and which stage you'll run, then run it.

Going backwards is normal: if a later stage shows an earlier doc is wrong, update that doc first
(with a change-log line), then continue.
