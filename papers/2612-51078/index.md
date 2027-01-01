# Quantum Schur transform for the partition algebra

- Paper: [2612.51078](https://arxiv.org/abs/2612.51078v1)
- Authors: Dmitry Grinko, Maris Ozols
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #14 · Score: 0.3672
- Topics: Quantum Computing & Simulation

## Abstract

Schur-Weyl duality pairs the action of the unitary group on $n$ qudits with the permutations of the qudits, and the quantum Schur transform is the change of basis that separates them. This transform is a foundational primitive in quantum information and quantum algorithms. We study the analogous duality for the symmetric group $S_d$ that permutes the $d$ basis states of every qudit simultaneously, whose commutant on $(\mathbb{C}^d)^{\otimes n}$ is the image of the partition algebra $P_n(d)$. Our first result is a quantum Clebsch-Gordan transform that couples any irreducible representation of $S_d$ to its defining representation on $\mathbb{C}^d$. It labels multiplicities by removable cells of the input Young diagram and uses $\widetilde{O}(d^{3/2})$ gates. Our second result is the Schur transform for $S_d$ and $P_n(d)$, which maps a word of $n$ letters to a standard Young tableau, on which $S_d$ acts, and a vacillating tableau, on which $P_n(d)$ acts. A cascade of Clebsch-Gordan transforms implements it with $\widetilde{O}(nd^{3/2})$ gates, and for large alphabets a second circuit on compressed tableaux uses $\widetilde{O}(n^3)$ gates, where $\widetilde{O}$ hides polylogarithmic factors.

## Summary (pipeline, original wording)

- **Problem:** We study the analogous duality for the symmetric group $S_d$ that permutes the $d$ basis states of every qudit simultaneously, whose commutant on $(\mathbb{C}^d)^{\otimes n}$ is the image of the partition algebra $P_n(d)$.
- **Method:** This transform is a foundational primitive in quantum information and quantum algorithms.
- **Key result:** It labels multiplicities by removable cells of the input Young diagram and uses $\widetilde{O}(d^{3/2})$ gates.
- **Claimed novelty:** Our first result is a quantum Clebsch-Gordan transform that couples any irreducible representation of $S_d$ to its defining representation on $\mathbb{C}^d$.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $S_d$; $basis states of every qudit simultaneously, whose commutant on$; $is the image of the partition algebra$
- **Source:** https://arxiv.org/abs/2612.51078v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study the analogous duality for the symmetric group $S_d$ that permutes the $d$ basis states of every qudit simultaneously, whose commutant on $(\mathbb{C}^d)^{\otimes n}$ is the image of the partition algebra $P_n(d); Our first result is a quantum Clebsch-Gordan transform that couples any irreducible representation of $S_d$ to its defining representation on $\mathbb{C}^d$.; It labels multiplicities by removable cells of the input Young diagram and uses $\widetilde{O}(d^{3/2})$ gates.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
