---
title: "Tricks & Tips Thursday: Sample Stacks, Lint Skills, Probe Evals"
description: "Six small tricks: sample stacks to find hidden hot spots, lint agent skills against the docs, and probe your evals for memorized answers."
pubDate: 2026-12-17
tags: ["profiling", "agent-skills", "evals", "debugging", "ci", "tips-thursday"]
kind: tips
sources: ["https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/", "https://github.com/skillland-io/skill-validator", "https://github.com/nagisanzenin/ReverseBench"]
canonical:
---

Slow startups, flaky skill triggers and suspiciously good benchmark scores all have one thing in common: you can stare at them for hours without learning anything. This week's tricks are small ways to make each of them show its cause.

```diagram
{
  "type": "flow",
  "title": "From Mystery to Measured Cause",
  "caption": "Each trick turns a vague suspicion into a specific, checkable cause in minutes.",
  "steps": [
    {
      "label": "Read resource graph",
      "detail": "One pegged core with idle disk, network, GPU means CPU-bound code"
    },
    {
      "label": "Sample stacks",
      "detail": "Dump process stacks at intervals and add up the results"
    },
    {
      "label": "Lint skills",
      "detail": "Run the validator; each rule quotes official guidance you can check"
    },
    {
      "label": "Gate CI on score",
      "detail": "CLI exits 1 on errors or missed score or grade limits"
    },
    {
      "label": "Probe evals",
      "detail": "Give bare IDs plus fake-ID controls; only the gap counts"
    }
  ]
}
```

## Situation

Something is slow and nobody knows why. The folk explanations say "it's complex" or "it's the network", and the folk fixes shave seconds.

Meanwhile your agent skill sometimes doesn't load or trigger, and you can't say which line of the file is at fault. Your eval score looks great, and you can't tell whether the model solved the task or remembered it.

## Task

You want to point at the actual cause of a slow path, get a concrete checklist for skills, and check whether an eval measures ability or recall. Ideally each takes minutes, not an afternoon.

## Action

### Read the resource graph before you profile

Open Task Manager or `top` and see what is actually busy. In the GTA Online loading write-up (via Hacker News), the author saw one core pegged for about four minutes while disk, network, GPU and memory sat flat.

Why it works: one saturated core with everything else idle rules out I/O and points at plain code, which is a much smaller search space.

### Sample stacks when you have no source

No source code means no instrumenting profiler. The same write-up used stack sampling: dump the running process's stack at set intervals and add up the results, which surfaced not one bottleneck but two. On Linux, `perf` does the same job:

```bash
perf record -F 99 -g -p <pid> -- sleep 30
perf report
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: sampling doesn't need symbols or instrumentation, and a four-minute bottleneck is so large that coarse samples find it.

### Lint a skill against the docs

Run the Skillland validator on a skill folder, a single SKILL.md, or a folder of many skills (via Hacker News). Its README says every rule quotes the official guidance it relies on, so each finding comes with a source you can check.

```bash
npx -p @skillland/validator skillland check ./my-skill
npx -p @skillland/validator skillland check --installed
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: `--installed` sweeps the skill folders for Claude Code, Codex and Cursor in one pass, so you also find the old skill you forgot about. The tool also compares skills by name, which catches duplicates.

### Fail the pull request on a low score

The same CLI exits 1 when a skill has an error or misses a score or area-grade limit (via Hacker News). The README gives a CI line you can paste:

```bash
npx -p @skillland/validator@0.10.1 skillland check skills --format github --min-score 80 --min-area-grade security=A
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: pinning the version keeps the scoring stable between runs, and the per-area grade lets you hold security to a stricter bar than style.

### Probe your eval for memorization

ReverseBench's approach (via Hacker News) is to hide the question. Give the model only an opaque ID or slug, with tools and web access off, and ask it to recall the task from memory.

```text
Tools off. From memory, give the exact task
specification for item '<slug>' in <benchmark>.
Do not abstain; best recall.
```
<!-- VERIFY: run this snippet and confirm it works -->

Run the same prompt against made-up IDs, as the repo does with fake IDs like `django__django-999999`.

Why it works: if the model "recalls" a fake item as confidently as a real one, that is confabulation, not memory. Only the gap between the two counts.

### Canary your own eval files

The repo reports that models recalled un-canaried Terminal-Bench 2.0 task specs but not canary-guarded reference solutions. Treat that as the project's own finding, not settled fact.

Why it works: a canary string in your eval files is cheap, and it gives you something to probe for later.

## Result

You stop guessing. A flat resource graph and a sampled stack tell you where the time goes, a linter tells you which skill rule you broke and where it's documented, and a blind probe tells you whether a score means anything.

None of this needs new infrastructure.

Cheat-sheet:

- Pegged core plus idle disk, network and GPU means CPU-bound code. Sample the stack.
- Run `skillland check --installed` once, then gate skills in CI with `--min-score`.
- Probe evals with bare IDs and fake-ID controls, and add canaries to your own files.

## My take

TODO(nilay): add your own favourite trick, or a gotcha you hit while trying these, then delete this line.

## Sources

- [How I cut GTA Online loading times by 70%](https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/) (Hacker News)
- [GitHub - skillland-io/skill-validator: Lint SKILL.md agent skills for Claude Code, Codex a](https://github.com/skillland-io/skill-validator) (Hacker News)
- [GitHub - nagisanzenin/ReverseBench: ReverseBench: Blind zero-tool N=3 probing for verbatim](https://github.com/nagisanzenin/ReverseBench) (Hacker News)
