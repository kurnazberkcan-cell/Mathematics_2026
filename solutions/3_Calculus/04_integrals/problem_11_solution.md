### Problem 11. Choose the Method First

For each integral, first write which method you choose and how you recognize it, and then compute:

1. $\int\sin(3x)\,dx$,
2. $\int x\ln x\,dx$,
3. $\int\frac{x}{\sqrt{x^2+1}}\,dx$.

**Solution.**

**Integral 1.**

*Method:* substitution. The integrand is an outer function $\sin$ of a linear inner function $3x$, whose derivative is the constant $3$. Let $u=3x$, so $du=3\,dx$ and $dx=\frac13\,du$:

$$
\int\sin(3x)\,dx=\frac13\int\sin u\,du=-\frac13\cos u+C=-\frac13\cos(3x)+C
$$

Verification:

$$
\left(-\frac13\cos(3x)\right)'=\frac13\cdot3\sin(3x)=\sin(3x)
$$

**Integral 2.**

*Method:* integration by parts. The integrand is a product of a power of $x$ and a logarithm. The logarithm has a simple derivative but no elementary antiderivative that can be written directly, so we differentiate $\ln x$ and integrate $x$. Let $u=\ln x$ and $v'=x$, so $u'=\frac1x$ and $v=\frac{x^2}2$ (for $x>0$):

$$
\int x\ln x\,dx=\frac{x^2}2\ln x-\int\frac1x\cdot\frac{x^2}2\,dx=\frac{x^2}2\ln x-\frac{x^2}4+C
$$

Verification:

$$
\left(\frac{x^2}2\ln x-\frac{x^2}4\right)'=x\ln x+\frac x2-\frac x2=x\ln x
$$

**Integral 3.**

*Method:* substitution. The expression under the root is $x^2+1$ with derivative $2x$, and the factor $x$ in the numerator is that derivative up to a constant. Let $u=x^2+1$, so $x\,dx=\frac12\,du$:

$$
\int\frac{x}{\sqrt{x^2+1}}\,dx=\frac12\int u^{-1/2}\,du=\frac12\cdot2u^{1/2}+C=\sqrt{x^2+1}+C
$$

Verification:

$$
\left(\sqrt{x^2+1}\right)'=\frac{2x}{2\sqrt{x^2+1}}=\frac{x}{\sqrt{x^2+1}}
$$
