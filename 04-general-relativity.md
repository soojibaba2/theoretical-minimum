# 04 — General Relativity

Independent study notes for *General Relativity: The Theoretical Minimum*, Leonard Susskind and André Cabannes (2023). [Series reference](https://www.hbgacademic.com/series/leonard-susskind/the-theoretical-minimum/). Conventions: metric signature $(-,+,+,+)$, $c=1$ unless restored explicitly, and curvature convention defined below. These differ from the preceding volume's notes by a metric-sign choice; physical predictions are unchanged when conventions are used consistently.

## 1. Equivalence principle and the metric

A freely falling laboratory is locally inertial: sufficiently small experiments obey special relativity up to tidal corrections. A uniform gravitational acceleration can be removed locally by a freely falling frame, but relative acceleration between nearby free-fall trajectories generally cannot. This distinction separates coordinate effects from genuine spacetime curvature.

On a curved spacetime, the interval is

$$ds^2=g_{\mu\nu}(x)dx^\mu dx^\nu.$$

The metric is symmetric and nondegenerate with Lorentzian signature. It specifies proper times, lengths and light cones. For timelike paths $d\tau^2=-ds^2$, while null paths satisfy $ds^2=0$. Coordinates are labels, not necessarily readings of physical rods and clocks. A general coordinate transformation changes the metric components according to

$$g'_{\alpha\beta}=\frac{\partial x^\mu}{\partial x'^\alpha}\frac{\partial x^\nu}{\partial x'^\beta}g_{\mu\nu}.$$

Even flat spacetime can have nonconstant metric components. In plane polar coordinates $dl^2=dr^2+r^2d\theta^2$, although the plane has zero curvature. Thus metric variation alone does not prove gravity or curvature.

## 2. Tensors and covariant differentiation

A contravariant vector transforms as $V'^\alpha=(\partial x'^\alpha/\partial x^\mu)V^\mu$, while a covector transforms with the inverse Jacobian. The metric lowers indices and its inverse raises them. Tensor contractions are coordinate-independent scalars when all indices are contracted appropriately.

Ordinary derivatives of vector components need not be tensors because coordinate basis vectors vary. Introduce the covariant derivative

$$\nabla_\mu V^\rho=\partial_\mu V^\rho+\Gamma^\rho_{\mu\nu}V^\nu.$$

The torsion-free, metric-compatible Levi-Civita connection is uniquely specified by

$$\Gamma^\rho_{\mu\nu}=\frac12g^{\rho\sigma}(\partial_\mu g_{\sigma\nu}+\partial_\nu g_{\sigma\mu}-\partial_\sigma g_{\mu\nu}).$$

For covectors, the connection term enters with a minus sign. The connection itself is not a tensor. In local inertial coordinates it can vanish at a chosen event even when curvature is nonzero.

## 3. Geodesics and free fall

For a massive particle the action is $S=-m\int d\tau$. Equivalently, using an affine parameter and fixed endpoints, extremize $\int (1/2)g_{\mu\nu}\dot x^\mu\dot x^\nu d\lambda$. The Euler–Lagrange equation gives

$$g_{\rho\nu}\ddot x^\nu+\partial_\sigma g_{\rho\nu}\dot x^\sigma\dot x^\nu-\frac12\partial_\rho g_{\mu\nu}\dot x^\mu\dot x^\nu=0.$$

Multiplying by the inverse metric and symmetrizing the velocity product yields

$$\boxed{\ddot x^\rho+\Gamma^\rho_{\mu\nu}\dot x^\mu\dot x^\nu=0.}$$

This is parallel transport of the tangent along itself: $\nabla_U U=0$. A free-falling particle has zero proper acceleration even when its coordinate acceleration is nonzero. Light follows null geodesics, with an affine parameter rather than proper time.

In the weak, static field limit $g_{00}\simeq-(1+2\Phi)$, $g_{ij}\simeq\delta_{ij}$, the connection gives $\Gamma^i_{00}\simeq\partial_i\Phi$. For slow motion the spatial geodesic equation reduces to $d^2x^i/dt^2=-\partial_i\Phi$, recovering Newtonian gravity.

## 4. Curvature and tidal effects

Parallel transport around a sufficiently small closed loop generally changes a vector. The curvature tensor measures this failure of path independence. Define it by $[\nabla_\mu,\nabla_\nu]V^\rho=R^\rho{}_{\sigma\mu\nu}V^\sigma$:

$$R^\rho{}_{\sigma\mu\nu}=\partial_\mu\Gamma^\rho_{\nu\sigma}-\partial_\nu\Gamma^\rho_{\mu\sigma}+\Gamma^\rho_{\mu\lambda}\Gamma^\lambda_{\nu\sigma}-\Gamma^\rho_{\nu\lambda}\Gamma^\lambda_{\mu\sigma}.$$

For neighboring geodesics, tangent $U$ and separation $\xi$ obey

$$\frac{D^2\xi^\rho}{D\tau^2}=-R^\rho{}_{\sigma\mu\nu}U^\sigma\xi^\mu U^\nu.$$

This geodesic-deviation equation explains physical tides: freely falling bodies can accelerate relative to each other even though each has zero proper acceleration. In Newtonian gravity the analogous relative acceleration is $-\partial_i\partial_j\Phi\,\xi^j$.

The Ricci tensor and scalar are contractions $R_{\mu\nu}=R^\rho{}_{\mu\rho\nu}$ and $R=g^{\mu\nu}R_{\mu\nu}$. In four dimensions, Ricci curvature does not contain all curvature information; vacuum can have nonzero Riemann curvature even when $R_{\mu\nu}=0$.

## 5. Einstein's equations and the gravitational action

Define $G_{\mu\nu}=R_{\mu\nu}-\frac12g_{\mu\nu}R$. Einstein's field equations, with cosmological constant, are

$$\boxed{G_{\mu\nu}+\Lambda g_{\mu\nu}=8\pi G T_{\mu\nu}.}$$

Restoring SI units replaces the right-hand coefficient by $8\pi G/c^4$. The stress-energy tensor contains energy density, momentum density, flux and stresses; gravity is sourced by more than rest mass. The contracted Bianchi identity $\nabla_\mu G^{\mu\nu}=0$ implies $\nabla_\mu T^{\mu\nu}=0$. This is local covariant conservation, not in general a globally conserved energy for an arbitrary curved universe.

The Einstein–Hilbert action is

$$S=\frac1{16\pi G}\int d^4x\sqrt{-g}(R-2\Lambda)+S_{\rm matter}.$$

Here $g=\det g_{\mu\nu}$; $\sqrt{-g}\,d^4x$ is the invariant volume measure. Under variation of the inverse metric, $\delta\sqrt{-g}=-\frac12\sqrt{-g}g_{\mu\nu}\delta g^{\mu\nu}$. The variation of the Ricci scalar contributes $R_{\mu\nu}\delta g^{\mu\nu}$ plus a divergence. With appropriate boundary treatment and $T_{\mu\nu}=-2(\delta S_{\rm matter}/\delta g^{\mu\nu})/\sqrt{-g}$, stationarity reproduces Einstein's equations.

In the weak static limit and for nonrelativistic matter, the trace-reversed equation gives $R_{00}\simeq4\pi G\rho$. The linearized metric gives $R_{00}\simeq\nabla^2\Phi$, recovering Poisson's equation. Thus general relativity contains Newtonian gravity as a limiting case.

## 6. Schwarzschild geometry and black holes

For a static, spherically symmetric vacuum exterior with $\Lambda=0$, the Schwarzschild metric is

$$ds^2=-f(r)dt^2+f(r)^{-1}dr^2+r^2(d\theta^2+\sin^2\theta\,d\varphi^2),\qquad f(r)=1-\frac{2GM}{r}.$$

The coordinate $r$ is areal radius: a sphere has area $4\pi r^2$. The horizon lies at $r_s=2GM$ (or $2GM/c^2$ in SI). A stationary clock outside the horizon satisfies $d\tau=\sqrt{f}\,dt$, showing gravitational time dilation relative to the asymptotic coordinate time.

The apparent metric singularity at $r_s$ is removable in regular coordinates. For example, define the tortoise coordinate $r_*=r+2GM\ln|r/(2GM)-1|$ and advanced time $v=t+r_*$. Then

$$ds^2=-f\,dv^2+2\,dv\,dr+r^2d\Omega^2,$$

which is regular at the future horizon. The invariant curvature scalar $R_{\alpha\beta\gamma\delta}R^{\alpha\beta\gamma\delta}=48G^2M^2/r^6$ is finite there but diverges at $r=0$. The event horizon is a causal boundary, not a material surface.

## 7. Geodesic orbits and gravitational tests

By spherical symmetry choose the equatorial plane. Time and rotational symmetries yield constants $e=f\dot t$ and $\ell=r^2\dot\varphi$ per unit mass, with dots denoting proper-time derivatives for timelike geodesics. The normalization $g_{\mu\nu}U^\mu U^\nu=-1$ gives

$$\dot r^2=e^2-f(r)\left(1+\frac{\ell^2}{r^2}\right).$$

The effective radial potential includes a relativistic term proportional to $-2GM\ell^2/r^3$ absent in Newtonian mechanics. For $u=1/r$, the orbit equation becomes

$$u''+u=\frac{GM}{\ell^2}+3GMu^2,$$

where primes denote derivatives with respect to azimuth. Perturbation of a Newtonian ellipse yields perihelion advance $\Delta\varphi\simeq6\pi GM/[a(1-e_{\rm orb}^2)]$ per orbit, with semimajor axis $a$ and eccentricity $e_{\rm orb}$. Restore $c^2$ in the denominator for SI units. Null geodesics predict weak-field light deflection $4GM/(bc^2)$ at impact parameter $b$. Circular timelike orbits are stable for $r>6GM$, while the circular photon orbit at $r=3GM$ is unstable.

## 8. Extensions: waves and cosmology

These are useful follow-on applications of the same field equations rather than a claim to reproduce every book chapter. For weak perturbations $g_{\mu\nu}=\eta_{\mu\nu}+h_{\mu\nu}$, define the trace-reversed perturbation $\bar h_{\mu\nu}=h_{\mu\nu}-\frac12\eta_{\mu\nu}h$. In harmonic gauge $\partial^\mu\bar h_{\mu\nu}=0$, the linearized field equation is $\Box\bar h_{\mu\nu}=-16\pi G T_{\mu\nu}$, with $\Box=-\partial_t^2+\nabla^2$. In vacuum it is a wave equation. The two physical transverse polarizations produce tidal stretching and squeezing.

For a homogeneous and isotropic universe, the FLRW metric is $ds^2=-dt^2+a(t)^2[dr^2/(1-kr^2)+r^2d\Omega^2]$. A perfect fluid has energy density $\rho$ and pressure $p$. Einstein's equations reduce to

$$\left(\frac{\dot a}{a}\right)^2=\frac{8\pi G\rho}{3}-\frac{k}{a^2}+\frac\Lambda3,\qquad \frac{\ddot a}{a}=-\frac{4\pi G}{3}(\rho+3p)+\frac\Lambda3.$$

Covariant conservation yields $\dot\rho+3(\dot a/a)(\rho+p)=0$. For pressureless matter, $\rho\propto a^{-3}$; for radiation, $p=\rho/3$ and $\rho\propto a^{-4}$. Expansion changes physical distances through the metric rather than requiring matter to expand into preexisting external space.

## 9. Practice

- Compute the polar-coordinate Christoffel symbols and show the Riemann tensor vanishes.
- Derive the geodesic equation from the metric action and recover Newton's law in the weak-field limit.
- Derive the Schwarzschild radial effective potential and locate its circular-orbit extrema.
- Show that a horizon coordinate singularity does not imply an invariant curvature divergence.

The progression of the four volumes is from particle phase space, to Hilbert space, to relativistic fields, to dynamical spacetime. A unified quantum theory of gravity is not established by simply combining these classical metric equations with the oscillator quantization of volume two.
