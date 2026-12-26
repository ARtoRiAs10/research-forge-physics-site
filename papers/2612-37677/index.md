# Quantum Fourier Transforms over Unitary Groups

- Paper: [2612.37677](https://arxiv.org/abs/2612.37677v1)
- Authors: Alexander Schmidhuber, Aram W. Harrow
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #35 · Score: 0.3244
- Topics: Physics-Informed ML, Computational Methods, Condensed Matter

## Abstract

Efficient implementations of the quantum Fourier transform are known almost exclusively for finite or abelian groups, yet most fundamental symmetry groups of physics, such as $SU(2)$ and $SO(3)$, are neither. In this work, we construct efficient quantum Fourier transforms over all unitary groups $U(d)$ and $SU(d)$. On the irreducible representations whose highest weights have entries bounded by a bandlimit $B$, our circuits implement the transform up to error $\varepsilon$ with $\mathrm{poly}(d,\log B,\log(1/\varepsilon))$ gates. Our construction is based on an efficient quantum Howe transform, which generalizes the Schur transform from qudits to bosonic modes. Building on the structure theory of Lie groups, we further extend our techniques to every compact Lie group, including the orthogonal, symplectic, and exceptional groups. As consequences, we obtain efficient circuits for Clebsch-Gordan transforms with symmetric powers, for the Jacobi, Hahn and Racah transforms with real parameters, and for spherical harmonic transforms in every dimension. We give two main applications. First, we generalize phase estimation from $U(1)$ to all unitary groups, and use it to obtain an efficient algorithm that learns an unknown unitary or isometry from a number of queries that is optimal in all parameters. Second, we use the transform to switch between the electric and the magnetic basis of a lattice gauge theory. This gives a simulation of $SU(N)$ gauge theories for all $N$, at a cost that is polynomial in $N$ and in the logarithm of the electric cutoff. Finally, we discuss the hidden subgroup problem over $SU(2)$.

## Summary (pipeline, original wording)

- **Problem:** Finally, we discuss the hidden subgroup problem over $SU(2)$.
- **Method:** In this work, we construct efficient quantum Fourier transforms over all unitary groups $U(d)$ and $SU(d)$.
- **Key result:** Efficient implementations of the quantum Fourier transform are known almost exclusively for finite or abelian groups, yet most fundamental symmetry groups of physics, such as $SU(2)$ and $SO(3)$, are neither.
- **Claimed novelty:** First, we generalize phase estimation from $U(1)$ to all unitary groups, and use it to obtain an efficient algorithm that learns an unknown unitary or isometry from a number of queries that is optimal in all parameters.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $SU(2)$; $SO(3)$; $U(d)$
- **Source:** https://arxiv.org/abs/2612.37677v1

## Buildability

- Method family: nbody_integrator
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (nbody_integrator); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (nbody_integrator); +1: practical cues: efficient, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we construct efficient quantum Fourier transforms over all unitary groups $U(d)$ and $SU(d)$.; On the irreducible representations whose highest weights have entries bounded by a bandlimit $B$, our circuits implement the transform up to error $\varepsilon$ with $\mathrm{poly}(d,\log B,\log(1/\varepsilon))$ gates.; Our construction is based on an efficient quantum Howe transform, which generalizes the Schur transform from qudits to bosonic modes.; Building on the structure theory of Lie groups, we further extend our techniques to every compact Lie group, including the orthogonal, symplectic, and exceptional groups.; As consequences, we obtain efficient circuits for Clebsch-Gordan transforms with symmetric powers, for the Jacobi, Hahn and Racah transforms with real parameters, and for spherical harmonic transforms in every dimension.; We give two main applications.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template nbody_integrator
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
