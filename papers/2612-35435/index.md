# From image shape to photon counts: efficient adaptive optics across fluorescence microscopy

- Paper: [2612.35435](https://arxiv.org/abs/2612.35435v1)
- Authors: Julián G. Maloberti, Eva Ernst, Anna Gaugutz, Elisa Gabassi, Simon Moser, Frank Edenhofer, Monika Ritsch-Marte, Gerhard J. Schütz, Alexander Jesacher
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.3036
- Topics: Computational Methods, Optics & Photonics

## Abstract

Adaptive optics can extend high-resolution fluorescence microscopy deep into aberrating tissue. While wavefront-shaping hardware has matured, fast and robust wavefront sensing remains a key challenge, compounded by the diversity of microscopy modalities and their underlying image-formation physics. Here we approach indirect wavefront sensing from the perspective of Fisher information, explicitly accounting for nonlinear excitation. We show that the aberration information contained in an image separates exactly into two contributions: one carried by the spatial distribution of photons, the image shape, and one carried by the total photon count. The order of the excitation nonlinearity plays a major role in which contribution dominates, and with it the optimal sensing strategy. In single-molecule localization microscopy, the information resides almost entirely in the shape of individual molecule images. We therefore use model-based phase diversity, which retrieves aberrations from about ten single-molecule images recorded with optimised phase biases, more than two orders of magnitude fewer than an established modal approach requires. In three-photon microscopy, by contrast, much of the information is carried by the photon count. Here we dispense with image acquisition altogether and instead maximise signal flux by collecting the fluorescence from multiple simultaneously excited foci, thereby accelerating the measurement. We validate both strategies in simulations and experiments.

## Summary (pipeline, original wording)

- **Problem:** While wavefront-shaping hardware has matured, fast and robust wavefront sensing remains a key challenge, compounded by the diversity of microscopy modalities and their underlying image-formation physics.
- **Method:** We show that the aberration information contained in an image separates exactly into two contributions: one carried by the spatial distribution of photons, the image shape, and one carried by the total photon count.
- **Key result:** We validate both strategies in simulations and experiments.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** While wavefront-shaping hardware has matured, fast and robust wavefront sensing remains a key challenge, compounded by the diversity of microscopy modalities and their underlying image-formation physics.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35435v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: While wavefront-shaping hardware has matured, fast and robust wavefront sensing remains a key challenge, compounded by the diversity of microscopy modalities and their underlying image-formation physics.; Here we approach indirect wavefront sensing from the perspective of Fisher information, explicitly accounting for nonlinear excitation.; We show that the aberration information contained in an image separates exactly into two contributions: one carried by the spatial distribution of photons, the image shape, and one carried by the total photon count.; We therefore use model-based phase diversity, which retrieves aberrations from about ten single-molecule images recorded with optimised phase biases, more than two orders of magnitude fewer than an established modal appr; In three-photon microscopy, by contrast, much of the information is carried by the photon count.; Here we dispense with image acquisition altogether and instead maximise signal flux by collecting the fluorescence from multiple simultaneously excited foci, thereby accelerating the measurement.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
