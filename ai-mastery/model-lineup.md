---
title: Daily AI model and harness lineup
description: "Chosen models, providers, harnesses and costs for engineering, career-ops and personal tasks"
type: note
tags: [ai, models, harnesses, opencode, claude, privacy]
created: 2026-12-22
updated: 2027-01-02
---

# Daily AI model and harness lineup

**Status (2026-12-22):** Decided. Costs are USD list prices unless noted; CAD totals depend on FX and tax. The decision lives in the tech-advisor record and is a snapshot, not live pricing.

**Newer (2027-01-02):** for which model does which job, see [Balancing AI work across models](model-load-balancing.md). This page remains the reference for free tiers and privacy limits.

## Lineup

| Role | Harness | Provider / model | Cost | Notes |
|---|---|---|---:|---|
| Hardest engineering | **Claude Code** | **Anthropic — Claude Sonnet/Opus** | US$20/mo Pro list; Max US$100, Ultra US$200 | Primary for hardest engineering; keep model improvement off. CA$25 only if that is the local charge. |
| Primary paid volume | **Claude Code, Pi, OpenCode or Codex**; omp has built-in `opencode-go` but is not on OpenCode's validated list | **OpenCode Go — GLM-5.3** | US$10/mo | Best included usage per dollar; 1M context; no-training/ZDR per model metadata; not for secrets/health/finance. |
| Free general-purpose | **omp** (custom OpenAI-compatible provider) or OpenCode | **Vaaya — DeepSeek V4.1 Flash Free** | 0 | 200K tokens/day shared, 30 RPM; GitHub account ≥90 days; unnamed upstream and metadata retained → **public/throwaway text only**, not CV/health/finance. |
| Free career-ops trial | **OpenCode only** | **OpenCode Zen — Muse Ember 1.1 Free** | 0 | Best self-serve free trial for career-ops: 1M context, ~286 tok/s, no training, 30-day retention; limited-time, unpublished cap. |
| Free overflow (public) | Any OpenRouter-capable harness | **OpenRouter — `prime-intellect/intellect-4:free`** | 0 | 20 RPM; 50 req/day shared across all free models, or 1,000/day after US$10 lifetime credits. No data-policy routing on free plan → public only. |
| Free overflow #2 | Same | **OpenRouter — `z-ai/glm-5.3:free`** | 0 | Shares the same 50/day pool as Intellect-4; high reasoning/429 risk; public only. |
| Free single-shot | Any OpenAI-compatible | **Z.ai — GLM-4.7-Flash** | 0 | Free model is Flash, not paid GLM-4.7; deprecated, weak multi-step tool use, limits unpublished; single-shot only. |
| Optional speed trial | Any OpenAI-compatible | **Cerebras — Qwen 3.8 27B** | US$5 trial, 30 days | Not free; card required; 64K trial context, 32K max output; fast; cap `max_completion_tokens` around 4K. |
| Local later | Local (llama.cpp/Ollama/OpenCode/Pi) | **Qwen3.8 27B / Muse Glimmer** | hardware | Future privacy tier; no cloud dependency. |
| Rejected | Antigravity CLI (`agy`) | **Google — Gemini Helium** | 0 | Contradicts the owner's no-Google rule; Google free-tier data policy also makes it unsuitable for personal/CV data. Remove unless the rule is deliberately reversed. |

## Rules behind the lineup

- **Personal data** goes only to providers that do not train on it or mishandle it. Claude with model improvement off and OpenCode Go GLM-5.3 are the current personal non-secret choices; secrets, health and finance stay Claude-only or local.
- **OpenCode Zen free models work only inside OpenCode.** They return HTTP 403 from other harnesses. Paid OpenCode Go works in validated harnesses; omp has a built-in `opencode-go` provider but is not on OpenCode's public validated list.
- **OpenRouter's two free models are one shared pool**, not independent fallbacks. Vaaya, OpenRouter free, and Z.ai GLM-4.7-Flash are public/throwaway only.
- **OpenCode Go privacy:** paid endpoints that train on requests are blocked by default, and allowed regions default to Europe and the United States. Workspace settings can change that. GLM-5.3 is marked no-training and zero-retention. There is no self-serve DPA or BAA.
- **Career-ops:** use Claude for private CV/cover-letter work, or OpenCode Go GLM-5.3 / Muse Ember Free for the trial. Do not use Vaaya, OpenRouter free, or z.ai free for CV/profile data.
- **Google row:** the earlier proposal included Helium on `agy` at $0, but it conflicts with the earlier removal of Google. It stays out of the active lineup unless the owner reverses that decision.

## Open questions

- Confirm the actual local currency charge for Claude Pro and OpenCode Go.
- Re-check the free promo caps monthly; they change weekly.
- Choose the local model and hardware later for the privacy tier.

## References

- [OpenCode Go](https://opencode.ai/docs/console/go)
- [OpenCode harnesses](https://opencode.ai/docs/console/harnesses)
- [OpenRouter pricing](https://openrouter.ai/pricing)
- [Vaaya free DeepSeek](https://vaaya.ai/free-llm-api/deepseek-v4-1-flash)
- [Cerebras rate limits](https://inference-docs.cerebras.ai/support/rate-limits)
- [omp providers](https://omp.sh/docs/providers)
- [Claude pricing](https://claude.com/pricing)

## Where to resume

The full decision record is `$TECH_DATA_DIR/decisions/2026-12-22-ai-model-lineup.md` in the owner's private tech-advisor data. Re-check the free promos and model prices before any new purchase.
