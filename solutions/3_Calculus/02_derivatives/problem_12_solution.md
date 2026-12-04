### Problem 12. Several Rules at Once

For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

**Solution.**

**Plan.** The whole expression is a product of $u(x)=(x^2+1)^3$ and $v(x)=e^x$, so the product rule applies to the whole expression. The factor $u(x)$ is a composition (a power of $x^2+1$), so the chain rule applies to it.

**Derivative of the factors.** By the chain rule:

$$
u'(x)=3(x^2+1)^2\cdot2x=6x(x^2+1)^2
$$

and $v'(x)=e^x$.

**Product rule.**

$$
f'(x)=6x(x^2+1)^2e^x+(x^2+1)^3e^x
$$

**Factoring out common factors.** The common factor is $(x^2+1)^2e^x$:

$$
f'(x)=(x^2+1)^2e^x\left[6x+(x^2+1)\right]
$$

$$
f'(x)=(x^2+1)^2e^x\left(x^2+6x+1\right)
$$
