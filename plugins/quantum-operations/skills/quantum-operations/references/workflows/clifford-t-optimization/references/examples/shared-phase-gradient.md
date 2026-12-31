# Shared phase-gradient catalyst for signed dyadic Pauli rotations

Primary context: Bhardwaj et al., [Quantum Simulation of Heavy Element Chemistry with the X2C Hamiltonian](https://arxiv.org/html/2612.47183v1), Appendix D.1–D.3 (29 Dec 2026). The paper uses Hamming-weight arithmetic and shifted additions to reuse a maximum-precision catalyst. This independently tested reference implements the phase-kickback identity with transparent unitary X/CX/CCX arithmetic, including an exact controlled-rotation phase correction; it is not their optimized weight-adder, measurement-assisted cleanup, or U2 simulation.

## Algebra and applicability

Let M = 2^J and omega = exp(2 pi i / M). Prepare the ideal Fourier eigenstate

```text
G_J = 1/sqrt(M) sum_y omega^(-y) |y>.
ADD_a |y> = |y+a mod M>.
ADD_a G_J = omega^a G_J.
```

The last line follows by reindexing y with y+a. If a depends coherently on data, the phase appears on the data and G_J is unchanged and disentangled. This holds for negative shifts, arbitrary superpositions, and data entangled with untouched references. For a width-j addition into the high j bits of a J-bit register, shifting by 2^(J-j) gives the same phase as addition into G_j, with identical carry logic on the active suffix and no carry into zero-weight low bits. Use LSB-first wiring below (verify SDK endianness). Distinct dyadic precisions can therefore share the same largest register if the additions are serial and the state is restored after every use.

For the convention U = exp(-i phi P), with phi = sign * pi/2^j, choose a Clifford mapping P to a Z (including sign) or compute the Pauli parity into a clean bit b and uncompute it; for groups of equiangular independent commuting Paulis, use a valid joint diagonalization and the Hamming weight w. On Z eigenbits, the desired phase is exp[-i phi (K-2w)]. For unconditional use, the constant exp(-i phi K) can be tracked as a global phase only if the entire circuit is never subsequently controlled. For controlled rotations that constant becomes a relative phase and **must** be implemented.

This reference uses J >= j+1 to encode the entire controlled single-Z rotation, with sign s in {+1,-1}, control c and eigenbit b:

```text
k(c,b) = c*s*(2b-1)*2^(J-j-1) mod 2^J
```

Add -s times one unit to the high (j+1) bits controlled by c, then add s times one unit to the high j bits controlled by (c,b). No extra approximate phase or uncontrolled global phase trick. When c=0 both additions act trivially; when c=1 the two shifts give the exact target including the formerly global constant. For multiple signed dyadic angle digits, process their binary decomposition with the correct rotation order; move/recombine across gates only with an exact commutation or conjugation proof. The source's half-step indexing, including its 17-bit catalyst, must be translated to the actual exponent convention: mixing phi and standard RZ(theta)=exp(-i theta Z/2) gives an erroneous factor of two.

## Resource contract

Inputs: ordered triples (data bit, positive exponent j, sign), one coherent control bit, exact gradient state(s), clean reusable scratch. Output: desired controlled diagonal product and restored catalysts/scratch. The explicit controlled increment uses descending multi-controlled flips within the active suffix; compute the AND of controls into clean helpers and reverse after the target flip. Negation is literal reversal. No relative-phase Toffolis or measurements. This simple arithmetic is intentionally not a competitive adder architecture; compare optimized ripple or temporary-AND adders separately with explicit phase/cleanup and latency proofs.

Baseline: one resident gradient per distinct precision, all prepared before the serial operations. Candidate: one resident maximum-width gradient and identical serial operations. Both reuse scratch, so gate counts and primitive serial schedule are unchanged; only catalyst width and preparatory state components differ. A just-in-time allocate/prepare/release baseline can already obtain maximum instead of summed peak width if preparation/reset latency and activity are acceptable; sharing then saves repeated preparations only if there are actual repeated preparations. Multiple simultaneous additions to one register require separate copies or an independently proven joint-add schedule. Do not claim a gate-count, T-count or physical-runtime benefit from register sharing alone.

Preparation uses a tensor product of H and phase rotations (derive from binary y); resource accounting includes H, exact Clifford/T phases and synthesis to higher precision, verification/disposal, idle error and refresh policy. Angle rounding is a separate approximation. For rotations exp(-i phi P), nearest rounding of phi to a dyadic grid of spacing pi/2^j has angle error <= pi/2^(j+1); operator-norm error of a product is at most the sum of per-rotation angle errors, also for controlled versions. In ideal unitary reuse, a catalyst preparation error bounded by trace distance delta changes the entire joint output by at most delta (contractivity under discarding). Do not charge or assume independent errors on each reuse of a potentially faulty state: gate faults, memory noise and repeated catalyst correlations need circuit-level analysis. Exact arithmetic below has zero approximation for the stated dyadic angles.

## Executable standard-library reference

Bit registers are disjoint; each gate is a tuple (control bits, target bit). Every emitted gate has zero, one or two controls, so logical X, CX and exact CCX costs are obtained directly. Tests verify every input of small circuits on clean scratch, including every basis state of the gradient register, and exact phase exponents. Numerical statevector checks independently verify the ideal phase-kicked control/data and factorization of the gradient. This tests the prescribed permutation and phase, not a physical preparation circuit.

~~~python
from collections import Counter
from itertools import product
from math import pi, sqrt
from cmath import exp
from random import Random

def mcx(controls, target, scratch):
    controls = tuple(controls)
    assert len(set(controls+(target,))) == len(controls)+1
    if len(controls) <= 2:
        return [(controls, target)]
    n = len(controls)-2
    assert n <= len(scratch)
    w = scratch[:n]
    assert not set(w) & set(controls+(target,))
    g = [((controls[0], controls[1]), w[0])]
    for i in range(1, n):
        g.append(((w[i-1], controls[i+1]), w[i]))
    return g + [((w[-1], controls[-1]), target)] + g[::-1]

def increment(suffix, controls, scratch, sign):
    # Suffix is low-to-high bit order of active high bits.
    assert sign in (-1, 1)
    g = []
    for k in reversed(range(len(suffix))):
        g += mcx(tuple(controls)+tuple(suffix[:k]), suffix[k], scratch)
    return g if sign == 1 else g[::-1]

def circuit(terms, data_count, shared):
    # control is 0; data are bits 1..data_count.
    widths = sorted({j+1 for _, j, _ in terms})
    assert terms and all(1 <= b <= data_count and j >= 1 and s in (-1,1)
                         for b,j,s in terms)
    J = max(widths)
    count = data_count+1
    scratch = tuple(range(count, count+max(0,J-2)))
    start = count+len(scratch)
    regs = {}
    for w in ([J] if shared else widths):
        regs[w] = tuple(range(start, start+w))
        start += w
    gates = []
    for b,j,s in terms:
        reg = regs[J if shared else j+1]
        gates += increment(reg[-(j+1):], (0,), scratch, -s)
        gates += increment(reg[-j:], (0,b), scratch, s)
    assert all(len(c) <= 2 for c,_ in gates)
    return start, scratch, regs, gates

def masks(gates):
    return [(sum(1 << c for c in controls), 1 << t) for controls,t in gates]

def apply(gates, x):
    for controls,target in gates:
        if x & controls == controls:
            x ^= target
    return x

def pack(x, value, reg):
    for k,i in enumerate(reg):
        if value >> k & 1:
            x |= 1 << i
    return x

def unpack(x, reg):
    return sum(((x >> i)&1) << k for k,i in enumerate(reg))

def direct_shift(terms, control_data, J):
    if not control_data & 1:
        return 0
    return sum(s*(2*((control_data>>b)&1)-1)*(1<<(J-j-1))
               for b,j,s in terms) % (1<<J)

def check_all(terms, data_count, shared):
    width, scratch, regs, gates = circuit(terms, data_count, shared)
    gates = masks(gates)
    inverse = gates[::-1]
    J = max(regs)
    mask = (1 << (data_count+1))-1
    checked = 0
    for x in range(1 << (data_count+1)):
        for vals in product(*(range(1<<w) for w in regs)):
            initial = x
            for val, reg in zip(vals,regs.values()):
                initial = pack(initial,val,reg)
            out = apply(gates,initial)
            assert out & mask == x
            assert unpack(out,scratch) == 0
            assert apply(inverse,out) == initial
            phase = 0
            for w,val,reg in zip(regs,vals,regs.values()):
                subset = terms if shared else [t for t in terms if t[1]+1==w]
                shift = (unpack(out,reg)-val) % (1<<w)
                assert shift == direct_shift(subset,x,w)
                phase += shift << (J-w)
            assert phase % (1<<J) == direct_shift(terms,x,J)
            checked += 1
    return checked

def check_coherent(terms, data_count, shared, seed):
    width,scratch,regs,gates = circuit(terms,data_count,shared)
    gates = masks(gates)
    rng = Random(seed)
    data = [complex(rng.random(),rng.random()) for _ in range(1<<(data_count+1))]
    norm = sqrt(sum(abs(a)**2 for a in data))
    data = [a/norm for a in data]
    out = [0j]*(1<<width)
    ref = [0j]*(1<<width)
    for x,a in enumerate(data):
        # Direct target phase from the Hamiltonian eigenvalues.
        angle = sum(-s*pi/(1<<j)*(1-2*((x>>b)&1))
                    for b,j,s in terms) if x&1 else 0.
        for vals in product(*(range(1<<w) for w in regs)):
            initial=x
            amp=a
            for w,val,reg in zip(regs,vals,regs.values()):
                initial=pack(initial,val,reg)
                amp *= exp(-2j*pi*val/(1<<w))/sqrt(1<<w)
            out[apply(gates,initial)] += amp
            ref[initial] = amp*exp(1j*angle)
    assert max(abs(a-b) for a,b in zip(out,ref)) < 1e-12
    assert abs(sum(abs(a)**2 for a in out)-1) < 1e-12
    return len(out)

# Exhaustive controlled increment tests include both sign directions,
# multiple precision levels, coherent control=0 and 1, and repeated terms.
fixtures = [
    [(1,1,1)],
    [(1,2,-1),(2,3,1)],
    [(1,1,1),(1,2,-1),(2,2,1)],
    [(1,1,1),(2,2,-1),(3,3,1)],
]
cases = amp_checks = 0
for terms in fixtures:
    n=max(t[0] for t in terms)
    for shared in (False,True):
        cases += check_all(terms,n,shared)
        if max(t[1] for t in terms) <= 3:
            amp_checks += check_coherent(terms,n,shared,17)
# Exhaust all small signed pairs on two distinct data bits, shared register.
for j,k,s,t in product(range(1,3),range(1,3),(-1,1),(-1,1)):
    cases += check_all([(1,j,s),(2,k,t)],2,True)

# Bad shortcut: omit constant correction when controlled. For c=1,b=0,
# data-dependent phase alone is zero but target exponent is -1 mod 8.
assert direct_shift([(1,2,1)],1,3)==7
assert direct_shift([(1,2,1)],0,3)==0
assert direct_shift([(1,2,1)],3,3)==1
_,scratch,regs,_=circuit([(1,2,1)],1,True)
reg=regs[3]
omitted_constant=masks(increment(reg[-2:],(0,1),scratch,1))
assert unpack(apply(omitted_constant,1),reg)==0
assert unpack(apply(omitted_constant,1),reg)!=direct_shift([(1,2,1)],1,3)

# Match the paper's catalyst bit-width schedule, not its optimized chemistry
# circuit: one controlled Z rotation at each j=8..16, with mixed signs.
terms=[(1+i%3,j,(-1)**i) for i,j in enumerate(range(8,17))]
resources=[]
for shared in (False,True):
    w,scratch,regs,gates=circuit(terms,3,shared)
    count=Counter(len(c) for c,_ in gates)
    encoded = masks(gates)
    # Spot-check full gate compilation at large register widths.
    rng=Random(20261231)
    J=max(regs)
    for _ in range(32):
        x=rng.randrange(16)
        initial=x
        vals=[rng.randrange(1<<p) for p in regs]
        for val,reg in zip(vals,regs.values()):
            initial=pack(initial,val,reg)
        out=apply(encoded,initial)
        assert out&15==x and unpack(out,scratch)==0
        phase=0
        for p,val,reg in zip(regs,vals,regs.values()):
            subset=terms if shared else [t for t in terms if t[1]+1==p]
            shift=(unpack(out,reg)-val)%(1<<p)
            assert shift==direct_shift(subset,x,p)
            phase += shift<<(J-p)
        assert phase%(1<<J)==direct_shift(terms,x,J)
    resources.append((w,sum(regs),len(scratch),count[0],count[1],count[2],len(gates)))
assert resources[0][3:]==resources[1][3:]
print("basis permutations checked:",cases,"statevector amplitudes:",amp_checks)
print("resident logical width, catalyst bits, scratch bits, X, CX, CCX, serial gates:")
print("dedicated:",resources[0],"shared:",resources[1])
~~~

## Integration

Choose shared precision only after proving exact phase restoration, all control-relative phases and ordering, then benchmark against independent synthesis, JIT preparation and architecture-specific optimized arithmetic on the same approximation/error budget. The [PennyLane phase-gradient documentation](https://pennylane.ai/compilation/phase-gradient/) documents the arithmetic-based synthesis and amortized preparation model; [PhaseAdder API and decomposition](https://docs.pennylane.ai/en/stable/code/api/pennylane.PhaseAdder.html) provides a related Fourier-basis constant-addition primitive (not a drop-in computational-basis controlled adder); verify SDK conventions, full adder decomposition, catalyst preparation and physical code/factory resources for the target. The paper's Hamming-weight and measurement-and-fix-up efficiencies rely on their distinct gates and measurement semantics; do not combine their counts with the unitary reference. Numerical comparisons above use ideal Fourier states; no SDK, QPU, stochastic noise or preparation synthesis executed.
