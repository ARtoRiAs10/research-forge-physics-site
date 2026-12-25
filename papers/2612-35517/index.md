# QuanticsKS: A quantics tensor train algorithm for equilibrium and time-dependent density functional theory calculations

- Paper: [2612.35517](https://arxiv.org/abs/2612.35517v1)
- Authors: Luochen Kuang, Jiyu Chen
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #32 · Score: 0.3287
- Topics: Condensed Matter, Computational Methods, Statistical Mechanics

## Abstract

We develop QuanticsKS, an efficient algorithm solving the equilibrium and time-dependent Kohn--Sham equations for self-consistent density functional theory (DFT) calculations. QuanticsKS extends the application of quantics tensor trains and quantics tensor cross interpolation from the compression of correlation functions in lattice models to the adaptive learning of the efficient representation of Kohn--Sham orbitals and Hamiltonians. Our algorithm reduces orbital storage by more than a factor of 500 in a hydrogen chain with 100 atoms on a grid of over four million points and by a factor of $\sim$15 in monolayer graphene. The total-energy difference of monolayer graphene is below $10^{-5}$~eV per unit cell, and the estimated orbital infidelities relative to Octopus are of order $10^{-9}$. For the hydrogen chain on the finest grid, QuanticsKS reaches self-consistency in about one-third of the time required by the dense-grid solver and uses over 90\% less peak memory. We also simulate an $\mathrm{H}_2$ molecule under weak perturbations, obtaining a linear absorption spectrum with an error of order $10^{-6}$ compared to Octopus and reproducing its high-harmonic generation spectrum under strong driving. These results motivate extending QuanticsKS to larger supercells and combining the compressed Kohn--Sham orbitals with correlation functions to treat electron correlation beyond standard DFT in equilibrium and real time.

## Summary (pipeline, original wording)

- **Problem:** We develop QuanticsKS, an efficient algorithm solving the equilibrium and time-dependent Kohn--Sham equations for self-consistent density functional theory (DFT) calculations.
- **Method:** We develop QuanticsKS, an efficient algorithm solving the equilibrium and time-dependent Kohn--Sham equations for self-consistent density functional theory (DFT) calculations.
- **Key result:** Our algorithm reduces orbital storage by more than a factor of 500 in a hydrogen chain with 100 atoms on a grid of over four million points and by a factor of $\sim$15 in monolayer graphene.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\sim$; $10^{-5}$; $10^{-9}$
- **Source:** https://arxiv.org/abs/2612.35517v1
- **Key numbers:**
  - 500 reported value — Our algorithm reduces orbital storage by more than a factor of 500 in a hydrogen chain with 100 atoms on a grid of over four million points and by a factor of $\sim$15 in monolayer graphene. (source: https://arxiv.org/abs/2612.35517v1)
  - 100 reported value — Our algorithm reduces orbital storage by more than a factor of 500 in a hydrogen chain with 100 atoms on a grid of over four million points and by a factor of $\sim$15 in monolayer graphene. (source: https://arxiv.org/abs/2612.35517v1)
  - 15 reported value — Our algorithm reduces orbital storage by more than a factor of 500 in a hydrogen chain with 100 atoms on a grid of over four million points and by a factor of $\sim$15 in monolayer graphene. (source: https://arxiv.org/abs/2612.35517v1)
  - 10 reported value — The total-energy difference of monolayer graphene is below $10^{-5}$~eV per unit cell, and the estimated orbital infidelities relative to Octopus are of order $10^{-9}$. (source: https://arxiv.org/abs/2612.35517v1)
  - 10 reported value — The total-energy difference of monolayer graphene is below $10^{-5}$~eV per unit cell, and the estimated orbital infidelities relative to Octopus are of order $10^{-9}$. (source: https://arxiv.org/abs/2612.35517v1)
  - 90 reported value — For the hydrogen chain on the finest grid, QuanticsKS reaches self-consistency in about one-third of the time required by the dense-grid solver and uses over 90\% less peak memory. (source: https://arxiv.org/abs/2612.35517v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We develop QuanticsKS, an efficient algorithm solving the equilibrium and time-dependent Kohn--Sham equations for self-consistent density functional theory (DFT) calculations.; Our algorithm reduces orbital storage by more than a factor of 500 in a hydrogen chain with 100 atoms on a grid of over four million points and by a factor of $\sim$15 in monolayer graphene.; For the hydrogen chain on the finest grid, QuanticsKS reaches self-consistency in about one-third of the time required by the dense-grid solver and uses over 90\% less peak memory.; We also simulate an $\mathrm{H}_2$ molecule under weak perturbations, obtaining a linear absorption spectrum with an error of order $10^{-6}$ compared to Octopus and reproducing its high-harmonic generation spectrum unde
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
