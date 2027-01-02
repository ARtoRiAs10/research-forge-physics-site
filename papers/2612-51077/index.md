# Hubbard Models with Higher Symmetries: Tractable Mott Transitions to Kitaev Spin Liquids

- Paper: [2612.51077](https://arxiv.org/abs/2612.51077v1)
- Authors: Ya-Cheng Chang, Ruben Verresen, Ramanjit Sohal
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.3576
- Topics: Condensed Matter, Physics-Informed ML, Statistical Mechanics

## Abstract

While the study of generalized symmetries has shed new light on phases of matter, a systematic understanding of their relevance to fermionic models with realistic two-body interactions has remained unclear. In this work, we bridge this gap with a framework for constructing Fermi-Hubbard models which realize any spin Hamiltonian in its Mott limit, whilst preserving the symmetries of the spin model at all values of the Hubbard repulsion. These symmetries can aid in the solution of the Hubbard model, and their anomalies can place powerful constraints on the phase diagram. For Ising-type models, which support local symmetries, our framework demonstrates that several known solvable parent Hubbard models are unitarily equivalent. For $d$-dimensional Kitaev-type models, we embed them into Hubbard models for which, unlike previously studied Kitaev-Hubbard models, the flux conservation and thus $\mathbb{Z}_2$ $(d-1)$-form symmetry is exact, which we show necessitates the inclusion of pairing terms. This symmetry renders the Hubbard model tractable in certain parameter regimes, where we show for any Hubbard strength it reduces to free fermions and the unfrustrated transverse-field Ising model. While the one-form symmetry is non-anomalous in the UV, it exhibits an emergent anomaly in the Mott phase. This identifies the gapless phase of the Kitaev honeycomb model as an intrinsically gapless topological phase, with symmetry-protected gapless physical fermionic boundary excitations despite those being gapped in the bulk of the Mott insulator. Our work thus provides a framework to study Hubbard models with designer symmetries by only controlling the hopping and pairing terms.

## Summary (pipeline, original wording)

- **Problem:** While the study of generalized symmetries has shed new light on phases of matter, a systematic understanding of their relevance to fermionic models with realistic two-body interactions has remained unclear.
- **Method:** For $d$-dimensional Kitaev-type models, we embed them into Hubbard models for which, unlike previously studied Kitaev-Hubbard models, the flux conservation and thus $\mathbb{Z}_2$ $(d-1)$-form symmetry is exact, which we show necessitates the inclusion of pairing terms.
- **Key result:** For $d$-dimensional Kitaev-type models, we embed them into Hubbard models for which, unlike previously studied Kitaev-Hubbard models, the flux conservation and thus $\mathbb{Z}_2$ $(d-1)$-form symmetry is exact, which we show necessitates the inclusion of pairing terms.
- **Claimed novelty:** While the study of generalized symmetries has shed new light on phases of matter, a systematic understanding of their relevance to fermionic models with realistic two-body interactions has remained unclear.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** While the study of generalized symmetries has shed new light on phases of matter, a systematic understanding of their relevance to fermionic models with realistic two-body interactions has remained unclear.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathbb{Z}_2$; $(d-1)$
- **Source:** https://arxiv.org/abs/2612.51077v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: design, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we bridge this gap with a framework for constructing Fermi-Hubbard models which realize any spin Hamiltonian in its Mott limit, whilst preserving the symmetries of the spin model at all values of the Hubbar; For $d$-dimensional Kitaev-type models, we embed them into Hubbard models for which, unlike previously studied Kitaev-Hubbard models, the flux conservation and thus $\mathbb{Z}_2$ $(d-1)$-form symmetry is exact, which we; This symmetry renders the Hubbard model tractable in certain parameter regimes, where we show for any Hubbard strength it reduces to free fermions and the unfrustrated transverse-field Ising model.; Our work thus provides a framework to study Hubbard models with designer symmetries by only controlling the hopping and pairing terms.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `ising_mc`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-51077/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-51077/index.md#reproduction-report)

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
