# Orthogonal quantum Krylov diagonalization with time evolution and its relation to quantum phase estimation

- Paper: [2612.37649](https://arxiv.org/abs/2612.37649v1)
- Authors: Alexandre Perrin, Jérémie Messud, Sébastien Burdin, Matthieu Saubanère
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.3684
- Topics: Condensed Matter

## Abstract

Quantum Krylov diagonalization (QKD) is a candidate for ground-state energy estimation on early fault-tolerant quantum computers, but suffers from an ill-conditioned generalized eigenvalue problem. Orthogonal QKD (OQKD) overcomes this challenge by preparing orthonormal Lanczos vectors, at the price of a block encoding of the Hamiltonian $H$. In this paper we propose an implementation of OQKD in which the only quantum operation is the unitary propagator $U=e^{-iτH}$. Applied to $U$ instead of $H$, the Lanczos construction is driven by the Szegő recursion for orthogonal polynomials on the unit circle, with one complex expectation value per iteration. We call this approach orthogonal quantum Szegő diagonalization (OQSD). Interestingly, we show that quantum phase estimation (QPE) can be related to an OQSD recursion evaluated as if the time-evolved states were orthonormal, and that its outcome probabilities depend on the same spectral moments as the Szegő recursion. Practically, we show that a few iterations of OQSD can prepare a QPE initial state that reduces the total time of QPE by a factor of ten to a few hundred on a 14-site Hubbard chain and a $4\times6$ $J_1$-$J_2$ model, without prior knowledge of the ground-state energy. OQSD and real-time QKD, which use the same propagator, are complementary: OQSD needs no threshold on small overlap-matrix eigenvalues and converges with shallower circuits, down to ground-state weights of $10^{-20}$, with a number of shots that can approach the $w_0^{-1}$ scaling of QPE, whereas real-time QKD needs fewer shots when the circuit depth is not limited.

## Summary (pipeline, original wording)

- **Problem:** Quantum Krylov diagonalization (QKD) is a candidate for ground-state energy estimation on early fault-tolerant quantum computers, but suffers from an ill-conditioned generalized eigenvalue problem.
- **Method:** In this paper we propose an implementation of OQKD in which the only quantum operation is the unitary propagator $U=e^{-iτH}$.
- **Key result:** Practically, we show that a few iterations of OQSD can prepare a QPE initial state that reduces the total time of QPE by a factor of ten to a few hundred on a 14-site Hubbard chain and a $4\times6$ $J_1$-$J_2$ model, without prior knowledge of the ground-state energy.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $. In this paper we propose an implementation of OQKD in which the only quantum operation is the unitary propagator$; $. Applied to$; $instead of$
- **Source:** https://arxiv.org/abs/2612.37649v1
- **Key numbers:**
  - 14 reported value — Practically, we show that a few iterations of OQSD can prepare a QPE initial state that reduces the total time of QPE by a factor of ten to a few hundred on a 14-site Hubbard chain and a $4\times6$ $J (source: https://arxiv.org/abs/2612.37649v1)
  - 10 reported value — OQSD and real-time QKD, which use the same propagator, are complementary: OQSD needs no threshold on small overlap-matrix eigenvalues and converges with shallower circuits, down to ground-state weight (source: https://arxiv.org/abs/2612.37649v1)
  - 20 reported value — OQSD and real-time QKD, which use the same propagator, are complementary: OQSD needs no threshold on small overlap-matrix eigenvalues and converges with shallower circuits, down to ground-state weight (source: https://arxiv.org/abs/2612.37649v1)

## Buildability

- Method family: schrodinger_solver
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (schrodinger_solver)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (schrodinger_solver); +1: practical cues: real-time, practical
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: Orthogonal QKD (OQKD) overcomes this challenge by preparing orthonormal Lanczos vectors, at the price of a block encoding of the Hamiltonian $H$.; In this paper we propose an implementation of OQKD in which the only quantum operation is the unitary propagator $U=e^{-iτH}$.; Applied to $U$ instead of $H$, the Lanczos construction is driven by the Szegő recursion for orthogonal polynomials on the unit circle, with one complex expectation value per iteration.; We call this approach orthogonal quantum Szegő diagonalization (OQSD).; Interestingly, we show that quantum phase estimation (QPE) can be related to an OQSD recursion evaluated as if the time-evolved states were orthonormal, and that its outcome probabilities depend on the same spectral mome; Practically, we show that a few iterations of OQSD can prepare a QPE initial state that reduces the total time of QPE by a factor of ten to a few hundred on a 14-site Hubbard chain and a $4\times6$ $J_1$-$J_2$ model, wit
- Inputs: paper abstract and metadata; toy/synthetic inputs per template schrodinger_solver
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `schrodinger_solver`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-37649/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-37649/index.md#reproduction-report)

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
