# Exact multiplicativity under conjugate pairing: $\mathsf{QMA}(k)$ parallel repetition, channel norms, and entanglement

- Paper: [2612.47141](https://arxiv.org/abs/2612.47141v1)
- Authors: Naixu Guo, Penghui Yao, Haigang Zhou
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #29 · Score: 0.3322
- Topics: Statistical Mechanics, Quantum Computing & Simulation

## Abstract

When unentangled parties repeat a test or a sender reuses a channel, entangling inputs across copies breaks multiplicativity of acceptance probabilities and additivity of output entropies. Pairing a channel or operator with its complex conjugate yields the strongest known violations, yet we prove that the separable support function $h_{\mathrm{sep}}$, the maximum separable expectation, is multiplicative across conjugate test pairs. For multipartite tests, this gives weak multiplicativity of $h_{\mathrm{sep}}$ with sharp exponent $1/2$, optimal threshold repetition, and direct $\mathsf{QMA}(k)$ amplification without a product test. Via integer output moments and interpolation, we settle Montanaro's question by establishing weak multiplicativity of maximum output Schatten $p$-norms and, equivalently, weak superadditivity of minimum output Rényi entropies for all $1<p\le\infty$. On conjugate channel pairs $\mathcal{N} \otimes \overline{\mathcal{N}}$, minimum output Rényi entropy is additive at integers $p \ge 2$ and infinity, while at and near $p = 1$ we disprove Hastings' two-letter conjecture with unbounded two-copy violations. Through complex interpolation, paired multiplicativity gives a lower bound on conditional entanglement of multipartite information (CEMI). This resolves Lancien and Winter's conjecture for any number of parties, bounding CEMI below by $1/4$ of the squared trace distance to separable states and separating it from squashed entanglement on antisymmetric states by a factor linear in dimension. Regularizing this bound gives an additive, strongly superadditive measure $B$, non-lockable on bipartite states, between CEMI and half the regularized relative entropy of entanglement. Random real projectors show that half the binary relative entropy gives both the optimal repetition exponent and the exact minimum of these measures at fixed acceptance.

## Summary (pipeline, original wording)

- **Problem:** When unentangled parties repeat a test or a sender reuses a channel, entangling inputs across copies breaks multiplicativity of acceptance probabilities and additivity of output entropies.
- **Method:** Pairing a channel or operator with its complex conjugate yields the strongest known violations, yet we prove that the separable support function $h_{\mathrm{sep}}$, the maximum separable expectation, is multiplicative across conjugate test pairs.
- **Key result:** For multipartite tests, this gives weak multiplicativity of $h_{\mathrm{sep}}$ with sharp exponent $1/2$, optimal threshold repetition, and direct $\mathsf{QMA}(k)$ amplification without a product test.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $h_{\mathrm{sep}}$; $h_{\mathrm{sep}}$; $1/2$
- **Source:** https://arxiv.org/abs/2612.47141v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Pairing a channel or operator with its complex conjugate yields the strongest known violations, yet we prove that the separable support function $h_{\mathrm{sep}}$, the maximum separable expectation, is multiplicative ac; Via integer output moments and interpolation, we settle Montanaro's question by establishing weak multiplicativity of maximum output Schatten $p$-norms and, equivalently, weak superadditivity of minimum output Rényi entr; On conjugate channel pairs $\mathcal{N} \otimes \overline{\mathcal{N}}$, minimum output Rényi entropy is additive at integers $p \ge 2$ and infinity, while at and near $p = 1$ we disprove Hastings' two-letter conjecture ; This resolves Lancien and Winter's conjecture for any number of parties, bounding CEMI below by $1/4$ of the squared trace distance to separable states and separating it from squashed entanglement on antisymmetric states
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
