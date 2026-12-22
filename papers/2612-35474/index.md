# Quantum capacity of qubit channels in Gaussian-land

- Paper: [2612.35474](https://arxiv.org/abs/2612.35474v1)
- Authors: Rabsan Galib Ahmed, Sujeet Bhalerao, Sungjai Lee, Felix Leditzky, Debbie Leung, Luke Schaeffer, Graeme Smith
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #23 · Score: 0.3213
- Topics: Quantum Computing & Simulation

## Abstract

This paper is concerned with quantum capacity for qubit channels, focusing on whether the capacity is positive or zero. We provide a simple criterion for positive quantum capacity for many qubit channels which vastly extends the previously known region, narrows down the gap to the antidegradable region, and entirely eliminates it for two important channel families. More specifically, we derive analytic lower bounds for the quantum capacity in two steps, each of independent interest. First, we go from qubit-land to Gaussian-land. We show that a (single mode) Gaussian channel always emerges in the limit of asymptotically many uses of a qubit channel if the joint input is restricted to the symmetric subspace of the qubit channel inputs. We further characterize all possible Gaussian channels that can emerge from an arbitrary qubit channel. Second, we show that the coherent information is positive for any Gaussian channel that is not antidegradable, using a new code construction based on state discrimination. These two steps can be composed seamlessly, by controlling the convergence and optimizing the emerging Gaussian channel, to certify positive quantum capacity. We highlight our expanded positive capacity region by the improvement of the best known approximate lower bounds for noise thresholds: from 0.2029161 to 0.2196699 for the depolarizing channel, from 0.1180673 to 0.1464466 for the two-Pauli channel, from 0.1183711 to 0.1464466 for the independent XZ channel, and from the range 0.4040-0.4534 to 0.5 for the generalized amplitude-damping channel. For the last two channel families, the positive capacity region ends at the antidegradable point, closing the gap. Finally, we extend the Gaussian emergence phenomenon to qubit channels followed by an erasure channel. Our correspondence provides new rates for the dephrasure channel even though its positive capacity zone is known.

## Summary (pipeline, original wording)

- **Problem:** This paper is concerned with quantum capacity for qubit channels, focusing on whether the capacity is positive or zero.
- **Method:** This paper is concerned with quantum capacity for qubit channels, focusing on whether the capacity is positive or zero.
- **Key result:** We highlight our expanded positive capacity region by the improvement of the best known approximate lower bounds for noise thresholds: from 0.2029161 to 0.2196699 for the depolarizing channel, from 0.1180673 to 0.1464466 for the two-Pauli channel, from 0.1183711 to 0.1464466 for the independent XZ channel, and from the range 0.4040-0.4534 to 0.5 for the generalized amplitude-damping channel.
- **Claimed novelty:** First, we go from qubit-land to Gaussian-land.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35474v1
- **Key numbers:**
  - 0.2029161 reported value — We highlight our expanded positive capacity region by the improvement of the best known approximate lower bounds for noise thresholds: from 0.2029161 to 0.2196699 for the depolarizing channel, from 0. (source: https://arxiv.org/abs/2612.35474v1)
  - 0.2196699 reported value — We highlight our expanded positive capacity region by the improvement of the best known approximate lower bounds for noise thresholds: from 0.2029161 to 0.2196699 for the depolarizing channel, from 0. (source: https://arxiv.org/abs/2612.35474v1)
  - 0.1180673 reported value — We highlight our expanded positive capacity region by the improvement of the best known approximate lower bounds for noise thresholds: from 0.2029161 to 0.2196699 for the depolarizing channel, from 0. (source: https://arxiv.org/abs/2612.35474v1)
  - 0.1464466 reported value — We highlight our expanded positive capacity region by the improvement of the best known approximate lower bounds for noise thresholds: from 0.2029161 to 0.2196699 for the depolarizing channel, from 0. (source: https://arxiv.org/abs/2612.35474v1)
  - 0.1183711 reported value — We highlight our expanded positive capacity region by the improvement of the best known approximate lower bounds for noise thresholds: from 0.2029161 to 0.2196699 for the depolarizing channel, from 0. (source: https://arxiv.org/abs/2612.35474v1)
  - 0.1464466 reported value — We highlight our expanded positive capacity region by the improvement of the best known approximate lower bounds for noise thresholds: from 0.2029161 to 0.2196699 for the depolarizing channel, from 0. (source: https://arxiv.org/abs/2612.35474v1)

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (quantum_circuit)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (quantum_circuit); +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We provide a simple criterion for positive quantum capacity for many qubit channels which vastly extends the previously known region, narrows down the gap to the antidegradable region, and entirely eliminates it for two ; More specifically, we derive analytic lower bounds for the quantum capacity in two steps, each of independent interest.; First, we go from qubit-land to Gaussian-land.; We show that a (single mode) Gaussian channel always emerges in the limit of asymptotically many uses of a qubit channel if the joint input is restricted to the symmetric subspace of the qubit channel inputs.; We further characterize all possible Gaussian channels that can emerge from an arbitrary qubit channel.; Second, we show that the coherent information is positive for any Gaussian channel that is not antidegradable, using a new code construction based on state discrimination.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
