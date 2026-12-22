---
title: "Claude 5.6 is out. Check what it will refuse before you switch"
description: "Anthropic released Sonnet 5.6 and Opus 5.6 at unchanged prices, amid a row over its plan to block LLM pretraining research."
pubDate: 2026-12-22
tags: ["claude", "anthropic", "model-releases", "coding", "ai-policy", "ai-radar"]
kind: radar
sources: ["https://simonwillison.net/2026/Dec/21/claude-5-6/"]
canonical:
---

A "MIT + NO CLAUDE" software license has apparently shown up in 11,000 repos, according to Simon Willison. It's a reaction to Anthropic's new limits on what its models may help with, which are hanging over yesterday's release of Claude Sonnet 5.6 and Opus 5.6.

```diagram
{
  "type": "flow",
  "title": "How Anthropic's pretraining block plays out",
  "caption": "The post reports no refusal testing, so the block's real scope is unknown.",
  "steps": [
    {
      "label": "Models improve at research",
      "detail": "They increasingly find algorithms yielding stronger models from equal compute."
    },
    {
      "label": "Pretraining research blocked",
      "detail": "Announced as starting with the next Opus model."
    },
    {
      "label": "Anthropic's models differ",
      "detail": "Its research models lack these limits; findings are guarded, tested."
    },
    {
      "label": "License pushback",
      "detail": "MITNC-1.0 grants permissive terms to everyone except Anthropic."
    },
    {
      "label": "Test before switching",
      "detail": "ML developers: run real repo tasks and note any refusals."
    }
  ]
}
```

## Situation

December has been busy. GPT-6.3 Astra and Gemini 4 Neon are already out, and Willison rates both as strong, so new Claude models have a lot to live up to.

Then Anthropic co-founder Sam McCandlish announced that "starting with our next Opus model, we'll block research on LLM pretraining." <!-- VERIFY: whether "our next Opus model" means Opus 5.6 itself, and whether the block also applies to Sonnet 5.6 -->

## Task

The release needs to move capability forward. The restriction has a different job: McCandlish says models are getting better at finding "compute multipliers," algorithms that get more powerful models out of the same compute, and Anthropic doesn't want Claude helping build dangerous ones without safeguards.

## Action

What shipped:

- Sonnet 5.6 and Opus 5.6, priced the same as their predecessors.
- A 2x usage limit and a free reset for subscribers over the holidays.
- Sonnet 5.6 as the model on Claude's free consumer tier.
- Five effort levels on both: low, medium, high, xhigh and max.

Willison tried Opus 5.6 on creative coding. At medium effort in the iPhone app, he asked it to research SFO's layout and animate the terminals standing up as a stomping mech with credible physics. It produced HTML and JavaScript, including a mode that shows the center of mass.

At max effort, a request for the most "AI-slop" video possible ran for 50 minutes. Claude had to generate everything in code and can't listen to its own audio. Willison caught it rendering the sound as an image so it could check levels by looking.

Now the catch. McCandlish says Anthropic's own research models don't have the pretraining limits, and that the company guards and tests what they find. Willison reads the policy as being about recursive self-improvement (models helping build better models). He also finds it hard not to see it as Anthropic pulling up the ladder so outside researchers can't catch up.

The MITNC-1.0 license is the sharper response. It offers permissive terms to everyone except Anthropic, which makes it source-available and not open source.

## Result

Willison says both models appear to be major upgrades. Anthropic's self-reported benchmarks put them ahead of the competition, but the post gives no figures. His tests are demos, not a coding evaluation.

It also reports no refusal testing. We don't know where "LLM pretraining research" ends, or whether everyday work such as fixing a data loader or tuning a training loop gets caught.

If you do ML work, run a few real tasks from your own repo through both models before switching, and note anything they decline.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you](https://simonwillison.net/2026/Dec/21/claude-5-6/) (Simon Willison)
