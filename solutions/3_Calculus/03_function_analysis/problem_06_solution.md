### Problem 6. A Logarithmic Function

Analyze the domain, zero, and monotonicity of

$$
f(x)=\ln x-x+1.
$$

Explain why the analysis must begin with the domain.

**Solution.**

**Domain.** The logarithm requires $x>0$:

$$
D_f=(0,\infty)
$$

**Derivative.**

$$
f'(x)=\frac1x-1=\frac{1-x}{x}
$$

On the domain $x>0$, so the sign of $f'$ is the sign of $1-x$.

| interval | sign of $f'$ | behavior of $f$ |
|---|---|---|
| $(0,1)$ | $+$ | increasing |
| $(1,\infty)$ | $-$ | decreasing |

**Zero and extremum.** At $x=1$:

$$
f(1)=\ln1-1+1=0
$$

The function has a maximum at $x=1$ with value $0$. Hence $f(x)\le0$ for all $x>0$, and $x=1$ is the only zero.

**Limits at the ends.** $f(x)\to-\infty$ as $x\to0^+$ and as $x\to\infty$.

**Why start with the domain.** The expression $\frac{1-x}{x}$ looks meaningful for negative $x$ as well, but $f$ itself is not defined there. Sign analysis of $f'$ is meaningful only on the domain of $f$, so the intervals have to be chosen after the domain is known. The domain also tells us that the point $x=0$ is not part of the graph and that its neighborhood must be examined through a limit.
