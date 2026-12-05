# Cantor Set
Going back to the Cantor set, we claim that:
1. The Cantor set $C$ is $[0, c_{1}, c_{2},\dots c_{n}\dots]_{3}$ where $c_{i}=\{ 0, 2 \}$, $c_{i}\neq 1$
2. It is uncountable
3. It has dimension $\ln(2) /\ln(3)$

![[Pasted image 20261202121825.png]]
A visual for the Cantor set.

We begin by noticing that, in base three, everything in the first third is represented as $0.0\dots$ then $0.1\dots$ in the middle, and $0.2\dots$ in the last set.

In the following set $S_{2}$ after $S_{1}$ the same thing repeats, but an order of magnitude down. That is, it is split between $0.00\dots$, $0.01\dots$, and $0.02\dots$. This can continue infinitely.

So is this set countable? Well, suppose that it is for contradiction. Then there must be some list like:
$$
	\begin{align}
	n_{1} & = 0.c_{11}c_{12}c_{13}\dots c_{1n}\dots \\
	n_{2} & = 0.c_{21}c_{22}c_{23}\dots c_{2n}\dots \\
	n_{j} & = 0.c_{j1}c_{j2}c_{j3}\dots c_{jn}\dots \\
	\end{align}
$$
Now, suppose that we have some number $r$ defined like:
$$
	r=0.\bar{c}_{11} \bar{c}_{22} \bar{c}_{33} \dots \bar{c}_{jj} \dots
$$
Where each $\bar{c}$ is defined like:
$$
	\bar{c}_{jj} = \begin{cases}
	0 & c_{jj}=2 \\
	2 & c_{jj}=0
	\end{cases}
$$
Notice that $r$ is an element of the Cantor set, and yet is not in our countable list of the Cantor set. Which means that it must be uncountable
- This is the same proof used to show that the rational numbers are not countable
# Koch Curve
The Koch curve is recursively defined. It is initially a line, and then a spike is put in the centre. More spikes are recursively put onto the curve like:
![[Pasted image 20261202123358.png]]

What is the length of the Koch curve $S_{n}$? Well, each $S_{n}$ has $4^{n}$ pieces of lengths $3^{-n}L_{0}$. The length is therefore:
$$
	S_{n} = \left( \frac{4}{3} \right)^{n}L_{0}
$$
Which approaches infinite as $n\to \infty$. In fact, the arc length between any two points on $K$ is infinite.
- This suggests that $K$ might not be one-dimensional. However, it is clearly also not two-dimensional
# Box dimension
Say we have some set $S$ in $\mathbb{R}^{D}$. To use the box dimension, we would like to cover $S$ with boxes of size $\varepsilon$. Say $N(\varepsilon)$ be the minimal number of boxes needed to cover $S$. We define the box dimension as:
$$
	\text{dim}(S) = \lim_{ \varepsilon \to 0 } \frac{\ln N(\varepsilon)}{\ln(1 /\varepsilon)}
$$
---
Example:

Say we have some 2-D set. Something like a circle. Well, the number of boxes we need to cover this is $A /\varepsilon^{2}$. So the box dimension is:
$$
	\text{dim}(S) = \lim_{ \varepsilon \to 0 } \frac{\ln(A /\varepsilon^{2})}{\ln(1 /\varepsilon)} = \frac{\ln\varepsilon^{2}}{\ln\varepsilon}=2
$$
Exactly as we expected.

---

What about the Cantor set? Not that each recursion of the Cantor set requires $2^{n}$ pieces of size $(1 /3)^{n}$. So $S_{n}$ requires $2^{n}$ pieces of length $\varepsilon$.
$$
	N(\varepsilon) = 2^{n} \qquad \varepsilon = \left( \frac{1}{3} \right)^{n}
$$
So the box dimension of the Cantor set is:
$$
	\lim_{ n \to \infty } \frac{\ln N(\varepsilon)}{\ln(1 /\varepsilon)} = \lim_{ n \to \infty } \frac{\ln(2^{n})}{\ln(3^{n})} = \frac{\ln(2)}{\ln(3)}
$$
The Cantor set somehow has box dimension 0.666...
# Pointwise and Correlation Dimensions
This is the one we use for chaotic systems with strange attractors.

First, generate a set of many points $\vec{x}_{i}$ with $i=1\dots n$, making sure to let the the transients decay. Now, fix a point $\vec{x}$ on the attractor $A$. Let $N_{\vec{x}}(\varepsilon)$ denote the number of points $\vec{x}_{i}$ on $A$ inside a ball of radius $\varepsilon$ about $\vec{x}$.

![[Pasted image 20261205122818.png]]

Roughly speaking, $N_{\vec{x}}(\varepsilon)$ measures how frequently a typical trajectory visits an $\varepsilon$-neighbourhood of $\vec{x}$. Now, vary $\varepsilon$, as $\varepsilon$ increases, the number of points in the ball typically grows as a power law:
$$
	N_{\vec{x}} \propto \varepsilon ^{d}
$$
Where $d$ is called the *pointwise dimension* at $\vec{x}$.

Note that the pointwise dimension will have a dependence on our chosen $\vec{x}$. So, to get a better estimate of the overall dimension, average $N_{\vec{x}}(\varepsilon)$ over many difference $x$. The resulting quantity $C(\varepsilon)$ is found empirically to scale as:
$$
	C(\varepsilon) \propto \varepsilon ^{d}
$$
Where $d$ is called the correlation dimension.