### Problem 6. When Does a Logarithm Appear from an Integral?

Compute

$$
\int\frac{2x}{x^2+5}\,dx.
$$

Identify the denominator as a candidate for substitution, compare the numerator with its derivative, and explain the source of the logarithm in the result.

**Solution.**

**Choice of $u$.** The denominator is a candidate:

$$
u=x^2+5, \qquad du=2x\,dx
$$

The numerator $2x$ is exactly the derivative of the denominator.

**Computation.**

$$
\int\frac{2x}{x^2+5}\,dx=\int\frac{du}{u}=\ln|u|+C=\ln\left(x^2+5\right)+C
$$

Since $x^2+5>0$ for all $x$, the absolute value is not needed.

**Verification.**

$$
\left(\ln\left(x^2+5\right)\right)'=\frac{2x}{x^2+5}
$$

**Source of the logarithm.** The structure is "derivative of the denominator over the denominator", which reduces to $\int\frac{du}u$. The function $\frac1u$ is the one power function that cannot be integrated with the power rule (the rule would need division by $0$), and its antiderivative is the logarithm.
