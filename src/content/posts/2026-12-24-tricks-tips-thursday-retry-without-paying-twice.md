---
title: "Tricks & Tips Thursday: Retry Without Paying Twice"
description: "Five tricks for truncated JSON, made-up values, duplicate video render jobs and MoE models that are bigger than your RAM."
pubDate: 2026-12-24
tags: ["llm", "structured-outputs", "moe", "async-apis", "python", "tips-thursday"]
kind: tips
sources: ["https://dev.to/journal_ai/inferrax-hosts-95b-moe-models-in-23-gib-by-mapping-shards-read-only-1ol", "https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches", "https://dev.to/quickrouter/calling-seedance-25-happywan-4k-hdr-kling-30-via-one-async-video-api-without-double-billing-1j6e"]
canonical:
---

Your JSON stops halfway, your retry wrapper orders a second video render, and the model you want is bigger than your RAM. None of this is exotic, which is why it's annoying.

```diagram
{
  "type": "compare",
  "title": "Retrying without paying twice",
  "caption": "Failures become explicit, though you still have to handle them.",
  "before": {
    "heading": "Before",
    "points": [
      "Truncated JSON surfaces as a parse error",
      "Retry wrapper orders a second video render",
      "Wanted model is bigger than your RAM"
    ]
  },
  "after": {
    "heading": "After",
    "points": [
      "Check stop_reason before parsing; cap retries",
      "Mark intent, submit once, save ID, poll",
      "Memory-map MoE shards; cache only routed experts"
    ]
  }
}
```

## Situation
A lot of AI plumbing assumes the happy path: the response is complete, the request either worked or didn't, and the checkpoint fits in memory. Each assumption fails quietly, and you find out from a parse error, a bill or a swapping laptop.

## Task
You want to reject bad output before it spreads, pay for each expensive job once, and load only the weights you need.

## Action

### Check stop_reason before parsing
With Claude's structured outputs, parse JSON only when `stop_reason` is `end_turn` (via Hacker News, linking Claude's docs). For truncation, retry with a higher limit, and cap the attempts.

```python
for limit in (4000, 8000):
    resp = client.messages.create(**request, max_tokens=limit)
    if resp.stop_reason != "max_tokens":
        break
if resp.stop_reason != "end_turn":
    raise RuntimeError(resp.stop_reason)
text = next(b.text for b in resp.content if b.type == "text")
data = json.loads(text)
jsonschema.validate(instance=data, schema=schema)
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: refusals and cut-off responses might not match your schema, even though you asked for one.
<!-- VERIFY: editor's note suggests newer models may match schemas less reliably. The supplied source does not say that; it only notes that some causes differ on Claude 5.5 and earlier. -->

### Give missing values a way out
Keep a property required, but allow `null` if the input might not contain it (same docs).

```json
"due_date": {"anyOf": [{"type": "string"}, {"type": "null"}]}
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: the docs warn that Claude might otherwise make up a value, or skip an optional one that was there.

### Record the intent before you POST
Saving the `task_id` right after submission is the advice via dev.to AI. Go one step further and leave a marker before submitting, so a timeout can't lead to a resubmit on the next run.

```python
if STATE.exists():
    task_id = STATE.read_text().strip()
    if not task_id:
        raise RuntimeError("Outcome unknown: check the provider")
else:
    STATE.open("x").close()
    task_id = submit()  # one POST, no retry middleware
    STATE.write_text(task_id)
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: an empty file means "we may already be paying for this", so a person or a reconciliation step has to check. Use one state file per job.

### Poll the job, don't recreate it
Retry the status GET against the saved ID, with a deadline. The source's example polls every 5 seconds until `succeeded`, `failed`, `cancelled` or `expired`, then saves the video immediately because signed URLs expire.

Why it works: asking about an existing job is a different operation from ordering a new one. Running out of patience doesn't mean the render failed.

### Leave cold experts on disk
Inferrax memory-maps MoE shards read-only and keeps a capped cache of routed experts (via dev.to LLM). The project claims it serves a 95B model in 23 GiB, pinning 1.95% of experts per token. Check your checkpoint first:

```bash
inferrax inspect <checkpoint>
```
<!-- VERIFY: exact argument syntax for inferrax inspect -->

Why it works: a mixture-of-experts model routes each token to a few experts, so most weights can wait on the SSD. The reported 1.55x speedup over full-RAM MLX was measured on a 64 GiB M5 Max, so test your own machine.

## Result
Failures become explicit: an exception you can read, a job you can look up, a memory cap you chose. You still have to handle them, but you aren't discovering them from the invoice.

- **JSON:** check `stop_reason`, validate, cap retries, allow `null`.
- **Paid jobs:** mark, submit once, save the ID, poll.
- **Big MoE:** map read-only, cache routed experts, benchmark locally.

## My take

TODO(nilay): add your own favourite trick, or a gotcha you hit while trying these, then delete this line.

## Sources

- ["Inferrax hosts 95B MoE models in 23 GiB by mapping shards read-only"](https://dev.to/journal_ai/inferrax-hosts-95b-moe-models-in-23-gib-by-mapping-shards-read-only-1ol) (dev.to LLM)
- [Troubleshooting structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches) (Hacker News)
- [Calling Seedance 2.5, HappyWan 4K HDR & Kling 3.0 via One Async Video API (Without Double-](https://dev.to/quickrouter/calling-seedance-25-happywan-4k-hdr-kling-30-via-one-async-video-api-without-double-billing-1j6e) (dev.to AI)
