# Boundary and gate dependence of the dephasing response in kicked Ising circuits

- Paper: [2612.31086](https://arxiv.org/abs/2612.31086v1)
- Authors: Longhui Shen, Fangzhou Jin
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.2759
- Topics: Computational Methods, Condensed Matter, Quantum Computing & Simulation, Statistical Mechanics

## Abstract

Weak dephasing can either enhance or suppress the staggered magnetization remaining after a kicked Ising quench. Here we determine what controls the sign of this linear response for a \Neel{} state on a square lattice subject to independent Pauli errors after each gate. After three kicks, the local response at any spin depends on at most 13 sites, so counting boundary and interior neighborhoods yields the exact lattice-size dependence of the spatial mean. When each transverse rotation is decomposed into two Hadamard gates flanking a phase rotation, the spatial mean reverses sign between open $8\times8$ and $10\times10$ lattices because dephasing between the Hadamards acts as an effective transverse fault and overwhelms two nearly canceling bulk sublattice contributions. Replacing that sequence with a direct transverse rotation restores a positive bulk response at the same rotation angles and total single-qubit error weight. To distinguish genuine sign reversals from numerical artifacts near a cancellation, we derive deterministic truncation bounds on the response derivatives during backward Pauli propagation. These bounds resolve the three-kick boundary crossover and, for a second parameter set, establish a positive dephasing response after five kicks on both 100- and 144-spin open lattices.

## Summary (pipeline, original wording)

- **Problem:** Weak dephasing can either enhance or suppress the staggered magnetization remaining after a kicked Ising quench.
- **Method:** Here we determine what controls the sign of this linear response for a \Neel{} state on a square lattice subject to independent Pauli errors after each gate.
- **Key result:** After three kicks, the local response at any spin depends on at most 13 sites, so counting boundary and interior neighborhoods yields the exact lattice-size dependence of the spatial mean.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Weak dephasing can either enhance or suppress the staggered magnetization remaining after a kicked Ising quench.
- **Datasets:** none
- **Equations (LaTeX):** $8\times8$; $10\times10$
- **Source:** https://arxiv.org/abs/2612.31086v1
- **Key numbers:**
  - 13 reported value — After three kicks, the local response at any spin depends on at most 13 sites, so counting boundary and interior neighborhoods yields the exact lattice-size dependence of the spatial mean. (source: https://arxiv.org/abs/2612.31086v1)
  - 10 reported value — When each transverse rotation is decomposed into two Hadamard gates flanking a phase rotation, the spatial mean reverses sign between open $8\times8$ and $10\times10$ lattices because dephasing betwee (source: https://arxiv.org/abs/2612.31086v1)
  - 100 reported value — These bounds resolve the three-kick boundary crossover and, for a second parameter set, establish a positive dephasing response after five kicks on both 100- and 144-spin open lattices. (source: https://arxiv.org/abs/2612.31086v1)
  - 144 reported value — These bounds resolve the three-kick boundary crossover and, for a second parameter set, establish a positive dephasing response after five kicks on both 100- and 144-spin open lattices. (source: https://arxiv.org/abs/2612.31086v1)

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we determine what controls the sign of this linear response for a \Neel{} state on a square lattice subject to independent Pauli errors after each gate.; To distinguish genuine sign reversals from numerical artifacts near a cancellation, we derive deterministic truncation bounds on the response derivatives during backward Pauli propagation.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
