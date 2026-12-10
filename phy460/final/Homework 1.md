# Question 1
---
1.
$$
	\dot{N}=-aN\ln(bN)
$$
There is an attracting or repelling fixed point, depending on the value of $a$. The position of the fixed point is dependent on $b$.

The fixed points are located at:
$$
	-aN\ln (bN)=0 \implies N=0, \ln(bN)=0
$$
Which is,
$$
	\ln(bN)=0 \implies bN=1\implies N=b^{-1}
$$
So there are two fixed points at $N=0, b^{-1}$. These fixed points are attracting or repelling depending on the value of $a$.
- When $a>0$ $N=0$ is unstable, and $N=b^{-1}$ is stable. Otherwise, the stabilities flip
---
3.
Linearize:
$$
	\frac{d\dot{N}}{dN} = -a(\ln(bN)+1)
$$
Fixed points appear at $N=0$ and $N=b^{-1}$.
$$
	-a(\ln(0)+1) = -a\cdot-\infty=a\cdot \infty
$$
$$
	-a(\ln(1)+1) = -a(0+1)=-a
$$
So the characteristic time scales are:
$$
	\frac{1}{a\cdot \infty}=0\qquad \frac{1}{\lvert -a \rvert } = \frac{1}{a}
$$
---
4.
$$
	x-x^{3} = x(1-x^{2})
$$
Has three fixed points at $x=0,\pm 1$. The fixed point at $x=0$ is unstable, and the two at $\pm 1$ are stable. Linearize:
$$
	\frac{d\dot{x}}{dx} = 1-3x^{2}
$$
The characteristic time scales are:
$$
	\frac{1}{\lvert 1-3x^{2} \rvert } = \frac{1}{\lvert 1-0 \rvert }=1
$$
$$
	\frac{1}{\lvert 1-3(\pm 1)^{2} \rvert } = \frac{1}{\lvert 1-3 \rvert }=\frac{1}{2}
$$

$$
	\dot{x}=1+\frac{1}{2}\cos x
$$
Does not appear to have any fixed points, because $\dot{x}$ is always positive. The characteristic time scale will, however, oscillate.
$$
	\frac{d\dot{x}}{dx} = \frac{1}{2}(-\sin x)=-\frac{1}{2}\sin x
$$
Characteristic time scale:
$$
	\left\lvert  -\frac{1}{2}\sin x  \right\rvert ^{-1} = \left\lvert  \frac{2}{\sin x}  \right\rvert
$$
- Interesting that it will periodically jump to infinity

$$
	e^{ x }-\cos x
$$
Fixed points at:
$$
	e^{ x }=\cos x
$$
- This will have periodic fixed points, but without a regular period
- They will swap between stable and unstable
Solve for the characteristic time scale:
$$
	\frac{1}{\lvert e^{ x }+\sin x \rvert }
$$
Which looks quite strange.
# Question 3
---
a.
$$
	\dot{S}+\dot{I}+\dot{R} = -\beta SI + \beta SI-\alpha I + \alpha I=0
$$
Therefore $S+I+R$ is some constant, like $N$.

---
b.
Compute $S(t)$
$$
	\frac{dS}{dt}=-\beta SI \implies \frac{1}{S} \, dS = -\beta I \, dt
$$
$$
	\ln S = -\beta It \implies S(t) = S_{0}e^{ -\beta It }
$$
Compute $R(t)$
$$
	\frac{dR}{dt} = \alpha I \implies R(t) = \alpha It
$$
Substitute $It$ from one into the other
$$
	It = \frac{R(t)}{\alpha}
$$
$$
	S(t) = S_{0}e^{ -\beta R(t)/\alpha }
$$
As needed.

---
c.
From part a we have:
$$
	S+I+R=N \implies I = N-S-R
$$
Therefore,
$$
	\dot{R} = \alpha I = \alpha(N-R-S)
$$
Substituting in the result from part b
$$
	\dot{R} = \alpha(N-R-S_{0}e^{ -\beta R(t)/\alpha })
$$
---
d.
Going back to my old answers, it requires the use of the following variables:
$$
	u=\frac{\beta}{\alpha}R(t) \qquad \tau= \beta S_{0}t \qquad a=\frac{N}{S_{0}} \qquad b=\frac{\alpha}{\beta S_{0}}
$$
- I will not repeat this part.
---
e.
$S_{0}$ is the initial number of susceptible people. Since $N=S+I+R$, $N$ is trivially greater or equal to $S_{0}$. Therefore $a=N /S_{0}\geq 1$.

$\alpha$, $\beta$, and $S_{0}$ are all positive constants, and so $b$ must necessarily also be a positive constant.

---
f.
$$
	a-bu-e^{ -u } =0 \implies a-bu=e^{ -u }
$$
There will always be two fixed points. One $u\leq0$ and one $u\geq0$. It is possible for just one semi-stable fixed point to exist if $a=1$ and $b=1$.

This semi-stable fixed point will undergo a saddle-node bifurcation, splitting into a stable and unstable node. The fixed point $u\leq 0$ is unstable, and the fixed point $u\geq 0$ is stable.

---
g.
From the definition of $u$:
$$
	u=\frac{\beta}{\alpha}R(t) \implies \dot{u} = \frac{\beta}{\alpha}\dot{R}(t)
$$
So the peak will occur at the same time.

Furthermore $\dot{R}=\alpha I$, so the peaks of all three will occur at the same time.

---
h.
The behaviour of $\dot{u}$ is roughly adjacent to $du /d\tau$.
$$
	\frac{d^{2}u}{d\tau^{2}} = \frac{d}{d\tau}(a-bu-e^{ -u }) = -b \frac{du}{d\tau} + e^{ -u } \frac{du}{d\tau} = \frac{du}{d\tau}(e^{ -u }-b)
$$
The critical points of $du /d\tau$ therefore occur when:
$$
	\frac{du}{d\tau}(e^{ -u }-b) =0
$$
Which are at the fixed points, and at $u=\ln(1 /b)$. There is therefore just one maximum or minimum candidate, which happens at $u=\ln(1 /b)$.

At $t=0$, assume $R=0$ and therefore $u=0$. Then,
$$
	(a-bu-e^{ -u })(e^{ -u }-b) = (a-1)(1-b)
$$
Since $a\geq 1$, this is positive under the condition that $b<1$. I conclude that $\dot{u}$ is increasing at $t=0$, and reaches some maximum at $t_\text{peak}=\ln(1 /b)>0$. Which is positive because $b<1$.

$\dot{u}$ must decay to zero because one of the roots of $du /d\tau$ is a stable fixed point. This fixed point is the one where $u>0$. $t_\text{peak}$ must be between these two roots, otherwise there must necessarily be another critical point.

The behaviour is, roughly speaking, beginning at $t=0$, increasing until $t_\text{peak}$, and then dropping down to 0 some time afterwards.

---
i.
If $b>0$ then $d^{2}u /d\tau^{2}<0$ at $t=0$. $du /d\tau$ will be decreasing for all time, so the maximum is trivially at $t=0$.
- Also, from my previous answers, $\ln(1 /b)<0$, so there is no maximum $t_\text{peak}>0$.

---
j.
When the infection rate is high enough that it exceeds the removal rate.
