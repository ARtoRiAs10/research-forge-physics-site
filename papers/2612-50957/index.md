# Comparing Hybrid KEM Combiners Across Component Pairs

- Paper: [2612.50957](https://arxiv.org/abs/2612.50957v1)
- Authors: Mohammadreza Khellat, Soroosh Nasoori
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #24 · Score: 0.3406
- Topics: Quantum Computing & Simulation

## Abstract

A post-quantum/traditional hybrid KEM $Γ[Π_{\mathrm{PQ}},Π_{\mathrm{T}}]$ applies a combiner $Γ$ to a pair of component KEMs, and combiners are compared by what they cost and what they leave to an adversary. Such a comparison is always made at some pair. If changing the pair can reverse which combiner is larger, the comparison is about that pair rather than about the combiners. We state that requirement for the concatenation combiner of RFC 10024 and the LAMPS composite ML-KEM combiner at the three pairs both specify. The requirement is that the difference keep one sign across the pairs. We prove that if the pair moves the difference by less than twice the smallest absolute difference, then changing the pair cannot reverse the ranking. The constant 2 is sharp. The same ranking holds after every strictly monotone recalibration of the quantity, even one that differs per pair. The pair leaves the difference unchanged exactly when the quantity is additive in pair and combiner. Since the LAMPS output is a function of the concatenation and the public values, every quantity that cannot grow under such post-processing ranks the two combiners the same way at every pair. This holds against adversaries with quantum side information. The remaining quantities are settled by measurement. Emitted length passes with margin, free context bits pass narrowly, and the Keccak permutation count passes with its ratio exactly at the sharp threshold.

## Summary (pipeline, original wording)

- **Problem:** A post-quantum/traditional hybrid KEM $Γ[Π_{\mathrm{PQ}},Π_{\mathrm{T}}]$ applies a combiner $Γ$ to a pair of component KEMs, and combiners are compared by what they cost and what they leave to an adversary.
- **Method:** Such a comparison is always made at some pair.
- **Key result:** We state that requirement for the concatenation combiner of RFC 10024 and the LAMPS composite ML-KEM combiner at the three pairs both specify.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** The remaining quantities are settled by measurement.
- **Datasets:** MATH
- **Equations (LaTeX):** $Γ[Π_{\mathrm{PQ}},Π_{\mathrm{T}}]$
- **Source:** https://arxiv.org/abs/2612.50957v1
- **Key numbers:**
  - 10024 reported value — We state that requirement for the concatenation combiner of RFC 10024 and the LAMPS composite ML-KEM combiner at the three pairs both specify. (source: https://arxiv.org/abs/2612.50957v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: A post-quantum/traditional hybrid KEM $Γ[Π_{\mathrm{PQ}},Π_{\mathrm{T}}]$ applies a combiner $Γ$ to a pair of component KEMs, and combiners are compared by what they cost and what they leave to an adversary.; We state that requirement for the concatenation combiner of RFC 10024 and the LAMPS composite ML-KEM combiner at the three pairs both specify.; We prove that if the pair moves the difference by less than twice the smallest absolute difference, then changing the pair cannot reverse the ranking.; The remaining quantities are settled by measurement.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
