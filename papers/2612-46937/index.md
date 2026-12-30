# Classical Verification of Quantum Sampling with Negligible Error

- Paper: [2612.46937](https://arxiv.org/abs/2612.46937v1)
- Authors: Kai-Min Chung, Alexandru Cojocaru, Yi Lee, Han-Hsuan Lin, Giulio Malavolta
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We propose an interactive protocol for verifying any quantum computation with a fully classical verifier and a single quantum prover. Most existing protocols only verify decision problems, where the correct output is a single deterministic bit. In contrast, our protocol verifies quantum sampling problems, where the task is to sample from the output distribution of a quantum computation, and achieves negligible soundness error, improving on the inverse-polynomial error of earlier work. The security guarantee, which assumes only the existence of quantum-secure trapdoor claw-free functions, is that the verifier's output is computationally indistinguishable from an ideal experiment that either rejects or runs the quantum computation honestly. At a technical level, we first present an information-theoretically secure construction in a model where the verifier only prepares and sends single qubits from a fixed finite set. The challenge here is to design a coherent error reduction procedure, which we achieve by combining measurement-based quantum computation with authenticated magic state distillation. We then show how to make the verifier fully classical by combining the above protocol with remote state preparation and computational self-testing. The main difficulty is that self-testing only guarantees each prepared qubit up to an inverse-polynomial error, so all preparations may fail at once with inverse-polynomial probability. To handle such correlated failures, we write each preparation as an ideal preparation plus a deviation, use the self-test to bound the terms with many deviations, and show that our distillation procedure removes the errors in the terms with few deviations.

## Summary (pipeline, original wording)

_No summary generated._
