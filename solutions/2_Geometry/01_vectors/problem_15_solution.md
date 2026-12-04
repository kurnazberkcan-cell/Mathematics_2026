### Exercise 15. Comparing Directions Using the Cosine of the Angle

Given

$$
a=(1,2,1),\qquad b=(2,4,2),\qquad c=(2,0,3).
$$

For each pair, compute

$$
\frac{u\cdot v}{\|u\|\,\|v\|}.
$$

Order the pairs by increasing angle between the vectors. Explain why for $a$ and $b$ the value is $1$ even though the vectors have different lengths.

**Solution.**

**Lengths.**

$$
\|a\|=\sqrt6, \qquad \|b\|=\sqrt{24}=2\sqrt6, \qquad \|c\|=\sqrt{13}
$$

**Pair $a,b$.**

$$
\frac{a\cdot b}{\|a\|\,\|b\|}=\frac{2+8+2}{\sqrt6\cdot2\sqrt6}=\frac{12}{12}=1
$$

**Pair $a,c$.**

$$
\frac{a\cdot c}{\|a\|\,\|c\|}=\frac{2+0+3}{\sqrt6\,\sqrt{13}}=\frac5{\sqrt{78}}\approx0.566
$$

**Pair $b,c$.**

$$
\frac{b\cdot c}{\|b\|\,\|c\|}=\frac{4+0+6}{2\sqrt6\,\sqrt{13}}=\frac5{\sqrt{78}}\approx0.566
$$

**Order by angle.** On $[0^\circ,180^\circ]$ the cosine is decreasing, so a larger cosine means a smaller angle. The angles are

$$
\angle(a,b)=0^\circ, \qquad \angle(a,c)=\angle(b,c)=\arccos\frac5{\sqrt{78}}\approx55.5^\circ
$$

So the order by increasing angle is: first the pair $a,b$, then the pairs $a,c$ and $b,c$, which have equal angles.

**Why the value is $1$ for $a,b$.** We have $b=2a$, so the two vectors have the same direction and orientation, and the angle between them is $0^\circ$. The quantity $\frac{u\cdot v}{\|u\|\,\|v\|}$ is the dot product of the two unit vectors $\frac{u}{\|u\|}$ and $\frac{v}{\|v\|}$, so it depends only on the directions and not on the lengths. Scaling a vector changes both the dot product and the norm by the same factor, which cancels. For the same reason $a$ and $b$ give the same value with $c$.
