# Exact whole-chain reduction of a fixed binary linear recurrence

**Scope:** phase-free CNOT circuits over fixed binary linear transformations, with separate input and XOR-output registers. Use a fixed known schedule and expose only declared outputs; keep all other live values. Word registers have a consistent logical wire ordering; a word-wide CNOT is independent bitwise CX. No quantum measurement, approximation, dirty ancilla, or hardware assumptions are required.

For a binary matrix A whose rows are bit masks, A^N is computed classically by repeated squaring over GF(2). For a fixed sequence of different matrices apply them in circuit order, left-multiplying the accumulated matrix. Select only required output rows. The exact map is |x>|y> -> |x>|y XOR A^N x>, where y is arbitrary and x is unchanged. Emit one CNOT from input column i to the distinct target row j for each 1 in that row. The target may start in an arbitrary state, even entangled. No scratch is introduced. Singular matrices are legal for this **out-of-place XOR oracle**, not for an in-place data overwrite. If the required operation overwrites the input in-place, prove invertibility and synthesize an equivalent reversible map instead; if any intermediate data, phases, or side effects must remain, do not apply this output-only rewrite. For non-fixed coefficients, nonlinear updates, measurement branches, or phase-sensitive maps, derive a different proof/circuit.

A useful two-word recurrence F(a,b) = (b,a XOR b) has F^-1(u,v)=(u XOR v,u) and F^3=I. In-place history recovery uses a CNOT and virtual wire-view exchange per round. The complete oracle copies the selected second output into the target and reverses the gate sequence, restoring input and all clean temporaries. But test for an algebraically closed form before choosing even that rolling implementation: the selected output is b, a XOR b, or a for N mod 3 = 0,1,2. The reference below obtains it by matrix exponentiation.

## Reproduction

Python 3.12, standard library only. All three variants implement the same phase-free oracle on arbitrary input and XOR target. The baseline deliberately retains each intermediate in a new clean word; it is a tutorial baseline, not a comparison against a state-of-the-art compiler. Complete gate sequences, including inverse cleanup, are counted. Treat word operations as parallel bitwise CX at ideal logical all-to-all connectivity. Native routing and actual wall-clock/QEC resources are separate.

~~~python
"""Exact CNOT oracle for a fixed XOR recurrence. No SDK or quantum hardware."""
from itertools import product


def xor_rows(mask, rows):
    result = 0
    for i, row in enumerate(rows):
        if (mask >> i) & 1:
            result ^= row
    return result


def compose(left, right):
    """Return left @ right over GF(2), rows encoded as integer masks."""
    n = len(left)
    assert n > 0 and len(right) == n
    assert all(0 <= row < (1 << n) for row in (*left, *right))
    return tuple(xor_rows(mask, right) for mask in left)


def matrix_power(rows, exponent):
    """Square binary matrices, including singular; input is retained by the oracle."""
    assert exponent >= 0
    n = len(rows)
    assert n > 0 and all(0 <= row < (1 << n) for row in rows)
    result = tuple(1 << i for i in range(n))
    while exponent:
        if exponent & 1:
            result = compose(rows, result)
        rows = compose(rows, rows)
        exponent >>= 1
    return result


def apply_matrix(rows, value):
    return sum(((row & value).bit_count() % 2) << i for i, row in enumerate(rows))


def direct_oracle(rows, input_count):
    """Output targets are separate; arbitrary preexisting target is XOR-accumulated."""
    assert input_count > 0
    assert all(0 <= row < (1 << input_count) for row in rows)
    return [(i, input_count + j) for j, row in enumerate(rows)
            for i in range(input_count) if (row >> i) & 1]


def circuit(width, rounds, strategy):
    """Return (register count, word-wide CNOTs); 0,1 = inputs, 2 = XOR output."""
    assert width > 0 and rounds >= 0
    if strategy == "algebraic":
        # F(a,b)=(b,a xor b); select only its second output row.
        row = matrix_power((0b10, 0b11), rounds)[1]
        return 3, direct_oracle((row,), 2)
    assert strategy in ("history", "rolling")
    compact = strategy == "rolling"
    a, b = 0, 1
    ops = []
    for step in range(rounds):
        if compact:
            ops.append((b, a))
            a, b = b, a  # compile-time mapping, no physical SWAP
        else:
            c = 3 + step
            ops.extend(((a, c), (b, c)))
            a, b = b, c
    return (3 if compact else 3 + rounds), ops + [(b, 2)] + ops[::-1]


def simulate(qwords, gates, initial):
    data = list(initial) + [0] * (qwords - len(initial))
    for control, target in gates:
        assert control != target
        data[target] ^= data[control]
    return data


def recurrence(a, b, rounds):
    for _ in range(rounds):
        a, b = b, a ^ b
    return b


def verify_cases(w, rounds, inputs):
    configs = [circuit(w, rounds, strategy) for strategy in ("history", "rolling", "algebraic")]
    checked = 0
    for a, b, y in inputs:
        expected = (a, b, y ^ recurrence(a, b, rounds))
        for regs, gates in configs:
            output = simulate(regs, gates, (a, b, y))
            assert tuple(output[:3]) == expected
            assert not any(output[3:])
        checked += 1
    return checked


def main():
    small = sum(verify_cases(w, rounds, product(range(1 << w), repeat=3))
                for w in (1, 2, 3, 4) for rounds in (0, 1, 2, 3, 4, 7))
    # An independent linear basis test suffices for all values of all three w-bit inputs:
    # CNOT-only maps are GF(2)-linear with no input-dependent phases.
    w, rounds = 8, 70
    basis = [(0, 0, 0)] + [tuple((1 << (i % w)) if i // w == j else 0
                                for j in range(3)) for i in range(3*w)]
    full_basis = verify_cases(w, rounds, basis)
    input_pairs = verify_cases(w, rounds, ((a,b,0) for a,b in product(range(256), repeat=2)))
    matrix_checks = 0
    for n in (2, 3):
        # Exhaustively include every n-by-n binary matrix, not only invertible matrices.
        # Independent reference uses repeated one-step action on the input vector.
        for rows in product(range(1 << n), repeat=n):
            for exponent in range(8):
                compiled = matrix_power(rows, exponent)
                gates = direct_oracle(compiled, n)
                for a in range(1 << n):
                    expected = a
                    for _ in range(exponent):
                        expected = apply_matrix(rows, expected)
                    for y in range(1 << n):
                        initial = tuple((v >> i) & 1 for v in (a, y) for i in range(n))
                        observed = simulate(2*n, gates, initial)
                        assert tuple(observed[:n]) == initial[:n]
                        output = sum(bit << i for i, bit in enumerate(observed[n:]))
                        assert output == expected ^ y
                        matrix_checks += 1
    assert matrix_power((0b10, 0b11), 3) == (0b01, 0b10)
    print(f'Exhaustive fixed binary matrix powers + arbitrary target oracles: {matrix_checks} PASS')
    # Explicit singular-boundary counterexample: (a,b)->(b,b) cannot erase history.
    singular = lambda a,b: (b,b)
    assert (0,9) != (1,9) and singular(0,9) == singular(1,9)
    print(f'Exhaustive small-width cases (all three circuits): {small} PASS')
    print(f'70-round 8-bit output-inclusive linear-basis cases: {full_basis} PASS')
    print(f'70-round 8-bit exhaustive input-pair cases, output=0: {input_pairs} PASS')
    assert (small, full_basis, input_pairs, matrix_checks) == (28080, 25, 65536, 264192)
    expected_costs = {"history": (584, 2248), "rolling": (24, 1128), "algebraic": (24, 16)}
    for strategy, expected_cost in expected_costs.items():
        regs, gates = circuit(w, rounds, strategy)
        assert (regs*w, len(gates)*w) == expected_cost
        print(f'{strategy}: logical width={regs*w}, CNOT={len(gates)*w}, Toffoli=0; abstract word layers={len(gates)}')
    print('All output bits equal; initial inputs and history ancillas restored; no relative phases (pure CNOT).')


if __name__ == '__main__':
    main()
~~~

## Verified result (2026-12-23)

- 264,192 exhaustive fixed binary matrix powers and arbitrary target oracles for every 2×2 and 3×3 binary matrix, exponents 0–7.
- 28,080 exhaustive small-word triples; 25 all-linear-generator cases and 65,536 exhaustive 8-bit input pairs for the 70-round recurrence, each for all three variants. All passed under Python 3.12.
- Because the emitted circuits are phase-free linear maps, equality on the linear generators and zero proves equality over the full input/target domain with scratch initialized as specified. For more general phase-bearing circuits verify the phases or full channel separately.
- w=8, N=70: history 584 logical qubits and 2,248 CNOTs; rolling 24 and 1,128; algebraic 24 and 16. All have zero Toffoli gates and zero introduced approximation. Serialized word layers 281, 141, 2 are upper bounds under the ideal connectivity model, not routed depths or optimal baseline costs. A stronger baseline may itself find the algebraic collapse. No hardware improvement or claim of new algorithm discovery.

## Research connection

Bennett's reversible computation algorithm establishes compute/copy/uncompute ([1973 paper](https://www.w2agz.com/Library/Limits%20of%20Computation/Bennett_IBMJResDev_v17_1973%20%283%29.pdf)). Gu et al. (2026) show that redesigning optimized primitive representations and recovering history can reduce circuit resources ([arXiv:2610.22367v1](https://arxiv.org/html/2610.22367v1), [reference circuits](https://github.com/andigu/uncompute)). This example is an independent exact algebraic specialization, **not** a reproduction of their DQI, arithmetic, or chemistry benchmarks. For a nonlinear data-dependent recurrence, prove predecessor/branch reconstruction and clean ancilla restoration under the actual input contract; do not infer the proof from the linear example.
