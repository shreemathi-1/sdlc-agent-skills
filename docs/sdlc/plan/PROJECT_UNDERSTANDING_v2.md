# SDLC Agent System v2 – project understanding

Rewritten from scratch on 28 Oct 2026 from your requirements. Status: PLAN FOR REVIEW. Nothing is built yet.

## What you asked for

- One maintainable `.github/` folder (agents, skills, prompts, instructions, config, templates) that can be copied into any repo and used in VS Code. Other IDEs later.
- Input: a user story or an epic (text) now; screenshots now; Figma in the next phase.
- Output: a complete project, frontend and backend, that goes through the whole flow and ends ready for review or deployment.
- Every skill states its input, what it does, its output, and where the output is saved, so nothing is lost between stages and a new teammate can follow the trail.
- Checkpoints instead of open questions: each has an owner, a trigger, evidence, and a default if nobody answers.
- Skills marked shared or owned by one agent.
- Stages in your words: Understand, Plan, Build, Verify, Release.

## What changed from v1

| Area | v1 | v2 |
|---|---|---|
| Agents | 8 incl. A7 BFF Engineer | 8; A6 is now Backend Engineer (full API, data, auth). BFF is two A6 skills in phase 2 |
| Skills | 128 | 130 (117 owned + 13 shared); every skill has input, steps, output, save path, verification |
| Open questions | free-form list | 9 numbered checkpoints (CP-01..CP-09) + CP-00 plan approval |
| Where things live | `agents/`, `skills/`, `rules/` | `.github/` (portable) + `docs/sdlc/` (per project trail) |
| Backend | not built | built by A6 from the OpenAPI contract, with migrations, seed data, Dockerfile |
| Screenshot input | phase 2 | phase 1 (A2.06, A3.02) so a screenshot can drive the UI now |
| Stage names | Kanban columns only | Understand → Plan → Build → Verify → Release, mapped to the columns |

## Agents

| ID | Agent | Stage | Reads | Writes | Must not |
|---|---|---|---|---|---|
| A1 | Orchestrator | All | Status events from agents; docs/sdlc/kanban.md; checkpoint decisions from humans | Updated kanban.md, gate results, handoff files, checkpoint files, board reports | Change application code; set a checkpoint to APPROVED |
| A2 | Requirements Analyst | Understand | docs/sdlc/inputs/<ID>/ (text, epic, screenshots; Figma link in phase 2) | docs/sdlc/stories/<ID>/ (manifest, stories, acceptance criteria, scope, screen inventory, UX states, UX spec, ready report) | Write kanban.md; invent requirements; mark Ready |
| A3 | UI/UX Designer | Plan | Approved stories and UX spec; screenshots or Figma inventory | docs/sdlc/design/<ID>/ (baseline, layout plan, tokens.json, components, responsive rules, checklist); draft theme file | Adopt a theme without CP-02; invent brand values without PROPOSED label |
| A4 | Architect | Plan | Approved stories, scope, NFRs, UX spec, design baseline | docs/sdlc/architecture/ (ADRs, stack analysis, architecture, data model, openapi.yaml, navigation, repo structure, design doc, tasks) | Approve its own ADRs; write application code |
| A5 | Frontend Developer | Build | One task (A4.09), component specs, tokens, layout plan, navigation map, openapi.yaml, mock data | frontend/ source, task plan, task gate result, PR | Change backend/; merge its own PR; skip the task gate |
| A6 | Backend Engineer | Build | openapi.yaml, data model, one task (A4.09), security review (phase 2) | backend/ source, migrations, seed data, contract validation report, Dockerfile, PR | Change frontend/; merge its own PR; store secret values in files |
| A7 | Test Engineer | Verify | Stories, acceptance criteria, PR branch, openapi.yaml, built screens | docs/sdlc/tests/ (plan, traceability, results, defects, quality summary); test files under tests/, frontend/tests/, backend/tests/ | Change application source beyond test files; record GO or NO-GO |
| A8 | Reviewer & Release | Verify, Release | PR diff, CI results, ADRs, tokens, quality summary (CP-04 GO) | docs/sdlc/review/ (findings by severity), .github/workflows/, CHANGELOG.md, docs/sdlc/release/ (checklist) | Approve its own release; merge without CP-04 GO; exceed the fix-loop limit without CP-06 |

## Stage flow

| Stage | Agent | Reads | Writes | Checkpoint | Kanban |
|---|---|---|---|---|---|
| 0 Intake | A1 | docs/sdlc/inputs/<ID>/ (what the user drops in: story.md, epic.md, screenshots/*.png, figma.md) | kanban.md Backlog row; route to A2 | — | Backlog |
| 1 Understand | A2 | docs/sdlc/inputs/<ID>/ | docs/sdlc/stories/<ID>/: manifest.md, features.md (epic), stories.md, acceptance-criteria.md, scope.md, screen-inventory.md (screenshot), ux-states.md, ux-spec.md, scope-check.md, ready-report.md | CP-01 Ready | Backlog → Ready |
| 2 Plan: design | A3 | docs/sdlc/stories/<ID>/, screenshots | docs/sdlc/design/<ID>/: ui-baseline.md or extracted-design.md, layout-plan.md, tokens.json, components.md, responsive.md, ui-checklist.md; draft frontend/src/theme/ | CP-02 Design approval | Ready → Design |
| 2 Plan: architecture | A4 | docs/sdlc/stories/<ID>/, docs/sdlc/design/<ID>/ | docs/sdlc/architecture/: adr/ADR-*.md, stack-analysis.md, architecture.md, data-model.md, api/openapi.yaml, navigation.md, repo-structure.md, design-doc-<ID>.md, tasks-<ID>.md | CP-03 Architecture approval | Design |
| 3 Build: backend | A6 | tasks-<ID>.md, openapi.yaml, data-model.md | backend/ (migrations, api, validation, seed/synthetic, config, Dockerfile); docs/sdlc/build/plans, task-gate, pr files; docs/sdlc/tests/contract-<run>.md | — | Design → In Progress |
| 3 Build: frontend | A5 | tasks-<ID>.md, design/<ID>/, navigation.md, openapi.yaml, seed data | frontend/ (components, screens, state, routes, api, theme); docs/sdlc/build/plans, task-gate, pr files | — | In Progress |
| 4 Verify: tests | A7 | stories/<ID>/, PR branch, openapi.yaml | tests/, frontend/tests/, backend/tests/; docs/sdlc/tests/: test-plan, traceability, results, defects, quality-summary | CP-04 Quality GO | In Progress → Testing |
| 4 Verify: review | A8 | PR diff, CI results, ADRs, tokens.json | docs/sdlc/review/<PR>-*.md (review, summary, checklist, secrets, design, loops) | CP-06 if loop limit | Testing → Review |
| 5 Release | A8 | quality-summary (GO), review files, CHANGELOG | CHANGELOG.md, .github/workflows/ci.yml and deploy.yml, deploy/, docs/sdlc/release/checklist-<version>.md | CP-05 Release approval | Review → Release Ready → Done |

## Checkpoints

| ID | Name | Who decides | Raised when | Decides | If unanswered |
|---|---|---|---|---|---|
| CP-01 | Ready | Product Owner | After A2.09 Definition of Ready check passes | Stories, acceptance criteria and scope are correct and complete enough to design from | Item stays in Backlog |
| CP-02 | Design approval | Product Owner (plus a designer if one exists) | After A4.10 sends the request with the UI baseline or extracted design | UI/UX baseline or extracted design, tokens, layout plan, navigation map; adoption of the theme file | Design stays PROPOSED; no code uses it |
| CP-03 | Architecture approval | Tech Lead (or Product Owner if none) | After A4.08 design doc and A4.09 tasks are written | Stack ADR, architecture, data model, API contract, repo structure, task breakdown | No build task starts |
| CP-04 | Quality GO / NO-GO | QA Lead (or Product Owner if none) | After A7.09 quality summary | Whether test results, traceability and open defects allow release preparation | Item stays in Testing |
| CP-05 | Release approval | Product Owner | After A8.10 release checklist is complete | Whether the version ships, and the rollout plan | Nothing ships |
| CP-06 | Fix-loop limit reached | Tech Lead | When A8.04 loop count reaches the limit in config (PROPOSED 3) | Continue fixing, accept with a note, or send the item back to Design | PR stays blocked |
| CP-07 | Missing requirement / TBD | Product Owner | When any skill finds a gap in the source and logs a TBD | The missing value, chosen from the options listed | Value stays TBD; dependent items stay blocked |
| CP-08 | Figma access (phase 2) | Repo owner | Before A2.14 reads a Figma file | Grant read access to the file; confirm the file is the source of truth | Figma skills do not run; screenshot path is used |
| CP-09 | Security and privacy sign-off (phase 2) | Security owner (or Tech Lead) | After A8.12 and A8.14 findings and S.12 checklist | Whether findings are accepted, fixed, or block release | Release blocked |

## Rules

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

## Folder layout

| Path | Kind | Purpose | Written by |
|---|---|---|---|
| `.github/copilot-instructions.md` | file | Workspace rules every chat sees: R1–R10, checkpoint rule, folder map, never write kanban.md except A1 | Build once |
| `.github/agents/A1-orchestrator.agent.md … A8-reviewer-release.agent.md` | 8 files | One custom agent per role: name, role, stage, inputs, outputs, permissions, cannot-do list, skills it owns, which checkpoints it requests | Build once |
| `.github/skills/<id>-<slug>/SKILL.md` | 129 folders (76 in phase 1) | One skill per folder: frontmatter (name, description), inputs, steps, output, save path, verification, checkpoint, phase | Build per phase |
| `.github/skills/shared-*/SKILL.md` | 13 folders (10 in phase 1) | Skills used by two or more agents (S.01–S.13); agent files reference them by name | Build per phase |
| `.github/prompts/sdlc-intake.prompt.md, sdlc-understand.prompt.md, sdlc-plan-design.prompt.md, sdlc-plan-architecture.prompt.md, sdlc-build-backend.prompt.md, sdlc-build-frontend.prompt.md, sdlc-verify-tests.prompt.md, sdlc-verify-review.prompt.md, sdlc-release.prompt.md, sdlc-verify-output.prompt.md` | 10 files | One prompt per stage: which agent to act as, which files to read, which skills to run in order, which files to write, which checkpoint to request. sdlc-verify-output runs S.04 in a fresh chat | Build once |
| `.github/instructions/sdlc-docs.instructions.md (applyTo docs/sdlc/**), frontend.instructions.md (applyTo frontend/**), backend.instructions.md (applyTo backend/**), tests.instructions.md (applyTo tests/**)` | 4 files | Path-scoped rules: TBD and PROPOSED labels in docs, tokens-only styling in frontend, no secrets in backend, traceability IDs in tests | Build once |
| `.github/sdlc/config.yml` | file | Team values the skills read: fix-loop limit, approver roles per checkpoint, Definition of Ready, coverage threshold, test runner, lint command, kanban columns and exit criteria, estimation scale | Human fills |
| `.github/sdlc/templates/` | folder | Templates for: checkpoint, handoff, story, acceptance criteria, ADR, design doc, test plan, defect, review summary, release checklist | Build once |
| `.github/sdlc/README.md` | file | How to install the folder in a new repo, how to start a story, how checkpoints work, the stage order | Build once |
| `.github/sdlc/plan/ (skills.csv, agents.md, checkpoints.md, stage_flow.md, board.png)` | folder | The Claude Code input pack: this plan as CSV, markdown and PNG. Claude Code reads these to build the agents and skills | Me, after CP-00 |
| `docs/sdlc/plan/ (SDLC_Agent_Project_v2.pptx, SDLC_Agent_Skills_Plan_v2.xlsx, PROJECT_UNDERSTANDING_v2.md)` | folder | The plan for people: deck, workbook, understanding doc. Claude Code does not read these | Human |
| `docs/sdlc/kanban.md` | file (per project) | The board. Columns table with exit criteria, items, History. Written only by A1 | A1 at every move |
| `docs/sdlc/inputs/<ID>/` | folder (per project) | Where a human drops the story, epic, screenshots or Figma link | Human |
| `docs/sdlc/{stories,design,architecture,build,tests,review,release,checkpoints,handoffs,logs}/` | folders (per project) | All agent outputs, one folder per stage, so a new teammate can read the trail | Agents |

## Skills by agent (input → output)


### A1 Orchestrator

| ID | Skill | P | CP | Input | Output | Saved at |
|---|---|---|---|---|---|---|
| A1.01 | Kanban update | 1 | — | Status event from an agent: item ID, from-column, to-column, evidence file path | Updated kanban.md with one new History row | `docs/sdlc/kanban.md` |
| A1.02 | Kanban consistency check | 1 | — | docs/sdlc/kanban.md | Consistency report listing violations (empty if none) | `docs/sdlc/logs/consistency-<date>.md` |
| A1.03 | Stage gate check | 1 | CP-01..CP-05 trigger | Item ID, current column, exit criteria (from kanban.md Columns table), evidence files | Gate result table: criterion, pass/fail, evidence path | `docs/sdlc/logs/gate-<ID>-<column>.md` |
| A1.04 | Work item routing | 1 | — | Item in Backlog or Ready, with its type (story, task, bug) | Routing decision: next agent and reason | `docs/sdlc/handoffs/<ID>-route.md` |
| A1.05 | Checkpoint manager | 1 | All CP | Any agent request that needs a human decision (decision request or gate) | Checkpoint file with status OPEN, APPROVED or REJECTED | `docs/sdlc/checkpoints/CP-xx-<name>.md` |
| A1.06 | Handoff recorder | 1 | — | Output of a finished agent step and its verification result (S.04) | Handoff file linking input and output files | `docs/sdlc/handoffs/<ID>-<from>-to-<to>.md` |
| A1.07 | Board status report | 2 | — | docs/sdlc/kanban.md | Board status summary | `docs/sdlc/logs/board-status-<date>.md` |
| A1.08 | Flow metrics | 3 | — | History table in docs/sdlc/kanban.md | Flow metrics table | `docs/sdlc/logs/metrics-<date>.md` |
| A1.09 | Daily standup summary | 3 | — | docs/sdlc/kanban.md and the last day of handoff files | Standup summary per agent | `docs/sdlc/logs/standup-<date>.md` |
| A1.10 | Retrospective facilitation | 3 | — | Flow metrics, blocked items, fix-loop counts from A8.04 | Retrospective draft | `docs/sdlc/logs/retro-<date>.md` |
| A1.12 | Project bootstrap | 1 | — | .github/sdlc/config.yml (filled by a human) and an empty docs/sdlc/ | docs/sdlc/ tree and an empty kanban.md with the Columns table | `docs/sdlc/` |
| A1.11 | Sprint planning support | 3 | CP-01 | Ready items and capacity (TBD if not given) | Sprint options for a human to choose | `docs/sdlc/logs/sprint-<date>.md` |

### A2 Requirements Analyst

| ID | Skill | P | CP | Input | Output | Saved at |
|---|---|---|---|---|---|---|
| A2.01 | Input intake and type detection | 1 | — | Raw input in docs/sdlc/inputs/<ID>/: text story, epic text, screenshot files (PNG/JPG), Figma link (phase 2) | Input manifest: ID, type, file path, date received | `docs/sdlc/stories/<ID>/manifest.md` |
| A2.02 | Epic decomposition | 1 | — | Epic text from the manifest | Feature list with IDs and source reference | `docs/sdlc/stories/<ID>/features.md` |
| A2.03 | User story writing | 1 | — | Feature list or story text from the manifest | User stories with IDs and source IDs | `docs/sdlc/stories/<ID>/stories.md` |
| A2.04 | Acceptance criteria (Given/When/Then) | 1 | — | User stories | Acceptance criteria per story | `docs/sdlc/stories/<ID>/acceptance-criteria.md` |
| A2.05 | Platform and scope definition | 1 | CP-01 | Manifest, stories, request text | Scope statement with in-scope and out-of-scope lists | `docs/sdlc/stories/<ID>/scope.md` |
| A2.06 | Screenshot screen inventory | 1 | — | Screenshot files (SS-01…) | Screen inventory: screen ID, region IDs, visible text, controls | `docs/sdlc/stories/<ID>/screen-inventory.md` |
| A2.07 | UX state definition | 1 | — | Screen inventory and stories | State matrix: screen × state | `docs/sdlc/stories/<ID>/ux-states.md` |
| A2.08 | UX spec writing | 1 | CP-01 | Screen inventory, states, stories | Screen-level UX spec | `docs/sdlc/stories/<ID>/ux-spec.md` |
| A2.09 | Definition of Ready check | 1 | CP-01 | Stories, criteria, scope, UX spec, checkpoint log (S.02) | Ready report: story, check, pass/fail, evidence | `docs/sdlc/stories/<ID>/ready-report.md` |
| A2.10 | Clarifying question and checkpoint builder | 1 | CP-07 | Any TBD found by A2 skills | Checkpoint requests (CP-07 entries) | `docs/sdlc/checkpoints/CP-07-<topic>.md` |
| A2.11 | Scope check against input | 1 | — | Stories and input manifest | Scope check table: story, input ID, status | `docs/sdlc/stories/<ID>/scope-check.md` |
| A2.12 | NFR capture | 2 | — | Stories and any non-functional requirements in the source | NFR list with TBD values | `docs/sdlc/stories/<ID>/nfr.md` |
| A2.13 | Privacy and data requirement capture | 2 | CP-09 | Stories | Privacy requirement list | `docs/sdlc/stories/<ID>/privacy.md` |
| A2.14 | Figma design read | 2 | CP-08 | Figma link or file (read access granted at CP-08) | Figma inventory: screen, node ID, components, text | `docs/sdlc/stories/<ID>/figma-inventory.md` |
| A2.15 | Figma vs story gap check | 2 | — | Stories and Figma or screenshot inventory | Gap list citing story and screen IDs | `docs/sdlc/stories/<ID>/gap-check.md` |
| A2.16 | Edge case and glossary extraction | 2 | — | Stories, criteria, input text | Edge-case list and glossary | `docs/sdlc/stories/<ID>/edge-cases-glossary.md` |

### A3 UI/UX Designer

| ID | Skill | P | CP | Input | Output | Saved at |
|---|---|---|---|---|---|---|
| A3.01 | Text-only UX baseline (PROPOSED) | 1 | CP-02 | Approved stories and UX spec (no screenshot or Figma) | PROPOSED UI/UX baseline | `docs/sdlc/design/<ID>/ui-baseline.md` |
| A3.02 | Screenshot design extraction | 1 | CP-02 | Screen inventory (A2.06) and screenshot files | Extracted design values, all marked estimated | `docs/sdlc/design/<ID>/extracted-design.md` |
| A3.03 | Baseline UI layout plan | 1 | CP-02 | UI baseline or extracted design, screen inventory | Layout plan per screen | `docs/sdlc/design/<ID>/layout-plan.md` |
| A3.04 | Design tokens (extracted or PROPOSED) | 1 | CP-02 | Extracted design values (A3.02) or PROPOSED defaults | tokens.json with reason and source per token | `docs/sdlc/design/<ID>/tokens.json` |
| A3.05 | Component spec writer | 1 | CP-02 | Layout plan and tokens | Component spec list | `docs/sdlc/design/<ID>/components.md` |
| A3.06 | Responsive layout rules | 1 | CP-02 | Layout plan and platform scope from A2.05 | Responsive rule table | `docs/sdlc/design/<ID>/responsive.md` |
| A3.07 | Design system bootstrap | 1 | CP-02 | tokens.json and component specs; existing theme file if any | Draft theme file, marked NOT ADOPTED | `frontend/src/theme/ (draft only until CP-02 approved)` |
| A3.08 | UX heuristics review | 2 | — | UI baseline and layout plan | Heuristic violation list | `docs/sdlc/design/<ID>/heuristics.md` |
| A3.09 | Design source replacement | 2 | CP-02 | PROPOSED baseline and a new Figma or screenshot source | Updated design and a difference log | `docs/sdlc/design/<ID>/source-diff.md` |
| A3.10 | Figma design extraction | 2 | CP-08 | Figma inventory (A2.14) | Design values with node IDs | `docs/sdlc/design/<ID>/figma-design.md` |
| A3.11 | Design system mapping to existing components | 2 | — | Figma components and existing project components | Mapping table with matched and unmatched rows | `docs/sdlc/design/<ID>/component-map.md` |
| A3.12 | Asset mapping | 2 | CP-08 | Figma icons and images | Asset list with names and densities | `docs/sdlc/design/<ID>/assets.md` |
| A3.13 | Accessibility annotations extract | 2 | — | Design file or screenshot, component specs | Accessibility annotation list | `docs/sdlc/design/<ID>/a11y-annotations.md` |

### A4 Architect

| ID | Skill | P | CP | Input | Output | Saved at |
|---|---|---|---|---|---|---|
| A4.01 | ADR writing | 1 | CP-03 | Decision question and candidate options from the design or stack analysis | ADR-<n> with status PROPOSED | `docs/sdlc/architecture/adr/ADR-<n>-<topic>.md` |
| A4.02 | Stack selection analysis | 1 | CP-03 | Stories, NFRs, platform scope, team skills (TBD if not given) | Comparison table and ADR draft | `docs/sdlc/architecture/stack-analysis.md` |
| A4.03 | Application architecture design | 1 | CP-03 | Approved stack (CP-03), stories, NFRs | Architecture description with a layer diagram in text | `docs/sdlc/architecture/architecture.md` |
| A4.04 | Data model design | 1 | CP-03 | Stories and acceptance criteria | Entity list with fields, keys and relationships | `docs/sdlc/architecture/data-model.md` |
| A4.05 | API contract design (OpenAPI) | 1 | CP-03 | Data model, user flows from the UX spec | openapi.yaml | `docs/sdlc/architecture/api/openapi.yaml` |
| A4.06 | Navigation and flow design | 1 | CP-02 | Screen inventory and UX spec | Navigation map | `docs/sdlc/architecture/navigation.md` |
| A4.07 | Repository structure plan | 1 | CP-03 | Architecture and stack | Folder plan | `docs/sdlc/architecture/repo-structure.md` |
| A4.08 | Design doc writer | 1 | CP-02, CP-03 | ADRs, navigation, API contract, data model, UI baseline | Design document | `docs/sdlc/architecture/design-doc-<ID>.md` |
| A4.09 | Task breakdown | 1 | CP-03 | Approved design doc | Task list with story links | `docs/sdlc/architecture/tasks-<ID>.md` |
| A4.10 | Design approval request | 1 | CP-02, CP-03 | Design doc and UI baseline | Approval request for CP-02 or CP-03 | `docs/sdlc/checkpoints/CP-02-design.md` |
| A4.11 | Security architecture review | 2 | CP-09 | Architecture and data model | Security architecture findings | `docs/sdlc/architecture/security-review.md` |
| A4.12 | Performance budget definition | 2 | CP-03 | NFRs and platform scope | PROPOSED performance budget | `docs/sdlc/architecture/performance-budget.md` |
| A4.13 | Third-party dependency evaluation | 2 | — | Candidate libraries from the ADR | Dependency evaluation table | `docs/sdlc/architecture/dependency-eval.md` |
| A4.14 | Offline and sync design | 3 | CP-03 | Offline requirement and data model | Offline and sync design | `docs/sdlc/architecture/offline-sync.md` |
| A4.15 | Native boundary decision (mobile) | 3 | CP-03 | Architecture and platform needs | Native boundary options | `docs/sdlc/architecture/native-boundary.md` |

### A5 Frontend Developer

| ID | Skill | P | CP | Input | Output | Saved at |
|---|---|---|---|---|---|---|
| A5.01 | Task plan | 1 | — | One task from A4.09 with its story and design files | Task plan | `docs/sdlc/build/plans/<task-ID>.md` |
| A5.02 | Component codegen from spec | 1 | — | Component spec (A3.05) and tokens.json (A3.04) | Component source files | `frontend/src/components/<Name>/` |
| A5.03 | Screen implementation | 1 | — | Layout plan, navigation map, UX spec and states | Screen source files | `frontend/src/screens/<Name>/` |
| A5.04 | State and navigation management | 1 | — | Architecture ADR for state and routing | State and routing modules | `frontend/src/state/, frontend/src/routes/` |
| A5.05 | API wiring | 1 | — | OpenAPI contract (A4.05) and mock data (A6.05) | API client and wired screens | `frontend/src/api/` |
| A5.06 | Frontend build configuration | 1 | — | Stack from the ADR, environment variable list | Build config and build log | `frontend/ (build config files)` |
| A5.07 | Accessibility implementation | 2 | — | Accessibility annotations (A3.13) and minimum UI/UX checklist (S.10) | Accessible components and screens | `frontend/src/` |
| A5.08 | Platform-specific code handling | 2 | CP-03 | Platform scope and stack | Platform modules and a difference list | `frontend/src/platform/` |
| A5.09 | Dev log writer | 2 | — | Changes in the PR and open TBDs | Dev log | `docs/sdlc/build/devlogs/<task-ID>.md` |
| A5.10 | Refactoring and tech debt fixes | 3 | — | Tech debt list from the retro or the board | Refactored code with unchanged behaviour | `frontend/src/` |
| A5.11 | Localization and error text | 3 | — | Strings used in the UI and the source of translations (TBD if not given) | Resource files with keys | `frontend/src/i18n/` |

### A6 Backend Engineer

| ID | Skill | P | CP | Input | Output | Saved at |
|---|---|---|---|---|---|---|
| A6.01 | Data model and migrations | 1 | CP-03 | Data model (A4.04) | Migration files | `backend/migrations/` |
| A6.02 | API endpoint implementation | 1 | — | OpenAPI contract (A4.05) and data model | Endpoint handlers | `backend/src/api/` |
| A6.03 | Validation and error responses | 1 | — | Contract error schema and validation rules from stories | Validation layer | `backend/src/validation/` |
| A6.04 | Auth and authorization | 2 | CP-09 | Stories that require sign-in and the security review (A4.11) | Auth module | `backend/src/auth/` |
| A6.05 | Mock data generation | 1 | — | Data model and API contract | Synthetic seed data | `backend/seed/synthetic/` |
| A6.06 | API contract validator | 1 | — | openapi.yaml and running backend responses | Contract validation report | `docs/sdlc/tests/contract-<run>.md` |
| A6.07 | Backend environment config and seed | 1 | — | Environment variable names and seed data | Config template and seed script | `backend/config/` |
| A6.08 | Backend container and deploy config | 1 | — | Backend build and env variable names | Dockerfile and deploy config | `deploy/backend/` |
| A6.09 | BFF layer design | 2 | CP-03 | API contract and UI flows | BFF specification | `docs/sdlc/architecture/bff-spec.md` |
| A6.10 | BFF implementation | 2 | — | BFF specification | BFF source | `backend/src/bff/` |
| A6.11 | External service integration | 2 | CP-03 | External service names and contracts from the ADR | Service clients | `backend/src/integrations/` |

### A7 Test Engineer

| ID | Skill | P | CP | Input | Output | Saved at |
|---|---|---|---|---|---|---|
| A7.01 | Test plan creation | 1 | — | Stories, acceptance criteria, risks, environments | Test plan | `docs/sdlc/tests/test-plan-<ID>.md` |
| A7.02 | Unit test writing | 1 | — | Source files from the PR | Unit test files | `frontend/tests/unit/, backend/tests/unit/` |
| A7.03 | Component testing | 1 | — | Component specs and source | Component test files | `frontend/tests/components/` |
| A7.04 | Integration testing | 1 | — | API contract, data model, running backend | Integration test files | `backend/tests/integration/` |
| A7.05 | End-to-end test scripting (web) | 1 | — | User flows from the UX spec and navigation map | E2E test scripts | `tests/e2e/` |
| A7.06 | Requirement-to-test traceability | 1 | — | Acceptance criteria and tests | Traceability matrix | `docs/sdlc/tests/traceability-<ID>.md` |
| A7.07 | Defect report writing | 1 | — | A failed test with its log | Defect report | `docs/sdlc/tests/defects/BUG-<n>.md` |
| A7.08 | Test results writer | 1 | — | Test runner output | Test results report | `docs/sdlc/tests/results-<run>.md` |
| A7.09 | Quality gate summary | 1 | CP-04 | Test plan, traceability, results, coverage, defects | Quality summary and CP-04 request | `docs/sdlc/tests/quality-summary-<ID>.md` |
| A7.10 | Coverage analysis | 2 | — | Coverage report from the test runner | Coverage analysis | `docs/sdlc/tests/coverage-<run>.md` |
| A7.11 | Accessibility testing | 2 | — | Built screens and accessibility checklist | Accessibility test report | `docs/sdlc/tests/a11y-<run>.md` |
| A7.12 | Test execution and flaky-test handling | 2 | — | Repeated test runs | Stability report | `docs/sdlc/tests/stability-<run>.md` |
| A7.13 | Regression suite maintenance | 2 | — | Code changes and failing tests after the change | Updated tests and change note | `tests/` |
| A7.14 | Device and browser matrix planning | 2 | — | Platform scope from A2.05 | Test matrix | `docs/sdlc/tests/matrix.md` |
| A7.15 | Performance testing | 3 | CP-03 | Performance budget (A4.12) | Performance report | `docs/sdlc/tests/perf-<run>.md` |
| A7.16 | Visual regression | 3 | — | Approved screenshots | Diff report | `tests/visual/` |

### A8 Reviewer & Release

| ID | Skill | P | CP | Input | Output | Saved at |
|---|---|---|---|---|---|---|
| A8.01 | PR code review | 1 | — | PR diff, conventions, ADRs | Review comments | `docs/sdlc/review/<PR>-review.md` |
| A8.02 | Review summary with severity | 1 | — | Review comments | Severity summary | `docs/sdlc/review/<PR>-summary.md` |
| A8.03 | Review checklist enforcement | 1 | — | PR checklist and review checklist from config | Checklist result | `docs/sdlc/review/<PR>-checklist.md` |
| A8.04 | Defect fix loop | 1 | CP-06 | Findings and the developer's fix | Loop record with count | `docs/sdlc/review/<PR>-loops.md` |
| A8.05 | Secrets and credential scan | 1 | — | Diff, config files, logs | Scan report | `docs/sdlc/review/<PR>-secrets.md` |
| A8.06 | UI and design standards review | 1 | — | Code, tokens.json, component specs | Deviation list | `docs/sdlc/review/<PR>-design.md` |
| A8.07 | CI pipeline configuration | 1 | — | Repo build and test commands | CI workflow file | `.github/workflows/ci.yml` |
| A8.08 | Build and deploy automation | 1 | — | Build config, deploy config, environment names | Deploy workflow file | `.github/workflows/deploy.yml` |
| A8.09 | Versioning and changelog | 1 | — | Merged PRs since the last release | CHANGELOG entry | `CHANGELOG.md` |
| A8.10 | Release checklist | 1 | CP-05 | Quality summary (CP-04 GO), security results, changelog, deploy config | Release checklist and CP-05 request | `docs/sdlc/release/checklist-<version>.md` |
| A8.11 | Review consolidation | 2 | — | Outputs of several reviews | Consolidated findings | `docs/sdlc/review/<PR>-consolidated.md` |
| A8.12 | Security review (OWASP ASVS / MASVS) | 2 | CP-09 | Code, auth design, data model | Security findings | `docs/sdlc/review/<PR>-security.md` |
| A8.13 | Dependency vulnerability check | 2 | — | Dependency manifests and lock files | Audit report | `docs/sdlc/review/<PR>-deps.md` |
| A8.14 | Privacy and PII in logs review | 2 | CP-09 | Logging code and analytics calls | PII findings | `docs/sdlc/review/<PR>-pii.md` |
| A8.15 | Architecture conformance review | 2 | — | Code, ADRs, design doc | Conformance findings | `docs/sdlc/review/<PR>-architecture.md` |
| A8.16 | Accessibility review | 2 | — | Built code and screens | Accessibility findings | `docs/sdlc/review/<PR>-a11y.md` |
| A8.17 | Crash and release monitoring setup | 2 | — | Release target and monitoring tool choice (TBD if not set) | Monitoring config | `deploy/monitoring/` |
| A8.18 | Staged rollout and rollback plan | 3 | CP-05 | Release checklist and deploy config | Rollout and rollback plan | `docs/sdlc/release/rollout-<version>.md` |
| A8.19 | Store submission preparation (mobile) | 3 | CP-05 | Store metadata and screenshots | Submission package | `docs/sdlc/release/store/` |
| A8.20 | Code signing and secrets management (mobile) | 3 | — | Certificate and key requirements | Signing setup notes | `docs/sdlc/release/signing.md` |
| A8.21 | OTA update configuration (mobile) | 3 | CP-05 | Release rules for OTA | OTA config and rule | `deploy/ota/` |
| A8.22 | Dependency update automation | 3 | — | Dependency manifests | Update bot config | `.github/dependabot.yml` |
| A8.23 | Performance review | 3 | — | Code and performance budget | Performance findings | `docs/sdlc/review/<PR>-perf.md` |

### Shared Shared skills

| ID | Skill | P | CP | Input | Output | Saved at |
|---|---|---|---|---|---|---|
| S.01 | Source traceability check | 1 | — | Any output file and its source IDs | Traceability report | `docs/sdlc/logs/traceability-<file>.md` |
| S.02 | Assumption and checkpoint log | 1 | All CP | Any gap in a source file | Log entry and checkpoint request | `docs/sdlc/checkpoints/ (via A1.05)` |
| S.03 | Decision request (human) | 1 | All CP | Options with trade-offs | Decision request in a checkpoint file | `docs/sdlc/checkpoints/CP-xx-<name>.md` |
| S.04 | Independent output verification | 1 | — | An output file and the input it used | Verification record: item, PASS/FAIL, reason | `docs/sdlc/logs/verify-<file>.md` |
| S.05 | Documentation writing (templates) | 1 | — | Template from .github/sdlc/templates/ and sources | Filled document | `as set by the calling skill` |
| S.06 | Git operations | 1 | — | Branch, commit or PR request | Branch, commit, PR link, CI status | `git (no file)` |
| S.07 | Task gate (lint, types, unit tests) and commit | 1 | — | Code changes for one task | Task gate result file | `docs/sdlc/build/task-gate-<task-ID>.md` |
| S.08 | Pull request creation | 1 | — | Commits, task ID, test results | PR description | `docs/sdlc/build/pr-<task-ID>.md` |
| S.09 | Bug fixing | 1 | — | Defect report (A7.07) | Fix commit and test | `source files as changed` |
| S.10 | Minimum UI/UX checklist | 1 | — | UI baseline or built screens | Checklist result per screen | `docs/sdlc/design/<ID>/ui-checklist.md` |
| S.11 | Secure coding baseline | 2 | — | Source files in the PR | Secure coding findings | `docs/sdlc/review/<PR>-secure-coding.md` |
| S.12 | Compliance checklist | 2 | CP-09 | Standard to check: OWASP ASVS/MASVS, GDPR/CCPA, store policy | Compliance checklist | `docs/sdlc/review/<ID>-compliance.md` |
| S.13 | Estimation | 3 | — | Story and any team capacity figures (TBD if none) | Estimate per story | `docs/sdlc/stories/<ID>/estimates.md` |

## Decisions before build (CP-00)

1. **D1** Approve 130 skills, 77 in phase 1, or cut.
2. **D2** Approve A6 Backend Engineer replacing BFF Engineer.
3. **D3** Approve stage names Understand / Plan / Build / Verify / Release.
4. **D4** Approve fix-loop limit 3 and the approver roles in Checkpoints.
5. **D5** CONFIRMED 28 Oct 2026: VS Code documents `.github/skills/<name>/SKILL.md`, `.github/agents/*.agent.md`, `.github/prompts/*.prompt.md`, `.github/instructions/*.instructions.md`.

After CP-00 I produce the Claude Code input pack (CSV + markdown + PNG) and the phase 1 build prompt.

## Manual work (what a human does)

**Once, at project start**
1. Copy `.github/` into the repo.
2. Fill `.github/sdlc/config.yml`: approver names per checkpoint, fix-loop limit, Definition of Ready, lint/test commands, coverage threshold, output length limits.
3. Run the `sdlc-bootstrap` prompt (A1.12). It creates `docs/sdlc/` and `kanban.md`. You do not write kanban.md by hand.
4. Drop the story, epic or screenshots into `docs/sdlc/inputs/<ID>/`.
5. Run `sdlc-intake`.

**During the project**
- Start each stage prompt. Nothing runs in the background.
- Answer each checkpoint file: set status, your name, the date.
- Run `sdlc-verify-output` in a new chat when a stage ends (R4).
- Merge PRs (R9: a developer agent does not merge its own PR).
- Supply secret values and env values outside the repo; install the chosen stack's packages when CP-03 is approved.
- Phase 2: grant Figma read access at CP-08.

**At the end**
- Approve CP-05 and run the deploy workflow.

## Why skills are in one flat folder

VS Code discovers project skills only at `.github/skills/<name>/SKILL.md`. A nested layout such as `.github/skills/A2/<name>/` is not documented and may not be found. So the folder is flat, and each folder name is prefixed with the agent ID (`a2-user-story-writing`, `shared-git-operations`) so an agent's skills sort together. Each `.agent.md` lists the skills it owns. The same flat rule applies to `.claude/skills/` and `.agents/skills/`, so the layout ports to other IDEs unchanged.
