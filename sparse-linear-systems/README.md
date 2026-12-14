# Sparse linear systems in near-linear working memory

> **Verification status.** The results claimed for both approaches to sparse linear systems are unverified.

**We can solve sparse linear systems in $\widetilde{O}(mn)$ time using $\widetilde{O}(n)$ working bits.** Here $n$ is the dimension and $m$ is the number of nonzeros. For short read-only inputs, polynomial conditioning and inverse-polynomial accuracy, two different approaches achieve this bound. Reconstruction is deterministic, and the method of two real shifts achieves the time bound in expectation. The bit-complexity guarantee is stronger than a unit-cost exact arithmetic bound because it accounts for operand lengths.

## Problem

Let $A\in\mathbb{R}^{n\times n}$ be nonsingular with $m=\mathrm{nnz}(A)$ nonzeros and condition number $\kappa=\Vert A\Vert_2\Vert A^{-1}\Vert_2$. The entries of $A$ and $b\in\mathbb{R}^n$ are dyadic. Given $0 < \varepsilon\le 1/2$, compute a dyadic vector $\widehat{x}$ satisfying

```math
\Vert A\widehat{x}-b\Vert_2\le\varepsilon\Vert b\Vert_2.
```

Both algorithms return zero for $b=0$. Neither requires an estimate of $\kappa$.

## Theorem · Two approaches to the same problem

Suppose $A$ is given as an indexed sparse list and the read-only input entries have $O(\log(2n))$-bit significands and exponents. Set

```math
P=1+\lceil\log_2(n\kappa/\varepsilon)\rceil.
```

Both approaches achieve the stated residual guarantee with the following bounds. Working space excludes the read-only input.

| Approach | Bit operations | Working bits |
| --- | --- | --- |
| Deterministic reconstruction | $\widetilde{O}(mnP)$ | $\widetilde{O}(nP)$ |
| Two real shifts | $O(mnP^2)$ in expectation | $O(nP)$ |

When $\kappa,1/\varepsilon\le (2n)^{O(1)}$, we have $P=O(\log(2n))$. Both approaches then use $\widetilde{O}(mn)$ bit operations and $\widetilde{O}(n)$ working bits, with the time bound in expectation for the second approach.

**Comparison with Kelner.** For the same short inputs and residual guarantee, [Kelner, Theorem 1.1](https://arxiv.org/pdf/2609.38101#page=3) gives a deterministic algorithm using $\widetilde{O}(mnP)$ bit operations and $\widetilde{O}(m+n^2P)$ bits of total storage. The [space analysis in Section 3.1](https://arxiv.org/pdf/2609.38101#page=10) accounts for the quadratic term by storing $O(n)$ lifting vectors of $O(nP)$ bits each. Thus even with read-only input, the earlier implementation has a $\widetilde{O}(n^2)$ workspace bound when $P=O(\log n)$. Both approaches here retain the $\widetilde{O}(mn)$ time bound in that regime and reduce the workspace bound to $\widetilde{O}(n)$ bits.

### Approach 1 · Deterministic reconstruction

[Sparse linear systems in near-linear space](sparse-linear-systems.pdf) · [TeX](sparse-linear-systems.tex) · Theorem on page 1 and space analysis in Section 5

The algorithm reconstructs a single common denominator and streams the digits needed for the output. On short read-only inputs, it rounds entries on each scan.

More generally, let $B$ bound the combined bit length of the signed significand and exponent of each input entry. Set

```math
\rho=1+\lceil\log_2(1/\varepsilon)\rceil+
\lceil\log_2(n+1)\rceil+\lceil\log_2\kappa\rceil.
```

Including arithmetic and addressing, the deterministic algorithm uses $\widetilde{O}(mB+mn\rho)$ bit operations and $\widetilde{O}(mB+n\rho)$ total bits, including input and output. Since $\rho=\Theta(P)$, the working space for short inputs is $\widetilde{O}(nP)$ bits.

### Approach 2 · Two real shifts

[A sparse solver using two real shifts](two-real-shifts.pdf) · Claim on page 1 and cost analysis on page 4

The algorithm solves a system with a large diagonal shift and uses algebraic conjugation to recover the solution for a small shift. It reads and rounds each matrix entry on access. Every output is certified. Randomness affects the number of attempts.

The manuscript takes a tolerance $2^{-E}$ for an integer $E\ge 1$. Choosing $E=\lceil\log_2(1/\varepsilon)\rceil$ gives $\varepsilon/2 < 2^{-E}\le\varepsilon$ and preserves the bounds in the table.

[Repository overview](../README.md)
