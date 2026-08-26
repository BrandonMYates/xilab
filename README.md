# XiLab

A Lean 4 library of results about Riemann's kernel
`Φ(u) = Σ_{n≥1} (4π²n⁴e^{9u/2} − 6πn²e^{5u/2}) e^{−πn²e^{2u}}`
and the odd channel `F(w) = 2∫₀^∞ Φ(u) sinh(wu) du`, together with the
general-purpose complex analysis it required:

- holomorphic logarithm of a nowhere-zero entire function (`HolomorphicLog`)
- a Stirling-type upper bound for `Real.Gamma` (`GammaBounds`)
- Hadamard factorization at order ≤ 1, finite and maximal type
  (`OrderOne`, `OrderOneGen`)
- the kernel: summability, positivity, decay, strict monotonicity, evenness
  via Gaussian Poisson summation (`Kernel`, `Wintner`, `Evenness`)
- `F` entire of order ≤ 1; its zeros: infinitude, exclusion from both axes,
  quartet symmetry (`FGrowth`, `Symmetry`, `Zeros`)
- a counterexample to the Coffey–Csordás log-concavity conjecture:
  `J 9 0 < 0` (`Csordas`)

Every theorem depends on exactly `[propext, Classical.choice, Quot.sound]`;
there is no `sorry`, no `native_decide`, and no custom axiom anywhere.
Each file carries `#print axioms` checks in source.

Mathematics: Brandon Yates. Formalization: produced by Claude Code agents
under the author's direction; see the individual file headers.

Toolchain: Lean 4.32.0, Mathlib v4.32.0. License: Apache-2.0.
