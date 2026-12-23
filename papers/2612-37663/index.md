# Experimentally informed modeling of the ytterbium ${}^3\text{P}_1$ and ${}^1\text{P}_1$ states polarizability

- Paper: [2612.37663](https://arxiv.org/abs/2612.37663v1)
- Authors: Alessandro Muzi Falconi, Riccardo Panza, Sara Sbernardori, Philipp Lunt, Fabrizio Barbuio, Antonino Vardè, Riccardo Forti, Matteo Marinelli, Maxime Allemand, Francesco Scazza
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.3083
- Topics: Computational Methods, Optics & Photonics, Quantum Computing & Simulation

## Abstract

Polarizabilities of excited electronic states are of fundamental importance in experiments based on optically trapped atoms. In particular, non-alkali atomic species display rich level structures where the interplay between multiple optical transitions gives rise to tunable magic or state-dependent trapping conditions, providing a core tool for quantum simulation, computing and metrology. However, complex level structures complicate ab initio polarizability calculations, motivating the development of approximate models, whose parameters can be constrained by experimental measurements. In this work, we present an experimentally informed approach for modeling the polarizabilities of the ${}^3$P$_1$ and ${}^1$P$_1$ states of neutral ytterbium atoms, which are essential for optical cooling, manipulation and imaging schemes. We adjust the coupling between the ${}^{2S+1}$P$_1$ states and few selected higher-lying excited states to minimize the discrepancy between predicted and measured differential polarizabilities for ${}^{174}$Yb. We validate our approach by predicting the polarizabilities of ${}^{171}$Yb without further tuning of any parameter, finding good agreement with literature values and new measurements across the visible and near-infrared range, also at wavelengths not used in the minimization. We employ our model to predict magic trapping conditions, that can be achieved through angle tuning of the trapping light polarization. Specifically, we identify the 790-850 nm range as particularly favorable for fast single-atom imaging on the ${}^1$S$_0$-${}^1$P$_1$ transition and cooling on the ${}^1$S$_0$-${}^3$P$_1$ transition. Our approach can be extended to other electronic states and atomic species, providing reliable polarizability estimates over a broad wavelength range to guide searches for suitable trapping conditions.

## Summary (pipeline, original wording)

- **Problem:** However, complex level structures complicate ab initio polarizability calculations, motivating the development of approximate models, whose parameters can be constrained by experimental measurements.
- **Method:** In this work, we present an experimentally informed approach for modeling the polarizabilities of the ${}^3$P$_1$ and ${}^1$P$_1$ states of neutral ytterbium atoms, which are essential for optical cooling, manipulation and imaging schemes.
- **Key result:** In this work, we present an experimentally informed approach for modeling the polarizabilities of the ${}^3$P$_1$ and ${}^1$P$_1$ states of neutral ytterbium atoms, which are essential for optical cooling, manipulation and imaging schemes.
- **Claimed novelty:** We validate our approach by predicting the polarizabilities of ${}^{171}$Yb without further tuning of any parameter, finding good agreement with literature values and new measurements across the visible and near-infrared range, also at wavelengths not used in the minimization.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, complex level structures complicate ab initio polarizability calculations, motivating the development of approximate models, whose parameters can be constrained by experimental measurements.
- **Datasets:** none
- **Equations (LaTeX):** ${}^3$; $_1$; ${}^1$
- **Source:** https://arxiv.org/abs/2612.37663v1
- **Key numbers:**
  - 174 reported value — We adjust the coupling between the ${}^{2S+1}$P$_1$ states and few selected higher-lying excited states to minimize the discrepancy between predicted and measured differential polarizabilities for ${} (source: https://arxiv.org/abs/2612.37663v1)
  - 171 reported value — We validate our approach by predicting the polarizabilities of ${}^{171}$Yb without further tuning of any parameter, finding good agreement with literature values and new measurements across the visib (source: https://arxiv.org/abs/2612.37663v1)
  - 790 reported value — Specifically, we identify the 790-850 nm range as particularly favorable for fast single-atom imaging on the ${}^1$S$_0$-${}^1$P$_1$ transition and cooling on the ${}^1$S$_0$-${}^3$P$_1$ transition. (source: https://arxiv.org/abs/2612.37663v1)
  - 850 reported value — Specifically, we identify the 790-850 nm range as particularly favorable for fast single-atom imaging on the ${}^1$S$_0$-${}^1$P$_1$ transition and cooling on the ${}^1$S$_0$-${}^3$P$_1$ transition. (source: https://arxiv.org/abs/2612.37663v1)

## Buildability

- Method family: quantum_circuit
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (quantum_circuit)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (quantum_circuit); +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: However, complex level structures complicate ab initio polarizability calculations, motivating the development of approximate models, whose parameters can be constrained by experimental measurements.; In this work, we present an experimentally informed approach for modeling the polarizabilities of the ${}^3$P$_1$ and ${}^1$P$_1$ states of neutral ytterbium atoms, which are essential for optical cooling, manipulation a; We adjust the coupling between the ${}^{2S+1}$P$_1$ states and few selected higher-lying excited states to minimize the discrepancy between predicted and measured differential polarizabilities for ${}^{174}$Yb.; We validate our approach by predicting the polarizabilities of ${}^{171}$Yb without further tuning of any parameter, finding good agreement with literature values and new measurements across the visible and near-infrared; We employ our model to predict magic trapping conditions, that can be achieved through angle tuning of the trapping light polarization.; Specifically, we identify the 790-850 nm range as particularly favorable for fast single-atom imaging on the ${}^1$S$_0$-${}^1$P$_1$ transition and cooling on the ${}^1$S$_0$-${}^3$P$_1$ transition.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template quantum_circuit
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
