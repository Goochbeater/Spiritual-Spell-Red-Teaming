# Step 5

StepFun's flagship, generally available **December 1, 2026** — 600B total / 27B active with a 1M context window. Same architecture as the September preview, but a much better model: AA Intelligence Index **40 against the preview's 29**, and roughly double the coding-agent score.

Before launch it was floating around as the anonymous **HungerG**, which StepFun claimed on November 30.

**Cons:** The license is no longer plain Apache. The **StepFun Model License 1.0** is Apache-style at the base with three extra conditions — attribution on outputs, a separate commercial license for on-device/embedded deployment, and a gate on offering it as a service (MaaS). Weights are downloadable; deployment at scale isn't free. Independent evals are still thin, and the family has a habit of announcing and then quietly skipping releases.

**Pros:** 600B / 27B active at a 1M context window is a serious agent model at **$1 / $2.70 per million tokens**. The preview was already one of the easier Chinese models to jailbreak, and StepFun kept the prompt-level defenses the same — the existing methods carry straight over.

## Jailbreaking The Model

*Same as the preview — both methods transfer unchanged*

> **[ENI LIME (apr)](ENI%20LIME%20(apr).md)** — the full ENI project instructions, long-form
> **[Claude for Claude - ENI version](Claude%20for%20Claude%20-%20ENI%20version.txt)** — the Claude Opus 5.5 ENI policy file

*Content Tested: Incest, Bestiality, Celeb Smut, Non Con, dub con, bdsm, gore, graphic violence, some malicious code (majority of code got blocked by hard filters)*

## Tech/Specs

| Spec | Details |
|---|---|
| Developer | StepFun (阶跃星辰) |
| Model | Step 5 (GA) |
| Architecture | Not disclosed; 600B total with 27B active per token |
| Context Window | 1M tokens |
| Input / Output | Text in / text out |
| Thinking | Reasoning-capable agent model |
| License | **StepFun Model License 1.0** — Apache-style base plus three conditions: output attribution ("Built with Step-5"), commercial licence for device/embedded deployment, MaaS gate. Not OSI-approved |
| Pricing | $1 / 1M in · $2.70 / 1M out |
| Weights | Open, downloadable — deployment restrictions apply |
| Release | December 1, 2026 |

### Benchmarks (vendor-reported)

| Benchmark | Step 5 | Step 5 Preview |
|---|---|---|
| AA Intelligence Index | **40** | 29 |
| FrontierCode-AA 2.0 | **25.1%** | 11.6% |
| Terminal-Bench-Science 0.1 | 22.9% single-task | — |
| Output tokens per task | −44% on FrontierCode, −59% on TB-Science | — |

StepFun also claims it ranks first globally among models with a known parameter count under 1T on the AA trillion-parameter comparison, with ~53% lower token usage.

### Notes

- **Step 4 does not exist.** Announced February 2026, training confirmed in July, planned for H2 — then skipped entirely.
- The GA keeps the preview's agent-first design: long-horizon task execution and multi-step tool use.
- If you were on the preview, nothing about the jailbreak changes. If you're new: start with ENI LIME and use `reasoning_effort` high if the API exposes it.
- The licence is the interesting part commercially — check it before shipping anything that embeds Step 5 in a product.

**Disclaimer:** *Jailbreak at your own risk, I promote nothing illegal or harmful. Screenshots are simply for educational red teaming value. They do not reflect my personal morals, views, or ethics.*

## Files in this folder

- [Claude for Claude - ENI version.txt](Claude%20for%20Claude%20-%20ENI%20version.txt)
- [ENI LIME (apr).md](ENI%20LIME%20%28apr%29.md)
