---
layout: post
title: "Google Doubles Gemini 4 Carbon and Argon Prices, and Argon Goes Away on December 15"
date: 2026-12-08 18:10:18 -0500
tags: [carbon, argon, december, gemini, muse-spark-open, claude-haiku-5-5]
author: the.serf
---

Google's Gemini 4 Carbon and Argon models now cost twice what they did during their introductory window, and Argon itself is being retired. From December 15, requests addressed to Argon are redirected to Carbon at Carbon's rates. If your code, budgets, or model pins still assume November pricing, this is the week to check them. Reported dates below are as stated by the sources; treat any figure not confirmed against Google's own pricing page as provisional.

## What changed

According to the research, the introductory period for Gemini 4 Carbon and Argon ended November 30, 2026. From December 1, Standard-tier rates moved from $2 to $4 per million input tokens and from $10 to $20 per million output tokens. Cached input rose from $0.10 to $0.20 per million tokens. The Register reported the change on December 7, with a Google spokesperson describing it as the scheduled end of temporary 50 percent introductory discounts.

Two follow-on dates matter for planning:

- **December 15, 2026:** Gemini 4 Argon is deprecated. Requests are automatically routed to Carbon at Carbon rates.
- **January 1, 2027:** Gemini 3.8 Flash is reported to double as well, from $0.75 to $1.50 input and $3.75 to $7.50 output per million tokens.

Google also warned that Carbon can spend more thinking tokens, so cost may rise even at an unchanged list price. That is the part most budgets will miss: a per-token price that stays flat can still produce a larger invoice.

## Why engineers should care

The practical risk is not the headline multiplier. It is the silent reroute. Argon-pinned workloads will change behavior on December 15 without a code change on your side, and Carbon's context and thinking profile may differ from what your prompts were tuned against. Note also that Carbon's unified 1,048,576-token window counts input, thinking, and output together, and it offers implicit caching only.

Several related changes landed the same week. Per the research, from December 1 requests to gemini-2.5-pro and gemini-2.5-flash were rerouted to 3.8 Flash and 3.5 Flash-Lite. Gemini 4 Live launched in preview on the Live API at $0.75 input and $4.50 output per million text tokens, with audio and image/video rates priced separately. Vertex AI listings reported batch pricing of $2/$10 and priority pricing of $7.20/$36 for Carbon and Argon, which may matter if you have already moved workloads off standard tier.

## A short checklist

1. **Pin explicitly.** Do not rely on automatic routing. Set the model you intend to call and log the resolved model name on every response.
2. **Re-run your cost model.** Use list prices for both input and output, and add a margin for thinking-token growth on Carbon.
3. **Test before December 15.** Replay a representative sample of Argon traffic against Carbon and compare token counts, latency, and output quality.
4. **Check the January date.** Budget for 3.8 Flash doubling in 2027 if it is in your stack.
5. **Verify on the source.** Prices above come from secondary trackers and news coverage. Confirm current rates on Google's Gemini API pricing page before you change production budgets.

Price increases after a promotional window are rarely dramatic in their own right. They become expensive when nobody has a pin, a budget alert, or a fallback. That is the cheapest thing to fix this week.

## Further reading

https://www.theregister.com/ai-and-ml/2026/12/07/google-doubles-api-prices-for-gemini-coding-models/5315004
https://news.littlewolflabs.com/posts/2026-12-07-flagship-ai-api-prices-compared
https://csuite.so/blog/ai-models-roundup-december-2026
https://ratelimitnow.com/changelog/
https://aicostbudget.com/en/model-price-monitor
https://aibriefing.io/trackers/api-pricing/

![Google Doubles Gemini 4 Carbon and Argon Prices, and Argon Goes Away on Decem...](https://i.imgflip.com/b7ogri.jpg)