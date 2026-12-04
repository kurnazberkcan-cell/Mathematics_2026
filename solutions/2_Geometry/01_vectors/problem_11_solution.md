### Exercise 11. Decomposition into Parallel and Perpendicular Components

Decompose $u=(3,4)$ into components parallel and perpendicular to $v=(1,2)$. Check

$$
u=u_{\parallel}+u_{\perp},\qquad u_{\perp}\cdot v=0.
$$

Explain why these are two independent checks of correctness.

**Solution.**

We have $u\cdot v=3+8=11$ and $v\cdot v=5$. The parallel component is

$$
u_{\parallel}=\frac{u\cdot v}{v\cdot v}\,v=\frac{11}5\,(1,2)=\left(\frac{11}5,\frac{22}5\right)
$$

The perpendicular component is

$$
u_{\perp}=u-u_{\parallel}=\left(3-\frac{11}5,\ 4-\frac{22}5\right)=\left(\frac45,-\frac25\right)
$$

**Check 1: the sum.**

$$
u_{\parallel}+u_{\perp}=\left(\frac{11}5+\frac45,\ \frac{22}5-\frac25\right)=(3,4)=u
$$

**Check 2: perpendicularity.**

$$
u_{\perp}\cdot v=\frac45\cdot1+\left(-\frac25\right)\cdot2=0
$$

**Why the checks are independent.** If $u_{\perp}$ is defined as $u-u_{\parallel}$, the first check holds for any vector chosen as $u_{\parallel}$, so it only verifies the arithmetic of the subtraction. The second check says that the remainder is perpendicular to $v$, and that happens only for the correct projection coefficient $\frac{11}5$. So the first check tests the arithmetic and the second tests the geometric correctness of the decomposition.
