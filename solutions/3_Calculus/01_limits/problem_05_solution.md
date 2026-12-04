### Exercise 5. The Classical Limit Leading to the Number $e$

Compute

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

**Solution.**

The limit is the number $e$:

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n=e\approx 2.71828
$$

Values of $a_n=\left(1+\frac1n\right)^n$:

| $n$ | $a_n$ |
|---|---|
| $1$ | $2$ |
| $10$ | $2.59374$ |
| $100$ | $2.70481$ |
| $1000$ | $2.71692$ |
| $10000$ | $2.71815$ |
| $100000$ | $2.71827$ |
| $1000000$ | $2.71828$ |

The values increase and approach $e\approx 2.71828$, which agrees with the value of the limit.

A finite list of values is not a proof. A table shows only how the sequence behaves for the chosen values of $n$. It cannot exclude a different behavior for larger $n$, and it does not show that the sequence stays below a fixed bound. A proof needs an argument covering all $n$, for example showing that the sequence is increasing and bounded above, so it converges.
