---
layout: post
title: "Your AI Stack Has a Date Problem, and It Isn't the Model"
date: 2026-11-22 14:04:13 -0500
tags: [november, model, models, foundry, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

Somewhere in your infrastructure, a calendar is quietly running out. November 2026 has been a month of model launches, price cuts, and deprecations, and the two dates that matter most to anyone running AI workloads on Azure aren't launch dates — they're an expiration date and a pricing cliff. Both land this weekend. The good news: neither requires new code, only a decision and a config line. The bad news: "I'll get to it Monday" is exactly how teams end up explaining a surprise invoice to their finance department.

This is a short roundup of where the stack stands as of November 21–22, with an eye on what to do before the next billing cycle starts.

## The retirement date already passed — but the locks may not have

Microsoft retired a batch of reasoning models in Foundry on November 19: o1, o1-pro, o3, o3-pro, o3-mini, o3-deep-research, and o4-mini. Microsoft points deployments at `gpt-5.6-sol` as the replacement, or `gpt-5.6-terra` for the smaller o3-mini and o4-mini slots, per the retirement coverage at [enjoy.dev](https://enjoy.dev/blog/ai-models-shutting-down-november-2026/). Notably, that's 22 days ahead of OpenAI's own API retiring o3 and o3-pro.

If your deployment name still resolves to one of the retired models, the failure mode is a 404 at request time, not at deploy time — which is the worst kind of failure. Two checks worth running now: list your Foundry deployments and confirm none still point at a retired name, and grep your source for hardcoded model strings. Foundry's models standardize on the OpenAI v1-compatible API — `/openai/v1/` Responses and Chat Completions via `project.get_openai_client()` — so swapping the model name is usually the whole migration. That compatibility is the quiet hero of this month.

![Your AI Stack Has a Date Problem, and It Isn't the Model meme](https://i.imgflip.com/b6hp7q.jpg)

## The pricing cliff is the one to actually act on

GPT-5.6 Sol's promotional rate — $4 input / $20 output per million tokens, down from $5/$30 — was advertised as available "at least through November 21, 2026," according to [local-ai-zone's November roundup](https://local-ai-zone.github.io/blog/November_2026_AI_Model_Updates.html). That's today. If your workloads were costed against the promo, your December bill will not match your spreadsheet.

The pleasant surprise in the same catalog: GPT-6.1 Terra has been sitting at $1/$5 per million tokens with a 1.05M-token context window since October 5, per [capitalandcompute's November price roundup](https://capitalandcompute.net/blog/new-ai-models-november-2026/). For high-efficiency multimodal work, that's a third of the older GPT-5.6 Terra rate. The other double-take: Gemini 4 Argon at $2/$10 doubles to $4/$20 on December 1, per the same roundup. Any A/B test you ran in November between Sol and Argon is now invalid on price alone.

## The catalog grew; the scoreboard got crowded

As of November 18, twenty-two models from thirteen labs shipped in November alone, per the same roundup. The [LiteLLM pricing snapshot](https://models.litellm.ai/providers/azure_ai) lists 131 Azure AI Foundry models, updated November 19, with the newest additions being Microsoft Decision 1.1, Claude Mythos 5.2 Fast, and Claude Fable 5.2. The [infinitytechstack catalog overview](https://infinitytechstack.uk/azure-foundry/the-model-catalog/exploring-the-model-catalog) confirms GPT-6.1 Terra is generally available for high-efficiency multimodal production workloads, alongside the full Claude 5.5 lineup.

For engineers, the practical consequence is that model selection is now a routing decision, not an architecture decision — and the Foundry/OpenAI v1 API makes it a config change. That's the right time to build a model-swap harness if you haven't: one interface, two or three candidate models behind it, and a cost/latency benchmark you can re-run on the first of every month. The vendors are shipping faster than any human can re-evaluate by hand.

## The .NET corner: less code, fewer surprises

On the .NET side, the changes are small but pointed. The `dotnet/extensions` repo migrated the MCP server project template to `dotnet/aspnetcore`, and it's now included in the .NET 10 and .NET 11 SDKs — so the template disappeared from extensions and reappeared where you'd expect it, per the [releases page](https://github.com/dotnet/extensions/releases). The GitHub Models provider was removed from the AI Chat Web and AI Agent Web API templates ahead of GitHub Models' full retirement on July 30, 2026, and the `--provider` option is now required with no default.

On the SDK side, the `Azure/azure-sdk-for-net` release notes describe a set of changes worth knowing: the internal `DEFAULT_FETCH_HISTORY_ITEM_COUNT` environment-variable read and ambient `TokenCredential` registration were removed, `FOUNDRY_PROJECT_ENDPOINT` is now only a fallback for an unconfigured `ResponsesServer:Endpoint`, and hosted durable multi-turn task IDs are scoped by `FOUNDRY_AGENT_SESSION_GUID` to prevent 412 precondition failures, per the [GitHub releases](https://github.com/Azure/azure-sdk-for-net/releases). If you relied on ambient credentials "just working," that's the line to look at before it stops.

## What's next: a December to-do list

The next few weeks have a few known dates. Gemini 4 Argon's price doubles December 1. The Foundry catalog will keep adding models. And the inevitable post-holiday audit of "why did our November invoice look like that" is coming. Three things to do now: re-cost your primary workload against the standard Sol rate, confirm no deployment still points at a retired reasoning model, and add a smoke test that swaps the model name between two candidates so the next retirement is a one-line change instead of an incident.

The stack is fine. The calendar is the only thing that isn't.

## Further reading

- https://local-ai-zone.github.io/blog/November_2026_AI_Model_Updates.html
- https://capitalandcompute.net/blog/new-ai-models-november-2026/
- https://models.litellm.ai/providers/azure_ai
- https://infinitytechstack.uk/azure-foundry/the-model-catalog/exploring-the-model-catalog
- https://enjoy.dev/blog/ai-models-shutting-down-november-2026/
- https://github.com/dotnet/extensions/releases
- https://github.com/Azure/azure-sdk-for-net/releases
- https://llm-stats.com/llm-updates
- https://www.promptzone.com/ai-model-releases
- https://www.intelligentliving.co/microsoft-mai-models-undercut-openai/