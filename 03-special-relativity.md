# 03 — Special Relativity and Classical Field Theory

Independent study notes for *Special Relativity and Classical Field Theory: The Theoretical Minimum*, Leonard Susskind and Art Friedman (2017). [Series reference](https://www.hbgacademic.com/series/leonard-susskind/the-theoretical-minimum/). We use metric signature $(+,-,-,-)$ and units $c=1$ unless otherwise stated; electromagnetic equations use rationalized natural units.

## 1. Spacetime and Lorentz transformations

An event is a point $x^\mu=(t,x,y,z)$ in spacetime. The invariant interval is

$$ds^2=\eta_{\mu\nu}dx^\mu dx^\nu=dt^2-dx^2-dy^2-dz^2.$$

Unlike Euclidean distance, this quadratic form can be positive, zero or negative. These cases are timelike, null and spacelike respectively. A massive particle follows a timelike worldline; light follows a null worldline. The invariant proper time along a timelike trajectory is $d\tau=dt\sqrt{1-v^2}$. In ordinary units this factor is $\sqrt{1-v^2/c^2}$.

For a frame moving at velocity $v$ along $x$,

$$t'=\gamma(t-vx),\qquad x'=\gamma(x-vt),\qquad \gamma=(1-v^2)^{-1/2}.$$

Direct substitution gives $t'^2-x'^2=t^2-x^2$. Lorentz transformations preserve the interval and therefore the light cone. Simultaneity is frame-dependent: two events with $\Delta t=0$ and different $x$ have $\Delta t'=-\gamma v\Delta x$. Time dilation compares proper time to coordinate time; length contraction compares endpoint positions measured simultaneously in the measuring frame. Neither is an optical illusion.

Writing $v=\tanh\chi$ gives $\gamma=\cosh\chi$ and $\gamma v=\sinh\chi$. Successive collinear boosts add rapidities, yielding the velocity-composition law $(u+v)/(1+uv)$.

## 2. Four-vectors and relativistic mechanics

A four-vector transforms as $A'^\mu=\Lambda^\mu{}_{\nu}A^\nu$ with $\Lambda^T\eta\Lambda=\eta$. Lowering an index means $A_\mu=\eta_{\mu\nu}A^\nu$; contractions such as $A_\mu B^\mu$ are invariant. A tensor with several indices transforms independently on each index. These rules make physical equations valid in every inertial frame.

Four-velocity is $U^\mu=dx^\mu/d\tau=\gamma(1,\mathbf v)$, so $U^\mu U_\mu=1$. Four-momentum is $p^\mu=mU^\mu=(E,\mathbf p)$, giving

$$E^2-\mathbf p^2=m^2.$$

Restoring units, $E^2=p^2c^2+m^2c^4$. Massless particles obey $E=pc$ and cannot have a rest frame. For a system of particles the total four-momentum is the sum of their four-momenta; its invariant norm determines the system's invariant mass, including internal energy.

The free-particle action is $S=-m\int d\tau$, or $L=-m\sqrt{1-v^2}$. Differentiating gives $\mathbf p=m\gamma\mathbf v$ and the Legendre transform gives $H=\mathbf p\cdot\mathbf v-L=m\gamma=E$. At small velocity, $E=m+mv^2/2+O(v^4)$, recovering Newtonian kinetic energy after subtraction of rest energy.

## 3. From particles to fields

A field assigns a value to every spacetime event. A real scalar field $\phi(x)$ has one component per point; the continuum is a system with infinitely many degrees of freedom. The action generalizes to

$$S[\phi]=\int d^4x\,\mathcal L(\phi,\partial_\mu\phi).$$

Varying the field by a compactly supported $\delta\phi$ and integrating by parts gives

$$\delta S=\int d^4x\left[\frac{\partial\mathcal L}{\partial\phi}-\partial_\mu\frac{\partial\mathcal L}{\partial(\partial_\mu\phi)}\right]\delta\phi.$$

Consequently the field Euler–Lagrange equation is $\partial_\mu[\partial\mathcal L/\partial(\partial_\mu\phi)]-\partial\mathcal L/\partial\phi=0$. It is the continuum version of the particle variational equation.

For $\mathcal L=\frac12\partial_\mu\phi\partial^\mu\phi-\frac12m^2\phi^2$, this yields the Klein–Gordon equation

$$(\Box+m^2)\phi=0,\qquad \Box=\partial_t^2-\nabla^2.$$

A plane wave $e^{i(\mathbf k\cdot\mathbf x-\omega t)}$ obeys $\omega^2=\mathbf k^2+m^2$. This is a classical wave equation here, not yet a quantum theory of particles.

## 4. Field energy, momentum and conservation

The canonical field momentum is $\pi=\partial\mathcal L/\partial\dot\phi=\dot\phi$. The Hamiltonian density is

$$\mathcal H=\pi\dot\phi-\mathcal L=\frac12\pi^2+\frac12|\nabla\phi|^2+\frac12m^2\phi^2.$$

Translation symmetry gives the canonical stress-energy tensor

$$T^\mu{}_{\nu}=\frac{\partial\mathcal L}{\partial(\partial_\mu\phi)}\partial_\nu\phi-\delta^\mu{}_{\nu}\mathcal L.$$

The field equation and absence of explicit coordinate dependence imply $\partial_\mu T^\mu{}_{\nu}=0$. Integrating the time component over space converts the spatial divergence to a boundary flux. With suitable boundary conditions the total four-momentum is conserved. Energy can flow locally without changing the total energy of an isolated system.

## 5. Electromagnetism as a relativistic field

Use $A^\mu=(\Phi,\mathbf A)$ and the antisymmetric field tensor

$$F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu.$$

The six independent components encode the three electric and three magnetic components, with $\mathbf E=-\nabla\Phi-\partial_t\mathbf A$ and $\mathbf B=\nabla\times\mathbf A$. Electric and magnetic fields mix under boosts because they are components of one spacetime tensor. The scalar invariants include $\mathbf B^2-\mathbf E^2$ and $\mathbf E\cdot\mathbf B$.

The transformation $A_\mu\mapsto A_\mu+\partial_\mu\chi$ leaves $F_{\mu\nu}$ unchanged because mixed derivatives commute. This is gauge redundancy: distinct potentials can describe the same local electromagnetic fields.

Take the field action with conserved source $j^\mu=(\rho,\mathbf J)$:

$$\mathcal L=-\frac14 F_{\mu\nu}F^{\mu\nu}-j^\mu A_\mu.$$

Varying $A_\nu$, using antisymmetry and integrating by parts, gives

$$\delta S=\int d^4x\,(\partial_\mu F^{\mu\nu}-j^\nu)\delta A_\nu,$$

so $\partial_\mu F^{\mu\nu}=j^\nu$. The definition of $F$ gives the Bianchi identity $\partial_\lambda F_{\mu\nu}+\partial_\mu F_{\nu\lambda}+\partial_\nu F_{\lambda\mu}=0$. Together these encode all four Maxwell equations:

$$\nabla\cdot\mathbf E=\rho,\quad \nabla\times\mathbf B-\partial_t\mathbf E=\mathbf J,$$

$$\nabla\cdot\mathbf B=0,\quad \nabla\times\mathbf E+\partial_t\mathbf B=0.$$

Applying $\partial_\nu$ to the sourced tensor equation yields $\partial_\nu j^\nu=0$ by antisymmetry. Charge conservation is built into the structure of the theory.

## 6. Relativistic charged-particle dynamics

For charge $q$ use $S=-m\int d\tau-q\int A_\mu dx^\mu$. In coordinate time this is $L=-m\sqrt{1-v^2}+q\mathbf A\cdot\mathbf v-q\Phi$. Varying the worldline with fixed endpoints gives

$$m\frac{dU^\mu}{d\tau}=q F^\mu{}_{\nu}U^\nu.$$

Its spatial components reproduce $d\mathbf p/dt=q(\mathbf E+\mathbf v\times\mathbf B)$; the time component gives $dE/dt=q\mathbf E\cdot\mathbf v$. Magnetic force changes momentum direction without doing work. The canonical momentum is $\mathbf p_{\rm can}=\gamma m\mathbf v+q\mathbf A$.

## 7. Electromagnetic waves and energy transport

In vacuum, taking the curl of Faraday's law and using Ampère's law yields $(\partial_t^2-\nabla^2)\mathbf E=0$, and similarly for $\mathbf B$. A plane wave satisfies $\omega=|\mathbf k|$, $\mathbf k\cdot\mathbf E=0$, and $\mathbf B=\hat{\mathbf k}\times\mathbf E$. The two independent transverse polarizations are the physical modes of radiation.

Taking the dot product of Ampère's law with $\mathbf E$ and Faraday's law with $\mathbf B$ leads to Poynting's theorem:

$$\partial_t\left(\frac{E^2+B^2}{2}\right)+\nabla\cdot(\mathbf E\times\mathbf B)=-\mathbf J\cdot\mathbf E.$$

The field energy density and flux account for energy exchanged with matter. Radiation carries momentum as well as energy. Fourier decomposition turns the free-field dynamics into independent harmonic oscillator modes; quantizing those modes (an extension beyond classical field theory) leads to photons.

## 8. Practice and connection to general relativity

- Derive the velocity addition law from the Lorentz transformation.
- Verify the four-force is orthogonal to four-velocity using antisymmetry of $F$.
- Derive the scalar-field Hamiltonian and demonstrate its positivity for $m^2\ge0$.
- Derive the electromagnetic wave equation and Poynting's theorem.

Special relativity uses a fixed Minkowski metric. General relativity instead treats the metric as a dynamical field, while preserving the local relativistic structure.
