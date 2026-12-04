### Problem 3. A Box Made from Cardboard

From a $30\,\mathrm{cm}\times40\,\mathrm{cm}$ sheet, squares of side length $x$ are cut from the corners and the edges are folded up to form an open box.

Write the volume as a function of $x$, determine the physically meaningful domain, and find the value of $x$ for which the volume is greatest.

**Solution.**

**Model.** After cutting squares of side $x$ and folding, the box has height $x$ and a base of dimensions $(30-2x)$ by $(40-2x)$. The volume is

$$
V(x)=x(30-2x)(40-2x)=4x^3-140x^2+1200x
$$

**Domain.** The height must be positive, $x>0$, and the shorter side of the base must be positive, $30-2x>0$, so $x<15$:

$$
D=(0,15)
$$

**Maximum.**

$$
V'(x)=12x^2-280x+1200=4\left(3x^2-70x+300\right)
$$

Solving $3x^2-70x+300=0$:

$$
x=\frac{70\pm\sqrt{4900-3600}}{6}=\frac{35\pm5\sqrt{13}}{3}
$$

Numerically $x\approx5.66$ and $x\approx17.68$. Only $x=\frac{35-5\sqrt{13}}3\approx5.66$ lies in the domain $(0,15)$.

**Verification.** The second derivative is $V''(x)=24x-280$, and at the critical point

$$
V''(5.66)\approx24\cdot5.66-280<0
$$

so it is a local maximum. Since $V\to0$ at both ends of the domain and there is only one critical point in the domain, it is the global maximum.

**Result.** The volume is greatest for

$$
x\approx5.66\,\mathrm{cm}
$$

The box has dimensions about $18.69\,\mathrm{cm}\times28.69\,\mathrm{cm}\times5.66\,\mathrm{cm}$, and its volume is

$$
V\approx3032\,\mathrm{cm}^3
$$
