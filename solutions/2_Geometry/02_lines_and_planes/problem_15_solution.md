### Exercise 15. Complete Classification of a Line Relative to a Plane

Let

$$
L:p+tv,\qquad \Pi:n\cdot x=d.
$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

**Solution.**

**Case 1.** If $n\cdot v\neq 0$, there is exactly one intersection point, with parameter value

$$
t=\frac{d-n\cdot p}{n\cdot v}
$$

**Case 2.** If $n\cdot v=0$ and $n\cdot p\neq d$, the line is parallel to the plane and there are no common points.

**Case 3.** If $n\cdot v=0$ and $n\cdot p=d$, the line lies in the plane.

Examples use $\Pi:z=0$, that is $n=(0,0,1)$ and $d=0$.

**One intersection point.** Let $p=(0,0,1)$ and $v=(1,0,-1)$. Then $n\cdot v=-1$, $t=1$, and the intersection point is $(1,0,0)$.

**Parallel.** Let $p=(0,0,1)$ and $v=(1,0,0)$. Then $n\cdot v=0$ and $n\cdot p=1\neq 0$.

**Contained.** Let $p=(0,0,0)$ and $v=(1,0,0)$. Then $n\cdot v=0$ and $n\cdot p=0=d$.
