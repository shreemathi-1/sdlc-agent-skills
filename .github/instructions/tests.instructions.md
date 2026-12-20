---
applyTo: "tests/**"
---

Rules for files under tests/ (see `.github/copilot-instructions.md` for R1–R11):

- Traceability IDs: every test names the acceptance criterion or story ID it verifies, so the traceability matrix (docs/sdlc/tests/traceability-<ID>.md) can map each criterion to test IDs.
- Use the test runner and commands set in `.github/sdlc/config.yml` (`commands.*`).
- Assert the observable result stated in the acceptance criterion, not implementation details.
- A failed test gets a defect report (docs/sdlc/tests/defects/BUG-<n>.md); remove no test without a note.
- Test results are tool output (R7): totals in results files must match the runner output.
- Tests may not change application source beyond test files.
