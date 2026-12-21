# An exponential gap in fixed-block estimates of quantum capacity

- Paper: [2612.31349](https://arxiv.org/abs/2612.31349v1)
- Authors: Yuyao Jian
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #31 · Score: 0.2911
- Topics: Quantum Computing & Simulation

## Abstract

The quantum capacity of a noisy channel is the largest rate at which it can reliably transmit quantum states. Computing this rate generally requires optimizing the coherent information over blocks of channel uses. In some families no fixed block length suffices even to detect positive capacity. Here we show that a single use can locate the transmission threshold exactly while giving an exponentially poor estimate of the rate. We consider a qubit erasure channel in which a partial measurement leaks information to the environment whenever the qubit survives. As the erasure probability approaches one half from below, the capacity vanishes quadratically in the distance to threshold. At every fixed block length the maximum coherent information per use stays positive but vanishes exponentially in the inverse distance. For one member of this family, even the optimal two-use input gives less than $10^{-14}$ of capacity. A mixture of the vacuum and a single excitation spread over 1,805 sites gives more than 85 per cent. Removing coherence between the sites preserves all one-site states but makes the coherent information negative.

## Summary (pipeline, original wording)

- **Problem:** We consider a qubit erasure channel in which a partial measurement leaks information to the environment whenever the qubit survives.
- **Method:** Here we show that a single use can locate the transmission threshold exactly while giving an exponentially poor estimate of the rate.
- **Key result:** For one member of this family, even the optimal two-use input gives less than $10^{-14}$ of capacity.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** We consider a qubit erasure channel in which a partial measurement leaks information to the environment whenever the qubit survives.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $10^{-14}$
- **Source:** https://arxiv.org/abs/2612.31349v1
- **Key numbers:**
  - 10 reported value — For one member of this family, even the optimal two-use input gives less than $10^{-14}$ of capacity. (source: https://arxiv.org/abs/2612.31349v1)
  - 14 reported value — For one member of this family, even the optimal two-use input gives less than $10^{-14}$ of capacity. (source: https://arxiv.org/abs/2612.31349v1)
  - 805 reported value — A mixture of the vacuum and a single excitation spread over 1,805 sites gives more than 85 per cent. (source: https://arxiv.org/abs/2612.31349v1)
  - 85 reported value — A mixture of the vacuum and a single excitation spread over 1,805 sites gives more than 85 per cent. (source: https://arxiv.org/abs/2612.31349v1)

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (quantum_circuit)
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (quantum_circuit)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we show that a single use can locate the transmission threshold exactly while giving an exponentially poor estimate of the rate.; We consider a qubit erasure channel in which a partial measurement leaks information to the environment whenever the qubit survives.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
