# Deferred measurement phase debts: exact packed certificate and parity aggregation

Source: Jung Jun Park, [Certifying a Frozen Dynamic Quantum Circuit with Deferred Corrections in Lean](https://arxiv.org/html/2612.49592v1) (31 Dec 2026), Secs. 3–4, Appendix B–C. The paper formalizes the measurement-time phase and later correction-time repayment rule, including cross-block dependencies. The following independent reference implements a narrower, closed, phase-free output contract, and extends the fixed record condition to explicit XOR masks. It is not a Lean proof or a reproduction of the arcsine benchmark.

## Mathematical contract

Input: a fixed instruction sequence over exact X/CX/CCX basis permutations, X-basis measurement followed by reset to zero (HMR) of clean-origin scratch (one designated scratch in the executable example), and Z/CZ conditioned on the XOR of already written measurement records. All data bits arbitrary and possibly entangled with an external reference, scratch initially zero, no incoming debt. Each HMR writes an immutable, fresh classical record (version overwritten SDK bits before translating); the expected record count is part of the contract. The non-phase operations, measurement locations/order and wire map do not depend on outcomes. No arbitrary reset, Hadamard outside HMR, relative-phase gates, data-dependent classical branch, postselection or noisy operation. Output: the specified injective data map F, clean scratch, original classical record distribution, and zero remaining phase debt in every branch.

For one X-basis measurement of a bit f(x), the normalized measurement/reset Kraus factor on that basis path is (-1)^(m f(x))/sqrt(2), for recorded outcome m. Subsequent basis permutations update the path but not that factor. A correction on the path with sign predicate g(x_t) and a classical mask M contributes exponent parity(M & records)*g(x_t). Here g is the current Z bit or product of the current two CZ bits; not its value at an earlier block boundary.

In a single chronological classical run on x, maintain a packed coefficient mask D(x):

~~~text
HMR(q,r):   if bit[q]: D ^= (1 << r)
            bit[q] = 0
phase(M,g): if g(bits_now): D ^= M
X/CX/CCX:   update bits exactly
~~~

For m fresh records and any outcome vector z, the branch Kraus operator on a promised input basis vector is

~~~text
K_z |x,0> = 2^(-m/2) (-1)^parity(D(x)&z) |F_run(x),scratch_run(x)>
~~~

Proof by induction over instructions; every HMR contributes its own record-linear sign and every conditional phase contributes its mask. The final classical map is independent of z. If F_run=F is injective on the admitted inputs, scratch ends zero and D(x)=0 for every admitted x, then K_z equals 2^(-m/2) times the desired isometry on the entire input subspace, by linearity including external entanglement. Every outcome has probability 2^-m for a normalized input and the data channel is exact. There is no probability-of-approximation term. The checker intentionally requires zero mask; a constant nonzero mask across all inputs is only an outcome-dependent global sign for the corresponding classical instrument, and must be justified separately if that weaker equivalence is permitted. An arbitrary classical outcome-dependent permutation, postselection, unconditional phase or non-sign unitary is not covered.

This avoids enumerating all 2^m outcome strings for each input: m basis-vector record coefficients determine every linear sign. Still prove or exhaust all promised data inputs (not polynomial in their number of bits); at scale use a sound symbolic/SMT/SAT or proof-assistant verification and preserve the circuit/translator trust boundary. Packed bit operations cost according to mask length, not O(1) for arbitrarily many records. Do not equate fewer classical instruction visits to hardware or proof wall-clock savings.

## Example optimization: aggregate debts with changing wire values

Let a,b be data controls. At step i, compute their current AND in one scratch q using exact CCX; use it for two distinct arbitrary XOR targets; HMR q into fresh record r_i. The immediate baseline applies a CZ to a,b if r_i=1, then toggles a. Repeat an even number k of times, so final a,b are initial a,b. Odd zero-based steps have measured predicate (a XOR 1)b, even steps ab. The exact accumulated sign before correction is

~~~text
ab * XOR(all r_i) XOR b * XOR(r_i at odd i).
~~~

Use one CZ conditioned on the all-record parity and one Z conditioned on the odd-record parity after the final toggle. This is not just merging identical gates: the correction polynomial accounts for changed data-wire values. The intermediate CCX/CX/X operations do not read a quantum phase as a classical value. If a later gate or measurement can convert the debt into an observable effect outside this model, resolve or independently propagate it before crossing that boundary.

Keep all HMR/reset events and their decoded records. Parity computation takes (k-1) XORs for all records and (k/2-1) for odd separately, or an equivalent shared/incremental controller; charge classical latency and memory. For k=4 the baseline uses 4 conditional CZ slots; the candidate uses 1 conditional CZ and 1 conditional Z. Both have 4 exact CCX, 8 CX, 4 X, 4 HMR and one scratch. Both allocate 11 logical qubits including 8 arbitrary target bits. Conditional CZ sites decrease by 75%, and total CX+CZ sites from 12 to 9; ideal expected executed corrections go from 2 CZ to 0.5 CZ and 0.5 Z because records are uniform. These are circuit-level gate slots and conditional averages, not physical depth or T-cost estimates. No reduction in forward non-Clifford gates or HMR count. The explicit exact CCX keeps phase semantics transparent; no automatic substitution of Gidney's 4-T relative-phase temporary AND. Compare its actual phase contract, direct CCX fanout versus stored temporary, coherent cleanup and an already frame-tracked baseline before selecting a production schedule. If the temporary can be held across consumers, compare that option too. Retain only an improvement on the actual FT resource and deadline model; do not add forced measurement boundaries to manufacture savings.

## Executable standard-library example

Records are SSA indices, wire zero is least significant, and the tuple format below is intentionally narrow. The acceptance checker validates format/causality, exact expected output, clean scratch, injectivity and strict zero debt on all basis inputs. A distinct scalar branch evaluator (lists of bits, one outcome at a time) and sparse integer-amplitude Kraus simulator (explicit projection and addition into reset basis states, with common 2^(-m/2) scaling omitted) serve as independent oracles.

~~~python
from collections import Counter, defaultdict
from random import Random

def bit(x,i):
    return (x>>i)&1

def build(k,defer):
    assert k>=2 and k%2==0
    q=2+2*k
    p=[]
    for i in range(k):
        p += [("ccx",0,1,q),("cx",q,2+2*i),("cx",q,3+2*i),("hmr",q,i)]
        if not defer:
            p += [("pcz",1<<i,0,1)]
        p += [("x",0)]
    if defer:
        p += [("pcz",(1<<k)-1,0,1),
              ("pz",sum(1<<i for i in range(1,k,2)),1)]
    return q,p

def wellformed(p,n):
    records=0
    for op,*a in p:
        if not all(type(v) is int for v in a): return False
        if op in ("x","cx","ccx"):
            if len(a)!={"x":1,"cx":2,"ccx":3}[op]: return False
            wires=a
        elif op=="hmr":
            if len(a)!=2 or a[0]!=n-1 or a[1]!=records: return False
            records+=1
            wires=a[:1]
        elif op in ("pz","pcz"):
            if len(a)!={"pz":2,"pcz":3}[op]: return False
            if not 0<a[0]<(1<<records): return False
            wires=a[1:]
        else:
            return False
        if not all(type(q) is int and 0<=q<n for q in wires): return False
        if len(set(wires))!=len(wires): return False
    return records

def packed(p,x):
    debt=0; visits=0
    for op,*a in p:
        visits+=1
        if op=="x": x^=1<<a[0]
        elif op=="cx": x^=bit(x,a[0])<<a[1]
        elif op=="ccx": x^=(bit(x,a[0])&bit(x,a[1]))<<a[2]
        elif op=="hmr":
            q,r=a
            debt^=bit(x,q)<<r
            x&=~(1<<q)
        elif op=="pz":
            if bit(x,a[1]): debt^=a[0]
        elif op=="pcz":
            if bit(x,a[1])&bit(x,a[2]): debt^=a[0]
        else: raise ValueError(op)
    return x,debt,visits

def intended(x,k):
    # Independent specification: two XOR targets per alternating predicate.
    a=x%2; b=(x//2)%2
    y=x
    for i in range(k):
        if (a^(i%2))*b: y^=3<<(2+2*i)
    return y

def certify(p,q,k):
    records=wellformed(p,q+1)
    if records is False or records!=k or q!=2+2*k: return False,0
    seen=set(); work=0
    for x in range(1<<q):
        y,d,w=packed(p,x)
        work+=w
        if d or y!=intended(x,k) or y in seen: return False,work
        seen.add(y)
    return True,work

def scalar(p,x,z,n):
    # Independent branch simulation with unpacked bit array.
    v=[(x//(2**i))%2 for i in range(n)]
    sign=0; visits=0
    for op,*a in p:
        visits+=1
        if op=="x": v[a[0]]=1-v[a[0]]
        elif op=="cx": v[a[1]]=(v[a[1]]+v[a[0]])%2
        elif op=="ccx": v[a[2]]=(v[a[2]]+v[a[0]]*v[a[1]])%2
        elif op=="hmr":
            q,r=a
            sign=(sign+v[q]*((z//(2**r))%2))%2
            v[q]=0
        elif op in ("pz","pcz"):
            g=v[a[1]] if op=="pz" else v[a[1]]*v[a[2]]
            parity=sum((z//(2**r))%2 for r in range(a[0].bit_length())
                       if (a[0]//(2**r))%2)%2
            sign=(sign+g*parity)%2
        else: raise ValueError(op)
    return sum(v[i]*2**i for i in range(n)),sign,visits

def kraus(p,state,z):
    # Exact scaled amplitudes in a sparse state; untouched reference wires
    # can be appended above the circuit's wire range. HMR projects onto
    # +/- and resets by merging contributions; normalization omitted.
    for op,*a in p:
        nxt=defaultdict(complex)
        for x,amp in state.items():
            y=x; phase=1
            if op=="x": y=x^(1<<a[0])
            elif op=="cx":
                if x&(1<<a[0]): y=x^(1<<a[1])
            elif op=="ccx":
                if x&(1<<a[0]) and x&(1<<a[1]): y=x^(1<<a[2])
            elif op=="hmr":
                q,r=a
                if x&(1<<q) and z&(1<<r): phase=-1
                y=x&~(1<<q)
            elif op in ("pz","pcz"):
                wires=sum(1<<i for i in a[1:])
                if x&wires==wires and (z&a[0]).bit_count()%2: phase=-1
            else: raise ValueError(op)
            nxt[y]+=phase*amp
        state={x:a for x,a in nxt.items() if a}
    return state

k=4
q,eager=build(k,False)
_,deferred=build(k,True)
assert wellformed(eager,q+1)==wellformed(deferred,q+1)==k
ok,work=certify(deferred,q,k); assert ok
assert certify(eager,q,k)[0]
cases=branch_visits=0
for p in (eager,deferred):
    for x in range(1<<q):
        y,d,_=packed(p,x)
        for z in range(1<<k):
            target,sign,visits=scalar(p,x,z,q+1)
            assert (target,sign)==(y,(d&z).bit_count()%2)==(intended(x,k),0)
            cases+=1
            if p is deferred: branch_visits+=visits
assert branch_visits==work*(1<<k)

# Coherent independent sparse-state checks, including a reference qubit
# entangled with a (the reference records a), for every measurement branch.
# Small Gaussian-integer amplitudes are exact, including their additions.
rng=Random(20270102)
states=0; expected_amps=0
for _ in range(3):
    data={}
    for x in range(1<<q):
        if rng.randrange(4)==0:
            v=complex(rng.randrange(-2,3),rng.randrange(-2,3))
            if v: data[x|((x&1)<<(q+1))]=v
    mask=(1<<q)-1
    expected={intended(x&mask,k)|(x&~mask):v for x,v in data.items()}
    for z in range(1<<k):
        for p in (eager,deferred):
            out=kraus(p,data,z)
            assert out==expected
            # Actual branch probability = norm^2(out)/(2^k norm^2(input)).
            norm=lambda s:sum(a.real*a.real+a.imag*a.imag for a in s.values())
            assert norm(out)==norm(data)>0
            states+=1; expected_amps+=len(expected)

# Negative tests: the classical truth table survives these sign defects.
bad=[deferred[:-1],
     deferred[:-1]+[("pz",1,1)],
     deferred[:-2]+[("pcz",15,0,1),("pz",10,0)]]
for p in bad:
    assert wellformed(p,q+1)==k and not certify(p,q,k)[0]
    witnesses=0
    for x in range(1<<q):
        y,d,_=packed(p,x)
        assert y==intended(x,k)
        for z in range(1<<k):
            target,sign,_=scalar(p,x,z,q+1)
            assert target==y and sign==(d&z).bit_count()%2
            witnesses+=sign
    assert witnesses>0
    # Bad sign must change a coherent relative phase, not just a global phase.
    x=next(x for x in range(1<<q) if packed(p,x)[1])
    d=packed(p,x)[1]
    z=d&-d
    assert packed(p,0)[1]==0 and x!=0
    state={0:1+0j,x:1+0j}
    assert kraus(p,state,z)=={0:1+0j,intended(x,k):-1+0j}
# Correction on wrong side of a toggle (cross-boundary stale predicate).
stale=[("ccx",0,1,q),("hmr",q,0),("x",0),("pcz",1,0,1)]
assert packed(stale,2)[1]==1   # a=0,b=1: measured f=0, corrected g=1
# Illegal record read, reused record id, unsupported H, dirty final scratch.
assert wellformed([("pz",1,0)],q+1) is False
assert wellformed([("hmr",q,0),("hmr",q,0)],q+1) is False
assert wellformed([("h",0)],q+1) is False
assert not certify(deferred+[("x",q)],q,k)[0]
assert not certify(deferred+[("hmr",q,k)],q,k)[0] # extra record even if clean
# Exchange arbitrary data into scratch then erase it: non-injective map.
loss=[("cx",0,q),("cx",q,0),("hmr",q,0)]+[("hmr",q,i) for i in range(1,k)]
assert wellformed(loss,q+1)==k
assert packed(loss,0)[0]==packed(loss,1)[0]
assert not certify(loss,q,k)[0]

# Distinguish gate slots from outcome-resolved execution counts.
base_count=Counter(op for op,*_ in eager); new_count=Counter(op for op,*_ in deferred)
assert base_count=={"ccx":4,"cx":8,"hmr":4,"pcz":4,"x":4}
assert new_count=={"ccx":4,"cx":8,"hmr":4,"pcz":1,"pz":1,"x":4}
def executions(p,z,op):
    return sum((z&a[0]).bit_count()%2 for kind,*a in p if kind==op)
assert sum(executions(eager,z,"pcz") for z in range(16))==32
assert sum(executions(deferred,z,"pcz") for z in range(16))==8
assert sum(executions(deferred,z,"pz") for z in range(16))==8

# Larger even chain: verify general construction on sampled inputs.
# Counts are generated, not hardware/depth estimates.
for k in (8,16):
    q,p=build(k,True)
    assert wellformed(p,q+1)==k
    for _ in range(64):
        x=rng.randrange(1<<q)
        assert packed(p,x)[:2]==(intended(x,k),0)
print("scalar branch comparisons:",cases,"coherent branch states:",states,
      "nonzero amplitude comparisons:",expected_amps)
print("candidate packed / exhaustive branch instruction visits:",work,branch_visits)
print("four-stage gate slots:",dict(base_count),dict(new_count))
~~~

## Integration

The [official Qiskit dynamic-circuit guide](https://quantum.cloud.ibm.com/docs/en/qiskit/classical-feedforward-and-control-flow) documents parity conditions using expr.bit_xor and if_test; use H then recorded Z measurement and reset for X-basis HMR. Confirm exact SDK and selected logical hardware semantics, record versioning, measurement/reset and decoder latency. Keep correction masks over decoded logical outcomes, not uncalibrated raw physical bits. The [published Lean reference implementation](https://github.com/jjpark-qalg/frozen-dynamic-circuit-lean) provides theorem and trust-boundary records for its own gate set. Its proofs, the SDK, QPU, physical noise and FT scheduling have not been executed here. This reference proves a logical instrument in the restricted model, not fault tolerance or actual runtime savings.
