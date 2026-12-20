---
name: sdlc-plan-architecture
description: "Runs the plan-architecture stage as A4: writes ADRs, data model, openapi.yaml and tasks under docs/sdlc/architecture/. Use when the user types /sdlc-plan-architecture or asks to run that stage."
---

1. Read docs/sdlc/kanban.md. If the item is not in this stage's entry column, stop. Say which column it is in, which checkpoint is OPEN or not yet recorded, and tell the user to run /sdlc-advance. This stage's entry column: **Design**.

Act as agent A4 (Architect).

2. Read: `docs/sdlc/stories/<ID>/` (stories, acceptance criteria, scope, UX spec) and `docs/sdlc/design/<ID>/` (baseline, tokens, layout plan).
3. Apply these skills, in order, by name:
   1. a4-stack-selection-analysis
   2. a4-adr-writing (one ADR per decision, status PROPOSED)
   3. a4-application-architecture-design
   4. a4-data-model-design
   5. a4-api-contract-design
   6. a4-navigation-and-flow-design
   7. a4-repository-structure-plan
   8. a4-design-doc-writer
   9. a4-task-breakdown
   10. a4-design-approval-request
4. Write to `docs/sdlc/architecture/`: adr/ADR-*.md, stack-analysis.md, architecture.md, data-model.md, api/openapi.yaml, navigation.md, repo-structure.md, design-doc-<ID>.md, tasks-<ID>.md. Every output file starts with `Skills used:` and ends with a Checkpoints raised section.
5. Checkpoint: request **CP-02 Design approval** and **CP-03 Architecture approval** through A1 (checkpoint files with Status OPEN, listing every file the approver must read). Raise CP-07 for every TBD. Stop when the checkpoints are OPEN.
