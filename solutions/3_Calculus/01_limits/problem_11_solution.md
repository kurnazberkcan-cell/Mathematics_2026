### Exercise 11. An n-th Root

Compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

**Solution.**

The term $5^n$ dominates, because $2^n$ is negligible compared with $5^n$ for large $n$. Factor it out:

$$
\sqrt[n]{5^n+2^n}=\sqrt[n]{5^n\left(1+\left(\frac25\right)^n\right)}=5\sqrt[n]{1+\left(\frac25\right)^n}
$$

Since $\left(\frac25\right)^n\to0$, we have

$$
1\le 1+\left(\frac25\right)^n\le 2
$$

for all $n$, so

$$
1\le\sqrt[n]{1+\left(\frac25\right)^n}\le\sqrt[n]{2}
$$

Because $\sqrt[n]{2}\to1$, the squeeze theorem gives $\sqrt[n]{1+\left(\frac25\right)^n}\to1$. Therefore

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}=5
$$

In a quotient of polynomials the dominant terms are found by comparing powers of $n$, and we divide by a power of $n$. Here the dominant term is an exponential, and the whole expression is raised to the power $\frac1n$, so we factor out the dominant exponential and use the fact that $\sqrt[n]{c}\to1$ for a constant $c>0$.
