---
title: "Did an LLM rediscover an NSA elliptic curve attack?"
description: "A blog post argues the NSA's new ECC warning is a rediscovery of a weakness it allegedly knew since 2015. It is speculation, not confirmed."
pubDate: 2026-12-05
tags: ["cryptography", "security", "nsa", "elliptic-curves", "llm", "ai-radar"]
kind: radar
sources: ["https://an.dywa.ng/ecc.html"]
canonical:
---

The most interesting claim in this post is not that the NSA found a flaw in elliptic curve cryptography. It is the author's suspicion that the flaw is old, and that LLMs reproducing it is what forced the agency to speak up. That is a theory built on circumstantial evidence, and the author presents it as a suspicion.

```diagram
{
  "type": "flow",
  "title": "The author's case for an old NSA ECC flaw",
  "caption": "All circumstantial: the post offers no direct evidence, and the attack itself is not described.",
  "steps": [
    {
      "label": "2015 algorithm list",
      "detail": "CNSA 1.0 demanded 192-bit curves; RSA kept 128 bits; P-256 vanished"
    },
    {
      "label": "Odd vendor advice",
      "detail": "NSA said skip ECC and wait for PQC, despite no quantum threat"
    },
    {
      "label": "Hybrid opposition",
      "detail": "NSA and GCHQ resisted ECC plus PQC hybrids at the IETF"
    },
    {
      "label": "LLMs reproduce results",
      "detail": "Author suspects LLMs rediscovering the flaw forced the announcement"
    },
    {
      "label": "Advisory points to CNSA 1.0",
      "detail": "Fallback algorithms seemingly were never hurt by this discovery"
    }
  ]
}
```

## Situation

The NSA announced "recent discoveries that impact the security of some cryptographic systems currently in use," specifically elliptic curve cryptography (ECC), according to the post. The post says this is separate from a "galactic quantum attack" on module lattice post-quantum cryptography (PQC) earlier in the week, and that it does not affect RSA. It also notes that Chrome is dropping P-256 certificates.

The practical worry is scale. The author points out that 256-bit curves, Curve25519 in particular, have long been the default in Chrome, Firefox, WireGuard, Signal and WhatsApp.

## Task

The question the post tries to answer: is this really a new discovery, or something the NSA already knew? And if it is old, what does that say about how much secrecy survives once language models can reproduce mathematical results?

The author is not analysing the attack itself. The post reads the NSA's past behaviour for clues.

## Action

The post lays out a case from several pieces of circumstantial evidence. None of it is proof.

- **The 2015 algorithm list.** CNSA 1.0, released in 2015, singled out elliptic curves as needing 192 bits of security, while RSA and modular exponentiation DH got a pass at 128 bits. The earlier Suite B list had P-256, which the author says "mysteriously vanished," and RSA was added back. The current advisory points to CNSA 1.0 algorithms as the fallback, which the author reads as: they were never hurt by this discovery.
- **The vendor guidance.** In 2015 the NSA told vendors still on RSA not to spend heavily moving to ECC and to wait for PQC, citing quantum progress. The author says this does not add up, since neither RSA nor ECC was quantum-breakable then, and DH and RSA were still allowed. The suggested explanation is a specific worry about elliptic curves.
- **Opposition to hybrids.** The NSA and GCHQ resisted hybrid ECC plus PQC schemes at the IETF, arguing they were complicated and less efficient. The author finds that weak, given how cheap ECC is next to PQC, and says one reading is that the agencies thought ECC was already weak.
- **The 384-bit question.** The author bets the NSA is confident the attack will not scale to 384-bit curves, since otherwise it could not be so sure the CNSA guidance holds. The post asks why Chrome only drops P-256 certificates rather than pushing CAs toward RSA.

The post also asserts that, as of November 2026, an LLM can produce every maths result humans have found. That is the author's belief, not a measured claim.

## Result

No results are reported in the sense of a published attack, benchmark or confirmation. The post does not describe the technique, its cost or the NSA's own account of how it was found. The central claim, that the NSA has known about an ECC weakness since 2015, is speculation by the author. The text mentions that this has been speculated about, but offers no direct evidence. The link between LLMs and the timing of the announcement is also an inference.

The author's own conclusion is that LLMs have changed "the calculus of secrecy," and that we may have to take the NSA's word on cryptanalysis, including the absence of results.

For developers, the actionable part is modest: read the NSA advisory and Chrome's announcement directly, and check where your stack depends on P-256 certificates or 256-bit curves.

## My take

TODO(nilay): add 2-4 sentences from your own experience or opinion, then delete this line.

## Sources

- [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html) (Hacker News)
