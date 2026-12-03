### Exercise 15. Recognition and Sketch Without a Given Name

Consider the two equations:

$$
4x^2+9y^2-8x+36y+4=0,
$$

$$
4x^2+y^2=z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

**Solution.**

**First equation.** Group the terms:

$$
4(x^2-2x)+9(y^2+4y)=-4
$$

Complete the squares:

$$
4(x-1)^2-4+9(y+2)^2-36=-4
$$

$$
4(x-1)^2+9(y+2)^2=36
$$

Dividing by $36$:

$$
\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1
$$

This is an ellipse with center $(1,-2)$ and semiaxes $a=3$ in the $x$-direction and $b=2$ in the $y$-direction. The endpoints of the horizontal axis are $(4,-2)$ and $(-2,-2)$. The endpoints of the vertical axis are $(1,0)$ and $(1,-4)$.

**Sketch.** A horizontally stretched oval centered at $(1,-2)$.

**Second equation.** Cross-sections $z=c$:

$$
4x^2+y^2=c^2
$$

For $c=0$ this is the single point $(0,0,0)$. For $c\neq 0$, dividing by $c^2$ gives

$$
\frac{x^2}{(c/2)^2}+\frac{y^2}{c^2}=1
$$

This is an ellipse with semiaxis $\frac{|c|}{2}$ along the $x$-axis and $|c|$ along the $y$-axis. The ellipse is twice as long in the $y$-direction as in the $x$-direction, and it grows linearly with $|c|$.

Cross-section $x=0$: $y^2=z^2$, so $z=\pm y$, two lines through the origin.

Cross-section $y=0$: $4x^2=z^2$, so $z=\pm 2x$, two lines through the origin. These are steeper in the $x$-direction than the lines of the previous cross-section are in the $y$-direction.

Since all horizontal cross-sections are similar ellipses growing linearly with $|z|$, and the vertical cross-sections through the axis are pairs of lines, the surface is an elliptic cone with vertex at the origin.

**Sketch.** Two funnels with elliptical cross-sections meeting at the origin, one opening upward and one downward. The funnels are wider along the $y$-axis than along the $x$-axis.
![Sketch of the shifted ellipse and the elliptic cone](ex15-ellipse-and-cone.svg)
