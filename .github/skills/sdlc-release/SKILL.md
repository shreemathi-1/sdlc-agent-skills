---
name: sdlc-release
description: "Runs the release stage as A8: writes CI and deploy workflows, CHANGELOG.md and the release checklist under docs/sdlc/release/. Use when the user types /sdlc-release or asks to run that stage."
---

1. Read docs/sdlc/kanban.md. If the item is not in this stage's entry column, stop. Say which column it is in, which checkpoint is OPEN or not yet recorded, and tell the user to run /sdlc-advance. This stage's entry column: **Release Ready**.

Act as agent A8 (Reviewer & Release).

2. Read: `docs/sdlc/tests/quality-summary-<ID>.md` (CP-04 must be recorded GO), `docs/sdlc/review/` files, CHANGELOG.md, and the deploy config.
3. Apply these skills, in order, by name:
   1. a8-ci-pipeline-configuration
   2. a8-build-and-deploy-automation
   3. a8-versioning-and-changelog
   4. a8-release-checklist
4. Write: `.github/workflows/ci.yml`, `.github/workflows/deploy.yml`, `CHANGELOG.md`, `docs/sdlc/release/checklist-<version>.md`. Every docs output file starts with `Skills used:` and ends with a Checkpoints raised section.
5. Checkpoint: request **CP-05 Release approval** from the named approver through A1 (Status OPEN; the agent does not approve). Raise CP-07 for every TBD. Stop when the checkpoint is OPEN.
