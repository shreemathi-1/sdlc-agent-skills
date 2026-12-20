---
name: sdlc-understand
description: "Runs the understand stage as A2: writes stories, acceptance criteria, scope and UX spec under docs/sdlc/stories/<ID>/. Use when the user types /sdlc-understand or asks to run that stage."
---

1. Read docs/sdlc/kanban.md. If the item is not in this stage's entry column, stop. Say which column it is in, which checkpoint is OPEN or not yet recorded, and tell the user to run /sdlc-advance. This stage's entry column: **Backlog**.

Act as agent A2 (Requirements Analyst).

2. Read: `docs/sdlc/inputs/<ID>/` (the files listed there) and `.github/sdlc/config.yml` (definition_of_ready).
3. Apply these skills, in order, by name:
   1. a2-input-intake-and-type-detection
   2. a2-epic-decomposition (only if the input is an epic)
   3. a2-user-story-writing
   4. a2-acceptance-criteria
   5. a2-platform-and-scope-definition
   6. a2-screenshot-screen-inventory (only if the input has screenshots)
   7. a2-ux-state-definition
   8. a2-ux-spec-writing
   9. a2-scope-check-against-input
   10. a2-clarifying-question-and-checkpoint-builder (only if any TBD was written)
   11. a2-definition-of-ready-check
4. Write to `docs/sdlc/stories/<ID>/`: manifest.md, stories.md, acceptance-criteria.md, scope.md, ux-states.md, ux-spec.md, scope-check.md, ready-report.md (plus features.md for an epic, screen-inventory.md for screenshots). Every output file starts with `Skills used:` and ends with a Checkpoints raised section.
5. Checkpoint: if the Definition of Ready check fails on open CP-07s, stop and list them. If it passes, request **CP-01 Ready** through A1 (write `docs/sdlc/checkpoints/CP-01-ready.md` with Status OPEN) and stop when the checkpoint is OPEN.
