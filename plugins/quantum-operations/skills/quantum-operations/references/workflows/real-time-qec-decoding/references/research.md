# Real-time QEC decoding research notes

These references are examples and design evidence, not universal architecture prescriptions.

## Primary references

- Ye, Maksymov, Delfosse, **Real-time decoder for a MegaQuOp quantum computer using a single CPU** (2026), arXiv:2608.25027.
  - End-to-end streaming decoding for a trapped-ion Walking Cat Architecture.
  - Separates continuous error decoding from lower-latency logical-measurement outcome decoding.
  - Measures execution stretch caused by decoder backlog and delayed outcomes.
  - Uses on-the-fly DEM prior updates with a static Tanner graph because of a WCA-specific detector-signature property.
  - Carry the static-graph result only into QEC protocols that prove the same detector-signature condition.

- Ye, Wecker, Delfosse, **Beam search decoder for quantum low-density parity-check codes** (2025/2026), arXiv:2512.07057.
  - Demonstrates explicit speed/accuracy tradeoffs and reports p99.9 latency.
  - Beam width/configuration is a tunable implementation choice, not a default decoder mandate.

- Bombín et al., **Modular decoding: parallelizable real-time decoding for quantum computers** (2023), arXiv:2303.04846.
  - Decomposes global FT decoding into communicating subtasks.
  - Establishes a buffering condition so committed corrections retain fault distance.

- Liyanage et al., **Network-Integrated Decoding System for Real-Time Quantum Error Correction with Lattice Surgery** (2025), arXiv:2504.11805.
  - Shows multi-logical-qubit/lattice-surgery decoding is a systems problem involving communication topology, throughput, and backlog.

- Barber et al., **A real-time, scalable, fast and highly resource efficient decoder for a quantum computer** (Nature Electronics 2025; arXiv:2309.05558).
  - Shows the opposite timing regime: superconducting-style microsecond/MHz requirements can motivate FPGA/ASIC implementations.
  - Evaluate decoder hardware against the syndrome-cycle timing and workload scale of each modality.

- Venere et al., **Real-Time Dynamic Decoding for Fast Transversal Architectures** (2026-12-24), [arXiv:2612.40740v1](https://arxiv.org/html/2612.40740v1), Sec. 3.1 and 4.2.
  - Catalog differential updates remove and add full merged DEM mechanisms under a proved canonical boundary contract; relative detector labels and old mechanisms crossing the boundary must be updated.
  - At step 500 for the distance-nine rotation circuit, the authors measured full regeneration 32.3 s, incremental analyzer 29.8 ms, catalog glue 13.1 ms. This compares model-update work, not decoder reaction time or QPU runtime.
  - Their TRAQ FPGA neural decoder is a distinct implementation; larger-distance scalability used untrained weights and does not establish decoder accuracy. Do not assume either architecture applies to arbitrary adaptive circuits.
  - [Independent fixed-branch reference](examples/fixed-branch-fault-composition.md) validates linear Pauli signatures and suffix composition, not the paper's dynamic compiler or measured speedups.

- Xu, Cai and Fan, **Online Logical-Ambiguity Estimation and Postselection for Fault-Tolerant Quantum Computing** (2026-12-27), [arXiv:2612.43791v1](https://arxiv.org/html/2612.43791v1), Sec. 3.1–3.4, 5.1–5.2; [author code](https://github.com/Jubo-Xu/PGE/tree/main/algorithms).
  - PGE grows syndrome-guided local fault sets, reuses incremental RREF, and checks logical action of nullspace basis vectors; a global fixed-DEM kernel alone is syndrome-independent.
  - Authors report a 39.3x accepted-shot logical-error reduction with 15.0% rejection for distance-three color-code memory at p=0.001 and overgrowth eta=5; simulated accuracy and FPGA timing are separate from hardware QEC.
  - Inspect the published DEM conversion, cluster and gap code and reproduce its selected fault space before comparing flags; do not treat an estimated prior gap or absence of a flag as calibrated posterior probability. The [independent compact certificate](examples/logical-ambiguity-certificate.md) retains only projected logical ambiguity, includes conservative omitted-mass bounds, and does not reproduce PGE's clustering or weighted gaps.

## qLDPC decoder evidence

- Roffe et al., **Decoding Across the Quantum LDPC Code Landscape**, arXiv:2005.07016.
  - BP+OSD is a strong generic baseline across several hypergraph-product regimes.

- Hillmann et al., **Localized statistics decoding for quantum low-density parity-check codes**, Nature Communications 2025; arXiv:2406.18655.
  - BP+LSD localizes matrix inversion/post-processing and is designed for greater parallelism than global OSD.

- Wolanski and Barber, **Ambiguity Clustering**, arXiv:2406.14527.
  - Provides another finite-qLDPC accuracy/latency point, including bivariate-bicycle benchmarks.

- **Decoding correlated errors in quantum LDPC codes**, Nature Communications 2026.
  - Demonstrates graph augmentation plus iterative/min-sum decoding for correlated qLDPC errors and reports sub-microsecond-oriented FPGA evidence under the studied configuration.

- **An almost-linear time decoding algorithm for quantum LDPC codes under circuit-level noise**, npj Quantum Information 2026.
  - Supplies a circuit-level algorithmic scaling point for modern qLDPC decoding.

Use these as candidate decoder families. Production selection is made from the selected code, circuit-level detector model, target logical error, sustained syndrome rate, and latency tail.

## Tool semantics

### Stim detector error models

Stim DEMs encode independent error mechanisms using:
- a probability;
- detector symptoms;
- logical-observable frame changes;
- optional suggested decompositions.

Reference:
https://github.com/quantumlib/Stim/blob/main/doc/file_format_dem_detector_error_model.md

A DEM is an error-model interface, not proof that a chosen decoder handles every correlation faithfully.

### PyMatching

PyMatching consumes graphlike mechanisms (one or two detection events per edge, including suitable decompositions) and performs MWPM.

Reference:
https://pymatching.readthedocs.io/en/stable/

When converting a general DEM to matching:
- document decomposition assumptions;
- record every non-graphlike mechanism and the representation chosen for it when the interface has limited correlation support;
- compare correlated and uncorrelated decoding experiments separately.

### MQT QECC

MQT QECC includes QEC representations, decoding, synthesis, state preparation, and logical compilation:
https://mqt.readthedocs.io/projects/qecc/en/latest/

Use current documentation before writing tool-specific calls.


## Worked examples

Implementation-oriented examples live under [examples/](examples/README.md):

- [DEM to Tanner graph](examples/dem-to-tanner.md) — explicit `H e = d (mod 2)` construction from a minimal Stim-style detector error model.
- [Walking Cat sliding window](examples/walking-cat-sliding-window.md) — exact six-SEC `(w,c)=(3,1)` block-matrix example, duplicate-column merge rule, commit semantics, and detector offset updates from Sec. XVII.C of arXiv:2604.19481.
- [BeamSearchDecoder code path](examples/beam-search-code-path.md) — published Stim DEM → check matrix/priors → C++ beam-search decoder → logical-observable prediction flow.

Use these files when implementing or auditing a decoder. Keep architecture-specific details in the examples/references layer rather than promoting them to universal skill rules.
