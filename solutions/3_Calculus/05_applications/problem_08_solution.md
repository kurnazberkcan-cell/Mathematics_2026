### Problem 8. Number of Requests Handled by a Server

The rate at which requests arrive at a server during the first 5 minutes is described by the function

$$
r(t)=100+20t\quad [\mathrm{requests/min}],\qquad 0\le t\le5.
$$

1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $r(0)$ and $r(5)$.

**Solution.**

**1. Total number of requests.** The integral of the rate over time gives the accumulated number of requests:

$$
\int_0^5(100+20t)\,dt=\left[100t+10t^2\right]_0^5=500+250=750
$$

So $750$ requests arrived.

**2. Average rate.**

$$
r_{\mathrm{avg}}=\frac1{5}\int_0^5r(t)\,dt=\frac{750}5=150\ \mathrm{requests/min}
$$

**3. Comparison.** We have $r(0)=100$ and $r(5)=200$, so the average rate $150$ lies between them. Since $r$ is a linear function, the average equals the mean of the endpoint values:

$$
\frac{r(0)+r(5)}2=\frac{100+200}2=150
$$

and it is attained at the midpoint $t=2.5$, since $r(2.5)=150$.
