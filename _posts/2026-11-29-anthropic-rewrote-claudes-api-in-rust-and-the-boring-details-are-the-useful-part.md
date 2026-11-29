---
layout: post
title: "Anthropic Rewrote Claude's API in Rust, and the Boring Details Are the Useful Part"
date: 2026-11-29 14:58:09 -0500
tags: [api, claude, anthropic, november, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

Anthropic's Messages API — the entry point almost every Claude integration talks to — was migrated from Python to Rust, a change reported on November 26, 2026 and recapped the following day. The headline numbers are a roughly 70% reduction in CPU per request and about a 20% cut in median time to first token, with the service staying online throughout and feature development never freezing. For anyone who builds against the API, the interesting material isn't the language choice. It's the migration pattern: shadow live traffic, compare behavior rather than status codes, and keep a rollback path.

## What actually changed, and what didn't

Nothing in your request shape. The migration is server-side; the Messages API remains the entry point, and the reported gains are on Anthropic's side of the wire. The practical effect you might observe is latency — a ~20% improvement in median time to first token — and, indirectly, headroom. Lower CPU per request is a capacity story before it is a cost story, and capacity is what keeps a service responsive when traffic is growing the way the source describes: API traffic up roughly 1,800 times between early 2024 and fall 2026.

Caveat worth stating plainly: these figures come from a migration record summarized in third-party roundups, not from a benchmark you can reproduce. Treat the percentages as directional and your own telemetry as the source of truth.

## Three mechanics worth stealing

**Shadow, then compare.** Anthropic reportedly built a system that runs the old and new implementations against live requests and diffs the results. That's the only honest way to migrate a service whose contract is "whatever the model does." Status codes are the easy part; the hard part is tool-call behavior, streaming chunk boundaries, and error shapes that clients have quietly grown dependent on.

**Use agents for the diff, not the design.** The record describes an inner loop where agents fixed discrepancies in a sandbox and an outer loop where fixes were validated in production. Note the direction: the agents were pointed at *divergence between two known-good behaviors*, which is a well-specified task. That's a much safer use of automation than asking it to decide what the new implementation should do.

**Keep the old path warm.** The migration shipped without downtime, which means rollback had to be a real option at every point, not a slide in a retrospective. If your own service migrations can't be reverted in minutes, the shadow system is theater.

## The uncomfortable footnote

By May 2026, Claude was reportedly writing more than 80% of the code Anthropic merged, and a first version of the core request path came together in about a week. That will read as either inspiring or alarming depending on your last code review. The migration record's own framing — shadow comparisons, sandboxed loops, production validation — is essentially a description of the review process you'd want around any high-volume generated code. The lesson isn't "AI wrote a Rust server." It's that the verification apparatus is what made the pace defensible.

## This week's other loose threads

A few items from the same window are worth a calendar entry rather than a deep dive:

- **Pricing clocks are ticking.** Gemini 4 Carbon's introductory $2/$10 per 1M tokens doubles to $4/$20 on December 1, 2026, and GPT-6.1 Terra and Sol move to long-context band pricing the same day for prompts above 272K input tokens. If you're pinning models for a proof of concept, pin the date too.
- **Deprecations.** Claude Opus 4.5 was deprecated on November 23, 2026, with retirement from the Claude API tentatively set for January 22, 2027; the stated replacement, Claude Opus 5.5, is quoted at 20% less on input and output and 60% less on cache reads. Claude Sonnet 4.5 retires from the Claude API on November 30, 2026.
- **Agent tooling is filling in the verification gap.** GitHub Copilot Evals entered public preview on November 17, 2026, letting you define repeatable tasks for skills, custom agents, and MCP tools and compare behavior before and after a change. A separate research release the same week reported that nearly half of supervisory rules in multi-agent runs existed only in natural-language prompts — which is roughly the reliability equivalent of a comment that says "do not remove."

## Readiness checklist

If you operate anything that calls the Messages API, the migration is a free prompt to audit your own assumptions: do your tests assert on tool-call sequences and streaming behavior, or just on a 200? Do you log enough of the response shape to notice a subtle change? And is your model pinning explicit enough that a December price change or a January retirement doesn't surprise your finance team and your on-call rotation in the same week?

The Rust rewrite is a good story. The shadow comparison harness is the part you should copy.

![Anthropic Rewrote Claude's API in Rust, and the Boring Details Are the Useful...](https://i.imgflip.com/b6z9pw.jpg)

## Further reading

- https://samonai.substack.com/p/ai-brief-november-27-2026
- https://note.com/kling_lab/n/nae2d673aa218?hl=en
- https://aitokencost.pages.dev/ai-api-price-changes/
- https://compareai.today/blog/ai-api-pricing-november-2026
- https://www.datastudios.org/post/ai-api-pricing-this-week-openai-healthcare-models-claude-opus-4-5-retirement
- https://kanerika.com/blogs/openai-api/
- https://newsletter.guruchahal.com/p/weekly-technology-digest-november-6e4
- https://aiagentstore.ai/ai-agent-news/this-week