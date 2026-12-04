### Problem 4. A Quotient and Domain Control

For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

**Solution.**

**Domain.** The denominator must be nonzero:

$$
D_f=\{x\in\mathbb{R}: x\neq1\}
$$

**Derivative.** By the quotient rule with $u=x^2+1$ and $v=x-1$:

$$
f'(x)=\frac{u'v-uv'}{v^2}=\frac{2x(x-1)-(x^2+1)\cdot1}{(x-1)^2}
$$

Expanding the numerator:

$$
f'(x)=\frac{2x^2-2x-x^2-1}{(x-1)^2}=\frac{x^2-2x-1}{(x-1)^2}
$$

The numerator has roots $x=1\pm\sqrt2$, neither of which equals $1$, so there is no common factor to cancel.

**Check.** Polynomial division gives

$$
f(x)=x+1+\frac2{x-1}
$$

and then

$$
f'(x)=1-\frac2{(x-1)^2}=\frac{(x-1)^2-2}{(x-1)^2}=\frac{x^2-2x-1}{(x-1)^2}
$$

**The restriction $x\neq1$.** The function is not defined at $x=1$ (the graph has a vertical asymptote there), so it has no derivative at this point. The simplified formula for $f'$ also has the denominator $(x-1)^2$, which vanishes at $x=1$. The domain of the derivative must therefore still exclude $x=1$.
