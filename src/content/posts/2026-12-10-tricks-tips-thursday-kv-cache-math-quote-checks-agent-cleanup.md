---
title: "Tricks & Tips Thursday: KV Cache Math, Quote Checks, Agent Cleanup"
description: "Size local models with KV cache math, verify LLM quotes with string matching, and paste four sentences into AGENTS.md to stop agents leaving junk behind."
pubDate: 2026-12-10
tags: ["llm", "inference", "agents", "python", "git", "tips-thursday"]
kind: tips
sources: ["https://dev.to/sagar_sp/why-a-70b-q4km-model-overflows-an-80-gb-gpu-at-long-context-kv-cache-math-explained-36ce", "https://dev.to/paulneumanndev/making-an-llm-quote-its-sources-and-checking-the-quotes-in-20-lines-of-python-41fg", "https://dev.to/zeeland/your-coding-agent-leaves-trash-everywhere-4-sentences-in-agentsmd-fix-most-of-it-2ccl"]
canonical:
---

Most of the annoying surprises in AI work show up late: an out-of-memory error after the model "fit", a quote that was almost right, a disk full of abandoned worktrees. This week's tricks catch them early.

```diagram
{
  "type": "compare",
  "title": "Sizing GPUs: Naive vs Real Math",
  "caption": "Counting real bits and budgeting the KV cache separately catches overflows before the crash.",
  "before": {
    "heading": "Before",
    "points": [
      "Assume Q4_K_M is 4.0 bits per weight",
      "Estimate ~35.3 GB of weights for Llama 3.3 70B",
      "Ignore KV cache growth with long context",
      "Model \"fits\", then CUDA out of memory"
    ]
  },
  "after": {
    "heading": "After",
    "points": [
      "Use ~4.85 bpw: 39.86 GiB of weights",
      "Budget KV cache separately, scaling with context",
      "Total 81.06 GiB with overhead, caught before deploy",
      "FP8 or Q8_0 KV cache halves 128K from 40 to 20 GiB"
    ]
  }
}
```

## Situation

You size a GPU by multiplying parameters by bytes per weight, and the number looks comfortable. Then a long context window loads and the process dies with CUDA out of memory.

Meanwhile, an LLM summary contains a quotation that reads fine and is slightly wrong. And your coding agent finishes the task but leaves a temporary worktree, a `target/` directory and a debug server behind.

## Task

You want to size local deployments before they fail, catch altered or invented quotes automatically, and get agents to clean up after themselves without deleting things that matter.

## Action

### Count the real bits per weight

Q4_K_M is not 4.0 bits per weight. Via dev.to LLM, mixed-precision K-quants keep sensitive attention and output tensors at higher precision, so the effective figure is closer to ~4.85 bpw. For Llama 3.3 70B (70.6B parameters), the source computes 39.86 GiB of weights, not ~35.3 GB.

```
GiB = params * 1e9 * (bpw / 8) / 1024^3
70.6e9 * (4.85 / 8) / 1024^3 = 39.86 GiB
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: the naive estimate uses the wrong bit width and mixes decimal GB with the binary GiB that GPUs report.

### Budget the KV cache separately

Weights are static, but the KV cache grows linearly with context and batch size. Via dev.to LLM, for Llama 3.3 70B (80 layers, 8 KV heads, head dim 128, FP16 cache):

```
bytes/token = 2 * layers * kv_heads * head_dim * bytes_per_val
            = 2 * 80 * 8 * 128 * 2 = 327,680 (320 KiB)
128K tokens = 40.00 GiB at batch size 1
```
<!-- VERIFY: run this snippet and confirm it works -->

Add the 39.86 GiB of weights and about 1.20 GiB of runtime overhead and you get 81.06 GiB, which overflows an 80 GB card.

Why it works: the cache is a separate line item that scales with context, so you can compute it per token and multiply.

### Quantize the KV cache to halve it

If the cache is what overflows, shrink it. Via dev.to LLM, going from FP16 (2 bytes) to FP8 or Q8_0 (1 byte) per value cuts the dynamic context memory by 50%. In the formula above, that means `bytes_per_val = 1`, and the 128K cache drops from 40 GiB to 20 GiB. <!-- VERIFY: figure 40 not found in the source text -->

Why it works: the cache term is linear in bytes per value, so halving the precision halves the cost. Check your runtime's KV cache quantization setting and quality impact before relying on it. <!-- VERIFY: exact flag names for KV cache dtype in vLLM and llama.cpp; the source does not give them -->

### Check every quote with string matching

Via dev.to LLM, ask the model to copy quoted text character for character and to paraphrase without quotation marks if it cannot. Then verify anyway. The source's check pulls out quoted passages, lowercases them into words, and slides a window of the same length over the source text.

```python
verdict = ("ok" if best == 1.0
           else "ALTERED" if best >= 0.8
           else "NOT FOUND")
```
<!-- VERIFY: run this snippet and confirm it works -->

On the source's example, "the reserves cover all repairs" scores 0.89 and is flagged ALTERED, and an invented sentence scores 0.11. If anything is not "ok", regenerate or send it to a person.

Why it works: a prompt is a request, not a guarantee, and string matching gives the same answer every time at almost no cost. The short version skips ellipses, other quote styles and short scare quotes, so expect to extend it.

### Give agents a four-sentence cleanup rule

Via dev.to Git, one ~90-word rule in a global `AGENTS.md` or `CLAUDE.md` covers pre-commit hygiene, post-verification teardown, a worktree safety check and a list of what to preserve. The core of it:

```
Treat cleanup as the final step of development delivery.
Before committing, remove temporary code, debug entrypoints, and
generated files created for this task that are no longer needed.
[...]
Preserve the main workspace, shared Git storage, and resources
still in use.
```
<!-- VERIFY: run this snippet and confirm it works -->

Copy the full four sentences from the original post. The author's 32-run Codex test found that strict clean delivery rose from 50.0% to 87.5%. That is one author's test, on one model and macOS, so check it in your own setup.

Why it works: the rule names exact boundaries a model can't reliably guess, such as checking for unique changes, local data and runtime dependencies, because `git status` ignores `.gitignore`d files like local SQLite databases.

## Result

Your capacity plan includes the 128K cache before the deploy, not after the crash. Misquotes get caught by a check that costs milliseconds. Agents leave fewer stray worktrees and build directories behind.

The author reports overhead of about +4.1 seconds per task for the cleanup rule, which is small next to a forgotten multi-GiB worktree.

- **Sizing:** weights at ~4.85 bpw for Q4_K_M, plus `2 * layers * kv_heads * head_dim * bytes` per token, plus overhead. Use FP8 KV cache to halve the cache term.
- **Quotes:** require verbatim quotes, then match them against the source and flag anything below 1.0.
- **Agents:** paste the four-sentence cleanup rule into your global agent instructions and test it on your own tasks.

## My take

TODO(nilay): add your own favourite trick, or a gotcha you hit while trying these, then delete this line.

## Sources

- [Why a 70B Q4_K_M Model Overflows an 80 GB GPU at Long Context (KV Cache Math Explained)](https://dev.to/sagar_sp/why-a-70b-q4km-model-overflows-an-80-gb-gpu-at-long-context-kv-cache-math-explained-36ce) (dev.to LLM)
- [Making an LLM quote its sources, and checking the quotes in 20 lines of Python](https://dev.to/paulneumanndev/making-an-llm-quote-its-sources-and-checking-the-quotes-in-20-lines-of-python-41fg) (dev.to LLM)
- [Your Coding Agent Leaves Trash Everywhere. 4 Sentences in AGENTS.md Fix Most of It](https://dev.to/zeeland/your-coding-agent-leaves-trash-everywhere-4-sentences-in-agentsmd-fix-most-of-it-2ccl) (dev.to Git)
