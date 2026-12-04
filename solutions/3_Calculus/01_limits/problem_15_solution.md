### Exercise 15. Observation Versus Proof

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

**Solution.**

**Sequence.** Take $a_n=\left(1+\frac1n\right)^n$ from Exercise 5.

| $n$ | $a_n$ |
|---|---|
| $1$ | $2$ |
| $10$ | $2.59374$ |
| $100$ | $2.70481$ |
| $1000$ | $2.71692$ |
| $10000$ | $2.71815$ |
| $100000$ | $2.71827$ |

**Function.** Take $f(x)=\frac{x^2-4x+3}{x-3}$ from Exercise 7, with the limit point $x=3$.

| $x$ (from the left) | $f(x)$ | $x$ (from the right) | $f(x)$ |
|---|---|---|---|
| $2.9$ | $1.9$ | $3.1$ | $2.1$ |
| $2.99$ | $1.99$ | $3.01$ | $2.01$ |
| $2.999$ | $1.999$ | $3.001$ | $2.001$ |

**Sketches.**

![Sketches of the sequence approaching e and of the function with a hole at x equals 3](ex15-observation.svg)

**Comparison with the analytical result.** The table for the sequence suggests that $a_n$ approaches $e\approx2.71828$, and the analytical result is $\lim_{n\to\infty}a_n=e$. The table for the function suggests that $f(x)$ approaches $2$ from both sides, and the analytical result from Exercise 7 is

$$
\lim_{x\to3}f(x)=2
$$

The observation and the analytical results agree.

**Why observation is not a proof.** A finite number of calculations checks only the chosen values. It cannot exclude a different behavior for larger $n$ or for arguments between the tested points. For example, two functions can agree at every point of a table and still have different limits. A sketch can hide features that are too small to see, such as a very narrow oscillation. Also, values that look like they approach a number do not show that the limit exists. A proof must cover all $n$ or all $x$ close to the limit point, for example by algebraic transformation and limit rules, or by the squeeze theorem.
