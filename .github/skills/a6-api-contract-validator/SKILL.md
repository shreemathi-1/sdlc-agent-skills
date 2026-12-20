---
name: a6-api-contract-validator
description: "API contract validator: writes contract validation report to docs/sdlc/tests/contract-<run>.md. Use when in the Verify stage, as A6."
---

# API contract validator (A6.06)

## Owner
A6
## Stage
Verify
## Phase
1
## Checkpoint
—
## Input (reads)
openapi.yaml and running backend responses
## Steps
1. Run the OpenAPI linter on the contract.
2. Call each endpoint with a test request.
3. Compare each response with its schema
## Output (writes)
Contract validation report
## Save path
`docs/sdlc/tests/contract-<run>.md`
## Verification
Linter and response checks both pass
## Checkpoints raised
- none
