---
name: sdlc-build-backend
description: "Runs the build-backend stage as A6: writes migrations, endpoints, validation, seed data and deploy config under backend/. Use when the user types /sdlc-build-backend or asks to run that stage."
---

1. Read docs/sdlc/kanban.md. If the item is not in this stage's entry column, stop. Say which column it is in, which checkpoint is OPEN or not yet recorded, and tell the user to run /sdlc-advance. This stage's entry column: **In Progress**.

Act as agent A6 (Backend Engineer). Work on exactly one backend task from `docs/sdlc/architecture/tasks-<ID>.md`.

2. Read: the one task, `docs/sdlc/architecture/api/openapi.yaml`, `docs/sdlc/architecture/data-model.md`.
3. Apply these skills, in order, by name:
   1. a6-data-model-and-migrations
   2. a6-api-endpoint-implementation
   3. a6-validation-and-error-responses
   4. a6-mock-data-generation
   5. a6-backend-environment-config-and-seed
   6. a6-api-contract-validator
   7. a6-backend-container-and-deploy-config
   8. shared-task-gate-and-commit
   9. shared-pull-request-creation (via shared-git-operations)
4. Write: `backend/` (migrations, api, validation, seed/synthetic, config, Dockerfile under deploy/backend/); `docs/sdlc/build/` plans, task-gate and pr files; `docs/sdlc/tests/contract-<run>.md`. Every docs output file starts with `Skills used:` and ends with a Checkpoints raised section.
5. Checkpoint: none for this stage. Raise CP-07 (via shared-assumption-and-checkpoint-log) for every TBD, and stop when a raised checkpoint is OPEN.
