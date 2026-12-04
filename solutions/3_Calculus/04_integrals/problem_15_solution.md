### Problem 15. Recovering a Function from Its Derivative and a Condition

The function $F$ satisfies

$$
F'(x)=2xe^{x^2}
$$

and

$$
F(0)=3.
$$

1. Recognize the method needed to find the function $F$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $F(0)=3$ to determine the correct constant.
4. Verify the final result by differentiation and substitution of $x=0$.

**Solution.**

**1. Method.** The integrand $2xe^{x^2}$ is an outer function $e^{(\cdot)}$ of the inner function $x^2$, multiplied by the derivative $2x$ of the inner function. This is the structure of substitution.

**2. Family of functions.** Let $u=x^2$ and $du=2x\,dx$:

$$
F(x)=\int2xe^{x^2}dx=\int e^u\,du=e^u+C=e^{x^2}+C
$$

**3. The constant.** The condition $F(0)=3$ gives

$$
F(0)=e^0+C=1+C=3
$$

so $C=2$ and

$$
F(x)=e^{x^2}+2
$$

**4. Verification.** Differentiation:

$$
F'(x)=e^{x^2}\cdot2x=2xe^{x^2}
$$

Substitution of $x=0$:

$$
F(0)=e^0+2=3
$$

Both conditions are satisfied.
