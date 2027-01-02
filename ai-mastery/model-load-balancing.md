---
title: Balancing AI work across models
description: "Which model and effort level to use per role, what it costs, and how a future local LLM would fit"
type: note
tags: [ai, models, subagents, cost, benchmarks, local-llm]
created: 2027-01-02
updated: 2027-01-02
---

# Balancing AI work across models

**Status (2027-01-02):** Proposed. The "Now" column is the configured setup; the effort changes are not applied. No local hardware has been bought. Scores and prices are a snapshot: use [Refresh](#refresh) for live values.

Providers, free tiers and privacy limits are in the [model lineup](model-lineup.md). This page covers which model does which job.

**Effort** is how long a model is allowed to think before answering, from `low` to `max`.

## Verdict

Keep the three providers and the split: Claude engineers, DeepSeek does delegated volume, a different model family reviews. Change the effort levels, which are where most of the waste is:

1. **Subagents: DeepSeek `high` -> `max`.** Index 58.5 -> 64.5 for $1.14 -> $1.17 per task [B1].
2. **Reviewer: GLM-5.4 `high` -> `max`.** Its 88.1% non-hallucination exists only at `max`; at `high` it is 48.0% [B2].
3. **Engineering: keep Sonnet 5.6 and pin it at `high`.** `auto` may pick `xhigh`, which doubles the cost per task for +1.5 index, inside the margin of error [B6]. In long loops Sonnet costs half of Opus per call, so a subscription lasts longer.
4. **Keep Opus 5.6 `high` for planning and hard sessions.** `xhigh` costs 58% more per task for +0.4 index [B3].
5. **Turn off next-message predictions and idle recaps.** They use the main model for little benefit.

A local LLM is worth buying for privacy and independence, **not to save money** (see [Break-even](#break-even)).

## How to read the numbers

- **Index, Coding, Agents**: BenchLeader, 0-100, 50 = average model. Differences under about 5 are noise.
- **TB**: Terminal-Bench 4.1 as run by Artificial Analysis (AA), % solved.
- **$/task**: AA's cost to run one of its index tasks at list price. Best for isolated jobs.
- **$/1k calls**: list price applied to the token mix below. Best for long agent loops.

The two cost columns can disagree. The measured main loop is **about 97% cached input**, so the cached-input price matters more than the headline price.

## Token mix used for the cost column

Average tokens per call, measured from the owner's agent sessions over 11 days:

| Traffic | Fresh in | Cached in | Out |
|---|---:|---:|---:|
| Main loop | 5,000 | 148,000 | 1,300 |
| Subagents | 5,900 | 67,000 | 1,400 |
| Utility (titles, memory, recaps) | 1,300 | 66,000 | 250 |

## Model comparison

Each row is one effort level, because effort changes the result as much as the model does.

| Model @ effort | Index | Coding | Agents | TB % | Tok/s | $/task | $/1k main calls | Good for |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Claude Opus 5.6 @ xhigh | 87.1 | 90 | 87 | 68.7 | 116 | 3.48 | 94.90 | Hardest design only |
| **Claude Opus 5.6 @ high** | 86.7 | 89 | 87 | 67.7 | 117 | 2.20 | 94.90 | Planning, hard sessions |
| Claude Opus 5.6 @ low | 85.8 | 91 | 84 | 64.6 | 115 | 1.44 | 94.90 | Short, hard, isolated jobs: same $/task as Sonnet `high` |
| **Claude Sonnet 5.6 @ high** | 82.6 | 89 | 80 | 57.1 | 154 | 1.42 | 47.45 | Engineering: half of Opus in long loops |
| Claude Sonnet 5.6 @ low | 76.0 | 81 | 69 | - | 148 | 0.56 | 47.45 | Last step before leaving Claude |
| GPT-6.3 Astra @ xhigh | 80.8 | 81 | 93 | 66.7 | 48 | 3.39 | 149.93 | Computer use; too dear here |
| **GPT-6.2 Sol @ medium** | 73.5 | 78 | 73 | - | 72 | 0.47 | 37.48 | Code review after the pass ends |
| Kimi K3.1 Pro @ max | 66.7 | 69 | 68 | 69.2 | 39 | 4.55 | 52.31 | Rare hard terminal work |
| **DeepSeek 1214 @ max** | 64.5 | 70 | 68 | 55.6 | 231 | 1.17 | 1.95 | Coding subagents, overflow |
| DeepSeek 1214 @ high | 58.5 | 63 | 52 | 54.5 | 214 | 1.14 | 1.95 | Today's setting; no reason to keep |
| Kimi K3.2 Flash @ max | 64.2 | 71 | 67 | 58.6 | 157 | 1.13 | 3.91 | Alternative to DeepSeek; 31 min/task |
| **GLM-5.4 @ max** | 62.7 | 69 | 61 | 46.5 | 112 | 9.25 | 43.68 | Fact-checking, while the pass pays |
| GLM-5.4 @ high | - | 61 | - | - | 99 | - | 43.68 | Today's setting; loses the factuality |
| DeepSeek 1017 @ max | 62.9 | 68 | 63 | 32.3 | 272 | 0.69 | 1.95 | Small fast calls (run at `low`) |
| **Muse Ember 1.1 @ xhigh** | 61.5 | 63 | 65 | 45.5 | 292 | 0.08 | 1.09 | Scouts and utility calls |
| Claude Haiku 5.5 @ max | 62.6 | 67 | 62 | - | 252 | 2.28 | 13.70 | Short prompts only: 5x price above 100K tokens |
| GPT-6 Luna @ max | 58.8 | 63 | 55 | - | 142 | 0.27 | 2.62 | Nothing here; 15-21% non-hallucination |

Notes:
- $/1k calls does not vary by effort here because the mix is fixed; in practice lower effort writes fewer tokens.
- Claude rows bill fresh input at the 1-hour cache-write price, as omp does. On a Claude subscription this uses quota, not cash.
- GLM-5.4 and DeepSeek 1017 use Token Pass list prices.
- DeepSeek 1214 is priced direct and off-peak. It doubles 01:00-04:00 and 06:00-10:00 UTC, Monday to Friday [P2]. $/task uses a list price twice the off-peak rate.
- Opus `medium` scores 79.9, below `low`. Read that as noise between runs, not a real dip.
- Muse Ember reaches 54.0% TB at `max`, but omp's catalog stops at `xhigh`.

## Roles: now and ideal

Use the role column with any harness; [Harness mapping](#harness-mapping) gives the setting names.

| Role | What matters | Now | Ideal now | Ideal after the Token Pass ends | If it fails or runs out |
|---|---|---|---|---|---|
| Plan, architecture | Intelligence | Opus 5.6 `high` | Opus 5.6 `high` | same | Kimi K3.1 Pro `high` |
| Engineering | Coding, cached price | Sonnet 5.6 `auto` | Sonnet 5.6 `high` | same | Sonnet `low` -> DeepSeek 1214 `max` |
| Hard engineering session | Intelligence | Opus 5.6, by hand | Opus 5.6 `high`, by hand | same | Sonnet 5.6 `high` |
| Coding subagents | Agents score per $ | DeepSeek 1214 `high` | DeepSeek 1214 **`max`** | same | DeepSeek 1214 on another host |
| Scouts, search, summaries | Speed, price | DeepSeek 1017 `low` | DeepSeek 1017 `low` | Muse Ember 1.1 `xhigh`, or DeepSeek 1214 `low` | DeepSeek 1214 `low` |
| Code review | Different family, coding | GLM-5.4 `high` | GLM-5.4 **`max`** | GPT-6.2 Sol `medium` | DeepSeek 1214 `max` |
| Fact-checking | Non-hallucination | GLM-5.4 `high` (48.0%) | GLM-5.4 **`max`** (88.1%) | GLM-5.4 `max`, paid per call | Muse Ember (79.9%) |
| Utility: titles, memory, judge, commits | Latency, price | 1017 / gpt-oss-120b | same | DeepSeek 1214 `low` / gpt-oss-120b | Vaaya free |
| Predictions, recaps | Nothing | The session's model | **Off** | Off | - |
| Private data | Stays on own hardware | none | none | Local model, once bought | Do not send |

### Routing rules

1. Choose by role first, then effort, then provider.
2. Never review with the family that wrote the code.
3. Long loops: compare $/1k calls. Isolated jobs: compare $/task.
4. Spend prepaid quota that expires (Claude weekly, Token Pass monthly) before cash.
5. Do not switch models mid-session without a reason: the new one re-reads about 150K tokens uncached.
6. Run batch work outside DeepSeek's peak hours.

## Harness mapping

| Role | omp | Claude Code | Codex |
|---|---|---|---|
| Engineering | `modelRoles.default` | `model` | `model` |
| Plan | `modelRoles.plan` | `/model opusplan` (Opus plans, Sonnet executes) | not checked |
| Effort | `:high` suffix | `effortLevel`, `CLAUDE_CODE_EFFORT_LEVEL` | `model_reasoning_effort` |
| Subagents | `modelRoles.task` | `CLAUDE_CODE_SUBAGENT_MODEL`, or `model` and `effort` per agent file | `agents.default_subagent_model`, `agents.default_subagent_reasoning_effort` |
| Review | `modelRoles.slow`, `advisor` | an agent file with its own `model` | `review_model` |
| Fallback | `retry.fallbackChains` | not checked | not checked |

Sources: [K1] [K2] [K3], and omp's own settings. Claude Code on the subscription runs Claude models only, so cross-family review there needs a second harness.

## Future: local models

Hardware is not confirmed. Working target: 24 GB VRAM and 32 GB RAM.

### What the size-management software does

Large mixture-of-experts (MoE) models use a few "experts" per token. These engines keep the busy ones on the GPU and the rest in RAM or on SSD, so a model larger than VRAM still runs. Dense models gain nothing and must fit in memory.

| Engine | License | How it copes with size | Strong at | Watch out |
|---|---|---|---|---|
| llama.cpp | MIT | Manual CPU offload | Models that fit; 4 slots by default | 18 tok/s where Strata got 78 on a 3090 [L3] |
| **Strata** | MIT | Experts in RAM, CPU computes the cold ones | Fastest decode when RAM is large | 3 months old; one request at a time unless `parallel` is set [L4] |
| **Magnitude** | Apache-2.0 | GPU -> RAM -> SSD, with prefetching | Models larger than RAM; fast reading of cold prompts | 6 months old; long-prompt cache bugs fixed only on 12-17 and 12-24 [L5] [L6] |
| vLLM | Apache-2.0 | None: must fit | Many parallel subagents | Takes most of the GPU |
| Ollama | MIT | Basic offload | Easiest start | One request at a time by default |

Independent tests disagree with Magnitude's own figures. One server measured Strata at 47.7 tok/s against Magnitude's 13.8 [L7]; a 16 GB card measured Magnitude 2.8x faster than llama.cpp, though with a smaller quant [L8]. Test on your own machine before choosing.

### Roster by hardware

Speeds are single-request decode. Magnitude figures are the vendor's own, on a 4K prompt with 64 GB RAM (32 GB for the 3060) [L1].

| Hardware | Without size software | With size software | Role it can take |
|---|---|---|---|
| 12 GB (RTX 3060) + 32 GB RAM | Small models only; not a coding agent | Qwen4 35B A3B, 77 tok/s; Qwen3.8 Flash Next, 28 | Utility, private chat |
| **24 GB (RTX 3090) + 64 GB RAM** | **Muse Glimmer 1.5 30B, 125-214 tok/s [L2]** | Qwen3.8 Flash Next, 78-79; DeepSeek V4.1 Flash, 12-15 | Scouts, utility, private work, light coding |
| 32 GB (RTX 5090) + 64 GB RAM | Muse Glimmer 1.5 30B, more context | Qwen3.8 Flash Next, 179; DeepSeek V4.1 Flash, 27-31 | Same, faster |
| 128 GB unified (DGX Spark) | Qwen3.8 Flash Next fits (66 GB) | DeepSeek V4.1 Flash, 42-46; Qwen3.8 Flash Next, 93 | Overnight coding subagents |
| 2 x 24 GB | Qwen3.8 27B on vLLM: 163 tok/s, 331 across 4 requests [L9] | Qwen3.8 Flash Next on Strata, 118 | Parallel subagents |

### Quality of the local candidates

Scores are for full-precision hosted versions. The 2-bit files above will score lower; by how much is unmeasured.

| Model | Index | Coding | TB % | License | Verdict |
|---|---:|---:|---:|---|---|
| DeepSeek V4.1 Flash 1214 | 64.5 | 70 | 55.6 | MIT | Best quality, too slow on one consumer GPU |
| Qwen3.8 Flash Next | 59.8 | 66 | 24.2 | own license | Needs 64 GB RAM to be comfortable |
| Mistral 5 Nano 95B | 58.4 | 65 | 33.8 | own license | 97 tok/s on a 3090; check the license first |
| **Muse Glimmer 1.5 30B** | 57.9 | 62 | 34.8 | Apache-2.0 | **First choice at 24 GB** |
| Qwen4 35B A3B | 52.2 | 53 | 21.7 | Apache-2.0 | Fast utility model |

At 24 GB the size software is optional: Glimmer fits entirely, and in 144 coding runs on one RTX 3090 it scored 77% against 71% for the streamed Qwen3.8 Flash Next [L2]. The software starts to matter when you want DeepSeek-class quality at home.

### The limit to plan around: reading, not writing

The main loop carries about 150K tokens. Time to read that once, uncached, extrapolated from short-prompt speeds:

| On an RTX 3090 | Read speed | Time for 148K tokens |
|---|---:|---:|
| Qwen3.8 Flash Next, Strata | 2,738 tok/s | about 54 s |
| Qwen3.8 Flash Next, Magnitude | 1,044 tok/s | about 2.4 min |
| DeepSeek V4.1 Flash, Magnitude | 293 tok/s | about 8.4 min |

So keep the main loop in the cloud. Give local models short, isolated jobs, and require a working long-prompt cache before anything else.

### Break-even

A used RTX 3090 sells for about US$1,365-1,706, with asking prices near $2,000 [C1] [C2]. Subagents and utility calls, the work a local model could take over, cost only a few dollars a month at these API prices. At about $6 a month the card alone would take **about 19 years or more** to pay back, before the rest of the machine and electricity.

Buy if at least one holds:
- Private data must stay on your hardware.
- Cash spend on DeepSeek-class models passes about $100 a month (card pays back in roughly 14-20 months).
- Unattended agents need a hard spending ceiling.

If you buy: 24 GB VRAM, **64 GB RAM instead of 32**, and a PCIe 4.0+ NVMe SSD. Start with Glimmer on llama.cpp, then compare Strata and Magnitude.

## Apply

Proposed omp settings, not applied:

```diff
 modelRoles:
-  default: anthropic/claude-sonnet-5-6
+  default: anthropic/claude-sonnet-5-6:high
-  task: deepseek/deepseek-flash:high
+  task: deepseek/deepseek-flash:max
-  slow: vercel-ai-gateway/zai/glm-5.4:high
-  advisor: vercel-ai-gateway/zai/glm-5.4:high
+  slow: vercel-ai-gateway/zai/glm-5.4:max
+  advisor: vercel-ai-gateway/zai/glm-5.4:max
 composer:
+  predictions: false
+recap:
+  enabled: false
```

Also change `deepseek/deepseek-flash:high` to `:max` in the `default`, `plan` and `slow` fallback chains. In the `slow` chain, move DeepSeek above Sonnet, since Sonnet now writes the code it would review. The Sonnet `high` -> `low` step is manual: omp's reserve moves straight to the fallback chain.

Muse Ember and GPT-6.2 Sol would need pay-as-you-go gateway credits. That is undecided.

## Refresh

Each command reads a live source and was run on 2027-01-02.

```bash
# Scores, speed, price: top 100 configurations, rebuilt hourly
curl -s https://www.benchleader.com/data/leaderboard.json |
  jq -r '.as_of, (.rows[] | [.model,.effort,.index,.coding,.agentic,.output_tokens_per_second] | @tsv)'

# One model, every effort level. Add .md to any BenchLeader page
curl -s https://www.benchleader.com/models/glm-5-4.md | grep -E 'non-hallucination|Terminal-Bench 4.1'

# Prices per 1M tokens: input, cached, output
curl -s https://ai-gateway.vercel.sh/v1/models |
  jq -r '.data[] | select(.id | test("opus-5.6$|flash-1214$|muse-ember-1.1$|glm-5.4$"))
         | [.id, (.pricing.input|tonumber*1e6), (.pricing.input_cache_read|tonumber*1e6), (.pricing.output|tonumber*1e6)] | @tsv'
```

To measure speed from your own machine: `omp bench <provider/model> --profile chat --runs 4` (spends tokens).

**Change a role only if** the challenger leads by more than 5 index points at similar cost, or costs under half within 5 points, and then passes 10-20 of your own tasks.

| Trigger | Re-check |
|---|---|
| Vercel Token Pass ends or resets | Scout, review and utility rows |
| New Claude, DeepSeek, GPT or Kimi release | That model's row, every effort level |
| Claude weekly limit hit twice in a month | Engineering effort, then the plan tier |
| Hardware bought | Local tables, measured on your machine |

## Risks

- The index is an aggregate with margins of 3-5 points; your own tasks may rank models differently.
- Opus 5.6 and Sonnet 5.6 are 13 days old, so their scores may still move.
- Strata and Magnitude are both young and mostly one developer's work (73% and 77% of recent commits).

## Sources

Read on 2027-01-02. "Live feed" marks sources that stay current.

| ID | Source | Used for | Live feed |
|---|---|---|---|
| B1 | https://www.benchleader.com/models/deepseek-v4-1-flash-1214 | DeepSeek by effort | yes, `.md` |
| B2 | https://www.benchleader.com/models/glm-5-4 | GLM factuality by effort | yes, `.md` |
| B3 | https://www.benchleader.com/models/claude-opus-5-6 | Opus by effort | yes, `.md` |
| B6 | https://www.benchleader.com/models/claude-sonnet-5-6 | Sonnet by effort | yes, `.md` |
| B4 | https://www.benchleader.com/data/leaderboard.json | Ranking | yes, hourly |
| B5 | https://www.benchleader.com/benchmarks/aa_terminalbench_41 | Terminal-Bench 4.1 (AA) | yes, `.md` |
| P1 | https://platform.claude.com/docs/en/about-claude/pricing | Claude prices, cache writes, Haiku tier | page |
| P2 | https://api-docs.deepseek.com/quick_start/pricing | DeepSeek prices and peak hours | page |
| P3 | https://ai-gateway.vercel.sh/v1/models | Gateway prices | yes, JSON |
| P4 | https://vercel.com/docs/ai-gateway/token-pass | Pass models and limits | page |
| P5 | https://openrouter.ai/api/v1/models | Price cross-check | yes, JSON |
| K1 | https://code.claude.com/docs/en/model-config | Claude Code settings | page |
| K2 | https://code.claude.com/docs/en/sub-agents | Claude Code subagents | page |
| K3 | https://developers.openai.com/codex/config-reference | Codex settings | page |
| L1 | https://magnitude.dev/benchmarks | Magnitude speeds (vendor) | page |
| L2 | https://www.antheia.win/en/posts/localllama-3090-144-coding-runs | 144 coding runs on a 3090 | no |
| L3 | https://insiderllm.com/guides/strata-vs-llama-cpp-rtx-3090 | Strata against llama.cpp | no |
| L4 | https://github.com/Niko1221/Strata/blob/main/docs/DETAILS.md | Strata design and limits | yes |
| L5 | https://github.com/magnitudedev/magnitude/issues/704 | 32K cache bug, closed 2026-12-24 | yes |
| L6 | https://github.com/magnitudedev/magnitude/issues/586 | Slow re-read bug, closed 2026-12-17 | yes |
| L7 | https://note.com/loyal_tulip3406/n/n20b50b34e26b?hl=en | Strata against Magnitude | no |
| L8 | https://aiview.tw/articles/magnitude-16gb-rtx-5060-ti-qwen4-flash-next-test-2026-12 | Magnitude on 16 GB | no |
| L9 | https://llamaperf.com/gpu/rtx-3090 | Community 3090 speeds, one and two cards | yes |
| L10 | https://www.tomshardware.com/tech-industry/artificial-intelligence/open-source-ai-engine-squeezes-deepseeks-massive-552-billion-parameter-ai-onto-a-12gb-rtx-3060-by-streaming-80-percent-of-it-from-an-ssd-claims-6-tokens-per-second-with-just-32gb-of-ram | December DeepSeek speeds (the lower figures) | no |
| C1 | https://www.getpcparts.com/market-prices/gpu-graphics-cards/rtx-3090 | RTX 3090 sold price | yes |
| C2 | https://ragshelf.com/prices | Weekly hardware prices | yes, weekly |

## Where to resume

1. Decide on the effort changes in [Apply](#apply).
2. Decide whether to use pay-as-you-go credits for reviews and scouts once the Token Pass ends.
3. Run [Refresh](#refresh) monthly, or when a trigger above occurs.
