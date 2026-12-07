---
title: "Qe: a CPU-only Qwen3.8 engine tuned to one machine, not a llama.cpp fork"
description: "Qe is a from-scratch CPU inference engine for Qwen3.8-Flash-Next; its README has real numbers, but the \"2x llama.cpp\" and \"model wrote it\" claims aren't in the text."
pubDate: 2026-12-07
tags: ["inference", "cpu", "llama-cpp", "qwen", "performance", "ai-radar"]
kind: radar
sources: ["https://github.com/haschka/qe"]
canonical:
---

One of the biggest decode gains in Qe came from fixing idle cores, not from a faster kernel. A third of each decode step was nineteen threads waiting at a barrier for the slowest one, because the chip mixes fast and slow cores and the work was split equally. Generation went from 10.9 to 15.6 tok/s once that was fixed, according to the README.

The story was pitched as a model writing its own engine that runs 2x faster than llama.cpp. The README text I had doesn't say who wrote the code, and the comparison table with the llama.cpp numbers was missing from it. So treat both headline claims as unconfirmed here. <!-- VERIFY: README or repo history for who wrote Qe, and the llama.cpp comparison table behind the "2x" claim -->

```diagram
{
  "type": "compare",
  "title": "Fixing idle cores in Qe decode",
  "caption": "Author's figures from one Intel Core Ultra 7 265 machine; the 2x-vs-llama.cpp claim is unconfirmed.",
  "before": {
    "heading": "Before",
    "points": [
      "Work split equally across 8 P-cores and 11 E-cores",
      "Fast cores waited at a barrier for slowest",
      "Barrier tail was 32.5 ms of 89 ms step",
      "953 dispatches per step; 10.9 tok/s generation"
    ]
  },
  "after": {
    "heading": "After",
    "points": [
      "Rows pulled from an atomic counter; fast cores take more",
      "Barrier tail shrinks to 2.1 ms",
      "461 dispatches per step",
      "Generation reaches 15.6 tok/s"
    ]
  }
}
```

## Situation

llama.cpp is the default way to run quantised models on CPUs, and it is built to be portable across hardware. Qwen3.8-Flash-Next is a large checkpoint: the README says 87.25 GiB of weights, with 10 of 512 experts active per token.

Qe's author targets one box: an Intel Core Ultra 7 265 with 128 GB of DDR5 and no GPU. The README says every number in it is a CPU number taken on that machine.

## Task

The goal was an engine written against this machine's measurements, "instead of a portable model of a CPU", in the README's words. That meant finding what actually limits a decode step on this hardware and removing it, rather than inheriting general-purpose assumptions.

## Action

Qe is not a fork or wrapper of llama.cpp. The GGUF reader, quantised kernels, router, attention indexer, draft-head loop, vision tower and HTTP server are all in the tree. It links only libpthread, libm and libdl (the last only to open libwebp at run time).

The README lists these main changes:

- **Work stealing instead of equal slices.** The pool has eight P-cores and eleven E-cores. Rows now come from an atomic counter, so fast cores take more. Dispatches per step dropped from 953 to 461, and the barrier tail is 2.1 ms (it was 32.5 ms of an 89 ms step).
- **Integer walks on decode.** The step's input is recoded to int8 once per dispatch and walked with `vpdpbssd`. The README says dense projections then read at 80 GB/s, the memory bus.
- **Everything resident before serving.** All 87.25 GiB is placed in RAM, mlocked and reused. There is no mmap fallback, so a token never reads the disk.
- **Requantised copies at load.** The 496 dense matrices become 1.9 GiB of IQ4_NL rows, and the Q6_K output head becomes a 644 MiB Q8_0 copy. That is 30 % more bytes but 1.02x faster for the head, and 1.19x per step overall, because bytes weren't the bottleneck.
- **Grouped expert passes in ingestion.** One pass over bucketed experts takes 27.0 ms per token, against 47.4 ms for serial passes.
- **Measured dead ends, deleted.** Software prefetch (a 6-67 % regression) and `vpdpbusd` without a matching weight layout were removed. AVX-512 is fused off on this die, so the build targets AVX2 with AVX-VNNI.

Speculative decoding via the nextn head is built but off by default.

## Result

All figures below are the author's, from one machine. Ingestion rose from 63 to 87 tok/s, and generation from 10.9 to 15.6 tok/s. The README compares against llama.cpp builds b12359 (ingestion, images) and b12110 (generation), never with both engines resident at once. I couldn't see those comparison rows, so the 2x figure is unchecked. <!-- VERIFY: figure 2x not found in the source text -->

The repo ships benchmarking targets: `make decode`, `make forward`, `make score` (which prices each requantised copy in next-token loss) and `make alu`. Results on other CPUs are unknown, and the design needs about 90 GB of RAM.

If you have a similar hybrid-core machine and enough memory, run `make decode` and the llama.cpp builds named above on the same checkpoint, then compare.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [GitHub - haschka/qe: A CPU Only Inference Engine for Qwen3.8-flash-next](https://github.com/haschka/qe) (Hacker News)
