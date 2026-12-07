# Calistra Labs

Independently machine-verifiable world-record constructions and mathematical proof certificates. Every repository ships raw artifacts, standalone zero-dependency ISO C11 verifiers (`gcc` and `clang` `-O2 -std=c11 -pedantic-errors -Wall -Wextra -Werror`), SHA-256 manifests, and explicit comparison baselines.

| Repository | Published Records | Independent Offline Verification |
|---|---|---|
| [`verified-constructions`](https://github.com/calistra-labs/verified-constructions) | 11 mutually non-dominated AES S-box circuits (`101g/GD=37` depth improvement over Few Shots PR #31 + `102g/GD=27` at `A=32` + `103g/GD=26` + 8 NIST-dominating points); 3 exact ternary matrix-multiplication schemes (`<3,4,4>`, `<4,4,6>`, `<4,5,5>`); 3 NIST $\mathrm{GF}(2^m)$ binary-field multipliers (`B-163`, `B-233`, `B-283`); 4 QArena tensor-network contraction paths (`z3`, `nighthawk61`, `lgt49`, `syc-14`). | Exhaustive 256-input S-box + NCFF checks, exact algebraic matrix identities, exhaustive polynomial field-multiplication identities, and exact flop/peak-width contraction replay. |
| [`calistra-math-proofs`](https://github.com/calistra-labs/calistra-math-proofs) | 7 exact dyadic kissing-number upper-bound certificates (`d = 12..18`; `d = 15..18` improve prior bounds by 25 combined and are live on Henry Cohn's MIT table) and a 12-digit whole-line ($\mathbb{R}$) inviscid 1D gCLM transition enclosure $a_c \in (0.689066533700, 0.689066533702)$ with 492 glued patches on $[0.58, 0.70]$. | Exact fraction-free Bareiss $LDL^\top$ + 256-bit fixed-point de Casteljau Bernstein branch-and-bound + 6-mode tamper rejection; outward-rounded IEEE-754 + 106-bit double-double radii-polynomial verification and 491-junction gluing. |
| [`calistra-lattice-proofs`](https://github.com/calistra-labs/calistra-lattice-proofs) | TU Darmstadt Ideal Lattice Challenge `d = 116, index = 177, seed = 0` shortest vector (`norm = 2726.8474 < 2785`, `0.99622 * GH`, `-2.09%` vs. best live `d = 116` entry). | Exact arbitrary-precision integer lattice membership $v = B z$ and exact squared Euclidean norm $\|v\|_2^2$ verification. |

## Verification Standard

All published repositories compile and pass offline from a clean checkout with zero external dependencies:

```sh
sh verify_all.sh
sha256sum -c SHA256SUMS
```

Contact: `contact@calistra.org`
