# Sparse linear programming

[Bit complexity of sparse linear programming](sparse-lp-bits.tex) · [PDF](sparse-lp-bits.pdf) · Proposed theorem on page 1

> **Sparse linear programming is at least as hard as solving sparse linear equations.** The reduction below preserves the absolute residual tolerance and doubles dimension and sparsity. The draft claims $\widetilde O(nm)$ expected bit operations for the LP under the short-input assumptions below.

## Theorem · High-accuracy solution with rational data

Let $A\in\mathbb Q^{n\times n}$, $b,c\in\mathbb Q^n$, and let $m=\operatorname{nnz}(A)\ge1$. Suppose

$$
\operatorname{OPT}=\min\{c^\top x\mid Ax=b,\ x\ge0\}
$$

is attained at some $x^\star$ with $\|x^\star\|_\infty\le R$. Assume known bounds $R,W\ge1$, where $W$ bounds the absolute values of all entries of $A,b,c$. No rank or condition-number assumption on $A$ is required.

For every $0<\varepsilon\le1$, a randomized algorithm returns $x$ satisfying

$$
x\ge0,\qquad \|Ax-b\|_1\le\varepsilon,\qquad
c^\top x\le\operatorname{OPT}+\varepsilon .
$$

Let $L_{\mathrm{in}}$ be the sparse binary input length and $\ell=\lceil\log_2(2nRW/\varepsilon)\rceil$. The expected bit cost, including random bits, is

$$
\widetilde O\!\left(L_{\mathrm{in}}+nm\ell^2\right),
$$

where the suppressed factors are powers of $\log(2n)$ and $\log(2+\ell+L_{\mathrm{in}})$. Every returned solution satisfies the stated inequalities. For $O(\log n)$-bit entries and polynomially bounded $R,W,1/\varepsilon$, the bound is $\widetilde O(n\,\operatorname{nnz}(A))$.

## Corollary · Sparse linear equations reduce to sparse LPs

Suppose $Az=b$ has a solution $z^\star$ with $\|z^\star\|_\infty\le R$, where the coordinates of $z$ are unrestricted in sign. Write $z=u-v$ with $u,v\ge0$ and consider the zero-objective LP

$$
\min 0 \quad\text{subject to}\quad
\begin{pmatrix} A & -A \\ 0 & 0 \end{pmatrix}
\begin{pmatrix} u \\ v \end{pmatrix}
=\begin{pmatrix} b \\ 0 \end{pmatrix},
\qquad u,v\ge0 .
$$

The zero rows keep the matrix square. Its dimension is $2n$ and it has exactly $2m$ nonzeros. The positive and negative parts of $z^\star$ give an optimum with infinity norm at most $R$. Any output satisfying the theorem therefore yields $z=u-v$ with $\|Az-b\|_1\le\varepsilon$.

For $b\ne0$, taking the LP tolerance $0<\delta\le\min\{1,\varepsilon\|b\|_2\}$ gives $\|Az-b\|_2\le\|Az-b\|_1\le\varepsilon\|b\|_2$. For $b=0$ take $z=0$. The LP reduction requires a supplied solution bound $R$ and its cost depends on the tolerance $\delta$.

## Bit complexity of the LP algorithm

The draft cites Kelner’s linear-system bound of $\widetilde O(nm\log(\kappa/\varepsilon))$ bit operations, where $\kappa$ denotes the condition number. For polynomially bounded $\kappa$ and $1/\varepsilon$, this gives $\widetilde O(nm)$. The sparse LP theorem achieves the same dependence on $n$ and $m$ under its own input and accuracy assumptions, without a condition-number bound on $A$.

The [two sparse linear-system solvers](../sparse-linear-systems/README.md) also achieve this time dependence using only $\widetilde O(n)$ working bits for short read-only inputs with polynomial conditioning and inverse-polynomial accuracy. The sparse LP theorem gives a time bound only.

Each trial uses four exact linear solves to prepare inverse queries and at most one further solve to recover a candidate. The systems have a sparse part and a structured Toeplitz perturbation. For system dimension $h=O(\min\{n,m\})$, each solve and the remaining work per trial cost $\widetilde O((m+h)h\ell)$ bit operations in expectation. The draft uses $O(\ell)$ rounds with a constant expected number of trials per round.

[Repository overview](../README.md)
