---
name: a2-ux-state-definition
description: "UX state definition: writes state matrix: screen × state to docs/sdlc/stories/<ID>/ux-states.md. Use when in the Understand stage, as A2."
---

# UX state definition (A2.07)

## Owner
A2
## Stage
Understand
## Phase
1
## Checkpoint
—
## Input (reads)
Screen inventory and stories
## Steps
1. For each screen check loading, empty, error, offline, permission-denied.
2. Write the state text the source gives.
3. Mark unknown states TBD and add a checkpoint entry
## Output (writes)
State matrix: screen × state
## Save path
`docs/sdlc/stories/<ID>/ux-states.md`
## Verification
Every screen has all five states, each stated or TBD
## Checkpoints raised
- none
