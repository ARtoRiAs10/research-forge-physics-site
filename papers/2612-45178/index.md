# Decoding high-rate quantum LDPC codes by Pauli-frame adjudication

- Paper: [2612.45178](https://arxiv.org/abs/2612.45178v1)
- Authors: Yuguo Shao, Zimu Li, Zhengyi Han, Zi-Wen Liu
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Quantum low-density parity-check (qLDPC) codes promise scalable, low-overhead quantum memories, yet fast and accurate decoding remains a key bottleneck. In multi-round decoding, a significant source of logical errors is the difficulty of identifying the correct logical class among available candidates. Here we introduce Pauli-frame adjudication, a general spacetime scheme for boosting decoding accuracy under circuit-level noise. Rather than requiring a more accurate underlying decoder, it refines candidate error configurations in the Pauli frame, both within and across logical classes, before comparing their costs. Combined with lightweight tiered belief propagation (BP), it yields a single training-free decoder that lowers the circuit-level logical error rate on the bivariate bicycle $[\![144,12,12]\!]$ code by up to $40\times$ relative to Relay-BP, reaching $8.7\times10^{-10}$ per cycle at $p=0.1\%$ (0.76 ms one-shot). For recent ultrahigh-rate codes, this decoder reaches $7.9\times10^{-10}$ per cycle on the Mitten $[\![300,60,14]\!]$ code ($p=0.2\%$, 3.6 ms one-shot), a factor of $39$ below the rate reported for the telescoping decoder with integer programming, and $1.0\times10^{-10}$ logical errors per logical qubit per round on the Kasai $[\![1152,580]\!]$ code under phenomenological noise ($p=1.5\%$, 0.73 ms one-shot), below the recently reported neural triage rate.

## Summary (pipeline, original wording)

_No summary generated._
