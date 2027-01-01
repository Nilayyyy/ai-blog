---
title: "River-1-Base: 2.66T parameters, but only 52.8B work on each token"
description: "River AI released a very sparse 2.66T open-weight base model and says pretraining cost about $7.5M at an example GPU rate."
pubDate: 2027-01-01
tags: ["open-weights", "moe", "pretraining", "model-architecture", "inference", "ai-radar"]
kind: radar
sources: ["https://river.ai/river-1-base"]
canonical:
---

River AI says a 4-person team built River-1-Base, a 2.66T-parameter open-weight model, in roughly 60 days. Only 52.8B of those parameters are active for any given token, and the checkpoint is 4.96 TiB, so "efficient" and "easy to host" are separate questions.

```diagram
{
  "type": "flow",
  "title": "How River-1-Base handles each token",
  "caption": "Of 2.66T total parameters, only 52.8B are active per token.",
  "steps": [
    {
      "label": "Compress for experts",
      "detail": "Tokens shrink from 8,192 to 4,096 dimensions for expert work."
    },
    {
      "label": "Route sparsely",
      "detail": "Each layer activates 16 of 1,536 experts."
    },
    {
      "label": "Balance experts",
      "detail": "A load histogram adjusts selection biases, replacing auxiliary balancing losses."
    },
    {
      "label": "Attend mostly locally",
      "detail": "Three 2,048-token window layers, then one full-context layer."
    }
  ]
}
```

## Situation

Mixture-of-experts (MoE) models send each token through a few "expert" sub-networks, so total size can grow much faster than compute per token. River puts public open-weight MoEs at 10× to 35× sparsity, meaning total parameters divided by active ones.

Going sparser has a catch. The matrix multiplies get smaller and GPUs spend more effort shuffling tokens between experts, which River says normally drags utilization down to 20% to 35% of peak (MFU).

## Task

The goal was to learn more from each training token by adding capacity, without wasting the GPUs. River also wanted pretraining cheap enough to support a profitable business built around user-owned models.

## Action

The result is a 62-layer model with 50.4× sparsity. Each layer routes across 1,536 experts and activates 16.

- **Narrower experts:** tokens are compressed from 8,192 to 4,096 dimensions for expert work, which the company says halves dispatch traffic over NVLink.
- **No load-balancing loss:** River says auxiliary balancing losses hurt quality past a thousand experts. It adjusts expert selection biases from a load histogram instead.
- **Mostly local attention:** three layers with a 2,048-token window, then one full-context layer, for 16 global layers in all. Native context is 1M tokens.
- **Small KV cache:** in FP8 serving, each global layer stores 576 bytes per token.
- **Engram memory:** 235B parameters are lookup tables keyed on short token sequences (n-grams). They sit in CPU host memory and stream to the GPU.
- **No full-size sweeps:** hyperparameters were tuned on small proxy models and transferred directly to full width.

The training engine and collective communication library were written from scratch in Rust and CUDA. The run used 2,304 Nvidia GB300 GPUs and 15.42 trillion tokens.

## Result

River reports 57% MFU, 97.7% rolling 24-hour goodput, and about 1.38M GPU-hours, or roughly $7.5M at an example $5.45 per hour. It also reports the lowest held-out code and scientific loss of any open model it tested. Loss is not a task benchmark, and the text we have shows no downstream scores.

The license is described as permissive, requiring only that downstream models keep "River" in their name. Minimum serving hardware and inference speed are not stated. This is also a base model, so don't expect chat behavior out of the box.

Before planning a deployment, read the license file on Hugging Face and watch for independent evals and serving-engine support.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency](https://river.ai/river-1-base) (Hacker News)
