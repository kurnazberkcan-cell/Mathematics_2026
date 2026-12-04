### Problem 15. Find the Error in the Monotonicity Analysis

For the function

$$
f(x)=x^3-3x
$$

the derivative was correctly computed as

$$
f'(x)=3(x-1)(x+1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

**Solution.**

**1. The error.** The zeros $x=\pm1$ only split the real line into three intervals. They do not say what the sign of $f'$ is on each interval. The sign must be determined from the factors. The derivative $3(x-1)(x+1)$ is a quadratic polynomial with positive leading coefficient $3$, so its graph is a parabola opening upward. Such a polynomial is positive outside its zeros and negative between them. The student stated the opposite: the sign chart is reversed, and the conclusions about monotonicity and extrema (which follow from it) are reversed as well.

**2. Correct sign chart.** Check each factor:

| interval | $x-1$ | $x+1$ | $f'(x)=3(x-1)(x+1)$ |
|---|---|---|---|
| $(-\infty,-1)$ | $-$ | $-$ | $+$ |
| $(-1,1)$ | $-$ | $+$ | $-$ |
| $(1,\infty)$ | $+$ | $+$ | $+$ |

**3. Monotonicity and extrema.** The function $f$ is increasing on $(-\infty,-1)$, decreasing on $(-1,1)$, and increasing on $(1,\infty)$.

At $x=-1$ the derivative changes sign from $+$ to $-$, so this is a local maximum:

$$
f(-1)=-1+3=2
$$

At $x=1$ the derivative changes sign from $-$ to $+$, so this is a local minimum:

$$
f(1)=1-3=-2
$$

**4. Test points.**

$$
f'(-2)=3(-3)(-1)=9>0
$$

$$
f'(0)=3(-1)(1)=-3<0
$$

$$
f'(2)=3(1)(3)=9>0
$$

The signs $+,-,+$ confirm the classification: increasing on $(-\infty,-1)$, decreasing on $(-1,1)$, increasing on $(1,\infty)$. A correct derivative formula is not enough: the sign of the derivative must be read from its factors or test points, and the roles of the maximum and the minimum follow from the direction of the sign change.
