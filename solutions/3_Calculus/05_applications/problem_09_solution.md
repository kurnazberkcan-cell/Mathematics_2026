### Problem 9. Minimizing the Material Used for a Can

A closed cylinder has fixed volume $V$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $r$.
4. Find the relation between the height $h$ and the radius $r$ for which the material usage is minimal.

Interpret the obtained relation geometrically.

**Solution.**

**1. Constraint.**

$$
V=\pi r^2h
$$

**2. Eliminating $h$.**

$$
h=\frac{V}{\pi r^2}
$$

**3. Surface area.** The surface consists of two bases and the lateral surface:

$$
S=2\pi r^2+2\pi rh=2\pi r^2+\frac{2V}r, \qquad r>0
$$

**4. Minimum.**

$$
S'(r)=4\pi r-\frac{2V}{r^2}
$$

$S'(r)=0$ gives $4\pi r^3=2V$, so

$$
r^3=\frac{V}{2\pi}
$$

Then

$$
h=\frac{V}{\pi r^2}=\frac{2\pi r^3}{\pi r^2}=2r
$$

**Verification.** The second derivative is

$$
S''(r)=4\pi+\frac{4V}{r^3}>0
$$

for $r>0$, so the critical point is a minimum. Since $S\to\infty$ as $r\to0^+$ and as $r\to\infty$, it is the global minimum.

**Geometric interpretation.** The relation $h=2r$ says that the height equals the diameter of the base. The axial cross-section of the optimal can is a square with side $2r$.
