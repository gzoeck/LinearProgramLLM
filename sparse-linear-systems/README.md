# Sparse linear systems in near-linear working memory

**Both manuscripts recover $\widetilde O(mn)$ bit complexity using only $\widetilde O(n)$ working bits** for short read-only inputs with polynomial conditioning and inverse-polynomial accuracy. The first time bound is deterministic. The second holds in expectation, and every answer is certified.

## Problem and common guarantee

Let $A\in\mathbb R^{n\times n}$ be nonsingular with $m=\operatorname{nnz}(A)$, let $b\in\mathbb R^n$, and write $\kappa=\|A\|_2\|A^{-1}\|_2$. The entries of $A,b$ are dyadics. Given $0<\varepsilon\le1/2$, compute $\widehat x$ such that

$$
\|A\widehat x-b\|_2\le\varepsilon\|b\|_2.
$$

Both algorithms return zero for $b=0$. Neither requires an estimate of $\kappa$. The error criterion is a relative residual. Working space excludes the read-only input.

## Theorem 1 · Deterministic reconstruction

[Sparse linear systems in near-linear space](sparse-linear-systems.pdf) · [TeX](sparse-linear-systems.tex) · Theorem on page 1 and space analysis in Section 5

Suppose the matrix is given as an indexed sparse list. For each entry $u2^e$ of $A,b$, assume that the signed significand $u$ and exponent $e$ together occupy at most $B$ bits. Set

$$
\rho=1+\lceil\log_2(1/\varepsilon)\rceil+
\lceil\log_2(n+1)\rceil+\lceil\log_2\kappa\rceil .
$$

A deterministic algorithm returns a dyadic $\widehat x$ satisfying the common guarantee. Counting arithmetic and addressing, it uses

$$
\begin{aligned}
\text{bit operations} &\quad \widetilde O(mB+mn\rho),\\
\text{total bits, including input and output} &\quad \widetilde O(mB+n\rho).
\end{aligned}
$$

For short read-only inputs, in particular $B=O(\log(2n))$, the algorithm can round entries on each scan and use **$\widetilde O(n\rho)$ working bits**. It reconstructs a single common denominator and streams the digits needed for the output.

## Theorem 2 · Two real shifts

[A sparse solver using two real shifts](two-real-shifts.pdf) · Claim on page 1 and cost analysis on page 4

Assume that each significand and exponent occupies $O(\log(2n))$ bits. Let $\varepsilon=2^{-E}$ for an integer $E\ge1$, and set

$$
P=1+\left\lceil\log_2(n\kappa/\varepsilon)\right\rceil .
$$

A randomized algorithm returns a certified $\widehat x$ satisfying the common guarantee in **$O(mnP^2)$ expected bit operations and $O(nP)$ working bits**. Randomness affects the number of attempts. The algorithm solves a heavily shifted system and uses algebraic conjugation to recover the solution for a small shift. It reads and rounds each matrix entry on access.

## Corollary · Short inputs

Suppose the read-only entries have $O(\log(2n))$ bits and $\kappa,1/\varepsilon\le (2n)^{O(1)}$. For the second theorem take $E=\lceil\log_2(1/\varepsilon)\rceil$, so $2^{-E}\le\varepsilon$ and $2^{-E}>\varepsilon/2$. Then $\rho,P=O(\log(2n))$. With the time bound understood in expectation for the second method, both achieve

$$
\boxed{\widetilde O(mn)\ \text{bit operations}
\quad\text{and}\quad \widetilde O(n)\ \text{working bits}.}
$$

The read-only matrix itself may occupy $\widetilde O(m)$ bits. The working-space guarantee concerns the extra memory used to solve the system.

[Reduction to sparse linear programming](../sparse-linear-programming/README.md) · [Repository overview](../README.md)
