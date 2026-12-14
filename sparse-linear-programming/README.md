# Sparse linear programming

> **Verification status.** The claimed guarantees for the sparse LP algorithm are unverified.

[Bit complexity of sparse linear programming](sparse-lp-bits.tex) · [PDF](sparse-lp-bits.pdf) · Proposed theorem on page 1

> **We can solve sparse linear programs in essentially the same time as [sparse linear systems](../sparse-linear-systems/README.md).** Under the short-input assumptions below, the LP algorithm uses $\widetilde{O}(mn)$ expected bit operations.

The algorithm builds on the long-step interior-point method of Rasmus Kyng, Shunhua Jiang and Gernot Zöcklein in [*Solving Linear Programs in Truly Matrix Multiplication Time*](https://github.com/sigact-stoc/stoc2027/releases/download/papers-2/1532.pdf), [STOC 2027 submission 1532](https://sigact-stoc.github.io/stoc2027/#:~:text=Solving%20Linear%20Programs%20in%20Truly%20Matrix%20Multiplication%20Time).

## Theorem · High-accuracy solution with rational data

Let $A\in\mathbb{Q}^{n\times n}$, $b,c\in\mathbb{Q}^n$, and let $m=\mathrm{nnz}(A)\ge1$. Suppose

```math
\mathrm{OPT}=\min\lbrace c^\top x\mid Ax=b,\thinspace x\ge0\rbrace
```

is attained at some $x^\star$ with $\Vert x^\star\Vert_\infty\le R$. Assume known bounds $R,W\ge1$, where $W$ bounds the absolute values of all entries of $A,b,c$. No rank or condition-number assumption on $A$ is required.

For every $0 < \varepsilon\le1$, a randomized algorithm returns $x$ satisfying

```math
x\ge0,\qquad \Vert Ax-b\Vert_1\le\varepsilon,\qquad
c^\top x\le\mathrm{OPT}+\varepsilon.
```

Let $L_{\mathrm{in}}$ be the sparse binary input length and $\ell=\lceil\log_2(2nRW/\varepsilon)\rceil$. The expected bit cost, including random bits, is

```math
\widetilde{O}(L_{\mathrm{in}}+nm\ell^2),
```

where the suppressed factors are powers of $\log(2n)$ and $\log(2+\ell+L_{\mathrm{in}})$. Every returned solution satisfies the stated inequalities. For $O(\log n)$-bit entries and polynomially bounded $R,W,1/\varepsilon$, the bound is $\widetilde{O}(n\thinspace\mathrm{nnz}(A))$.

## Bit complexity of the LP algorithm

The algorithm runs on a random-access machine and charges for random bits and integer arithmetic at the precision used.

Each trial uses four exact linear solves to prepare inverse queries and at most one further solve to recover a candidate. The systems have a sparse part and a structured Toeplitz perturbation. For system dimension $h=O(\min\lbrace n,m\rbrace)$, each solve and the remaining work per trial cost $\widetilde{O}((m+h)h\ell)$ bit operations in expectation. The draft uses $O(\ell)$ rounds with a constant expected number of trials per round.

[Repository overview](../README.md)
