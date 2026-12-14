# Linear programming and sparse linear systems

**Project contributors**

[Rasmus Kyng](https://rasmuskyng.com/) · [Maximilian Probst Gutenberg](https://sites.google.com/view/maximilianprobst/) · [Ioannis Dorkofikis](https://algopt.inf.ethz.ch/index.html) · [Aurelio Sulser](https://inf.ethz.ch/utils/search.MjQ3NzQ3.html) · [Gernot Zöcklein](https://gzoeck.github.io/)

> **Development history.** Astra 6.3 obtained each of the four results in this repository in one shot. The only exceptions across both repositories are the primal-dual ℓ₂ IPM and fully dynamic effective resistance, which grew out of a month-long collaboration between human researchers and Astra.

**Sparse linear programming is at least as hard as solving sparse linear equations.** A rational square system with a known bound on some solution reduces to a zero-objective linear program with twice the dimension and twice the nonzeros. Under their respective assumptions, the sparse LP and linear-system algorithms attain the same $\widetilde O(mn)$ dependence on dimension $n$ and sparsity $m$.

**The two sparse linear-system solvers also use only $\widetilde O(n)$ working bits.** They read the matrix on demand. The common bound assumes short read-only input, polynomial conditioning and inverse-polynomial accuracy. The LP papers make separate time guarantees.

## Problems and manuscripts

Each problem folder gives the formal statements, hypotheses and accuracy guarantees claimed in the papers. Here $m=\operatorname{nnz}(A)$, and $\widetilde O$ suppresses polylogarithmic factors.

| Problem | Algorithm and main bound | Manuscript |
| --- | --- | --- |
| [Sparse linear systems](sparse-linear-systems/README.md) | Deterministic reconstruction in $\widetilde O(mn)$ bit operations and $\widetilde O(n)$ working bits | [PDF](sparse-linear-systems/sparse-linear-systems.pdf) · [TeX](sparse-linear-systems/sparse-linear-systems.tex) |
| [Sparse linear systems](sparse-linear-systems/README.md) | Two real shifts in $\widetilde O(mn)$ expected bit operations and $\widetilde O(n)$ working bits | [PDF](sparse-linear-systems/two-real-shifts.pdf) |
| [Sparse linear programming](sparse-linear-programming/README.md) | $\widetilde O(mn)$ expected bit operations for short inputs with polynomially bounded $R,W,1/\varepsilon$ | [PDF](sparse-linear-programming/sparse-lp-bits.pdf) · [TeX](sparse-linear-programming/sparse-lp-bits.tex) |
| [Rectangular linear programming](rectangular-linear-programming/README.md) | $\widetilde O(nd+\mathsf M(d))$ real-arithmetic operations with high probability | [PDF](rectangular-linear-programming/rectangular-lp-full.pdf) · [TeX](rectangular-linear-programming/rectangular-lp-full.tex) |

## Two ways to solve a sparse linear system

Let $A$ be nonsingular of order $n$ with condition number $\kappa=\kappa_2(A)$. Given dyadic $A,b$ and $0<\varepsilon\le1/2$, both algorithms compute $\widehat x$ satisfying

$$
\|A\widehat x-b\|_2\le\varepsilon\|b\|_2 .
$$

Neither requires a bound on $\kappa$ as input. For $O(\log(2n))$-bit read-only entries and $P=1+\lceil\log_2(n\kappa/\varepsilon)\rceil$, the [two theorems](sparse-linear-systems/README.md) give the following bounds.

| Approach | Bit operations | Working bits |
| --- | --- | --- |
| Reconstruct one common denominator | $\widetilde O(mnP)$, deterministic | $\widetilde O(nP)$ |
| Recover the small shift by algebraic conjugation | $O(mnP^2)$, in expectation | $O(nP)$ |

For the second algorithm, round the requested tolerance down to a power of two. Each output is certified. When $\kappa$ and $1/\varepsilon$ are polynomial in $n$, $P=O(\log(2n))$. The matrix can occupy $\widetilde O(m)$ bits in addition to the working memory.

## Linear programming guarantees

Let $\operatorname{OPT}=\min\{c^\top x\mid Ax=b,\ x\ge0\}$. Assume that some optimum $x^\star$ satisfies $\|x^\star\|_\infty\le R$ for a known $R$. Both LP algorithms seek an $x$ satisfying

$$
x\ge0,\qquad \|Ax-b\|_1\le\varepsilon,\qquad
c^\top x\le\operatorname{OPT}+\varepsilon .
$$

**[Sparse LP](sparse-linear-programming/README.md).** For rational data with $A\in\mathbb Q^{n\times n}$ of arbitrary rank, $m\ge1$, $0<\varepsilon\le1$, and known $R,W\ge1$ with $W$ bounding all data magnitudes, the expected bit cost is

$$
\widetilde O(L_{\mathrm{in}}+nm\ell^2),\qquad
\ell=\lceil\log_2(2nRW/\varepsilon)\rceil ,
$$

where $L_{\mathrm{in}}$ is the sparse input length. This gives $\widetilde O(mn)$ for $O(\log(2n))$-bit entries and polynomially bounded $R,W,1/\varepsilon$.

**[Rectangular LP](rectangular-linear-programming/README.md).** For real $A\in\mathbb R^{d\times n}$ of rank $d$, $1\le d<n$ and $0<\varepsilon<1$, the cost is $\widetilde O(nd+\mathsf M(d))$ real-arithmetic operations with high probability. Here $\mathsf M(d)$ is the cost of multiplying two square matrices of order $d$. An attainable multiplication exponent $\omega$ gives $\widetilde O(nd+d^\omega)$.

## Why the sparse LP bound matters

Write an unrestricted solution of $Az=b$ as $z=u-v$ with $u,v\ge0$. The [reduction](sparse-linear-programming/README.md) uses the matrix $[A\;\;-A]$, pads it with $n$ zero rows and minimizes zero. Any LP output with feasibility error at most $\delta$ yields $\|A(u-v)-b\|_1\le\delta$. For $b\ne0$, taking $0<\delta\le\min\{1,\varepsilon\|b\|_2\}$ suffices for the relative residual above because $\|r\|_2\le\|r\|_1$ for every residual $r$. The LP reduction requires a known bound on a solution, and the LP theorem gives no near-linear memory guarantee.
