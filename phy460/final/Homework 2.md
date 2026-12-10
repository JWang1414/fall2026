# Question 1
---
1.
$$
	A = \begin{bmatrix}
	\lambda & c \\
	0 & \lambda
	\end{bmatrix}
$$
$$
	A^{n} = \begin{bmatrix}
	\lambda ^{n} & nc\lambda ^{n-1} \\
	0 & \lambda ^{n}
	\end{bmatrix}
$$
$$
	e^{ At } = \sum_{n=0}^{\infty} \frac{t^{n}A^{n}}{n!} = \sum_{n=0}^{\infty} \frac{t^{n}}{n!} \begin{bmatrix}
	\lambda ^{n} & nc\lambda ^{n-1} \\
	0 & \lambda ^{n}
	\end{bmatrix}
$$
$E=0$, trivially. Solve for $C=G$:
$$
	C=G= \sum_{n=0}^{\infty} \frac{t^{n}\lambda ^{n}}{n!} = e^{ \lambda t }
$$
Solve for $D$:
$$
	D = \sum_{n=0}^{\infty} \frac{t^{n}(nc\lambda ^{n-1})}{n!} = c \sum_{n=0}^{\infty} \frac{t^{n}\lambda ^{n-1}}{(n-1)!} = cte^{ \lambda t }
$$
I conclude, therefore, that:
$$
	\begin{bmatrix}
	C & D \\
	E & G
	\end{bmatrix} = \begin{bmatrix}
	e^{ \lambda t } & cte^{ \lambda t } \\
	0 & e^{ \lambda t }
	\end{bmatrix} = e^{ \lambda t } \begin{bmatrix}
	1 & ct \\
	0 & 1
	\end{bmatrix}
$$
- Not going to check if this is right, because I am reviewing. I already did that previously
---
2.
$$
	e^{ At } \begin{bmatrix}
	x_{0} \\
	y_{0}
	\end{bmatrix} = \begin{bmatrix}
	e^{ \lambda t } & cte^{ \lambda t } \\
	0 & e^{ \lambda t }
	\end{bmatrix} \begin{bmatrix}
	x_{0} \\
	y_{0}
	\end{bmatrix} = e^{ \lambda t } \begin{bmatrix}
	x_{0}+y_{0}ct \\
	y_{0}
	\end{bmatrix}
$$
Therefore have the system of equations:
$$
	\begin{align}
	x(t) & = (x_{0}+y_{0}ct)e^{ \lambda t } \\
	y(t) & = y_{0}e^{ \lambda t }
	\end{align}
$$
For $\lambda=2$ and $c=3$: The solution diverges to infinity, depending on the value of $y_{0}$. If $y_{0}<0$, it diverges to $(-\infty, -\infty)$. If $y_{0}>0$ it diverges to $(\infty, \infty)$. This behaviour corresponds with an unstable fixed point.

For $\lambda=2$ and $c=-3$: The solution diverges to $(-\infty, \infty)$ when $y_{0}>0$ and to $(\infty, -\infty)$ when $y_{0}<0$. This still corresponds with an unstable fixed point
- When $y_{0}=0$, it diverges to $(\infty, 0)$ or $(-\infty, 0)$, depending on the value of $x_{0}$

For $\lambda=-2$ and $c=2$: The origin corresponds with a stable fixed point.

Specifically, because $A$ has just one eigenvalue, this is a degenerate node.

---
3.
The index of stable and unstable fixed points is 1.

---
4.
$$
	I_{C} = \frac{1}{2\pi} \oint_{C} \frac{f \, dg-g \,df}{f^{2}+g^{2}}
$$
On the vector field $\dot{x}=f(x, y)$ and $\dot{y}=g(x, y)$.

Specifically, for this system, we have:
$$
	\begin{bmatrix}
	\dot{x} \\
	\dot{y}
	\end{bmatrix} = \begin{bmatrix}
	\lambda & c \\
	0 & \lambda
	\end{bmatrix} \begin{bmatrix}
	x \\
	y
	\end{bmatrix}
$$
Which results in the system of equations:
$$
	\begin{align}
	\dot{x} & = \lambda x+cy \\
	\dot{y} & = \lambda y
	\end{align}
$$
Therefore:
$$
	f(x, y) = \lambda x+cy \qquad g(x, y) = \lambda y
$$
So,
$$
	df=\lambda \,dx + c\,dy \qquad dg=\lambda\,dy
$$
$$
	\frac{f \, dg-g \,df}{f^{2}+g^{2}} = \frac{(\lambda x+cy)(\lambda\,dy) - (\lambda y)(\lambda\,dx+c\,dy)}{(\lambda x+cy)^{2}+(\lambda y)^{2}} = \frac{\lambda^{2}x\,dy-\lambda^{2}y\,dx}{(\lambda x+cy)^{2}+(\lambda y)^{2}}
$$
$$
	= \lambda^{2} \frac{x\,dy-y\,dx}{(\lambda x+cy)^{2}+(\lambda y)^{2}}
$$
This can be split into the integrals:
$$
	I_{C} = \frac{\lambda^{2}}{2\pi} \left[ \oint_{C} \frac{x\,dy}{(\lambda x+cy)^{2}+(\lambda y)^{2}} - \oint_{C} \frac{y\,dx}{(\lambda x+cy)^{2}+(\lambda y)^{2}} \right]
$$
- The integrals from here are not particularly exciting. So I'm not going to do them again
- The results it that the index is 1. I remember when I did it originally
---
5.
Because the fixed points are originally degenerate nodes, it is possible that after a nonlinearity is added, they transform into a stable/unstable node or stable/unstable spiral.
- I couldn't figure out an example in my original answer, check the answer key later
# Question 6
---
a.
The reproduction is modelled by $aR$, is it scales exclusively with the number of rabbits

The death rate of the rabbits is $bRF$, so it scales exclusively with then number of rabbits and foxes. Rabbits never die by other means.

The death rate of the foxes is $cF$, so they exclusively die from age.

The birth rate of the foxes is $dRF$, so it is only based on the number of foxes, and how much food is available.

---
b.
This requires defining the new variables:
$$
	F=\frac{a}{b}y \qquad R=\frac{c}{d} x \qquad \tau=at \qquad \mu=\frac{c}{a}
$$
- I will not repeat this question
---
c.
The conserved quantity is found here by adding both of the dimensionless equations together:
$$
	x(1-y) + \mu y(x-1)
$$
And setting the result to 0. It's not particularly intuitive, or very enlightening.

---
d.
Find the fixed points:
$$
	x(1-y) =0 \implies x=0, y=1 \qquad \mu y(x-1)=0 \implies x=1, y=0
$$
So the fixed points are (0, 0) and (1, 1).

Jacobian:
$$
	\begin{bmatrix}
	1-y & -x \\
	\mu y & \mu(x-1)
	\end{bmatrix}
$$
For the two initial conditions, this reduces to:
$$
	\begin{bmatrix}
	1 & 0 \\
	0 & -\mu
	\end{bmatrix} \qquad \begin{bmatrix}
	0 & -1 \\
	-\mu & 0
	\end{bmatrix}
$$
The eigenvalue of the first are $1, \mu$, corresponding with a saddle fixed point. At (1, 1), there is a centre.

The eigenvectors for the saddle point are (1, 0) and (0, 1), so for any physical system that does not begin with 0 rabbits or 0 foxes, their behaviour will be governed by the centre at (1, 1). This centre necessarily implies that cycle exist in the population of both species.