### Problem 8. Two Exponential Functions

For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

**Solution.**

$$
f'(x)=2e^{2x-3}+5^x\ln5
$$

**The factor $2$.** The first term is a composition: the outer function is $e^u$ and the inner function is $u=2x-3$. The chain rule gives $e^{u}\cdot u'$ with $u'=2$, so the derivative of the inner function appears as a factor.

**The factor $\ln5$.** Write $5^x=e^{x\ln5}$. This is again a composition with the inner function $u=x\ln5$ and $u'=\ln5$. Hence

$$
\left(5^x\right)'=e^{x\ln5}\cdot\ln5=5^x\ln5
$$

For $e^x$ we have $\ln e=1$, which is why no extra factor appears in $\left(e^x\right)'=e^x$.
