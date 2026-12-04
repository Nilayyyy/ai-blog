---
title: "748B DeepSeek-V4.1-Flash at full precision on one RTX 4090"
description: "Axel Labs says it served the unmodified 748B DeepSeek-V4.1-Flash on one 24 GB RTX 4090 at about 79 tokens/s, with 468 GiB of system RAM doing the heavy lifting."
pubDate: 2026-12-04
tags: ["deepseek", "local-inference", "rtx-4090", "moe", "offloading", "ai-radar"]
kind: radar
sources: ["https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090"]
canonical:
---

Axel Labs says it served the full 748B-parameter DeepSeek-V4.1-Flash, with no re-quantization, from a machine with one active 24 GB RTX 4090. The averaged decode speed on its recorded run was 78.76 tokens per second. The catch, which the company states openly, is that the engine held 468.1 GiB of resident host RAM, so the GPU is not the whole story.

```diagram
{
  "type": "stack",
  "title": "How 748B runs on one RTX 4090",
  "caption": "Decode hit 78.76 tok/s on one run, but most weights live in system RAM. Company figures, not independently reproduced.",
  "layers": [
    {
      "label": "Official weights",
      "detail": "FP8 + MXFP4 files, 510.3 GB, no re-quantization"
    },
    {
      "label": "Axel Engine",
      "detail": "Placement of weights between GPU and RAM is unexplained"
    },
    {
      "label": "Host RAM",
      "detail": "EPYC 9534 held 468.1 GiB resident, 0 B swap"
    },
    {
      "label": "One RTX 4090",
      "detail": "22.7 of 24.0 GiB VRAM in use"
    }
  ]
}
```

## Situation

The official DeepSeek-V4.1-Flash release is 510.3 GB. That is more than twenty times the VRAM on a 24 GB consumer card, so the usual local-inference answer has been to quantize the model down until it fits, or to give up on running it at home.

Quantizing changes the model you are running. If you want to know how the checkpoint behaves as released, a lossy copy is not quite the same experiment.

## Task

Axel Labs, which is building toward a privately owned machine to run its Axel agent, framed one question for this first public demo of its Axel Engine. How fast could a single machine serve this 748B model at its original precision when most of the weights have to live in system RAM?

A second goal was long context: pulling a few exact values out of a very long log.

## Action

The setup, as the company describes it:

- **Weights:** the official FP8 + MXFP4 files, used without re-quantization. All 52 files in the pinned release manifest passed SHA-256 verification.
- **GPU:** one active RTX 4090, showing 22.7 of 24.0 GiB of VRAM in use. Three other installed GPUs sat idle at 1 MiB each.
- **Host:** one AMD EPYC 9534 socket. The engine process showed 468.1 GiB resident and 0 B of swap.
- **Software:** the Axel Engine. The write-up does not explain how it decides what stays on the GPU and what stays in RAM.

That last gap matters for the editor's question about offloading and sparsity. The general background is that mixture-of-experts models activate only a fraction of their parameters per token, which is what makes streaming weights from host memory plausible at all. <!-- VERIFY: confirm DeepSeek-V4.1-Flash is a mixture-of-experts model and its active parameter count; the source does not say --> But the source does not say what Axel actually does, so treat the mechanism as unconfirmed.

Two tests were run. In the first, one chat request with thinking off asked for an animated SVG of a pelican riding a bicycle with an RTX 4090 strapped to its back. In the second, with thinking on, the model got a synthetic engineering log of 127,993 tokens and had to return three values as JSON. They sat near the start, middle and end of the log.

## Result

All figures below are the company's own.

- **Pelican run:** 6,862 output tokens in 91.61 seconds. Time to first token was 4.50 seconds. Decode averaged 78.76 tok/s, and end to end it was 74.91 tok/s.
- **Broader benchmark:** 18 shorter prose and coding requests, each capped at 256 output tokens, averaged 42.81 tok/s of decode in aggregate. The pelican run is a favorable case.
- **128K log:** all three values came back exactly, under the right keys. The first token took 196.90 seconds, and the full request took 199.95 seconds.

So long prompts mean a long wait before anything appears. Decode afterward is quick.

Still unknown: the machine's price, since a large-RAM EPYC server is not cheap, and how the engine works. Axel says it plans to test lower-cost DDR4 systems next. Nothing here is independently reproduced.

If you want to check the arithmetic, the company published a proof packet: open the SVG in a browser and recompute both throughput figures from the receipt.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) (Hacker News)
