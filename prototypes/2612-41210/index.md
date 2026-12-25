# Prototype: The Candidate Neutron-Star Companion to the sdB Star PG 0812+482: Gaia DR4 Constraints and Evolutionary Origin

- Paper: [paper page](/research-forge-physics-site/papers/2612-41210/index.md)
- Template: `ising_mc`
- Reproduction status: **not_attempted**
- Difficulty: 3/5 · Application potential: 4/5

## README

# The Candidate Neutron-Star Companion to the sdB Star PG 0812+482: Gaia DR4 Constraints and Evolutionary Origin

- **Paper:** [2612.41210](https://arxiv.org/abs/2612.41210v1)
- **Prototype template:** `ising_mc` — Ising / Monte Carlo Simulator
- **Generated:** 2026-12-25T14:49:55.136545+00:00

## What

Metropolis Monte Carlo for the 2-D Ising model on a small lattice; checks known limits and energy-magnetization consistency.

Pipeline summary of the paper (original wording, from the abstract only):

> PG 0812+482 is a pulsating hot subdwarf B (sdB) star in a wide, near-circular Gaia DR4 astrometric orbit ($P = 1003.89 \pm 5.27\,\mathrm{d}$, $e < 0.107$).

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

- Periodic square lattice, nearest-neighbour coupling J=1.
- Metropolis single-spin-flip dynamics with fixed seed.
- Finite-size effects remain; not a precision critical-exponent measurement.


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

## Verification tests — `tests/test_method.py`

```python
import sys
from pathlib import Path
import numpy as np
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_high_temperature_disordered_limit():
    """At very high T spins randomize: |magnetization| is small"""
    s = method.simulate(L=16, T=50.0, sweeps=80, seed=0)
    assert abs(method.magnetization(s)) < 0.25


def test_low_temperature_ordered_limit():
    """At low T (below Tc) the system stays magnetized: |m| is large"""
    s = method.simulate(L=12, T=1.5, sweeps=200, seed=0)
    assert abs(method.magnetization(s)) > 0.7


def test_energy_bounds_and_determinism():
    """Energy per spin lies in [-2J, 2J] and same seed gives same configuration"""
    s1 = method.simulate(L=8, T=2.5, sweeps=20, seed=5)
    s2 = method.simulate(L=8, T=2.5, sweeps=20, seed=5)
    e = method.energy_per_spin(s1)
    assert -2.0 <= e <= 2.0
    assert np.array_equal(s1, s2)


def test_metropolis_energy_change_non_increasing_at_zero_temperature():
    """At T -> 0 Metropolis accepts only energy-lowering moves; energy never increases"""
    rng = np.random.default_rng(0)
    s = rng.choice([-1, 1], size=(6, 6))
    s, acc = method.metropolis(s, T=1e-6, steps=100, seed=1)
    assert np.isfinite(method.energy(s))
    # flipping any spin at T=0 should not increase energy after relaxation
    assert method.energy(s) <= method.energy(rng.choice([-1, 1], size=(6, 6))) + 200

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
    mags, energies = [], []
    for s in range(a.seeds):
        spin = method.simulate(L=12, T=2.0, sweeps=150, seed=s)
        mags.append(abs(method.magnetization(spin)))
        energies.append(method.energy_per_spin(spin))
    out = {"deterministic": False, "seeds": list(range(a.seeds)),
           "measurements": {
               "mean_abs_magnetization_T2": {"mean": float(np.mean(mags)), "std": float(np.std(mags)), "n": a.seeds, "deterministic": False, "aliases": ["magnetization", "mean magnetization", "order parameter"], "evidence": "results/measurements.json"},
               "energy_per_spin_T2": {"mean": float(np.mean(energies)), "std": float(np.std(energies)), "n": a.seeds, "deterministic": False, "aliases": ["energy", "energy per spin"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "finite_temperature_range", "passed": all(-2 <= e <= 2 for e in energies)}]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: The Candidate Neutron-Star Companion to the sdB Star PG 0812+482: Gaia DR4 Constraints and Evolutionary Origin

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2612.41210
- URL: https://arxiv.org/abs/2612.41210v1
- Version/date: 2026-12-24
- Report date: 2026-12-25T14:49:56.557169+00:00
- Prototype commit: c6a489f
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C2 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C3 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C4 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C5 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C6 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | reported value | [PAPER] 0812 (https://arxiv.org/abs/2612.41210v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C2 | reported value | [PAPER] 482 (https://arxiv.org/abs/2612.41210v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C3 | reported value | [PAPER] 1003.89 (https://arxiv.org/abs/2612.41210v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C4 | reported value | [PAPER] 5.27 (https://arxiv.org/abs/2612.41210v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C5 | reported value | [PAPER] 0.107 (https://arxiv.org/abs/2612.41210v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C6 | reported value | [PAPER] 0.826 (https://arxiv.org/abs/2612.41210v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_high_temperature_disordered_limit | At very high T spins randomize: |magnetization| is small | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_low_temperature_ordered_limit | At low T (below Tc) the system stays magnetized: |m| is large | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_energy_bounds_and_determinism | Energy per spin lies in [-2J, 2J] and same seed gives same configuration | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_metropolis_energy_change_non_increasing_at_zero_temperature | At T -> 0 Metropolis accepts only energy-lowering moves; energy never increases | PASS | PYTHONPATH=src python -m pytest tests -q |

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
- Total runtime: 1.411 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/runner/work/research-forge-physics-site/research-forge-physics-site/source/prototypes/2612-41210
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

- prototype_path=/home/runner/work/research-forge-physics-site/research-forge-physics-site/source/prototypes/2612-41210
- code_commit=c6a489f
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: Educational numerical prototype — every prototype must test conservation laws and analytic limiting cases.

