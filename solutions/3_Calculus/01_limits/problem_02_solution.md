### Exercise 2. Different Growth Rates

Compute

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

**Solution.**

**First limit.** Divide by $n^2$:

$$
\frac{3n+1}{n^2+4}=\frac{\frac3n+\frac1{n^2}}{1+\frac4{n^2}}\to\frac01=0
$$

**Second limit.** Divide by $n^2$:

$$
\frac{2n^3-n}{5n^2+1}=\frac{2n-\frac1n}{5+\frac1{n^2}}
$$

The numerator tends to $+\infty$ and the denominator tends to $5$, so

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}=+\infty
$$

The limit does not exist as a finite number.

**General observation.** Let the numerator have degree $p$ and the denominator have degree $q$.

- If $p<q$, the limit is $0$.
- If $p=q$, the limit is the ratio of the leading coefficients (as in Exercise 1).
- If $p>q$, the sequence is unbounded and diverges to $+\infty$ or $-\infty$, depending on the signs of the leading coefficients.
