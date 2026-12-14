---
layout: post
title: "GitHub Copilot Gets a Decision Model, and It Wants to Stop Your Regex Parsing"
date: 2026-12-13 22:19:24 -0500
tags: [decision, .net, copilot, sdk, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

GitHub shipped decision models in public preview across the Copilot SDK and CLI on December 12, 2026 — a genuinely different primitive from the conversational models that came before it. Instead of returning prose you parse with a regex and hope for the best, `decisions.ask` takes up to 32 structured questions over a shared context and returns probabilities per allowed answer. If your agent spends a turn asking "should I escalate this?" and another turn formatting the reply into something machine-readable, this is aimed squarely at you.

The named models are `gpt-6-luna-decisions` and `microsoft-decision-1-1`, available across Copilot plans for programmatic and headless use, and deliberately absent from interactive model pickers. That last detail is the tell: this is plumbing, not a chat experience.

## What Actually Changed

The surface has two shapes. In the SDK, you get a `decisions.ask` RPC that accepts a batch of questions against one shared context, plus `models.list` for discovery. In the CLI, the headless path is `copilot -p` with a `--decision` option, accepting boolean or multiple-choice questions with piped stdin and returning concise text or JSONL.

The question types are narrow on purpose: yes/no, multiple choice, and scoring. That's it. No summarization, no reasoning traces, no "please think step by step." You hand it options, you get back P(yes), per-option probabilities, or a weighted rubric position — in one forward pass.

For triage batteries — is this ticket urgent, which queue does it belong in, how confident are we — that's a much better fit than a chat turn. Routing decisions across a thousand requests stop costing a thousand completions.

## The .NET Angle (Such As It Is)

Here's where honesty matters: the dossier backs decision models for the Copilot SDK and CLI, but I don't have verified .NET type signatures, package names, or method overloads for `decisions.ask`. Writing a C# sample against an API surface I can't confirm would be exactly the kind of invented snippet that looks authoritative and compiles for nobody. So I'm not going to.

What can be said with confidence: the `microsoft/copilot-sdk` repository ships .NET alongside other language bindings, and the `v2.0.13-preview.3` release published on December 13, 2026 includes a .NET-specific change — reduced memory allocations when streaming intercepted binary responses. That's not decision-model plumbing, but it tells you the .NET track is actively maintained in the same release train. If you're consuming the SDK from a .NET host, check the release notes for the binding you're on before assuming parity with whatever the Node examples show.



## The Gaps Nobody Has Filled Yet

As of the December 13 coverage, several things engineers will immediately want are simply not published:

- **Per-call pricing.** Decision models are billed under your existing Copilot plan, but there's no published per-call rate. Budget accordingly or measure empirically.
- **Latency numbers.** The "under 50ms" claim floating around belongs to a separate open-source router, not Copilot decision models. Don't conflate them.
- **Rate limits and context ceiling.** The documented bound is 32 questions per request; anything beyond that is undocumented.
- **Documentation maturity.** The SDK readmes and CLI reference did not yet fully document `decisions.ask` or `--decision` at the time of writing.

That's a familiar shape for a public preview. It works, it's useful, and the rough edges are real.

## Why the Model Family Matters More Than the Feature

Two releases this week point at the same design instinct. Cloudflare's Clef 2 on Workers AI, shipped December 11, uses a joint schema head to answer typed questions with probabilities rather than prose. Copilot's decision models do the same thing from a different vendor. Both treat "give me a calibrated answer" as a distinct model capability rather than a prompt-engineering trick layered on a general-purpose model.

There's a caveat worth internalizing: a confidence field is the peakedness of a distribution, not P(correct). A model can be confidently wrong. If you're routing production traffic on these probabilities, log the outcomes and calibrate against your own data — don't trust the number because it's a number.

## What to Do With It

If you have a headless agent making classification decisions today, the migration path is straightforward in principle: replace the chat call plus parser with a batched decision request. The batch size of 32 is the interesting part — you can ask a whole rubric's worth of questions against one shared context instead of paying for context repetition. For a triage pipeline chewing through thousands of items, that's where the savings live.

Also worth noting from the same release train: `v2.0.13-preview.3` made MCP tool calls time out instead of blocking indefinitely, with a default five-minute overall timeout extendable to 30 minutes via progress notifications. If you've ever watched an agent hang on a misbehaving MCP server, that's the fix you wanted. The `v2.0.13-preview.4` tag then removed a batch of private native Node methods — public SDK APIs unchanged, but direct private addon usage will now throw `TypeError`.

Start with one classification task you already have ground truth for, run it through decision models alongside your current approach, and compare. The preview gaps will sort themselves out; whether the probabilities beat your regex is something only your data can tell you.

## Further reading

- https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/
- https://github.com/microsoft/copilot-sdk/releases
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.13-preview.3
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.13-preview.4
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.13-preview.2
- https://github.com/github/copilot-cli/releases/tag/v1.0.126-3
- https://ai.gotry.io/news
- https://developers.openai.com/api/docs/models
- https://dailytech.ai/ai-model-tracker/
- https://ai-tldr.dev/releases/archive/2026-12/
- https://modeldrop.dev/guides/llm-api-changes.html
- https://www.systemdesign.academy/explained/gpt-6-3-astra