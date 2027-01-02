---
title: "A tiny vision model that runs when FFmpeg decodes an MP4"
description: "DINO.mp4 builds a small vision model from H.264 instructions, so stock FFmpeg runs inference just by decoding the file."
pubDate: 2027-01-02
tags: ["h264", "ffmpeg", "computer-vision", "inference", "compilers", "ai-radar"]
kind: radar
sources: ["https://github.com/dimentary/dino-mp4"]
canonical:
---

There is a neural network in this MP4, and stock FFmpeg runs it by decoding the file. The author's project, DINO.mp4, does segmentation, relative depth and object tracking with a model built out of H.264 video instructions.

```diagram
{
  "type": "flow",
  "title": "How an MP4 runs a vision model",
  "caption": "Hardware decoders can differ: compare output hashes against software decoding first.",
  "steps": [
    {
      "label": "Model becomes video",
      "detail": "A precompiled model is built from H.264 video instructions."
    },
    {
      "label": "Stock FFmpeg decodes",
      "detail": "Decoding the file runs the network; no separate ML runtime."
    },
    {
      "label": "Blocks act as neurons",
      "detail": "Read two reference blocks, weight them, add offset, clip."
    },
    {
      "label": "Neurons chain together",
      "detail": "Intermediate values are stored in decoded pictures."
    },
    {
      "label": "Results emerge as pixels",
      "detail": "Segmentation, depth and tracking numbers must be byte-exact."
    }
  ]
}
```

## Situation
Running a vision model usually means bringing an ML runtime, and often a driver stack to match. Meanwhile, H.264 decoders are already nearly everywhere, and many machines have dedicated silicon for them.

A decoder is also a machine that follows instructions in a file: fetch these blocks, combine them this way, store the result. That is normally used to reconstruct cat videos, but the arithmetic doesn't know that.

## Task
Get a vision model to execute using only what an H.264 decoder already does. The decoder has to produce the model's numbers as pixels, and those bytes need to be exactly right.

## Action
The core trick: H.264 can read two blocks from reference pictures, multiply them by weights, add an offset and clip the result. That gives you a small neuron. Chain enough of them and you have a network, with intermediate values stored in decoded pictures.

What's in the repo, as the author describes it:

- One frozen backbone shared by segmentation, depth and tracking.
- A precompiled model, with photos resized to 224 × 112.
- A tracker that takes one outline on the first frame. In the wolf demo, the decoder learned 32 classifier weights, kept them in reference pictures and tracked the wolf for another 159 frames.

You need Python 3.10+ and FFmpeg (the author tested 8.0):

```
git clone https://github.com/dimentary/dino-mp4.git
cd dino-mp4
python3 run.py --out out/maps --png /path/to/photo.jpg
```

Don't play the raw MP4, since its intermediate pictures flash rapidly. Don't transcode it either, because that changes the program.

The work adds up. The full wolf run uses 259,441 coded pictures for 160 input frames.

## Result
Hardware decoding works in some setups. The author reports byte-identical photo outputs against CPU on tested AMD, Intel and NVIDIA hardware, using a larger "explicit" build. On an RTX 5090, all tasks took 2.98 s with NVDEC and 2.77 s on CPU, so don't assume a speedup.

Windows' generic D3D11VA path finished without errors and returned 300,241 wrong feature bytes out of 301,056.

The source reports no accuracy figures, and hardware decoding of the tracker is unverified. If you try it on a new device, compare output hashes against software decoding first.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [GitHub - dimentary/dino-mp4: A tiny vision model compiled to H.264. Stock FFmpeg runs segm](https://github.com/dimentary/dino-mp4) (Hacker News)
