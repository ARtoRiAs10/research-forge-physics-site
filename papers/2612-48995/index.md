# A generative language-model route from compositions to DFT-tested magnetic candidates in the Ce-Co-Fe-Cu system

- Paper: [2612.48995](https://arxiv.org/abs/2612.48995v1)
- Authors: Yong Wei, Hanning Chen, Tej Lamichhane, Lai Wei, Hongyu Yan, Xiuping Tao
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3861
- Topics: Condensed Matter

## Abstract

Cerium, the most abundant rare earth, is mined in surplus. We ask which compositions of cerium with cobalt, iron, and copper carry a net magnetic moment, and in which crystal structures. A generative language model proposes compositions, and CIF-LLaMA, a fine-tuned Llama 3, writes their structures from the cell composition alone. A universal potential and a magnetism screen reduce 167,823 valid structures to 371 for density functional theory (DFT). DFT reproduced the potential's energies to 0.011 eV/atom on average, and 90% of the 371 reach the DFT moment of ferromagnetic CeFe$_2$. Thirteen compositions absent from the training corpora, which CIF-LLaMA returned consistently, lie within 0.04 eV/atom of the convex hull and reach that moment. Five lie inside a solid solution that experiment has made, so they validate both models. The other eight, with no known phase, are proposed for synthesis. The potential and the screen make large generative searches feasible.

## Summary (pipeline, original wording)

- **Problem:** Cerium, the most abundant rare earth, is mined in surplus.
- **Method:** We ask which compositions of cerium with cobalt, iron, and copper carry a net magnetic moment, and in which crystal structures.
- **Key result:** A generative language model proposes compositions, and CIF-LLaMA, a fine-tuned Llama 3, writes their structures from the cell composition alone.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $_2$
- **Source:** https://arxiv.org/abs/2612.48995v1
- **Key numbers:**
  - 167 reported value — A universal potential and a magnetism screen reduce 167,823 valid structures to 371 for density functional theory (DFT). (source: https://arxiv.org/abs/2612.48995v1)
  - 823 reported value — A universal potential and a magnetism screen reduce 167,823 valid structures to 371 for density functional theory (DFT). (source: https://arxiv.org/abs/2612.48995v1)
  - 371 reported value — A universal potential and a magnetism screen reduce 167,823 valid structures to 371 for density functional theory (DFT). (source: https://arxiv.org/abs/2612.48995v1)
  - 0.011 reported value — DFT reproduced the potential's energies to 0.011 eV/atom on average, and 90% of the 371 reach the DFT moment of ferromagnetic CeFe$_2$. (source: https://arxiv.org/abs/2612.48995v1)
  - 90 reported value (%) — DFT reproduced the potential's energies to 0.011 eV/atom on average, and 90% of the 371 reach the DFT moment of ferromagnetic CeFe$_2$. (source: https://arxiv.org/abs/2612.48995v1)
  - 371 reported value — DFT reproduced the potential's energies to 0.011 eV/atom on average, and 90% of the 371 reach the DFT moment of ferromagnetic CeFe$_2$. (source: https://arxiv.org/abs/2612.48995v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We ask which compositions of cerium with cobalt, iron, and copper carry a net magnetic moment, and in which crystal structures.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
