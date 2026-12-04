### Exercise 8. Linear Combination and Checking the Result

Check whether $w=(5,1)$ can be written as

$$
w=au+bv,
$$

where $u=(1,1)$ and $v=(2,-1)$. If so, find $a,b$, reconstruct $w$ from them, and explain the geometric meaning of the existence of such coefficients.

**Solution.**

The equation $(5,1)=a(1,1)+b(2,-1)$ gives the system

$$
a+2b=5, \qquad a-b=1
$$

Subtracting the second equation from the first gives $3b=4$, so

$$
b=\frac43, \qquad a=1+b=\frac73
$$

**Reconstruction.**

$$
\frac73(1,1)+\frac43(2,-1)=\left(\frac73+\frac83,\ \frac73-\frac43\right)=(5,1)=w
$$

**Geometric meaning.** The vectors $u$ and $v$ are not parallel, so they point in two different directions in the plane. Starting from the origin, one can reach any point of the plane by moving $a$ units along $u$ and then $b$ units along $v$. The existence of the coefficients $a,b$ means that the point $w$ can be reached this way.
