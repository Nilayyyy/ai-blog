---
title: "DR Tulu 2: Training research agents in local simulations"
description: "A new framework for training deep research agents using offline, simulated search environments instead of expensive, rate-limited web APIs."
pubDate: 2026-12-02
tags: ["ai-agents", "reinforcement-learning", "open-source", "nlp", "research", "ai-radar"]
kind: radar
sources: ["https://huggingface.co/blog/allenai/dr-tulu2"]
canonical:
---

Training an agent to conduct research usually involves burning thousands of dollars in commercial search API fees. DR Tulu 2 bypasses this by moving the entire search environment offline, using a framework called DR-Anything to generate simulated, domain-specific training data.

```diagram
{
  "type": "flow",
  "title": "DR-Anything Training Workflow",
  "caption": "DR-Anything replaces expensive live web APIs with local, simulated research environments.",
  "steps": [
    {
      "label": "Training Generation",
      "detail": "Pretrained agent creates research questions and grading rubrics from documents."
    },
    {
      "label": "Document Simulation",
      "detail": "Generates queries and populates environment with top-10 search results."
    },
    {
      "label": "Retrieval Engine",
      "detail": "Uses a weak BM25 retriever to force stronger agent behaviors."
    },
    {
      "label": "Agent Training",
      "detail": "Model trains on local data with 128k context window."
    }
  ]
}
```

## Situation
Developing deep research (DR) agents that can navigate, read, and synthesize complex information requires extensive reinforcement learning (RL). Historically, these agents perform their research tasks against live web search APIs during training. This approach is not just expensive—running a single training session can cost upwards of $5,000 in API fees—but it is also slow. Developers frequently hit rate limits, and the dependency on third-party services introduces unpredictable latency. For long-horizon research tasks requiring hundreds of search queries, these external bottlenecks often become the primary constraint on training progress rather than the available GPU compute.

## Task
The goal was to make long-horizon RL for research agents feasible by eliminating the dependence on live search APIs. The team aimed to move search offline, allowing them to train agents on more complex, multistep tasks without incurring massive costs or being throttled by third-party infrastructure.

## Action
The team developed DR-Anything, a framework that constructs local, simulated search environments from provided document collections. By generating task-specific training data beforehand, they replaced live web calls with local retrieval.

The framework builds these environments in three distinct steps:
* Training Generation: Using a seed set of documents or facts, a pretrained agent generates research questions and accompanying grading rubrics.
* Document Simulation: To mimic the noisiness of the live web, the framework generates potential search queries and populates the environment with the resulting top-10 search results.
* Retrieval Engine: The system uses BM25 as the retriever. The team notes that using a deliberately "weaker" retriever actually forces the agent to develop stronger information-seeking behaviors.

The resulting model, DR-Tulu2-4B, was trained with a 128,000-token context window and the ability to perform up to 150 tool calls per attempt. This allows the model to follow complex trails of evidence that would be too costly to explore using traditional API-dependent training methods.

## Result
The team reports that DR-Tulu2-4B outperforms the strongest open DR baseline by 9.7 points across ten benchmarks, including general web, financial, and scientific domains. It also reportedly outperformed a model built with the 120B-parameter Nemotron 3 Super by 8 points. 

Crucially, the simulation approach drastically reduced costs; a training run that would cost $4,548 on the live web cost $17.52 in the simulated environment. Furthermore, the average search latency dropped from 186 seconds to 0.8 seconds per query. The team observed no "sim-to-real" gap when moving from these environments to the live web. If you are building autonomous agents that need to cross-reference multiple sources, you can start by checking the DR-Anything framework to see if your specific domain can be modeled locally.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environmen](https://huggingface.co/blog/allenai/dr-tulu2) (Hugging Face)
