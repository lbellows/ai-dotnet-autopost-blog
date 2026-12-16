---
layout: post
title: "Copilot SDK's Model-Retirement Fix Is the Boring Patch Your Agents Have Been Waiting For"
date: 2026-12-16 00:36:10 -0500
tags: [copilot, december, github, sdk, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

Between December 14 and December 16, GitHub pushed a torrent of releases through the Copilot SDK and Copilot CLI. Some of it is routine — permission prompts, MCP cancellations, an indentation fix for CRLF files that Windows developers will quietly appreciate. But buried in the pre-release notes is a behavior change that matters more than its one-line description suggests: when an agent points at a retired or unavailable model, it now compacts conversation state onto the new model instead of failing. Given that GitHub executed a broad model deprecation list on December 14, that is not a theoretical concern.

## What actually changed

The most forward-looking item is in [`v2.0.15-preview.1`](https://github.com/microsoft/copilot-sdk/releases), where the SDK notes state that model switches from a retired or unavailable model now compact on the new model instead of failing. The same resilience shows up in the [Copilot CLI changelog](https://raw.githubusercontent.com/github/copilot-cli/refs/heads/main/changelog.md): the `1.0.128-1` pre-release fixes switching to an available Copilot model when the current one is retired or disabled, and its `/model` picker hides disabled models for M365 Copilot sign-in.

That lands just after the [December 15 changelog post](https://blog.github.com/changelog/2026-12-15-github-copilot-models-deprecated-on-december-14-2026/) confirming the December 14 deprecations: Claude Fable 5 to 5.2, Claude Haiku 4.5 to Haiku 5.5, Gemini 4 Argon to Gemini 4 Carbon, Grok 4.6 to 4.7, and Gemini 3.8 Flash to Gemini 4 Hydrogen, with Kimi K3 scheduled for December 18. This was trailed back on November 13, so the lead time was there — but lead time only helps if your automation can survive the switch itself.

## The trap: compaction is state, and state is context

The important detail is that a model swap is not a string replacement. Conversation history was tokenized, cached, and reasoned over by a different model with different context economics. The SDK's answer — compacting onto the new model — is the right call, but it means the first turn after a retirement has a different shape than the turns before it. Budget for a summarization pass, not a seamless handoff.

Related, and easy to miss: [`v2.0.14-preview.2`](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.14-preview.2) fixed a context overestimate on the first request after OpenAI hosted tool search when provider usage already included returned schemas. The CLI's `1.0.127` entry covers the same class of bug — inflated context usage estimates after hosted tool search loads MCP tools. If you are building dashboards on reported token usage, those numbers got more honest this week.

![Copilot SDK's Model-Retirement Fix Is the Boring Patch Your Agents Have Been ...](https://i.imgflip.com/b87q7g.jpg)

## The .NET angle

Two .NET-flavored items are worth your attention. `v2.0.15-preview.0` reports reduced allocations when creating or resuming sessions in the .NET SDK, continuing the allocation work from `v2.0.13`, which reduced memory allocations when streaming intercepted binary responses. And [`copilot-cli` 1.0.127](https://raw.githubusercontent.com/github/copilot-cli/refs/heads/main/changelog.md) fixes .NET builds with SourceLink so they work in sandboxed shell commands without global Git config access — a small fix that unblocks a very common CI-shaped workflow.

For teams on the stable line, `v2.0.14` shipped on December 15 with shell execution/cancellation race fixes, better MCP tool call cancellation, and an edit-tool fix for CRLF files when the replacement string starts or ends mid-line. Public SDK API is unchanged there; the breaking removals (such as `sessionScalarTurnActive`) are in the bundled private runtime addon.

## One breaking change to read twice

The detail most likely to bite is in `v2.0.15-preview.1`'s MCP auth path. On a 401 during cached MCP verification, `mcp.onAuthRequest` now receives `reason: "refresh"` before the permission step — and the notes warn that handlers must answer without waiting on permission or the call times out. If you own an `onAuthRequest` handler, that is a real code path change, not a footnote. The same release adds an optional `predicted` flag to `human_response.recorded`, which breaks exhaustive Rust struct literals — a reminder that "Copilot SDK" is not a single-language surface.

## What to do before the next retirement

1. **Pin explicitly.** If your agent config names a model, name a fallback too. GitHub's suggested alternatives for Business and Enterprise are enabled by default unless an admin disabled them — verify which side of that switch your org is on.
2. **Stop treating model IDs as constants.** Model retirement dates appear on public changelogs; wire a periodic check against them into your config, or at minimum into your release checklist.
3. **Test the retirement path, not just the happy path.** Force a session onto a disabled model and confirm your handler survives the compaction turn. A failed model switch at 2 a.m. is a worse outage than a slow one.
4. **Re-check your token dashboards.** The context overestimate fixes mean last week's usage numbers and this week's are not directly comparable.

The pattern across these releases is consistent: Copilot's agent runtime is being hardened for the unglamorous parts of production — token accounting, auth refresh ordering, CRLF line endings, and what happens when the model you asked for is no longer there. None of it makes a good demo. All of it makes a difference when the demo becomes a service.

## Further reading

- https://github.com/microsoft/copilot-sdk/releases
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.13
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.14
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.14-preview.2
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.15-preview.0
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.15-preview.2
- https://blog.github.com/changelog/2026-12-15-github-copilot-models-deprecated-on-december-14-2026/
- https://github.com/github/copilot-cli/releases/
- https://raw.githubusercontent.com/github/copilot-cli/refs/heads/main/changelog.md