# Automating Coherent-Error Compensation with a Learned Quantum Compiler

- Paper: [2612.41425](https://arxiv.org/abs/2612.41425v1)
- Authors: Zian Wang, Himanshu Gupta
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Coherent errors can accumulate rapidly in quantum circuits; effective compensation requires deciding what hardware behavior to measure and how those measurements should modify a target circuit. Existing context-aware compilers rely on manually chosen diagnostics and hand-derived correction rules that may require redesign when hardware changes. We present a learning-based quantum compiler that jointly learns what to measure on the hardware and how to use those measurements to correct a target circuit. For a given circuit, a learned selector chooses a bounded set of short probes, and a graph neural network combines their measured responses with circuit structure to select legal correction actions and angles. The model supports end-to-end training from measured circuit-quality feedback, without requiring noise-model parameters or oracle probe/correction labels. Its learned policy is device-specific but shared across target circuits, amortizing training across workloads and enabling correction of unseen circuits without per-circuit retraining. We evaluate the full method using hardware-derived local training followed by fixed-weight deployment on three IBM Heron r2 QPUs under later hardware states. On 32 held-out 11-qubit circuits per device, the method reduces mean residual state infidelity by factors of $1.7\times$ to $3.0\times$ relative to no correction and achieves higher mean fidelity than dynamical decoupling and the tested CA-EC implementation. Separately, a reduced-budget experiment demonstrates that live QPU measurements can train the model from random initialization, improving fidelity over no correction on all 32 held-out circuits.

## Summary (pipeline, original wording)

_No summary generated._
