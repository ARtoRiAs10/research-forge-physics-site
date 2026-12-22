# Error-bounded adaptive quantum simulation of open quantum dynamics

- Paper: [2612.35373](https://arxiv.org/abs/2612.35373v1)
- Authors: Teng Ma, Shintaro Ae, Alexander Yosifov, Jinzhao Sun
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.2997
- Topics: Quantum Computing & Simulation, Computational Methods

## Abstract

In open-system simulations, local errors can relax or accumulate. So to what extent can a fixed local tolerance give long-time accuracy? Here, we establish a time-uniform error bound for variational simulation of open-system dynamics. We further identify how the decay rates and non-orthogonality of Liouvillian modes determine this bound, and give conditions under which it extends to the full state. To exploit this result algorithmically, we use orthogonal matching pursuit to select Pauli rotations from the residual (the mismatch between the circuit's motion and the master equation) with only one joint refit per addition. The error rate and curvature capture the linear and quadratic contributions used to propose the time step. A quadratic interpolation between successive circuit outputs provides a check of the residual throughout each step. For a time-independent Liouvillian with a bounded propagator and trajectories starting from the same state, a fixed tolerance on the continuous residual bounds the long-time error in decaying modes uniformly in time, even when errors initially grow. We test our algorithm by simulating excitation energy transfer in the Fenna-Matthews-Olson complex. At matched step counts, adaptive time stepping substantially reduces the global error relative to fixed time stepping in both the doubled-register and mixed-state encodings.

## Summary (pipeline, original wording)

- **Problem:** In open-system simulations, local errors can relax or accumulate.
- **Method:** So to what extent can a fixed local tolerance give long-time accuracy?
- **Key result:** At matched step counts, adaptive time stepping substantially reduces the global error relative to fixed time stepping in both the doubled-register and mixed-state encodings.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35373v1

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (quantum_circuit); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (quantum_circuit)
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Here, we establish a time-uniform error bound for variational simulation of open-system dynamics.; We further identify how the decay rates and non-orthogonality of Liouvillian modes determine this bound, and give conditions under which it extends to the full state.; To exploit this result algorithmically, we use orthogonal matching pursuit to select Pauli rotations from the residual (the mismatch between the circuit's motion and the master equation) with only one joint refit per add; The error rate and curvature capture the linear and quadratic contributions used to propose the time step.; A quadratic interpolation between successive circuit outputs provides a check of the residual throughout each step.; We test our algorithm by simulating excitation energy transfer in the Fenna-Matthews-Olson complex.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
