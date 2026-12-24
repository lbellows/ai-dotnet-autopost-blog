---
layout: post
title: "Claude's Resumable Messages Fix the Most Expensive Bug in Agent Code"
date: 2026-12-24 13:22:22 -0500
tags: [december, sdk, microsoft, messages, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

Anthropic's .NET SDK shipped version 13.25.0 on December 22, and buried in the changelog is a beta that changes how long Claude generations behave: Resumable Messages, gated behind the `resumption-2026-10-08` header. Instead of losing a half-finished response when a turn stops at `max_tokens`, hits a server timeout, or pauses, you can ask the server to continue it. Alongside it came a smaller but sharper breaking change — `stop_details` is now a union on beta messages — plus a fix that quietly prevents corrupted conversation history when you round-trip messages through `IChatClient`.

If you've ever built an agent that streams a long tool-call plan, watched it die at a token ceiling, and then re-sent the entire turn from scratch, this is the release you've been waiting for — even if the wait wasn't exactly brief.

![Claude's Resumable Messages Fix the Most Expensive Bug in Agent Code meme](https://i.imgflip.com/b8s7cz.jpg)

## What "resumption" actually buys you

The mechanics, per the SDK release notes, are two API additions:

- A `resumption` field that tells the server to continue a response that stopped at a limit.
- `server_timeout_minutes`, which sets how long the server is allowed to work on the turn.

The practical consequence is that a truncated generation becomes recoverable rather than a restart. For agent workloads, that's the difference between paying for the prefill once and paying for it repeatedly. Note that no pricing or context-limit change was disclosed in the sources — so treat this as a latency-and-reliability win first, and verify the billing shape against your own usage reports before you budget for savings.

That last point matters more than it sounds. Anthropic also changed Claude Enterprise cost and usage reports on December 22 so that `model`, `product`, and `context_window` can be `null` in data from November 1, 2026 onward. If your dashboards do `report.model.Split('-')[1]`, they're now one null reference away from a very quiet incident. Null-handling in a billing pipeline is not glamorous, but neither is a 3 a.m. page.

## The breaking change hiding in the changelog

The headline-grabbing line is subtler than it looks: `api: return the BetaStopDetails union from StopDetails on beta messages`. In beta types, `stop_details` is now a union, and you have to check its type before reading refusal fields. Code that compiled against the old flat shape will fail to build — the release notes call out `error CS1061` specifically — which is the good outcome. Silent runtime surprises are worse.

The third fix is the one I'd flag to anyone using the `IChatClient` adapter: tool results now record how the request sent them in `AdditionalProperties["anthropic:tool_results"]`. Without that, saving and reloading a conversation could replay tool results in a form the API rejects with `Invalid signature in thinking block`. The error message points at thinking blocks; the actual problem is the round-tripped tool results. The fix also makes a paused turn resume before a new tool runner sends tool changes or a compaction.

## Where this fits with the model rollout

None of this is model news, and that's deliberate. Claude Opus 5.6 and Sonnet 5.6 were announced December 21 and are now generally available in Microsoft Foundry at $4 input / $20 output and $2 input / $10 output per million tokens respectively, with cache pricing of $0.20 per million for cache hits ([Foundry announcement](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/claude-opus-5-6-and-claude-sonnet-5-6-now-available-in-microsoft-foundry/4583401)). The same two models continued rolling out into Copilot surfaces on December 22, with pricing newly listed for Vertex AI, GitHub Copilot, and Foundry in the [daily price log](https://agent2l.com/changes).

What's new since the launch is the plumbing around it: the SDK now recognizes `claude-opus-5-6` and `claude-sonnet-5-6` model IDs in the Copilot SDK previews published December 22 and 23 ([preview.5](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.5)), and the Anthropic .NET SDK's examples now use Sonnet 5.6. If you were waiting for tooling to catch up before pointing production traffic at the new IDs, that wait is over.

## The rest of the December 22 pile, briefly

Three other things shipped that same day and are worth a glance:

- **Copilot SDK quota API migration** ([preview.4](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.4)): `session.quota` and `session.quota_observation` are replaced by `session.account.getQuota`; use `accountId` instead of `selectionId`, and read usage through `assistant.usage` / `model.call_failure`. `quotaSnapshots` is deprecated. Any agent that displays remaining quota needs to move.
- **Copilot SDK MCP name collision** ([preview.5](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.5)): a client MCP server named `github-mcp-server` is now dropped with only a logged warning when the CLI adds its built-in one. If your GitHub MCP server silently stopped appearing, that's why — rename it to something like `my-github`.
- **Linux proxy support**: sessions now honor GNOME manual and PAC proxy settings when the runtime directory isn't writable. Corporate runner users, this one's for you.

And on the Azure side, `Azure.ResourceManager.ContainerService` 1.11.0 landed with api-version `2026-10-01`, AKS control-plane scaling sizes `H2`/`H4`/`H8`/`Disabled`, and the `Ubuntu2604` OS SKU. It also carries a genuine breaking change: upgrade-profile resource lookups now throw `ArgumentException` if the singleton name isn't `default` ([release notes](https://github.com/Azure/azure-sdk-for-net/releases?after=143146)). If you passed `latest` there, you'll find out the hard way.

## What to do before the holidays

Upgrade the Anthropic .NET SDK, check your `StopDetails` reads on beta messages, and add a null guard to any usage-report parser before the November-dated data backfills into your dashboards. Then wire up resumption on the one agent turn that keeps timing out — that's the fastest way to learn whether the billing story matches the latency story. Verify before you celebrate.

**Further reading**

- https://github.com/anthropics/anthropic-sdk-csharp/releases
- https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/claude-opus-5-6-and-claude-sonnet-5-6-now-available-in-microsoft-foundry/4583401
- https://agent2l.com/changes
- https://deployedbyai.com/log/month/2026-12/
- https://github.com/microsoft/copilot-sdk/releases
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.4
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.5
- https://github.com/Azure/azure-sdk-for-net/releases
- https://github.com/Azure/azure-sdk-for-net/releases?after=143146
- https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.AI.Projects_3.1.0