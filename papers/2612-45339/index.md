# Fast Learning Requires Good Memory, Even Quantum Memory: A Tight Time-Space Lower Bound for Parity Learning

- Paper: [2612.45339](https://arxiv.org/abs/2612.45339v1)
- Authors: Yassine Hamoudi, Frédéric Magniez, Thomas Vidick, Pei Wu
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.4266
- Topics: Quantum Computing & Simulation

## Abstract

We study the problem of learning an unknown string $x\in\mathbb{F}_2^n$ from a stream of classical samples, each a random linear equation $a\cdot x=b$ satisfied by $x$. We prove that a learner whose memory consists of at most $n^2/10$ qubits in total finds $x$ with exponentially small probability, even after observing $2^{cn}$ samples, for a constant $c>0$. Previously, such a quadratic lower bound on the memory was known only for classical memory, by a theorem of Raz (FOCS 2016, JACM 2019), and for classical-quantum hybrid memory with at most $δn$ qubits for a small constant $δ>0$, by a result of Liu, Raz and Zhan (STOC 2023). Our proof treats classical and quantum memory alike. It compares the learner with a simulated process in which the memory could have been prepared from a hidden system of at most $n/4$ linear equations satisfied by $x$. Before each sample, the simulated process forgets some of the equations and redraws $x$ among the solutions of the rest, in order to make room in the hidden system for the next sample. We show that the joint state of $x$ and the memory remains exponentially close in the two processes. Since in the simulated process the memory depends on $x$ only through the hidden system, and $x$ is uniform over at least $2^{3n/4}$ candidates conditioned on this system, the learner outputs $x$ with exponentially small probability.

## Summary (pipeline, original wording)

- **Problem:** We study the problem of learning an unknown string $x\in\mathbb{F}_2^n$ from a stream of classical samples, each a random linear equation $a\cdot x=b$ satisfied by $x$.
- **Method:** We show that the joint state of $x$ and the memory remains exponentially close in the two processes.
- **Key result:** We study the problem of learning an unknown string $x\in\mathbb{F}_2^n$ from a stream of classical samples, each a random linear equation $a\cdot x=b$ satisfied by $x$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** We show that the joint state of $x$ and the memory remains exponentially close in the two processes.
- **Datasets:** MATH
- **Equations (LaTeX):** $x\in\mathbb{F}_2^n$; $a\cdot x=b$; $. We prove that a learner whose memory consists of at most$
- **Source:** https://arxiv.org/abs/2612.45339v1
- **Key numbers:**
  - 10 reported value — We prove that a learner whose memory consists of at most $n^2/10$ qubits in total finds $x$ with exponentially small probability, even after observing $2^{cn}$ samples, for a constant $c>0$. (source: https://arxiv.org/abs/2612.45339v1)
  - 2016 reported value — Previously, such a quadratic lower bound on the memory was known only for classical memory, by a theorem of Raz (FOCS 2016, JACM 2019), and for classical-quantum hybrid memory with at most $δn$ qubits (source: https://arxiv.org/abs/2612.45339v1)
  - 2019 reported value — Previously, such a quadratic lower bound on the memory was known only for classical memory, by a theorem of Raz (FOCS 2016, JACM 2019), and for classical-quantum hybrid memory with at most $δn$ qubits (source: https://arxiv.org/abs/2612.45339v1)
  - 2023 reported value — Previously, such a quadratic lower bound on the memory was known only for classical memory, by a theorem of Raz (FOCS 2016, JACM 2019), and for classical-quantum hybrid memory with at most $δn$ qubits (source: https://arxiv.org/abs/2612.45339v1)

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (quantum_circuit)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (quantum_circuit); +1: practical cues: fast
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We study the problem of learning an unknown string $x\in\mathbb{F}_2^n$ from a stream of classical samples, each a random linear equation $a\cdot x=b$ satisfied by $x$.; We prove that a learner whose memory consists of at most $n^2/10$ qubits in total finds $x$ with exponentially small probability, even after observing $2^{cn}$ samples, for a constant $c>0$.; Previously, such a quadratic lower bound on the memory was known only for classical memory, by a theorem of Raz (FOCS 2016, JACM 2019), and for classical-quantum hybrid memory with at most $δn$ qubits for a small constan; It compares the learner with a simulated process in which the memory could have been prepared from a hidden system of at most $n/4$ linear equations satisfied by $x$.; Before each sample, the simulated process forgets some of the equations and redraws $x$ among the solutions of the rest, in order to make room in the hidden system for the next sample.; We show that the joint state of $x$ and the memory remains exponentially close in the two processes.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `quantum_circuit`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-physics-site/prototypes/2612-45339/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-physics-site/prototypes/2612-45339/index.md#reproduction-report)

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
