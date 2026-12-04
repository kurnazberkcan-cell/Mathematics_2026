### Exercise 8. A Square Root in a Function Limit

Compute

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

**Solution.**

Substituting $x=4$ gives $\frac00$. Multiply the numerator and the denominator by the conjugate $\sqrt{x}+2$:

$$
\frac{\sqrt{x}-2}{x-4}=\frac{\left(\sqrt{x}-2\right)\left(\sqrt{x}+2\right)}{(x-4)\left(\sqrt{x}+2\right)}=\frac{x-4}{(x-4)\left(\sqrt{x}+2\right)}
$$

For $x\neq4$:

$$
\frac{\sqrt{x}-2}{x-4}=\frac{1}{\sqrt{x}+2}
$$

Therefore

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}=\frac{1}{\sqrt4+2}=\frac14
$$

**Comparison with Exercise 3.** In both exercises the conjugate expression turns a difference of square roots into a difference of squares, which removes the square root from the troublesome part. In Exercise 3 this removes the form $\infty-\infty$, here it removes the form $\frac00$ by creating a common factor $x-4$ that can be canceled.
