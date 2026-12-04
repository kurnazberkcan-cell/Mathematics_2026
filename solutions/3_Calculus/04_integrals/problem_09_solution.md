### Problem 9. Definite Integral and Geometric Area

Compute

$$
\int_{-1}^{2}x\,dx.
$$

Then separately compute the areas of the parts of the graph below and above the $x$-axis and explain the difference between the definite integral and geometric area.

**Solution.**

**Definite integral.**

$$
\int_{-1}^{2}x\,dx=\left[\frac{x^2}2\right]_{-1}^{2}=\frac42-\frac12=\frac32
$$

**Areas of the parts.** The graph of $y=x$ is below the $x$-axis for $-1\le x<0$ and above it for $0<x\le2$. Both parts are right triangles.

Part below the axis, with legs $1$ and $1$:

$$
A_{-}=\frac12\cdot1\cdot1=\frac12
$$

Part above the axis, with legs $2$ and $2$:

$$
A_{+}=\frac12\cdot2\cdot2=2
$$

**Difference between integral and area.** The definite integral counts the part below the axis with a negative sign:

$$
\int_{-1}^{2}x\,dx=A_{+}-A_{-}=2-\frac12=\frac32
$$

The geometric area counts both parts as positive:

$$
A=A_{+}+A_{-}=2+\frac12=\frac52
$$

The integral measures signed accumulation, while the area is always nonnegative.

**Sketch.** [Open the sketch of the signed areas](int09-signed-area.svg)
