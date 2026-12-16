# Jedi ASI Mastermind Circle

By Jedi ASI Agency

Run Grok, ChatGPT, Claude and Gemini as one team.

**You decide what each AI does**, based on what you think each one is best at. Grok, ChatGPT, Claude and Gemini are the Big 4, and **any model can be connected and used** in the circle.

Use this folder as a shared Markdown workspace. You relay each assignment and its latest files manually. A text editor is enough to rehearse. For a live task, provide your own tool access and share only approved material.

## Pick your roles

The circle has four jobs: **lead**, **builder**, **reviewer** and **researcher**. You assign them. Give each AI the job you think it is best at, and swap jobs whenever you like. Any of the four can wear the lead (manager) hat.

| Job | What the job covers |
| --- | --- |
| Lead (manager) | Define acceptance checks, delegate and decide readiness |
| Researcher | Extract evidence from video, long documents and research |
| Builder | Build and verify a scoped change |
| Reviewer | Review the change independently and report findings |

One example setup: Grok leads, ChatGPT builds, Claude reviews and Gemini researches. It is only an example.

| Member (Big 4) | Your role for it |
| --- | --- |
| Grok | <you choose> |
| ChatGPT | <you choose> |
| Claude | <you choose> |
| Gemini | <you choose> |
| Any other model | <you choose> |

You approve the outcome. Keep drafts local during the exercise.

## What's in this repo

- [AGENTS.md](AGENTS.md) holds the builder instructions. Give it to whichever AI you pick to build.
- [CLAUDE.md](CLAUDE.md) holds the independent reviewer instructions. Give it to whichever AI you pick to review.
- [GEMINI.md](GEMINI.md) holds the researcher instructions. Give it to whichever AI you pick to research.
- [GROK.md](GROK.md) holds the lead (manager) instructions. Give it to whichever AI you pick to lead. In our example setup, that is Grok.
- [TEAM-BRIEF.md](TEAM-BRIEF.md) holds project rules and decisions waiting on you.
- [HANDOFF.md](HANDOFF.md) tracks open, claimed and completed tasks.
- [TEAM-SCORECARD.md](TEAM-SCORECARD.md) records review outcomes and fix rounds.
- [notes/](notes/README.md) holds handoff evidence and a fictional example.
- [docs/](docs/protocol.md) explains the workflow and review verdicts.

## 10-minute quick start

1. **Minutes 0–2** — Read [the fictional example](notes/EXAMPLE-TASK-01.md). Fill in [the brief](TEAM-BRIEF.md) with a practice project. Use a fictional source line such as “The menu says Save draft.”
2. **Minutes 2–4** — This quick start follows the example setup above (Grok leads, Gemini researches, ChatGPT builds, Claude reviews). Swap in your own picks if your split is different. Have your lead AI (Grok in this example) create an **OPEN · DIRECT** card for your researcher (Gemini in this example) on the [board](HANDOFF.md) with a fresh ID, the source line, one allowed file (`help.md`) and an exact-label check. Gemini checks for overlap, claims the card, records the exact label in a note and shares it with the lead AI for planning. Once the lead AI confirms the plan, the researcher returns the card to OPEN for your builder (ChatGPT in this example).
3. **Minutes 4–6** — Have your builder (ChatGPT in this example) check for overlap, claim the card, write one help sentence and record the check in [a note](notes/README.md).
4. **Minutes 6–8** — Give your reviewer (Claude in this example) the source, card and draft. Ask for a separate review note using [the verdicts](docs/verdicts.md). Route any issues back through [the protocol](docs/protocol.md).
5. **Minutes 8–10** — Have your lead AI (Grok in this example) check the evidence. Record your decision. Close only if approved. Leave unresolved work on the board.

The [blank scorecard](TEAM-SCORECARD.md) is optional. See [sample change summaries](examples/commit-messages.md), [push refresh concept](docs/push-refresh.md) and [kit status](docs/upgrade.md). No automation is installed.

Licensed under the [MIT License](LICENSE).
