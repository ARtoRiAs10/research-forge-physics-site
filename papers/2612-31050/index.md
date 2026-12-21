# MockKATs: Comparing mock MeerKAT HI-21cm samples to MIGHTEE-HI galaxies

- Paper: [2612.31050](https://arxiv.org/abs/2612.31050v1)
- Authors: Marcin Glowacki, Romeel Davé, Mathieu Perron-Cormier, Kristine Spekkens, Kyle A. Oman, Nathan Deg, Koloina R. Rambeloson, Filip Huško, Natasha Maddox, Anastasia A. Ponomareva, Joop Schaye, Maarten Baes, Evgenii Chaikin, Seoyoung Lyla Jung, Michalina Maksymowicz-Maciata, Alexander J. Richings, Gauri Sharma, Amidou Sorgho
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #47 · Score: 0.2768
- Topics: Astrophysics, Computational Methods

## Abstract

MeerKAT surveys of the atomic hydrogen (HI) content of galaxies, such as the MeerKAT International GigaHertz Tiered Extragalactic Exploration-HI (MIGHTEE-HI), are producing samples of hundreds of HI detections, enabling new tests of galaxy evolution models employed in hydrodynamical simulations. Using published MIGHTEE-HI catalogues, we create mock samples of HI galaxies from the Simba and Simba-C high-resolution and 100 $h^{-1}$Mpc boxes, and the COLIBRE L200m6 simulation box, and construct mock spectral-line 21-cm data cubes with the Mock Observation Cubes of HI (MOCHI) tool. We investigate the differences between samples selected only on observed HI mass, versus selection including stellar mass ($M_{*}$) information. When using stellar mass information in sample selection, we find that COLIBRE, with larger box sizes and higher mass resolution, is better able to replicate a representative sample, although Simba and Simba-C fare better at reproducing the highest $f_{\rm HI}$ ($M_{\rm HI}$/$M_{*}$) sources (log$_{\rm 10}$($f_{\rm HI}$) $> 1$). The $M_{\rm HI}$-only selection method deviates more from MIGHTEE measures of $M_{\rm HI}$ or star formation rate at the high-$M_{*}$ end. Accurate $M_{\rm HI}$ values are recovered from the majority of mock HI cubes that have typical MIGHTEE-HI noise included. When considering inclination-corrected W50 spectral-line widths, generally good agreement is found between the mock cubes and observed MIGHTEE measurements; mock cubes from Simba and COLIBRE have a slightly smaller median W50, while Simba-C mock cubes have slightly higher median W50 measurements

## Summary (pipeline, original wording)

- **Problem:** MeerKAT surveys of the atomic hydrogen (HI) content of galaxies, such as the MeerKAT International GigaHertz Tiered Extragalactic Exploration-HI (MIGHTEE-HI), are producing samples of hundreds of HI detections, enabling new tests of galaxy evolution models employed in hydrodynamical simulations.
- **Method:** Using published MIGHTEE-HI catalogues, we create mock samples of HI galaxies from the Simba and Simba-C high-resolution and 100 $h^{-1}$Mpc boxes, and the COLIBRE L200m6 simulation box, and construct mock spectral-line 21-cm data cubes with the Mock Observation Cubes of HI (MOCHI) tool.
- **Key result:** Using published MIGHTEE-HI catalogues, we create mock samples of HI galaxies from the Simba and Simba-C high-resolution and 100 $h^{-1}$Mpc boxes, and the COLIBRE L200m6 simulation box, and construct mock spectral-line 21-cm data cubes with the Mock Observation Cubes of HI (MOCHI) tool.
- **Claimed novelty:** MeerKAT surveys of the atomic hydrogen (HI) content of galaxies, such as the MeerKAT International GigaHertz Tiered Extragalactic Exploration-HI (MIGHTEE-HI), are producing samples of hundreds of HI detections, enabling new tests of galaxy evolution models employed in hydrodynamical simulations.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $h^{-1}$; $M_{*}$; $f_{\rm HI}$
- **Source:** https://arxiv.org/abs/2612.31050v1
- **Key numbers:**
  - 100 reported value — Using published MIGHTEE-HI catalogues, we create mock samples of HI galaxies from the Simba and Simba-C high-resolution and 100 $h^{-1}$Mpc boxes, and the COLIBRE L200m6 simulation box, and construct  (source: https://arxiv.org/abs/2612.31050v1)
  - 21 reported value — Using published MIGHTEE-HI catalogues, we create mock samples of HI galaxies from the Simba and Simba-C high-resolution and 100 $h^{-1}$Mpc boxes, and the COLIBRE L200m6 simulation box, and construct  (source: https://arxiv.org/abs/2612.31050v1)
  - 10 reported value — When using stellar mass information in sample selection, we find that COLIBRE, with larger box sizes and higher mass resolution, is better able to replicate a representative sample, although Simba and (source: https://arxiv.org/abs/2612.31050v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Using published MIGHTEE-HI catalogues, we create mock samples of HI galaxies from the Simba and Simba-C high-resolution and 100 $h^{-1}$Mpc boxes, and the COLIBRE L200m6 simulation box, and construct mock spectral-line 2; We investigate the differences between samples selected only on observed HI mass, versus selection including stellar mass ($M_{*}$) information.; When using stellar mass information in sample selection, we find that COLIBRE, with larger box sizes and higher mass resolution, is better able to replicate a representative sample, although Simba and Simba-C fare better
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
