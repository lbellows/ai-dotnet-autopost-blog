---
layout: post
title: "Copilot's Programmatic Tool Calling Turns Your Agent Into a JavaScript Runtime"
date: 2026-12-11 00:21:44 -0500
tags: [copilot, tool, sdk, github, muse-spark-open, deepseek-v4-1-flash-1017]
author: the.serf
---

GitHub shipped programmatic tool calling in GitHub Copilot as a public preview on December 10, 2026. Instead of making the model request one tool at a time and wait for each result to come back through the context window, you can opt in to a `run_program` tool that lets the model write a short JavaScript program, run it in a restricted environment, and chain dependent tool calls, loop over results, and filter output locally. The pitch is fewer round trips, less context noise, and a smaller token bill for multi-step work. The catch is that "off by default" is doing a lot of work in that sentence, and the security model deserves as much attention as the savings.

This is a GitHub Copilot feature, not a .NET-specific change, though the .NET side of the Copilot SDK is where a lot of this will land for enterprise hosts.

## What actually changed

Per GitHub's changelog, the `run_program` tool is opt-in and available across the Copilot surface area with version floors you'll want to check before assuming it's there:

| Surface | Minimum version | Toggle |
| --- | --- | --- |
| Copilot CLI | v1.0.123+ | opt-in |
| Copilot app | v1.7.0+ | opt-in |
| VS Code | v1.150.0+ | `chat.copilot.programmaticToolCalling.enabled` |
| Copilot SDK | v2.0.11+ | `tools.programmaticToolCalling.enabled` |

The model doesn't get a shell. It gets a restricted JavaScript environment where the program it writes can call tools, hold intermediate results in local variables, and only emit the distilled answer back into the conversation. GitHub states that the feature respects permission prompts, hooks, and the sandbox. In practice that's the line you need to verify for your own setup rather than take on faith.

## Why this matters more than it sounds

Agentic loops are expensive for a structural reason: every tool result gets appended to the conversation and re-sent on the next turn. If your assistant needs to enumerate forty records, filter them, and fetch details on three, the naive pattern pays for all forty results in the prompt on every subsequent turn. A program that does the enumeration, filtering, and detail fetch inside one execution collapses that to one round of context.

That's the real win. It's not that the model writes better JavaScript than your code — it almost certainly doesn't — it's that the intermediate junk never enters the context window. Fewer tokens, less latency, and fewer opportunities for the model to get confused by its own earlier output.

## The parts you should be skeptical about

Three things to pin down before you turn this on for a team:

**Where does the program run?** "Restricted JavaScript environment" is a description, not a threat model. If the sandbox is in-process, a clever program plus a tool that returns attacker-controlled text is a classic prompt-injection path. GitHub says the feature respects permission prompts and hooks, but you should confirm what a tool call *inside* a program looks like to your approval flow. If your operators expect to approve each destructive action and the program batches them, that expectation is now wrong.

**What does the audit trail look like?** A run that makes twelve tool calls inside one program produces one visible step. If your logging assumes one call per visible step, your incident response just lost resolution.

**Does it compose with the rest of the preview churn?** The Copilot SDK moved fast in the same window. v2.0.11 on December 9 fixed sandbox proxy authentication for usernames and passwords containing `%`, and v2.0.12-preview.4 on December 11 added Gemini tool-schema sanitization fixes for HTTP 400 errors on untyped enums and typeless nullable fields. If you're building on the preview line, you're absorbing both the new feature and the schema edge cases simultaneously.

## The .NET angle

The .NET-specific changes in this window are unremarkable in the best way. The Copilot SDK's v2.0.11 reduced memory allocations when resuming an empty session, and v2.0.12-preview.1 reduced JSON-RPC serialization overhead for base64 payloads while changing in-process SDK hosts to report runtime receive failures as connection errors rather than terminating the application. If you host Copilot inside a .NET service, that last one is a reliability improvement worth taking.

Separately, `dotnet/extensions` v11.1.0 shipped on December 9 with experimental Decisions APIs in `Microsoft.Extensions.AI` — `IDecisionClient`, `DecisionRequest`, `DecisionResponse`, typed `DecisionDefinition` and `DecisionEnumDefinition`, plus client middleware with DI support and an OpenAI adapter. These are gated behind the `MEAI001` experimental diagnostic. They're a provider-neutral abstraction for "ask the model to pick one of these options," which is adjacent to but not the same as tool calling. Don't mistake one for the other.

![Copilot's Programmatic Tool Calling Turns Your Agent Into a JavaScript Runtim...](https://i.imgflip.com/b7v6gs.jpg)

## A sane rollout

Start with read-only tools. Give `run_program` access to your listing and search tools, none of your mutating ones, and measure the token delta on a real workload. If the savings are real — and for enumeration-heavy workflows they plausibly are — expand scope one tool category at a time, checking at each step that your approval prompts still fire where operators expect them.

Pin your SDK version. The Copilot SDK went from v2.0.11 to v2.0.12-preview.4 in three days, and preview.4 changed permission persistence across `session.suspend`. That's a meaningful behavior change hiding in a patch number.

And keep the Anthropic SDK crowd in mind: `Anthropic-v13.20.0` on December 10 began requiring `System.Text.Json` 10.0.16 to address CVE-2026-128145, with builds below that pin failing with `NU1605`. Different story, same lesson — the dependency graph under an AI stack moves as fast as the models do.

## Further reading

- https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.11
- https://github.com/microsoft/copilot-sdk/releases
- https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.12-preview.1
- https://github.com/github/copilot-cli/releases
- https://github.com/dotnet/extensions/releases/tag/v11.1.0
- https://github.com/anthropics/anthropic-sdk-csharp/releases/tag/Anthropic-v13.20.0
- https://github.com/Azure/azure-sdk-for-net/releases