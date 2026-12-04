### Problem 11. Derivative from the Definition

Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

**Solution.**

Substituting $f(x)=x^2$:

$$
f'(x)=\lim_{h\to0}\frac{(x+h)^2-x^2}h
$$

Expand the square:

$$
f'(x)=\lim_{h\to0}\frac{x^2+2xh+h^2-x^2}h=\lim_{h\to0}\frac{2xh+h^2}h
$$

For $h\neq0$ we can cancel $h$:

$$
f'(x)=\lim_{h\to0}(2x+h)=2x
$$

**Comparison with the power rule.** The power rule gives $(x^2)'=2x^{1}=2x$, the same result.

**Where the limit is used.** Directly substituting $h=0$ into the difference quotient gives the form $\frac00$. First we simplify for $h\neq0$, which is allowed because the limit as $h\to0$ only involves values of $h$ different from $0$. The limit is used in the last step, when $h\to0$ is applied to the simplified expression $2x+h$.
