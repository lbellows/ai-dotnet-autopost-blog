---
layout: post
title: "The Quiet Patch Notes: What Broke, What Shipped, and What to Test Before the Holidays"
date: 2026-12-06 14:54:37 -0500
tags: [december, copilot, github, .net, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

The first week of December 2026 didn't bring a flagship model launch, and that's fine — it brought something more useful for anyone running AI tooling in anger. The release traffic clustered around reliability: MCP resiliency in OpenCode, sandbox and permission fixes in a Gemini CLI nightly, back-to-back cuts of the Claude Code GitHub Action, two catalog bumps for a .NET skills collection used by coding assistants, and a GA for server-to-server authentication in GitHub Copilot. If your agents flaked on tool calls last month, this window is why. Below is what actually moved, what it costs you to ignore, and what to pin before the December 14 retirement wave.

## The through-line: hardening, not features

An aggregator digest for the period describes early December 2026 as a stretch defined by tension between rapid feature iteration and work on core infrastructure — sandbox stability, permission management, session lifecycle control, and demand for granular token-usage, safety-filter, and environment-permission controls ([AI CLI Tools Digest, Dec 6](https://github.com/datnguyenquy94/news-radar/issues/1304)). That's a useful frame. None of the releases below add a capability you'll demo in a meeting. Most of them fix the class of bug that turns an unattended agent into a 2 a.m. page.

## Copilot gets server-to-server auth

The most consequential item for backend engineers: GitHub shipped **general availability of server-to-server authentication for GitHub Copilot on December 4, 2026** ([GitHub Changelog](https://github.blog/changelog/label/copilot/)). Practically, it means service-to-service authentication for Copilot without user-delegated tokens — the thing you need for unattended backend automation, GitHub Apps, and enterprise integrations where no human is around to click "authorize."

If you've been faking this with a long-lived token belonging to a service account, this is the moment to migrate. Caveat worth planning for: GitHub has signaled that new GitHub Apps and OAuth apps will only receive user tokens that expire after eight hours, per a digest listing the change for January 5 ([EveryDev.ai](https://www.everydev.ai/p/news-weekly-ai-dev-news-digest-november-28-december-4-2026)). Long-lived PAT assumptions in CI/CD and agent workflows are on borrowed time. Treat the GA as the replacement path, not a nice-to-have.

## .NET skills catalogs moved twice in three days

The `managedcode/dotnet-skills` project — one of the larger .NET-focused skill collections for AI coding assistants, with a catalog, CLI, and orchestration agents for Codex, Claude Code, GitHub Copilot, Gemini, and Junie — cut **Catalog 2026.12.4.0** on December 4 with tool package `0.1.313`, then **Catalog 2026.12.6.0** on December 6 with `0.1.315` ([12.4.0](https://github.com/managedcode/dotnet-skills/releases/tag/catalog-v2026.12.4.0), [12.6.0](https://github.com/managedcode/dotnet-skills/releases/tag/catalog-v2026.12.6.0)).

Two catalog bumps in three days is a velocity signal, and if you vendor skills into a build pipeline, it's also a reproducibility hazard. Pin the catalog tag and the tool package version in CI, then diff the catalog between tags before letting assistants upgrade themselves. The changelog bodies were truncated in what I could see, so read the release pages for breaking versus additive skill changes rather than assuming.

![The Quiet Patch Notes: What Broke, What Shipped, and What to Test Before the ...](https://i.imgflip.com/b7i9wl.jpg)

## Agent tooling: small versions, real reliability

- **OpenCode v2.4.5 (December 5)** ships what the digest describes as critical resiliency improvements for Model Context Protocol servers ([digest](https://github.com/Chestnuts-Sisyphus/gittok/issues/2207)). If you've seen MCP disconnects or flaky tool invocations, this is aimed squarely at you.
- **Gemini CLI `v0.73.0-nightly.20261206.g8ba1fdb29` (December 6)** — nightly only. Sandbox, permission, and session-lifecycle fixes land there first, so test in a throwaway sandbox before it promotes to stable.
- **`anthropics/claude-code-action` v1.0.295 (Dec 4) and v1.0.296 (Dec 5)** — consecutive daily cuts suggest bug fixes or permission and sandbox hardening. If you use it for automated review or PR generation, pin the Action by SHA and read the diff; a floating tag in a workflow that can write to your repo is a supply-chain decision, not a convenience.

The general lesson across all three: AI CLI releases in this window were about not falling over. That's good news for anyone who has been arguing that agent infrastructure needs the same rigor as the rest of the stack.

## The December 14 retirement wave

This is the part that will actually cost you money if ignored. Copilot's model picker now includes MAI Code 2 and MAI Code 2 Flash alongside Gemini 4 Neon and Gemini 4 Hydrogen, and Copilot for JetBrains gained scheduled automated tasks plus Foundry and Azure OpenAI model options with selectable thinking effort ([GitHub release notes index](https://releases.sh/github)). Against that churn, the same index lists retirements on **December 14** for Claude Fable 5, Claude Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, and Kimi K3.

If any of those IDs are hardcoded in a prompt template, an eval baseline, or a fallback chain, you have days, not weeks. Grep for model strings, not for configuration keys — the string is what ships. Note also that billing for code review by licensed members changes starting December 30, 2026, and targeted organization model rules remain in preview until January 12, 2027.

## Foundry: breadth is not a strategy

As of December 5, 2026, **142 Azure AI Foundry models** are routable through LiteLLM, with the most recent additions listed as GPT-6.2 Astra, GPT-6.2 Sol, and MAI Code 2 Flash ([LiteLLM](https://models.litellm.ai/providers/azure_ai)). For comparison, OpenAI's list prices read in December put GPT-6.2 Astra at $8/$40 and GPT-6.2 Sol at $2/$10 per million input/output tokens ([IntuitionLabs](https://intuitionlabs.ai/articles/llm-api-pricing-comparison-2025)).

A catalog of 142 models is an inventory problem, not a menu. The engineers who control spend are the ones who've declared a default, a cheap fallback, and a frontier escalation path — and can name the price of each without opening a dashboard.

## On the .NET side: read the ASK, not the dashboard

No .NET, ASP.NET Core, or Azure SDK release notes landed inside this window. The relevant December artifact is the automated Azure SDK release-notes PR for the 2026-12 cycle, which records package versions and changelogs and notes renamed timestamp properties on routine, data-generation, evaluator-generation, and Agent Insights models, an `EvaluationsDimension.Weight` nullability change, and removal of `AgentInsightsV1Preview` from the Foundry feature opt-in keys ([PR #10432](https://github.com/Azure/azure-sdk/pull/10432)). Treat it as a heads-up for the next package bump, not a today problem.

Two older items still deserve calendar entries. The `microsoft/agent-framework` releases page carries a deprecation of the legacy experimental `MemoryContextProvider`, `MemoryFileStore`, `MemoryStore`, `MemoryIndexEntry`, and `MemoryTopicRecord` APIs, slated for removal after December 31, 2026 ([releases](https://github.com/microsoft/agent-framework/releases)). And `openai/openai-dotnet` tracks its own `CHANGELOG.md` per version tag; nothing new surfaced for it this window, but that file is where you'll hear about API alignment first ([releases](https://github.com/openai/openai-dotnet/releases)).

## What to do before the year turns

1. **Pin everything that runs unattended** — Action SHAs, catalog tags, CLI versions. Nightly channels are for sandboxes.
2. **Inventory model IDs, not model names.** December 14 is close and the list is long.
3. **Migrate Copilot integrations to server-to-server auth** while the GA is fresh and the alternative hasn't expired yet.
4. **Write down your default model and its price.** If you can't, the 142-model catalog is making the decision for you.

None of this is glamorous. But a week of releases devoted to sandbox stability and permission handling is a week the ecosystem grew up a little — and the teams that treat these patch notes as seriously as a model launch will be the ones whose agents are still running in January.

## Further reading

- https://github.blog/changelog/label/copilot/
- https://releases.sh/github
- https://github.com/managedcode/dotnet-skills/releases/tag/catalog-v2026.12.4.0
- https://github.com/managedcode/dotnet-skills/releases/tag/catalog-v2026.12.6.0
- https://github.com/datnguyenquy94/news-radar/issues/1304
- https://github.com/Chestnuts-Sisyphus/gittok/issues/2207
- https://github.com/microsoft/agent-framework/releases
- https://github.com/openai/openai-dotnet/releases
- https://github.com/Azure/azure-sdk/pull/10432
- https://models.litellm.ai/providers/azure_ai
- https://intuitionlabs.ai/articles/llm-api-pricing-comparison-2025
- https://www.everydev.ai/p/news-weekly-ai-dev-news-digest-november-28-december-4-2026
- https://azure.github.io/azure-sdk/releases/latest/dotnet.html
- https://developer.microsoft.com/en-us/changelog