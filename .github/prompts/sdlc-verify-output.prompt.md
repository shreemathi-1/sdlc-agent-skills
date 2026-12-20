---
mode: agent
description: "Run shared skill S.04 (independent output verification) on one output file and its inputs, in a fresh chat."
---

Run this prompt in a fresh chat with no prior context (R4). Apply shared skill S.04 by name: shared-independent-output-verification.

1. Ask for (or take from the user's message) exactly two things: the path of one output file and the paths of the input files it was built from. Read only those files.
2. Compare the output with the input, item by item. Mark each item PASS or FAIL with the reason. FAIL any output that does not start with `Skills used:`. Do not fix anything.
3. Write the verification record (item, PASS/FAIL, reason) to `docs/sdlc/logs/verify-<file>.md`, starting with `Skills used: shared-independent-output-verification` and ending with a Checkpoints raised section.
4. Report the overall result so A1 can record the handoff (a1-handoff-recorder requires PASS).
