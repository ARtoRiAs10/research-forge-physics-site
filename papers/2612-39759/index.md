# Explicit logarithmic-depth block encodings of the Fermi-Hubbard model

- Paper: [2612.39759](https://arxiv.org/abs/2612.39759v1)
- Authors: Filippo Della Chiara, Yizhi Shen, Martina Nibbi, Roel Van Beeumen
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Block encodings are fundamental building blocks of quantum algorithms and often dominate their implementation cost. We construct explicit block encodings of the Fermi-Hubbard model on open chains and rectangular lattices within the Fast One-Qubit Controlled Select LCU (FOQCS-LCU) framework. By encoding Pauli operators directly rather than their term indices, we reduce the SELECT oracle to two Clifford layers and exploit the structure of the fermionic Hamiltonian for efficient ancilla state preparation. Assuming all-to-all connectivity and parallel execution of disjoint gates, our block encodings for an $N$-site model achieve $O(\log N)$ depth on $O(N)$ qubits, reducing the space-time volume per query from $Θ(N^2)$ for conventional unary-iteration LCU constructions to $O(N\log N)$ while retaining comparable normalization factors. The circuits require $O(N)$ CNOT gates and $O(N)$ T gates, excluding the synthesis cost of only 8 arbitrary single-qubit rotations, independent of the system size. We give explicit, non-asymptotic resource counts and demonstrate how the modular construction extends to inhomogeneous couplings, long-range hopping, and nearest-neighbor density interactions. Our results demonstrate a systematic approach to exploiting the structure of fermionic Hamiltonians to construct efficient block encodings.

## Summary (pipeline, original wording)

_No summary generated._
