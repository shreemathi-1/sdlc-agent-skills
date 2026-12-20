---
applyTo: "backend/**"
---

Rules for files under backend/ (see `.github/copilot-instructions.md` for R1–R11):

- No secrets in files: environment variable names and secret references only, never values. A template env file holds placeholders.
- Implement only operations defined in docs/sdlc/architecture/api/openapi.yaml; return the contract error shape on every failure.
- Validate every input field against its story rule; each rule has a test that fails on bad input.
- Seed data is synthetic: every seed file carries a SYNTHETIC label and no real personal data.
- Log no personal data.
- Migrations follow docs/sdlc/architecture/data-model.md and must run on an empty database.
- Commit only through the task gate (lint, type check, unit tests all pass); a developer does not merge their own PR.
