# Exponential Predictive Advantage of Qubits over Bits

- Paper: [2612.47071](https://arxiv.org/abs/2612.47071v1)
- Authors: Anubhav Chaturvedi
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A learner that keeps $q$ qubits after training can outscore the best learner with $2^{q/2}$ classical bits by exponentially many correct answers on average, although its gain in accuracy at any specified step is exponentially small. Both learners train on the same classical data and answer yes-or-no questions without feedback. We draw the questions independently from a known distribution common to all labelling rules and training samples. Four classical bits per qubit suffice to keep the gain in accuracy below one third at any one step. Keeping the expected lead below one third of an answer over the whole test takes order $2^q$ bits in the worst case. Over finite problems and test lengths, the supremum of the lead over $m$ bits is of order $\sqrt{2^q/(m\ln m)}$ for $q\le m\le 2^{(1-\varepsilon)q}$ and fixed $0<\varepsilon<1$. On a linear classification task the quantum learner attains this order in $2^q-1$ questions by probing one direction of its register at a time, even if the classical learner knows the weights before choosing what to store. If we fix the problem and give both learners the same fixed memory dimension, even the optimal total lead tends to zero as the test grows.

## Summary (pipeline, original wording)

_No summary generated._
