### Problem 7. A Trigonometric Function

On $[0,2\pi]$, find the intervals of monotonicity and the extrema of

$$
f(x)=\sin x+\cos x.
$$

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

**Solution.**

$$
f'(x)=\cos x-\sin x
$$

Setting $f'(x)=0$ gives $\sin x=\cos x$, that is $\tan x=1$. On $[0,2\pi]$ the critical points are

$$
x=\frac\pi4, \qquad x=\frac{5\pi}4
$$

**Sign of $f'$.** We have $f'(x)>0$ when $\cos x>\sin x$.

| interval | test point | $f'$ | behavior of $f$ |
|---|---|---|---|
| $\left[0,\frac\pi4\right)$ | $x=0$ | $f'(0)=1>0$ | increasing |
| $\left(\frac\pi4,\frac{5\pi}4\right)$ | $x=\pi$ | $f'(\pi)=-1<0$ | decreasing |
| $\left(\frac{5\pi}4,2\pi\right]$ | $x=\frac{3\pi}2$ | $f'\left(\frac{3\pi}2\right)=1>0$ | increasing |

**Values at the critical points and endpoints.**

$$
f(0)=1, \qquad f\left(\frac\pi4\right)=\sqrt2, \qquad f\left(\frac{5\pi}4\right)=-\sqrt2, \qquad f(2\pi)=1
$$

**Conclusion.** The function has a local maximum at $x=\frac\pi4$ with value $\sqrt2$, and a local minimum at $x=\frac{5\pi}4$ with value $-\sqrt2$. Comparing all four values, the largest is $\sqrt2$ and the smallest is $-\sqrt2$, so these are the global maximum and global minimum on $[0,2\pi]$. The endpoint values $f(0)=f(2\pi)=1$ lie strictly between them, so the endpoints are not global extrema.
