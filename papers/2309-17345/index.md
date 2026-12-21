# Physics-Informed Neural Network for the Transient Diffusivity Equation in Reservoir Engineering

- Paper: [2309.17345](https://arxiv.org/abs/2309.17345v3)
- Authors: Daniel Badawi, Eduardo Gildin
- Published: 2023-09-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #7 · Score: 0.0727
- Topics: Physics-Informed ML, Computational Methods, Fluid Dynamics

## Abstract

Physics-Informed machine learning models have recently emerged with some interesting and unique features that can be applied to reservoir engineering. In particular, physics-informed neural networks (PINN) leverage the fact that neural networks are a type of universal function approximators that can embed the knowledge of any physical laws that govern a given data-set in the learning process, and can be described by partial differential equations. The transient diffusivity equation is a fundamental equation in reservoir engineering and the general solution to this equation forms the basis for Pressure Transient Analysis (PTA). The diffusivity equation is derived by combining three physical principles, the continuity equation, Darcy's equation, and the equation of state for a slightly compressible liquid. Obtaining general solutions to this equation is imperative to understand flow regimes in porous media. Analytical solutions of the transient diffusivity equation are usually hard to obtain due to the stiff nature of the equation caused by the steep gradients of the pressure near the well. In this work we apply physics-informed neural networks to the one and two dimensional diffusivity equation and demonstrate that decomposing the space domain into very few subdomains can overcome the stiffness problem of the equation. Additionally, we demonstrate that the inverse capabilities of PINNs can estimate missing physics such as permeability and distance from sealing boundary similar to buildup tests without shutting in the well.

## Summary (pipeline, original wording)

- **Problem:** In this work we apply physics-informed neural networks to the one and two dimensional diffusivity equation and demonstrate that decomposing the space domain into very few subdomains can overcome the stiffness problem of the equation.
- **Method:** In particular, physics-informed neural networks (PINN) leverage the fact that neural networks are a type of universal function approximators that can embed the knowledge of any physical laws that govern a given data-set in the learning process, and can be described by partial differential equations.
- **Key result:** Additionally, we demonstrate that the inverse capabilities of PINNs can estimate missing physics such as permeability and distance from sealing boundary similar to buildup tests without shutting in the well.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2309.17345v3

## Buildability

- Method family: pinn_pde
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (pinn_pde); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (pinn_pde)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In particular, physics-informed neural networks (PINN) leverage the fact that neural networks are a type of universal function approximators that can embed the knowledge of any physical laws that govern a given data-set ; The diffusivity equation is derived by combining three physical principles, the continuity equation, Darcy's equation, and the equation of state for a slightly compressible liquid.; Analytical solutions of the transient diffusivity equation are usually hard to obtain due to the stiff nature of the equation caused by the steep gradients of the pressure near the well.; In this work we apply physics-informed neural networks to the one and two dimensional diffusivity equation and demonstrate that decomposing the space domain into very few subdomains can overcome the stiffness problem of ; Additionally, we demonstrate that the inverse capabilities of PINNs can estimate missing physics such as permeability and distance from sealing boundary similar to buildup tests without shutting in the well.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template pinn_pde
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `pinn_pde`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2309-17345/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2309-17345/index.md#reproduction-report)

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
