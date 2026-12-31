# A Sixteen-Band Chen Weight for Gaussian Twin Primes: a Fixed-Residue Convolution Estimate over Z[i], π_{1,2,Z[i]}(X;h) ≥ 1.28506 Π_{Z[i]}(X;h), and Proposition (1 - 1.67347) in Z[i]

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25849762.svg)](https://doi.org/10.5281/zenodo.25849762)

**Author:** Leonardo Arzeno (ORCID: [0009-0006-0536-4673](https://orcid.org/0009-0006-0536-4673))  
**Date:** December 31, 2026  
**Release:** `v1.0.0`  
**Zenodo Preprint (v1.0.0):** [https://doi.org/10.5281/zenodo.25849762](https://doi.org/10.5281/zenodo.25849762) (Concept DOI: [10.5281/zenodo.25849761](https://doi.org/10.5281/zenodo.25849761))

## Overview

For the Gaussian integers Z[i] and a fixed even shift h in (1+i)Z[i], h != 0: (1) a triply-factorable convolution estimate for Gaussian integers in arithmetic progressions to a fixed nonzero residue, the norm analogue of Pascadi's Proposition 4.4 (arXiv:2505.00653v2), for bilinear forms alpha * beta with alpha a Siegel-Walfisz sequence of norm N and moduli q1 q2 q3 of norms Q1 <= N X^(-eps), N^2 Q2 Q3^2 <= X^(1-15 eps), N^2 Q2^5 Q3^2 <= X^(2-40 eps); (2) the transfer to prime ideals of the sixteen-band integer sieve weight of doi:10.5281/zenodo.25500031 and of Wei's switched upper-sieve tree (doi:10.5281/zenodo.24591257), giving pi_{1,2,Z[i]}(X;h) >= 1.28506 Pi_{Z[i]}(X;h) for the number of Gaussian primes w of norm <= X with Omega(w + h) <= 2 (previously 1.1032), where Pi_{Z[i]}(X;h) = (16/pi) C_{Z[i]}(h) X/(log X)^2; (3) Proposition (1 - 1.67347) in Z[i]: infinitely many Gaussian primes w with (w + h) = r q, q a prime ideal, r trivial or prime, and N(r) <= N(q)^0.67347.

## Dependencies

No use is made of GRH, of the Elliott-Halberstam conjecture or of the Selberg eigenvalue conjecture. The proofs rest on unrefereed preprints, listed in Section 1.4 of the paper: the Gaussian dispersion reduction of doi:10.5281/zenodo.25559616 and the additive large sieve and Kloosterman bounds on SL_2(Z[i]) of doi:10.5281/zenodo.25559789 (both by the author), and Wei's preprint doi:10.5281/zenodo.24591257 (cap rules, first-exit identity, packing lemma, density evaluation and the certified constants K_4 and K_W4), whose proofs are used through Proposition 6.1 of the paper.

## Repository Contents

- `paper/chen_gaussian_twin_primes_16band.pdf` - Compiled preprint PDF
- `paper/chen_gaussian_twin_primes_16band.tex` - LaTeX source (`amsart`)
- `scripts/run_certificate.py`, `scripts/verify_chen_twins_h2.cpp`, `scripts/weight_h2_spec.json`, `scripts/cert_output.json` - The zero-float 128-bit integer certificate of doi:10.5281/zenodo.25500031, unchanged: the sieve integrals of the present paper are the same
- `scripts/logs/` - Logs of the runs of December 31, 2026: the certificate above, and the two verifiers of Wei's release v1.0.4 (doi:10.5281/zenodo.24591257)

## Reproducing Verification

Requires Python 3.10+ and MSVC `cl` (Visual Studio 2022); about 3 minutes.

```
python scripts/run_certificate.py
```

The run rewrites `scripts/cert_output.json`; it must coincide with the archived file in every field except `elapsed_sec`.

Wei's verifiers are not redistributed here. To re-run them, download release v1.0.4 from doi:10.5281/zenodo.24591257 and run `python w4/verify_w4_certificate.py --recompute-baseline` from its root (Python 3.10+ and `g++` with C++20 and `__int128`; about 10 minutes). See `scripts/logs/README.md`.

## License

Code: MIT License. Manuscript/PDF: CC BY 4.0.
