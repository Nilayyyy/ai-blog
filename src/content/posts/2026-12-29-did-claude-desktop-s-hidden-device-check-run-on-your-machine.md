---
title: "Did Claude Desktop's hidden device check run on your machine?"
description: "A read-only Python script searches Claude Desktop's local records and logs for traces of Anthropic's hidden Umber Finch module."
pubDate: 2026-12-29
tags: ["claude-desktop", "privacy", "security", "electron", "anthropic", "ai-radar"]
kind: radar
sources: ["https://github.com/LayoutXML/Umber-Finch-check"]
canonical:
---

You can check your own machine for signs that Claude Desktop's hidden device check ran. A developer named Rokas has published a script that reads what the app left on disk, including how far the check got.

```diagram
{
  "type": "flow",
  "title": "How the script checks your machine",
  "caption": "A clean result isn't proof: records can be deleted, and testing is thin.",
  "steps": [
    {
      "label": "Run the script",
      "detail": "Python 3.9+, only reads local files, no network use."
    },
    {
      "label": "Look for start",
      "detail": "Module launch leaves a log line; logs can rotate."
    },
    {
      "label": "Check activation record",
      "detail": "Written only when the remote switch is on for your account."
    },
    {
      "label": "Check acceptance record",
      "detail": "Written only after the final request to the server succeeds."
    },
    {
      "label": "Read the verdict",
      "detail": "No trace, started, activated, or report accepted by server."
    }
  ]
}
```

## Situation
According to the project's README, LiteLoaderCC found an encrypted module called Umber Finch inside Claude Desktop in December 2026. Anthropic's servers could unlock it after sign-in, and it could then collect details about your computer.

An Anthropic engineer said it was a test on some accounts to catch account farms and resellers, that it didn't read chats, and that it has been turned off. Version 20.3155.2 removed it, as did 19.39161.8.

## Task
Having an affected version doesn't mean the check ran. The script tries to answer that second question from local evidence: no trace, started, activated, or report accepted by the server.

## Action
Affected builds shipped between 15 and 28 December, in the 19.28495.x, 19.39161.0 to .7, 19.56994.x, and 20.3155.0 to .1 series.

Rokas downloaded six main macOS versions and had Claude read the JavaScript in `app.asar`, without running the apps. The script uses what that turned up:

- **Start line:** launching the module logs `[umber-finch] worker forked`. Only one code path starts it, and that path stops early without a key from the server.
- **Three records:** the app saves small files in its data folder. `umber-finch.json` is written only when the remote switch is on for your account, and `umber-finch-3.json` only after the final request succeeds.
- **Remote switch:** the script also shows the last saved value of flag `4002574122` from a file called `fcache`. It gets overwritten, so it says nothing reliable about the past and doesn't affect the verdict.

The data folder is `~/Library/Application Support/Claude` on macOS and `~/.config/Claude` on Linux. On Windows it's `%LOCALAPPDATA%\Claude-Data` or `%APPDATA%\Claude`, depending on version.

It needs Python 3.9 or newer, only reads files, and doesn't use the network. Download it, read it, then run:

```
python3 umber_finch_check.py
```

## Result
Rokas found no trace on his own Mac. A few people report that the check did run on theirs, which he says he can't independently verify.

A clean result isn't proof. Logs rotate, records can be deleted, and the server doesn't always ask for the values kept in the later records. The script also can't tell you what was in a report.

Testing is thin: one Windows run, none on a real Linux machine, and some minor builds' code is unread. If you get a hit, open an issue with the output, strip your username from paths, and don't post the record files, which can contain keys and a hash of your account ID.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check r](https://github.com/LayoutXML/Umber-Finch-check) (Hacker News)
