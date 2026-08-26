# XiLab build protocol — Palomar gap library for the tempered-xi refutation

TARGET: a zero-`sorry` Lean 4 proof of the paper's Theorem 3.3 + Corollary 3.4
(`F(w) = 2∫₀^∞ Φ(u) sinh(wu) du` is entire of order ≤ 1, has infinitely many
zeros, every nonzero zero has both real and imaginary parts nonzero, zeros come
in quartets ±w, ±w̄; hence Yang's Conjectures 1–3 are false).

WHY THIS IS ALLOWED. Palomar restricts the *Challenge* (statement) to Lean core
+ Mathlib. It does NOT restrict the Solution: "Dependencies reached only from
the Solution may come from any public GitHub repository" (PalomarPolicy
CONTRIBUTING §2.4). So everything in XiLab is Solution-side and may be built
freely. The ONLY hard constraint on the finished proof is the axiom set:
`propext`, `Classical.choice`, `Quot.sound` — nothing else. In particular the
FINAL artifact must contain no `sorry` and no `native_decide`. Plain `decide`
is fine.

## File ownership — do not edit a file you do not own

| file | owner | contents |
|---|---|---|
| `XiLab/HolomorphicLog.lean` | agent 1 | holomorphic logarithm of a nonvanishing entire function |
| `XiLab/GammaBounds.lean`    | agent 2 | real Gamma upper envelope (Stirling-type) |
| `XiLab/Kernel.lean`         | agent 3 | Φ, its summability, positivity, decay; F entire |
| `XiLab/OrderOne.lean`       | agent 4 | Hadamard factorization for order ≤ 1 |

## Cross-file dependencies

`OrderOne` needs `HolomorphicLog`. `Kernel` needs `GammaBounds`.

You may NOT wait on another agent. If you need a result another file owns,
restate it in your own file as a `sorry`-ed lemma marked exactly:

```lean
-- FRONTIER: owned by XiLab/HolomorphicLog.lean
theorem frontier_name ... := sorry
```

That is the ONLY permitted use of `sorry`. A `sorry` on a lemma YOU own is a
failure to deliver, not a frontier — say so plainly in your report instead of
hiding it behind the marker.

## Build

```
cd ~/palomar/PalomarTemplate
lake build XiLab.<YourFile>
```

Mathlib is already built (8,275 oleans, toolchain v4.32.0). Do not run
`lake exe cache get`, do not touch `lakefile.toml`, `lake-manifest.json`,
`Challenge.lean`, `Solution.lean`, or any file you do not own.

## Machine constraints — these are real

An unrelated training job (Eris) is running at ~70% CPU and the disk has ~34 GiB
free. Build ONLY your own file. Never run a bare `lake build`. Never create a
second Lean project or a second Mathlib checkout.

## Definition of done

1. `lake build XiLab.<YourFile>` succeeds.
2. Every `sorry` in the file is a FRONTIER as defined above, and your report
   lists them all.
3. Every theorem you own that is NOT a frontier is fully proved.
4. Report honestly: what is proved, what is a frontier, what you tried and
   could not close, and the real remaining work. Do not overstate. An honest
   partial delivery is worth more than a file that looks complete.
