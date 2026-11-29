---
title: "Visualize and index coding agent history with SessionGraph"
description: "SessionGraph aggregates logs from dozens of coding agents into a local graph database for searchable, visual debugging."
pubDate: 2026-11-29
tags: ["debugging", "agents", "observability", "tooling", "ai-radar"]
kind: radar
sources: ["https://sessiongraph.ai/"]
canonical:
---

You can now dump the session logs from nearly any coding agent—from Devin to GitHub Copilot—into a single local graph database. By running `npx sessiongraph`, you turn disparate agent histories into a searchable map of your multi-step workflows.

```diagram
{
  "type": "flow",
  "title": "How SessionGraph Works",
  "caption": "SessionGraph transforms siloed agent logs into a queryable, unified observability layer.",
  "steps": [
    {
      "label": "Scan session logs",
      "detail": "Parses proprietary logs from various coding agents into a unified format."
    },
    {
      "label": "Build graph database",
      "detail": "Indexes interactions into a searchable, relational map of workflows."
    },
    {
      "label": "Expose via API",
      "detail": "Provides REST and MCP interfaces for querying history and automation."
    },
    {
      "label": "Visualize reasoning",
      "detail": "Enables developers to audit agent actions and trace multi-step workflows."
    }
  ]
}
```

## Situation
Developers using AI coding agents currently face a fragmentation problem. Every agent—whether it is an IDE extension like Cursor or a CLI tool like Cline—keeps its own session store in its own proprietary format. If you need to debug why an agent hallucinated a specific refactor last Tuesday, you are often stuck manually grepping through flat text logs across multiple directories. There is no standard way to traverse the reasoning chain or recall context across different tools, forcing developers to context-switch between various agent interfaces just to track down a single code change.

## Task
The goal is to provide a unified observability layer for agentic workflows. By indexing these local session stores, the project aims to make agent history searchable, queryable via an API, and visually navigatable, allowing developers to treat their agent logs as a single, cohesive database rather than a collection of siloed text files.

## Action
SessionGraph functions as a local indexing engine that parses session data from a long list of supported harnesses, including Claude Code, Zed Agent, and various CLI-based tools. The system operates entirely on your machine, keeping the data private.

Key technical components include:
*   Local Indexing: It scans your existing harness stores to build a relational graph of your interactions.
*   MCP Integration: It provides a Model Context Protocol server, allowing active agents to query your past sessions via `search_sessions({ "query": "..." })`.
*   REST API: It exposes a local HTTP interface for querying history, enabling automation or custom dashboarding.

Example of a basic search query via the REST API:
```bash
GET /v1/search?query=invoice%20retries
```
This allows developers to integrate history lookups directly into their own scripts or secondary tools, effectively turning every agent session into a reusable documentation source.

## Result
SessionGraph enables developers to search across different agents from one index and visualize the progression of reasoning chains. It provides a concrete way to find previous context or audit why an agent performed a specific action. The project does not report specific performance benchmarks or success rates, as it acts as an infrastructure tool rather than a model provider. It is currently unknown how the tool handles extremely large session histories or concurrent writes from multiple agents. To test it, run the `npx` command in a directory containing your existing agent configuration files.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Visualize your coding agent history](https://sessiongraph.ai/) (Hacker News)
