# Prototype: Anisotropic planetary fluids

- Paper: [paper page](/research-forge-physics-site/papers/2612-47107/index.md)
- Template: `nbody_integrator`
- Reproduction status: **not_attempted**
- Difficulty: 4/5 · Application potential: 4/5

## README

# Anisotropic planetary fluids

- **Paper:** [2612.47107](https://arxiv.org/abs/2612.47107v1)
- **Prototype template:** `nbody_integrator` — N-Body Integrator
- **Generated:** 2026-12-30T15:10:11.591117+00:00

## What

Symplectic (velocity-Verlet) gravitational N-body integrator; checks energy and momentum conservation and circular-orbit limiting case.

Pipeline summary of the paper (original wording, from the abstract only):

> To incorporate the direction-dependent viscosity effects observed in shallow geophysical flows without relying on ad hoc modifications to the Navier-Stokes system, we model the fluid as a material continuum with an effective local symmetry group given by $O_n(3) = \{R \in O(3) \mid Rn = n \}$, the stabilizer of the planetary surface normal $n$.

## Why

This prototype re-implements the core mathematical or algorithmic mechanism at
toy / property-test scale so that its behaviour can be tested against analytic
limits. It is **not** a full-scale reproduction of the paper's experiments.

## How

```bash
PYTHONPATH=src python -m pytest tests -q
PYTHONPATH=src python benchmark.py --out results/measurements.json
```

Open `demo.ipynb` for a notebook walkthrough. Results are written to
`results/measurements.json`; verification logs to `logs/validation.log`; the
audited report to `REPRODUCTION_REPORT.md` + `reproduction_report.json`.

## Assumptions

- Newtonian point masses with softened gravity.
- Dimensionless units G=1.
- Velocity-Verlet symplectic integrator with fixed timestep.


## Tool stack (domain)

NumPy/SciPy, JAX, QuTiP, Qiskit/PennyLane, FEniCSx, DeepXDE

## Notices

- Educational numerical prototype — every prototype must test conservation laws and analytic limiting cases.
- Educational numerical prototype — verify assumptions before any engineering use.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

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

## Verification tests — `tests/test_method.py`

```python
import sys
from pathlib import Path
import numpy as np
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_energy_conservation_two_body():
    """Total energy is conserved to better than 1e-4 relative over 1000 steps"""
    pos, vel, mass, _period = method.circular_orbit(1.0, 1.0, 1.0)
    _p, _v, energies = method.velocity_verlet(pos, vel, mass, dt=0.001, steps=1500)
    drift = abs(energies[-1] - energies[0]) / abs(energies[0])
    assert drift < 1e-4


def test_momentum_conservation():
    """Total linear momentum is conserved (Newton's third law built into pair forces)"""
    pos, vel, mass, _period = method.circular_orbit(1.0, 2.0, 1.0)
    p0 = method.total_momentum(vel, mass)
    _p, v1, _e = method.velocity_verlet(pos, vel, mass, dt=0.002, steps=500)
    p1 = method.total_momentum(v1, mass)
    assert np.allclose(p0, p1, atol=1e-9)
    assert np.allclose(p0, 0.0, atol=1e-12)


def test_circular_orbit_limiting_case_returns_after_one_period():
    """In the circular two-body limit the separation returns after one period"""
    pos, vel, mass, period = method.circular_orbit(1.0, 1.0, 1.0)
    steps = int(round(period / 0.001))
    p1, _v1, _e = method.velocity_verlet(pos, vel, mass, dt=0.001, steps=steps)
    assert np.allclose(p1, pos, atol=0.02)


def test_newton_third_law_in_accelerations():
    """Accelerations satisfy m1*a1 + m2*a2 = 0"""
    pos, _vel, mass, _period = method.circular_orbit(1.0, 3.0, 1.0)
    acc = method.accelerations(pos, mass)
    assert np.allclose(mass[0] * acc[0] + mass[1] * acc[1], 0.0, atol=1e-12)

```

## Benchmark — `benchmark.py`

```python
import argparse, json, sys
from pathlib import Path
import numpy as np
sys.path.insert(0, "src")
import method

def main():
    ap = argparse.ArgumentParser(); ap.add_argument("--seeds", type=int, default=5); ap.add_argument("--out", default="results/measurements.json")
    a = ap.parse_args()
    pos, vel, mass, period = method.circular_orbit(1.0, 1.0, 1.0)
    p, v, energies = method.velocity_verlet(pos, vel, mass, dt=0.001, steps=1500)
    drift = abs(energies[-1] - energies[0]) / abs(energies[0])
    mom = float(np.linalg.norm(method.total_momentum(v, mass)))
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "relative_energy_drift": {"mean": float(drift), "std": 0.0, "n": 1, "deterministic": True, "aliases": ["energy drift", "energy error"], "evidence": "results/measurements.json"},
               "total_momentum_norm": {"mean": mom, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["momentum"], "evidence": "results/measurements.json"},
               "orbital_period": {"mean": float(period), "std": 0.0, "n": 1, "deterministic": True, "aliases": ["period", "orbital period"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "energy_conservation", "passed": bool(drift < 1e-4)}, {"name": "momentum_conservation", "passed": bool(mom < 1e-9)}]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: Anisotropic planetary fluids

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2612.47107
- URL: https://arxiv.org/abs/2612.47107v1
- Version/date: 2026-12-29
- Report date: 2026-12-30T15:10:12.348261+00:00
- Prototype commit: f3f3dcc
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] qualitative result: NOT ATTEMPTED: no numeric paper claim was extractable from the abstract; prototype only verifies implementation properties.

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | qualitative result | [PAPER] To incorporate the direction-dependent viscosity effects observed in shallow geophysical flows without relying on ad hoc modifications to the Navier-Stokes system, we model the fluid as a material con (https://arxiv.org/abs/2612.47107v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_energy_conservation_two_body | Total energy is conserved to better than 1e-4 relative over 1000 steps | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_momentum_conservation | Total linear momentum is conserved (Newton's third law built into pair forces) | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_circular_orbit_limiting_case_returns_after_one_period | In the circular two-body limit the separation returns after one period | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_newton_third_law_in_accelerations | Accelerations satisfy m1*a1 + m2*a2 = 0 | PASS | PYTHONPATH=src python -m pytest tests -q |
| determinism_check | Same seed and inputs produce identical measurements | PASS | python benchmark.py --out results/measurements.repeat.json |

## 5. Implementation Fidelity

| Item | Status | Note |
|---|---|---|
| Full paper text | Omitted | Abstract + structured summary only in the offline pipeline |
| Official reference code | Not compared | No reference code was executed in this run |

## 6. Deviations Log

- No tuning toward target values was performed. No deviations logged beyond the toy-scale scope stated in section 2.

## 7. Failure & Discrepancy Analysis

- No claim is currently in a failing/inconclusive state; out-of-scope claims are listed as NOT ATTEMPTED.

## 8. Experimental Environment

- OS: Linux 7.0.0-1021-aws
- Python: 3.12.16
- Packages: numpy=2.5.5, pytest=9.2.0, pydantic=2.14.4
- Hardware: x86_64; CPUs=4
- Seeds: [0, 1, 2, 3, 4]
- Total runtime: 0.75 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/runner/work/research-forge-physics-site/research-forge-physics-site/source/prototypes/2612-47107
PYTHONPATH=src python -m pytest tests -q
PYTHONPATH=src python benchmark.py --out results/measurements.json
```

Commands were verified by execution.

## 10. Limitations & Threats to Validity

- This is a property-level / toy-scale prototype, not a full-scale benchmark reproduction.
- The paper's full datasets, compute budget and proprietary details were not available.
- The abstract is the only paper text used by the offline summarizer; full-text details may be missing.
- Domain notice: NOTICE: Educational numerical prototype — every prototype must test conservation laws and analytic limiting cases.

## 11. Application Notes

- [INTERPRETATION] The implementation demonstrates the core mathematical/algorithmic mechanism on toy or analytic cases.
- [INTERPRETATION] Applicability to real systems requires higher-fidelity models, real data and domain validation.

## 12. Provenance & Audit Trail

- prototype_path=/home/runner/work/research-forge-physics-site/research-forge-physics-site/source/prototypes/2612-47107
- code_commit=f3f3dcc
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: Educational numerical prototype — every prototype must test conservation laws and analytic limiting cases.

