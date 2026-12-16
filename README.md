# Linear programming and sparse linear systems

> **All linear programming and sparse linear systems results are unverified, without exception.** This includes both approaches to sparse linear systems, the sparse and rectangular LP algorithms, and the hardness result for high-accuracy LP feasibility.

**Project contributors**

[Rasmus Kyng](https://rasmuskyng.com/) · [Gernot Zöcklein](https://gzoeck.github.io/)

> **Development history.** Astra 6.3 developed each algorithm in one shot.

**We can solve [sparse linear systems](sparse-linear-systems/README.md) in $\widetilde{O}(mn)$ time using $\widetilde{O}(n)$ working bits.** This bit-complexity bound is stronger than a unit-cost exact arithmetic bound because it accounts for operand lengths.

[Kelner, Theorem 1.1](https://arxiv.org/pdf/2609.38101#page=3) already gives $\widetilde{O}(mn)$ bit operations under the assumptions below. The two approaches here reduce the [workspace bound for the lifting algorithm](https://arxiv.org/pdf/2609.38101#page=10) from $\widetilde{O}(n^2)$ to $\widetilde{O}(n)$ bits, excluding the read-only input.

**We can solve [sparse linear programs](sparse-linear-programming/README.md) in essentially the same time**, with $\widetilde{O}(mn)$ expected bit operations under the LP assumptions. The LP algorithm builds on [STOC 2027 submission 1532](https://sigact-stoc.github.io/stoc2027/#:~:text=Solving%20Linear%20Programs%20in%20Truly%20Matrix%20Multiplication%20Time) by Rasmus Kyng, Shunhua Jiang and Gernot Zöcklein.

Here $n$ is the dimension and $m=\mathrm{nnz}(A)$. The two approaches to sparse linear systems assume a nonsingular matrix, short read-only dyadic inputs, polynomial conditioning and inverse-polynomial relative residual tolerance. The sparse LP theorem allows arbitrary rank and requires no condition-number bound.

## Problems and manuscripts

| Problem | Main result | Manuscripts |
| --- | --- | --- |
| [Sparse linear systems](sparse-linear-systems/README.md) | Two approaches achieve $\widetilde{O}(mn)$ bit operations and $\widetilde{O}(n)$ working bits. Reconstruction is deterministic. The time bound for two real shifts holds in expectation. | [Reconstruction PDF](sparse-linear-systems/sparse-linear-systems.pdf) · [TeX](sparse-linear-systems/sparse-linear-systems.tex) · [Two real shifts PDF](sparse-linear-systems/two-real-shifts.pdf) |
| [Sparse linear programming](sparse-linear-programming/README.md) | $\widetilde{O}(mn)$ expected bit operations for short inputs with polynomially bounded $R,W,1/\varepsilon$ | [PDF](sparse-linear-programming/sparse-lp-bits.pdf) · [TeX](sparse-linear-programming/sparse-lp-bits.tex) |
| [Rectangular linear programming](rectangular-linear-programming/README.md) | $\widetilde{O}(nd+d^{\omega})$ real-arithmetic operations with high probability | [PDF](rectangular-linear-programming/rectangular-lp-full.pdf) · [TeX](rectangular-linear-programming/rectangular-lp-full.tex) |
| [Parallel hardness of high-accuracy LP feasibility](high-accuracy-lp-hardness/README.md) | An $\mathsf{NC}$ solver would imply $\mathsf{P}=\mathsf{NC}$. An $\mathsf{RNC}$ solver would imply $\mathsf{RP}=\mathsf{RNC}$. | [PDF](high-accuracy-lp-hardness/robust-lp.pdf) · [TeX](high-accuracy-lp-hardness/robust-lp.tex) |

The [shared problem statement](sparse-linear-systems/README.md) compares both approaches and gives their dependence on conditioning and accuracy. Throughout, $\widetilde{O}$ suppresses polylogarithmic factors.

## Guarantees for the two LP algorithms

Let $\mathrm{OPT}=\min\lbrace c^\top x\mid Ax=b,\thinspace x\ge0\rbrace$. Assume that some optimum $x^\star$ satisfies $\Vert x^\star\Vert_\infty\le R$ for a known $R$. Both LP algorithms seek an $x$ satisfying

```math
x\ge0,\qquad \Vert Ax-b\Vert_1\le\varepsilon,\qquad
c^\top x\le\mathrm{OPT}+\varepsilon.
```

**[Sparse LP](sparse-linear-programming/README.md).** For rational data with $A\in\mathbb{Q}^{n\times n}$ of arbitrary rank, $m\ge1$, $0 < \varepsilon\le1$, and known $R,W\ge1$ with $W$ bounding all data magnitudes, the expected bit cost is

```math
\widetilde{O}(L_{\mathrm{in}}+nm\ell^2),\qquad
\ell=\lceil\log_2(2nRW/\varepsilon)\rceil,
```

where $L_{\mathrm{in}}$ is the sparse input length. This gives $\widetilde{O}(mn)$ for $O(\log(2n))$-bit entries and polynomially bounded $R,W,1/\varepsilon$.

**[Rectangular LP](rectangular-linear-programming/README.md).** For real $A\in\mathbb{R}^{d\times n}$ of rank $d$, $1\le d < n$ and $0 < \varepsilon < 1$, the algorithm uses $\widetilde{O}(nd+d^{\omega})$ real-arithmetic operations with high probability, where $\omega$ is any attainable matrix multiplication exponent.

## Parallel hardness of high-accuracy LP feasibility

[Dobkin, Lipton and Reiss (1979)](https://doi.org/10.1016/0020-0190%2879%2990152-2) established the $\mathsf{P}$-hardness of exact linear programming under logspace reductions. The [new manuscript](high-accuracy-lp-hardness/README.md) claims that **approximate feasibility alone** suffices for the same parallel hardness, even on well-conditioned, feasible instances with zero objective.

For a system $Av=b$, $v\ge 0$ with $K$ variables, **high accuracy** means that the solver returns a nonnegative vector whose total absolute error across the equations satisfies

```math
\widehat{v}\ge 0,\qquad
\Vert A\widehat{v}-b\Vert_1
\le K^{-16}(R\sum_{i,j}\vert A_{ij}\vert+\Vert b\Vert_1).
```

Here $R=4K$ bounds the $\ell_1$ norm of every feasible vector. Under the [input promises](high-accuracy-lp-hardness/README.md), a deterministic $\mathsf{NC}$ solver would imply $\mathsf{P}=\mathsf{NC}$, and a randomized $\mathsf{RNC}$ solver succeeding with probability at least $2/3$ on each input would imply $\mathsf{RP}=\mathsf{RNC}$.

## Open problems & failed prompts

We spent at least two hours prompting Astra 6.3 on the following problem. It did not find a solution.

**Sparse linear programming.** Can we solve an $m$-sparse linear program using both $\widetilde{O}(mn)$ work and $\widetilde{O}(n+m)$ working memory?

The [sparse LP manuscript](sparse-linear-programming/README.md) claims $\widetilde{O}(mn)$ expected bit operations under its short-input assumptions. It leaves the working memory bound open.
