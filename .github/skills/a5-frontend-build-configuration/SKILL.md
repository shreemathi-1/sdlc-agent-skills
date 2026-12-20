---
name: a5-frontend-build-configuration
description: "Frontend build configuration: writes build config and build log to frontend/ (build config files). Use when in the Build stage, as A5."
---

# Frontend build configuration (A5.06)

## Owner
A5
## Stage
Build
## Phase
1
## Checkpoint
—
## Input (reads)
Stack from the ADR, environment variable list
## Steps
1. Set build tool settings for the stack.
2. Add env variable names with no values.
3. Run the build
## Output (writes)
Build config and build log
## Save path
`frontend/ (build config files)`
## Verification
Build succeeds on a clean checkout
## Checkpoints raised
- none
