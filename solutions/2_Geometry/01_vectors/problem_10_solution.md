### Exercise 10. Triangle Area from Vectors

The points $A=(0,0,0)$, $B=(2,1,0)$, and $C=(1,3,2)$ form a triangle. Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$, compute the area of the parallelogram using the cross product, and then find the area of the triangle. Explain the factor $\frac12$.

**Solution.**

**Vectors.**

$$
\overrightarrow{AB}=(2,1,0), \qquad \overrightarrow{AC}=(1,3,2)
$$

**Cross product.**

$$
\overrightarrow{AB}\times\overrightarrow{AC}=(1\cdot2-0\cdot3,\ 0\cdot1-2\cdot2,\ 2\cdot3-1\cdot1)=(2,-4,5)
$$

**Area of the parallelogram.**

$$
\left\|\overrightarrow{AB}\times\overrightarrow{AC}\right\|=\sqrt{4+16+25}=\sqrt{45}=3\sqrt5
$$

**Area of the triangle.**

$$
P=\frac12\cdot3\sqrt5=\frac{3\sqrt5}2\approx3.35
$$

**The factor $\frac12$.** The length of the cross product is the area of the parallelogram spanned by $\overrightarrow{AB}$ and $\overrightarrow{AC}$. The diagonal $BC$ cuts this parallelogram into two congruent triangles, and triangle $ABC$ is one of them, so its area is half of the parallelogram's area.
