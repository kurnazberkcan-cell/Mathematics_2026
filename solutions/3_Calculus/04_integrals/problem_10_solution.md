### Problem 10. Definite Integral and Checking the Result

Before carrying out the exact calculation, estimate the possible range of values of the integral

$$
\int_0^2\left(x^2+1\right)dx,
$$

using

$$
1\le x^2+1\le5
$$

on $[0,2]$. Only then compute the integral exactly, compare the result with the earlier estimate, and explain what type of computational error such a check can detect.

**Solution.**

**Estimate.** The interval $[0,2]$ has length $2$. If the integrand is between $1$ and $5$, the integral lies between the areas of rectangles of height $1$ and height $5$ over this interval:

$$
1\cdot2\le\int_0^2\left(x^2+1\right)dx\le5\cdot2
$$

$$
2\le\int_0^2\left(x^2+1\right)dx\le10
$$

**Exact calculation.**

$$
\int_0^2\left(x^2+1\right)dx=\left[\frac{x^3}3+x\right]_0^2=\frac83+2=\frac{14}3
$$

**Comparison.** $\frac{14}3\approx4.67$ lies in the interval $[2,10]$, so the result is consistent with the estimate.

**What the check detects.** The check can detect gross errors: a wrong sign, forgetting to subtract the value at the lower limit, a wrong antiderivative that gives a number outside the range, or a large arithmetic slip. It cannot detect small errors that keep the result inside the interval, so it is a necessary but not a sufficient test of correctness.
