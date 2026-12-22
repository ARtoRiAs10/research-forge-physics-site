# Postselection in Thermal Correlations: The Sign of Spin Influence in the Ising Model at Fixed Temperature

- Paper: [2612.31234](https://arxiv.org/abs/2612.31234v1)
- Authors: Ryu Hayakawa
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.3327
- Topics: Statistical Mechanics

## Abstract

We study the complexity of determining the sign of spin influence in the zero-field Ising model (equivalently, whether two specified spins are more likely to agree or to disagree). We establish completeness results for postselected classical computation and a computational phase transition coinciding with the tree uniqueness threshold. (i) At inverse temperature $β=1$, the problem is Promise-PostBPP-complete for every fixed promise gap on graphs of bounded degree with couplings $J_e\in\{-1,+1\}$. (ii) Completeness holds even on regular graphs of fixed degree with $J_e=-1$ on every edge and influence of magnitude at least $0.98$. (iii) On cubic graphs with $J_e=-1$, we establish a computational phase transition that coincides with the Gibbs uniqueness transition on the infinite cubic tree. For $β\leβ_c=\frac{1}{2}\log 3$, a deterministic polynomial-time algorithm determines the sign of a single influence for every fixed promise gap. For each $β>β_c$, the problem is Promise-PostBPP-complete for some fixed gap under randomized reductions. Our reduction encodes postselection on a possibly exponentially rare event in an unconditional two-spin correlation. In (ii), one Gibbs sample suffices even with total variation error $0.1$. Efficient classical sampling would thus imply $\mathsf{PostBPP}=\mathsf{BPP}$, and efficient quantum sampling would imply $\mathsf{PostBPP}\subseteq\mathsf{BQP}$.

## Summary (pipeline, original wording)

- **Problem:** We study the complexity of determining the sign of spin influence in the zero-field Ising model (equivalently, whether two specified spins are more likely to agree or to disagree).
- **Method:** We establish completeness results for postselected classical computation and a computational phase transition coinciding with the tree uniqueness threshold.
- **Key result:** (i) At inverse temperature $β=1$, the problem is Promise-PostBPP-complete for every fixed promise gap on graphs of bounded degree with couplings $J_e\in\{-1,+1\}$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $β=1$; $J_e\in\{-1,+1\}$; $J_e=-1$
- **Source:** https://arxiv.org/abs/2612.31234v1
- **Key numbers:**
  - 0.98 reported value — (ii) Completeness holds even on regular graphs of fixed degree with $J_e=-1$ on every edge and influence of magnitude at least $0.98$. (source: https://arxiv.org/abs/2612.31234v1)
  - 0.1 reported value — In (ii), one Gibbs sample suffices even with total variation error $0.1$. (source: https://arxiv.org/abs/2612.31234v1)

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study the complexity of determining the sign of spin influence in the zero-field Ising model (equivalently, whether two specified spins are more likely to agree or to disagree).; We establish completeness results for postselected classical computation and a computational phase transition coinciding with the tree uniqueness threshold.; (iii) On cubic graphs with $J_e=-1$, we establish a computational phase transition that coincides with the Gibbs uniqueness transition on the infinite cubic tree.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
