---
name: shared-task-gate-and-commit
description: "Task gate (lint, types, unit tests) and commit: writes task gate result file to docs/sdlc/build/task-gate-<task-ID>.md. Use when in the Build stage, as A5 or A6."
---

# Task gate (lint, types, unit tests) and commit (S.07)

## Owner
Shared
## Stage
Build
## Phase
1
## Checkpoint
—
## Input (reads)
Code changes for one task
## Steps
1. Run lint.
2. Run the type check.
3. Run the unit tests.
4. Commit only if all three pass
## Output (writes)
Task gate result file
## Save path
`docs/sdlc/build/task-gate-<task-ID>.md`
## Verification
All three results are recorded as pass
## Checkpoints raised
- none
