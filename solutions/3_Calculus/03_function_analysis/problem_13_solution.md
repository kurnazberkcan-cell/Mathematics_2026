### Problem 13. A Logarithm and an Asymptote

Perform a complete analysis of

$$
f(x)=\frac{\ln x}{x},\qquad x>0.
$$

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

**Solution.**

**Domain.** $D_f=(0,\infty)$.

**Zero and sign.** $f(x)=0$ when $\ln x=0$, so $x=1$. For $0<x<1$ we have $f<0$, and for $x>1$ we have $f>0$.

**Derivative.**

$$
f'(x)=\frac{\frac1x\cdot x-\ln x}{x^2}=\frac{1-\ln x}{x^2}
$$

The denominator is positive, so the sign of $f'$ is the sign of $1-\ln x$.

| interval | sign of $f'$ | behavior of $f$ |
|---|---|---|
| $(0,e)$ | $+$ | increasing |
| $(e,\infty)$ | $-$ | decreasing |

**Maximum.** At $x=e$:

$$
f(e)=\frac1e
$$

is the maximum value of the function.

**Behavior at the ends of the domain.** As $x\to0^+$, $\ln x\to-\infty$ and $\frac1x\to+\infty$, so

$$
\lim_{x\to0^+}\frac{\ln x}{x}=-\infty
$$

and $x=0$ is a vertical asymptote. As $x\to\infty$, the denominator grows faster than the logarithm:

$$
\lim_{x\to\infty}\frac{\ln x}{x}=0
$$

and $y=0$ is a horizontal asymptote, approached from above.

**Convexity (additional).**

$$
f''(x)=\frac{2\ln x-3}{x^3}
$$

so there is an inflection point at $x=e^{3/2}$.

**Information necessary for a correct sketch.** The sketch needs the domain ($x>0$ only, so nothing to the left of the $y$-axis), the vertical asymptote at $x=0$ with $f\to-\infty$, the zero at $x=1$, the maximum $\left(e,\frac1e\right)$, the monotonicity on both sides of it, and the horizontal asymptote $y=0$ at infinity. Without the limits, the graph could be drawn as reaching the $y$-axis or the $x$-axis, which it does not.

**Sketch.** [Open the sketch of the function](fa13-lnx-over-x.svg)
