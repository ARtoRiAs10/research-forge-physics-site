# Temperature-gradient-driven domain walls: statistical fluctuations near the Curie temperature

- Paper: [2612.46908](https://arxiv.org/abs/2612.46908v1)
- Authors: Yunxi Jiang, Giovanni Manfredi
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.3295
- Topics: Physics-Informed ML

## Abstract

We simulate thermally-driven domain wall (DW) motion in a cobalt nanowire using a stochastic Landau--Lifshitz--Gilbert equation in which the bath temperature is rescaled to correct for the finite cell size. We show that this model allows us to explore the DW dynamical properties near the Curie temperature, within a single theoretical framework and with fixed material parameters. The observed DW displacement varies approximately linearly with the temperature gradient at fixed mean temperature and depends on the Gilbert damping. Thanks to the temperature-rescaled model, we further explore the statistical distribution of the DW displacements. Its spread depends weakly on the temperature gradient and increases with the damping. Interestingly, it presents a nonmonotonic behavior with the nanowire width $w$, with a minimum near $w \approx 20\,\mathrm{nm}$. Finally, in wider wires, the DW first moves toward the cold end and then drifts toward the hot end. This transient coldward motion results from the torque exerted by the demagnetizing field.

## Summary (pipeline, original wording)

- **Problem:** We simulate thermally-driven domain wall (DW) motion in a cobalt nanowire using a stochastic Landau--Lifshitz--Gilbert equation in which the bath temperature is rescaled to correct for the finite cell size.
- **Method:** We show that this model allows us to explore the DW dynamical properties near the Curie temperature, within a single theoretical framework and with fixed material parameters.
- **Key result:** Its spread depends weakly on the temperature gradient and increases with the damping.
- **Claimed novelty:** Finally, in wider wires, the DW first moves toward the cold end and then drifts toward the hot end.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $, with a minimum near$
- **Source:** https://arxiv.org/abs/2612.46908v1
- **Key numbers:**
  - 20 reported value — Interestingly, it presents a nonmonotonic behavior with the nanowire width $w$, with a minimum near $w \approx 20\,\mathrm{nm}$. (source: https://arxiv.org/abs/2612.46908v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We simulate thermally-driven domain wall (DW) motion in a cobalt nanowire using a stochastic Landau--Lifshitz--Gilbert equation in which the bath temperature is rescaled to correct for the finite cell size.; We show that this model allows us to explore the DW dynamical properties near the Curie temperature, within a single theoretical framework and with fixed material parameters.; Thanks to the temperature-rescaled model, we further explore the statistical distribution of the DW displacements.; Finally, in wider wires, the DW first moves toward the cold end and then drifts toward the hot end.; This transient coldward motion results from the torque exerted by the demagnetizing field.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
