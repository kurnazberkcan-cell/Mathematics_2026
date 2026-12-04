### Exercise 10. Continuity of a Piecewise Function

Find $a$ so that

$$
f(x)=
\begin{cases}
ax+1, & x<2, \\
x^2-1, & x\ge2
\end{cases}
$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

**Solution.**

Left-hand limit:

$$
\lim_{x\to2^-}f(x)=\lim_{x\to2^-}(ax+1)=2a+1
$$

Right-hand limit:

$$
\lim_{x\to2^+}f(x)=\lim_{x\to2^+}(x^2-1)=3
$$

Function value:

$$
f(2)=2^2-1=3
$$

The function is continuous at $x=2$ exactly when the left-hand limit, the right-hand limit, and $f(2)$ are equal:

$$
2a+1=3
$$

Hence $a=1$.

Check: for $a=1$ all three quantities equal $3$.
