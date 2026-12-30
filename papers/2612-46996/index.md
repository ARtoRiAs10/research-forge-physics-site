# Quantum Networks in Time

- Paper: [2612.46996](https://arxiv.org/abs/2612.46996v1)
- Authors: Sudip Chakrabarty, Amit Kundu
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #16 · Score: 0.3391
- Topics: Quantum Computing & Simulation

## Abstract

Quantum theory predicts correlations that no classical model can explain, both between distant particles and between measurements on one particle at different times. For distant particles, network nonlocality has shown that such correlations become far more constraining when independent sources are connected through joint measurements. For measurements in time, no comparable network picture exists. Here we introduce networks whose links run through time. Independent particles are measured once, stored, and later measured together, so that each particle carries information from the first measurement to the second. We show that the correlations of these temporal networks are determined by Jordan products of observables and states. Biased outcomes of the first measurements act as classical messages sent forward in time. When the outcomes are unbiased, temporal qubit links reproduce exactly the correlators of maximally entangled pairs, so that for qubits time by itself offers nothing beyond space. Assuming only the dimension of the stored particles and the independence of the devices, and without assuming noninvasive measurements, temporal networks certify that the stored particles held information in states that no classical memory of the same dimension can imitate. For two-level memories read with one fixed joint measurement, the standard star-network witness sees the quantum memories only in pairs, whereas the full statistics count them exactly. In small stars, a suitable fixed measurement reveals every qubit memory at any nonzero visibility of the links. Explicit bounds for biased, drifting and leaking devices make the certificates directly testable. Networks in time thus offer a natural way to certify that stored particles carry quantum information.

## Summary (pipeline, original wording)

- **Problem:** Quantum theory predicts correlations that no classical model can explain, both between distant particles and between measurements on one particle at different times.
- **Method:** Here we introduce networks whose links run through time.
- **Key result:** Networks in time thus offer a natural way to certify that stored particles carry quantum information.
- **Claimed novelty:** Independent particles are measured once, stored, and later measured together, so that each particle carries information from the first measurement to the second.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.46996v1

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (quantum_circuit); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (quantum_circuit)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we introduce networks whose links run through time.; Independent particles are measured once, stored, and later measured together, so that each particle carries information from the first measurement to the second.; We show that the correlations of these temporal networks are determined by Jordan products of observables and states.; Biased outcomes of the first measurements act as classical messages sent forward in time.; When the outcomes are unbiased, temporal qubit links reproduce exactly the correlators of maximally entangled pairs, so that for qubits time by itself offers nothing beyond space.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
