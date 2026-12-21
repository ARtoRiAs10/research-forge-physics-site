# Primitive Gates for $Σ(36\times 3)$ on a Heterogeneous Qudit Architecture

- Paper: [2612.31274](https://arxiv.org/abs/2612.31274v1)
- Authors: Denis Bitnaya, Henry Lamm, Edison M. Murairi
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #46 · Score: 0.2775
- Topics: Computational Methods, Optics & Photonics

## Abstract

We construct the primitive gates for simulations of pure SU(3) gauge theory with the 108-element discrete subgroup $Σ(36\times3)$ on a register of a quheptacosadit ($d=27$) and a ququart ($d=4$). As native gates we take SNAP and displacement gates on each bosonic mode and, as the entangling gate, a joint SNAP gate on two modes. The multiplication gate needs this gate on two $d=27$ modes, which has not been demonstrated. We compile every piece into layers of these gates, with fidelities evaluated on 120 Fock levels. One Trotter step of a single plaquette then requires 2437 layers when the total infidelity of the compiled pieces is at most $10^{-3}$. These numbers set targets for hardware. With the fastest measured SNAP gates one Trotter step takes milliseconds, and a total error of 1\% per step requires a hardware error per layer of about $4\times10^{-6}$. For photon loss alone in the register that is acted on, this means a cavity lifetime of about 5~s at a layer time of $1.55~μ$s, which assumes a simulated fast SNAP gate, and about 20~s if the idle registers lose photons at the same rate.

## Summary (pipeline, original wording)

- **Problem:** We construct the primitive gates for simulations of pure SU(3) gauge theory with the 108-element discrete subgroup $Σ(36\times3)$ on a register of a quheptacosadit ($d=27$) and a ququart ($d=4$).
- **Method:** As native gates we take SNAP and displacement gates on each bosonic mode and, as the entangling gate, a joint SNAP gate on two modes.
- **Key result:** We construct the primitive gates for simulations of pure SU(3) gauge theory with the 108-element discrete subgroup $Σ(36\times3)$ on a register of a quheptacosadit ($d=27$) and a ququart ($d=4$).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** For photon loss alone in the register that is acted on, this means a cavity lifetime of about 5~s at a layer time of $1.55~μ$s, which assumes a simulated fast SNAP gate, and about 20~s if the idle registers lose photons at the same rate.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $Σ(36\times3)$; $d=27$; $d=4$
- **Source:** https://arxiv.org/abs/2612.31274v1
- **Key numbers:**
  - 108 reported value — We construct the primitive gates for simulations of pure SU(3) gauge theory with the 108-element discrete subgroup $Σ(36\times3)$ on a register of a quheptacosadit ($d=27$) and a ququart ($d=4$). (source: https://arxiv.org/abs/2612.31274v1)
  - 36 reported value — We construct the primitive gates for simulations of pure SU(3) gauge theory with the 108-element discrete subgroup $Σ(36\times3)$ on a register of a quheptacosadit ($d=27$) and a ququart ($d=4$). (source: https://arxiv.org/abs/2612.31274v1)
  - 27 reported value — We construct the primitive gates for simulations of pure SU(3) gauge theory with the 108-element discrete subgroup $Σ(36\times3)$ on a register of a quheptacosadit ($d=27$) and a ququart ($d=4$). (source: https://arxiv.org/abs/2612.31274v1)
  - 27 reported value — The multiplication gate needs this gate on two $d=27$ modes, which has not been demonstrated. (source: https://arxiv.org/abs/2612.31274v1)
  - 120 reported value — We compile every piece into layers of these gates, with fidelities evaluated on 120 Fock levels. (source: https://arxiv.org/abs/2612.31274v1)
  - 2437 reported value — One Trotter step of a single plaquette then requires 2437 layers when the total infidelity of the compiled pieces is at most $10^{-3}$. (source: https://arxiv.org/abs/2612.31274v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We construct the primitive gates for simulations of pure SU(3) gauge theory with the 108-element discrete subgroup $Σ(36\times3)$ on a register of a quheptacosadit ($d=27$) and a ququart ($d=4$).; As native gates we take SNAP and displacement gates on each bosonic mode and, as the entangling gate, a joint SNAP gate on two modes.; We compile every piece into layers of these gates, with fidelities evaluated on 120 Fock levels.; One Trotter step of a single plaquette then requires 2437 layers when the total infidelity of the compiled pieces is at most $10^{-3}$.; With the fastest measured SNAP gates one Trotter step takes milliseconds, and a total error of 1\% per step requires a hardware error per layer of about $4\times10^{-6}$.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
