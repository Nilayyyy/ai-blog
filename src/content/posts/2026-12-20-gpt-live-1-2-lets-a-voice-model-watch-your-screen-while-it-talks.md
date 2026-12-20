---
title: "GPT-Live-1.2 lets a voice model watch your screen while it talks"
description: "OpenAI's GPT-Live-1.2 adds full-duplex video to ChatGPT and the API, so one model can listen, speak and watch a camera or shared screen at once."
pubDate: 2026-12-20
tags: ["openai", "realtime", "voice-agents", "multimodal", "api", "ai-radar"]
kind: radar
sources: ["https://openai.com/index/introducing-gpt-live-1-2"]
canonical:
---

GPT-Live-1.2 doesn't wait for you to finish talking before it looks at what you're showing it. OpenAI says the model continuously processes speech and video frames while it decides when to speak, and that this is now available in the API, not just in ChatGPT.

For developers, the interesting part is the interaction pattern: an agent that can interrupt itself, be interrupted, and react to something on screen at the moment it happens.

```diagram
{
  "type": "flow",
  "title": "How GPT-Live-1.2 handles a live session",
  "caption": "The live model handles conversation and perception; heavier reasoning is delegated.",
  "steps": [
    {
      "label": "Stream speech and video",
      "detail": "Takes in speech plus frames from camera or shared phone screen"
    },
    {
      "label": "Process continuously",
      "detail": "Full-duplex model listens and watches without waiting for you to finish"
    },
    {
      "label": "Decide when to speak",
      "detail": "Model chooses its moment; it can interrupt itself or be interrupted"
    },
    {
      "label": "Delegate hard reasoning",
      "detail": "Heavier questions are handed to OpenAI's frontier models"
    },
    {
      "label": "Respond in the moment",
      "detail": "Guides or reacts to what's on screen as it happens"
    }
  ]
}
```

## Situation

Voice models have mostly worked in turns, even when they felt fast. You speak, the model answers, and anything visual usually means taking a photo or uploading a screenshot first.

OpenAI's earlier GPT-Live-1 introduced a full-duplex audio architecture, meaning the model could listen and speak at the same time. That handled the conversational feel of voice. It did not handle the common case where the thing you are asking about is in front of you: a form, a settings page, a half-built shelf.

## Task

The goal, as OpenAI frames it, was to extend that listen-while-speaking design to video, so the model can see as well. The use cases it names are step-by-step guidance, proactive feedback and translating written text, all of which depend on the model reacting to a live scene rather than a still image.

Alongside that, OpenAI wanted better intelligence and instruction following in the voice model itself.

## Action

According to OpenAI, GPT-Live-1.2 extends the full-duplex audio architecture to live video. During a voice conversation, the model continuously takes in speech plus video frames from a camera or a shared phone screen. At the same time, it decides when to talk and when to hand harder reasoning to OpenAI's frontier models.

That split is worth noting. The live model handles the conversation and perception; heavier reasoning is delegated.

The rollout, per the post:

- **ChatGPT:** GPT-Live-1.2 is the default voice model for Plus, Pro, Business and Enterprise, with live video and screen sharing on iOS and Android. It also powers voice in Codex and calls with your dot.
- **Free and Go plans:** these get GPT-Live-1.2 Quip, which OpenAI says is better than GPT-Live-1.1 on intelligence, audio perception and instruction following.
- **Voices:** 15 new voices in ChatGPT, for 41 across 11 languages.
- **API:** GPT-Live-1.2 is available, including full-duplex video, with 10 new voices bringing the API total to 40.
- **New parameter:** `speech_eagerness` controls how quickly the model responds. Higher values give faster back-and-forth; lower values leave users more room to pause and think.

OpenAI's own API examples are an agent that walks a customer through connecting cables on a new router, and a software agent that follows a user's shared screen to help them build a first dashboard.

On the product side, the camera is only active when the user turns on live video. In ChatGPT you start a voice conversation and tap the video icon, or open the + menu and choose "Share screen."

The post doesn't include code, request formats or pricing, so those details are in the API docs, not here.

## Result

OpenAI reports that GPT-Live-1.2 scored higher than or tied every other model it evaluated on 4 of 5 video benchmarks, and higher than every other model on 4 of 5 voice benchmarks. The post doesn't name the benchmarks or the competing models, and these are the company's own evaluations, so treat them as a claim to test rather than a ranking.

Also unreported: latency figures, how often the model speaks at the wrong moment, and what video input costs through the API. The proactive behavior, like commenting when your yoga form wavers, is shown only as an example scenario.

If you build voice agents, the thing to try is `speech_eagerness` on a screen-sharing flow, since interruption timing is likely where these agents feel right or annoying.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Introducing GPT-Live-1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2) (OpenAI)
