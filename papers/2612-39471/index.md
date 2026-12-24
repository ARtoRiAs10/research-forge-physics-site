# Fourth-order quantum master equation for ab initio relaxation of metastable molecular spins

- Paper: [2612.39471](https://arxiv.org/abs/2612.39471v1)
- Authors: Andrea Mattioni, Jake Iles-Smith, Ahsan Nazir, Nicholas F. Chilton
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.3141
- Topics: Quantum Computing & Simulation, Condensed Matter, Computational Methods

## Abstract

Predicting the relaxation and decoherence dynamics of molecular spins is crucial for their application in quantum technologies. While standard rate models effectively capture population decay, tracking quantum coherence during multi-phonon processes requires higher-order open quantum system formulations. Here, we present a time-convolutionless fourth-order (TCL4) quantum master equation implemented via a Padé expansion of the bath correlation functions. This approach reduces traditionally intractable multi-dimensional integrals to efficient tensor contractions, enabling the first ab initio TCL4 simulation of a realistic multi-level molecular spin coupled to thousands of vibrational modes. Our model recovers the competition between one- and two-phonon spin dynamics without ad hoc regularisations, and predicts ground-state dephasing rates that are substantially slower and exhibit a different temperature dependence than previous estimates based on extensions of Fermi's golden rule. Furthermore, we demonstrate that population-coherence mixing occurs exclusively on ultrafast timescales, rigorously justifying the use of population-only models for the metastable dynamics of single-molecule magnets.

## Summary (pipeline, original wording)

- **Problem:** Predicting the relaxation and decoherence dynamics of molecular spins is crucial for their application in quantum technologies.
- **Method:** Here, we present a time-convolutionless fourth-order (TCL4) quantum master equation implemented via a Padé expansion of the bath correlation functions.
- **Key result:** Here, we present a time-convolutionless fourth-order (TCL4) quantum master equation implemented via a Padé expansion of the bath correlation functions.
- **Claimed novelty:** This approach reduces traditionally intractable multi-dimensional integrals to efficient tensor contractions, enabling the first ab initio TCL4 simulation of a realistic multi-level molecular spin coupled to thousands of vibrational modes.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39471v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: efficient, application, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here, we present a time-convolutionless fourth-order (TCL4) quantum master equation implemented via a Padé expansion of the bath correlation functions.; This approach reduces traditionally intractable multi-dimensional integrals to efficient tensor contractions, enabling the first ab initio TCL4 simulation of a realistic multi-level molecular spin coupled to thousands of; Furthermore, we demonstrate that population-coherence mixing occurs exclusively on ultrafast timescales, rigorously justifying the use of population-only models for the metastable dynamics of single-molecule magnets.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
