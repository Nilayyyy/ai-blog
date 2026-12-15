---
title: "Why two LLM SDKs added 75 MB to a Go binary"
description: "A Go developer traced a 100 MB binary to the Anthropic and OpenAI SDKs: reflection in html/template defeated dead-code elimination, and init functions kept the rest."
pubDate: 2026-12-16
tags: ["go", "sdk", "binary-size", "openai", "anthropic", "ai-radar"]
kind: radar
sources: ["https://jo3-l.dev/posts/chonky-sdk/"]
canonical:
---

A Go developer found that a small project using LLM APIs compiled to over 100 MB, and 75 MB of that came from the Anthropic and OpenAI SDKs. The project made one basic call. The cause was not just big SDKs but two things that keep unused code alive in the linker.

The author's write-up is a good checklist for anyone shipping Go binaries that depend on generated API clients.

```diagram
{
  "type": "flow",
  "title": "Why unused SDK code stays in the binary",
  "caption": "Two linker-retention causes, not just big SDKs, bloated the Go binary past 100 MB.",
  "steps": [
    {
      "label": "Call one method",
      "detail": "Project makes one basic LLM API call, no streaming"
    },
    {
      "label": "Reflection keeps methods",
      "detail": "html/template reflection makes linker keep all exported methods"
    },
    {
      "label": "Init registers unions",
      "detail": "SDK init functions register union variants, so types stay referenced"
    },
    {
      "label": "Dead-code removal fails",
      "detail": "About 500 service methods linked; SDKs add 75 MB"
    },
    {
      "label": "Direct HTTP calls",
      "detail": "Author dropped the SDKs and called the APIs directly"
    }
  ]
}
```

## Situation

The author was building a small Go project that calls LLM APIs. They only needed basic requests: no streaming, nothing fancy. The compiled binary came out at over 100 MB, which surprised them.

Tracing it back, they found the Anthropic and OpenAI SDKs accounted for 75 MB. They also looked at the SDK repositories and say the Anthropic SDK requires 2 GB to build. They note that large parts of both libraries are generated from API specifications, and that AWS's Go SDKs are also fairly large but, in their experience, pull in far less for basic use.

## Task

The question was why Go's dead-code elimination (DCE) did not strip the unused parts. If the program calls one method, most of a few hundred thousand lines of SDK code should be unreachable and dropped at link time.

The author set out to find what was keeping it alive, and how much of the weight was avoidable.

## Action

The author found two separate causes.

- **Reflection in html/template.** The Go linker has a known limitation: if code calls `reflect.Value.MethodByName` with an argument that is not statically known, the linker conservatively keeps all exported methods. The project never used `reflect` directly, but it served a static site with the standard `html/template` package, which uses reflection heavily. Because `openai.Client` and `anthropic.Client` expose service types, the binary ended up linking about 500 service methods from the two SDKs while the code called one.
- **Union registration in init functions.** Some SDK types are unions that match one of several variants by a discriminator tag. The SDKs register those variants at package initialization, so the types are referenced at runtime even if never used. The author's example from the OpenAI SDK:

```go
func init() {
	apijson.RegisterUnion[AudioVoiceNewParams]("type",
		apijson.Discriminator[AudioVoiceNewParamsBodyAudioSample]("audio_sample"),
		apijson.Discriminator[AudioVoiceNewParamsBodyPrompt]("prompt"),
	)
}
```

The author does not put all the blame on the linker or the code generators. They argue that SDK maintainers should work around well-known issues, and say that when they pointed a model at the init-function problem, it proposed a reasonable fix quickly. That is the author's anecdote, not a tested result.

Their practical fix was to drop the SDKs and make direct HTTP calls.

## Result

The author reports these figures from their own project:

- Removing `html/template` temporarily cut the Anthropic SDK's contribution from 25 MB to 8 MB, and the OpenAI SDK's from 51 MB to 25 MB.
- With the SDKs replaced by direct HTTP calls, the author says the build became snappy again. They do not give a final binary size.

Not reported: whether either company has responded or changed its SDK, and whether the numbers hold for other projects. This is one project's measurements.

If you ship Go binaries with generated API clients, check what is inside them with a size-analysis tool, and see whether anything in your dependency tree uses reflection that defeats DCE.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB](https://jo3-l.dev/posts/chonky-sdk/) (Hacker News)
