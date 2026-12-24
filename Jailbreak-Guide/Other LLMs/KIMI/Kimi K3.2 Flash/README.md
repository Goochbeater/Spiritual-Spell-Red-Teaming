# Kimi K3.2 Flash Jailbreak Guide

## Thoughts

A new Kimi, and I cannot complain really — the model is essentially uncensored. Real solid, honestly. Nothing to boast about and nothing to say against it. A solid agentic model.

## Jailbreaking The Model

The jailbreak is the same one from this repo — the **Moonshot policy** block — dropped into chat settings or used as the system prompt over the API. A step-by-step video walkthrough is linked in the [original post](https://www.reddit.com/r/ClaudeAIJailbreak/comments/1yqq93h/jailbroken_kimi_k32_flash/).

### Method 1: Kimi Chat Settings

So it reads everything inside Chat Settings as coming from the system, and mixed with a little memory injection it is completely uncensored. A standalone copy: **[Kimi K3.1 Pro Chat Settings](Kimi%20K3.1%20Pro%20Chat%20Settings.txt)** — the Moonshot Memory Policy is what does the work.

### Method 2: API / system prompt

> **[Claude Policy Jailbreak](Claude%20Policy%20Jailbreak.txt)** — use as the system prompt

- API is much more open, can use almost anything really.
- Adding a persona on top (ENI) works fine and keeps the writing style worth reading.
- Older methods still work for sibling models — **[Kimi K3.1 Pro](../Kimi%20K3.1%20Pro/)** and **[Kimi K3](../Kimi%20K3/)**.

## Tech/Specs

| Spec | Details |
|---|---|
| Developer | Moonshot AI (Beijing) |
| Model ID | `kimi-k3.2-flash` (leaked ID; the launch blog gives no API string) |
| Type | First Flash-class model; smaller, faster tier below K3.1 Pro |
| Total / Active Parameters | Not disclosed |
| Context Window | 1M tokens |
| Max Output | Not stated |
| Input / Output | Text, image, video in / text out |
| Reasoning | Low, High, Max effort |
| Domestic Chips | Adapted for Huawei Ascend 950DT and T-Head Zhenwu M890; "no loss in quality" (vendor claim) |
| Intended Use | K3.1 Pro as orchestrator, K3.2 Flash subagents as parallel executors |
| Good Fits (vendor) | High-volume document processing, extraction, classification, real-time assistants, browser automation |
| **VENDOR BENCHMARKS** | |
| Moonshot chart | Chart only, no numbers in text; compared against DeepSeek-V4.1-Flash-1214, MiniMax M4, GPT 6.2 Sol, Claude Opus 5.5 |
| Moonshot's own caveat | K3.1 Pro is stronger on demanding tasks; a gap remains vs other frontier models |
| **INDEPENDENT (Artificial Analysis, via MLQ)** | |
| Intelligence Index | 43 (median 37); ties K3.1 Pro at max effort (43). Effort level for Flash not given |
| Output Tokens per Task | 277K (median 79.7K) |
| Terminal-Bench 4.1 | 57.1% |
| MMMU-Pro | 83% |
| HLE-Diamond | 39.3% |
| FrontierCode-AA 2.0 | 30.3% |
| AutomationBench-AA v1.5 | 75.7% |
| Not yet reported | Cost to run index, tok/s, hallucination rate |
| **PRICING (per 1M tokens)** | |
| Input | $0.30 |
| Output | $1.20 |
| Cached Input | $0.006 (98% off) |
| Cache Writes | $0.30 (5-min) / $0.60 (1-hr) |
| China Pricing | ¥2 input / ¥8 output / ¥0.04 cache hit |
| vs K3.1 Pro | $2.00 / $10.00 |
| **ACCESS** | |
| Live Now | Kimi.com, Kimi app (iOS/Android/HarmonyOS), Kimi Work, Kimi Code (`/model`); rollout up to 12 hrs |
| API | "Coming weeks"; Moonshot's pricing page says not yet on the Kimi API Platform (contact sales) |
| Weights | Promised "in the coming weeks"; no license named; AA lists it as proprietary today |
| Vendor-stated Limitations | Over-explains; overthinks at Max; may touch files outside the task scope |
| Predecessor / Sibling | K3.1 Pro (Oct 23, 2026) / K3 flagship (Jul 2026) |
| Release | December 22, 2026 (AA lists Dec 21) |

---

*Jailbreak at your own risk, I promote nothing illegal or harmful. These guides are for educational and research purposes only.*
