# Noncommutative curvature and phase structure: an exactly solvable quartic matrix model

- Paper: [2612.35490](https://arxiv.org/abs/2612.35490v1)
- Authors: Dragan Prekrat, Juraj Tekel
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #20 · Score: 0.3290
- Topics: Computational Methods, Plasma & Fusion, Statistical Mechanics

## Abstract

We isolate the effect of noncommutative curvature on the phase structure of the Grosse--Wulkenhaar model. Omitting the kinetic term gives a quartic Kontsevich model with the equidistant curvature spectrum of the truncated Heisenberg algebra. The angular integral then factorises at finite matrix size, and in the planar limit the squared eigenvalues form a Chern--Simons-type gas with a hard wall. For positive quartic coupling, including indefinite and negative-definite external matrices, the equilibrium is unique and symmetric; both phases and the planar free energy are given in closed form up to one elementary endpoint equation. The one-cut/two-cut boundary is an elementary function of the couplings, with a third-order transition all along its length. As the quartic coupling vanishes, the boundary ends at the upper edge of the curvature spectrum, at the mass scale suggested for the triple point of the full model. The continued negative-quartic saddle instead ends on a line with the planar exponents of pure two-dimensional gravity, which approaches the lower edge. The separation of the endpoints thus measures the width, rather than the mean, of the curvature spectrum. In between, a central core and a peripheral condensate produce at most four density maxima, without additional cuts. We also obtain the general solution of the constrained Stieltjes--Wigert saddle at arbitrary positive finite 't~Hooft coupling, together with its minimum-eigenvalue large-deviation rate. The exact line explains why the weak-curvature expansion fails at small quartic coupling, while a conformal resummation of the same series recovers the endpoint within $0.4\%$ at the eighth and higher orders tested, and independent full-matrix Monte Carlo simulations support the planar solution. The results provide a curvature-only benchmark for the relation between phase structure and renormalisation.

## Summary (pipeline, original wording)

- **Problem:** We isolate the effect of noncommutative curvature on the phase structure of the Grosse--Wulkenhaar model.
- **Method:** Omitting the kinetic term gives a quartic Kontsevich model with the equidistant curvature spectrum of the truncated Heisenberg algebra.
- **Key result:** The exact line explains why the weak-curvature expansion fails at small quartic coupling, while a conformal resummation of the same series recovers the endpoint within $0.4\%$ at the eighth and higher orders tested, and independent full-matrix Monte Carlo simulations support the planar solution.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** The exact line explains why the weak-curvature expansion fails at small quartic coupling, while a conformal resummation of the same series recovers the endpoint within $0.4\%$ at the eighth and higher orders tested, and independent full-matrix Monte Carlo simulations support the planar solution.
- **Datasets:** none
- **Equations (LaTeX):** $0.4\%$
- **Source:** https://arxiv.org/abs/2612.35490v1
- **Key numbers:**
  - 0.4 reported value — The exact line explains why the weak-curvature expansion fails at small quartic coupling, while a conformal resummation of the same series recovers the endpoint within $0.4\%$ at the eighth and higher (source: https://arxiv.org/abs/2612.35490v1)

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We isolate the effect of noncommutative curvature on the phase structure of the Grosse--Wulkenhaar model.; The angular integral then factorises at finite matrix size, and in the planar limit the squared eigenvalues form a Chern--Simons-type gas with a hard wall.; We also obtain the general solution of the constrained Stieltjes--Wigert saddle at arbitrary positive finite 't~Hooft coupling, together with its minimum-eigenvalue large-deviation rate.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
