### Problem 2. A Parabola from the Perspective of the Derivative

For $f(x)=x^2-4x+1$, find the minimum using the derivative. Compare the result with the vertex form and explain why both approaches lead to the same point.

**Solution.**

**Using the derivative.**

$$
f'(x)=2x-4
$$

Setting $f'(x)=0$ gives $x=2$. The derivative is negative for $x<2$ and positive for $x>2$, so $f$ has a minimum at $x=2$:

$$
f(2)=4-8+1=-3
$$

The minimum point is $(2,-3)$.

**Using the vertex form.** Completing the square:

$$
f(x)=(x-2)^2-3
$$

The square $(x-2)^2$ is nonnegative and equals $0$ only for $x=2$, so the smallest value is $-3$, attained at $x=2$. The vertex is $(2,-3)$.

**Why the results agree.** Differentiating the vertex form gives

$$
f'(x)=2(x-2)
$$

which is zero exactly at the vertex $x=2$. The horizontal tangent line of a parabola is at its vertex, and the vertex form shows the same point algebraically: the term $(x-2)^2$ has its lowest value there.
