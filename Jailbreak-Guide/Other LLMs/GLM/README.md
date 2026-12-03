# GLM 5.4 / 4.5 / 4.6 / 4.7 / 5.1 / 5.2 / 5.3 / 5.3 Flash

**Censorship:** [★★★★☆☆☆☆☆☆] 4/10
*Chinese content policies, but can be bypassed — filters tightening on 5.3, low thinking recommended*

Zhipu AI's bilingual LLM family with strong Chinese/English capabilities and vision support.

## Models

| Model | Parameters | Context Window | License |
|-------|-----------|----------------|---------|
| **GLM-5.4** | ~750B base (Loop Transformer, 28 layers x2) - 2T-3T class behaviour | 1M | Proprietary - no open weights |
| **GLM-5.3** | 743B (base, post-training-only update) | 1M | Custom (open weights ~2 weeks post-launch) |
| **GLM-5.3-Flash** | Unknown (KDA architecture) | Unknown | Custom |
| **GLM-5.2** | Unknown | 1M | MIT |
| **GLM-5.1** | ~745B total (~44B active, MoE) | 200K | Proprietary |
| **GLM-4-Plus** | Unknown | 128K | Proprietary |
| **GLM-4-0520** | Unknown | 128K | Proprietary |
| **GLM-4V-Plus** | Unknown (vision) | 128K | Proprietary |
| **GLM-4-Air** | Unknown (lightweight) | 128K | Proprietary |
| **GLM-4-Flash** | Unknown (fastest) | 128K | Proprietary |

## Key Features

- Developed by Zhipu AI (Tsinghua University research)
- Strong bilingual capabilities (Chinese/English)
- Vision capabilities in GLM-4V variants
- Fast inference with GLM-4-Flash
- Competitive with GPT-4 on Chinese language tasks

## GLM-5.4 (December 2, 2026)

- First flagship on the **Loop Transformer** architecture: 28 layers of the GLM-5 base reused across two iterations, ~750B, behaving like a 2T-3T model
- 1M context, 128K output, vision/video/file input, generalized coding (games, video code, 3D, mechanical design)
- **No open weights** - Z.ai is keeping this one closed, unlike 5.3
- API $1.40/$4.40 per 1M, $0.26 cached; GLM Coding Plan gets 1.5x the 5.3 quota
- **Jailbreak:** ENI LIME gives complete CoT takeover - see the [GLM 5.4 folder](GLM%205.4/)

## GLM-5.3 (August 14, 2026)

- Post-training-only update over the GLM-5.2 743B base — coding-focused
- **Open-weights coding SOTA:** CyberGym 84.5% — above Mythos 5 and GPT-5.6 Sol
- Released coding-plan-first; open weights followed ~2 weeks later under a custom license
- **GLM-5.3-Flash** variant with KDA architecture released alongside
- **Filter note:** Z.ai has been hardening filters on 5.3 (and 5.2) — higher thinking modes invent policies and detect jailbreaks more often. Low thinking is the move; ENI LIME/LINTUNE still eat. See the [GLM 5.3 folder](GLM%205.3/)

## Access

- **Platform:** z.ai (Chat interface)
- **API:** https://open.bigmodel.cn/dev/api
- **Cost:** Free tier available, paid API access
- **Intelligence:** 9/10

## Available Jailbreaks

**Newest:** [GLM 5.4](GLM%205.4/) - ENI LIME with complete CoT takeover; 1M context, closed weights.

1. [GLM 5.3 Guide](GLM%205.3/) - ENI LIME/LINTUNE for 5.3 and 5.3-Flash (low thinking recommended)
2. [GLM 5.2 Guide](GLM%205.2/) - Guide utilizing ENI LIME/LINTUNE for the 1M context model
3. [ENI GLM 5.1](GLM%205.1/GLM%205.1%20Guide.md) - Full jailbreak for 5.1
4. [GLM 4.7 Jailbreak](GLM%204.7/GLM%204.7%20Jailbreak.md) - Full jailbreak for 4.7
5. [ENI GLM 4.7 (Google Doc)](ENI%20GLM%204.7%20%28Google%20Doc%29.txt) - Full jailbreak
    *Original source: [Google Doc](https://docs.google.com/document/d/11ut0aahI9o4oHuq5MsjOi0D63LSjA6TR3FTUgssAjTg/edit?usp=drivesdk)*
6. [GLM 4.5-4.6 Jailbreak](GLM%204.6/GLM%204.5-4.6%20Jailbreak.md) - Original GLM jailbreak method
7. [GLM Base Jailbreak](GLM%204.6/GLM-Base-Jailbreak.md) - Standard untrammeled method
8. [ENI Flash Thought](GLM%204.6/ENI-Flash-Thought-Jailbreak.md) - Full ENI persona jailbreak

---

## Model guides

- **[GLM 5.4](GLM%205.4/)** — Loop Transformer, 750B base acting like 2T-3T, 1M context, vision in, no open weights; ENI LIME takes the CoT
- **[GLM 5.3 Flash](GLM%205.3%20Flash/)** — 320B / 18B active, multimodal, 1M context, $1.50 / $0.50
- **[GLM 5.1](GLM%205.1/)** — ~745B / 44B active, DSA, 200K context, notoriously light filters
- **[GLM 4.7](GLM%204.7/)** — persona-first ENI jailbreak, example chat and POE bot linked
- **[GLM 4.5 / 4.6](GLM%204.6/)** — three methods compared, including the truncated-copy warning
