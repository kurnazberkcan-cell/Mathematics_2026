### Problem 5. An Exponential Function with a Maximum

Analyze the monotonicity and extrema of

$$
f(x)=xe^{-x}.
$$

Also examine the behavior as $x\to\infty$ and explain how the limit affects the shape of the graph on the right-hand side.

**Solution.**

By the product rule:

$$
f'(x)=e^{-x}-xe^{-x}=e^{-x}(1-x)
$$

Since $e^{-x}>0$, the sign of $f'$ is the sign of $1-x$.

| interval | sign of $f'$ | behavior of $f$ |
|---|---|---|
| $(-\infty,1)$ | $+$ | increasing |
| $(1,\infty)$ | $-$ | decreasing |

The function has a maximum at $x=1$:

$$
f(1)=e^{-1}=\frac1e
$$

**Behavior at infinity.** For $x\to\infty$:

$$
\lim_{x\to\infty}xe^{-x}=\lim_{x\to\infty}\frac{x}{e^x}=0
$$

because the exponential function grows faster than any linear function. For $x\to-\infty$ both factors behave so that $f(x)\to-\infty$.

**Effect on the graph.** On the right-hand side the function is positive and decreasing for $x>1$, and its values tend to $0$. Hence the graph gets arbitrarily close to the $x$-axis but never reaches it, and $y=0$ is a horizontal asymptote. The function has a single zero, $x=0$.
