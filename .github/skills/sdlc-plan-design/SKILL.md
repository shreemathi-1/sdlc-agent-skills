---
name: sdlc-plan-design
description: "Runs the plan-design stage as A3: writes UI baseline, layout plan, tokens and component specs under docs/sdlc/design/<ID>/. Use when the user types /sdlc-plan-design or asks to run that stage."
---

1. Read docs/sdlc/kanban.md. If the item is not in this stage's entry column, stop. Say which column it is in, which checkpoint is OPEN or not yet recorded, and tell the user to run /sdlc-advance. This stage's entry column: **Ready**.

Act as agent A3 (UI/UX Designer).

2. Read: `docs/sdlc/stories/<ID>/` files named by each skill (stories, UX spec, scope, screen inventory) and any screenshots in `docs/sdlc/inputs/<ID>/`.
3. Apply these skills, in order, by name:
   1. a3-text-only-ux-baseline (text-only input) **or** a3-screenshot-design-extraction (screenshot input)
   2. a3-baseline-ui-layout-plan
   3. a3-design-tokens
   4. a3-component-spec-writer
   5. a3-responsive-layout-rules
   6. shared-minimum-ui-ux-checklist
   7. a3-design-system-bootstrap
4. Write to `docs/sdlc/design/<ID>/`: ui-baseline.md or extracted-design.md, layout-plan.md, tokens.json, components.md, responsive.md, ui-checklist.md; and the draft theme file under `frontend/src/theme/` marked NOT ADOPTED. Every output file starts with `Skills used:` and ends with a Checkpoints raised section.
5. Checkpoint: request **CP-02 Design approval** (raised through A4's a4-design-approval-request together with the architecture stage; A1 writes the checkpoint file with Status OPEN). Raise CP-07 for every TBD. Stop when the checkpoint is OPEN.
