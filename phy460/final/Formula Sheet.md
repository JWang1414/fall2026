## 1. Framework: flows, fixed points, linearization
### 1.1 Linear stability in 1D

Expand near $x^*$: $\dot{x}\approx v'(x^*)(x-x^*)$, so
$$x(t)-x^*=(x_0-x^*)\,e^{v'(x^*)t}.$$
- $v'(x^*)<0$: attracting/stable. $v'(x^*)>0$: repelling/unstable.
- **Characteristic time scale:** $\tau=\dfrac{1}{\lvert v'(x^*)\rvert}$.
- $v'(x^*)=0$: linear analysis inconclusive. If $v\propto (x-x^*)^2$ locally, the point is **semi-stable** (stable one side, unstable the other).
### 1.2 Existence, uniqueness, finite-time blow-up
Uniqueness on an interval holds if $v$ is smooth and **Lipschitz**:
$$\lvert v(x)-v(y)\rvert\le k\lvert x-y\rvert .$$
Time to fall into a fixed point:
$$\Delta t=\int_{x}^{x^*}\frac{dx'}{v(x')}.$$
If $v\approx\alpha\lvert x-x^*\rvert^{\beta}$, then $\Delta t\propto\lvert x-x^*\rvert^{1-\beta}$:
- $\beta<1$: reaches $x^*$ in **finite** time $\Rightarrow$ non-unique (can sit there forever, or arrive, or leave).
- $\beta\ge1$: infinite time $\Rightarrow$ unique.
### 1.3 Potentials / gradient systems
If $\dot{x}=-V'(x)$, fixed points are extrema of $V$: minima stable, maxima unstable, inflection (with $V'=0$) semi-stable. This is a "particle rolling in a landscape" with infinite damping. **A 1D flow can never oscillate** (no periodic orbits): it is monotone between fixed points.
In $\mathbb{R}^n$, if $\vec{v}=\nabla\phi$ (or $=-\nabla V$), there are **no closed orbits**: $V$ strictly increases/decreases along trajectories.
### 1.4 Linearization in $n$ dimensions
At a fixed point,
$$\dot{\vec{\delta}}=J(\vec{x}^*)\vec{\delta},\qquad J_{ij}=\frac{\partial v_i}{\partial x_j}\Big|_{\vec{x}^*}.$$
If all $\mathrm{Re}\,\lambda\neq0$ (**hyperbolic**), the linearization decides stability and the qualitative phase portrait (Hartman–Grobman).
**Matrix exponential toolkit.**
$$e^{At}=\sum_{n=0}^{\infty}\frac{A^nt^n}{n!},\qquad \vec{x}(t)=e^{At}\vec{x}(0).$$
If $A$ is diagonalizable with eigenvectors $\vec{v}_k$:
$$\vec{x}(t)=\sum_k c_k e^{\lambda_k t}\vec{v}_k .$$
Complex pair $\lambda=\lambda'+i\lambda''$, $\vec{v}=\vec{v}'+i\vec{v}''$:
$$\vec{x}(t)=e^{\lambda't}\Bigl[\alpha\bigl(\cos\lambda''t\,\vec{v}'-\sin\lambda''t\,\vec{v}''\bigr)+\beta\bigl(\sin\lambda''t\,\vec{v}'+\cos\lambda''t\,\vec{v}''\bigr)\Bigr].$$
$\lambda'$ sets growth/decay, $\lambda''$ sets rotation (spirals).
Degenerate node ($A=\bigl(\begin{smallmatrix}\lambda&c\\0&\lambda\end{smallmatrix}\bigr)$, one eigenvector):
$$e^{At}=e^{\lambda t}\begin{pmatrix}1&ct\\0&1\end{pmatrix},\qquad
\begin{pmatrix}x\\y\end{pmatrix}=e^{\lambda t}\begin{pmatrix}x_0+cy_0t\\y_0\end{pmatrix}.$$
## 2. Classification of 2D fixed points
### 2.1 Trace–determinant classification
For $\dot{\vec x}=A\vec x$, $\tau=\operatorname{tr}A$, $\Delta=\det A$:
$$\lambda^2-\tau\lambda+\Delta=0,\qquad \lambda_\pm=\frac{\tau\pm\sqrt{\tau^2-4\Delta}}{2},\qquad \tau=\lambda_1+\lambda_2,\ \ \Delta=\lambda_1\lambda_2 .$$

| Condition                   | Eigenvalues          | Phase portrait                               | Index |
| --------------------------- | -------------------- | -------------------------------------------- | ----- |
| $\Delta<0$                  | real, opposite signs | **saddle** (always unstable)                 | $-1$  |
| $\Delta>0,\ \tau^2>4\Delta$ | real, same sign      | **node**; stable if $\tau<0$                 | $+1$  |
| $\Delta>0,\ \tau^2=4\Delta$ | equal real           | **degenerate node** / **star**               | $+1$  |
| $\Delta>0,\ \tau^2<4\Delta$ | complex              | **spiral (focus)**; stable if $\tau<0$       | $+1$  |
| $\tau=0,\ \Delta>0$         | purely imaginary     | **centre** (Liapunov stable, not attracting) | $+1$  |

- Star: $A\propto I$ (or symmetric with equal eigenvalues) — all directions equivalent.
- Degenerate node: not symmetric, single eigenvector; flow still "bends" toward that line.
- $\Delta=0$: at least one zero eigenvalue — non-hyperbolic, needs nonlinear analysis.
### 2.2 Stability vocabulary
- **Attracting:** trajectories starting close enough end at $x^*$ (the set of such points is the **basin of attraction**).
- **Liapunov stable:** trajectories starting close stay close for all time.
- **Asymptotically stable** = attracting **and** Liapunov stable.
- Neither property implies the other (a stable limit cycle can be attracting but not Liapunov stable if nearby trajectories first swing far around it).
### 2.3 When linearization is not enough
- Centre ($\tau=0$): can become a stable or unstable spiral under nonlinear terms.
- Degenerate node / star: can become node or spiral; a saddle ($\Delta<0$) cannot appear because index would change.
- Test with polar coordinates:
$$\dot r=\frac{x\dot x+y\dot y}{r},\qquad \dot\theta=\frac{x\dot y-y\dot x}{r^2}.$$
- Test with a first integral / energy: if $E(x,y)$ with $\dot E=0$ and $E$ has a strict minimum at $x^*$, then $x^*$ is a nonlinear centre.

**Reduction of order.** Any $n$th-order ODE becomes a first-order system: e.g. $\ddot x=f(x,\dot x)\Rightarrow \dot x=y,\ \dot y=f(x,y)$ (pendulum, Duffing, van der Pol).
## 3. Bifurcations (1D and 2D)
A bifurcation is a qualitative change in the phase portrait as a parameter $r$ varies: fixed points are created, destroyed, or exchange stability. Generic types in 1D are **saddle-node**, **transcritical**, **pitchfork**; in 2D the same three occur (via nullclines) together with the **Hopf** bifurcation (§3.6–3.8).
### 3.1 The three elementary bifurcations

| Name                    | Normal form            | Fixed points                              | Bifurcation value & behaviour                            |
| ----------------------- | ---------------------- | ----------------------------------------- | -------------------------------------------------------- |
| Saddle-node (fold)      | $\dot x=r+x^2$         | $x^*=\pm\sqrt{-r}$ for $r<0$              | $r_c=0$: pair born/annihilated; one stable, one unstable |
| Transcritical           | $\dot x=rx-x^2=x(r-x)$ | $x^*=0,\ r$                               | $r_c=0$: the two FPs collide and **exchange stability**  |
| Supercritical pitchfork | $\dot x=rx-x^3$        | $x^*=0$; $\pm\sqrt r$ if $r>0$            | $r_c=0$: one stable FP $\to$ two stable $+$ one unstable |
| Subcritical pitchfork   | $\dot x=rx+x^3-x^5$    | $x^*=0$; $x^2=\tfrac{1\pm\sqrt{1+4r}}{2}$ | outer branches for $r>-\tfrac14$; jumps & hysteresis     |

Notes:
- **Saddle-node:** $f=f_x=0$, $f_{xx}\neq0$. Near threshold the FP moves like $\sqrt{r_c-r}$ (slow, characteristic of a "bottleneck").
- **Transcritical:** $f=f_x=0$, $f_{xr}\neq0$. Often from $\dot x=xg(x)$, $g(0)=r-r_c$. Always has the "trivial" FP $x=0$.
- **Pitchfork:** requires symmetry $f(-x)=-f(x)$ ($Z_2$). Supercritical = cubic term stabilizing, smooth onset. Subcritical = cubic destabilizing, quintic needed to restabilize, gives **bistability and hysteresis**.
- **Index bookkeeping** (see §4): saddle-node creates $+1$ and $-1$ (sum $0$); pitchfork splits one $+1$ into $+1,+1,-1$ (sum $+1$); index is conserved.
### 3.2 How to diagnose a bifurcation from $f(x;r)$
1. Set $f=0$ (fixed points) and $f_x=0$ (marginal stability) and solve simultaneously for $(x_c,r_c)$.
2. Check non-degeneracy: $f_{xx}\neq0$ (saddle-node), $f_{xr}\neq0$ (transcritical), $f_{xxx}\neq0$ (pitchfork).
3. Expand $f$ in a Taylor series about $(x_c,r_c)$ and match a normal form.
Useful pattern: $\dot x=r-\cosh x$ has a saddle-node at $r=1$; $\dot x=r^2-x^2$ is transcritical at $r=0$; $\dot x=x(r-e^x)$, $\dot x=rx-\ln(1+x)$ are transcritical at $r=1$; $\dot x=x+\tanh(rx)$ is a subcritical pitchfork at $r=-1$; $\dot x=rx+x^3/(1+x^2)$ is a subcritical pitchfork at $r=0$ (outer branches escape to $\pm\infty$ as $r\to-1$).
### 3.3 Flows on the circle
$\dot\theta=f(\theta)$, $\theta\in[0,2\pi)$ (periodic). Fixed points $f(\theta^*)=0$; stable if $f'(\theta^*)<0$, unstable if $f'>0$.
- No fixed points $\Rightarrow$ a **periodic orbit** winding around, period $T=\int_0^{2\pi}\frac{d\theta}{f(\theta)}$.
- Fixed points must be born/destroyed in pairs (saddle-node on the circle), e.g. $\dot\theta=\Gamma-\sin\theta$: for $\lvert\Gamma\rvert<1$ stable+unstable pair, at $\lvert\Gamma\rvert=1$ they merge and disappear, leaving a running solution.
- Examples: $\dot\theta=\sin^3\theta$ (unstable at $0$, stable at $\pi$); $\dot\theta=\sin\theta+\cos\theta$ (stable $3\pi/4$, unstable $7\pi/4$); $\dot\theta=\sin(k\theta)$ (period $2\pi/k$).
- **Pendulum + spring:** $\dot\theta=\gamma-\sin\theta-\kappa\theta$ is not periodic on the circle (the spring term is not), but for $\kappa>0$ the spring balances the drive; as $\gamma$ varies, stable/unstable pairs are born in saddle-nodes and the pendulum settles to a fixed point.
### 3.4 Ising model / mean-field phase transition
$$H=-J\sum_{\langle ij\rangle}s_is_j-h\sum_i s_i,\qquad s_i=\pm1,\qquad M=\Bigl\langle\tfrac1N\sum_i s_i\Bigr\rangle .$$
Order parameter $x=M$ breaks $Z_2$. Free energy
$$V(x)=-\frac r2x^2+\frac{x^4}{4},\qquad \dot x=-V'(x)=rx-x^3\quad(\text{supercritical pitchfork}).$$
With $r\propto T_c-T$: one minimum above $T_c$, two below — spontaneous symmetry breaking. External $h$ adds $-hx$ and biases one state.

Mean field on a hypercubic lattice (coordination number $z=2d$ in $d$ dimensions):
$$\langle s\rangle=\tanh\!\Bigl(\frac{2Jd}{k_BT}\langle s\rangle\Bigr),\qquad \frac{2Jd}{k_BT_c}=1\ \Rightarrow\ k_BT_c=2Jd .$$
Mean-field $k_BT_c=4J$ (2D), $6J$ (3D); exact $2.269J$ (2D, Onsager), $\approx4.51J$ (3D). For $T<T_c$ the $\tanh$ line has 3 intersections $\Rightarrow$ nonzero magnetization.
### 3.5 Bifurcations in 2D (nullclines)
Draw the **nullclines** ($\dot x=0$, $\dot y=0$); fixed points are their intersections. As a parameter moves a nullcline, intersections appear/annihilate — the same saddle-node/transcritical/pitchfork story as 1D, but now embedded in the plane.
- **Duffing-type oscillator** $\ddot x+b\dot x-kx+x^3=0$: with $y=\dot x$, $\dot y=kx-x^3-by$; nullcline $y=x(k-x^2)/b$ ⇒ pitchfork at $k=0$ ($x^*=0,\pm\sqrt k$). Jacobian has $\tau=-b$, $\Delta=3x^2-k$: saddle at $0$ for $k>0$, nodes/spirals at $\pm\sqrt k$.
- **Radial bifurcation:** $\dot r=r(\mu-\sin r)$, $\dot\theta=1$ has $r=0$ always, plus infinitely many FPs $r=\arcsin\mu+2\pi n$ for $\lvert\mu\rvert<1$; saddle-node cascades at $\mu=\pm1$.
### 3.6 Hopf bifurcation
Normal form (polar):
$$\dot r=\mu r-r^3,\qquad \dot\theta=\omega+br^2 .$$
Cartesian linearization at the origin:
$$\begin{pmatrix}\dot x\\\dot y\end{pmatrix}
=\begin{pmatrix}\mu&-\omega\\ \omega&\mu\end{pmatrix}
\begin{pmatrix}x\\y\end{pmatrix},\qquad \lambda_\pm=\mu\pm i\omega .$$
- $\mu<0$: stable spiral, no limit cycle. $\mu>0$: unstable spiral enclosed by a stable limit cycle of radius $r=\sqrt\mu$.
- At $\mu=0$: eigenvalues cross the imaginary axis, $\mathrm{Re}\,\lambda$ changes sign. Limit cycle amplitude grows like $\sqrt{\mu-\mu_c}$.
- Frequency at birth: $\omega\approx\mathrm{Im}\,\lambda\big|_{\mu_c}$, period $T\approx2\pi/\mathrm{Im}\,\lambda$.
- **Subcritical** Hopf ($\dot r=\mu r+r^3-r^5$): unstable limit cycle, bistability, hysteresis, dangerous jumps.
- Generic conditions: $\lambda=\pm i\omega\neq0$ and $\frac{d}{d\mu}\mathrm{Re}\,\lambda\neq0$ (transversality).
### 3.7 Other 2D bifurcations
- **Saddle-node** (nullclines become tangent), **transcritical**, **pitchfork** — direct 1D analogues; the pitchfork needs a symmetry.
- **Homoclinic bifurcation:** a limit cycle collides with a saddle and disappears; period diverges like $\ln(1/\lvert\mu-\mu_c\rvert)$.
- *Worked example:* $\ddot x+\alpha\dot x+\sin x=\Gamma$ (over-damped pendulum / Josephson junction). Fixed points $\sin x=\Gamma$. For $\lvert\Gamma\rvert<1$: stable node/spiral + saddle. At $\lvert\Gamma\rvert=1$: saddle-node. For $\lvert\Gamma\rvert>1$: no fixed points $\Rightarrow$ a limit cycle via Poincaré–Bendixson. Homoclinic threshold from the energy balance: $\Gamma_c(\alpha)=\dfrac{2\alpha}{\sqrt{4\alpha^2+1}}$ for the variant with $\alpha\lvert y\rvert y$ damping.
- **Lorenz Hopf:** $C_\pm$ lose stability at $r_H=\dfrac{\sigma(\sigma+b+3)}{\sigma-b-1}$ (see §6).
## 4. Index theory
For a closed curve $C$ with **no fixed point on it**, let $\hat n=\vec v/\lvert\vec v\rvert$ be the direction of the field. The **index** is the number of counter-clockwise turns of $\hat n$ as $C$ is traversed counter-clockwise:
$$I(C)=\frac{1}{2\pi}\oint_C d\theta
=\frac{1}{2\pi}\oint_C\frac{v_x\,dv_y-v_y\,dv_x}{v_x^2+v_y^2}.$$
**Index of common fixed points**

| Fixed point | Index |
|---|---|
| stable / unstable node, star, degenerate node | $+1$ |
| spiral (stable or unstable) | $+1$ |
| centre | $+1$ |
| saddle | $-1$ |
| closed orbit (limit cycle) | $+1$ |
| curve enclosing no fixed point | $0$ |

For a non-degenerate (hyperbolic) fixed point, $I=\operatorname{sgn}(\det J)$. Since $\det J<0$ at a saddle, this gives $-1$.
**Properties**
1. **Topological invariance:** $I$ is unchanged by continuous deformation of $C$, as long as no fixed point crosses $C$.
2. **Additivity:** if $C$ encloses fixed points with indices $I_k$, then $I(C)=\sum_k I_k$.
3. On a closed surface, $\sum$ (indices of all zeros) $=\chi$ (Euler characteristic): $2$ for a sphere, $0$ for a torus. Hence on a torus a single fixed point is impossible, and index theory cannot be used naively on a cylinder/torus (e.g. the driven pendulum).
4. Index is conserved under bifurcation: fixed points are born/annihilated only in index-neutral combinations. A limit cycle must enclose fixed points whose indices sum to $+1$.
**Uses.** (i) Rule out limit cycles: a closed orbit must enclose net index $+1$. (ii) Rule out certain bifurcations. (iii) Identify topological defects: a map $S^1\to S^1$, $\phi(\theta)=e^{in\theta}$, has winding number $n$; kinks/domain walls in the Ising model, vortices, monopoles are classified this way. A kink ($S^0_\infty\to S^0_\text{vac}$) is **topologically protected**; a magnon (single flipped spin) is **topologically trivial** and can decay.
**Continuum version.** For $E=\int\bigl[\tfrac12(\partial_x\phi)^2+\tfrac{\lambda}{4}(\phi^2-1)^2\bigr]dx$, finite energy forces $\phi\to\pm1$ and $\partial_x\phi\to0$ at infinity. In 2D the vacuum manifold is $\lvert\phi\rvert=1$ (a circle), and configurations with $\phi\to e^{in\theta}$ as $\lvert x\rvert\to\infty$ carry winding number $n$; $n\neq0$ is topologically protected (vortex/domain wall).
## 5. Limit cycles
A **limit cycle** is an isolated closed orbit: nearby trajectories spiral onto it (stable) or away from it (unstable). Example:
$$\dot r=r(1-r),\qquad \dot\theta=1,$$
a stable circle at $r=1$ (in Cartesian: $\dot x=x(1-r)-y$, etc.).
### 5.1 Ruling limit cycles out

| Tool | Statement |
|---|---|
| Gradient/potential | If $\vec v=\nabla\phi$ (or $-\nabla V$), no closed orbits (energy monotone) |
| Lyapunov function | If $V>0$ (except at $x^*$) and $\dot V<0$ along the flow, no closed orbit |
| Dulac / Bendixson | In a simply connected $D$, if $\nabla\cdot(g\vec v)$ has one sign (and is not identically zero) for some smooth $g$, no closed orbit in $D$. $g=1$ gives Bendixson: $\nabla\cdot\vec v$ sign-definite |
| Index | A closed orbit must enclose index sum $+1$ |

*Example (tutorial):* $\dot x=x+e^{-y}$, $\dot y=-y$ has $\nabla\cdot\vec v=1-1=0$, so Bendixson is inconclusive. But its only fixed point is $(-1,0)$, a saddle (index $-1$), while a closed orbit must enclose index $+1$ — so no limit cycle.
### 5.2 Proving a limit cycle exists
**Trapping region / Poincaré–Bendixson.** Let $R$ be a closed bounded subset of the plane, $\vec f$ continuously differentiable on an open set containing $R$, $R$ contain **no fixed points**, and some trajectory starting in $R$ stay in $R$ forever. Then that trajectory approaches a closed orbit (or is one): $R$ contains a limit cycle. Corollary: **no chaos in a 2D phase plane**.
**Poincaré map.** For a flow crossing a section $\Sigma$ transversally, $P:\Sigma\to\Sigma$ maps a point to its next return. Fixed points of $P$ are closed orbits; stability of the orbit = stability of the map fixed point ($\lvert P'(y^*)\rvert<1$ stable).
- Existence: if $P(y_1)>y_1$ and $P(y_2)<y_2$ and $P$ is continuous and monotonically increasing, the graph crosses the diagonal, so $P(y^*)=y^*$.
- Uniqueness: assume two cycles, use monotonicity/no-crossing to get a contradiction.
**Energy balance trick.** For $\ddot x+\alpha\dot x+\sin x=\Gamma$ (pendulum with constant torque), define $E=\tfrac12y^2-\cos x$. Over one period,
$$\Delta E=\int_{-\pi}^{\pi}\frac{dE}{dx}\,dx=\int_{-\pi}^{\pi}(\Gamma-\alpha y)\,dx=0
\;\Rightarrow\;\int_{-\pi}^{\pi}y\,dx=\frac{2\pi\Gamma}{\alpha}.$$
This identity, together with Poincaré–Bendixson, is what proves existence and uniqueness of the limit cycle for $\lvert\Gamma\rvert>1$.
### 5.5 Quasiperiodicity & tori
Two incommensurate frequencies on a torus: $\theta_1=\omega_1t$, $\theta_2=\omega_2t$. The **winding number** $W=\omega_2/\omega_1$:
- rational $\Rightarrow$ closed orbit on the torus (periodic);
- irrational $\Rightarrow$ dense (quasiperiodic) orbit, never closes.
*Example (homework):* central force with linear potential $V=kr$ gives $r_0=(h^2/mk)^{1/3}$, $\omega_\theta=(k^2/mh)^{1/3}$, radial oscillation $\omega_r=\sqrt3\,h/(mr_0^2)=\sqrt3\,\omega_\theta$. Since $\sqrt3$ is irrational, the motion is quasiperiodic (no chaos: it lives on a 2-torus). Contrast the Kepler potential $V=-k/r$, where $\omega_r=\omega_\theta$ (closed ellipses).
## 6. Chaos, volume contraction, and the Lorenz system
### 6.1 Liouville / divergence
For a small phase-space volume $\Delta^n$,
$$\frac{d}{dt}\Delta^n=(\nabla\cdot\vec v)\,\Delta^n .$$
- $\nabla\cdot\vec v=0$: volume preserved (Hamiltonian flow, Liouville theorem).
- $\nabla\cdot\vec v>0$: expansion. $\nabla\cdot\vec v<0$: contraction.
- In 2D, area: $\dot A=(\nabla\cdot\vec v)A$.
- **Poincaré recurrence:** volume-preserving bounded maps return arbitrarily close to their initial state (perfume in a sealed room).
### 6.2 Lorenz equations

$$\dot x=\sigma(y-x),\qquad \dot y=rx-y-xz,\qquad \dot z=xy-bz,$$
with $\sigma,r,b>0$ (Prandtl number, Rayleigh number, geometric factor). $Z_2$ symmetry $(x,y,z)\to(-x,-y,z)$.
**Divergence:** $\nabla\cdot\vec v=-(\sigma+1+b)<0$ always $\Rightarrow$ 3D volumes contract; quasiperiodic tori and repellers are impossible.
**Fixed points and stability**
- Origin: linearization decouples $z$ ($\dot z=-bz$, always attracting). Remaining block $\bigl(\begin{smallmatrix}-\sigma&\sigma\\ r&-1\end{smallmatrix}\bigr)$:
$$\lambda=\frac12\Bigl[-(\sigma+1)\pm\sqrt{(\sigma-1)^2+4\sigma r}\Bigr].$$
Stable for $r<1$; at $r=1$ a **pitchfork** creates $C_\pm$ and the origin becomes a saddle (1 unstable direction).
- $C_\pm$: $x=y=\pm\sqrt{b(r-1)}$, $z=r-1$. Stable for $1<r<r_H$; at $r_H$ a **subcritical Hopf** makes them unstable and they are enclosed by a strange attractor.
**Trapping ellipsoid (homework).** With $L=rx^2+\sigma y^2+\sigma(z-2r)^2$,
$$\dot L=-2\sigma\bigl(rx^2+y^2+b(z-r)^2-br^2\bigr),$$
so $\dot L<0$ outside
$$\frac{x^2}{rb}+\frac{y^2}{br^2}+\frac{(z-r)^2}{r^2}=1 .$$
Any level set $L=C$ with $C$ large enough is a trapping region, which confines trajectories and proves the attractor is bounded.
### 6.3 Lyapunov exponents

$$|\delta(t)|\approx|\delta_0|e^{\lambda t}.$$
In $n$ dimensions there are $n$ exponents $\lambda_1\ge\dots\ge\lambda_n$ (growth rates of the principal axes of a distorted sphere). The largest governs predictability; $\sum_k\lambda_k=\langle\nabla\cdot\vec v\rangle$ (for Lorenz $=-(\sigma+1+b)$).

**Prediction horizon:** with tolerance $a$ and initial error $\delta_0$,
$$t_\text{horizon}\sim\frac1{\lambda}\ln\frac{a}{\lvert\delta_0\rvert}.$$
For Lorenz, $\lambda\approx0.9$.
### 6.4 Definitions
- **Chaos:** aperiodic long-term behaviour in a deterministic system with sensitive dependence on initial conditions (no fixed point/periodic/quasiperiodic attractor; no noise; nearby orbits diverge exponentially).
- **Attractor:** invariant set $A$ with an open basin, minimal (no proper subset has both properties).
- **Strange attractor:** attractor with sensitive dependence (fractal geometry). Needs $n\ge3$ for flows; impossible in 2D by Poincaré–Bendixson.
## 7. Maps and the logistic map
### 7.1 1D maps

$$x_{n+1}=f(x_n).$$
Fixed point $x^*=f(x^*)$; let $\lambda=f'(x^*)$. Then $\eta_{n+1}\approx\lambda\eta_n$, so
$$\eta_n=\lambda^n\eta_0,\qquad
\begin{cases}\lvert\lambda\rvert<1 & \text{stable}\\ \lvert\lambda\rvert>1 & \text{unstable}\\ \lvert\lambda\rvert=1 & \text{marginal (needs higher order)}\end{cases}$$
$\lambda=0$ is **superstable** ($\eta_n\sim\eta_0^{2^n}$). A **flip bifurcation** occurs at $\lambda=-1$ (period doubling); a saddle-node/tangent bifurcation at $\lambda=+1$.
**Cobweb:** vertical to $f$, horizontal to the diagonal, repeat. Monotone approach for $0<\lambda<1$; damped oscillation/spiral for $-1<\lambda<0$; divergence outside.
### 7.2 Logistic map
$$x_{n+1}=rx_n(1-x_n),\qquad 0\le r\le4,\ 0\le x\le1.$$
Fixed points $x^*=0$ and $x^*=1-\frac1r$ (exists for $r\ge1$). With $f'(x)=r(1-2x)$:
- $x^*=0$: $\lambda=r$; stable for $r<1$.
- $x^*=1-\frac1r$: $\lambda=2-r$; stable for $1<r<3$.
- $r=1$: **transcritical** (origin exchanges stability with $1-1/r$).
- $r=3$: **flip** ($\lambda=-1$), period-2 cycle born.

**2-cycle** ($r>3$): $p,q=\dfrac{r+1\pm\sqrt{(r-3)(r+1)}}{2r}$, fixed points of $f^2$. Multiplier
$$\lambda=f'(p)f'(q)=4+2r-r^2,$$
so the 2-cycle is stable for $3<r<1+\sqrt6\approx3.449$. It then period-doubles to 4, 8, …
**Cascade:** $r_n$ = birth of the $2^n$-cycle; $r_\infty=3.5699456\ldots$; accumulation is geometric with the **Feigenbaum ratio**
$$\delta=\lim_{n\to\infty}\frac{r_n-r_{n-1}}{r_{n+1}-r_n}=4.6692\ldots$$
and $x$-scaling $\alpha=-2.5029\ldots$ ($d_n/d_{n+1}\to\alpha$). Beyond $r_\infty$: chaos with periodic windows (e.g. period-3 near $r\approx3.83$).
### 7.3 Universality & renormalization
**Unimodal map:** smooth, concave down, single maximum. All unimodal maps have the same $\delta,\alpha$ (e.g. logistic and sine map $x_{n+1}=r\sin\pi x_n$).
Renormalization for the logistic map: with $x_n=\frac12+\frac{z_n}{r}$,
$$z_{n+1}=\lambda-z_n^2,\qquad \lambda=\frac{r^2}{4}-\frac r2 .$$
The fixed point is unstable at $\lambda=3/4$ ($r=3$). The second iterate, after rescaling $z_n\to-z_n/(2\lambda)$ and dropping $z_n^4$, is again of the same form,
$$z_{n+2}=\phi(\lambda)-z_n^2,\qquad \phi(\lambda)=-2\lambda(\lambda-\lambda^2),$$
so $z_{n+2^k}=\phi^k(\lambda)-z_n^2$. Period doubling occurs when $\phi^k(\lambda)=3/4$; iterating the (reverse) cobweb of $\phi$ gives the accumulation point and $\delta$.
## 8. Fractals and dimension
**Box dimension.** Cover a set $S\subset\mathbb{R}^D$ by $N(\varepsilon)$ boxes of side $\varepsilon$:
$$\dim_B S=\lim_{\varepsilon\to0}\frac{\ln N(\varepsilon)}{\ln(1/\varepsilon)}.$$
**Cantor set:** $C=\{\sum c_k3^{-k}:c_k\in\{0,2\}\}$; uncountable (diagonal argument); length $\to0$ but uncountably many points.
**Koch curve:** length $S_n=(4/3)^nL_0\to\infty$; arc length between any two points is infinite.
**Pointwise / correlation dimension** (for strange attractors): for a point $x$ on the attractor, $N_x(\varepsilon)\propto\varepsilon^{d}$ defines the pointwise dimension; averaging over $x$ gives $C(\varepsilon)\propto\varepsilon^{d}$, the correlation dimension. Lorenz attractor: $d\approx2.06$.
## 9. Quick diagnostic checklist

- **Classify a fixed point:** compute $J$; then $\tau,\Delta$; use the table in §2.1. Check hyperbolicity before trusting it.
- **Find bifurcations:** solve $f=0$ and $f_x=0$ (1D), or look for tangency of nullclines (2D), or $\mathrm{Re}\,\lambda=0$ (Hopf).
- **Show a fixed point is a nonlinear centre:** find a conserved $E$ with a strict minimum, or compute $\dot r$ in polar coordinates.
- **Show no limit cycle:** potential/gradient, Lyapunov function, Dulac with a clever $g$ (try $g=1$, $1/r^2$, $e^{-ax}$).
- **Show a limit cycle exists:** trapping region + no fixed point inside (Poincaré–Bendixson); or Poincaré map crossing the diagonal; or Liénard's theorem.
- **Index:** draw a small loop, count counter-clockwise turns of the arrow direction; node/centre/spiral/cycle $=+1$, saddle $=-1$, empty $=0$.
- **Chaos checklist:** $n\ge3$ for flows; negative divergence (contraction); bounded attracting set; positive largest Lyapunov exponent; aperiodic.
- **Period doubling:** $f'(x^*)=-1$; new period $2^k$; Feigenbaum $\delta=4.669$.
- **Scaling/universality:** normal forms + renormalization; amplitude $\sim\sqrt{r-r_c}$ at a pitchfork/Hopf, $\sim\sqrt{r_c-r}$ at a saddle-node.
$$\delta=4.6692016\ldots,\quad \alpha=-2.5029\ldots,\quad r_\infty=3.5699456\ldots,\quad \dim_\text{Cantor}=\frac{\ln2}{\ln3},\quad \dim_\text{Koch}=\frac{\ln4}{\ln3}.$$