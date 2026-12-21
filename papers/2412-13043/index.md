# DiFfRG: A Discretisation Framework for functional Renormalisation Group flows

- Paper: [2412.13043](https://arxiv.org/abs/2412.13043v1)
- Authors: Franz R. Sattler, Jan M. Pawlowski
- Published: 2024-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #5 · Score: 0.0766
- Topics: Fluid Dynamics, Physics-Informed ML, Computational Methods

## Abstract

We introduce DiFfRG (Discretisation Framework for functional Renormalisation Group flows), a comprehensive computational C++ framework for solving functional Renormalisation Group flows in very general truncation schemes. Its central features are threefold: Firstly, the use of Finite Element Methods (FEM) for efficient, easy to set up and quantitatively reliable computations of field dependences. Secondly, the (simultaneous) setup of large, fully momentum-dependent vertex expansions. Thirdly, efficient time-discretisation methods, incorporating insights from studies of solving theories which exhibit spontaneous symmetry breaking, going hand in hand with shocks and an exponential increase of the information flow velocity in field space. The framework provides a Mathematica package for automatic code generation of flow equations, finite and zero temperature integration routines with support for GPU hardware and extensive parallelisation capabilities. Detailed examples and tutorials are provided and discussed herein which showcase and introduce the framework to the user. We illustrate the capabilities of DiFfRG with four examples, with the complete codes fully included: finite temperature O(N) theory, a Quark-Meson model, SU(3) Yang-Mills theory and four-Fermi flows in the QCD phase diagram.

## Summary (pipeline, original wording)

- **Problem:** We introduce DiFfRG (Discretisation Framework for functional Renormalisation Group flows), a comprehensive computational C++ framework for solving functional Renormalisation Group flows in very general truncation schemes.
- **Method:** We introduce DiFfRG (Discretisation Framework for functional Renormalisation Group flows), a comprehensive computational C++ framework for solving functional Renormalisation Group flows in very general truncation schemes.
- **Key result:** Thirdly, efficient time-discretisation methods, incorporating insights from studies of solving theories which exhibit spontaneous symmetry breaking, going hand in hand with shocks and an exponential increase of the information flow velocity in field space.
- **Claimed novelty:** Its central features are threefold: Firstly, the use of Finite Element Methods (FEM) for efficient, easy to set up and quantitatively reliable computations of field dependences.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2412.13043v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We introduce DiFfRG (Discretisation Framework for functional Renormalisation Group flows), a comprehensive computational C++ framework for solving functional Renormalisation Group flows in very general truncation schemes; Its central features are threefold: Firstly, the use of Finite Element Methods (FEM) for efficient, easy to set up and quantitatively reliable computations of field dependences.; We illustrate the capabilities of DiFfRG with four examples, with the complete codes fully included: finite temperature O(N) theory, a Quark-Meson model, SU(3) Yang-Mills theory and four-Fermi flows in the QCD phase diag
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
