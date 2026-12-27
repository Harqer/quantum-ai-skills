# Quantum Operations research evidence ledger
Started 2026-12-23 | status: published research checked; exact reference validated; candidate for review. For later reviews, retain the dated entries and append deltas, not repeated summaries. Record paper version, baseline, input promise, exact metric, error budget, reproduction scope, affected skill, and disposition. Separate independently verified results, published results, and hypotheses.

## 2026-12-23 — Historical foundation and primitive-level algebra

### Chronological foundation (initial index)
| Date | Mathematical milestone | Current engineering application / limitation |
|---|---|---|
| 1900 | Planck, discrete energy elements E = hν ([original translation](https://commons.princeton.edu/josephhenry/wp-content/uploads/sites/71/2021/01/Planck-1900-Distribution-Law.pdf)) | Physical energy levels motivate qubit encoding; quantization itself is not a gate-count reduction. |
| 1905 | Einstein light quantum ([translation index](https://guides.loc.gov/einstein-annus-mirabilis/1905-papers)) | Quantum state preparation and photonic hardware; do not conflate photon energy with logical resource estimates. |
| 1925–26 | Heisenberg/Born/Jordan operator mechanics, Schrödinger wave mechanics ([historical source](https://history.aip.org/exhibits/heisenberg/breakthrough.html), [review](https://mathshistory.st-andrews.ac.uk/HistTopics/The_Quantum_age_begins/)) | Operator composition, noncommutation, unitary time evolution U†U = I. Commute or cancel only when operator/phase semantics permit. |
| 1935 | [EPR](https://doi.org/10.1103/PhysRev.47.777), correlations between quantum systems | Entangled reference and channel equivalence; not faster-than-light signaling. |
| 1964 | [Bell](https://doi.org/10.1103/PhysicsPhysiqueFizika.1.195) | Distinguish entanglement from classical correlation. |
| 1973 | [Bennett, Logical Reversibility of Computation](https://www.w2agz.com/Library/Limits%20of%20Computation/Bennett_IBMJResDev_v17_1973%20%283%29.pdf) | Compute–copy (basis values into target)–uncompute; no cloning of arbitrary independent quantum states. Recover history algebraically when inverse is proven. |
| 1982 | [Feynman, Simulating Physics with Computers](https://doi.org/10.1007/BF02650179) | Use mathematical structure instead of generic dense state vectors. |
| 1985 | [Deutsch, universal quantum computer](https://s2.smu.edu/~mitch/class/5383/papers/Deutsch-85-quantum_theory.pdf) | Universal gate semantics and decomposition. |
| 1994–95 | [Shor polynomial-time quantum algorithms](https://arxiv.org/abs/quant-ph/9508027) | Distinguish algorithmic asymptotics from logical and physical cost. |
| 1997 | [Knill–Laflamme](https://doi.org/10.1103/PhysRevA.55.900), necessary and sufficient recovery conditions | For error set E_i and code projector P, P E_i†E_j P = c_ij P; functional correctness alone does not establish fault tolerance. |
| 2001 | [Raussendorf–Briegel cluster-state computation](https://doi.org/10.1103/PhysRevLett.86.5188) | Measurement-based computation can reduce routing depth but consumes entangled resources and classical feedforward. |
| 2026 | [Phantom codes](https://arxiv.org/abs/2601.20927) | Code automorphisms can virtualize in-block entangling gates; prior independent ideal experiments tested a distance-two hypercube example, not a full FT architecture. Preserve as a deferred candidate until higher-distance noise, decoding and mapping validation. |

Historical index is selective, not a claim of exhaustive literature coverage. Next historical review: operator equivalence, Pauli/stabilizer algebra, Shannon/decompositions, reversible computation (Toffoli/pebbling), then code constructions and threshold theory. Avoid re-summarizing this index unless an entry changes.

### Gu et al. (2026-10-15), verification of original paper
Primary preprint [arXiv:2610.22367v1](https://arxiv.org/abs/2610.22367) and [full text](https://arxiv.org/html/2610.22367v1). Authors' [circuit/evaluator repository](https://github.com/andigu/uncompute). Corroborating [Anthropic, 2026-10-16](https://www.anthropic.com/research/designing-efficient-quantum-circuits) and [QuEra, 2026-11-10](https://www.quera.com/press-releases/harvard-anthropic-and-quera-breakthrough-research-uniquely-shows-ai-can-reduce-the-resources-quantum-applications-need-significantly-accelerating-the-era-of-useful-quantum-computing). Table I and supplemental sections verified against source text; costs reported by authors, not independently rerun.

| Primitive | Baseline Toffoli, logical Q | Candidate Toffoli, logical Q | TQ ratio (published rounded) | Caveat |
|---|---:|---:|---:|---|
| Reed–Solomon coherent DQI | 5.1M, 1938 | 440k, 1837 | 12 | Scope: 70 syndromes over GF(2^12), up to 35 errors; not an online QEC decoder. |
| Hermitian DQI | 100M, 190000 | 930k, 2395 | not a published prior circuit | Baseline is a naive reversible construction, not prior SOTA. |
| HHL angle | 16k, 300 | 1348, 115 | 32 | Promised domain; uniform approximation <1e-7 rad. |
| Coulomb potential | 6355, 252 | 1140, 142 | 9.9 | Distinct coordinates in [0,255]^3, inverse-distance absolute error <=2e-6. |
| Fixed-point Gaussian | 24k, 362 | 1583, 139 | 39 | Promised domain, <1e-7 absolute error. |
| Fe2S2 alias Select | 55k, 139 | 15k, 126 | 4.1 | Exact on specified domain. |
| Nonabelian lattice-gauge | 1.3M, 1927 | 170k, 1859 | 7.7 | Exact on specified domain. |
| Prime-field point-addition | no single comparable baseline in Table I | 4.0M, 935 | — | Comparative frontier rather than unconditional speedup; SI II. |

TQ = number of Toffoli/CCZ operations times peak logical qubits. It is a useful proxy, **not** T count, actual depth, physical space-time volume, runtime, or a measurement of hardware performance. Baselines and error conventions matter. In Reed–Solomon retain-update history storage 665 -> 19 qubits is a single scratch stack, not total logical width. Stack-overflow probability 1e-4 under specified DQI distribution; additional cutoff yields observed combined 1.4e-4 across 400M distribution samples. Paper's statistical acceptance protocol and application-specific observable bound must be preserved. No automatic authorization of approximation in an exact workload.

Generalizable principles, pending full implementation verification:
- Freeze exact semantic contract, candidate and independent evaluator; distinguish basis-state permutation from relative phase and coherent ancilla restoration. Random basis shots are not exhaustive proof. When measurement is used, check outcomes, corrections, probabilities and branch phase; classical parity simulation applies only to the studied restricted circuit model.
- Select fixed-iteration recurrences over variable control flows only if equivalent on the promised domain. For BM, recover overwritten values in reverse, retaining irrecoverable discrepancy/branch information. NEVER erase history just because it is usually unused.
- For Hermitian decoding, structured evaluation–pointwise multiplication–interpolation can make fixed linear maps CNOT-only; Krylov/Lanczos recurrences can avoid storing full basis history if recurrence state and degeneracy handling are proven. Test seed orthogonality/breakdown and coherent phase output; no production adoption yet.
- Modular inversion: evaluate branch reconstruction and full inverse/cleanup for nonzero prime-field operands; distinguish invertible steps from information-losing transitions. Full divsteps point-addition implementation and its bounds remain unreproduced. Avoid relying on input-distribution-specific truncation when exact operation is requested.
- Numerical/chemistry: combine products directly into a shared accumulator where exact carry/overflow contract allows, exploit repeated table rows and symmetries; bound numerical approximation on promised domain; compare full clean oracle and controlled-use phases.
- If zero failures in n independent, fixed-candidate samples, one-sided confidence bound p <= 1 - δ^(1/n). A sampled probability is not a worst-case guarantee. Reused optimization samples must not double as independent held-out tests.

### Independently validated candidate: reversible recurrence chaining and algebraic collapse
For w-bit registers over GF(2)^w, define F(a,b) = (b,a XOR b). F^-1(u,v) = (u XOR v,u). The entire recurrence is bijective; moreover F^3 = I. For wanted result b_N, preserve inputs and XOR b_N into arbitrary output y. Compare:
1. Baseline: retain each successor in a clean word, then output and reverse all operations.
2. Rolling: word-wide CNOT b->a then classically exchange wire views each step. Copy current b_N to target; reverse gate list (wire mapping compile-time only).
3. Algebraic: since F^3=I, b_N = b, a XOR b, a for N mod 3 = 0,1,2; emit corresponding one/two word CNOTs directly to output. No history, measurement, phase change, or reset. If other intermediate values are live or recurrence coefficients vary, this specific period reduction is not applicable. For general recurrence (u,v)->(v, c*u + d*v), recovery requires c invertible and known or reconstructible. Noninjective transition (a,b)->(b,b) provides a counterexample that requires extra information.

Run `python scripts/check_quantum_evidence.py` from repository root or extract and run the Python block in the [validated example](skills/quantum-operations/references/workflows/semantic-gate-reduction/references/examples/reversible-linear-recurrence.md). The script represents word-wide CNOT as XOR, expands counts by w, and tracks explicit gate lists and restored clean words. All operations are phase-free linear reversible maps; exhaustive basis agreement on a clean subspace proves equality there by linearity, including an arbitrary superposition or entangled reference. For the 70-round case, all 24 elementary input basis bits plus zero checked, including arbitrary target y; this is complete for a GF(2)-linear map. Small-word exhaustive verification and full input-pair testing independently passed.

Results for w=8, N=70, same oracle input/output semantics, all-to-all logical word layers (no routing or QEC):
| Metric | History baseline | Rolling | Algebraic |
|---|---:|---:|---:|
| Peak allocated logical qubits | 584 | 24 | 24 |
| CNOT count including output & cleanup | 2248 | 1128 | 16 |
| Serial word-layer count (each word layer parallel) | 281 | 141 | 2 |
| Toffoli count | 0 | 0 | 0 |
| Approximation budget | 0 | 0 | 0 |

Tests: 264,192 exhaustive fixed binary matrix-power / arbitrary-target cases; 28,080 exhaustive small-width triples; 25 linear-basis cases; 65,536 exhaustive 8-bit input pairs with y=0; each tested against all three circuits. Singular counterexample checked. All passed. This is a constructed tutorial baseline, not a reproduced DQI or best published circuit, and analytical layer counts are not hardware depth. No physical resource or logical-noise estimates. Strongest takeaway: before accepting rolling-register savings, ask whether composition eliminates rounds entirely. This particular recurrence is intentionally simple; not a new research discovery. Integrated as a validated reference under semantic-gate-reduction, with reusable selection criteria in reversible-arithmetic and ancilla-lifetime.

### Newly published candidate queue
- 2026-12-22 [Certified Quantum-Cost-Optimal Synthesis of 4-Bit Reversible Circuits with Layered A*, arXiv:2612.37056](https://arxiv.org/abs/2612.37056): authors report 56 certified benchmark functions, 11 lower than prior published cost. Potential exact small-window synthesis, but verify primitive library, decomposition and FT metric before adoption; no canonical FT Toffoli/T/depth conversion assumed.
- 2026-12-08 [Beyond Exact Equivalence: Verifying Approximate Quantum Compilation with Pauli Propagation, arXiv:2612.13462](https://borowiecki.dev/pdf/2612.13462): author-reported bounded process infidelity with Pauli propagation and truncation accounting; primary arXiv abstract unavailable in this lookup, PDF mirror available. Defer implementation until official artifact and verification of error bounds.
- 2026-11-13 [Agentic AI for Discovering Fault-Tolerant Quantum Circuits, arXiv:2611.18504](https://arxiv.org/abs/2611.18504): fault-tolerance verifier based on Choi stabilizers, flags and enumerated fault events; useful separate validity/FT tests. Check whether physical noise model, postselection on preparations and non-postselection for in-computation operations match target. Not reproduced.

### Plugin integration evidence

Baseline repository: Harqer/quantum-ai-skills main commit 3aaaff8ce8a33c188ed9cb0d89a67f28f584ba7b, plugin 0.10.1; 22 workflows, 2 stdlib examples passed. Candidate 0.10.2 retains all workflows and examples, adds one independently tested reference, routes from the existing three workflows, and includes it in the dependency-free evidence gate. No new dependencies, interfaces, paid execution, or unqualified architecture adoption. External SDK and physical noise qualification remain separate. Candidate release subject to the repository review and CI process. On subsequent runs consult this ledger and outstanding PRs before researching or proposing duplicate changes.


## 2026-12-26 — Binary linear algebra, matched-marginal QEC noise, and adaptive execution

Continuation of the 2026-12-23 entry; retain prior source/cost records without re-running the literature summary. Main remains at the recorded 0.10.1 base; the 0.10.2 recurrence candidate was only partially committed on its research branch. Restored the missing workflow route, three manifest versions, and regression-checker integration; then re-executed the candidate's evidence tests.

### Chronological foundations added

- [Gottesman, 1997, Stabilizer Codes and Quantum Error Correction](https://arxiv.org/abs/quant-ph/9705052): group-theoretic description of code spaces and logical Pauli equivalence. Relevance: an error syndrome labels a class, not necessarily a unique physical error. The relevant recovery objective is residual logical action, not only clearing syndrome bits.
- [Patel, Markov and Hayes, 2003 preprint / 2008 journal](https://arxiv.org/abs/quant-ph/0302002): exact linear reversible synthesis using elementary binary matrix operations; asymptotic CNOT count O(n^2/log n), versus O(n^2) for ordinary elimination. Applicable after algebraic chain collapse for large invertible fixed linear maps; do not transfer its asymptotic bound to arbitrary rectangular XOR oracles without deriving the relevant synthesis. Retain direct synthesis as a candidate; benchmark the compiled CNOT network and routing. No independent PMH implementation qualified in this run.
- [Aaronson and Gottesman, 2004](https://doi.org/10.1103/PhysRevA.70.052328): efficient stabilizer simulation using a larger tableau to avoid Gaussian elimination in updates; basis for economical Clifford verification. Applies to stabilizer circuits; a general phase-sensitive or non-Clifford map requires another verification strategy. Existing stabilizer and fault-tolerant verification paths already cover this, so no duplicate workflow.

### Fresh publication check (December 22–26)

| Source | Evidence and constraint | Disposition |
|---|---|---|
| [Pantaleoni et al., 2026-12-22](https://arxiv.org/abs/2612.36297), correlations in QEC | Abstract reports code-dependent logical impact of structured noise; original full text not retrievable in this run, so no numeric results imported. | Independent exact toy benchmark below validates a general model-robustness check. |
| [Liou et al., 2026-12-22](https://arxiv.org/abs/2612.36532), measurement overhead | Primary abstract describes terminal data-error equivalence under matched local Pauli noise, repeated parity interactions but omitted intermediate measurement/reset; distance-9 repetition demonstration reports about 1e-5 terminal logical bit-flip rate after 144 CZ on 17 data/check qubits. Full text unavailable; terminal benchmark does not validate ongoing general FTQC. | Defer omission of syndrome records pending full circuit proof, syndrome-error/measurement-idle model, confidence bounds, and workload-specific comparison. |
| [You et al., 2026-12-24 v1](https://arxiv.org/html/2612.40529v1), systems roadmap | Full text Sec. 2, 4, S2 and S6: adaptive decision dependencies and deadlines, distinguish steady-state throughput from tail/commit latency; a modeled 4-logical-qubit, 14-rotation distance-15 comparison assumes ideal decoding accuracy. Hardware timing and bottlenecks vary. | Existing runtime-control/scheduling already imposes dependencies, deadlines, stalls, and tail-service replay. Defer dual-path commit arbitration until a precise code/gadget contract and correctness/latency replay are available. Not a hardware speedup claim. |

### Validated addition: matched-marginal decoder robustness

See [exact repetition-code reference](skills/quantum-operations/references/workflows/qec-simulation-decoding/references/examples/correlated-repetition-oracle.md). For the three-data-qubit X-only repetition code with perfect syndrome/recovery, a syndrome identifies two error masks differing by logical X. With p=1/100 on each physical bit, independent Bernoulli errors give minimum-weight failure 3p^2-2p^3=0.000298. A categorical pair-only error model giving each weight-two mask probability p/2 has the same per-bit marginals but failure 3p/2=0.015 (50.34x). Its model-matched maximum-likelihood decoder reaches exactly zero under this artificial noise model, but that decoder gives 0.029404 under independent noise. All 2,601 rational mixture points (p 0 to .50, lambda 0 to 1) checked closed form, marginals, both logical basis inputs, and optimum against all 16 syndrome recovery rules; exact arithmetic, no shots. This is an independent benchmark, not reproduction of Pantaleoni et al. or device noise performance. No gate reduction, runtime improvement, or reduced code distance asserted.

Added this dependency-free test and selection guidance to qec-simulation-decoding and qec-code-strategy. The Stim gate reference documents conditional exclusive error events ([official docs](https://github.com/quantumlib/Stim/blob/main/doc/gates.md)); no SDK API changes were introduced. Existing correlation-aware SDK paths remain intact. Do not assume independent marginals are conservative; compare same-circuit faults, matched and mismatched decoders, exact logical class or detector/observable residual, and the target joint failure model before changing a decoder/distance.

### Validation and release record

Candidate 0.10.2 on the existing recurrence research branch now includes both independently validated examples: 22 workflows structurally checked; four self-contained standard-library examples executed (baseline two). Original primary manifest rows and external SDK runner preserved; optional additional examples are now checked by the existing evidence gate. Both model examples use no external package or paid QPU. Candidate not released until repository review and CI. No change to plugin identity or audience. Keep pending research separate from production claims. Next history gaps: Shannon information, Toffoli and reversible pebble games, Shor and Steane error-correction constructions, threshold proofs; continue fresh scanning before deciding on new edits.


## 2026-12-27 — Entangled logical-wire chaining and measurement dependencies

Start from PR #9 candidate 0.10.2 at 5ad889e806fa0abb90d494065bf4c5480db9f1c6. GitHub evidence-integrity CI completed successfully; the PR remains unreviewed and unmerged, so main stays at 0.10.1. The prior two examples are preserved; no duplicate plugin or version bump within the unreleased candidate.

### Chronological mathematics

- [Bennett et al., 1993](https://doi.org/10.1103/PhysRevLett.70.1895): quantum state transfer uses previously shared entanglement and classical measurement information; it does not clone an unknown state or bypass classical communication.
- [Gottesman and Chuang, 1999](https://doi.org/10.1038/46503): gate teleportation incorporates computation into transfer, with outcomes determining byproducts.
- [Raussendorf, Browne and Briegel, 2001](https://arxiv.org/abs/quant-ph/0108118): Clifford computations on a cluster state can have a single measurement time step. This is a logical measurement-dependency result, not a guarantee of constant physical time or reduced total gates. The original 2001 cluster-state foundation is already in the ledger.

### Fresh publication check (current quant-ph recent list, December 25 announcement)

| Source | Evidence and applicability | Disposition |
|---|---|---|
| [Hsin, Kobayashi, Zhu, 2026-12-24 v1](https://arxiv.org/abs/2612.41411) | Primary abstract: cohomology/topology construction of symmetric-product qLDPC codes; at level 3, separately addressable T, CS and CCZ for Theta(N^1/4) encoded qubits, asymmetric distances Theta(N^3/4) X and Theta(N^1/4) Z. Constant-depth construction, not a resource or hardware benchmark. | High-priority next candidate: derive finite checks, logical basis, representatives, phase polynomial, geometry, circuit-level fault distance and decoder; no switch of QEC architecture yet. |
| [Wang, Gupta, 2026-12-24 v1](https://arxiv.org/abs/2612.41425) | Primary abstract: device-specific learned coherent-error compensation; 32 held-out 11-qubit circuits/device across three IBM Heron r2 QPUs, reported mean residual state infidelity reduction 1.7–3.0x vs no correction. | Defer until source training/probe cost, drift, confidence, exact ideal gate intent and independent device evaluation accessible. Not logical QEC improvement; no paid runs. |
| [Langer et al., 2026-12-24 v1](https://arxiv.org/abs/2612.41324) | Primary abstract: operator-spreading support and non-Gaussianity in matchgate-plus-impurity circuits; exact unaffected-mode removal and expectation-value width/runtime tradeoff with sampling overhead up to exponential in removed modes. | Defer full chemistry adoption: observable estimand is not a coherent oracle; obtain finite error/shot/time bounds and compare. |
| [Chen, Cheng, Yu, 2026-12-24 v1](https://arxiv.org/abs/2612.40447) | Primary abstract: noninteractive classical verification of BQP under a subexponential quantum-LWE hardness assumption. | Distinguish computational soundness from equivalence and FT gadget proofs; do not replace existing exact verifier. |
| [Paler, Moflic, 2026-12-10](https://arxiv.org/abs/2612.17638) | Indexed abstract: linear XOR-SAT correlation surfaces, Gaussian elimination for feasibility and BP-OSD approximate minimization; author-reported benchmark up to 10^5 spiders. Full text not retrieved in this run. | Investigate sound surface construction, boundary/phase semantics and verified fault distance; no claim of reproduced compilation speed. |
| [Hillmann, Haug, 2026-12-09](https://arxiv.org/abs/2612.14126) | Indexed abstract and PDF mirror: dynamic degree-three hexagonal interface proposes d versus 2d-1 intermodule Bell pairs per syndrome round while preserving fault distance; d^2 pairs over d rounds. | Defer adopting interface until finite syndrome circuits/decoding and hardware resources are reproduced; specifically cost Bell-pair fidelity and distribution. |

### Independently validated addition

[Fixed-X logical teleportation chain](skills/quantum-operations/references/workflows/transversal-teleportation/references/examples/fixed-clifford-teleportation-chain.md). One-bit hop K_s = X^s H / sqrt(2). Propagate the binary Pauli frame (x,z) -> (s XOR z,x): alternating parities give an exact final frame and H^L. The full branch matrix, probability 2^-L and common-phase condition were independently checked by integer path sums for all 510 outcomes at L=1..8; compared with explicit corrected hops; tested all 8190 parity cases at L=1..12 and all 65536 16-hop outcome correction counts. This checks arbitrary input including entanglement with a reference by equality of entire branch maps. No approximations or postselection. At L=16 the ideal serial two-slot baseline has 16 sequential CZ plus 16 X-measurement layers and expected eight materialized Xs. Pre-entangled path uses 17 logical slots, 16 CZs in two disjoint layers, 16 X measurements in one concurrent layer, expected one final X/Z operation or zero if frame tracked. The entangler and measurement counts do not decrease; extra width/preparation costs, routing, noise, syndrome/decoder windows, movement, reset, and feedback must be evaluated. Existing rolling frame-tracked baselines may already avoid physical corrections; no universal runtime reduction or code-distance claim.

Added selection rules and cross-reference to transversal-teleportation and fault-tolerant-runtime-control. Added the exact reference to existing evidence manifest/checker. Candidate 0.10.2 now has all 22 workflows and five dependency-free executable examples passing locally; previous examples retain their exact regression cases. No new dependencies, SDK changes, paid execution or plugin identity changes. PR review and fresh CI remain required. Next focus: cohomological qLDPC gate classification and XOR-SAT correlation-surface witnesses; only adopt with concrete finite verified maps and physically relevant cost comparisons.
