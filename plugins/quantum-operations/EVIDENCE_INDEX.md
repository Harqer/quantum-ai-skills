# Evidence-backed Quantum Operations reference index

Each routed workflow has a direct example/code path, a primary upstream reference, and an explicit verification target. Use only the selected workflow row; do not load the entire index into an unrelated task. Every sub-technique used in production must satisfy the implementation contract independently.

| Workflow | Concrete code reference | Upstream documentation/implementation | Verification target |
| --- | --- | --- | --- |
| `semantic-gate-reduction` | [example](skills/quantum-operations/references/workflows/semantic-gate-reduction/references/examples/permutation-aware-lowering.md) | [primary source](https://qiskit.qotlabs.org/docs/api/qiskit/qiskit.transpiler.passes.ElidePermutations) | exhaustive arithmetic and permutation identities |
| `reversible-arithmetic` | [example](skills/quantum-operations/references/workflows/reversible-arithmetic/references/examples/cuccaro-adder.md) | [primary source](https://github.com/openqasm/openqasm/blob/main/examples/adder.qasm) | carry and restored-register basis checks |
| `boolean-fusion` | [example](skills/quantum-operations/references/workflows/boolean-fusion/references/examples/evidence-backed.md) | [primary source](https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.circuit.QuantumCircuit) | 16 exhaustive cases and scratch cleanup |
| `ancilla-lifetime` | [example](skills/quantum-operations/references/workflows/ancilla-lifetime/references/examples/evidence-backed.md) | [primary source](https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.circuit.QuantumCircuit) | 8 clean-ancilla input cases |
| `clifford-t-optimization` | [example](skills/quantum-operations/references/workflows/clifford-t-optimization/references/examples/evidence-backed.md) | [primary source](https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.circuit.library.CCXGate) | exact unitary equivalence and T-count |
| `pyzx-optimization` | [example](skills/quantum-operations/references/workflows/pyzx-optimization/references/examples/evidence-backed.md) | [primary source](https://pyzx.readthedocs.io/en/stable/notebooks/simplify.html) | ZX extraction, equality and gate counts |
| `pytket-optimization` | [example](skills/quantum-operations/references/workflows/pytket-optimization/references/examples/evidence-backed.md) | [primary source](https://docs.quantinuum.com/tket/user-guide/examples/circuit_compilation/compilation_example.html) | unitary equality and gate reduction |
| `qec-code-strategy` | [example](skills/quantum-operations/references/workflows/qec-code-strategy/references/examples/evidence-backed.md) | [primary source](https://pymatching.readthedocs.io/en/stable/api.html) | sampled logical failures and Wilson upper bounds |
| `transversal-teleportation` | [example](skills/quantum-operations/references/workflows/transversal-teleportation/references/examples/evidence-backed.md) | [primary source](https://qiskit.qotlabs.org/learning/courses/foundations-of-quantum-error-correction/fault-tolerant-quantum-computing/controlling-error-propagation) | Steane CSS stabilizer and logical-CNOT conjugation |
| `qldpc-architecture` | [example](skills/quantum-operations/references/workflows/qldpc-architecture/references/examples/bivariate-bicycle-gross-code.md) | [primary source](https://qldpc.readthedocs.io/examples/bivariate_bicycle_codes.html) | CSS commutation, rank and parameters |
| `toric-code-architecture` | [example](skills/quantum-operations/references/workflows/toric-code-architecture/references/examples/02-panquec-mwpm-decode.md) | [primary source](https://pymatching.readthedocs.io/en/latest/toric-code-example.html) | syndrome, residual and logical-failure checks |
| `qudit-architecture` | [example](skills/quantum-operations/references/workflows/qudit-architecture/references/examples/evidence-backed.md) | [primary source](https://www.nature.com/articles/s41467-023-37375-2) | four-level unitary and exact virtual-qubit basis mapping |
| `qec-simulation-decoding` | [example](skills/quantum-operations/references/workflows/qec-simulation-decoding/references/implementation.md) | [primary source](https://pymatching.readthedocs.io/en/stable/api.html) | Stim detector model and decode-batch comparison |
| `real-time-qec-decoding` | [example](skills/quantum-operations/references/workflows/real-time-qec-decoding/references/examples/evidence-backed.md) | [primary source](https://github.com/quantumlib/Stim) | batch equality, per-shot tail latency and queue delay |
| `fault-tolerant-runtime-control` | [example](skills/quantum-operations/references/workflows/fault-tolerant-runtime-control/references/examples/evidence-backed.md) | [primary source](https://qiskit.qotlabs.org/learning/courses/foundations-of-quantum-error-correction/stabilizer-formalism/stabilizer-codes) | all 16 two-qubit Pauli-frame mappings |
| `lattice-surgery` | [example](skills/quantum-operations/references/workflows/lattice-surgery/references/implementation.md) | [primary source](https://tqec.github.io/tqec/user_guide/quick_start.html) | compiled logical observables and Stim fault simulations |
| `magic-state-factories` | [example](skills/quantum-operations/references/workflows/magic-state-factories/references/implementation.md) | [primary source](https://nvidia.github.io/cuda-quantum/latest/preview/logical/use-cases/examples/distillation.html) | T-state protocol operation-count invariants |
| `ftqc-runtime-scheduling` | [example](skills/quantum-operations/references/workflows/ftqc-runtime-scheduling/references/examples/evidence-backed.md) | [primary source](https://developers.google.com/optimization/scheduling) | precedence, capacity and makespan assertions |
| `ftqc-resource-estimation` | [example](skills/quantum-operations/references/workflows/ftqc-resource-estimation/references/implementation.md) | [primary source](https://learn.microsoft.com/en-us/azure/quantum/quickstart-microsoft-resources-estimator) | QRE result and logical/physical resource reconciliation |
| `fault-tolerant-verification` | [example](skills/quantum-operations/references/workflows/fault-tolerant-verification/references/implementation.md) | [primary source](https://mqt.readthedocs.io/projects/qcec/en/stable/) | MQT exact equivalence and detector consistency |
| `ir-interoperability` | [example](skills/quantum-operations/references/workflows/ir-interoperability/references/implementation.md) | [primary source](https://openqasm.com/versions/3.1/) | round-trip endianness, mapping and dynamic-control semantics |
| `fire-opal-adjunct` | [example](skills/quantum-operations/references/workflows/fire-opal-adjunct/references/examples/01-execute.md) | [primary source](https://docs.q-ctrl.com/fire-opal) | credentialed validation then vendor-supported execution |

## Additional verified sub-techniques

- Fixed binary linear recurrence chain composition: [exact CNOT oracle and exhaustive tests](skills/quantum-operations/references/workflows/semantic-gate-reduction/references/examples/reversible-linear-recurrence.md); source context: [Gu et al., 2026](https://arxiv.org/abs/2610.22367). This independent example is not a reproduction of their DQI benchmarks.
- [Incremental research ledger](RESEARCH_LEDGER.md): dated literature, mathematical foundations, evidence status, costs, constraints, and deferred candidates.

## Evidence semantics

- **Source-backed** means the algorithm/API has a primary published or maintained reference.
- **Example-backed** means the selected local reference contains concrete implementation steps and executable code (some references compose a short sequence of cells).
- **Verified** means a specified test has actually been executed for that artifact and target library version; citations and syntax checks alone do not establish this.
- **Hardware-backed** means the referenced device-level method was demonstrated on the cited platform; local software examples validate mathematical mappings and data contracts, not hardware performance.

Run `python scripts/check_quantum_evidence.py` for the dependency-free manifest and Python-syntax gate. The checker runs self-contained standard-library examples and parses Python blocks in external-library references. Run the relevant dependency-specific example and record its output before asserting operational readiness.
