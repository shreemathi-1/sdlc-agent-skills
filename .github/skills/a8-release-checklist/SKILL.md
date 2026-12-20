---
name: a8-release-checklist
description: "Release checklist: writes release checklist and CP-05 request to docs/sdlc/release/checklist-<version>.md. Use when in the Release stage, as A8."
---

# Release checklist (A8.10)

## Owner
A8
## Stage
Release
## Phase
1
## Checkpoint
CP-05
## Input (reads)
Quality summary (CP-04 GO), security results, changelog, deploy config
## Steps
1. Check each item: tests green, CP-04 GO recorded, secrets scan clean, config reviewed, rollback plan written.
2. Mark evidence per item.
3. Request CP-05 from the named approver
## Output (writes)
Release checklist and CP-05 request
## Save path
`docs/sdlc/release/checklist-<version>.md`
## Verification
Every item has evidence; the agent does not approve
## Checkpoints raised
- none
