### Problem 9. An Oblique Asymptote

Analyze the asymptotes of

$$
f(x)=\frac{x^2+1}{x-1}.
$$

Perform polynomial division and explain why the remainder term vanishes for large $|x|$.

**Solution.**

**Domain.** $D_f=\{x\in\mathbb{R}: x\neq1\}$.

**Polynomial division.** Since $(x-1)(x+1)=x^2-1$, we have $x^2+1=(x-1)(x+1)+2$, so

$$
f(x)=x+1+\frac{2}{x-1}
$$

**Vertical asymptote.** The numerator tends to $2>0$ as $x\to1$, so

$$
\lim_{x\to1^+}f(x)=+\infty, \qquad \lim_{x\to1^-}f(x)=-\infty
$$

and $x=1$ is a vertical asymptote.

**Oblique asymptote.** The difference between $f$ and the line $y=x+1$ is the remainder term:

$$
f(x)-(x+1)=\frac{2}{x-1}
$$

As $|x|\to\infty$ the denominator $x-1$ grows in absolute value, while the numerator stays equal to $2$, so $\frac2{x-1}\to0$. Hence the graph approaches the line

$$
y=x+1
$$

at both ends, and this line is an oblique asymptote. The graph lies above it for $x>1$ (the remainder is positive) and below it for $x<1$ (the remainder is negative).

There is no horizontal asymptote, since $f(x)\to\pm\infty$ as $x\to\pm\infty$.
