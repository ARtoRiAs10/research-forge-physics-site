# Matsubara modes of Kerr black holes: Bounce radii and convergence thresholds

- Paper: [2612.31043](https://arxiv.org/abs/2612.31043v1)
- Authors: Hayato Motohashi
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #21 · Score: 0.3034
- Topics: Computational Methods, Astrophysics, Statistical Mechanics

## Abstract

We study the convergence of Matsubara mode sums arising from the horizon decomposition of the radial Teukolsky Green's function in Kerr spacetime. We show that the convergence radius of the lower Matsubara sum at equal times and radii coincides with the bounce radius of the corresponding quasinormal modes (QNMs), under the assumption that the exponential growth rate of a horizon coefficient saturates an upper bound derived from a contour integral. Numerical calculations for $s=-2$ and $m=2$ support both this assumption and the resulting equality of the radii on the prolate and oblate branches studied here. When the source and observer both lie inside the bounce radius, the lower and upper Matsubara sums converge at nonnegative time differences below the QNM threshold, and the radial QNM sum converges above it. In Schwarzschild spacetime, the future bouncing singularity sets the convergence boundary of the lower Matsubara sum, extending convergence beyond the previously proposed light-cone boundary.

## Summary (pipeline, original wording)

- **Problem:** We study the convergence of Matsubara mode sums arising from the horizon decomposition of the radial Teukolsky Green's function in Kerr spacetime.
- **Method:** We show that the convergence radius of the lower Matsubara sum at equal times and radii coincides with the bounce radius of the corresponding quasinormal modes (QNMs), under the assumption that the exponential growth rate of a horizon coefficient saturates an upper bound derived from a contour integral.
- **Key result:** Numerical calculations for $s=-2$ and $m=2$ support both this assumption and the resulting equality of the radii on the prolate and oblate branches studied here.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** We show that the convergence radius of the lower Matsubara sum at equal times and radii coincides with the bounce radius of the corresponding quasinormal modes (QNMs), under the assumption that the exponential growth rate of a horizon coefficient saturates an upper bound derived from a contour integral.; Numerical calculations for $s=-2$ and $m=2$ support both this assumption and the resulting equality of the radii on the prolate and oblate branches studied here.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $s=-2$; $m=2$
- **Source:** https://arxiv.org/abs/2612.31043v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study the convergence of Matsubara mode sums arising from the horizon decomposition of the radial Teukolsky Green's function in Kerr spacetime.; We show that the convergence radius of the lower Matsubara sum at equal times and radii coincides with the bounce radius of the corresponding quasinormal modes (QNMs), under the assumption that the exponential growth rat
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
