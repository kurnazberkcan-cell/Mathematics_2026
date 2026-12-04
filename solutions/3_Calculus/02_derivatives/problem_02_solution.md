### Problem 2. Powers, Roots, and the Domain

For

$$
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

**Solution.**

**1. Powers.**

$$
f(x)=2x^{1/2}-3x^{-2}+x^{3/2}
$$

**2. Domain.** The term $\sqrt{x}$ requires $x\ge0$, the term $\frac{3}{x^2}$ requires $x\neq0$, and the term $x^{3/2}$ requires $x\ge0$. All three conditions hold exactly for $x>0$:

$$
D_f=(0,\infty)
$$

**3. Derivative.** By the power rule:

$$
f'(x)=2\cdot\frac12\,x^{-1/2}-3\cdot(-2)\,x^{-3}+\frac32\,x^{1/2}
$$

$$
f'(x)=x^{-1/2}+6x^{-3}+\frac32\,x^{1/2}=\frac1{\sqrt{x}}+\frac6{x^3}+\frac32\sqrt{x}
$$

**4. Comparison.** The term $\frac1{\sqrt{x}}$ requires $x>0$, and the term $\frac6{x^3}$ requires $x\neq0$. Hence

$$
D_{f'}=(0,\infty)
$$

The two domains coincide. In general the domain of the derivative can only be smaller than or equal to the domain of the function, because $f'(x)$ exists only where $f$ is defined. Here the point $x=0$ is excluded from both, because of the term $-\frac3{x^2}$.
