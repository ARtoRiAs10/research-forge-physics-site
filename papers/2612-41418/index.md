# Worldsheet constructions and multiplet splitting in MSW theory

- Paper: [2612.41418](https://arxiv.org/abs/2612.41418v1)
- Authors: Zhi-Zhen Wang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.3396
- Topics: Condensed Matter

## Abstract

An M5-brane wrapped on a four-dimensional hyperplane section of a Calabi--Yau threefold gives a string whose modified elliptic genus counts D4--D2--D0 bound states. We construct compact $(0,4)$ worldsheet models whose protected traces reproduce this genus for one unit of D4 charge on the quintic, sextic, octic and decantic. Locally the harmonic fields split into a universal multiplet, one hypermultiplet per complex deformation of the hyperplane, and left-moving chiral bosons. An auxiliary level-one current algebra keeps track of the integral fluxes that couple these sectors, and branching this current recovers the components of the genus at fixed D2 charge. The MSW string of decantic model is obtained from the degree-one F-theory string on $X_{18}$ by a $\mathbb{Z}_{2}$ gauging that is determined by a bisection. The sextic and octic strings are different finite quotients of one parent theory, while the trace of the quintic string contains a junction of Wilson lines. We select the finite actions by comparison with the polar terms and then prove the character identities by modularity. As a cross-check we expand the traces and use wall-crossing to recover higher-genus Gopakumar--Vafa invariants up to genus 111. Geometric transitions relate the field contents of the four strings. The decomposition of currents through topological modular form is also discussed.

## Summary (pipeline, original wording)

- **Problem:** An M5-brane wrapped on a four-dimensional hyperplane section of a Calabi--Yau threefold gives a string whose modified elliptic genus counts D4--D2--D0 bound states.
- **Method:** We construct compact $(0,4)$ worldsheet models whose protected traces reproduce this genus for one unit of D4 charge on the quintic, sextic, octic and decantic.
- **Key result:** An M5-brane wrapped on a four-dimensional hyperplane section of a Calabi--Yau threefold gives a string whose modified elliptic genus counts D4--D2--D0 bound states.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $(0,4)$; $X_{18}$; $\mathbb{Z}_{2}$
- **Source:** https://arxiv.org/abs/2612.41418v1
- **Key numbers:**
  - 18 reported value — The MSW string of decantic model is obtained from the degree-one F-theory string on $X_{18}$ by a $\mathbb{Z}_{2}$ gauging that is determined by a bisection. (source: https://arxiv.org/abs/2612.41418v1)
  - 111 reported value — As a cross-check we expand the traces and use wall-crossing to recover higher-genus Gopakumar--Vafa invariants up to genus 111. (source: https://arxiv.org/abs/2612.41418v1)

## Buildability

- Method family: schrodinger_solver
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (schrodinger_solver)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (schrodinger_solver)
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We construct compact $(0,4)$ worldsheet models whose protected traces reproduce this genus for one unit of D4 charge on the quintic, sextic, octic and decantic.; The MSW string of decantic model is obtained from the degree-one F-theory string on $X_{18}$ by a $\mathbb{Z}_{2}$ gauging that is determined by a bisection.; We select the finite actions by comparison with the polar terms and then prove the character identities by modularity.; As a cross-check we expand the traces and use wall-crossing to recover higher-genus Gopakumar--Vafa invariants up to genus 111.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template schrodinger_solver
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `schrodinger_solver`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-41418/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-41418/index.md#reproduction-report)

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
