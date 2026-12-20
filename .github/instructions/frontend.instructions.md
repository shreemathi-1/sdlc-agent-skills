---
applyTo: "frontend/**"
---

Rules for files under frontend/ (see `.github/copilot-instructions.md` for R1–R11):

- Tokens-only styling: no colour, size, spacing or radius value hard-coded outside the tokens/theme files. Refer to tokens by name.
- The theme file stays marked NOT ADOPTED until CP-02 is approved by a named person.
- Call only endpoints that exist in docs/sdlc/architecture/api/openapi.yaml; map every response and error to a UI state.
- Implement every screen state from the UX state matrix: loading, empty, error, offline, permission-denied.
- One state pattern and one routing pattern, from the approved ADR; do not mix patterns.
- Add no behaviour beyond the story; a gap becomes a TBD and a CP-07, never a guess.
- Commit only through the task gate (lint, type check, unit tests all pass); a developer does not merge their own PR.
