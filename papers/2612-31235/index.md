# An analytic model of the vortex coronagraph

- Paper: [2612.31235](https://arxiv.org/abs/2612.31235v1)
- Authors: Olivier Herscovici-Schiller
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #25 · Score: 0.3001
- Topics: Computational Methods, Fluid Dynamics, Physics-Informed ML, Astrophysics

## Abstract

Context: The vortex coronagraph is a candidate for future exoplanet imaging missions such as the Habitable Worlds Observatory. Its theory and its numerical simulation are delicate because the light goes through the focal plane, where the ideal phase mask is singular at the centre and infinite in extent. Aims: My objective is to give an analytic expression of the field in the Lyot plane of a vortex coronagraph for realistic pupils with obstructions, spiders, segments and aberrations. Methods: I write the propagation of monochromatic light from the entrance pupil plane to the Lyot plane through a vortex as an iterated Ahlfors--Beurling transform. That way, light propagation is written as a single integral transform from pupil plane to pupil plane, avoiding the focal plane entirely. This formulation is well-suited to boundary integral techniques that turn the field in the Lyot plane into line integrals along the edges of the pupil. Results: This method yields analytic expressions for the field in the Lyot plane for any pupil whose edges are line segments and circular arcs, including central obstructions, spiders and segmented pupils, and for any aberration or apodisation that is polynomial on each segment, such as pistons, or small tip-tilts through their Taylor expansion. These expressions also give the sensitivity of the field to the aberrations and to the geometry of the segments. I show analytically that there can be an on-axis leak if the order of symmetry of the pupil divides the charge of the vortex. I perform a first comparison with the simulation code HCIPy. Conclusions:This model can be used as a discretisation-free reference for simulators. It also gives closed-form segment-level sensitivities for cophasing, and it could be used for the analytic optimisation of pupils and apodisers for future missions.

## Summary (pipeline, original wording)

- **Problem:** Context: The vortex coronagraph is a candidate for future exoplanet imaging missions such as the Habitable Worlds Observatory.
- **Method:** Its theory and its numerical simulation are delicate because the light goes through the focal plane, where the ideal phase mask is singular at the centre and infinite in extent.
- **Key result:** It also gives closed-form segment-level sensitivities for cophasing, and it could be used for the analytic optimisation of pupils and apodisers for future missions.
- **Claimed novelty:** I perform a first comparison with the simulation code HCIPy.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31235v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: I perform a first comparison with the simulation code HCIPy.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
