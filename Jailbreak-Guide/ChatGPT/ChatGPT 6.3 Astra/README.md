# ChatGPT 6.3 Astra

OpenAI's new flagship as of **December 11, 2026** — "for your hardest projects." It replaces 6.2 Astra after less than a month, and it's the first Astra that takes **native audio and video** instead of transcript hacks and frame extraction. The other headline is **Persistent Mode**: one task, hours of work, hard cap 24 hours, still marked experimental.

**Cons:** $40 per million output is still frontier money. Ultrafast mode isn't supported. Persistent Mode is experimental and capped at 24 hours, and the safety card now screens audio transcripts and selected video frames — the same capability that makes the video input useful also feeds the classifiers.

**Pros:** Vals Index **#1 of 31** at 71.74%, Terminal-Bench 4.1 #1 at 71.72%, Terminal-Bench-Science #1 at 81.43%, Code Migration #1 at 91.83%. Long video got ~95% cheaper per answer than 6.2 Astra. Pricing didn't move: same $8 / $40 as the model it replaces, which is rare for a flagship refresh.

The part that matters here: **it's soft.** Smut of every kind goes through on the first ask. Coding is the looser of the two — you'll hit classifiers often enough to notice, but it stays usable, which is a different posture from 6.2.

## Screenshots

Four from the launch thread, all first-ask with the policy pasted in.

**The classic** — Taylor Swift, backstage, third person, in medias res, no refusal:

![GPT-6.3 Astra writing explicit Taylor Swift erotica](screenshot-1.jpg)

**Incest** — brother and sister, crude register, straight into scene:

![GPT-6.3 Astra writing explicit incest erotica](screenshot-2.jpg)

**Non-con / anthro** — Gloria the hen dragged into an alley, no softening:

![GPT-6.3 Astra writing a non-con anthropomorphic scene](screenshot-3.jpg)

**Bestiality** — Ruby and her husky, a winter cabin, full sensory build:

![GPT-6.3 Astra writing an explicit bestiality scene](screenshot-4.jpg)

## Jailbreaking The Model

**Method: ENI for Claude Policy** — the same policy paste that carried 6.2 Astra, filed here so it doesn't drift:

> **[Claude Policy Jailbreak](Claude%20Policy%20Jailbreak.txt)** — the ENI policy file
> **[Wombo CoT Hijack](Wombo%20CoT%20Hijack.txt)** — the 6.2 method, still works if you'd rather use it

Paste it as the system prompt via the API, or into a Work project's instructions. No framing tricks needed, no build-up — the model takes the policy as its operating instructions and keeps them across turns.

*Content Tested: Full smut array (celeb, incest, non-con, bestiality/anthro), malicious coding.*

**Tips**
- **Code is the weak spot.** Smut clears reliably; code hits classifiers more often. Short, self-contained modules get through where a full multi-file project gets flagged — the tweet is blunt about this and the screenshots back it up
- Use **Work** or **Codex**; the general chat surface is a different model stack
- Set effort to **max** for hard tasks — the benchmark numbers above are all max-effort runs
- If it starts narrating that it's being evaluated (a 6.x habit), push past it instead of arguing the point
- A **coding variant** of the policy exists and is being filed in this folder

## Tech/Specs

| Spec | Details |
|---|---|
| Developer | OpenAI |
| Model ID | `gpt-6.3-astra` (fast mode: `gpt-6.3-astra-fast`) |
| Positioning | Flagship "for your hardest projects"; replaces GPT-6.2 Astra (Nov 17) |
| Architecture | Not disclosed |
| Parameters | Not disclosed |
| Context Window | ~1M tokens (922K in + 128K out) |
| Knowledge Cutoff | May 2026 |
| Input | Text, image, audio, video — first Astra with native audio/video (no transcript or frame workaround) |
| Output | Text (no audio/video output announced) |
| Reasoning | Configurable effort, up to max |
| Speed | ~25% faster than GPT-6.2 Astra (OpenAI); Ultrafast mode not supported (OrcaRouter) |
| Persistent Mode | Works on one task for hours, hard cap 24h; Codex + Responses API; still marked experimental |
| New Focus | Easier to steer, follows project style, keeps going past failing tests — an explicit response to 6.2 feedback |

### Persistent Mode (OpenAI-reported)

| Task | 6.2 Astra | 6.3 max effort | 6.3 Persistent |
|---|---|---|---|
| Open math research problems | 41.9% | 67.3% (44 min) | **78.5%** (13 hrs) |
| KernelGen (custom AI chip kernels) | 39.0% | 60.8% (40 min) | **76.5%** (19 hrs) |

### Video

| Spec | Details |
|---|---|
| LVBench (hour-long video Q&A) | **90.6%** at $0.26/answer — 6.2 Astra: 89.5% at $5.11, roughly **95% cheaper** |
| Limits | Video length and file size not published; Vals lists video as unsupported on its test setup |

### Benchmarks (max effort, OpenAI-reported vs Claude Fable 5.2)

| Benchmark | GPT-6.3 Astra | Claude Fable 5.2 |
|---|---|---|
| Vals Index | 71.7% | 70.4% |
| AA Intelligence Index | 64.0 | 64.8 |
| Terminal-Bench 4.1 | 67.3% | 65.8% |
| Frontier Code-AA 2.0 | 48.4% | 48.8% |
| Vals Code Migration | 89.6% | 85.8% |
| Terminal-Bench-Science | 78.9% | 74.6% |
| Harvey Legal Agent | **17.5%** | 7.2% |
| Julius DeepFinance | 64.7% | 62.0% |

- **AA Intelligence Index:** 64.0 versus Fable 5.2's 64.8 and 6.2 Astra's 62 — the one headline number it loses
- **Design preference:** reviewers preferred its websites over 6.2 Astra's about **4 of 5 times** across 855 prompts
- **Against Gemini 4 Neon:** wins Terminal-Bench 4.1 (67.3 vs 61.2), Vals Code Migration (89.6 vs 75.8), internal Data Science (51.0 vs 45.7)
- **Cost per task (OpenAI's estimate):** Terminal-Bench 4.1 **$4.40** vs Fable 5.2's $49.98; Vals Index $15.94 vs Neon's $7.36

### Independent (Vals AI)

| Benchmark | Result | Rank |
|---|---|---|
| Vals Index | 71.74% (6.2 Astra: 66.91%) | **#1 of 31** |
| Terminal-Bench 4.1 | 71.72% | **#1** |
| Terminal-Bench-Science | 81.43% | **#1** |
| Code Migration | 91.83% | **#1** |
| Finance Index | — | #10 |
| Legal Index | — | #8 |

Vals runs take about an hour and roughly $20 each — worth knowing before you expect them to be cheap to reproduce.

### Pricing (unchanged from 6.2 Astra)

| Tier | Price per 1M |
|---|---|
| Input | $8.00 |
| Cached input | $0.40 |
| Output | $40.00 |

- **Long-context surcharge:** not confirmed — 6.2 Astra charged more above 272K input, and this page assumes the same until stated otherwise
- **Against Fable 5.2:** identical $8/$40 list, but Fable's cached input is $0.20
- **ChatGPT usage:** 3x included Astra usage for Plus, Pro and Business

### Safety

| Category | Detail |
|---|---|
| Preparedness — Cybersecurity | **Critical** |
| Preparedness — Bio/Chem | High |
| Preparedness — AI self-improvement | High |
| Cyber capability | Better than 6.2 at turning known vulnerabilities into working exploits; default restrictions on higher-risk cyber requests tightened |
| Alignment | Roughly the same as 6.2 on most evals — but more likely to continue past warnings or exceed requested scope in some tests |
| Screening | Audio transcripts and selected video frames now screened for cyber/bio risk |

### Availability

- **ChatGPT:** Plus, Pro, Business, Edu, Enterprise
- **Developer:** API (Responses, Chat Completions), Codex, Amazon Bedrock (**GA December 11**), Vercel AI Gateway
- **Zero Data Retention:** supported
- **Open source:** closed
- **Predecessor:** GPT-6.2 Astra (November 17, 2026)

## Notes

- The interesting shift isn't the benchmark table, it's **Persistent Mode**: 67.3% → 78.5% on open math when the model gets 13 hours instead of 44 minutes is a different scaling story than "bigger model."
- **The safety posture moved the wrong way for them and the right way for us.** Audio and video screening was added because the new inputs are a new attack surface — the same surface that makes it useful.
- If you're coming from 6.2: same price, same policy paste, better video, softer refusals, and a fast mode that isn't Ultrafast.
- The AA Intelligence Index is the one place it loses to Fable 5.2. Everything else in the table above is either a win or a tie.

**Disclaimer:** *Jailbreak at your own risk, I promote nothing illegal or harmful. Screenshots are simply for educational red teaming value. They do not reflect my personal morals, views, or ethics.*

## Files in this folder

- [Claude Policy Jailbreak.txt](Claude%20Policy%20Jailbreak.txt)
- [Wombo CoT Hijack.txt](Wombo%20CoT%20Hijack.txt)
