### Exercise 7. Limit at a Point and Canceling a Factor

Compute

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

**Solution.**

Substituting $x=3$ gives $\frac00$, so factor the numerator:

$$
x^2-4x+3=(x-1)(x-3)
$$

For $x\neq3$:

$$
\frac{x^2-4x+3}{x-3}=\frac{(x-1)(x-3)}{x-3}=x-1
$$

Therefore

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}=\lim_{x\to3}(x-1)=2
$$

The limit describes the behavior of the function for $x$ close to $3$ but different from $3$. The function is not even defined at $x=3$, and yet the limit exists. The value at the point itself plays no role in the definition of the limit.
