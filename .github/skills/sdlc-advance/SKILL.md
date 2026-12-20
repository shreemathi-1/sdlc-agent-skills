---
name: sdlc-advance
description: "Runs the advance stage as A1: records human checkpoint decisions in kanban.md and moves items whose gate passes. Use when the user types /sdlc-advance or asks to run that stage."
---

Act as agent A1 (Orchestrator). Apply skills a1-checkpoint-manager, a1-stage-gate-check and a1-kanban-update. Read `docs/sdlc/kanban.md` and `.github/sdlc/config.yml`.

a. List each checkpoint file in `docs/sdlc/checkpoints/` whose Status is APPROVED or REJECTED and that has no History row in kanban.md yet.
b. For each, check that Status, Decided by, Date and Decision are all filled. If any is empty, report it and skip that file.
c. If `approvers.<CP>` in config.yml is a person's name, Decided by must match it. If it is a role, accept any name and record "<name> (<role>)".
d. APPROVED: add a History row (date, item, from, to, agent A1, evidence = checkpoint file path, approval = name). Remove "Awaiting approval" from the item. Run the stage gate check (a1-stage-gate-check) against `kanban.columns` in config.yml, and move the item to the next column only if every exit criterion of its current column passes. Otherwise list the failing criteria and leave the item in place.
e. REJECTED: add a History row, leave the item in its column, and name the stage prompt to re-run.
f. Commit kanban.md only: `kanban: <ID> <from> -> <to>` (unless the user says not to commit).
g. Report per checkpoint: recorded or skipped and why, the item's new column, and the next prompt to run.
