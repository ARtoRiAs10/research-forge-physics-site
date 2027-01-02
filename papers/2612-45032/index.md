# Role Separation in Scientific Computing with Agentic AI: Splitting Human-Verified Baselines from Hardware-Specialized Accelerated Code

- Paper: [2612.45032](https://arxiv.org/abs/2612.45032v1)
- Authors: Jean Rabault, Kristian Holme, Bernat Font, Mikael Mortensen
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #34 · Score: 0.3308
- Topics: Computational Methods, Fluid Dynamics

## Abstract

Compute efficiency and wall-clock speed are critical across numerical simulation, from climate and weather prediction to computational fluid dynamics (CFD). A long-standing tension in scientific computing is that code written to mirror the mathematics, which domain scientists can read, verify, and extend, is rarely the code that runs fastest on a given machine: peak performance typically requires restructuring the computation around the memory hierarchy of the target hardware. We propose to hand the latter part of this separation, producing the optimized implementation, to agentic AI. Humans write and maintain readable, hardware-agnostic code that stays close to the mathematics; this code is verified and validated and tested, and serves as the trusted baseline. Agentic AI then rewrites and optimizes it for specific hardware and a specific use case in an automated benchmark-and-verify loop. The result is specialized to its target, and checked against the baseline. Unlike workflows that generate code from a natural-language specification, this keeps a human-verified numerical reference, so one clean scientific codebase can coexist with disposable, hardware-specific versions. To illustrate this, we start from WaterLily.jl with BiotSavartBCs.jl, a lean, just-in-time (JIT) compiled, GPU-native CFD solver written in Julia. An agentic AI-driven rewrite specialized to NVIDIA GPUs (TurboLily.jl) runs 3-10$\times$ faster per time step across a standard benchmark suite, typically around 5$\times$. This holds on four GPUs, from the A10 to the recent GH200, and on large grids (6.7$\times$ at 509.6 million cells). The results agree with the original solver within solver tolerance and chaotic-ensemble spread. Producing this code took about one work-week of intermittent human steering and roughly 300~USD in tokens.

## Summary (pipeline, original wording)

- **Problem:** Compute efficiency and wall-clock speed are critical across numerical simulation, from climate and weather prediction to computational fluid dynamics (CFD).
- **Method:** We propose to hand the latter part of this separation, producing the optimized implementation, to agentic AI.
- **Key result:** An agentic AI-driven rewrite specialized to NVIDIA GPUs (TurboLily.jl) runs 3-10$\times$ faster per time step across a standard benchmark suite, typically around 5$\times$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\times$; $\times$; $\times$
- **Source:** https://arxiv.org/abs/2612.45032v1
- **Key numbers:**
  - 10 reported value — An agentic AI-driven rewrite specialized to NVIDIA GPUs (TurboLily.jl) runs 3-10$\times$ faster per time step across a standard benchmark suite, typically around 5$\times$. (source: https://arxiv.org/abs/2612.45032v1)
  - 6.7 reported value — This holds on four GPUs, from the A10 to the recent GH200, and on large grids (6.7$\times$ at 509.6 million cells). (source: https://arxiv.org/abs/2612.45032v1)
  - 509.6 reported value — This holds on four GPUs, from the A10 to the recent GH200, and on large grids (6.7$\times$ at 509.6 million cells). (source: https://arxiv.org/abs/2612.45032v1)
  - 300 reported value — Producing this code took about one work-week of intermittent human steering and roughly 300~USD in tokens. (source: https://arxiv.org/abs/2612.45032v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: benchmark, fast, prediction
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We propose to hand the latter part of this separation, producing the optimized implementation, to agentic AI.; Agentic AI then rewrites and optimizes it for specific hardware and a specific use case in an automated benchmark-and-verify loop.; To illustrate this, we start from WaterLily.jl with BiotSavartBCs.jl, a lean, just-in-time (JIT) compiled, GPU-native CFD solver written in Julia.; An agentic AI-driven rewrite specialized to NVIDIA GPUs (TurboLily.jl) runs 3-10$\times$ faster per time step across a standard benchmark suite, typically around 5$\times$.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
