# TimeLeap: Towards Real-Time Decoding of Atom Loss Using Revocable Belief Propagation

- Paper: [2612.41187](https://arxiv.org/abs/2612.41187v1)
- Authors: Ming Wang, Frank Mueller
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Atom loss in neutral-atom quantum computers introduces correlated errors. Loss is detected only at readout, potentially after a significant delay and without revealing when it occurred, complicating real-time quantum error correction. We present TimeLeap, a streaming belief-propagation (BP) decoder that handles atom loss on a fixed decoding graph. TimeLeap reuses messages across windows, stops when the commit region is consistent, and can revise the most recently committed round. On a 256-round bivariate bicycle (BB144) memory circuit under depolarizing noise, TimeLeap with a four-round window reduces failures by 34-52% and edge updates by 95-98% relative to the best conventional sliding window. To handle atom loss, TimeLeap shares error variables across candidate loss locations and enforces their mutual exclusivity, reducing failures by 68% on BB144 compared with raw hyperedges. On an NVIDIA RTX 5090, TimeLeap sustains a 3 ms syndrome period on both BB72 and BB144, with median end-to-end latencies below 18 ms. At a 1.25 ms period on BB144, committing up to four queued rounds at once reduces P99 latency by 52% relative to single-round commits.

## Summary (pipeline, original wording)

_No summary generated._
