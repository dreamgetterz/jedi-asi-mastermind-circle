# EXAMPLE-TASK-01 — Fictional walkthrough

All events, source material and filenames below are invented for practice.

1. **OPEN · DIRECT** — The manager AI asks Gemini to identify the button in a mock video, then requests one help sentence in `help.md`. Preserve the exact button label. No other draft files may change.
2. **CLAIMED · Gemini** — The mock clip at 00:08 shows “Save draft”. Gemini records the observation and returns the card to OPEN for Codex.
3. **CLAIMED · Codex** — No conflicting claim. Revision 1 of `help.md` reads “Select Save draft to keep your changes.” One sentence, exact label. Codex releases the card to OPEN for Claude.
4. **CLAIMED · Claude · CLEAR** — Independently compared revision 1 with the mock frame. Capitalization matches, one sentence, only the assigned draft changed. Returns the card to OPEN for manager review.
5. **CLAIMED · Manager AI · READY** — Scope and review match revision 1. Waits for you.
6. **DONE** — You approve revision 1 on 2026-01-05. The manager AI records the decision with this note as proof. Draft stays local.
