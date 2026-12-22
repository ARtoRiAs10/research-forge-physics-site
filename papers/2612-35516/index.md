# Agentic Nanoindentation

- Paper: [2612.35516](https://arxiv.org/abs/2612.35516v1)
- Authors: Vivek Chawla, Prasad Iyer, Yang Ho, Ryan R. Wixom, Brad L. Boyce
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Large language model (LLM) agents now operate laboratory instruments, extending self-driving laboratories from closed-loop Bayesian optimization toward hypothesis-driven autonomous experimentation. We apply this capability to nanoindentation, where material hardness and modulus can be extracted by Oliver-Pharr analysis from every load-displacement curve, even when pile-up, thermal drift, indentation size effects, or spatial heterogeneity confound interpretation. We develop an agentic nanoindenter in which an LLM agent plans, executes, and analyzes campaigns on a Bruker TI 990 through the open-source Atlas harness. We evaluate four open-weight and proprietary LLMs on seven emulator-based benchmarks, including negative controls. Enabling reasoning increases correct answers for every model, primarily by changing the measurement strategy (35 of 44 gains). With reasoning, the open-weight GLM-5.2 answers 43 of 51 criteria correctly, against 38 for the proprietary GPT-5.2. Among the errors, GPT-5.2 most often accepts the user's suggested premise, Gemma-4-31B-it commits to the simplest interpretation, and Inkling-Small rarely commits to any. Most agents size their experimental plan based on default heuristics, leaving some trends undetected. A scripted uncertainty estimate reduces wrong claims in a thermal-drift benchmark at no added cost, whereas an LLM critic improves outcomes less and takes up to 2.7 times longer. In a real-world deployment on aluminum, the agent confirms the existence of a pile-up artifact by in situ imaging, applies a literature-based correction with its own code, and flags the inconsistencies that remain. With an expert in the loop, LLM-driven nanoindentation is practical today, and progress toward full autonomy can be measured with these benchmarks.

## Summary (pipeline, original wording)

_No summary generated._
