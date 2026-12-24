# Complexity of Real-Time Quantum Impurity Dynamics

- Paper: [2612.39674](https://arxiv.org/abs/2612.39674v1)
- Authors: Aaron Trowbridge
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #1 · Score: 0.4334
- Topics: Condensed Matter, Statistical Mechanics

## Abstract

Static properties of quantum impurity models are classically polynomial-time, whereas general real-time evolution is BQP-complete. We locate the boundary for real-time correlators in the correlated thermal state. For O(1) orbitals and piecewise-analytic fermionic baths, we give a $2^{O(\log^2((t+β)/δ))}$-time algorithm at all temperatures (including driven models) and an $Ω(\log^2)$ gapless $T=0$ mode lower bound. Contractive Bethe-lattice DMFT runs unconditionally--without smooth iterates, which fail at $U=0$--in time $((1+Λ_{\mathrm{imp}}+t_*)L_{\mathcal{C}}/δ)^{O(\log(1/δ)/\log\log(1/δ))}$. The cost is polynomial for gapped $T=0$ baths, Gaussian baths at any fixed $β\ge 0$, and short-time discrete baths, and quasipolynomial for gapped discrete ground states. For bounded impurities in smooth bosonic baths, we give a $2^{O(\log^3 X)}$ algorithm for quenches, statics ($r>0$), and correlated dynamics ($r\ge 1$). Conversely, for time-independent $L$-level Hamiltonians at $β=\mathrm{poly}(L)$, equilibrium Green's functions are BQP-complete already for the single-orbital Anderson model ($N_{\mathrm{orb}}=1$, $U n_\uparrow n_\downarrow$, even with $E/Δ=\mathrm{poly}(L)$ and $1/\mathrm{poly}(L)$-wide Lorentzians) and a $\le 4$-wave $12$-mode bosonic impurity; at $β=0$ they are DQC1-complete with $O(\log L)$ orbitals. Smooth baths are NP-/QMA-hard in $N_{\mathrm{orb}}$ at low $T$ and BQP-complete for many-fold OTOCs or aperiodic drives. All theorems, algorithms, runtimes, and hardness proofs are verified in Lean 4.

## Summary (pipeline, original wording)

- **Problem:** Static properties of quantum impurity models are classically polynomial-time, whereas general real-time evolution is BQP-complete.
- **Method:** We locate the boundary for real-time correlators in the correlated thermal state.
- **Key result:** For O(1) orbitals and piecewise-analytic fermionic baths, we give a $2^{O(\log^2((t+β)/δ))}$-time algorithm at all temperatures (including driven models) and an $Ω(\log^2)$ gapless $T=0$ mode lower bound.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Contractive Bethe-lattice DMFT runs unconditionally--without smooth iterates, which fail at $U=0$--in time $((1+Λ_{\mathrm{imp}}+t_*)L_{\mathcal{C}}/δ)^{O(\log(1/δ)/\log\log(1/δ))}$.
- **Datasets:** MATH
- **Equations (LaTeX):** $2^{O(\log^2((t+β)/δ))}$; $Ω(\log^2)$; $T=0$
- **Source:** https://arxiv.org/abs/2612.39674v1
- **Key numbers:**
  - 12 reported value — Conversely, for time-independent $L$-level Hamiltonians at $β=\mathrm{poly}(L)$, equilibrium Green's functions are BQP-complete already for the single-orbital Anderson model ($N_{\mathrm{orb}}=1$, $U  (source: https://arxiv.org/abs/2612.39674v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: real-time
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We locate the boundary for real-time correlators in the correlated thermal state.; For O(1) orbitals and piecewise-analytic fermionic baths, we give a $2^{O(\log^2((t+β)/δ))}$-time algorithm at all temperatures (including driven models) and an $Ω(\log^2)$ gapless $T=0$ mode lower bound.; For bounded impurities in smooth bosonic baths, we give a $2^{O(\log^3 X)}$ algorithm for quenches, statics ($r>0$), and correlated dynamics ($r\ge 1$).
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
