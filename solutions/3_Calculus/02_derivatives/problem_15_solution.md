### Problem 15. The Difference Quotient as a Check of the Derivative

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

**Solution.**

Choose $f(x)=x^2-3x+1$ from Problem 10 and $x_0=2$. We have $f(2)=-1$ and $f'(x)=2x-3$, so

$$
f'(2)=1
$$

Difference quotient:

$$
\frac{f(2+h)-f(2)}h=\frac{(2+h)^2-3(2+h)+1+1}h
$$

Expanding the numerator:

$$
\frac{4+4h+h^2-6-3h+2}h=\frac{h+h^2}h=1+h
$$

Values:

| $h$ | difference quotient |
|---|---|
| $1$ | $2$ |
| $0.1$ | $1.1$ |
| $0.01$ | $1.01$ |

**Comparison with $f'(2)=1$.** The difference between the quotient and $f'(2)$ is exactly $h$. As $h$ decreases from $1$ to $0.1$ to $0.01$, the values $2$, $1.1$, $1.01$ approach $1$, which agrees with the exact value of the derivative.

**Consistency with the definition.** The derivative is defined as the limit of the difference quotient as $h\to0$. Values approaching a single number as $h$ decreases are what we expect if this limit exists, so the table is consistent with the definition.

**Why a few computations are not a proof.** The table shows the behavior only for three chosen values of $h$. It does not show what happens for other values of $h$, and it does not exclude a different behavior closer to $0$. A limit argument is needed, for example the algebraic simplification above, which shows that the quotient equals $1+h$ for every $h\neq0$, and therefore

$$
\lim_{h\to0}(1+h)=1
$$
