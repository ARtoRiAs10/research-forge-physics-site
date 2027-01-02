# UNICA: Bootstrapping Feynman Integrals from Differential Equations

- Paper: [2612.49138](https://arxiv.org/abs/2612.49138v1)
- Authors: Johannes M. Henn
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.3717
- Topics: Fluid Dynamics

## Abstract

Differential equations fix the kinematic dependence of Feynman integrals but leave boundary constants free. Computing these is a bottleneck. Our algorithm, UNICA, obtains them from the exponents allowed at singular points. No canonical basis is needed. For 245 new nonplanar three-loop integrals for vector-boson pair production, one line fixes all but the normalization; analyticity alone leaves 33 constants. We also treat two-loop integrals with six particles and with two masses. In most tests UNICA is faster than AMFlow, and much faster for known equations.

## Summary (pipeline, original wording)

- **Problem:** Differential equations fix the kinematic dependence of Feynman integrals but leave boundary constants free.
- **Method:** Computing these is a bottleneck.
- **Key result:** For 245 new nonplanar three-loop integrals for vector-boson pair production, one line fixes all but the normalization; analyticity alone leaves 33 constants.
- **Claimed novelty:** For 245 new nonplanar three-loop integrals for vector-boson pair production, one line fixes all but the normalization; analyticity alone leaves 33 constants.
- **Confidence:** 0.891
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.49138v1
- **Key numbers:**
  - 245 reported value — For 245 new nonplanar three-loop integrals for vector-boson pair production, one line fixes all but the normalization; analyticity alone leaves 33 constants. (source: https://arxiv.org/abs/2612.49138v1)
  - 33 reported value — For 245 new nonplanar three-loop integrals for vector-boson pair production, one line fixes all but the normalization; analyticity alone leaves 33 constants. (source: https://arxiv.org/abs/2612.49138v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We also treat two-loop integrals with six particles and with two masses.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
