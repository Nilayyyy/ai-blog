---
title: "Claude Conjectures: thousands of agents mining genomes for leads"
description: "Anthropic had teams of Claude agents scan public genomics data, producing tens of thousands of candidates and a catalog of several hundred curated conjectures."
pubDate: 2026-12-18
tags: ["agents", "anthropic", "science", "genomics", "workflows", "ai-radar"]
kind: radar
sources: ["https://www.anthropic.com/conjectures"]
canonical:
---

Anthropic says teams of Claude agents produced tens of thousands of candidate discoveries in biology in about two months, and its scientists noted they would normally be lucky to come up with a handful of comparably strong ideas in a year. The more useful part for developers is the pipeline: agents propose, other agents critique, and humans pick up what survives.

```diagram
{
  "type": "flow",
  "title": "How Claude agents turn genomes into leads",
  "caption": "Output: several hundred curated conjectures, still unconfirmed by experiment; preliminary lab evidence exists for four.",
  "steps": [
    {
      "label": "Mine public data",
      "detail": "Thousands of agents search genome and protein-structure data with high-level guidance"
    },
    {
      "label": "Critique and check",
      "detail": "Other agents critique leads, checking novelty and evidence in open literature"
    },
    {
      "label": "Reproduce and grade",
      "detail": "Another group reproduces the analysis; a further group grades importance"
    },
    {
      "label": "Post to forum",
      "detail": "Leads that pass go to a forum, often tagging specific scientists"
    },
    {
      "label": "Humans refine",
      "detail": "Scientists ask questions, suggest analyses, challenge reasoning, and refine conjectures"
    }
  ]
}
```

## Situation

Public genomics and protein-structure data is huge, and most of it has never been read closely by anyone. Finding something interesting in it usually means a researcher with a hunch, a specialist tool, and a lot of time.

Agent systems have mostly been shown on software tasks, where a test suite can say whether the work is right. Science is harder to check, because the answer often sits in a wet lab. That gap is what makes this release worth a look.

## Task

Anthropic's molecular biology team wanted to see whether agents could search public data for patterns that would, in the company's words, "change our understanding of biology or provide us with a lead for a new tool."

The harder goal was filtering. Tens of thousands of raw leads are useless unless something separates the promising ones from the noise, and a human can only read so many.

## Action

According to Anthropic, thousands of Claude agents ran across public genome and protein-structure data, usually with only high-level guidance. The agents organized themselves: some coordinated, others were pulled in briefly for specialist jobs. The methods included:

- **Custom analyses**, such as searching for repeat patterns in DNA or for signs of known DNA-binding enzymes.
- **Structure prediction models** that estimate how molecules fold and fit together.
- **mgdb**, the team's database of protein and DNA data, which lets agents look up billions of proteins and the DNA around them. A public version is available as a connector for Claude.
- **"Genome gazing"**: give Claude up to 64,000 letters of raw DNA and ask for noteworthy patterns without specialist software.
- **Structural homology search**: Claude developed an algorithm that the company says matches the accuracy of slow protein-shape comparison tools at nearly the speed of fast ones. It is released as open-source VIA-align.

The review loop is the part to study. When an agent finds a lead, other agents critique it, then check novelty and evidence by reading and citing open literature. Another group tries to reproduce the analysis, and a further group grades how important the lead would be if true. Leads that pass get posted to a forum the science team monitors, often with specific people tagged. Human scientists then ask for clarification, suggest analyses and challenge the reasoning.

Anthropic uses "conjecture" for a claim backed by strong evidence but not yet confirmed by experiment, refined by its human scientists.

## Result

The output is an open catalog of several hundred curated conjectures, plus a grant program of up to $100 million for researchers to test them. Anthropic says it has preliminary lab evidence for four, described in a technical paper released alongside the catalog.

What is not known: the catalog's claims are unconfirmed by experiment, and the "quality" judgment comes from Anthropic's own scientists. The source gives no hit rate for how many of the tens of thousands of candidates hold up. Many searches are also still running.

If you build agent pipelines, the critique, reproduce, grade, then escalate-to-human structure is worth copying. If you work near biology, try the mgdb connector or VIA-align.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Introducing Claude Conjectures](https://www.anthropic.com/conjectures) (Anthropic)
