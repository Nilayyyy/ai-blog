---
title: "AWS moves the agent loop into the managed stack"
description: "AWS now offers managed infrastructure to handle agent loops, state, and tool execution for Claude models via Amazon Bedrock."
pubDate: 2026-12-11
tags: ["aws", "llm", "agents", "infrastructure", "bedrock", "ai-radar"]
kind: radar
sources: ["https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/"]
canonical:
---

AWS has launched a preview of Claude Managed Agents for Amazon Bedrock, shifting the responsibility of the agent loop—the back-and-forth cycle of model calls and tool execution—from your application code to a managed service. By offloading session state, orchestration, and infrastructure management to AWS, developers can focus on defining agent instructions and toolsets rather than building custom loops.

```diagram
{
  "type": "flow",
  "title": "Claude Managed Agents Workflow",
  "caption": "AWS offloads the complex agent orchestration loop from your application code.",
  "steps": [
    {
      "label": "Define Agent Identity",
      "detail": "Set instructions, model version, and available tools in Bedrock."
    },
    {
      "label": "Initialize Session",
      "detail": "Start a stateful conversation instance that maintains history across turns."
    },
    {
      "label": "Orchestrate Loop",
      "detail": "AWS manages model calls, tool requests, and state transitions automatically."
    },
    {
      "label": "Execute Tools",
      "detail": "Service routes tool requests to your secure, user-controlled compute environment."
    }
  ]
}
```

## Situation
Until now, building autonomous agents required developers to construct a significant amount of "plumbing" to reach production reliability. This involved writing code to manage the agent loop, handling conversation history across multiple turns, sandboxing the execution environment for tools, and streaming progress back to the user. While simple prototypes are easy to spin up, maintaining this orchestration layer as model capabilities evolve or tool requirements grow is a notorious source of technical debt for teams. Most developers were essentially recreating the same state-management infrastructure for every project.

## Task
The goal is to provide a standardized, managed service that handles the repetitive orchestration of the agent loop while keeping the actual tool execution within an environment controlled by the user. This aims to reduce the overhead of productionizing agents, ensuring that developers only need to define the agent's identity, permissions, and tool interfaces rather than the underlying state machine.

## Action
Claude Managed Agents for Amazon Bedrock takes over the loop logic and session history, acting as a managed layer between your application and the Claude model. You define the agent's behavior, and the service handles the persistent state of the conversation. 

The system relies on four primary building blocks:
*   **Agent:** The definition, including the specific Claude model version, system instructions, and available tools.
*   **Environment:** The compute layer where tools execute. You can use the Amazon Bedrock AgentCore runtime or your own infrastructure.
*   **Session:** A single, stateful conversation instance that maintains history across multiple turns.
*   **Events:** The stream of messages and tool execution signals that allow your application to track progress in real-time.

When a session starts, your application sends a task. The service calls the model, receives tool requests, routes them to your environment’s "tool runner," and feeds the output back into the loop. Because the service resides within your AWS account, you can use standard IAM roles to control access and PrivateLink for secure communication between the managed service and your tool-running infrastructure.

## Result
This approach offloads the burden of maintaining the orchestration layer, though the company has not provided specific performance benchmarks or cost comparisons at this stage. You retain full control over the execution environment, meaning security and data access for tools remain your responsibility. It is worth noting that while the loop is managed, you still need to configure the IAM roles and define the specific tool-running logic. If you are currently struggling with brittle, custom-built agent loops, explore the AgentCore runtime setup to see if it simplifies your current deployment process.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Introducing Claude Managed Agents for Amazon Bedrock (preview)](https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/) (AWS Machine Learning)
