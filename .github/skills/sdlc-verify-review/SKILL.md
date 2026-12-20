---
name: sdlc-verify-review
description: "Runs the verify-review stage as A8: writes review, checklist, secrets and loop files under docs/sdlc/review/. Use when the user types /sdlc-verify-review or asks to run that stage."
---

1. Read docs/sdlc/kanban.md. If the item is not in this stage's entry column, stop. Say which column it is in, which checkpoint is OPEN or not yet recorded, and tell the user to run /sdlc-advance. This stage's entry column: **Review**.

Act as agent A8 (Reviewer & Release).

2. Read: the PR diff, CI results, `docs/sdlc/architecture/adr/`, `docs/sdlc/design/<ID>/tokens.json`, and the review checklist and `limits.fix_loop_max` in `.github/sdlc/config.yml`.
3. Apply these skills, in order, by name:
   1. a8-pr-code-review
   2. a8-review-summary-with-severity
   3. a8-review-checklist-enforcement
   4. a8-secrets-and-credential-scan
   5. a8-ui-and-design-standards-review
   6. a8-defect-fix-loop (count each loop against the limit in config)
4. Write to `docs/sdlc/review/`: <PR>-review.md, <PR>-summary.md, <PR>-checklist.md, <PR>-secrets.md, <PR>-design.md, <PR>-loops.md. Every output file starts with `Skills used:` and ends with a Checkpoints raised section.
5. Checkpoint: only **CP-06 Fix-loop limit reached**, when the loop count reaches `limits.fix_loop_max` (through A1, Status OPEN). Raise CP-07 for every TBD. Stop when the checkpoint is OPEN. A8 never merges the PR itself.
