# Fault-tolerant verification: implementation reference

## 1. Circuit equivalence with MQT QCEC

API checked against MQT QCEC 3.10.0.

~~~python
from mqt.qcec import verify

result = verify(circuit_before, circuit_after)
print(result.equivalence)
~~~

Expected result for an exact verified rewrite is equivalent.

Accept only an affirmative equivalence result. Failed, inconclusive, and unsupported checks trigger an independent equivalence test or a corrected implementation before acceptance.

## 2. Approximate equivalence

Only use approximate checking when the algorithm specification explicitly permits approximation.

~~~python
from mqt.qcec import verify
from mqt.qcec.pyqcec import Configuration

config = Configuration()
config.functionality.check_approximate_equivalence = True
config.functionality.approximate_checking_threshold = epsilon

result = verify(
    circuit_before,
    circuit_after,
    configuration=config,
)
~~~

MQT QCEC uses projective Hilbert-Schmidt distance for this mode.

Current limitation: approximate mode is intended for fixed full-unitary circuits and is not interchangeable with parameterized/partial-equivalence workflows.

## 3. Dynamic circuits

QCEC 3.10.0 tightened dynamic-circuit preprocessing assumptions. When transform_dynamic_circuit is enabled:
- measurements after reset elimination require one-to-one qubit/classical-bit mapping;
- reset a measured qubit before reusing it as a gate target;
- supported classical conditions have restrictions.

For dynamic circuits with measurement, reset, or feed-forward, verify the classical branches and measurement maps with a checker mode that supports those semantics, and use unitary equivalence only for the unitary subregions.

### Fixed-path deferred measurement corrections

For exact basis-permutation regions containing X-basis measurement/reset and outcome-linear Z/CZ corrections, use the [packed phase-debt certificate](examples/deferred-phase-debt-certificate.md). Version each record and audit the measured value at measurement time versus each correction predicate on its actual later wire state. A zero coefficient mask for every admitted input, the specified injective output map and clean scratch certify all ideal measurement branches and their probability distribution in the restricted model. No outcome enumeration is required for the linear signs; input proof coverage remains mandatory. Reject unsupported gates, adaptive permutations, postselection and nonzero unresolved debt. Do not infer fault-tolerance from this instrument proof.

## 4. Ancilla contract testing

### Clean ancilla

For small circuits, test all basis inputs and selected superpositions and verify:

~~~text
data output correct
ancilla final state = |0>
ancilla unentangled
~~~

### Dirty ancilla

Initialize the borrowed qubit in multiple basis states and random superpositions, including entanglement with a reference qubit for small tests.

After the candidate circuit:
- borrowed qubit/reference joint state must be restored;
- data result must be correct.

## Exact diagonal logical-map certificate for CSS codes

For a plus-sign CSS code with a complete independent X-stabilizer/logical-X basis, and a physical product of level-three diagonal T/S/Z, CS/CZ or CCZ phases, use the [mod-eight degree-three finite-difference certificate](examples/css-diagonal-phase-certificate.md). Substitute the binary generator coordinates into the physical phase polynomial and test only empty, singleton, pair and triple coordinate sets; all higher coefficients vanish by the graded divisibility condition. Compare against the requested logical phase, including spectators. Require every nonconstant difference coefficient to be zero. This proves the ideal logical map on the declared CSS subspace; it is not a fault-distance certificate. Reject unsupported angles, basis changes, signed/affine or subsystem contracts until separately modeled. For a controlled version of a verified gate, account for any otherwise irrelevant global phase. Independently test the actual syndrome circuit and fault model.

## 5. Detector/observable verification

For Stim/QEC circuits:
- detector annotations must be deterministic in the no-noise reference execution where expected;
- logical observables must match the intended encoded operator;
- explain unexpected DEM mechanisms using Stim error explanation tools;
- compare sampled logical outcomes to decoder predictions.

## 6. Single-fault gadget test

For an FT gadget claiming t-fault tolerance:
1. enumerate fault locations for tractable small gadgets;
2. inject all fault sets up to the claimed order;
3. propagate through syndrome/decoder;
4. verify no accepted case produces an uncorrectable logical error beyond the stated model.

For larger gadgets use structured sampling/enumeration tools, but state coverage limits.

Establish fault tolerance with the stated fault model and injected-fault tests in addition to functional circuit equivalence.

## 7. Resource regression

Persist baseline maxima/bounds:

~~~text
logical width
T/CCZ/Toffoli count
non-Clifford depth
measurement depth
QEC cycles
physical-qubit estimate
decoder memory/runtime
~~~

A rewrite that is functionally correct but violates an agreed resource ceiling fails the production regression.

Sources:
- https://mqt.readthedocs.io/projects/qcec/en/v3.10.0/
- https://github.com/quantumlib/Stim
