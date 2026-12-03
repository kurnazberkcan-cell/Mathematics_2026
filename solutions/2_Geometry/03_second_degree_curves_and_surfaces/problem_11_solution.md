### Exercise 11. Two Similar Surfaces

Compare

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1.
$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

**Solution.**

**Surface $x^2+y^2-z^2=1$.** For $z=c$:

$$
x^2+y^2=1+c^2
$$

The right-hand side is always at least $1$, so every cross-section exists and is a circle of radius $\sqrt{1+c^2}$.

- $c=0$: radius $1$.
- $c=\pm 1$: radius $\sqrt2$.
- $c=\pm 2$: radius $\sqrt5$.

The smallest circle has radius $1$ at $z=0$, and the radius grows as $|c|$ grows. The surface is a single connected piece shaped like a cooling tower, narrowest at $z=0$.

**Surface $x^2+y^2-z^2=-1$.** For $z=c$:

$$
x^2+y^2=c^2-1
$$

- $|c|<1$: no points.
- $|c|=1$: the single point $(0,0,\pm 1)$.
- $|c|>1$: a circle of radius $\sqrt{c^2-1}$, for example radius $\sqrt3$ at $c=\pm 2$.

The surface consists of two separate pieces, one above $z=1$ and one below $z=-1$, each shaped like a bowl.

**Sketch.** The first surface is one connected tube that flares outward in both directions. The second surface is two separate bowls, one opening upward and one opening downward, with a gap between them.
![Sketches of the one-sheet and two-sheet hyperboloids](ex11-hyperboloids.svg)
