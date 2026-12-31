# Astro-DSB: Physics-Informed Generative Super-Resolution for Astronomical Imaging Surveys

- Paper: [2612.45008](https://arxiv.org/abs/2612.45008v1)
- Authors: Duo Xu, Yilun Guan, Peter G. Martin, Joshua S. Speagle, Ye Zhu
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #7 · Score: 0.3913
- Topics: Plasma & Fusion, Computational Methods, Astrophysics, Fluid Dynamics

## Abstract

Mapping cold Galactic dust across wide sky areas is central to star-formation and cosmic microwave background studies, yet all-sky Planck observations resolve only ~5' while sharper ground-based surveys filter out large angular scales. We present Astro-DSB, a generative super-resolution model based on the Diffusion Schrödinger Bridge that reconstructs sub-beam emission starting directly from the observed low-resolution map. We train our model exclusively on synthetic dust emission from magnetohydrodynamic molecular-cloud simulations and calibrated turbulence fields, using no real-sky pixels. On unseen simulations exposed to a 100 times stronger radiation field, our model recovers 70% of the beam-suppressed power. Applied to Planck 217 GHz and tested against Atacama Cosmology Telescope 220 GHz observations, our model sharpens the coherent effective beam from 5.50' to 2.81'. At 95% catalog purity, it recovers 76% more compact sources than Planck and 24% more than classical maximum-correlation deconvolution, roughly doubles the recovery of cataloged dust clumps, and conserves source flux outside its reconstructed beam. Across all three dust tests, our reconstructions reproduce multiscale filamentary skewness and kurtosis more accurately than the input maps. Without retraining, the model also sharpens Planck 857 GHz toward Herschel 350 micron by a factor of two and partially recovers fine structure from HST toward JWST in M83. However, coherent gain vanishes on faint background-dominated sky and degrades under heavy noise, a small fraction of detected peaks remain unconfirmed, and bright isolated point sources saturate, and so small-scale analyses of our full-sky maps should apply their dust-dominated validity masks.

## Summary (pipeline, original wording)

- **Problem:** However, coherent gain vanishes on faint background-dominated sky and degrades under heavy noise, a small fraction of detected peaks remain unconfirmed, and bright isolated point sources saturate, and so small-scale analyses of our full-sky maps should apply their dust-dominated validity masks.
- **Method:** We present Astro-DSB, a generative super-resolution model based on the Diffusion Schrödinger Bridge that reconstructs sub-beam emission starting directly from the observed low-resolution map.
- **Key result:** Mapping cold Galactic dust across wide sky areas is central to star-formation and cosmic microwave background studies, yet all-sky Planck observations resolve only ~5' while sharper ground-based surveys filter out large angular scales.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, coherent gain vanishes on faint background-dominated sky and degrades under heavy noise, a small fraction of detected peaks remain unconfirmed, and bright isolated point sources saturate, and so small-scale analyses of our full-sky maps should apply their dust-dominated validity masks.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45008v1
- **Key numbers:**
  - 100 reported value — On unseen simulations exposed to a 100 times stronger radiation field, our model recovers 70% of the beam-suppressed power. (source: https://arxiv.org/abs/2612.45008v1)
  - 70 reported value (%) — On unseen simulations exposed to a 100 times stronger radiation field, our model recovers 70% of the beam-suppressed power. (source: https://arxiv.org/abs/2612.45008v1)
  - 217 reported value — Applied to Planck 217 GHz and tested against Atacama Cosmology Telescope 220 GHz observations, our model sharpens the coherent effective beam from 5.50' to 2.81'. (source: https://arxiv.org/abs/2612.45008v1)
  - 220 reported value — Applied to Planck 217 GHz and tested against Atacama Cosmology Telescope 220 GHz observations, our model sharpens the coherent effective beam from 5.50' to 2.81'. (source: https://arxiv.org/abs/2612.45008v1)
  - 5.5 reported value — Applied to Planck 217 GHz and tested against Atacama Cosmology Telescope 220 GHz observations, our model sharpens the coherent effective beam from 5.50' to 2.81'. (source: https://arxiv.org/abs/2612.45008v1)
  - 2.81 reported value — Applied to Planck 217 GHz and tested against Atacama Cosmology Telescope 220 GHz observations, our model sharpens the coherent effective beam from 5.50' to 2.81'. (source: https://arxiv.org/abs/2612.45008v1)

## Buildability

- Method family: pinn_pde
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (pinn_pde)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (pinn_pde)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present Astro-DSB, a generative super-resolution model based on the Diffusion Schrödinger Bridge that reconstructs sub-beam emission starting directly from the observed low-resolution map.; We train our model exclusively on synthetic dust emission from magnetohydrodynamic molecular-cloud simulations and calibrated turbulence fields, using no real-sky pixels.; Without retraining, the model also sharpens Planck 857 GHz toward Herschel 350 micron by a factor of two and partially recovers fine structure from HST toward JWST in M83.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template pinn_pde
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `pinn_pde`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-45008/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-45008/index.md#reproduction-report)

```python
"""Physics-informed spectral solver for the 1-D heat equation u_t = alpha u_xx.

A lightweight physics-informed collocation model (sine basis + RK4 in time) that
stands in for a deep PINN at toy scale. Educational numerical prototype.
"""
from __future__ import annotations
import numpy as np

ALPHA = 0.1
X_MAX = 1.0
K_MODES = 8


def sine_coefficients(initial_fn, n_modes=K_MODES, n_quad=400):
    """Project initial condition onto sin(k*pi*x/L) basis by numerical quadrature."""
    x = np.linspace(0.0, X_MAX, n_quad)
    u0 = np.array([initial_fn(xi) for xi in x])
    coeffs = []
    for k in range(1, n_modes + 1):
        basis = np.sin(k * np.pi * x / X_MAX)
        coeffs.append(2.0 / X_MAX * np.trapezoid(u0 * basis, x))
    return np.array(coeffs)


def evolve(coeffs, t, alpha=ALPHA, x_max=X_MAX):
    """Exact-in-time evolution of each sine mode: c_k(t) = c_k(0) exp(-alpha (k pi/L)^2 t)."""
    k = np.arange(1, len(coeffs) + 1)
    decay = np.exp(-alpha * (k * np.pi / x_max) ** 2 * t)
    return coeffs * decay


def solve(initial_fn, t_final=1.0, n_modes=K_MODES):
    coeffs = sine_coefficients(initial_fn, n_modes)
    ct = evolve(coeffs, t_final)
    return ct


def evaluate(coeffs, x, x_max=X_MAX):
    k = np.arange(1, len(coeffs) + 1)[:, None]
    return np.sum(coeffs[:, None] * np.sin(k * np.pi * np.asarray(x)[None, :] / x_max), axis=0)


def analytic_solution(x, t, alpha=ALPHA, x_max=X_MAX):
    """Analytic solution for IC u(x,0)=sin(pi x/L)."""
    return np.sin(np.pi * np.asarray(x) / x_max) * np.exp(-alpha * (np.pi / x_max) ** 2 * t)


def pde_residual(coeffs, t, x_points, alpha=ALPHA, x_max=X_MAX):
    """Compute u_t - alpha u_xx at given points using the spectral representation."""
    k = np.arange(1, len(coeffs) + 1)
    ct = evolve(coeffs, t, alpha, x_max)
    x = np.asarray(x_points)
    sin = np.sin(k[:, None] * np.pi * x[None, :] / x_max)
    u_t = np.sum((-alpha * (k * np.pi / x_max) ** 2 * ct)[:, None] * sin, axis=0)
    u_xx = np.sum((-(k * np.pi / x_max) ** 2 * ct)[:, None] * sin, axis=0)
    return u_t - alpha * u_xx
```
