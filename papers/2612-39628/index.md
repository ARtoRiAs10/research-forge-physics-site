# Compact Objects Supported by Self-Interacting Mass-Dimension-One Spinor Fields

- Paper: [2612.39628](https://arxiv.org/abs/2612.39628v1)
- Authors: T. M. Guimarães, R. de C. Lima, S. H. Pereira
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.3183
- Topics: Statistical Mechanics

## Abstract

We investigate how the properties of self-gravitating spinor fields change when the fields obey second-order equations with a scalar self-interaction. The requirement that the fields satisfy the spinorial Klein--Gordon equation in curved spacetime fixes the nonminimal curvature coupling at $ξ=1/2$, for which the first-order factorized sector at vanishing self-interaction coupling ($Λ=0$) recovers the corresponding $κ$-Dirac stars. In the presence of self-interactions, the first-order radial relations are recovered in the weak-field limit, with the relative norm of their residuals decreasing as $(1-ν)^{3/2}$, where $ν$ is the frequency normalized by the mass scale of the spinor fields. By studying nodeless equilibrium families with different total angular momenta $j$, we find that the influence of the self-interaction on the matter distribution and geometry becomes less pronounced at larger $j$. The variational mass--charge relation shows the importance of the time component of the spin connection in the calculation of the Noether charge, and the stationary matter energy remains positive even in the presence of local violations of the energy conditions. For the shell solutions with $j=3/2$ and $5/2$, positive radial pressure allows pairs of light rings to appear at maximum compactness below $2/3$. For $j=1/2$, light rings are also found at $Λ=0$ when the solutions are continued beyond the point at which the coefficient of the Ricci scalar in the action vanishes at the center, with their formation suppressed along the extended families as $Λ$ increases beyond $Λ_c\simeq 2.28$.

## Summary (pipeline, original wording)

- **Problem:** We investigate how the properties of self-gravitating spinor fields change when the fields obey second-order equations with a scalar self-interaction.
- **Method:** The requirement that the fields satisfy the spinorial Klein--Gordon equation in curved spacetime fixes the nonminimal curvature coupling at $ξ=1/2$, for which the first-order factorized sector at vanishing self-interaction coupling ($Λ=0$) recovers the corresponding $κ$-Dirac stars.
- **Key result:** The requirement that the fields satisfy the spinorial Klein--Gordon equation in curved spacetime fixes the nonminimal curvature coupling at $ξ=1/2$, for which the first-order factorized sector at vanishing self-interaction coupling ($Λ=0$) recovers the corresponding $κ$-Dirac stars.
- **Claimed novelty:** The requirement that the fields satisfy the spinorial Klein--Gordon equation in curved spacetime fixes the nonminimal curvature coupling at $ξ=1/2$, for which the first-order factorized sector at vanishing self-interaction coupling ($Λ=0$) recovers the corresponding $κ$-Dirac stars.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** The variational mass--charge relation shows the importance of the time component of the spin connection in the calculation of the Noether charge, and the stationary matter energy remains positive even in the presence of local violations of the energy conditions.
- **Datasets:** none
- **Equations (LaTeX):** $ξ=1/2$; $Λ=0$; $(1-ν)^{3/2}$
- **Source:** https://arxiv.org/abs/2612.39628v1
- **Key numbers:**
  - 2.28 reported value — For $j=1/2$, light rings are also found at $Λ=0$ when the solutions are continued beyond the point at which the coefficient of the Ricci scalar in the action vanishes at the center, with their formati (source: https://arxiv.org/abs/2612.39628v1)

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We investigate how the properties of self-gravitating spinor fields change when the fields obey second-order equations with a scalar self-interaction.; The requirement that the fields satisfy the spinorial Klein--Gordon equation in curved spacetime fixes the nonminimal curvature coupling at $ξ=1/2$, for which the first-order factorized sector at vanishing self-interacti; In the presence of self-interactions, the first-order radial relations are recovered in the weak-field limit, with the relative norm of their residuals decreasing as $(1-ν)^{3/2}$, where $ν$ is the frequency normalized b; By studying nodeless equilibrium families with different total angular momenta $j$, we find that the influence of the self-interaction on the matter distribution and geometry becomes less pronounced at larger $j$.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `ising_mc`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-39628/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-39628/index.md#reproduction-report)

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
