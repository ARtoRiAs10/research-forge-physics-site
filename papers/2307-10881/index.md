# A Circular Restricted n-body Problem

- Paper: [2307.10881](https://arxiv.org/abs/2307.10881v1)
- Authors: Rodolfo Batista Negri, Antonio Fernando Bertachini de Almeida Prado
- Published: 2023-07-20 · Venue: NEGRI, Rodolfo Batista; PRADO, Antônio FBA. Circular Restricted n-Body Problem. Journal of Guidance, Control, and Dynamics, v. 45, n. 7, p. 1357-1364, 2022
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.0554
- Topics: Astrophysics

## Abstract

This paper introduces the Circular Restricted n-Body Problem (CRNBP), an extension of the bicircular restricted four-body problem (BCR4BP) designed to describe the dynamics of an n-body system. In the CRNBP, each massive body in the system is constrained to follow a Keplerian motion, similar to the BCR4BP's artificial constraint. The CRNBP is an efficient alternative for trajectory design in multiple-body systems, particularly for outer planetary systems, as it requires integrating only six first-order ordinary differential equations compared to the 6N equations in an ephemerides model. By reproducing complex dynamical behaviors observed in ephemerides n-body problems, we demonstrate the structural stability of the CRNBP. Additionally, we propose a straightforward approach to relate the CRNBP with ephemerides, enabling the exploration of trajectory design possibilities before committing to a dedicated ephemerides analysis. This allows for the identification of general dynamical behaviors and provides valuable insights into the dynamics of multiple body systems. Finally, illustrative examples highlight the richness of trajectories and potential advantages of using the CRNBP for designing complex trajectories in outer planetary systems. The CRNBP proves to be a valuable tool for preliminary trajectory design, facilitating the identification of low-energy trajectories and providing a foundation for further exploration in future dedicated studies.

## Summary (pipeline, original wording)

- **Problem:** This paper introduces the Circular Restricted n-Body Problem (CRNBP), an extension of the bicircular restricted four-body problem (BCR4BP) designed to describe the dynamics of an n-body system.
- **Method:** This paper introduces the Circular Restricted n-Body Problem (CRNBP), an extension of the bicircular restricted four-body problem (BCR4BP) designed to describe the dynamics of an n-body system.
- **Key result:** This paper introduces the Circular Restricted n-Body Problem (CRNBP), an extension of the bicircular restricted four-body problem (BCR4BP) designed to describe the dynamics of an n-body system.
- **Claimed novelty:** The CRNBP is an efficient alternative for trajectory design in multiple-body systems, particularly for outer planetary systems, as it requires integrating only six first-order ordinary differential equations compared to the 6N equations in an ephemerides model.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2307.10881v1

## Buildability

- Method family: nbody_integrator
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (nbody_integrator); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (nbody_integrator); +1: practical cues: efficient, design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The CRNBP is an efficient alternative for trajectory design in multiple-body systems, particularly for outer planetary systems, as it requires integrating only six first-order ordinary differential equations compared to ; By reproducing complex dynamical behaviors observed in ephemerides n-body problems, we demonstrate the structural stability of the CRNBP.; Additionally, we propose a straightforward approach to relate the CRNBP with ephemerides, enabling the exploration of trajectory design possibilities before committing to a dedicated ephemerides analysis.; Finally, illustrative examples highlight the richness of trajectories and potential advantages of using the CRNBP for designing complex trajectories in outer planetary systems.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template nbody_integrator
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `nbody_integrator`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2307-10881/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2307-10881/index.md#reproduction-report)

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
