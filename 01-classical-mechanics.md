# 01 — Classical Mechanics

Independent study notes for *The Theoretical Minimum: What You Need to Know to Start Doing Physics*, Leonard Susskind and George Hrabovsky (2013). These notes emphasize derivation and physical interpretation rather than reproduce the text. [Series reference](https://www.hbgacademic.com/series/leonard-susskind/the-theoretical-minimum/).

## 1. States, laws and phase space

A deterministic law assigns a unique future to a complete initial state (assuming suitable existence and uniqueness conditions). For a particle, position alone is insufficient: Newton's equation is second order, so position and velocity are required. A system with $n$ independent generalized coordinates has a $2n$-dimensional phase space with canonical coordinates $(q_i,p_i)$. A trajectory in phase space is not the same as a trajectory through physical space.

For a smooth conservative force $\mathbf F=-\nabla V$, Newton's equation $m\ddot{\mathbf r}=\mathbf F$ gives

$$\frac{d}{dt}\left(\frac12m\dot{\mathbf r}^2+V\right)=\dot{\mathbf r}\cdot(m\ddot{\mathbf r}+\nabla V)=0.$$

Energy is constant even though its kinetic and potential components may change. For multiple interacting particles, internal forces cancel in the total momentum balance when Newton's third law holds. Central internal forces also cancel in the total torque balance.

## 2. Action and the Euler–Lagrange equations

The Lagrangian for ordinary conservative mechanical systems is $L=T-V$. Define the action

$$S[q]=\int_{t_1}^{t_2}L(q,\dot q,t)\,dt.$$

Perturb a path by $q_i\mapsto q_i+\epsilon\eta_i$, with $\eta_i(t_1)=\eta_i(t_2)=0$. To first order,

$$\delta S=\int\sum_i\left(\frac{\partial L}{\partial q_i}\eta_i+\frac{\partial L}{\partial\dot q_i}\dot\eta_i\right)dt.$$

Integrate the second term by parts. The endpoint contribution vanishes. Since the interior variations are arbitrary, stationarity requires

$$\boxed{\frac{d}{dt}\frac{\partial L}{\partial\dot q_i}-\frac{\partial L}{\partial q_i}=0.}$$

The physical trajectory makes the action stationary, not necessarily a minimum. Generalized coordinates encode constraints without explicitly solving for every constraint force. For $L=m\dot x^2/2-V(x)$, the equation reduces to $m\ddot x=-V'(x)$.

### Example: pendulum

For a bob of mass $m$ and fixed length $\ell$, use $\theta$ measured from the downward vertical. Then $T=m\ell^2\dot\theta^2/2$ and $V=mg\ell(1-\cos\theta)$. The equation is

$$\ddot\theta+\frac{g}{\ell}\sin\theta=0.$$

Small oscillations satisfy $\ddot\theta+(g/\ell)\theta=0$, yielding natural frequency $\sqrt{g/\ell}$. This is an approximation valid near stable equilibrium, not a general solution of the nonlinear pendulum.

## 3. Symmetry and conservation

A cyclic coordinate satisfies $\partial L/\partial q_i=0$, implying conservation of its canonical momentum $p_i=\partial L/\partial\dot q_i$. More generally, for an infinitesimal transformation $\delta q_i=\epsilon f_i$ leaving $L$ invariant,

$$0=\frac{\delta L}{\epsilon}=\sum_i\left(\dot p_i f_i+p_i\dot f_i\right)=\frac{d}{dt}\sum_i p_i f_i$$

on solutions. This is the simplest form of Noether's theorem. Spatial translation yields momentum, rotation yields angular momentum, and time translation yields energy. If $L$ has no explicit time dependence,

$$\frac{d}{dt}\left(\sum_i p_i\dot q_i-L\right)=-\frac{\partial L}{\partial t}=0.$$

A symmetry of a law is not a requirement that every individual trajectory be symmetric.

## 4. Hamiltonian mechanics

For a regular Lagrangian (invertible velocity-to-momentum map), define its Legendre transform

$$H(q,p,t)=\sum_i p_i\dot q_i-L.$$

Taking the differential and using Euler–Lagrange gives

$$dH=\sum_i(\dot q_i\,dp_i-\dot p_i\,dq_i)-\frac{\partial L}{\partial t}dt.$$

Thus Hamilton's equations are

$$\dot q_i=\frac{\partial H}{\partial p_i},\qquad \dot p_i=-\frac{\partial H}{\partial q_i}.$$

This replaces $n$ second-order equations with $2n$ first-order equations. For a particle with $H=p^2/(2m)+V(q)$, one obtains $\dot q=p/m$ and $\dot p=-V'(q)$.

## 5. Poisson brackets and canonical transformations

Define

$$\{A,B\}=\sum_i\left(\partial_{q_i}A\,\partial_{p_i}B-\partial_{p_i}A\,\partial_{q_i}B\right).$$

The chain rule and Hamilton's equations imply $\dot A=\{A,H\}+\partial_t A$. In particular, $\{q_i,p_j\}=\delta_{ij}$, and a time-independent observable is conserved if its bracket with $H$ vanishes. The bracket is antisymmetric, satisfies the product rule and Jacobi identity, and encodes the geometry of phase space. Canonical transformations preserve these fundamental brackets. Infinitesimally a generator $G$ gives $\delta A=\epsilon\{A,G\}$. For example $G=p$ generates a spatial translation.

## 6. Liouville's theorem

The Hamiltonian flow field is $(\dot q,\dot p)$. For a twice continuously differentiable Hamiltonian its divergence is

$$\sum_i\left(\partial_{q_i}\dot q_i+\partial_{p_i}\dot p_i\right)=\sum_i(H_{q_ip_i}-H_{p_iq_i})=0.$$

Consequently the phase-space flow preserves volume. A probability density transported by the flow satisfies $\partial_t\rho+\{\rho,H\}=0$. Regions can stretch and fold without changing their phase-space volume. This is why deterministic Hamiltonian evolution differs from dissipative evolution, which can contract phase space.

## 7. Central forces and orbits

A particle in a central potential moves in a plane because angular momentum is conserved. In polar coordinates,

$$L=\frac m2(\dot r^2+r^2\dot\theta^2)-V(r),\qquad J=mr^2\dot\theta.$$

Conservation of energy reduces radial motion to a one-dimensional problem:

$$E=\frac m2\dot r^2+V_{\rm eff}(r),\qquad V_{\rm eff}=V(r)+\frac{J^2}{2mr^2}.$$

Circular orbits satisfy $V_{\rm eff}'(r)=0$; radial stability requires a local minimum. For gravity $V=-GMm/r$, the circular radius is $J^2/(GMm^2)$. With $u=1/r$, the radial equation becomes $u''(\theta)+u=GMm^2/J^2$, yielding conic sections $r=\ell/(1+e\cos\theta)$ with $\ell=J^2/(GMm^2)$.

## 8. Charged particles and the bridge to fields

For a particle in prescribed electromagnetic potentials (SI units), $L=m v^2/2+q\mathbf A\cdot\mathbf v-q\phi$. The canonical momentum is $\mathbf p=m\mathbf v+q\mathbf A$, not the mechanical momentum. The Hamiltonian is

$$H=\frac{(\mathbf p-q\mathbf A)^2}{2m}+q\phi.$$

Euler–Lagrange gives the Lorentz force $m\dot{\mathbf v}=q(\mathbf E+\mathbf v\times\mathbf B)$, where $\mathbf E=-\nabla\phi-\partial_t\mathbf A$ and $\mathbf B=\nabla\times\mathbf A$. Gauge transformations change the Lagrangian by a total time derivative and therefore leave the equations of motion unchanged.

## 9. Problems to test understanding

- Derive the equations for two masses coupled by springs and diagonalize the resulting normal-mode eigenvalue problem.
- Show directly that angular momentum generates infinitesimal rotations through Poisson brackets.
- Determine turning points and stability for a given effective radial potential.
- Prove that the phase-space flow of a harmonic oscillator preserves area.

The next volume replaces phase-space observables with operators and Poisson brackets with commutators. The analogy is structural, not a universal rule that every classical expression has an unambiguous quantum counterpart.
