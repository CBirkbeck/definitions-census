# Analysis & PDE: definitions 101 to 200 of 924

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Critical point

Also: Stationary point.  
A critical point of a differentiable real-valued function on a smooth manifold is a point where its full differential vanishes. At a boundary point one must specify whether this refers to the tangential restriction or to a differentiable extension; here the latter convention is used whenever an extension is prescribed.

Tau Ceti roadmaps: roadmaps use it without defining it (four readings). Places: [MorseTheory §1.2 Critical Hessians and counts](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseTheory).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 2 papers (not checked):

- [Chris Judge, Sugata Mondal, *Euclidean triangles have no hot spots*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.3): as Critical point (interior and open-edge points of a triangle, using even reflection at edges)
- [Hongbin Chen, Changfeng Gui, Ruofei Yao, *Uniqueness of critical points of the second Neumann eigenfunctions on triangles*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01398-x): as Critical point (points of the closed triangle where the continuously extended gradient vanishes; vertices included as trivial critical points)

### Dirac system

Also: One-dimensional Dirac system; Real Dirac system.  
A one-dimensional Dirac system is a first-order spectral equation JX′+QX=zX, with J=[[0,1],[-1,0]] and a locally integrable self-adjoint 2×2 potential Q on an interval. Solutions are locally absolutely continuous and satisfy the equation almost everywhere; the real scalar-potential convention has Q=[[0,f],[f,0]] with real f.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiracScatteringAndNonlinearFourierTransform §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiracScatteringAndNonlinearFourierTransform) (narrower); [UnboundedOperators §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators) (same).  
Needed by 2 papers (not checked):

- [Alexei Poltoratski, *Pointwise convergence of the non-linear Fourier transform*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.4): as Dirac system (real f on the half-line, integrable up to zero)
- [Herbert Koch, Daniel Tataru, *Multisolitons for the cubic NLS in 1-d and their stability*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00148-8): as Lax operator (focusing Zakharov–Shabat (AKNS) operator L(u)=i[[∂_x,−u],[−ū,−∂_x]] on the line, complex u, non-self-adjoint; rough u∈H^s, s>−1/2)

### Dirichlet boundary condition

Also: Prescribed boundary value; Boundary condition of the first kind.  
For a function u on a domain Ω, the Dirichlet boundary condition prescribes its values u=g on ∂Ω or on a part of it; the homogeneous condition is g=0. Its meaning must be specified: pointwise for functions continuous up to the boundary, through traces for Sobolev functions (u−g̃∈W^{1,p}_0), or in a viscosity or Perron sense.

Built on: Sobolev space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (four readings). Places: [PDE §4.5 Mixed and Neumann problems (D20)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (narrower); [OptimalTransport §6.4 The convex Dirichlet problem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport) (narrower).  
Status of the work: planned for PDE, after §4.2.  
Needed by 2 papers (not checked):

- [Genggeng Huang, Lan Tang, Xu-Jia Wang, *Regularity of free boundary for the Monge–Ampère obstacle problem*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0058): as Dirichlet boundary condition (pointwise: continuous extension of a convex solution to ∂Ω with prescribed positive values)
- [Sameer Iyer, Nader Masmoudi, *Global inviscid limit of 2D, stationary Navier-Stokes and stability of Prandtl expansions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10027): as No-slip boundary condition and Euler matching condition (no-slip condition (u,v)=0 on {Y=0} together with the matching limit (u,v)→(1,0) as Y→∞)

### Discrete spectrum

Also: σ_dis(T); Discrete eigenvalues.  
For a closed operator T on a complex Banach space, the discrete spectrum σ_dis(T) is the set of isolated points λ of σ(T) whose Riesz projection (2πi)^{−1}∮(z−T)^{−1}dz has finite rank, equivalently the isolated eigenvalues of finite algebraic multiplicity. For self-adjoint T these are the isolated eigenvalues of finite multiplicity.

Built on: Spectrum of an operator; Riesz projection; Eigenvalue multiplicity.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [UnboundedOperators §3.2 Essential spectrum (UO-C02)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators) (narrower).  
Status of the work: planned for UnboundedOperators, after §3.2.  
Needed by 2 papers (not checked):

- [Dong Li, Kai Yang, *The linearized cubic NLS has no embedded eigenvalue*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01419-3): as Discrete spectrum (non-self-adjoint linearized NLS operator)
- [Herbert Koch, Daniel Tataru, *Multisolitons for the cubic NLS in 1-d and their stability*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00148-8): as Discrete spectral data (eigenvalues of the focusing Zakharov–Shabat operator in a relatively compact open U⊂C₊, as poles of T counted with pole multiplicity)

### Divergence of a matrix field

Also: Matrix divergence; Row divergence; Double divergence; div div; Tensor divergence.  
For a matrix field M=(M_ij) on an open set of R^d or a torus (smooth, L¹_loc, or a matrix-valued Radon measure), its divergence div M is the vector distribution with components (div M)_i=Σ_j∂_jM_ij, i.e. ⟨(div M)_i,φ⟩=−Σ_j∫∂_jφ dM_ij; for time-dependent fields only spatial derivatives are taken. For symmetric M the double divergence div²M=div(div M)=Σ_{i,j}∂_i∂_jM_ij is the scalar distribution ⟨div²M,φ⟩=∫D²φ:dM, with a plus sign because two derivatives are moved.

Built on: Schwartz distribution.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [StokesReciprocity §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StokesReciprocity) (narrower).  
Status of the work: planned for PDE, after Conventions.  
Needed by 2 papers (not checked):

- [Karol Bołbotowski, Guy Bouchitté, *KANTOROVICH–RUBINSTEIN DUALITY THEORY FOR THE HESSIAN*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0065): as Double distributional divergence (double divergence of a symmetric-matrix-valued measure, ⟨div²σ,φ⟩=∫D²φ:dσ)
- [Alberto Enciso, Javier Peñafiel-Tomás, Daniel Peralta-Salas, *An extension theorem for weak solutions of the 3d incompressible Euler equations and applications to singular flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10012): as Matrix divergence (row divergence of smooth matrix fields in space-time, spatial derivatives only, weakly by integration by parts)

### Effective mass

Also: Effective mass of the polaron; m_eff(α); Inverse curvature of the energy–momentum relation.  
For an energy–momentum relation E(p) on R^d with its minimum at p=0, the effective mass is m_eff=lim_{p→0}|p|²/(2(E(p)−E(0))) when the limit exists, i.e. E(p)=E(0)+|p|²/(2m_eff)+o(|p|²). With kinetic energy −Δ (rather than −Δ/2) the free particle has m_eff=1/2.

Built on: Energy–momentum relation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for QuantumFoundations, after §8.3.  
Needed by 2 papers (not checked):

- [Morris Brooks, *Proof of the Landau-Pekar formula for the effective mass of the polaron at strong coupling*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01440-6): as Effective mass of the polaron (Fröhlich polaron in strong-coupling units; existence of the limit assumed)
- [Morris Brooks, Robert Seiringer, *The Fröhlich polaron at strong coupling: Part II — Energy-momentum relation and effective mass*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00150-0): as Effective mass (Fröhlich polaron at fixed α, punctured limit P→0 in R³)

### Eigenvalue counting function

Also: Spectral counting function; N(T,λ).  
For a self-adjoint operator T and λ∈R, N(T,λ)=dim Ran 1_{(−∞,λ)}(T)∈{0,1,…,∞}, where 1_{(−∞,λ)}(T) is the spectral projection. When the spectrum of T below λ consists of isolated eigenvalues of finite multiplicity it is the number of eigenvalues strictly less than λ counted with multiplicity; the variant N(T,λ+)=dim Ran 1_{(−∞,λ]}(T) counts eigenvalues ≤λ.

Built on: Spectral measure; Eigenvalue multiplicity; Self-adjoint operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchrodingerOperatorsAndSpectralTypes §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchrodingerOperatorsAndSpectralTypes) (same); [VariationalMethods §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VariationalMethods) (narrower); [LaplacianSpectraAndSpanningTrees §12.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LaplacianSpectraAndSpanningTrees) (narrower); [MaassForms §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MaassForms) (narrower).  
Needed by 2 papers (not checked):

- [Søren Fournais, Rupert L. Frank, Magnus Goffeng, Ayman Kachmar, Mikael Sundqvist, *Counting negative eigenvalues for the magnetic Pauli operator*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0029): as Eigenvalue counting function (strict count below λ for Pauli and magnetic Neumann operators on bounded planar domains)
- [Rupert L. Frank, Simon Larson, *Riesz means asymptotics for Dirichlet and Neumann Laplacians on Lipschitz domains*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01352-x): as Eigenvalue counting function (strict count N(λ,H)=#{n: λ_n(H)<λ} for Dirichlet and Neumann Laplacians)

### Ellipse

An ellipse is the image of the unit circle under an invertible affine map of the Euclidean plane; in principal coordinates its boundary is x²/a²+y²/b²=1 for a,b>0. The associated elliptical domain is the bounded open interior, and the closed elliptical region includes the boundary.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [MathematicalBilliards §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [BanachSpaceTheory §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachSpaceTheory) (narrower); [MathematicalBilliards §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [ChebyshevSeriesAndRationalApproximation §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ChebyshevSeriesAndRationalApproximation) (narrower).  
Status of the work: defined in MathematicalBilliards §1.2.  
Needed by 2 papers (not checked):

- [Hamid Hezari, Steve Zelditch, *One can hear the shape of ellipses of small eccentricity*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.4): as Ellipse (open elliptical billiard domain and its parametrized boundary)
- [Simon Eberle, Alessio Figalli, Georg S. Weiss, *Complete classification of global solutions to the obstacle problem*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.3): as Ellipsoid (solid closed ellipsoid in R^m (m≤N) up to rigid motion, used as the base of cylinders)

### Embedded eigenvalue

Also: Eigenvalue embedded in the essential spectrum; Eigenvalue embedded in the continuum.  
An embedded eigenvalue of a closed operator T is an eigenvalue (with eigenvector in the domain, e.g. an L² eigenfunction) that lies in the essential spectrum σ_ess(T). For Schrödinger-type operators these are eigenvalues inside or at the edge of the continuous spectrum.

Built on: Eigenvalue of an operator; Essential spectrum.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AutomorphicSpectralTheory §2.19 Weight-zero resolvent kernel](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory).  
Status of the work: planned for UnboundedOperators, after §3.2.  
Needed by 2 papers (not checked):

- [Dong Li, Kai Yang, *The linearized cubic NLS has no embedded eigenvalue*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01419-3): as Embedded eigenvalue (real λ with |λ|≥1 for the linearized NLS operator, eigenfunction in H²(R³;C²))
- [Nader Masmoudi, Weiren Zhao, *Nonlinear inviscid damping for a class of monotone shear flows in a finite channel*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.3): as Embedded eigenvalue (Rayleigh operator, eigenvalues in [u(0),u(1)])

### Empirical measure

For a finite configuration z₁,…,z_N and a specified positive scale a, its empirical measure is a^{-1}∑_{i=1}^Nδ_{z_i}. With a=N>0 it is a probability measure; other normalizations give a finite positive measure of mass N/a, and an empty configuration gives the zero measure.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [HardSphereDynamicsAndKineticLimits §10.1 The empirical measure](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HardSphereDynamicsAndKineticLimits) (narrower); [RandomMatrices §1.1 Empirical and spectral measures](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices) (narrower).  
Status of the work: defined in HardSphereDynamicsAndKineticLimits §10.1.  
Needed by 2 papers (not checked):

- [Thierry Bodineau, Isabelle Gallagher, Laure Saint-Raymond, Sergio Simonella, *Statistical dynamics of a hard sphere gas: fluctuating Boltzmann equation and large deviations*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.3): as Empirical measure (random N and deterministic scale μ_ε along hard-sphere trajectories)
- [Rikard Bøgvad, Boris Shapiro, Guillaume Tahar, Sangsan Warakkagun, *The translation geometry of Pólya’s shires*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0066): as Root-counting measure (zeros of a meromorphic function on a compact Riemann surface listed with multiplicity, scale a = total zero multiplicity (root-counting measure))

### Energy–momentum relation

Also: Dispersion relation; E(p); Ground-state energy at fixed total momentum.  
For a translation-invariant quantum system whose Hamiltonian H commutes strongly with the total momentum P, the energy–momentum relation is E(p)=inf{E∈R: (p,E)∈σ(P,H)}, p∈R^d, the bottom of the joint spectrum above p. When H decomposes as a direct integral of fiber Hamiltonians H_p over the spectrum of P (with the usual continuity in p), E(p)=inf σ(H_p).

Built on: Joint spectrum; Total momentum operator; Direct integral of Hilbert spaces.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for QuantumFoundations, after §8.3.  
Needed by 2 papers (not checked):

- [Morris Brooks, *Proof of the Landau-Pekar formula for the effective mass of the polaron at strong coupling*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01440-6): as Energy-momentum relation (Fröhlich polaron, minimum at p=0 equal to inf σ(H))
- [Morris Brooks, Robert Seiringer, *The Fröhlich polaron at strong coupling: Part II — Energy-momentum relation and effective mass*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00150-0): as Energy-momentum relation (Fröhlich polaron, E_α(P))

### Ergodic Schrödinger operator

Also: Ergodic family of Schrödinger operators; Dynamically defined Schrödinger operator; One-frequency quasiperiodic operator.  
Given an invertible ergodic measure-preserving transformation T of a probability space (Ω,P) and a bounded measurable sampling function v:Ω→R, the ergodic family is the family of discrete Schrödinger operators H_ω, ω∈Ω, on ℓ²(Z) with potentials V_ω(n)=v(T^nω). Quasiperiodic examples take Ω a torus with an irrational rotation; continuum analogues use an ergodic R-action and the index's Schrödinger operator.

Built on: Discrete Schrödinger operator.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchrodingerOperatorsAndSpectralTypes §4.5 Quasi-periodic trigonometric potentials](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchrodingerOperatorsAndSpectralTypes); [SubadditiveAndMultiplicativeErgodicTheorems §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SubadditiveAndMultiplicativeErgodicTheorems).  
Status of the work: planned for a new roadmap: discrete ergodic and quasi-periodic Schrödinger operators.  
Needed by 2 papers (not checked):

- [Artur Avila, Yoram Last, Mira Shamis, Qi Zhou, *On the abominable properties of the almost Mathieu operator with well-approximated frequencies*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0022): as Ergodic family of Schrödinger operators (discrete; almost Mathieu with Ω=R/2πZ and rotation by 2πα)
- [Lingrui Ge, Svetlana Jitomirskaya, Jiangong You, Qi Zhou, *Multiplicative Jensen’s formula and quantitative global theory of one-frequency Schrödinger operators*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10019): as Quasiperiodic Schrödinger operator (one-frequency quasiperiodic family over x↦x+α on R/Z with analytic sampling V; also complexified phase x+iε (non-self-adjoint))

### Evolution family

Also: Nonautonomous propagator; Linearized Boltzmann propagator.  
For a time-dependent family of linear generators L_t on specified spaces, an evolution family U(t,s), t≥s, maps initial data at s to solutions of ∂_t u=L_tu and satisfies U(s,s)=I and U(t,r)U(r,s)=U(t,s). Its dual acts on tests and satisfies ∂_sU*(t,s)ψ+L_s*U*(t,s)ψ=0, wherever the equations have their specified weak or strong meaning.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [ExponentialIntegrators §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExponentialIntegrators) (narrower); [DiracScatteringAndNonlinearFourierTransform §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiracScatteringAndNonlinearFourierTransform) (narrower).  
Status of the work: defined in ExponentialIntegrators §1.1.  
Needed by 2 papers (not checked):

- [Thierry Bodineau, Isabelle Gallagher, Laure Saint-Raymond, Sergio Simonella, *Statistical dynamics of a hard sphere gas: fluctuating Boltzmann equation and large deviations*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.3): as Linearized Boltzmann propagator (linearized Boltzmann evolution in Gaussian-weighted spaces)
- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Schrödinger propagator (unitary adiabatic Schrödinger propagator iε∂_sU_ε(s)=H(s)U_ε(s), U_ε(0)=I, for norm-smooth bounded self-adjoint H(s))

### Exponential approximation exponent

Also: β(α); Exponential approximation rate of an irrational number; Liouville exponent β(α); Exponent β of an irrational number; Exponential Liouville exponent.  
For irrational α with continued-fraction convergents p_n/q_n, β(α)=limsup_{n→∞}(log q_{n+1})/q_n∈[0,∞], equivalently limsup_{q→∞}−(1/q)log‖qα‖ with ‖·‖ the distance to the nearest integer. It measures exponentially good rational approximation; β(α)=0 for Diophantine α.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DiophantineApproximationAndTranscendence, after §0.5.  
Needed by 2 papers (not checked):

- [Artur Avila, Yoram Last, Mira Shamis, Qi Zhou, *On the abominable properties of the almost Mathieu operator with well-approximated frequencies*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0022): as Exponential approximation rate of an irrational number (irrational frequencies of the almost Mathieu operator)
- [Rui Han, Wilhelm Schlag, *Nonperturbative localization on the strip and Avila’s almost reducibility conjecture*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10038): as Exponent beta(alpha) of an irrational number (hypothesis β(α)=0)

### Finite propagation operator

Also: Controlled propagation; Bounded propagation; Propagation of an operator; Finite-range operator; r-local operator; Banded operator; Finite-propagation operator.  
T∈B(ℓ²(X;H)) has propagation at most R≥0 if 1_yT1_x=0 whenever d(x,y)>R, equivalently 1_BT1_A=0 whenever d(A,B)>R. The propagation of T is the infimum of such R, and T has finite propagation if it is finite. For general X-modules, use the support of T in X×X.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [OperatorAlgebraDynamics §D2.BoundedSequenceTranslation. The uniform Roe algebra of the integers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (narrower).  
Status of the work: in the new roadmap CoarseGeometryOfGroupsDictionary ([pull request #6372](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6372), open).  
Needed by 2 papers (not checked):

- [Diego Martínez, Federico Vigolo, *C*-rigidity of bounded geometry metric spaces*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-025-00155-3): as Finite propagation (ℓ²(X;H), X uniformly locally finite)
- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Finite-range operator (one common r for all times and realizations)

### Finite-range dependence

Also: r-dependence; Finite-range correlations; Independence at a distance; Finite range of dependence; Unit range of dependence; Finite-range dependent random field.  
A random field (ξ_x) or random operator indexed by a metric space such as Z^d has finite-range dependence (is r-dependent) if for all subsets Θ,Φ at distance greater than r the σ-algebras generated by the data in Θ and in Φ are independent.

Built on: Random operator; Compression of an operator.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [NormalAndPoissonApproximationForDependentSums §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NormalAndPoissonApproximationForDependentSums) (narrower).  
Status of the work: planned for NormalAndPoissonApproximationForDependentSums, after §1.1.  
Needed by 2 papers (not checked):

- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Finite-range disorder correlation (random restrictions H^Θ and H^Φ independent for dist(Θ,Φ)>r)
- [Scott Armstrong, Tuomo Kuusi, *Renormalization group and elliptic homogenization in high contrast*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01370-9): as Finite range of dependence (unit range, coefficient fields)

### First positive Neumann eigenfunction

Also: Second Neumann eigenfunction; mu_2-eigenfunction.  
A first positive Neumann eigenfunction is any nonzero Neumann eigenfunction whose eigenvalue is the least strictly positive Neumann eigenvalue. No sign, L² normalization or preferred basis of this eigenspace is implicit.

Built on: First positive Neumann eigenvalue; Neumann eigenfunction.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PDE §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (same).  
Needed by 2 papers (not checked):

- [Chris Judge, Sugata Mondal, *Euclidean triangles have no hot spots*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.3): as Second Neumann eigenfunction (real second Neumann eigenfunction on a triangle)
- [Hongbin Chen, Changfeng Gui, Ruofei Yao, *Uniqueness of critical points of the second Neumann eigenfunctions on triangles*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01398-x): as Second Neumann eigenfunction (real-valued μ₂-eigenfunction on a triangle)

### First positive Neumann eigenvalue

Also: Second Neumann eigenvalue; mu_2.  
For a connected bounded Lipschitz domain, the first positive Neumann eigenvalue is the least strictly positive λ admitting a Neumann eigenfunction. If eigenvalues are listed with multiplicity starting at μ₁=0, it is μ₂; if the list starts at λ₀=0, it is λ₁.

Built on: Neumann eigenfunction.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PDE §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (same).  
Needed by 2 papers (not checked):

- [Chris Judge, Sugata Mondal, *Euclidean triangles have no hot spots*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.3): as Second Neumann eigenvalue (Euclidean triangle, multiplicity allowed)
- [Hongbin Chen, Changfeng Gui, Ruofei Yao, *Uniqueness of critical points of the second Neumann eigenfunctions on triangles*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01398-x): as Second Neumann eigenvalue (μ₂ of a triangle (connected Lipschitz domain), Rayleigh quotient over mean-zero H¹ functions)

### Fisher information

Also: Fisher information functional; Linnik functional.  
For a nonnegative function h on R^d with √h∈H¹_loc, the Fisher information is I(h)=∫|∇h|²/h dv∈[0,∞], the integrand being set to zero where h=0; equivalently I(h)=4∫|∇√h|², and ∫h|∇log h|² for positive h. No unit-mass normalization is imposed; for probability densities it is the Fisher information of the translation family.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [DifferentialEntropyAndEntropyPower §2.1 Fisher information of smoothed laws](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialEntropyAndEntropyPower) (narrower); [LogConcaveFunctionalInequalities §1.3 Relative Fisher information](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogConcaveFunctionalInequalities) (narrower); [MarkovDiffusionOperators §Layer 8: entropy and logarithmic Sobolev inequalities under curvature](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovDiffusionOperators) (narrower).  
Status of the work: planned for DifferentialEntropyAndEntropyPower, after §2.1.  
Needed by 2 papers (not checked):

- [Nestor Guillen, Luis Silvestre, *The Landau equation does not blow up*, Acta Mathematica 234 (2025), no. 2](https://doi.org/10.4310/acta.2025.v234.n2.a2): as Fisher information (smooth nonnegative functions on R³)
- [Cyril Imbert, Luis Silvestre, Cédric Villani, *On the monotonicity of the Fisher information for the Boltzmann equation*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01376-3): as Fisher information (densities on R^d, and on S^{d−1} with spherical gradient and surface measure)

### Fourier coefficient

Also: Fourier coefficient on the torus; Fourier series coefficient.  
For u∈L¹(T^d), T^d=(R/2πZ)^d, and k∈Z^d, the k-th Fourier coefficient is û(k)=(2π)^{-d}∫_{T^d}u(x)e^{−ik·x}dx; for a distribution u on T^d it is (2π)^{-d}⟨u,e^{−ik·x}⟩. Distributions on T^d correspond bijectively to coefficient families of at most polynomial growth.

Built on: Distribution.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RelativisticQuantumFieldTheory §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativisticQuantumFieldTheory) (same); [RelativisticQuantumFieldTheory §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativisticQuantumFieldTheory) (same); [FastAndNonequispacedFourierTransforms §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FastAndNonequispacedFourierTransforms) (narrower); [FourierRestrictionSpacesAndKdV §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierRestrictionSpacesAndKdV) (narrower).  
Needed by 2 papers (not checked):

- [Yu Deng, Andrea R. Nahmod, Haitian Yue, *Invariant Gibbs measures and global strong solutions for nonlinear Schrödinger equations in dimension two*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.1): as Fourier coefficient on the torus (d=2, (2π)^{-2} normalization, extended to distributions)
- [Bjoern Bringmann, Yu Deng, Andrea R. Nahmod, Haitian Yue, *Invariant Gibbs measures for the three dimensional cubic nonlinear wave equation*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01254-4): as Fourier coefficient (T³, normalization (2π)^{-3}, extended to distributions)

### Fourier multiplier

Also: Fourier multiplier operator; m(D); Periodic Fourier multiplier; Bessel potential operator; ⟨∇⟩^s; Japanese bracket operator.  
For a measurable symbol m on R^d of at most polynomial growth (resp. m:Z^d→C on the torus T^d=(R/2πZ)^d), the Fourier multiplier m(D) acts on tempered (resp. periodic) distributions by (m(D)u)^(ξ)=m(ξ)û(ξ) (resp. by multiplying the k-th Fourier coefficient by m(k)), wherever the result is again a distribution. Examples: ∂_j has symbol iξ_j and Δ has −|ξ|² (for û=∫e^{−ix·ξ}u), the Bessel potentials ⟨∇⟩^s=(1−Δ)^{s/2} have ⟨ξ⟩^s, sharp truncations have indicator symbols, and time-dependent symbols such as cos(t⟨ξ⟩) are allowed. Boundedness on L^p or H^s is a separate property of the symbol.

Built on: Distribution; Fourier coefficient.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [HilbertTransformAndLittlewoodPaleyTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertTransformAndLittlewoodPaleyTheory) (narrower); [WidthsOfFunctionClasses §3.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WidthsOfFunctionClasses) (narrower).  
Status of the work: planned for PDE, after §7.2.  
Needed by 2 papers (not checked):

- [Bjoern Bringmann, Yu Deng, Andrea R. Nahmod, Haitian Yue, *Invariant Gibbs measures for the three dimensional cubic nonlinear wave equation*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01254-4): as Fourier multiplier (T³, symbols Z³→C: sharp finite cutoffs, polynomial-order and trigonometric time-dependent symbols); Bessel potential operator (Bessel potential ⟨∇⟩^{±1}=(1−Δ)^{±1/2} on T³, symbol ⟨n⟩^{±1} (value 1 at n=0)); Laplacian (Laplacian Δ on periodic distributions on T³, symbol −|n|²)
- [Otávio M. L. Gomide, Marcel Guardia, Tere M. Seara, Chongchun Zeng, *On small breathers of nonlinear Klein-Gordon equations via exponentially small homoclinic splitting*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01327-y): as Fourier multiplier on periodic functions (periodic functions of t, symbols |n²ω²−1|^{1/2}, 1−n²/k² and |n|)

### Fourier transform on a locally compact abelian group

Also: Mixed Fourier transform; Fourier transform on T×R; Plancherel transform on an LCA group.  
For a locally compact abelian group G with Haar measure and Pontryagin dual Ĝ, the Fourier transform of f∈L¹(G) is f̂(χ)=∫_Gf(x)conj(χ(x))dx, extended to L²(G) by Plancherel with the dual Haar measure. For G=T×R with T=R/2πZ, Ĝ=Z×R and f̂_k(η)=c∫∫f(x,y)e^{−ikx−iηy}dy dx: Fourier coefficients in x followed by the Fourier transform in y.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocallyCompactAbelianGroups §Notation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyCompactAbelianGroups) (same); [VonNeumannAlgebras §Layer 11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same); [BanachAlgebras §A7.CharactersAndUniqueness](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachAlgebras) (same).  
Needed by 2 papers (not checked):

- [Nader Masmoudi, Weiren Zhao, *Nonlinear inviscid damping for a class of monotone shear flows in a finite channel*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.3): as Mixed Fourier transform (G=T×R with normalization (2π)^{-1} and angular frequency, after zero extension in y)
- [Lior Alon, Mario Kummer, Pavel Kurasov, Cynthia Vinzant, *Higher dimensional Fourier quasicrystals from Lee–Yang varieties*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01307-8): as Fourier coefficient of a torus measure (Fourier–Stieltjes coefficients ∫exp(−2πi⟨y,k⟩)dm(y), k∈Z^n, of finite measures on R^n/Z^n)

### Free boundary

Also: Free boundary of an obstacle problem.  
In an obstacle problem on Ω, the free boundary is Ω∩∂{u>ψ}, the boundary inside Ω of the noncoincidence set; it coincides with Ω∩∂{u=ψ} since the two sets are complementary in Ω. It is an unknown of the problem, distinct from the fixed boundary ∂Ω.

Built on: Coincidence set.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CoulombAndRieszGases §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CoulombAndRieszGases).  
Status of the work: planned for CoulombAndRieszGases, after §1.6.  
Needed by 2 papers (not checked):

- [Genggeng Huang, Lan Tang, Xu-Jia Wang, *Regularity of free boundary for the Monge–Ampère obstacle problem*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0058): as Free boundary (boundary of the contact set {v=0} of the Monge–Ampère obstacle problem, interior to Ω)
- [Alessio Figalli, Xavier Ros-Oton, Joaquim Serra, *The singular set in the Stefan problem*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1026): as Free boundary (Stefan problem: relative boundary of {u>0} in Ω×(0,T); zero phase {u=0})

### Fröhlich Hamiltonian

Also: Fröhlich polaron Hamiltonian; Large polaron model; Lee–Low–Pines fiber Hamiltonian H_p.  
The Fröhlich Hamiltonian (in strong-coupling units, coupling α>0) is the self-adjoint operator on L²(R³)⊗F(L²(R³)) formally equal to −Δ_x+N−a*(v_x)−a(v_x) with v_x(y)=π^{−3/2}|y−x|^{−2}, N=α^{−2}dΓ(1) and creation/annihilation operators rescaled by α^{−1}; since v_x∉L², it is defined as the operator of the closure of the corresponding semibounded quadratic form. It commutes with the total momentum P, and the Lee–Low–Pines transformation decomposes it into the fiber Hamiltonians H_p=(p−P_f)²+N−a*(v)−a(v) on F, p∈R³.

Built on: Bosonic Fock space; Creation and annihilation operators; Second quantization; Operator associated with a closed form; Total momentum operator; Direct integral of Hilbert spaces.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 2 papers (not checked):

- [Morris Brooks, *Proof of the Landau-Pekar formula for the effective mass of the polaron at strong coupling*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01440-6): as Froehlich Hamiltonian (full Hamiltonian H, form closure (Lieb–Yamazaki)); Fiber Hamiltonian (fiber Hamiltonian H_p at total momentum p)
- [Morris Brooks, Robert Seiringer, *The Fröhlich polaron at strong coupling: Part II — Energy-momentum relation and effective mass*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00150-0): as Fröhlich Hamiltonian (strong-coupling units, α^{−2} CCR, form definition)

### Fundamental matrix

Also: Fundamental solution matrix; Transfer matrix.  
For a linear system Y′=A(t)Y with locally integrable matrix coefficients, a fundamental matrix is an invertible matrix-valued solution whose columns form a basis of solutions. The normalized fundamental matrix at t₀ satisfies Y(t₀)=I; the transfer matrix from s to t is Y(t)Y(s)^{-1}.

Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [DiracScatteringAndNonlinearFourierTransform §1.3 The propagator](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiracScatteringAndNonlinearFourierTransform) (wider).  
Status of the work: defined in DiracScatteringAndNonlinearFourierTransform §1.3.  
Needed by 2 papers (not checked):

- [Alexei Poltoratski, *Pointwise convergence of the non-linear Fourier transform*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.4): as Fundamental matrix (Dirac system normalized at t₀=0; Neumann and Dirichlet initial columns)
- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Schrödinger eigensolution (−y″+Vy=zy as a 2×2 first-order system; columns φ,θ with initial matrix R_β^{-1} at 0)

### Fundamental solution of the Laplacian

Also: Newtonian potential kernel; Free-space Green's function; Periodic Green's function of the Laplacian; Coulomb kernel; Logarithmic potential; Two-dimensional Coulomb potential; Newtonian kernel.  
A fundamental solution of the Laplacian on R^n is a distribution Φ with −ΔΦ=δ₀ (some authors use ΔΦ=δ₀): Φ(x)=−(1/2π)log|x| for n=2 and Φ(x)=|x|^{2−n}/(n(n−2)ω_n) for n≥3, ω_n the volume of the unit ball, unique up to harmonic functions or after a normalization at infinity. On a flat cylinder or torus one uses the periodic analogues, e.g. G(x,y)=−(1/4π)log(cosh y−cos x) on T_{2π}×R, and on a torus δ₀ is replaced by δ₀−1/|T|; convolution G∗ω solves −Δψ=ω.

Built on: Laplace operator; Schwartz distribution.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [CoulombAndRieszGases §Kernel.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CoulombAndRieszGases) (narrower).  
Status of the work: planned for PDE, after §3.4.  
Needed by 2 papers (not checked):

- [Shasha Liao, Zhiwu Lin, Hao Zhu, *On the stability and instability of Kelvin–Stuart cat’s-eye flows*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01426-4): as Green's function of the Laplacian on the periodic strip (periodic strip T_{2π}×R, −ΔG=δ_{(0,0)}, G=−(1/4π)ln(cosh y−cos x); ∇^⊥G is the Biot–Savart kernel)
- [Thomas Leblé, *The two-dimensional one-component plasma is hyperuniform*, Duke Mathematical Journal 175 (2026), no. 5](https://doi.org/10.1215/00127094-2025-0036): as Logarithmic potential (d = 2, −log|x| without the factor 1/(2π), +∞ at collisions)

### Furstenberg set

Also: (α,β)-Furstenberg set; Furstenberg set of curves; Furstenberg-type set.  
Let 0≤α and β≥0. A set E⊂R² is an (α,β)-Furstenberg set (of lines) if some family L of lines with dim_H L≥β (in the affine Grassmannian) has dim_H(E∩ℓ)≥α for every ℓ∈L. For curves, replace lines by graphs of functions from a family F⊂C^k(I) with the C^k metric: some F′⊂F with dim_H F′≥β has dim_H(graph f∩E)≥α for every f∈F′.

Built on: C^k norm.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ProjectionsSlicesAndKakeya, after §5.3.  
Needed by 2 papers (not checked):

- [Joshua Zahl, *On maximal functions associated to families of curves in the plane*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0026): as Furstenberg set (curves: graphs from 𝓕⊂C^k(I), Hausdorff dimension of F in the C^k metric)
- [Tuomas Orponen, Pablo Shmerkin, *Projections, Furstenberg sets, and the 𝐴𝐵𝐶 sum-product problem*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1073): as Furstenberg set (general (s,t), s∈(0,1], t∈[0,2], no measurability of F; associated line family L)

### Generalized surface quasi-geostrophic equation

Also: g-SQG equation; Modified SQG equation; α-SQG equation; Active scalar equation.  
For a parameter 0≤α<1, the generalized SQG equation is the active scalar equation ∂_tθ+u·∇θ=0 for θ(t,x) on R² (or a half-plane with the reflected kernel), with velocity u=∇^⊥(−Δ)^{−1+α}θ, i.e. u(x)=c_α∫(x−y)^⊥|x−y|^{−2−2α}θ(y)dy. The case α=0 is the 2D Euler equation in vorticity form and α=1/2 the surface quasi-geostrophic equation.

Built on: Biot–Savart law; Fractional Laplacian; Transport operator.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IncompressibleFluids §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids) (narrower); [IncompressibleFluids §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids) (narrower).  
Status of the work: in the new roadmap FluidInterfacesAndBoundaryLayersDictionary ([pull request #6530](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6530), open).  
Needed by 2 papers (not checked):

- [Andrej Zlatoš, *Local regularity and finite time singularity for the generalized SQG equation on the half-plane*, Duke Mathematical Journal 174 (2025), no. 17](https://doi.org/10.1215/00127094-2025-0024): as Generalized surface quasi-geostrophic equation (half-plane R×R₊, α∈(0,1/2), classical solutions)
- [Theodore D. Drivas, Tarek M. Elgindi, In-Jee Jeong, *Twisting in Hamiltonian flows and perfect fluids*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01285-x): as Generalized surface quasi-geostrophic equation (flat torus, a≥1/2, mean-zero scalar, classical solutions up to maximal lifespan)

### Heisenberg vertex operator algebra

Also: Free boson VOA; M(1); L(h); Heisenberg vertex algebra; Free-boson vertex algebra; Bosonic Fock space; Heisenberg Fock representation; Bosonic current modes.  
For a finite-dimensional complex vector space h with a nondegenerate symmetric bilinear form, the Heisenberg VOA is the vacuum module M(1) of the Heisenberg Lie algebra ĥ=h⊗C[t,t^{−1}]⊕CK, K acting by 1, with fields generated by h(z)=Σ_nh(n)z^{−n−1} and conformal vector ½Σ_ih_i(−1)h^i(−1)Ω for dual bases (h_i),(h^i). It is simple of central charge dim h and unitary for a real form on which the form is positive definite, but not regular.

Built on: Vertex operator algebra.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [VertexOperatorAlgebrasAndTensorCategories §Layer 0: conformal VOA foundations (0.3b)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VertexOperatorAlgebrasAndTensorCategories); [AffineLieAlgebras §A7.1 Free-field prerequisites](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AffineLieAlgebras) (narrower).  
Status of the work: planned for VertexOperatorAlgebrasAndTensorCategories, after Layer 0.  
Needed by 2 papers (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Heisenberg vertex operator algebra (the sub-VOA of L_l(g) generated by a Cartan subalgebra, unitary)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Heisenberg vertex algebra (rank r, generating fields χ^j(z), j=0,…,r−1); Bosonic current mode (rank-one differential realization J_l=ℏ∂_{t_l} (l>0), J_l=−l t_{−l} (l<0), J_0=0 on formal series in times)

### Hereditary C*-subalgebra

A C*-subalgebra D of a C*-algebra A is hereditary if 0≤a≤b with a∈A and b∈D imply a∈D. Equivalently DAD⊂D; for a positive element a the hereditary C*-subalgebra generated by a is the closure of aAa.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CStarAlgebras §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarAlgebras) (same); [VonNeumannAlgebras §Layer 2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Needed by 2 papers (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Hereditary C*-subalgebra (general)
- [Milan Donvil, Stefaan Vaes, *\(\mathrm{W}^{*}\)-Superrigidity for cocycle twisted group von Neumann algebras*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01320-5): as Corner (corner pMp of a von Neumann algebra for a projection p, regarded as a von Neumann algebra on pH with unit p)

### Herz–Schur multiplier

Also: Toeplitz-type Schur multiplier; Schur multiplier with symbol m(gh^{-1}).  
For a locally compact group G and φ:G→C, the Herz–Schur multiplier with symbol φ is the Schur multiplier on S_p(L²(G)), or on S_p(L²(V),L²(W)) for open V,W⊂G, with symbol (g,h)↦φ(gh^{-1}). For p=∞ its cb norm equals the cb multiplier norm of φ on the Fourier algebra (Bożejko–Fendler).

Built on: Schur multiplier; Completely bounded map.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SchattenClassesAndSchurMultipliers §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchattenClassesAndSchurMultipliers) (narrower).  
Status of the work: planned for SchattenClassesAndSchurMultipliers, after §9.1.  
Needed by 2 papers (not checked):

- [Javier Parcet, Mikael de la Salle, Eduardo Tablate, *The local geometry of idempotent Schur multipliers*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.6): as Herz-Schur multiplier (S_p versions, between L² of open subsets of a Lie group)
- [Milan Donvil, Stefaan Vaes, *\(\mathrm{W}^{*}\)-Superrigidity for cocycle twisted group von Neumann algebras*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01320-5): as Herz–Schur multiplier (discrete group, p=∞ (Schur multiplication on B(ℓ²Γ)), symbol written φ(s⁻¹t) instead of φ(gh⁻¹); norm = cb Fourier-multiplier norm)

### Hilbert transform

Also: Conjugate function operator; Hilbert transform on the line; Riesz (Szegő) projection onto positive frequencies (idempotent form).  
On R, Hf(x)=p.v.(1/π)∫f(x−y)dy/y, the Fourier multiplier with symbol −i sgn(ξ). Its idempotent form, the projection onto positive frequencies, has symbol 1_{(0,∞)}=(1+iH)/2 up to the value at 0. For a continuous homomorphism ϕ:G→R, the Hilbert transform along ϕ is the Fourier multiplier on LG with symbol 1_{(0,∞)}∘ϕ.

Built on: Fourier multiplier on a group von Neumann algebra.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [HilbertTransformAndLittlewoodPaleyTheory §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertTransformAndLittlewoodPaleyTheory) (narrower); [HilbertTransformAndLittlewoodPaleyTheory §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertTransformAndLittlewoodPaleyTheory) (narrower).  
Status of the work: planned for HilbertTransformAndLittlewoodPaleyTheory, after §2.2.  
Needed by 2 papers (not checked):

- [Javier Parcet, Mikael de la Salle, Eduardo Tablate, *The local geometry of idempotent Schur multipliers*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.6): as Hilbert transform (idempotent normalization 1_{(0,∞)}, and along homomorphisms ϕ:G→R on Lie groups)
- [Rowan Killip, Thierry Laurens, Monica Vişan, *Sharp well-posedness for the Benjamin–Ono equation*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01250-8): as Hilbert transform (line and circle, symbol −i sgn ξ with sgn 0=0; bounded on every H^s); Cauchy-Szego projection (Szegő projections C_± with symbols 1_{[0,∞)}(±ξ) on R and on T (C_+ keeps the zero frequency), iH=C_+−C_-; C_+ the orthogonal projection onto the Hardy space)

### Injective von Neumann algebra

Also: Amenable von Neumann algebra; Injective factor; Hypertrace characterization.  
A von Neumann algebra M⊂B(H) is injective (amenable) if there is a conditional expectation, i.e. a norm-one projection, from B(H) onto M, not required to be normal; this does not depend on the representation. By Connes' theorem it is equivalent to hyperfiniteness when the predual is separable.

Built on: Conditional expectation onto an operator subalgebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §13.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same); [VonNeumannAlgebras §13.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Needed by 2 papers (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Amenable von Neumann algebra (general)
- [Milan Donvil, Stefaan Vaes, *\(\mathrm{W}^{*}\)-Superrigidity for cocycle twisted group von Neumann algebras*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01320-5): as Amenable von Neumann algebra (tracial algebras, hypertrace formulation)

### Interior tensor product of Hilbert modules

Also: Interior tensor product; Internal tensor product.  
Let E be a right Hilbert B-module and F a right Hilbert C-module with a *-homomorphism π:B→L_C(F). The interior tensor product E⊗_B F is obtained by balancing the algebraic tensor product, quotienting by the zero-length vectors for ⟨ξ⊗η,ξ′⊗η′⟩=⟨η,π(⟨ξ,ξ′⟩)η′⟩, and completing.

Built on: Adjointable operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HilbertModules §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModules) (same).  
Needed by 2 papers (not checked):

- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as Interior tensor product (general)
- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Interior tensor product of Hilbert modules (including the Z/2-graded version with Koszul signs)

### Inverse Dirichlet Laplacian

Also: Dirichlet Green operator; Dirichlet Poisson operator; Solution operator of the Dirichlet problem for the Poisson equation.  
On a domain Ω where the Dirichlet Laplacian is invertible (for example bounded, or bounded in one direction like a periodic channel), Δ_D^{-1}f is the unique ψ∈H¹_0(Ω) with Δψ=f weakly, i.e. −∫∇ψ·∇φ̄=∫fφ̄ for all φ∈H¹_0(Ω). It is a bounded self-adjoint operator on L²(Ω), negative with the convention Δ=∑∂_j², compact when Ω is bounded, and its integral kernel is the Dirichlet Green function.

Built on: Sobolev space; Dirichlet boundary condition; Poisson equation.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PDE §4.4 The Dirichlet spectrum (D19)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE); [RiemannianGeometry §R5b. General normal second variation and hypersurface stability](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry).  
Status of the work: planned for PDE, after §4.4.  
Needed by 2 papers (not checked):

- [Nader Masmoudi, Weiren Zhao, *Nonlinear inviscid damping for a class of monotone shear flows in a finite channel*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.3): as Dirichlet inverse Laplacian (periodic channel T×[0,1]; modewise inverses of ∂_y²−k² with explicit Green kernels)
- [Andrej Zlatoš, *Maximal double-exponential growth for the Euler equation on the half-plane*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01374-5): as Dirichlet inverse Laplacian (planar domains including the half-plane and R², with a Green-function normalization at infinity)

### Joint spectrum

Also: Joint spectrum of strongly commuting self-adjoint operators; σ(T₁,…,T_k); Support of the joint spectral measure.  
Self-adjoint operators T₁,…,T_k on a Hilbert space commute strongly if their spectral measures (equivalently their resolvents or unitary groups) commute; then there is a unique projection-valued measure E on R^k with E(B₁×⋯×B_k)=E₁(B₁)⋯E_k(B_k). The joint spectrum σ(T₁,…,T_k) is the support of E, a closed subset of R^k.

Built on: Spectral measure; Self-adjoint operator.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RelativisticQuantumFieldTheory §4.1 Wightman models: definition and the free verifications](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativisticQuantumFieldTheory).  
Status of the work: planned for UnboundedOperators, after §2.5.  
Needed by 2 papers (not checked):

- [Morris Brooks, *Proof of the Landau-Pekar formula for the effective mass of the polaron at strong coupling*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01440-6): as Joint spectrum of strongly commuting self-adjoint operators ((P₁,P₂,P₃,H) in R³×R)
- [Morris Brooks, Robert Seiringer, *The Fröhlich polaron at strong coupling: Part II — Energy-momentum relation and effective mass*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00150-0): as Joint spectrum (the commuting tuple (P_1,P_2,P_3,H) of total momentum and Fröhlich Hamiltonian)

### Jones β-number

Also: β-number; Jones beta number; David–Semmes β_p number; Parabolic β-number; Jones flatness number.  
For a set Σ with measure σ (typically AD-regular), P∈Σ, r>0 and 1≤p<∞, β_p(P,r)=inf_H(σ(Δ_r(P))^{−1}∫_{Δ_r(P)}(dist(Q,H)/r)^pdσ(Q))^{1/p}, the infimum over affine planes H of the relevant dimension, Δ_r(P)=Σ∩B(P,r); Jones's β_∞ uses sup_{Q∈Δ_r(P)}dist(Q,H)/r. In the parabolic setting distances are parabolic and the competitors are the time-independent planes H×R.

Built on: Ahlfors–David regular set; Parabolic distance.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [GeometricMeasureTheory §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricMeasureTheory) (same).  
Needed by 2 papers (not checked):

- [Simon Bortz, Steve Hofmann, José María Martell, Kaj Nyström, *Solvability of the \(\mathrm{L}^{p}\) Dirichlet problem for the heat equation is equivalent to parabolic uniform rectifiability in the case of a parabolic Lipschitz graph*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01300-1): as Parabolic beta number (parabolic β̃_2 on Σ⊂R^n×R, t-independent hyperplanes, average over the surface ball)
- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Jones β-number (affine lines meeting 3Q, r=diam(Q), c₀=2√2/3)

### Kasparov group

Also: KK-group; Bivariant K-theory.  
For separable C*-algebras A,B, KK_i(A,B) is the abelian group of homotopy classes of degree-i Kasparov cycles, where homotopy is a cycle over C([0,1],B) with the specified endpoint evaluations, up to unitary module isomorphism. Addition is orthogonal direct sum and degenerate cycles represent zero.

Built on: Kasparov cycle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OperatorKTheory §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (wider); [OperatorKTheory §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (wider).  
Needed by 2 papers (not checked):

- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as Kasparov group (general)
- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Equivariant Kasparov group (G-equivariant KK^G(α,β) for actions of locally compact groups, in the Cuntz-pair picture (anchored equivariant Cuntz pairs modulo homotopy))

### Kasparov product

The Kasparov product is the composition KK_i(A,B)×KK_j(B,C)→KK_{i+j}(A,C), represented on E₁⊗_B E₂ by a cycle operator F satisfying the connection and positivity conditions. The connection condition is T_ξF₂−(−1)^{|ξ|}FT_ξ compact, together with the adjoint condition, where T_ξη=ξ⊗η; the positivity condition is π(a)[F₁⊗1,F]_grπ(a)*≥0 modulo compact operators for every a∈A. Existence and uniqueness of the resulting homotopy class define this bilinear composition independently of the representatives.

Built on: Compact Hilbert-module operator; Interior tensor product of Hilbert modules; Kasparov group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OperatorKTheory §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (wider).  
Needed by 2 papers (not checked):

- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as Kasparov product (general)
- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Kasparov product (G-equivariant Kasparov product KK^G(A,B)×KK^G(B,C)→KK^G(A,C), graded cycle picture)

### Kähler–Einstein metric

Also: Einstein–Kähler metric; Canonical Kähler–Einstein metric; Invariant Kähler–Einstein metric.  
A Kähler metric g is Kähler–Einstein if its Ricci tensor is a constant multiple of the metric, Ric(g)=cg, i.e. R_{jk̄}=cg_{jk̄} in holomorphic coordinates. On a bounded symmetric domain there is, up to scale on each irreducible factor, a unique complete invariant one, with c<0, a constant multiple of the Bergman metric on each factor.

Built on: Kähler metric; Ricci tensor.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ComplexHessianEquations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations); [BallQuotientsAndComplexHyperbolicLattices §2.3 Uniqueness, Ricci form and curvature](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices).  
Status of the work: planned for ComplexKahlerGeometry, after §6.1.  
Needed by 2 papers (not checked):

- [Sung-Yeon Kim, *Rationality of proper holomorphic maps between bounded symmetric domains of type one*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0060): as Canonical Kähler–Einstein metric (the canonical complete invariant metric on (products of) bounded symmetric domains, with a fixed normalization); Kähler–Einstein metric (c<0 on bounded symmetric domains)
- [Nikhil Savale, Ming Xiao, *Kähler–Einstein Bergman metrics on pseudoconvex domains of dimension two*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0071): as Kähler–Einstein metric (c unspecified, on bounded domains in C²)

### L^p Dirichlet problem solvability

Also: (D_p) solvability; L^p-solvability of the Dirichlet problem; Solvability of the L^p Dirichlet problem.  
Let Ω⊂R^{n+1} be an open set whose boundary is n-AD-regular with surface measure σ=H^n restricted to ∂Ω, and 1<p<∞. The L^p Dirichlet problem for the Laplacian is solvable in Ω if there is C such that the harmonic extension (Perron solution) H_f of every f∈C_c(∂Ω) satisfies ‖N(H_f)‖_{L^p(σ)}≤C‖f‖_{L^p(σ)}, N a nontangential maximal function of fixed aperture.

Built on: Harmonic extension; Nontangential maximal function; Ahlfors–David regular set.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EllipticProblemsOnNonsmoothDomains §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticProblemsOnNonsmoothDomains).  
Status of the work: planned for PDE, after §1.6.  
Needed by 2 papers (not checked):

- [Mihalis Mourgoglou, Xavier Tolsa, *The regularity problem for the Laplace equation in rough domains*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0044): as Dirichlet problem solvability (Laplacian, bounded or exterior domains with n-AD-regular boundary)
- [Simon Bortz, Steve Hofmann, José María Martell, Kaj Nyström, *Solvability of the \(\mathrm{L}^{p}\) Dirichlet problem for the heat equation is equivalent to parabolic uniform rectifiability in the case of a parabolic Lipschitz graph*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01300-1): as L^p Dirichlet solvability (heat equation and adjoint heat equation in a parabolic Lipschitz graph domain, parabolic surface measure, nontangential trace a.e. and uniqueness in the class N_au∈L^p)

### Landau–Pekar effective mass

Also: m_LP; Landau–Pekar constant; Classical polaron mass; Landau–Pekar mass; Pekar mass constant.  
The Landau–Pekar effective mass is m_LP=(2/3)‖∇φ^Pek‖²_{L²(R³)}, φ^Pek the radial Pekar minimizer; it is the effective mass of the classical (Landau–Pekar) polaron and is conjectured (Landau–Pekar; Spohn) to describe the strong-coupling asymptotics of the effective mass of the Fröhlich polaron.

Built on: Pekar functional; Effective mass.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 2 papers (not checked):

- [Morris Brooks, *Proof of the Landau-Pekar formula for the effective mass of the polaron at strong coupling*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01440-6): as Landau-Pekar constant (general)
- [Morris Brooks, Robert Seiringer, *The Fröhlich polaron at strong coupling: Part II — Energy-momentum relation and effective mass*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00150-0): as Landau–Pekar mass (m=(2/3)‖∇φ_Pek‖² in the paper's rescaling)

### Laplace operator

Also: Laplacian; Δ; Laplace–Beltrami operator (differential operator).  
For a C² function f on an open subset of R^n or a flat torus, Δf=Σ_j∂_j²f=div∇f (nonpositive as an operator); on a Riemannian manifold Δ_gf=div_g∇_gf. It acts componentwise on vector fields and extends to distributions by ⟨Δf,φ⟩=⟨f,Δφ⟩; on the torus R^d/(2πZ)^d it is the Fourier multiplier −|k|². Self-adjoint L² realizations (often of −Δ) and boundary conditions are separate choices.

Built on: Gradient; Divergence of a vector field; Schwartz distribution.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 2 papers (not checked):

- [William Cooperman, Keefer Rowan, *Exponential scalar mixing for the 2D Navier–Stokes equations with degenerate stochastic forcing*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01384-3): as Laplace operator (T², nonpositive sign, componentwise on vector fields, multiplier −|k|² on periodic distributions)
- [Sebastian Herr, Beomjong Kwak, *Global well-posedness of the cubic nonlinear Schrödinger equation on \(\mathbb{T} ^{2}\)*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01418-4): as Laplacian (R² and T² (periodic lift), multiplier −|ξ|²; sign as in i∂_tu+Δu and ΔQ−Q+Q³=0)

### Lorentz boost

Also: Lorentz transformation with velocity v.  
For |v|<1 let γ=(1−|v|²)^{-1/2}; the boost sending velocity v to rest is L_v(t,x)=(γ(t−v·x), x+[(γ−1)(v·x)/|v|²−γt]v), with L_0 the identity. It preserves −dt²+|dx|² and acts on tensor fields by the corresponding pullback, so a connection’s components transform as those of a one-form.

Built on: Connection form; Minkowski space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [CriticalDispersiveScattering §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CriticalDispersiveScattering).  
Status of the work: planned for LorentzianGeometry, after §1.1.  
Needed by 2 papers (not checked):

- [Sung-Jin Oh, Daniel Tataru, *The threshold conjecture for the energy critical hyperbolic Yang–Mills equation*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.1): as Lorentz boost (boosted Yang–Mills connections on R^{1+4})
- [Jonas Lührmann, Sung-Jin Oh, Sohrab Shahshahani, *Stability of the catenoid for the hyperbolic vanishing mean curvature equation outside symmetry*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01330-3): as Lorentz boost (boost Λ_ℓ, |ℓ|<1, on the first 1+n coordinates of R^{1+(n+1)}, acting trivially on X^{n+1})

### Modified Korteweg–de Vries equation

Also: mKdV; Complex mKdV (Hirota); Real mKdV.  
The complex (Hirota-type) mKdV equation for q:I×R→C is ∂_tq=−∂_x³q+6ε|q|²∂_xq, with ε=+1 defocusing and ε=−1 focusing; for real q it reduces to ∂_tq=−∂_x³q+2ε∂_x(q³). Other equations called complex mKdV, e.g. with ∂_x(|q|²q), are different.

Built on: Classical solution.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [IntegrableDispersiveEquations §1.2 The zero-curvature form](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegrableDispersiveEquations) (narrower); [FourierRestrictionSpacesAndKdV §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierRestrictionSpacesAndKdV) (narrower).  
Status of the work: planned for IntegrableDispersiveEquations, after §1.2.  
Needed by 2 papers (not checked):

- [Benjamin Harrop-Griffiths, Rowan Killip, Monica Vişan, *Sharp well-posedness for the cubic NLS and mKdV in $H^s({{\mathbb {R}}})$*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.4): as Modified Korteweg–de Vries equation (complex Hirota form and its real reduction on R)
- [Herbert Koch, Daniel Tataru, *Multisolitons for the cubic NLS in 1-d and their stability*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00148-8): as Modified Korteweg–de Vries equation (complex focusing Hirota form ∂_tu+∂_x³u+6|u|²∂_xu=0 on R (ε=−1); H^s solutions by extension of the smooth flow)

### Multilinear Fourier multiplier

Also: Multilinear multiplier operator; Trilinear Fourier multiplier; Trilinear multiplier symbol; Coifman–Meyer multiplier.  
Given a symbol m(ξ₁,…,ξ_k) on (R^n)^k, the k-linear multiplier operator is T_m(f₁,…,f_k)(x)=(2π)^{−kn}∫m(ξ₁,…,ξ_k)f̂₁(ξ₁)⋯f̂_k(ξ_k)e^{ix·(ξ₁+⋯+ξ_k)}dξ, for the transform û=∫e^{−ix·ξ}u. The output frequency is the sum of the input frequencies. A conjugated input enters with a minus sign, e.g. ξ=ξ₁−ξ₂+ξ₃ for C(u₁,ū₂,u₃).

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DispersiveHarmonicAnalysis §2.2 Bilinear Fourier multipliers and the Coifman–Meyer theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DispersiveHarmonicAnalysis) (narrower).  
Status of the work: planned for DispersiveHarmonicAnalysis, after §2.2.  
Needed by 2 papers (not checked):

- [Mihaela Ifrim, Ben Pineau, Daniel Tataru, *Global solutions for cubic quasilinear ultrahyperbolic Schrödinger flow*, Duke Mathematical Journal 175 (2026), no. 15](https://doi.org/10.1215/00127094-2025-0075): as Trilinear Fourier multiplier (trilinear, translation-invariant, phase type C(u₁,ū₂,u₃) with polynomial symbol)
- [Mihaela Ifrim, Daniel Tataru, *Global solutions for 1D cubic dispersive equations, part III: the quasilinear Schrödinger flow*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01356-7): as Multilinear Fourier multiplier (trilinear u₁ū₂u₃ on R, normalization (2π)^{-1}, polynomial symbols)

### Noncommutative L^p space

Also: L_p(M) of a von Neumann algebra; Haagerup L_p space; Connes–Hilsum spatial L_p space; L_p(LG).  
Let M be a von Neumann algebra with a normal semifinite faithful trace τ and 1≤p<∞. L_p(M,τ) is the completion of {x∈M: τ(|x|^p)<∞} for ‖x‖_p=τ(|x|^p)^{1/p}, equivalently a space of τ-measurable operators. For a non-tracial normal semifinite faithful weight one uses the constructions of Haagerup, Connes–Hilsum, or Kosaki (interpolation), which are isometrically isomorphic. The Schatten classes S_p are the case M=B(H) with the usual trace.

Built on: Plancherel weight.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NoncommutativeIntegration §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeIntegration) (wider); [NoncommutativeIntegration §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeIntegration) (wider); [NoncommutativeIntegration §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeIntegration) (same); [NoncommutativeIntegration §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeIntegration) (narrower); [NoncommutativeIntegration §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeIntegration) (narrower); [SchattenClassesAndSchurMultipliers §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchattenClassesAndSchurMultipliers) (narrower).  
Needed by 2 papers (not checked):

- [Javier Parcet, Mikael de la Salle, Eduardo Tablate, *The local geometry of idempotent Schur multipliers*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.6): as Noncommutative L_p space (L_p(LG) for nonunimodular G via the Connes–Hilsum description with the Plancherel weight; S_p)
- [Otte Heinävaara, *Tracial joint spectral measures*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01309-6): as Schatten class (M=B(ℓ²) with the usual trace: Schatten classes S_p for all 0<p<∞, quasi-normed for p<1)

### Nonlinear Schrödinger equation

Also: NLS; Focusing NLS; Defocusing NLS; Cubic–quintic NLS.  
For ψ:I×R^d→C, the nonlinear Schrödinger equation is i∂_tψ+Δψ+f(|ψ|²)ψ=0 with a real function f, e.g. a power f(s)=μs^{(p−1)/2} or a sum of powers; in this sign convention a positive coefficient is focusing and a negative one defocusing. It is invariant under phase rotation, translation and Galilean transformations and formally conserves the mass ∫|ψ|² and the energy ∫(½|∇ψ|²−½F(|ψ|²)), F′=f.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [NonlinearSchrodingerEquations §Conventions (The equation.; The general equation.)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonlinearSchrodingerEquations).  
Status of the work: defined in NonlinearSchrodingerEquations (Conventions).  
Needed by 2 papers (not checked):

- [Yvan Martel, *Asymptotic stability of small standing solitary waves of the one-dimensional cubic-quintic Schrödinger equation*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01270-4): as Cubic-quintic nonlinear Schrödinger equation (d=1, f(s)=s+s² (focusing cubic and focusing quintic))
- [Dong Li, Kai Yang, *The linearized cubic NLS has no embedded eigenvalue*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01419-3): as Nonlinear Schrödinger equation (focusing cubic NLS i∂_tψ+Δψ+|ψ|²ψ=0 on R³ (f(s)=s), H^{1/2}-critical)

### Nontangential approach region

Also: Nontangential cone; Cone of aperture α; Approach region.  
For an open set Ω⊂R^{n+1}, a boundary point x∈∂Ω and an aperture α>0, the nontangential approach region is γ_α(x)={y∈Ω:|y−x|<(1+α)dist(y,∂Ω)}. In the upper half-space it is comparable to a cone {(y,t):|y−x|<βt} with vertex x.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DiracScatteringAndNonlinearFourierTransform §2.3 Nontangential approach and maximal bounds](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiracScatteringAndNonlinearFourierTransform) (narrower); [RealVariableHarmonicAnalysis §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealVariableHarmonicAnalysis) (narrower).  
Status of the work: planned for RealVariableHarmonicAnalysis, after §1.1.  
Needed by 2 papers (not checked):

- [Mihalis Mourgoglou, Xavier Tolsa, *The regularity problem for the Laplace equation in rough domains*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0044): as Nontangential approach region (general open sets with boundary point x and aperture α)
- [Simon Bortz, Steve Hofmann, José María Martell, Kaj Nyström, *Solvability of the \(\mathrm{L}^{p}\) Dirichlet problem for the heat equation is equivalent to parabolic uniform rectifiability in the case of a parabolic Lipschitz graph*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01300-1): as Nontangential approach region (parabolic: Γ_a(P)={Y∈Ω: d_p(Y,P)<(1+a)dist_p(Y,Σ)} for the parabolic distance, fixed large aperture)

### Normal positive map

A positive linear map between von Neumann algebras is normal if it preserves suprema of bounded increasing nets of positive elements. Equivalently it is ultraweakly continuous; this includes positive functionals and normal *-homomorphisms.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same); [VonNeumannAlgebras §Layer 4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same).  
Needed by 2 papers (not checked):

- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as Normal positive map (general)
- [Milan Donvil, Stefaan Vaes, *\(\mathrm{W}^{*}\)-Superrigidity for cocycle twisted group von Neumann algebras*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01320-5): as Normal *-homomorphism (unital normal *-homomorphisms between von Neumann algebras)

### Patch solution

Also: Vortex patch; SQG patch; g-SQG patch solution; Contour dynamics solution.  
For an active scalar equation ∂_tθ+u·∇θ=0 with u obtained from θ by a (generalized) Biot–Savart law, a patch solution on [0,T) is θ(t)=Σ_kθ_k1_{Ω_k(t)} with constants θ_k and bounded open sets Ω_k(t) with pairwise disjoint closures, bounded by Jordan curves of a specified regularity (C^{1,γ}, H^s), varying continuously in t (e.g. in Hausdorff distance), whose boundaries move with normal velocity u·n. On a half-plane the patches may touch the boundary line.

Built on: Generalized surface quasi-geostrophic equation; Biot–Savart law; Kinematic boundary condition; Sobolev space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [IncompressibleFluids §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids).  
Status of the work: in the new roadmap FluidInterfacesAndBoundaryLayersDictionary ([pull request #6530](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6530), open).  
Needed by 2 papers (not checked):

- [Andrej Zlatoš, *Local regularity and finite time singularity for the generalized SQG equation on the half-plane*, Duke Mathematical Journal 174 (2025), no. 17](https://doi.org/10.1215/00127094-2025-0024): as Patch solution of the generalized SQG equation on the half-plane (g-SQG on the half-plane, finitely many patches with H³ (or H²) boundaries possibly touching the boundary line)
- [Zineb Hassainia, Taoufik Hmidi, Nader Masmoudi, *Rigorous derivation of the leapfrogging motion for planar Euler equations*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01368-3): as Vortex patch (2D Euler with the Biot–Savart law, finite signed sum of four patches of amplitude ±ε^{-2} and area πε², regular simple boundaries); Contour dynamics equation (contour dynamics formulation: ∂_tw_k·n_k=u(w_k)·n_k for each parametrized patch boundary, equivalently via the stream function)

### Pekar functional

Also: Pekar energy functional; F^Pek; E^Pek(ψ,φ); Choquard–Pekar functional; Pekar minimizer φ^Pek.  
For φ∈L²(R³) the Pekar functional is F^Pek(φ)=‖φ‖²+inf σ(−Δ−2v*Reφ), v(y)=π^{−3/2}|y|^{−2}, equivalently the infimum over normalized ψ∈H¹(R³) of E^Pek(ψ,φ)=‖φ‖²+⟨ψ,(−Δ−2v*Reφ)ψ⟩; minimizing instead over φ gives the Choquard–Pekar functional ⟨ψ,−Δψ⟩−∬|ψ(x)|²|ψ(y)|²|x−y|^{−1}dxdy. Minimizers exist and are unique up to translations and phase (Lieb), and φ^Pek denotes the radial minimizer, φ^Pek=v*|ψ^Pek|² with ψ^Pek≥0.

Built on: Schrödinger operator; Sobolev space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 2 papers (not checked):

- [Morris Brooks, *Proof of the Landau-Pekar formula for the effective mass of the polaron at strong coupling*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01440-6): as Pekar functional (F^Pek and E^Pek, e^Pek=min F^Pek); Pekar minimizer (the radial positive minimizer φ^Pek)
- [Morris Brooks, Robert Seiringer, *The Fröhlich polaron at strong coupling: Part II — Energy-momentum relation and effective mass*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00150-0): as Pekar functional (field formulation F_Pek(φ)=‖φ‖²+inf σ(−Δ+V_φ), no norm constraint on φ)

### Phase-rotation invariance

Also: Gauge invariance; U(1) symmetry; Phase rotation symmetry; Gauge covariance of a nonlinearity; Phase rotation invariance; U(1) equivariance; Phase invariance.  
A possibly nonlinear operator F on complex-valued functions is phase-rotation (gauge) covariant if F(e^{iθ}u)=e^{iθ}F(u) for all real θ. A homogeneous polynomial term with a factors u (or derivatives of u) and b factors ū is covariant iff a−b=1; for cubic terms this means uūu. The phase-covariant part of a homogeneous term F_k is (2π)^{-1}∫_0^{2π}e^{−iθ}F_k(e^{iθ}u)dθ.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [NonlinearSchrodingerEquations §2.1 Scaling, translations, phases and time reversal](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonlinearSchrodingerEquations); [NonlinearSchrodingerEquations §Layer 11: the Cauchy problem in a domain](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonlinearSchrodingerEquations).  
Status of the work: planned for NonlinearSchrodingerEquations, after §2.1.  
Needed by 2 papers (not checked):

- [Mihaela Ifrim, Ben Pineau, Daniel Tataru, *Global solutions for cubic quasilinear ultrahyperbolic Schrödinger flow*, Duke Mathematical Journal 175 (2026), no. 15](https://doi.org/10.1215/00127094-2025-0075): as Phase rotation symmetry (cubic phase-covariant component of a quasilinear nonlinearity, extracted by averaging over θ)
- [Mihaela Ifrim, Daniel Tataru, *Global solutions for 1D cubic dispersive equations, part III: the quasilinear Schrödinger flow*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01356-7): as Phase rotation symmetry (quasilinear Schrödinger equations, imposed on the cubic part)

### Poisson equation

Also: Weak solution of the Poisson equation; Distributional Poisson equation.  
For an open Ω⊂R^n and f∈L¹_loc(Ω) (or a distribution), the Poisson equation is Δu=f with Δ=∑∂_j². A distributional solution is u∈L¹_loc(Ω) with ∫uΔφ=⟨f,φ⟩ for every φ∈C_c^∞(Ω); classical solutions are C² and satisfy it pointwise, and boundary conditions are additional data.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FunctionSpacesOnDomainsAndBoundaries §8.4 Very weak solutions by transposition](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionSpacesOnDomainsAndBoundaries) (narrower).  
Status of the work: planned for PDE, after §4.2.  
Needed by 2 papers (not checked):

- [Simon Eberle, Alessio Figalli, Georg S. Weiss, *Complete classification of global solutions to the obstacle problem*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.3): as Weak solution of the Poisson equation (all of R^N, real-valued, no condition at infinity)
- [Shasha Liao, Zhiwu Lin, Hao Zhu, *On the stability and instability of Kelvin–Stuart cat’s-eye flows*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01426-4): as Weak solution of the Poisson equation (variational (Riesz) solution of −Δψ=ω in the homogeneous energy space of the periodic strip; also the α-twisted −Δ_α in H¹_α)

### Polytropic pressure law

Also: γ-law; Isentropic equation of state; Ideal gas law (isentropic).  
A polytropic (γ-law) equation of state is p(ρ)=Kρ^γ with adiabatic exponent γ>1 and K>0, for density ρ>0. The normalization K=1/γ makes the sound speed c=ρ^{(γ−1)/2}.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CompressibleEulerEquations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquations) (wider).  
Needed by 2 papers (not checked):

- [Jiajie Chen, Giorgio Cialdea, Steve Shkoller, Vlad Vicol, *Vorticity blowup in 2D compressible Euler equations*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0061): as Polytropic pressure law (K=1/γ, α=(γ−1)/2)
- [Tristan Buckmaster, Gonzalo Cao-Labora, Javier Gómez-Serrano, *Smooth imploding solutions for 3D compressible fluids*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.12): as Polytropic pressure law (κ=1/γ, γ>1 fixed)

### Prandtl equations

Also: Prandtl boundary-layer equations; Stationary Prandtl equation; Steady Prandtl system; Prandtl boundary layer equations; Prandtl system; Stationary Prandtl equations.  
The Prandtl boundary-layer equations on {x∈I, y>0} for a velocity (u,v) are ∂_tu+u∂_xu+v∂_yu−∂_y²u=−∂_xp_E(x,t) and ∂_xu+∂_yv=0. Boundary conditions are no-slip, u=v=0 at y=0, and matching, u→u_E as y→∞, where the outer Euler flow satisfies Bernoulli's law ∂_tu_E+u_E∂_xu_E=−∂_xp_E. The stationary equations drop the time derivatives, and boundary-layer scaling normalizes the viscosity to one.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap FluidInterfacesAndBoundaryLayersDictionary ([pull request #6530](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6530), open).  
Needed by 2 papers (not checked):

- [Sameer Iyer, Nader Masmoudi, *Reversal in the Stationary Prandtl Equations*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.31): as Stationary Prandtl equation (stationary, on (1,1+L)×(0,∞) with given outer flow u_E)
- [Sameer Iyer, Nader Masmoudi, *Global inviscid limit of 2D, stationary Navier-Stokes and stability of Prandtl expansions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10027): as Stationary Prandtl boundary layer equations (stationary, uniform outer flow (1,0,0), zero pressure gradient, prescribed in-flow datum)

### Principal W-algebra

Also: W-algebra W^k(g); Simple W-algebra W_k(g); Quantum Hamiltonian reduction; Discrete series W-algebra; W-algebra; W(gl_r) algebra; W_r algebra.  
For a simple Lie algebra g and level k≠−h^∨, the principal W-algebra W^k(g) is the vertex algebra obtained from the universal affine vertex algebra V^k(g) by Drinfeld–Sokolov quantum Hamiltonian reduction (BRST cohomology) with respect to a principal nilpotent element, and W_k(g) is its simple quotient. At the discrete-series levels k=(l+h^∨)/(l+h^∨+1)−h^∨, l∈Z_{>0}, W_k(g) is unitary and regular, and for simply laced g it is the commutant of the diagonal L_{l+1}(g) in L_l(g)⊗L_1(g) (Arakawa–Creutzig–Linshaw).

Built on: Vertex operator algebra; Affine vertex operator algebra; Commutant vertex operator algebra; Tensor product of vertex operator algebras.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VertexOperatorAlgebrasAndTensorCategories, after Layer 0.  
Needed by 2 papers (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Principal W-algebra (general); Discrete series W-algebra (discrete series: simple quotient W_{l′}(g), l′=(l+h^∨)/(l+h^∨+1)−h^∨, unitary and regular; coset realization for simply laced g)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as W-algebra (W^{1−r}(gl_r) via the explicit Heisenberg (Miura) realization, central charge r)

### Projective unitary representation

Also: Unitary projective representation; μ-representation; Scalar 2-cocycle; Multiplier of a projective representation.  
Let μ:G×G→T be a normalized scalar 2-cocycle on a group G: μ(g,h)μ(gh,k)=μ(h,k)μ(g,hk) and μ(e,g)=μ(g,e)=1. A projective unitary μ-representation of G on a Hilbert space H is a map π:G→U(H) with π(e)=1 and π(g)π(h)=μ(g,h)π(gh); μ is its multiplier, and rescaling π by scalars changes μ by a coboundary, leaving its class in H²(G,T).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OperatorAlgebraDynamics §D1.CentralTwists](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (wider); [QuantumFoundations §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumFoundations) (narrower); [NoncompactQuantumSymmetry §P.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncompactQuantumSymmetry) (narrower); [InductionRestriction §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/InductionRestriction) (narrower).  
Needed by 2 papers (not checked):

- [Milan Donvil, Stefaan Vaes, *\(\mathrm{W}^{*}\)-Superrigidity for cocycle twisted group von Neumann algebras*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01320-5): as Unitary projective representation (countable groups, nonzero finite-dimensional Hilbert space (finite-type condition))
- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Strongly continuous projective unitary representation (representations of Diff₊(S¹) and its covers)

### Pure point spectrum

Also: Pure point spectrum in a set; Point spectrum (pure).  
A self-adjoint operator H on a Hilbert space has pure point spectrum in a Borel set S if the range of its spectral projection E_H(S) is the closed span of eigenvectors of H. Equivalently, every spectral measure μ_ψ restricted to S is pure point, i.e. a countable sum of Dirac masses.

Built on: Spectral measure; Self-adjoint operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [UnboundedOperators §3.3 Pure-point/absolutely-continuous/singular decomposition (UO-C03)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators) (same).  
Status of the work: defined in UnboundedOperators §3.3.  
Needed by 2 papers (not checked):

- [Rui Han, Wilhelm Schlag, *Nonperturbative localization on the strip and Avila’s almost reducibility conjecture*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10038): as Pure point spectrum (dual operators on ℓ²(Z), in a Borel set)
- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Pure point spectrum (on an energy interval J)

### Quotient C*-algebra

For a closed two-sided ideal I of a C*-algebra A, the quotient A/I with the induced *-algebra operations and the quotient norm ‖a+I‖=inf_{x∈I}‖a+x‖ is a C*-algebra (closed ideals are self-adjoint). An action α leaving I invariant induces the quotient action α_g(a+I)=α_g(a)+I.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CStarAlgebras §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarAlgebras) (narrower); [BanachAlgebras §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachAlgebras) (wider); [OperatorAlgebraDynamics §D1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (narrower).  
Needed by 2 papers (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Quotient C*-algebra (general, with induced quotient action)
- [Pavlos Motakis, *Separable spaces of continuous functions as Calkin algebras*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1024): as Quotient Banach algebra (quotient A/I of a Banach algebra by a closed two-sided ideal, with quotient norm (no C*-identity))

### Radial limit

Also: Normal limit; Vertical boundary limit; Radial boundary value.  
For a function F on the upper half-plane, its normal (vertical) limit at s∈R is lim_{y↓0}F(s+iy) when it exists; on the unit disc the radial limit at e^{iθ} is lim_{r↑1}F(re^{iθ}). Values may lie in the Riemann sphere with the chordal metric, and uniformity on a set J means one threshold works for all s∈J.

Built on: Riemann sphere.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for DiscSelfMapsAndDenjoyWolff, after Conventions.  
Needed by 2 papers (not checked):

- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Normal limit (upper half-plane, chordal metric, uniform on J)
- [Jonathan Eckhardt, Aleksey Kostenko, *Trace formulas and inverse spectral theory for generalized indefinite strings*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01287-9): as Boundary value of a Herglotz–Nevanlinna function (a.e. vertical boundary values m(λ+i0)=lim_{ε↓0}m(λ+iε) of a Herglotz function, arbitrary on the exceptional null set)

### Reduced crossed product

For a C*-dynamical system (A,G,α) with locally compact group G, a faithful representation π:A→B(H) induces the regular covariant representation on L²(G,H) by (π̃(a)ξ)(h)=π(α_{h^{-1}}(a))ξ(h) and (λ_gξ)(h)=ξ(g^{-1}h). The reduced crossed product is the norm closure of the integrated operators for compactly supported continuous A-valued functions; for discrete G these are finite sums ∑_gπ̃(a_g)λ_g.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OperatorAlgebraDynamics §D2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (same).  
Needed by 2 papers (not checked):

- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as Reduced crossed product (discrete group actions, with amenability when identifying full and reduced products)
- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Reduced crossed product (general locally compact groups, via a faithful nondegenerate representation)

### Scaling-critical regularity

Also: Critical regularity; Supercritical regularity; Subcritical regularity; Critical Sobolev index.  
If an evolution equation is invariant under a scaling u↦u_λ (for Navier–Stokes u_λ(t,x)=λu(λ²t,λx)), its scaling-critical Sobolev index s_c is the one for which ‖u_λ(0)‖_{Ḣ^{s_c}} is independent of λ (s_c=d/2−1 for Navier–Stokes in R^d); Ḣ^s with s>s_c is subcritical and s<s_c supercritical. For equations with a family of scalings, such as Euler, criticality is instead measured against a fixed threshold.

Built on: Homogeneous Sobolev space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [IncompressibleFluids §Scaling.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids) (narrower); [GeometricWaveEquations §3.3 Energy, finite speed and scaling](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricWaveEquations) (narrower).  
Status of the work: planned for PDE, after Conventions.  
Needed by 2 papers (not checked):

- [Xiaoyutao Luo, *Illposedness of incompressible fluids in supercritical Sobolev spaces*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0074): as Supercritical regularity (Navier–Stokes s<1/2 (scaling); Euler s<5/2 (Lipschitz threshold, not scaling))
- [Jacek Jendrej, Andrew Lawrie, *Soliton resolution for energy-critical wave maps in the equivariant case*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1012): as Energy-critical scaling (energy-critical case: 2D wave maps, (u,∂_tu)↦(u(t/λ,r/λ),λ^{-1}∂_tu(t/λ,r/λ)) preserves the equation and the energy (s_c=1); stationary profiles Q_λ(r)=Q(r/λ))

### Scattering of a solution

Also: Scattering; Asymptotic profile convergence; Modified scattering; Scattering to a free solution; Asymptotic freedom; Scattering state.  
A global solution u(t) of an evolution equation scatters as t→+∞ in a norm X, relative to a reference flow S(t) (usually the linear propagator), if there is a profile u_+ with ‖S(t)^{-1}u(t)−u_+‖_X→0. Modified scattering allows a reference flow with a solution-dependent correction, such as a phase or corrected transport coordinates.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [NonlinearSchrodingerEquations §1.3 Scattering](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonlinearSchrodingerEquations) (narrower).  
Status of the work: planned for NonlinearSchrodingerEquations, after §1.3.  
Needed by 2 papers (not checked):

- [Nader Masmoudi, Weiren Zhao, *Nonlinear inviscid damping for a class of monotone shear flows in a finite channel*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.3): as Scattering (vorticity in shear-adapted (modified transport) coordinates converging to a profile in Gevrey norm at rate ε/⟨t⟩)
- [Mihaela Ifrim, Ben Pineau, Daniel Tataru, *Global solutions for cubic quasilinear ultrahyperbolic Schrödinger flow*, Duke Mathematical Journal 175 (2026), no. 15](https://doi.org/10.1215/00127094-2025-0075): as Scattering (forward scattering in H^s to the free ultrahyperbolic Schrödinger flow, with continuity of u₀↦u_∞)

### Schur multiplier

Also: Schur–Hadamard multiplier.  
For a σ-finite measure space Ω and an essentially bounded measurable symbol M on Ω×Ω, the Schur multiplier sends a Hilbert–Schmidt integral kernel k(x,y) to M(x,y)k(x,y). It acts on S_p when this operation on S₂∩S_p extends boundedly to S_p, using S_∞ to mean compact operators with the operator norm; for counting measure it is entrywise matrix multiplication.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchattenClassesAndSchurMultipliers §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchattenClassesAndSchurMultipliers) (same); [SchattenClassesAndSchurMultipliers §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchattenClassesAndSchurMultipliers) (same); [SchattenClassesAndSchurMultipliers §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchattenClassesAndSchurMultipliers) (narrower).  
Needed by 2 papers (not checked):

- [José M. Conde-Alonso, Adrián M. González-Pérez, Javier Parcet, Eduardo Tablate, *Schur multipliers in Schatten-von Neumann classes*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.5): as Schur multiplier (Ω=R^n or Z^n, principally 1<p<∞)
- [Javier Parcet, Mikael de la Salle, Eduardo Tablate, *The local geometry of idempotent Schur multipliers*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.6): as Schur multiplier (two σ-finite spaces X,Y, symbol in L^∞(X×Y), bounded extension to S_p(L²(X),L²(Y)), including idempotent (indicator) symbols)

### Second quantization

Also: dΓ(h); Γ(U); Number operator; Field momentum operator P_f.  
For a self-adjoint operator h on a Hilbert space 𝔥, dΓ(h) is the self-adjoint operator on F(𝔥) that acts on the n-particle sector as h⊗1⊗⋯⊗1+⋯+1⊗⋯⊗1⊗h (closure on finite-particle vectors), and for a unitary U, Γ(U)=⊕_nU^{⊗n}, so that Γ(e^{−ith})=e^{−itdΓ(h)}. The number operator is N=dΓ(1), multiplication by n on the n-particle sector, and for 𝔥=L²(R^d) the field momentum is P_f=dΓ(−i∇).

Built on: Bosonic Fock space; Self-adjoint operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [QuantumFoundations §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumFoundations) (same).  
Needed by 2 papers (not checked):

- [Morris Brooks, *Proof of the Landau-Pekar formula for the effective mass of the polaron at strong coupling*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01440-6): as Second quantization of a one-particle operator (dΓ(h) and Γ(U) on F(L²(R³))); Number operator (number operator, rescaled N=α^{−2}dΓ(1)=Σ_ja*(u_j)a(u_j)); Field momentum operator (field momentum P_f=dΓ(−i∇) implementing field translations)
- [Morris Brooks, Robert Seiringer, *The Fröhlich polaron at strong coupling: Part II — Energy-momentum relation and effective mass*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00150-0): as Second quantization (with α-rescaled a, a*: ∑⟨φ_n,bφ_m⟩a*(φ_n)a(φ_m)=α^{−2}dΓ(b))

### Semilinear elliptic equation

Also: Semilinear Poisson equation; Autonomous semilinear elliptic equation.  
A semilinear elliptic equation is Lu=F(x,u) (sometimes F(x,u,∇u)), where L is a linear second-order elliptic operator and the nonlinearity enters only in lower-order terms. The basic autonomous case is the semilinear Poisson equation Δu=F(u) on a domain Ω, with F defined on the range of u. Classical solutions are C² and satisfy it pointwise.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SolitaryWavesAndBlowUp §2.1 Bound states, regularity and decay](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SolitaryWavesAndBlowUp) (narrower); [SolitaryWavesAndBlowUp §4.3 The radial initial value problem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SolitaryWavesAndBlowUp) (narrower).  
Status of the work: planned for PDE, after §4.5.  
Needed by 2 papers (not checked):

- [Tarek M. Elgindi, Yupei Huang, Ayman Said, Chunjing Xie, *A classification theorem for steady Euler flows*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0087): as Semilinear elliptic equation (Δψ=F(ψ) pointwise on Ω with a single nonlinearity F, continuous on [a,b] and analytic on (a,b))
- [Moxun Tang, *Uniqueness of bound states to \(\Delta u-u+|u|^{p-1}u= 0\) in \(\mathbb{R}^{n} \), \(n\ge 3\)*, Inventiones mathematicae 243 (2026), no. 2](https://doi.org/10.1007/s00222-025-01379-0): as Weak solution of a semilinear elliptic equation (weak H¹(R^n) solutions of Δu+f(u)=0 in D′(R^n), f(u)=−u+|u|^{p−1}u with subcritical p); Radial initial value problem and its solution u(r; α) (radial shooting problem u″+((n−1)/r)u′+f(u)=0, u(0)=α, u′(0)=0, with solution u(r;α) on [0,∞))

### Sharp Fourier projection

Also: Fourier projection; Sharp frequency cutoff; Spectral projection P_S; Fourier truncation.  
For a set S of frequencies (S⊂Z^d on a torus, or measurable S⊂R^d), P_S is the Fourier multiplier with symbol 1_S: (P_Sf)^(ξ)=1_S(ξ)f̂(ξ). It is an orthogonal projection on L²; for finite S⊂Z^d, P_Sf is the trigonometric polynomial Σ_{ξ∈S}f̂(ξ)e^{iξ·x}. Its symbol is not smooth, unlike that of a Littlewood–Paley projection.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [WidthsOfFunctionClasses §3.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WidthsOfFunctionClasses); [HilbertTransformAndLittlewoodPaleyTheory §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertTransformAndLittlewoodPaleyTheory) (narrower).  
Status of the work: defined in WidthsOfFunctionClasses §3.0.  
Needed by 2 papers (not checked):

- [Sebastian Herr, Beomjong Kwak, *Strichartz estimates and global well-posedness of the cubic NLS on $\mathbb {T}^{2}$*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.11): as Fourier projection (bounded (finite) S⊂Z² on T²)
- [William Cooperman, Keefer Rowan, *Exponential scalar mixing for the 2D Navier–Stokes equations with degenerate stochastic forcing*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01384-3): as Fourier cutoff (S={k∈Z²: 0<|k|≤N} on mean-zero functions on T²)

### Simple C*-algebra

A simple C*-algebra is a nonzero C*-algebra whose only closed two-sided ideals are {0} and the whole algebra. Unitality is not required, and this is not the definition of simplicity of the underlying algebraic ring.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CStarClassification §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarClassification) (same).  
Needed by 2 papers (not checked):

- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as Simple C*-algebra (general)
- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Simple C*-algebra (general)

### Sobolev–Slobodeckij space

Also: Fractional Sobolev space; W^{s,p}(Ω); Gagliardo space.  
For an open Ω⊂R^d, 0<s<1 and 1≤p<∞, W^{s,p}(Ω) is the space of v∈L^p(Ω) with finite Gagliardo seminorm, normed by (‖v‖_p^p+[v]^p)^{1/p}; H^s(Ω)=W^{s,2}(Ω). On R^d, W^{s,2} equals the Bessel potential space H^{s,2} with equivalent norms, but for p≠2 the two scales differ; for s>1 the definition is applied to the derivatives of order ⌊s⌋.

Built on: Gagliardo seminorm.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [FunctionSpacesOnDomainsAndBoundaries §Conventions (Gagliardo energy; Fractional spaces on domains.)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionSpacesOnDomainsAndBoundaries).  
Status of the work: defined in FunctionSpacesOnDomainsAndBoundaries (Conventions).  
Needed by 2 papers (not checked):

- [Moritz Kassmann, Marvin Weidner, *The parabolic Harnack inequality for nonlocal equations*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2024-0008): as Fractional Sobolev space (p=2, s=α/2, normalization (2−α))
- [Scott Armstrong, Tuomo Kuusi, *Renormalization group and elliptic homogenization in high contrast*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01370-9): as Fractional Sobolev space (W^{s,p}(U) and H^s(U), 0<s<1, with volume-normalized Gagliardo seminorm; H^{1+s}(U)={f∈H¹(U): ∇f∈H^s(U)})

### Space of bounded p-variation

Also: V^p space; p-variation space; V² space; Bounded quadratic variation space.  
For 1≤p<∞ and a Banach space H (often C), V^p consists of functions v:R→H with finite p-variation sup(Σ_{k=1}^K‖v(t_k)−v(t_{k−1})‖^p)^{1/p} over finite nondecreasing sequences t₀≤…≤t_K. In the dispersive-PDE normalisation one also requires right-continuity and v(t)→0 as t→−∞, which makes the p-variation a norm; this is deterministic p-variation, not stochastic quadratic variation.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [YoungIntegrationAndRoughPaths §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YoungIntegrationAndRoughPaths) (narrower).  
Status of the work: planned for YoungIntegrationAndRoughPaths, after §1.1.  
Needed by 2 papers (not checked):

- [Sebastian Herr, Beomjong Kwak, *Strichartz estimates and global well-posedness of the cubic NLS on $\mathbb {T}^{2}$*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.11): as Bounded quadratic variation space (p=2, complex-valued, right-continuous, vanishing at −∞)
- [Sebastian Herr, Beomjong Kwak, *Global well-posedness of the cubic nonlinear Schrödinger equation on \(\mathbb{T} ^{2}\)*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01418-4): as p-variation space (p=2, complex-valued, vanishing at −∞, no right-continuity requirement)

### Space of strip-analytic periodic functions

Also: C^ω_δ(T,X); Analytic function on the circle with strip norm; ‖·‖_δ; Analytic function space on a strip; C^ω_h(T); Analytic strip function space; Real-analytic periodic functions on a strip.  
Let δ>0 and X be a finite-dimensional normed space or algebra (R, C, M(k,C), …). C^ω_δ(T,X) is the set of 1-periodic real-analytic f:R→X that extend holomorphically and boundedly to the strip {|Im z|<δ}, with values in the complexification of X. Its norm is ‖f‖_δ=sup_{|Im z|<δ}‖f(z)‖; C^ω(T,X)=∪_{δ>0}C^ω_δ(T,X), and ‖f‖₀=sup_T‖f‖.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [QuadratureRulesAndPeanoKernels §5.2 Analytic periodic integrands](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuadratureRulesAndPeanoKernels); [SpecialFunctionsMathieu §6.3 Expansions in the periodic eigenfunctions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsMathieu).  
Status of the work: planned for a new roadmap: discrete ergodic and quasi-periodic Schrödinger operators.  
Needed by 2 papers (not checked):

- [Rui Han, Wilhelm Schlag, *Nonperturbative localization on the strip and Avila’s almost reducibility conjecture*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10038): as Analytic function on the circle with strip norm (X=R, C, Mat(k,C), SL(2,R) (values in Mat(2,C) on the strip))
- [Lingrui Ge, Svetlana Jitomirskaya, Jiangong You, Qi Zhou, *Multiplicative Jensen’s formula and quantitative global theory of one-frequency Schrödinger operators*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10019): as Analytic strip function space (real one-periodic potentials, sup norms on smaller strips h′<h)

### Spacelike hypersurface

In a Lorentzian manifold (M,g) of signature (−,+,…,+), an embedded smooth hypersurface Σ is spacelike if the induced metric g restricted to TΣ is positive definite; equivalently its normal vectors are timelike.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LorentzianGeometry §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (wider); [LorentzianGeometry §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (narrower); [CompressibleEulerEquations §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquations) (narrower); [LorentzianGeometry §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (narrower).  
Needed by 2 papers (not checked):

- [Yakov Shlapentokh-Rothman, Maxime Van de Moortel, *Polynomial time decay for solutions of the Klein–Gordon equation on a subextremal Reissner–Nordström black hole*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0020): as Spacelike hypersurface (the initial slice Σ₀={t*=0} of Reissner–Nordström)
- [Steve Shkoller, Vlad Vicol, *The geometry of maximal development and shock formation for the Euler equations in multiple space dimensions*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01269-x): as Spacelike hypersurface (with respect to the acoustic metric of a compressible Euler solution: tangent (τ,v) satisfies |v−τu|²>c²τ²; constant-time tori)

### Spectrum of an operator

Also: Spectrum.  
For a closed densely defined operator T on a complex Banach space, the spectrum σ(T) consists of the complex numbers z for which T−zI:D(T)→X fails to have an everywhere-defined bounded inverse on X. Its complement is the resolvent set; self-adjoint Hilbert-space operators have real spectrum.

Built on: Self-adjoint operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SelfAdjointSpectralTheory §SA-D02](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/SelfAdjointSpectralTheory) (wider); [SelfAdjointSpectralTheory §SA-D01](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/SelfAdjointSpectralTheory) (wider).  
Needed by 2 papers (not checked):

- [Yulia Karpeshina, Leonid Parnovski, Roman Shterenberg, *Bethe–Sommerfeld Conjecture and absolutely continuous spectrum of multi-dimensional quasi-periodic Schrödinger operators*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.1): as Spectrum (closed self-adjoint Schrödinger operators)
- [Lingrui Ge, Svetlana Jitomirskaya, Jiangong You, Qi Zhou, *Multiplicative Jensen’s formula and quantitative global theory of one-frequency Schrödinger operators*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10019): as Common spectrum (spectrum Σ_{V,α}=σ(H_{V,x,α}) of the quasiperiodic operator; independence of the phase x for irrational α is a theorem)

### Square root of a nonnegative self-adjoint operator

Also: Square root of the Laplacian; P=√(−Δ_g); Half-wave generator.  
For a nonnegative self-adjoint operator T on a Hilbert space, its square root T^{1/2}=∫λ^{1/2}dE(λ) is the unique nonnegative self-adjoint operator whose square is T; if T has an orthonormal eigenbasis Te_j=μ_je_j then T^{1/2}e_j=μ_j^{1/2}e_j. For the Laplacian of a closed manifold, P=√(−Δ_g) has eigenvalues λ_j where −Δ_ge_j=λ_j²e_j, and generates the half-wave group e^{itP}.

Built on: Self-adjoint operator; Spectral measure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [UnboundedOperators §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators) (wider); [UnboundedOperators §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators) (narrower); [PolarDecomposition §PD-A20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/PolarDecomposition) (narrower).  
Needed by 2 papers (not checked):

- [Xiaoqi Huang, Christopher D. Sogge, *Curvature and sharp growth rates of log-quasimodes on compact manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-025-01315-2): as Square root of the Laplacian (P=√(−Δ_g) on a compact boundaryless manifold; spectral parameter refers to P)
- [Ali Feizmohammadi, Katya Krupchyk, Gunther Uhlmann, *Calderón problem for fractional Schrödinger operators on closed Riemannian manifolds*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01432-6): as Fractional Laplacian (fractional powers (−Δ_g)^α=Σλ_k^απ_k on a closed manifold, α∈(0,1) and non-integer α>0)

### Stabilization of a C*-algebra

Also: A⊗K; Stable C*-algebra; M_∞(A).  
The stabilization of a C*-algebra A is its tensor product A⊗K with the compact operators K on ℓ², minimal and maximal tensor products agreeing since K is nuclear; A is stable if A≅A⊗K. The union M_∞(A)=⋃_nM_n(A) under upper-left corner embeddings is a dense *-subalgebra of A⊗K.

Built on: Minimal C*-tensor product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CStarClassification §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarClassification) (same); [HilbertModules §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModules) (narrower).  
Needed by 2 papers (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Stabilization of a C*-algebra (general)
- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Stable C*-algebra (general)

### Steady water wave

Also: Steady periodic gravity water wave; Travelling water wave with vorticity.  
A steady periodic gravity water wave of period L with vorticity function γ is a fluid domain bounded below by a flat bed and above by an L-periodic free surface, together with a stream function ψ (in the frame moving with the wave) solving Δψ=−γ(ψ) in the fluid, ψ=0 on the free surface, ψ=−m on the bed, and the Bernoulli boundary condition on the free surface. Symmetric waves are even in the horizontal variable; overhanging surfaces are allowed unless excluded.

Built on: Stream function; Vorticity function; Bernoulli boundary condition.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap FluidInterfacesAndBoundaryLayersDictionary ([pull request #6530](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6530), open).  
Needed by 2 papers (not checked):

- [Erik Wahlén, Jörg Weber, *Large-amplitude steady gravity water waves with general vorticity and critical layers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0054): as Steady gravity water wave (physically admissible periodic domain, no sign condition on ∇ψ, symmetric waves)
- [Juan Dávila, Manuel del Pino, Monica Musso, Miles H. Wheeler, *Overhanging solitary water waves*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01404-w): as Steady water wave problem (2D gravity waves over a flat bed, general vorticity function γ, C^{2,α} free surface (possibly not a graph))

### Subcritical one-frequency cocycle

Also: Subcritical cocycle; Subcritical energy; Subcritical regime; Critical energy; Supercritical energy; Avila's trichotomy.  
An analytic one-frequency SL(2,C) cocycle (α,A), α irrational, is subcritical in Avila's sense if the Lyapunov exponent of the phase-complexified cocycle vanishes near zero, L(α,A(·+iε))=0 for all |ε| small. An energy E in the spectrum of a quasiperiodic Schrödinger operator is subcritical if its Schrödinger cocycle is; for such real cocycles this is equivalent to L=0 and acceleration ω=0.

Built on: Lyapunov exponent; Acceleration of an analytic cocycle; Schrödinger cocycle; Spectrum of an operator.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [SubadditiveAndMultiplicativeErgodicTheorems §4.6a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SubadditiveAndMultiplicativeErgodicTheorems) (same).  
Needed by 2 papers (not checked):

- [Lingrui Ge, Svetlana Jitomirskaya, Jiangong You, Qi Zhou, *Multiplicative Jensen’s formula and quantitative global theory of one-frequency Schrödinger operators*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10019): as Subcritical energy (energy E in the spectrum with L(E)=0 and ω(E)=0)
- [Rui Han, Wilhelm Schlag, *Nonperturbative localization on the strip and Avila’s almost reducibility conjecture*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10038): as Subcritical energy (subcritical part Σ_{α,0} of the spectrum; critical and supercritical also used)

### Symmetric tensor power of a Hilbert space

Also: Bosonic M-particle space; Sym^M(H); ⊗^M_sym H; H_M.  
For a Hilbert space H and M≥1, the symmetric tensor power ⊗^M_sym H is the closed subspace of the M-fold Hilbert tensor power ⊗^M H fixed by all permutations of the factors, equivalently the range of the orthogonal projection P_M=(1/M!)Σ_{σ∈S_M}U_σ, U_σ permuting factors. For H=C^N it has dimension binom(N+M−1,M) and is spanned by the product vectors v⊗…⊗v.

Built on: Hilbert tensor product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NoncompactQuantumSymmetry §P.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncompactQuantumSymmetry) (same); [OperatorAlgebraDynamics §D8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (same).  
Needed by 2 papers (not checked):

- [Fabio Nicola, Federico Riccardi, Paolo Tilli, *The Wehrl-type entropy conjecture for symmetric SU(N) coherent states: Cases of equality and stability*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0070): as Symmetric tensor power of a Hilbert space (H=C^N, with the irreducible representation R↦R^{⊗M} of SU(N))
- [Morris Brooks, Robert Seiringer, *The Fröhlich polaron at strong coupling: Part II — Energy-momentum relation and effective mass*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00150-0): as Symmetric tensor power (h=L²(R³), n-particle sector as permutation-symmetric functions in L²((R³)^n), zeroth power C)

### Tangential gradient

Also: Tangential derivative; Arclength derivative; Gradient along a rectifiable set.  
For a countably k-rectifiable set E⊂R^n with H^k(E∩K)<∞ for compact K and a Lipschitz function f on E, the tangential gradient ∇_Ef(x)∈T_xE is defined at H^k-a.e. x as the gradient at x of the restriction of a Lipschitz extension of f to the affine approximate tangent plane x+T_xE; it does not depend on the extension. On a C¹ curve with regular parametrization z(α) this is the arclength derivative ∂_sf=|z_α|^{-1}∂_αf, with ∇_Ef=(∂_sf)z_s.

Built on: Approximate tangent space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [GeometricMeasureTheory §2.3 Tangential differentiation and the tangential area formula](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricMeasureTheory) (wider).  
Status of the work: defined in GeometricMeasureTheory §2.3.  
Needed by 2 papers (not checked):

- [Mihalis Mourgoglou, Xavier Tolsa, *The regularity problem for the Laplace equation in rough domains*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0044): as Tangential gradient (Lipschitz f on an n-rectifiable boundary with locally finite H^n measure)
- [Diego Córdoba, Alberto Enciso, Nastasia Grubic, *Finite-time singularity formation for angle-crested water waves*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0063): as Arclength derivative (k=1: arclength derivative along a regular parametrized planar curve, one-sided limits at a corner)

### Time-frequency shift

Also: Phase-space shift; Translation–modulation operator; π(z); Schrödinger representation operator.  
For z=(x,ω)∈R^d×R^d, the time-frequency shift π(z)=M_ωT_x acts on functions on R^d by (π(z)g)(y)=e^{2πiω·y}g(y−x). Each π(z) is unitary on L²(R^d), and π(z)π(z′)=e^{−2πix·ω′}π(z+z′), so z↦π(z) is a projective unitary representation of R^{2d} (the Schrödinger representation of the Heisenberg group).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [HeisenbergImprimitivity §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModules/HeisenbergImprimitivity) (wider); [HeisenbergImprimitivity §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModules/HeisenbergImprimitivity) (wider); [OperatorAlgebraDynamics §D1.CentralTwists](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (wider).  
Needed by 2 papers (checked):

- [Jaime Gómez, André Guerra, João P. G. Ramos, Paolo Tilli, *Stability of the Faber-Krahn inequality for the short-time Fourier transform*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01248-2): as Time-frequency shift (only φ_{z0}=π(z0)φ for the Gaussian φ, with R^{2d} identified with C^d)
- [Laurent Bétermin, Markus Faulhuber, Stefan Steinerberger, *A variational principle for Gaussian lattice sums*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10040): as Time-frequency shift (d=1)

### Timelike hypersurface

Also: Timelike graph; Timelike embedding; Time-like hypersurface.  
In a Lorentzian manifold of signature (−,+,…,+), an embedded (or immersed) hypersurface is timelike if its induced metric is Lorentzian, equivalently its tangent spaces contain timelike vectors, equivalently its normal vectors are spacelike; an embedding Φ into Minkowski space is timelike when Φ*η is Lorentzian. In R^{1+(n+1)} the graph x_{n+1}=u(t,x) is timelike exactly when 1−u_t²+|∇_xu|²>0.

Built on: Lorentzian metric; Minkowski space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [LorentzianGeometry §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (wider); [LorentzianGeometry §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (narrower).  
Needed by 2 papers (checked):

- [Albert Ai, Mihaela Ifrim, Daniel Tataru, *The time-like minimal surface equation in Minkowski space: low regularity solutions*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01231-3): as Time-like graph (graphs x_{n+1}=u(t,x) in Minkowski space, condition 1−u_t²+|∇u|²>0 on the data and the solution)
- [Jonas Lührmann, Sung-Jin Oh, Sohrab Shahshahani, *Stability of the catenoid for the hyperbolic vanishing mean curvature equation outside symmetry*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01330-3): as Timelike hypersurface (embedded (n+1)-dimensional hypersurfaces of R^{1+(n+1)}, timelike embeddings Φ)

### Timelike minimal surface equation

Also: Hyperbolic vanishing mean curvature equation; HVMC equation; Hyperbolic minimal surface equation; Timelike maximal hypersurface equation; Born–Infeld equation; Membrane equation.  
For an (n+1)-manifold M and a timelike embedding Φ:M→R^{1+(n+1)} into Minkowski space, the timelike minimal surface (hyperbolic vanishing mean curvature) equation is □_{Φ*η}Φ=0 componentwise, i.e. the mean curvature vector of Φ(M) vanishes; it is the Euler–Lagrange equation of the area ∫_M|det Φ*η|^{1/2} and is invariant under diffeomorphisms of M, so solutions are unique only up to reparametrization. For a timelike graph x_{n+1}=u(t,x) (1−u_t²+|∇u|²>0) it is the quasilinear wave equation −∂_t(u_t/√(1−u_t²+|∇u|²))+Σ_i∂_i(u_{x_i}/√(1−u_t²+|∇u|²))=0, equivalently g^{αβ}∂_α∂_βu=0 for the induced metric; the Cauchy problem prescribes (Φ,∂_tΦ) or (u,∂_tu) at t=0.

Built on: Minkowski space; Timelike hypersurface; Lorentzian metric; Wave operator; Mean curvature vector.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricWaveEquations, after §8.2.  
Needed by 2 papers (checked):

- [Albert Ai, Mihaela Ifrim, Daniel Tataru, *The time-like minimal surface equation in Minkowski space: low regularity solutions*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01231-3): as Time-like minimal surface equation (graph form x_{n+1}=u(t,x), low-regularity ℋ^s solutions interpreted as limits of smooth solutions)
- [Jonas Lührmann, Sung-Jin Oh, Sohrab Shahshahani, *Stability of the catenoid for the hyperbolic vanishing mean curvature equation outside symmetry*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01330-3): as Hyperbolic vanishing mean curvature equation (parametric form for timelike embeddings of an (n+1)-manifold, solutions unique up to diffeomorphism; Cauchy problem near the Lorentzian catenoid)

### Total momentum operator

Also: Generator of joint translations; P=−i∇_x+P_f.  
For a particle in R^d coupled to a bosonic field, the total momentum on L²(R^d)⊗F(L²(R^d)) is the triple of strongly commuting self-adjoint operators P_k=−i∂_{x_k}⊗1+1⊗(P_f)_k, P_f=dΓ(−i∇), the Stone generators of the joint translations of particle and field. A translation-invariant Hamiltonian commutes strongly with P, so the joint spectrum of (P,H) is defined.

Built on: Second quantization; Hilbert tensor product; Joint spectrum.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for QuantumFoundations, after §8.3.  
Needed by 2 papers (checked):

- [Morris Brooks, *Proof of the Landau-Pekar formula for the effective mass of the polaron at strong coupling*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01440-6): as Total momentum operator (Fröhlich polaron, d=3)
- [Morris Brooks, Robert Seiringer, *The Fröhlich polaron at strong coupling: Part II — Energy-momentum relation and effective mass*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00150-0): as Total momentum operator (Fröhlich model, P=−i∇_x+dΓ(−i∇), written −i∇_x+α²∫k a*_ka_kdk with rescaled field operators)

### Trace operator

Also: Sobolev trace; Boundary trace; Trace map; Boundary value.  
For a bounded Lipschitz (or C¹) domain Ω⊂R^n and 1≤p<∞, the trace operator is the unique bounded linear map Tr:W^{1,p}(Ω)→L^p(∂Ω,H^{n−1}) with Tr u=u|_{∂Ω} for u smooth up to the boundary; for 1<p<∞ its range is W^{1−1/p,p}(∂Ω) (H^{1/2}(∂Ω) for p=2). Analogous trace maps on higher-order and weighted Sobolev spaces lower the order by 1/p.

Built on: Sobolev space; Sobolev–Slobodeckij space; Smooth domain.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [PDE §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (narrower).  
Status of the work: planned for EllipticProblemsOnNonsmoothDomains, after §5.1.  
Needed by 2 papers (checked):

- [Søren Fournais, Rupert L. Frank, Magnus Goffeng, Ayman Kachmar, Mikael Sundqvist, *Counting negative eigenvalues for the magnetic Pauli operator*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0029): as Sobolev trace (H¹(Ω;C)→L²(∂Ω,ds) on smooth bounded planar domains)
- [Diego Córdoba, Alberto Enciso, Nastasia Grubic, *Finite-time singularity formation for angle-crested water waves*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0063): as Boundary trace (boundary values of the water velocity: continuous limits, and traces from corner-weighted Sobolev classes onto half-order boundary spaces)

### Trace-preserving homomorphism

For C*-algebras equipped with specified traces τ_A and τ_B, a *-homomorphism φ:A→B is trace preserving when τ_B∘φ=τ_A. A trace-preserving embedding additionally requires injectivity, and for von Neumann algebras normality is a separate requirement.

Built on: Tracial state.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FactorRigidity §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FactorRigidity); [FactorRigidity §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FactorRigidity); [AmenableTracesOnCStarAlgebras §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AmenableTracesOnCStarAlgebras).  
Status of the work: planned for TracesOnCStarAlgebras, after §1.1.  
Needed by 2 papers (checked):

- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as Trace-preserving homomorphism (tracial C*-embeddings and normal von Neumann embeddings)
- [Milan Donvil, Stefaan Vaes, *\(\mathrm{W}^{*}\)-Superrigidity for cocycle twisted group von Neumann algebras*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01320-5): as Trace-preserving action (actions of countable groups by trace-preserving normal *-automorphisms of a tracial von Neumann algebra)

### Tracial state

Also: Normalized trace; Trace.  
A tracial state on a C*-algebra A is a state τ satisfying τ(ab)=τ(ba) for all a,b∈A. This is a bounded normalized trace, not an arbitrary unbounded tracial weight.

Built on: State on a C*-algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [AmenableTracesOnCStarAlgebras §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AmenableTracesOnCStarAlgebras) (same); [OperatorKTheory §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (wider).  
Needed by 2 papers (checked):

- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as Tracial state (general)
- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Tracial state (unital C*-algebras; extension τ⊗Tr to (A⊗K)_+ with values in [0,∞]; unique trace (monotracial))

### Trigonometric polynomial

Also: Finite Fourier series; Trigonometric potential.  
A trigonometric polynomial on T=R/Z is a finite sum p(x)=Σ_{|k|≤d}c_ke^{2πikx}; on T^m one sums over a finite set of k∈Z^m. It is real-valued iff c_{−k} is the complex conjugate of c_k, and its degree is max{|k|: c_k≠0}.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [PositiveDefiniteSequencesAndToeplitzForms §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveDefiniteSequencesAndToeplitzForms) (narrower); [PolynomialInterpolationAndBestApproximation §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PolynomialInterpolationAndBestApproximation) (narrower).  
Status of the work: defined in PositiveDefiniteSequencesAndToeplitzForms (Conventions).  
Needed by 2 papers (checked):

- [Rui Han, Wilhelm Schlag, *Nonperturbative localization on the strip and Avila’s almost reducibility conjecture*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10038): as Trigonometric polynomial (real-valued, mean zero (v̂₀=0), degree exactly d)
- [Lingrui Ge, Svetlana Jitomirskaya, Jiangong You, Qi Zhou, *Multiplicative Jensen’s formula and quantitative global theory of one-frequency Schrödinger operators*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10019): as Trigonometric polynomial (one variable, exact degree d means V_d≠0 (and V_{−d}≠0 for real V))

### Von Neumann crossed product

Also: W*-crossed product; M⋊_αG; Crossed product von Neumann algebra; Group-measure-space construction; A⋊G.  
For a W*-dynamical system (M,G,α) with M⊂B(H), the crossed product M⋊_αG is the von Neumann algebra on L²(G,H) generated by π_α(M), (π_α(x)ξ)(g)=α_{g^{-1}}(x)ξ(g), and the translations (λ_hξ)(g)=ξ(h^{-1}g); up to isomorphism it does not depend on the faithful normal representation. For abelian G it carries the dual action of the Pontryagin dual Ĝ.

Built on: W*-dynamical system; Left regular representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [VonNeumannAlgebras §V8.LCHRegularNormalBridge](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same); [VonNeumannAlgebras §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same); [VonNeumannAlgebras §Layer 8: Group algebras, actions, and discrete crossed products](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower); [VonNeumannAlgebras §Layer 11: Weights, Connes invariants, and continuous cores](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Needed by 2 papers (checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Crossed product of a von Neumann algebra (general, dual action for abelian G)
- [Milan Donvil, Stefaan Vaes, *\(\mathrm{W}^{*}\)-Superrigidity for cocycle twisted group von Neumann algebras*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01320-5): as Crossed product von Neumann algebra (trace-preserving actions of countable groups on tracial von Neumann algebras)

### Wave map

Also: Wave maps equation; Hyperbolic harmonic map; Nonlinear σ-model.  
A map φ:R^{1+d}→(M,h) from Minkowski space into a Riemannian manifold is a wave map if it is a critical point of ∫h(∂^μφ,∂_μφ)dtdx, i.e. its tension field vanishes, (φ*∇)^μ∂_μφ=0, indices raised by the Minkowski metric of signature (−,+,…,+); in local coordinates □φ^k+Γ^k_{ij}(φ)∂^μφ^i∂_μφ^j=0 with □=−∂_t²+Δ. For M a Lie group G with bi-invariant metric and d=1 it reads ∂_t(φ^{−1}∂_tφ)=∂_x(φ^{−1}∂_xφ).

Built on: Minkowski space; Wave operator; Bi-invariant Riemannian metric; Left logarithmic derivative.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricWaveEquations §3.1 The wave map equation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricWaveEquations) (narrower); [GeometricWaveEquations §8.2 General targets](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricWaveEquations) (narrower).  
Status of the work: planned for GeometricWaveEquations, after §8.2.  
Needed by 2 papers (checked):

- [Bjoern Bringmann, *Invariant Gibbs measures for \((1+1)\)-dimensional wave maps into Lie groups*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01414-8): as Wave map (d=1, target a compact Lie group with bi-invariant metric, low-regularity (Gibbs/white-noise) data)
- [Jacek Jendrej, Andrew Lawrie, *Soliton resolution for energy-critical wave maps in the equivariant case*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1012): as Wave map (d=2, target the round S²⊂R³, k-equivariant (corotational) reduction u_tt−u_rr−r^{-1}u_r+k²sin(2u)/(2r²)=0, finite-energy strong solutions; action normalised with a factor ½)

### Weak solution of the incompressible Euler equations

Also: Distributional solution of the Euler equations.  
A weak solution on T^n×(0,T) (or a domain) is a pair (u,p) with u∈L²_loc and p∈L¹_loc such that ∂_tu+div(u⊗u)+∇p=0 and div u=0 in the sense of distributions: ∫∫(u·∂_tφ+(u⊗u):∇φ+p div φ)dxdt=0 for all smooth compactly supported test vector fields φ, and ∫∫u·∇ψ dxdt=0 for all scalar test functions ψ. Initial data, when prescribed, are attained in a weak sense.

Built on: Distribution; Incompressible Euler equations.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for IncompressibleFlows, after Layer 5.  
Needed by 2 papers (checked):

- [Vikram Giri, Hyunju Kwon, Matthew Novack, *The $L^3$-based strong Onsager theorem*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.4): as Weak solution of the incompressible Euler equations (T³, u∈C⁰_tL³, p∈C⁰_tL^{3/2})
- [Alberto Enciso, Antonio J. Fernández, David Ruiz, Pieralberto Sicbaldi, *A Schiffer-type problem for annuli with applications to stationary planar Euler flows*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0054): as Stationary weak Euler solution (stationary (time-independent) weak solutions on R², (v,p)∈L²_loc×L¹_loc)

### Weyl–Titchmarsh function

Also: Weyl function; Weyl m-function; Titchmarsh–Weyl m-function.  
For a half-line canonical (or Schrödinger, Dirac, Jacobi) system in the limit-point case at ∞, the Weyl function m(z), Im z>0, is the unique point of ⋂_{x≥0}D(x,z); it is a Herglotz function, possibly a real or infinite constant for degenerate Hamiltonians. For −y″+Vy=zy with solutions θ,φ normalized at 0 it is the m(z) for which θ(·,z)+m(z)φ(·,z) is square integrable at ∞.

Built on: Weyl disk; Limit-point case; Herglotz function.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DiracScatteringAndNonlinearFourierTransform §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiracScatteringAndNonlinearFourierTransform) (narrower).  
Status of the work: planned for DiracScatteringAndNonlinearFourierTransform, after §6.4.  
Needed by 2 papers (checked):

- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Weyl function (limit-point canonical systems including degenerate constants; Schrödinger specialization)
- [Jonathan Eckhardt, Aleksey Kostenko, *Trace formulas and inverse spectral theory for generalized indefinite strings*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01287-9): as Weyl–Titchmarsh function (generalized indefinite strings: m(z)=ψ′(0−)/(zψ(0)) for the Weyl solution ψ∈dot H¹[0,L)∩L²([0,L);υ))

### Wick power

Also: Wick ordering; Wick-ordered power; Renormalized power; :φ^n:.  
For a centred real Gaussian x of variance σ>0, :xⁿ: = σ^{n/2}He_n(x/√σ). For a centred complex Gaussian u with E|u|²=σ, :|u|^{2p}: = (−1)^p p! σ^p L_p^{(0)}(|u|²/σ) and :|u|^{2p}u: = (−1)^p p! σ^p L_p^{(1)}(|u|²/σ)·u; for example :|u|²: = |u|²−σ and :|u|²u: = (|u|²−2σ)u. For a Gaussian field, :φⁿ: is the limit (in probability or L^p, in a negative Sobolev space) of the Wick powers of regularisations φ_N, with σ_N = E|φ_N(x)|².

Built on: Gaussian free field; Fourier partial sum operator.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [WienerChaosAndMalliavinCalculus §1.2 Wick powers and exponentials](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WienerChaosAndMalliavinCalculus) (narrower).  
Status of the work: planned for WienerChaosAndMalliavinCalculus, after §1.2.  
Needed by 2 papers (checked and corrected):

- [Yu Deng, Andrea R. Nahmod, Haitian Yue, *Invariant Gibbs measures and global strong solutions for nonlinear Schrödinger equations in dimension two*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.1): as Wick-ordered power (complex Wick polynomials with variance parameter σ, σ_N from sharp truncation); Wick-ordered power of the free field (Wick power of the complex 2D free field as an H^{0−} limit of truncations, ρ-almost surely)
- [Bjoern Bringmann, Yu Deng, Andrea R. Nahmod, Haitian Yue, *Invariant Gibbs measures for the three dimensional cubic nonlinear wave equation*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01254-4): as Wick power (real field on T³ with sharp cube truncation |n|_∞≤N: :v²:,:v³:,:v⁴: as Hermite polynomials with variance C_N)

### (p,q)-ellipticity condition

Also: Nonuniform ellipticity condition; (p,q)-nonuniform ellipticity.  
For 1<p≤q, an integrand F that is C² in z satisfies the (p,q)-ellipticity condition if (|z|²+μ²)^{(p−2)/2}|ξ|²≤D²_zF(x,z)[ξ,ξ] and |D²_zF(x,z)|≤L[(|z|²+μ²)^{(q−2)/2}+(|z|²+μ²)^{(p−2)/2}] for all x, ξ and z (z≠0 when μ=0). The ellipticity ratio may then grow like |z|^{q−p}.

Built on: (p,q)-growth condition.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Cristiana De Filippis, Giuseppe Mingione, *The sharp growth rate in nonuniformly elliptic Schauder theory*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0075): as (p,q)-ellipticity condition (same parameters p,q,μ,L as the growth condition)

### (p,q)-growth condition

Also: Nonstandard growth condition; p,q-growth.  
For 1<p≤q, an integrand F(x,z) has (p,q)-growth if c|z|^p−C≤F(x,z)≤C(1+|z|^q) for all x,z, often in the form (|z|²+μ²)^{p/2}≤F(x,z)≤L[(|z|²+μ²)^{q/2}+(|z|²+μ²)^{p/2}] with 0≤μ≤1 and L≥1. The case p=q is standard p-growth.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Cristiana De Filippis, Giuseppe Mingione, *The sharp growth rate in nonuniformly elliptic Schauder theory*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0075): as (p,q)-growth condition (non-degenerate form with μ∈[0,1], L≥1, lower constant 1)

### *-functor

Also: Dagger functor; Fully faithful *-functor.  
A *-functor between C*-categories is a C-linear functor F with F(g*)=F(g)* for every morphism g; it is fully faithful if it is bijective on Hom spaces. Between C*-tensor categories one also requires a unitary monoidal structure, and between braided ones compatibility with the braidings.

Built on: Braided C*-tensor category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CategoricalOperatorAlgebras §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CategoricalOperatorAlgebras) (same).  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as *-functor (general)

### 2-quasitrace

Also: Quasitrace; Quasitracial state; QT(A).  
A 2-quasitrace on a C*-algebra A is a function τ:A→C with τ(x*x)=τ(xx*)≥0, linear on every commutative C*-subalgebra, with τ(a+ib)=τ(a)+iτ(b) for self-adjoint a,b, and extending to M_2(A) with the same properties; it is normalized if τ(1)=1, and QT(A) is the set of normalized ones. Bounded traces are 2-quasitraces, and by Haagerup's theorem every bounded 2-quasitrace on a unital exact C*-algebra is a trace.

Built on: Tracial state.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TracesOnCStarAlgebras §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TracesOnCStarAlgebras).  
Status of the work: planned for TracesOnCStarAlgebras, after §1.3.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as 2-quasitrace (unital, normalized)

### Action–angle coordinates

Also: Action-angle variables; Travel-time angular coordinate.  
Near a family of periodic orbits of an integrable Hamiltonian system with one degree of freedom, such as a planar steady flow with stream function ψ, action–angle coordinates (I,θ) consist of an orbit label I (the action, or another first integral) and an angle θ∈R/2πZ that increases uniformly along the flow: θ is 2π/μ times the travel time from a reference transversal. In them the flow is θ̇=2π/μ(I).

Built on: Period function; Hamiltonian vector field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [IntegrableSystems §2.4 Action–angle coordinates](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/IntegrableSystems) (wider).  
Status of the work: defined in IntegrableSystems §2.4.  
Needed by 1 paper (not checked):

- [Theodore D. Drivas, Tarek M. Elgindi, In-Jee Jeong, *Twisting in Hamiltonian flows and perfect fluids*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01285-x): as Action-angle coordinate (orbit label ψ* rather than the action; angle lifted continuously to the cover)

### Acylindrical action

Also: Acylindrical group action.  
An isometric action of a group G on a metric space S is acylindrical if for every ε>0 there are R,N>0 such that for all x,y∈S with d(x,y)≥R at most N elements g∈G satisfy both d(x,gx)≤ε and d(y,gy)≤ε.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Acylindrical action (general)

### Acylindrically hyperbolic group

Also: Acylindrically hyperbolic.  
A group is acylindrically hyperbolic if it admits a non-elementary acylindrical action by isometries on a Gromov hyperbolic geodesic metric space. Equivalently (Osin) it contains a proper infinite hyperbolically embedded subgroup.

Built on: Acylindrical action; Non-elementary action on a hyperbolic space; Gromov hyperbolic space; Hyperbolically embedded collection of subgroups.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Acylindrically hyperbolic group (general)
