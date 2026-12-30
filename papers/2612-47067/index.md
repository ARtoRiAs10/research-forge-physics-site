# How Training Labels and Physical Descriptors Shape Predictions of Superconducting Transition Temperatures

- Paper: [2612.47067](https://arxiv.org/abs/2612.47067v1)
- Authors: Akilan Ramasamy, Leonardo Matone, Jorge Vega Bazantes, Huibo Cao, Daniel B. Straus, Aron Culotta, Jianwei Sun, Ruiqi Zhang
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.3295
- Topics: Physics-Informed ML, Computational Methods, Condensed Matter

## Abstract

Predicting the superconducting transition temperature Tc with machine learning is a central topic in condensed-matter physics and materials science. Two limitations are the reliability of experimental training labels and how materials are represented. We audit a widely used SuperCon-derived dataset, where Tc = 0 can mean either that no transition was observed down to the experimental limit or that no Tc was reported. We resolve 3,236 of 3,966 such entries. In cross-validation grouped by chemical system on the same 7,935 verified compounds, label curation lowers mean squared logarithmic error by about a third across three feature sets and five models, including three graph neural networks. We also develop 51 physics-informed magnetic, electronic, and structural (PIMES) features encoding carrier doping relative to the undoped parent, active-site geometry, magnetic impurities, local magnetism, and the density of states at the Fermi level. We estimate the latter from available Materials Project data for the parent without new first-principles calculations. With curated labels, composition plus PIMES gives the lowest error among the three XGBoost representations at every training size tested. Adding PIMES lowers mean test error by 1.4-8.5% across two tree ensembles and three graph neural networks, including pretrained models. These results demonstrate the importance of reliable experimental labels and compact physics-informed descriptors for predicting Tc

## Summary (pipeline, original wording)

- **Problem:** Predicting the superconducting transition temperature Tc with machine learning is a central topic in condensed-matter physics and materials science.
- **Method:** Two limitations are the reliability of experimental training labels and how materials are represented.
- **Key result:** We audit a widely used SuperCon-derived dataset, where Tc = 0 can mean either that no transition was observed down to the experimental limit or that no Tc was reported.
- **Claimed novelty:** We estimate the latter from available Materials Project data for the parent without new first-principles calculations.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Two limitations are the reliability of experimental training labels and how materials are represented.
- **Datasets:** SuperCon-derived
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.47067v1
- **Key numbers:**
  - 236 reported value — We resolve 3,236 of 3,966 such entries. (source: https://arxiv.org/abs/2612.47067v1)
  - 966 reported value — We resolve 3,236 of 3,966 such entries. (source: https://arxiv.org/abs/2612.47067v1)
  - 935 reported value — In cross-validation grouped by chemical system on the same 7,935 verified compounds, label curation lowers mean squared logarithmic error by about a third across three feature sets and five models, in (source: https://arxiv.org/abs/2612.47067v1)
  - 51 reported value — We also develop 51 physics-informed magnetic, electronic, and structural (PIMES) features encoding carrier doping relative to the undoped parent, active-site geometry, magnetic impurities, local magne (source: https://arxiv.org/abs/2612.47067v1)
  - 1.4 reported value — Adding PIMES lowers mean test error by 1.4-8.5% across two tree ensembles and three graph neural networks, including pretrained models. (source: https://arxiv.org/abs/2612.47067v1)
  - 8.5 reported value (%) — Adding PIMES lowers mean test error by 1.4-8.5% across two tree ensembles and three graph neural networks, including pretrained models. (source: https://arxiv.org/abs/2612.47067v1)

## Buildability

- Method family: pinn_pde
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (pinn_pde)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (pinn_pde); +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We audit a widely used SuperCon-derived dataset, where Tc = 0 can mean either that no transition was observed down to the experimental limit or that no Tc was reported.; We resolve 3,236 of 3,966 such entries.; In cross-validation grouped by chemical system on the same 7,935 verified compounds, label curation lowers mean squared logarithmic error by about a third across three feature sets and five models, including three graph ; We also develop 51 physics-informed magnetic, electronic, and structural (PIMES) features encoding carrier doping relative to the undoped parent, active-site geometry, magnetic impurities, local magnetism, and the densit; We estimate the latter from available Materials Project data for the parent without new first-principles calculations.; Adding PIMES lowers mean test error by 1.4-8.5% across two tree ensembles and three graph neural networks, including pretrained models.
- Inputs: paper abstract and metadata; dataset: SuperCon-derived; toy/synthetic inputs per template pinn_pde
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
