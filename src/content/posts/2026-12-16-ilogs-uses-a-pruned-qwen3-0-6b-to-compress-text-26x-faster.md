---
title: "ilogs uses a pruned Qwen3-0.6B to compress text 26x faster"
description: "ilogs pairs a pruned small LLM with arithmetic coding and, the authors say, beats paq8px -8 by 26x in speed and 1.4x in compression on agent logs."
pubDate: 2026-12-16
tags: ["compression", "llm", "agent-logs", "inference", "arithmetic-coding", "ai-radar"]
kind: radar
sources: ["https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/"]
canonical:
---

The authors of ilogs say it compresses agent logs and Wikipedia text 26x faster, with 1.4x better compression, than the best baseline they tested (paq8px -8). The trick is not a new idea, since LLM-based compression exists already, but making it fast enough that you would consider running it on a GPU for minutes instead of days.

```diagram
{
  "type": "flow",
  "title": "How ilogs compresses text with a small LLM",
  "caption": "Authors report 26x faster and 1.4x better compression than paq8px -8.",
  "steps": [
    {
      "label": "Prune the model",
      "detail": "Qwen3-0.6B cut from 28 to 13 layers, then fine-tuned"
    },
    {
      "label": "Predict next tokens",
      "detail": "Model assigns probabilities to each possible next token"
    },
    {
      "label": "Arithmetic coding",
      "detail": "Coder stores well-predicted tokens at very low cost"
    },
    {
      "label": "Speculative unzipping",
      "detail": "Speculation and parallelism speed up token-by-token decoding"
    },
    {
      "label": "Integer arithmetic",
      "detail": "Output is identical across operating systems, GPU to laptop"
    }
  ]
}
```

## Situation

LLMs are good at predicting text, and good prediction is what compression needs. The problem has been cost. According to the post, existing LLM-based compressors take hours to weeks for a single GB on an H100.

Meanwhile the data keeps growing. The authors point to agent logs: the ones OpenAI reported in the HuggingFace incident were about 10,000x the size of all Wikipedia text, they say. Auditing logs means keeping them first, and storage is not free.

## Task

The goal was to make LLM-based lossless text compression practical, without giving up much compression ratio. The main obstacle is decompression, which the authors say naively requires decoding one token at a time. They designed ilogs mainly for agent logs, with Wikipedia as a second test.

## Action

Like many earlier methods, ilogs pairs a language model with an arithmetic coder. The model assigns a probability to each possible next token, and the coder uses those probabilities to store tokens cheaply. Text the model predicts well costs very little.

The asymmetry matters. Zipping knows the whole input, so it can score many tokens at once. Unzipping has to recompute the same probabilities autoregressively as it decodes. That is where the speed goes.

The authors group their optimizations into three parts:

- **An optimized LM.** They found Qwen3-0.6B-Base was the best existing model for the task, then cut it from 28 to 13 layers and fine-tuned it on agent logs, system logs and general text. The post describes this as pruning and healing.
- **A compression engine.** This includes what they call speculative unzipping, their approach to speculation and parallelization during decoding. The excerpt I have only hints at the details: the ablation notes mention copies, an n-gram mixture and drafts.
- **Kernel work.** The post lists this as a third group (Sec. 3.3), but the source text cuts off before describing it.

One design choice is useful for anyone thinking about archives. The model runs in integer arithmetic, so the compressed file is identical across operating systems. An archive made on a GPU server should unzip on a laptop, and the reverse. The authors say the package includes checks for guaranteed lossless compression.

## Result

All figures below are the authors' own, from their evaluation set: 6 long coding sessions (OpenCode, Claude Code, Codex) and 8 roughly 1 MB slices of enwik8, with results extrapolated to 1 GB.

- 26x speedup and 1.4x better compression than paq8px -8.
- Before ilogs, they say, an LM beat the best classical compressor only at more than a day of compute per GB. ilogs does it in minutes on one GPU.
- At a 10x compression ratio, 138x faster than the fastest baseline that reaches it (Yan et al.).
- Output matched byte for byte between an H100 and an M5 Max in all 7 test cases. The M5 Max was about 11x slower than the H100 but still faster than paq8px on the same laptop.

The caveats are the authors' too. ilogs is still much slower than gzip, so it suits cases where a high ratio justifies the compute. On Wikipedia the gain is mostly speed, not ratio. On Loghub's numerical system logs, bespoke compressors beat it. Only llama-zip reached a better ratio, using a 35B model that takes weeks per GB.

If you store large piles of agent transcripts, the released package is worth testing on your own logs, since the evaluation is limited to a small set of sessions.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [ilogs: 26x Faster Lossless Compression with LLMs](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/) (Hacker News)
