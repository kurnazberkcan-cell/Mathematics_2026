### Exercise 6. Projection and Perpendicular Component

Find the projection of $u=(4,2)$ onto the direction $v=(1,1)$. Then compute

$$
r=u-\mathrm{proj}_v\,u
$$

and verify that $r\cdot v=0$. Explain this result geometrically.

**Solution.**

The projection is

$$
\mathrm{proj}_v\,u=\frac{u\cdot v}{v\cdot v}\,v=\frac{4+2}{1+1}\,(1,1)=3(1,1)=(3,3)
$$

The perpendicular component is

$$
r=u-\mathrm{proj}_v\,u=(4,2)-(3,3)=(1,-1)
$$

**Verification.**

$$
r\cdot v=1\cdot1+(-1)\cdot1=0
$$

**Geometric meaning.** The vector $u$ splits into a part along the direction of $v$, which is $(3,3)$, and a part perpendicular to $v$, which is $r=(1,-1)$. The vector $r$ joins the line spanned by $v$ to the head of $u$ and meets the line at a right angle, so it is the shortest such connection.
