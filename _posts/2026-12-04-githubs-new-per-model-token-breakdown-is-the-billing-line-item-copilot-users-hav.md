---
layout: post
title: "GitHub's New Per-Model Token Breakdown Is the Billing Line Item Copilot Users Have Been Missing"
date: 2026-12-04 02:32:13 -0500
tags: [per-model, api, copilot, github, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

On December 2, 2026, GitHub shipped per-model token breakdown in its AI usage REST API. That is not a headline that will trend on social media, but it is the one many teams have quietly been waiting for. Until now, Copilot spend reported as a lump sum, which is about as actionable as a phone bill that tells you "some calls happened." With per-model granularity, you can finally attribute token consumption to the specific models doing the work — and that matters a lot more after a year of model churn than it did when everything was one tidy default.

Let's be clear about the shape of this. GitHub's own changelog lists the item under the `copilot` label with the date DEC.2 and describes it as an "Improvement: Per-model token breakdown in the AI usage REST API." That is the confirmation of what shipped. The consumer-facing detail — exact field names, response schema, whether historical backfill exists — is not spelled out in the changelog snippet, so check the current API reference before you build a dashboard against it rather than trusting a blog post (this one included) for field names.

![GitHub's New Per-Model Token Breakdown Is the Billing Line Item Copilot Users...](https://i.imgflip.com/b7cdh4.jpg)

## Why one number was never enough

Cost attribution for AI coding assistants has been a running theme. An industry survey summarized by the Pragmatic Engineer found roughly 30% of respondents had hit usage limits, with switching tools, upgrading plans, or moving to API pricing as common responses. That is a lot of behavior driven by a number people couldn't decompose.

The broader FinOps world is converging on the same problem. A June FinOps X recap referenced in token-cost tracking coverage describes efforts to standardize AI financial management, including an announced intention to establish a Tokenomics Foundation, and to connect model consumption to the business applications that drive it. The direction of travel is clear: AI spend is moving from "a line under software" to "a thing finance reviews with the same seriousness as compute."

Per-model breakdowns are the prerequisite for any of that. You cannot charge back, set budget alerts, or decide whether a premium model is worth its rate inside an agent workflow if the invoice collapses every model into one integer.

## What it changes for engineers

The practical wins are less glamorous than "AI observability" and more useful:

- **Showback with actual receipts.** Map model usage to teams or repositories and stop arguing about proportional splits based on seat count.
- **Model-tier decisions with evidence.** If a premium model handles a slice of requests, you can now see whether that slice is growing or whether it's a rounding error you can retire.
- **Budget alerts that fire before the bill.** Per-model data lets you set thresholds on the expensive model, not the aggregate — which is where overspend actually hides.
- **Real retirement planning.** A per-model view makes it obvious which model IDs are still in use, which is exactly the data you need before a deprecation date forces an ugly migration.

For the .NET crowd, the API surface matters. If you're already pulling usage data, expect to extend whatever client you use — and don't assume the schema is frozen. The Azure SDK for .NET is still gathering its December release notes (an automated PR to the azure-sdk catalog describes adding them), so treat any Copilot usage integration as its own small, versioned piece of code rather than folding it into a shared SDK upgrade. The safest pattern is to deserialize into a permissive model (tolerant of unknown fields) so a new per-model property doesn't break your nightly job the day GitHub adds it.

## The catch nobody advertises

Two honest caveats. First, attribution only helps if the models in your fleet are distinguishable — and if you're routing everything through a single default, your per-model breakdown will be one slice of pie wearing a hat. Second, don't confuse "I can see the spend" with "I've controlled the spend." The API tells you what happened; budget enforcement still lives in your plan settings and your own alerting.

There is also an ecosystem in motion around this. Third-party trackers (like the ai-dev-tool-releases project, which keeps version and breaking-change history for 60 AI coding agents, SDKs, and runtimes) exist precisely because teams now want to know what changed before it changes their bill. Treat your usage pipeline the same way: version it, pin it, and watch it.

## What to do this week

Pull the AI usage REST API, dump a week of data, and see whether per-model fields come back populated for your org. If they do, build the smallest useful thing: a daily expense-per-model chart. If they don't, you've learned your plan or region needs a closer look before you promise finance anything. Either way, you now have a measurable answer instead of a shrug when someone asks where the Copilot budget went.

## Further reading

- https://github.blog/changelog/label/copilot/
- https://releases.sh/github
- https://newsletter.pragmaticengineer.com/p/the-impact-of-ai-on-software-engineers-2026
- https://jcodemunch.com/radar/2026-12-02
- https://github.com/onurhuseyinkocak/ai-dev-tool-releases
- https://github.com/Azure/azure-sdk/pull/10432
- https://github.com/Azure/azure-sdk-for-net/releases
- https://developer.microsoft.com/en-us/changelog