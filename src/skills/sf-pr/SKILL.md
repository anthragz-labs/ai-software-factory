---
name: sf-pr
description: Prepare the design-review PR before implementation or the code PR after review, using configured records and readiness mappings. Push or open only with the user's approval.
---
# /sf-pr — raise the PR

If this skill observes concrete current-session friction, follow the shared
[recording guidance](../sf-retro/recording.md). Record and notify once per event, suggest `/sf-retro` at most
once for that event, and do not start it without the user's agreement.

For any requirements or ticket record operation, follow the shared
[tracker protocol](../sf-tracker/SKILL.md).

Work out the mode from workflow state: after `/sf-plan` and before implementation → **design review**; after
`/sf-review` and final checks → **code**. Do not infer the mode from whether `plan.md` is on the default branch.
Always ask before pushing or opening a PR.

## Design review — before implementation

1. **Checks**
   - Verify `readiness.plan.requirements` using the
     [tracker protocol](../sf-tracker/SKILL.md).
   - `design.md` and `plan.md` have Status `agreed`; their status is not tracker approval.
   - The repository design links the configured requirements record and planned ticket records; confirm ticket
     links and planned details without inventing a plan-stage ticket status mapping.
   - ADRs raised for this change are present (Status `proposed` or `accepted`).
   - This PR reviews the design, plan and linked tracker records; do not present it as a separate approval of
     plan status or tracker records.
2. **Branch** — create or switch to `design/<change>` from the up-to-date default branch.
3. **Description** — from [design-review-template](design-review-template.md), filled from requirements, design, plan
   and selected record links. Ask reviewers to validate assumptions, design fit, risks and the task breakdown.
4. **Open it** — when the human agrees: push and open the design-review PR (with `gh` or the editor's GitHub
   integration), ask who should review, and record its link in `plan.md`. Otherwise give the human the text to
   paste.
5. Tell the human: implementation remains blocked until this PR is merged and `readiness.build` accepts the
   current requirements and ticket statuses. Changes requested in review go back through `/sf-requirements`,
   `/sf-design` or `/sf-plan`, with tracker writes requiring approval.

## Code mode — the implementation

1. **Checks**
   - Confirm the design-review PR is merged.
   - Verify `readiness.pr` for the configured requirements and ticket records; current values must be accepted.
     Use ticket status as the only progress record.
   - Full test suite, lint, type-check and build pass. Record the commands.
   - All implementation tickets meet the configured readiness mapping; no open blockers or majors from review.
   - **Verify doc impact**: every row in the design's Doc impact table is done in this branch; ADRs `accepted`.
   If anything fails, stop and say what.
2. **Description** — from [code-template](code-template.md), filled from the docs: what (requirements outcome), why
   (problem), how (design + ADR links), testing (coverage map), risks and rollback, doc changes, follow-ups and
   links to the merged design-review PR and configured records.
3. **Archive the change** — set `plan.md` Status `done`, add a change-log line, and show the proposed move from
   `docs/changes/<change>/` to `docs/changes/archive/YYYY-MM-DD-<change>/` (today's date). If repository-backed
   tracker records are in the folder, this is a tracker update: show the affected records and destination and
   wait for explicit approval before moving them, as required by the tracker protocol. Leave external records
   where they are. Once approved, include the folder move as the final documentation change in the code PR.
   Update and verify relative links affected by the move. The archived design is historical, not living
   architecture guidance; preserve traceable links. From here the change docs are frozen.
4. **Open it** — when the human agrees: push `feature/<change>` and open the code PR, linking the merged
   design-review PR and any issue. Otherwise give the human the text to paste.
