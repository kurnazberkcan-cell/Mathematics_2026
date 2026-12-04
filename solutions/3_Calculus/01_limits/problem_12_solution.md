### Exercise 12. Exponential Function Limit

Compute

$$
\lim_{x\to0}(1+3x)^{1/x}.
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

**Solution.**

Rewrite the exponent so that it matches the pattern $(1+u)^{1/u}$ with $u=3x$:

$$
(1+3x)^{1/x}=\left((1+3x)^{\frac1{3x}}\right)^3
$$

As $x\to0$, we have $u=3x\to0$, and the classical limit gives

$$
\lim_{u\to0}(1+u)^{1/u}=e
$$

This is the same limit as in Exercise 5, written for a continuous variable: substituting $u=\frac1n$ turns $\left(1+\frac1n\right)^n$ into $(1+u)^{1/u}$. Therefore

$$
\lim_{x\to0}(1+3x)^{1/x}=e^3
$$
