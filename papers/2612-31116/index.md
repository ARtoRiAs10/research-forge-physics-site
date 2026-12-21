# Quantum repeater false heralds: high-loss channel impacts

- Paper: [2612.31116](https://arxiv.org/abs/2612.31116v1)
- Authors: Arash Ahmadi, Jasminder S. Sidhu, Patrick M. Ledingham, Markus Krutzik, Daniel K. L. Oi, Mustafa Gündoğan
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.2786
- Topics: Quantum Computing & Simulation

## Abstract

Heralding the arrival of photonic qubits at remote quantum memories is a crucial operation in many quantum repeater architectures. Here we investigate the largely overlooked impact of false arrival heralds in highly lossy channels. Falsely confirmed links with missing photons can propagate through successive nesting levels, leading to failed swaps and repeated link preparation. Together with the additional memory modes occupied by false heralds, this imposes more stringent requirements on quantum memories. For a four-link repeater with 32 dB loss per arm and a pair generation probability of 0.02 per trial, we find that a false herald probability of $10^{-3}$ reduces the detected rate by nearly five orders of magnitude, even with unlimited memory capacity and no retrieval decay. At fixed pair rate and false herald probability per trial, lower pair probabilities require higher pump repetition rates or more multiplexed channels, increasing false heralds and memory demand. Our findings highlight the advantages of near-deterministic entanglement sources and the importance of reliable arrival heralding in highly lossy channels.

## Summary (pipeline, original wording)

- **Problem:** Heralding the arrival of photonic qubits at remote quantum memories is a crucial operation in many quantum repeater architectures.
- **Method:** Here we investigate the largely overlooked impact of false arrival heralds in highly lossy channels.
- **Key result:** For a four-link repeater with 32 dB loss per arm and a pair generation probability of 0.02 per trial, we find that a false herald probability of $10^{-3}$ reduces the detected rate by nearly five orders of magnitude, even with unlimited memory capacity and no retrieval decay.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Falsely confirmed links with missing photons can propagate through successive nesting levels, leading to failed swaps and repeated link preparation.
- **Datasets:** none
- **Equations (LaTeX):** $10^{-3}$
- **Source:** https://arxiv.org/abs/2612.31116v1
- **Key numbers:**
  - 32 reported value — For a four-link repeater with 32 dB loss per arm and a pair generation probability of 0.02 per trial, we find that a false herald probability of $10^{-3}$ reduces the detected rate by nearly five orde (source: https://arxiv.org/abs/2612.31116v1)
  - 0.02 reported value — For a four-link repeater with 32 dB loss per arm and a pair generation probability of 0.02 per trial, we find that a false herald probability of $10^{-3}$ reduces the detected rate by nearly five orde (source: https://arxiv.org/abs/2612.31116v1)
  - 10 reported value — For a four-link repeater with 32 dB loss per arm and a pair generation probability of 0.02 per trial, we find that a false herald probability of $10^{-3}$ reduces the detected rate by nearly five orde (source: https://arxiv.org/abs/2612.31116v1)

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (quantum_circuit)
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (quantum_circuit)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we investigate the largely overlooked impact of false arrival heralds in highly lossy channels.; Together with the additional memory modes occupied by false heralds, this imposes more stringent requirements on quantum memories.; For a four-link repeater with 32 dB loss per arm and a pair generation probability of 0.02 per trial, we find that a false herald probability of $10^{-3}$ reduces the detected rate by nearly five orders of magnitude, eve
- Inputs: paper abstract and metadata; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
