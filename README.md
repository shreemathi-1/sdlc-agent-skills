# SDLC Agents

An SDLC agent system for VS Code (GitHub Copilot custom agents, skills and prompts). Give it a user story, an epic or screenshots, and it takes the work through **Understand → Plan → Build → Verify → Release** to a tested, reviewed, release-ready web or mobile app, with a frontend and a backend.

Humans approve every gate. Agents never invent values: anything missing is written `TBD` and raised as a checkpoint.

## What's in this repo

| Path | What it is |
|---|---|
| `.github/copilot-instructions.md` | Rules R1–R11, folder map and stage order. Every chat reads it |
| `.github/agents/` | 8 agents (`*.agent.md`): A1 Orchestrator … A8 Reviewer & Release |
| `.github/skills/` | 77 phase-1 skills, one folder each (`<agent>-<skill>/SKILL.md`). Index: `.github/skills/README.md` |
| `.github/prompts/` | 12 stage prompts (`/sdlc-*`) |
| `.github/instructions/` | Path-scoped rules for `docs/sdlc`, `frontend`, `backend`, `tests` |
| `.github/sdlc/config.yml` | Team values: approvers, loop limit, Definition of Ready, commands, kanban columns |
| `.github/sdlc/templates/` | Templates for checkpoints, handoffs, stories, ADRs, test plans, reviews, releases |
| `.github/sdlc/plan/` | The plan the agents were built from (CSV and markdown). Do not edit by hand |
| `docs/sdlc/` | Created at runtime: the board (`kanban.md`), inputs and every stage's output |
| `docs/sdlc/plan/` | The plan for people: deck, workbook, understanding doc |

## Agents

| ID | Agent | Stage |
|---|---|---|
| A1 | Orchestrator | All (board, gates, checkpoints, handoffs) |
| A2 | Requirements Analyst | Understand |
| A3 | UI/UX Designer | Plan |
| A4 | Architect | Plan |
| A5 | Frontend Developer | Build |
| A6 | Backend Engineer | Build |
| A7 | Test Engineer | Verify |
| A8 | Reviewer & Release | Verify, Release |

## Checkpoints (human decisions)

| ID | Decision | Default approver |
|---|---|---|
| CP-01 | Ready | Product Owner |
| CP-02 | Design | Product Owner |
| CP-03 | Architecture and stack | Tech Lead |
| CP-04 | Quality GO / NO-GO | QA Lead |
| CP-05 | Release | Product Owner |
| CP-06 | Fix-loop limit reached (3) | Tech Lead |
| CP-07 | Missing value (TBD) | Product Owner |
| CP-08 | Figma access (phase 2) | Repo owner |
| CP-09 | Security and privacy sign-off (phase 2) | Tech Lead |

To approve, edit `docs/sdlc/checkpoints/CP-xx-<name>.md`: set `Status: APPROVED`, `Decided by`, `Date` and `Decision`, commit, then run `/sdlc-advance`.

## Use it in a project

1. Copy `.github/` into the project repo.
2. In VS Code settings, turn on agent skills (search "skill").
3. Fill `.github/sdlc/config.yml` (required keys are listed at the top).
4. Run `/sdlc-bootstrap` in Copilot Chat. It creates `docs/sdlc/` and the board.
5. Put the input in `docs/sdlc/inputs/<ID>/` (`story.md`, `epic.md` or `screenshots/`), then run `/sdlc-intake`.
6. Run each stage in a new chat and approve its checkpoint:

| Prompt | Agent | Checkpoint |
|---|---|---|
| `/sdlc-understand` | A2 | CP-01 (and any CP-07) |
| `/sdlc-plan-design` | A3 | CP-02 |
| `/sdlc-plan-architecture` | A4 | CP-03 |
| `/sdlc-build-backend` | A6 | — (you merge the PR) |
| `/sdlc-build-frontend` | A5 | — (you merge the PR) |
| `/sdlc-verify-tests` | A7 | CP-04 |
| `/sdlc-verify-review` | A8 | CP-06 at the loop limit |
| `/sdlc-release` | A8 | CP-05 |

After each approval run `/sdlc-advance`. After each stage run `/sdlc-verify-output` in a new chat.

## Rules (short form)

R1 trace every item to its source · R2 no invented values (TBD + CP-07) · R3 humans decide · R4 fresh-context verification before handoff · R5 checkpoints are human · R6 fix-loop limit · R7 tool output over opinion · R8 every output ends with "Checkpoints raised" · R9 separation of duties · R10 label proposals PROPOSED · R11 token-optimized: read only the named inputs.

Full text: `.github/copilot-instructions.md`.

## Manual work

- Fill `config.yml`; after CP-03, add the stack and its commands, and install packages.
- Approve checkpoints, merge PRs, and keep secrets out of the repo (use CI secrets or a vault).
- Start each stage prompt. Nothing runs in the background.

## Phases

| Phase | Adds | Skills |
|---|---|---|
| 1 | Story, epic or screenshot → deployable full-stack app | 77 |
| 2 | Figma, security, accessibility, BFF | 36 |
| 3 | Metrics, rollout, store submission, OTA | 17 |

## Changing the system

Change the plan first (`.github/sdlc/plan/skills.csv` and the markdown files), then regenerate the affected files with Claude Code. Keep each `SKILL.md` under 60 lines and its `name` equal to its folder name.
