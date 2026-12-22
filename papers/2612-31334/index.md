# The Milky Way circular velocity curve traced by classical Cepheids in Gaia DR4

- Paper: [2612.31334](https://arxiv.org/abs/2612.31334v1)
- Authors: Giacomo Monari
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #14 · Score: 0.3333
- Topics: Physics-Informed ML

## Abstract

Recent measurements of the Milky Way rotation curve from giant stars suggest a steep decline beyond 19 kpc, with important implications for the mass of the Galactic halo. I aim to measure the circular velocity curve of the Milky Way out to the largest Galactocentric radii accessible with classical Cepheids in Gaia DR4 and to determine how rapidly the circular speed falls in the outer disc. I combine mid-infrared distances with Gaia DR4 astrometry and line-of-sight velocities for 1893 classical Cepheids. I fit their in-plane velocities with a Shu distribution function, allowing for local variations in the circular speed while fitting the Solar position and motion. I use backward orbit integrations to model the response to a rotating bar and spiral arms. With the GRAVITY and Sgr A* priors, I obtain a local circular speed of $230.8^{+1.2}_{-1.0}\,\mathrm{km\,s^{-1}}$. The circular speed rises by $8.0\pm1.1\,\mathrm{km\,s^{-1}}$ between 10.5 and 13 kpc and falls by $14.6^{+2.8}_{-2.9}\,\mathrm{km\,s^{-1}}$ between 13 and 19 kpc. Both features persist when I relax the Solar priors or include the bar and spiral arms. At 22 kpc the reference axisymmetric model yields $v_{\mathrm{c}}=222.5^{+4.8}_{-5.1}\,\mathrm{km\,s^{-1}}$. The Cepheids favour a relatively high circular speed in the outer disc and show little evidence for the onset of a Keplerian decline near 19 kpc. The small number of stars beyond 20 kpc limits the precision with which I can measure the slope there.

## Summary (pipeline, original wording)

- **Problem:** Recent measurements of the Milky Way rotation curve from giant stars suggest a steep decline beyond 19 kpc, with important implications for the mass of the Galactic halo.
- **Method:** I aim to measure the circular velocity curve of the Milky Way out to the largest Galactocentric radii accessible with classical Cepheids in Gaia DR4 and to determine how rapidly the circular speed falls in the outer disc.
- **Key result:** Recent measurements of the Milky Way rotation curve from giant stars suggest a steep decline beyond 19 kpc, with important implications for the mass of the Galactic halo.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $230.8^{+1.2}_{-1.0}\,\mathrm{km\,s^{-1}}$; $8.0\pm1.1\,\mathrm{km\,s^{-1}}$; $14.6^{+2.8}_{-2.9}\,\mathrm{km\,s^{-1}}$
- **Source:** https://arxiv.org/abs/2612.31334v1
- **Key numbers:**
  - 19 reported value — Recent measurements of the Milky Way rotation curve from giant stars suggest a steep decline beyond 19 kpc, with important implications for the mass of the Galactic halo. (source: https://arxiv.org/abs/2612.31334v1)
  - 1893 reported value — I combine mid-infrared distances with Gaia DR4 astrometry and line-of-sight velocities for 1893 classical Cepheids. (source: https://arxiv.org/abs/2612.31334v1)
  - 230.8 reported value — With the GRAVITY and Sgr A* priors, I obtain a local circular speed of $230.8^{+1.2}_{-1.0}\,\mathrm{km\,s^{-1}}$. (source: https://arxiv.org/abs/2612.31334v1)
  - 1.2 reported value — With the GRAVITY and Sgr A* priors, I obtain a local circular speed of $230.8^{+1.2}_{-1.0}\,\mathrm{km\,s^{-1}}$. (source: https://arxiv.org/abs/2612.31334v1)
  - 1.0 reported value — With the GRAVITY and Sgr A* priors, I obtain a local circular speed of $230.8^{+1.2}_{-1.0}\,\mathrm{km\,s^{-1}}$. (source: https://arxiv.org/abs/2612.31334v1)
  - 8.0 reported value — The circular speed rises by $8.0\pm1.1\,\mathrm{km\,s^{-1}}$ between 10.5 and 13 kpc and falls by $14.6^{+2.8}_{-2.9}\,\mathrm{km\,s^{-1}}$ between 13 and 19 kpc. (source: https://arxiv.org/abs/2612.31334v1)

## Buildability

- Method family: nbody_integrator
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (nbody_integrator)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (nbody_integrator)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The circular speed rises by $8.0\pm1.1\,\mathrm{km\,s^{-1}}$ between 10.5 and 13 kpc and falls by $14.6^{+2.8}_{-2.9}\,\mathrm{km\,s^{-1}}$ between 13 and 19 kpc.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template nbody_integrator
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
