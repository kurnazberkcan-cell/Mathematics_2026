### Problem 14. Continuity and Differentiability of a Piecewise Function

Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2, & x\ge0, \\
ax, & x<0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

**Solution.**

**Continuity at $x=0$.** The function value is $f(0)=0^2=0$. The one-sided limits are

$$
\lim_{x\to0^+}x^2=0, \qquad \lim_{x\to0^-}ax=0
$$

All three quantities equal $0$ for every real $a$, so $f$ is continuous at $x=0$ for all $a$.

**One-sided derivatives.** Right-hand derivative:

$$
f'_+(0)=\lim_{h\to0^+}\frac{h^2-0}h=\lim_{h\to0^+}h=0
$$

Left-hand derivative:

$$
f'_-(0)=\lim_{h\to0^-}\frac{ah-0}h=a
$$

Both one-sided derivatives exist for every $a$. They agree exactly when $a=0$.

**Differentiability.** The function is differentiable at $x=0$ if and only if $f'_+(0)=f'_-(0)$, that is, only for

$$
a=0
$$

and then $f'(0)=0$.

**Why continuity alone is not sufficient.** For $a\neq0$ the function is continuous at $x=0$, but the left piece has slope $a$ and the right piece has slope $0$ at that point. The graph has a corner, and no single tangent line exists. For example, for $a=1$ the graph follows the line $y=x$ for $x<0$ and the parabola $y=x^2$ (with horizontal tangent) for $x\ge0$. Differentiability requires that the slopes from both sides agree, which is a stronger condition than continuity.
