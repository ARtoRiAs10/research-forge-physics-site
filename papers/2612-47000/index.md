# Learning the inelastic background of XPS survey spectra: a neural background model trained on paired-simulation zero-loss labels

- Paper: [2612.47000](https://arxiv.org/abs/2612.47000v1)
- Authors: Markus Valtiner
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Background subtraction makes quantitative x-ray photoelectron spectroscopy (XPS) operator dependent: the Shirley and Tougaard constructions need a fit window and anchor points for every spectrum. This work aims to remove this choice by learning the background. Running the electron-transport code SESSA on the same sample with and without inelastic scattering gives the extrinsic background, bridged under the photoemission lines by interpolation. bg-NN, a one-dimensional U-Net trained on such labels, infers the background of a whole survey with blanked peaks and takes no operator input. On 16 blind materials simulated after the model was frozen, its mean under-peak error is 2.2 x 10^-3 of the spectrum maximum (automatic mask); a straight line across the mask reaches 1.2 to 2.1. On clean simulations of ten held-out element lines, bridging the blanked peaks gives a lower mean error than wide-window classical backgrounds, whichever bridge is used. Under counting noise bg-NN's errors stay below wide-window Tougaard; at low count rates they exceed 10 x 10^-3 in 2% of cases, a straight line's in 10 to 26%. On noisy held-out surveys its error over all masked channels is 1.9 to 4.7 times lower than the line's (reference mask). On measured element standards, line-area ratios within one spectrum deviate from SESSA by typically 15% with this background, 21% when it is tied to the integration window and 15% with per-line Shirley: no gain in accuracy. Masking, normalization and interpolation limit this first version; simulations with more complete physics could improve the labels. Weights, labels and evaluation record are public.

## Summary (pipeline, original wording)

_No summary generated._
