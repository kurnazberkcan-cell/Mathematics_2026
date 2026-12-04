### Exercise 9. One-Sided Limits and an Asymptote

Analyze the left-hand and right-hand limits of

$$
f(x)=\frac1{x-2}
$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

**Solution.**

**Left-hand limit.** For $x<2$ close to $2$, the denominator $x-2$ is a small negative number, so $f(x)$ is a large negative number:

$$
\lim_{x\to2^-}\frac1{x-2}=-\infty
$$

**Right-hand limit.** For $x>2$ close to $2$, the denominator is a small positive number, so $f(x)$ is a large positive number:

$$
\lim_{x\to2^+}\frac1{x-2}=+\infty
$$

The one-sided limits are different (and neither is finite), so the two-sided limit

$$
\lim_{x\to2}\frac1{x-2}
$$

does not exist.

The line $x=2$ is a vertical asymptote. The graph consists of two branches: the left branch goes down without bound as $x\to2^-$ and the right branch goes up without bound as $x\to2^+$.

**Sketch.**

![Graph of f of x equals 1 over x minus 2 with the vertical asymptote x equals 2](ex09-asymptote.svg)
