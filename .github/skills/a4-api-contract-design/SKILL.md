---
name: a4-api-contract-design
description: "API contract design (OpenAPI): writes openapi.yaml to docs/sdlc/architecture/api/openapi.yaml. Use when in the Plan stage, as A4."
---

# API contract design (OpenAPI) (A4.05)

## Owner
A4
## Stage
Plan
## Phase
1
## Checkpoint
CP-03
## Input (reads)
Data model, user flows from the UX spec
## Steps
1. List endpoints required by each flow.
2. Write request and response schemas.
3. Define error responses.
4. Save as OpenAPI 3
## Output (writes)
openapi.yaml
## Save path
`docs/sdlc/architecture/api/openapi.yaml`
## Verification
Contract passes the linter (A6.06)
## Checkpoints raised
- none
