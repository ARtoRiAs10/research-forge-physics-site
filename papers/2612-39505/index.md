# Two-dimensional brickwork circuits form approximate unitary 2-designs in logarithmic depth

- Paper: [2612.39505](https://arxiv.org/abs/2612.39505v1)
- Authors: Gyungmin Cho, Byeongseon Go, Hyunseok Jeong, Youngrong Lim, Changhun Oh
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.3165
- Topics: Condensed Matter, Quantum Computing & Simulation

## Abstract

We investigate how rapidly two-dimensional brickwork circuits composed of independent Haar-random two-qubit gates reproduce the second moments of the Haar measure. We prove that the optimal depth required to form a relative-error $ε_{\mathrm{des}}$-approximate unitary $2$-design on an $n$-qubit square lattice is $Θ(\log(n/ε_{\mathrm{des}}))$. This also establishes the optimal anticoncentration depth of $Θ(\log n)$, resolving an open problem for two-dimensional brickwork circuits. Our upper bound extends to a broad class of interaction graphs with polynomial growth, including lattices in any fixed spatial dimension. Our matching lower bound holds even for the expected circuit depth under arbitrary connectivity and arbitrary distributions over pairing schedules. Finally, we show that even circuit ensembles with identical single-layer distributions can exhibit substantially different design depths. At fixed accuracy, applying the four brickwork layers in a uniformly random order within each block suffices for logarithmic depth, whereas sampling them independently requires at least linear depth.

## Summary (pipeline, original wording)

- **Problem:** This also establishes the optimal anticoncentration depth of $Θ(\log n)$, resolving an open problem for two-dimensional brickwork circuits.
- **Method:** Finally, we show that even circuit ensembles with identical single-layer distributions can exhibit substantially different design depths.
- **Key result:** We prove that the optimal depth required to form a relative-error $ε_{\mathrm{des}}$-approximate unitary $2$-design on an $n$-qubit square lattice is $Θ(\log(n/ε_{\mathrm{des}}))$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $ε_{\mathrm{des}}$; $-design on an$; $-qubit square lattice is$
- **Source:** https://arxiv.org/abs/2612.39505v1

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (quantum_circuit); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (quantum_circuit); +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We investigate how rapidly two-dimensional brickwork circuits composed of independent Haar-random two-qubit gates reproduce the second moments of the Haar measure.; We prove that the optimal depth required to form a relative-error $ε_{\mathrm{des}}$-approximate unitary $2$-design on an $n$-qubit square lattice is $Θ(\log(n/ε_{\mathrm{des}}))$.; Finally, we show that even circuit ensembles with identical single-layer distributions can exhibit substantially different design depths.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `quantum_circuit`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-39505/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-39505/index.md#reproduction-report)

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
