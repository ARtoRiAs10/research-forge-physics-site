# Depth-Optimal Circuits for Coined Quantum Walks on Arbitrary Graphs

- Paper: [2612.51063](https://arxiv.org/abs/2612.51063v1)
- Authors: Jonas Stein, Mark V. Seebode, David Bucher, Claudia Linnhoff-Popien
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Quantum walks generalize classical random walks on graphs by allowing different paths to interfere. In a discrete-time coined walk, a coin at each vertex mixes the amplitudes for outgoing directions, and a shift carries them to neighboring vertices. Such walks support universal quantum computation and have yielded exponential speedups in the oracle model. On arbitrary graphs, assigning one qubit to each directed edge lets all coins act in parallel. For the standard Grover coin, the most efficient published circuit has depth linear in the maximum degree $Δ$ because of its chosen decomposition of a multicontrolled phase. Here we prove that the optimal depth of one exact Grover step on every graph is $Θ(\log(Δ+1))$ when any pair of qubits can interact. We attain this depth without ancillas using known techniques for unary state preparation and reflection, and prove that even unlimited ancillas cannot improve the scaling. This yields an exponential reduction relative to that specific linear schedule, although other decompositions of the controlled phase also achieve logarithmic depth on the walk subspace. We extend the matching bounds to independently weighted reflections. For arbitrary unitary coins, we establish the optimal worst-case depth $Θ\!\left(\log(Δ+1)+\frac{\sum_v d_v^2}{2|E|+A}\right)$ for every graph and every ancilla budget $A$, where $d_v$ is the degree of vertex $v$ and $|E|$ is the number of edges. On regular graphs, arbitrary coins can therefore require linear depth in $Δ$ without ancillas.

## Summary (pipeline, original wording)

_No summary generated._
