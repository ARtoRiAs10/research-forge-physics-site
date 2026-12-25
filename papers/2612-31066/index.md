# Osculatory Depth and Contact Loci of Multiqubit States

- Paper: [2612.31066](https://arxiv.org/abs/2612.31066v1)
- Authors: Charlie Petitjean, Frédéric Holweck
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #28 · Score: 0.3313
- Topics: Quantum Computing & Simulation

## Abstract

We introduce a new geometric invariant of pure multiqubit states, called the osculatory depth, using the higher-order dual filtration of the Segre variety of fully separable states. By exploiting the symplectic self-duality of the local two-dimensional representations, we establish an order-reversing correspondence between higher duals and osculating varieties. We show that the osculatory depth is equal to the maximal multiplicity of the hyperplane section defined by the state along the Segre variety, minus one. We refine this invariant by higher contact loci, obtained from the successive jet equations of the hyperplane section and encoding the separable points where a prescribed contact order is achieved. Closed formulas are derived for separable, W, GHZ, and Dicke states. An exact affine-chart algorithm is then used to compute the contact filtration for the eight four-qubit nullcone orbit types, up to qubit permutations, and for five selected five-qubit states.

## Summary (pipeline, original wording)

- **Problem:** We introduce a new geometric invariant of pure multiqubit states, called the osculatory depth, using the higher-order dual filtration of the Segre variety of fully separable states.
- **Method:** We introduce a new geometric invariant of pure multiqubit states, called the osculatory depth, using the higher-order dual filtration of the Segre variety of fully separable states.
- **Key result:** We refine this invariant by higher contact loci, obtained from the successive jet equations of the hyperplane section and encoding the separable points where a prescribed contact order is achieved.
- **Claimed novelty:** We introduce a new geometric invariant of pure multiqubit states, called the osculatory depth, using the higher-order dual filtration of the Segre variety of fully separable states.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31066v1

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (quantum_circuit); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (quantum_circuit)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce a new geometric invariant of pure multiqubit states, called the osculatory depth, using the higher-order dual filtration of the Segre variety of fully separable states.; By exploiting the symplectic self-duality of the local two-dimensional representations, we establish an order-reversing correspondence between higher duals and osculating varieties.; We show that the osculatory depth is equal to the maximal multiplicity of the hyperplane section defined by the state along the Segre variety, minus one.; We refine this invariant by higher contact loci, obtained from the successive jet equations of the hyperplane section and encoding the separable points where a prescribed contact order is achieved.; An exact affine-chart algorithm is then used to compute the contact filtration for the eight four-qubit nullcone orbit types, up to qubit permutations, and for five selected five-qubit states.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `quantum_circuit`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-31066/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-31066/index.md#reproduction-report)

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
