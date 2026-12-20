# SDLC agent system — workspace rules

Source of truth: `.github/sdlc/plan/` (skills.csv, agents.md, checkpoints.md, stage_flow.md, rules.md, folder_tree.md) and `.github/sdlc/config.yml`.

## Rules R1–R11 (from .github/sdlc/plan/rules.md)

- **R1 Traceability.** Every output item cites its source: input ID, file, line, screenshot region or Figma node.
- **R2 No invented values.** A value the source does not give is written TBD and raised as a CP-07 checkpoint. Never guessed.
- **R3 Humans decide.** Agents propose options. A named person records each decision with a date in the checkpoint file.
- **R4 Fresh-context verification.** Before every handoff, S.04 runs in a new chat and compares output with input.
- **R5 Checkpoints are human.** No agent sets a checkpoint to APPROVED. A1 writes OPEN and blocks the item until a human answers.
- **R6 Loop limit.** Fix loops stop at the limit in config.yml (PROPOSED 3) and raise CP-06.
- **R7 Tool over opinion.** Lint, tests, scans and linters decide. Their output is attached to the handoff.
- **R8 Visible uncertainty.** Every output file ends with a 'Checkpoints raised' section, even if empty.
- **R9 Separation of duties.** The agent that reviews a change does not approve its release; a developer does not merge its own PR.
- **R10 Labeled proposals.** A default chosen by an agent is marked PROPOSED with a reason until a checkpoint approves it.
- **R11 Token-optimized development.** A skill reads only the files named in its INPUT, never a whole folder. It writes only the template fields, cites files by path instead of pasting them, and keeps each output under the length set in config.yml. Shared skills load only when called. One stage per chat; verification runs in a fresh chat with only the input and output files.

## Checkpoint rule

Checkpoints are decided by humans only. Agents write checkpoint files with Status OPEN and stop.
A checkpoint file is `docs/sdlc/checkpoints/<ID>-<name>.md` with fields: Status (OPEN | APPROVED | REJECTED), Decided by, Date, Decision, Evidence read.
A1 records approved decisions on the board via `/sdlc-advance`. Only A1 writes `docs/sdlc/kanban.md`.

## Output rule

Every output file starts with `Skills used:` followed by the names of the skills applied. An output without this line fails verification.
Commits and PRs use the repo's git user. Never add Co-Authored-By, Generated-with or any AI attribution line.

## Stage order

Intake (A1) → Understand (A2, CP-01) → Plan: design (A3, CP-02) → Plan: architecture (A4, CP-03) →
Build: backend (A6) → Build: frontend (A5) → Verify: tests (A7, CP-04) → Verify: review (A8, CP-06 at loop limit) → Release (A8, CP-05).
Kanban columns: Backlog → Ready → Design → In Progress → Testing → Review → Release Ready → Done (exit criteria in `.github/sdlc/config.yml` under `kanban.columns`).

## Folder map (from .github/sdlc/plan/folder_tree.md)

- `.github/copilot-instructions.md` — this file.
- `.github/agents/A1-orchestrator.agent.md … A8-reviewer-release.agent.md` — 8 custom agents.
- `.github/skills/<folder>/SKILL.md` — 130 skills planned, 77 built in phase 1 (67 agent-owned + 10 shared `shared-*`). Index: `.github/skills/README.md`.
- `.github/skills/sdlc-*/` — the 12 stage-command skills listed below.
- `.github/instructions/` — path-scoped rules for `docs/sdlc/**`, `frontend/**`, `backend/**`, `tests/**`.
- `.github/sdlc/config.yml` — team values; a human fills it; agents read, never write.
- `.github/sdlc/templates/` — document skeletons. `.github/sdlc/README.md` — install and run guide.
- `.github/sdlc/plan/` — the input pack this system was built from.
- `docs/sdlc/kanban.md` — the board; written only by A1. Created at runtime by `/sdlc-bootstrap`.
- `docs/sdlc/inputs/<ID>/` — a human drops the story, epic or screenshots here.
- `docs/sdlc/{stories,design,architecture,build,tests,review,release,checkpoints,handoffs,logs}/` — agent outputs per stage.

## Stage commands (sdlc-* skills)

1. `/sdlc-bootstrap` — A1.12: validate config, create docs/sdlc/.
2. `/sdlc-intake` — A1: record an input, route to A2.
3. `/sdlc-advance` — A1: record human checkpoint decisions, move items.
4. `/sdlc-understand` — A2 stage. 5. `/sdlc-plan-design` — A3 stage. 6. `/sdlc-plan-architecture` — A4 stage.
7. `/sdlc-build-backend` — A6 stage. 8. `/sdlc-build-frontend` — A5 stage.
9. `/sdlc-verify-tests` — A7 stage. 10. `/sdlc-verify-review` — A8 stage. 11. `/sdlc-release` — A8 stage.
12. `/sdlc-verify-output` — run shared skill S.04 on one output file in a fresh chat.
