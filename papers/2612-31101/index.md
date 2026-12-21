# Measurement order and the minimum number of syndrome extraction rounds

- Paper: [2612.31101](https://arxiv.org/abs/2612.31101v1)
- Authors: Qiwei Zhang, Weijian Liu
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.2752
- Topics: Condensed Matter, Quantum Computing & Simulation

## Abstract

How many noisy syndrome extraction rounds does an encoded block need before reuse? On the three-dimensional intertwined toric code, measuring the original checks by Pauli type suffices in one round. Moving one boundary measurement can hide a single-qubit error indefinitely. Adding local pair checks restores the missing signs. With the check list and detector rank fixed, clustering $\ell$ early measurements along the boundary gives an optimal duration of $Θ(\min\{1+\ell,τ\})$ rounds for exception probability $e^{-Ω(τ)}$, where $τ$ ranges from a constant times $\log n$ to the dressed distance of the $n$-qubit code. We compare histories with indistinguishable records and require the physical residual to vanish in strength with fresh noise at fixed incoming error rate. When the history constraints admit sparse equations, recovery is equivalent to a linear lower bound on the fresh cost of hiding a syndrome in terms of its minimum data weight up to a constant fraction of $τ$. The converse holds for independent faults and the decoder tolerates local coherent faults. Local stabilizer measurements require $Θ(τ)$ rounds in two dimensions and $Θ(\sqrtτ)$ on the four-dimensional toric code. For independent ideal passes with bounded signal rank per block, we characterize local stochastic recovery by counting signs that correlated flips cannot imitate. On a positive-rate, linear-distance family with tree readout, independent faults allow one round, whereas correlated flips can defeat every duration. The marginal order needed to guarantee $O(q)$ error in estimating a tree's root sign at flip rate $q$ is $Θ(1+q\log n)$.

## Summary (pipeline, original wording)

- **Problem:** How many noisy syndrome extraction rounds does an encoded block need before reuse?
- **Method:** On the three-dimensional intertwined toric code, measuring the original checks by Pauli type suffices in one round.
- **Key result:** With the check list and detector rank fixed, clustering $\ell$ early measurements along the boundary gives an optimal duration of $Θ(\min\{1+\ell,τ\})$ rounds for exception probability $e^{-Ω(τ)}$, where $τ$ ranges from a constant times $\log n$ to the dressed distance of the $n$-qubit code.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $\ell$; $Θ(\min\{1+\ell,τ\})$; $e^{-Ω(τ)}$
- **Source:** https://arxiv.org/abs/2612.31101v1

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (quantum_circuit); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (quantum_circuit)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: On the three-dimensional intertwined toric code, measuring the original checks by Pauli type suffices in one round.; We compare histories with indistinguishable records and require the physical residual to vanish in strength with fresh noise at fixed incoming error rate.; For independent ideal passes with bounded signal rank per block, we characterize local stochastic recovery by counting signs that correlated flips cannot imitate.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
