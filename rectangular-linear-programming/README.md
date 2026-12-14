# Rectangular linear programming

[High-accuracy rectangular linear programming](rectangular-lp-full.tex) · [PDF](rectangular-lp-full.pdf) · Opening theorem and Section 12

## Theorem · Real-arithmetic complexity

Let $A\in\mathbb R^{d\times n}$ have rank $d$, with $1\le d<n$, and let $b\in\mathbb R^d$, $c\in\mathbb R^n$. Assume that

$$
\operatorname{OPT}=\min\{c^\top x\mid Ax=b,\ x\ge0\}
$$

is attained at some $x^\star$ with $\|x^\star\|_\infty\le R$. Given $R$ and $0<\varepsilon<1$, a randomized algorithm returns, with high probability, a vector $x$ satisfying

$$
x\ge0,\qquad \|Ax-b\|_1\le\varepsilon,\qquad
c^\top x\le\operatorname{OPT}+\varepsilon .
$$

The running time is $\widetilde O(nd+\mathsf M(d))$ in the real-arithmetic model, where $\mathsf M(d)$ is the time for square matrix multiplication of order $d$, with comparable inversion and factorization costs. The suppressed factors are polylogarithmic in the dimensions, magnitude bounds, inverse accuracy and inverse failure probability.

For an attainable multiplication exponent $\omega$, this is $\widetilde O(nd+d^\omega)$. If $\omega$ denotes the infimum of attainable exponents, the multiplication term is $d^{\omega+o(1)}$.

**Exact equality under an interior promise.** Given $r,K_A>0$ such that $\sigma_{\min}(A)\ge K_A^{-1}$ and some feasible point lies in $[r,R]^n$, the algorithm can additionally enforce $Ax=b$ exactly, with logarithmic dependence on $K_A$ and $1/r$.

[Repository overview](../README.md)
