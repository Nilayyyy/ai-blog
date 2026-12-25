---
title: "Inferrax fits a 95B MoE in 23 GiB by leaving experts on the SSD"
description: "A Rust and Metal engine for Apple Silicon loads MoE experts only as needed, and its author reports a 23.19 GiB peak on a 46.55 GiB model."
pubDate: 2026-12-25
tags: ["local-llm", "apple-silicon", "rust", "moe", "inference", "ai-radar"]
kind: radar
sources: ["https://github.com/erfanzar/inferrex"]
canonical:
---

The 95B mixture-of-experts (MoE) model in Inferrax's benchmarks has 512 routed experts per layer, and each token uses 10 of them. Inferrax leans on that to run a 46.55 GiB checkpoint with a reported peak of 23.19 GiB of memory.

```diagram
{
  "type": "flow",
  "title": "How Inferrax leaves experts on SSD",
  "caption": "Reported peak: 23.19 GiB for a 46.55 GiB checkpoint, tested on a 64 GiB M5 Max.",
  "steps": [
    {
      "label": "Map, don't load",
      "detail": "Checkpoint files are memory-mapped read-only; no experts load up front."
    },
    {
      "label": "Route first",
      "detail": "A roughly 0.8 ms Metal pass picks the needed experts."
    },
    {
      "label": "Fetch misses",
      "detail": "Missing experts are read from SSD while GPU runs shared layers."
    },
    {
      "label": "Cache hot experts",
      "detail": "A capped GPU pool evicts using segmented LRU."
    }
  ]
}
```

## Situation
An MoE model routes each token through a small subset of its weights, but conventional local runtimes still load or memory-map-fault the whole thing into unified memory. According to the project, fully loading this checkpoint in Apple's MLX takes 42.6 GiB. That overflows 32 to 36 GiB Pro Macs, and even a 64 GiB M5 Max picked up 5.2 GiB of extra swap.

## Task
Run the model within the memory of a 36 GiB M5 Pro, without swapping or falling over. The project puts that machine's default GPU wired-memory ceiling at about 27 GiB, so that's the budget that matters.

## Action
Inferrax is an inference-only engine and server written from scratch in Rust and Metal 4.1. It reads MLX SafeTensors files directly, with no Python, MLX runtime or llama.cpp.

The memory trick has these parts:

- **Lazy experts:** checkpoint files are memory-mapped read-only, and no experts are loaded up front.
- **Route first:** a Metal router pass, about 0.8 ms, picks the needed experts. Missing ones are read from SSD while the GPU works on attention and the shared layers.
- **Fixed-size cache:** hot experts stay in a capped GPU pool using segmented LRU eviction, so one-off prompt scans get pushed out cleanly.
- **Smaller shared weights:** the non-routed weights are requantized on load, from 4.31 GiB to 2.27 GiB.

The reported 23.19 GiB is those shared weights, a 19 GiB expert pool and 1.92 GiB of KV cache and working buffers. <!-- VERIFY: figure 19 not found in the source text -->

```
./target/release/inferrax serve /path/to/Mistral-Large-5-95B-A7B \
  --quant mxfp4 --expert-cache-mib 19456 --max-model-len 131072 --cc 4 --port 8085
```

The server speaks both OpenAI and Anthropic APIs, so you can point Claude Code at it.

## Result
The author reports 1.55x the speed of full-RAM Apple MLX, with zero swap. Shrinking the expert cache costs speed: 52.8 tokens/s at a 20.3 GiB footprint, and 25.5 tokens/s at 16.1 GiB.

The catch is that all timings come from a 64 GiB M5 Max, using greedy decoding and 128 output tokens. The source shows no measurements from an actual 36 GiB M5 Pro, or for long sessions where the set of hot experts might drift.

If you have an Apple Silicon Mac, the MIT-licensed repo includes `BENCHMARKS.md` and `benchmarks/compare.py`, so you can check the numbers on your own hardware and prompts.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [GitHub - erfanzar/inferrax: Independent Rust + Metal 4.1 LLM inference and serving engine ](https://github.com/erfanzar/inferrex) (Hacker News)
