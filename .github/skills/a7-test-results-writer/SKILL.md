---
name: a7-test-results-writer
description: "Test results writer: writes test results report to docs/sdlc/tests/results-<run>.md. Use when in the Verify stage, as A7."
---

# Test results writer (A7.08)

## Owner
A7
## Stage
Verify
## Phase
1
## Checkpoint
—
## Input (reads)
Test runner output
## Steps
1. Count passed, failed, skipped.
2. Link each failure to a defect.
3. Write the report
## Output (writes)
Test results report
## Save path
`docs/sdlc/tests/results-<run>.md`
## Verification
Totals match the runner output
## Checkpoints raised
- none
