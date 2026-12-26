# Quantum theory from correlations

- Paper: [2612.41279](https://arxiv.org/abs/2612.41279v1)
- Authors: Alexander Streltsov
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.3239
- Topics: Quantum Computing & Simulation

## Abstract

Quantum mechanics describes nature through an abstract mathematical formalism, yet experiments record only the statistics of their outcomes. Do these statistics force the formalism, or could a different theory reproduce them? Here we show that the correlations of a single experiment can certify that a theory contains quantum mechanics. We work in a finite-dimensional framework in which a theory allows any deterministic operation it can approximate to arbitrary accuracy. We also assume information causality, under which the information a receiver can gain about independent random bits, summed over all possible requests, cannot exceed the number of bits sent. If such a theory reproduces the quantum predictions for one network experiment exactly, with seven laboratories and eight independent sources, then it contains systems that behave like quantum bits: alone and in any number, their states, measurements and transformations are precisely those of quantum mechanics. The certification is device-independent: these systems are built from the tested devices, about whose inner workings nothing is assumed. The theory then reproduces every correlation that quantum mechanics predicts for finite-dimensional systems.

## Summary (pipeline, original wording)

- **Problem:** Quantum mechanics describes nature through an abstract mathematical formalism, yet experiments record only the statistics of their outcomes.
- **Method:** Here we show that the correlations of a single experiment can certify that a theory contains quantum mechanics.
- **Key result:** The theory then reproduces every correlation that quantum mechanics predicts for finite-dimensional systems.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** We also assume information causality, under which the information a receiver can gain about independent random bits, summed over all possible requests, cannot exceed the number of bits sent.; The certification is device-independent: these systems are built from the tested devices, about whose inner workings nothing is assumed.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41279v1

## Buildability

- Method family: schrodinger_solver
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (schrodinger_solver); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (schrodinger_solver); +1: practical cues: prediction
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: Here we show that the correlations of a single experiment can certify that a theory contains quantum mechanics.; We work in a finite-dimensional framework in which a theory allows any deterministic operation it can approximate to arbitrary accuracy.; We also assume information causality, under which the information a receiver can gain about independent random bits, summed over all possible requests, cannot exceed the number of bits sent.; If such a theory reproduces the quantum predictions for one network experiment exactly, with seven laboratories and eight independent sources, then it contains systems that behave like quantum bits: alone and in any numb; The theory then reproduces every correlation that quantum mechanics predicts for finite-dimensional systems.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template schrodinger_solver
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
