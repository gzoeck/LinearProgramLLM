# Parallel hardness of high-accuracy LP feasibility

> **Verification status.** Both the deterministic and randomized hardness claims for high-accuracy LP feasibility are unverified.

[Parallel LP and circuit evaluation](robust-lp.tex) · [PDF](robust-lp.pdf) · Theorem and equation (1) on page 1

**An $\mathsf{NC}$ solver would imply $\mathsf{P}=\mathsf{NC}$. An $\mathsf{RNC}$ solver would imply $\mathsf{RP}=\mathsf{RNC}$.** The manuscript claims both implications even for feasible, well-conditioned linear programs with zero objective.

## Theorem · Approximate feasibility

Consider a feasible system $Av=b$, $v\ge 0$, with $A\in\mathbb{Z}^{r\times K}$ and $b\in\mathbb{Z}^r$. Assume that

- every entry of $A$ and $b$ has magnitude at most $16K^{11}$,
- $A$ has full row rank and $\kappa_2(A)\le\sqrt{2}$,
- every feasible $v$ satisfies $\Vert v\Vert_1\le R=4K$, and
- some feasible $v$ satisfies $v_j\ge 1/(32K^{11})$ for every $j$.

The solver must return a vector $\widehat{v}$ satisfying

```math
\widehat{v}\ge 0,\qquad
\Vert A\widehat{v}-b\Vert_1
\le K^{-16}(R\sum_{i,j}\vert A_{ij}\vert+\Vert b\Vert_1).
```

Here **high accuracy** bounds the sum of the absolute errors in the equality constraints. Nonnegativity holds exactly, including for slack variables. This is the feasibility guarantee of [Cohen, Lee and Song, Theorem 2.1](https://arxiv.org/pdf/1810.07896#page=3) with $\delta=K^{-16}$.

Suppose a logspace-uniform family of Boolean circuits of polynomial size and polylogarithmic depth solves this problem. A deterministic solver that succeeds on every promised input implies $\mathsf{P}=\mathsf{NC}$. A randomized solver that succeeds with probability at least $2/3$ on each promised input implies $\mathsf{RP}=\mathsf{RNC}$ with one-sided error.

## Why the feasibility error matters

[Dobkin, Lipton and Reiss (1979)](https://doi.org/10.1016/0020-0190%2879%2990152-2) established the $\mathsf{P}$-hardness of exact LP under logspace reductions. [Serna (1991)](https://www.sciencedirect.com/science/article/pii/002001909190194M) studied approximation of an optimal solution or its value. The claimed advance here is that the solver may violate the equations within the stated tolerance, even when the objective is identically zero.

The reduction encodes Boolean circuit evaluation in the LP. Rounding designated coordinates at $1/2$ recovers every gate value from any permitted output. For a randomized computation, a parallel check verifies the recovered computation against its random tape, ruling out false acceptance.

[Repository overview](../README.md)
