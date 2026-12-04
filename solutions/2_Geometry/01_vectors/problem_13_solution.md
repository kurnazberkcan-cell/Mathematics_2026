### Exercise 13. Do Four Points Lie in One Plane?

Given

$$
A=(0,0,0),\qquad B=(1,2,0),\qquad C=(0,1,1),\qquad D=(2,5,1).
$$

1. Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$.
2. Find $n=\overrightarrow{AB}\times\overrightarrow{AC}$.
3. Construct $\overrightarrow{AD}$ and check whether $\overrightarrow{AD}\cdot n=0$.
4. Based on this, decide whether $D$ lies in the plane determined by $A,B,C$, and justify the criterion.

**Solution.**

**1. Vectors.**

$$
\overrightarrow{AB}=(1,2,0), \qquad \overrightarrow{AC}=(0,1,1)
$$

**2. Normal vector.**

$$
n=\overrightarrow{AB}\times\overrightarrow{AC}=(2\cdot1-0\cdot1,\ 0\cdot0-1\cdot1,\ 1\cdot1-2\cdot0)=(2,-1,1)
$$

**3. The test.**

$$
\overrightarrow{AD}=(2,5,1)
$$

$$
\overrightarrow{AD}\cdot n=2\cdot2+5\cdot(-1)+1\cdot1=4-5+1=0
$$

**4. Conclusion.** Since $\overrightarrow{AD}\cdot n=0$, the point $D$ lies in the plane through $A$, $B$, $C$.

**Justification of the criterion.** The plane through $A$ with normal vector $n$ consists exactly of the points $X$ for which $\overrightarrow{AX}$ is perpendicular to $n$, that is $\overrightarrow{AX}\cdot n=0$. A nonzero dot product would mean that $D$ is lifted off the plane.

**Additional check.** Indeed $\overrightarrow{AD}=2\overrightarrow{AB}+\overrightarrow{AC}$, since $2(1,2,0)+(0,1,1)=(2,5,1)$, so $\overrightarrow{AD}$ lies in the plane spanned by $\overrightarrow{AB}$ and $\overrightarrow{AC}$.
