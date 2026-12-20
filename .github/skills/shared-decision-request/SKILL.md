---
name: shared-decision-request
description: "Decision request (human): writes decision request in a checkpoint file to docs/sdlc/checkpoints/CP-xx-<name>.md. Use when working at any stage, as any agent."
---

# Decision request (human) (S.03)

## Owner
Shared
## Stage
All
## Phase
1
## Checkpoint
All CP
## Input (reads)
Options with trade-offs
## Steps
1. Write each option with its trade-off.
2. Give the PROPOSED default and reason.
3. Stop until a named person decides
## Output (writes)
Decision request in a checkpoint file
## Save path
`docs/sdlc/checkpoints/CP-xx-<name>.md`
## Verification
Request names who decides and what file they read
## Checkpoints raised
- none
