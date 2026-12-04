### Problem 2. Maximum Area of a Rectangle

A rectangle has perimeter $40$.

1. Write its area as a function of the length of one side.
2. Determine the domain of this function resulting from the geometry of the problem.
3. Find the dimensions that give the maximum area.
4. Justify that the point found actually gives a maximum.

**Solution.**

**1. Model.** Let $x$ and $y$ be the side lengths. The perimeter condition is $2(x+y)=40$, so $y=20-x$. The area is

$$
A(x)=x(20-x)=20x-x^2
$$

**2. Domain.** Both sides must be positive: $x>0$ and $y=20-x>0$. Hence

$$
D=(0,20)
$$

**3. Maximum.**

$$
A'(x)=20-2x
$$

$A'(x)=0$ gives $x=10$, and then $y=10$. The rectangle with the largest area is a square with side $10$, with area $A(10)=100$.

**4. Justification.** The second derivative is $A''(x)=-2<0$, so the critical point is a local maximum. Also $A'>0$ for $x<10$ and $A'<0$ for $x>10$, so $A$ increases up to $x=10$ and decreases afterwards. Near the ends of the domain $A(x)\to0$, so the value $100$ is the global maximum on $(0,20)$.
