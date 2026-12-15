# Analysis & PDE: definitions 601 to 700 of 924

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Modulus of a family of measures

Also: Fuglede modulus; p-modulus; Modulus of a curve family.  
For a measure space (X,μ), p≥1 and a family ℳ of measures on X (on σ-algebras containing that of μ), Mod_p(ℳ)=inf∫ρ^pdμ over Borel ρ:X→[0,∞] with ∫ρdλ≥1 for all λ∈ℳ, with inf∅=∞. The modulus of a curve family is the case of arc-length measures on curves.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [QuasiregularMaps §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuasiregularMaps).  
Status of the work: planned for QuasiregularMaps, after §5.3.  
Needed by 1 paper (not checked):

- [Ilia Binder, Hrant Hakobyan, Wen-Bo Li, *Conformal dimension of the Brownian graph*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0059): as Fuglede modulus (finite-valued Borel densities ρ)

### Moment curve

Also: Twisted cubic (n=3); Veronese curve.  
The moment curve in R^n is γ(t)=(t,t²,…,t^n), usually restricted to t∈[0,1]; it is the model nondegenerate curve, det(γ′(t),…,γ^{(n)}(t)) being a nonzero constant.

Built on: Nondegenerate curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Dominique Maldague, *A sharp square function estimate for the moment curve in \(\mathbb{R}^{3}\)*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01282-0): as Moment curve (n=3, 0≤t≤1, image M³)

### Monge–Ampère obstacle problem

Also: Obstacle problem for the Monge–Ampère equation.  
Given a domain Ω⊂R^n, a nonnegative density f and boundary data g>0, the (zero-obstacle) Monge–Ampère obstacle problem seeks a convex v≥0 on Ω with v=g on ∂Ω and Monge–Ampère measure MA_v=f·1_{v>0}dx in the Aleksandrov sense. The contact set {v=0} is an unknown, and the equation has zero Monge–Ampère measure on it.

Built on: Aleksandrov solution; Coincidence set; Dirichlet boundary condition.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for OptimalTransport, after §6.4.  
Needed by 1 paper (not checked):

- [Genggeng Huang, Lan Tang, Xu-Jia Wang, *Regularity of free boundary for the Monge–Ampère obstacle problem*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0058): as Monge–Ampère obstacle problem (positive boundary data, contact set of positive volume)

### Monokinetic measure

Also: Monokinetic distribution; ρ⊗δ_{v(x)}.  
For a measure ρ on R^d and a measurable velocity field v:R^d→R^d, the monokinetic measure ρ⊗δ_{v(x)} on R^d×R^d is the push-forward of ρ under x↦(x,v(x)): ∫φ(x,w)d(ρ⊗δ_{v(x)})=∫φ(x,v(x))dρ(x). All particles at a point x move with the single velocity v(x).

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [OptimalTransport §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport) (narrower); [ArithmeticDynamics §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Richard M. Höfer, Richard Schubert, *Sedimentation of particles with very small inertia I: Convergence to the transport-Stokes equation*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0038): as Monokinetic measure (v=u*(t)+g/(6πγ_N), ρ a probability density on R³)

### Morse polynomial

Also: Morse polynomial of a continuous function; Local Morse contribution; Critical-group polynomial.  
For a function φ on a compact manifold with finitely many (topologically) critical points, the Morse polynomial is P_φ(t)=∑_x∑_q rank H_q(U_x∩{φ≤φ(x)+ε}, U_x∩{φ≤φ(x)−ε})t^q, summed over critical points x with small neighbourhoods U_x and small ε>0, the local terms being the Poincaré polynomials of the local critical groups. For a Morse function it is ∑_xt^{ind(x)}.

Built on: Topologically regular point; Poincaré polynomial; Betti number.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MorseTheory §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseTheory).  
Status of the work: planned for MorseTheory, after §4.4.  
Needed by 1 paper (not checked):

- [Gregory Berkolaiko, Igor Zelenko, *Morse inequalities for ordered eigenvalues of generic self-adjoint families*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01284-y): as Morse polynomial of a continuous function (continuous φ with finitely many topologically critical points)

### Multi-bubble configuration

Also: Multi-soliton configuration; Multi-bubble; Superposition of rescaled ground states.  
Let W be a stationary solution (bubble, soliton) of an equation invariant under a group of symmetries (scalings, and possibly translations, Lorentz boosts or target isometries). A multi-bubble configuration is a finite superposition Σ_{j=1}^N ι_jW_{λ_j,x_j,…} of transformed copies with signs or orientations ι_j and parameters (λ_j,x_j,…), plus the constant background that fixes the behaviour at spatial infinity; N=0 gives the background alone. For k-equivariant wave maps into S² with Q(r)=2arctan(r^k) it is the state (mπ,0)+Σ_jι_j((Q(r/λ_j),0)−(π,0)) with ι_j=±1, λ_j>0, m∈Z.

Built on: Harmonic map; Scaling-critical regularity; k-equivariant map.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SolitaryWavesAndBlowUp §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SolitaryWavesAndBlowUp); [IntegrableDispersiveEquations §6.4 Separation into solitons](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegrableDispersiveEquations).  
Status of the work: planned for a new roadmap: partial differential equations: nonlocal operators with jump kernels, elliptic homogenization, the hyperbolic Yang–Mills equation and soliton resolution for critical waves.  
Needed by 1 paper (not checked):

- [Jacek Jendrej, Andrew Lawrie, *Soliton resolution for energy-critical wave maps in the equivariant case*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1012): as Multi-bubble configuration (k-equivariant wave maps into S², signs ι_j=±1, scales λ_j>0, integer m, N≥0 (N=0 allowed in the global case))

### Multi-well potential

Also: Multiple-well potential; Potential with equal-depth wells.  
A multi-well potential is a nonnegative continuous (usually smooth) function V:R^k→[0,∞) whose zero set Σ=V^{-1}(0), the set of wells, is finite with at least two points, so all wells have equal depth zero. Usual additional hypotheses, which must be specified, are nondegeneracy (positive-definite Hessian at each well) and coercive growth at infinity such as y·∇V(y)≥α|y|² for large |y|.

Built on: Vacuum manifold.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConstructiveFieldTheoryPhi4 §0.2 The φ⁴, Gaussian and Ising single-site measures](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4); [TurningPointsAndUniformAiryExpansions §Beyond this roadmap (a roadmap for a roadmap; do not implement)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TurningPointsAndUniformAiryExpansions).  
Status of the work: planned for a new roadmap: phase transitions and free boundaries: Allen–Cahn, one-phase Bernoulli and blow-up limits.  
Needed by 1 paper (not checked):

- [Fabrice Bethuel, *Asymptotics for 2-dimensional vectorial Allen-Cahn systems*, Acta Mathematica 234 (2025), no. 2](https://doi.org/10.4310/acta.2025.v234.n2.a1): as Multi-well potential (smooth, q≥2 nondegenerate wells, coercive growth y·∇V(y)≥α∞|y|² and V→∞)

### Multidegree of a multiprojective variety

Also: Multidegree; Multiprojective degree.  
For a subvariety X⊂(P¹)^n of pure dimension c, its class in the Chow ring Z[h_1,…,h_n]/(h_1²,…,h_n²) is Σ_K d_K h^K over (n−c)-element sets K, and the d_K form its multidegree. For a c-element set J, d_{[n]∖J} is the number of points of a generic fibre of the projection π_J:X→(P¹)^J, zero when π_J is not dominant; products of higher-dimensional projective spaces are treated alike with powers of the hyperplane classes.

Built on: Multiprojective variety.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeightsRationalPointsAndObstructions §5.9a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions); [HeightsRationalPointsAndObstructionsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructionsPartII).  
Status of the work: planned for SchemeAndStackFoundations, after §5.12.  
Needed by 1 paper (not checked):

- [Lior Alon, Mario Kummer, Pavel Kurasov, Cynthia Vinzant, *Higher dimensional Fourier quasicrystals from Lee–Yang varieties*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01307-8): as Multidegree ((P¹)^n, indexed by the complement [n]∖J of the projected coordinates)

### Multiply connected planar domain

Also: Doubly connected domain; n-connected domain; Finitely connected domain; Connectivity of a planar domain.  
A domain Ω⊂C has connectivity n if its complement Ĉ∖Ω in the Riemann sphere has exactly n connected components; n=1 is simply connected, n=2 doubly connected, n≥2 multiply connected. For a bounded domain with smooth boundary, connectivity n is equivalent to ∂Ω having exactly n components, each a smooth Jordan curve.

Built on: Smooth domain.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [GlobalHolomorphicFunctions §6.4 Full-boundary Cauchy–Pompeiu formula](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalHolomorphicFunctions) (narrower).  
Status of the work: defined in GlobalHolomorphicFunctions §6.4.  
Needed by 1 paper (not checked):

- [Alberto Enciso, Antonio J. Fernández, David Ruiz, Pieralberto Sicbaldi, *A Schiffer-type problem for annuli with applications to stationary planar Euler flows*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0054): as Doubly connected domain (n=2, smooth bounded annular domains)

### Multiprojective variety

Also: Multiprojective algebraic variety; Subvariety of a product of projective spaces.  
A multiprojective variety is a Zariski-closed subset of a product P^{n_1}×⋯×P^{n_k} of complex projective spaces, the common zero set of polynomials homogeneous separately in each block of coordinates. It is taken with its reduced structure and may be reducible unless irreducibility or pure dimension is required separately.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeightsRationalPointsAndObstructions §5.9a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions); [PadicComparisonForFunctorCohomology §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/PadicComparisonForFunctorCohomology); [RealAnalyticGeometry §2.1b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealAnalyticGeometry).  
Status of the work: planned for SchemeAndStackFoundations, after §0.3.  
Needed by 1 paper (not checked):

- [Lior Alon, Mario Kummer, Pavel Kurasov, Cynthia Vinzant, *Higher dimensional Fourier quasicrystals from Lee–Yang varieties*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01307-8): as Multiprojective algebraic variety (nonempty reduced subvarieties of (P¹_C)^n, possibly reducible)

### Negative-order Sobolev space

Also: H^{−s}(U); W^{−s,p′}(U); Dual Sobolev space; Dual Sobolev norm.  
For an open U⊂R^d, s>0 and 1≤p<∞, W^{−s,p′}(U), 1/p+1/p′=1, is the dual of W^{s,p}_0(U), the closure of C_c^∞(U) in W^{s,p}(U), with norm ‖f‖=sup{⟨f,g⟩: g∈C_c^∞(U), ‖g‖_{W^{s,p}(U)}≤1}; H^{−s}(U)=W^{−s,2}(U). Locally integrable f act by ⟨f,g⟩=∫_Ufg, and on R^d with p=2 the space agrees with the Bessel potential space H^{−s} up to equivalent norms.

Built on: Sobolev space; Sobolev–Slobodeckij space; Distribution.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PDE §4.2 Existence and uniqueness in the coercive case (D17)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (narrower).  
Status of the work: planned for FunctionSpacesOnDomainsAndBoundaries, after §9.4.  
Needed by 1 paper (not checked):

- [Scott Armstrong, Tuomo Kuusi, *Renormalization group and elliptic homogenization in high contrast*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01370-9): as Negative-order Sobolev norm (s∈(0,1], volume-normalized (⨍ and normalized W^{s,p} norm))

### No-penetration boundary condition

Also: No-flow boundary condition; Impermeability condition; No-penetration condition.  
A velocity field u on a domain Ω satisfies the no-penetration (no-flow, impermeability) condition if its normal component vanishes on the boundary, u·n=0 on ∂Ω, in the trace sense for weakly divergence-free fields, while tangential slip is allowed. In two dimensions with u=∇^⊥ψ it holds exactly when ψ is constant along each boundary component, e.g. ψ=0.

Built on: Outward unit normal; Stream function.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for the new roadmap FluidInterfacesAndBoundaryLayersDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Andrej Zlatoš, *Maximal double-exponential growth for the Euler equation on the half-plane*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01374-5): as No-flow boundary condition (imposed by a zero Dirichlet stream function)

### Non-elementary action on a hyperbolic space

Also: Non-elementary action; Non-elementary isometric action.  
An isometric action of a group G on a Gromov hyperbolic space S is non-elementary if its limit set in the Gromov boundary, the set of accumulation points of an orbit, has more than two points (it is then infinite). For acylindrical actions this is equivalent to G not being virtually cyclic and having unbounded orbits (Osin).

Built on: Gromov boundary; Gromov hyperbolic space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FuchsianOrbifoldsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII) (narrower); [ArithmeticFuchsianGroups §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticFuchsianGroups) (narrower).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Non-elementary action on a hyperbolic space (general, with the acylindrical characterization)

### Non-parametric area functional

Also: Area functional; Area integrand; Area of a graph; A(Z)=√det(I+ZᵀZ).  
For Z∈R^{n×m} the area integrand is A(Z)=√det(I_m+ZᵀZ), which by Cauchy–Binet is √(1+ the sum of the squares of all minors of Z); for m=2 it is √(1+|Z|²+Σ_{a<b}det(Z^{ab})²). For a Lipschitz u:Ω⊂R^m→R^n the area functional E(u)=∫_ΩA(Du)dx is the m-dimensional area of the graph of u, whose induced metric is g=I_m+DuᵀDu.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricMeasureTheory §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricMeasureTheory) (same); [MinimalSurfaces §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (narrower).  
Needed by 1 paper (not checked):

- [Jonas Hirsch, Connor Mooney, Riccardo Tione, *On the Lawson-Osserman conjecture*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01442-4): as Area integrand (the integrand A(Z), its gradient DA and B(Z)=√det g g^{−1}, m=2); Area functional (E(u) for Lipschitz u:B1→R^n)

### Noncommutative Choquet boundary

Also: Choquet boundary of an operator system; Arveson's noncommutative Choquet boundary.  
For a unital operator algebra or operator system A generating B=C*(A), the noncommutative Choquet boundary is the subset of the spectrum B̂ consisting of the classes of boundary representations of A. For a function system generating C(X) it reduces to the classical Choquet boundary.

Built on: Spectrum of a C*-algebra; Boundary representation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CStarAlgebras, after §4.2.  
Needed by 1 paper (not checked):

- [Boris Bilich, Adam Dor-On, *Arveson’s hyperrigidity conjecture is false*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10041): as Noncommutative Choquet boundary (generated operator systems)

### Nonlinear Klein–Gordon equation

Also: Semilinear Klein–Gordon equation; NLKG.  
For real u(t,x), x∈R^d, the nonlinear Klein–Gordon equation is ∂_t²u−Δu+F(u)=0, where F is smooth (often odd or real-analytic) with F(0)=0 and F′(0)=m²>0, so that m²u is the mass term and F(u)−m²u the nonlinearity, e.g. ±|u|^{p−1}u. In one space dimension rescaling normalizes m=1 and, for odd F with F‴(0)≠0, the cubic coefficient.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [SemilinearWaveEquations §2.4 Classical solutions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemilinearWaveEquations) (wider); [SemilinearWaveEquations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemilinearWaveEquations) (narrower).  
Status of the work: defined in SemilinearWaveEquations §2.4.  
Needed by 1 paper (not checked):

- [Otávio M. L. Gomide, Marcel Guardia, Tere M. Seara, Chongchun Zeng, *On small breathers of nonlinear Klein-Gordon equations via exponentially small homoclinic splitting*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01327-y): as Nonlinear Klein–Gordon equation (d=1, F(u)=u−u³/3−f(u) with f odd real-analytic vanishing to order 5; time-periodic solutions, x as evolution variable)

### Nonlinear Schrödinger ground state

Also: Ground state; NLS ground state; Townes profile (2D cubic); Ground state mass threshold.  
For 1<p<(d+2)/(d−2) (p>1 if d≤2) the ground state Q is the unique positive, radial, decaying solution of ΔQ−Q+Q^p=0 on R^d (existence by Berestycki–Lions and Strauss, uniqueness by Kwong); it is smooth with exponential decay, and for d=2, p=3 it is the Townes profile. In the mass-critical case p=1+4/d its mass ‖Q‖²_{L²} is the sharp constant in Weinstein's Gagliardo–Nirenberg inequality and the threshold for global existence of the focusing NLS.

Built on: Laplace operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SolitaryWavesAndBlowUp §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SolitaryWavesAndBlowUp) (same); [SolitaryWavesAndBlowUp §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SolitaryWavesAndBlowUp) (same).  
Needed by 1 paper (not checked):

- [Sebastian Herr, Beomjong Kwak, *Global well-posedness of the cubic nonlinear Schrödinger equation on \(\mathbb{T} ^{2}\)*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01418-4): as Ground state (d=2, cubic: ΔQ−Q+Q³=0, positive radial Schwartz, centred at the origin); Ground state threshold (the threshold ‖Q‖_{L²(R²)}: strict hypothesis ‖u₀‖_{L²(T²)}<‖Q‖₂ for focusing periodic cubic NLS)

### Nonlinear Schrödinger hierarchy

Also: NLS hierarchy; AKNS hierarchy (NLS reduction).  
The NLS hierarchy is the sequence of commuting Hamiltonian flows ∂_tu=X_{H_j}(u), j≥0, on (Schwartz) functions u:R→C generated by the conserved quantities H_j of the cubic NLS, the NLS reduction of the AKNS hierarchy. In the focusing normalization H_0=∫|u|² generates phase rotation, H_1 translation, H_2=∫(|u_x|²−|u|⁴) the cubic NLS and H_3 the complex mKdV; the H_j are generated by a Riccati recursion from the Zakharov–Shabat spectral problem.

Built on: Hamiltonian vector field; Cubic nonlinear Schrödinger equation; Modified Korteweg–de Vries equation; Dirac system.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for IntegrableDispersiveEquations, after §9.4.  
Needed by 1 paper (not checked):

- [Herbert Koch, Daniel Tataru, *Multisolitons for the cubic NLS in 1-d and their stability*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00148-8): as Nonlinear Schrödinger hierarchy (focusing; H_j=(−i)^j∫u r_{j+1}dx with r_1=ū, r_{n+1}=∂_xr_n+u∑_{a+b=n}r_ar_b)

### Nonlinear wave equation with power nonlinearity

Also: Semilinear wave equation; NLW; Defocusing nonlinear wave equation; Focusing nonlinear wave equation.  
For u:I×R^d→R or C and p>1, the power-type nonlinear wave equation is −∂_t²u+Δu=μ|u|^{p−1}u, i.e. □u=μ|u|^{p−1}u with □=−∂_t²+Δ, posed with Cauchy data (u,∂_tu)|_{t=0}. The equation is defocusing for μ=+1, when the conserved energy ∫½|∂_tu|²+½|∇u|²+|u|^{p+1}/(p+1) is positive definite, and focusing for μ=−1.

Built on: Wave operator; Cauchy data; Minkowski space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SemilinearWaveEquations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemilinearWaveEquations) (same); [SemilinearWaveEquations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemilinearWaveEquations) (same).  
Needed by 1 paper (not checked):

- [Feng Shao, Dongyi Wei, Zhifei Zhang, *On blow-up for the supercritical defocusing nonlinear wave equation*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.7): as Defocusing nonlinear wave equation (defocusing, complex u, odd integer p≥3 (polynomial nonlinearity))

### Nonlocal energy form

Also: Nonlocal Dirichlet form; Bilinear form of a jump kernel; E^K(u,v).  
For a symmetric jump kernel K, the nonlocal energy form is E^K(u,v)=∬_{R^d×R^d}(u(x)−u(y))(v(x)−v(y))K(x,y)dydx, defined when the integral converges absolutely (e.g. u in a local fractional Sobolev space with finite tail and v vanishing outside a bounded domain). Some authors include a factor ½, and on a domain Ω some integrate only over (R^d×R^d)∖(Ω^c×Ω^c).

Built on: Jump kernel; Nonlocal energy space; Nonlocal tail.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [OperatorsOnBochnerSpaces §6.3 Fractional Sobolev spaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorsOnBochnerSpaces) (narrower).  
Status of the work: planned for a new roadmap: partial differential equations: nonlocal operators with jump kernels, elliptic homogenization, the hyperbolic Yang–Mills equation and soliton resolution for critical waves.  
Needed by 1 paper (not checked):

- [Moritz Kassmann, Marvin Weidner, *The parabolic Harnack inequality for nonlocal equations*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2024-0008): as Nonlocal energy form (time-dependent kernel, no factor ½)

### Nonlocal energy space

Also: V^s(Ω|R^d); V(Ω|R^d).  
For an open Ω⊂R^d and 0<s<1, V^s(Ω|R^d) consists of measurable v:R^d→R with v|_Ω∈L²(Ω) and ∬_{Ω×R^d}(v(x)−v(y))²|x−y|^{−d−2s}dydx<∞ (possibly with a normalizing factor), or with a jump kernel K in place of the fractional kernel. It is the natural energy space for the nonlocal Dirichlet problem on Ω with exterior data.

Built on: Gagliardo seminorm; Jump kernel.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FunctionSpacesOnDomainsAndBoundaries, after §1.1.  
Needed by 1 paper (not checked):

- [Moritz Kassmann, Marvin Weidner, *The parabolic Harnack inequality for nonlocal equations*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2024-0008): as Nonlocal energy space V(Omega|R^d) (s=α/2 with factor (2−α))

### Nonlocal operator associated with a jump kernel

Also: Integro-differential operator; Nonlocal operator in divergence form.  
For a symmetric jump kernel K, the associated operator is Lu(x)=p.v.∫_{R^d}(u(y)−u(x))K(x,y)dy=lim_{ε↓0}∫_{|x−y|>ε}(u(y)−u(x))K(x,y)dy; for K=c_{d,α}|x−y|^{−d−α} it is −(−Δ)^{α/2}. Equations ∂_tu−L_tu=f are usually understood weakly, using ∫(−Lu)v=½∬(u(x)−u(y))(v(x)−v(y))K(x,y)dydx.

Built on: Jump kernel; Nonlocal energy form.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CoulombAndRieszGases §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CoulombAndRieszGases) (narrower).  
Status of the work: planned for a new roadmap: partial differential equations: nonlocal operators with jump kernels, elliptic homogenization, the hyperbolic Yang–Mills equation and soliton resolution for critical waves.  
Needed by 1 paper (not checked):

- [Moritz Kassmann, Marvin Weidner, *The parabolic Harnack inequality for nonlocal equations*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2024-0008): as Nonlocal operator associated with a jumping kernel (time-dependent kernel, equation understood weakly through the energy form)

### Nonlocal tail

Also: Tail; Tail(v;x₀,R).  
For measurable v:R^d→R, x₀∈R^d, R>0 and 0<α<2, the nonlocal tail is Tail(v;x₀,R)=R^α∫_{R^d∖B_R(x₀)}|v(y)||y−x₀|^{−d−α}dy (the p=2 case of Di Castro–Kuusi–Palatucci), finite for v in the weighted space L¹_α(R^d) of functions with ∫|v|(1+|y|)^{−d−α}dy<∞. Normalizations differ: some omit R^α or include (2−α), and the p-Laplacian version uses |v|^{p−1} and a power 1/(p−1).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: partial differential equations: nonlocal operators with jump kernels, elliptic homogenization, the hyperbolic Yang–Mills equation and soliton resolution for critical waves.  
Needed by 1 paper (not checked):

- [Moritz Kassmann, Marvin Weidner, *The parabolic Harnack inequality for nonlocal equations*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2024-0008): as Nonlocal tail (factor (2−α), no factor R^α)

### Nontangentially accessible domain

Also: NTA domain.  
A domain Ω⊂R^{n+1} is nontangentially accessible if it satisfies the interior and exterior corkscrew conditions and the Harnack chain condition. Jerison–Kenig's original definition is local (scales below a fixed r₀); scale-invariant versions up to diam(∂Ω) are standard for bounded domains.

Built on: Corkscrew condition; Harnack chain condition.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: harmonic measure on rough domains: corkscrews, Harnack chains, NTA, chord-arc and John domains.  
Needed by 1 paper (not checked):

- [Mihalis Mourgoglou, Xavier Tolsa, *The regularity problem for the Laplace equation in rough domains*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0044): as Nontangentially accessible domain (scale-invariant, bounded domains in R^{n+1})

### Nontrapping manifold

Also: Non-trapping; Nontrapping compact set; Finite exit time.  
A compact Riemannian manifold with boundary, or a closed subset K of a complete Riemannian manifold, is nontrapping if every unit-speed geodesic starting in it leaves it in finite forward and backward time, i.e. the exit times τ_±(x,v)=sup{t≥0: γ_{x,v}(±[0,t])⊂K} are finite for all (x,v) in the unit tangent bundle SK. On noncompact manifolds the analogous condition is that every geodesic escapes to infinity.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RiemannianManifoldsWithConvexBoundary §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (narrower).  
Status of the work: planned for RiemannianManifoldsWithConvexBoundary, after §5.2.  
Needed by 1 paper (not checked):

- [Ali Feizmohammadi, Katya Krupchyk, Gunther Uhlmann, *Calderón problem for fractional Schrödinger operators on closed Riemannian manifolds*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01432-6): as Nontrapping Riemannian manifold (K=M∖O, the complement of an open set in a closed manifold)

### Norm inflation

Also: Strong ill-posedness at a datum.  
For a Cauchy problem with data space X, norm inflation at a datum u₀ (often u₀=0) means: for every ε>0 there is a smooth datum v₀ with ‖v₀−u₀‖_X<ε whose solution exists on [0,t_*] for some 0<t_*<ε and satisfies ‖v(t_*)‖_Y>ε^{-1}, where Y is X or a specified (e.g. homogeneous) variant. It forces discontinuity of the data-to-solution map at u₀.

Built on: Well-posed Cauchy problem.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourierRestrictionSpacesAndKdV §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierRestrictionSpacesAndKdV).  
Status of the work: planned for PDE, after §6.2.  
Needed by 1 paper (not checked):

- [Xiaoyutao Luo, *Illposedness of incompressible fluids in supercritical Sobolev spaces*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0074): as Norm inflation (at zero velocity, data in H^s, solution measured in Ḣ^s; 3D Euler (0<s<5/2) and Navier–Stokes (0<s<1/2))

### Normal semifinite faithful weight

Also: n.s.f. weight; Normal faithful semifinite weight; Weight on a von Neumann algebra.  
A weight on a von Neumann algebra M is an additive, positively homogeneous map φ:M_+→[0,∞]. It is normal if φ(sup_i x_i)=sup_i φ(x_i) for bounded increasing nets in M_+, faithful if φ(x*x)=0 implies x=0, and semifinite if {x∈M: φ(x*x)<∞} is ultraweakly dense; faithful normal states are the n.s.f. weights with φ(1)=1.

Built on: Ultraweak topology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §Layer 11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same); [VonNeumannAlgebras §Layer 6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Normal faithful semifinite weight (general)

### Normal trace

Also: Weak normal trace; Normal component F·n on ∂Ω; Weak boundary condition F·n=0.  
For a Lipschitz domain Ω⊂R^d and a vector field F∈L^q(Ω;C^d), 1≤q≤∞, with div F∈L^q(Ω) (in particular div F=0), the normal trace F·n is the boundary functional defined by the Gauss–Green formula ⟨F·n,φ|_{∂Ω}⟩=∫_ΩF·∇φ dx+∫_Ω(div F)φ dx for φ∈C_c^∞(R^d). For fields continuous up to the boundary it is the pointwise product F(x)·n(x) σ-a.e., and the weak condition F·n=0 means that the right side vanishes for every such φ.

Built on: Outward unit normal; Divergence-free vector field; Distribution.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [TimeHarmonicScattering §9.1 Vector proxies](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TimeHarmonicScattering) (narrower); [SobolevDifferentialForms §5.3 Weak characterization of zero trace](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevDifferentialForms) (narrower).  
Status of the work: planned for SobolevDifferentialForms, after §5.3.  
Needed by 1 paper (not checked):

- [Jun Geng, Zhongwei Shen, *Resolvent estimates in \(L^{\infty }\) for the Stokes operator in nonsmooth domains*, Inventiones mathematicae 243 (2026), no. 2](https://doi.org/10.1007/s00222-025-01383-4): as Normal trace (divergence-free F∈L^∞ (or L^q), condition F·n=0)

### Norming constant

Also: Scattering parameter; Logarithmic norming constant; Connection coefficient.  
At a simple eigenvalue z_j of a one-dimensional scattering problem (a simple zero of a=1/T), the decaying Jost solutions are proportional, ψ_l(·,z_j)=b_jψ_r(·,z_j); b_j, or c_j=b_j/a′(z_j), is the norming constant. Logarithmic parametrizations such as ψ_l=−e^{2κ}ψ_r with κ mod πiZ are also used.

Built on: Jost solution; Discrete spectrum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [IntegrableDispersiveEquations §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegrableDispersiveEquations).  
Status of the work: defined in IntegrableDispersiveEquations §8.2.  
Needed by 1 paper (not checked):

- [Herbert Koch, Daniel Tataru, *Multisolitons for the cubic NLS in 1-d and their stability*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00148-8): as Scattering parameter (focusing Zakharov–Shabat, κ with ψ_l=−e^{2κ}ψ_r mod πiZ)

### Nuclear C*-algebra

Also: Completely positive approximation property; CPAP; Amenable C*-algebra.  
A C*-algebra A is nuclear if its identity map is a point-norm limit of composites ψ_i∘φ_i of completely positive contractions φ_i:A→M_{n_i}(C) and ψ_i:M_{n_i}(C)→A, the matrix sizes n_i being allowed to vary (completely positive approximation property). Equivalently, for every C*-algebra B the algebraic tensor product A⊙B carries a unique C*-norm, so A⊗_max B=A⊗_min B.

Built on: Minimal C*-tensor product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CStarAlgebras §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarAlgebras) (same).  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Nuclear C*-algebra (general, completely positive approximation formulation)

### Null quadrature domain

Also: Null quadrature set.  
An open set Ω⊂R^N is a null quadrature domain if ∫_Ωh dx=0 for every harmonic function h on Ω that is integrable over Ω. Some authors additionally require connectedness or restrict the class of test functions.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CapacityAndFinePotentialTheory, after §7.3.  
Needed by 1 paper (not checked):

- [Simon Eberle, Alessio Figalli, Georg S. Weiss, *Complete classification of global solutions to the obstacle problem*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.3): as Null quadrature domain (open sets without connectedness, integrable harmonic test functions)

### Null-frame space

A null-frame function space for waves is specified by angular and frequency localizations and a norm assembled from mixed Lebesgue norms in null-adapted coordinates t_ω=(t+ω·x)/√2 and x_ω in the Euclidean orthogonal complement of (1,ω), allowing weighted sums, intersections or atomic decompositions over directions ω. For any specified collection of such localized atoms with assigned norms, the atomic version is the completion in the infimum of the sums of atom norms over all decompositions of a function.

Built on: Littlewood–Paley projection; Minkowski space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricWaveEquations §7.1 Null frames and null-frame atoms](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricWaveEquations) (narrower).  
Status of the work: planned for GeometricWaveEquations, after §7.1.  
Needed by 1 paper (not checked):

- [Sung-Jin Oh, Daniel Tataru, *The threshold conjecture for the energy critical hyperbolic Yang–Mills equation*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.1): as Null-frame space (null-frame component of the Yang–Mills S¹ solution space)

### Nusselt number

Also: Nu; Dimensionless vertical heat flux.  
For a solution of Rayleigh–Bénard convection, the Nusselt number is the long-time and horizontally averaged vertical heat flux, convective plus conductive, Nu=H^{-1}∫_0^H⟨(uT−∇T)·e₃⟩dx₃, measured relative to pure conduction; for solutions the averaged flux ⟨u₃T⟩−∂₃⟨T⟩ is independent of x₃. Normalisations differ by the layer height: in the unit-height convention Nu=∫_0^1⟨u₃T−∂₃T⟩dx₃.

Built on: Rayleigh–Bénard convection; Long-time horizontal average.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Sagun Chanillo, Andrea Malchiodi, *Sharp bounds on the Nusselt number in Rayleigh-Bénard convection and a bilinear estimate by Coifman-Meyer*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01326-z): as Nusselt number (height-H convention; the physics normalisation Nu_phys differs by a factor of H)

### O(X)-convex set

Also: Holomorphically convex subset; Polynomially convex set; Polynomial convexity.  
For a complex space X, a compact K⊂X is O(X)-convex if K̂_{O(X)}=K, and a closed S⊂X is O(X)-convex if K̂_{O(X)}⊂S for every compact K⊂S, equivalently S is the union of the hulls of the members of a compact exhaustion of S. For X=C^n this is polynomial convexity, since O(C^n)-hulls equal polynomial hulls.

Built on: Holomorphically convex hull.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RealAnalyticGeometry §3.1 Weighted estimates, Stein criteria and approximation (R3.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealAnalyticGeometry); [Hyperfunctions §2.1a Compact neighbourhoods, tautness and the germ topology](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Hyperfunctions).  
Status of the work: planned for ComplexComparisonPartII, after §C1.5.  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Holomorphic convexity of a closed set (closed (noncompact) subsets via compact exhaustions); Polynomial convexity of a closed set (closed subsets of C^n with polynomial hulls)

### Obtuse triangle

A nondegenerate Euclidean triangle is obtuse if one of its interior angles is strictly greater than π/2. Such an angle is necessarily unique, so right and acute triangles are excluded.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Chris Judge, Sugata Mondal, *Euclidean triangles have no hot spots*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.3): as Obtuse triangle (general)

### Ocneanu ultrapower

Also: Ultrapower of a von Neumann algebra; N^ω.  
For a σ-finite von Neumann algebra N and a free ultrafilter ω on N (or a cofinal ultrafilter on a directed set), let I_ω be the bounded families tending to 0 *-strongly along ω and M^ω the bounded families (x_n) with (x_n)I_ω+I_ω(x_n)⊂I_ω. The Ocneanu ultrapower is N^ω=M^ω/I_ω, a von Neumann algebra containing N diagonally with a faithful normal conditional expectation onto N given by the ultraweak limit along ω, so a faithful normal state φ extends to φ^ω.

Built on: Conditional expectation onto an operator subalgebra; Countably decomposable von Neumann algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CategoricalOperatorAlgebras §CA9. Complete W*-categories and fusion commutants](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CategoricalOperatorAlgebras) (narrower).  
Status of the work: planned for VonNeumannAlgebras, after Layer 12.  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Ocneanu ultrapower (general)

### Odd crossing number

Also: Odd crossing of eigenvalues; Parity-changing eigenvalue crossing.  
For a continuous family L(λ)=I−T(λ) with T(λ) compact on a Banach space, λ₀ has odd crossing number if L(λ) is invertible for λ≠λ₀ near λ₀ and the number of real eigenvalues of T(λ) greater than 1, counted with algebraic multiplicity, changes by an odd integer across λ₀; equivalently the Leray–Schauder index of L(λ) changes sign. This is the hypothesis of the Krasnosel'skii–Rabinowitz bifurcation theorems.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BanachAlgebras, after §8.2.  
Needed by 1 paper (not checked):

- [Erik Wahlén, Jörg Weber, *Large-amplitude steady gravity water waves with general vorticity and critical layers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0054): as Odd crossing number (linearized water-wave operator at an isolated singular parameter)

### Oka manifold

Also: Manifold with the convex approximation property; CAP manifold.  
A complex manifold Y is an Oka manifold if it has the convex approximation property: for every m, every compact convex K⊂C^m and every holomorphic map from a neighbourhood of K to Y, there are entire holomorphic maps C^m→Y approximating it uniformly on K. By Forstnerič's theorem this is equivalent to the parametric Oka property with approximation and interpolation.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Oka manifold (convex approximation property formulation)

### Oka property of a holomorphic submersion

Also: Relative convex approximation property; Oka map (without fibration condition).  
A holomorphic submersion π:Y→B of complex spaces has the Oka property, in the lifting–approximation form, if for every bounded convex domain Ω⊂C^m, every compact convex K⊂Ω×C^n, every holomorphic F:Ω→B and every continuous f:Ω×C^n→Y holomorphic near K with π∘f(z,w)=F(z), f can be approximated uniformly on K by holomorphic maps f̃ with π∘f̃(z,w)=F(z). For B a point this is a form of the convex approximation property of Oka manifolds; an Oka map additionally requires π to be a Serre fibration.

Built on: Holomorphic submersion; Oka manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Oka property of a holomorphic submersion (lifting–approximation formulation, no Serre fibration imposed)

### One-dimensional function

Also: Planar function; Planar profile; Ridge function; Plane-like function; One-dimensional solution.  
A function u on R^n (or on a subset of it) is one-dimensional if there are a unit vector e∈S^{n−1} and a function φ:R→R with u(x)=φ(e·x) for every x, i.e. u is constant on every hyperplane orthogonal to e. Constants are included; in approximation theory such functions, with e any nonzero vector, are called ridge functions.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [UniversalApproximation §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/UniversalApproximation) (narrower).  
Needed by 1 paper (not checked):

- [Hardy Chan, Xavier Fernández-Real, Alessio Figalli, Joaquim Serra, *Global stable solutions to the free boundary Allen–Cahn and Bernoulli problems in 3D are one-dimensional*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1074): as One-dimensional function (functions on R³ and R⁴ with values in [−1,1] or [0,∞), profile φ valued in the same set; constants included)

### One-sided directional derivative of a convex function

Also: Tangent cone of a convex function; Directional derivative of a convex function; Tangential cone.  
For a convex function u finite near an interior point x of its domain, the one-sided directional derivative is u′(x;y)=lim_{t↓0}(u(x+ty)−u(x))/t, which exists in R. The function y↦u′(x;y) is convex and positively homogeneous of degree one and equals the support function sup_{ξ∈∂u(x)}⟨ξ,y⟩ of the subdifferential; its graph is the tangent cone to the graph of u at x.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ConvexAnalysisAndDuality §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConvexAnalysisAndDuality) (wider).  
Needed by 1 paper (not checked):

- [Genggeng Huang, Lan Tang, Xu-Jia Wang, *Regularity of free boundary for the Monge–Ampère obstacle problem*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0058): as Tangent cone of a convex function (at x=0 with u(0)=0, together with u−φ=o(|x|))

### Operator covering a map

Also: Coarse support; Coarsely supported operator; Unitary covering a coarse equivalence.  
For metric spaces X,Y, a Hilbert space H and a map f:X→Y, an operator T:ℓ²(X;H)→ℓ²(Y;H) is coarsely supported on f (covers f) if some R≥0 gives d(y,f(x))≤R whenever 1_yT1_x≠0. A unitary covering a coarse equivalence implements, by conjugation, isomorphisms between the corresponding Roe-type algebras.

Built on: Coarse equivalence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Diego Martínez, Federico Vigolo, *C*-rigidity of bounded geometry metric spaces*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-025-00155-3): as Coarse support (operators between ℓ²(X;H) and ℓ²(Y;H))

### Operator system

Also: Concrete operator system.  
An operator system is a norm-closed self-adjoint linear subspace S⊆B(H) containing the identity, with the matrix order and norms inherited from M_n(B(H)); abstractly (Choi–Effros) a matrix-ordered *-vector space with an Archimedean matrix order unit. The operator system of a unital operator algebra A is the closure of A+A*.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §13.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (wider); [CStarAlgebras §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarAlgebras) (same).  
Needed by 1 paper (not checked):

- [Boris Bilich, Adam Dor-On, *Arveson’s hyperrigidity conjecture is false*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10041): as Operator system (concrete, separable, closed span of A∪A*)

### Optimal frame bounds

Also: Sharp frame bounds; Spectral frame bounds.  
For a frame (v_i), the optimal frame bounds are A_opt=inf_{‖f‖=1}Σ_i|⟨f,v_i⟩|² and B_opt=sup_{‖f‖=1}Σ_i|⟨f,v_i⟩|², the largest lower and the smallest upper constants in the frame inequality; they are the minimum and the maximum of the spectrum of the frame operator.

Built on: Frame; Frame operator.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for ExponentialRieszBasesAndKadec, after §1.1.  
Needed by 1 paper (not checked):

- [Laurent Bétermin, Markus Faulhuber, Stefan Steinerberger, *A variational principle for Gaussian lattice sums*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10040): as Optimal frame bound (Gaussian Gabor frames over lattices)

### Order of a meromorphic differential

Also: ord_p ω; Zero order of a 1-form; Pole order of a 1-form.  
For a nonzero meromorphic differential ω and a point p, write ω=a(t)dt in a chart t with t(p)=0; ord_p(ω) is the order of a at 0 (positive at zeros, negative at poles, zero at regular nonvanishing points). It does not depend on the chart because transition derivatives are nonvanishing holomorphic functions; p is a pole of order d>0 when ord_p ω=−d.

Built on: Meromorphic differential.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AlgebraicCurves §5.7 Local components and completions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicCurves).  
Status of the work: planned for ModularForms, after §10B.  
Needed by 1 paper (not checked):

- [Rikard Bøgvad, Boris Shapiro, Guillaume Tahar, Sangsan Warakkagun, *The translation geometry of Pólya’s shires*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0066): as Order of a meromorphic differential (general)

### Order of an elliptic function

The order of a nonconstant elliptic function f with respect to a lattice Λ is the number of its poles, counted with multiplicity, in a half-open fundamental parallelogram of Λ, so that identified boundary points count once. It does not depend on the parallelogram, equals the number of solutions of f=c counted with multiplicity for each c∈C, and is at least two.

Built on: Elliptic function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EllipticFunctionsLiouvilleTheory §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticFunctionsLiouvilleTheory) (same).  
Needed by 1 paper (not checked):

- [Alexander Pushnitski, Alexander Sobolev, *Hankel operators with band spectra and elliptic functions*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0043): as Order of an elliptic function (order two relative to M=ωZ+2iZ)

### Ordered monoid ℕ ⊔ (0,∞]

Also: Cu(𝒵); N ∪ (0,∞]; Cuntz semigroup of the Jiang–Su algebra.  
The ordered monoid ℕ⊔(0,∞] is the disjoint union of a compact part ℕ={0,1,2,…} and a soft part (0,∞], with addition usual within each part and n+t (compact plus soft) taken in the soft part. The order is usual within each part, with soft t≤compact n iff t≤n and compact n≤soft t iff n<t; it is the Cuntz semigroup of the Jiang–Su algebra.

Built on: Cuntz semigroup; Jiang–Su algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CStarClassification, after §4.1.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Ordered monoid N disjoint-union (0, infinity] (Cuntz semigroup of the Jiang-Su algebra) (Cu(𝒵), and Cu(C*_r(F_2)) via the Brown–Toms formula)

### Orthogonal polynomial of the second kind

Also: Second-kind polynomial; Associated polynomial; Numerator polynomial.  
For a measure μ on R with orthonormal polynomials p_n, the second-kind polynomials are q_n(z)=∫(p_n(z)−p_n(t))/(z−t)dμ(t), polynomials of degree n−1; they satisfy the same three-term recurrence as the p_n with different initial values. Normalizations and signs vary, e.g. q_{−1}=−1, q_0=0.

Built on: Orthonormal polynomial.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpecialFunctionsOrthogonalPolynomialsGeneral §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsOrthogonalPolynomialsGeneral) (same); [SpecialFunctionsOrthogonalPolynomialsGeneral §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsOrthogonalPolynomialsGeneral) (same).  
Needed by 1 paper (not checked):

- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Second-kind polynomial (real line, q_{−1}=−1, q_0=0)

### Orthonormal polynomial

Also: Orthogonal polynomial; OPRL; OPUC; Orthonormal polynomials of a measure.  
For a finite positive measure μ on C with infinite support and finite moments, the nth orthonormal polynomial p_n is the unique polynomial of degree exactly n with positive leading coefficient such that ∫p_n conj(p_j)dμ=δ_{nj} for all j≤n; equivalently, Gram–Schmidt applied to 1,z,z²,… in L²(μ). Measures on R give OPRL and measures on the unit circle give OPUC, usually written φ_n.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SpecialFunctionsOrthogonalPolynomialsGeneral §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsOrthogonalPolynomialsGeneral) (narrower); [SpecialFunctionsOrthogonalPolynomialsGeneral §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsOrthogonalPolynomialsGeneral) (narrower); [RandomMatrices §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices) (narrower).  
Needed by 1 paper (not checked):

- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Orthogonal polynomial (measures on the real line and on the unit circle)

### Oscillatory function

Also: Oscillation about a constant; Oscillatory solution.  
A real function u on an unbounded interval (r₀,∞) oscillates about a constant c if u−c changes sign infinitely often, i.e. for every R there are r,r′>R with (u(r)−c)(u(r′)−c)<0; it is oscillatory when it oscillates about 0. For solutions of second-order linear ODEs, whose zeros are simple, this is the same as having arbitrarily large zeros.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for UnboundedOperators, after §4.8.  
Needed by 1 paper (not checked):

- [Moxun Tang, *Uniqueness of bound states to \(\Delta u-u+|u|^{p-1}u= 0\) in \(\mathbb{R}^{n} \), \(n\ge 3\)*, Inventiones mathematicae 243 (2026), no. 2](https://doi.org/10.1007/s00222-025-01379-0): as Oscillation about a constant (oscillation of a radial profile about c=1, with alternating critical values)

### Oscillatory integral

An oscillatory integral with real phase φ and amplitude a is a distribution defined by regularizing ∫exp(iφ(x,θ))a(x,θ)dθ, pairing in x against compactly supported smooth test functions, and removing the frequency cutoff. The definition requires a phase and symbol class for which this limit exists and is independent of the chosen smooth cutoff equal to one near zero; a typical admissible phase is homogeneous of degree one with no joint critical point for θ≠0.

Built on: Classical symbol.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PseudodifferentialOperators §3.1 Oscillatory integrals and the kernel theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudodifferentialOperators) (narrower).  
Status of the work: defined in PseudodifferentialOperators §3.1.  
Needed by 1 paper (not checked):

- [Hamid Hezari, Steve Zelditch, *One can hear the shape of ellipses of small eccentricity*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.4): as Oscillatory integral (phase ξ(t−L(s)), ξ>0, amplitude ξ^{1/2}a(t,s,ξ), integration in boundary arclength)

### Outer automorphism group of a C*-algebra

Also: Out(A); Aut(A)/Inn(A).  
For a C*-algebra A, Out(A)=Aut(A)/Inn(A). Inn(A) is the normal subgroup of automorphisms Ad(u), u a unitary of the multiplier algebra M(A), which is A itself when A is unital.

Built on: Automorphism group of a C*-algebra; Outer action.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [VonNeumannAlgebras §11.6 Connes cocycles and the outer modular flow](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Status of the work: planned for CStarAlgebras, after §1.7.  
Needed by 1 paper (not checked):

- [Diego Martínez, Federico Vigolo, *C*-rigidity of bounded geometry metric spaces*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-025-00155-3): as Outer automorphism group (uniform Roe algebras; inner automorphisms from unitaries of M(A))

### Outer automorphism group of a von Neumann algebra

Also: Out(M).  
For a von Neumann algebra M, Out(M)=Aut(M)/Inn(M), where Aut(M) is the group of *-automorphisms of M and Inn(M) is the normal subgroup of inner automorphisms Ad u:x↦uxu* with u a unitary of M.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §Layer 11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same); [VonNeumannAlgebras §Layer 8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Needed by 1 paper (not checked):

- [Ionuţ Chifan, Adrian Ioana, Denis Osin, Bin Sun, *Wreath-like products of groups and their von Neumann algebras II: Outer automorphisms*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0028): as Outer automorphism group of a von Neumann algebra (general; II₁ factors in the theorem)

### Overhanging water wave

Also: Overhanging wave; Wave with overhanging profile.  
A steady water wave is overhanging if its free surface S is not the graph of any function of the horizontal variable x₁, i.e. some vertical line meets S in more than one point.

Built on: Steady water wave.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap FluidInterfacesAndBoundaryLayersDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Juan Dávila, Manuel del Pino, Monica Musso, Miles H. Wheeler, *Overhanging solitary water waves*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01404-w): as Overhanging wave (solitary waves with constant vorticity shaped like a disk attached to a strip by a thin neck)

### Parabolic fractional integral

Also: Parabolic Riesz potential; I_P; Anisotropic Riesz potential.  
On R^m×R let ρ(ξ,τ) be a smooth parabolic gauge, positive off the origin and homogeneous of degree one under (ξ,τ)↦(λξ,λ²τ) (comparable to |ξ|+|τ|^{1/2}). The parabolic fractional integral of order α∈(0,m+2) is the Fourier multiplier with symbol ρ^{−α}, equivalently convolution with a kernel homogeneous of parabolic degree α−(m+2); for functions without decay it is understood modulo constants in a weak homogeneous sense.

Built on: Fourier multiplier; Parabolic distance.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PDE, after §6.4.  
Needed by 1 paper (not checked):

- [Simon Bortz, Steve Hofmann, José María Martell, Kaj Nyström, *Solvability of the \(\mathrm{L}^{p}\) Dirichlet problem for the heat equation is equivalent to parabolic uniform rectifiability in the case of a parabolic Lipschitz graph*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01300-1): as Parabolic fractional integral (α=1 on R^{n−1}×R (homogeneous dimension n+1), applied to Lip(1,1/2) functions)

### Parabolic half-order time derivative

Also: D_t; Hofmann–Lewis half-order time derivative.  
The parabolic half-order time derivative is D_t=∂_t∘I_P, I_P the parabolic fractional integral of order one, i.e. the Fourier multiplier with symbol iτ/ρ(ξ,τ) (2πiτ/ρ in the 2π convention); it acts in space-time and has parabolic order one, and on Lip(1,1/2) functions it is defined weakly, modulo constants. It differs from D_t^{1/2}, the time-only multiplier |τ|^{1/2}.

Built on: Parabolic fractional integral; BMO space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PDE, after §6.4.  
Needed by 1 paper (not checked):

- [Simon Bortz, Steve Hofmann, José María Martell, Kaj Nyström, *Solvability of the \(\mathrm{L}^{p}\) Dirichlet problem for the heat equation is equivalent to parabolic uniform rectifiability in the case of a parabolic Lipschitz graph*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01300-1): as Parabolic half-order time derivative (on R^{n−1}×R, applied to Lip(1,1/2) graph functions, kernel ∂_tV of I_P)

### Parabolic Hausdorff measure

Also: H_p^η; Parabolic surface measure.  
H_p^η on R^n×R is the η-dimensional Hausdorff measure of the parabolic metric d_p((X,t),(Y,s))=|X−Y|+|t−s|^{1/2} (or an equivalent one), computed with covers by arbitrary sets or by parabolic cubes, which give comparable but not equal measures. R^n×R has parabolic dimension n+2 and a parabolic Lipschitz graph dimension n+1; the restriction σ=H_p^{n+1}|_Σ to a closed set Σ is its parabolic surface measure.

Built on: Parabolic distance; Parabolic cube.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for PDE, after §6.4.  
Needed by 1 paper (not checked):

- [Simon Bortz, Steve Hofmann, José María Martell, Kaj Nyström, *Solvability of the \(\mathrm{L}^{p}\) Dirichlet problem for the heat equation is equivalent to parabolic uniform rectifiability in the case of a parabolic Lipschitz graph*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01300-1): as Parabolic Hausdorff measure (general η, covers by parabolic cubes); Parabolic surface measure (surface measure σ=H_p^{n+1}|_Σ on a parabolic Lipschitz graph Σ)

### Parabolic Lipschitz graph domain

Also: Lip(1,1/2) graph domain; Parabolic Lipschitz function; Lip(1,1/2) function.  
A function ψ:R^{n−1}×R→R is parabolic Lipschitz (Lip(1,1/2)) if |ψ(x,t)−ψ(y,s)|≤L(|x−y|+|t−s|^{1/2}); its graph domain is Ω={(x₀,x,t): x₀>ψ(x,t)}⊂R^n×R, with boundary the graph Σ={(ψ(x,t),x,t)} parametrized by Ψ(x,t)=(ψ(x,t),x,t).

Built on: Parabolic distance.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: harmonic measure on rough domains: corkscrews, Harnack chains, NTA, chord-arc and John domains.  
Needed by 1 paper (not checked):

- [Simon Bortz, Steve Hofmann, José María Martell, Kaj Nyström, *Solvability of the \(\mathrm{L}^{p}\) Dirichlet problem for the heat equation is equivalent to parabolic uniform rectifiability in the case of a parabolic Lipschitz graph*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01300-1): as Parabolic Lipschitz graph domain (unbounded region above a global Lip(1,1/2) graph)

### Parabolic subgroup of a relatively hyperbolic group

Also: Parabolic subgroup; Non-parabolic subgroup.  
In a group G hyperbolic relative to {H_i}, a subgroup is parabolic if it is contained in a conjugate gH_ig^{-1} of some peripheral subgroup, and non-parabolic otherwise.

Built on: Relatively hyperbolic group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Ionuţ Chifan, Adrian Ioana, Denis Osin, Bin Sun, *Wreath-like products of groups and their von Neumann algebras II: Outer automorphisms*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0028): as Non-parabolic subgroup (non-parabolic subgroups (complement))

### Parametrix

A parametrix is an approximate solution operator or kernel whose defect in the specified equation is smoothing; for an operator P an inverse parametrix Q satisfies PQ−I and QP−I smoothing in the region under consideration. For an evolution kernel or a traced oscillatory representation, the term also denotes a model distribution agreeing with the target distribution modulo a smooth function.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PseudodifferentialOperators §6.1 Ellipticity and parametrices](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudodifferentialOperators) (narrower).  
Status of the work: planned for PseudodifferentialOperators, after §6.1.  
Needed by 1 paper (not checked):

- [Hamid Hezari, Steve Zelditch, *One can hear the shape of ellipses of small eccentricity*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.4): as Parametrix (localized billiard wave trace modulo C∞)

### Paraproduct

Also: Bony paraproduct; Weyl paraproduct; Paradifferential product; T_fh.  
Given a Littlewood–Paley decomposition, the (Bony) paraproduct of f and h is T_fh=Σ_kS_{k−N}f·P_kh, the product of the low frequencies of f with the high frequencies of h (N fixed), equivalently the bilinear Fourier multiplier F(T_fh)(ζ)=∫_{ξ+η=ζ}χ(η,ξ)f̂(η)ĥ(ξ)dξ with χ supported where |η|≪|ξ|. Variants differ only in the cutoff: the Weyl paraproduct uses χ(|η|/⟨ξ+η/2⟩), cut off at the midpoint of input and output frequency, which makes T_f formally self-adjoint for real f.

Built on: Littlewood–Paley projection; Multilinear Fourier multiplier.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PDE §7.3 Paraproducts (X0.3)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (narrower); [DispersiveHarmonicAnalysis §2.2 Bilinear Fourier multipliers and the Coifman–Meyer theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DispersiveHarmonicAnalysis) (narrower).  
Status of the work: planned for PDE, after §7.3.  
Needed by 1 paper (not checked):

- [Albert Ai, Mihaela Ifrim, Daniel Tataru, *The time-like minimal surface equation in Minkowski space: low regularity solutions*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01231-3): as Weyl paraproduct (Weyl version on R^n with smooth cutoff χ(|η|/⟨ξ+η/2⟩))

### Parreau–Widom set

Also: Parreau–Widom condition; Widom condition; Parreau–Widom property.  
A compact set K⊂R of positive logarithmic capacity is a Parreau–Widom set if ∑_jg(c_j)<∞, where g is the Green function of C∖K with pole at ∞ and c_j are its critical points, one in each bounded gap of K; equivalently the sum over gaps of max_{gap}g is finite. More generally a planar domain is of Parreau–Widom type if its Green function summed over all critical points is finite.

Built on: Green function with pole at infinity; Logarithmic capacity.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AsymptoticsAndPotentialTheoryOfOrthogonalPolynomials, after §2.1.  
Needed by 1 paper (not checked):

- [Artur Avila, Yoram Last, Mira Shamis, Qi Zhou, *On the abominable properties of the almost Mathieu operator with well-approximated frequencies*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0022): as Parreau–Widom condition (spectra in R, sum over gaps of max g)

### Partially hyperbolic cocycle

Also: Partial hyperbolicity.  
A linear cocycle is partially hyperbolic if it admits a continuous invariant splitting E^s⊕E^c⊕E^u with E^s uniformly contracted, E^u uniformly expanded (as for uniform hyperbolicity), and E^c dominated by E^u and dominating E^s. Usually E^c≠0 and at least one of E^s, E^u is nonzero; conventions on these degenerate cases vary.

Built on: Dominated splitting; Uniformly hyperbolic cocycle; Linear cocycle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SubadditiveAndMultiplicativeErgodicTheorems, after §4.3.  
Needed by 1 paper (not checked):

- [Lingrui Ge, Svetlana Jitomirskaya, Jiangong You, Qi Zhou, *Multiplicative Jensen’s formula and quantitative global theory of one-frequency Schrödinger operators*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10019): as Partial hyperbolicity (nonzero center bundle on which all Lyapunov exponents vanish)

### Pauli operator

Also: Pauli Hamiltonian; Magnetic Pauli operator; Robin Pauli component.  
In two dimensions, for a magnetic potential A with B=curl A, the Pauli operator is (σ·(−i∇−A))² acting on C²-valued functions, which is diagonal with components (−i∇−A)²−B and (−i∇−A)²+B. On a domain each component is realized as a self-adjoint operator through its quadratic form with a specified boundary condition.

Built on: Magnetic Laplacian; Connection form; Curvature form; Robin boundary condition.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RelativisticQuantumFieldTheory §9.7 QuantitativePauliComparison — external fields and controlled remainders](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativisticQuantumFieldTheory) (narrower).  
Status of the work: planned for QuantumFoundations, after §9.1.  
Needed by 1 paper (not checked):

- [Søren Fournais, Rupert L. Frank, Magnus Goffeng, Ayman Kachmar, Mikael Sundqvist, *Counting negative eigenvalues for the magnetic Pauli operator*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0029): as Magnetic Pauli operator (the component (−i∇−A)²−B on a smooth bounded planar domain with magnetic Robin condition, form ∫(|(−i∇−A)u|²−B|u|²)+∫g|Tr u|²)

### Pekar minimizer

Also: φ_Pek; Choquard–Pekar minimizer.  
The minimizer of the Pekar functional: by Lieb's theorem the minimizer ψ of the Pekar–Choquard energy is unique up to translations and phase and can be chosen positive, radial and centred at the origin, and the minimizing field φ_Pek is real and radial.

Built on: Pekar functional.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Morris Brooks, Robert Seiringer, *The Fröhlich polaron at strong coupling: Part II — Energy-momentum relation and effective mass*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00150-0): as Pekar minimizer (real radial minimizer of F_Pek centred at 0)

### Period function

Also: Travel time; Orbital period; Turnover time.  
For a planar Hamiltonian flow u=∇^⊥ψ and a regular closed orbit Γ⊂{ψ=c} without stagnation points, the period (travel time) is μ(Γ)=∮_Γdℓ/|∇ψ|. On a family of closed orbits labelled by the level c this defines the period function μ(c).

Built on: Hamiltonian vector field; Stream function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [IntegrableSystems §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/IntegrableSystems) (wider).  
Needed by 1 paper (not checked):

- [Theodore D. Drivas, Tarek M. Elgindi, In-Jee Jeong, *Twisting in Hamiltonian flows and perfect fluids*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01285-x): as Travel time (steady Euler stream function ψ*, regular annular foliation)

### Periodic channel

Also: Periodic strip; Finite channel; Horizontally periodic channel.  
For a period L>0 and an interval [a,b], the periodic channel is the product T_L×[a,b] with T_L=R/LZ, on which functions are L-periodic in the horizontal variable x and defined for a≤y≤b. Its boundary consists of the two walls T_L×{a} and T_L×{b}; the usual normalization is T×[0,1] with T=R/2πZ.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MathematicalBilliards §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards); [MathematicalBilliards §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards).  
Status of the work: planned for the new roadmap FluidInterfacesAndBoundaryLayersDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Nader Masmoudi, Weiren Zhao, *Nonlinear inviscid damping for a class of monotone shear flows in a finite channel*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.3): as Periodic channel (T=R/2πZ, walls y=0 and y=1)

### Periodic charge distribution

Also: Neutral periodic charge configuration; Periodic ionic configuration.  
For a lattice Λ with basis b₁,…,b_d and an integer N≥1, an N-periodic charge distribution is a function ε:Λ→R with ε(x+Nb_i)=ε(x) for all i. It is admissible (neutral and normalised) if, over the period cell K_N={Σm_ib_i : 0≤m_i<N}, Σ_{K_N}ε=0 and Σ_{K_N}ε²=N^d.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Laurent Bétermin, Markus Faulhuber, Stefan Steinerberger, *A variational principle for Gaussian lattice sums*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10040): as Periodic charge distribution (d=2)

### Perpendicular gradient

Also: Rotated gradient; Skew gradient; ∇^⊥; Symplectic gradient.  
For a differentiable scalar ψ on an open subset of R², ∇^⊥ψ=(−∂₂ψ,∂₁ψ) is the gradient rotated by +π/2. It is divergence-free, and its scalar curl ∂₁(∇^⊥ψ)₂−∂₂(∇^⊥ψ)₁ equals Δψ.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [IncompressibleFluids §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids) (narrower); [IncompressibleFluids §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids) (narrower).  
Needed by 1 paper (not checked):

- [Tarek M. Elgindi, Yupei Huang, Ayman Said, Chunjing Xie, *A classification theorem for steady Euler flows*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0087): as Rotated gradient (∇^⊥ψ=(−∂₂ψ,∂₁ψ))

### Persistence of regularity

Also: Propagation of regularity; Persistence of higher regularity.  
A well-posedness result in H^s has persistence of regularity if, whenever the initial datum also lies in H^σ with σ>s, the solution lies in C(I;H^σ) on the whole interval I of existence obtained at the H^s level, without additional smallness of the H^σ norm.

Built on: Well-posed Cauchy problem; Bessel potential space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourierRestrictionSpacesAndKdV §4.2 Nonlinear equations in restriction spaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierRestrictionSpacesAndKdV); [SemilinearWaveEquations §2.4 Classical solutions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemilinearWaveEquations); [GeometricWaveEquations §10.2 Finite-energy global well-posedness in the Coulomb gauge](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricWaveEquations).  
Status of the work: planned for PDE, after §6.2.  
Needed by 1 paper (not checked):

- [Mihaela Ifrim, Daniel Tataru, *Global solutions for 1D cubic dispersive equations, part III: the quasilinear Schrödinger flow*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01356-7): as Persistence of regularity (small H^s data, lifespan controlled at the H^s level)

### Phase resonance exponent

Also: γ(α,θ); Non-resonant phase; Diophantine phase exponent.  
For irrational α and θ∈T, γ(α,θ)=limsup_{|n|→∞}(−log‖2θ+nα‖_T)/|n|∈[0,∞]. The phase θ is α-non-resonant if γ(α,θ)=0.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DiophantineApproximationAndTranscendence, after §0.6.  
Needed by 1 paper (not checked):

- [Rui Han, Wilhelm Schlag, *Nonperturbative localization on the strip and Avila’s almost reducibility conjecture*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10038): as Phase resonance exponent (hypothesis γ(α,θ)=0)

### Plancherel weight

Also: Canonical weight on the group von Neumann algebra; Haar weight.  
For a locally compact group G, the Plancherel weight φ on LG is the normal semifinite faithful weight with φ(λ(f)*λ(f))=∫_G|f|²dμ for every f∈L²(G) for which left convolution λ(f) is bounded. φ is a trace iff G is unimodular, and for discrete G it is the canonical trace.

Built on: Group von Neumann algebra; Left regular representation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [VonNeumannAlgebras §Layer 8: Group algebras, actions, and discrete crossed products](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Status of the work: planned for VonNeumannAlgebras, after §11.1.  
Needed by 1 paper (not checked):

- [Javier Parcet, Mikael de la Salle, Eduardo Tablate, *The local geometry of idempotent Schur multipliers*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.6): as Plancherel weight (locally compact, possibly nonunimodular Lie groups)

### Poincaré polynomial

Also: Poincaré polynomial of a space; Poincaré series.  
For a space X (or pair, or graded abelian group H_*) with finitely generated homology vanishing in large degrees, the Poincaré polynomial is P_X(t)=∑_qβ_qt^q; with coefficients in a field F one uses dim_F H_q(X;F) instead.

Built on: Betti number.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ReflectionInvariantTheory §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReflectionInvariantTheory) (narrower); [CountingBundlesAndHallAlgebrasOfCurves §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Status of the work: planned for AlgebraicTopology, after §7.4.  
Needed by 1 paper (not checked):

- [Gregory Berkolaiko, Igor Zelenko, *Morse inequalities for ordered eigenvalues of generic self-adjoint families*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01284-y): as Poincare polynomial (spaces, pairs and graded abelian groups)

### Point component

Also: Point-component; Degenerate complementary component; Nontrivial complementary component (complement).  
For a domain Ω in the Riemann sphere, a complementary component (connected component of Ĉ∖Ω) is a point component if it is a single point, and nontrivial otherwise, i.e. of positive diameter.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ConformalMappingPartII, after §1.1.  
Needed by 1 paper (not checked):

- [Behnam Esmayli, Kai Rajala, *Conformal uniformization of domains bounded by quasitripods*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0035): as Point component (Euclidean diameter of p∩C, extended-valued for unbounded components; collections C_N and C_P)

### Point-vortex system

Also: Kirchhoff–Helmholtz point-vortex system; N-vortex problem; Kirchhoff vortex system.  
For N distinct points z_j(t)∈C with real circulations Γ_j, the point-vortex system is the ODE ż_j=(i/(2π))Σ_{l≠j}Γ_l/(conj(z_j)−conj(z_l)), j=1,…,N, in which each vortex moves with the Biot–Savart velocity of the others, considered up to the first collision. It is Hamiltonian: Γ_jẋ_j=∂H/∂y_j and Γ_jẏ_j=−∂H/∂x_j with H=−(2π)^{−1}Σ_{j<l}Γ_jΓ_l log|z_j−z_l|.

Built on: Biot–Savart law; Circulation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Zineb Hassainia, Taoufik Hmidi, Nader Masmoudi, *Rigorous derivation of the leapfrogging motion for planar Euler equations*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01368-3): as Point-vortex system (N=4, Γ=(π,π,−π,−π), configuration symmetric under complex conjugation)

### Polar decomposition of a closed operator

Also: Polar decomposition; |A|=(A*A)^{1/2}.  
Every closed densely defined operator A from a Hilbert space H to K factors uniquely as A=U|A|, where |A|=(A*A)^{1/2} is the positive self-adjoint square root of A*A with D(|A|)=D(A), and U is a partial isometry with initial space the closure of ran|A| (=(ker A)^⊥) and final space the closure of ran A. For bounded A this is the usual polar decomposition.

Built on: Square root of a nonnegative self-adjoint operator; Self-adjoint operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §V10.ClosedOperators](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same); [PolarDecomposition §PD-B24](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/PolarDecomposition) (narrower).  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Polar decomposition of a closed operator (general)

### Polynomial Wolff axiom

Also: Polynomial Wolff axioms; Katz–Rogers polynomial Wolff axiom.  
A class of δ-tubes in B^n (straight, or curved tubes attached to a phase function) satisfies the polynomial Wolff axiom if for every E≥1 and ε>0 there is C(n,E,ε) such that for every δ>0, every family of such tubes pointing in δ-separated directions and every semialgebraic S⊂B^n of complexity at most E, the number of tubes contained in S is at most C|S|δ^{1−n−ε}. Katz and Rogers proved it for straight tubes.

Built on: Complexity of a semialgebraic set; Hörmander-type oscillatory integral operator.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DispersiveHarmonicAnalysis, after §6.1.  
Needed by 1 paper (not checked):

- [Shaoming Guo, Hong Wang, Ruixiang Zhang, *A dichotomy for Hörmander-type oscillatory integral operators*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01288-8): as Polynomial Wolff axiom (curved δ-tubes of a Hörmander-type phase φ)

### Pompeiu property

A compactly supported integrable weight w on R^n (n≥2), or a bounded domain Ω through w=1_Ω, has the Pompeiu property if the only continuous f:R^n→C with ∫f(σx)w(x)dx=0 for every rigid motion σ is f≡0. Balls fail it; the Pompeiu problem asks which domains have it.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SpecialFunctionsMotionGroupsBessel, after §6.2.  
Needed by 1 paper (not checked):

- [Alberto Enciso, Antonio J. Fernández, David Ruiz, Pieralberto Sicbaldi, *A Schiffer-type problem for annuli with applications to stationary planar Euler flows*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0054): as Pompeiu property (planar signed weights 1_Ω−c1_Ω′; failure exhibited by a smooth nonzero f)

### Porous set

Also: Ball porosity; ν-porous set; Porosity on balls.  
For 0<ν≤1 and scales 0≤α₀<α₁≤∞, a set X⊂R^d is ν-porous on balls from scale α₀ to α₁ if every ball B of diameter R∈(α₀,α₁) contains a point x with B(x,νR)∩X=∅. Variants use intervals or cubes, or require the hole to lie inside B; ν and the scale range are part of the data.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FractalGeometry, after §2.1.  
Needed by 1 paper (not checked):

- [Alex Cohen, *Fractal uncertainty in higher dimensions*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.4): as Porous set (0<ν≤1/3; the hole ball need not lie in B)

### Positive distribution

Also: Non-negative distribution.  
A distribution S is non-negative (S≥0) if ⟨S,φ⟩≥0 for every non-negative test function φ; such a distribution is given by a unique positive Radon measure. An inequality A≤B holds in the sense of distributions when B−A is non-negative.

Built on: Distribution.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [ComplexComparisonPartII §C5.4 Integration over analytic cycles and the Chern normalisation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower).  
Status of the work: planned for PDE, after §3.1.  
Needed by 1 paper (not checked):

- [Vikram Giri, Hyunju Kwon, Matthew Novack, *The $L^3$-based strong Onsager theorem*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.4): as Non-negative distribution (space-time distributions on T³×(0,T))

### Positive-definite function

Also: Function of positive type.  
A function φ:G→C on a group is positive definite if ∑_{i,j}conj(c_i)c_jφ(g_i^{-1}g_j)≥0 for all finite families g₁,…,g_n∈G and c₁,…,c_n∈C. On a locally compact group the continuous ones are exactly the diagonal matrix coefficients g↦⟨π(g)ξ,ξ⟩ of strongly continuous unitary representations. φ vanishes at infinity if {g:|φ(g)|≥ε} is compact for every ε>0.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroupsPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroupsPartII) (same); [FactorRigidity §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FactorRigidity) (narrower).  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Positive-definite function (second-countable locally compact groups, with vanishing at infinity)

### Prandtl scaling

Also: Boundary-layer scaling; Prandtl variables; Scaled Navier–Stokes system.  
For the incompressible Navier–Stokes equations with viscosity ε near a wall {Y=0}, the Prandtl scaling introduces y=Y/√ε and U(x,y)=u(x,Y), V(x,y)=v(x,Y)/√ε, turning the stationary equations into UU_x+VU_y+P_x=Δ_εU, UV_x+VV_y+P_y/ε=Δ_εV, U_x+V_y=0 with Δ_ε=∂_y²+ε∂_x² and ∇_ε=(∂_x,∂_y/√ε). Formally letting ε→0 yields the Prandtl boundary-layer equations.

Built on: Incompressible Navier–Stokes equation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap FluidInterfacesAndBoundaryLayersDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Sameer Iyer, Nader Masmoudi, *Global inviscid limit of 2D, stationary Navier-Stokes and stability of Prandtl expansions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10027): as Prandtl scaling (stationary two-dimensional flow on a quadrant)

### Predual of a von Neumann algebra

Also: M_*; Space of normal linear functionals.  
The predual M_* of a von Neumann algebra M is the Banach space of ultraweakly continuous (normal) linear functionals on M with the dual norm; M is isometrically its dual, and the predual is unique up to isometry (Sakai). M has separable predual when M_* is norm separable.

Built on: Ultraweak topology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §V4.Core](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same).  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Predual of a von Neumann algebra (general, with separable predual)

### Primitive of a holomorphic differential

Also: Local primitive; Local antiderivative; Flat coordinate; Abelian integral.  
Let ω be a meromorphic differential on a Riemann surface and U a simply connected open set containing no pole of ω. A primitive of ω on U is a holomorphic function φ on U with dφ=ω, i.e. φ′=a in a chart where ω=a(z)dz; primitives exist on such U and are unique up to an additive constant, fixed e.g. by φ(p)=0. Near a point where ω is holomorphic and nonzero a primitive is a local coordinate (a flat coordinate).

Built on: Meromorphic differential.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [DeRhamCohomologyAndDuality §1.1 Local primitives](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeRhamCohomologyAndDuality).  
Status of the work: planned for ComplexKahlerGeometry, after §2.5.  
Needed by 1 paper (not checked):

- [Rikard Bøgvad, Boris Shapiro, Guillaume Tahar, Sangsan Warakkagun, *The translation geometry of Pólya’s shires*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0066): as Local primitive (local primitives on small discs away from poles, normalised by φ(p)=0)

### Pseudo-resolvent

Also: Pseudoresolvent.  
A pseudo-resolvent on a Banach space X is a family J(λ), λ∈Λ⊂C, of bounded linear operators satisfying the resolvent identity J(λ)−J(μ)=(μ−λ)J(λ)J(μ) for all λ,μ∈Λ. Its kernel and range do not depend on λ, and it is the resolvent (λ−A)^{−1} of a unique closed operator A exactly when ker J(λ)={0}.

Built on: Spectrum of an operator.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: operator theory: canonical systems and Krein strings, and sectorial operators and analytic semigroups.  
Needed by 1 paper (not checked):

- [Jun Geng, Zhongwei Shen, *Resolvent estimates in \(L^{\infty }\) for the Stokes operator in nonsmooth domains*, Inventiones mathematicae 243 (2026), no. 2](https://doi.org/10.1007/s00222-025-01383-4): as Pseudo-resolvent (Λ=Σ_θ, used to define the Stokes operator)

### Pseudoconvex domain

Also: Pseudoconvexity; Levi pseudoconvexity; Weak pseudoconvexity.  
A domain D⊂C^n with C² boundary is (Levi) pseudoconvex if, for a defining function ρ negative inside, the Levi form ∑_{j,k}∂²ρ/∂z_j∂z̄_k(p)v_jv̄_k is nonnegative for all v∈T^{1,0}_p∂D and all p∈∂D; it is strongly pseudoconvex if this form is positive definite there. For general domains pseudoconvexity means the existence of a continuous plurisubharmonic exhaustion function.

Built on: Defining function; Complex tangent space.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [SingularHermitianMetricsAndL2Methods §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods) (narrower); [SingularHermitianMetricsAndL2Methods §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods) (narrower).  
Needed by 1 paper (not checked):

- [Nikhil Savale, Ming Xiao, *Kähler–Einstein Bergman metrics on pseudoconvex domains of dimension two*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0071): as Pseudoconvexity (smoothly bounded domains in C²)

### Puiseux series

Also: Convergent Puiseux series; Convergent fractional power series; Puiseux expansion.  
A convergent Puiseux series at a point a is Σ_{k≥k₀}c_k(z−a)^{k/q}, with a fixed integer q≥1, k₀∈Z, coefficients in C or R, convergent for 0<|z−a|<δ. For a real one-sided germ this means F(a+t)=G(t^{1/q}) for 0≤t<δ, with G real-analytic at 0. Nonnegative exponents occur when F is bounded at a.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FormalLaurentPuiseux §Outside this roadmap.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalLaurentPuiseux).  
Status of the work: planned for FormalLaurentPuiseux, after §4.3.  
Needed by 1 paper (not checked):

- [Tarek M. Elgindi, Yupei Huang, Ayman Said, Chunjing Xie, *A classification theorem for steady Euler flows*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0087): as Convergent Puiseux series (one-sided real germs at the finite endpoints of [a,b], nonnegative exponents)

### Purely infinite simple C*-algebra

Also: Purely infinite C*-algebra (simple case).  
A projection p in a C*-algebra is infinite if it is Murray–von Neumann equivalent to a projection q≤p with q≠p. A simple C*-algebra A is purely infinite if every nonzero hereditary C*-subalgebra of A contains an infinite projection. Unitality is not required.

Built on: Simple C*-algebra; Hereditary C*-subalgebra; Murray–von Neumann equivalence.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CStarClassification §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarClassification) (same).  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Purely infinite simple C*-algebra (general (Cuntz definition via infinite projections in hereditary subalgebras))

### Quasi-free action

For an infinite-dimensional separable Hilbert space H and O_H≅O_∞ generated by a linear isometric map s:H→O_H with s(ξ)*s(η)=⟨ξ,η⟩1, a strongly continuous unitary representation π of G on H defines the quasi-free action α^π_g(s(ξ))=s(π_gξ). It is faithful when it has trivial kernel; quasi-free actions on O_n arise similarly from unitary representations on C^n.

Built on: Cuntz algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [OperatorAlgebraDynamics §D6. Groupoid equivalence and the étale ideal theory](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (narrower).  
Status of the work: planned for OperatorAlgebraDynamics, after §D6.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Quasi-free action (on O_∞ via an infinite-dimensional H)

### Quasi-local operator

Also: Exponentially localized operator; Operator with exponentially decaying kernel.  
An operator A on ℓ²(Z^d) is (exponentially) quasi-local if its matrix elements decay exponentially off the diagonal, |⟨δ_x,Aδ_y⟩|≤Ce^{−c|x−y|} for some C,c>0; polynomial variants use (1+|x−y|)^{−N}.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete ergodic and quasi-periodic Schrödinger operators.  
Needed by 1 paper (not checked):

- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Quasi-local projection (finite-rank projections with |P(x,y)|≤θ^{−1}e^{−c|x−y|})

### Quasi-Möbius map

Also: Quasimöbius map; η-quasi-Möbius homeomorphism.  
Let η:[0,∞)→[0,∞) be a homeomorphism. A homeomorphism or embedding f:X→Y between metric spaces is η-quasi-Möbius if [f(x₁),f(x₂),f(x₃),f(x₄)]≤η([x₁,x₂,x₃,x₄]) for every ordered quadruple of distinct points.

Built on: Metric cross-ratio.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quasiconformal geometry of metric spaces: quasisymmetric invariants, conformal dimension and uniform domains.  
Needed by 1 paper (not checked):

- [Behnam Esmayli, Kai Rajala, *Conformal uniformization of domains bounded by quasitripods*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0035): as Quasi-Möbius map (homeomorphisms of the Riemann sphere with the chordal metric)

### Quasi-periodic linear cocycle

Also: Analytic quasi-periodic cocycle; One-frequency cocycle (α,A); Linear cocycle over a circle rotation.  
For α∈T and a continuous (often analytic) A:T→M(k,C), the cocycle (α,A) is the skew product (x,w)↦(x+α,A(x)w) on T×C^k. Its iterates are A_n(x)=A(x+(n−1)α)⋯A(x) for n≥1. If A extends holomorphically to a strip, A_ε(x)=A(x+iε) is the complexified cocycle.

Built on: Space of strip-analytic periodic functions.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SubadditiveAndMultiplicativeErgodicTheorems §4.1 Cocycles](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SubadditiveAndMultiplicativeErgodicTheorems) (narrower).  
Status of the work: being added to SubadditiveAndMultiplicativeErgodicTheorems (§4.1, §4.5) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 1 paper (not checked):

- [Rui Han, Wilhelm Schlag, *Nonperturbative localization on the strip and Avila’s almost reducibility conjecture*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10038): as Analytic quasi-periodic cocycle (analytic, M(k,C)-valued, with complexification)

### Quasi-periodic Schrödinger operator

Also: One-frequency Schrödinger operator H_{α,θ}; Discrete quasi-periodic Schrödinger operator; H_{α,θ,ε} (complexified phase).  
Let α∈T (irrational in the main case), θ∈T and v:T→R continuous, often analytic or a trigonometric polynomial. H_{α,θ} is the bounded operator on ℓ²(Z) given by (Hu)_n=u_{n+1}+u_{n−1}+v(θ+nα)u_n. If v extends analytically, complexified phases θ+iε give non-self-adjoint operators H_{α,θ,ε}. For irrational α the spectrum does not depend on θ (theorem).

Built on: Trigonometric polynomial; Self-adjoint operator.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete ergodic and quasi-periodic Schrödinger operators.  
Needed by 1 paper (not checked):

- [Rui Han, Wilhelm Schlag, *Nonperturbative localization on the strip and Avila’s almost reducibility conjecture*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10038): as Quasi-periodic Schrödinger operator (one frequency, trigonometric-polynomial potential, complexified phase ε)

### Quasi-primary vector

Also: Conformal weight; Homogeneous vector; Primary vector.  
In a module W over a VOA, a vector w is homogeneous of conformal weight s if L_0w=sw; it is quasi-primary if moreover L_1w=0, and primary if L_nw=0 for all n>0. Quasi-primary vectors transform covariantly under the Möbius subalgebra spanned by L_{−1},L_0,L_1.

Built on: Module over a vertex operator algebra; Virasoro algebra.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [VertexOperatorAlgebrasAndTensorCategories §Layer 5: genus-one Zhu theory](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VertexOperatorAlgebrasAndTensorCategories).  
Status of the work: planned for VertexOperatorAlgebrasAndTensorCategories, after Layer 1.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Quasi-primary vector (general)

### Quasi-regular inclusion of von Neumann algebras

Also: Quasiregular inclusion; Discrete inclusion.  
An inclusion N⊂M of von Neumann algebras is quasi-regular (discrete) if L²(M), as an N–N-bimodule, is a direct sum of bimodules of finite index; equivalently the inclusion N⊂⟨M,N⟩ has locally finite index. Finite-index inclusions and crossed products by discrete groups are examples.

Built on: Jones basic construction; Finite-index inclusion of von Neumann algebras.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CategoricalOperatorAlgebras §CA5. Discrete inclusions and internal-algebra realization](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CategoricalOperatorAlgebras) (narrower).  
Status of the work: planned for CategoricalOperatorAlgebras, after §CA5.  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Quasiregular inclusion (general)

### Quasi-regular representation

Also: Right regular representation on L²(Γ\G); (R, L²(Γ\G)); L²(Γ\G)^K.  
Let H<G be a closed subgroup and H\G carry a G-invariant measure. G acts unitarily on L²(H\G) by right translation, (R(g)f)(x)=f(xg); with only a quasi-invariant measure, multiply by the square root of the Radon–Nikodym factor. For a discrete Γ this is the right regular representation on L²(Γ\G), and its right-K-invariant vectors form L²(Γ\G/K).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpecialFunctionsGroupModels §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsGroupModels) (wider).  
Needed by 1 paper (not checked):

- [Christopher Lutsko, Tobias Weich, Lasse L. Wolf, *Polyhedral bounds on the joint spectrum and temperedness of locally symmetric spaces*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2026-0003): as Right regular representation on L^2(Γ\G) (discrete Γ<G semisimple, with K-invariant subspace)

### Quasihyperbolic metric

Also: Quasihyperbolic distance; k_Ω.  
For a domain Ω with nonempty boundary in R^n, or in the Riemann sphere with the spherical metric, the quasihyperbolic distance is k_Ω(x,y)=inf_γ∫_γ ds/dist(z,∂Ω), the infimum over rectifiable paths γ in Ω joining x to y, with the length element and the boundary distance taken in the same ambient metric. It is a complete geodesic metric on Ω inducing its topology.

Built on: Spherical metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quasiconformal geometry of metric spaces: quasisymmetric invariants, conformal dimension and uniform domains.  
Needed by 1 paper (not checked):

- [Christina Karafyllia, Dimitrios Ntalampekos, *Uniformization of Gromov hyperbolic domains by circle domains*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0076): as Quasihyperbolic metric (domains in the Riemann sphere with the spherical metric)

### Quasilinear Schrödinger equation

Also: Quasilinear NLS; QNLS; DQNLS.  
A quasilinear Schrödinger equation for u:I×R^d→C is an evolution equation i∂_tu+g^{jk}(u,∇u)∂_j∂_ku=N(u,∇u) whose second-order part is linear in the highest derivatives, with real (typically positive definite) coefficients depending on u and possibly ∇u, and with N real-smooth in u, ū, ∇u, ∇ū. In one dimension the classes i u_t+g(u)u_xx=N(u,u_x) with N at most quadratic in u_x, and i u_t+g(u,u_x)u_xx=N(u,u_x), are called QNLS and DQNLS.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NonlinearSchrodingerEquations, after §1.2.  
Needed by 1 paper (not checked):

- [Mihaela Ifrim, Daniel Tataru, *Global solutions for 1D cubic dispersive equations, part III: the quasilinear Schrödinger flow*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01356-7): as Quasilinear Schrödinger equation (one dimension, normalization g(0)=1, both QNLS and DQNLS classes)

### Quasimode

Also: Approximate eigenfunction.  
For an operator P on a Hilbert space, a quasimode at λ with error ε is a normalized u in the domain with ‖(P−λ)u‖≤ε; for families (semiclassical h→0, angular momentum L→∞) one requires ε=O(h^∞), O(e^{−c/h}) or O(e^{−DL}). For an evolution equation such as (□_g−m²)φ=0 one uses time-harmonic approximate solutions e^{−iωt}F with small residual.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TurningPointsAndUniformAiryExpansions §7.1 Quantization](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TurningPointsAndUniformAiryExpansions); [UnboundedOperators §3.1 Approximate eigenvectors and spectral projections (UO-C01)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators).  
Status of the work: planned for UnboundedOperators, after §3.1.  
Needed by 1 paper (not checked):

- [Yakov Shlapentokh-Rothman, Maxime Van de Moortel, *Polynomial time decay for solutions of the Klein–Gordon equation on a subextremal Reissner–Nordström black hole*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0020): as Quasimode (Φ_L=e^{−iω_Lt*}F_L with ω_L=m−O(L^{−p}), L²-normalized profiles, residual O(e^{−DL}))

### Quasiperiodic function

A continuous function on R^d is quasiperiodic if it has the form f(x)=F(Ax mod 2πZ^m), where m is finite, A:R^d→R^m is linear, and F is continuous on the m-torus. A finite trigonometric sum and an absolutely convergent Fourier series with frequencies generated by finitely many basic vectors are examples.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SchrodingerOperatorsAndSpectralTypes §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchrodingerOperatorsAndSpectralTypes) (narrower).  
Needed by 1 paper (not checked):

- [Yulia Karpeshina, Leonid Parnovski, Roman Shterenberg, *Bethe–Sommerfeld Conjecture and absolutely continuous spectrum of multi-dimensional quasi-periodic Schrödinger operators*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.1): as Quasiperiodic function (real finite-frequency potential and plane-wave times absolutely convergent torus series)
