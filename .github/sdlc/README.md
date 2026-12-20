# SDLC agent system (phase 1)

An SDLC run by 8 Copilot agents (A1–A8) through 89 skills (77 SDLC skills + 12 `sdlc-*` stage commands) and human checkpoints.
Rules and the folder map: `.github/copilot-instructions.md`. Skill index: `.github/skills/README.md`.

## Install

1. Copy the whole `.github/` folder into the target repository (agents, skills, instructions, sdlc).
2. Open the repository in VS Code with GitHub Copilot. The `sdlc-*` skills appear as `/sdlc-*` slash commands in chat.

## Fill the config

Edit `.github/sdlc/config.yml` before the first run: every key under `required:` must be filled
(project name, platform, a named approver per checkpoint CP-01…CP-05, fix-loop limit, Definition of Ready, default branch).
Agents read this file; they never write it. Bootstrap stops while any required key is missing or TBD.

## Run

1. `/sdlc-bootstrap` — validates the config and creates `docs/sdlc/` with the kanban board.
2. Drop a story, epic or screenshots into `docs/sdlc/inputs/<ID>/`.
3. `/sdlc-intake` — records the item in Backlog and routes it to A2.
4. Then one stage command per chat, in stage order: `/sdlc-understand`, `/sdlc-plan-design`, `/sdlc-plan-architecture`,
   `/sdlc-build-backend`, `/sdlc-build-frontend`, `/sdlc-verify-tests`, `/sdlc-verify-review`, `/sdlc-release`.
5. `/sdlc-verify-output` — run in a fresh chat before each handoff to verify one output file against its inputs (R4).

## How checkpoints work

A stage ends with a checkpoint file in `docs/sdlc/checkpoints/` at Status OPEN. Agents never approve anything.

1. **Approve the file**: a human opens the checkpoint file, reads the evidence files it lists, and fills in
   Status (APPROVED or REJECTED), Decided by (their name), Date and Decision.
2. **Run `/sdlc-advance`**: A1 records the decision as a History row in `docs/sdlc/kanban.md`, runs the stage gate
   and moves the item to the next column if every exit criterion passes.
3. **Run the next stage command** that `/sdlc-advance` names (or re-run the same stage command after a REJECTED decision).

## Templates

Document skeletons live in `.github/sdlc/templates/` (checkpoint, handoff, story, acceptance-criteria, adr,
design-doc, test-plan, defect, review-summary, release-checklist). Skills fill template fields only; every
output file starts with `Skills used:` and ends with a `Checkpoints raised` section.
