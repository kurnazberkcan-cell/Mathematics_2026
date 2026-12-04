### Problem 13. An Integral Depending on the Upper Limit

Let

$$
F(x)=\int_0^x\left(t^2+1\right)dt.
$$

Determine $F(x)$, compute $F'(x)$, and compare the result with the integrand. Explain in your own words why the height of the function describes the local rate of increase of the accumulated area.

**Solution.**

**Computing $F(x)$.**

$$
F(x)=\left[\frac{t^3}3+t\right]_0^x=\frac{x^3}3+x
$$

**Derivative.**

$$
F'(x)=x^2+1
$$

**Comparison.** The derivative equals the integrand evaluated at the upper limit: $F'(x)=f(x)$ with $f(t)=t^2+1$. Differentiation reverses the integration.

**Explanation.** When the upper limit moves from $x$ to $x+h$, the accumulated area increases by the area of a thin strip:

$$
F(x+h)-F(x)=\int_x^{x+h}f(t)\,dt\approx f(x)\cdot h
$$

since for small $h$ the height of the function is almost constant on the strip. Dividing by $h$ gives $\frac{F(x+h)-F(x)}h\approx f(x)$. The taller the function at $x$, the faster the area grows as the limit moves to the right, so the height $f(x)$ is the rate of increase of the accumulated area.
