# Supervised extrapolation of quantum many-body eigenstates with neural networks

- Paper: [2612.51148](https://arxiv.org/abs/2612.51148v1)
- Authors: Shouvik Sur, Sayan Mitra, Chandan Setty
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.3318
- Topics: Condensed Matter

## Abstract

Amongst quantum manybody methods exact diagonalization enjoys the unique advantage of producing the exact eigenstates of many-body Hamiltonians when not limited by the exponential growth of the many-body Hilbert space. Here, we investigate the extent to which neural quantum states, trained on exact diagonalization data at computationally affordable sizes of strongly correlated electronic systems, can generalize to larger system sizes that lie beyond the capacity of present-day computing hardware. We develop a class of convolutional neural network quantum states (NQSs) that map each configuration of an interacting fermion system to its signed amplitude in the many-body wavefunction. As a concrete implementation, we apply this method to the one dimensional $t-t'-U$ Hubbard model, and demonstrate the NQS's capacity for approximating the manybody ground-state wavefunction at larger system sizes to within a few percentage infidelity and energy/site errors. As a method for extrapolating the manybody wavefunction itself, we show that the trained NQS can reliably reproduce observables that were not part of its training, and discuss its relevance to learning the excited states of the Hamiltonian.

## Summary (pipeline, original wording)

- **Problem:** Amongst quantum manybody methods exact diagonalization enjoys the unique advantage of producing the exact eigenstates of many-body Hamiltonians when not limited by the exponential growth of the many-body Hilbert space.
- **Method:** We develop a class of convolutional neural network quantum states (NQSs) that map each configuration of an interacting fermion system to its signed amplitude in the many-body wavefunction.
- **Key result:** As a method for extrapolating the manybody wavefunction itself, we show that the trained NQS can reliably reproduce observables that were not part of its training, and discuss its relevance to learning the excited states of the Hamiltonian.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $t-t'-U$
- **Source:** https://arxiv.org/abs/2612.51148v1

## Buildability

- Method family: schrodinger_solver
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (schrodinger_solver); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (schrodinger_solver)
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: Amongst quantum manybody methods exact diagonalization enjoys the unique advantage of producing the exact eigenstates of many-body Hamiltonians when not limited by the exponential growth of the many-body Hilbert space.; Here, we investigate the extent to which neural quantum states, trained on exact diagonalization data at computationally affordable sizes of strongly correlated electronic systems, can generalize to larger system sizes t; We develop a class of convolutional neural network quantum states (NQSs) that map each configuration of an interacting fermion system to its signed amplitude in the many-body wavefunction.; As a concrete implementation, we apply this method to the one dimensional $t-t'-U$ Hubbard model, and demonstrate the NQS's capacity for approximating the manybody ground-state wavefunction at larger system sizes to with; As a method for extrapolating the manybody wavefunction itself, we show that the trained NQS can reliably reproduce observables that were not part of its training, and discuss its relevance to learning the excited states
- Inputs: paper abstract and metadata; toy/synthetic inputs per template schrodinger_solver
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `schrodinger_solver`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-51148/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-51148/index.md#reproduction-report)

```python
"""Finite-difference 1-D time-independent Schrodinger equation solver (hbar=m=1).
Educational numerical prototype.
"""
from __future__ import annotations
import numpy as np


def kinetic_matrix(n, dx):
    """Second-order finite-difference kinetic energy T = -1/2 d^2/dx^2 with Dirichlet BC."""
    main = np.full(n, 2.0 / dx**2)
    off = np.full(n - 1, -1.0 / dx**2)
    T = np.diag(main) + np.diag(off, 1) + np.diag(off, -1)
    return 0.5 * T


def solve_well(n=200, length=1.0):
    """Infinite square well on [0, L] with n interior grid points."""
    dx = length / (n + 1)
    x = np.linspace(dx, length - dx, n)
    H = kinetic_matrix(n, dx)
    vals, vecs = np.linalg.eigh(H)
    return vals, vecs, x


def solve_harmonic(n=200, x_max=8.0, omega=1.0):
    """Harmonic oscillator V(x) = 1/2 omega^2 x^2 on [-x_max, x_max]."""
    dx = 2.0 * x_max / (n + 1)
    x = np.linspace(-x_max + dx, x_max - dx, n)
    H = kinetic_matrix(n, dx) + np.diag(0.5 * omega**2 * x**2)
    vals, vecs = np.linalg.eigh(H)
    return vals, vecs, x


def well_analytic_energies(levels, length=1.0):
    n = np.arange(1, levels + 1)
    return (n * np.pi / length) ** 2 / 2.0
```
