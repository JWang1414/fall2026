Today we will consider the Baker's map. It is a discrete 2-D map from $[0, 1]\times[0, 1]\to\text{itself}$. It has a parameter $0<a\leq 1/2$, where if $a=1 /2$ the map is volume preserving. The volume decreases when $a<1 /2$.

The Baker's map essentially maps the repeated folding of a flat plank.
- Allegedly it is based on something Baker's often do

It is defined such that:
$$
	x_{n+1} = \begin{cases}
	2x_{n} & 0\leq x_{n}\leq 1 /2 \\
	2n_{n}-1 & 1 /2\leq x_{n}\leq 1
	\end{cases} \qquad y_{n+1} = \begin{cases}
	ay_{n} & 0\leq x_{n}\leq 1 \\
	ay_{n}+1 /2 & 1 /2\leq x_{n}\leq 1
	\end{cases}
$$
Qualitatively, a box is mapped to two horizontal strips of height $a$. Then, after the next iteration, it splits into four strips of height $a^{2}$. This continues on, resulting in $2^{n}$ strips of height $a^{n}$.

What is the box dimension of this map? Lets use discrete boxes with dimensiosn $\varepsilon=a^{n}$. The area of each box is $\varepsilon^{2}=a^{2n}$. The number $N(\varepsilon)$ is the number of boxes over $2^{n}$ stripes of width $a_{n}$ and length 1. So the number of boxes for each strip is $1 /a_{n}$ and the area of each box is $a^{2n}$.
- The total number of boxes is $2^{n} /a^{n}$. Which is the number of boxes per strip, multiplied by the number of strips

The box dimension is therefore:
$$
	\lim_{ n \to \infty } \frac{\ln(N\varepsilon)}{\ln(1 /\varepsilon)} = \lim_{ n \to \infty } \frac{\ln(2^{n} /a^{n})}{\ln(1 /a^{n})} = 1+\frac{\ln 2}{\ln(1 /a)}
$$
