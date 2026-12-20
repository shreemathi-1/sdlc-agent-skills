---
name: a4-design-doc-writer
description: "Design doc writer: writes design document to docs/sdlc/architecture/design-doc-<ID>.md. Use when in the Plan stage, as A4."
---

# Design doc writer (A4.08)

## Owner
A4
## Stage
Plan
## Phase
1
## Checkpoint
CP-02, CP-03
## Input (reads)
ADRs, navigation, API contract, data model, UI baseline
## Steps
1. Collect the approved parts.
2. Write one design doc with a section per part.
3. Add a section of TBD items
## Output (writes)
Design document
## Save path
`docs/sdlc/architecture/design-doc-<ID>.md`
## Verification
Every section cites its source file
## Checkpoints raised
- none
