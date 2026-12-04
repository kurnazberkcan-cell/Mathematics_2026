### Problem 14. A Piecewise-Defined Function

Let

$$
f(x)=
\begin{cases}
x+1, & -1\le x<1, \\
2, & 1\le x\le3.
\end{cases}
$$

Sketch the graph, decide where to split the integral, compute

$$
\int_{-1}^{3}f(x)\,dx
$$

and verify the result geometrically.

**Solution.**

**Graph.** On $[-1,1)$ the graph is the segment of the line $y=x+1$ from $(-1,0)$ to $(1,2)$. On $[1,3]$ it is the horizontal segment $y=2$. At $x=1$ the left-hand limit is $1+1=2$ and $f(1)=2$, so the graph has no jump.

**Where to split.** The formula changes at $x=1$, so the integral is split there:

$$
\int_{-1}^{3}f(x)\,dx=\int_{-1}^{1}(x+1)\,dx+\int_{1}^{3}2\,dx
$$

**Computation.**

$$
\int_{-1}^{1}(x+1)\,dx=\left[\frac{x^2}2+x\right]_{-1}^{1}=\frac32-\left(-\frac12\right)=2
$$

$$
\int_{1}^{3}2\,dx=\left[2x\right]_1^3=4
$$

Hence

$$
\int_{-1}^{3}f(x)\,dx=2+4=6
$$

**Geometric verification.** The region over $[-1,1]$ is a right triangle with base $2$ and height $2$, with area $\frac12\cdot2\cdot2=2$. The region over $[1,3]$ is a rectangle with width $2$ and height $2$, with area $4$. The total area is $2+4=6$, which agrees with the computation.

**Sketch.** [Open the sketch of the piecewise function](int14-piecewise.svg)
