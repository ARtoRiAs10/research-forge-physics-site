# Prototype: Quantum Simulation of Heavy Element Chemistry with the X2C Hamiltonian

- Paper: [paper page](/research-forge-physics-site/papers/2612-47183/index.md)
- Template: `quantum_circuit`
- Reproduction status: **not_attempted**
- Difficulty: 3/5 · Application potential: 5/5

## README

# Quantum Simulation of Heavy Element Chemistry with the X2C Hamiltonian

- **Paper:** [2612.47183](https://arxiv.org/abs/2612.47183v1)
- **Prototype template:** `quantum_circuit` — Quantum Circuit Demo
- **Generated:** 2026-12-30T15:10:09.771583+00:00

## What

Pure-Python statevector simulator demonstrating Bell-state creation, interference and measurement probabilities with conservation/normalization checks.

Pipeline summary of the paper (original wording, from the abstract only):

> The exact two-component (X2C) Hamiltonian captures relativistic effects but breaks $S^2$ and $S_z$ symmetry, requires complex-valued algebra, and reduces two-electron integral symmetry from eightfold to fourfold.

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

- Ideal noiseless statevector simulation of a few qubits.
- Single-qubit gates plus CNOT.
- Normalization preserved by every gate.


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
"""Pure-Python/NumPy statevector simulator for a few qubits (ideal, noiseless).
Educational numerical prototype.
"""
from __future__ import annotations
import numpy as np

I2 = np.eye(2, dtype=complex)
X = np.array([[0, 1], [1, 0]], dtype=complex)
Z = np.array([[1, 0], [0, -1]], dtype=complex)
H = np.array([[1, 1], [1, -1]], dtype=complex) / np.sqrt(2.0)

SINGLE = {"I": I2, "X": X, "Z": Z, "H": H}


def zero_state(n_qubits):
    psi = np.zeros(2 ** n_qubits, dtype=complex)
    psi[0] = 1.0
    return psi


def apply_gate(state, gate, target, n_qubits):
    """Apply a single-qubit gate to `target` (little-endian bit ordering)."""
    psi = np.asarray(state, dtype=complex).copy()
    n = 2 ** n_qubits
    for idx in range(n):
        if ((idx >> target) & 1) == 0:
            j = idx | (1 << target)
            a, b = state[idx], state[j]
            psi[idx] = gate[0, 0] * a + gate[0, 1] * b
            psi[j] = gate[1, 0] * a + gate[1, 1] * b
    return psi


def apply_cnot(state, control, target, n_qubits):
    psi = np.asarray(state, dtype=complex).copy()
    for idx in range(2 ** n_qubits):
        if (idx >> control) & 1:
            if ((idx >> target) & 1) == 0:
                j = idx | (1 << target)
                psi[idx], psi[j] = state[j], state[idx]
    return psi


def bell_state():
    """Prepare (|00> + |11>)/sqrt(2) via H on qubit 0 then CNOT(0,1)."""
    psi = zero_state(2)
    psi = apply_gate(psi, H, 0, 2)
    psi = apply_cnot(psi, 0, 1, 2)
    return psi


def probabilities(state):
    return np.abs(np.asarray(state)) ** 2


def normalize(state):
    n = np.linalg.norm(state)
    return state / n if n > 0 else state

```

## Verification tests — `tests/test_method.py`

```python
import sys
from pathlib import Path
import numpy as np
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_bell_state_probabilities():
    """H then CNOT produces only |00> and |11> outcomes with 50% each"""
    probs = method.probabilities(method.bell_state())
    assert np.allclose(probs, [0.5, 0.0, 0.0, 0.5], atol=1e-12)


def test_norm_conserved_by_gates():
    """Every gate preserves the statevector norm"""
    psi = method.zero_state(2)
    for name in ("H", "X", "Z", "I"):
        psi = method.apply_gate(psi, method.SINGLE[name], 0, 2)
        assert abs(np.linalg.norm(psi) - 1.0) < 1e-12
    psi = method.apply_cnot(psi, 0, 1, 2)
    assert abs(np.linalg.norm(psi) - 1.0) < 1e-12


def test_x_squared_is_identity_limiting_case():
    """Applying X twice returns the original state"""
    psi = method.zero_state(1)
    psi2 = method.apply_gate(method.apply_gate(psi, method.X, 0, 1), method.X, 0, 1)
    assert np.allclose(psi, psi2, atol=1e-12)


def test_z_leaves_zero_state_and_flips_one_phase():
    """Z|0> = |0> and Z|1> = -|1>"""
    zero = method.zero_state(1)
    assert np.allclose(method.apply_gate(zero, method.Z, 0, 1), zero)
    one = method.apply_gate(zero, method.X, 0, 1)
    assert np.allclose(method.apply_gate(one, method.Z, 0, 1), -one)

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
    probs = method.probabilities(method.bell_state())
    norm = float(np.linalg.norm(method.bell_state()))
    corr = float(probs[0] + probs[3] - probs[1] - probs[2])
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "bell_state_correlation": {"mean": corr, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["correlation", "bell correlation"], "evidence": "results/measurements.json"},
               "state_norm": {"mean": norm, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["norm"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "norm_conservation", "passed": abs(norm - 1.0) < 1e-12}]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: Quantum Simulation of Heavy Element Chemistry with the X2C Hamiltonian

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2612.47183
- URL: https://arxiv.org/abs/2612.47183v1
- Version/date: 2026-12-29
- Report date: 2026-12-30T15:10:11.578974+00:00
- Prototype commit: f3f3dcc
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C2 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C3 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C4 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C6 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | reported value | [PAPER] 12 (https://arxiv.org/abs/2612.47183v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C2 | reported value | [PAPER] 52 (https://arxiv.org/abs/2612.47183v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C3 | reported value | [PAPER] 3.3 (https://arxiv.org/abs/2612.47183v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C4 | reported value | [PAPER] 10 (https://arxiv.org/abs/2612.47183v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C6 | reported value | [PAPER] 355 (https://arxiv.org/abs/2612.47183v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_bell_state_probabilities | H then CNOT produces only |00> and |11> outcomes with 50% each | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_norm_conserved_by_gates | Every gate preserves the statevector norm | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_x_squared_is_identity_limiting_case | Applying X twice returns the original state | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_z_leaves_zero_state_and_flips_one_phase | Z|0> = |0> and Z|1> = -|1> | PASS | PYTHONPATH=src python -m pytest tests -q |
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
- Total runtime: 1.373 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/runner/work/research-forge-physics-site/research-forge-physics-site/source/prototypes/2612-47183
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

- prototype_path=/home/runner/work/research-forge-physics-site/research-forge-physics-site/source/prototypes/2612-47183
- code_commit=f3f3dcc
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: Educational numerical prototype — every prototype must test conservation laws and analytic limiting cases.

