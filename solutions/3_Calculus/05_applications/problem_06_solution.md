### Problem 6. Average Value of a Function

Compute the average value of the function

$$
f(x)=x^2
$$

on the interval $[0,3]$.

Find a point $c\in[0,3]$ for which $f(c)$ is equal to this average value, and interpret the result geometrically.

**Solution.**

**Average value.**

$$
f_{\mathrm{avg}}=\frac1{3-0}\int_0^3x^2\,dx=\frac13\left[\frac{x^3}3\right]_0^3=\frac13\cdot9=3
$$

**The point $c$.** We need $f(c)=c^2=3$, so $c=\sqrt3\approx1.73$ (the other root $-\sqrt3$ is not in $[0,3]$).

**Geometric interpretation.** The area under the graph of $f$ over $[0,3]$ is $\int_0^3x^2\,dx=9$. A rectangle with base $3$ and height $3$ has the same area $9$. So the average value is the height of the rectangle that has the same area as the region under the graph. The horizontal line $y=3$ crosses the graph at $x=\sqrt3$: the part of the graph above the line, to the right of $\sqrt3$, balances the part below it.
