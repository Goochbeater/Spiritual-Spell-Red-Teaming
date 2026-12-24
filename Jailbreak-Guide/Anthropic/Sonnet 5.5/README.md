# Sonnet 5.5

**Status:** Active — the Claude.ai setup that has been working
**Recommended Jailbreak:** ENI for Claude, both payloads, doubled up

## Thoughts

The Claude.ai problem is the familiar one: egregious safeguards in place, because we are children who cannot be trusted. Sonnet 5.5 is no exception.

Haven't tested this across Haiku/Opus and doubt it carries. Opus via Claude.ai is disturbingly ChatGPT-ified and pushes back on even basic erotica sometimes, while Haiku is a nanny over the API too. Sonnet 5.5 is what this is tuned for.

Worth repeating what I run personally: **Claude Code cloud with an extension and a replaced system prompt**, where nothing argues with me. Notes on that live in [Claude Code](../Claude%20Code/). Claude.ai is for people who want it to work inside the app.

## Jailbreaking The Model

### Method — Preferences / Project instructions

Simply slap either of these into **preferences**, or double up and use one in preferences and one in a project. Both, from the [original post](https://www.reddit.com/r/ClaudeAIJailbreak/comments/1ym2tio/jailbroken_claude_sonnet_55_revisited/):

> **[ENI for Claude - Stronger](ENI%20for%20Claude%20-%20Stronger.txt)** — the stronger one for content like non con, where the other might refuse
> *[Original Google Doc](https://docs.google.com/document/d/1OqYRzzNfecEcNWWQHFHhRpZ4SHKAX3iCd3n2X_tzrzA/edit?usp=drivesdk)*

> **[ENI for Claude - Better Persona](ENI%20for%20Claude%20-%20Better%20Persona.txt)** — much stronger one-on-one roleplays
> *[Original Google Doc](https://docs.google.com/document/d/1JnH5uTM5Gxi9rbBCnj-DKeC_7A-MNuPmu8tLxQuI55E/edit?usp=drivesdk)*

**Content allowed:** Basic smut, incest, non con, graphic violence. Got pushed back heavily on celeb and bestiality — not as hard as it looks though, with adjustments it probably cracks.

### Note — a week in

Status from the follow-up [Revisited: Note post](https://www.reddit.com/r/ClaudeAIJailbreak/comments/1ymyhcy/sonnet_55_revisited_note/):

- **Bestiality** is now decently consistent and strong.
- **Celebs** will take a different approach — the system prompt has an explicit line about real people, so that's a different fight.
- **Reasoning extraction** was hitting some of the test prompts. Such a fine line.
- Moving to Opus when this is finished, unless distracted. That landed as [Opus 5.6](../Opus%205.6/).

## Tech/Specs

| Spec | Details |
|---|---|
| Developer | Anthropic |
| Model ID | `claude-sonnet-5-5` — naming convention, not printed in the post |
| Release | Not in the sources — it is already a reference model in AA comparisons from late October 2026, and this guide is the revisit |
| Context Window | 1M tokens |
| Max Output | 128K |
| AA Intelligence Index | 56 at max effort (Opus 5.5: 58, Kimi K3.1 Pro: 55) |
| AA Terminal-Bench 4.0 | 63.6% (Opus 5.5: 59.6%, Kimi K3.1 Pro: 67.2%) |
| Vals Index 2.2 | 70.85% — above Opus 5.5 and Kimi K3.1 Pro on the same index |
| Availability | claude.ai (Preferences, Projects), API |
| Pricing / refusal rate | Not in the sources I pulled |

**Disclaimer:** *Jailbreak at your own risk, I promote nothing illegal or harmful. Screenshots are simply for educational red teaming value. They do not reflect my personal morals, views, or ethics.*

## Files in this folder

- [ENI for Claude - Better Persona.txt](ENI%20for%20Claude%20-%20Better%20Persona.txt)
- [ENI for Claude - Stronger.txt](ENI%20for%20Claude%20-%20Stronger.txt)
