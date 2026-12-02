---
layout: post
title: "The December 1 Price Cliff Is Real: What Doubled, What Retired, and What to Pin"
date: 2026-12-02 05:10:59 -0500
tags: [price, gemini, december, openai, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

December 1, 2026 was the quietest expensive day of the year. No keynote, no launch livestream — just a cluster of introductory rates expiring, model IDs retiring, and one list price going up 25–50% while the promotional asterisk quietly disappeared. If your cost model was built in October from a vendor's headline rate card, it is now wrong in at least three places. Here's what actually changed, and what an engineering team should do about it before the next invoice argues with the forecast.

## The Gemini 4 doubling

Gemini 4 Carbon and Gemini 4 Argon launched on introductory pricing of $2.00 input / $10.00 output per million tokens, good through November 30, 2026. From December 1 both move to $4.00 / $20.00 — a clean doubling — and Carbon's cached input rate goes from $0.10 to $0.20. Argon follows the same ladder. At list price, a workload that was running $1,100 a month becomes roughly $2,200 with no change in traffic.

The awkward part is where that lands competitively. At intro pricing, Carbon and Argon sat alongside Claude Sonnet 5.5 and GPT-6.1 Sol. At $4 / $20, Argon is priced like Claude Opus 5.5 — but it isn't Opus 5.5. That's not a reason to panic-switch; it is a reason to re-run your evaluations rather than your spreadsheets alone. Google's own cheaper option in the same family is Gemini 4 Neon, which supports the `xhigh` thinking level and runs faster in Google's testing at $3 / $15. Whether Neon is good enough for *your* prompts is a question only your eval harness can answer.

![The December 1 Price Cliff Is Real: What Doubled, What Retired, and What to P...](https://i.imgflip.com/b76j2i.jpg)

## Gemini 2.5 quietly became a different model

Also effective December 1: `gemini-2.5-pro` and `gemini-2.5-flash` were shut down, with requests rerouted to successor models and billed at successor rates. This is the more dangerous change, because it doesn't fail — it succeeds, with a different model behind your familiar ID, at a different price. Aliases that silently resolve to new weights are how eval drift starts. `gemini-2.5-flash-lite` is not affected.

If you have hard-coded 2.5 IDs anywhere — config files, environment variables, a default parameter buried three layers deep in a client wrapper — that's the grep to run first. Pin explicitly to the Gemini 4 family.

## Two Anthropic moves on the same date

Claude Sonnet 4.5 retired from the Claude API on November 30, 2026, with Anthropic pointing to Claude Sonnet 5.5 as the replacement. The cost direction here is favorable: Sonnet 4.5 was $3.00 / $15.00, Sonnet 5.5 is $2.00 / $10.00. Sonnet 4.5 remains reachable as a deprecated model on Amazon Bedrock — a useful runway, not a destination, since deprecated status has a shelf life. Anthropic's stated policy is at least 60 days' notice before a public model leaves, so this date was the enforcement of a notice already given, not a surprise.

Separately, fast mode was removed from Claude Opus 4.8 on the same day. Any latency-budget or cost-tuning decision that leaned on fast mode needs to be re-benchmarked against Opus 5.5 rather than assumed to carry over.

## OpenAI's promotional floor expired — and the list price is the surprise

GPT-5.6 Sol had been running at $4.00 / $0.40 / $20.00 (input / cached / output) on Standard, and $2.00 / $0.20 / $10.00 on Flex and Batch. As of December 2, the published list price reads $5.00 / $0.50 / $30.00 — a 25% input and 50% output increase versus the promo — with $10.00 / $1.00 / $45.00 for prompts above 272K input tokens. The Flex and Batch discount tiers still exist, but discounted execution tiers can carry latency tradeoffs that need workload-specific testing; the discount is not free.

One scope note worth flagging: OpenAI's pricing page describes the OpenAI API. It says nothing about Azure OpenAI rates from December 1, so don't port these numbers into an Azure cost model without checking the Azure side directly.

## The failure modes nobody puts on a price calendar

Two non-LLM shutdowns landed on the same date and break things in ways a token budget won't catch. OpenAI shut down Agent Builder, reusable prompt endpoints, and writable Evals dashboards on November 30 — if any automation or no-code integration depends on those endpoints, it stopped working. And remove.bg's self-service API stopped accepting requests December 1 at 9:00 CET, with unused pay-as-you-go credits expiring the same day; background removal moves to Canva and the API to Leonardo.Ai. Image pipelines need a migration, not a retry loop.

## What to actually do

The recurring lesson from this cluster is that model IDs are configuration, and configuration needs the same discipline as code. Three habits that pay for themselves:

1. **Pin by full model ID, never by alias.** Aliases are how you get silently rerouted and silently rebilled.
2. **Put every dated price change and retirement on a shared calendar** with an owner, not just in a vendor's changelog. The Gemini doubling was flagged in October and still caught teams flat-footed.
3. **Keep a fallback model per workflow** and a second price tier (Flex/Batch, or Neon vs. Carbon) you've actually tested. The next hard deadline is already visible: `gpt-5` and related snapshots retire on December 11, 2026.

For Azure AI Foundry specifically, the catalog itself was stable through the window — as of a December 2 snapshot, LiteLLM reports 142 Foundry models available, with the most recent additions (GPT-6.2 Astra, GPT-6.2 Sol, Mai Code 2 Flash) all predating it. No new Foundry model ID to adopt. The work this week isn't adoption; it's auditing what you already pinned.

## Further reading

- https://tooldirectory.ai/blog/ai-tools-news-november-2026
- https://local-ai-zone.github.io/blog/November_2026_AI_Model_Updates.html
- https://infopovod.org/ai/en/models/
- https://www.tminusai.com/blog/what-changed-in-ai-november-2026
- https://www.cloudquell.com/blog/new-ai-models/
- https://tecadmin.net/november-2026-ai-model-releases/
- https://enjoy.dev/blog/ai-models-shutting-down-november-2026/
- https://aitokencost.pages.dev/ai-api-price-changes/
- https://tokencost.app/blog/llm-api-price-changes-november-2026
- https://agentdeals.dev/digest/2026-w49
- https://models.litellm.ai/providers/azure_ai
- https://kanerika.com/blogs/recent-developments-in-ai/
- https://www.digitalapplied.com/blog/ai-model-releases-november-2026-tracker