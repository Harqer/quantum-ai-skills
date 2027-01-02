# Exact matched-marginal noise and decoder sanity benchmark

## Contract

The three-data-qubit repetition code protects against X errors only, using parity checks ZZ I and I ZZ. Assume perfect encoding, syndrome measurement, and recovery, with a single code-capacity noise event. This is deliberately not a quantum memory or circuit-level fault-tolerance claim. Enumerate all eight binary X-error masks. The two masks with one syndrome differ by the logical X (111); the decoder chooses one class per syndrome. In this code each class contains one mask, so a maximum-likelihood decoder chooses the more probable mask. If a decoder chooses the wrong class, the residual is 111.

Compare two models at identical single-qubit marginal flip probability p (0 <= p <= 1/2):
- Independent: probability of mask e = p^wt(e) (1-p)^(3-wt(e)).
- Mutually exclusive correlated pair: probability p/2 for each of the three weight-two masks, no-error probability 1-3p/2. This is a **categorical distribution**, not three independently sampled pair faults.
- Mixture: with probability lambda choose the pair model and otherwise the independent model. Each component and the mixture have the same single-qubit marginal p. Noise correlations and syndrome-class likelihoods differ.

For the minimum-weight decoder, error in the independent model is 3p^2 - 2p^3; in the pair-only model it is 3p/2. For exact model-matched maximum likelihood, sum over syndromes the smaller probability of the two classes. Here perfect pair-only knowledge permits exact recovery; this result is specific to the model and ideal checks, not a generic correlation benefit. More complicated codes require probability sums over stabilizer cosets rather than selecting the most probable individual fault.

## Executable reference

Python 3.10+ standard library. Uses exact rational probabilities, not random shots.

~~~python
from fractions import Fraction as F
from itertools import product

ERRORS = tuple(range(8))
LOGICAL_X = 0b111

def syndrome(e):
    return ((e ^ (e >> 1)) & 3)

CLASSES = {s: tuple(e for e in ERRORS if syndrome(e) == s) for s in range(4)}
assert all(len(es) == 2 and es[0] ^ es[1] == LOGICAL_X for es in CLASSES.values())

def independent(p):
    return tuple(p**e.bit_count() * (1-p)**(3-e.bit_count()) for e in ERRORS)

def paired(p):
    return tuple(1-3*p/2 if e == 0 else p/2 if e.bit_count() == 2 else F(0)
                 for e in ERRORS)

def mix(a, b, lam):
    return tuple((1-lam)*x + lam*y for x,y in zip(a,b))

def marginal(prob, bit):
    return sum(prob[e] for e in ERRORS if e & (1 << bit))

def min_weight():
    return {s: min(es, key=int.bit_count) for s,es in CLASSES.items()}

def maximum_likelihood(prob):
    return {s: max(es, key=lambda e: prob[e]) for s,es in CLASSES.items()}

def failure(prob, decoder):
    total = F(0)
    for e in ERRORS:
        residual = e ^ decoder[syndrome(e)]
        assert residual in (0, LOGICAL_X)
        # Check both logical basis inputs; syndrome cannot depend on logical bit.
        for logical in (0, LOGICAL_X):
            observed = logical ^ e
            assert syndrome(observed) == syndrome(e)
            assert observed ^ decoder[syndrome(observed)] == logical ^ residual
        if residual:
            total += prob[e]
    return total

def main():
    checked = 0
    for i,j in product(range(51), repeat=2):
        p,lam = F(i,100), F(j,50)
        iid,pair = independent(p), paired(p)
        prob = mix(iid,pair,lam)
        for model in (iid,pair,prob):
            assert sum(model) == 1 and all(x >= 0 for x in model)
            assert all(marginal(model,bit) == p for bit in range(3))
        naive = failure(prob,min_weight())
        expected = (1-lam)*(3*p*p-2*p**3) + lam*3*p/2
        assert naive == expected
        matched = failure(prob,maximum_likelihood(prob))
        optimum = sum(min(prob[e] for e in es) for es in CLASSES.values())
        assert matched == optimum <= naive
        # Independently enumerate every possible syndrome-class decision (16 maps).
        brute = min(failure(prob,dict(zip(range(4),choices)))
                    for choices in product(*CLASSES.values()))
        assert brute == matched
        checked += 1
    assert checked == 2601
    p = F(1,100)
    models = [independent(p), paired(p)]
    default = failure(models[0],min_weight())
    correlated = failure(models[1],min_weight())
    matched_pair = failure(models[1],maximum_likelihood(models[1]))
    mismatched = failure(models[0],maximum_likelihood(models[1]))
    assert (default,correlated,matched_pair,mismatched) == (F(149,500000),F(3,200),0,F(7351,250000))
    print("Exact model grid, all 16 possible recovery rules per point:",checked,"PASS")
    print("Independent / minimum weight:",float(default))
    print("Paired / minimum weight:",float(correlated))
    print("Paired / model-matched ML:",float(matched_pair))
    print("Independent / pair-trained ML:",float(mismatched))
    print("Logical failure under mismodeled pair noise ratio:",float(correlated/default))

if __name__ == "__main__":
    main()
~~~

## Interpretation and validation procedure

For p=0.01, independent minimum-weight logical failure is 0.000298; pair-only minimum-weight failure is 0.015 (about 50.34 times higher), despite identical marginals. Pair-model maximum likelihood achieves 0 under that idealized distribution, but applied to independent noise it gives 0.029404. All 2,601 rational model points were checked against closed form and all 16 deterministic decoders. Zero here is an exact model result, not a confidence interval or a hardware rate.

When comparing code/decoder candidates: hold target circuit and sampled faults fixed for decoder comparisons; separately compare matched-marginal noise distributions (and event rates/weights) with declared spatiotemporal correlations. Include a matched and a mismatched decoder, and use independent validation data for learned calibration. For real codes, track residual logical class, leakage/erasure channels, circuit-level detector/observable distributions, and measured latency. An independent marginal model cannot be used as the sole validation when correlations are plausible. This benchmark does not authorize a smaller code distance, bypassing syndrome rounds, or assuming a real hardware pair-only distribution.

The exact parity-check reasoning follows the stabilizer formalism ([Gottesman, 1997](https://arxiv.org/abs/quant-ph/9705052)). Research motivation: [Pantaleoni et al., 22 Dec 2026](https://arxiv.org/abs/2612.36297) (abstract checked; full text not retrieved). This is a separate constructed code-capacity check, not a reproduction of the paper's benchmarks. For hardware-correlated Pauli event construction, see the [Stim gate reference](https://github.com/quantumlib/Stim/blob/main/doc/gates.md) for CORRELATED_ERROR and ELSE_CORRELATED_ERROR; the latter uses conditional probability. Verify the actual SDK's supported DEM conversion and decoder semantics before relying on a graph approximation.
