### Exercise 4. Powers and Oscillation

Analyze

$$
\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

**Solution.**

**Sequence $\left(\frac23\right)^n$.** This is a geometric sequence with ratio $q=\frac23$, and $0<q<1$. It decreases and tends to $0$:

$$
\lim_{n\to\infty}\left(\frac23\right)^n=0
$$

**Sequence $\left(\frac32\right)^n$.** This is a geometric sequence with ratio $q=\frac32>1$. It increases without bound:

$$
\lim_{n\to\infty}\left(\frac32\right)^n=+\infty
$$

It diverges to $+\infty$.

**Sequence $(-1)^n$.** The terms alternate $-1,1,-1,1,\dots$. The subsequence of even terms is constantly $1$ and the subsequence of odd terms is constantly $-1$. These subsequences have different limits, so the limit does not exist. The sequence is bounded but oscillates.

**Sequence $\frac{(-1)^n}{n}$.** The terms alternate in sign, but

$$
-\frac1n\le\frac{(-1)^n}{n}\le\frac1n
$$

Both bounds tend to $0$, so by the squeeze theorem

$$
\lim_{n\to\infty}\frac{(-1)^n}{n}=0
$$

This shows that oscillation does not always rule out convergence: the sign alternates, but the size of the terms shrinks to $0$.
