# The Cost of Local Readout in Amplitude-Encoded Quantum Simulations

- Paper: [2612.35380](https://arxiv.org/abs/2612.35380v1)
- Authors: Tomáš Bezděk, Tobias Köppl, Barbara Wohlmuth
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3460
- Topics: Computational Methods, Quantum Computing & Simulation, Fluid Dynamics

## Abstract

Amplitude encoding enables compact representations of high-dimensional discrete solutions and is therefore widely used in quantum algorithms for partial differential equations (PDEs). However, extracting quantities of interest without reconstructing the complete solution remains a central challenge, as readout costs may diminish the potential quantum advantage. In this work, we formulate the local readout problem as the estimation of aggregated probability mass over a prescribed region of an amplitude-encoded quantum solution. We provide a theoretical and quantitative cost comparison of classical sampling, oracle-based probability aggregation, quantum amplitude estimation, and iterative quantum amplitude estimation with respect to prescribed accuracy $\varepsilon$ and confidence $1-δ$. The theoretical analysis establishes an improvement in the accuracy dependence from $\mathcal{O}(\varepsilon^{-2}\ln(2/δ))$ for sampling-based methods to $\mathcal{O}(\varepsilon^{-1}\ln(2/δ))$ for amplitude-estimation methods. To further investigate these costs, we implement a quantum transport solver in Qrisp and verify its behavior through state-vector simulations. Numerical experiments confirm the predicted scaling of the readout costs, while circuit-resource estimates account for the complete solver--readout workflow. The resulting execution-time estimates are compared with representative coherence times of superconducting quantum hardware. Our results highlight that improved asymptotic query complexity comes at the cost of increasingly deep coherent circuits and therefore does not necessarily imply a practical execution advantage.

## Summary (pipeline, original wording)

- **Problem:** However, extracting quantities of interest without reconstructing the complete solution remains a central challenge, as readout costs may diminish the potential quantum advantage.
- **Method:** However, extracting quantities of interest without reconstructing the complete solution remains a central challenge, as readout costs may diminish the potential quantum advantage.
- **Key result:** We provide a theoretical and quantitative cost comparison of classical sampling, oracle-based probability aggregation, quantum amplitude estimation, and iterative quantum amplitude estimation with respect to prescribed accuracy $\varepsilon$ and confidence $1-δ$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, extracting quantities of interest without reconstructing the complete solution remains a central challenge, as readout costs may diminish the potential quantum advantage.
- **Datasets:** MATH
- **Equations (LaTeX):** $\varepsilon$; $1-δ$; $\mathcal{O}(\varepsilon^{-2}\ln(2/δ))$
- **Source:** https://arxiv.org/abs/2612.35380v1

## Buildability

- Method family: pinn_pde
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (pinn_pde); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (pinn_pde); +1: practical cues: practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we formulate the local readout problem as the estimation of aggregated probability mass over a prescribed region of an amplitude-encoded quantum solution.; We provide a theoretical and quantitative cost comparison of classical sampling, oracle-based probability aggregation, quantum amplitude estimation, and iterative quantum amplitude estimation with respect to prescribed a; To further investigate these costs, we implement a quantum transport solver in Qrisp and verify its behavior through state-vector simulations.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template pinn_pde
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `pinn_pde`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-35380/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-35380/index.md#reproduction-report)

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
