---
title: "Maxwell tuned DeepSeek-V4.1-Flash on B200s past GB300 setups"
description: "DoubleAI says its Maxwell model tuned a DeepSeek-V4.1-Flash serving stack on B200s to beat published GB300 results on an agent benchmark."
pubDate: 2026-12-09
tags: ["inference", "deepseek", "gpus", "vllm", "benchmarks", "ai-radar"]
kind: radar
sources: ["https://www.doubleai.com/research/gb300-speed-on-b200-hardware"]
canonical:
---

DoubleAI says its code execution model, Maxwell, optimized a DeepSeek-V4.1-Flash serving stack on NVIDIA B200s until it beat every comparable published GB300 setup it checked. NVIDIA's GB300 is the newer and much stronger chip. The company also claims 3x vLLM's peak throughput on B200.

These are the company's own numbers, measured on a benchmark built around agent traffic. Still, the approach is worth a look.

```diagram
{
  "type": "compare",
  "title": "Per-load tuning vs one adaptive engine",
  "caption": "All figures are DoubleAI's own claims; method and output equivalence are not yet published.",
  "before": {
    "heading": "Before",
    "points": [
      "vLLM and SGLang tuned one load at a time",
      "Each chart point is a separate configuration",
      "Agents can wait over a second for first token",
      "vLLM crashes at 512 sessions and above, per company"
    ]
  },
  "after": {
    "heading": "After",
    "points": [
      "Maxwell builds a single engine that adapts while serving",
      "Switches topology, kernels and request scheduling as load changes",
      "Nine in ten first tokens arrive within about 0.2s",
      "Nearly 5,000 tokens/sec per GPU at 1,024 sessions"
    ]
  }
}
```

## Situation

Agents change what "fast" means for inference. A turn goes: call the model, get tool calls, run them, send results back. Most of the wall-clock time is spent waiting on the model.

So the number that matters is end-to-end latency, from request sent to last token received. DoubleAI notes that a separate "decode speed" metric leaves out the wait for the first token. Every agent turn pays that wait, and the company says under load it can take up half the turn.

Serving this traffic is hard. SemiAnalysis built AgentX to measure it. It replays real Claude Code sessions, including subagents and pauses while tools run, and measures throughput per GPU and how fast each user gets served.

## Task

DoubleAI had used Maxwell on kernels, data pipelines and video model inference. This time the target was a whole LLM serving stack: DeepSeek-V4.1-Flash on B200s, optimized for end-to-end latency and measured with AgentX.

The comparison set was vLLM, SGLang, and every GB300 run published on InferenceX using up to 4 GPUs, which matches the number of B200s Maxwell optimized on.

## Action

The post is light on implementation detail. It says a full write-up of the method is coming. What it does describe is the shape of the result:

- **One engine for every load.** Published AgentX results for vLLM and SGLang are tuned one load at a time. Each point on their charts is a separate configuration, launched and tuned for that load. Maxwell's engine is a single engine that adapts while serving.
- **What adapts.** The company says it switches topology, swaps the underlying kernels and changes how it schedules requests as load changes.
- **First-token wait.** Each agent turn adds new context that must be read before the model answers. The company says vLLM and SGLang can keep an agent waiting more than a second under load, and that its engine keeps this short.
- **Roofline check.** For each load, DoubleAI estimated the most output a B200 could produce given memory bandwidth, compute and tool wait time.

The post also raises questions it will answer later: how to confirm a faster engine gives the same answers, what to do when the optimizer finds a "speedup" that is really a bug, and how much carries over to other models and hardware.

## Result

All figures below are DoubleAI's own claims:

- Up to 3x vLLM's peak throughput on B200, and about 2x faster per-user responses at over a hundred concurrent sessions.
- Nine out of ten requests get a first token within about 0.2s from 1 to 128 sessions.
- Within about 10% of the estimated hardware maximum from 64 to 256 sessions, and at it at 64.
- At 1,024 sessions on one node, nearly 5,000 tokens per second per GPU, with about 40 tokens per second streamed to each agent. The company says vLLM crashes at 512 sessions and above.

Unknown: output equivalence, the method, and independent reproduction. The engine isn't released, but the company says Maxwell-optimized models will arrive on OpenRouter soon. Watch for that, and for the promised follow-up posts.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [GB300 speed on B200 hardware](https://www.doubleai.com/research/gb300-speed-on-b200-hardware) (Hacker News)
