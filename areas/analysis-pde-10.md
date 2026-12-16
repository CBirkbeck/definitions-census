# Analysis & PDE: definitions 901 to 924 of 924

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Weak derivative of a vector-valued function

Also: Weak time derivative; Distributional time derivative.  
For u∈L¹_loc(I;X), X a Banach space, a function w∈L¹_loc(I;X) is the weak derivative u′ if ∫_Iu(t)η′(t)dt=−∫_Iw(t)η(t)dt in X for every scalar η∈C_c^∞(I). It is unique when it exists; for local spaces such as L²_loc(Ω) the identity is imposed in each L²(Ω′), Ω′ compactly contained in Ω.

Built on: Bochner space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OperatorsOnBochnerSpaces §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorsOnBochnerSpaces) (wider).  
Needed by 1 paper (not checked):

- [Moritz Kassmann, Marvin Weidner, *The parabolic Harnack inequality for nonlocal equations*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2024-0008): as Weak time derivative (X=L²_loc(Ω))

### Weak differential

For a continuous locally W^{1,p} map between smooth manifolds, the weak differential is the almost-everywhere linear map Df_x:T_xM→T_{f(x)}N whose matrix in coordinates is the matrix of distributional first derivatives of the coordinate representative. The weak chain rule makes these coordinate descriptions agree almost everywhere.

Built on: Sobolev map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SobolevMapsBetweenManifolds §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevMapsBetweenManifolds) (same).  
Needed by 1 paper (not checked):

- [Susanna Heikkilä, Pekka Pankka, *De Rham algebras of closed quasiregularly elliptic manifolds are Euclidean*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.3): as Weak differential (quasiregular locally W^{1,n} map)

### Weak Dixmier property

Also: Weak relative Dixmier property.  
A unital inclusion N⊂M of von Neumann algebras has the weak (relative) Dixmier property if for every x∈M the ultraweakly closed convex hull of the unitary orbit {uxu*: u unitary in N} meets the relative commutant N′∩M. For N=M it is the weak form of Dixmier's averaging theorem, which holds for all von Neumann algebras.

Built on: Relative commutant; Ultraweak topology.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [VonNeumannAlgebras §V5.Dixmier](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras); [VonNeumannAlgebras §Layer 8: Group algebras, actions, and discrete crossed products](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras).  
Status of the work: planned for VonNeumannAlgebras, after Layer 5.  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Weak Dixmier property (general)

### Weak local John condition

An open set Ω⊂R^{n+1} with surface measure σ on ∂Ω satisfies the weak local John condition if there are λ,θ∈(0,1) and Λ≥2 such that every x∈Ω has a Borel set F⊂∂Ω∩B(x,Λδ(x)), δ(x)=dist(x,∂Ω), with σ(F)≥λσ(∂Ω∩B(x,Λδ(x))), each z∈F being joined to x by a rectifiable path in Ω∪{z} of length ≤θ^{-1}|x−z| with dist(γ(t),∂Ω)≥θ|γ(t)−z|. Only a fixed proportion of the nearby boundary must be reachable by such carrot paths.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: harmonic measure on rough domains: corkscrews, Harnack chains, NTA, chord-arc and John domains.  
Needed by 1 paper (not checked):

- [Mihalis Mourgoglou, Xavier Tolsa, *The regularity problem for the Laplace equation in rough domains*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0044): as Weak local John condition (domains in R^{n+1} with AD-regular boundary)

### Weak solution of a divergence-form elliptic equation

Also: Weak solution of −∇·a∇u=f; Weak solution of the Dirichlet problem; a-harmonic function; Space of a-harmonic functions A(U;a).  
For an open U⊂R^d, a measurable coefficient field a:U→R^{d×d} and f in the dual of H¹_0(U), u∈H¹(U) (or H¹_loc(U)) is a weak solution of −∇·(a∇u)=f in U if ∫_U∇ψ·a∇u dx=⟨f,ψ⟩ for every ψ∈C_c^∞(U); it solves the Dirichlet problem with data g∈H¹(U) if moreover u−g∈H¹_0(U). Solutions with f=0 are called a-harmonic and form the linear space A(U;a); for uniformly elliptic a the Dirichlet problem is uniquely solvable by the Lax–Milgram lemma.

Built on: Sobolev space; Local Sobolev space; Uniformly elliptic coefficient field; Negative-order Sobolev space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [PDE §4.5 Mixed and Neumann problems (D20)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (narrower).  
Status of the work: planned for PDE, after §4.2.  
Needed by 1 paper (not checked):

- [Scott Armstrong, Tuomo Kuusi, *Renormalization group and elliptic homogenization in high contrast*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01370-9): as Weak solution of a divergence-form elliptic equation (general f and Dirichlet data, including degenerate fields with weighted spaces H¹_{a,0}, H¹_{s,0}); Space of a-harmonic functions (f=0: the space A(U;a) of a-harmonic functions in the weighted space H¹_s(U), and A_*(U;a)=A(U;aᵀ))

### Weak solution of the generalized string equation

Also: Distributional string equation; Solution of the string spectral problem.  
For a generalized indefinite string (L,ω,υ) and z∈C, a solution of −f″=zωf+z²υf is f∈H¹_loc[0,L) for which there is a∈C with a·h(0)+∫_0^L f′h′dx=zω(fh)+z²∫fh dυ for every h∈H¹_c[0,L). The number a, written f′(0−), is then uniquely determined and plays the role of the derivative at the left endpoint; it is a boundary datum, not a classical derivative at 0.

Built on: Generalized indefinite string; Local Sobolev space; Compactly supported Sobolev space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: operator theory: canonical systems and Krein strings, and sectorial operators and analytic semigroups.  
Needed by 1 paper (not checked):

- [Jonathan Eckhardt, Aleksey Kostenko, *Trace formulas and inverse spectral theory for generalized indefinite strings*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01287-9): as Weak solution of the string equation (general z∈C)

### Weak solution of the transport–Stokes system

Also: Unique weak solution of transport–Stokes.  
A weak solution on [0,T) is a pair (ρ,u) with ρ∈L^∞(0,T;L¹∩L^q(R³)) and u∈L^∞(0,T;Ḣ¹(R³)) such that for a.e. t, u(t) is the Ḣ¹ weak solution of the Stokes equations with force ρ(t)g, and ρ solves the transport equation in distributions: ∫_0^T∫ρ(∂_tφ+(u+κg)·∇φ)dxdt+∫ρ₀φ(0)dx=0 for all φ∈C_c^∞([0,T)×R³).

Built on: Transport–Stokes system; Bochner space; Homogeneous Sobolev space; Stokes equations; Distribution.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for IncompressibleFlows, after Layer 4.  
Needed by 1 paper (not checked):

- [Richard M. Höfer, Richard Schubert, *Sedimentation of particles with very small inertia I: Convergence to the transport-Stokes equation*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0038): as Weak solution of the transport–Stokes system (ρ₀∈L¹∩L^q, q≥3)

### Weakly amenable group

Also: Cowling–Haagerup weak amenability; Group with finite Cowling–Haagerup constant.  
A locally compact group G is weakly amenable if there is a net of compactly supported continuous functions φ_i on G converging to 1 uniformly on compact sets with sup_i‖φ_i‖_{M₀A(G)}<∞, ‖·‖_{M₀A} the completely bounded Fourier multiplier (equivalently Herz–Schur) norm; the infimum of such bounds is the Cowling–Haagerup constant Λ(G). For a discrete group: finitely supported φ_i converging pointwise to 1.

Built on: Herz–Schur multiplier.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FactorRigidity, after §4.1.  
Needed by 1 paper (not checked):

- [Milan Donvil, Stefaan Vaes, *\(\mathrm{W}^{*}\)-Superrigidity for cocycle twisted group von Neumann algebras*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01320-5): as Weakly amenable group (countable discrete groups, no assumption Λ(G)=1)

### Weakly interacting family of bubbles

Also: δ-interacting family; δ-interacting bubbles.  
For bubbles U[z_i,λ_i], i=1,…,ν, with interaction parameters q_{ij}=(λ_i/λ_j+λ_j/λ_i+λ_iλ_j|z_i−z_j|²)^{−(n−2)/2}, the family is δ-interacting if q_{ij}≤δ for all i≠j (vacuous when ν=1). Small δ means the bubbles are far apart in scale or position.

Built on: Aubin–Talenti bubble.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for Yamabe, after §2.3.  
Needed by 1 paper (not checked):

- [Bin Deng, Liming Sun, Jun-cheng Wei, *Sharp quantitative estimates of Struwe’s decomposition*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0026): as Weakly interacting bubble family (finite ν-tuples, Q=max q_{ij}≤δ)

### Weakly quasisymmetric map

Also: Weak quasisymmetry; Weakly H-quasisymmetric homeomorphism.  
A homeomorphism or embedding f:X→Y between metric spaces is weakly H-quasisymmetric (H≥1) if d(x,a)≤d(x,b) implies d(f(x),f(a))≤H·d(f(x),f(b)) for all x,a,b∈X. An η-quasisymmetric map is weakly η(1)-quasisymmetric. The converse holds for maps between connected doubling spaces (theorem).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quasiconformal geometry of metric spaces: quasisymmetric invariants, conformal dimension and uniform domains.  
Needed by 1 paper (not checked):

- [Behnam Esmayli, Kai Rajala, *Conformal uniformization of domains bounded by quasitripods*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0035): as Weak quasisymmetry (homeomorphisms between plane subsets with the Euclidean metric)

### Wehrl entropy

Also: Generalized Wehrl entropy; Wehrl-type entropy; Φ-entropy of the Husimi function; Lieb–Solovej functional.  
For a density operator ρ with Husimi function u_ρ on the coherent-state parameter space with its invariant measure μ, and a function Φ:[0,1]→R, the generalised Wehrl entropy is S_Φ(ρ)=∫Φ(u_ρ)dμ. The Wehrl entropy is the case Φ(t)=−t log t, with μ normalised so that u_ρ dμ is a probability measure (for SU(N) and Haar probability measure, multiply by dim(⊗^M_sym C^N)).

Built on: Husimi function.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Fabio Nicola, Federico Riccardi, Paolo Tilli, *The Wehrl-type entropy conjecture for symmetric SU(N) coherent states: Cases of equality and stability*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0070): as Generalized Wehrl entropy (SU(N) coherent states, integral over SU(N) with Haar probability measure, general Φ)

### Weighted Lebesgue space

Also: Weighted L^p space; Polynomially weighted L^p space; L^p_q space.  
For a measure space (X,μ), a measurable weight w:X→(0,∞) and 1≤p≤∞, the weighted Lebesgue space consists of the measurable f (modulo μ-a.e. equality) with ‖f‖=‖wf‖_{L^p(μ)}<∞; for p<∞ this is L^p of the measure w^p dμ. In kinetic theory L^p_q(R^d) uses w(v)=⟨v⟩^q=(1+|v|²)^{q/2}; other authors put the weight into the measure, ∫|f|^p w dμ, so the convention must be fixed.

Built on: Japanese bracket.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [PositiveMass §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveMass) (narrower); [RealVariableHarmonicAnalysis §Weights.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealVariableHarmonicAnalysis) (narrower).  
Status of the work: planned for RealVariableHarmonicAnalysis, after Conventions.  
Needed by 1 paper (not checked):

- [Cyril Imbert, Luis Silvestre, Cédric Villani, *On the monotonicity of the Fisher information for the Boltzmann equation*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01376-3): as Weighted Lebesgue space L^infinity_q (p=∞ (and general p) on R^d with weight ⟨v⟩^q, q≥0)

### Weinstein functional

Also: Gagliardo–Nirenberg quotient; Weinstein quotient J(u).  
For d≥1 and 0<σ<2/(d−2) (any σ>0 if d≤2), the Weinstein functional on H¹(R^d)∖{0} is J(u)=‖∇u‖_2^{dσ}‖u‖_2^{2+σ(2−d)}/‖u‖_{2σ+2}^{2σ+2}. Its infimum is the reciprocal of the sharp constant in the Gagliardo–Nirenberg inequality ‖u‖_{2σ+2}^{2σ+2}≤C‖∇u‖_2^{dσ}‖u‖_2^{2+σ(2−d)} and is attained at the ground state of −ΔQ+Q=Q^{2σ+1}; for d=3, σ=1 it is ‖∇u‖_2³‖u‖_2/‖u‖_4⁴.

Built on: Sobolev space; Standing wave.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SolitaryWavesAndBlowUp §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SolitaryWavesAndBlowUp) (same).  
Needed by 1 paper (not checked):

- [Dong Li, Kai Yang, *The linearized cubic NLS has no embedded eigenvalue*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01419-3): as Weinstein functional (d=3, cubic (σ=1))

### Weyl disk

Also: Weyl circle; Weyl disc.  
For a canonical (or Schrödinger, Dirac) system with transfer matrix T(x,z) and Im z>0, the Weyl disk at x is D(x,z)={w∈Ĉ: T(x,z)·w∈C₊∪R∪{∞}}, using the Möbius action. For x>0 it is a closed disk in Ĉ, nested decreasing in x; its boundary, the Weyl circle, consists of the values compatible with a self-adjoint boundary condition at x.

Built on: Canonical system; Möbius transformation; Riemann sphere.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DiracScatteringAndNonlinearFourierTransform §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiracScatteringAndNonlinearFourierTransform) (narrower).  
Status of the work: planned for a new roadmap: operator theory: canonical systems and Krein strings, and sectorial operators and analytic semigroups.  
Needed by 1 paper (not checked):

- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Weyl disk (general canonical system, Im z>0)

### Wiener algebra

Also: A(T); Absolutely convergent Fourier series; ℓ¹ Fourier norm.  
The Wiener algebra A(T) is the space of continuous periodic functions (of a fixed period, or on a torus) whose Fourier coefficients are absolutely summable, with norm ‖u‖_A=Σ_n|û(n)|. It is a Banach algebra under pointwise multiplication, ‖uv‖_A≤‖u‖_A‖v‖_A, with ‖u‖_∞≤‖u‖_A, and the norm is unchanged by rescaling the period.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [BanachAlgebras §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachAlgebras) (narrower).  
Status of the work: defined in BanachAlgebras §3.1.  
Needed by 1 paper (not checked):

- [Otávio M. L. Gomide, Marcel Guardia, Tere M. Seara, Chongchun Zeng, *On small breathers of nonlinear Klein-Gordon equations via exponentially small homoclinic splitting*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01327-y): as Wiener algebra norm (periodic functions of t; also used to build the spatial-dynamics phase space)

### Yang–Mills connection

Also: Harmonic Yang–Mills connection; Stationary Yang–Mills connection.  
A Yang–Mills connection on a Riemannian manifold is a connection A whose curvature satisfies D_A*F_A=0, equivalently a stationary point of the Yang–Mills energy under compactly supported variations. In flat coordinates this is ∑_j D_j F_{jk}=0, interpreted distributionally for weak connections.

Built on: Connection form; Covariant derivative; Curvature form; Yang–Mills energy.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [YangMillsConnectionsAndCaloricGauge §7.1 Harmonic Yang–Mills connections](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge) (narrower).  
Status of the work: defined in YangMillsConnectionsAndCaloricGauge §7.1.  
Needed by 1 paper (not checked):

- [Sung-Jin Oh, Daniel Tataru, *The threshold conjecture for the energy critical hyperbolic Yang–Mills equation*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.1): as Harmonic Yang–Mills connection (nonflat finite-energy H¹_loc connections on R⁴)

### Yang–Mills energy

Also: Static Yang–Mills energy; Local Yang–Mills energy.  
For a spatial connection with curvature F and an invariant inner product on its Lie algebra, fix the static energy convention E_stat=∫|F|²=∫∑_{j<k}|F_{jk}|², where the 2-form norm uses orthonormal frames. On a Minkowski time slice the hyperbolic energy is E=∫(∑_{j<k}|F_{jk}|²+∑_j|F_{0j}|²), and restricting the integral to a region defines local energy.

Built on: Curvature form; Minkowski space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [YangMillsConnectionsAndCaloricGauge §Norms of forms.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge).  
Status of the work: defined in YangMillsConnectionsAndCaloricGauge.  
Needed by 1 paper (not checked):

- [Sung-Jin Oh, Daniel Tataru, *The threshold conjecture for the energy critical hyperbolic Yang–Mills equation*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.1): as Yang–Mills energy (four spatial dimensions and the chosen compact-group invariant inner product)

### Yang–Mills Gauss constraint

Also: Gauss constraint; Gauss law constraint.  
For a spatial connection a and an adjoint-valued electric one-form e, the source-free Yang–Mills Gauss constraint is D_a^j e_j=0. The contraction uses the spatial Riemannian metric and the equation is distributional at low regularity; for evolution data e_j=F_{0j}.

Built on: Covariant derivative; Curvature form.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricWaveEquations §Layer 11: the Yang–Mills equation at finite energy](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricWaveEquations) (narrower).  
Status of the work: planned for a new roadmap: partial differential equations: nonlocal operators with jump kernels, elliptic homogenization, the hyperbolic Yang–Mills equation and soliton resolution for critical waves.  
Needed by 1 paper (not checked):

- [Sung-Jin Oh, Daniel Tataru, *The threshold conjecture for the energy critical hyperbolic Yang–Mills equation*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.1): as Gauss constraint (initial data on R⁴)

### Yang–Mills ground-state energy

Also: Ground-state energy.  
For a specified base manifold, structure group, invariant inner product and admissible finite-energy class, the Yang–Mills ground-state energy is the infimum of the static energies of nonflat stationary Yang–Mills connections. An attaining connection is a ground state; the infimum of an empty class is +∞, and existence of a nonflat minimizer is an additional theorem.

Built on: Yang–Mills connection; Yang–Mills energy.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [YangMillsConnectionsAndCaloricGauge §7.7 The ground state energy](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge) (narrower).  
Status of the work: defined in YangMillsConnectionsAndCaloricGauge §7.7.  
Needed by 1 paper (not checked):

- [Sung-Jin Oh, Daniel Tataru, *The threshold conjecture for the energy critical hyperbolic Yang–Mills equation*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.1): as Ground-state energy (nontrivial harmonic Yang–Mills connections on R⁴)

### Yang–Mills heat flow

On a Riemannian manifold the Yang–Mills heat flow is ∂_s A=−D_A*F_A in heat temporal gauge A_s=0. In flat coordinates it reads ∂_sA_j=∑_ℓD_ℓF_{ℓj}, with the forward sign that decreases the Yang–Mills energy; a gauge-covariant version writes F_{sj}=D^ℓF_{ℓj}.

Built on: Covariant derivative; Curvature form; Yang–Mills energy.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [YangMillsConnectionsAndCaloricGauge §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge) (narrower).  
Status of the work: defined in YangMillsConnectionsAndCaloricGauge §9.1.  
Needed by 1 paper (not checked):

- [Sung-Jin Oh, Daniel Tataru, *The threshold conjecture for the energy critical hyperbolic Yang–Mills equation*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.1): as Yang–Mills heat flow (spatial connections on R⁴)

### Yang–Mills soliton

Also: Soliton.  
A Yang–Mills soliton on Minkowski spacetime is a solution obtained, up to gauge, by a Lorentz transformation of a nonflat finite-energy stationary spatial Yang–Mills connection. Before boosting, the spatial connection is independent of time and the temporal component is set to zero.

Built on: Gauge equivalence; Lorentz boost; Yang–Mills connection; Yang–Mills energy.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: partial differential equations: nonlocal operators with jump kernels, elliptic homogenization, the hyperbolic Yang–Mills equation and soliton resolution for critical waves.  
Needed by 1 paper (not checked):

- [Sung-Jin Oh, Daniel Tataru, *The threshold conjecture for the energy critical hyperbolic Yang–Mills equation*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.1): as Soliton (boosted harmonic connections on R⁴)

### Yudovich solution

Also: Bounded-vorticity weak solution; Yudovich weak solution.  
For the two-dimensional incompressible Euler equation in vorticity form on a domain or the plane, a Yudovich solution with initial vorticity ω₀∈L¹∩L^∞ is ω∈L^∞_loc([0,∞);L¹∩L^∞) such that ∫_0^∞∫_Ωω(∂_tφ+u·∇φ)dxdt+∫_Ωω₀φ(0)dx=0 for all smooth test functions φ compactly supported in [0,∞)×Ω̄, where u is the Biot–Savart velocity of ω satisfying the no-penetration condition. Yudovich's theorem gives global existence and uniqueness in this class.

Built on: Incompressible Euler equation; Stream function; No-penetration boundary condition.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IncompressibleFluids §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids) (narrower); [IncompressibleFluids §6.5 Two-dimensional global theory (E24)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids) (narrower).  
Status of the work: in the new roadmap FluidInterfacesAndBoundaryLayersDictionary ([pull request #6530](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6530), open).  
Needed by 1 paper (not checked):

- [Andrej Zlatoš, *Maximal double-exponential growth for the Euler equation on the half-plane*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01374-5): as Yudovich solution (planar domains with Dirichlet stream function; W^{1,∞} data in the theorems)

### Zolotarev distance

Also: Zolotarev ideal metric; ζ_s metric; Zolotarev metric of order two; Hessian-constrained dual value.  
For s=m+α with integer m≥0 and α∈(0,1], the Zolotarev distance between Borel probability measures μ,ν on R^d is ζ_s(μ,ν)=sup{∫u dν−∫u dμ : u∈C^m(R^d), ‖D^mu(x)−D^mu(y)‖≤|x−y|^α for all x,y}, the class being symmetric under u↦−u. It is finite when μ,ν have finite moments of order s and equal moments of orders 1,…,m (for s=2: equal barycentres and finite second moments); the same formula ζ_s(f)=sup∫u df defines it on signed measures f of finite s-th moment that annihilate polynomials of degree ≤m.

Built on: Hölder space; Barycentre of a probability measure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for OptimalTransport, after §3.8.  
Needed by 1 paper (not checked):

- [Karol Bołbotowski, Guy Bouchitté, *KANTOROVICH–RUBINSTEIN DUALITY THEORY FOR THE HESSIAN*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0065): as Second-order Zolotarev distance (s=2 on R^d: sup over C^{1,1} functions with Lip(∇u)≤1, equal barycentres, finite second moments; extended to balanced signed measures)

### μ-index of a conformal net

Also: Mu-index; Two-interval subfactor index.  
For a conformal net A and E=I₁∪I₂ the union of two intervals with disjoint closures, E′ the interior of its complement, the μ-index is the Jones–Kosaki index of the two-interval inclusion A(E)⊂A(E′)′, where A(E)=A(I₁)∨A(I₂); for split, strongly additive nets it does not depend on E.

Built on: Conformal net; Jones index.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Mu-index of a conformal net (general)
