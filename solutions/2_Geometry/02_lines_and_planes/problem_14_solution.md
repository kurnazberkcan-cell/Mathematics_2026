### Exercise 14. Contrast: Intersection and Parallelism

From the point $P=(0,0,1)$, two lines are drawn with direction vectors

$$
v_1=(2,1,-1),\qquad v_2=(2,1,0).
$$

For each line, analyze its position relative to the plane $z=0$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

**Solution.**

The normal of the plane $z=0$ is $n=(0,0,1)$.

**First line.** Since $v_1\cdot n=-1\neq 0$, the line intersects the plane. The line is $(2t,\,t,\,1-t)$, and $1-t=0$ gives $t=1$. The intersection point is

$$
(2,1,0)
$$

**Second line.** Since $v_2\cdot n=0$, the line is parallel to the plane. The point $P=(0,0,1)$ is not in the plane, so there are no common points. Parallelism is recognized without solving any equation, using only $v_2\cdot n=0$ and $P\notin\Pi$.
