# Fast evaluation of spherical harmonic models at scattered points in a spherical shell

- Paper: [2612.35446](https://arxiv.org/abs/2612.35446v1)
- Authors: Patrick Alken, Johnathan K. Burchill
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.3050
- Topics: Astrophysics

## Abstract

Global models of the geomagnetic and gravity fields are spherical harmonic expansions, and evaluating a model of degree $L$ by direct summation costs $O(L^2)$ operations at each point. The processing of satellite data needs these models at many millions of scattered points. We present a method that evaluates internal potential-field models and their first and second derivatives at arbitrary points in a spherical shell, at a cost per point that does not depend on $L$. The radial factors are approximated on the shell by a small set of functions from a weighted singular value decomposition. The weights come from the per-degree mean squares of the irreducible components of the field (radial, horizontal and shear), so that one radial basis serves all of them. Each resulting angular function is represented exactly as a two-dimensional Fourier series on a torus that covers the sphere twice, and is sampled once, by fast Fourier transforms. A point then costs a single weighted sum over a small block of nearby grid nodes. The set-up costs $O(L^3)$ operations, and the memory of the grid grows as $L^2$ for each requested component. We tested the method with the lithospheric field model LCS-1 (degree 185) at 13 years of positions of the three Swarm satellites, and with the Earth Gravitational Model 2008 (degree 2190) at 4 years of positions of the Gravity field and steady-state Ocean Circulation Explorer (GOCE) satellite, against direct summation on every position, and the gravity model also on Earth's topographic surface. With both methods run on the same processors, and including the set-up, the method was up to 74 times faster than direct summation for the magnetic model and up to 3200 times faster for the gravity model at the satellite positions, the gain growing with the model degree.

## Summary (pipeline, original wording)

- **Problem:** Global models of the geomagnetic and gravity fields are spherical harmonic expansions, and evaluating a model of degree $L$ by direct summation costs $O(L^2)$ operations at each point.
- **Method:** We present a method that evaluates internal potential-field models and their first and second derivatives at arbitrary points in a spherical shell, at a cost per point that does not depend on $L$.
- **Key result:** Global models of the geomagnetic and gravity fields are spherical harmonic expansions, and evaluating a model of degree $L$ by direct summation costs $O(L^2)$ operations at each point.
- **Claimed novelty:** We present a method that evaluates internal potential-field models and their first and second derivatives at arbitrary points in a spherical shell, at a cost per point that does not depend on $L$.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $by direct summation costs$; $O(L^3)$; $L^2$
- **Source:** https://arxiv.org/abs/2612.35446v1
- **Key numbers:**
  - 185 reported value — We tested the method with the lithospheric field model LCS-1 (degree 185) at 13 years of positions of the three Swarm satellites, and with the Earth Gravitational Model 2008 (degree 2190) at 4 years o (source: https://arxiv.org/abs/2612.35446v1)
  - 13 reported value — We tested the method with the lithospheric field model LCS-1 (degree 185) at 13 years of positions of the three Swarm satellites, and with the Earth Gravitational Model 2008 (degree 2190) at 4 years o (source: https://arxiv.org/abs/2612.35446v1)
  - 2008 reported value — We tested the method with the lithospheric field model LCS-1 (degree 185) at 13 years of positions of the three Swarm satellites, and with the Earth Gravitational Model 2008 (degree 2190) at 4 years o (source: https://arxiv.org/abs/2612.35446v1)
  - 2190 reported value — We tested the method with the lithospheric field model LCS-1 (degree 185) at 13 years of positions of the three Swarm satellites, and with the Earth Gravitational Model 2008 (degree 2190) at 4 years o (source: https://arxiv.org/abs/2612.35446v1)
  - 74 reported value — With both methods run on the same processors, and including the set-up, the method was up to 74 times faster than direct summation for the magnetic model and up to 3200 times faster for the gravity mo (source: https://arxiv.org/abs/2612.35446v1)
  - 3200 reported value — With both methods run on the same processors, and including the set-up, the method was up to 74 times faster than direct summation for the magnetic model and up to 3200 times faster for the gravity mo (source: https://arxiv.org/abs/2612.35446v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Global models of the geomagnetic and gravity fields are spherical harmonic expansions, and evaluating a model of degree $L$ by direct summation costs $O(L^2)$ operations at each point.; We present a method that evaluates internal potential-field models and their first and second derivatives at arbitrary points in a spherical shell, at a cost per point that does not depend on $L$.; The radial factors are approximated on the shell by a small set of functions from a weighted singular value decomposition.; Each resulting angular function is represented exactly as a two-dimensional Fourier series on a torus that covers the sphere twice, and is sampled once, by fast Fourier transforms.; A point then costs a single weighted sum over a small block of nearby grid nodes.; We tested the method with the lithospheric field model LCS-1 (degree 185) at 13 years of positions of the three Swarm satellites, and with the Earth Gravitational Model 2008 (degree 2190) at 4 years of positions of the G
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
