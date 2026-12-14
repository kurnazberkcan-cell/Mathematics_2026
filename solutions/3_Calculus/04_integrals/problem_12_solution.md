### Problem 12. Symmetry, Sign, and Absolute Value

Compare

$$
\int_{-2}^{2}x\,dx
$$

and

$$
\int_{-2}^{2}|x|\,dx.
$$

Before calculating, predict the results from symmetry and a sketch, then carry out the calculation and explain the difference.

**Solution.**

**Prediction.** The function $y=x$ is odd, so its graph is symmetric about the origin. The triangle below the axis on $[-2,0]$ and the triangle above the axis on $[0,2]$ are congruent, and the integral counts them with opposite signs, so the first integral should be $0$.

The function $y=|x|$ is even and nonnegative. The two triangles lie above the axis and are congruent, each with legs $2$ and $2$, so the second integral should be twice the area of one triangle, that is $2\cdot2=4$.

**Calculation.**

$$
\int_{-2}^{2}x\,dx=\left[\frac{x^2}2\right]_{-2}^{2}=2-2=0
$$

$$
\int_{-2}^{2}|x|\,dx=2\int_0^2x\,dx=2\left[\frac{x^2}2\right]_0^2=2\cdot2=4
$$

**Explanation of the difference.** For an odd function the contributions from the left and from the right cancel, because the part below the axis is counted negatively. For $|x|$ the absolute value reflects the part below the axis to above it, so the two contributions have the same sign and add up.

**Sketch.** [Open the sketches of y = x and y = |x|]files/int12-symmetry.svg
