### Problem 7. A Trigonometric Composition

For

$$
f(x)=\sin(x^2+1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

**Solution.**

The outer function is $g(u)=\sin u$ with $g'(u)=\cos u$. The inner function is $u(x)=x^2+1$ with $u'(x)=2x$.

By the chain rule:

$$
f'(x)=\cos\left(x^2+1\right)\cdot2x=2x\cos\left(x^2+1\right)
$$

At $x=0$:

$$
f'(0)=2\cdot0\cdot\cos1=0
$$

So $f'(0)$ is neither positive nor negative: it equals zero, and the tangent line to the graph at $x=0$ is horizontal.
