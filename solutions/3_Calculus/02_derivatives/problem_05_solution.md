### Problem 5. The Chain Rule as Working Through Layers

For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

**Solution.**

The inner function and the outer function are

$$
u(x)=3x^2-2x+1, \qquad g(u)=u^5
$$

so that $f(x)=g(u(x))$. Their derivatives are

$$
u'(x)=6x-2, \qquad g'(u)=5u^4
$$

By the chain rule, $f'(x)=g'(u(x))\cdot u'(x)$:

$$
f'(x)=5\left(3x^2-2x+1\right)^4\cdot(6x-2)
$$

$$
f'(x)=10(3x-1)\left(3x^2-2x+1\right)^4
$$

**The additional factor.** The factor $6x-2$ is the derivative of the inner function. The outer power $u^5$ is differentiated with respect to $u$, but $u$ itself changes with $x$ at the rate $u'(x)$. The chain rule multiplies the rate of change of the outer function by the rate of change of the inner function.
