# Spectral chaos in discrete classical systems

- Paper: [2612.31305](https://arxiv.org/abs/2612.31305v1)
- Authors: Pavel Orlov, David X. Horvath, Katja Klobas, Tomaz Prosen, Bruno Bertini
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #43 · Score: 0.2795
- Topics: Computational Methods, Physics-Informed ML, Statistical Mechanics

## Abstract

The agreement between the spectral correlations of a dynamical system and those of an appropriate random-matrix ensemble is widely regarded as a hallmark of quantum chaos. Here we formulate and study an analogous notion for reversible, classical many-body dynamics with a finite discrete phase space. In this setting, the dynamics are represented by a permutation and its spectral statistics are equivalently encoded in the statistics of periodic orbits. We introduce random-permutation ensembles with and without time-reversal symmetry and derive their orbit statistics analytically using Weingarten calculus. We then consider spatially local permutation circuits. For a special class of systems, which we dub dual-permutation circuits, we establish an analytical connection with random permutations, with the temporal symmetry of the dynamics playing a central organising role. For more general permutation circuits, our numerical analysis shows that the orbit statistics approach the random-permutation predictions beyond a many-body Thouless time. Our results demonstrate that random-ensemble spectral universality can emerge entirely within local, reversible classical many-body dynamics and establish spectral chaos as a universal chaos quantifier in systems with discrete phase space.

## Summary (pipeline, original wording)

- **Problem:** The agreement between the spectral correlations of a dynamical system and those of an appropriate random-matrix ensemble is widely regarded as a hallmark of quantum chaos.
- **Method:** We introduce random-permutation ensembles with and without time-reversal symmetry and derive their orbit statistics analytically using Weingarten calculus.
- **Key result:** Our results demonstrate that random-ensemble spectral universality can emerge entirely within local, reversible classical many-body dynamics and establish spectral chaos as a universal chaos quantifier in systems with discrete phase space.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** In this setting, the dynamics are represented by a permutation and its spectral statistics are equivalently encoded in the statistics of periodic orbits.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31305v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we formulate and study an analogous notion for reversible, classical many-body dynamics with a finite discrete phase space.; In this setting, the dynamics are represented by a permutation and its spectral statistics are equivalently encoded in the statistics of periodic orbits.; We introduce random-permutation ensembles with and without time-reversal symmetry and derive their orbit statistics analytically using Weingarten calculus.; We then consider spatially local permutation circuits.; For a special class of systems, which we dub dual-permutation circuits, we establish an analytical connection with random permutations, with the temporal symmetry of the dynamics playing a central organising role.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
