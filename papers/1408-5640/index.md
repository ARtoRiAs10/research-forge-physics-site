# Quantum Gibbs ensemble Monte Carlo

- Paper: [1408.5640](https://arxiv.org/abs/1408.5640v1)
- Authors: Riccardo Fantoni, Saverio Moroni
- Published: 2014-08-24 · Venue: J. Chem. Phys. 141, 114110 (2014)
- Citations: 0 (0 influential)
- Rank: #3 · Score: 0.0822
- Topics: Computational Methods

## Abstract

We present a path integral Monte Carlo method which is the full quantum analogue of the Gibbs ensemble Monte Carlo method of Panagiotopoulos to study the gas-liquid coexistence line of a classical fluid. Unlike previous extensions of Gibbs ensemble Monte Carlo to include quantum effects, our scheme is viable even for systems with strong quantum delocalization in the degenerate regime of temperature. This is demonstrated by an illustrative application to the gas-superfluid transition of $^4$He in two dimensions.

## Summary (pipeline, original wording)

- **Problem:** We present a path integral Monte Carlo method which is the full quantum analogue of the Gibbs ensemble Monte Carlo method of Panagiotopoulos to study the gas-liquid coexistence line of a classical fluid.
- **Method:** We present a path integral Monte Carlo method which is the full quantum analogue of the Gibbs ensemble Monte Carlo method of Panagiotopoulos to study the gas-liquid coexistence line of a classical fluid.
- **Key result:** This is demonstrated by an illustrative application to the gas-superfluid transition of $^4$He in two dimensions.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.637
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $^4$
- **Source:** https://arxiv.org/abs/1408.5640v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present a path integral Monte Carlo method which is the full quantum analogue of the Gibbs ensemble Monte Carlo method of Panagiotopoulos to study the gas-liquid coexistence line of a classical fluid.; This is demonstrated by an illustrative application to the gas-superfluid transition of $^4$He in two dimensions.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `ising_mc`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/1408-5640/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/1408-5640/index.md#reproduction-report)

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
