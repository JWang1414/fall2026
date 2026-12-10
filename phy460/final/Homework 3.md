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
