# The Maximum Purity Conjecture for Absolutely PPT States

- Paper: [2612.45321](https://arxiv.org/abs/2612.45321v1)
- Authors: Anh T. Tran
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #43 · Score: 0.3169
- Topics: Astrophysics

## Abstract

A bipartite state is absolutely PPT if every unitary conjugate has positive partial transpose. The maximum purity conjecture of Ahiable, Kothakonda, and Winter asserts that the maximum of $\mathrm{Tr}(ρ^2)$ over all absolutely PPT states $ρ$ is attained at one of two prescribed spectra. We prove that for $2\le m\le n$ and $n>2$ the conjecture fails on $\mathbb{C}^m\otimes\mathbb{C}^n$ if and only if $m\ge10$ and \[ \min\left\{\frac{262m-729}{5m},\,28+\frac{570}{m}\right\} \le n\le\frac{m(m-2)(m+4)}{4(m-3)} . \] For each such pair $(m,n)$, we construct an absolutely PPT state with three distinct eigenvalues and purity greater than that of either candidate. In all other cases, the maximizing spectrum is unique and every maximizer is absolutely separable.

## Summary (pipeline, original wording)

- **Problem:** A bipartite state is absolutely PPT if every unitary conjugate has positive partial transpose.
- **Method:** The maximum purity conjecture of Ahiable, Kothakonda, and Winter asserts that the maximum of $\mathrm{Tr}(ρ^2)$ over all absolutely PPT states $ρ$ is attained at one of two prescribed spectra.
- **Key result:** The maximum purity conjecture of Ahiable, Kothakonda, and Winter asserts that the maximum of $\mathrm{Tr}(ρ^2)$ over all absolutely PPT states $ρ$ is attained at one of two prescribed spectra.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.899
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** We prove that for $2\le m\le n$ and $n>2$ the conjecture fails on $\mathbb{C}^m\otimes\mathbb{C}^n$ if and only if $m\ge10$ and \[ \min\left\{\frac{262m-729}{5m},\,28+\frac{570}{m}\right\} \le n\le\frac{m(m-2)(m+4)}{4(m-3)} .
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathrm{Tr}(ρ^2)$; $is attained at one of two prescribed spectra. We prove that for$; $and$; $\min\left\{\frac{262m-729}{5m},\,28+\frac{570}{m}\right\} \le n\le\frac{m(m-2)(m+4)}{4(m-3)} .$
- **Source:** https://arxiv.org/abs/2612.45321v1
- **Key numbers:**
  - 262 reported value — We prove that for $2\le m\le n$ and $n>2$ the conjecture fails on $\mathbb{C}^m\otimes\mathbb{C}^n$ if and only if $m\ge10$ and \[ \min\left\{\frac{262m-729}{5m},\,28+\frac{570}{m}\right\} \le n\le\fr (source: https://arxiv.org/abs/2612.45321v1)
  - 729 reported value — We prove that for $2\le m\le n$ and $n>2$ the conjecture fails on $\mathbb{C}^m\otimes\mathbb{C}^n$ if and only if $m\ge10$ and \[ \min\left\{\frac{262m-729}{5m},\,28+\frac{570}{m}\right\} \le n\le\fr (source: https://arxiv.org/abs/2612.45321v1)
  - 28 reported value — We prove that for $2\le m\le n$ and $n>2$ the conjecture fails on $\mathbb{C}^m\otimes\mathbb{C}^n$ if and only if $m\ge10$ and \[ \min\left\{\frac{262m-729}{5m},\,28+\frac{570}{m}\right\} \le n\le\fr (source: https://arxiv.org/abs/2612.45321v1)
  - 570 reported value — We prove that for $2\le m\le n$ and $n>2$ the conjecture fails on $\mathbb{C}^m\otimes\mathbb{C}^n$ if and only if $m\ge10$ and \[ \min\left\{\frac{262m-729}{5m},\,28+\frac{570}{m}\right\} \le n\le\fr (source: https://arxiv.org/abs/2612.45321v1)

## Buildability

- Method family: schrodinger_solver
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (schrodinger_solver)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (schrodinger_solver)
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We prove that for $2\le m\le n$ and $n>2$ the conjecture fails on $\mathbb{C}^m\otimes\mathbb{C}^n$ if and only if $m\ge10$ and \[ \min\left\{\frac{262m-729}{5m},\,28+\frac{570}{m}\right\} \le n\le\frac{m(m-2)(m+4)}{4(m-; \] For each such pair $(m,n)$, we construct an absolutely PPT state with three distinct eigenvalues and purity greater than that of either candidate.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template schrodinger_solver
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
