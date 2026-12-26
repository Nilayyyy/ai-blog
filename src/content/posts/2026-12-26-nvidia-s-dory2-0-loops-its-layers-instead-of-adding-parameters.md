---
title: "Nvidia's Dory2.0 loops its layers instead of adding parameters"
description: "Dory2.0 is a 4B model that reruns a shared block up to four times, trading more compute per token for better reasoning scores."
pubDate: 2026-12-26
tags: ["nvidia", "small-models", "looped-models", "inference", "vllm", "ai-radar"]
kind: radar
sources: ["https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF"]
canonical:
---

Nvidia reports that its 4B Dory2.0 model goes from 74.8 to 94.6 on AIME25 by running some of its layers four times instead of once. Same checkpoint, same parameter count, and you pick the loop count per request.

```diagram
{
  "type": "flow",
  "title": "How Dory2.0 loops add compute",
  "caption": "More loops add work per token, not parameters.",
  "steps": [
    {
      "label": "Pick loop count",
      "detail": "Choose one to four loops per request, same checkpoint."
    },
    {
      "label": "Run shared block",
      "detail": "A shared block of layers runs that many times."
    },
    {
      "label": "Condition each pass",
      "detail": "Adds input block output, plus loop position and total budget."
    },
    {
      "label": "Cache attention KV",
      "detail": "Separate per loop by default, or keep only the last."
    }
  ]
}
```

## Situation

When you want better answers from a local or self-hosted model, the usual move is a bigger checkpoint. That means more weights to store and serve.

If you also want a cheap mode for easy requests, you often end up running a second model and routing between them. The story's headline pitches this 4B model against Gemma 4 26B and Qwen 3.6 35B, which gives you an idea of the ambition. <!-- VERIFY: comparison with Gemma 4 26B and Qwen 3.6 35B comes from the headline; the model card excerpt doesn't name them, so check the benchmark table -->

## Task

Nvidia's goal was to add inference compute without adding parameters, and to make the amount adjustable. One checkpoint should cover different compute budgets, with no retraining or model switching.

The catch to manage is that every extra loop costs more work per token.

## Action

Dory2.0 is a hybrid of Gated DeltaProduct (GDP) and attention layers, with a shared block that runs k times, where k is 1 to 4. It was trained with something Nvidia calls Elastic Latent Recurrence, which the model card excerpt names but doesn't explain.

The main parts:

- **Loop conditioning:** each pass adds back the input block's output and gets a signal encoding its position and the total loop budget.
- **Last-loop KV caching:** by default each loop keeps its own attention KV cache. This option has each loop overwrite the previous one, so attention KV memory stays at the one-loop size.
- **Self-speculative decoding:** the model drafts tokens at one loop and verifies them at a higher count, so you don't need a separate draft model.

The weights come in BF16, NVFP4 and GGUF, under the OpenMDW-1.1 license, for commercial or non-commercial use. vLLM support is still under review, so for now you install from a branch. The launch command, trimmed to the loop-related parts:

```bash
vllm serve nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16 \
    --hf-overrides '{"n_recurrent_loops": 4, "recurrent_kv_cache_mode": "per_loop"}' \
    --speculative-config '{"method": "loop_draft", "num_speculative_tokens": 3, "draft_loops": 1}'
```

Set `recurrent_kv_cache_mode` to `last_loop` to save memory.

## Result

All of these are Nvidia's own numbers. From one loop to four, SWE-bench Verified rises from 47.1 to 65.5. The company says four loops tops its comparison set on τ³-Banking, AIME25, AIME26, IMO-AnswerBench and AA-LCR, including against much larger models.

Looped runs also write less: 34% fewer output tokens at two loops and 44% fewer at four, averaged across benchmarks. That offsets some of the extra compute. Cost per solved task beats one loop on 10 of 13 benchmarks at two loops, but only six at four.

Memory is the other bill. With default caching, four loops use 2.5 times the attention KV memory of one. Last-loop caching avoids that and keeps most of the accuracy gains, the company says.

The excerpt gives no wall-clock latency figures. Nvidia suggests starting at two loops, so try one, two and four on your own tasks and time them end to end.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) (Hacker News)
