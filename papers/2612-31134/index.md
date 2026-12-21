# Compression of 2D quantum circuits with belief propagation

- Paper: [2612.31134](https://arxiv.org/abs/2612.31134v1)
- Authors: Sean Casey, Niall F. Robertson
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.2850
- Topics: Quantum Computing & Simulation, Statistical Mechanics

## Abstract

Variational compression with matrix product operators (MPOs) is an established way to reduce depth in one-dimensional (1D) quantum circuits, but quasi-1D methods do not carry over at scale in two-dimensional (2D) circuits. To allow variational compression to take full advantage of the 2D connectivity in existing quantum hardware, we introduce a method that uses tensor network operators (TNOs) -- higher-dimensional generalisations of MPOs -- to create a general bridge from the existing 1D algorithms to 2D circuit compression. We use belief propagation (BP) to approximate the contractions and introduce a number of techniques to create a scalable algorithm for computing the relevant cost function and its gradient efficiently. These techniques are amalgamated into a single ``BP cost-and-gradient oracle'' that can be applied with a variety of optimisation algorithms developed and analysed in the 1D circuit compression literature. We demonstrate the algorithm by achieving significant compression of the time evolution of the Ising and XXZ models on a $10\times 10$ square grid.

## Summary (pipeline, original wording)

- **Problem:** Variational compression with matrix product operators (MPOs) is an established way to reduce depth in one-dimensional (1D) quantum circuits, but quasi-1D methods do not carry over at scale in two-dimensional (2D) circuits.
- **Method:** To allow variational compression to take full advantage of the 2D connectivity in existing quantum hardware, we introduce a method that uses tensor network operators (TNOs) -- higher-dimensional generalisations of MPOs -- to create a general bridge from the existing 1D algorithms to 2D circuit compression.
- **Key result:** Variational compression with matrix product operators (MPOs) is an established way to reduce depth in one-dimensional (1D) quantum circuits, but quasi-1D methods do not carry over at scale in two-dimensional (2D) circuits.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $10\times 10$
- **Source:** https://arxiv.org/abs/2612.31134v1
- **Key numbers:**
  - 10 reported value — We demonstrate the algorithm by achieving significant compression of the time evolution of the Ising and XXZ models on a $10\times 10$ square grid. (source: https://arxiv.org/abs/2612.31134v1)
  - 10 reported value — We demonstrate the algorithm by achieving significant compression of the time evolution of the Ising and XXZ models on a $10\times 10$ square grid. (source: https://arxiv.org/abs/2612.31134v1)

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To allow variational compression to take full advantage of the 2D connectivity in existing quantum hardware, we introduce a method that uses tensor network operators (TNOs) -- higher-dimensional generalisations of MPOs -; We use belief propagation (BP) to approximate the contractions and introduce a number of techniques to create a scalable algorithm for computing the relevant cost function and its gradient efficiently.; We demonstrate the algorithm by achieving significant compression of the time evolution of the Ising and XXZ models on a $10\times 10$ square grid.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
