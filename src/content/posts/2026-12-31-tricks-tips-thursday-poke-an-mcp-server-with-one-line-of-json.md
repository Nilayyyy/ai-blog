---
title: "Tricks & Tips Thursday: Poke an MCP server with one line of JSON"
description: "MCP dropped its handshake, so debugging got shorter. Plus fixes for expensive tools and agents that burn their turns exploring."
pubDate: 2026-12-31
tags: ["mcp", "agents", "python", "debugging", "tooling", "tips-thursday"]
kind: tips
sources: ["https://dev.to/harshavardhan_katkam/day-09-mcp-went-stateless-check-the-date-on-any-tutorial-you-follow-2jdj", "https://dev.to/harshavardhan_katkam/day-11-build-an-mcp-server-you-will-actually-keep-using-2kha", "https://dev.to/harshavardhan_katkam/day-10-anatomy-of-an-mcp-server-tools-resources-prompts-420o"]
canonical:
---

Testing an MCP tool shouldn't require booting an editor and hoping the model feels like calling it. These tricks shorten that loop, and stop your expensive tools from misbehaving once something does call them.

```diagram
{
  "type": "flow",
  "title": "From shell test to safer MCP tools",
  "caption": "A clean grep doesn't prove the design is free of session assumptions.",
  "steps": [
    {
      "label": "Poke from shell",
      "detail": "Test discovery without a client; keep server logs on stderr."
    },
    {
      "label": "Check stale advice",
      "detail": "Grep for things since renamed, removed or deprecated."
    },
    {
      "label": "Fail clearly",
      "detail": "Inside the expensive tool, name the missing key before model calls."
    },
    {
      "label": "Bound and unblock",
      "detail": "Clamp call budgets, thread slow work, restore changed globals."
    },
    {
      "label": "Offer a map",
      "detail": "Expose a capped symbol index as a resource hosts can attach."
    }
  ]
}
```

## Situation
The 2026-07-28 MCP revision removed the initialize handshake and sessions, so older tutorials may now be wrong. Meanwhile, agent tools have their own habits: failing vaguely, blocking the server, or leaving the model to rediscover a repository one file at a time.

## Task
You want to test a server from the shell, spot stale advice, and build tools that fail clearly, cost a bounded amount and don't waste context.

## Action

### Poke the server from your shell
On a server that speaks the new revision, `tools/list` can be the first thing you send (via dev.to LLM). The `sleep` keeps stdin open long enough for a reply. <!-- VERIFY: run against your SDK version; the sleep is a precaution in case EOF drops the response -->

```bash
(echo '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}'
 sleep 2) | python server.py
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: each request carries its protocol version and client capabilities, and both `_meta` keys are required. Keep your logs on stderr, because stdout is the transport.

### Grep for yesterday's MCP
Before trusting a tutorial or an old project, check it for things that have since been renamed, removed or deprecated (via dev.to LLM).

```bash
grep -rnE "FastMCP|Mcp-Session-Id|logging/setLevel|notifications/initialized" .
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: Python SDK v2 renamed `FastMCP` to `MCPServer`, and the protocol dropped the rest. A clean grep doesn't prove the design is free of session assumptions.

### Name the missing key
A server launched by an editor may not see your shell's variables, so check inside the expensive tool and say what's missing (via dev.to AI).

```python
if not os.environ.get("MODEL_API_KEY"):  # your provider's variable
    raise ValueError("MODEL_API_KEY is not set in the MCP server's environment")
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: you get an actionable error before any model call, while tools that need no key keep working.

### Clamp the model's budget
If an argument controls how many paid calls happen, make it required and clamp it (via dev.to AI).

```python
max_turns = max(1, min(max_turns, 20))
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: the model picks the number and you pay the bill. State the range in the docstring too, since that becomes the tool description.

### Move slow work off the loop, then clean up
A blocking call inside an `async def` tool stalls the whole server. Push it to a thread, and restore any global it changes (via dev.to AI).

```python
def rendered_map(root, max_turns):
    with MAPPING:  # a threading.Lock()
        previous = tools.SANDBOX
        try:
            return mapper.render(mapper.map_repo(root, max_turns=max_turns))
        finally:
            tools.set_sandbox(previous)
# inside the async tool:
return await asyncio.to_thread(rendered_map, pathlib.Path(root), max_turns)
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: the loop stays free, and a failed run can't leave the sandbox pointing at the wrong repo. The lock only serializes mapping runs, so other tools that read that global can still see the temporary value.

### Offer the index as a resource
One author's agent spent every turn listing, outlining and fetching symbols in `click`, and never opened the parser or types. A symbol index needs no model to build, so expose it as a resource, with a cap (via dev.to LLM).

```python
@mcp.resource("cartographer://index")
def index() -> str:
    return repository_outline()[:MAX_CHARS]  # your limit
```
<!-- VERIFY: run this snippet and confirm it works -->

Why it works: tools wait for the model to ask, while the host application can attach a resource before the model says anything. The author hasn't measured whether this produces better results, and `click`'s full index is 1,595 lines, so the cap matters.

## Result
You can test discovery without a client, and your costly tool has clearer failures and a spending limit. Your agent also has a shot at starting with a map, provided the host actually attaches it.

- **Debug:** send `_meta` with every request, and check tutorial dates.
- **Guard:** name missing keys, clamp budgets, thread slow work, restore state.
- **Context:** decide who should pull the trigger before making everything a tool.

## My take

TODO(nilay): add your own favourite trick, or a gotcha you hit while trying these, then delete this line.

## Sources

- [Day 09: MCP went stateless. Check the date on any tutorial you follow](https://dev.to/harshavardhan_katkam/day-09-mcp-went-stateless-check-the-date-on-any-tutorial-you-follow-2jdj) (dev.to LLM)
- [Day 11: Build an MCP server you will actually keep using](https://dev.to/harshavardhan_katkam/day-11-build-an-mcp-server-you-will-actually-keep-using-2kha) (dev.to AI)
- [Day 10: Anatomy of an MCP server: tools, resources, prompts](https://dev.to/harshavardhan_katkam/day-10-anatomy-of-an-mcp-server-tools-resources-prompts-420o) (dev.to LLM)
