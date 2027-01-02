# Exact factor-gauge selection and matrix-free residual certificate

Primary context: [Fault-Tolerant Resource Estimates for the Complete Orbital Spaces of Cytochrome P450 and FeMoco](https://arxiv.org/html/2612.48234v1), 30 Dec 2026, Secs. 2, 5 and App. A/G. For real spatial-orbital Coulomb integrals the authors compare the Gram eigenfactor route and the original pivoted Cholesky factors of the same supermatrix. They observe that the optimal rank approximation need not minimize the double-factorized LCU normalization or inner rank. This reference independently demonstrates that mathematical distinction and an exact residual check at small scale; it is not a molecular benchmark or an implementation of their integral engine.

## Contract and selection

Input: a fixed Hamiltonian with real orthonormal spatial orbitals, ordered pair index (p,q), two-electron supermatrix M of size m=N^2, and real symmetric factors A_i. In the positive-semidefinite (PSD) case let B[:,i]=vec(A_i), M=BB^T. Freeze orbital order, spin convention, one-body terms, constants, factorization/truncation and synthesis budgets. For compressed pair indexing restore multiplicity weights before using an ordered-pair Frobenius norm. No change of basis or physical approximation is implicit in factor gauge selection.

If B has full column rank r, diagonalize G=B^T B=W diag(d) W^T. For d_k>0, u_k=B w_k/sqrt(d_k) is an eigenvector of BB^T with eigenvalue d_k. The scaled eigenfactor is B w_k, so no need to divide by sqrt(d_k) to construct the factor itself. In rank-deficient cases discard only certified zero modes, or charge numerical truncation explicitly. The Gram solve stores r^2 rather than m^2 matrix entries, but also retains B (m*r entries or an explicit streamed/disk implementation); forming G costs O(m*r^2) and its dense eigenproblem O(r^3). Conditioning of the Gram matrix squares the singular-value condition number of B; use an appropriate SVD/QR approach or verify residuals if small modes are numerically uncertain. No dense eigensolve required merely to compare the original factors.

For any real orthogonal O, A'_k=sum_i O[k,i] A_i preserves M and the sum of squared one-body operators, even for noncommuting one-body factors: after expanding the ordered products, sum_k O[k,i] O[k,j]=delta_ij. The fixed one-body correction and identity shift of the chosen Hamiltonian convention must still be included and verified. The real spatial, spin-summed convention of the cited paper defines

~~~text
lambda_2 = (1/4) sum_i (sum_j abs(eigenvalue_j(A_i)))^2
lambda = lambda_1 + lambda_2
~~~

This is a representation-specific block-encoding normalization, not an invariant norm of the many-body Hamiltonian. The gauge preserves Frobenius weight and outer rank, but not lambda_2, inner ranks, or PREPARE/SELECT cost. Compare the original pivoted factors, Gram eigenfactors and any independently validated gauge candidate. No unproved heuristic for choosing rotations; retain a Pareto set and accept only when the complete matched-budget resource record improves. For a teaching commuting diagonal case below, a finite rational orthogonal rotation is tested exactly; this does not prescribe that rotation for molecules.

For indefinite Hermitian supermatrices (e.g. some complex relativistic integral representations), do not discard negative eigenvalues or run a PSD-only Cholesky algorithm. A signed factorization B S B^dagger requires a preserved signature S and actual Hamiltonian convention; a general orthogonal mixing across opposite signs is illegal. In complex cases use conjugation and the relevant integral index symmetry; the real reference below does not implement a complex Hamiltonian. For real signed factors its residual certificate still applies.

## Verify without reconstructing the full supermatrix

Let two retained factorizations be B diag(s) B^T and C diag(t) C^T, signs s_i,t_i in {-1,+1}. Define D=[B,C] with column weights w=[s,-t], H=D^T D. Then

~~~text
|| B diag(s) B^T - C diag(t) C^T ||_F^2
  = sum_i sum_j w_i*w_j*H[i,j]^2
~~~

Proof: expand the trace of the square of the residual, using trace(d_i d_i^T d_j d_j^T)=(d_i^T d_j)^2. In a complex adjoint factorization use abs(H[i,j])^2 instead. This handles unequal rank, redundant columns, signed factors and approximate truncation; zero is an exact tensor equality certificate in exact arithmetic. In floating point, cancellation near zero can be severe: use certified error intervals, higher precision and/or independent direct residual checks on tractable data. Never clamp a negative rounded residual to zero and call it an exact proof.

For the original PSD matrix M and a correctly computed PSD pivoted Cholesky residual R, stopping at max(diag(R)) <= tau implies ||R||_F <= trace(R) <= m*tau (in exact arithmetic; numerical PSD and diagonal bounds need validation). This is not an energy tolerance by itself. To compare two double-factorized approximations at matched error, measure against a common untruncated target, include initial factorization error, reordering one-body correction, inner truncation and synthesis separately. An extremely conservative bound for the original real spin-summed quartic Hamiltonian with full ordered pair indexing and identical one-body/constant terms is ||delta H||_op <= 2*m*||delta M||_F: each four-fermion monomial has norm <=1, four spin choices, prefactor 1/2, then entrywise triangle inequality and Cauchy-Schwarz on m^2 entries. This is often too loose to be useful; a CCSD(T)/MP2 empirical error is not a rigorous spectral bound. For a time evolution the operator-norm unitary error is at most |time|*||delta H||_op (hbar=1). For QPE keep energy accuracy and success probability separate from algorithmic, synthesis, hardware and overlap/repetition errors.

## Executable standard-library example

Column vectors use exact integers or Fraction values, with full pair-index flattening. Both residual implementations exploit symmetry and count the same inner-product scalar multiplications (excluding sign multiplication, squaring, addition and indexing). The matrix-free path uses factor-factor dot products; the independent dense path compares every upper-triangle tensor entry. In the demonstration below the "dense" oracle streams entries and does not allocate the entire tensor. The memory-entry comparison is only for hypothetical materialized full matrices, not measured memory or required peak storage.

~~~python
from fractions import Fraction as F
from itertools import product
from random import Random

def dot(a,b):
    assert len(a)==len(b)
    return sum(x*y for x,y in zip(a,b))

def validate(B,s,C,t):
    assert B or C
    m=len((B or C)[0])
    assert m>0 and all(len(v)==m for v in B+C)
    assert len(B)==len(s) and len(C)==len(t)
    assert all(w in (-1,1) for w in s+t)
    return m

def gram_residual(B,s,C,t):
    m=validate(B,s,C,t)
    D=B+C
    w=s+[-z for z in t]
    residual=work=0
    for i,a in enumerate(D):
        for j in range(i+1):
            residual += (1 if i==j else 2)*w[i]*w[j]*dot(a,D[j])**2
            work += m
    assert residual>=0   # exact arithmetic only
    return residual,work

def dense_residual(B,s,C,t):
    m=validate(B,s,C,t)
    residual=work=0
    for i in range(m):
        for j in range(i+1):
            d=(sum(w*v[i]*v[j] for w,v in zip(s,B))
               -sum(w*v[i]*v[j] for w,v in zip(t,C)))
            residual += (1 if i==j else 2)*d*d
            work += len(B)+len(C)
    return residual,work

def mix_pair(a,b,c,s):
    assert c*c+s*s==1 and len(a)==len(b)
    return [[c*x+s*y for x,y in zip(a,b)],
            [-s*x+c*y for x,y in zip(a,b)]]

def diag(v):
    return [v[i] if i==j else 0
            for i in range(len(v)) for j in range(len(v))]

def lambda2_diagonal(B,n):
    assert all(len(v)==n*n and all(v[i*n+j]==0 for i in range(n)
                                  for j in range(n) if i!=j) for v in B)
    return sum(F(sum(abs(v[i*n+i]) for i in range(n))**2,4) for v in B)

def occupation_energy(B,bits,n):
    # Spin-summed squared one-body term, independently evaluated on all
    # 2^(2n) spin-occupation states. Reordering correction is identical.
    occ=[bits[2*i]+bits[2*i+1] for i in range(n)]
    return sum(F(sum(v[i*n+i]*occ[i] for i in range(n))**2,2) for v in B)

# Exact orthogonal but nondegenerate eigenfactors: dot = 0, squared
# norms 25 and 100. A rational gauge yields a smaller LCU normalization.
B=[diag([3,4]),diag([-8,6])]
assert dot(*B)==0 and [dot(v,v) for v in B]==[25,100]
C=mix_pair(*B,F(3,5),F(4,5))
assert gram_residual(B,[1,1],C,[1,1])[0]==0
assert dense_residual(B,[1,1],C,[1,1])[0]==0
assert lambda2_diagonal(B,2)==F(245,4)
assert lambda2_diagonal(C,2)==F(197,4)
# Recover the original scaled eigenfactors from C via its 2x2 Gram
# eigenproblem. W columns are known from the rational rotation used above;
# check the eigenpair and the lifted supermatrix eigenvector independently.
G=[[dot(a,b) for b in C] for a in C]
for w,d,expected in zip(([F(3,5),F(-4,5)],[F(4,5),F(3,5)]),(25,100),B):
    assert dot(w,w)==1
    assert [dot(row,w) for row in G]==[d*x for x in w]
    lifted=[dot(w,col) for col in zip(*C)]
    assert lifted==expected and dot(lifted,lifted)==d
    assert [sum(v[i]*dot(v,lifted) for v in C)
            for i in range(len(lifted))]==[d*x for x in lifted]
# Redundant factor columns: explicit zero Gram mode cannot be divided by.
R=[B[0],B[0]]
zero=[1,-1]
assert [dot([dot(a,b) for b in R],zero) for a in R]==[0,0]
assert [dot(zero,col) for col in zip(*R)]==[0]*len(B[0])
for bits in product((0,1),repeat=4):
    assert occupation_energy(B,bits,2)==occupation_energy(C,bits,2)

# A true degenerate PSD Gram choice: both orthogonal bases are valid.
# Cholesky basis of 25*I in the two active pair indices is more localized.
P=[diag([5,0]),diag([0,5])]
Q=mix_pair(*P,F(3,5),F(4,5))
assert gram_residual(P,[1,1],Q,[1,1])[0]==0
assert lambda2_diagonal(Q,2)==F(98,4)
assert lambda2_diagonal(P,2)==F(50,4)
for bits in product((0,1),repeat=4):
    assert occupation_energy(P,bits,2)==occupation_energy(Q,bits,2)

# Noncommuting real Hermitian operator factors: verify squared operator
# equality directly using 2x2 matrix products (not the tensor oracle).
def matmul(A,B):
    return [sum(A[2*i+k]*B[2*k+j] for k in range(2))
            for i in range(2) for j in range(2)]
def sum_squares(B):
    squares=[matmul(v,v) for v in B]
    return [sum(row) for row in zip(*squares)]
A=[diag([2,-1]),[0,1,1,0]]
assert matmul(*A)!=matmul(*A[::-1])
E=mix_pair(*A,F(3,5),F(4,5))
assert sum_squares(A)==sum_squares(E)
assert gram_residual(A,[1,1],E,[1,1])[0]==0

# Negative controls: wrong sign and mixing between opposite signs,
# and a dropped nonzero factor are not exact. A dropped zero is exact.
assert gram_residual(B,[1,-1],C,[1,-1])[0]>0
assert gram_residual(B,[1,-1],B,[1,1])[0]>0
assert gram_residual(B,[1,1],B[:1],[1])[0]>0
assert gram_residual(B,[1,1],B+[[0]*4],[1,1,-1])[0]==0
assert gram_residual(B,[1,1],[],[])[0]>0

# Exhaust all length-two signed single-column factors over {-1,0,1}.
cases=0
vecs=list(product((-1,0,1),repeat=2))
for a,b,s,t in product(vecs,vecs,(-1,1),(-1,1)):
    assert gram_residual([a],[s],[b],[t])[0]==dense_residual([a],[s],[b],[t])[0]
    cases+=1
# Seeded arbitrary signed, unequal-rank, redundant and truncated factors.
rng=Random(20270101)
for _ in range(300):
    m=rng.randrange(1,9)
    r=rng.randrange(1,6); q=rng.randrange(0,6)
    B=[[F(rng.randrange(-4,5),rng.randrange(1,6)) for _ in range(m)] for _ in range(r)]
    C=[[F(rng.randrange(-4,5),rng.randrange(1,6)) for _ in range(m)] for _ in range(q)]
    s=[rng.choice((-1,1)) for _ in B]; t=[rng.choice((-1,1)) for _ in C]
    assert gram_residual(B,s,C,t)[0]==dense_residual(B,s,C,t)[0]
    cases+=1

# Same arithmetic unit, not wall time: 16x16 ordered orbital pairs,
# m=256, two rank-8 signed factor sets, built independently.
m=256; r=8
B=[[rng.randrange(-3,4) for _ in range(m)] for _ in range(r)]
C=[v[:] for v in B]
C[0][0]+=1 # nonzero residual, so equality is not a tautology
s=[1]*r
g,gw=gram_residual(B,s,C,s); d,dw=dense_residual(B,s,C,s)
assert g==d and g>0
assert gw==m*(2*r)*(2*r+1)//2
assert dw==r*2*m*(m+1)//2
print("exact residual comparisons:",cases+1,"and 32 occupation checks")
print("lambda2 nondegenerate:",F(245,4),"->",F(197,4))
print("lambda2 degenerate Gram -> localized:",F(98,4),"->",F(50,4))
print("dense / Gram dot multiplications:",dw,gw)
~~~

## Integration and failure boundaries

Use [PennyLane qchem.factorize](https://docs.pennylane.ai/en/stable/code/api/pennylane.qchem.factorize.html) (explicit eigen/Cholesky options, or distinct compressed factorization) and [DoubleFactorization QPE resources](https://docs.pennylane.ai/en/stable/code/api/pennylane.estimator.qpe_resources.DoubleFactorization.html) as version-sensitive references, or the method in [von Burg et al.](https://arxiv.org/abs/2007.14460). Check tensor convention, spin/orbital dimensions, threshold meaning and whether a cost API internally refactorizes rather than preserving the supplied factors. The documented PennyLane 0.45.1 explicit factorization options include `compressed=False`, `cholesky=True/False` and separate factor/eigenvalue tolerances. Its static `DoubleFactorization.gate_cost` and `qubit_cost` accept n (spin orbitals), lamb (total normalization), error (QPE energy resolution), rank_r, rank_m (mean retained inner rank), rank_max, br, alpha and beta. Use `estimation_cost(lamb,error)` to separate query demand from per-walk cost. Do not feed one route's ranks into another route's estimator. The cited paper uses ceil(pi*lambda/(2*DeltaE)) walk applications; its default coefficient/rotation bit counts (10,20) need not satisfy the worst-case synthesis budget at its large one-norms. Use separate budget allocations, and verify the applicable synthesis error bound before choosing precision. Pass actual lambda, outer rank, retained inner ranks, precision and QROM trade-off into a compatible estimator; validate on a common target. Do not use defaults that fail the declared synthesis budget. A lower lambda typically reduces phase-estimation query demand at fixed energy resolution, but total Toffoli/T/CCZ, two-qubit count, depth and qubits require the actual compiled PREPARE, SELECT, uncomputation, reflection and phase-estimation schedule; they do not follow from lambda_2 alone. The examples above measure only exact mathematical identities, a normalization proxy and classical scalar-multiplication work. No external SDK, full molecular simulation, physical error reduction, wall-clock improvement, hardware or paid execution was tested.
