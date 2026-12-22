# Computational complexity of sample-based quantum diagonalization

- Paper: [2612.31330](https://arxiv.org/abs/2612.31330v1)
- Authors: Joel Rajakumar, Su-un Lee, Riccardo Molteni, Leo Zhou, Javier Robledo-Moreno, Kunal Sharma, Will Kirby, Abhinav Deshpande
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #32 · Score: 0.3129
- Topics: Computational Methods

## Abstract

Sample-based quantum diagonalization (SQD) methods estimate ground-state energies by classically diagonalizing a Hamiltonian in a subspace spanned by configurations sampled from a quantum computer. One such algorithm, sample-based Krylov quantum diagonalization (SKQD), admits a convergence guarantee under conditions similar to those for quantum phase estimation, with the additional requirement that the ground state be approximately sparse in a known product basis. This sparsity condition raises the question of whether such methods can outperform classical algorithms for approximating ground states. Here we construct a family of local Hamiltonians for which estimating the ground-state energy to a specified inverse-polynomial accuracy is at least as hard as integer factoring, and show that SKQD achieves that accuracy in polynomial time. More generally, we show that finding a polynomially sized set of configurations on which classical diagonalization certifies low energy is solvable by SKQD and complete for $\mathsf{FNP} \cap \mathsf{FBQP}$, the class of search problems solvable on a quantum computer and verifiable on a classical one. Thus SKQD achieves the full computational power of sample-based methods and can realize any instance of classically verifiable quantum advantage. These hard instances illustrate problem features that can lead to SKQD outperforming classical solvers. We characterize corresponding parameter regimes in which our improved convergence bounds guarantee inverse-polynomial accuracy for SKQD but only constant accuracy for a classical analogue of SKQD, the truncated power method.

## Summary (pipeline, original wording)

- **Problem:** More generally, we show that finding a polynomially sized set of configurations on which classical diagonalization certifies low energy is solvable by SKQD and complete for $\mathsf{FNP} \cap \mathsf{FBQP}$, the class of search problems solvable on a quantum computer and verifiable on a classical one.
- **Method:** More generally, we show that finding a polynomially sized set of configurations on which classical diagonalization certifies low energy is solvable by SKQD and complete for $\mathsf{FNP} \cap \mathsf{FBQP}$, the class of search problems solvable on a quantum computer and verifiable on a classical one.
- **Key result:** This sparsity condition raises the question of whether such methods can outperform classical algorithms for approximating ground states.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathsf{FNP} \cap \mathsf{FBQP}$
- **Source:** https://arxiv.org/abs/2612.31330v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Sample-based quantum diagonalization (SQD) methods estimate ground-state energies by classically diagonalizing a Hamiltonian in a subspace spanned by configurations sampled from a quantum computer.; Here we construct a family of local Hamiltonians for which estimating the ground-state energy to a specified inverse-polynomial accuracy is at least as hard as integer factoring, and show that SKQD achieves that accuracy; More generally, we show that finding a polynomially sized set of configurations on which classical diagonalization certifies low energy is solvable by SKQD and complete for $\mathsf{FNP} \cap \mathsf{FBQP}$, the class of; We characterize corresponding parameter regimes in which our improved convergence bounds guarantee inverse-polynomial accuracy for SKQD but only constant accuracy for a classical analogue of SKQD, the truncated power met
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
