### Problem 3. A Rational Function

Analyze the domain, zeros, asymptotes, and monotonicity of

$$
f(x)=\frac{x+1}{x-2}.
$$

Finally, sketch a graph consistent with all the information obtained.

**Solution.**

**Domain.** The denominator must be nonzero:

$$
D_f=\{x\in\mathbb{R}: x\neq2\}
$$

**Zeros.** $f(x)=0$ when $x+1=0$, so $x=-1$. The value at $0$ is $f(0)=-\frac12$.

**Rewriting.** Polynomial division gives

$$
f(x)=\frac{(x-2)+3}{x-2}=1+\frac{3}{x-2}
$$

**Asymptotes.** The vertical line $x=2$ is an asymptote:

$$
\lim_{x\to2^+}f(x)=+\infty, \qquad \lim_{x\to2^-}f(x)=-\infty
$$

since the numerator is close to $3>0$ near $x=2$. For the behavior at infinity:

$$
\lim_{x\to\pm\infty}f(x)=1
$$

so $y=1$ is a horizontal asymptote.

**Monotonicity.**

$$
f'(x)=-\frac{3}{(x-2)^2}
$$

This is negative for every $x\neq2$. Hence $f$ is decreasing on $(-\infty,2)$ and on $(2,\infty)$. There are no critical points, so there are no local extrema.

**Shape.** On $(2,\infty)$ the graph is above the line $y=1$ and falls from $+\infty$ down toward $1$. On $(-\infty,2)$ the graph is below $y=1$: coming from the left it starts near $y=1$, passes through $(-1,0)$ and $\left(0,-\tfrac12\right)$, and goes down to $-\infty$ as $x\to2^-$.

**Sketch.** [Open the sketch of the rational function](fa03-rational.svg)
