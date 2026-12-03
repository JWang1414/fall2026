# Question 1
---
1.
For some vector field $\dot{\vec{x}}=\vec{v}(\vec{x})$ and volume $\Delta ^{n}$ we have:
$$
	\frac{d}{dt} \Delta ^{n}(t) = (\vec{\nabla}\cdot \vec{v}) \Delta ^{n}(t)
$$
In phase space this becomes:
$$
	\frac{dA}{dt} = (\vec{\nabla}\cdot \vec{v})A \implies \frac{1}{A} \frac{dA}{dt} = \vec{\nabla}\cdot \vec{v}
$$
The rate of change in the phase space volume is:
$$
	\frac{d\dot{x}}{dx} + \frac{d\dot{y}}{dy} = \frac{d}{dx}\left[ -y(1+x^{2}+y^{2}) \right] + \frac{d}{dy} \left[ x(1+x^{2}+y^{2}) \right]
$$
$$
	= -2xy + 2xy =0
$$
So the area remains constant.

---
2.
Polar to Cartesian coordinates:
$$
	\dot{r} = \frac{x \dot{x} + y\dot{y}}{r} \qquad \dot{\theta} = \frac{x\dot{y} - y\dot{x}}{r^{2}}
$$
$$
	\dot{x} = -y(1+x^{2}+y^{2})
$$
$$
	\dot{y} = x(1+x^{2}+y^{2})
$$
$$
	\dot{r} = \frac{1}{r} \left[ x(-y(1+x^{2}+y^{2})) + y(x(1+x^{2}+y^{2})) \right]
$$
$$
	\dot{r} = \frac{1}{r} \left[ -xy(1+r^{2})+xy(1+r^{2}) \right] =0
$$
$$
	\dot{\theta} = \frac{x(x(1+x^{2}+y^{2}))-y(-y(1+x^{2}+y^{2}))}{r^{2}} = \frac{(x^{2}+y^{2})(1+x^{2}+y^{2})}{r^{2}} = 1+r^{2}
$$
Converting from Cartesian to Polar coordinates I obtain the new system of equations:
$$
	\dot{r}=0 \qquad \dot{\theta} = 1+r^{2}
$$
Putting $r$ on the $x$-axis and $\theta$ on the $y$-axis. $dr /dt=0$ so there is no change in $r$. To roughly predict the change in $\theta$ I will use:
$$
	\frac{d\theta}{dt} = 1+r^{2} \implies \frac{\Delta\theta}{\Delta t} \approx 1+r^{2} \implies \Delta\theta \approx \Delta t(1+r^{2})
$$
- I expect that the square will "shear"
- One side will shift significantly quicker than the other, causing it to elongate

When $r=1$
$$
	\Delta\theta \approx \Delta t(1+1) = 2(\Delta t)
$$
When $r=2$
$$
	\Delta\theta \approx \Delta t(1+2^{2}) = 5(\Delta t)
$$
---
3.
In polar coordinates, the change over time is:
$$
	(1, 0) \to (1, \pi /4) \to (1, \pi /2) \to (1, \pi)
$$
$$
	(2, 0) \to (2, 5\pi /8) \to (2, 5\pi /4) \to (2, 5\pi /2)
$$
$$
	(1, \pi /4) \to (1, \pi /2) \to (1, 3\pi /4) \to (1, 5\pi /4)
$$
$$
	(2, \pi /4) \to (2, 7\pi /8) \to (2, 3\pi /2) \to (2, 11\pi /4)
$$
- In normal $(x, y)$ phase space, I believe this will initially look like an eighth of a disk around the middle. Then, this disk will progressively shear. The outer edge on the disk shifting quicker than the inner edge.
---
4.
$$
	\begin{align}
	\dot{x} & = -y(1+x^{2}+y^{2}) + x(1-x^{2}-y^{2}) \\
	\dot{y} & = x(1+x^{2}+y^{2}) + y(1-x^{2}-y^{2})
	\end{align}
$$
The divergence is now:
$$
	-3x^{2}-2xy-y^{2}+1 -3y^{2}+2xy-x^{2}+1
$$
$$
	-4x^{2}-4y^{2}+2 = -4(x^{2}+y^{2})+2 = 2-4r^{2}
$$
The rate of change in the volume is now dependent on the radius, or distance from the origin. When $r<1 /\sqrt{ 2 }$ the volume will increase, and when $r>1 /\sqrt{ 2 }$ the volume will decrease.
- The volume of the box in part 3 will contract. The initial conditions exclusively have $r>1 /\sqrt{ 2 }$.

Nullclines:
$$
	y(1+x^{2}+y^{2}) = x(1-x^{2}-y^{2}) \implies \frac{x}{y} \frac{1-x^{2}-y^{2}}{1+x^{2}+y^{2}} =1
$$
$$
	x(1+x^{2}+y^{2})=-y(1-x^{2}-y^{2}) \implies -\frac{y}{x} \frac{1-x^{2}-y^{2}}{1+x^{2}+y^{2}} =1
$$
Jacobian
$$
	\begin{bmatrix}
	1-3x^{2}-2xy-y^{2} & -1-x^{2}-2xy-3y^{2} \\
	1+3x^{2}-2xy+y^{2} & 1-x^{2}+2xy-3y^{2}
	\end{bmatrix}
$$
At the origin where the two nullclines intersect this becomes:
$$
	\begin{bmatrix}
	1 & -1 \\
	1 & 1
	\end{bmatrix}
$$
Which has eigenvalues $\lambda=1\pm i$. So the origin is most likely a repelling spiral.

Polar to Cartesian coordinates:
$$
	\dot{r} = \frac{x \dot{x} + y\dot{y}}{r} \qquad \dot{\theta} = \frac{x\dot{y} - y\dot{x}}{r^{2}}
$$
$$
	\dot{r} = \frac{x(-y(1+x^{2}+y^{2}) + x(1-x^{2}-y^{2}))+y(x(1+x^{2}+y^{2}) + y(1-x^{2}-y^{2}))}{r}
$$
$$
	= \frac{-x^{4}-2x^{2}y^{2}-y^{4}+x^{2}+y^{2}}{r} = \frac{r^{2}-r^{4}}{r} = r-r^{3} = r(1-r^{2})
$$
$$
	\dot{r} = r(1-r)(1+r)
$$
$$
	\dot{\theta} = \frac{x(x(1+x^{2}+y^{2}) + y(1-x^{2}-y^{2}))-y(-y(1+x^{2}+y^{2}) + x(1-x^{2}-y^{2}))}{r^{2}}
$$
$$
	= \frac{x^{4}+2x^{2}y^{2}+y^{4}+x^{2}+y^{2}}{r^{2}} = \frac{r^{4}+r^{2}}{r^{2}} = r^{2}+1
$$
$$
	\begin{align}
	\dot{r} & = r(1-r)(1+r) \\
	\dot{\theta} & = r^{2}+1
	\end{align}
$$
This reveals that there is an attracting limit cycle at $r=1$.
- Attracting set of zero volume
- Volumes will contract on the limit cycle because $1>1 /\sqrt{ 2 }$
- This is presumably because as a volume approaches this limit cycle, it will similarly contract into a line with zero volume
- I do not think this is a strange attractor. Because it does not exhibit the same fractal geometry that strange attractors do
