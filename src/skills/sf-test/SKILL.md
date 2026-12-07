---
name: sf-test
description: Verify a built change against its requirements by writing independent unit and integration tests from the acceptance criteria (not the code), checking every AC and high risk is covered, and running the full suite. Use after /sf-build, or when test coverage of a change is in doubt.
---
# /sf-test — does it do what we agreed?

If this skill observes concrete current-session friction, follow the shared
[recording guidance](../sf-retro/recording.md). Record and notify once per event, suggest `/sf-retro` at most
once for that event, and do not start it without the user's agreement.

For any requirements or ticket record operation, follow the shared
[tracker protocol](../sf-tracker/SKILL.md).

Developers wrote tests for their tasks. This is the independent check: does the change meet the requirements read
from their configured tracker, judged without looking at how it was built?

Before testing, verify `readiness.test` for the configured requirements and ticket records using the
[tracker protocol](../sf-tracker/SKILL.md). Stop if setup, mappings or current accepted statuses are missing,
ambiguous or unavailable. Read progress from ticket statuses, not a plan checklist.

## 1. Coverage map
Table: every acceptance criterion, non-functional requirement and high risk (from `design.md`) → existing test(s)
that prove it → level (unit / integration / e2e) → passing?

## 2. Fill the gaps — in parallel
For each gap, start a `tester` subagent (several at once if they touch different test files). Brief it with the AC
text and the test-strategy row from `design.md` — **not** with the implementation. Integration tests use the
project's existing harness for real boundaries (database, HTTP, queue); external services get stubs, never live
production.

If the `tester` worker or delegation is unavailable, report it and ask whether to continue sequentially in the
main session or stop. A main session that built the change is not an independent tester; disclose that limitation
and do not claim independent verification.

## 3. Run everything
Full unit suite, integration suite, lint, type-check, build. Record commands and results.

## 4. Report
- Every AC proven by a passing test → suggest `/sf-review`.
- A failing test that shows the code is wrong → it's a bug: add a task to `plan.md`, back to `/sf-build`.
- A test that shows the **requirement** is ambiguous → ask the human; update the selected requirements record
  first, after approval under the tracker protocol.

Write the coverage map into `plan.md` under **Test coverage**.
