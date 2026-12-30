# Quantum Simulation of Heavy Element Chemistry with the X2C Hamiltonian

- Paper: [2612.47183](https://arxiv.org/abs/2612.47183v1)
- Authors: Rishabh Bhardwaj, Cianan Conefrey-Shinozaki, Alexander Kunitsa, Diksha Dhawan, Torin F. Stetina, John Golden
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3467
- Topics: Quantum Computing & Simulation, Computational Methods, Physics-Informed ML

## Abstract

Quantum algorithms for chemistry have mostly targeted the nonrelativistic Coulomb Hamiltonian, which fails for heavy elements, where strong correlation and spin-orbit coupling require a nonperturbative treatment. The exact two-component (X2C) Hamiltonian captures relativistic effects but breaks $S^2$ and $S_z$ symmetry, requires complex-valued algebra, and reduces two-electron integral symmetry from eightfold to fourfold. These changes heavily penalize classical multireference solvers but add no qubits under standard fermion-to-qubit mappings such as Jordan-Wigner. This favors quantum simulation if compact representations and efficient algorithms keep gate counts low. We generalize block-invariant symmetry shifts (BLISS) and double factorization to complex two-electron integrals that need not be positive semidefinite. We develop signed complex double factorization ($\mathbb{C}$-XDF) for qubitization and complex compressed double factorization ($\mathbb{C}$-CDF) for near-integrable Trotterization ($\mathbb{C}$-PRINT). We also adapt fully and partially randomized Pauli evolution using a novel shared phase-gradient register. Each method absorbs the reduced symmetry at modest constant-factor cost. Using PennyLane's resource-estimation tools, we benchmark these methods for estimating the ground-state energy of the uranium dimer (U$_2$) to chemical accuracy in a classically demanding CAS(12, 52) active space. We find complementary space-time tradeoffs: qubitization minimizes total gate count ($3.30 \times 10^{10}$ Toffolis, 355 logical qubits), $\mathbb{C}$-PRINT minimizes qubit count (130 qubits, $1.53 \times 10^{11}$ Toffolis), and partial randomization minimizes coherent circuit depth (longest circuit $5.02 \times 10^8$ Toffolis, total $1.58 \times 10^{11}$, 131 qubits). U$_2$ thus emerges as a classically challenging yet cost-effective benchmark for fault-tolerant quantum computing.

## Summary (pipeline, original wording)

- **Problem:** Quantum algorithms for chemistry have mostly targeted the nonrelativistic Coulomb Hamiltonian, which fails for heavy elements, where strong correlation and spin-orbit coupling require a nonperturbative treatment.
- **Method:** We develop signed complex double factorization ($\mathbb{C}$-XDF) for qubitization and complex compressed double factorization ($\mathbb{C}$-CDF) for near-integrable Trotterization ($\mathbb{C}$-PRINT).
- **Key result:** The exact two-component (X2C) Hamiltonian captures relativistic effects but breaks $S^2$ and $S_z$ symmetry, requires complex-valued algebra, and reduces two-electron integral symmetry from eightfold to fourfold.
- **Claimed novelty:** We also adapt fully and partially randomized Pauli evolution using a novel shared phase-gradient register.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Quantum algorithms for chemistry have mostly targeted the nonrelativistic Coulomb Hamiltonian, which fails for heavy elements, where strong correlation and spin-orbit coupling require a nonperturbative treatment.
- **Datasets:** MATH
- **Equations (LaTeX):** $S^2$; $S_z$; $\mathbb{C}$
- **Source:** https://arxiv.org/abs/2612.47183v1
- **Key numbers:**
  - 12 reported value — Using PennyLane's resource-estimation tools, we benchmark these methods for estimating the ground-state energy of the uranium dimer (U$_2$) to chemical accuracy in a classically demanding CAS(12, 52)  (source: https://arxiv.org/abs/2612.47183v1)
  - 52 reported value — Using PennyLane's resource-estimation tools, we benchmark these methods for estimating the ground-state energy of the uranium dimer (U$_2$) to chemical accuracy in a classically demanding CAS(12, 52)  (source: https://arxiv.org/abs/2612.47183v1)
  - 3.3 reported value — We find complementary space-time tradeoffs: qubitization minimizes total gate count ($3.30 \times 10^{10}$ Toffolis, 355 logical qubits), $\mathbb{C}$-PRINT minimizes qubit count (130 qubits, $1.53 \t (source: https://arxiv.org/abs/2612.47183v1)
  - 10 reported value — We find complementary space-time tradeoffs: qubitization minimizes total gate count ($3.30 \times 10^{10}$ Toffolis, 355 logical qubits), $\mathbb{C}$-PRINT minimizes qubit count (130 qubits, $1.53 \t (source: https://arxiv.org/abs/2612.47183v1)
  - 10 reported value — We find complementary space-time tradeoffs: qubitization minimizes total gate count ($3.30 \times 10^{10}$ Toffolis, 355 logical qubits), $\mathbb{C}$-PRINT minimizes qubit count (130 qubits, $1.53 \t (source: https://arxiv.org/abs/2612.47183v1)
  - 355 reported value — We find complementary space-time tradeoffs: qubitization minimizes total gate count ($3.30 \times 10^{10}$ Toffolis, 355 logical qubits), $\mathbb{C}$-PRINT minimizes qubit count (130 qubits, $1.53 \t (source: https://arxiv.org/abs/2612.47183v1)

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (quantum_circuit)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (quantum_circuit); +1: practical cues: efficient, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We generalize block-invariant symmetry shifts (BLISS) and double factorization to complex two-electron integrals that need not be positive semidefinite.; We develop signed complex double factorization ($\mathbb{C}$-XDF) for qubitization and complex compressed double factorization ($\mathbb{C}$-CDF) for near-integrable Trotterization ($\mathbb{C}$-PRINT).; We also adapt fully and partially randomized Pauli evolution using a novel shared phase-gradient register.; Using PennyLane's resource-estimation tools, we benchmark these methods for estimating the ground-state energy of the uranium dimer (U$_2$) to chemical accuracy in a classically demanding CAS(12, 52) active space.; We find complementary space-time tradeoffs: qubitization minimizes total gate count ($3.30 \times 10^{10}$ Toffolis, 355 logical qubits), $\mathbb{C}$-PRINT minimizes qubit count (130 qubits, $1.53 \times 10^{11}$ Toffol
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `quantum_circuit`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-47183/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-47183/index.md#reproduction-report)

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
