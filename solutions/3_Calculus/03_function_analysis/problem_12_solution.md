### Problem 12. A Function with an Absolute Value

Analyze

$$
f(x)=|x^2-4|.
$$

First sketch $x^2-4$, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

**Solution.**

**The function $x^2-4$.** This is a parabola with vertex $(0,-4)$ and zeros $x=\pm2$. It is negative for $|x|<2$ and nonnegative for $|x|\ge2$.

**Effect of the absolute value.** The absolute value leaves the nonnegative part unchanged and reflects the negative part across the $x$-axis. Hence

$$
f(x)=
\begin{cases}
x^2-4, & |x|\ge2, \\
4-x^2, & |x|<2.
\end{cases}
$$

**Derivative away from $x=\pm2$.**

$$
f'(x)=
\begin{cases}
2x, & |x|>2, \\
-2x, & |x|<2.
\end{cases}
$$

**Monotonicity and extrema.** The function decreases on $(-\infty,-2)$, increases on $(-2,0)$, decreases on $(0,2)$, and increases on $(2,\infty)$. There is a local maximum at $x=0$ with $f(0)=4$, and there are minima at $x=\pm2$ with $f(\pm2)=0$, which are also the global minimum since $f\ge0$.

**Points where the derivative does not exist.** At $x=2$ the one-sided derivatives are

$$
f'_-(2)=-2\cdot2=-4, \qquad f'_+(2)=2\cdot2=4
$$

and at $x=-2$ they are

$$
f'_-(-2)=2\cdot(-2)=-4, \qquad f'_+(-2)=-2\cdot(-2)=4
$$

The one-sided derivatives differ, so $f$ is not differentiable at $x=\pm2$.

**Geometric reason.** The parabola $x^2-4$ crosses the $x$-axis at $x=\pm2$ with a nonzero slope. Reflecting the part below the axis turns a descending (or ascending) line of crossing into an ascending (or descending) one, so the graph has a corner (a sharp point) at each of these points. A corner has no single tangent line. The function is continuous there, so continuity does not guarantee differentiability.

**Sketch.** [Open the sketches of x² − 4 and |x² − 4|](fa12-absolute-value.svg)
