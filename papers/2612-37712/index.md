# Local determination of low-energy states and gap stability in quantum spin chains

- Paper: [2612.37712](https://arxiv.org/abs/2612.37712v1)
- Authors: Stefan Teufel
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #31 · Score: 0.3288
- Topics: Condensed Matter

## Abstract

Consider a quantum spin chain on $\mathbb{Z}$ with a finite-range interaction $Φ_0$ of period $m$. Assume that $ω_0$ is its only $m$-periodic ground state and that the GNS Hamiltonian of $ω_0$ has a gap $γ>0$ above a simple eigenvalue at zero. We prove quantitative local determination of low-energy states for any interaction $Ξ$ that agrees with $Φ_0$ in a region $U$. We allow arbitrary terms in $U^c$ and controlled changes across the boundary. Let $L\ge0$ be any Hamiltonian implementing the dynamics of $Ξ$, for example the GNS Hamiltonian of a ground state of $Ξ$. For any fixed $0\le E_*<γ$, every state in the spectral window $[0,E_*]$ of $L$ agrees locally with $ω_0$ up to errors that decay exponentially with distance from $U^c$. On finite chains the bound is uniform over boundary terms, even those coupling the ends. Local determination implies that $ω_0$ is the unique ground state. The gaps on rings of length divisible by $m$ converge to $γ$. On chains with free ends, every state in the window satisfies an area law and the low-energy subspace has uniformly bounded dimension. With endpoints fixed modulo $m$, the ordered excitation energies, capped at $E_*$, converge exponentially fast. A uniform gap eventually separates the levels approaching the ground energy from the rest. For $Φ_λ=Φ_0+λ\mathcal{V}$ with $\mathcal{V}$ exponentially decaying and possibly nonperiodic, the bulk gap is $γ+O(|λ|)$. For fixed $E_*$ and small $|λ|$, we prove local determination with stretched-exponential decay relative to the unique ground state $ω_λ$. The area law, dimension bound and gap above the lowest open-chain levels persist. All results apply to the spin-one Heisenberg antiferromagnet. With free ends, the splitting between the lowest singlet and triplet decays exponentially with chain length.

## Summary (pipeline, original wording)

- **Problem:** Consider a quantum spin chain on $\mathbb{Z}$ with a finite-range interaction $Φ_0$ of period $m$.
- **Method:** Assume that $ω_0$ is its only $m$-periodic ground state and that the GNS Hamiltonian of $ω_0$ has a gap $γ>0$ above a simple eigenvalue at zero.
- **Key result:** Consider a quantum spin chain on $\mathbb{Z}$ with a finite-range interaction $Φ_0$ of period $m$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Assume that $ω_0$ is its only $m$-periodic ground state and that the GNS Hamiltonian of $ω_0$ has a gap $γ>0$ above a simple eigenvalue at zero.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathbb{Z}$; $Φ_0$; $. Assume that$
- **Source:** https://arxiv.org/abs/2612.37712v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: control, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We prove quantitative local determination of low-energy states for any interaction $Ξ$ that agrees with $Φ_0$ in a region $U$.; We allow arbitrary terms in $U^c$ and controlled changes across the boundary.; The gaps on rings of length divisible by $m$ converge to $γ$.; For fixed $E_*$ and small $|λ|$, we prove local determination with stretched-exponential decay relative to the unique ground state $ω_λ$.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
