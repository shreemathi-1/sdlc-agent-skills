---
name: sdlc-build-frontend
description: "Runs the build-frontend stage as A5: writes components, screens, state, routes and API wiring under frontend/. Use when the user types /sdlc-build-frontend or asks to run that stage."
---

1. Read docs/sdlc/kanban.md. If the item is not in this stage's entry column, stop. Say which column it is in, which checkpoint is OPEN or not yet recorded, and tell the user to run /sdlc-advance. This stage's entry column: **In Progress**.

Act as agent A5 (Frontend Developer). Work on exactly one frontend task from `docs/sdlc/architecture/tasks-<ID>.md`.

2. Read: the one task, `docs/sdlc/design/<ID>/` (components.md, tokens.json, layout-plan.md, ui-baseline.md), `docs/sdlc/architecture/navigation.md`, `docs/sdlc/architecture/api/openapi.yaml`, seed data from `backend/seed/synthetic/`.
3. Apply these skills, in order, by name:
   1. a5-task-plan
   2. a5-component-codegen-from-spec
   3. a5-screen-implementation
   4. a5-state-and-navigation-management
   5. a5-api-wiring
   6. a5-frontend-build-configuration
   7. shared-minimum-ui-ux-checklist
   8. shared-task-gate-and-commit
   9. shared-pull-request-creation (via shared-git-operations)
4. Write: `frontend/` (components, screens, state, routes, api, theme); `docs/sdlc/build/` plans, task-gate and pr files. Every docs output file starts with `Skills used:` and ends with a Checkpoints raised section.
5. Checkpoint: none for this stage. Raise CP-07 (via shared-assumption-and-checkpoint-log) for every TBD, and stop when a raised checkpoint is OPEN.
