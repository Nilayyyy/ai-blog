---
title: "Mistral Vibe: what the coding agent claims to do with your repo"
description: "Mistral renamed Le Chat to Vibe and added a coding agent with a CLI, IDE support and overnight PRs; the page gives no benchmarks or context limits."
pubDate: 2026-12-06
tags: ["mistral", "coding-agents", "mcp", "developer-tools", "cli", "ai-radar"]
kind: radar
sources: ["https://mistral.ai/products/vibe/"]
canonical:
---

Mistral's coding agent can hand a task off from your terminal to a remote agent and back again, and it can open pull requests while your team is offline. The company's page pitches this as reasoning "across services, APIs, and modules" before each change, which is the repo-scale claim worth testing.

Le Chat is now Vibe, and the coding agent sits in the same product as the chat assistant.

```diagram
{
  "type": "flow",
  "title": "How Mistral Vibe claims to handle a task",
  "caption": "All company claims: the page doesn't say how repo context is gathered, and reports no benchmarks.",
  "steps": [
    {
      "label": "Start anywhere",
      "detail": "Run the CLI, or launch in VS Code, JetBrains or Zed via ACP"
    },
    {
      "label": "Pull in context",
      "detail": "GitHub, GitLab, Jira and boards feed in via 100+ connectors and MCP"
    },
    {
      "label": "Hand off remotely",
      "detail": "Start tasks with remote agents, then teleport back to the CLI"
    },
    {
      "label": "Write and test",
      "detail": "Agents write code and tests matching your existing patterns and frameworks"
    },
    {
      "label": "Open PRs offline",
      "detail": "Agents open pull requests while your team is offline"
    }
  ]
}
```

## Situation

Mistral's chat product was Le Chat. It is now Vibe, and the company says conversations, settings and plans carry over.

Vibe is one product with two halves: "Vibe for work", the former Le Chat, and "Vibe for code", the coding agent. Mistral says it targets individuals, teams and enterprises.

For developers, this puts a coding agent next to a general assistant under one account and one pricing page. Coding agents that need to understand a large repo are a crowded category, and the usual question is how much of your codebase the agent actually understands before it edits.

## Task

The page frames the goal as letting the agent make "fully informed" changes. In Mistral's words, Vibe should trace your architecture, learn your team's conventions, and pull context from the tools where project decisions live.

The pitch is that developers "stay on architecture and business logic" while the agent writes, tests and deploys. That is the company's framing, not something the page demonstrates.

## Action

The page describes several pieces, all of them company claims:

- **Where you run it:** install the CLI from your terminal, or launch it in VS Code, JetBrains or Zed via ACP. You can also start coding tasks in Vibe with remote agents and "teleport back to the CLI" to continue.
- **Context sources:** GitHub, GitLab, Jira and project boards feed into coding decisions. Vibe lists 100+ connectors and full MCP compatibility.
- **Async work:** agents "write, test, and open PRs while your team is offline."
- **Test generation:** unit and integration tests matched to your existing patterns and frameworks.
- **Larger jobs:** multi-file features scaffolded from a single prompt, plus dependency upgrades, framework translation and staged migrations, such as monolith-to-services or database moves.
- **Deployment options:** enterprise customers can run Vibe on-premises, in a private cloud or on Mistral Cloud, with data residency. Fine-tuning on your data is available for enterprise deployments through Mistral Forge.

The page does not say how repo context is gathered. It doesn't say whether Vibe indexes the codebase, how it retrieves files, or which model does the coding. Those details decide whether "full context" holds up on a large repo.

The ACP and MCP support is the most practical part. If the agent works inside the editor you already use and talks to tools through a standard protocol, trying it costs little.

## Result

The page reports no benchmarks, context window sizes, repo size limits or latency figures. Everything above is Mistral describing its own product, so treat it as a feature list, not evidence.

Pricing, as listed: a free tier, a Pro tier at $14.99 per month <!-- VERIFY: the page layout places $14.99 near both Pro and the Education plan; confirm which tier it belongs to -->, and Team at $24.99 per user per month, all excluding taxes. Enterprise is custom. The page says Pro covers agents, long-horizon tasks and all-day coding.

If you want to test the repo-scale claim, install the CLI on your largest repo and give it a cross-module change. Check whether the PR respects your conventions and whether it finds the call sites you would have missed.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Mistral Vibe (formerly Le Chat) - AI chat and coding agent](https://mistral.ai/products/vibe/) (Hacker News)
