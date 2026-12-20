---
name: a6-mock-data-generation
description: "Mock data generation: writes synthetic seed data to backend/seed/synthetic/. Use when in the Build stage, as A6."
---

# Mock data generation (A6.05)

## Owner
A6
## Stage
Build
## Phase
1
## Checkpoint
—
## Input (reads)
Data model and API contract
## Steps
1. Generate rows that match the model.
2. Label every row SYNTHETIC.
3. Use no real personal data
## Output (writes)
Synthetic seed data
## Save path
`backend/seed/synthetic/`
## Verification
Every seed file has a SYNTHETIC label
## Checkpoints raised
- none
