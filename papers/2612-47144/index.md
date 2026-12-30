# Query-Optimal Simulation of Non-Unitary Dynamics with Noncommuting Transport and Dissipation via Passive Quantum Feedback

- Paper: [2612.47144](https://arxiv.org/abs/2612.47144v1)
- Authors: Xiantao Li
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Real-time evolution $e^{-iHT}$ and imaginary-time evolution $e^{-KT}$ each admit efficient quantum algorithms. Can a single circuit simulate $e^{-(iH+K)T}$ while retaining their individual query complexities when $H$ and $K$ do not commute? Low and Somma [arXiv:2508.19238] posed whether a linear combination of Hamiltonian simulations can achieve a square-root dependence on the dissipation scale given square-root access to $K$. Using passive quantum feedback, we attain their proposed query bound and sharpen its precision dependence, even for time-dependent generators. For Hermitian $H(t)$ with $\|H(t)\|\leα$ and $0\preceq K(t)\preceqβI$, we block encode the propagator of $-iH(t)-K(t)$ with unit normalization and error $\varepsilon$. At fixed accuracy, our circuit uses $O(1+αT)$ queries to $H/α$ and $O(1+\sqrt{βT})$ queries to $I-K/β$ or $C/\sqrtβ$ with $K=C^\dagger C$. Both bounds are individually optimal for scales of at least one. For standard advection-diffusion discretizations, both costs grow at most linearly with the inverse mesh spacing. We also prove the bounded polynomial approximation degree $Θ(βT\log(1/\varepsilon))$ predicted by Low and Somma, establishing the optimal total query complexity $Θ(αT+βT\log(1/\varepsilon))$ for ordinary $K/β$ access at normalization two when $βT\ge1$. Finally, for coupling to a sector with prescribed decay $Γ=γI$, we characterize the crossover between coherent and dissipative query costs.

## Summary (pipeline, original wording)

_No summary generated._
