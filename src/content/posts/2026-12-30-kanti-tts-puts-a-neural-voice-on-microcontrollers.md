---
title: "Kanti TTS puts a neural voice on microcontrollers"
description: "Kanti Tiny runs neural text-to-speech on small chips, faster than real time on an ESP32-P4 and much slower on several others."
pubDate: 2026-12-30
tags: ["text-to-speech", "embedded", "microcontrollers", "edge-ai", "open-source", "ai-radar"]
kind: radar
sources: ["https://kantiai.com/"]
canonical:
---

On an ESP32-P4 board, Kanti Tiny needs 0.50 seconds of work for each second of speech, according to the project's site. That is a neural voice running twice as fast as playback on a microcontroller.

The Show HN post puts the model at 254KB, CPU-only and open source. <!-- VERIFY: 254KB size, CPU-only and open-source claims come from the HN title, not the fetched page; check what the 254KB covers and the repo license -->

```diagram
{
  "type": "stack",
  "title": "Which chips can run Kanti's voice",
  "caption": "Fitting on a chip differs from keeping up: repo code needs about 0.5 MB RAM.",
  "layers": [
    {
      "label": "ESP32-P4 with PSRAM",
      "detail": "Measured 0.50 seconds of work per second of speech"
    },
    {
      "label": "ESP32-S3 N16R8",
      "detail": "Estimated 0.56 to 0.97 seconds per speech second"
    },
    {
      "label": "Teensy 4.1, Pico 2",
      "detail": "Estimated slower than playback: 1.4 to 33 seconds"
    },
    {
      "label": "ESP32-C3",
      "detail": "Separate no-PSRAM build; one short sentence took 9.96 seconds"
    },
    {
      "label": "Original Pico, Uno R4",
      "detail": "Not enough RAM for the repo code"
    }
  ]
}
```

## Situation
If you wanted a device to talk, the usual choices were playing prerecorded clips, using an old-style synthesizer that sounds robotic, or sending text to a server and streaming audio back.

Clips can only say what you recorded. A server needs a network. Neural text-to-speech has generally lived on hardware with far more memory than a microcontroller offers.

## Task
Kanti's goal, as its site frames it, is neural speech for microcontrollers. That means fitting the model and its working memory on a small chip, then generating audio fast enough that the device doesn't sit there thinking before every sentence.

## Action
The project offers Kanti Tiny, with code in a repo and a board-by-board compatibility list. The main constraint is memory: the repo code needs about 0.5 MB of RAM. Don't read the 254KB headline as the total footprint. <!-- VERIFY: figure 254 not found in the source text -->

How it lands on different chips:

- **ESP32-P4 with PSRAM:** keeps up with speech, using two cores and the vector unit. Nico Cesar wrote that code and measured it on an Olimex ESP32-P4-PC, and all 50 test sentences matched the desktop build.
- **ESP32-S3:** there is a build path for boards with 8 MB or 2 MB of PSRAM. Without PSRAM, it fits if the tables are read from flash, but speed is unknown.
- **ESP32-C3:** uses a separate build that doesn't need PSRAM.
- **Too small:** the original Raspberry Pi Pico, ESP32-C6, ESP8266, nRF52840 DK and Arduino Uno R4 Minima don't have the RAM for the repo code.

Much of the testing checks that a chip produces the same output as the desktop build. That is useful for catching porting bugs. Several of those checks ran in emulators, and for chips such as the Pico 2 and Teensy 4.1 only the processor was emulated, not the whole board.

One catch if you watch the demos: the site says the ESP8266 film uses an earlier 16 kHz voice that isn't in the repo.

## Result
"Fits" and "keeps up" are different things. The project's figures, in seconds of work per second of speech (lower is better):

- **ESP32-P4:** 0.50, measured
- **ESP32-S3 N16R8:** 0.56 to 0.97, estimated
- **Teensy 4.1:** 1.4 to 7.2, estimated
- **Pico 2, Arm cores:** 7.9 to 33, estimated

On a real ESP32-C3, saying "Hello, I am Kanti." took 9.96 seconds to generate.

The page text we read gives no voice quality scores, so listen before you commit. If you have an ESP32-P4 or an S3 with PSRAM, try your own product's sentences and time them.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Kanti AI | Neural speech for microcontrollers](https://kantiai.com/) (Hacker News)
