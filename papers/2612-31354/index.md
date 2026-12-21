# Bypassing slow metastable relaxation by shaping quantum fluctuations

- Paper: [2612.31354](https://arxiv.org/abs/2612.31354v1)
- Authors: Kilian Seibold, Sayak Ray
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.2849
- Topics: Physics-Informed ML, Statistical Mechanics, Optics & Photonics

## Abstract

Near first-order dissipative phase transitions, rare switching between metastable phases can severely slow relaxation. We show that shaping initial quantum fluctuations can make these phases form directly with their stationary populations, bypassing slow relaxation without changing the switching rates. In the unbalanced open Dicke model, the basins of competing phases alternate in the two-dimensional unstable plane of the fully inverted configuration. This geometry makes phase selection sensitive to the shape of the fluctuations without shifting the mean initial configuration. At a tuned counter-rotating coupling, the inverted preparation relaxes on the fast time scale, whereas the initially closer atomic ground-state preparation remains limited by slow switching, realizing a strong Mpemba effect. Squeezing the initial cavity vacuum also eliminates slow relaxation at fixed system parameters. Parity symmetry suppresses the response linear in coherent displacements, giving rise to a quantum advantage: at fixed atomic inversion, the minimum initial photon number required for a small correction of the slow-mode amplitude scales quadratically with the correction for quantum states but linearly for classical states.

## Summary (pipeline, original wording)

- **Problem:** Near first-order dissipative phase transitions, rare switching between metastable phases can severely slow relaxation.
- **Method:** We show that shaping initial quantum fluctuations can make these phases form directly with their stationary populations, bypassing slow relaxation without changing the switching rates.
- **Key result:** Parity symmetry suppresses the response linear in coherent displacements, giving rise to a quantum advantage: at fixed atomic inversion, the minimum initial photon number required for a small correction of the slow-mode amplitude scales quadratically with the correction for quantum states but linearly for classical states.
- **Claimed novelty:** Near first-order dissipative phase transitions, rare switching between metastable phases can severely slow relaxation.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** At a tuned counter-rotating coupling, the inverted preparation relaxes on the fast time scale, whereas the initially closer atomic ground-state preparation remains limited by slow switching, realizing a strong Mpemba effect.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31354v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Near first-order dissipative phase transitions, rare switching between metastable phases can severely slow relaxation.; We show that shaping initial quantum fluctuations can make these phases form directly with their stationary populations, bypassing slow relaxation without changing the switching rates.; At a tuned counter-rotating coupling, the inverted preparation relaxes on the fast time scale, whereas the initially closer atomic ground-state preparation remains limited by slow switching, realizing a strong Mpemba eff
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
