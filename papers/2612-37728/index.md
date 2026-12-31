# Nonlocal integrable equations from four-dimensional Chern-Simons theory

- Paper: [2612.37728](https://arxiv.org/abs/2612.37728v1)
- Authors: Ilmar Gahramanov, Ali Pazarci
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #23 · Score: 0.3398
- Topics: Physics-Informed ML, Fluid Dynamics

## Abstract

We show that the nonlocal reductions of the nonlinear Schrödinger (NLS) equation follow from discrete symmetries of four-dimensional Chern-Simons theory. The singular background ties reflections of space and time to a transformation of the spectral parameter. For the positive AKNS flows the order of the pole determines both the Lax pair and the allowed reflections. An equivariant theory on a double cover of the spectral plane gives the Hirota-Satsuma system and its exchange reductions. For strings on $\mathbb R_t\times S^3$ the large-spin limit gives the NLS equation, but the leading action is that of the Landau-Lifshitz model. For multisolitons whose spectral poles approach a regular point, the rescaled string symplectic form tends to that of the NLS equation up to a constant factor.

## Summary (pipeline, original wording)

- **Problem:** We show that the nonlocal reductions of the nonlinear Schrödinger (NLS) equation follow from discrete symmetries of four-dimensional Chern-Simons theory.
- **Method:** We show that the nonlocal reductions of the nonlinear Schrödinger (NLS) equation follow from discrete symmetries of four-dimensional Chern-Simons theory.
- **Key result:** For strings on $\mathbb R_t\times S^3$ the large-spin limit gives the NLS equation, but the leading action is that of the Landau-Lifshitz model.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.707
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathbb R_t\times S^3$
- **Source:** https://arxiv.org/abs/2612.37728v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (ising_mc)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We show that the nonlocal reductions of the nonlinear Schrödinger (NLS) equation follow from discrete symmetries of four-dimensional Chern-Simons theory.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `ising_mc`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-37728/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-37728/index.md#reproduction-report)

```python
"""Metropolis Monte Carlo for the 2-D Ising model on a periodic square lattice.
Educational numerical prototype.
"""
from __future__ import annotations
import numpy as np


def energy(spins, J=1.0):
    """Total Ising energy with periodic boundaries (sum over unique bonds)."""
    right = np.roll(spins, -1, axis=1)
    down = np.roll(spins, -1, axis=0)
    return float(-J * np.sum(spins * right + spins * down))


def energy_per_spin(spins, J=1.0):
    return energy(spins, J) / spins.size


def magnetization(spins):
    return float(np.mean(spins))


def metropolis(spins, T, steps, seed=0, J=1.0):
    """Run `steps` single-spin flip attempts at temperature T (k_B=1)."""
    rng = np.random.default_rng(seed)
    s = np.asarray(spins, dtype=int).copy()
    L = s.shape[0]
    beta = 1.0 / T
    accepted = 0
    for _ in range(steps):
        i = int(rng.integers(L)); j = int(rng.integers(L))
        nb = s[(i - 1) % L, j] + s[(i + 1) % L, j] + s[i, (j - 1) % L] + s[i, (j + 1) % L]
        dE = 2.0 * J * s[i, j] * nb
        if dE <= 0 or rng.random() < np.exp(-beta * dE):
            s[i, j] *= -1
            accepted += 1
    return s, accepted


def simulate(L=12, T=2.0, sweeps=200, seed=0):
    rng = np.random.default_rng(seed + 999)
    spins = rng.choice([-1, 1], size=(L, L))
    spins, _ = metropolis(spins, T, sweeps * L * L, seed=seed)
    return spins


def initial_state(L=12, ordered=True):
    return np.ones((L, L), dtype=int) * (1 if ordered else -1)
```
