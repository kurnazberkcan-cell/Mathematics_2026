### Exercise 14. Closest Point on a Line

Given a point $P=(4,1)$ and a line through the origin with direction $v=(1,2)$. Using projection, find the closest point on the line, the distance from $P$ to the line, and verify that the appropriate vector is perpendicular to the direction of the line.

**Solution.**

**Closest point.** The closest point $Q$ on the line is the projection of $\overrightarrow{OP}=(4,1)$ onto the direction $v$:

$$
Q=\frac{P\cdot v}{v\cdot v}\,v=\frac{4+2}{5}\,(1,2)=\left(\frac65,\frac{12}5\right)
$$

**Distance.** The vector from $Q$ to $P$ is

$$
P-Q=\left(4-\frac65,\ 1-\frac{12}5\right)=\left(\frac{14}5,-\frac75\right)
$$

$$
d=\|P-Q\|=\sqrt{\frac{196}{25}+\frac{49}{25}}=\sqrt{\frac{245}{25}}=\frac{7\sqrt5}5=\frac7{\sqrt5}\approx3.13
$$

**Verification of perpendicularity.**

$$
(P-Q)\cdot v=\frac{14}5\cdot1+\left(-\frac75\right)\cdot2=0
$$

**Cross-check.** The line has the equation $2x-y=0$, and the point-line distance formula gives

$$
\frac{|2\cdot4-1|}{\sqrt{2^2+(-1)^2}}=\frac7{\sqrt5}
$$

which agrees with the result.
