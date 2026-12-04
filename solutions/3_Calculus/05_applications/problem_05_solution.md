### Problem 5. Distance from Velocity

The velocity of a car during the first five seconds is described by the function

$$
v(t)=4t+2\quad [\mathrm{m/s}].
$$

Compute the distance traveled and explain why the integral of velocity gives the change in position.

Then answer what would have to be changed in the reasoning if the velocity also took negative values.

**Solution.**

**Distance.** The velocity is positive on $[0,5]$, so the distance equals the integral of $v$:

$$
\int_0^5(4t+2)\,dt=\left[2t^2+2t\right]_0^5=50+10=60\,\mathrm{m}
$$

**Why the integral gives the change in position.** The velocity is the derivative of the position, $s'(t)=v(t)$. By the fundamental theorem of calculus,

$$
\int_0^5v(t)\,dt=s(5)-s(0)
$$

which is the change in position. Over a short time $\Delta t$ the position changes by about $v(t)\,\Delta t$, and the integral adds up all these small changes.

**Negative velocity.** If $v$ takes negative values, the integral $\int v\,dt$ still gives the net change in position (the displacement), because the part where the car moves backward is counted with a minus sign. The total distance traveled is then

$$
\int_0^5|v(t)|\,dt
$$

To compute it, the interval must be split at the zeros of $v$, and on each piece the integrand is taken with the sign that makes it nonnegative.
