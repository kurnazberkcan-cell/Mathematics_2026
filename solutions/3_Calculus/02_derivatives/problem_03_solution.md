### Problem 3. The Product Rule: Why Is It Needed?

For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea $f'(x)=(2x)e^x$ and explain which term is missing.

**Solution.**

Let $u(x)=x^2+1$ and $v(x)=e^x$. Then $u'(x)=2x$ and $v'(x)=e^x$. By the product rule:

$$
f'(x)=u'(x)\,v(x)+u(x)\,v'(x)=2x\,e^x+(x^2+1)\,e^x
$$

Factoring out $e^x$:

$$
f'(x)=e^x\left(x^2+2x+1\right)=e^x(x+1)^2
$$

**The incorrect idea.** The expression $(2x)e^x$ takes only the first term of the product rule, $u'v$. This corresponds to differentiating only the first factor and leaving the second unchanged. The missing term is

$$
u\,v'=(x^2+1)\,e^x
$$

which accounts for the change of the second factor. The derivative of a product is not the product of the derivatives, and both factors contribute to the change of $f$.
