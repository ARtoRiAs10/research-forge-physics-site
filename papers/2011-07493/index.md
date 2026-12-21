# Extended Falicov-Kimball model: Hartree-Fock vs DMFT approach

- Paper: [2011.07493](https://arxiv.org/abs/2011.07493v1)
- Authors: Konrad Jerzy Kapcia, Romuald Lemański, Marcin Jakub Zygmunt
- Published: 2020-11-15 · Venue: Journal of Physics: Condensed Matter 33, 065602 (2021)
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.0617
- Topics: Condensed Matter

## Abstract

In this work, we study the extended Falicov-Kimball model at half-filling within the Hartree-Fock approach (HFA) (for various crystal lattices) and compare the results obtained with the rigorous ones derived within the dynamical mean field theory (DMFT). The model describes a system, where electrons with spin-$\downarrow$ are itinerant (with hopping amplitude $t$), whereas those with spin-$\uparrow$ are localized. The particles interact via on-site $U$ and intersite $V$ density-density Coulomb interactions. We show that the HFA description of the ground state properties of the model is equivalent to the exact DMFT solution and provides a qualitatively correct picture also for a range of small temperatures. It does capture the discontinuous transition between ordered phases at $U=2V$ for small temperatures as well as correct features of the continuous order-disorder transition. However, the HFA predicts that the discontinuous boundary ends at the isolated-critical point (of the liquid-gas type) and it does not merge with the continuous boundary. This approach cannot also describe properly a change of order of the continuous transition for large $V$ as well as various metal-insulator transitions found within the DMFT.

## Summary (pipeline, original wording)

- **Problem:** In this work, we study the extended Falicov-Kimball model at half-filling within the Hartree-Fock approach (HFA) (for various crystal lattices) and compare the results obtained with the rigorous ones derived within the dynamical mean field theory (DMFT).
- **Method:** We show that the HFA description of the ground state properties of the model is equivalent to the exact DMFT solution and provides a qualitatively correct picture also for a range of small temperatures.
- **Key result:** It does capture the discontinuous transition between ordered phases at $U=2V$ for small temperatures as well as correct features of the continuous order-disorder transition.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, the HFA predicts that the discontinuous boundary ends at the isolated-critical point (of the liquid-gas type) and it does not merge with the continuous boundary.
- **Datasets:** none
- **Equations (LaTeX):** $\downarrow$; $), whereas those with spin-$; $are localized. The particles interact via on-site$
- **Source:** https://arxiv.org/abs/2011.07493v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ising_mc)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we study the extended Falicov-Kimball model at half-filling within the Hartree-Fock approach (HFA) (for various crystal lattices) and compare the results obtained with the rigorous ones derived within the d; We show that the HFA description of the ground state properties of the model is equivalent to the exact DMFT solution and provides a qualitatively correct picture also for a range of small temperatures.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
