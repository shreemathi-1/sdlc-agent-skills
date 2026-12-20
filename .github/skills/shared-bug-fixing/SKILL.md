---
name: shared-bug-fixing
description: "Bug fixing: writes fix commit and test to source files as changed. Use when in the Build stage, as A5 or A6."
---

# Bug fixing (S.09)

## Owner
Shared
## Stage
Build
## Phase
1
## Checkpoint
—
## Input (reads)
Defect report (A7.07)
## Steps
1. Reproduce the failure.
2. Find the root cause.
3. Apply a minimal fix.
4. Add a test that fails before and passes after
## Output (writes)
Fix commit and test
## Save path
`source files as changed`
## Verification
The new test fails before the fix and passes after
## Checkpoints raised
- none
