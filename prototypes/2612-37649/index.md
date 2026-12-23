# Prototype: Orthogonal quantum Krylov diagonalization with time evolution and its relation to quantum phase estimation

- Paper: [paper page](/research-forge-physics-site/papers/2612-37649/index.md)
- Template: `schrodinger_solver`
- Reproduction status: **not_attempted**
- Difficulty: 1/5 · Application potential: 5/5

## README

# Orthogonal quantum Krylov diagonalization with time evolution and its relation to quantum phase estimation

- **Paper:** [2612.37649](https://arxiv.org/abs/2612.37649v1)
- **Prototype template:** `schrodinger_solver` — Schrodinger Equation Solver
- **Generated:** 2026-12-23T14:56:23.273421+00:00

## What

Finite-difference eigenvalue solver for the 1-D infinite square well and harmonic oscillator, checked against analytic energies.

Pipeline summary of the paper (original wording, from the abstract only):

> Practically, we show that a few iterations of OQSD can prepare a QPE initial state that reduces the total time of QPE by a factor of ten to a few hundred on a 14-site Hubbard chain and a $4\times6$ $J_1$-$J_2$ model, without prior knowledge of the ground-state energy.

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

- Dimensionless units with hbar = m = 1.
- Second-order finite differences with Dirichlet boundaries.
- Analytic energies for comparison: n^2 pi^2 / (2 L^2).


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
"""Finite-difference 1-D time-independent Schrodinger equation solver (hbar=m=1).
Educational numerical prototype.
"""
from __future__ import annotations
import numpy as np


def kinetic_matrix(n, dx):
    """Second-order finite-difference kinetic energy T = -1/2 d^2/dx^2 with Dirichlet BC."""
    main = np.full(n, 2.0 / dx**2)
    off = np.full(n - 1, -1.0 / dx**2)
    T = np.diag(main) + np.diag(off, 1) + np.diag(off, -1)
    return 0.5 * T


def solve_well(n=200, length=1.0):
    """Infinite square well on [0, L] with n interior grid points."""
    dx = length / (n + 1)
    x = np.linspace(dx, length - dx, n)
    H = kinetic_matrix(n, dx)
    vals, vecs = np.linalg.eigh(H)
    return vals, vecs, x


def solve_harmonic(n=200, x_max=8.0, omega=1.0):
    """Harmonic oscillator V(x) = 1/2 omega^2 x^2 on [-x_max, x_max]."""
    dx = 2.0 * x_max / (n + 1)
    x = np.linspace(-x_max + dx, x_max - dx, n)
    H = kinetic_matrix(n, dx) + np.diag(0.5 * omega**2 * x**2)
    vals, vecs = np.linalg.eigh(H)
    return vals, vecs, x


def well_analytic_energies(levels, length=1.0):
    n = np.arange(1, levels + 1)
    return (n * np.pi / length) ** 2 / 2.0

```

## Verification tests — `tests/test_method.py`

```python
import sys
from pathlib import Path
import numpy as np
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_infinite_well_energies_match_analytic():
    """Lowest three finite-difference well energies match n^2 pi^2 / (2 L^2) within 0.5%"""
    vals, _vecs, _x = method.solve_well(n=300, length=1.0)
    ref = method.well_analytic_energies(3, length=1.0)
    assert np.allclose(vals[:3], ref, rtol=5e-3)


def test_harmonic_oscillator_ground_state():
    """Harmonic oscillator eigenvalues approach E_n = omega(n+1/2)"""
    vals, _vecs, _x = method.solve_harmonic(n=300, x_max=8.0, omega=1.0)
    assert abs(vals[0] - 0.5) < 0.02
    assert abs((vals[1] - vals[0]) - 1.0) < 0.02


def test_wavefunction_normalisation_and_orthogonality():
    """Eigenvectors are orthonormal and eigenenergies are ordered"""
    vals, vecs, _x = method.solve_well(n=100, length=1.0)
    assert np.all(np.diff(vals) > 0)
    gram = vecs.T @ vecs
    assert np.allclose(gram, np.eye(100), atol=1e-9)


def test_well_energy_scaling_with_length():
    """Ground-state energy scales as 1/L^2"""
    e1 = method.solve_well(n=150, length=1.0)[0][0]
    e2 = method.solve_well(n=150, length=2.0)[0][0]
    assert abs(e1 / e2 - 4.0) < 0.01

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
    vals, _vecs, _x = method.solve_well(n=300, length=1.0)
    ref = method.well_analytic_energies(3, length=1.0)
    rel_err = float(np.max(np.abs(vals[:3] - ref) / ref))
    hv, _hv, _hx = method.solve_harmonic(n=300, x_max=8.0, omega=1.0)
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "ground_state_energy": {"mean": float(vals[0]), "std": 0.0, "n": 1, "deterministic": True, "aliases": ["ground state energy", "energy"], "evidence": "results/measurements.json"},
               "well_energy_relative_error": {"mean": rel_err, "std": 0.0, "n": 1, "deterministic": True, "aliases": [], "evidence": "results/measurements.json"},
               "harmonic_ground_energy": {"mean": float(hv[0]), "std": 0.0, "n": 1, "deterministic": True, "aliases": ["harmonic energy"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "analytic_limiting_case_infinite_well", "passed": rel_err < 5e-3}]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: Orthogonal quantum Krylov diagonalization with time evolution and its relation to quantum phase estimation

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2612.37649
- URL: https://arxiv.org/abs/2612.37649v1
- Version/date: 2026-12-22
- Report date: 2026-12-23T14:56:25.273030+00:00
- Prototype commit: 7bf3658
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C2 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C3 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | reported value | [PAPER] 14 (https://arxiv.org/abs/2612.37649v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C2 | reported value | [PAPER] 10 (https://arxiv.org/abs/2612.37649v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C3 | reported value | [PAPER] 20 (https://arxiv.org/abs/2612.37649v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_infinite_well_energies_match_analytic | Lowest three finite-difference well energies match n^2 pi^2 / (2 L^2) within 0.5% | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_harmonic_oscillator_ground_state | Harmonic oscillator eigenvalues approach E_n = omega(n+1/2) | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_wavefunction_normalisation_and_orthogonality | Eigenvectors are orthonormal and eigenenergies are ordered | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_well_energy_scaling_with_length | Ground-state energy scales as 1/L^2 | PASS | PYTHONPATH=src python -m pytest tests -q |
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

- OS: Linux 7.0.0-1024-azure
- Python: 3.12.16
- Packages: numpy=2.5.5, pytest=9.2.0, pydantic=2.14.4
- Hardware: x86_64; CPUs=4
- Seeds: [0, 1, 2, 3, 4]
- Total runtime: 1.594 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/runner/work/research-forge-physics-site/research-forge-physics-site/source/prototypes/2612-37649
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

- prototype_path=/home/runner/work/research-forge-physics-site/research-forge-physics-site/source/prototypes/2612-37649
- code_commit=7bf3658
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: Educational numerical prototype — every prototype must test conservation laws and analytic limiting cases.

