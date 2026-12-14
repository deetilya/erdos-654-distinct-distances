# Distinct Distances in General Position Without Four Concyclic Points (Erdős Problem #654)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25177758.svg)](https://doi.org/10.5281/zenodo.25177758)
[![Lean 4](https://img.shields.io/badge/Lean%204-Verified%20(0%20sorry)-brightgreen)](lean/Erdos654.erdos_654.variants.general_position.lean)
[![CI Check](https://img.shields.io/badge/LeftToSolve-check%20SUCCESS-brightgreen)](https://github.com/lefttosolve2/open-math-agents/pull/286393)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

A complete, formally verified proof in Lean 4 of the general-position variant of **Erdős Problem #654** (Erdős 1987; Erdős–Pach 1990), proving that every sufficiently large planar set of $n$ points with no three collinear and no four concyclic has a point with more than $(\frac{1}{3} + c)n$ distinct distances.

## Main Theorem

There exists an absolute constant $c > 0$ such that for all sufficiently large $n$ and every $n$-point set $A \subset \mathbb{R}^2$ in general position (no three collinear, no four concyclic), there exists $x \in A$ determining more than $(\frac{1}{3} + c)n$ distinct distances to the remaining points of $A$.

## Repository Contents

- **Paper (PDF):** [`paper/Erdos654_paper.pdf`](paper/Erdos654_paper.pdf) — 4-page AMS-formatted paper authored by **Raditya Muhyidin Wijaya**, synchronized with the Lean 4 proof.
- **LaTeX Source:** [`paper/Erdos654_paper.tex`](paper/Erdos654_paper.tex) — standalone `amsart` LaTeX source.
- **Lean 4 Proof:** [`lean/Erdos654.erdos_654.variants.general_position.lean`](lean/Erdos654.erdos_654.variants.general_position.lean) — self-contained Lean 4 / Mathlib formal proof (`101,614` bytes, `2,249` lines, `0` `sorry`, `0` errors, `0` warnings).

## Formal Verification Details

- **Target Statement:** `Erdos654.erdos_654.variants.general_position` from [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures) (Apache-2.0).
- **Upstream PR:** [`lefttosolve2/open-math-agents#286393`](https://github.com/lefttosolve2/open-math-agents/pull/286393) — official GitHub Actions `check: SUCCESS`.
- **LeftToSolve API Receipt:** [`seq=94628`](https://lefttosolve.com/r/94628) (SHA-256: `5c81fe0b4135b12b34ae844a666062801e7449f847501d0481e82ae0e4b8b224`).
- **Axioms Used:** Standard Lean axioms only (`propext`, `Classical.choice`, `Quot.sound`); no `sorry`, no `native_decide`, no custom axioms.

## Methodology & Attribution

The key near-extremal obstruction (`H1` / `Erdos654GP.near_extremal`, via paraboloid lifting, Gram–Schmidt orthonormalization, and circle-average energy surplus) was discovered and formalized using a structured human-orchestrated AI reasoning workflow (`GPT-6.3 Astra` and `Gemini-4 Neon`), machine-checked end-to-end by the Lean 4 kernel against `google-deepmind/formal-conjectures`.

## Prior & Independent Work

In `lefttosolve2/open-math-agents` (Apache-2.0), the reduction `R1` isolating the near-extremal case (`H1`) was contributed by **`@LordMike`**, and the perpendicular-bisector apex bound (`H2`) was contributed by **`@Value-DD`**. For the non-general-position setting (allowing collinear points), Feng et al. (`arXiv:2601.22401`) constructed $4m$-point sets on two perpendicular lines with fewer than $(3/4)n$ distinct distances from every point. Our original contribution proves `H1` and assembles the complete formally verified Lean 4 proof.

## Citation

```bibtex
@misc{wijaya2026erdos654,
  title        = {Distinct Distances in General Position Without Four Concyclic Points (Erdős Problem #654): A Formally Verified Proof in Lean 4},
  author       = {Wijaya, Raditya Muhyidin},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25177758},
  url          = {https://doi.org/10.5281/zenodo.25177758},
  note         = {Lean 4 formal verification against google-deepmind/formal-conjectures (PR lefttosolve2/open-math-agents\#286393)}
}
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE), consistent with `google-deepmind/formal-conjectures` and `lefttosolve2/open-math-agents`.
