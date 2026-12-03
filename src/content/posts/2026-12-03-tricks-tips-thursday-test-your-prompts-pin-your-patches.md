---
title: "Tricks & Tips Thursday: Test Your Prompts, Pin Your Patches"
description: "Five small tricks: A/B your agent prompts, score against a plain baseline, pick tasks with headroom, pin patches, and filter buffers in Vim."
pubDate: 2026-12-03
tags: ["ai-agents", "evals", "llama-cpp", "vim", "amd", "tips-thursday"]
kind: tips
sources: ["https://xinyadu.github.io/blog/claude-code-sabotage.html", "http://themouseless.dev/vim/", "https://devnull.land/amd-specific-llama-cpp"]
canonical:
---

You change one sentence in an agent prompt and the run feels different, but you can't say how. Meanwhile your local model is slower than it should be and your editor still makes you copy-paste JSON into a browser tab.

```diagram
{
  "type": "compare",
  "title": "Judging Prompt Changes: Vibes vs Numbers",
  "caption": "The study ran 295 sessions; Claude Code took more turns under both framings.",
  "before": {
    "heading": "Before",
    "points": [
      "Prompt tweaks judged by vibes",
      "Only pass/fail checked, so behavior shifts get missed",
      "Tasks everyone passes hide quality differences",
      "One run per condition"
    ]
  },
  "after": {
    "heading": "After",
    "points": [
      "Each wording variant is its own file, run many times",
      "Turns and wall-clock time logged per session",
      "Every measure shown as a percentage of plain",
      "Saturated tasks dropped after running plain first"
    ]
  }
}
```

## Situation

Prompt tweaks get judged by vibes. Someone says the agent "seems more careful" and nobody has numbers.

Local inference has the same problem. Generic builds run fine on AMD cards, but not fast, and the fixes tend to arrive as sprawling forks. Small chores like reformatting a log file still send people to the mouse.

## Task

You want to measure what a wording change does, pick evals that can still show a difference, get faster local inference without adopting a maintenance burden, and stop leaving the keyboard for trivial text jobs.

## Action

### A/B the wording, not just the model

A recent study (via Hacker News) kept the task fixed and changed only what the agent was told: plain, "your code becomes training data for a new model", and that plus "no human will review the output". Keep each condition as its own file and run them all.

```
prompts/plain.txt
prompts/plain+training-data.txt
prompts/plain+training-data+no-review.txt
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: the authors report that Claude Code took more turns in both of their tasks, and the kernel runs took longer. That is a behavior shift you would miss if you only checked pass/fail. They call the mechanism an open question, and they ran 295 sessions, so one run per condition won't tell you much.

### Log cost next to quality

Record turns and wall-clock time for every session, not only whether it passed. In the study, the quality gap varied between runs, while the increase in execution cost was more consistent.

```
run_id,condition,turns,seconds,passed
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: cost metrics can show a framing effect even when the pass rate is noisy.

### Express everything as a percentage of plain

The study plots each measure as a percentage of the plain run, so 100 means no change and turns, seconds and scores share one axis.

```
relative = 100 * condition_value / plain_value
```

Why it works: a baseline column makes a 12% drift in turns and a 12% drift in latency directly comparable. <!-- VERIFY: figure 12% not found in the source text -->

### Screen for tasks with headroom

The authors' plain condition scored 1.00 on eight of nine Level 1 and 2 tasks, so they moved to harder Level 3 tasks and screened for ones where the score could still move. On the nanoGPT bug, every run found the same fix, and only the step count differed.

Why it works: a task everyone passes can't show a quality difference. Run the plain condition first and drop anything that saturates.

### Pin a small patch set instead of living on a fork

For AMD GPUs, one write-up (via Hacker News) recommends llama-cpp-rdna-boosts, a minimal set of patches applied against a pinned llama.cpp commit. If you don't want to build against ROCm yourself, the author used the prebuilt image:

```
podman pull ghcr.io/stew675/llama-cpp-rdna-boosts:server-rocm-10.1
```

The author reports generation going from 35 to 55 tokens/s and prefill from 700 to 1300 tokens/s on an R9700 over eGPU, running a Q6_K quant of a 27B model with MTP enabled. They add "YMMV", and so should you. Their post only shows part of the launch command, so check the repo for the server flags. <!-- VERIFY: figure 27B not found in the source text -->

Why it works: a small patch set on a pinned upstream commit leaves less to maintain than a full fork.

### Filter buffers through shell commands in Vim

Vim can run shell commands on your text (via Hacker News, which lists this among Vim's strengths). Two standard forms:

```
:%!jq .
:r !git rev-parse --short HEAD
```
<!-- VERIFY: run this snippet and confirm it works -->

The first replaces the whole buffer with `jq`'s pretty-printed version, which is handy for agent logs. The second inserts command output below the cursor. This assumes `jq` is installed.

Why it works: `!` sends lines through an external command and swaps in the result, so any CLI tool becomes an editing command.

## Result

Prompt changes become numbers you can compare against a baseline, and your evals can actually show a difference. Local AMD inference gets a faster path that stays close to upstream, and log cleanup becomes a few keystrokes.

- Run each prompt variant many times, log turns and seconds, and report them as a percentage of plain.
- Drop saturated tasks before comparing anything.
- Prefer small pinned patches or prebuilt images, and pipe text through `:%!cmd` instead of leaving the editor.

## My take

TODO(nilay): add your own favourite trick, or a gotcha you hit while trying these, then delete this line.

## Sources

- [Does Task Framing Change How Claude Code Works? A Preliminary Study](https://xinyadu.github.io/blog/claude-code-sabotage.html) (Hacker News)
- [Do You Write Code With Your Mouse?](http://themouseless.dev/vim/) (Hacker News)
- [AMD-specific fork of llama.cpp](https://devnull.land/amd-specific-llama-cpp) (Hacker News)
