# An Exponential Lower Bound for Parity in $\mathsf{QAC}^0$

- Paper: [2612.35356](https://arxiv.org/abs/2612.35356v1)
- Authors: Fernando Granha Jeronimo
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #21 · Score: 0.3258
- Topics: Quantum Computing & Simulation

## Abstract

We prove an exponential lower bound for parity against constant-depth quantum circuits. For every fixed depth $d$, computing the parity of $n$ bits with constant advantage on uniformly random inputs requires $\exp(Ω(n^{α_d}))$ unbounded-arity Toffoli gates, for some $α_d > 0$. The circuit may use an arbitrarily large (input-independent) quantum advice state, possibly mixed and entangled. More generally, we establish a quantum analogue of the Linial--Mansour--Nisan theorem, showing that the Fourier and Pauli spectra of single-output circuits concentrate at degree polylogarithmic in the number of gates.

## Summary (pipeline, original wording)

- **Problem:** We prove an exponential lower bound for parity against constant-depth quantum circuits.
- **Method:** For every fixed depth $d$, computing the parity of $n$ bits with constant advantage on uniformly random inputs requires $\exp(Ω(n^{α_d}))$ unbounded-arity Toffoli gates, for some $α_d > 0$.
- **Key result:** For every fixed depth $d$, computing the parity of $n$ bits with constant advantage on uniformly random inputs requires $\exp(Ω(n^{α_d}))$ unbounded-arity Toffoli gates, for some $α_d > 0$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.66
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $, computing the parity of$; $bits with constant advantage on uniformly random inputs requires$; $unbounded-arity Toffoli gates, for some$
- **Source:** https://arxiv.org/abs/2612.35356v1

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (quantum_circuit); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (quantum_circuit)
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We prove an exponential lower bound for parity against constant-depth quantum circuits.; More generally, we establish a quantum analogue of the Linial--Mansour--Nisan theorem, showing that the Fourier and Pauli spectra of single-output circuits concentrate at degree polylogarithmic in the number of gates.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
