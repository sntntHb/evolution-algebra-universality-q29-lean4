# Negative Resolution of Question 29 (`q:universal`) in `arXiv:2610.22248`

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue)](https://lean-lang.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![unsolved-science PR #5005](https://img.shields.io/badge/unsolved--science-PR%20%235005-purple)](https://github.com/Okidoki9903/unsolved-science/pull/5005) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542653.svg)](https://doi.org/10.5281/zenodo.25542653)

This package provides a complete, self-contained, machine-checked Lean 4 (`v4.36.0`) negative resolution of **Question 29 (`q:universal`)** from:

> I. Kaygorodov, C. Martín González, and A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"*, `arXiv:2610.22248` (October 2026).

## Verbatim Open Problem

> **Question 29 (`q:universal`, Universality).** Is the category of (perfect) evolution $k$-algebras algebraically universal in the sense of Pultr and Trnková? Is there at least a full embedding of the category of graphs into it?

## Main Result

The answer to **both** questions is **NO**, over **every field $k$**, for both the category $`\mathrm{Evo}_k`$ of all evolution $k$-algebras and the full subcategory $`\mathrm{PerfEvo}_k`$ of perfect evolution $k$-algebras (and in fact for any full subcategory of $k$-algebras):

1. **No full embedding of graphs (all four standard graph categories):**
   - Simple loopless undirected graphs $`\mathsf{SGra}`$: $`\mathrm{Hom}_{\mathsf{SGra}}(K_3, K_2) = \emptyset`$, whereas every hom-set of $k$-algebras contains the zero homomorphism $`0_{A,B}`$.
   - Pultr–Trnková directed graphs allowing loops $`\mathsf{Gra} = \mathbf{Rel}(2)`$: $`\mathrm{Hom}_{\mathsf{Gra}}(L_1, E_1) = \emptyset`$.
   - Loopless directed graphs $`\mathsf{DiGra}`$: $`\mathrm{Hom}_{\mathsf{DiGra}}(\vec{P}_2, E_1) = \emptyset`$.
   - Reflexive graphs $`\mathsf{ReflGra}`$ (where every hom-set is non-empty): the $1$-vertex reflexive graph $`R_1`$ has unique endomorphism while $`|\mathrm{Hom}_{\mathsf{ReflGra}}(R_1, R_2)| = 2`$; in any full subcategory of $k$-algebras, an object $A$ has unique endomorphism if and only if $`A = \{0\}`$, which has unique morphism into every $k$-algebra.
2. **Not algebraically universal in the sense of Pultr and Trnková:**
   - The category $`\mathsf{Alg}(1)`$ of unary universal algebras has no full embedding into $`\mathrm{Evo}_k`$ or $`\mathrm{PerfEvo}_k`$ (same rigid-object obstruction via $`U_1`$ and $`U_2`$).
3. **Structural strengthenings beyond the zero-morphism obstruction:**
   - Non-zero homomorphisms of perfect evolution $k$-algebras do not form a category: over every field $k$, there exist explicit $1$-dimensional and $2$-dimensional perfect evolution algebras $`A_1, A_2`$ and non-zero homomorphisms $`f : A_1 \to A_2`$, $`g : A_2 \to A_1`$ with $`g \circ f = 0`$.
   - For every simple $k$-algebra $A$ (finite- or infinite-dimensional), every non-zero endomorphism is injective and hence left-cancellative; consequently, even the $2$-element idempotent monoid $`\{1, z\}`$ ($`z^2 = z`$) cannot be realized as $`\mathrm{End}(A) \setminus \{0\}`$.

## Files

- `lean-toolchain`: pins `leanprover/lean4:v4.36.0`.
- `EvolutionAlgebraUniversality.lean`: standalone `Init`-only Lean 4 formalization (zero external imports, zero custom axioms).
- `verify_all.py`: portable Python 3 stdlib-only verification script (finite-model witness checks + live Lean 4 compilation + axiom audit + hygiene scan).
- `REPORT.md`: full technical report including novelty audit evidence and theorem index.

## Verification

```bash
python verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542653](https://doi.org/10.5281/zenodo.25542653)
- **Concept DOI (all versions):** [10.5281/zenodo.25542652](https://doi.org/10.5281/zenodo.25542652)
- **Zenodo Record:** https://zenodo.org/record/25542653
