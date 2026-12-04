### Problem 1. A Cubic Polynomial

Analyze the monotonicity and extrema of

$$
f(x)=x^3-3x^2+2.
$$

Sketch the graph based on the results and mark the critical points.

**Solution.**

The function is a polynomial, so its domain is $\mathbb{R}$. The derivative is

$$
f'(x)=3x^2-6x=3x(x-2)
$$

The critical points are the zeros of $f'$: $x=0$ and $x=2$.

**Sign of $f'$.**

| interval | sign of $f'$ | behavior of $f$ |
|---|---|---|
| $(-\infty,0)$ | $+$ | increasing |
| $(0,2)$ | $-$ | decreasing |
| $(2,\infty)$ | $+$ | increasing |

**Extrema.** The derivative changes sign from $+$ to $-$ at $x=0$ and from $-$ to $+$ at $x=2$:

$$
f(0)=2 \ \text{(local maximum)}, \qquad f(2)=8-12+2=-2 \ \text{(local minimum)}
$$

**Additional information for the sketch.** $f(x)\to-\infty$ as $x\to-\infty$ and $f(x)\to+\infty$ as $x\to\infty$. Since $f(1)=0$, the point $(1,0)$ lies on the graph. The second derivative $f''(x)=6x-6$ changes sign at $x=1$, so $(1,0)$ is an inflection point.

**Sketch.** [Open the sketch of the cubic](fa01-cubic.svg)
