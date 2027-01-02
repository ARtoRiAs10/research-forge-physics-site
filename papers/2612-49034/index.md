# A Laplace-Transform Formulation of Galaxy Dust Attenuation: Closed-Form Star-Dust Geometry Effects for Fast SED Modeling and Inference

- Paper: [2612.49034](https://arxiv.org/abs/2612.49034v1)
- Authors: Suchetha Cooray
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #8 · Score: 0.3851
- Topics: Astrophysics, Optics & Photonics, Computational Methods

## Abstract

The dust attenuation curve of a galaxy is determined by the extinction curve, the stellar age distribution, and the star-dust geometry. Here we propose a general formulation that calculates galaxy dust attenuation from these physical ingredients without radiative transfer simulations. Scattering is treated as an effective absorption. Under the formulation, the transmitted fraction of light from stars of each age is the Laplace transform of the distribution of dust optical depths. The Laplace transform has a closed form for foreground screens, mixtures, Poisson clumps, and binned optical depth distributions. We show that for a fixed extinction curve, the star-dust geometry alone produces a diversity of attenuation curves, as seen in radiative transfer simulations. With the dust columns of TNG50 galaxies and no free parameters, the Laplace formulation reproduces the radiative-transfer attenuation curves in tens of milliseconds, with an rms of 0.11 mag from the UV to the near-infrared. In the optical and near-infrared, the rms is 0.09 mag. A single fiducial star-dust geometry model, with a parameterization motivated by simulations and calibrated on observations, reproduces the main observed trends of dust attenuation at both $z\sim0$ and $z\sim1$. With precomputed stellar light, the dust attenuation calculation takes about 0.1 ms for 12-band photometry and 2 ms for a spectrum at $R=1000$. This makes galaxy dust attenuation from an extinction curve and star-dust geometry priors computable on the fly with gradients during SED inference.

## Summary (pipeline, original wording)

- **Problem:** The dust attenuation curve of a galaxy is determined by the extinction curve, the stellar age distribution, and the star-dust geometry.
- **Method:** Here we propose a general formulation that calculates galaxy dust attenuation from these physical ingredients without radiative transfer simulations.
- **Key result:** With the dust columns of TNG50 galaxies and no free parameters, the Laplace formulation reproduces the radiative-transfer attenuation curves in tens of milliseconds, with an rms of 0.11 mag from the UV to the near-infrared.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $z\sim0$; $z\sim1$; $R=1000$
- **Source:** https://arxiv.org/abs/2612.49034v1
- **Key numbers:**
  - 0.11 reported value — With the dust columns of TNG50 galaxies and no free parameters, the Laplace formulation reproduces the radiative-transfer attenuation curves in tens of milliseconds, with an rms of 0.11 mag from the U (source: https://arxiv.org/abs/2612.49034v1)
  - 0.09 reported value — In the optical and near-infrared, the rms is 0.09 mag. (source: https://arxiv.org/abs/2612.49034v1)
  - 0.1 reported value (ms) — With precomputed stellar light, the dust attenuation calculation takes about 0.1 ms for 12-band photometry and 2 ms for a spectrum at $R=1000$. (source: https://arxiv.org/abs/2612.49034v1)
  - 12 reported value — With precomputed stellar light, the dust attenuation calculation takes about 0.1 ms for 12-band photometry and 2 ms for a spectrum at $R=1000$. (source: https://arxiv.org/abs/2612.49034v1)
  - 2 reported value (ms) — With precomputed stellar light, the dust attenuation calculation takes about 0.1 ms for 12-band photometry and 2 ms for a spectrum at $R=1000$. (source: https://arxiv.org/abs/2612.49034v1)
  - 1000 reported value — With precomputed stellar light, the dust attenuation calculation takes about 0.1 ms for 12-band photometry and 2 ms for a spectrum at $R=1000$. (source: https://arxiv.org/abs/2612.49034v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The dust attenuation curve of a galaxy is determined by the extinction curve, the stellar age distribution, and the star-dust geometry.; Here we propose a general formulation that calculates galaxy dust attenuation from these physical ingredients without radiative transfer simulations.; We show that for a fixed extinction curve, the star-dust geometry alone produces a diversity of attenuation curves, as seen in radiative transfer simulations.; A single fiducial star-dust geometry model, with a parameterization motivated by simulations and calibrated on observations, reproduces the main observed trends of dust attenuation at both $z\sim0$ and $z\sim1$.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
