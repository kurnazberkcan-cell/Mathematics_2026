### Problem 1. Motion: from Position to Velocity

The position of a point is described by

$$
s(t)=t^3-6t^2+9t+2,\qquad t\ge0.
$$

1. Determine the velocity and acceleration.
2. Find the times at which the point stops.
3. Determine on which intervals the point moves in the positive direction of the axis and on which intervals it moves in the negative direction.

**Solution.**

**1. Velocity and acceleration.**

$$
v(t)=s'(t)=3t^2-12t+9=3(t-1)(t-3)
$$

$$
a(t)=v'(t)=6t-12=6(t-2)
$$

**2. Stopping times.** The point stops when $v(t)=0$:

$$
3(t-1)(t-3)=0 \quad\Longrightarrow\quad t=1 \ \text{ or } \ t=3
$$

The positions at these times are $s(1)=1-6+9+2=6$ and $s(3)=27-54+27+2=2$.

**3. Direction of motion.** The sign of $v$ decides the direction.

| interval | sign of $v$ | direction of motion |
|---|---|---|
| $[0,1)$ | $+$ | positive |
| $(1,3)$ | $-$ | negative |
| $(3,\infty)$ | $+$ | positive |

The point moves in the positive direction for $0\le t<1$ and for $t>3$, and in the negative direction for $1<t<3$. At $t=1$ it turns around at the position $s=6$, and at $t=3$ it turns around at $s=2$. The acceleration is $a(1)=-6<0$ and $a(3)=6>0$, which agrees with these turning points (a local maximum and a local minimum of $s$).
