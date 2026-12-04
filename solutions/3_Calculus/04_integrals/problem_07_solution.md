### Problem 7. Integration by Parts as Reversing the Product Rule

Compute

$$
\int xe^x\,dx.
$$

First write the product differentiation rule and, on that basis, explain the meaning of the integration-by-parts formula. Verify the result by differentiation.

**Solution.**

**Product rule.**

$$
(uv)'=u'v+uv'
$$

Integrating both sides gives $uv=\int u'v\,dx+\int uv'\,dx$, and solving for the second integral:

$$
\int uv'\,dx=uv-\int u'v\,dx
$$

This is the integration-by-parts formula. It replaces the integral of one product by the integral of another product, which should be simpler.

**Computation.** Choose

$$
u=x, \quad v'=e^x \qquad\Longrightarrow\qquad u'=1, \quad v=e^x
$$

Then

$$
\int xe^x\,dx=xe^x-\int e^x\,dx=xe^x-e^x+C=(x-1)e^x+C
$$

**Verification.**

$$
\left((x-1)e^x\right)'=e^x+(x-1)e^x=xe^x
$$
