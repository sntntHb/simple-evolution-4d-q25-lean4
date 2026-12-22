# Complete Classification of Four-Dimensional Simple Evolution Algebras over Arbitrary Fields

[![unsolved-science PR #5027](https://img.shields.io/badge/unsolved--science-PR%20%235027-blue)](https://github.com/Okidoki9903/unsolved-science/pull/5027) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543316.svg)](https://doi.org/10.5281/zenodo.25543316)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--20857-informational.svg)](https://github.com/Okidoki9903/unsolved-science)

**Target Problem:** `FORM-20857` — Question 25 (`q:simple`) of I. Kaygorodov, C. Martín González, and A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"* (`arXiv:2610.22248`, October 2026):

> **Question 25 (Simple evolution algebras).** Classify four-dimensional simple evolution algebras over arbitrary fields.

**Status:** **SOLVED_COMPLETE** — Completely resolved over all fields $`K`$ (arbitrary characteristic, finite or infinite, algebraically closed or not, including $`\mathbb{F}_2`$) and formally verified in standalone pure Lean 4 (`leanprover/lean4:v4.36.0`, `Init`-only, zero external imports, standard axioms only).

## Files

- `SimpleEvolution4D.lean` — Self-contained pure Lean 4 formalization (`Init`-only) proving the simplicity characterization, natural-basis rigidity, realizability dichotomy over $`|K| \ge 3`$ and $`\mathbb{F}_2`$, period divisibility, universal Smith Normal Form diagonal-orbit classification, universal diagonal automorphism theorem for strongly connected digraphs, complete classification of Family I ($`C_4`$), exhaustive 6-graph classification of Family II (period 2), and the loopless non-unimodular-minor obstruction and free parametrization for Family III (period 1).
- `verify_all.py` — Portable Python 3 standard-library-only verification script that audits static integrity, compiles `SimpleEvolution4D.lean` and audits `#print axioms`, exhaustively enumerates all $`2^{16} = 65536`$ four-vertex digraphs and verifies $`\mathrm{SNF}(E_\Gamma) = (1, 1, 1, 2^d - 1)`$ for all 1100 realizable graphs, and cross-checks all Period-2 normal forms and automorphism actions.
- `REPORT.md` — Full mathematical report with exact theorem statements, classification tables, moduli spaces, and verification summary.
- `lean-toolchain` — Pins `leanprover/lean4:v4.36.0`.

## Quick Verification

```bash
python verify_all.py
```

Expected output ends with `ALL CHECKS PASSED`.

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543316](https://doi.org/10.5281/zenodo.25543316)
- **Concept DOI (all versions):** [10.5281/zenodo.25543315](https://doi.org/10.5281/zenodo.25543315)
- **Zenodo Record:** https://zenodo.org/record/25543316
