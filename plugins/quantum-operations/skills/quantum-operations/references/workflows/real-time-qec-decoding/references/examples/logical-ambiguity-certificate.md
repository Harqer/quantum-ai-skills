# Exact logical-ambiguity certificate for an append-only fault space

Primary research context: Xu, Cai and Fan, [arXiv:2612.43791v1](https://arxiv.org/html/2612.43791v1), Sec. 3.1–3.4; [author implementation](https://github.com/Jubo-Xu/PGE/tree/main/algorithms). Their PGE chooses syndrome-guided local fault spaces and grows/merges clusters. This independent reference implements only the unweighted algebraic certificate, with a separate conservative omitted-probability bound. It is not PGE, a minimum-weight decoder, or a reproduction of postselection or FPGA results.

## Contract

Given a validated fixed DEM, H is its detector-by-fault binary matrix and L its logical-observable-by-fault binary matrix. A fault vector e has signature (He, Le). Supply an ordered list of whole fault-mechanism columns (h, l) and an observed detector mask s. Bit 0 is the first labeled detector or logical observable respectively. Relative labels, repeat blocks and duplicate targets must already be resolved using the [Stim DEM format](https://github.com/quantumlib/Stim/blob/main/doc/file_format_dem_detector_error_model.md); XOR repeated targets, and keep a suggested decomposition of a correlated mechanism as one event, not independently sampled pieces. Cache only identical H/L row schema, full historical signatures, and append-only sets of columns. Zero-probability columns are excluded; deterministic-one columns can be moved to a known affine offset (adjust s and output). For independent Bernoulli faults of probabilities strictly between 0 and 1, all binary patterns of the selected columns are feasible. For categorical/exclusive or weight-restricted patterns, linear span is only an outer relaxation: feasibility and positive ambiguity must be checked against actual support.

Output for a compatible syndrome: any representative logical mask a and an independent basis of attainable changes K = L(ker H), with a bitmask of ambiguous observables and dimension. For an incompatible syndrome, return no result, never a reliable flag. No recovery operator, probability, or minimum-weight fault witness is returned.

## Algebra

If He = s has a solution e0, the solutions are e0 + ker H; hence the possible logical masks are exactly Le0 + K. The dimension of K is rank([H; L]) - rank(H). For observable j, it is constant iff L_j lies in the row space of H (annihilates ker H). If several logical bits are flagged, their ambiguities may be correlated, so retain K rather than infer that each bit can vary independently.

Use packed columns v = (h << m) | l, where m is the observable count. Insert into a highest-pivot GF(2) basis of the joint image [H; L]. Reduce with XOR against prior pivots; store nonzero residuals at their highest set bit. A pivot at bit >= m is a detector pivot; pivots below m span precisely all zero-detector logical changes. Proof: in any linear combination of distinct basis vectors, its highest included pivot cannot cancel. A zero-detector vector therefore uses only low pivots. Conversely every low pivot has zero detector part, so their span equals K. To query s, reduce s << m using detector pivots only; any missing high pivot makes s inconsistent; the remaining low bits give a representative a. Every a XOR k with k in K is attainable, and no others. OR of the low-pivot masks flags exactly the individually variable coordinates. Append-only inclusion grows K monotonically for a fixed full detector schema; retractions or changes to old columns invalidate that argument. In particular, revealing previously unmodeled detector rows can remove ambiguity: rebuild or separately prove an exact schema-extension procedure.

At most rank([H; L]) <= d+m packed basis vectors are retained (d detector rows, m logical rows). Each insertion performs at most d+m packed XOR reductions. This compact algebra does not store full fault witnesses; if a correction or weighted search is required, retain provenance separately or use the selected decoder. It cannot find minimum-weight logical faults, or derive a syndrome-dependent risk from the full fixed DEM's global K alone. The paper's local exploration budget and probability ordering are distinct algorithms.

## Probability boundary for partial exploration

For an explicitly independent Bernoulli model, let R be a retained fault subset fixed independently of the shot for the bound below. Let O be the omitted set. Event A = "no omitted fault occurs", delta = P(not A) = 1 - product_{i in O}(1-p_i). A union bound can replace delta by min(1, sum p_i). For syndrome s, let Z_s=P(s,A); calculate it from the retained syndrome distribution multiplied by P(A), or use a certified lower bound. If the explored certificate gives a unique value on the monitored observable(s) for s and Z_s>0, that prediction is right on A under the specified model. Therefore

```text
P(prediction wrong | s) <= P(not A | s)
                         <= delta / (Z_s + delta).
```

The denominator is justified by P(s)=Z_s+P(s,not A) and monotonicity of x/(Z_s+x). An upper bound on delta and lower bound on Z_s remain conservative. This can be extremely loose, especially for rare syndromes. Never substitute unconditional delta for the conditional probability; no discovered ambiguity is not a guarantee of reliability. For syndrome-selected R, establish a valid event-wise omitted mass and joint denominator for that selection, not an unconditional acceptance estimate from the fixed-subset derivation. For dependent channels use actual joint support/mass, not the independence formula. If no positive mass lower bound, no consistency, or any monitored ambiguity remains, defer to a decoder or report no certificate. If postselection is allowed by the protocol, compare accepted-shot conditional failure, unconditional bad accepted mass, acceptance and retry cost E[cost per attempt]/P(accept) for stationary independent retries, and termination latency. Do not abort live arbitrary logical workloads based on this certificate.

## Executable reference

Python standard library. Test small full signatures against direct independent subset enumeration; verify exact rational probability bounds against complete Bernoulli outcomes; compare incremental XOR reductions with rebuilding the same basis at every growing prefix. The benchmark is classical algebra only. It deliberately uses dense random signatures, not a physical circuit or benchmark from PGE.

~~~python
from collections import defaultdict
from fractions import Fraction as F
from itertools import product
from random import Random
from functools import reduce
from operator import or_
from math import prod

class Certificate:
    def __init__(self, d, m):
        if not isinstance(d, int) or not isinstance(m, int) or min(d, m) < 0:
            raise ValueError("invalid row counts")
        self.d, self.m = d, m
        self.rows = {}
        self.xors = 0

    def add(self, h, l):
        if not (0 <= h < (1 << self.d) and 0 <= l < (1 << self.m)):
            raise ValueError("column outside fixed schema")
        x = (h << self.m) | l
        while x:
            k = x.bit_length() - 1
            if k not in self.rows:
                self.rows[k] = x
                return
            x ^= self.rows[k]
            self.xors += 1

    def solve(self, s):
        if not 0 <= s < (1 << self.d):
            raise ValueError("syndrome outside fixed schema")
        x = s << self.m
        while x >> self.m:
            k = x.bit_length() - 1
            if k not in self.rows:
                return None
            x ^= self.rows[k]
        K = tuple(self.rows[k] for k in sorted(self.rows) if k < self.m)
        return x, K, reduce(or_, K, 0)

def build(d, m, columns):
    c = Certificate(d, m)
    for h, l in columns:
        c.add(h, l)
    return c

def span(representative, basis):
    # Exponential expansion only for independent small-case validation.
    out = {representative}
    for x in basis:
        out |= {v ^ x for v in out}
    return out

def enumerate_signatures(columns):
    result = defaultdict(set)
    for bits in product((0, 1), repeat=len(columns)):
        h = l = 0
        for b, (dh, dl) in zip(bits, columns):
            if b:
                h ^= dh
                l ^= dl
        result[h].add(l)
    return result

def check(d, m, columns):
    c = Certificate(d, m)
    count = 0
    old_flags = 0
    for n in range(len(columns)+1):
        if n:
            c.add(*columns[n-1])
        expected = enumerate_signatures(columns[:n])
        for s in range(1 << d):
            query = c.solve(s)
            truth = expected[s]
            if not truth:
                assert query is None
            else:
                a, K, flags = query
                assert span(a, K) == truth
                assert len(truth) == 1 << len(K)
                assert flags == reduce(or_, (a ^ v for v in truth), 0)
            count += 1
        flags = c.solve(0)[2]  # zero is always consistent
        assert old_flags & flags == old_flags
        old_flags = flags
        assert len(c.rows) <= d+m
    return count

small = list(product(range(4), repeat=2))
checked = sum(check(2, 2, cols) for cols in product(small, repeat=3))
rng = Random(43791)
random_checks = sum(check(3, 3, [(rng.randrange(8), rng.randrange(8))
                                for _ in range(8)]) for _ in range(100))

# Two jointly variable bits need not admit all four combinations.
c = build(1, 2, [(1, 0), (1, 3)])
a, K, flags = c.solve(1)
assert span(a, K) == {0, 3} and flags == 3 and len(K) == 1
assert build(2, 1, [(1, 0)]).solve(2) is None
# Revised detector schema breaks the old null vector; do not preserve flags.
assert build(1, 1, [(1, 0), (1, 1)]).solve(0)[2] == 1
assert build(2, 1, [(1, 0), (3, 1)]).solve(0)[2] == 0
# Exclusive event alternatives: linear relaxation is ambiguous at syndrome 1,
# but allowed support {00, 10, 01} gives only logical 0 at syndrome 1.
assert build(1, 1, [(1, 0), (0, 1)]).solve(1)[2] == 1
assert {l for h, l in [(0, 0), (1, 0), (0, 1)] if h == 1} == {0}
# A zero-detector logical fault must not be discarded by a syndrome-only filter.
assert build(1, 1, [(0, 1)]).solve(0)[2] == 1
assert build(0, 0, []).solve(0) == (0, (), 0)
try:
    build(1, 1, [(2, 0)])
    raise AssertionError("schema mismatch accepted")
except ValueError:
    pass

def syndrome_mass(columns, probs):
    mass = {0: F(1)}
    for (h, _), p in zip(columns, probs):
        nxt = defaultdict(F)
        for s, w in mass.items():
            nxt[s] += w * (1-p)
            nxt[s ^ h] += w * p
        mass = nxt
    return mass

def conditional_bound(c, s, monitor, z, delta):
    if not (0 < monitor < (1 << c.m) and 0 <= z <= 1 and 0 <= delta <= 1):
        raise ValueError("invalid monitored mask or probability bound")
    if z == 0:
        return None
    query = c.solve(s)
    if query is None or query[2] & monitor:
        return None
    return query[0] & monitor, delta / (z+delta)

def exact_probability(columns, probs):
    out = defaultdict(F)
    for bits in product((0, 1), repeat=len(columns)):
        h = l = 0
        w = F(1)
        for b, (dh, dl), p in zip(bits, columns, probs):
            w *= p if b else 1-p
            if b:
                h ^= dh
                l ^= dl
        out[h, l] += w
    return out

# Three-bit repetition-style detector columns. First two span the detector
# space uniquely; omitting third may hide a logical competitor.
columns = [(1, 1), (3, 0), (2, 0)]
c = build(2, 1, columns[:2])
assert build(2, 1, columns).solve(0)[2] == 1
values = [F(1, 1000), F(1, 100), F(1, 10), F(1, 3), F(4, 5)]
prob_checks = 0
for probs in product(values, repeat=3):
    stay = prod(1-p for p in probs[2:])
    delta = 1-stay
    retained = syndrome_mass(columns[:2], probs[:2])
    truth = exact_probability(columns, probs)
    assert sum(truth.values()) == 1
    for s in range(4):
        pred, upper = conditional_bound(c, s, 1, stay*retained[s], delta)
        actual = truth[s, pred ^ 1] / (truth[s, 0]+truth[s, 1])
        assert 0 <= actual <= upper <= 1
        prob_checks += 1
    assert conditional_bound(build(2, 1, columns), 0, 1, F(1), F(0)) is None
assert conditional_bound(c, 0, 1, F(0), F(1, 10)) is None

# Monitor one of two observables even when the other is ambiguous, with
# two omitted independent mechanisms. Verify both exact and union mass bounds.
columns = [(1, 1), (2, 0), (0, 2), (3, 1), (1, 3)]
c = build(2, 2, columns[:3])
assert c.solve(0)[2] == 2
for probs in product(values[:2], repeat=5):
    stay = prod(1-p for p in probs[3:])
    delta = 1-stay
    union = min(F(1), sum(probs[3:]))
    retained = syndrome_mass(columns[:3], probs[:3])
    truth = exact_probability(columns, probs)
    for s in range(4):
        z = stay*retained[s]
        pred, upper = conditional_bound(c, s, 1, z, delta)
        _, union_upper = conditional_bound(c, s, 1, z, union)
        actual = sum(w for (h, l), w in truth.items() if h == s and (l & 1) != pred)
        actual /= sum(w for (h, l), w in truth.items() if h == s)
        assert 0 <= actual <= upper <= union_upper <= 1
        assert conditional_bound(c, s, 3, z, delta) is None
        prob_checks += 1

# Same operation (one packed-vector XOR with a stored pivot) and same output:
# rebuild every prefix vs retain elimination state. No wall-time claim.
d, m, n = 32, 4, 256
rng = Random(30)
columns = [(rng.getrandbits(d), rng.getrandbits(m)) for _ in range(n)]
inc = Certificate(d, m)
rebuild_xors = 0
for k, col in enumerate(columns, 1):
    inc.add(*col)
    ref = build(d, m, columns[:k])
    assert inc.rows == ref.rows
    rebuild_xors += ref.xors
print("exhaustive/random prefix queries:", checked, random_checks)
print("exact rational posterior bounds:", prob_checks)
print("packed XOR reductions, rebuild/append:", rebuild_xors, inc.xors,
      "retained basis vectors:", len(inc.rows))
~~~

## Integration and validation

Use as an algebraic audit of a selected fault set or to maintain binary ambiguity during proven monotone exploration. Prefer the full fixed DEM for global support checks; if that space contains a logical null vector it does not distinguish different syndromes. Before deployment validate signatures, feasible categorical groups and all observed detector rows against batch circuit analysis; use the same selected faults when comparing the reference and an SDK. The upstream PGE C++ and Python APIs, streaming schedules, quantization and circuit benchmarks require separate versioned validation against the paper and source. This reference changes no quantum gates, ancillas, circuit depth, code distance or physical logical error rate. Its support result is exact within the stated model; the probability bound is conservative, not a measured error rate. No new dependency.
