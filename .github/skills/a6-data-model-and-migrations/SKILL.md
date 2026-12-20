---
name: a6-data-model-and-migrations
description: "Data model and migrations: writes migration files to backend/migrations/. Use when in the Build stage, as A6."
---

# Data model and migrations (A6.01)

## Owner
A6
## Stage
Build
## Phase
1
## Checkpoint
CP-03
## Input (reads)
Data model (A4.04)
## Steps
1. Write a migration per entity.
2. Add keys and constraints from the data model.
3. Run the migration on an empty database
## Output (writes)
Migration files
## Save path
`backend/migrations/`
## Verification
Migration runs on an empty database with no error
## Checkpoints raised
- none
