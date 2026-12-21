# Flexible quantum error correction in silicon

- Paper: [2612.31343](https://arxiv.org/abs/2612.31343v1)
- Authors: IBM Silicon Spin Qubit Team, Michael Abraham, Edwin Acuna, Moonmoon Akmal, Carter Andrews, Hussein P. Anton, Katherine M. Beech, Aaron J. Bluestone, Jacob Z. Blumoff, Matthew G. Borselli, Brydon Boyd, Jacob T. Boyer, Peter D. Brewer, Steven L. Brown, Joseph D. Broz, Steven S. Bui, Tyler A. Cain, John B. Carpenter, Stephen Carr, Brittany E. Carter, Faustin W. Carter, Matthew D. Chambers, James M. Chappell, Kevin C. Chen, Maxwell D. Choi, Matthew N. H. Chow, Justin E. Christensen, Aaron M. Chronister, Andrew M. Clapper, Abigail A. Coker, Michael D. Cornelius, Gregory M. Crosswhite, Garrison M. Crouch, Stanislav Culaclii, Erik S. Daniel, Dominic Daprano, John K. David, Genalyn S. Devera, J. P. Dodson, Charles R. Elliott, Kevin Eng, Colin P. Feeney, David J. Fialkow, Dylan H. Finestone, Micha N. Fireman, Bryan H. Fong, Trevor M. Fowler, Richie Y. Fu, Zachary A. Geiger, Bradley W. Greene, Rafael Guerra Fuentes, Hrayr K. Gurgenian, Alex Hamill, Brooke M. Hardesty, Jim W. Harrington, Ben M. Harrison, Alex Hirman, Donald A. Hitko, Dominic M. Holloman, Daniel R. Hulbert, Jake M. Hundley, Eric B. Isaacs, Clayton A. C. Jackson, Paul C. Jerger, Barry Johnson, Aaron M. Jones, Michael P. Jura, Adour V. Kabakian, Tyler Keating, Joseph Kerckhoff, Andrey A. Kiselev, Patrick W. Krantz, Thaddeus D. Ladd, Sanaaya Lakdawala, Elias Lawson-Fox, Alwina R. Liu, Manny R. Macias, Theodore K. Macioce, Ryan M. Martin, Daniel S. Matic, Gavin C. Mazur, Ryan McGeehan, Olivia F. Means, Austin E. Meyer, Ivan Milosavljevic, Samuel Mumford, Tina Niknejad, Rebecca N. Nishide, Travis J. Norton, Andrew Pan, Winston Pouse, Eric M. Prophet, Megan Quach, Matthew D. Reed, Marcus D. Rentie, Alec T. Roberson, Zechariah Rogers, Golam Sabbir, Spencer A. Sager, Christopher D. Sanborn, Jonathan S. Sanchez, Rachel H. Sarmiento, Christian J. Schnaible, Cole Scott, Shay M. Seguin, Aaron Smith, Daniel E. Smith, James D. Soash, Kevin C. Staley, Andrea F. Su, June Suh, Bo Sun, Christopher M. Swank, Noah Swimmer, Mariano J. Taboada, Bryan J. Thomas, Yessica Torres, Alan Tran, Ivan Tran, Tommy P. Tran, James R. van Meter, Franklin Vartanian, Daniel Volya, Annette L. Wagner, Daniel R. Ward, Aaron J. Weinstein, Abigail L. Wessels, Thomas V. Westrick, Evan T. White, Randall M. White, Parker Williams, Catrina E. Wilson, Courtney P. Wilt, Matthew C. Wingert, Jacob H. Yeh, Clifford S. YoungSciortino, Andrew Ziegler
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #23 · Score: 0.3024
- Topics: Quantum Computing & Simulation, Condensed Matter, Statistical Mechanics

## Abstract

Quantum computers are expected to solve problems intractable for conventional machines, but their information is fragile. Quantum error-correcting codes address this fragility by encoding information redundantly across many physical qubits and repeatedly checking for errors with multi-qubit measurements that leave the encoded information intact. This requires both many qubits and the ability to realize the specific interactions each code demands. Cryogenically controlled silicon spin qubits can be manufactured and integrated at scale, but their dense wiring requirements steer system designs toward quasi-one-dimensional arrays, raising concerns about whether the requisite interactions are achievable. Here we demonstrate multi-round quantum error correction with three distinct codes (surface, color, and concatenated) on an exchange-only silicon processor whose native swap operation dynamically reconfigures connectivity. We additionally show that leakage can be effectively mitigated and, once detected, converted into more easily corrected erasure errors. We use repetition codes to suppress logical errors to fewer than one per million rounds of syndrome extraction, consistent with an error model parameterized with local characterization data. Finally, complementary stability experiments reveal rare, spatially localized but time-correlated errors that the model does not capture. These results demonstrate that manufacturable silicon arrays can support flexible, repeated error correction, and represent continued progress toward understanding their system-level performance.

## Summary (pipeline, original wording)

- **Problem:** Quantum computers are expected to solve problems intractable for conventional machines, but their information is fragile.
- **Method:** Quantum error-correcting codes address this fragility by encoding information redundantly across many physical qubits and repeatedly checking for errors with multi-qubit measurements that leave the encoded information intact.
- **Key result:** Cryogenically controlled silicon spin qubits can be manufactured and integrated at scale, but their dense wiring requirements steer system designs toward quasi-one-dimensional arrays, raising concerns about whether the requisite interactions are achievable.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31343v1

## Buildability

- Method family: ising_mc
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ising_mc); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ising_mc); +1: practical cues: design, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Quantum error-correcting codes address this fragility by encoding information redundantly across many physical qubits and repeatedly checking for errors with multi-qubit measurements that leave the encoded information in; Here we demonstrate multi-round quantum error correction with three distinct codes (surface, color, and concatenated) on an exchange-only silicon processor whose native swap operation dynamically reconfigures connectivit; We additionally show that leakage can be effectively mitigated and, once detected, converted into more easily corrected erasure errors.; We use repetition codes to suppress logical errors to fewer than one per million rounds of syndrome extraction, consistent with an error model parameterized with local characterization data.; Finally, complementary stability experiments reveal rare, spatially localized but time-correlated errors that the model does not capture.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ising_mc
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
