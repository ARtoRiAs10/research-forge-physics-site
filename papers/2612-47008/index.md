# Parallel Entanglement Buffering with Staged Purification for Quantum Networks

- Paper: [2612.47008](https://arxiv.org/abs/2612.47008v1)
- Authors: Tanay Kale, Robert J. Hayek, Joaquin Chung, Prem Kumar, Rajkumar Kettimuthu, Igor Kadota
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Entanglement buffering can reduce application waiting times, but stored pairs lose fidelity and cannot be consumed during purification. We develop the mGnB architecture, which organizes quantum memories into parallel buffers, and staged DEJMPS, which purifies background pairs and limits simultaneous purification of pairs stored for consumption. We also develop a circuit timing framework that derives entanglement demand from distributed circuit mappings, gate durations, and operation dependencies during distributed execution. Using SeQUeNCe, we evaluate twelve workload configurations derived from eight circuits. We show that, under fixed memory budgets, a single buffer can be faster without purification, whereas parallel buffers can reduce execution time when purification is frequent. For 4G3B at maximum purification attempt probabilities, staged DEJMPS reduces estimated circuit execution time by 15.8-30.8% relative to regular DEJMPS while maintaining comparable mean consumed-pair fidelity. It also meets 49.5% of performance targets derived from regular DEJMPS using fewer memories.

## Summary (pipeline, original wording)

_No summary generated._
