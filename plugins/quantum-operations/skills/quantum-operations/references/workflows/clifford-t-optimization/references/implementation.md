# Clifford+T optimization: implementation reference

## Cost record

For every candidate maintain:

~~~text
logical_qubits
T_count
T_depth
Toffoli_count
CCZ_count
arbitrary_rotation_count + precision
measurement_depth
Clifford_2q_count
factory_consumption_timeline
~~~

Optimize the full cost record, including T count, T depth, logical width, measurement depth, Clifford two-qubit cost, and factory demand.

## Exact Toffoli versus phase-relaxed constructions

A standard exact Clifford+T Toffoli decomposition is commonly costed at 7 T gates.

A relative-phase Toffoli can use fewer T gates, commonly 4 T, while implementing the same classical permutation with additional basis-state-dependent phases.

Therefore a relative-phase replacement is legal only when one of these is proved:

1. the phase is globally irrelevant;
2. the relative phase cancels with a paired inverse/compute-uncompute structure;
3. a surrounding phase-polynomial proof shows exact cancellation;
4. the target semantic specification explicitly permits the phase relation.

A computational-basis truth table is **not** sufficient proof.

## Safe paired-compute pattern

Suppose R implements a Boolean compute map with phase:

~~~text
R |x,0> = exp(i*phi(x)) |x,f(x)>
~~~

If the middle operation V does not disturb the information required by the inverse and the exact inverse R^dagger is applied:

~~~text
R
V
R^dagger
~~~

the phase introduced by R cancels through the exact inverse.

Use an alternative approximate or phase-relaxed inverse only after an explicit proof establishes the required phase cancellation.

## Temporary logical AND

For AND-like temporaries, load:
../../reversible-arithmetic/references/examples/temporary-logical-and.md

That pattern uses 4 T forward and a measurement-assisted 0-T erase, but only under its measurement/feed-forward preconditions.

## Pauli-rotation representation

Before synthesizing each rotation independently, represent a commuting region as:

~~~text
exp(-i theta_j P_j / 2)
~~~

for Pauli strings P_j.

Operations with commuting Pauli strings may be reordered. Equal Pauli strings combine:

~~~text
R_P(alpha) R_P(beta) = R_P(alpha+beta)
~~~

Normalize angles modulo the representation exact periodicity before synthesis.

## Rotation error allocation

Given algorithmic synthesis error budget epsilon_synth and m independently synthesized rotations, a conservative equal allocation is:

~~~text
epsilon_i <= epsilon_synth / m
~~~

under a triangle-inequality-style bound.

State the composition theorem or tool explicitly and derive every synthesis precision from the declared error budget.

## Shared phase-gradient rotations

For serial signed dyadic Pauli rotations, consider one maximum-width Fourier eigenstate rather than a resident catalyst per precision. Use the [exact shifted-add reference](examples/shared-phase-gradient.md) to check the active register suffix, control-relative phase (including the otherwise global constant), and restoration of the catalyst and scratch. Translate the source angle to the actual rotation convention before synthesis. Compare peak logical width, serial and parallel depth, preparation/refresh, full non-Clifford costs and error budget against both independent synthesis and just-in-time catalyst preparation. Scratch reuse and catalyst reuse are separate resource decisions; never infer reduced T count or physical error from width reduction alone.

## Encoded diagonal implementations

When a selected code exposes a direct diagonal logical T/CS/CCZ candidate, prove its full code-space action before changing the factory consumption trace. For the supported CSS polynomial subset, use the [exact phase certificate](../../fault-tolerant-verification/references/examples/css-diagonal-phase-certificate.md). Count physical gate decompositions, QEC/switching, routing, and any remaining state injection separately from logical non-Clifford counts. A bounded-depth ideal logical map is not proof of lower total overhead.

## Factory-aware scheduling

Convert each non-Clifford operation into the magic-state interface actually selected by magic-state-factories:

~~~text
T layer -> T-state requests
CCZ gadget -> CCZ-state request
catalyzed rotation -> catalyst + input-state requirements
~~~

Produce a timestamped consumption trace. T-depth reduction that creates a larger burst may require more factories/buffer.

## Verification

For each rewrite:
- exact QCEC/PyZX equivalence when supported;
- explicit phase-polynomial proof for phase-relaxed replacements;
- statevector comparison on small circuits including superpositions;
- resource counts before/after;
- factory timeline comparison;
- reject a candidate if exact semantics are not proved.
