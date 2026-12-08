# Bug Fix Specification — {{work.id}}

<!-- sflow:guidance
Capture the reproducible defect, root-cause hypothesis, observable user scenarios, and regression acceptance criteria before planning code changes.

Where the current Story evidence leaves something material unknown, say so with a marker rather than guessing:

    [NEEDS CLARIFICATION: <one question grounded in the current Story evidence>]

Keep every section of this template. When one does not fit this bug fix, write `Not applicable: <reason>` under it rather than deleting it.
-->

## Agent brief

<!-- sflow:guidance Summarize the defect, reproduction context, intended fix behavior, hard constraints, and major exclusions in a compact, standalone form. -->

TODO: Write the Agent brief here as visible text; text inside the comment above is not read.

## Reproduction and root cause

<!-- sflow:guidance Record deterministic reproduction steps, observed vs expected behavior, affected files/versions, and initial root-cause evidence. -->

- **Reproduction steps:** TODO: Record deterministic setup and steps.
- **Observed behavior:** TODO: Describe the failing behavior or error.
- **Expected behavior:** TODO: Describe the required behavior.
- **Evidence and scope:** TODO: Cite failing tests, logs, stack traces, or affected modules.

## Actors

<!-- sflow:guidance Who encounters this defect and who is affected by the fix? -->

TODO: Name each actor and the authority each one holds.

## User scenarios

<!-- sflow:guidance Prioritized regression and fix scenarios. Each scenario leads with the situation, then its Given/When/Then acceptance cases. -->

### S1 — <primary failing scenario now fixed>

**Priority:** P1
**Actor:** <role>
**Context:** <preconditions that trigger the defect>

- **Given** <the starting state that previously triggered the bug>
  **When** <the actor performs the action>
  **Then** <the corrected observable outcome>

### S2 — <adjacent regression / error-path scenario>

**Priority:** P2

- **Given** <boundary or invalid input state>
  **When** <the action runs>
  **Then** <the safe failure or preserved behavior>

## Failure and empty states

<!-- sflow:guidance What happens on empty input, invalid input, or dependency failure so the fix does not regress edge cases. -->

- **Empty:** <empty or missing input behavior>
- **Failure:** <error handling behavior>
- **Partial:** <partial failure / rollback behavior>

## Scenario coverage

<!-- sflow:guidance One row per behavior/acceptance clause; repeat rows for multiple outcomes (success, failure, boundary, empty). -->

| Clause | Scenario | Outcome |
|---|---|---|
| `{{work.id}}:REQ-001` | S1 | TODO |
| `{{work.id}}:AC-001` | S1 | TODO |
| `{{work.id}}:AC-002` | S2 | TODO |

## Permissions

<!-- sflow:guidance Who may trigger the fixed path, and what unauthorized callers see instead. -->

TODO: State permissions or write Not applicable: <reason>.

## Boundary conditions

<!-- sflow:guidance Limits, inputs, edge cases, and regression boundaries around the fix. -->

TODO: State each relevant boundary condition.

## Requirements

<!-- sflow:guidance Numbered, testable fix and non-regression obligations. Cite the scenario each serves. -->

- <fix requirement>. *(S1)* [{{work.id}}:REQ-001]
- <regression acceptance outcome>. *(S1)* [{{work.id}}:AC-001]
- <edge-case / error-handling acceptance outcome>. *(S2)* [{{work.id}}:AC-002]

## Verification intent

<!-- sflow:guidance One row per declared clause. Methods: test, visual, inspection, or a comma-separated combination. -->

| Clause | Methods | Criterion |
|---|---|---|
| `{{work.id}}:REQ-001` | TODO | - |
| `{{work.id}}:AC-001` | TODO | `{{work.id}}:AC-001` |
| `{{work.id}}:AC-002` | TODO | `{{work.id}}:AC-002` |

## Non-functional requirements

<!-- sflow:guidance Performance, security, compatibility, or operational constraints on the fix. -->

TODO: State non-functional requirements or write None for this fix.

## Assumptions

<!-- sflow:guidance What this bug fix specification assumes without proving yet. -->

TODO: List assumptions or write None.

## Out of scope

<!-- sflow:guidance Related cleanups or refactors deliberately excluded from this bug fix. -->

TODO: State what this fix intentionally excludes.
