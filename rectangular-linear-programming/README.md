# Rectangular linear programming

> **Verification status.** The claimed guarantees for the rectangular LP algorithm are unverified.

[High-accuracy rectangular linear programming](rectangular-lp-full.tex) · [PDF](rectangular-lp-full.pdf) · Opening theorem and Section 12

## Theorem · Real-arithmetic complexity

Let $A\in\mathbb{R}^{d\times n}$ have rank $d$, with $1\le d < n$, and let $b\in\mathbb{R}^d$, $c\in\mathbb{R}^n$. Assume that

```math
\mathrm{OPT}=\min\lbrace c^\top x\mid Ax=b,\thinspace x\ge0\rbrace
```

is attained at some $x^\star$ with $\Vert x^\star\Vert_\infty\le R$. Given $R$ and $0 < \varepsilon < 1$, a randomized algorithm returns, with high probability, a vector $x$ satisfying

```math
x\ge0,\qquad \Vert Ax-b\Vert_1\le\varepsilon,\qquad
c^\top x\le\mathrm{OPT}+\varepsilon.
```

The running time is $\widetilde{O}(nd+d^{\omega})$ in the real-arithmetic model, where $\omega$ is any attainable matrix multiplication exponent. Inversion and factorization have comparable costs. The suppressed factors are polylogarithmic in the dimensions, magnitude bounds, inverse accuracy and inverse failure probability.

**Exact equality under an interior promise.** Given $r,K_A > 0$ such that $\sigma_{\min}(A)\ge K_A^{-1}$ and some feasible point lies in $\lbrack r,R\rbrack^n$, the algorithm can additionally enforce $Ax=b$ exactly, with logarithmic dependence on $K_A$ and $1/r$.

[Repository overview](../README.md)
