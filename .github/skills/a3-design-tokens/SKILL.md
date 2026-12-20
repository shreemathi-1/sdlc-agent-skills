---
name: a3-design-tokens
description: "Design tokens (extracted or PROPOSED): writes tokens.json with reason and source per token to docs/sdlc/design/<ID>/tokens.json. Use when in the Plan stage, as A3."
---

# Design tokens (extracted or PROPOSED) (A3.04)

## Owner
A3
## Stage
Plan
## Phase
1
## Checkpoint
CP-02
## Input (reads)
Extracted design values (A3.02) or PROPOSED defaults
## Steps
1. Set colour, type scale, spacing and radius tokens.
2. Give each token a reason or source.
3. Check text contrast against 4.5:1 with a tool.
4. Save as JSON
## Output (writes)
tokens.json with reason and source per token
## Save path
`docs/sdlc/design/<ID>/tokens.json`
## Verification
Every text colour pair passes 4.5:1 per the tool output
## Checkpoints raised
- none
