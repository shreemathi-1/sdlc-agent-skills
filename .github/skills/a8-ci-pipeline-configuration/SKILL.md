---
name: a8-ci-pipeline-configuration
description: "CI pipeline configuration: writes cI workflow file to .github/workflows/ci.yml. Use when in the Release stage, as A8."
---

# CI pipeline configuration (A8.07)

## Owner
A8
## Stage
Release
## Phase
1
## Checkpoint
—
## Input (reads)
Repo build and test commands
## Steps
1. Write a workflow for lint, test and build on each PR.
2. Use secrets references only.
3. Run it on a test PR
## Output (writes)
CI workflow file
## Save path
`.github/workflows/ci.yml`
## Verification
Workflow passes on the test PR
## Checkpoints raised
- none
