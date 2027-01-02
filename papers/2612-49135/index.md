# Precision test of leading stringy corrections in polarized IKKT holography: a tale of two edges

- Paper: [2612.49135](https://arxiv.org/abs/2612.49135v1)
- Authors: Hewei Frederic Jia
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #6 · Score: 0.3932
- Topics: Plasma & Fusion

## Abstract

Fuzzy-sphere saddles of the polarized IKKT matrix model are conjectured to be dual to smooth type IIB geometries determined by an electrostatic potential. We test this duality at order $α'^3$, comparing the planar free energy against the recently completed tree-level correction to type IIB supergravity. On the matrix model side, Wiener-Hopf factorization localizes the $ζ(3)$ correction to the edges of each eigenvalue density. On the gravity side, all 31,450 nonzero eight-derivative terms collapse on shell to a total derivative, localizing the $α'^3$ on-shell action to the conductor rims up to a boundary contribution at the asymptotic D-instanton puncture. Both the eigenvalue edges and the conductor rims are branch points of the same holomorphic potential, and the two calculations yield the same residue at each branch point. Using a variational argument and cluster additivity, we argue that boundary and backreaction terms cancel the remaining puncture contribution.

## Summary (pipeline, original wording)

- **Problem:** Fuzzy-sphere saddles of the polarized IKKT matrix model are conjectured to be dual to smooth type IIB geometries determined by an electrostatic potential.
- **Method:** We test this duality at order $α'^3$, comparing the planar free energy against the recently completed tree-level correction to type IIB supergravity.
- **Key result:** We test this duality at order $α'^3$, comparing the planar free energy against the recently completed tree-level correction to type IIB supergravity.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Using a variational argument and cluster additivity, we argue that boundary and backreaction terms cancel the remaining puncture contribution.
- **Datasets:** none
- **Equations (LaTeX):** $α'^3$; $ζ(3)$; $α'^3$
- **Source:** https://arxiv.org/abs/2612.49135v1
- **Key numbers:**
  - 31 reported value — On the gravity side, all 31,450 nonzero eight-derivative terms collapse on shell to a total derivative, localizing the $α'^3$ on-shell action to the conductor rims up to a boundary contribution at the (source: https://arxiv.org/abs/2612.49135v1)
  - 450 reported value — On the gravity side, all 31,450 nonzero eight-derivative terms collapse on shell to a total derivative, localizing the $α'^3$ on-shell action to the conductor rims up to a boundary contribution at the (source: https://arxiv.org/abs/2612.49135v1)

## Buildability

- Method family: schrodinger_solver
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (schrodinger_solver)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (schrodinger_solver)
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: Fuzzy-sphere saddles of the polarized IKKT matrix model are conjectured to be dual to smooth type IIB geometries determined by an electrostatic potential.; We test this duality at order $α'^3$, comparing the planar free energy against the recently completed tree-level correction to type IIB supergravity.; Using a variational argument and cluster additivity, we argue that boundary and backreaction terms cancel the remaining puncture contribution.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template schrodinger_solver
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `schrodinger_solver`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-49135/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-49135/index.md#reproduction-report)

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
