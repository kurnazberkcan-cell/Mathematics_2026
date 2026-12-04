### Problem 4. Area Between Curves

Find the area of the region bounded by the graphs

$$
y=x
$$

and

$$
y=x^2.
$$

First find the intersection points and justify which function is greater on the relevant interval.

**Solution.**

**Intersection points.** Setting $x=x^2$:

$$
x^2-x=0 \quad\Longrightarrow\quad x(x-1)=0
$$

The curves intersect at $x=0$ and $x=1$, that is at $(0,0)$ and $(1,1)$.

**Which function is greater.** On $(0,1)$ take the test point $x=\frac12$: $x=\frac12$ and $x^2=\frac14$. So $x>x^2$ on the whole interval (the sign of $x-x^2=x(1-x)$ is positive for $0<x<1$), and the line is the upper curve.

**Area.**

$$
A=\int_0^1\left(x-x^2\right)dx=\left[\frac{x^2}2-\frac{x^3}3\right]_0^1=\frac12-\frac13=\frac16
$$

**Sketch.** [Open the sketch of the region](app04-region.svg)
