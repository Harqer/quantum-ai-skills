# Exact fixed-branch Pauli fault-signature composition

**Purpose:** reuse local fault propagation when constructing a detector model for a known circuit branch. Inspired by Venere et al., [Real-Time Dynamic Decoding for Fast Transversal Architectures](https://arxiv.org/html/2612.40740v1), Sec. 3.1. This is a smaller independent algebraic reference, not the authors' differential DEM compiler, neural decoder, or FPGA implementation.

## Contract and exact recurrence

Input: an executed or statically fixed sequence of Clifford blocks over the same ordered n wires; H, S, CX, projective Z measurement (M), and ideal reset (R) of the measured qubit. Pauli faults are specified at instruction boundaries before the indicated instruction. Use X bits 0..n-1 and Z bits n..2n-1; ignore global Pauli phase only because the output is a classical fault signature, not a coherent oracle. Record masks are chronological, low bit first. Reset clears both local Pauli bits; the example uses M followed by R. Measurement readout flips can be added as classical fault events, not modeled in the sample code.

For block B define the GF(2)-linear transfer on incoming Pauli frame e:
```text
e_out = A_B e
r_B   = D_B e
```
A local elementary fault f has its own pair (a_f, b_f), obtained by propagating it through the remaining instructions of B. For B then C, with m_B record bits:
```text
A_CB e = A_C A_B e
r_CB   = D_B e | ((D_C A_B e) << m_B)
```
where OR is a concatenation of disjoint masks. For any local fault, use exactly the same transfer on its exit frame and append the suffix mask to its original records. Induction on block count proves equality to gate replay: Clifford conjugation is linear modulo Pauli phase; measurement flips precisely when the frame anticommutes with the measured Z; reset removes that qubit's local error. Faults add by XOR. Backward composition caches the fault-free suffix transfer on the 2n basis vectors, then applies it to each local fault once instead of replaying its entire remaining circuit. Use a declared detector/observable parity map Q on complete records, not raw measurements as if every one were a detector.

Use a cache key containing exact block gate schedule, qubit ordering, measurement order, boundary initialization/reset, detector/observable definition and noise-location/grouping contract. Pure signature columns can be reused independently of priors only when those semantics remain unchanged. Canonical probabilities and group IDs must remain aligned with columns: a correlated multi-location event is ONE mechanism with XOR of its signatures, not independent marginal faults; an exclusive channel remains exclusive. Do not merge equal columns unless the full detector AND observable signature and independence assumptions permit it. For production use Stim's [DEM format](https://github.com/quantumlib/Stim/blob/main/doc/file_format_dem_detector_error_model.md) and compare complete model mechanisms, observable labels, correlations, gauge handling and reference detectors against a batch simulator. No claim of a complete Stim DEM converter here.

**Adaptive restriction:** this is for a frozen gate realization. A fault which changes which future gates are selected can invalidate the assumed branch and its probability model. Conditional probability must be derived from the joint instrument/selection rule, not obtained by blindly attaching unconditional priors to a realized branch. A dynamic compiler also needs boundary equivalence, exact updates to old mechanism signatures and merged priors, and a proven causal commit window. No constant-time online-update promise: output masks can grow with circuit depth and the full signature table can be large. The tests include a fault-dependent branch counterexample.

## Executable reference

Standard library, n=3. Blocks have two data wires and a parity ancilla, measurement then reset. Both fixed variants preserve ideal all-zero computational input; H pairs and S/CX exercise frame propagation. Example checks repeated parity-record differences and a terminal Z readout flip on data 0 (a teaching observable, not an encoded logical qubit). Tests use direct chronological replay, exhaustive pairs of fault injections (including correlated pairs and cancellations), arbitrary incoming Pauli frames, and an independent numerical statevector with projective measurement and reset for representative fault cases. No hardware or third-party package.

~~~python
from itertools import product, combinations
from math import sqrt

N = 3
W = 2 * N
BLOCKS = (
    (("H", 0), ("H", 0), ("CX", 0, 2), ("CX", 1, 2), ("M", 2), ("R", 2)),
    (("S", 1), ("CX", 1, 0), ("CX", 0, 2), ("CX", 1, 2), ("M", 2), ("R", 2)),
)

def replay(ops, e=0, faults=None):
    faults = faults or {}
    r = k = 0
    for j, (g, q, *rest) in enumerate(ops):
        e ^= faults.get(j, 0)
        x, z = (e >> q) & 1, (e >> (N+q)) & 1
        if g == "H":
            if x != z:
                e ^= (1 << q) | (1 << (N+q))
        elif g == "S":
            e ^= x << (N+q)
        elif g == "CX":
            t = rest[0]
            e ^= (x << t) ^ (((e >> (N+t)) & 1) << (N+q))
        elif g == "M":
            r |= x << k
            k += 1
        elif g == "R":
            e &= ~((1 << q) | (1 << (N+q)))
        else:
            raise ValueError(g)
    return e, r

def apply(cols, e):
    a = b = 0
    while e:
        lo = e & -e
        x, y = cols[lo.bit_length()-1]
        a ^= x
        b ^= y
        e ^= lo
    return a, b

def join(pair, suffix, m):
    e, r = pair
    a, b = apply(suffix, e)
    return a, r | (b << m)

def compile_block(ops):
    m = sum(g[0] == "M" for g in ops)
    transfer = tuple(replay(ops, 1 << k) for k in range(W))
    # Local column labels preserve (instruction index, Pauli basis index).
    local = {(j, k): replay(ops, faults={j: 1 << k})
             for j in range(len(ops)) for k in range(W)}
    return m, transfer, local

CATALOG = tuple(compile_block(b) for b in BLOCKS)

def compose(branch):
    suffix = tuple((1 << k, 0) for k in range(W))
    rows = {}
    offset = sum(CATALOG[i][0] for i in branch)
    for i in reversed(range(len(branch))):
        m, transfer, local = CATALOG[branch[i]]
        offset -= m
        for (j, k), pair in local.items():
            e, r = join(pair, suffix, m)
            rows[i, j, k] = e, r << offset
        suffix = tuple(join(pair, suffix, m) for pair in transfer)
    return suffix, rows

def parity_output(pair, rounds):
    e, r = pair
    # successive parity differences; final observable is a Z measurement on wire 0
    return ((r ^ (r << 1)) & ((1 << rounds)-1), e & 1)

def merged_events(rows, events):
    e = r = 0
    for key in events:
        a, b = rows[key]
        e ^= a
        r ^= b
    return e, r

def locations(events):
    faults = {}
    for i, j, k in events:
        pos = i * len(BLOCKS[0]) + j
        faults[pos] = faults.get(pos, 0) ^ (1 << k)
    return faults

def flatten(branch):
    return tuple(op for b in branch for op in BLOCKS[b])

def actual_records(ops, faults):
    # Independent physical-state check, not another Pauli-frame implementation.
    # For this fixture all measured outcomes are deterministic even under faults.
    state = [1+0j] + [0j] * ((1 << N)-1)
    r = k = 0
    for j, (g, q, *rest) in enumerate(ops):
        f = faults.get(j, 0)
        for t in range(N):
            if (f >> (N+t)) & 1:
                state = [(-v if (i >> t) & 1 else v) for i, v in enumerate(state)]
            if (f >> t) & 1:
                state = [state[i ^ (1 << t)] for i in range(len(state))]
        if g == "H":
            old = state
            state = [(old[i ^ (1 << q)] + (-old[i] if (i >> q) & 1 else old[i])) / sqrt(2)
                     for i in range(len(old))]
        elif g == "S":
            state = [(1j*v if (i >> q) & 1 else v) for i, v in enumerate(state)]
        elif g == "CX":
            t = rest[0]
            state = [state[i ^ ((1 << t) if (i >> q) & 1 else 0)] for i in range(len(state))]
        elif g in ("M", "R"):
            p1 = sum(abs(v)**2 for i, v in enumerate(state) if (i >> q) & 1)
            bit = int(p1 > 0.5)
            assert abs(p1-bit) < 1e-10
            if g == "M":
                r |= bit << k
                k += 1
            elif bit:
                state = [state[i ^ (1 << q)] for i in range(len(state))]
        else:
            raise ValueError(g)
    p1 = sum(abs(v)**2 for i, v in enumerate(state) if i & 1)
    assert abs(p1-round(p1)) < 1e-10
    return r, round(p1)

frames = singles = pairs = physical = 0
for branch in product(range(2), repeat=3):
    ops = flatten(branch)
    transfer, rows = compose(branch)
    for e in range(1 << W):
        assert apply(transfer, e) == replay(ops, e)
        frames += 1
    keys = list(rows)
    assert actual_records(ops, {}) == (0, 0)
    for key in keys:
        f = locations((key,))
        assert rows[key] == replay(ops, faults=f)
        e, r = rows[key]
        assert actual_records(ops, f) == (r, e & 1)
        physical += 1
        singles += 1
    for a, b in combinations(keys, 2):
        events = (a, b)
        expected = replay(ops, faults=locations(events))
        got = merged_events(rows, events)
        assert got == expected
        assert parity_output(got, len(branch)) == parity_output(expected, len(branch))
        pairs += 1
    assert merged_events(rows, (keys[0], keys[0])) == (0, 0)
    # Cross-block correlated event: keep its joint identity/probability separately.
    events = (keys[0], keys[-1])
    e, r = merged_events(rows, events)
    assert actual_records(ops, locations(events)) == (r, e & 1)
    physical += 1

# Known answer: X on data 0 immediately before first parity check persists.
# Under two A blocks, raw records both flip; only first difference flips.
_, rows = compose((0, 0))
assert rows[0, 2, 0] == (1, 3)
assert parity_output(rows[0, 2, 0], 2) == (1, 1)

# Branch choice can change signature: after H/H versus S/CX, a Z on data 0
# before the second operation propagates differently; cache keys matter.
assert CATALOG[0][2][1, N] != CATALOG[1][2][1, N]

# An adaptive counterexample: a first-round fault changes the selected branch.
# Choose second block B iff the first measured parity is one.
key = (0, 2, 1)
_, fixed_a = compose((0, 0))
_, fixed_b = compose((0, 1))
assert actual_records(flatten((0, 0)), {}) == (0, 0)
assert fixed_a[key] == (2, 3)
assert fixed_b[key] == (19, 1)
assert actual_records(flatten((0, 1)), locations((key,))) == (1, 1)
# The first parity is one in each faulted path, so only B is executed;
# merely using the no-fault branch A would give the wrong terminal signature.

# 64 blocks, two repeated variants: count work in distinct units.
branch = (0, 1) * 32
ops = flatten(branch)
_, rows = compose(branch)
for key, pair in rows.items():
    assert pair == replay(ops, faults=locations((key,)))
# Baseline starts at each fault, rather than replaying its zero prefix.
baseline_visits = sum(len(ops)-(i*6+j) for i, j, k in rows)
# Catalog replay currently scans entire local block, including zero prefixes.
catalog_visits = sum(len(b)*W*(1+len(b)) for b in BLOCKS)
transfer_calls = len(branch)*(W+len(CATALOG[0][2]))
print("frame/single/pair/physical checks:", frames, singles, pairs, physical)
print("64-step single faults:", len(rows),
      "naive suffix gate visits:", baseline_visits,
      "catalog gate visits:", catalog_visits, "block transfer calls:", transfer_calls)
~~~

## Selection and validation

Use when a repeated Clifford instruction catalog and stable boundary schema exist; compare against the full circuit's fault signatures, rather than concatenating unmodified local DEMs. Compute a full record-to-detector/observable transform after resolving labels. Validate all elementary fault locations and correlated channels of the actual noise model, including measurement errors, changing layouts and boundaries. For variable-length blocks, use actual instruction and record offsets (the compact fixture has equal six-instruction blocks). Track memory for columns/masks, catalog build/amortization, complete model regeneration, incremental update, and actual end-to-end tail latency separately.

This exact model adds zero approximation to the specified Pauli-signature map. It covers neither non-Clifford propagation nor leakage, coherent noise, arbitrary adaptive decision changes, detector gauge elimination, decoder accuracy, FT distance, or physical resources. It changes no quantum gates, T/CCZ count, circuit depth or logical qubit count. Use full batch analysis and the architecture-specific boundary/decoder contract before online deployment.
