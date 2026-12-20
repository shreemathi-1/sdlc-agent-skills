---
name: shared-pull-request-creation
description: "Pull request creation: writes pR description to docs/sdlc/build/pr-<task-ID>.md. Use when in the Build stage, as A5 or A6."
---

# Pull request creation (S.08)

## Owner
Shared
## Stage
Build
## Phase
1
## Checkpoint
—
## Input (reads)
Commits, task ID, test results
## Steps
1. Write the summary, test notes and linked task ID.
2. Attach the task gate result.
3. Open the PR
## Output (writes)
PR description
## Save path
`docs/sdlc/build/pr-<task-ID>.md`
## Verification
CI is green before review starts
## Checkpoints raised
- none
