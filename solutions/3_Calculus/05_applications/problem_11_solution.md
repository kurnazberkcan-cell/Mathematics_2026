### Problem 11. Volume of a Solid of Revolution

The region under the graph

$$
y=\sqrt{x},\qquad x\in[0,4],
$$

is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

**Solution.**

**1. The integral.** A cross-section perpendicular to the $x$-axis at the point $x$ is a disk of radius $y=\sqrt{x}$ and area $\pi y^2=\pi x$. Integrating the areas of the disks over $[0,4]$:

$$
V=\pi\int_0^4\left(\sqrt{x}\right)^2dx=\pi\int_0^4x\,dx
$$

**2. Computation.**

$$
V=\pi\left[\frac{x^2}2\right]_0^4=\pi\cdot8=8\pi
$$

**3. Origin of the factor $\pi y^2$.** When the region is rotated, each vertical segment of height $y$ sweeps out a circle of radius $y$, so the cross-section of the solid at $x$ is a disk with area $\pi y^2$. A thin slice of thickness $dx$ has volume about $\pi y^2\,dx$, and the integral adds up the volumes of all slices.
