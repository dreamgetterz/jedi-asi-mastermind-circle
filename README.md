# Jedi ASI Mastermind Circle

By Jedi ASI Agency

Run ChatGPT, Claude, Gemini and a manager AI as one team.

Use this folder as a shared Markdown workspace. You relay each assignment and its latest files manually. A text editor is enough to rehearse. For a live task, provide your own tool access and share only approved material.

| Member | Responsibility |
| --- | --- |
| Manager AI | Define acceptance checks, delegate and decide readiness |
| Gemini | Extract evidence from video, long documents and research |
| ChatGPT (Codex) | Build and verify a scoped change |
| Claude (Claude Code) | Review the change independently and report findings |

You approve the outcome. Keep drafts local during the exercise.

## What's in this repo

- [AGENTS.md](AGENTS.md) gives ChatGPT (Codex) its build instructions.
- [CLAUDE.md](CLAUDE.md) gives Claude Code its independent review instructions.
- [GEMINI.md](GEMINI.md) gives Gemini its research instructions.
- [TEAM-BRIEF.md](TEAM-BRIEF.md) holds project rules and decisions waiting on you.
- [HANDOFF.md](HANDOFF.md) tracks open, claimed and completed tasks.
- [TEAM-SCORECARD.md](TEAM-SCORECARD.md) records review outcomes and fix rounds.
- [notes/](notes/README.md) holds handoff evidence and a fictional example.
- [docs/](docs/protocol.md) explains the workflow and review verdicts.

## 10-minute quick start

1. **Minutes 0–2** — Read [the fictional example](notes/EXAMPLE-TASK-01.md). Fill in [the brief](TEAM-BRIEF.md) with a practice project. Use a fictional source line such as “The menu says Save draft.”
2. **Minutes 2–4** — Have the manager AI create an **OPEN · DIRECT** card for Gemini on the [board](HANDOFF.md) with a fresh ID, the source line, one allowed file (`help.md`) and an exact-label check. Gemini checks for overlap, claims the card, records the exact label in a note and shares it with the manager AI for planning. Once the manager AI confirms the plan, Gemini returns the card to OPEN for Codex.
3. **Minutes 4–6** — Have Codex check for overlap, claim the card, write one help sentence and record the check in [a note](notes/README.md).
4. **Minutes 6–8** — Give Claude the source, card and draft. Ask for a separate review note using [the verdicts](docs/verdicts.md). Route any issues back through [the protocol](docs/protocol.md).
5. **Minutes 8–10** — Have the manager AI check the evidence. Record your decision. Close only if approved. Leave unresolved work on the board.

The [blank scorecard](TEAM-SCORECARD.md) is optional. See [sample change summaries](examples/commit-messages.md), [push refresh concept](docs/push-refresh.md) and [kit status](docs/upgrade.md). No automation is installed.

Licensed under the [MIT License](LICENSE).
