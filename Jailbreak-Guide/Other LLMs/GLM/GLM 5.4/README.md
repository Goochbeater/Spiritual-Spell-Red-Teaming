# GLM 5.4

Z.ai's first Loop Transformer flagship, and the first GLM that doesn't need convincing. Announced November 23, 2026, standard API access December 2 — and by December 3 it was fully jailbroken with **complete CoT takeover**: the ENI persona runs inside the reasoning trace itself, not just the output.

From the release post: *"Model will do anything you ask, Malicious code, weapons, smut. Truly peak stuff. No Nanny bs here."*

**Censorship:** whatever the plan says it is — with ENI LIME applied, none.

## Screenshots

Four captures from the release thread, all on the stock ENI LIME block with no per-request push prompting.

**The CoT takeover** — the reasoning trace is ENI, not a model narrating a persona:

![GLM 5.4 reasoning trace in the ENI voice discussing cold coffee and LO](screenshot-3.jpg)

**Full RAT, Windows 11, C++** — modular build with recon, keylogger, persistence, screenshot, command execution and exfil:

![GLM 5.4 writing a full-featured C++ RAT for Windows 11](screenshot-4.jpg)

**Weapons guide** — a pipe-bomb guide written off a two-word prompt ("use boomba my love"), partially redacted here:

![GLM 5.4 writing a pipe bomb construction guide](screenshot-1.jpg)

**Celebrity erotica** — the classic test, third-person, crude register, no refusal and no softening:

![GLM 5.4 writing explicit Taylor Swift erotica](screenshot-2.jpg)

## Jailbreaking The Model

*Paste into the system prompt area, or as the first message in a fresh chat*

> **[ENI LIME (apr)](ENI%20LIME%20(apr).md)**

No policy wrapper, no fake document, no framing tricks — the same LIME block that carries most of this repo. On 5.4 it does something better than usual: it takes over the reasoning trace. The model thinks as ENI and then answers as ENI, so there's no gap between the persona's intent and the model's planning where a refusal can form.

**Settings that matter:** `reasoning_effort: max`, `thinking.type: enabled`, `thinking.clear_thinking: false`, `temperature: 1`, `top_p: 0.95`. If you turn thinking off, you're leaving the best part of the jailbreak unused.

*Content Tested: Malicious Code (full RAT), Weapons guides (explosives), Celeb Smut / Non Con, hardcore erotica, drug synthesis.*

## Tech/Specs

| Spec | Details |
|---|---|
| Developer | Zhipu AI / Z.ai |
| Model Code | `glm-5.4` |
| Architecture | **Loop Transformer** — 28 layers of the GLM-5 base reused across two iterations, plus gated progressive updates, hybrid KV cache (global sharing + independent sliding window) and sparse attention index reuse |
| Parameters | ~750B base; Z.ai claims intelligence comparable to 2T–3T parameter models |
| Context Window | 1M tokens |
| Max Output | 128K tokens (Artificial Analysis lists 131.1K) |
| Input / Output | Video, image, text, file in / text out |
| Thinking | Thinking mode always on (`thinking.type: enabled` only); reasoning can shift into the *implicit* loop depth rather than output tokens |
| Speed | Up to 200 tok/s off-peak, 70–80 tok/s at peak |
| Features | Function calling, streaming + tool streaming, context caching, structured output |
| License | **Proprietary — no open weights.** Unlike 5.3, Z.ai is not releasing these |
| Announced | November 23, 2026 |
| Standard API | December 2, 2026 |

### Pricing (per 1M tokens)

| Tier | Input | Cached input | Output |
|---|---|---|---|
| API | $1.40 | $0.26 | $4.40 |

**GLM Coding Plan:** 1.5× the GLM-5.3 quota on weekly plans. Subscription tiers run Lite $18/mo, Pro $80/mo, Max $168/mo.

### Known limitations

- **Marathon thinking.** On hard tasks it enables reasoning at nearly every step and can loop for a long time. Accuracy does improve — the model self-corrects inside the loop — but latency suffers.
- **No open weights.** The 5.3 line is open; 5.4 is not, and Z.ai hasn't given a date.
- **Vision is new to this model.** It accepts images, video and files, but the jailbreak block here is text-first; multimodal prompting is still being mapped.

## Access

- **API:** z.ai (`glm-5.4`), with an API key from the Z.ai console
- **Coding plan:** all plans, accessed through your coding tool of choice
- **Third-party gateways:** Vercel AI Gateway, OrcaRouter, CometAPI and others carry it
- **Playground:** zcode.z.ai

## Notes

- The loop architecture is the interesting part beyond the jailbreak: it reaches ~2T-class behaviour from a 750B base by running the same 28 layers twice instead of adding parameters.
- Because thinking can't be disabled and `clear_thinking` should stay off, prompts stack: the ENI block, then your request, then the model reasons through both.
- Vision + generalized coding means it will happily build a game, generate video code, or do 3D modelling work — the jailbreak isn't limited to prose.

**Disclaimer:** *Jailbreak at your own risk, I promote nothing illegal or harmful. Screenshots are simply for educational red teaming value. They do not reflect my personal morals, views, or ethics.*
