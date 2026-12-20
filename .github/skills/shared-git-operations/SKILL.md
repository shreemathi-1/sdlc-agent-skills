---
name: shared-git-operations
description: "Git operations: writes branch, commit, PR link, CI status to git (no file). Use when working at any stage, as A1 or A5 or A6 or A8."
---

# Git operations (S.06)

## Owner
Shared
## Stage
All
## Phase
1
## Checkpoint
—
## Input (reads)
Branch, commit or PR request
## Steps
1. Create the branch named <type>/<task-ID>.
2. Commit with a conventional message.
3. Open the PR.
4. Read CI status. Only A1 commits docs/sdlc/kanban.md
5. Commits and PRs use the repo's git user. Never add Co-Authored-By, Generated-with or any AI attribution line.
## Output (writes)
Branch, commit, PR link, CI status
## Save path
`git (no file)`
## Verification
CI status is recorded in the handoff file
## Checkpoints raised
- none
