# Relativistic Navier-Stokes description of heavy-ion collisions

- Paper: [2612.35303](https://arxiv.org/abs/2612.35303v1)
- Authors: Yago Bea
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.3053
- Topics: Fluid Dynamics, Computational Methods, Plasma & Fusion

## Abstract

We use the causal and well-posed relativistic Navier-Stokes theory of Bemfica, Disconzi, Noronha and Kovtun (BDNK) to describe the quark-gluon plasma produced in Pb-Pb collisions at $\sqrt{s_{\rm NN}}=2.76$ TeV. We introduce NASIC, a new code that solves the BDNK equations in 2+1 dimensions, as well as the second-order theory of Denicol, Niemi, Molnár and Rischke (DNMR) that underlies most current simulations. Using event-by-event fluctuating TRENTo initial conditions, with identical equation of state and transport coefficients, both theories describe the spectra and elliptic flow of identified hadrons measured by ALICE, with largely compatible results. The DNMR evolutions, however, violate causality in sizable regions of the fireball. We then analyze the sensitivity to the regulators: doubling the frame coefficients in BDNK theory changes the spectra by less than $1\%$ in off-central collisions, whereas doubling $τ_π$ in DNMR theory changes them by about $6\%$. Reducing $τ_π$ brings the DNMR observables closer to the BDNK ones, but introduces larger causality violations, revealing a tension between being in the effective-field-theory regime and preserving causality. In the smaller Xe-Xe system these effects are accentuated. Relativistic Navier-Stokes theory thus emerges as a viable and robust framework for heavy-ion phenomenology.

## Summary (pipeline, original wording)

- **Problem:** The DNMR evolutions, however, violate causality in sizable regions of the fireball.
- **Method:** We introduce NASIC, a new code that solves the BDNK equations in 2+1 dimensions, as well as the second-order theory of Denicol, Niemi, Molnár and Rischke (DNMR) that underlies most current simulations.
- **Key result:** We use the causal and well-posed relativistic Navier-Stokes theory of Bemfica, Disconzi, Noronha and Kovtun (BDNK) to describe the quark-gluon plasma produced in Pb-Pb collisions at $\sqrt{s_{\rm NN}}=2.76$ TeV.
- **Claimed novelty:** We introduce NASIC, a new code that solves the BDNK equations in 2+1 dimensions, as well as the second-order theory of Denicol, Niemi, Molnár and Rischke (DNMR) that underlies most current simulations.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** The DNMR evolutions, however, violate causality in sizable regions of the fireball.
- **Datasets:** none
- **Equations (LaTeX):** $\sqrt{s_{\rm NN}}=2.76$; $1\%$; $τ_π$
- **Source:** https://arxiv.org/abs/2612.35303v1
- **Key numbers:**
  - 2.76 reported value — We use the causal and well-posed relativistic Navier-Stokes theory of Bemfica, Disconzi, Noronha and Kovtun (BDNK) to describe the quark-gluon plasma produced in Pb-Pb collisions at $\sqrt{s_{\rm NN}} (source: https://arxiv.org/abs/2612.35303v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We use the causal and well-posed relativistic Navier-Stokes theory of Bemfica, Disconzi, Noronha and Kovtun (BDNK) to describe the quark-gluon plasma produced in Pb-Pb collisions at $\sqrt{s_{\rm NN}}=2.76$ TeV.; We introduce NASIC, a new code that solves the BDNK equations in 2+1 dimensions, as well as the second-order theory of Denicol, Niemi, Molnár and Rischke (DNMR) that underlies most current simulations.; Using event-by-event fluctuating TRENTo initial conditions, with identical equation of state and transport coefficients, both theories describe the spectra and elliptic flow of identified hadrons measured by ALICE, with ; We then analyze the sensitivity to the regulators: doubling the frame coefficients in BDNK theory changes the spectra by less than $1\%$ in off-central collisions, whereas doubling $τ_π$ in DNMR theory changes them by ab
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
