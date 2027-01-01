# The Thermodynamic Wheel

- Paper: [2612.51112](https://arxiv.org/abs/2612.51112v1)
- Authors: Andrei Galiautdinov
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.3314
- Topics: Statistical Mechanics

## Abstract

We present a projective unification of equilibrium statistical thermodynamics based on Carlström's wheel algebra. For quantum systems with a finite, discrete energy spectrum, the physical manifold of canonical Gibbs states passes smoothly from positive to negative absolute temperatures across the infinite-temperature limit, where the real-valued temperature $T \in \mathbb{R}$ jumps discontinuously from $+\infty$ to $-\infty$. While switching to inverse temperature $β= 1/T$ removes this discontinuity, standard real arithmetic still leaves division by zero and indeterminate ratios such as $0/0$ and $\infty/\infty$ outside the algebraic formalism. Here we reformulate statistical thermodynamics on the real wheel $\mathbb{W}_{\mathbb{R}} = \mathbb{R} \cup \{\infty, \bot\}$, formed by taking the one-point (projective) compactification $S^{1} = \mathbb{R} \cup \{\infty\}$ of the real number line (``Bazarov's temperature circle,'' in the thermodynamical context) and adjoining an absorbing nullity element $\bot = 0/0$. In this structure, temperature and inverse temperature are involutive duals $β= /T$ and $T = /β$ (not to be confused with the usual multiplicative inverses $T^{-1}$ and $β^{-1}$) on a total algebra in which division is everywhere defined. The proposed formalism is illustrated on an interacting two-spin Ising dimer, and its algebraic limitations and extensions to complex temperatures are also discussed.

## Summary (pipeline, original wording)

- **Problem:** We present a projective unification of equilibrium statistical thermodynamics based on Carlström's wheel algebra.
- **Method:** We present a projective unification of equilibrium statistical thermodynamics based on Carlström's wheel algebra.
- **Key result:** While switching to inverse temperature $β= 1/T$ removes this discontinuity, standard real arithmetic still leaves division by zero and indeterminate ratios such as $0/0$ and $\infty/\infty$ outside the algebraic formalism.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** The proposed formalism is illustrated on an interacting two-spin Ising dimer, and its algebraic limitations and extensions to complex temperatures are also discussed.
- **Datasets:** MATH
- **Equations (LaTeX):** $T \in \mathbb{R}$; $+\infty$; $-\infty$
- **Source:** https://arxiv.org/abs/2612.51112v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (ising_mc)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present a projective unification of equilibrium statistical thermodynamics based on Carlström's wheel algebra.; While switching to inverse temperature $β= 1/T$ removes this discontinuity, standard real arithmetic still leaves division by zero and indeterminate ratios such as $0/0$ and $\infty/\infty$ outside the algebraic formalis; Here we reformulate statistical thermodynamics on the real wheel $\mathbb{W}_{\mathbb{R}} = \mathbb{R} \cup \{\infty, \bot\}$, formed by taking the one-point (projective) compactification $S^{1} = \mathbb{R} \cup \{\inft
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
