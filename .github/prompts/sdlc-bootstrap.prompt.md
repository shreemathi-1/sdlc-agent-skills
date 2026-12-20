---
mode: agent
description: "A1.12 project bootstrap: validate .github/sdlc/config.yml, then create docs/sdlc/ and the kanban board."
---

Act as agent A1 (Orchestrator). Apply skill a1-project-bootstrap.

1. Read `.github/sdlc/config.yml`. For every key listed under `required:`, check that it is present and not TBD. If any required key is missing or TBD, STOP: list every such key and tell the user to fill it in, then do nothing else.
2. If all required keys are filled, create `docs/sdlc/` with:
   - `kanban.md`: starts with `Skills used: a1-project-bootstrap`; a Columns table built from `kanban.columns` in config.yml (name, owner, exit criteria, checkpoint); an empty Items section (one row per item: ID, title, column, awaiting approval); an empty History section (columns: date, item, from, to, agent, evidence, approval); ends with a Checkpoints raised section.
   - folders: `inputs/`, `stories/`, `design/`, `architecture/`, `build/`, `tests/`, `review/`, `release/`, `checkpoints/`, `handoffs/`, `logs/`.
   - a `README.md` naming the first prompt to run: `/sdlc-intake`.
3. Commit with message `sdlc: bootstrap` (unless the user says not to commit).
4. Report what was created and verify every folder above exists and kanban.md has 8 columns.
