---
name: a1-stage-gate-check
description: "Stage gate check: writes gate result table: criterion, pass/fail, evidence path to docs/sdlc/logs/gate-<ID>-<column>.md. Use when working at any stage, as A1."
---

# Stage gate check (A1.03)

## Owner
A1
## Stage
All
## Phase
1
## Checkpoint
CP-01..CP-05 trigger
## Input (reads)
Item ID, current column, exit criteria (from kanban.md Columns table), evidence files
## Steps
1. Read the exit criteria for the column.
2. Find evidence for each criterion.
3. Mark each criterion pass or fail with the evidence path.
4. Return the result to A1.01
## Output (writes)
Gate result table: criterion, pass/fail, evidence path
## Save path
`docs/sdlc/logs/gate-<ID>-<column>.md`
## Verification
Each criterion has pass/fail and an evidence path
## Checkpoints raised
- none
