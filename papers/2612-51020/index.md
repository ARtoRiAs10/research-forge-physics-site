# SOFT v3: Fast and Exact Simulation of Fault-Tolerant Quantum Circuits under Coherent Noise

- Paper: [2612.51020](https://arxiv.org/abs/2612.51020v1)
- Authors: Riling Li, Xiaoming Sun
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Coherent noise complicates the classical simulation of fault-tolerant quantum circuits. In our model, residual $ZZ$ interactions during CNOT gates add 2,150 non-Clifford rotations to the 42-qubit circuit for magic state cultivation at distance $d=5$. We resent SOFT v3, an exact simulator for circuits that compile to commuting $X$-type rotations with deferrable measurements. We combine the generalized stabilizer tableau with tensor network contraction to reduce the readout space and reuse conditional states. We benchmark magic state cultivation and surface-code memory at $d=3$ and $5$ on CPUs and a GPU. Our speedups measure steady-state throughput for long runs that amortize precomputation. With stochastic Pauli noise at $p=0.1\%$ and $\exp(0.02\mathrm{i}ZZ)$ rotations, SOFT v3 returns complete cultivation records $875\times$ and $321\times$ as fast as the fastest competing simulator tested on 64 CPU cores at $d=3$ and $5$, respectively. On one core the corresponding speedups are $785\times$ and $272\times$ for cultivation and $461\times$ and $49.9\times$ for memory. For $d=5$ cultivation at $p=0.1\%$, replacing $\exp(0.01\mathrm{i}ZZ)$ with $\exp(0.02\mathrm{i}ZZ)$ raises the discard rate from $93.55\%$ to $99.16\%$. The logical error rate after postselection rises by about two orders of magnitude, from $3.97\times 10^{-7}$ to $3.59\times 10^{-5}$.

## Summary (pipeline, original wording)

_No summary generated._
