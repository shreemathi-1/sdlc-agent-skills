---
name: shared-independent-output-verification
description: "Independent output verification: writes verification record: item, PASS/FAIL, reason to docs/sdlc/logs/verify-<file>.md. Use when working at any stage, as any agent."
---

# Independent output verification (S.04)

## Owner
Shared
## Stage
All
## Phase
1
## Checkpoint
—
## Input (reads)
An output file and the input it used
## Steps
1. Open a new chat with no prior context.
2. Compare the output with the input.
3. Mark each item PASS or FAIL with the reason.
4. Do not fix anything
## Output (writes)
Verification record: item, PASS/FAIL, reason
## Save path
`docs/sdlc/logs/verify-<file>.md`
## Verification
Every item has PASS or FAIL
FAIL any output that does not start with `Skills used:`.
## Checkpoints raised
- none
