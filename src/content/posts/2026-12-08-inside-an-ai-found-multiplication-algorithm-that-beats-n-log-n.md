---
title: "Inside an AI-found multiplication algorithm that beats n log n"
description: "A walkthrough of how an AI-found sub-n-log-n multiplication algorithm works, and what it suggests about AI math and why such results turn out galactic."
pubDate: 2026-12-08
tags: ["ai-math", "algorithms", "multiplication", "fft", "research", "ai-radar"]
kind: radar
sources: ["https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html"]
canonical:
---

The AI-found multiplication algorithm keeps the classic FFT recipe intact and changes only one piece: how the FFT itself is computed. Most of the speedup comes from handling many small transforms at once, as a single k-dimensional Walsh transform.

That is the core of a long walkthrough by Vitalik Buterin, who uses the result to ask what AI-generated math actually looks like.

```diagram
{
  "type": "flow",
  "title": "How the new multiplication algorithm works",
  "caption": "The classic FFT recipe stays intact; only the FFT computation changes, and the algorithm is galactic.",
  "steps": [
    {
      "label": "Split into digits",
      "detail": "Break both integers into w digits in some base b."
    },
    {
      "label": "Rearrange into hyper-rectangle",
      "detail": "Place index x at (x mod p1, ..., x mod pk) over distinct primes."
    },
    {
      "label": "Run per-prime FFTs in parallel",
      "detail": "Small FFTs along each axis, via Rader's algorithm, give a full FFT."
    },
    {
      "label": "Swap in Walsh transform",
      "detail": "Aligned butterflies across k dimensions become one k-dimensional Walsh transform."
    },
    {
      "label": "Multiply and carry",
      "detail": "Multiply point by point, inverse-FFT, read off digits, apply carries."
    }
  ]
}
```

## Situation

The post opens with a list of recent algorithmic results it attributes to AI: sub-n-log-n integer multiplication, matrix multiplication in O(n^(9/4)), a disproof of the exponential time hypothesis, and a quantum quasi-polynomial attack on lattices. It also mentions reports of more cryptographic attacks on the way, including a rumored O(n^(1/3)) attack on elliptic curves.

Most, though not all, of these look "galactic": impressive asymptotics, but constant factors so large they do not matter at any practical size.

## Task

The author is not trying to extract value from this particular algorithm, which he calls galactic and already not optimal. The goal is to explain one result in detail so three questions become easier to think about:

- What is AI math like, and what kind of algorithms do the AIs produce?
- Where does the galacticness come from?
- Where might the ceilings be for future AI advances?

## Action

The starting point is the classic O(n * log(n)^(1+ε)) method, built on the FFT (or the number-theoretic transform). In outline:

- Split both integers into w digits in some base b.
- Pick a modulus m with w*(b-1)² < m.
- FFT the values, multiply point by point, inverse-FFT, then read off digits and apply carries.

The cost works out as FFTs of width n/log(n), depth about log(n), and modular multiplications costing log(n)^(1+ε).

The new algorithm keeps this structure and changes the FFT. Instead of a power-of-two width, it uses a width that is a product of distinct primes. Values are rearranged into a k-dimensional hyper-rectangle, with index x placed at (x mod p1, ..., x mod pk). A small FFT is run along each axis, and the result is a valid FFT of the whole. Because each prime can be used only once, the primes grow roughly with log(w). The per-axis FFTs use Rader's algorithm, and the paper also uses Bluestein's.

The key trick is to run the per-prime FFTs in parallel rather than one after another. Wherever butterflies line up across k dimensions, they are replaced by a k-dimensional Walsh transform. That transform is defined as arranging 2^k numbers in a hypercube and applying the √NOT matrix along one axis at a time.

The remaining problem is computing a huge batch of Walsh transforms slightly faster. The post tracks each partly transformed hypercube's "type" (the paper calls it a "frame") as a bitfield, and only same-type hypercubes can be added or subtracted. It then introduces a "shear" phase of additions and subtractions that swaps the positions of two values. The excerpt available stops there, so the final speedup mechanism is not covered here.

## Result

The source reports no benchmarks and no practical speedup. The author says outright that the algorithm is galactic, and the excerpt does not give the exact complexity or constant factors.

What the post does show is the flavor of the work: a familiar skeleton with one component swapped for a more elaborate, asymptotically better one. The wider claims, including the rumored elliptic-curve attack, are described as reports and rumors, not established results.

If you want to follow along, read the full post, then check the paper it cites for the shear and batching steps.

<!-- VERIFY: the excerpt cuts off mid-argument; confirm the final mechanism and exact complexity in the full post -->

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [What AI math is like: a look into the sub-n-log-n multiplication algorithm](https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html) (Hacker News)
