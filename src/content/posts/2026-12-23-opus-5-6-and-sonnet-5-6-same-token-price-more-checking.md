---
title: "Opus 5.6 and Sonnet 5.6: same token price, more checking"
description: "Anthropic's two new models promise better coding and visual work, with stricter safeguards that can reroute some requests to an earlier model."
pubDate: 2026-12-23
tags: ["claude", "llm-releases", "coding-agents", "computer-use", "aws-bedrock", "ai-radar"]
kind: radar
sources: ["https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6", "https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/"]
canonical:
---

Anthropic gave two models 10 minutes to build a virtual computer that could run a Linux desktop in a browser tab. The company says Opus 5.5 reported that this wasn't enough time and didn't complete the task, while the new Opus 5.6 produced a working, if slow, one in three of five attempts.

```diagram
{
  "type": "compare",
  "title": "Opus 5.6: more checking, stronger results",
  "caption": "Anthropic's own tests. Sonnet 5.6 costs about 10% more at Claude Code defaults.",
  "before": {
    "heading": "Opus 5.5",
    "points": [
      "10-minute virtual computer build: not completed",
      "12-hour build: booted in two minutes",
      "Motor circuit simulation: never passed every check"
    ]
  },
  "after": {
    "heading": "Opus 5.6",
    "points": [
      "10-minute build: working, if slow, in 3/5 attempts",
      "12-hour build: booted in 35 seconds",
      "Motor circuit simulation: passed every check in 3/5"
    ]
  }
}
```

## Situation

Coding agents are being handed longer jobs: auditing codebases, tracing outages, reviewing pull requests. The longer the run, the more it matters whether the model reads the source material and checks its own work, and what that costs per finished task.

The previous pair here is Claude Opus 5.5 and Claude Sonnet 5.5. Anthropic has now released a 5.6 version of each.

## Task

The stated goal is much more capable models for coding, analysis and design, at the same prices as before (per token, in Sonnet's case).

The second goal is limiting misuse. Anthropic says it held back Opus 5.6's general release to strengthen some protections.

## Action

The claimed changes:

- **Opus 5.6:** reads sources more deeply, checks more of its work, and is better at vision and spatial tasks such as front-end work, dense charts and 3D modeling.
- **Sonnet 5.6:** follows a project's existing conventions, checks outputs before handing them back, and explains each change.
- **Together:** AWS describes a setup where Opus 5.6 (or Fable 5.2) leads and passes small jobs, like running tests or exploring a repo, to parallel Sonnet 5.6 instances.

Video is a neat case. Opus 5.6 is not an image or video model. It can make short explainers by writing code, so you can change a number or label and render again.

The part to read before switching is the safeguards. They cover biology, cybersecurity, cryptography and LLM pretraining (not everyday coding or machine learning). In most cases, certain requests get redirected to an earlier model. Anthropic calls the current settings conservative and admits they might block valuable work.

On Amazon Bedrock, both models work with the Messages, Invoke and Converse APIs, and batch inference is 50% cheaper than on-demand. Opus 5.6 also requires data retention there unless you're eligible for zero data retention.

## Result

All of these results come from Anthropic's own tests:

- With 12 hours, both Opus versions built the virtual computer. The 5.6 build booted in 35 seconds, against two minutes for 5.5.
- On a simulated circuit board that doubles as a motor, Opus 5.6 passed every check in three of five attempts. Opus 5.5 never did.
- Sonnet 5.6 costs around 10% more than its predecessor at default levels in Claude Code, because it pulls more tools into context. Anthropic says Low effort cuts cost and still beats Sonnet 5.5.

The text we have doesn't include benchmark scores, and it doesn't say how often the safeguards misfire. Try both on a few real tasks from your own repo, and track cost per task and any rerouted requests.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) (Anthropic)
- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS](https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/) (AWS Machine Learning)
