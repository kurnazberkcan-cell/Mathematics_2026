### Exercise 3. A Square Root and Removing an Indeterminate Form

Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

**Solution.**

Both $\sqrt{n^2+5n}$ and $n$ tend to $+\infty$, so the expression has the form $\infty-\infty$. Multiply and divide by the conjugate:

$$
\sqrt{n^2+5n}-n=\frac{\left(\sqrt{n^2+5n}-n\right)\left(\sqrt{n^2+5n}+n\right)}{\sqrt{n^2+5n}+n}
$$

$$
=\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n}=\frac{5n}{\sqrt{n^2+5n}+n}
$$

Divide the numerator and the denominator by $n$:

$$
\frac{5n}{\sqrt{n^2+5n}+n}=\frac{5}{\sqrt{1+\frac5n}+1}
$$

Since $\frac5n\to0$:

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)=\frac{5}{1+1}=\frac52
$$

The conjugate turns the difference into a quotient using $(a-b)(a+b)=a^2-b^2$. The two large terms $n^2$ cancel exactly, and the remaining expression has a finite limit.
