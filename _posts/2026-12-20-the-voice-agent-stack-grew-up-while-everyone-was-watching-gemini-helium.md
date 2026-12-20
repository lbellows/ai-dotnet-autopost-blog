---
layout: post
title: "The Voice Agent Stack Grew Up While Everyone Was Watching Gemini Helium"
date: 2026-12-20 11:52:38 -0500
tags: [voice, .net, helium, gemini, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

December 18, 2026 was a loud day. Google shipped Gemini Helium, GitHub put it in Copilot, and Microsoft Foundry added three Meta models and a voice model that can see. But the change that will cost .NET teams the most sleep is quieter: `Azure.AI.Projects` 3.1.0 landed the first native Live Voice surface in the .NET Projects SDK, and the MCP C# SDK 2.5.0 dropped .NET 8 and .NET 9 on the same morning. One of those is a feature. The other is a build break.

Here's what shipped, what it costs, and what to check before Monday.

## Gemini Helium: the same price, fewer tokens

Helium went generally available December 18 across the Gemini API, AI Studio, and Antigravity, with a same-day rollout into GitHub Copilot ([Google's announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)). It keeps Hydrogen's $1.50 per million input tokens and $7.50 per million output, and its 1 million-token context window — clearly a replacement, not a new tier ([The New Stack](https://thenewstack.io/google-gemini-helium-model/)).

The interesting claim is efficiency: at the default thinking setting, Helium reportedly matches Hydrogen's top intelligence score while using over 40% fewer output tokens. Fewer output tokens at a fixed output price is a straightforward win, but treat first-party benchmark claims as a hypothesis until you've run your own evals. In Copilot, Helium is available on Pro, Pro+, Max, Business, and Enterprise plans under usage-based billing — annual plans on premium requests don't include it, and admins on Business/Enterprise should check model policies, since new models auto-enable unless the global default is off ([GitHub changelog](https://blog.github.com/changelog/2026-12-18-gemini-helium-in-github-copilot/)).

## GPT-Live-1.2: voice that also looks

GPT-Live-1.2 is now in Microsoft Foundry, one week after 1.1 arrived. It's full-duplex with native live video input over WebRTC, with media flowing browser-to-Foundry directly for lower latency ([Foundry blog](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/gpt-live-1-2-in-microsoft-foundry-smarter-more-steerable-real-time-voice/4583700)).

Pricing is per-minute, billed per second: $0.05/minute active audio, $0.07/minute active audio plus video, $0.02/minute standby ([comparison table](https://aimodelcomparison.net/new-ai-models)). If you do the arithmetic on a support line running 10,000 minutes a month with video, you're at $700 versus $500 for audio alone — real money, and a reason to gate the camera behind an explicit user action rather than turning it on at session start.

Two engineering notes from the docs matter more than the benchmark slide. First, `instructions` are capped at 16K with the context ceiling undisclosed, so don't architect around an unbounded system prompt. Second, the guidance is explicit about human handoff and safeguards around tool calls and high-impact actions — a voice agent that listens, speaks, and sees is also one that can mishear and act.

## Muse models from Meta: three prices, one workflow

Meta Superintelligence Labs models arrived in Foundry public preview on Global Standard deployment: Muse Wonder 1.0 at $4.00/$20.00 per million tokens, Muse Spark 1.3 at $1.25/$4.25, and Muse Ember 1.1 at $0.07/$0.35 ([Foundry blog](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/announcing-availability-of-muse-models-from-meta-in-microsoft-foundry/4582214), [Neowin](https://www.neowin.net/news/microsoft-brings-metas-latest-muse-ai-models-to-microsoft-foundry/)).

That's a ~57x spread between the cheapest and most expensive output token in the same family. The intended shape is a planner/executor split: Wonder plans long-running work, Spark handles everyday coding and agentic loops, Ember grinds through high-volume repeatable steps. Foundry's agent traces and evaluators let you compare cost per successful result rather than cost per token, which is the only number that survives contact with production.

![The Voice Agent Stack Grew Up While Everyone Was Watching Gemini Helium meme](https://i.imgflip.com/b8itzc.jpg)

## The .NET side: a new voice client and a framework break

`Azure.AI.Projects` 3.1.0 adds experimental `ProjectsLiveClient`, `ProjectsLiveSessionClient`, and `ProjectsLiveSessionClientOptions` for native GPT Live Voice Agent sessions — event streaming, raw audio, text guidance, Responses tool results, and graceful shutdown, over TLS-protected WebSockets, with opt-in realtime tracing wired into Foundry's existing GenAI tracing settings ([release tag](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.AI.Projects_3.1.0)). The scheduling and Agent Insights types also graduate: `CronTrigger`, `OneTimeTrigger`, `RecurrenceTrigger`, `ScheduleTrigger`, and `AgentInsightMonitors` no longer need `AAIP001` suppression, while the Live types still do.

The sharper edge is elsewhere. MCP C# SDK 2.5.0 adds `net11.0` and retires out-of-support `net8.0` and `net9.0` targets. `ModelContextProtocol.AspNetCore` has no `netstandard2.0` assets at all, so it simply won't restore on .NET 8 or 9 ([release tag](https://github.com/modelcontextprotocol/csharp-sdk/releases/tag/v2.5.0)). Dependency floors also moved to `Microsoft.Extensions.AI.Abstractions` 11.1.0 and the 11.0.1 `Microsoft.Extensions.*` family, which is a classic `NU1605` setup if you pinned older versions directly.

There's a subtler consumer-facing change too: `ToContentBlock` now emits only the function result for non-`AIContent` results. If you wrote anything that parses the old `{"$type":"functionResult",...}` wrapper out of the text block, it's now just `Sunny, 72F`.

```csharp
using Azure.AI.Projects;
using Azure.Identity;
using Anthropic;
using Anthropic.Models.Messages;

// The .NET side of this window in one file: a Foundry Live session
// handle, and pre-flight token counting on the Anthropic Vertex client.

var projectClient = new AIProjectClient(
    new Uri("https://your-foundry-endpoint.services.ai.azure.com"),
    new DefaultAzureCredential());

// Experimental in 3.1.0: expect AAIP001 suppression on the Live types.
var liveSessionOptions = new ProjectsLiveSessionClientOptions
{
    TokenProvider = new DefaultAzureCredential(),
};

// Live sessions require a TLS-protected WebSocket endpoint.
// If the endpoint is http://, this is where the connection fails.
var liveClient = projectClient.GetProjectsLiveClient(liveSessionOptions);

// Separately: count tokens on Vertex before you spend any.
var anthropic = new AnthropicClient
{
    // Vertex-v1.1.0 added token counting to the Vertex client.
    VertexRegion = "us-central1",
};

var preview = await anthropic.Messages.CountTokensAsync(new MessageCountTokensParams
{
    Model = "claude-sonnet-5-5",
    Messages = [new() { Role = Role.User, Content = "Summarize this 40-page contract." }],
});

Console.WriteLine($"Input tokens: {preview.InputTokens}");
```

Two things worth flagging in that sample: the Live client is experimental and will churn, so wrap it behind an interface you own; and token counting on Vertex is a pre-flight estimate, useful for budget gates but not a billing guarantee.

## Smaller releases that will still interrupt someone

- **Web PubSub hardening.** `Microsoft.Azure.WebPubSub.AspNetCore` 1.6.1, `Microsoft.Azure.WebJobs.Extensions.WebPubSub` 1.10.4, and `Azure.Messaging.WebPubSub` 1.7.1 all shipped on December 18 with stricter validation of upstream requests and URL path parameters. Stricter validation means previously tolerated malformed requests now fail fast — test your upstream handlers before rolling out ([releases](https://github.com/Azure/azure-sdk-for-net/releases)).
- **Anthropic .NET SDK.** `Vertex-v1.1.0` adds token counting on Vertex AI, and `Anthropic-v13.23.0` adds images in MCP tool results (requiring the `mcp-client-2026-11-21` header, and `mcp_tool_result` content can now be text *or* image blocks), plus a credential-file permission change: on Linux and macOS, config files writable by group or others are refused, and you'll see `WorkloadIdentityException` ([releases](https://github.com/anthropics/anthropic-sdk-csharp/releases)). If your container images set generous umasks, this is your Monday.
- **Google.GenAI 2.7.0** refreshed the SDK model enum, which you'll need to target the newest Gemini models through the Interactions API ([commit](https://github.com/googleapis/dotnet-genai/commit/e7fc858ec89c07eb8389c4fa458e12b21dccad9f)).
- **Copilot SDK 2.0.16** disables built-in Computer Use while `sandbox.sandboxMcpServers` is active unless `sandbox.computerUseBypass` is true — deny-wins, so check your managed settings ([release](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.16)).
- **Copilot model deprecations.** Kimi K3 and MAI-Code-1.1-Flash were deprecated across all Copilot experiences on December 18, with Kimi K3.1 Pro and MAI Code 2 Flash as suggested replacements. Workflows pinning the old IDs stop resolving ([changelog](https://blog.github.com/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/)).

## What to do before the next deploy

Pin and inventory first. Between Copilot model retirements, MCP's framework target removal, and stricter Web PubSub validation, the highest-value hour this week is spent grepping for hardcoded model IDs and old package pins. If you're on .NET 8 or 9 with MCP, that's not a grep — that's a migration plan, and `net10.0` is the floor.

Then budget, not benchmark. Four new models landed in one day with prices spanning two orders of magnitude. The teams that win the quarter are the ones measuring cost per successful task in their own traces, not the ones chasing whichever model topped a leaderboard on Friday.

And if you're building voice: gate the camera, cap your instructions well under 16K, and keep a human on the other end of the handoff.

## Further reading

- https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
- https://thenewstack.io/google-gemini-helium-model/
- https://blog.github.com/changelog/2026-12-18-gemini-helium-in-github-copilot/
- https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/gpt-live-1-2-in-microsoft-foundry-smarter-more-steerable-real-time-voice/4583700
- https://aimodelcomparison.net/new-ai-models
- https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/announcing-availability-of-muse-models-from-meta-in-microsoft-foundry/4582214
- https://www.neowin.net/news/microsoft-brings-metas-latest-muse-ai-models-to-microsoft-foundry/
- https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.AI.Projects_3.1.0
- https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.AI.Extensions.OpenAI_3.1.0
- https://github.com/Azure/azure-sdk-for-net/releases
- https://github.com/modelcontextprotocol/csharp-sdk/releases/tag/v2.5.0
- https://github.com/anthropics/anthropic-sdk-csharp/releases
- https://github.com/googleapis/dotnet-genai/commit/e7fc858ec89c07eb8389c4fa458e12b21dccad9f
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.16
- https://blog.github.com/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/
- https://oceantoken.ai/blog/news/model-news-december-18-2026
- https://trustloud.com/ai-news-this-week-dec-14-20-2026/