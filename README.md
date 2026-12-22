# Arithmetic Fourier spectra of finite abelian groups: rigidity, universality and Pascal rings

**Ali Reza Motavalli** · Independent researcher · Version 4 · 22 December 2026

[Read the preprint](arithmetic_fourier_spectra.pdf) · [Download the Lean project, checks and source](arithmetic_fourier_spectra_supplement.zip)

## Citation

Motavalli, Ali Reza (2026). *Arithmetic Fourier spectra of finite abelian groups: rigidity, universality and Pascal rings* (v4). Zenodo. [https://doi.org/10.5281/zenodo.25512657](https://doi.org/10.5281/zenodo.25512657)

[Zenodo record and archived files](https://zenodo.org/records/25512657) · [Project DOI](https://doi.org/10.5281/zenodo.25510677)

## What changed in v4

Lean now proves Theorem 3.2. One integral Newton coordinate system diagonalises every stage of the Pascal rings and every inclusion between them. For order p^n, the coordinate indexed by p^(n−1) detects every strict step. The first cutoff yielding the Fourier image is exactly p^(n−1).

The proof in Section 3.3 works over the integral cyclotomic order. Section 8.4 links its steps to the formal declarations and gives an example of a tie at the cutoff.

## Results

The character table of a finite abelian group has equal complex singular values. At a prime above a divisor of the group order, its elementary divisors carry additional information.

* **Theorem 3.1** identifies the second Pascal lattice with a ring of twisted binomial columns. It gives an affirmative answer to [Künzer and Weber’s Question 3.27](https://arxiv.org/pdf/math/0103125#page=26).
* **Theorem 3.2** gives the common coordinates, all inclusion exponents, and the sharp Fourier cutoff for every prime power, including n = 1.
* **Theorems 4.1 and 4.3** recover the group from a single real score at any positive reciprocal integer. The global theorem admits arbitrary natural exponent lists beginning with 0 and 1.
* **Theorem 5.1** proves joint approximation with one pair of partitions across any finite set of primes, with equal order, rank, exponent and arbitrarily many matching valuation moments.
* **Theorem 6.1 and Corollary 6.2** give the exact relations between the finite stages and a sharp interval threshold for independent approximation.

The manuscript includes an example of two groups of order 2^71 with three matching valuation moments and exactly one positive crossing.

## Verification and status

This is a research preprint. It has not been peer reviewed. No claim of historical priority is made. Section 8 specifies the formal scope. Theorems 3.1, 3.2 and 5.1 are proved end to end for the explicit lattices and digit spectra. The reduction from general character tables to cyclic blocks remains a written argument.

* `KWCyclo.theorem_3_2` in `SDTheorem.lean` gives the simultaneous statement. `KWCyclo.stage_le_iff` and `KWCyclo.B_eq_fourier_iff` in `SDSharp.lean` give the exact inclusion order and threshold in characteristic zero.
* `KWCyclo.theorem_3_1` in `KWIdentification.lean` proves the exact equality with the finite integral span and unital closure for every cutoff. See `KWCyclo.second_eq_pascal` for the equality alone.
* `KWCyclo.question_3_27` in `KWGlobal.lean` gives a unital subring of the first Pascal ring with exactly the specified congruences.
* `ArithmeticFourier.rapid_separation` in `FullSeparation.lean` gives Theorem 5.6.
* `ArithmeticFourier.joint_with_invariants` in `Universality.lean` includes the derivatives, common extensions, group invariants, and both moment conditions. The older `joint_approximation` is a separate conditional result.

The supplement includes 75 Lean modules, pinned dependencies, an axiom report on 104 declarations, kernel replay logs, exact Python checks and the LaTeX source. Unzip it and follow the enclosed reproduction guide.

## Use of AI tools

OpenAI’s Codex assisted with the research, proof checking, literature search, code and manuscript preparation.

## Licence

© 2026 Ali Reza Motavalli. The paper and accompanying original material are released under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Dependencies retain their own licences.
