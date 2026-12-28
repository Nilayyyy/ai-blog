---
title: "A 510 GB DeepSeek model at 37 tok/s on one 128 GB box"
description: "A forked engine runs DeepSeek-V4.1-Flash on a single GB10 using 2-bit experts, a draft model and SSD offloading."
pubDate: 2026-12-28
tags: ["inference", "quantization", "deepseek", "local-llm", "speculative-decoding", "ai-radar"]
kind: radar
sources: ["https://runtimenotes.com/blog/optimizing-deepseek-v4-1-flash-1214-inference-on-a-single-gb10/"]
canonical:
---

A 510 GB model now runs at 37.3 tok/s on a single GB10 with 128 GB of memory, according to the engineer who tuned it. With DeepSeek's original 4-bit weights, the same 12-prompt mix ran at 12.4.

```diagram
{
  "type": "flow",
  "title": "Fitting a 510 GB model on one box",
  "caption": "On the 12-prompt mix, the author reports 37.3 tok/s, versus 12.4 with 4-bit weights.",
  "steps": [
    {
      "label": "Route each token",
      "detail": "Each of 40 layers picks 6 of 384 expert networks"
    },
    {
      "label": "Keep hot, stream rest",
      "detail": "Busiest parts stay in memory; the rest reads from SSD"
    },
    {
      "label": "Shrink experts to 2-bit",
      "detail": "Each expert becomes 8.5 MiB; SSD wait falls 170→30 ms"
    },
    {
      "label": "Draft, then check",
      "detail": "DSpark proposes up to five tokens; main model checks together"
    }
  ]
}
```

## Situation
DeepSeek released V4.1-Flash-1214 in mid-December under the MIT license. It is the same size as the October version and, on DeepSeek's own numbers, much better at agent work: Terminal-Bench 4.1 went from 39.2 to 61.1.

Recipes for DGX Sparks appeared within days. One, fly9i's spark-engine, spread the model over two or three machines, keeping the busiest parts in memory and reading the rest from SSD.

## Task
The author had one GB10 and forked spark-engine to fit. The catch is bandwidth: the GPU reads memory at about 225 GB/s in practice, while the SSD manages 12 GB/s at best.

## Action
The model is a mixture of experts. In each of its 40 layers, a router picks 6 of 384 small networks for the current token, so much of the model can sit on disk until needed.

The work was a hill climb: find the slowest part, change it, rerun the prompts, and keep the change if it was faster with identical text. Quantization changes the text, so it got separate quality tests.

- **One GPU:** all 64 attention heads had to fit on it. spark-engine accepted at most 32 in nine places, and six of those fell back to a slower path without an error.
- **Draft model:** DeepSeek's DSpark proposes up to five tokens, which the main model checks together. On the first two test prompts, code went from 8.4 to 14.4 tok/s and prose from 9.5 to 11.8. It also takes memory that could have held about 450 experts.
- **2-bit experts:** this used BobClawblaw's weights, in a format (EXL3) that spark-engine already had GPU code for. Each expert shrinks to 8.5 MiB.

The last one mattered most. Throughput went from 12.4 to 30.3 tok/s, and the GPU's wait on the SSD per pass dropped from 170 ms to 30.

Not everything paid off. Simpler caching rules moved speed by less than 1%. Keeping the 250 busiest experts at 4 bits was 1.7% slower, with a quality difference that could be chance, so it stayed off.

## Result
The author reports these figures for a single request:

- 37.3 tok/s across the 12-prompt mix
- About 50 tok/s on its code prompts and 27 on prose
- 92.9% on GPQA Diamond with thinking on

The speed test is small, with replies capped at 200 tokens and thinking off. Longer agent sessions could behave differently, and one science benchmark won't tell you how 2-bit weights handle your coding tasks.

If you have a GB10, borrow the method: keep a correct baseline, fix a prompt set, and change the most expensive thing first.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Optimizing DeepSeek-V4.1-Flash-1214 inference on a single GB10](https://runtimenotes.com/blog/optimizing-deepseek-v4-1-flash-1214-inference-on-a-single-gb10/) (Hacker News)
