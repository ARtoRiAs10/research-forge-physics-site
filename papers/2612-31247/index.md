# Radiative memory from light-front constraints in phase space

- Paper: [2612.31247](https://arxiv.org/abs/2612.31247v1)
- Authors: Francesco Gozzini, David Maibach
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #24 · Score: 0.3019
- Topics: Physics-Informed ML

## Abstract

The memory effect is a permanent change of the radiative field of a massless theory that persists after a burst of radiation has passed. Through the soft theorems the memory engages in a close connection to asymptotic symmetries while it has simultaneously been derived on a field-equation basis without explicit use of such. To clarify the role of the symmetries, we perform a Hamiltonian analysis of Klein-Gordon, Maxwell and (linearized) Einstein theory on outgoing null cones. In this setting, the momentum conjugate to the radiative field is not independent but obeys a light-front constraint. Dirac's algorithm fixes the associated multiplier only up to one function of retarded time and the angles which we identify, outside the sources, with the news. Correspondingly, the memory emerges as the retarded-time integral of this undetermined function. We further show that the boundary term rendering the Hamiltonian non-differentiable gives rise to the symplectic structure of the radiative phase space at null infinity. With respect to this structure, we verify that the memory generates a uniform shift of the radiative data whereas the soft charge on a single cut does not generate any transformation. Asymptotic symmetries are found to act along the electric part of this shift, leaving the memory invariant while the flux of their charges captures its electric part. Considering the dual two-form formulation of the scalar field, we find that its gauge symmetry acts solely on a boundary datum that is absent in the scalar theory and can be removed by a choice of falloff conditions. We conclude that the memory originates from the constraint structure on null surfaces and does not rely on the presence of an asymptotic symmetry.

## Summary (pipeline, original wording)

- **Problem:** The memory effect is a permanent change of the radiative field of a massless theory that persists after a burst of radiation has passed.
- **Method:** Through the soft theorems the memory engages in a close connection to asymptotic symmetries while it has simultaneously been derived on a field-equation basis without explicit use of such.
- **Key result:** We conclude that the memory originates from the constraint structure on null surfaces and does not rely on the presence of an asymptotic symmetry.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** In this setting, the momentum conjugate to the radiative field is not independent but obeys a light-front constraint.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31247v1

## Buildability

- Method family: nbody_integrator
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (nbody_integrator); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (nbody_integrator)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To clarify the role of the symmetries, we perform a Hamiltonian analysis of Klein-Gordon, Maxwell and (linearized) Einstein theory on outgoing null cones.; Dirac's algorithm fixes the associated multiplier only up to one function of retarded time and the angles which we identify, outside the sources, with the news.; We further show that the boundary term rendering the Hamiltonian non-differentiable gives rise to the symplectic structure of the radiative phase space at null infinity.; With respect to this structure, we verify that the memory generates a uniform shift of the radiative data whereas the soft charge on a single cut does not generate any transformation.; Considering the dual two-form formulation of the scalar field, we find that its gauge symmetry acts solely on a boundary datum that is absent in the scalar theory and can be removed by a choice of falloff conditions.; We conclude that the memory originates from the constraint structure on null surfaces and does not rely on the presence of an asymptotic symmetry.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template nbody_integrator
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
