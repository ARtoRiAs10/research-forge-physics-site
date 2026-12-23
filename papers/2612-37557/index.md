# Complex-Plane Resonance Statistics Reveal Hidden Time-Reversal Symmetry Breaking in Open Chaotic Systems

- Paper: [2612.37557](https://arxiv.org/abs/2612.37557v1)
- Authors: Afshin Akhshani, Małgorzata Białous, Leszek Sirko
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3445
- Topics: Computational Methods, Physics-Informed ML, Condensed Matter

## Abstract

Resonances of open chaotic systems are the complex eigenvalues of a non-Hermitian effective Hamiltonian. Nevertheless, their spectral statistics are often analyzed using only the resonance positions along the real axis. We demonstrate that such a simplified approach can lead to erroneous conclusions about the time-reversal symmetry of a system. To this end, we experimentally and numerically investigate a quantum graphs wave simulator consisting of a microwave network with a circulator that breaks time-reversal ($\mathcal T$) invariance. We show that its real-axis spectral statistics can mimic those of an incorrect symmetry class. In the dissipationless limit, the spectral statistics of the closed network follow the Gaussian unitary ensemble (GUE), as expected for a system with broken $\mathcal T$ symmetry. However, this behavior changes when internal absorption is introduced and the network is opened. Although the breaking of $\mathcal T$ invariance is confirmed by the elastic enhancement factor, the spectral statistics, such as the nearest-neighbor spacing distribution, become close to that of the Gaussian orthogonal ensemble (GOE). We show that this apparent discrepancy is a manifestation of weak non-Hermiticity, for which no closed-form expression for the level-spacing statistics is available. To identify the correct symmetry class, we therefore compare the data with Monte Carlo ensembles of effective Hamiltonians belonging to classes A and AI$^{\dagger}$, corresponding to systems without and with $\mathcal T$ invariance, respectively. We focus on observables that cannot be reproduced by uncorrelated resonances. Our analysis assigns the measured resonances to class A and rules out class AI$^{\dagger}$. In particular, numerical spectra generated for systems of class A are never misidentified as class AI$^{\dagger}$.

## Summary (pipeline, original wording)

- **Problem:** However, this behavior changes when internal absorption is introduced and the network is opened.
- **Method:** We show that its real-axis spectral statistics can mimic those of an incorrect symmetry class.
- **Key result:** In particular, numerical spectra generated for systems of class A are never misidentified as class AI$^{\dagger}$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, this behavior changes when internal absorption is introduced and the network is opened.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathcal T$; $\mathcal T$; $\mathcal T$
- **Source:** https://arxiv.org/abs/2612.37557v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (ising_mc)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We demonstrate that such a simplified approach can lead to erroneous conclusions about the time-reversal symmetry of a system.; To this end, we experimentally and numerically investigate a quantum graphs wave simulator consisting of a microwave network with a circulator that breaks time-reversal ($\mathcal T$) invariance.; We show that its real-axis spectral statistics can mimic those of an incorrect symmetry class.; Although the breaking of $\mathcal T$ invariance is confirmed by the elastic enhancement factor, the spectral statistics, such as the nearest-neighbor spacing distribution, become close to that of the Gaussian orthogonal; We show that this apparent discrepancy is a manifestation of weak non-Hermiticity, for which no closed-form expression for the level-spacing statistics is available.; To identify the correct symmetry class, we therefore compare the data with Monte Carlo ensembles of effective Hamiltonians belonging to classes A and AI$^{\dagger}$, corresponding to systems without and with $\mathcal T$
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
