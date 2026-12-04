### Exercise 1. Dominant Terms in a Sequence

Compute

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

Explain why the highest-degree terms determine the result.

**Solution.**

Divide the numerator and the denominator by $n^2$:

$$
\frac{4n^2-3n+1}{2n^2+5n-7}=\frac{4-\frac3n+\frac1{n^2}}{2+\frac5n-\frac7{n^2}}
$$

Since $\frac1n\to0$ and $\frac1{n^2}\to0$, the numerator tends to $4$ and the denominator tends to $2$:

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}=\frac42=2
$$

For large $n$ the terms $-3n+1$ and $5n-7$ are negligible compared with $4n^2$ and $2n^2$. After dividing by $n^2$, every term except the leading ones tends to $0$, so only the highest-degree terms determine the limit.
