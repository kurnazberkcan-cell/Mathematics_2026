### Problem 13. A Multi-Layer Composition

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

**Solution.**

Name the layers:

$$
u=x^2, \qquad w=\sin u, \qquad f=e^w
$$

Their derivatives are

$$
\frac{du}{dx}=2x, \qquad \frac{dw}{du}=\cos u, \qquad \frac{df}{dw}=e^w
$$

By the chain rule, the derivatives are multiplied:

$$
f'(x)=e^{\sin(x^2)}\cdot\cos(x^2)\cdot2x
$$

$$
f'(x)=2x\cos\left(x^2\right)e^{\sin(x^2)}
$$

**Reverse order.** To compute the value of $f$ we start from the inside: first $x^2$, then $\sin$ of it, then $e$ to that power. For the derivative, we start from the outermost function and differentiate it with the inner expression left unchanged, which gives $e^{\sin(x^2)}$. Then we move one layer in and multiply by the derivative of that layer, $\cos(x^2)$. Finally we multiply by the derivative of the innermost layer, $2x$. Each layer's derivative is evaluated at the value produced by the layers inside it, so the outer layers must be differentiated first.
