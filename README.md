<p align="center"><img src="assets/jedi-knight-hero.webp" width="420" alt="Jedi knight in a dark futuristic city, the Jedi shield emblem on the cape, holding a blue lightsaber"></p>

<p align="center"><img src="assets/jedi-logo-full.webp" width="170" alt="Jedi AI Agency logo: silver shield with a glowing blue lightsaber"></p>

# Jedi ASI Mastermind Circle

Created by Troy J Davis, from Jedi Labs, Jedi ASI Agency

> **Ever find yourself wanting a second opinion — copy-pasting back and forth between ChatGPT and Claude (or vice versa), wasting your time trying to see who comes up with the best ideas to get the best outcome?**

Run **Grok, ChatGPT, Claude, Gemini and Muse** as one team. Instead of using one AI, or copy-pasting between them, you pick **1 AI as your Main Leader**, and **the other 4 run their specialties**.

**Any other model can be connected too.**

See it in action: https://jedi-asi-mastermind-circle.vercel.app/

Use this folder as a shared Markdown workspace. You relay each assignment and its latest files manually. A text editor is enough to rehearse. For a live task, provide your own tool access and share only approved material.

## Pick 1 Main Leader. The other 4 run their specialties.

1. **Pick 1 AI as your Main Leader.** The leader sets priorities, hands out tasks, and reviews the work before it reaches you.
2. **The other 4 each do what they do best** (their usual specialties are below).
3. **Swap your leader or reassign roles anytime.** You make the final call.

```mermaid
flowchart TD
    YOU["You: make the final call"] --> LEAD["★ MAIN LEADER<br/>Your pick of the 5<br/>Sets priorities, hands out tasks,<br/>reviews work before it reaches you"]
    LEAD --> M["Muse<br/>Social Posting, Engagement & Scraping"]
    LEAD --> C["ChatGPT<br/>Heavy Writing, Strategy & Research"]
    LEAD --> L["Claude<br/>Coding, Builds & Deep Audits"]
    LEAD --> G["Gemini<br/>Video, Long Docs & Research"]
    LEAD --> K["Grok<br/>Real-Time Intel, Strategy & Coordination"]
```

The chart shows one example, with Grok as the Main Leader. Swap in any of the five as your leader; whichever AI leads, the others keep doing what they do best unless you reassign them.

| Member | Usually best at | Job when it is not the leader |
| --- | --- | --- |
| **Muse** | Social Posting, Engagement & Scraping | Social specialist: plans posts, engagement and data gathering as drafts for your approval |
| **ChatGPT** | Heavy Writing, Strategy & Research | Builder: writes and builds the scoped draft |
| **Claude** | Coding, Builds & Deep Audits | Reviewer: reviews the draft independently and reports findings |
| **Gemini** | Video, Long Docs & Research | Researcher: pulls evidence from video, long documents and research |
| **Grok** | Real-Time Intel, Strategy & Coordination | Real-time intel: current information, strategy input and coordination checks |
| Any other model | <you choose> | <you choose> |

Inside the workflow, the circle still has four jobs: **lead**, **builder**, **reviewer** and **researcher**. Your Main Leader takes the lead job. The others take the builder, reviewer and researcher jobs, and the remaining specialists (for example Muse and Grok in the example above) support with their own strengths. You approve the outcome. Keep drafts local during the exercise.

## What's in this repo

- [GROK.md](GROK.md) holds the Main Leader instructions. Give it to whichever AI you pick as your Main Leader.
- [AGENTS.md](AGENTS.md) holds the builder instructions. Give it to whichever AI you pick to build (usually ChatGPT).
- [CLAUDE.md](CLAUDE.md) holds the independent reviewer instructions. Give it to whichever AI you pick to review (usually Claude).
- [GEMINI.md](GEMINI.md) holds the researcher instructions. Give it to whichever AI you pick to research (usually Gemini).
- [MUSE.md](MUSE.md) holds the social specialist instructions: posting drafts, engagement and scraping. Give it to Muse, or to whichever AI you pick for social work.
- [TEAM-BRIEF.md](TEAM-BRIEF.md) holds project rules, your Main Leader pick and decisions waiting on you.
- [HANDOFF.md](HANDOFF.md) tracks open, claimed and completed tasks.
- [TEAM-SCORECARD.md](TEAM-SCORECARD.md) records review outcomes and fix rounds.
- [notes/](notes/README.md) holds handoff evidence and a fictional example.
- [docs/](docs/protocol.md) explains the workflow and review verdicts.

## 10-minute quick start

1. **Minutes 0–2** — Read [the fictional example](notes/EXAMPLE-TASK-01.md). Fill in [the brief](TEAM-BRIEF.md) with a practice project and write down your Main Leader. Use a fictional source line such as “The menu says Save draft.”
2. **Minutes 2–4** — This quick start follows the example setup above (Grok leads, Gemini researches, ChatGPT builds, Claude reviews; Muse drafts the social post from the approved result). Swap in your own picks if your split is different. Have your Main Leader (Grok in this example) create an **OPEN · DIRECT** card for your researcher (Gemini in this example) on the [board](HANDOFF.md) with a fresh ID, the source line, one allowed file (`help.md`) and an exact-label check. Gemini checks for overlap, claims the card, records the exact label in a note and shares it with the Main Leader for planning. Once the Main Leader confirms the plan, the researcher returns the card to OPEN for your builder (ChatGPT in this example).
3. **Minutes 4–6** — Have your builder (ChatGPT in this example) check for overlap, claim the card, write one help sentence and record the check in [a note](notes/README.md).
4. **Minutes 6–8** — Give your reviewer (Claude in this example) the source, card and draft. Ask for a separate review note using [the verdicts](docs/verdicts.md). Route any issues back through [the protocol](docs/protocol.md).
5. **Minutes 8–10** — Have your Main Leader (Grok in this example) check the evidence. Record your decision. Close only if approved. Leave unresolved work on the board. If the result becomes a post, your social specialist (Muse in this example) drafts it for your approval and never posts it.

The [blank scorecard](TEAM-SCORECARD.md) is optional. See [sample change summaries](examples/commit-messages.md), [push refresh concept](docs/push-refresh.md) and [kit status](docs/upgrade.md). No automation is installed.

Full playbook, prompts and templates: the $49 kit and $79 bundle are at https://jedi-asi-mastermind-circle.vercel.app/

---

Created by Troy J Davis, from Jedi Labs, Jedi ASI Agency · Licensed under the [MIT License](LICENSE).
