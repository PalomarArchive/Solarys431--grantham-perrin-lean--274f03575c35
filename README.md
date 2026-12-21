# Grantham and Perrin · Lean 4

**Daniele Cappello · Lean 4.37.0 · Mathlib · Apache-2.0**

This repository accompanies *Grantham's counting conjecture for a fixed
polynomial and a sharper bound for Perrin signature I* (manuscript v3,
21 December 2026). It contains two asymptotic upper bounds and a local
estimate for the primes of each exact order. It does not settle whether
a composite of Perrin signature I exists.

Start with the [independent statements](Challenge.lean#L112) and the
[proofs](Solution.lean#L25). The [formalization metadata](formalization.yaml)
maps the six targets to the manuscript.

**Verification.** On 21 December 2026 a local Linux ARM64 run of Lake
Comparator accepted all six targets in paranoid mode, with sandboxing,
statement comparison, the axiom check and all six kernel checks successful.
This is not a registry decision, a priority claim or independent human review.

## The claims

1. **Fixed polynomial.** Fix a monic polynomial over the integers which is not a
   product of cyclotomic polynomials (empty product and repetitions included).
   For all sufficiently large real X, count odd composites in [1, floor X]
   that pass the Frobenius probable prime test. Their count is bounded by the
   corresponding count retaining just the initial checks and factorization step.
   Even this larger count is at most R_2(X), strictly below
   X^(1 - log(log(log X))/(2 log(log X))). The threshold may depend on the
   polynomial. If its constant term or discriminant is zero, the initial
   coprimality test excludes every candidate. No squarefreeness is imposed
   on the integers being counted.
2. **Perrin signature I.** For the recurrence attached to X^3 - X - 1, every
   finite set of eligible odd composites at most X has cardinality at most
   R_(3/2)(X) for all sufficiently large X. The six terms and Jacobi check are
   explicit. No additional quadratic-form filter is imposed. This does not
   prove existence, nonexistence or a bound of order X^(2/3).

With H = log X, v = log H and u = log v, the rate used here is
R_a(X) = X exp( -H (u + (log u)/3) / (a v) ). All logarithms are natural.
The separate nonuniformity proposition in the manuscript and any finite
computational search are outside this comparison.

## Exact-order bound (Lemma 8)

For each positive integer d, consider primes p for which the three distinct
roots of T³ − T − 1 in characteristic p have exact multiplicative order d
and some power map permutes them in a three-cycle. The exponent may vary
with p. The definition [exactPrimes](Challenge.lean#L136) does not require
a composite witness or an irreducible reduction.

The set is finite. If it is nonempty, let s = floor(√d) and let r count
the distinct prime divisors of d congruent to 1 modulo 3. Then d ≥ 7,
r ≥ 1 and the set has at most **2^(r−1) · s log(2)/log(s)** elements.
The order 91 is excluded. The prime 3 belongs to the order-13 set.

The proof counts each prime in at least two orientations. A single
nonzero difference of Perrin numbers serves all primes of one orientation.
For the global estimate, this reduces the multiplicity constant K from 17
to 1, without changing C = 3 or the coefficient 2/3 in the exponent.

## Audit map

Each target is in the namespace `GranthamPerrinAudit`, module `Solution`.

| Target | Manuscript | Proof |
| --- | --- | --- |
| [fixed_polynomial](Solution.lean#L25) | Theorem 1 | [Fixed-polynomial bound](PerrinGrantham/GranthamFinale.lean) |
| [perrin_signature_I](Solution.lean#L67) | Theorem 2 | [New global proof](SharpApply.lean) |
| [sharp_count](Solution.lean#L86) | Lemma 8, (7.4) | [Sharp fibre bound](SharpFinal.lean) |
| [excluded_91](Solution.lean#L94) | Lemma 8 | [Exceptional order](SharpTrace.lean) |
| [positive_13](Solution.lean#L98) | Lemma 8 | [Positive control](SharpChecks.lean) |
| [constant_one](Solution.lean#L102) | Proof of Theorem 2 | [Multiplicity](SharpApply.lean) |

`Challenge.lean` imports only Mathlib. Its six intentional theorem holes
are not part of the proof. `Solution.lean` does not import the challenge.
Build them as separate targets. [SharpChecks](SharpChecks.lean) proves
that the direct condition on three roots is equivalent to membership
in the set defined using the intrinsic period.

## Sources and production

Daniele Cappello, *Grantham's counting conjecture for a fixed polynomial and a
sharper bound for Perrin signature I*, manuscript v3, 21 December 2026,
Theorems 1 and 2, Lemma 8, sections 1, 7 and 8. This formalization is based on the
author's original Lean project, developed alongside the manuscript.
The project takes the definitions and the question following Corollary 4.4
from Jon Grantham, [Frobenius Pseudoprimes](https://arxiv.org/abs/1903.06820),
sections 2–4 (Math. Comp. 70, 2001). No endorsement is implied.

### Research methodology and AI contributions

This research project was conceived and directed by Daniele Cappello, who
designed UNICO/NOUS, the human-directed framework through which the
investigation was conducted. He defined the research objectives, proposed
lines of inquiry, coordinated the work of multiple AI systems and repeatedly
asked them to challenge the proposed arguments.

AI systems from Anthropic and OpenAI contributed a key
mathematical approach, developed substantial parts of the arguments, wrote
Lean proofs and helped draft the manuscript. OpenAI Codex prepared the
Lean 4.37.0 module port and audit interfaces, developed the sharper local
bound and its formalization, and ran the checks. Claude also examined
the new argument independently.

The formal checks verify the six statements as written in Lean, relative to
their definitions and the permitted axioms. They do not establish novelty,
historical priority or full correspondence with the informal problems.
Independent mathematical review and reproduction are welcome.

## Verification

From the repository root, with the pinned toolchain and dependencies, on
Linux with bubblewrap and working user namespaces:

```sh
lake comparator --config comparator.json --paranoid --json
```

Look for exit code 0, `sandboxed: true`, `judgement: accepted` and successful
reports for both exports, statement comparison, the axiom check and the
six checkers: Lean default, Lean paranoid, lean4lean, NanoDa, con-leche and
con-ron. The local run used cached dependencies, with the project itself
built from source. Do not disable sandboxing.

The optional GitHub workflow is manual only. It invokes a pinned public
Palomar preflight on the selected main revision, not the submission API.
Run it only on a public repository and only if the stated maintainer role
is accurate. No automatic release or archive upload is configured.

The port keeps the original recurrences. The five lines defining Q were
moved verbatim next to P in PerrinGrantham/Perrin.lean so that Lean shares
the same generated pattern matcher in both modules. This is required for
structural comparison. Challenge still imports only Mathlib. NanoDa is run
as one of the bundled checkers by `--paranoid`, not registered twice.

The pinned environment is Lean 4.37.0 and Mathlib b19a33db3379b26e9dd8e640ee93c4f0548fca0a.
For a verified offline environment with exactly these dependencies, build
`PerrinGrantham`, `Sharp`, `Challenge` and `Solution` separately, inspect the axiom
prints, and run Comparator on `comparator.json`. Do not replace the pinned
manifest by updating to a moving branch. A successful build alone is not
a Comparator result. The only permitted axioms are `propext`, `Quot.sound`
and `Classical.choice`.

## Licence

The Lean code and its accompanying project files in this directory are
licensed under the [Apache License, Version 2.0](LICENSE).
This does not license the separate manuscript, UNICO/NOUS or third-party
dependencies. Cited works and dependencies retain their respective licences.
Please cite the manuscript and identify the version of the code used.
