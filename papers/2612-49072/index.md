# Existential Modular Bootstrap

- Paper: [2612.49072](https://arxiv.org/abs/2612.49072v1)
- Authors: Simeon Hellerman, Sage Xu
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #5 · Score: 0.3985
- Topics: Statistical Mechanics

## Abstract

We consider the two-dimensional modular bootstrap, asking how freely the low-lying primary spectrum can be prescribed subject to modular invariance alone, together with discreteness of the spectrum and unitarity of the Virasoro representation theory. Fix equal real central charges $c_L=c_R=c>1$ and set the twist threshold $a=(c-1)/12$. We prove that any finite collection of nonvacuum Virasoro primaries in the low-weight box $0<h_L,h_R<a/2$, with integer spins and positive integer multiplicities, admits an exactly modular-invariant completion with a unique vacuum, a positive twist gap, and a discrete spectrum with positive integer multiplicities. Every unlisted primary weight in the box is absent; in particular, the box may be empty. The key intermediate tool in our construction is the continuous part of a generalized spectral distribution, which we call spectral slop. Starting with a modular-invariant distribution, we discretize its continuous spectral density and restore modular invariance by Poincaré-series group averaging, introducing compensating spectral slop outside the low-weight box. Our strategy is to vary the density to be discretized so that the residual slop cancels exactly. The condition for cancellation is a fixed-point equation for a map from the space of slop distributions to itself. A sufficiently abundant continuous background density limits the compensation required, allowing us to choose a region on which the map satisfies the hypotheses of Schauder's fixed-point theorem. The existence of the fixed point establishes the existence of a discrete spectrum of Virasoro primaries with exactly the prescribed content inside the low-weight box, whose corresponding partition function is $SL(2,Z)$-invariant under modular transformations.

## Summary (pipeline, original wording)

- **Problem:** We consider the two-dimensional modular bootstrap, asking how freely the low-lying primary spectrum can be prescribed subject to modular invariance alone, together with discreteness of the spectrum and unitarity of the Virasoro representation theory.
- **Method:** Fix equal real central charges $c_L=c_R=c>1$ and set the twist threshold $a=(c-1)/12$.
- **Key result:** Fix equal real central charges $c_L=c_R=c>1$ and set the twist threshold $a=(c-1)/12$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** We consider the two-dimensional modular bootstrap, asking how freely the low-lying primary spectrum can be prescribed subject to modular invariance alone, together with discreteness of the spectrum and unitarity of the Virasoro representation theory.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $c_L=c_R=c>1$; $a=(c-1)/12$; $0<h_L,h_R<a/2$
- **Source:** https://arxiv.org/abs/2612.49072v1
- **Key numbers:**
  - 12 reported value — Fix equal real central charges $c_L=c_R=c>1$ and set the twist threshold $a=(c-1)/12$. (source: https://arxiv.org/abs/2612.49072v1)

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (ising_mc)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (ising_mc)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We consider the two-dimensional modular bootstrap, asking how freely the low-lying primary spectrum can be prescribed subject to modular invariance alone, together with discreteness of the spectrum and unitarity of the V; We prove that any finite collection of nonvacuum Virasoro primaries in the low-weight box $0<h_L,h_R<a/2$, with integer spins and positive integer multiplicities, admits an exactly modular-invariant completion with a uni; The key intermediate tool in our construction is the continuous part of a generalized spectral distribution, which we call spectral slop.; Starting with a modular-invariant distribution, we discretize its continuous spectral density and restore modular invariance by Poincaré-series group averaging, introducing compensating spectral slop outside the low-weig
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `ising_mc`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-49072/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-49072/index.md#reproduction-report)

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
