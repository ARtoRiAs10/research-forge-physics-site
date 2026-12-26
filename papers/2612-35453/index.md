# Duality shapes Regge trajectories: Convexity and Nevanlinna-Pick positivity

- Paper: [2612.35453](https://arxiv.org/abs/2612.35453v1)
- Authors: Avik Banerjee, Debsubhra Chakraborty, Rick S. Gupta, Tejaswini Majumdar
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.3164
- Topics: Condensed Matter

## Abstract

We use the principle of duality to constrain the spectrum of higher-spin theories with meromorphic, crossing-symmetric amplitudes. In such theories, this principle states that an infinite sum over resonances exchanged in one channel must reproduce the poles of the crossed channel. We give duality a precise mathematical formulation by observing that taking multiple derivatives of the amplitude with respect to a Mandelstam variable yields a general Dirichlet series. We show that the boundary of convergence of this series traces the leading Regge trajectory. Together with unitarity, duality puts strong constraints on the shape of the leading Regge trajectory requiring it to be monotonic and convex; these properties imply the following bound for the masses of three successive spins: $M_J<M_{J+h}\leq 2 M_{J}- M_{J-h}$, where $h=1$ for planar amplitudes and $h=2$ for fully crossing-symmetric amplitudes. The fact that the general Dirichlet series yields an analytic function inside the region where it converges, naturally suggests analytic particle trajectories. Assuming further that these trajectories are not multi-sheeted, we derive a family of shifted Nevanlinna--Pick inequalities that jointly constrain the leading and daughter trajectories. We apply these bounds to the light-meson spectrum in QCD, and show that observed meson masses can be inferred to within a few percent of their true values. All the postdictions are consistent with the quoted experimental uncertainties. We further predict narrow mass ranges for higher-spin mesons that are yet to be observed.

## Summary (pipeline, original wording)

- **Problem:** We use the principle of duality to constrain the spectrum of higher-spin theories with meromorphic, crossing-symmetric amplitudes.
- **Method:** We show that the boundary of convergence of this series traces the leading Regge trajectory.
- **Key result:** Together with unitarity, duality puts strong constraints on the shape of the leading Regge trajectory requiring it to be monotonic and convex; these properties imply the following bound for the masses of three successive spins: $M_J<M_{J+h}\leq 2 M_{J}- M_{J-h}$, where $h=1$ for planar amplitudes and $h=2$ for fully crossing-symmetric amplitudes.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $M_J<M_{J+h}\leq 2 M_{J}- M_{J-h}$; $h=1$; $h=2$
- **Source:** https://arxiv.org/abs/2612.35453v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (ising_mc)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We use the principle of duality to constrain the spectrum of higher-spin theories with meromorphic, crossing-symmetric amplitudes.; We give duality a precise mathematical formulation by observing that taking multiple derivatives of the amplitude with respect to a Mandelstam variable yields a general Dirichlet series.; We show that the boundary of convergence of this series traces the leading Regge trajectory.; Assuming further that these trajectories are not multi-sheeted, we derive a family of shifted Nevanlinna--Pick inequalities that jointly constrain the leading and daughter trajectories.; We apply these bounds to the light-meson spectrum in QCD, and show that observed meson masses can be inferred to within a few percent of their true values.; We further predict narrow mass ranges for higher-spin mesons that are yet to be observed.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
