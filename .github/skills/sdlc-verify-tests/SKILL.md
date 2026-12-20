---
name: sdlc-verify-tests
description: "Runs the verify-tests stage as A7: writes tests, traceability, results and the quality summary under docs/sdlc/tests/. Use when the user types /sdlc-verify-tests or asks to run that stage."
---

1. Read docs/sdlc/kanban.md. If the item is not in this stage's entry column, stop. Say which column it is in, which checkpoint is OPEN or not yet recorded, and tell the user to run /sdlc-advance. This stage's entry column: **Testing**.

Act as agent A7 (Test Engineer).

2. Read: `docs/sdlc/stories/<ID>/` (stories.md, acceptance-criteria.md), the PR branch, `docs/sdlc/architecture/api/openapi.yaml`, and the built screens.
3. Apply these skills, in order, by name:
   1. a7-test-plan-creation
   2. a7-unit-test-writing
   3. a7-component-testing
   4. a7-integration-testing
   5. a7-end-to-end-test-scripting
   6. a7-requirement-to-test-traceability
   7. a7-defect-report-writing (one report per failed test)
   8. a7-test-results-writer
   9. a7-quality-gate-summary
4. Write: test files under `tests/`, `frontend/tests/`, `backend/tests/`; and `docs/sdlc/tests/`: test-plan-<ID>.md, traceability-<ID>.md, results-<run>.md, defects/BUG-<n>.md, quality-summary-<ID>.md. Every docs output file starts with `Skills used:` and ends with a Checkpoints raised section.
5. Checkpoint: request **CP-04 Quality GO / NO-GO** through A1 (Status OPEN; do not record the decision). Raise CP-07 for every TBD. Stop when the checkpoint is OPEN.
