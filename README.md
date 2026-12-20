# Grantham and Perrin · Lean 4

**Daniele Cappello · Lean 4.37.0 · Mathlib · Apache-2.0**

This repository accompanies *Grantham's counting conjecture for a fixed
polynomial and a sharper bound for Perrin signature I* (manuscript v2,
12 December 2026). It contains two counting results, not an existence proof.

Start with [the two statements and their definitions](Challenge.lean#L112),
then see [the proofs](Solution.lean#L24) and the [formalization metadata](formalization.yaml).

**Verification status.** On 16 December 2026 a sandboxed Lean 4.37.0 Linux
ARM64 Comparator run accepted these Lean sources and configuration. Statement
comparison, the axiom check and all six kernel checks succeeded. This is
local evidence, not Palomar registration, a historical priority claim or
independent human peer review. The earlier Lean 4.32.0-rc1 development
described in the manuscript is distinct from this port.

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

## Audit map

| Compared declaration | Underlying results |
| --- | --- |
| `GranthamPerrinAudit.fixed_polynomial` | `passesFactorization_of_probablePrime`, `grantham_count_of_bound`, `localOrderBound_proved`, `rate_two_lt_grantham` in `PerrinI.Grantham` |
| `GranthamPerrinAudit.perrin_signature_I` | `PerrinI.perrin_signatureI_rarity` |

`Challenge.lean` depends only on Mathlib, defines the tests and the rate, and
has exactly two intended theorem holes. It is not the proof. `Solution.lean`
imports the full development, not the Challenge. The two modules are separate
Lake targets and must not be imported together. The original, narrower
`PerrinI.Grantham.grantham_conjecture` is retained in the development.

## Sources and production

Daniele Cappello, *Grantham's counting conjecture for a fixed polynomial and a
sharper bound for Perrin signature I*, manuscript v2, 12 December 2026,
Theorems 1 and 2, sections 1, 7 and 8. This formalization is based on the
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

AI systems, including Claude Opus 5.5 and GPT-6.3, contributed a key
mathematical approach, developed substantial parts of the arguments, wrote
Lean proofs and helped draft the manuscript. OpenAI Codex prepared the
Lean 4.37.0 module port and audit interfaces and ran the local checks.

The formal checks verify the two statements as written in Lean, relative to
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
`PerrinGrantham`, `Challenge` and `Solution` separately, inspect the axiom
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
