---
layout: post
title: "Anthropic's .NET SDK Finally Counts Tokens on Bedrock, and Stops Double-Counting Everywhere Else"
date: 2026-12-17 12:42:22 -0500
tags: [bedrock, iam, sdk, .net, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

Anthropic shipped `Anthropic-v13.22.0` and `Bedrock-v1.2.0` for .NET on December 16, 2026, and the headline feature is small enough to miss: token counting now works on the Bedrock client. The rest of the release is the part that actually bites — corrected token usage for server-side and streamed fallbacks (including OpenTelemetry spans), dual-stack IPv4/IPv6 retry behavior in the default `HttpClient`, and a fix for processes sharing one login spinning in a token-refresh loop. If you run Claude through Bedrock from C#, this is a patch worth reading the changelog for.

## Why token counting on Bedrock is more than a convenience

Anthropic's .NET SDK has long shipped platform-specific clients — `Anthropic`, `Bedrock`, `GoogleCloud` — generated from the same API surface. Token counting was available on the standard client but not the Bedrock one, which meant anyone routing Claude through AWS had to either pre-flight against a different endpoint or guess.

Guessing is expensive in two directions. Undercount, and you truncate context mid-agent-loop. Overcount, and you waste budget on padding you didn't need. For agentic workloads that re-read large tool results, neither error is rare. The `Bedrock-v1.2.0` note is terse — "support token counting on the Bedrock client" — but the practical effect is that you can now do the pre-flight check against the same client you're going to send the request through.

Worth being precise about what this is not: it's a client-side convenience on a Bedrock-specific client package, not a new Bedrock API. If you're pinned to an older `Anthropic.SDK` version, nothing changes for you until you bump.

## The usage-reporting fix is the one that matters for billing

The more consequential line in `Anthropic-v13.22.0` is this: "correct token usage for server-side/streamed fallbacks including OpenTelemetry spans."

Read that twice. If your observability pipeline trusts the usage numbers the SDK reports, and any of your traffic went through a server-side fallback or a streamed response, the numbers you've been graphing may not have matched the numbers you were billed for. That's a quiet class of bug: your dashboard looks healthy, your invoice disagrees, and you spend an afternoon blaming the wrong layer.

Anthropic also added telemetry destinations outside beta and cleaned up deprecated fields — the response now returns `telemetry_destination_id` instead of `id`, and `last_error` moved under `delivery_health.traces`. If you've written a parser against the old shape, it will keep compiling and quietly return nulls. That's the kind of breaking change that doesn't announce itself.

![Anthropic's .NET SDK Finally Counts Tokens on Bedrock, and Stops Double-Count...](https://i.imgflip.com/b8c56m.jpg)

## Dual-stack retries are good, unless you allowlist IPs

The release notes describe a sensible default: fall back to IPv4 or IPv6 when the other doesn't respond, with the default `HttpClient` on .NET 8+ trying the next IP after 250ms.

If you operate behind egress rules that allowlist specific addresses — common in regulated Azure or AWS landing zones — this is your reminder to allowlist both families. An SDK that behaves correctly can still fail your network policy, and the failure will look like a timeout rather than a policy denial. Check your NAT gateway and firewall rules before you take the bump.

## Bedrock caller types and the IAM detail

`Anthropic-v13.22.0` also adds IAM user and root user caller types for Amazon Bedrock. That's a small surface change, but it means the SDK can now distinguish credential provenance when talking to Bedrock — useful if you're building audit trails or policy checks around which principal is making calls. It won't replace your IAM policy review, but it makes the question answerable from inside the client.

## What to do this week

- Bump `Anthropic.SDK` and the Bedrock client together; the token-counting feature lives in the platform package.
- Audit anything that parses telemetry destination payloads — `id` became `telemetry_destination_id`, and `last_error` moved.
- Re-baseline your usage dashboards against a real invoice before you trust the corrected numbers.
- If you allowlist egress IPs, verify both IPv4 and IPv6 are covered.
- The `GoogleCloud` client got a version bump only — no consumer-facing change. Skip it.

None of this is glamorous. But a SDK that reports usage accurately and counts tokens where you need them is the difference between an agent you can budget for and one you can only hope about. For a .NET shop running Claude through Bedrock, that's the whole ballgame.

## Further reading

- https://github.com/anthropics/anthropic-sdk-csharp/releases/tag/Anthropic-v13.22.0
- https://github.com/anthropics/anthropic-sdk-csharp/releases/tag/Bedrock-v1.2.0
- https://github.com/anthropics/anthropic-sdk-csharp/releases