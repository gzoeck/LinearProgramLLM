# Parallel hardness of approximate LP feasibility

> **Verification status.** The reduction and both conditional hardness claims are unverified.

[Parallel LP and circuit evaluation](robust-lp.tex) · [PDF](robust-lp.pdf) · Theorem on page 1 · Clipping and conditioning on pages 9–10

**The solver may violate the equations and nonnegativity simultaneously.** On a rescaled LP, an additive error of $1/8$ is allowed in every equation and every coordinate, including slack variables. On the original LP, the reduction allows a relative equation error and an additive nonnegativity error, both at accuracy $K^{-16}$.

## Theorem · Two guarantees for Circuit Value

Given a Boolean circuit with assigned inputs, a deterministic logspace reduction constructs a feasible LP with zero objective and $K\ge 100$ variables, polynomial in the circuit size. **Either guarantee below suffices to recover every gate value in deterministic logspace.** Both formulations have integer data of magnitude at most $16K^{11}$, full row rank, spectral condition number at most $\sqrt{17/16}$ and polynomial Renegar condition number.

### Constant absolute error

For the rescaled system $Cz=Kb$, $z\ge 0$, the solver may return any $\widehat z$ satisfying

```math
\widehat z\ge -\tfrac18\mathbf 1,\qquad
\Vert C\widehat z-Kb\Vert_\infty\le\tfrac18.
```

The same absolute bound in $\ell_1$ or $\ell_2$ implies the displayed equation bound. Every feasible $z$ has $\Vert z\Vert_1\le 16K^{12}$, and some feasible $z$ has every coordinate at least $1/8$. Page 12 gives optional padding for solvers that require a radius linear in the number of variables.

### Relative equation error

For the original system $Av=b$, $v\ge 0$, set $A=4K^{10}C$, $R=4K$ and $\varepsilon=K^{-16}$. The solver may return any $\widehat v$ satisfying

```math
\widehat v\ge -\varepsilon\mathbf 1,\qquad
\Vert A\widehat v-b\Vert_1
\le\varepsilon\left(R\sum_{i,j}\vert A_{ij}\vert+\Vert b\Vert_1\right).
```

Every feasible $v$ satisfies $\Vert v\Vert_1\le R$, and some feasible $v$ has every coordinate at least $1/(32K^{11})$. The equation bound matches [Cohen, Lee and Song, Theorem 2.1](https://arxiv.org/pdf/1810.07896#page=3), whose solver also guarantees exact nonnegativity.

## Why clipping works

The rounding argument needs a nonnegative vector with absolute residual at most one in each original equation. Write $x^+$ for the vector obtained by clipping every negative entry of $\widehat x$ to zero.

**Absolute error.** The substitution $z=4K^{11}v$ gives $Cz=Kb$. Each row of $C=[B\quad 4KI]$ has absolute sum at most $5K$ because $\vert B_{ij}\vert\le 1$. Clipping changes each coordinate by at most $1/8$, so

```math
\left\Vert A\frac{z^+}{4K^{11}}-b\right\Vert_\infty
=\frac1K\Vert Cz^+-Kb\Vert_\infty
\le\frac{1+5K}{8K}\le\frac34.
```

**Relative equation error.** Write $H=\sum_{i,j}\vert A_{ij}\vert$. Clipping increases the total residual by at most $\varepsilon H$. Using $H\le16K^{13}$ and $\Vert b\Vert_1\le12K^{11}$ gives

```math
\Vert Av^+-b\Vert_1
\le K^{-16}\left((4K+1)H+\Vert b\Vert_1\right)
\le 64K^{-2}+16K^{-3}+12K^{-5}<1.
```

Clipping preserves comparisons with positive thresholds. The decoder reads the designated gate coordinates directly, comparing them with $2K^{11}$ on the rescaled LP or $1/2$ on the original LP.

## Parallel consequences

For either guarantee, suppose a logspace-uniform family of Boolean circuits of polynomial size and polylogarithmic depth returns binary rational answers. A logarithmic dependence on $1/\varepsilon$ suffices since $\log(1/\varepsilon)=O(\log K)$.

- A deterministic solver on all promised inputs implies **$\mathsf{P}=\mathsf{NC}$**.
- A randomized solver succeeding with probability at least $2/3$ on each promised input implies **$\mathsf{RP}=\mathsf{RNC}$**. A parallel check verifies the recovered computation against its random tape, ruling out false acceptance.

## Prior work

[Dobkin, Lipton and Reiss (1979)](https://doi.org/10.1016/0020-0190%2879%2990152-2) established the $\mathsf{P}$-hardness of exact LP under logspace reductions. [Serna (1991)](https://www.sciencedirect.com/science/article/pii/002001909190194M) studied approximation of an optimal solution or its value. The claim here concerns feasibility alone, even with simultaneous violations of the equations and nonnegativity.

[Repository overview](../README.md)
