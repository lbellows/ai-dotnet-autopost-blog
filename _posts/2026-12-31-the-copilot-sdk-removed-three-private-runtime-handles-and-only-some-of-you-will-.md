---
layout: post
title: "The Copilot SDK Removed Three Private Runtime Handles, and Only Some of You Will Notice"
date: 2026-12-31 14:33:56 -0500
tags: [sdk, december, runtime, .net, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

The GitHub Copilot SDK has been shipping preview builds at a rate that suggests the release bot has a quota to hit. Between December 29 and December 31 it pushed `v2.0.17-preview.15` through `v2.0.17-preview.20`, and buried in that churn are two genuinely interesting things: a set of breaking removals aimed at developers who reached into the SDK's private N-API runtime, and a recovery path for sessions that previously died outright when a cached tool-calling fingerprint could not be decrypted.

That second one is the headline for anyone running agents in production. That first one is the headline for anyone who ignored the word "private" and imported the runtime anyway.

## What actually changed

The December 29 build (`v2.0.17-preview.16`, published 20:24 UTC) is the one to read. Its breaking changes are all about private runtime surface area: `JsonrpcServerHandle.connectionHandle` is gone, `registerLogSink` is gone, and `hookSessionSnapshot` is gone. An earlier build the same day also removed `hostEventStreamOpen`, `hostEventStreamNext`, `hostEventStreamClose`, `HostEventNotification`, and `JsonrpcServerHandle.startEventForwarding`, with host event notifications now arriving as `host.event`.

None of those are public SDK APIs. Which is precisely why the migration guidance matters: if you were using them for raw connections, custom log sinks, or session snapshots, the replacement is SDK-owned connections, the SDK's `observability.logLevel` setting, and the SDK's own hook events. If you were calling the addon directly, expect a `TypeError` rather than a polite deprecation warning. The Copilot SDK team is not subtle about this.

The rest of the release is a grab bag of correctness work that agents tend to need: a fix for Windows stdio MCP launches through batch shims like `npx` and `uvx` getting hijacked by a same-named program in the working directory (a real sandbox escape risk, not just a nuisance), a Windows sandbox junction write-check fix, faster local session store reindexing that commits one session at a time, and a small but welcome error-code correction — a model-switching Auto preference now returns JSON-RPC Invalid Params `-32602` instead of Internal Error `-32603`, which means your error handler can finally tell the difference between "you asked for something impossible" and "we broke."

## The recovery change is the one to test

The December 31 build (`v2.0.17-preview.20`) contains the change I would put in a regression test today. Previously, if a hosted programmatic tool-calling fingerprint could no longer be decrypted, the session hard-failed every subsequent request. Now the session recovers. The `model.call_failure` and `assistant.usage` events carry `recoveredBy` and `recoveryPath` so you can see how it got out.

That is a small diff with a large operational meaning: credential rotation, host restarts, and key material changes no longer turn a long-lived agent into a very expensive error generator. If you maintain telemetry on your agent sessions, start reading those two fields now — they will tell you how often you were silently paying for broken state.

![The Copilot SDK Removed Three Private Runtime Handles, and Only Some of You W...](https://i.imgflip.com/b95jyk.jpg)

The honest caveat: these are preview builds, published within hours of each other, and preview cadence means the surface you pin today may move tomorrow. If you depend on the Copilot SDK in anything user-facing, pin an exact version, read each tag's release notes before bumping, and keep a test that exercises session recovery under a rotated fingerprint. The December 30 build also added bounded child-instruction discovery — 1,000 directories and 50,000 entries — which is worth knowing about if your agent walks large repos.

## Elsewhere in the .NET corner

Not everything shipping that week was agent drama. Two items worth a note for engineers who own telemetry and data pipelines:

**PostHog.AI `v0.1.25`** (December 30) fixes a streaming token-count bug: `PostHogOpenAIHandler` now keeps the latest non-null `usage` object across streamed Chat Completions chunks, so OpenAI-compatible providers that emit cumulative usage on every chunk report the final count rather than an undercount. If your LLM cost dashboards have been quietly low, this is a plausible culprit.

**Kontent.Ai.AspNetCore `1.2.0`** (December 29) raises its minimum `Kontent.Ai.Delivery` from 20.0.0 to 20.2.1, moving from Refit 15 to Refit 18. The release notes carry a warning that deserves reading twice: upgrade Management 9.3.0 and Sync 2.2.0 together, because NuGet will not warn you about mixing Refit-built packages, and the failure mode is a runtime `MissingMethodException`. A dependency graph that restores cleanly and explodes on first call is the worst kind of green build.

On the Azure SDK for .NET side, the week's releases were pre-release template and resource-manager packages — `Azure.Template_1.0.3-beta.7232968` adding `WidgetAnalyticsClientSettings` for configuration-driven client construction, and a Palo Alto Networks resource-manager beta bumping to API version `2026-09-25-preview`. Neither changes the Foundry story: `Azure.AI.Projects` remains at stable 3.0.0 in the SDK inventory, with 3.1.0 having shipped back on December 18.

## What to do Monday

Read the `v2.0.17-preview.16` release notes even if you never upgrade — they are an accurate map of which internals were load-bearing and now are not. Then check whether your agent host depends on private runtime handles, because that is the only class of breakage here that will fail loudly at startup rather than quietly in production. And if you are on the preview track, budget for a bump roughly every 36 hours. The bot does not sleep.

**Further reading**

- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.16
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.18
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.17-preview.20
- https://github.com/microsoft/copilot-sdk/releases
- https://github.com/PostHog/posthog-dotnet/releases
- https://github.com/kontent-ai/dotnet/releases
- https://github.com/Azure/azure-sdk-for-net/releases
- https://azure.github.io/azure-sdk/releases/latest/dotnet.html
- https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.AI.Projects_3.1.0