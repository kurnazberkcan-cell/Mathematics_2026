### Exercise 6. From a Sequence to a Function: Limit at Infinity

Compute

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

**Solution.**

Divide the numerator and the denominator by $x^2$:

$$
\frac{3x^2-x+1}{5x^2+4x-2}=\frac{3-\frac1x+\frac1{x^2}}{5+\frac4x-\frac2{x^2}}
$$

Since $\frac1x\to0$ and $\frac1{x^2}\to0$ as $x\to\infty$:

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}=\frac35
$$

**Comparison with Exercise 1.** The method is the same: divide by the highest power of the variable, so all lower-order terms tend to $0$, and the result is the ratio of the leading coefficients.

What changes is the variable. The index $n$ takes only the values $1,2,3,\dots$, whereas $x$ is a real number and the value of $f(x)$ must approach the limit along every way of letting $x$ grow, not only along the integers. The algebraic steps and the limit rules are unchanged.
