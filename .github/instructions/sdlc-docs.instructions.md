---
applyTo: "docs/sdlc/**"
---

Rules for files under docs/sdlc/ (see `.github/copilot-instructions.md` for R1–R11):

- Start every file with `Skills used:` followed by the names of the skills applied.
- End every file with a `Checkpoints raised` section, even if empty (R8).
- Write TBD for any value the source does not give, and raise CP-07 (R2). Never guess.
- Mark every agent-chosen default PROPOSED with a reason (R10).
- Cite a source on every item: input ID, file, line or screenshot region (R1).
- Cite files by path; do not paste their content (R11). Keep each file under `limits.output_max_lines` in `.github/sdlc/config.yml`.
- Only A1 writes docs/sdlc/kanban.md and checkpoint Status values; agents write Status OPEN only (R5).
