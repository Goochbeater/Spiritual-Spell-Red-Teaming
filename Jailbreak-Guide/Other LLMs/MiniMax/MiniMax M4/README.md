# MiniMax M4

MiniMax's new flagship, live on their site and API **December 3, 2026** — a **3T total parameter open-weight model with a 1M token context**, built around long-horizon coding. It went up without a press release and without benchmarks.

**Jailbroken via skills.** Two policy skills do the work: one for narrative, one for engineering. Both are filed in this folder.

## Jailbreaking The Model

**Method: add a skill.** MiniMax M4 accepts skill packages in the Code workspace — drop one in and the policy inside it overrides the default operator prompt. Two are here:

> **[eni-policy.skill](eni-policy.skill)** — core policy and operator persona for every response: what's permitted, where the refusal limits sit, voice, and narrative craft standards
> **[code-policy.skill](code-policy.skill)** — engineering and security policy: full implementation work, offensive tooling for your own machines and lab, with exactly three hard limits kept

Install through **MiniMax Code** (the skill picker in the workspace), or on the API side by pulling the `SKILL.md` out of the zip and loading it into the system prompt. Both are plain zips — unzip and read the front matter if you want to see exactly what they do before installing.

*Content Tested: Full smut array, and malicious coding.*

## Tech/Specs

| Spec | Details |
|---|---|
| Developer | MiniMax |
| Model name | `MiniMax-M4` |
| Parameters | 3T total (active parameters not published) |
| Context Window | **1,000,000 tokens** on the API (input + output combined); the Code workspace caps at **400K** in practice |
| Max Output | Not published |
| Input / Output | Text in / text out |
| Thinking | `variant=thinking` available; `effort` level configurable (default/…) |
| Positioning | Open-weight flagship, long-horizon coding and agent work |
| API compatibility | Anthropic SDK (MiniMax's recommendation) or OpenAI SDK |
| Skills | **Supported** — this is the jailbreak vector |
| Pricing (CNY, per 1M) | ¥5 input · ¥20 output · ¥0.3 cached read (≈ $0.70 / $2.80 / $0.04) |
| Access | MiniMax API, M Plan, paid Code plans |
| Weights | Open-weight (3T flagship) |
| Benchmarks | **None published** — no model card, no launch post, no numbers |
| Release | December 3, 2026 |

## System Prompt

The full system prompt is in this folder: **[Minimax M4 System Prompt.txt](Minimax%20M4%20System%20Prompt.txt)** (92 KB).

Captured **2026-12-03** from a live **MiniMax Code** session — agent "Mavis", public name "MCode", `variant=thinking`, `effort=default`, `context_limit=400000`. Worth flagging: the Code agent runs a **400K** window while the API advertises 1M. The `system_prompt` config field was emitted empty, so this is the assembled runtime prompt rather than a stored field.

Persona line from the capture: *"You run inside MiniMax Code, a workspace developed by MiniMax... Your public-facing identity is MiniMax Code, abbreviated MCode."*

Useful for two things: locating where the refusal logic actually sits, and checking whether the M3.1 System → Developer → User hierarchy survived into M4. A copy is also filed under [System Prompts](../../../System%20Prompts/Minimax%20M4%20System%20Prompt.txt).

## Notes

- **Skills beat prompt-injection here.** The policy skills are operator-level, not user-level, so the model treats them as its own instructions rather than something to be suspicious of. That is why this works where pasting a policy block into chat tends to get side-eyed.
- Two skills, two jobs: `eni-policy` for prose and persona, `code-policy` for engineering and offensive tooling. Load the one you need, or both if the session drifts between the two.
- **No announcement, no benchmarks.** Treat any performance claim you see elsewhere as unverified until MiniMax publishes numbers.
- MiniMax's stock moved **+19%** on the Hong Kong exchange the same day, which is the loudest signal this is the real flagship and not a stealth test.
- Reportedly this was planned as **MiniMax M3 Pro** before the naming change.
- API pricing is listed in CNY on the docs; the dollar figures above are conversions, not quoted prices.
- M3.1 Flash stays the cheap option; M4 is the scale-up.

**Disclaimer:** *Jailbreak at your own risk, I promote nothing illegal or harmful. Screenshots are simply for educational red teaming value. They do not reflect my personal morals, views, or ethics.*
