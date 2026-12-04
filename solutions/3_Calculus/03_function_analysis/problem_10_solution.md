### Problem 10. Complete Function Analysis

Perform a complete analysis of

$$
f(x)=\frac{x}{x^2+1}.
$$

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

**Solution.**

**Domain.** $x^2+1>0$ for all $x$, so $D_f=\mathbb{R}$.

**Symmetry.** $f(-x)=-f(x)$, so $f$ is odd and its graph is symmetric about the origin.

**Zeros and sign.** $f(x)=0$ only for $x=0$. The sign of $f$ equals the sign of $x$.

**Limits.**

$$
\lim_{x\to\pm\infty}\frac{x}{x^2+1}=0
$$

so $y=0$ is a horizontal asymptote. There is no vertical asymptote.

**Monotonicity.**

$$
f'(x)=\frac{(x^2+1)-2x^2}{(x^2+1)^2}=\frac{1-x^2}{(x^2+1)^2}
$$

| interval | sign of $f'$ | behavior of $f$ |
|---|---|---|
| $(-\infty,-1)$ | $-$ | decreasing |
| $(-1,1)$ | $+$ | increasing |
| $(1,\infty)$ | $-$ | decreasing |

**Extrema.**

$$
f(-1)=-\frac12 \ \text{(local minimum)}, \qquad f(1)=\frac12 \ \text{(local maximum)}
$$

**Convexity.**

$$
f''(x)=\frac{2x\left(x^2-3\right)}{(x^2+1)^3}
$$

The zeros are $x=0$ and $x=\pm\sqrt3$.

| interval | sign of $f''$ | shape |
|---|---|---|
| $(-\infty,-\sqrt3)$ | $-$ | concave |
| $(-\sqrt3,0)$ | $+$ | convex |
| $(0,\sqrt3)$ | $-$ | concave |
| $(\sqrt3,\infty)$ | $+$ | convex |

The inflection points are $(0,0)$ and $\left(\pm\sqrt3,\pm\frac{\sqrt3}4\right)$.

**Sketch.** [Open the sketch of the function](fa10-xover-x2p1.svg)
