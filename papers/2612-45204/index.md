# Data-Computed Low-Order Predictors as Inductive Biases for Neural Network Training

- Paper: [2612.45204](https://arxiv.org/abs/2612.45204v1)
- Authors: A. Constantin, A. Lukas, L. A. Nutricati
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #35 · Score: 0.3212
- Topics: Physics-Informed ML

## Abstract

Neural networks are known to learn low-complexity components of a target function preferentially during training. Motivated by this observation, we ask whether such components can instead be estimated directly from labelled training data and supplied to the network before training. We construct a convolutional low-degree Hermite predictor, in which Hermite polynomials act on the principal components of local image patches, their responses are pooled spatially, and the resulting coefficients are fitted to the labelled training data by ridge regression. The predictor is incorporated as a frozen contribution to the logits of a neural network, which is trained to learn an additive correction. On MNIST, Fashion-MNIST, EuroSAT, and CIFAR-10, we systematically vary the amount of training data and network capacity. We find that the injected predictor gives the largest improvements in generalisation when data or capacity are limited, with the benefit diminishing or disappearing when both are abundant. On MNIST and Fashion-MNIST, the frozen predictor already captures much of the classification problem, whereas on EuroSAT and CIFAR-10 the neural network learns substantial further corrections. In limited-data regimes, Hermite-informed networks outperform weight decay and dropout, and their combination with data augmentation yields further improvements. In limited-capacity regimes, they also outperform knowledge-distillation baselines at comparable computational cost.

## Summary (pipeline, original wording)

- **Problem:** On MNIST and Fashion-MNIST, the frozen predictor already captures much of the classification problem, whereas on EuroSAT and CIFAR-10 the neural network learns substantial further corrections.
- **Method:** Motivated by this observation, we ask whether such components can instead be estimated directly from labelled training data and supplied to the network before training.
- **Key result:** On MNIST, Fashion-MNIST, EuroSAT, and CIFAR-10, we systematically vary the amount of training data and network capacity.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** CIFAR-10, MNIST
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45204v1
- **Key numbers:**
  - 10 reported value — On MNIST, Fashion-MNIST, EuroSAT, and CIFAR-10, we systematically vary the amount of training data and network capacity. (source: https://arxiv.org/abs/2612.45204v1)
  - 10 reported value — On MNIST and Fashion-MNIST, the frozen predictor already captures much of the classification problem, whereas on EuroSAT and CIFAR-10 the neural network learns substantial further corrections. (source: https://arxiv.org/abs/2612.45204v1)

## Buildability

- Method family: pinn_pde
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Motivated by this observation, we ask whether such components can instead be estimated directly from labelled training data and supplied to the network before training.; We construct a convolutional low-degree Hermite predictor, in which Hermite polynomials act on the principal components of local image patches, their responses are pooled spatially, and the resulting coefficients are fit; On MNIST, Fashion-MNIST, EuroSAT, and CIFAR-10, we systematically vary the amount of training data and network capacity.; We find that the injected predictor gives the largest improvements in generalisation when data or capacity are limited, with the benefit diminishing or disappearing when both are abundant.
- Inputs: paper abstract and metadata; dataset: CIFAR-10; dataset: MNIST
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
