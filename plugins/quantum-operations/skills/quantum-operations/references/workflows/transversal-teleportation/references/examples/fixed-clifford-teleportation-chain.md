# Fixed-X logical teleportation wire: exact chain and frame reduction

## Contract and proof

At the ideal logical-operation layer, take an unknown input on q0 (possibly entangled with an independent reference), and fresh |+> on q1 through qL. Apply CZ on every adjacent pair of the path and measure q0 through q(L-1) in the X basis, recording s0 through s(L-1), where bit 0 denotes +1. End at qL. Do not include other edges, intermediate coherent consumers, measurement-basis dependencies, or non-Clifford gates in this fixed-X region.

One hop has Kraus operator K_s = X^s H / sqrt(2). Because H X H = Z and H Z H = X, after another hop the binary Pauli frame evolves as (x,z) -> (s XOR z,x). Across the chain, x is the XOR of bits s_i with (L-1-i) even; z is the XOR of the others. The branch operator is, up to a branch-global sign,

    K_s = 2^(-L/2) X^x Z^z H^L.

The conditional output is therefore H^L on the arbitrary input after correcting or tracking the final Pauli frame. All 2^L strings have probability 2^(-L), independent of the input. This channel equivalence includes an external entangled reference. H^L is I for even L and H for odd L; retain it explicitly or track it using a supported Clifford frame.

All CZ operations commute. Each edge can execute in its even/odd path matching, so resource preparation has at most two ideal disjoint-CZ layers (one for L=1). All X measurements are fixed and commute on distinct measured wires; execute in one ideal measurement layer if the hardware provides parallel logical measurement resources. Reduce raw decoded outcomes to two parities by a classical XOR tree. Use the outcome bits in their original wire order; retain syndrome records, decoder dependencies and any other required classical outputs. Only the final frame summary uses two bits. A basis-dependent non-Clifford measurement, external consumer, or gadget with a real intermediate commit dependency invalidates this batching rule.

Compare to a rolling two-slot implementation with a fresh |+> destination each hop and immediate X correction. That reference consumes L CZ operations, L sequential entangling layers, L sequential measurements and L possible physical X corrections (expected L/2 under the ideal outcomes). The batched path consumes the same L CZ gates and the same L measurements, but on L+1 live logical slots, with at most two final X/Z operations (expected 1 for L>=2) or zero materialized corrections when the final frame is supported. This is a **width versus dependency-depth tradeoff**, not a reduction in total entangling operations, and no comparison with an optimized rolling frame-tracked baseline is claimed.

## Executable exact reference

Python 3.10+, standard library. The path sum over all internal bits independently constructs the unnormalized branch matrix M_s = 2^L K_s using integer amplitudes. Compare against the closed-form parity frame and independently against the sequential corrected-hop chain. A common sign across the entire matrix is allowed; a differing input-dependent sign is not. Norm and column orthogonality establish branch probability for arbitrary inputs.

~~~python
from itertools import product

I = ((1, 0), (0, 1))
X = ((0, 1), (1, 0))
Z = ((1, 0), (0, -1))
H0 = ((1, 1), (1, -1))

def mm(a,b):
    return tuple(tuple(sum(a[i][k]*b[k][j] for k in range(2))
                 for j in range(2)) for i in range(2))

def scale(a,c):
    return tuple(tuple(c*v for v in row) for row in a)

def transpose(a):
    return tuple(zip(*a))

def path_matrix(s):
    n = len(s)
    mat = [[0,0],[0,0]]
    for a,b in product((0,1),repeat=2):
        for middle in product((0,1),repeat=n-1):
            bits = (a,) + middle + (b,)
            phase = sum(bits[i]*bits[i+1] for i in range(n))
            phase += sum(s[i]*bits[i] for i in range(n))
            mat[b][a] += (-1 if phase % 2 else 1)
    return tuple(map(tuple,mat))

def parities(s):
    return (sum(s[::-2]) % 2, sum(s[-2::-2]) % 2 if len(s) >= 2 else 0)

def rolling_frame(s):
    x = z = 0
    for bit in s:
        x,z = bit ^ z,x
    return x,z

def expected_matrix(s):
    n = len(s)
    x,z = parities(s)
    frame = mm(X if x else I, Z if z else I)
    return scale(mm(frame,H0 if n%2 else I), 1 << (n//2))

def corrected_hops(s):
    mat = I
    for bit in s:
        # Each hop's unscaled matrix is X^bit H0, followed by X^bit.
        pauli = X if bit else I
        mat = mm(mm(pauli,mm(pauli,H0)),mat)
    return mat

def equivalent_up_to_sign(a,b):
    return a == b or a == scale(b,-1)

def main():
    count = 0
    for n in range(1,9):
        for s in product((0,1),repeat=n):
            direct = path_matrix(s)
            expected = expected_matrix(s)
            assert equivalent_up_to_sign(direct,expected)
            assert mm(transpose(direct),direct) == scale(I, 1 << n)
            x,z = parities(s)
            correction = mm(Z if z else I, X if x else I)
            assert equivalent_up_to_sign(mm(correction,direct),corrected_hops(s))
            count += 1
    assert count == 510
    parity_count = 0
    for n in range(1,13):
        for s in product((0,1),repeat=n):
            assert parities(s) == rolling_frame(s)
            parity_count += 1
    assert parity_count == 8190
    # Independent path edge coloring and resource accounting at L=16.
    n = 16
    edges = [(i,i+1) for i in range(n)]
    layers = [edges[::2],edges[1::2]]
    assert all(len({q for edge in layer for q in edge}) == 2*len(layer)
               for layer in layers)
    assert sum(map(len,layers)) == n
    outcomes = list(product((0,1), repeat=n))
    final_counts = [sum(parities(s)) for s in outcomes]
    serial_counts = [sum(s) for s in outcomes]
    assert max(final_counts) == 2 and max(serial_counts) == n
    assert sum(final_counts) == len(outcomes)
    assert sum(serial_counts) == (n//2)*len(outcomes)
    assert sum(1 for s in outcomes if parities(s) == (0,0)) == len(outcomes)//4
    print(count,"exact full branch matrices, probabilities and corrected-hop comparisons PASS")
    print(parity_count,"parity vs sequential frame cases PASS")
    print(len(outcomes),"16-hop correction-count outcomes PASS")
    print("16 CZ in both schedules; CZ layers 16 -> 2, measurement layers 16 -> 1")
    print("Peak logical slots 2 -> 17, expected X/Z correction operations 8 -> 1 (or 0 with frame)")

if __name__ == "__main__":
    main()
~~~

For the 16-hop example, no inserted approximation, no postselection, no T/CCZ gates, and no change in logical CZ count. The 2-slot baseline assumes reset/reinitialization and movement/connectivity are available; the parallel path assumes 17 allocated logical slots, simultaneous disjoint logical CZs, and parallel measurement. Neither model includes actual QEC rounds, preparation or reset latency, decoder timing, routing, entanglement distribution, noise amplification or errors. Include all of these before choosing a schedule. If both implementations can already use a deferred frame, report no materialized-correction advantage versus that baseline. Never drop syndrome extraction or a decoder's required window solely because the ideal branch is equivalent.

## Historical and implementation sources

- Bennett et al., 1993, [quantum teleportation](https://doi.org/10.1103/PhysRevLett.70.1895).
- Gottesman and Chuang, 1999, [gate teleportation](https://doi.org/10.1038/46503).
- Raussendorf and Briegel, 2001, [cluster state computation](https://doi.org/10.1103/PhysRevLett.86.5188); Raussendorf, Browne and Briegel, 2001, [Clifford measurement parallelism](https://arxiv.org/abs/quant-ph/0108118).
- [Stim](https://github.com/quantumlib/Stim) for subsequent hardware-specific stabilizer/detector simulation. The present reference requires no external SDK; it proves the ideal logical instrument only.
