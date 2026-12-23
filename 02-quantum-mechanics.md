# 02 — Quantum Mechanics

Independent study notes for *Quantum Mechanics: The Theoretical Minimum*, Leonard Susskind and Art Friedman (2014). Prerequisites: complex numbers, linear algebra, calculus and Hamiltonian mechanics. [Series reference](https://www.hbgacademic.com/series/leonard-susskind/the-theoretical-minimum/).

## 1. States, spin and Hilbert space

A pure quantum state is a ray in a complex Hilbert space: normalized vectors differing only by a global phase represent the same physical state. In an orthonormal basis, $`\vert \psi\rangle=\sum_j c_j\vert j\rangle`$, with $`\sum_j\vert c_j\vert ^2=1`$. The inner product extracts a component $`c_j=\langle j\vert \psi\rangle`$; the outer product $`\vert j\rangle\langle j\vert `$ is a projector. Completeness is $`\sum_j\vert j\rangle\langle j\vert =I`$.

If $`\vert b\rangle=M\vert \psi\rangle`$, then inserting completeness yields

```math
b_k=\langle k\vert b\rangle=\sum_j\langle k\vert M\vert j\rangle c_j=\sum_j M_{kj}c_j.
```

The index $`k`$ specifies one output component, while $`j`$ ranges over all input components. An operator is abstract; a matrix is its representation in a chosen basis.

For spin one-half, the Pauli matrices are

```math
\sigma_x=\begin{pmatrix}0&1\\1&0\end{pmatrix},\quad \sigma_y=\begin{pmatrix}0&-i\\i&0\end{pmatrix},\quad \sigma_z=\begin{pmatrix}1&0\\0&-1\end{pmatrix}.
```

Physical spin is $`S_i=\hbar\sigma_i/2`$. A state with definite positive $`x`$ spin is $`(\vert u\rangle+\vert d\rangle)/\sqrt2`$ in the $`z`$ basis. Measuring $`z`$ gives either sign with probability one-half. The relative phase matters: replacing plus by minus gives definite negative $`x`$ spin even though the $`z`$ probabilities are unchanged.

## 2. Observables and measurement

A self-adjoint observable $`A`$ has real measurement values and a spectral decomposition $`A=\sum_a a\Pi_a`$ in the discrete case. The Born rule is $`P(a)=\langle\psi\vert \Pi_a\vert \psi\rangle`$. An ideal projective measurement with outcome $`a`$ updates the state to $`\Pi_a\vert \psi\rangle/\sqrt{P(a)}`$. Expectation and variance are

```math
\langle A\rangle=\langle\psi\vert A\vert \psi\rangle,\qquad (\Delta A)^2=\langle A^2\rangle-\langle A\rangle^2.
```

The expectation is an ensemble average, not necessarily an allowed outcome. Commuting finite-dimensional observables admit a common eigenbasis; noncommutativity prevents a complete common eigenbasis.

## 3. Dynamics and uncertainty

Closed-system evolution is unitary. A time-independent Hamiltonian generates $`U(t)=e^{-iHt/\hbar}`$ and

```math
i\hbar\frac{d}{dt}\vert \psi\rangle=H\vert \psi\rangle.
```

For $`H\vert n\rangle=E_n\vert n\rangle`$, a superposition evolves as $`\sum_n c_ne^{-iE_nt/\hbar}\vert n\rangle`$. Energy probabilities stay constant while relative phases change. Differentiating an expectation value gives

```math
\frac{d\langle A\rangle}{dt}=\frac{i}{\hbar}\langle[H,A]\rangle+\langle\partial_t A\rangle.
```

For centered operators $`A'=A-\langle A\rangle I`$ and $`B'=B-\langle B\rangle I`$, Cauchy–Schwarz implies $`(\Delta A)^2(\Delta B)^2\ge \vert \langle A'B'\rangle\vert ^2`$. Taking only the imaginary part gives

```math
\Delta A\Delta B\ge\frac12\vert \langle[A,B]\rangle\vert .
```

Uncertainty is an intrinsic property of state distributions, not simply measurement error. A zero commutator expectation does not by itself prove simultaneous sharp values.

## 4. Composite systems and entanglement

The joint Hilbert space is $`\mathcal H_A\otimes\mathcal H_B`$. A two-qubit pure state $`\sum_{ij}C_{ij}\vert i\rangle\vert j\rangle`$ is a product state precisely when its nonzero coefficient matrix has rank one. The singlet

```math
\vert S\rangle=\frac{\vert ud\rangle-\vert du\rangle}{\sqrt2}
```

has rank two and is entangled. Local operators $`A\otimes I`$ and $`I\otimes B`$ commute. For spin measurements with outcomes normalized to $`\pm1`$, the singlet correlation is $`E(\mathbf a,\mathbf b)=-\mathbf a\cdot\mathbf b`$. Along identical axes the outcomes are opposite, while each local outcome is individually random.

For local hidden variables with predetermined binary responses, the CHSH expression is bounded in magnitude by 2: for each hidden variable, $`A(B+B')+A'(B-B')=\pm2`$. Quantum singlet measurements at appropriate angles give magnitude $`2\sqrt2`$. This excludes the corresponding local hidden-variable model under the usual Bell assumptions, not the possibility of all deterministic interpretations.

## 5. Density matrices and information

A statistical mixture is $`\rho=\sum_j w_j\vert \psi_j\rangle\langle\psi_j\vert `$ with nonnegative weights summing to one. It is positive, Hermitian and unit trace. The expectation is $`\mathrm{Tr}(\rho A)`$. A pure density matrix satisfies $`\rho^2=\rho`$ and $`\mathrm{Tr}(\rho^2)=1`$.

For a joint state the reduced matrix is

```math
\rho_A=\mathrm{Tr}_B\rho_{AB},\qquad (\rho_A)_{ij}=\sum_k(\rho_{AB})_{ik,jk}.
```

For the singlet, $`\rho_A=\rho_B=I/2`$. Its global entropy is zero but each local von Neumann entropy $`S=-\mathrm{Tr}(\rho\ln\rho)`$ equals $`\ln2`$. A local trace-preserving operation on B leaves A's unconditioned reduced state unchanged; entanglement alone cannot send a controllable signal.

## 6. Continuous bases and momentum

For a particle on the real line, normalizable states are square-integrable wave functions $`\psi(x)=\langle x\vert \psi\rangle`$. Exact position eigenkets are generalized, delta-normalized objects. Formally $`\int dx\,\vert x\rangle\langle x\vert =I`$, and $`P(x\in[a,b])=\int_a^b\vert \psi(x)\vert ^2dx`$.

Position acts by multiplication. Active translation by $`s`$ acts as $`T(s)\psi(x)=\psi(x-s)`$ and is generated by momentum: $`T(s)=e^{-isP/\hbar}`$. Expanding to first order gives $`P=-i\hbar\partial_x`$. Thus

```math
[X,P]\psi=-i\hbar x\psi'+i\hbar(x\psi)'=i\hbar\psi,
```

on suitable common domains, implying $`\Delta X\Delta P\ge\hbar/2`$. Momentum eigenfunctions are plane waves; their overlap with the position basis gives the Fourier transform

```math
\widetilde\psi(p)=\frac1{\sqrt{2\pi\hbar}}\int e^{-ipx/\hbar}\psi(x)\,dx.
```

This is a continuous basis transformation, analogous to matrix multiplication. A narrow position wave packet needs a broad range of momenta.

## 7. Particle dynamics

For a nonrelativistic particle, $`H=P^2/(2m)+V(X)`$, giving

```math
i\hbar\partial_t\psi=-\frac{\hbar^2}{2m}\partial_x^2\psi+V\psi.
```

For real $`V`$, multiply by $`\psi^*`$ and subtract the conjugate equation to obtain $`\partial_t\vert \psi\vert ^2+\partial_x j=0`$, where $`j=(\hbar/m)\mathrm{Im}(\psi^*\partial_x\psi)`$. This is a probability continuity equation, analogous to a conservation law in continuum mechanics.

A stationary energy eigenfunction obeys $`H\phi=E\phi`$, with time factor $`e^{-iEt/\hbar}`$. In an infinite well of width $`L`$, boundary conditions $`\phi(0)=\phi(L)=0`$ restrict allowed wave numbers to $`n\pi/L`$:

```math
\phi_n=\sqrt{2/L}\sin(n\pi x/L),\qquad E_n=\frac{n^2\pi^2\hbar^2}{2mL^2},\quad n\ge1.
```

The discrete spectrum follows from the boundary conditions. Energy eigenstates have stationary probability densities, but superpositions may have interference oscillations at energy-difference frequencies. Ehrenfest's theorem gives $`d\langle X\rangle/dt=\langle P\rangle/m`$ and $`d\langle P\rangle/dt=-\langle V'(X)\rangle`$. Classical trajectories are recovered approximately for suitably narrow packets and smooth forces, exactly for first moments in quadratic potentials.

## 8. Harmonic oscillator

Let $`H=P^2/(2m)+m\omega^2X^2/2`$. Introduce

```math
a=\sqrt{\frac{m\omega}{2\hbar}}\left(X+\frac{iP}{m\omega}\right),\qquad a^\dagger=\sqrt{\frac{m\omega}{2\hbar}}\left(X-\frac{iP}{m\omega}\right).
```

The canonical commutator implies $`[a,a^\dagger]=I`$ and $`H=\hbar\omega(N+1/2)`$ with $`N=a^\dagger a`$. Since $`[N,a]=-a`$ and $`[N,a^\dagger]=a^\dagger`$, these operators lower and raise number eigenvalues by one. Positivity $`\langle N\rangle=\lVert a\vert\psi\rangle\rVert^2\ge0`$ forces the lowering ladder to terminate at zero for any number eigenstate. In the usual oscillator representation,

```math
E_n=\hbar\omega(n+1/2),\quad a\vert n\rangle=\sqrt n\vert n-1\rangle,\quad a^\dagger\vert n\rangle=\sqrt{n+1}\vert n+1\rangle.
```

The ground-state equation $`a\vert 0\rangle=0`$ becomes $`\psi_0'=-(m\omega/\hbar)x\psi_0`$, so

```math
\psi_0(x)=\left(\frac{m\omega}{\pi\hbar}\right)^{1/4}e^{-m\omega x^2/(2\hbar)}.
```

It has $`\Delta X=\sqrt{\hbar/(2m\omega)}`$ and $`\Delta P=\sqrt{m\hbar\omega/2}`$, saturating the uncertainty bound. Excited eigenfunctions follow by applying $`(a^\dagger)^n/\sqrt{n!}`$.

### Extension: why photons are field excitations

Each independent mode of a free quantized electromagnetic field is an oscillator. A state with $`n`$ photons in one mode has excitation energy $`n\hbar\omega`$ above vacuum. The creation operator maps a state to a vector proportional to the next number state; physical emission requires an interaction. Multiple excitations in the same mode mean multiple identical quanta, not multiple underlying fields. A number state has zero mean electric field but nonzero field variance; coherent states better approximate classical waves.

## 9. Practice

- Compute spin probabilities in two distinct bases and verify normalization.
- Derive the reduced density matrices of a nonmaximally entangled two-qubit state.
- Derive the momentum operator and the probability current independently.
- Compute the first excited oscillator wave function with the raising operator and verify orthogonality.
