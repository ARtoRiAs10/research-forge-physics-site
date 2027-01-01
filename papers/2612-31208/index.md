# Complete D3-brane actions at order $(α')^2$

- Paper: [2612.31208](https://arxiv.org/abs/2612.31208v1)
- Authors: Federico Compagnin, Andreas Schachner
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #21 · Score: 0.3475
- Topics: Physics-Informed ML, Statistical Mechanics

## Abstract

We determine the corrections at order $(α')^2$ to the bosonic Dirac-Born-Infeld and Wess-Zumino actions of a single D3-brane at disk level, up to and including four fields. The M-theory calculation of the companion paper arXiv:2612.27028 determines these interactions for a restricted set of light-cone polarisations. To obtain a covariant action, including the worldvolume gauge field, we combine this information with T-duality, S-duality, supersymmetry Ward identities and disk amplitudes. Among others, we compute novel tree-level scattering amplitudes involving massless closed-string states scattering off a flat D3-brane, up to four points and including RR states. These results, including the new disk amplitudes and couplings in both frames, are available on GitHub https://github.com/Federico-Compagnin/d3-brane-alpha2-couplings. We provide a proposal for the $(α')^2$ corrections to all orders in the string coupling by organising the disk couplings according to their $U(1)_R$ charge and proposing a modular completion using the coefficient functions derived in arXiv:2612.27028. As an application and verification, we evaluate these couplings for different background solutions. We also compute the potential of a D3-brane probe in the Klebanov-Strassler throat. The corrections cancel even upon adding a supersymmetry-breaking component to the imaginary self-dual three-form flux and adjusting the warp factor accordingly.

## Summary (pipeline, original wording)

- **Problem:** We determine the corrections at order $(α')^2$ to the bosonic Dirac-Born-Infeld and Wess-Zumino actions of a single D3-brane at disk level, up to and including four fields.
- **Method:** The M-theory calculation of the companion paper arXiv:2612.27028 determines these interactions for a restricted set of light-cone polarisations.
- **Key result:** We determine the corrections at order $(α')^2$ to the bosonic Dirac-Born-Infeld and Wess-Zumino actions of a single D3-brane at disk level, up to and including four fields.
- **Claimed novelty:** Among others, we compute novel tree-level scattering amplitudes involving massless closed-string states scattering off a flat D3-brane, up to four points and including RR states.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $(α')^2$; $(α')^2$; $U(1)_R$
- **Source:** https://arxiv.org/abs/2612.31208v1
- **Key numbers:**
  - 2612.27028 reported value — The M-theory calculation of the companion paper arXiv:2612.27028 determines these interactions for a restricted set of light-cone polarisations. (source: https://arxiv.org/abs/2612.31208v1)
  - 2612.27028 reported value — We provide a proposal for the $(α')^2$ corrections to all orders in the string coupling by organising the disk couplings according to their $U(1)_R$ charge and proposing a modular completion using the (source: https://arxiv.org/abs/2612.31208v1)

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (ising_mc)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: efficient, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We determine the corrections at order $(α')^2$ to the bosonic Dirac-Born-Infeld and Wess-Zumino actions of a single D3-brane at disk level, up to and including four fields.; To obtain a covariant action, including the worldvolume gauge field, we combine this information with T-duality, S-duality, supersymmetry Ward identities and disk amplitudes.; Among others, we compute novel tree-level scattering amplitudes involving massless closed-string states scattering off a flat D3-brane, up to four points and including RR states.; We provide a proposal for the $(α')^2$ corrections to all orders in the string coupling by organising the disk couplings according to their $U(1)_R$ charge and proposing a modular completion using the coefficient functio; As an application and verification, we evaluate these couplings for different background solutions.; We also compute the potential of a D3-brane probe in the Klebanov-Strassler throat.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `ising_mc`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-31208/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-31208/index.md#reproduction-report)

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
