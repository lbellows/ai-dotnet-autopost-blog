---
layout: post
title: "The Holiday Release Notes Nobody Reads, and the Three That Actually Matter"
date: 2026-12-27 12:50:28 -0500
tags: [auto, december, routing, copilot-sdk, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

The week between Christmas and New Year is when engineering teams ship the things they don't want a lot of meetings about. Between December 25 and 27, 2026, that meant a steady trickle of pre-release SDK tags, one notable API pricing entry, a router that picks your model for you, and a Rust inference engine that Cloudflare open-sourced and simultaneously said it won't bet new deployments on. This is a synopsis of what actually landed, what it costs, and what to check before you return to a full calendar in January.

None of these are headline-grabbing model launches. They're the plumbing changes that quietly break dashboards and CI pipelines — which is exactly the kind of thing worth reading while your coffee is still warm.

## Copilot SDK: four previews, one real breaking change

The `microsoft/copilot-sdk` repo published four pre-release tags across December 25–26, all under `v2.0.17-preview`. Most are additive or cosmetic, but [v2.0.17-preview.10](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.10) carries a genuinely breaking OpenTelemetry change that anyone exporting SDK telemetry needs to account for.

In short: `invoke_agent` spans now include tokens from compaction, image generation, and model calls that happen outside a chat turn, plus cost. That means if your dashboards currently add compaction or image-generation span tokens on top of `invoke_agent` tokens, you are now double-counting. The release notes point teams toward the `gen_ai.client.inference.usage.*` metrics for totals instead. Subagent usage is likewise not attributed to the parent span, so cost attribution queries that assumed otherwise will read low.

The other previews are easier to absorb. [v2.0.17-preview.9](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.9) retires the `GPT6_HYBRID_TESTING` feature flag — sessions on eligible Sol or Astra models (including `gpt-ada`) or GPT-6.1 Terra now always include focused testing guidance unless the system prompt is fully replaced. Setting the flag to `false` now just logs a one-time warning, which is the politest possible way to tell you the switch is gone. [v2.0.17-preview.11](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.11) delivers a Windows startup and large-session resume improvement plus a shutdown race fix when an AHP session is removed mid-shutdown. And `v2.0.17-preview.12` is honest enough to say it contains no SDK-facing changes at all, so skip it.

![The Holiday Release Notes Nobody Reads, and the Three That Actually Matter meme](https://i.imgflip.com/b8x0ub.jpg)

## RoslynMcpServer v0.29.0: fewer tokens to understand your own code

If you run an agent against a large .NET solution, the most practically useful release of the window may be [RoslynMcpServer v0.29.0](https://github.com/JoshuaRamirez/RoslynMcpServer/releases), tagged December 27 with notes dated December 26. It adds a `summary` mode to two tools: `get_symbol_info` and `get_document_outline`.

With `summary: true` (or `--summary` from the CLI), `get_symbol_info` returns per-`kinds` member counts — `kindCount` and `totalCount` — instead of the full member list, and `maxResults` no longer applies. `get_document_outline` behaves similarly, returning per-kind counts with a first line per kind and ignoring `maxDepth` and `maxResults`. For a generated service or controller with hundreds of members, that's one small call to size the file, then a narrow follow-up using `kindFilter` or `nameFilter` to fetch only what the agent needs. Without `summary`, results are unchanged from v0.27.0.

This is a small feature with a large effect on context budgets. Agents that used to spend thousands of tokens dumping an entire class outline can now ask "how big is this thing" first.

## Kimi K3.2 Flash: the 1M-context price that reset expectations

Moonshot AI's Kimi K3.2 Flash went live on OpenRouter on December 25, 2026 (some trackers log a December 22 model date; the public API availability date is the 25th per [OpenRouter listings](https://ballpure.com/ai-models/en/daily/2026-12-25)). The headline numbers: a 1,048,576-token context window at **$0.30 per million input tokens and $1.20 per million output tokens**, with cache reads at $0.006 per million.

Two things worth flagging. First, this is not the cheapest 1M-context model on the market — Tencent's Hy4.1 flash sits at $0.035/$0.14, and an audit cited by [i10X News](https://i10x.ai/news/kimi-k3-2-flash-api-openrouter-cache-pricing-single-host-audit) found 41 cheaper 1M-context rivals undercutting the $1.20 output rate. Second, the API has strict rules: reasoning mode is permanently active and defaults to `max` unless overridden via `reasoning_effort`; custom `temperature` and `top_p` are rejected outright; video inputs must be base64, not remote URLs; and forcing a single named function via `tool_choice` is disabled while reasoning is active — only `none`, `auto`, and `required` work. The 1-hour prompt cache tier isn't exposed on OpenRouter yet.

Median throughput on OpenRouter was around 111 tokens per second with median time to first token near 1,978 ms. That's fine for batch and retrieval work; it is not a latency play.

## Vercel Auto Routing: a router with opinions about your budget

Vercel moved [Auto Routing on AI Gateway into public beta](https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway) on December 26. Send a request to `vercel/auto` and the `vercel/decision` model rates it as Light, Standard, Advanced, or Frontier, then routes to the top-ranked eligible model in that tier — capability first, estimated cache-adjusted price second. Session affinity keeps tool loops and warm prompt caches on the same model and provider, and you can steer routing in plain language, including from coding agents.

There's no routing surcharge: you pay the served model's standard per-token rates, plus the `vercel/decision` call when one runs. Each decision call has 1.5 seconds to answer, and skip cases — tool-result turns among them — don't invoke it at all. It works with AI SDK 6 or later and the OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages APIs. Bring Your Own Key is not supported yet, which is the detail to check before you route anything production-facing.

The practical caution: adding a non-deterministic hop to model selection makes evaluations harder to reproduce. Pin explicitly for budget tests and regression suites, and let auto routing handle the long tail of interactive traffic.

## Cloudflare's Infire: interesting engineering, honest scoping

Cloudflare open-sourced [Infire](https://www.infoq.com/news/2026/12/cloudflare-infire-rust-inference/), a Rust inference engine built for Workers AI, on December 26. The design separates router, prefill server, and decode server onto dedicated machines, transferring KV cache directly between GPU memory via RDMA through Mooncake's Transfer Engine. Internal benchmarks on 8x NVIDIA H200 claim roughly 44% faster prefill and 14% faster decode than SGLang 0.5.18 for Kimi K2.7 Code. It debuted with Llama 3.1-8B and has added Llama 4, Kimi K2.5, and Kimi K2.7 Code.

The part that deserves respect: Cloudflare says it currently lacks support for newer models and advanced serving features, and that it does not intend to use Infire for new model deployments. That's a refreshingly candid framing for an open-source release — read it as a reference implementation for disaggregated prefill/decode, not a drop-in server you should migrate to in January.

## What to do before the calendar fills up

- **Audit your Copilot SDK telemetry** before the next dashboard review. If you're summing `invoke_agent` tokens with compaction or image-generation spans, switch to `gen_ai.client.inference.usage.*` metrics. Check whether any automation still sets `GPT6_HYBRID_TESTING`.
- **Pin models in your eval harness.** Auto routing and reason-first models like K3.2 Flash both trade determinism for convenience or capability. Your regression suite should not be the place you discover that.
- **Validate the Roslyn `summary` mode** against your largest generated files. If you're running agent workflows over a big .NET solution, the token savings are immediate and the migration is a flag.
- **If you're on .NET**, note that `Azure.ResourceManager.Resources.Deployments_1.1.0` shipped stable on December 25 targeting API version `2026-06-01` with compatibility retention for `ExtensionConfigPropertyType`, and `Azure.ResourceManager.ServiceFabricManagedClusters_1.4.0-beta.2` landed the same day with stricter `ArgumentException` behavior for non-`default` singleton upgrade-profile names. Both are on the [azure-sdk-for-net releases page](https://github.com/Azure/azure-sdk-for-net/releases).

The week's theme, if there is one, is that cost and observability are now the hard problems. The models are cheap and plentiful; the plumbing that tells you what they cost and what they did is where the work lives. Happy new year — may your spans be un-double-counted.

## Further reading

- https://github.com/microsoft/copilot-sdk/releases
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.9
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.10
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.11
- https://github.com/JoshuaRamirez/RoslynMcpServer/releases
- https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway
- https://www.infoq.com/news/2026/12/cloudflare-infire-rust-inference/
- https://i10x.ai/news/kimi-k3-2-flash-api-openrouter-cache-pricing-single-host-audit
- https://ballpure.com/ai-models/en/daily/2026-12-25
- https://github.com/Azure/azure-sdk-for-net/releases
- https://github.com/dotnet/core/blob/main/release-notes/10.0/10.0.16/10.0.16.md
- https://developer.microsoft.com/en-us/changelog
- https://agentrank.tools/new/