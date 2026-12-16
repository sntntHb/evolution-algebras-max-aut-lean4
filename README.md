# FORM-20857: Resolution of Conjectures 3 and 4 (arXiv:2610.22248)

[![Verify Lean 4](https://github.com/sntntHb/evolution-algebras-max-aut-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/evolution-algebras-max-aut-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25264752.svg)](https://doi.org/10.5281/zenodo.25264752)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234962-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4962)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Complete, self-contained, first-principles proof and Lean 4 formalization of **Conjecture 3 (`c:maxperfect`)** and **Conjecture 4 (`c:maxsimple`)** from:

> I. Kaygorodov, C. Martín González, and A. Viruel, *Evolution algebras: a survey of results and a list of open problems*, arXiv:2610.22248 (October 2026).

## Theorems Resolved

1. **Conjecture 3 (`c:maxperfect`, Largest automorphism groups of perfect evolution algebras)**:
   For every $n \ge 1$, the maximal order of the automorphism group of an $n$-dimensional perfect evolution algebra over $\mathbb{C}$ (in fact, over any field containing primitive roots of unity of orders $3, 7, 31$; the upper bound holds over **every** field $K$) is
   $$\max\left\{\prod_{l} \bigl(l(2^l - 1)\bigr)^{m_l} m_l! \;:\; \sum_l l m_l = n\right\},$$
   which equals $1, 6, 21, 72, 155, 1296$ for $n = 1, \dots, 6$ and $n!$ for $n \ge 7$.

2. **Conjecture 4 (`c:maxsimple`, Largest automorphism groups of simple evolution algebras)**:
   For every $n \ge 1$, the maximal order of the automorphism group of an $n$-dimensional simple evolution algebra over $\mathbb{C}$ (in fact, over any characteristic-$0$ field containing a primitive $(2^n-1)$-th root of unity; the upper bound holds over **every** field $K$) is
   $$\max\{n!,\; n(2^n - 1)\}.$$

## Files

- `Solution.lean`: Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, standard axioms only) formalization proving both upper bounds over arbitrary fields, exact attainment, and the partition supremum identity.
- `lean-toolchain`: Pins `leanprover/lean4:v4.36.0`.
- `verify_all.py`: Portable Python 3 stdlib-only verification script (hygiene audit, arithmetic & exhaustive digraph checks, and Lean 4 compilation + axiom audit).
- `REPORT.md`: Detailed mathematical and formalization report.

## Verification

```bash
python verify_all.py
```

Or compile `Solution.lean` directly with Lean `v4.36.0`:

```bash
lean Solution.lean
```
