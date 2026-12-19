---
title: "A 95B MoE model at 108 tok/s on one RTX 3090"
description: "chonk.cpp patches llama.cpp to cache MoE experts in VRAM and overlap PCIe transfers, reaching about 108 tok/s on a 24 GB card with a 49.7 GiB model."
pubDate: 2026-12-19
tags: ["llamacpp", "moe", "cuda", "local-inference", "rtx-3090", "ai-radar"]
kind: radar
sources: ["https://github.com/V3sr/chonk.cpp"]
canonical:
---

A 49.7 GiB model does not fit in a 24 GB RTX 3090, yet chonk.cpp's README reports 108.2 tokens/s decoding it on diverse 4,096-token prose prompts. The trick is not a smaller model but smarter handling of which weights live in VRAM at any moment.

The project is a set of CUDA extensions for llama.cpp aimed at sparse mixture-of-experts models whose weights exceed GPU memory. The headline figure in the Hacker News title (107.9) is slightly different from the README's 108.2, so treat the exact number as workload-dependent. <!-- VERIFY: figure 107.9 not found in the source text -->

```diagram
{
  "type": "flow",
  "title": "How chonk.cpp runs a 49.7 GiB MoE on 24 GB",
  "caption": "README reports 108.2 tok/s on an RTX 3090; figures are the author's own, not independently reproduced.",
  "steps": [
    {
      "label": "Cache hot experts",
      "detail": "Frequently used experts stay in VRAM, avoiding PCIe transfers."
    },
    {
      "label": "Prefetch ahead",
      "detail": "Router-ahead prefetch fetches needed experts from system RAM early."
    },
    {
      "label": "Overlap with compute",
      "detail": "PCIe fills run alongside mixer and shared FFN work."
    },
    {
      "label": "Draft with MTP-2",
      "detail": "A 1.80 GiB draft model proposes tokens speculatively."
    },
    {
      "label": "Roll back cheaply",
      "detail": "A 24 MiB recurrent-state rollback undoes rejected draft tokens."
    }
  ]
}
```

## Situation

Mixture-of-experts models activate only a few experts per token, so a 95B-parameter model can behave, compute-wise, like a much smaller one. The catch is memory: all the experts still have to live somewhere. <!-- VERIFY: figure 95B not found in the source text -->

When the weights don't fit in VRAM, the usual fallback is to leave part of the model in system RAM and pay for PCIe transfers. That tends to make decoding slow, because the GPU waits on data instead of computing.

## Task

The goal of chonk.cpp is to make sparse MoE models run quickly on a single consumer GPU when the weights are bigger than the card's memory. It targets the transfer bottleneck specifically: keep the useful experts close, and hide the cost of fetching the rest.

Dense models are not the target. The README says they are unaffected.

## Action

chonk.cpp builds on a pinned upstream llama.cpp commit (80ca635e) and adds three modular patches. According to the README, the runtime does three main things:

- **Caches frequently used experts in VRAM**, so common routing choices don't need a transfer.
- **Overlaps PCIe expert fills with computation.** The core patch does router-ahead prefetch, overlapped with mixer and shared FFN work, plus selective prefill streaming.
- **Uses speculative decoding (MTP-2)** with a compact 24 MiB recurrent-state rollback, so rejected draft tokens can be undone cheaply.

The patches are split like this:

- `chonk-v1.1.patch`: the core cache and overlap work described above.
- `chonk-v2-broadening.patch`: extends deferred expert prefetch (`LLAMA_CHONK_MOE_PREFETCH`) beyond NemoChonk.
- `chonk-v2-sniper-strikes.patch`: opt-in per-bank split-join synchronization, prefill lookahead prestaging, and CUDA graph cache sizing (`--experimental-sniper`).

The tested model is NemoChonk-Nano-95B-A7B in a Q8_0-MXFP4 quantization (49.72 GiB), paired with a 1.80 GiB MTP-2 draft model. The launcher detects GPU VRAM tier, OS headroom, CPU cores, and GGUF architecture automatically. Basic usage from the README:

```
chonk --model /path/to/NemoChonk-Nano-95B-A7B-Preview-Q8_0-MXFP4.gguf \
      --draft /path/to/mtp-NemoChonk-Nano-Q3Kout-Q2Kexp.gguf
```

Prebuilt CUDA 12.8 and Vulkan binaries are provided, along with a Linux source build script. The install scripts are the usual pipe-to-shell kind, so read them first.

## Result

All figures below are the README's own, from the author's receipts, not independent tests.

- **Speed on an RTX 3090:** 108.2 tok/s on diverse 4,096-token prose prompts, and 119.3 tok/s on warm short-code prompts.
- **Fidelity:** on WikiText-2, Q8_0-MXFP4 scores 5.746 PPL against a 5.736 BF16-MXFP4 reference (+0.17%), with 98.1% same top-1.
- **Concurrency:** batching cuts PCIe expert traffic from 161.5 MiB/tok to 47.8 MiB/tok.
- **Other benchmarks:** 89.1% on LiveCodeBench v6 and 82.3% on GPQA Diamond, both run on a 96 GB RTX PRO 6000, not the 3090.

Unknowns: no independent reproduction is cited, and results on other MoE models depend on the opt-in prefetch patches. If you have a 3090 and enough system RAM, try the prebuilt binary with the listed weights and compare against your own numbers.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [GitHub - V3sr/chonk.cpp: CUDA extensions for llama.cpp that cache MoE experts in VRAM and ](https://github.com/V3sr/chonk.cpp) (Hacker News)
