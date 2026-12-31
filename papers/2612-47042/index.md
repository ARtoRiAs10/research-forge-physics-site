# Universal Exact Unitary Synthesis with Programmable Multi-Qubit Gates

- Paper: [2612.47042](https://arxiv.org/abs/2612.47042v1)
- Authors: Taiqi Zhou, Chen Huang, Zhiding Liang
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #47 · Score: 0.3274
- Topics: Computational Methods, Quantum Computing & Simulation

## Abstract

With single-qubit gates and two-qubit controlled gates, exact three-qubit synthesis without ancillas requires at least 11 entangling steps in the worst case. We show that eight entangling steps suffice when the three pairwise $ZZ$ couplings can act simultaneously with independently tunable angles. Our Coplanar-$ZZ$ Decomposition (CZZD) realizes every $U\in\mathrm{SU}(8)$ exactly without ancillas. By choosing suitable bases and coplanar rotation axes, we fold one two-qubit rotation from each outer block of the cosine--sine decomposition into the middle block. The fixed circuit uses 63 real parameters, matching the dimension of $\mathrm{SU}(8)$. Given a sufficiently accurate $O(p)$-bit input, our deterministic compiler attains an operator-norm error below $2^{-p}$ in $\widetilde O(p)$ bit operations without numerical optimization. The encoding uses $63p+O(\log(p+1))$ bits, with an optimal leading term. For $n\ge3$, recursive synthesis uses at most $4^{n-1}-2^n$ calls to a three-qubit parallel-$ZZ$ layer. We simulated Haar-random three-qubit targets at a reference two-qubit error rate of $0.5\%$. Compared with serial Block-ZXZ, CZZD reduced the median average gate infidelity by $41.32\%$ for trapped ions and $20.26\%$ for neutral atoms.

## Summary (pipeline, original wording)

- **Problem:** With single-qubit gates and two-qubit controlled gates, exact three-qubit synthesis without ancillas requires at least 11 entangling steps in the worst case.
- **Method:** We show that eight entangling steps suffice when the three pairwise $ZZ$ couplings can act simultaneously with independently tunable angles.
- **Key result:** With single-qubit gates and two-qubit controlled gates, exact three-qubit synthesis without ancillas requires at least 11 entangling steps in the worst case.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $ZZ$; $ZZ$; $U\in\mathrm{SU}(8)$
- **Source:** https://arxiv.org/abs/2612.47042v1
- **Key numbers:**
  - 11 reported value — With single-qubit gates and two-qubit controlled gates, exact three-qubit synthesis without ancillas requires at least 11 entangling steps in the worst case. (source: https://arxiv.org/abs/2612.47042v1)
  - 63 reported value — The fixed circuit uses 63 real parameters, matching the dimension of $\mathrm{SU}(8)$. (source: https://arxiv.org/abs/2612.47042v1)
  - 63 reported value — The encoding uses $63p+O(\log(p+1))$ bits, with an optimal leading term. (source: https://arxiv.org/abs/2612.47042v1)
  - 0.5 reported value — We simulated Haar-random three-qubit targets at a reference two-qubit error rate of $0.5\%$. (source: https://arxiv.org/abs/2612.47042v1)
  - 41.32 reported value — Compared with serial Block-ZXZ, CZZD reduced the median average gate infidelity by $41.32\%$ for trapped ions and $20.26\%$ for neutral atoms. (source: https://arxiv.org/abs/2612.47042v1)
  - 20.26 reported value — Compared with serial Block-ZXZ, CZZD reduced the median average gate infidelity by $41.32\%$ for trapped ions and $20.26\%$ for neutral atoms. (source: https://arxiv.org/abs/2612.47042v1)

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (quantum_circuit)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (quantum_circuit); +1: practical cues: control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: With single-qubit gates and two-qubit controlled gates, exact three-qubit synthesis without ancillas requires at least 11 entangling steps in the worst case.; We show that eight entangling steps suffice when the three pairwise $ZZ$ couplings can act simultaneously with independently tunable angles.; By choosing suitable bases and coplanar rotation axes, we fold one two-qubit rotation from each outer block of the cosine--sine decomposition into the middle block.; We simulated Haar-random three-qubit targets at a reference two-qubit error rate of $0.5\%$.; Compared with serial Block-ZXZ, CZZD reduced the median average gate infidelity by $41.32\%$ for trapped ions and $20.26\%$ for neutral atoms.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
