# An exact solution to the three-dimensional Ising model: the arithmetic construction

- Paper: [2612.31314](https://arxiv.org/abs/2612.31314v1)
- Authors: Jinzheng Li, Yuqi Li, Yidi Qi, Hao-Yu Sun
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.3147
- Topics: Statistical Mechanics, Condensed Matter

## Abstract

We give an exact solution for the dimensionless pressure of the three-dimensional Ising model with ferromagnetic nearest-neighbour interactions on the simple cubic lattice. The solution is valid at all positive temperatures and for arbitrary real uniform magnetic fields, including the critical point. In the isotropic case, we prove the uniqueness of the polynomials in our series representation of the pressure and use differential Galois theory to derive an explicit trace formula for each of their integer coefficients. In terms of these coefficients, we obtain exact expressions for the critical temperature, the spontaneous magnetization and the critical exponent of the specific heat. We have formally verified the main theorems in Lean 4.

## Summary (pipeline, original wording)

- **Problem:** We give an exact solution for the dimensionless pressure of the three-dimensional Ising model with ferromagnetic nearest-neighbour interactions on the simple cubic lattice.
- **Method:** The solution is valid at all positive temperatures and for arbitrary real uniform magnetic fields, including the critical point.
- **Key result:** We have formally verified the main theorems in Lean 4.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.695
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31314v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We give an exact solution for the dimensionless pressure of the three-dimensional Ising model with ferromagnetic nearest-neighbour interactions on the simple cubic lattice.; In the isotropic case, we prove the uniqueness of the polynomials in our series representation of the pressure and use differential Galois theory to derive an explicit trace formula for each of their integer coefficients; In terms of these coefficients, we obtain exact expressions for the critical temperature, the spontaneous magnetization and the critical exponent of the specific heat.; We have formally verified the main theorems in Lean 4.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
