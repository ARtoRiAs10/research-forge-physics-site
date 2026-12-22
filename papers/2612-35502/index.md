# Controlling spurious higher-order interactions in sampled time series via generator moment analysis

- Paper: [2612.35502](https://arxiv.org/abs/2612.35502v1)
- Authors: Amin Akhshi, Jörn Davidsen, Aaron J. Gruber
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.3068
- Topics: Plasma & Fusion

## Abstract

Determining whether the components of complex systems interact in pairs or larger groups requires distinguishing dynamical couplings from dependencies introduced by observation. Here, we show that finite sampling can alter both the interaction order and the collective dynamics recovered by common estimators, even over arbitrarily long observation periods. This bias arises because evolution between successive observations combines existing couplings into apparent higher-order terms. To address this, we introduce Stochastic Inference using Generator Moment Analysis (SIGMA), which reconstructs continuous-time drift and diffusion from exact finite-lag identities for noise-corrected unconditional moments. We demonstrate that SIGMA suppresses sampling bias and recovers both interaction structure and dynamical behavior across benchmark models, including excitable, bistable, and chaotic systems as well as oscillator networks. Moreover, comparisons across lag windows provide an internal diagnostic of model consistency. We then reexamine resting-state EEG recordings, for which a one-step sparse regression attributed 60% of the inferred dynamics to interactions among three and four brain areas. We show that this is an artifact of the estimation and preprocessing pipeline; the same method returns an indistinguishable share of 60% across phase-randomized surrogates and matched simulated controls containing no higher-order terms, and the share varies systematically with the cutoff of the preprocessing filter. In contrast, SIGMA reports no higher-order terms in the null controls, reliably recovers higher-order interactions planted at the reported strength, and detects none in the EEG recordings. Together, our results establish how temporal resolution shapes the apparent interaction structure of dynamical networks and provide a principled framework for recovering the underlying continuous-time dynamics.

## Summary (pipeline, original wording)

- **Problem:** Determining whether the components of complex systems interact in pairs or larger groups requires distinguishing dynamical couplings from dependencies introduced by observation.
- **Method:** Here, we show that finite sampling can alter both the interaction order and the collective dynamics recovered by common estimators, even over arbitrarily long observation periods.
- **Key result:** We then reexamine resting-state EEG recordings, for which a one-step sparse regression attributed 60% of the inferred dynamics to interactions among three and four brain areas.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35502v1
- **Key numbers:**
  - 60 reported value (%) — We then reexamine resting-state EEG recordings, for which a one-step sparse regression attributed 60% of the inferred dynamics to interactions among three and four brain areas. (source: https://arxiv.org/abs/2612.35502v1)
  - 60 reported value (%) — We show that this is an artifact of the estimation and preprocessing pipeline; the same method returns an indistinguishable share of 60% across phase-randomized surrogates and matched simulated contro (source: https://arxiv.org/abs/2612.35502v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, benchmark, surrogate
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Determining whether the components of complex systems interact in pairs or larger groups requires distinguishing dynamical couplings from dependencies introduced by observation.; Here, we show that finite sampling can alter both the interaction order and the collective dynamics recovered by common estimators, even over arbitrarily long observation periods.; To address this, we introduce Stochastic Inference using Generator Moment Analysis (SIGMA), which reconstructs continuous-time drift and diffusion from exact finite-lag identities for noise-corrected unconditional moment; We demonstrate that SIGMA suppresses sampling bias and recovers both interaction structure and dynamical behavior across benchmark models, including excitable, bistable, and chaotic systems as well as oscillator networks; We then reexamine resting-state EEG recordings, for which a one-step sparse regression attributed 60% of the inferred dynamics to interactions among three and four brain areas.; We show that this is an artifact of the estimation and preprocessing pipeline; the same method returns an indistinguishable share of 60% across phase-randomized surrogates and matched simulated controls containing no hig
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
