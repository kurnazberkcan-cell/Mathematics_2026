### Problem 14. Reconstructing Information from the Derivative

It is known that

$$
f'(x)=(x-1)(x+2).
$$

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

$$
g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x
$$

verify that $g'(x)=(x-1)(x+2)$, and compare the specific graph with the earlier qualitative sketch.

**Solution.**

**Sign of $f'$.** The derivative is a quadratic with positive leading coefficient and zeros at $x=-2$ and $x=1$, so it is positive outside the zeros and negative between them.

| interval | test point | $f'$ | behavior of $f$ |
|---|---|---|---|
| $(-\infty,-2)$ | $x=-3$ | $(-4)(-1)=4>0$ | increasing |
| $(-2,1)$ | $x=0$ | $(-1)(2)=-2<0$ | decreasing |
| $(1,\infty)$ | $x=2$ | $(1)(4)=4>0$ | increasing |

**Extrema.** The derivative changes sign from $+$ to $-$ at $x=-2$ and from $-$ to $+$ at $x=1$. Hence $f$ has a local maximum at $x=-2$ and a local minimum at $x=1$.

**Qualitative sketch.** The graph rises up to $x=-2$, falls between $x=-2$ and $x=1$, and rises again after $x=1$, like a cubic with positive leading coefficient. The derivative determines $f$ only up to an additive constant, so any vertical shift of the curve fits the same information.

**Verification for $g$.**

$$
g'(x)=x^2+x-2=(x-1)(x+2)
$$

**Comparison.** The function $g$ has the required derivative, so it is one particular function of the family described by $f'$. Its extreme values are

$$
g(-2)=-\frac83+2+4=\frac{10}3 \ \text{(local maximum)}, \qquad g(1)=\frac13+\frac12-2=-\frac76 \ \text{(local minimum)}
$$

The specific graph has exactly the shape of the qualitative sketch: it increases, has a maximum at $x=-2$, decreases to a minimum at $x=1$, and increases again. Every other function with the same derivative has the same shape and differs only by a vertical shift.

**Sketch.** [Open the qualitative sketch and the graph of g](fa14-derivative.svg)
