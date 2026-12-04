### Exercise 13. Fundamental Trigonometric Limit

Using

$$
\lim_{x\to0}\frac{\sin x}{x}=1,
$$

compute

$$
\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

**Solution.**

**First limit.** Multiply and divide by $5$:

$$
\frac{\sin5x}{x}=5\cdot\frac{\sin5x}{5x}
$$

As $x\to0$, also $5x\to0$, so $\frac{\sin5x}{5x}\to1$. Hence

$$
\lim_{x\to0}\frac{\sin5x}{x}=5
$$

**Second limit.** Write

$$
\frac{\sin2x}{\sin3x}=\frac{\sin2x}{2x}\cdot\frac{3x}{\sin3x}\cdot\frac{2x}{3x}
$$

The first factor tends to $1$, the second factor is the reciprocal of $\frac{\sin3x}{3x}$ and also tends to $1$, and the third factor equals $\frac23$ for $x\neq0$. Hence

$$
\lim_{x\to0}\frac{\sin2x}{\sin3x}=1\cdot1\cdot\frac23=\frac23
$$
