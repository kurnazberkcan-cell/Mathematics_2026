### Problem 4. A Function with Two Vertical Asymptotes

Analyze

$$
f(x)=\frac1{x^2-1}.
$$

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

**Solution.**

**Domain.** $x^2-1\neq0$, so

$$
D_f=(-\infty,-1)\cup(-1,1)\cup(1,\infty)
$$

The function is even, since $f(-x)=f(x)$. There are no zeros, and $f(0)=-1$.

**Sign.** $x^2-1>0$ for $|x|>1$ and $x^2-1<0$ for $|x|<1$. Hence $f>0$ on $(-\infty,-1)$ and on $(1,\infty)$, and $f<0$ on $(-1,1)$.

**Asymptotes.** The lines $x=-1$ and $x=1$ are vertical asymptotes:

$$
\lim_{x\to1^+}f(x)=+\infty, \qquad \lim_{x\to1^-}f(x)=-\infty
$$

$$
\lim_{x\to-1^-}f(x)=+\infty, \qquad \lim_{x\to-1^+}f(x)=-\infty
$$

Also $\lim_{x\to\pm\infty}f(x)=0$, so $y=0$ is a horizontal asymptote.

**Monotonicity.**

$$
f'(x)=-\frac{2x}{(x^2-1)^2}
$$

The denominator is positive on the domain, so the sign of $f'$ is the sign of $-x$.

| interval | sign of $f'$ | behavior of $f$ |
|---|---|---|
| $(-\infty,-1)$ | $+$ | increasing (from $0$ to $+\infty$) |
| $(-1,0)$ | $+$ | increasing (from $-\infty$ to $-1$) |
| $(0,1)$ | $-$ | decreasing (from $-1$ to $-\infty$) |
| $(1,\infty)$ | $-$ | decreasing (from $+\infty$ to $0$) |

The point $x=0$ is a local maximum with $f(0)=-1$.

**Why each interval must be analyzed separately.** The function is not defined at $x=\pm1$, and the graph has a vertical asymptote there. The sign of $f'$ is $+$ on both $(-\infty,-1)$ and $(-1,0)$, but $f$ is not increasing on $(-\infty,0)$ as a whole: just left of $-1$ the values are huge and positive, and just right of $-1$ they are huge and negative. Monotonicity statements are valid only on intervals contained in the domain.
