---
name: a6-backend-environment-config-and-seed
description: "Backend environment config and seed: writes config template and seed script to backend/config/. Use when in the Build stage, as A6."
---

# Backend environment config and seed (A6.07)

## Owner
A6
## Stage
Build
## Phase
1
## Checkpoint
—
## Input (reads)
Environment variable names and seed data
## Steps
1. List variable names with no values.
2. Add a template env file with placeholders.
3. Add a seed script for synthetic data
## Output (writes)
Config template and seed script
## Save path
`backend/config/`
## Verification
Template holds no real values; seed script runs
## Checkpoints raised
- none
