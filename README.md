# Arithmetic Fourier spectra of finite abelian groups: rigidity, universality and Pascal rings

**Ali Reza Motavalli** · Independent researcher · Version 2 · 22 December 2026

[Read the preprint](arithmetic_fourier_spectra.pdf) · [Download the Lean project, checks and source](arithmetic_fourier_spectra_supplement.zip)

## Citation

Motavalli, Ali Reza (2026). *Arithmetic Fourier spectra of finite abelian groups: rigidity, universality and Pascal rings* (v2). Zenodo. [https://doi.org/10.5281/zenodo.25511812](https://doi.org/10.5281/zenodo.25511812)

[Zenodo record and archived files](https://zenodo.org/records/25511812) · [All versions](https://doi.org/10.5281/zenodo.25510677)

[Version 1](https://zenodo.org/records/25510678) remains available.

## What changed in v2

The new proofs establish the subring assertion in Question 3.27 by convolution and the joint approximation theorem by separating signed measures on disjoint translates of the integers. Section 5.8 gives the underlying separation theorem for a general family of smooth functions.

## Results

The character table of a finite abelian group has equal complex singular values. At a prime above a divisor of the group order, its elementary divisors carry additional information.

* **Theorem 3.1** identifies the second Pascal lattice with a ring of twisted binomial columns. It gives an affirmative answer to [Künzer and Weber’s Question 3.27](https://arxiv.org/pdf/math/0103125#page=26).
* **Theorems 4.1 and 4.3** recover the group from a single real score at any positive reciprocal integer. The global theorem admits arbitrary natural exponent lists beginning with 0 and 1.
* **Theorem 5.1** proves joint approximation with one pair of partitions across any finite set of primes, with equal order, rank, exponent and arbitrarily many matching valuation moments.
* **Theorem 6.1 and Corollary 6.2** give the exact relations between the finite stages and a sharp interval threshold for independent approximation.

The manuscript includes an example of two groups of order 2^71 with three matching valuation moments and exactly one positive crossing.

## Verification and status

This is a research preprint. It has not been peer reviewed. No claim of historical priority is made. Section 8 specifies the formal scope. The answer to Question 3.27 and Theorem 5.1 are proved end to end for the explicit lattices and digit spectra. The stronger lattice identity in Theorem 3.1 and the initial Smith calculations remain written results.

* `KWCyclo.question_3_27` in `KWGlobal.lean` gives a unital subring of the first Pascal ring with exactly the specified congruences.
* `ArithmeticFourier.rapid_separation` in `FullSeparation.lean` gives Theorem 5.6.
* `ArithmeticFourier.joint_with_invariants` in `Universality.lean` includes the derivatives, common extensions, group invariants, and both moment conditions. The older `joint_approximation` is a separate conditional result.

The supplement includes 56 Lean modules, pinned dependencies, an axiom report on 62 declarations, kernel replay logs, exact Python checks and the LaTeX source. Unzip it and follow the enclosed reproduction guide.

## Use of AI tools

OpenAI’s Codex assisted with the research, proof checking, literature search, code and manuscript preparation.

## Licence

© 2026 Ali Reza Motavalli. The paper and accompanying original material are released under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Dependencies retain their own licences.
