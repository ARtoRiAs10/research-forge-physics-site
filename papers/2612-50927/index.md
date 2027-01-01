# A universal model for quasiparticle electronic structure

- Paper: [2612.50927](https://arxiv.org/abs/2612.50927v1)
- Authors: Si-Yu Wang, Xin-Gao Gong, Ji-Hui Yang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Universal machine-learning models extend the reach of density functional theory (DFT) across chemical space, yet inherit the limitations of its exchange-correlation approximations. Even a perfect reproduction of semilocal DFT can yield inaccurate band gaps and carrier effective masses or misclassify semiconductors as metals. The GW approximation can correct these errors, but its nonlocal, energy-dependent self-energy varies with each crystal's electronic structure and screening. Here we show that a single model, UniQSENet, can learn this many-body operator in real space. Our two-stage approach uses the one-particle density matrix and refines the learned operator with a static correction jointly constrained by real-space GW self-energies and quasiparticle energies. These steps reduce the mean absolute band-gap error by about 60% relative to the baseline. Learned features and electronic wavefunctions guide low-rank adaptive quadrature for quasiparticle corrections without material-specific tuning. Our one-shot GW dataset covers 17,169 three-dimensional crystals spanning 64 elements. Across 1,062 unseen crystals, the median relative Frobenius error in self-energies is 1.44% and the mean absolute error in quasiparticle energies is 81.2 meV. For the 363 semiconductors identified by semilocal DFT, the mean absolute band-gap error is 112.3 meV. The model also captures renormalization factors and effective masses and generalizes to much larger crystals. UniQSENet delivers GW-level quasiparticle electronic structure at a computational cost comparable to that of semilocal DFT, enabling us to screen over 24,000 non-magnetic materials listed as metals in the Materials Project. Of these, 200 are predicted to exhibit quasiparticle gaps of at least 0.10 eV. First-principles GW calculations confirm band separation at the predicted band-edge wavevectors in 44 of 47 candidates excluded from training.

## Summary (pipeline, original wording)

_No summary generated._
