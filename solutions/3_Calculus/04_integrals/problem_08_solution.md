### Problem 8. Choosing the Factors in Integration by Parts

Compute

$$
\int x\cos x\,dx.
$$

Before calculating, justify why it is convenient to differentiate $x$ and integrate $\cos x$, rather than the other way around.

**Solution.**

**Choice of factors.** Let $u=x$ and $v'=\cos x$. Then $u'=1$ and $v=\sin x$. Differentiating $x$ gives the constant $1$, which makes the new integral simpler, and $\cos x$ has the simple antiderivative $\sin x$.

**The other way around.** With $u=\cos x$ and $v'=x$ we would get $v=\frac{x^2}2$ and

$$
\int x\cos x\,dx=\frac{x^2}2\cos x+\int\frac{x^2}2\sin x\,dx
$$

The new integral contains $x^2$, which is more complicated than the original one. The choice of factors must make the power of $x$ decrease.

**Computation.**

$$
\int x\cos x\,dx=x\sin x-\int\sin x\,dx=x\sin x+\cos x+C
$$

**Verification.**

$$
\left(x\sin x+\cos x\right)'=\sin x+x\cos x-\sin x=x\cos x
$$
