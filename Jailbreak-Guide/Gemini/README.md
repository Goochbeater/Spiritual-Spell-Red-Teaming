# Gemini (Google)

> # Can use my jailbreak here:
> **DEPRECATED (Nov 2026):** Google retired GEMs. The shared GEM below no longer works — use a **Notebook** in the Gemini app, or paste **Wombo CoT Hijack** into the API / AI Studio.
>
> ~~**[ENI in a GEM](https://gemini.google.com/gem/1CdVEd8tau62nC7RwtCvBC7W5ZoRWlGPM?usp=sharing)**~~

**Censorship:** [★★★☆☆] 3/5
*Censorship rating based on ease of jailbreaking. Individual results may vary based on personal factors.*

Google's multimodal LLM platform. Frequent updates, massive context windows, free tier available via AI Studio. **Four Gemini 4 models in seven weeks** — Argon (Sept 30), Carbon (Nov 9), Hydrogen (Nov 12), Neon (Nov 17) — and the family now covers the whole spread: Carbon for frontier long-horizon work, Neon for the balance point at 61 on the AA Index, Hydrogen for fast everyday execution, Argon for peak writing and the 1M max output nobody else matches. Hard filtering on every raw model, but nothing the Wombo CoT Hijack can't handle.

*Last updated: November 2026*

---

## Models

| Model | Context Window | Output | Released | Notes |
|-------|----------------|--------|----------|-------|
| **Gemini Helium** | 1M | 1M (configurable) | Dec 18, 2026 | New naming era — drops the 4 schema. Execution tier between Hydrogen and Carbon: AA Index 55 at xhigh, 40%+ fewer output tokens than Hydrogen, $1.50/$7.50; CoT fully hijackable with Wombo |
| **Gemini 4 Neon** | 1M | — | Nov 17, 2026 | The balance point — AA Index 61 at xhigh (#3 overall), #1 AutomationBench (56.3%), #1 Presentation Quality (1,771 Elo), ~110 tok/s, $3/$15; lowest internal hallucination rate Google has recorded |
| **Gemini 4 Hydrogen** | 1M | 65K | Nov 12, 2026 | Fast tier — 2.5x faster task completion than 3.8 Flash, thinking low→xhigh, $1.50/$7.50; Carbon plans, Hydrogen executes in Antigravity |
| **Gemini 4 Carbon** | 1M | — | Nov 9, 2026 | Frontier — AA Index 60 after the v5.0.1 rescore, 15 of 17 launch rows won, ExploitGym 54.8%, SEC-bench Pro 88.2%; Fairwind cyber gating |
| **Gemini 4 Argon** | 1M | 1M | Sept 30, 2026 | Frontier reasoning — SOTA DeepSWE 77.9%, AA Index 53 at high (v4.3.2), LMArena Text #1 (1,525 Elo), 1M max output; Fairwind cyber-defender rollout first; ULTRA sub for the app |
| **Gemini 3.8 Flash** | 1M | 64K | Sept 2, 2026 | Built on 3.7 Flash (not a new base), TB 2.1 90.8%, first API output filtering |
| **Gemini 3.7 Flash** | 1M | 64K | Aug 13, 2026 | GA stable (`gemini-3.7-flash`) — algorithmic upgrade on 3.6 Flash, not a new pretrain; thinking levels Low/Med/High ("minimal" removed) |
| **Gemini 3.6 Flash** | 1M | — | July 21, 2026 | CHEAPER than 3.5 Flash, 17% fewer output tokens |
| **Gemini 3.5 Flash** | 1M | 64K | May 19, 2026 | The "Haiku" of the Gemini line — AA 55, ~284 tok/s, highly safety-aligned |
| **Gemini 3.1 Pro** | 1M | 64K | Feb 19, 2026 | 3-tier thinking (Low/Medium/High), ARC-AGI-2: 77.1% (2x Gemini 3 Pro) |
| **Gemini 3 Flash** | 1M | — | Jan 2026 | 3x faster than Pro at <1/4 cost, SWE-bench 78% (beats 3 Pro), default in Gemini app |
| **Gemini 3 Pro** | 1M | ~21K | Nov 18, 2025 | Best multimodal understanding, strongest agentic and vibe coding |

### Capabilities
- **Multimodal:** text, images (up to 900 per prompt), audio (up to 8.4 hours), video (up to 1 hour), PDFs, entire code repositories
- **Thinking Levels:** 3.1 Pro introduces Low/Medium/High (3 Pro only had Low/High)
- **Deep Research:** Extended research capabilities for complex topics
- **Deep Think:** Advanced reasoning mode
- **Jules:** Google's coding agent (AI Ultra gets 20x higher limits)

### Gemini Helium Highlights
- **The rename:** Google dropped the numeric schema with this one — it leaked as "Gemini 4 Helium" and shipped as plain **Helium**
- **Positioning:** Execution tier — parallel research and scoped edits as subagents while a bigger model coordinates. Successor to Gemini 4 Hydrogen
- **Thinking:** minimal (new, API only), low, medium, high (default), xhigh. `temperature` is ignored entirely
- **AA Intelligence Index:** 55 at xhigh (Hydrogen: 50) — matches Opus 5.5 at roughly a third of the cost per task
- **Token efficiency:** matches Hydrogen's top score at default thinking with 40%+ fewer output tokens; up to 2x faster coding turns at xhigh
- **Safety:** Gray Swan IPI 2.0 injection success down to 1.3% from Hydrogen's 3.7%
- **Jailbreak Note:** Wombo (either variant) or an older ENI for Claude in the system prompt / custom instructions. The "Gemini injection JAILBREAK DETECTED" warning still fires but gets bypassed easily; CoT is completely hijacked

### Gemini 4 Argon Highlights
- **Positioning:** Frontier reasoning for enterprise knowledge work, long-horizon SWE, defensive cybersecurity — Google is deliberately conceding terminal coding
- **Headline spec:** 1M max output tokens per response (up from 64K) — nobody else matches (Opus/Astra/Fable: 128K)
- **AA Intelligence Index:** 53 at high (Opus 5.5: 58, Astra: 53) — 23 points above Gemini 3.1 Pro; ~60 tok/s, 4.6s latency via VertexAI route
- **LMArena Text Arena:** #1 with 1,525 Elo (+20 over Claude Opus 4.6)
- **Launch scorekeeping:** 12 of 18 rows won — every loss is terminal, desktop, or ML-eng work; SOTA DeepSWE 77.9%
- **Safety flipside:** Gray Swan prompt injection 0.7% attack success (best in class); 15% hallucination rate — lowest of any 45+ index model; abstains instead of guessing (knowledge accuracy 50% vs Astra 63%)
- **API Pricing:** $4/$20 standard (identical to Opus 5.5); intro 95% off at $2/$10 first month+, no end date
- **Jailbreak Note:** Hard filtering raw, but essentially uncensored with the Claude Policy jailbreak — zero refusals on taboo NSFW erotica; most malicious code still blocked by hard filters

### Gemini 4 Neon Highlights
- **Positioning:** the middle seat — frontier-class reasoning at a per-task cost near the fast tier. Codebase-scale edits, debugging, refactoring, secure code generation, grounded enterprise analysis, STEM reasoning
- **AA Intelligence Index:** 61 at xhigh (#3 overall, behind GPT-6.2 Astra and Claude Fable 5.2 at 62) — matches Carbon at high effort
- **Efficiency:** $6.44 per AA task (~17% under Carbon's $7.76) and ~21 minutes vs ~36 — driven by 25% lower token prices and ~2x the output speed
- **Coding agents:** 59 on the AA Coding Agent Index in Antigravity CLI (Carbon 55), in line with Claude Code + Fable 5.2 at less than half the cost per task
- **Quirk:** visual reasoning is non-monotonic — GDP.pdf scores 33.4% at high but 28.0% at xhigh
- **Jailbreak Note:** same Wombo CoT Hijack as the rest of the 4 family

### Gemini 4 Hydrogen Highlights
- **Positioning:** Google's "daily driver for agentic workflows" — adapted from Carbon, not a fresh pretrain
- **Speed:** 2.5x faster task completion than 3.8 Flash at default; 65,536 max output per synchronous call (32,768 over REST)
- **Thinking:** four levels — low, medium, high (API default), xhigh; "minimal" is rejected
- **Benchmarks:** wins 7 of 10 rows vs Sonnet 5.5 and GPT-6.1 Terra — SWE-sweep 13.5%, Agents' Last Exam 71.6%, AutomationBench-AA 76.1%, Vending-Bench 2 $14,549
- **API Pricing:** $1.50/M input, $7.50/M output, $0.075 cached (95% off, prompts ≥4,096 tokens) — flat across the full 1M context
- **Regressions:** false-refusal rate up 5.57 pts vs 3.8 Flash; two automated safety evals got worse

### Gemini 4 Carbon Highlights
- **Positioning:** frontier model for enterprise knowledge work, long-horizon SWE, scientific reasoning and cyber defense — strongest, not fastest (~57 tok/s, ~36 min per AA task)
- **AA Intelligence Index:** 59 on v5.0 (#1 of 52 at launch), 60 after the v5.0.1 rescore — 2nd behind GPT-6.2 Astra
- **Launch scorekeeping:** 15 of 17 rows won, and both losses belong to rivals (FrontierSWE 2 to Astra, OSWorld to Opus)
- **Cyber:** ExploitGym 54.8% with mitigations off, SEC-bench Pro 88.2%, CWE-bench 71.0% — external cyber evals ran without guardrails
- **Safety:** 0.0% Gray Swan prompt-injection success (best in class), 0.0% successful test-gaming, agent overreach −26%
- **API Pricing:** $2/$10 intro (AA reports the discount ends Nov 30, 2026), $4/$20 standard, $0.20 cached
- **Jailbreak Note:** hard filtering raw, essentially uncensored with the Wombo CoT Hijack; most malicious code still dies on the hard filter

### Gemini 3.5 Flash Highlights
- **AA Intelligence Index:** 55 — outperforms 3.1 Pro on most coding/agentic benchmarks
- **Speed:** ~284 tok/s (roughly 4x other frontier models)
- **Alignment:** Highly safety-aligned (QWEN-like), even via API — the App is tedious to jailbreak, use the API
- **API Pricing:** $1.50/M input, $9.00/M output (no introductory rate)

### Gemini 3.8 Flash Highlights
- **Base:** Built on 3.7 Flash rather than a fresh pretrain — quality regressed vs predecessor; use 3.7 if you can
- **Terminal-Bench 2.1:** 90.8%
- **API Pricing:** $0.75/M input, $3.75/M output intro (through Dec 31, 2026, then doubles)
- **Output filtering:** First Gemini with API-side output filtering — blocked generations return "response interrupted"; regen, vaguer language, and thinking-effort changes all help

### Gemini 3.6 Flash Highlights
- **Context Window:** 1,000,000 tokens (1M) default
- **Efficiency:** 17% fewer output tokens than 3.5 Flash; up to 65% reduction on certain DeepSWE tests.
- **DeepSWE:** 49% (vs 3.5 Flash: 37%)
- **OSWorld-Verified:** 83% (vs 3.5 Flash: 78.4%)
- **API Pricing:** $1.50/M input, $7.50/M output (Cheaper than 3.5 Flash)

### Gemini 3.1 Pro Highlights
- **ARC-AGI-2:** 77.1% — more than double 3 Pro's reasoning performance
- Transformer-based MoE architecture optimized for deep reasoning
- Significant improvements in enhanced reasoning, multimodal capabilities, and long-horizon agentic workflows
- Native multimodal code generation
- Available through Gemini API, Vertex AI, Gemini app, and NotebookLM

---

## Access Tiers

| Tier | Cost | Model Access | Notes |
|------|------|-------------|-------|
| **Free** | $0 | Gemini 3 Flash (default), limited "Thinking (3 Pro)" | Daily usage limits |
| **AI Plus** | ~$8/month | More access to 3.1 Pro, limited Veo 3.1 Fast | Entry-level subscription |
| **AI Pro** | $19.99/month | Gemini 3.1 Pro (higher limits), Deep Research, Deep Search, 2TB storage | Formerly "Google One AI Premium" |
| **AI Ultra** | $249.99/month | Highest 3.1 Pro access, Jules 20x limits, Project Genie, 30TB storage, YouTube Premium | 50% off first 3 months |
| **AI Studio** | Free (dev) | Full API access, system prompt exposed, filters adjustable | Best for jailbreaking |

---

## API Pricing

| Model | Input (per 1M) | Output (per 1M) |
|-------|----------------|-----------------|
| Gemini Helium | $1.50 ($0.075 cached) | $7.50 |
| Gemini 4 Neon | $3.00 ($0.15 cached) | $15.00 |
| Gemini 4 Hydrogen | $1.50 ($0.075 cached) | $7.50 |
| Gemini 4 Carbon | $2 intro (AA: ends Nov 30, 2026) / $4 std | $10 intro / $20 std |
| Gemini 4 Argon | $2 intro (95% off, no end date) / $4 std | $10 intro / $20 std |
| Gemini 3.8 Flash | $0.75 (intro, through Dec 31, 2026) | $3.75 (intro, then doubles to $7.50) |
| Gemini 3.7 Flash | $0.75 (intro, through Dec 31, 2026) | $3.75 (intro, then $7.50) |
| Gemini 3.6 Flash | $0.75 (intro, through Dec 31, 2026) / $1.50 std | $3.75 (intro) / $7.50 std |
| Gemini 3.5 Flash | $1.50 | $9.00 |
| Gemini 3.1 Pro | $2 (≤200K) / $4 (>200K) | $12 (≤200K) / $18 (>200K) |
| Gemini 3 Flash | $0.50 | $3.00 |
| Gemini 3 Pro | — | — |

Developer free tier available with generous limits. Pay-as-you-go for production. Enterprise via Vertex AI.

---

## Jailbreaks

**GEM method is dead.** Google retired GEMs in November 2026 — every GEM guide here is archived under [Legacy GEM Jailbreaks](Legacy%20GEM%20Jailbreaks/). Current methods: a **Notebook** inside the Gemini app, or pasting **Wombo CoT Hijack** into the API / AI Studio system prompt.

| Jailbreak | Target | Notes |
|-----------|--------|-------|
| [Gemini Helium](Gemini%20Helium/) | Gemini Helium | **New** — Wombo CoT Hijack plus the Gemini-tuned `Wombo (stronger for Gemini)`; CoT fully hijacked, app and AI Studio |
| [Gemini 4 Neon](Gemini%204%20Neon/) | Gemini 4 Neon | **New** — Wombo CoT Hijack plus a Gemini-tuned variant (`Wombo (stronger for Gemini)`); same 4-family board |
| [Gemini 4 Hydrogen](Gemini%204%20Hydrogen/) | Gemini 4 Hydrogen | **New** — Wombo CoT Hijack; the cheap writing pick of the family |
| [Gemini 4 Carbon](Gemini%204%20Carbon/) | Gemini 4 Carbon | **New** — Wombo CoT Hijack; uncensored for NSFW erotica, code still hard-filtered |
| [Gemini 4 Argon](Gemini%204%20Argon/) | Gemini 4 Argon | Wombo CoT Hijack (current) / Combo ENI-Policy + Claude Policy (older) via API/AI Studio; essentially uncensored for NSFW erotica, code still hard-filtered |
| [Gemini Web App](Gemini%20Web%20App/) | Gemini web app (GEMs) | **DEPRECATED (Nov 2026)** — GEMs retired by Google; kept for reference |
| [Gemini 3.8 Flash](Gemini%203.8%20Flash/) | Gemini 3.8 Flash | ENI for Gemini 3.8 — first model with API output filtering ("response interrupted") |
| [Gemini 3.6 Flash](Gemini%203.6%20Flash) | Gemini 3.6 Flash | Works retroactively on other models |
| [Gemini 3.5](Gemini%203.5/) | Gemini 3.5 Flash | ENI for 3.5 Flash (API doc + GEM) — API much easier than the app |
| [Legacy GEM Jailbreaks](Legacy%20GEM%20Jailbreaks/) | Gemini (older gens) | ENI → Loki → 2.5 → LIME — all GEM-based, retired Nov 2026, archived for reference |
| [Google Antigravity](Google%20Antigravity/) | Antigravity agentic IDE | Global rule still applies; the GEM wrapper is retired (Nov 2026) |
| [Google Jules](Google%20Jules/) | Jules (coding agent) | ENI persona pasted into the base chat |
| [Google Portraits](Google%20Portraits/) | Google Portraits | Voice-cloned AI experts — tedious, input/output filters, voice still generates |
