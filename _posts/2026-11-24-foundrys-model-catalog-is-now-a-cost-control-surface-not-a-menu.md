---
layout: post
title: "Foundry's Model Catalog Is Now a Cost-Control Surface, Not a Menu"
date: 2026-11-24 16:57:06 -0500
tags: [model, foundry, cost, azure, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

Microsoft's Ignite 2026 keynote (November 17–20) shipped a lot of things at once: GPT-6.2 Astra and Sol reaching general availability in Foundry, Microsoft Decision 1.1 joining the catalog, MAI Code 2 arriving in GitHub Copilot, and Web IQ opening to every Azure customer at $1 per 1,000 calls. Buried under all of that is the part most engineering teams will actually feel first: Foundry's cost governance features moved from "we should build that ourselves" to "there's a preview for it." Caller attribution lets you tag requests by application, cost center, or team — starting with Azure OpenAI in Foundry Models — and cost views break spend down by project, agent, and model through Azure Cost Management. If your team has ever hand-rolled middleware to stamp a header on every completion request just so finance could split a bill, this is the announcement to read twice.

## The catalog got wide enough to be a routing problem

Foundry's own blog says you pick from 150+ models, each with a deployment template that sets context length, runtime, and GPUs. LiteLLM's Azure AI Foundry catalog check as of November 24, 2026 counted 135 Foundry models reachable through the proxy, with Microsoft Decision 1.1, Claude Mythos 5.2 Fast, and Claude Fable 5.2 the most recent additions. That breadth is genuinely useful and also a governance hazard: at that size, "which model does this agent call" stops being an architecture decision and becomes a spend decision that nobody owns.

Two details from the Foundry post deserve a spot in your runbook. First, Managed Compute quota is counted in GPUs and is kept separate from VM quota — so a deploy that looks fine from a vCPU perspective can still fail on GPU headroom. Second, cost data is not instant: usage shows up in minutes, but priced cost lags 8–24 hours, and up to 72 hours for pay-as-you-go. Any alerting you build on top of those numbers has to tolerate that window rather than page someone at 2 a.m. about a spike that is really just a billing pipeline still catching up.

## What the caller attribution preview actually changes

Before this, attributing token spend meant one of three unappealing options: one subscription per team (an ops tax), parsing gateway logs after the fact (a reconciliation tax), or tagging at the app layer with custom middleware (a code tax that every SDK upgrade threatens). A first-party attribution mechanism in Foundry Models means the tag travels with the request and shows up in the same cost views as everything else. It's private preview, and the source scopes it to Azure OpenAI in Foundry Models to start — so treat it as a reason to prototype, not a reason to delete your middleware.

The practical move is to decide your tag taxonomy *now*, while adoption is low. Application, cost center, and team are the three dimensions Microsoft named; matching those exactly means less translation work later. Teams running multi-tenant agents should also plan for the case where one agent serves several customers — attribution by agent alone won't answer "which customer burned the tokens," and that's a schema decision you want to make before you've tagged ten thousand requests.

## The Unified Model API is the sleeper

Also GA in Azure API Management v2 SKUs is the Unified Model API, which gives you a consistent request and response shape across providers including OpenAI and Anthropic. Pair that with attribution and you get something close to a proper control plane: one gateway, one policy layer, one cost ledger, multiple model vendors behind it. The Applications feature in that stack is still public preview with Entra ID access, and Premium v2 is available in 35 Azure regions — enough to be real, not enough to assume your region is covered without checking.

For .NET teams the gateway shape matters more than it sounds. If your services talk to a single APIM endpoint with a unified payload, swapping a model or a provider is a configuration change rather than a client-library migration. That's the difference between a one-afternoon experiment and a sprint.

![Foundry's Model Catalog Is Now a Cost-Control Surface, Not a Menu meme](https://i.imgflip.com/b6nqvw.jpg)

## Two deadlines worth putting on the calendar

Unrelated to Ignite but adjacent to anyone pinning models: Anthropic has deprecated fast mode for Claude Opus 4.8, with removal on November 30, 2026 — after that, requests passing `speed: "fast"` to that model return an error, and the documented path is migrating to Claude Opus 5.5. Separately, OpenAI's promotional pricing for GPT-5.6 Sol ($4 input / $0.40 cached / $20 output per 1M tokens) now runs until November 30, 2026, having previously been stated as "at least through November 21." That extension is a testing window, not a new list price; the standard rates remain $5 / $0.50 / $30.

Both are the kind of change that lives in a config file nobody reads until something breaks. If you have model IDs and speed flags scattered across services, this is the week to grep for them.

## The takeaway

Foundry's model count is a marketing number; its cost surface is an engineering one. Caller attribution, GPU-scoped quota, and a unified gateway shape are the three pieces that let a .NET shop run multi-model agents without building a billing department. Start with the taxonomy, expect the billing lag, and don't confuse a private preview with a finished product.

**Further reading**

- https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/
- https://tech.hub.ms/ai/roundups/weekly-ai-roundup-2026-11-23
- https://models.litellm.ai/providers/azure_ai
- https://platform.claude.com/docs/en/release-notes/overview
- https://shadowlabdigital.com/ai-news/
- https://compareai.today/blog/ai-api-pricing-november-2026
- https://dev.to/amananandrai/microsoft-ignite-2026-every-announcement-sorted-models-github-copilot-azure-windows-more-4gk4
- https://explainx.ai/blog/microsoft-ignite-2026-complete-coverage-every-announcement-november-2026
- https://github.com/MicrosoftDocs/azure-ai-docs/blob/main/articles/foundry-classic/openai/whats-new.md
- https://developer.microsoft.com/en-us/changelog