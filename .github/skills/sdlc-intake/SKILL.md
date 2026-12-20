---
name: sdlc-intake
description: "Runs the intake stage as A1: records a new input on the board in Backlog and routes it to A2. Use when the user types /sdlc-intake or asks to run that stage."
---

Act as agent A1 (Orchestrator).

1. Read `docs/sdlc/kanban.md`. If it does not exist, stop and tell the user to run /sdlc-bootstrap.
2. List the input files the user dropped in `docs/sdlc/inputs/<ID>/`. If the folder is empty or missing, stop and say where to put the input.
3. Apply skill a1-work-item-routing: read the item type (story, task, bug), pick the next agent (A2 for Understand) and write the routing decision to `docs/sdlc/handoffs/<ID>-route.md`.
4. Apply skill a1-kanban-update: add the item to the Backlog column with one History row (evidence: the input path), per the Backlog exit criterion "Routed to A2".
5. Commit kanban.md only: `kanban: <ID> none -> Backlog` (unless the user says not to commit).
6. Report: the item ID, its column (Backlog), and the next prompt to run: /sdlc-understand.
