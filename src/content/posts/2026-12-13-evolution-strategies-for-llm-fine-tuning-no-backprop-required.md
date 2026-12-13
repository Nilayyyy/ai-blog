---
title: "Evolution strategies for LLM fine-tuning, no backprop required"
description: "A paper claims evolution strategies can fully fine-tune billion-parameter LLMs and beat RL on several axes, though the abstract gives no numbers."
pubDate: 2026-12-13
tags: ["fine-tuning", "evolution-strategies", "reinforcement-learning", "llm", "research", "ai-radar"]
kind: radar
sources: ["https://arxiv.org/abs/2509.24372"]
canonical:
---

The surprising part is not that someone tried evolution strategies (ES) on an LLM. It is that the authors say it works on all the parameters of billion-parameter models, with no dimensionality reduction, and that it beats established RL implementations on several axes. The paper is on arXiv, and its v3 landed in July 2026.

I only have the abstract to go on, so this post covers the claims and leaves out the details.

```diagram
{
  "type": "flow",
  "title": "How evolution strategies fine-tune an LLM",
  "caption": "Authors claim this gradient-free loop beats RL on stability, robustness, reward hacking and delayed rewards.",
  "steps": [
    {
      "label": "Perturb parameters",
      "detail": "Randomly change all of the model's billion-plus parameters"
    },
    {
      "label": "Score with reward",
      "detail": "Each perturbed model version gets a reward score"
    },
    {
      "label": "Keep what worked",
      "detail": "Move parameters toward perturbations that scored well"
    },
    {
      "label": "Repeat, no backprop",
      "detail": "Nothing is backpropagated through the reward"
    }
  ]
}
```

## Situation

Reinforcement learning is the default way to post-train LLMs for downstream tasks. The paper's own framing is that RL is the dominant fine-tuning paradigm and underpins many state-of-the-art models.

ES, by contrast, has been mostly ignored for this job. The abstract says the reason is a widespread belief that ES does not scale to modern model sizes. The search space is huge, and a method that works by trying random changes sounds like a poor fit for billions of weights.

## Task

The authors set out to test that belief directly. The question was whether ES can do full-parameter fine-tuning of an LLM at the billion-parameter scale, without shrinking the problem first.

A second goal sits behind the first. If ES works at that scale, is it merely workable, or does it fix problems that RL fine-tuning is known to have?

## Action

The abstract does not describe the algorithm in detail, so here is only the general idea. ES is a gradient-free family of methods. You perturb the model's parameters, score each perturbed version with a reward, and move the parameters toward the perturbations that scored well. Nothing is backpropagated through the reward.

What the paper says it did:

- Applied ES to full-parameter fine-tuning of LLMs at the billion-parameter scale.
- Did so without dimensionality reduction, meaning it did not restrict the search to a smaller subspace of the weights.
- Compared the result against established RL implementations.

The claimed advantages over RL, in the authors' words:

- Improved tolerance to long-horizon and delayed rewards.
- Robustness across diverse base LLMs.
- Reduced susceptibility to reward hacking.
- Improved training stability.

The authors go further than calling ES an alternative. They describe it as a "fundamentally different and powerful backpropagation-free post-training paradigm."

The abstract does not say which models, tasks or population sizes were used. It also does not say how the method keeps compute manageable at this scale. Those details are in the full paper, and they decide whether this is practical for you.

## Result

According to the authors, ES outperforms established RL implementations across the four axes above. The abstract gives no figures, benchmark names or model sizes beyond "billion-parameter," so I can't tell you how large the gaps are. These are the authors' claims, and the abstract alone doesn't show how broadly they hold.

Open questions I can't answer from the abstract: compute cost compared with RL, how results hold up on larger models, and whether independent groups reproduce them. The paper has been revised twice since September 2025, which is worth noting but says nothing about the outcome of any review.

If you fine-tune with RL and fight reward hacking or unstable runs, read the full paper's experimental setup and check whether the authors link code. The arXiv page lists code-finder tools, but I haven't confirmed that a repository exists.<!-- VERIFY: whether the paper links an official code repository -->

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning](https://arxiv.org/abs/2509.24372) (Hacker News)
