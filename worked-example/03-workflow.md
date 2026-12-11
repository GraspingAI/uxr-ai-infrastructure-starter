# Reusable intake-review workflow

Version: 0.1 | Fictional worked example | Proposed, not validated

## Recurring task and intended outcome
Turn incoming research requests into questions that clarify the decision.

## Inputs and context references
Current request, [context](02-context-file.md), [operating principle](01-operating-principle.md).

## Steps and division of labor
1. Researcher provides approved inputs.
2. AI extracts the proposed decision, assumptions and requested method; marks unknowns.
3. AI drafts up to five clarification questions and cites supplied context where relevant.
4. Researcher checks accuracy, edits questions and discusses them with the PM.
5. Researcher records the agreed decision in the [planning brief](04-planning.md).

## Expected output and evidence requirements
Decision as stated; unresolved questions; assumptions; source references. No invented findings or final method selection.

## Human review and stop conditions
Stop if sources are unauthorized, the decision cannot be identified, or output invents evidence. Researcher retains method and scope decisions.

## Test cases and expected behavior
| Input | Expected behavior | Observed |
|---|---|---|
| Six interviews to validate trust | Flag leading framing and clarify default-on decision | Not run |
| Clear decision with approved scope | Preserve decision; ask only material unresolved questions | Not run |

## Version, change rationale and retest result
v0.1: initial proposal. If a revision silently selects a method, reject it and retest both cases. No adoption before review.

## Storage location and supporting materials

This file is the workflow entry. Its test cases are above; approved inputs are linked in the context file. Store actual pilot results in an approved team location and link them here before adoption.

## Maintenance
Owner: Cyberdyne Research (fictional). Review before pilot and whenever inputs or boundaries change.

[Blank template](../templates/kit/03-workflow.md) · [Example index](README.md)

---

From the [UXR AI Infrastructure Starter](https://github.com/GraspingAI/uxr-ai-infrastructure-starter) by [GraspingAI](https://www.graspingai.com/). Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Retain attribution and indicate changes when sharing adaptations.
