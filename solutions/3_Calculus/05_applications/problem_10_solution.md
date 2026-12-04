### Problem 10. A Cable Through Water and Land

Point $A$ lies on one bank of a river of width $100$ m, and point $B$ lies on the other bank, $500$ m along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

**Solution.**

**Variables.** Let $A'$ be the point on the far bank directly opposite $A$, and let $P$ be the point where the cable comes out of the water. Let $x$ be the distance (in meters) from $A'$ to $P$ along the bank, and let $c$ be the cost per meter on land, so the cost per meter underwater is $2c$.

**Model.** The underwater segment $AP$ has length $\sqrt{100^2+x^2}$, and the land segment $PB$ has length $500-x$. The cost is

$$
C(x)=2c\sqrt{10000+x^2}+c\,(500-x)
$$

**Domain.** The point $P$ lies on the far bank between $A'$ and $B$:

$$
0\le x\le500
$$

**Derivative.**

$$
C'(x)=c\left(\frac{2x}{\sqrt{10000+x^2}}-1\right)
$$

Setting $C'(x)=0$:

$$
2x=\sqrt{10000+x^2} \quad\Longrightarrow\quad 4x^2=10000+x^2 \quad\Longrightarrow\quad x^2=\frac{10000}3
$$

so

$$
x=\frac{100}{\sqrt3}\approx57.7\,\mathrm{m}
$$

This value lies in the domain.

**Verification.** The second derivative is

$$
C''(x)=\frac{20000\,c}{\left(10000+x^2\right)^{3/2}}>0
$$

so the critical point is a minimum. Comparison with the endpoints (in units of $c$):

$$
C(0)=700, \qquad C\left(\tfrac{100}{\sqrt3}\right)=500+100\sqrt3\approx673.2, \qquad C(500)\approx1019.8
$$

**Interpretation.** The cable should come out of the water about $57.7\,\mathrm{m}$ along the bank from the point opposite $A$. At the optimum $\frac{x}{\sqrt{10000+x^2}}=\frac12$, so the underwater segment makes an angle of $30^\circ$ with the line perpendicular to the bank. The minimal cost is about $673.2\,c$, which is less than the cost $700\,c$ of crossing straight over and then running along the bank.

**Sketch.** [Open the diagram of the cable](app10-cable.svg)
