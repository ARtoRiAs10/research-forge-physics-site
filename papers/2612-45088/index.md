# Exact transducers from approximate unitaries with an application to the quantum Fourier transform

- Paper: [2612.45088](https://arxiv.org/abs/2612.45088v1)
- Authors: Chris de Hart, Stacey Jeffery
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Transducers are a model of quantum computation that can sometimes represent bounded-error quantum computations exactly. An advantage of this is that approximate computations often require fewer resources than exact ones, or even ones with smaller error, and exact representations of these objects allow many of them to be combined into a single computation without errors adding up. We show how, given an approximate implementation of any unitary $U$, as well as the ability to copy the states $\{U|a\rangle\}_a$ where $\{|a\rangle\}_a$ is the computational basis, we can get an exact transducer for $U$. We apply this to get an exact transducer for the quantum Fourier transform ${\sf QFT}_q$ over a cyclic group of any order $q$ whose complexity is asymptotically the same as any approximate implementation of ${\sf QFT}_q$. For example, for $q=2^n$, the best exact implementation of ${\sf QFT}_q$ uses $O({\bf M}(n))$ gates, where ${\bf M}(n)$ is the complexity of multiplying two $n$-bit integers; our exact transducer has complexity $O(\frac{n}{\log n}{\bf M}(\log n))$, or even $O(n)$ if a recently claimed linear time approximation for ${\sf QFT}_{2^n}$ can be verified. An exact transducer is not the same as an exact circuit for ${\sf QFT}_q$, but we would posit that for most purposes, it is just as good.

## Summary (pipeline, original wording)

_No summary generated._
