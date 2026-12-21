# Q-gen: A Parameterized Quantum Circuit Generator

- Paper: [2407.18697](https://arxiv.org/abs/2407.18697v2)
- Authors: Yikai Mao, Shaswot Shresthamali, Masaaki Kondo
- Published: 2024-07-26 · Venue: IEEE Transactions on Quantum Engineering (2025)
- Citations: 0 (0 influential)
- Rank: #1 · Score: 0.2042
- Topics: Quantum Computing & Simulation, Computational Methods, Fluid Dynamics

## Abstract

Unlike most classical algorithms that take an input and give the solution directly as an output, quantum algorithms produce a quantum circuit that works as an indirect solution to computationally hard problems. In the full quantum computing workflow, most data processing remains in the classical domain except for running the quantum circuit in the quantum processor. This leaves massive opportunities for classical automation and optimization toward future utilization of quantum computing. We kickstart the first step in this direction by introducing Q-gen, a high-level, parameterized quantum circuit generator incorporating 15 realistic quantum algorithms. Each customized generation function comes with algorithmspecific parameters beyond the number of qubits, providing a large generation volume with high circuit variability. To demonstrate the functionality of Q-gen, we organize the algorithms into 5 hierarchical systems and generate a quantum circuit dataset accompanied by their measurement histograms and state vectors. This dataset enables researchers to statistically analyze the structure, complexity, and performance of large-scale quantum circuits, or quickly train novel machine learning models without worrying about the exponentially growing simulation time. Q-gen is an open-source and multipurpose project that serves as the entrance for users with a classical computer science background to dive into the world of quantum computing.

## Summary (pipeline, original wording)

- **Problem:** Unlike most classical algorithms that take an input and give the solution directly as an output, quantum algorithms produce a quantum circuit that works as an indirect solution to computationally hard problems.
- **Method:** In the full quantum computing workflow, most data processing remains in the classical domain except for running the quantum circuit in the quantum processor.
- **Key result:** We kickstart the first step in this direction by introducing Q-gen, a high-level, parameterized quantum circuit generator incorporating 15 realistic quantum algorithms.
- **Claimed novelty:** We kickstart the first step in this direction by introducing Q-gen, a high-level, parameterized quantum circuit generator incorporating 15 realistic quantum algorithms.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** In the full quantum computing workflow, most data processing remains in the classical domain except for running the quantum circuit in the quantum processor.
- **Datasets:** This
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2407.18697v2
- **Key numbers:**
  - 15 reported value — We kickstart the first step in this direction by introducing Q-gen, a high-level, parameterized quantum circuit generator incorporating 15 realistic quantum algorithms. (source: https://arxiv.org/abs/2407.18697v2)

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (quantum_circuit)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (quantum_circuit); +1: practical cues: optimization, open-source
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We kickstart the first step in this direction by introducing Q-gen, a high-level, parameterized quantum circuit generator incorporating 15 realistic quantum algorithms.; To demonstrate the functionality of Q-gen, we organize the algorithms into 5 hierarchical systems and generate a quantum circuit dataset accompanied by their measurement histograms and state vectors.
- Inputs: paper abstract and metadata; dataset: This; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `quantum_circuit`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2407-18697/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2407-18697/index.md#reproduction-report)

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
