### Exercise 3. Vector Normalization

For $v=(3,4)$ find a unit vector $e$ with the same direction and orientation. Check that $\|e\|=1$, reconstruct $v$ in the form $v=\|v\|e$, and explain what changes during normalization and what remains unchanged.

**Solution.**

The length of $v$ is

$$
\|v\|=\sqrt{3^2+4^2}=5
$$

The unit vector is

$$
e=\frac{v}{\|v\|}=\left(\frac35,\frac45\right)
$$

**Check of the length.**

$$
\|e\|=\sqrt{\frac9{25}+\frac{16}{25}}=\sqrt1=1
$$

**Reconstruction.**

$$
\|v\|\,e=5\left(\frac35,\frac45\right)=(3,4)=v
$$

**What changes and what stays.** Normalization changes the length: it becomes $1$. The direction and orientation do not change, since $e$ is a positive multiple of $v$. Every nonzero vector is its length times the unit vector pointing in its direction.
