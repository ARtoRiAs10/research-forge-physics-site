# PIG: Physics-Informed Gaussians as Adaptive Parametric Mesh Representations

- Paper: [2412.05994](https://arxiv.org/abs/2412.05994v3)
- Authors: Namgyu Kang, Jaemin Oh, Youngjoon Hong, Eunbyung Park
- Published: 2024-12-08 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #8 · Score: 0.0678
- Topics: Physics-Informed ML, Computational Methods, Statistical Mechanics

## Abstract

The numerical approximation of partial differential equations (PDEs) using neural networks has seen significant advancements through Physics-Informed Neural Networks (PINNs). Despite their straightforward optimization framework and flexibility in implementing various PDEs, PINNs often suffer from limited accuracy due to the spectral bias of Multi-Layer Perceptrons (MLPs), which struggle to effectively learn high-frequency and nonlinear components. Recently, parametric mesh representations in combination with neural networks have been investigated as a promising approach to eliminate the inductive bias of MLPs. However, they usually require high-resolution grids and a large number of collocation points to achieve high accuracy while avoiding overfitting. In addition, the fixed positions of the mesh parameters restrict their flexibility, making accurate approximation of complex PDEs challenging. To overcome these limitations, we propose Physics-Informed Gaussians (PIGs), which combine feature embeddings using Gaussian functions with a lightweight neural network. Our approach uses trainable parameters for the mean and variance of each Gaussian, allowing for dynamic adjustment of their positions and shapes during training. This adaptability enables our model to optimally approximate PDE solutions, unlike models with fixed parameter positions. Furthermore, the proposed approach maintains the same optimization framework used in PINNs, allowing us to benefit from their excellent properties. Experimental results show the competitive performance of our model across various PDEs, demonstrating its potential as a robust tool for solving complex PDEs. Our project page is available at https://namgyukang.github.io/Physics-Informed-Gaussians/

## Summary (pipeline, original wording)

- **Problem:** However, they usually require high-resolution grids and a large number of collocation points to achieve high accuracy while avoiding overfitting.
- **Method:** To overcome these limitations, we propose Physics-Informed Gaussians (PIGs), which combine feature embeddings using Gaussian functions with a lightweight neural network.
- **Key result:** However, they usually require high-resolution grids and a large number of collocation points to achieve high accuracy while avoiding overfitting.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, they usually require high-resolution grids and a large number of collocation points to achieve high accuracy while avoiding overfitting.; To overcome these limitations, we propose Physics-Informed Gaussians (PIGs), which combine feature embeddings using Gaussian functions with a lightweight neural network.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2412.05994v3

## Buildability

- Method family: pinn_pde
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (pinn_pde); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (pinn_pde); +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To overcome these limitations, we propose Physics-Informed Gaussians (PIGs), which combine feature embeddings using Gaussian functions with a lightweight neural network.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template pinn_pde
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
