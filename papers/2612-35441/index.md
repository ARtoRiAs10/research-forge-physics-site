# SEM-FASTGym: Dataset and Reinforcement Learning Agent for Focus and Astigmatism Correction in Scanning Electron Microscopy

- Paper: [2612.35441](https://arxiv.org/abs/2612.35441v1)
- Authors: Kevin Zhang, Magnus Ma, Luke Menezes, Yutong Liu, Yin Zhu, Masha Stanko, Zhi Yi Wang, Dian Yu, Jingyan Zhang, Yang Bai, Jane Howe, Jason Hattrick-Simpers
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.3179
- Topics: Computational Methods

## Abstract

Self-driving laboratories (SDLs) produce materials in large batches and require fast, automated characterization to match their high throughput. Scanning electron microscopy (SEM) is a popular and fundamental technique for surface morphology analysis, making autonomous SEM an attractive solution for high-throughput characterization. However, because focus and astigmatism must be tuned before every micrograph capture, autonomous SEM depends on reliable autofocus and automated stigmator correction (autostig). Existing autofocus and autostig methods are largely calibrated on reference standard specimens or developed in simulation, and the only public SEM aberration dataset consists of isolated image pairs that cannot support the training or benchmarking of sequential, closed-loop controllers. This work introduces SEM-FASTGym (Focus and ASTigmation Gym), the first publicly available SEM dataset that exhaustively samples the focus and stigmation parameter space around expert-tuned optimal settings across diverse real specimens. Eleven autofocus and autostig methods across classical, spectral, model-based, Bayesian, and supervised families are benchmarked using SEM-FASTGym. A proposed lightweight reinforcement learning (RL) agent outperforms all benchmarked methods across diverse morphologies and magnifications, especially under tight step budgets, while remaining close to the optimum when it fails. The dataset, environment, and benchmark are publicly released to support open development of autonomous microscope control.

## Summary (pipeline, original wording)

- **Problem:** However, because focus and astigmatism must be tuned before every micrograph capture, autonomous SEM depends on reliable autofocus and automated stigmator correction (autostig).
- **Method:** Scanning electron microscopy (SEM) is a popular and fundamental technique for surface morphology analysis, making autonomous SEM an attractive solution for high-throughput characterization.
- **Key result:** A proposed lightweight reinforcement learning (RL) agent outperforms all benchmarked methods across diverse morphologies and magnifications, especially under tight step budgets, while remaining close to the optimum when it fails.
- **Claimed novelty:** This work introduces SEM-FASTGym (Focus and ASTigmation Gym), the first publicly available SEM dataset that exhaustively samples the focus and stigmation parameter space around expert-tuned optimal settings across diverse real specimens.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** This work introduces SEM-FASTGym (Focus and ASTigmation Gym), the first publicly available SEM dataset that exhaustively samples the focus and stigmation parameter space around expert-tuned optimal settings across diverse real specimens.
- **Limitations:** However, because focus and astigmatism must be tuned before every micrograph capture, autonomous SEM depends on reliable autofocus and automated stigmator correction (autostig).; A proposed lightweight reinforcement learning (RL) agent outperforms all benchmarked methods across diverse morphologies and magnifications, especially under tight step budgets, while remaining close to the optimum when it fails.
- **Datasets:** SEM, The
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35441v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: control, benchmark, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: This work introduces SEM-FASTGym (Focus and ASTigmation Gym), the first publicly available SEM dataset that exhaustively samples the focus and stigmation parameter space around expert-tuned optimal settings across divers; A proposed lightweight reinforcement learning (RL) agent outperforms all benchmarked methods across diverse morphologies and magnifications, especially under tight step budgets, while remaining close to the optimum when 
- Inputs: paper abstract and metadata; dataset: SEM; dataset: The
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
