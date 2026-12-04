### Problem 9. A Logarithm and the Chain Rule

For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

**Solution.**

The outer function is $\ln u$ with derivative $\frac1u$, and the inner function is $u=x^2+1$ with $u'=2x$. By the chain rule:

$$
f'(x)=\frac1{x^2+1}\cdot2x=\frac{2x}{x^2+1}
$$

The denominator $x^2+1$ is positive for all real $x$, so the sign of $f'(x)$ is the sign of $x$:

- for $x<0$: $f'(x)<0$,
- for $x=0$: $f'(0)=0$,
- for $x>0$: $f'(x)>0$.

**Behavior around zero.** The function decreases for $x<0$, has a horizontal tangent at $x=0$, and increases for $x>0$. Hence $x=0$ is a local minimum, with $f(0)=\ln1=0$. Since $x^2+1\ge1$, we have $f(x)\ge0$ for all $x$, so this is the smallest value of the function. The function is even, so its graph is symmetric about the $y$-axis.
