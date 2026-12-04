### Exercise 7. Linear Dependence Without Heavy Computation

Given

$$
u=(1,2,3),\qquad v=(2,4,6),\qquad w=(0,1,1).
$$

Identify a specific relation between $u$ and $v$, decide whether the three vectors can be linearly independent, and explain why no long calculation is needed.

**Solution.**

**Relation between $u$ and $v$.** Every coordinate of $v$ is twice the corresponding coordinate of $u$:

$$
v=2u
$$

so $u$ and $v$ are parallel.

**Linear dependence.** The relation $v=2u$ can be written as

$$
2u-v+0\cdot w=0
$$

which is a combination of $u$, $v$, $w$ with coefficients $2,-1,0$, not all zero, giving the zero vector. Hence the three vectors are linearly dependent and cannot be linearly independent.

**Why no long computation is needed.** As soon as two of the vectors are parallel, one of them is a multiple of the other, so the set is dependent regardless of the third vector. A determinant or a system of equations would only confirm this.
