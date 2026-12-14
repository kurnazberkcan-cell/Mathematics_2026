### Problem 12. Complete Model and Computer Verification

A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $300\ \mathrm{PLN/m}$ each, while the side parallel to the wall costs $500\ \mathrm{PLN/m}$. The budget is $30\,000\ \mathrm{PLN}$.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

- definition of variables and units,
- mathematical model,
- domain resulting from the problem statement,
- computation of the derivative,
- determination and verification of the optimum,
- interpretation of the result,
- graph of the objective function,
- numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

**Solution.**

**Variables and units.** Let $x$ be the length (in meters) of each of the two sides perpendicular to the wall, and let $y$ be the length (in meters) of the side parallel to the wall. The area $A$ is measured in $\mathrm{m}^2$.

**Model.** The cost of the three sides is

$$
2\cdot300\,x+500\,y=600x+500y
$$

Since a larger room needs more material, the optimal room uses the whole budget:

$$
600x+500y=30000
$$

so

$$
y=\frac{30000-600x}{500}=60-1.2x
$$

The objective function is the area:

$$
A(x)=xy=x(60-1.2x)=60x-1.2x^2
$$

**Domain.** Both lengths must be positive: $x>0$ and $y=60-1.2x>0$, which gives $x<50$:

$$
D=(0,50)
$$

**Derivative.**

$$
A'(x)=60-2.4x
$$

Setting $A'(x)=0$ gives $x=25$, and then $y=60-1.2\cdot25=30$.

**Verification of the optimum.** The second derivative is $A''(x)=-2.4<0$, so $x=25$ is a local maximum. Also $A'>0$ for $x<25$ and $A'<0$ for $x>25$, and $A(x)\to0$ at both ends of the domain, so it is the global maximum:

$$
A(25)=25\cdot30=750\,\mathrm{m}^2
$$

Check of the budget: $600\cdot25+500\cdot30=15000+15000=30000$.

**Interpretation.** The room with the largest area has the two perpendicular sides $25\,\mathrm{m}$ long and the side along the wall $30\,\mathrm{m}$ long. Its area is $750\,\mathrm{m}^2$. At the optimum the budget is split equally: $15\,000\ \mathrm{PLN}$ for the two perpendicular sides and $15\,000\ \mathrm{PLN}$ for the parallel side.

**Graph of the objective function.** ![Objective function graph](files/app12-objective.svg)

**Numerical verification (computed after the analytical solution).**

```python
def area(x):
    y = (30000 - 600 * x) / 500
    return x * y

for x in [20, 24, 24.5, 25, 25.5, 26, 30]:
    y = (30000 - 600 * x) / 500
    print(x, round(y, 2), round(area(x), 2), 600 * x + 500 * y)
```

| $x$ [m] | $y$ [m] | $A$ [$\mathrm{m}^2$] | cost [PLN] |
|---|---|---|---|
| $20$ | $36$ | $720$ | $30000$ |
| $24$ | $31.2$ | $748.8$ | $30000$ |
| $24.5$ | $30.6$ | $749.7$ | $30000$ |
| $25$ | $30$ | $750$ | $30000$ |
| $25.5$ | $29.4$ | $749.7$ | $30000$ |
| $26$ | $28.8$ | $748.8$ | $30000$ |
| $30$ | $24$ | $720$ | $30000$ |

The area is largest at $x=25$ and decreases symmetrically on both sides, which agrees with the analytical result. The numerical values only support the result for the chosen points; the proof is the derivative argument above.

**Modeling versus execution.**

*Modeling:* choosing the variables $x$ and $y$ and their meaning, noticing that the side along the wall costs nothing, translating the unequal costs into the constraint $600x+500y=30000$, deciding that the whole budget is used, eliminating $y$ to get the objective function $A(x)=60x-1.2x^2$, and finding the domain $0<x<50$ from the geometry. Interpreting the result, in particular the equal split of the budget, is also part of the modeling.

*Execution:* differentiating $A$, solving $A'(x)=0$, computing $A''$ and the value $A(25)$, and the table and graph produced afterwards as verification.
