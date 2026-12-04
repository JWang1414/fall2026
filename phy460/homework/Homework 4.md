# Question 1
---
1.
According to the Liouville theorem, for some vector field $\dot{\vec{x}}=\vec{v}(\vec{x})$ and volume $\Delta ^{n}$ we have:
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
Converting from Cartesian to Polar coordinates I obtain the new system of equations:
$$
	\dot{r}=0 \qquad \dot{\theta} = 1+r^{2}
$$
Putting $r$ on the $x$-axis and $\theta$ on the $y$-axis. $dr /dt=0$ so there is no change in $r$. Furthermore, to more concretely predict the evolution of $\theta$,
$$
	\frac{d\theta}{dt} = \frac{\Delta\theta}{\Delta t} = 1+r^{2} \implies \Delta\theta = \Delta t(1+r^{2})
$$
When $r=1$, $\Delta\theta=2(\Delta t)$, and when $r=2$, $\Delta\theta=5(\Delta t)$.

---
3.
The initial region is an annular sector within $1\leq r\leq 2$. The outer boundary rotates faster than the inner one, causing it to twist around the origin. This causes the shape to wrap more and more times around the origin, spreading into thinner and thinner filaments that fill the annulus. Meanwhile, the area remains constant.

---
4.
The divergence is now:
$$
	-3x^{2}-2xy-y^{2}+1 -3y^{2}+2xy-x^{2}+1
$$
$$
	-4x^{2}-4y^{2}+2 = -4(x^{2}+y^{2})+2 = 2-4r^{2}
$$
When $r<1 /\sqrt{ 2 }$ the volume will increase, and when $r>1 /\sqrt{ 2 }$ the volume will decrease. The volume of the box in part 3 will contract because the initial conditions exclusively have $r>1 /\sqrt{ 2 }$. Converting this system to polar coordinates:
$$
	\begin{align}
	\dot{r} & = r(1-r^{2}) \\
	\dot{\theta} & = r^{2}+1
	\end{align}
$$
$\dot{r}$ is positive for $0<r<1$ and negative for $r>1$. So there is an unstable spiral at $r=0$, and a stable limit cycle at $r=1$. By the Poincare-Bendixon theorem, this attractor cannot be strange, because strange attractors require at least three dimensions to exist.

The shape from part 3 now collapses into a thin ring, instead of filling the annulus.
# Question 2
![[Pasted image 20261203203338.png]]
(The version of the question from the textbook)

Recall that the Lorenz equations are:
$$
	\begin{align}
	\dot{x} & = \sigma(y-x) \\
	\dot{y} & = rx-y-xz \\
	\dot{z} & = xy-bz
	\end{align}
$$
Where $\sigma, r, b>0$ are parameters. For the provided ellipse $E$ to function as a trapping region the flow along $L(x, y, z)=C$ should always point inwards. I therefore require:
$$
	\frac{d}{dt}L(x, y, z) = 2rx \dot{x} + 2\sigma y\dot{y} + 2\sigma(z-2r)\dot{z} <0
$$
Substituting in the Lorenz equations:
$$
	\begin{align}
	2rx \left[ \sigma(y-x) \right]  + 2\sigma y\left[ rx-y-xz \right]  + 2\sigma(z-2r)\left[ xy-bz \right] & <0 \\
	2\sigma(2brz-bz^{2}-rx^{2}-y^{2}) & <0 \\
	-2\sigma(rx^{2}+y^{2}+bz^{2}-2brz)  & <0
	\end{align}
$$
Complete the square:
$$
	bz^{2}-2brz = b(z-r)^{2}+br^{2}
$$
Substitute back in:
$$
	\begin{align}
	-2\sigma(rx^{2}+y^{2}+b(z-r)^{2}-br^{2}) & <0 \\
	rx^{2}+y^{2}+b(z-r)^{2}-br^{2} & >0 \\
	rx^{2}+y^{2}+b(z-r)^{2} & > br^{2}
	\end{align}
$$
Which can be transformed into the ellipsoid condition:
$$
	\frac{x^{2}}{rb} + \frac{y^{2}}{br^{2}} + \frac{(z-r)^{2}}{r^{2}} >1
$$
I conclude that for $E$ to be a valid trapping region, choose $C$ such that
$$
	rx^{2}+\sigma y^{2} + \sigma(z-2r)^{2} = C \implies \frac{x^{2}}{rb} + \frac{y^{2}}{br^{2}} + \frac{(z-r)^{2}}{r^{2}} >1
$$
Which is always possible, provided $C$ is large enough.