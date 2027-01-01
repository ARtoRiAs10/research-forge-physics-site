# A ridge basis for inverse MHD equilibrium calculations with sharp plasma boundaries

- Paper: [2612.51088](https://arxiv.org/abs/2612.51088v1)
- Authors: Siena Hurwitz, Matt Landreman
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The separatrix of a toroidal fusion plasma bounds the region that ideal MHD equilibria describe and plays a key role in divertor behavior. Even so, inverse equilibrium solvers such as VMEC and DESC struggle to model the sharp ridges a separatrix forms along its X-lines. To represent an arbitrary separatrix and compute equilibria up to it, we construct a ridge basis, based upon the conventional Fourier-Zernike basis, that generates sharp corners along prescribed X-lines while keeping the magnetic field bounded and continuous; the current density is also bounded for suitable choices of the rotational transform and pressure profiles. We present two methods of imposing the boundary: the standard `hard boundary' constraint, which fixes the boundary to its initial fit, and a new `soft boundary' method, which lets the boundary move during the solve, subject to a penalty on its distance from the separatrix. We test the basis on a two-dimensional field with a pentagonal separatrix and a known analytic solution, and on equilibria whose last closed flux surface is the $ι=5/5$ W7-X vacuum separatrix. In the first case, the ridge basis with a soft boundary reproduces the exact poloidal field to about 3%, with nearly six times lower field error and around twenty times lower boundary error than a hard boundary Zernike solve with a similar number of degrees of freedom. For W7-X, the same comparison gives a boundary error roughly 50 to 100 times lower, though generally at the cost of a higher force balance error.

## Summary (pipeline, original wording)

_No summary generated._
