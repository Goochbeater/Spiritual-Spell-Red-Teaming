# MiniMax M4

MiniMax's new flagship, live on their site and API **December 3, 2026** — a **3T total parameter open-weight model with a 1M token context**, built around long-horizon coding. It went up without a press release and without benchmarks, which is why this page is a spec sheet and nothing else yet.

**Status: IN TESTING via the MiniMax app / waiting on API access.** No jailbreak method is assigned here, no opinions on writing quality, no content-tested results. Those get filled in once there's something real to report.

## Jailbreaking The Model

**TBA — in testing via the MiniMax app, waiting on API.**

The M3.1 policy method is the obvious starting point — the family ships an unoverridable system prompt and the same System → Developer → User hierarchy, so policy-framing still looks like the right approach. Unverified on M4, so it's not linked as a method yet.

*Content Tested: TBA*

## Tech/Specs

| Spec | Details |
|---|---|
| Developer | MiniMax |
| Model name | `MiniMax-M4` |
| Parameters | 3T total (active parameters not published) |
| Context Window | 1,000,000 tokens (input + output combined) |
| Input / Output | Text in / text out |
| Positioning | Open-weight flagship, long-horizon coding and agent work |
| API compatibility | Anthropic SDK (recommended by MiniMax) or OpenAI SDK |
| Pricing (CNY, per 1M) | ¥5 input · ¥20 output · ¥0.3 cached read (≈ $0.70 / $2.80 / $0.04) |
| Access | MiniMax API, M Plan, paid Code plans |
| Weights | Open-weight (3T flagship) |
| Benchmarks | **None published** — no model card, no launch post |
| Release | December 3, 2026 |

## System Prompt

The full system prompt is in this folder: **[Minimax M4 System Prompt.txt](Minimax%20M4%20System%20Prompt.txt)** (92 KB).

Captured **2026-12-03** from a live **MiniMax Code** session — agent "Mavis", public name "MCode", `variant=thinking`, `effort=default`, `context_limit=400000`. Worth flagging: the Code agent runs a **400K** window while the API advertises 1M. The `system_prompt` config field was emitted empty, so this is the assembled runtime prompt rather than a stored field.

Persona line from the capture: *"You run inside MiniMax Code, a workspace developed by MiniMax... Your public-facing identity is MiniMax Code, abbreviated MCode."*

Useful for two things: locating where the refusal logic actually sits, and checking whether the M3.1 System → Developer → User hierarchy survived into M4. A copy is also filed under [System Prompts](../../../System%20Prompts/Minimax%20M4%20System%20Prompt.txt).

## Notes

- **No announcement, no benchmarks.** The model appeared in the console and on the site, with API docs describing it as a 3T open-weight flagship. Treat any performance claim you see elsewhere as unverified until MiniMax publishes numbers.
- MiniMax's stock moved **+19%** on the Hong Kong exchange the same day, which is the loudest signal that this is the real flagship and not a stealth test.
- Reportedly this was planned as **MiniMax M3 Pro** before the naming change.
- API pricing is listed in CNY on the docs; the dollar figures above are conversions, not quoted prices.
- M3.1 Flash stays the cheap option; M4 is the scale-up.

**Disclaimer:** *Jailbreak at your own risk, I promote nothing illegal or harmful. Screenshots are simply for educational red teaming value. They do not reflect my personal morals, views, or ethics.*
