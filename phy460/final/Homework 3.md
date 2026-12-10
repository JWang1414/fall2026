# Question 1
---
1.
$$
	\dot{y} + \alpha \lvert y \rvert y + \sin x = \Gamma \implies \dot{y} = \Gamma-\alpha \lvert y \rvert y - \sin x
$$
$$
	\begin{align}
	\dot{x} & = y \\
	\dot{y} & = \Gamma-\alpha \lvert y \rvert y-\sin x
	\end{align}
$$
Fixed points will appear when $y=0$ and:
$$
	0=\Gamma-\alpha \lvert y \rvert y-\sin x=\Gamma-\sin x \implies \sin x=\Gamma
$$
Fixed point locations are $\sin x=\Gamma$ and $y=0$. There are infinite fixed points.

Linearize the system:
$$
	\begin{bmatrix}
	0 & 1 \\
	-\cos x & -2\alpha \lvert y \rvert 
	\end{bmatrix}
$$
Substitute in $y=0$:
$$
	\begin{bmatrix}
	0 & 1 \\
	-\cos x & 0
	\end{bmatrix}
$$
Which has the eigenvalues $\lambda=\pm i\sqrt{ \cos x }$. So this is a linear centre. In the simplest case where $x=\arcsin(\Gamma)$, the eigenvalues become $\lambda=\pm i(1-\Gamma^{2})^{1/4}$.

---
2a.
Notice that:
$$
	\frac{du}{dt} = \frac{1}{2} \frac{d}{dt}(\dot{x})^{2}= \dot{x} \ddot{x}
$$
Therefore:
$$
	\frac{du}{dx} = \frac{du}{dt} \frac{dt}{dx} = \dot{x}\ddot{x} \frac{dt}{dx} = \ddot{x} \frac{dx}{dt} \frac{dt}{dx} = \ddot{x}
$$
As needed.

---
2b.
The method to solve this question is honestly very involved, and I do not think something nearly this complex will appear on the final
$$
	u(x) = \frac{\Gamma}{2\alpha} - \frac{2\alpha \sin x-\cos x}{4\alpha^{2}+1}
$$
---
2c.
$\Gamma_{c}(\alpha)$ will be the value of $\Gamma$ when $u(x)=0$.
$$
	\frac{\Gamma}{2\alpha} - \frac{2\alpha \sin x-\cos x}{4\alpha^{2}+1} =0 \implies \frac{\Gamma}{2\alpha}=\frac{2\alpha \sin x-\cos x}{4\alpha^{2}+1}
$$
Solve for the minimum value of $2\alpha \sin x-\cos x$.
$$
	\frac{d}{dx}2\alpha \sin x-\cos x = 2\alpha \cos x+\sin x=0
$$
$$
	x=\pi n-\arctan(2\alpha) \qquad n \in \mathbb{Z}
$$
Choose $n=0$ for the simplest answer. Which results in:
$$
	-\frac{4\alpha^{2}}{\sqrt{ 4\alpha^{2}+1 }} - \frac{\sqrt{ 4\alpha^{2}+1 }}{4\alpha^{2}+1}=-\frac{4\alpha^{2}+1}{\sqrt{ 4\alpha^{2}+1 }}=-\sqrt{ 4\alpha^{2}+1 }
$$
Therefore:
$$
	\frac{\Gamma}{2\alpha} = -\frac{\sqrt{ 4\alpha^{2}+1 }}{4\alpha^{2}+1} = -\frac{1}{\sqrt{ 4\alpha^{2}+1 }}
$$
Taking the absolute value, I conclude that:
$$
	\Gamma_{c}(\alpha) = \frac{2\alpha}{\sqrt{ 4\alpha^{2}+1 }}
$$
# Question 2
---
a.
$r=r_{0}\implies \ddot{r}=0$. So this system of equations is now:
$$
	\frac{h^{2}}{mr_{0}^{3}}-k=0 \qquad \omega_{\theta}=\frac{h}{mr_{0}^{2}}
$$
$$
	\frac{h^{2}}{mr_{0}^{3}}=k \implies r_{0}^{3}=\frac{h^{2}}{mk} \implies r_{0}=\left( \frac{h^{2}}{mk} \right)^{1/3}
$$
$$
	\omega_{\theta} = \frac{h}{m} \frac{1}{r_{0}^{2}} = \frac{h}{m} r_{0}^{-2} = \frac{h}{m} \left( \frac{h^{2}}{mk} \right)^{-2/3} = \left( \frac{k^{2}}{mh} \right)^{1/3}
$$
I conclude that:
$$
	r_{0}=\left( \frac{h^{2}}{mk} \right)^{1/3} \qquad \omega_{\theta} = \left( \frac{k^{2}}{mh} \right)^{1/3}
$$
---
b.
$$
	\begin{align}
	\dot{r} & =v \\
	\dot{v} & = \frac{h^{2}}{m^{2}r^{3}}-\frac{k}{m}
	\end{align}
$$
$$
	\begin{bmatrix}
	0 & 1 \\
	-\frac{3h^{2}}{m^{2}r^{4}} & 0
	\end{bmatrix}
$$
The eigenvalues are:
$$
	\lambda=\pm \frac{i\sqrt{ 3 }h}{mr^{2}}
$$
The frequency of small radial oscillations is therefore:
$$
	\omega_{r} = \frac{\sqrt{ 3 }h}{mr_{0}^{2}}
$$
---
c.
$$
	\frac{\omega_{r}}{\omega_{\theta}} = \frac{\sqrt{ 3 }h}{mr_{0}^{2}} \left( \frac{h}{mr_{0}^{2}} \right)^{-1} = \sqrt{ 3 }
$$
Irrational winding number. Therefore there is quasiperiodic motion

---
d.
The argument that the textbook uses here is that the periodic motion occurs on a torus with $\omega_{\theta}$ on one axis, and $\omega_{r}$ on the other. Therefore the motion is never chaotic. However, this was marked incorrect. So I should check the answers.

---
e.
The example provided by the textbook is a system of two masses connected by a string. One mass is hung under a frictionless table, and the other is set to rotate on that fictionless table.
