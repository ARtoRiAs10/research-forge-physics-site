# Anisotropic planetary fluids

- Paper: [2612.47107](https://arxiv.org/abs/2612.47107v1)
- Authors: Ian Tice
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #27 · Score: 0.3325
- Topics: Fluid Dynamics, Physics-Informed ML, Astrophysics

## Abstract

We develop mathematical models of planetary fluids based on rational continuum mechanics. To incorporate the direction-dependent viscosity effects observed in shallow geophysical flows without relying on ad hoc modifications to the Navier-Stokes system, we model the fluid as a material continuum with an effective local symmetry group given by $O_n(3) = \{R \in O(3) \mid Rn = n \}$, the stabilizer of the planetary surface normal $n$. We derive thermodynamically consistent anisotropic viscous stress tensors and heat fluxes for both incompressible and compressible fluids, and we identify novel viscosity mechanisms not present in the ad hoc modifications. We then use the resulting anisotropic fluid models to formulate free boundary problems with shallow layers of fluid lying above a rigid rotating planetary body, with shallowness measured by a dimensionless parameter $\varepsilon >0$. To evaluate formal asymptotic limits as $\varepsilon\to 0$, we pull the free boundary problems back to a fixed vector bundle over an $\varepsilon$-independent domain. The limits split into three distinct regimes. Regimes (I) and (II) yield geometric PDE systems governed by covariant differential operators over the curved planetary surface: (I) an $O(1)$ gravity limit produces a system in which the free surface does not contribute a hydrostatic bulk force, while (II) an $O(\varepsilon^{-1})$ gravity limit over a gravitational equipotential restores this bulk contribution. Regime (III) executes a localized expanding-geometry limit over an effective geopotential surface, collapsing the geometric operators to recover a generalized Euclidean primitive system with an $f$-plane Coriolis approximation. Across all three limits, the free boundary formulation avoids the depth-integrated horizontal constraints and nonlocal Lagrange multipliers inherent to rigid lid models.

## Summary (pipeline, original wording)

- **Problem:** We then use the resulting anisotropic fluid models to formulate free boundary problems with shallow layers of fluid lying above a rigid rotating planetary body, with shallowness measured by a dimensionless parameter $\varepsilon >0$.
- **Method:** We develop mathematical models of planetary fluids based on rational continuum mechanics.
- **Key result:** To incorporate the direction-dependent viscosity effects observed in shallow geophysical flows without relying on ad hoc modifications to the Navier-Stokes system, we model the fluid as a material continuum with an effective local symmetry group given by $O_n(3) = \{R \in O(3) \mid Rn = n \}$, the stabilizer of the planetary surface normal $n$.
- **Claimed novelty:** We derive thermodynamically consistent anisotropic viscous stress tensors and heat fluxes for both incompressible and compressible fluids, and we identify novel viscosity mechanisms not present in the ad hoc modifications.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $O_n(3) = \{R \in O(3) \mid Rn = n \}$; $\varepsilon >0$; $\varepsilon\to 0$
- **Source:** https://arxiv.org/abs/2612.47107v1

## Buildability

- Method family: nbody_integrator
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (nbody_integrator); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (nbody_integrator)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We develop mathematical models of planetary fluids based on rational continuum mechanics.; To incorporate the direction-dependent viscosity effects observed in shallow geophysical flows without relying on ad hoc modifications to the Navier-Stokes system, we model the fluid as a material continuum with an effec; We derive thermodynamically consistent anisotropic viscous stress tensors and heat fluxes for both incompressible and compressible fluids, and we identify novel viscosity mechanisms not present in the ad hoc modification; We then use the resulting anisotropic fluid models to formulate free boundary problems with shallow layers of fluid lying above a rigid rotating planetary body, with shallowness measured by a dimensionless parameter $\va; To evaluate formal asymptotic limits as $\varepsilon\to 0$, we pull the free boundary problems back to a fixed vector bundle over an $\varepsilon$-independent domain.; Regimes (I) and (II) yield geometric PDE systems governed by covariant differential operators over the curved planetary surface: (I) an $O(1)$ gravity limit produces a system in which the free surface does not contribute
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template nbody_integrator
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `nbody_integrator`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-47107/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-47107/index.md#reproduction-report)

```python
"""Symplectic velocity-Verlet gravitational N-body integrator (dimensionless G=1).
Educational numerical prototype.
"""
from __future__ import annotations
import numpy as np

G = 1.0
SOFTENING = 1e-4


def accelerations(pos, mass):
    n = len(pos)
    acc = np.zeros_like(pos)
    for i in range(n):
        for j in range(i + 1, n):
            d = pos[j] - pos[i]
            r2 = float(np.dot(d, d)) + SOFTENING
            r3 = r2 ** 1.5
            f = G * d / r3
            acc[i] += mass[j] * f
            acc[j] -= mass[i] * f
    return acc


def total_energy(pos, vel, mass):
    ke = 0.5 * float(np.sum(mass * np.sum(vel * vel, axis=1)))
    pe = 0.0
    n = len(pos)
    for i in range(n):
        for j in range(i + 1, n):
            r = float(np.linalg.norm(pos[j] - pos[i]))
            pe -= G * mass[i] * mass[j] / r
    return ke + pe


def total_momentum(vel, mass):
    return np.sum(mass[:, None] * vel, axis=0)


def velocity_verlet(pos, vel, mass, dt=0.001, steps=1000):
    pos = np.asarray(pos, dtype=float).copy()
    vel = np.asarray(vel, dtype=float).copy()
    mass = np.asarray(mass, dtype=float)
    acc = accelerations(pos, mass)
    energies = [total_energy(pos, vel, mass)]
    for _ in range(steps):
        vel = vel + 0.5 * dt * acc
        pos = pos + dt * vel
        acc = accelerations(pos, mass)
        vel = vel + 0.5 * dt * acc
        energies.append(total_energy(pos, vel, mass))
    return pos, vel, np.array(energies)


def circular_orbit(separation=1.0, m1=1.0, m2=1.0):
    """Two-body circular orbit initial conditions in the barycentric frame."""
    total = m1 + m2
    r1 = separation * m2 / total
    r2 = separation * m1 / total
    omega = np.sqrt(G * total / separation**3)
    pos = np.array([[-r1, 0.0], [r2, 0.0]])
    vel = np.array([[0.0, -omega * r1], [0.0, omega * r2]])
    return pos, vel, np.array([m1, m2]), 2 * np.pi / omega
```
