### Problem 7. Exponential Growth

Assume the model

$$
N(t)=N_0e^{kt},\qquad k>0.
$$

1. Verify by differentiation that the model satisfies the relation $N'(t)=kN(t)$.
2. Find the population doubling time.
3. Explain why the doubling time does not depend on $N_0$.

**Solution.**

**1. Verification.** By the chain rule:

$$
N'(t)=N_0\cdot ke^{kt}=k\left(N_0e^{kt}\right)=kN(t)
$$

The growth rate is proportional to the current size of the population.

**2. Doubling time.** We look for $T$ with $N(T)=2N_0$:

$$
N_0e^{kT}=2N_0 \quad\Longrightarrow\quad e^{kT}=2 \quad\Longrightarrow\quad T=\frac{\ln2}k
$$

**3. Independence of $N_0$.** The factor $N_0$ appears on both sides of the equation $N_0e^{kT}=2N_0$ and cancels. More generally,

$$
N(t+T)=N_0e^{k(t+T)}=N_0e^{kt}\cdot e^{kT}=2N(t)
$$

so the population doubles over every time interval of length $T$, whatever its starting size. The doubling time depends only on the growth constant $k$.
