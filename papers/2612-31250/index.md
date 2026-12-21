# A practical approach to power-law elliptical multipole perturbations in strong gravitational lensing

- Paper: [2612.31250](https://arxiv.org/abs/2612.31250v1)
- Authors: Leon Roman Ecker
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #27 · Score: 0.2958
- Topics: Astrophysics, Computational Methods

## Abstract

Galaxy-scale strong lenses are commonly approximated by elliptical mass distributions, although deviations from elliptical isodensity contours can affect the observed lensed images and the inferred lens parameters. Such deviations can arise from asymmetries in the stellar and dark matter distributions, as well as from tidal interactions with nearby galaxies. Multipole perturbations provide a way to describe this additional angular structure, but their geometry and radial dependence should also be considered. A derivation of elliptical power-law multipole perturbations expressed as truncated Fourier series is presented. Starting from the elliptical power-law multipole convergence profile, the angular structure of the perturbation is constructed using a sum of circular Fourier modes. Two formulations are considered: a standard Fourier expansion and a weighted Fourier expansion, the latter being a reparametrization of the former in which part of the information of the geometry of the underlying mass profile is factored out. The numerical accuracy of both approaches is investigated for the $m=1,3,4$ multipoles, and it is shown explicitly that the amplitudes of the Fourier terms can be constructed in a way that they are fully determined by the axis ratio $q$ and the mass density slope $γ$ of the underlying mass profile. Undesired singularities that arise for particular combinations of higher-order Fourier terms and profile slopes are regularized, yielding a parametrization that remains smooth across these singular configurations. The practical applicability of the method is demonstrated through an implementation in the strong-lens modeling code PyAutoLens, showing that the resulting representation is both computationally efficient and numerically accurate.

## Summary (pipeline, original wording)

- **Problem:** Galaxy-scale strong lenses are commonly approximated by elliptical mass distributions, although deviations from elliptical isodensity contours can affect the observed lensed images and the inferred lens parameters.
- **Method:** Such deviations can arise from asymmetries in the stellar and dark matter distributions, as well as from tidal interactions with nearby galaxies.
- **Key result:** The numerical accuracy of both approaches is investigated for the $m=1,3,4$ multipoles, and it is shown explicitly that the amplitudes of the Fourier terms can be constructed in a way that they are fully determined by the axis ratio $q$ and the mass density slope $γ$ of the underlying mass profile.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Undesired singularities that arise for particular combinations of higher-order Fourier terms and profile slopes are regularized, yielding a parametrization that remains smooth across these singular configurations.
- **Datasets:** none
- **Equations (LaTeX):** $m=1,3,4$; $and the mass density slope$
- **Source:** https://arxiv.org/abs/2612.31250v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Galaxy-scale strong lenses are commonly approximated by elliptical mass distributions, although deviations from elliptical isodensity contours can affect the observed lensed images and the inferred lens parameters.; Such deviations can arise from asymmetries in the stellar and dark matter distributions, as well as from tidal interactions with nearby galaxies.; The numerical accuracy of both approaches is investigated for the $m=1,3,4$ multipoles, and it is shown explicitly that the amplitudes of the Fourier terms can be constructed in a way that they are fully determined by th
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
