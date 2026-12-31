# Energy-based quantum diffusion model and associative memory with a single qudit

- Paper: [2612.48996](https://arxiv.org/abs/2612.48996v1)
- Authors: Marcin Płodzień
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recalling a stored image and generating a new one can both be understood as a descent in an energy landscape. We propose an energy-based quantum diffusion model in which classical images are embedded into Hermitian operators acting on a single qudit. Each pixel is represented by its own operator, and the intensities of an image combine these operators into a Hamiltonian, whose ground-state energy forms the landscape over the space of images. The operators are trained such that a measurement of the qudit moves a noisy image downhill, towards the images of the data. Without random kicks this descent completes an image from a part of it, and the qudit acts as an associative memory, whereas in the presence of the kicks it turns noise into new images of a requested class. If the operators commute, each level stores a single image, as in a classical associative memory, and the number of levels limits the number of classes which can be generated. Non-commuting operators replace these separate images by a continuous family, so that even a qubit is not bound by this limit, and a finite temperature makes the generated images more varied. As the gradients of the loss function are given analytically by expectation values, the training can be formulated entirely in terms of measurements, which opens the route to generative learning with many-qudit energy-based models.

## Summary (pipeline, original wording)

_No summary generated._
