### Problem 11. A Parameter and the Number of Extrema

For

$$
f_a(x)=x^3-3ax
$$

depending on $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

**Solution.**

$$
f_a'(x)=3x^2-3a=3\left(x^2-a\right)
$$

The critical points are the solutions of $x^2=a$, so their number depends on the sign of $a$.

**Case $a<0$.** The equation $x^2=a$ has no real solutions, and $f_a'(x)=3(x^2-a)>0$ for all $x$. There are no critical points, the function is strictly increasing, and there are no extrema.

**Case $a=0$.** Here $f_0(x)=x^3$ and $f_0'(x)=3x^2\ge0$. There is one critical point, $x=0$, but the derivative does not change sign there, so it is not an extremum. The function is still strictly increasing, with a horizontal tangent at the origin.

**Case $a>0$.** There are two critical points, $x=\pm\sqrt a$. The derivative is positive for $|x|>\sqrt a$ and negative for $|x|<\sqrt a$, so $f_a$ increases, then decreases, then increases.

$$
f_a\left(-\sqrt a\right)=-a\sqrt a+3a\sqrt a=2a\sqrt a \ \text{(local maximum)}
$$

$$
f_a\left(\sqrt a\right)=a\sqrt a-3a\sqrt a=-2a\sqrt a \ \text{(local minimum)}
$$

**Why the structure changes.** The derivative is a quadratic whose roots are $\pm\sqrt a$. For $a>0$ there are two roots, as $a$ decreases to $0$ the two roots merge into one double root, and for $a<0$ the roots disappear. At $a=0$ the local maximum and local minimum merge and cancel each other, so the graph changes from a curve with a bump (a hump and a dip) to a monotonic curve.
