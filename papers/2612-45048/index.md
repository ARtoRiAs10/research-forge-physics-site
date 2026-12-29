# Precision Where It Matters: Arithmetic and Spatial Mixed Precision for Faster, Energy-Efficient Turbulence Simulations on GPUs

- Paper: [2612.45048](https://arxiv.org/abs/2612.45048v1)
- Authors: Kartik Ruikar, CP AbdulGafoor, Ritu Raj Kumar, BB Raghuram, Nagabhushana Rao Vadlamani
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Modern GPUs execute reduced-precision (FP32) arithmetic at a far higher throughput than higher-precision (FP64). However, the growth and concentration of precision-related errors in the instantaneous solution remain unexplored. For a transitional NACA~0012 airfoil at $Re_c = 2\times10^5$ computed with an internal high-order finite-difference solver, FP32 misses the separation and reattachment and corrupts Reynolds stresses. The sub-precision error is traced to accumulation and cancellation in a few arithmetic stages and concentrates in the unsteady regions of the flow. On this basis, two mixed-precision strategies are proposed: Arithmetic Mixed Precision (AMP) and Spatial Mixed Precision (SMP). A kernel-level roofline analysis on six GPU architectures, from the V100 to the B200 encompassing four generations, shows that the gain depends jointly on the arithmetic intensity and on whether the kernels saturate the memory bandwidth. The filter and flux kernels are hence reformulated to take advantage of mixed precision. A framework is then proposed to estimate the mixed-precision gains for a given solver, problem, and GPU before implementation. For a supersonic turbulent boundary layer at Mach~1.3, both strategies reproduce the FP64 statistics and the estimator predicts the time per iteration within $8\%$ on all GPUs tested. Mixed precision reduces the runtime by $1.2-1.9$ times, the energy by $30\%-50\%$, and the cloud cost by $20\%-50\%$ depending on the GPU architecture. Workstation GPUs thus reach about $75\%$ of the throughput of server-grade GPUs in FP64, at about half the energy and a third of the cost.

## Summary (pipeline, original wording)

_No summary generated._
