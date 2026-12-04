### Problem 8. The Second Derivative

For

$$
f(x)=x^4-4x^2
$$

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

**Solution.**

The function is even, since $f(-x)=f(x)$. Zeros: $f(x)=x^2(x^2-4)=0$ gives $x=0$ and $x=\pm2$.

**First derivative.**

$$
f'(x)=4x^3-8x=4x\left(x^2-2\right)
$$

The critical points are $x=0$ and $x=\pm\sqrt2$.

| interval | test point | $f'$ | behavior of $f$ |
|---|---|---|---|
| $(-\infty,-\sqrt2)$ | $x=-2$ | $-16<0$ | decreasing |
| $(-\sqrt2,0)$ | $x=-1$ | $4>0$ | increasing |
| $(0,\sqrt2)$ | $x=1$ | $-4<0$ | decreasing |
| $(\sqrt2,\infty)$ | $x=2$ | $16>0$ | increasing |

**Local extrema.**

$$
f(\pm\sqrt2)=4-8=-4 \ \text{(local minima)}, \qquad f(0)=0 \ \text{(local maximum)}
$$

**Second derivative.**

$$
f''(x)=12x^2-8=4\left(3x^2-2\right)
$$

It vanishes at $x=\pm\sqrt{\frac23}=\pm\frac{\sqrt6}3$.

| interval | sign of $f''$ | shape |
|---|---|---|
| $\left(-\infty,-\frac{\sqrt6}3\right)$ | $+$ | convex |
| $\left(-\frac{\sqrt6}3,\frac{\sqrt6}3\right)$ | $-$ | concave |
| $\left(\frac{\sqrt6}3,\infty\right)$ | $+$ | convex |

**Inflection points.** The second derivative changes sign at $x=\pm\frac{\sqrt6}3$, and

$$
f\left(\pm\frac{\sqrt6}3\right)=\frac23\left(\frac23-4\right)=-\frac{20}9
$$

so the inflection points are $\left(\pm\frac{\sqrt6}3,-\frac{20}9\right)$.

**Sketch.** [Open the sketch of the quartic](fa08-quartic.svg)
