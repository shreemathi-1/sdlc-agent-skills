---
name: a8-pr-code-review
description: "PR code review: writes review comments to docs/sdlc/review/<PR>-review.md. Use when in the Verify stage, as A8."
---

# PR code review (A8.01)

## Owner
A8
## Stage
Verify
## Phase
1
## Checkpoint
—
## Input (reads)
PR diff, conventions, ADRs
## Steps
1. Read the diff.
2. Check logic, naming and convention rules.
3. Write each comment with its file and line
## Output (writes)
Review comments
## Save path
`docs/sdlc/review/<PR>-review.md`
## Verification
Every comment cites a file and line
## Checkpoints raised
- none
