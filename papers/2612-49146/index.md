# Agentic exploration of topological quantum matter

- Paper: [2612.49146](https://arxiv.org/abs/2612.49146v1)
- Authors: Qicheng Tang, Liangdong Hu, Naixu Guo, Wei Zhu, Jiaqi Cai
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #29 · Score: 0.3343
- Topics: Condensed Matter, Computational Methods, Plasma & Fusion

## Abstract

Topological quantum matter exhibits anyons with fractional statistics, which has potential applications in topological quantum computation. The fusion and braiding of these anyons are mathematically described by tensor categories and physically verifiable in microscopic lattice models. However, constructing such categories systematically and identifying microscopic interactions that realize a target topological order remain challenging. Here, we couple large language model agents with rule-based verification and numerical investigation to guide method development and candidate construction. We demonstrate the power of this system via several breakthroughs in topological quantum matter. In category research, we resolve an open categorification problem and derive the associated topological orders, in which every non-Abelian anyon type supports qutrit encoding for universal quantum computing by braiding. In lattice research, we address the long-standing challenge of realizing pure chiral Fibonacci topological order with short-range spin interactions. In particular, we identify a candidate realization in a bilayer spin model, supported by finite-size numerical evidence. Our work demonstrates how agentic exploration can advance discovery in topological quantum matter and illustrates a framework for investigating open-ended scientific problems.

## Summary (pipeline, original wording)

- **Problem:** However, constructing such categories systematically and identifying microscopic interactions that realize a target topological order remain challenging.
- **Method:** The fusion and braiding of these anyons are mathematically described by tensor categories and physically verifiable in microscopic lattice models.
- **Key result:** Our work demonstrates how agentic exploration can advance discovery in topological quantum matter and illustrates a framework for investigating open-ended scientific problems.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, constructing such categories systematically and identifying microscopic interactions that realize a target topological order remain challenging.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.49146v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The fusion and braiding of these anyons are mathematically described by tensor categories and physically verifiable in microscopic lattice models.; Here, we couple large language model agents with rule-based verification and numerical investigation to guide method development and candidate construction.; We demonstrate the power of this system via several breakthroughs in topological quantum matter.; In category research, we resolve an open categorification problem and derive the associated topological orders, in which every non-Abelian anyon type supports qutrit encoding for universal quantum computing by braiding.; In lattice research, we address the long-standing challenge of realizing pure chiral Fibonacci topological order with short-range spin interactions.; In particular, we identify a candidate realization in a bilayer spin model, supported by finite-size numerical evidence.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
