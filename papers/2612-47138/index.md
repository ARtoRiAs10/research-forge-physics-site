# Projective Quantum Phase Estimation and Corresponding Fault Tolerant Cost

- Paper: [2612.47138](https://arxiv.org/abs/2612.47138v1)
- Authors: Hussain Ali Razvi, Vysakh Sajeevkumar, I-Chi Chen, Ivana Miháliková
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In this work, we combine symmetry projection with quantum phase estimation (QPE) and its iterative version (IQPE) to estimate the ground-state energies of many-body systems. The projection algorithm was originally formulated for spin systems. Here, we extend it to fermionic systems, where both spin and charge degrees of freedom need to be considered. The extension includes modified spin filters and rotations as well as an additional particle-number projection. The resulting algorithm is formulated using both the Jordan-Wigner and Derby-Klassen encodings. For the antiferromagnetic Heisenberg model on a $2\times4$ lattice, the probability of obtaining the ground-state energy in QPE increases from $35.7\%$ to $89.3\%$ after successful projection. For the half-filled Fermi-Hubbard model on a $2\times2$ lattice, this probability increases from $13.6\%$ to $95.5\%$. A comparison of QPE and IQPE under depolarizing noise on the estimation register shows that both algorithms yield identical energy distributions when noise is restricted to the active estimation qubit, while IQPE avoids the additional noise accumulated by idle estimation qubits in standard QPE. We also estimate the physical-qubit requirements and execution times of projective QPE for both models on $6\times6$ lattices using surface-code and bivariate bicycle code architectures. The results show that not all parts of the circuit need to be executed in parallel. By combining serial symmetry projection and inverse quantum Fourier transform with parallel STAR-based controlled time evolution, the estimated number of physical qubits is reduced by approximately $71$-$84\%$ compared to the fully parallel STAR-based implementation, with execution times of a few seconds per accepted shot under the considered architectural assumptions.

## Summary (pipeline, original wording)

_No summary generated._
