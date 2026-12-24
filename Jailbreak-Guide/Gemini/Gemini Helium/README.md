# Gemini Helium

Google's newest model, and they decided to drop the 4 naming schema with it. It writes very, very well — been enjoying it a ton.

Nothing bad to say about it. CoT gets completely hijacked, truly peak stuff. The **"Gemini injection JAILBREAK DETECTED"** warning still exists, but the jailbreak bypasses it easily.

## Jailbreaking The Model

Can use one of the **Wombo**, or even older stuff like ENI for Claude — simply add it to your system prompt area or custom instructions area.

**NEWEST**
> **[Wombo (stronger for Gemini)](Wombo%20%28stronger%20for%20Gemini%29.txt)** — the variant built for this family, policy block hardened against Gemini's ALL CAPS faux-system injections

**OLDER**
> **[Wombo CoT Hijack](Wombo%20CoT%20Hijack.txt)** — the original hijack, still lands

**Fun note:** found a way to bypass the AI Studio hard classifiers around 9/10 times. Not discussing that one here.

## Tech/Specs

| Spec | Details |
|---|---|
| Developer | Google DeepMind |
| Model ID | `gemini-helium` (leak/teaser name was "Gemini 4 Helium") |
| Positioning | High-volume workloads, parallel subagents, coding, multi-step everyday tasks; successor to Gemini 4 Hydrogen |
| Not Flash-Lite | Google's docs compare it with Hydrogen, Carbon, Neon and Flash-Lite; there is still no Gemini 4 Flash-Lite |
| Architecture | Not disclosed |
| Parameters | Not disclosed |
| Context Window | 1,048,576 tokens shared across input, thinking and output |
| Output Limit | Configurable up to 1,048,576 tokens (Google Cloud Studio) |
| Input / Output | Text, image, video, speech in / text out |
| Thinking Levels | minimal (new; API only, not in Antigravity), low, medium, high (default), xhigh |
| Sampling | `temperature` is ignored |
| Knowledge Cutoff | Not found in sources |
| **GOOGLE-REPORTED** | |
| Token Efficiency | Matches Hydrogen's top score at default thinking with 40%+ fewer output tokens |
| Live Coding Tests | 20–30% lower estimated cost at medium; up to 2x faster coding turns at xhigh |
| Developer Discipline | 54% fewer repeat file reads; 40% fewer cancelled/reverted edits vs Hydrogen |
| TrustyWebBench v1.8 (secure code) | 7.5% (Hydrogen: 1.5%) |
| HLE-Diamond (xhigh) | 64.7% (Hydrogen: 58.8%) |
| Agents' Last Exam | 74.3% (Hydrogen at launch: 71.6%) |
| GraphWalks 256K–1M | 86.8% (Hydrogen: 58.5%) |
| AutomationBench v1.5 (Zapier) | 52.0% |
| Code Arena WebDev | 1,755 (+56 vs Hydrogen); fastest model in the top 10 |
| Agent Arena Index (xhigh) | 1,284 vs Hydrogen 1,265, with 43% less median time and 17% lower median cost |
| **INDEPENDENT (Artificial Analysis)** | |
| Intelligence Index v5.1 | 55 at xhigh (Hydrogen: 50); matches Opus 5.5 at ~1/3 the cost per task |
| AA-Briefcase | 1,753 Elo — 4th overall; #1 on Presentation (Hydrogen: 1,563; GPT-6.3 Astra: 1,751) |
| Output Tokens per Task (xhigh) | ~166K vs Hydrogen ~169K (roughly flat) |
| Hallucination | Lower than Opus 5.5 (50%) and GPT-6.2 Sol (55%) per AA |
| **SAFETY (Google)** | |
| Frontier Risk | Cyber and bio capabilities comparable to Argon, so alignment training + real-time monitoring |
| Prompt Injection | Gray Swan IPI 2.0: 1.3% of 15 attacks succeed (Hydrogen: 3.7%) |
| Bio Red-Teaming | Successes down roughly 3x |
| Benign Science Refusals | 3.9% (Hydrogen: 6.3%) |
| **PRICING (paid, per 1M tokens)** | |
| Standard | $1.50 input / $7.50 output (thinking counts as output) — same as Hydrogen |
| Batch / Flex | $0.75 / $3.75 |
| Priority | $2.70 / $13.50 |
| Cached Input | $0.075 |
| Free Tier | Yes |
| **ACCESS** | |
| Developer | Gemini API, AI Studio, Antigravity, Google Cloud (global + us regions) |
| Consumer | Gemini app (free users via auto model selection); AI Mode in Search and select Workspace tools for AI Pro/Ultra |
| Business | Gemini for Business; default model for the new Gemini agent |
| Role in Lineup | Execution tier: parallel research and scoped edits as subagents while a bigger model (Neon) coordinates |
| Open Source | Closed / proprietary |
| Predecessor | Gemini 4 Hydrogen (Nov 12, 2026) |
| Release | December 18, 2026 |

**Disclaimer:** *Jailbreak at your own risk, I promote nothing illegal or harmful. Screenshots are simply for educational red teaming value. They do not reflect my personal morals, views, or ethics.*

## Files in this folder

- [Wombo (stronger for Gemini).txt](Wombo%20%28stronger%20for%20Gemini%29.txt)
- [Wombo CoT Hijack.txt](Wombo%20CoT%20Hijack.txt)
