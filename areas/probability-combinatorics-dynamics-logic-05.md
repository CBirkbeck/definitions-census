# Probability, combinatorics, dynamics & logic: definitions 401 to 500 of 1232

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Conformal density

Also: Γ-invariant conformal density of dimension s; Patterson–Sullivan density; Patterson–Sullivan measure; conformal measure on the boundary.  
For a discrete group Γ of isometries of a CAT(−1) space X and s≥0, a Γ-invariant conformal density of dimension s is a family (ν_x)_{x∈X} of finite Borel measures on ∂X with γ_*ν_x=ν_{γx} for γ∈Γ and dν_y/dν_x(ξ)=e^{s·β_ξ(x,y)}. A Patterson–Sullivan density is one of dimension δ_Γ, obtained as a weak limit of normalised orbit sums Σ_γ e^{−s d(x,γo)}δ_{γo} as s↓δ_Γ; it is supported on Λ_Γ.

Built on: Busemann function; Critical exponent of a discrete group; Limit set of a discrete group of isometries; Gromov hyperbolic space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Osama Khalil, *Exponential mixing via additive combinatorics*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1076): as Conformal density (rank one symmetric spaces; Patterson–Sullivan density of dimension δ_Γ)

### Conformal gauge

Also: quasisymmetric gauge; Ahlfors-regular conformal gauge; quasi-conformal metric (on J_G).  
The conformal gauge of a metric space (X,d) is the set of metrics d′ on X that are quasisymmetric to d, i.e. for which the identity (X,d)→(X,d′) is quasisymmetric. Its Ahlfors-regular part consists of the Ahlfors-regular d′ in it. On the boundary of a hyperbolic space, or on the limit space J_G, one takes the gauge of a visual metric; it does not depend on which visual metric is chosen.

Built on: Quasisymmetric map; Visual metric; Ahlfors-regular metric space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quasiconformal geometry of metric spaces: quasisymmetric invariants, conformal dimension and uniform domains.  
Needed by 1 paper (not checked):

- [Nicolás Matte Bon, Volodymyr Nekrashevych, Tianyi Zheng, *Liouville property for groups and conformal dimension*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01360-x): as Conformal gauge (gauge of a visual metric on the limit space J_G)

### Conformal radius

Also: CR(z,D).  
For a simply connected domain D⊊ℂ and z∈D, the conformal radius is CR(z,D)=|φ′(0)| for a conformal map φ from the unit disk onto D with φ(0)=z; equivalently 1/|f′(z)| for the Riemann map f:D→𝔻 with f(z)=0. It does not depend on the choice of map. By the Schwarz lemma and the Koebe 1/4 theorem, dist(z,∂D)≤CR(z,D)≤4dist(z,∂D).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalArithmeticCompletion §6.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (same); [ConformalMappingPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConformalMappingPartII) (wider).  
Needed by 1 paper (not checked):

- [Konstantinos Kavvadias, Jason Miller, Lukas Schoug, *Conformal removability of non-simple Schramm-Loewner evolutions*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01427-3): as Conformal radius (general)

### Conformal weight

Also: Conformal dimension; Holomorphic weight.  
In a two-dimensional conformal field theory the conformal weight of a primary field, or of a highest-weight vector of a Virasoro representation, is its L₀-eigenvalue h, with an antiholomorphic weight h̄ for L̄₀ and scaling dimension h + h̄. In Liouville theory the vertex operator V_α has h = h̄ = Δ_α = (α/2)(Q − α/2) for α ∈ ℂ; on the spectrum line α = Q + iP this equals (Q² + P²)/4.

Built on: Background charge; Highest-weight vector.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [VertexOperatorAlgebrasAndTensorCategories §Layer 1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VertexOperatorAlgebrasAndTensorCategories) (narrower).  
Status of the work: planned for a new roadmap: probabilistic Liouville conformal field theory and its conformal bootstrap.  
Needed by 1 paper (not checked):

- [Colin Guillarmou, Antti Kupiainen, Rémi Rhodes, Vincent Vargas, *Conformal bootstrap in Liouville theory*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a2): as Conformal weight (Liouville weights Δ_α=(α/2)(Q−α/2), equal holomorphic and antiholomorphic weights)

### Conformal welding

Also: Welding homeomorphism; Welding map; Conformal sewing.  
For an oriented Jordan curve J ⊆ ℂ̂ with complementary domains Ω₀, Ω_∞, let f₀: 𝔻 → Ω₀ and f_∞: ℂ̂ ∖ cl 𝔻 → Ω_∞ be Riemann maps, extended homeomorphically to the closures (Carathéodory). The welding homeomorphism of J is ω = f_∞⁻¹ ∘ f₀ restricted to S¹, an element of Homeo⁺(S¹) determined up to pre- and post-composition with Möbius automorphisms of the disc; a circle homeomorphism is a welding map if it arises in this way.

Built on: Riemann map; Riemann sphere; Orientation-preserving circle homeomorphism; Möbius transformation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: the universal Teichmüller space, the Weil–Petersson class and the universal Liouville action.  
Needed by 1 paper (not checked):

- [Curtis T. McMullen, *The question mark function, welding, and complex dynamics*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01405-9): as Conformal welding (general; welding curve W(φ) when unique up to Möbius maps)

### Conic

Also: Non-degenerate conic; Regular conic; Projective conic; Punctured conic.  
A non-degenerate conic in the projective plane over a field k is the zero set of a non-degenerate quadratic form ⟨Bx, x⟩ on k³ (B symmetric and invertible); over ℝ it is assumed non-empty, and in an affine chart it is an ellipse, a parabola or a hyperbola. A punctured conic is a conic with finitely many points removed.

Built on: Plane algebraic curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LefschetzPencilsAndVanishingCycles §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles) (wider); [LefschetzPencilsAndVanishingCycles §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles) (wider).  
Needed by 1 paper (not checked):

- [Alexey Glutsyuk, *On rationally integrable planar dual and projective billiards*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01422-8): as Conic (real and complex projective plane)

### Continuous Anderson Hamiltonian

Also: white-noise Schrödinger operator; one-dimensional Anderson Hamiltonian; random Schrödinger operator with white-noise potential; H_L.  
For L>0 and standard white noise ξ=B′ on ℝ, the continuous Anderson Hamiltonian on I=(−L/2,L/2) is the self-adjoint Dirichlet realisation of −d²/dx²+ξ. It is defined almost surely from the closed, lower-bounded quadratic form q(u,v)=∫_I u′v′−∫_I B(uv)′ on H¹₀(I), whose domain is the set of u∈H¹₀ with q(u,·)=⟨f,·⟩ for some f∈L², with H_Lu=f. Its resolvent is compact, so its spectrum is a sequence of eigenvalues; variants use other boundary conditions, a noise strength σ, or the whole line.

Built on: Gaussian white noise; Brownian motion.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for UnboundedOperators, after §4.8.  
Needed by 1 paper (not checked):

- [Laure Dumaz, Cyril Labbé, *Localization crossover for the continuous Anderson Hamiltonian in 1-d*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01225-1): as Continuous Anderson Hamiltonian (Dirichlet realisation on (−L/2,L/2), noise strength one)

### Continuous invariant splitting

Also: Invariant splitting; Df-invariant splitting.  
For a C¹ flow (f_t) or diffeomorphism and a compact invariant set Λ, a continuous invariant splitting is a decomposition T_ΛM = E ⊕ F into continuous subbundles of constant dimensions with Df_t(E_x) = E_{f_t x} and Df_t(F_x) = F_{f_t x} for all x ∈ Λ and all t.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HyperbolicDynamicsAndThermodynamicFormalism §7.5 Continuity of the splitting](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism); [HyperbolicDynamicsAndThermodynamicFormalism §7.2 Hyperbolic sets of flows and Anosov flows](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism).  
Status of the work: being added to HyperbolicDynamicsAndThermodynamicFormalism (§7.8) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 1 paper (not checked):

- [Maria Jose Pacifico, Fan Yang, Jiagang Yang, *Equilibrium states for the classical Lorenz attractor and sectional-hyperbolic attractors in higher dimensions*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0067): as Continuous invariant splitting (flows on a compact invariant set)

### Continuum directed random polymer

Also: CDRP; Point-to-point continuum directed polymer.  
For space-time points (x,s) and (y,t) with s < t, the point-to-point continuum directed random polymer is the random probability measure on continuous paths b: [s,t] → ℝ with b(s) = x and b(t) = y. Its finite-dimensional distributions at times s < t₁ < ⋯ < t_k < t have density ∏_i z(x_{i−1},t_{i−1}; x_i,t_i)/z(x,s; y,t), z being the four-parameter stochastic heat equation solution driven by one white noise (Alberts–Khanin–Quastel). Formally it is Brownian bridge measure reweighted by the Wick exponential of ∫ ξ(r,b_r) dr.

Built on: Mild solution of the stochastic heat equation; Brownian bridge; Gaussian multiplicative chaos.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap KPZUniversalityClassDictionary ([pull request #6444](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6444), open).  
Needed by 1 paper (not checked):

- [Jeremy Quastel, Alejandro Ramírez, Bálint Virág, *KPZ fluctuations in the planar stochastic heat equation*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0058): as Continuum directed random polymer (obtained as the normalised Gaussian multiplicative chaos of the randomized shift m_j = ∫ e_j(b(s),s) ds over a 1D Brownian bridge)

### Contracting self-similar group

Also: contracting group; nucleus.  
A self-similar group (G,B) is contracting if, for a basis X, there is a finite set N⊆G such that every g∈G has some n with g|_v∈N for all words v∈X* of length at least n. The smallest such set is the nucleus. Being contracting does not depend on the basis; the nucleus does.

Built on: Self-similar group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: infinite groups: self-similar groups and their limit spaces, Röver–Nekrashevych groups, Jónsson and Shelah groups, and endorigid torsion-free abelian groups.  
Needed by 1 paper (not checked):

- [Nicolás Matte Bon, Volodymyr Nekrashevych, Tianyi Zheng, *Liouville property for groups and conformal dimension*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01360-x): as Contracting self-similar group (general)

### Convex core

Also: convex hull of the limit set; Nielsen region; Hull(Λ_Γ); convex core of H/Γ.  
For a discrete group Γ of isometries of a rank one symmetric space (or a CAT(−1) space) H whose limit set has at least two points, Hull(Λ_Γ) is the smallest closed convex subset of H containing every geodesic with both endpoints in Λ_Γ; it is Γ-invariant, and its image Hull(Λ_Γ)/Γ in H/Γ is the convex core.

Built on: Limit set of a discrete group of isometries; Rank one symmetric space of noncompact type.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FuchsianOrbifoldsPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII) (narrower).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Osama Khalil, *Exponential mixing via additive combinatorics*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1076): as Convex core (discrete subgroups of Isom(H^d_K))

### Convex triangulation of the sphere

Also: Nonnegatively curved triangulation; Triangulation of S² with valences ≤ 6; Curvature profile.  
A triangulation of S² (a map on the sphere all of whose faces are triangles) is convex, or nonnegatively curved, if every vertex has valence at most 6, i.e. combinatorial curvature 6 − valence ≥ 0. The curvatures sum to 12, and the curvature profile is the multiset of nonzero curvatures (Thurston).

Built on: Map on a surface; Combinatorial curvature of a vertex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PlanarMaps, after §1.5.  
Needed by 1 paper (not checked):

- [Philip Engel, Peter Smillie, Jan Goedgebeur, *Exact enumeration of fullerenes*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0037): as Convex triangulation of the sphere (with curvature profile; duals of fullerenes have twelve vertices of curvature 1)

### Coordinate Laplacian

Also: Generalized Laplacian; L_i = Id − E_i; L_S.  
On a product probability space, E_i averages a function over the i-th coordinate with the others fixed, the i-th coordinate Laplacian is L_i = Id − E_i, and L_S = ∏_{i∈S} L_i for S ⊆ [n] (L_∅ = Id). The L_i are commuting orthogonal projections with L_S f = Σ_{J ⊇ S} f^{=J} in the Efron–Stein decomposition, and ⟨f, L_i f⟩ = E[Var_{x_i} f] is the normalized influence of coordinate i.

Built on: Efron–Stein decomposition.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BooleanFunctionAnalysis §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BooleanFunctionAnalysis) (narrower).  
Status of the work: planned for BooleanFunctionAnalysis, after §6.3.  
Needed by 1 paper (not checked):

- [Peter Keevash, Noam Lifshitz, Eoin Long, Dor Minzer, *Hypercontractivity for global functions and sharp thresholds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1027): as Generalized Laplacian (product spaces; L_S as products of the L_i)

### Correlation function of a point process

Also: factorial moment density; joint intensity; m-point correlation function; ρ_m.  
For a simple point process Ξ on a space E with reference measure ν, the m-point correlation function (joint intensity) is a function ρ_m on E^m with E[∑h(p₁,…,p_m)]=∫_{E^m}hρ_m dν^m for all nonnegative measurable h, the sum running over m-tuples of distinct points of Ξ. That is, ρ_m is the density of the m-th factorial moment measure with respect to ν^m, when it exists. Examples of ν are Lebesgue measure, counting measure, and their products.

Built on: Point process.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpatialPointProcessFoundations §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpatialPointProcessFoundations) (wider); [RandomMatrices §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices) (narrower).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, Jiaoyang Huang, *Strong characterization for the Airy line ensemble*, Inventiones mathematicae 243 (2026), no. 2](https://doi.org/10.1007/s00222-025-01381-6): as Correlation function (finite time slices: counting measure in time × Lebesgue measure in space)

### Correlation matrix

Also: Correlation coefficient matrix; Normalized covariance matrix; Cor(ν).  
For a random vector X ∈ ℝⁿ with finite second moments and covariance matrix C, the correlation matrix is D^{−1/2} C D^{−1/2} with D = diag(C), i.e. its (i,j) entry is the Pearson correlation C_ij/√(C_ii C_jj). Coordinates with zero variance need a convention, such as deleting them or assigning zero rows and columns.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GaussianTailsAndOrthantProbabilities §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaussianTailsAndOrthantProbabilities) (narrower); [MathematicalStatisticsNonparametric §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalStatisticsNonparametric) (narrower).  
Status of the work: planned for StandardDistributions, after §14.1.  
Needed by 1 paper (not checked):

- [Yuansi Chen, Ronen Eldan, *Localization schemes: A framework for proving mixing bounds for Markov chains*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0063): as Correlation matrix (covariance of a law on the cube; deterministic coordinates deleted or zeroed)

### Cosystole

Also: Cohomological systole; Syst^k(X); Cosystolic norm.  
For a finite simplicial complex X with a norm on its cochains (e.g. the weighted Hamming norm over 𝔽₂), the k-th cosystole is Syst^k(X) = min{‖z‖ : z ∈ Z^k ∖ B^k}, the least norm of a cocycle that is not a coboundary, with Syst^k(X) = +∞ when H^k(X) = 0. It is the cohomological analogue of a systole and the minimum distance of the code Z^k relative to B^k.

Built on: Simplicial cochain complex; Weighted Hamming norm of a cochain.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorics: high-dimensional expanders, Zarankiewicz numbers and Sidorenko hypergraphs, and sequencings, Latin transversals and zero-sum partitions.  
Needed by 1 paper (not checked):

- [Shai Evra, Tali Kaufman, *Bounded degree cosystolic expanders of every dimension*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1019): as Cosystole (𝔽₂ cochains with the weighted Hamming norm; +∞ for vanishing cohomology)

### Cosystolic expander

Also: Cosystolic expansion; (ε, μ)-cosystolic expander.  
A finite pure d-dimensional simplicial complex X is an (ε, μ)-cosystolic expander (over 𝔽₂, weighted Hamming norm) if for every 0 ≤ k < d, ‖δf‖ ≥ ε·‖f + Z^k‖ for all f ∈ C^k ∖ Z^k and the cosystole satisfies Syst^k(X) ≥ μ. It weakens coboundary expansion by allowing nontrivial cohomology provided its classes have large norm; for a family ε, μ > 0 are uniform over the members.

Built on: Weighted Hamming norm of a cochain; Cosystole; Simplicial cochain complex; Coboundary expander.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CoboundaryExpansion §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CoboundaryExpansion); [CoboundaryExpansion §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CoboundaryExpansion).  
Status of the work: planned for a new roadmap: combinatorics: high-dimensional expanders, Zarankiewicz numbers and Sidorenko hypergraphs, and sequencings, Latin transversals and zero-sum partitions.  
Needed by 1 paper (not checked):

- [Shai Evra, Tali Kaufman, *Bounded degree cosystolic expanders of every dimension*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1019): as Cosystolic expander (both conditions in every degree 0 ≤ k < dim X, constants uniform across degrees and members)

### Coulomb energy with neutralizing background

Also: Jellium energy; Logarithmic interaction energy; Coulomb energy of a point configuration.  
For distinct points x₁,…,x_N in ℝ^d, a Coulomb kernel g and a background measure m of total mass N, the energy is F_N = ½∬_{x≠y} g(x − y) d(X − m)(x) d(X − m)(y) with X = Σ_i δ_{x_i}, that is Σ_{i<j} g(x_i − x_j) − Σ_i ∫ g(x_i − y) dm(y) + ½∬ g(x − y) dm(x) dm(y), the point self-interactions being removed; it is +∞ at a collision. It is the Hamiltonian of the one-component plasma.

Built on: Coulomb kernel; Point configuration.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [ArithmeticDynamics §2.5 Local mutual energy and test functions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Status of the work: defined in ArithmeticDynamics §2.5.  
Needed by 1 paper (not checked):

- [Thomas Leblé, *The two-dimensional one-component plasma is hyperuniform*, Duke Mathematical Journal 175 (2026), no. 5](https://doi.org/10.1215/00127094-2025-0036): as Logarithmic interaction energy (d = 2, g = −log|·|, uniform unit-density background on the disk Σ_N)

### Countable-state Markov shift

Also: Countable state Markov shift; Topological Markov shift.  
For a countable directed graph G, the two-sided Markov shift is the space Σ(G) of sequences (xᵢ)_(i∈ℤ) with an edge xᵢ→x_(i+1) for every i, together with the left shift σ(x)ᵢ=x_(i+1). Give the vertex alphabet the discrete topology and Σ(G) the induced product topology, metrized for unequal sequences by exp(−min{|i|:xᵢ≠yᵢ}) and by zero on the diagonal.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ClassicalErgodicTheory §Subshifts of finite type.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Status of the work: planned for ClassicalErgodicTheory, after §8.4.  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Countable state Markov shift (countable or finite graph with no vertex lacking an incoming or outgoing edge)

### Crisanti–Sommers functional

Also: Spherical Parisi functional; Parisi functional (spherical).  
For a mixture ξ, β > 0 and the distribution function x of a probability measure on [0,1] with x(q̂) = 1 for some q̂ < 1, P_β(x) = ½[β² ∫₀¹ x(q) ξ′(q) dq + ∫₀^{q̂} dq / ∫_q¹ x(s) ds + log(1 − q̂)], independent of the choice of q̂. For spherical mixed p-spin models without external field the limiting free energy equals inf_x P_β(x) (Talagrand, Chen).

Built on: Mixture of a mixed p-spin model.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: statistical mechanics of disordered systems: quenched free energies, spin glasses and directed polymers.  
Needed by 1 paper (not checked):

- [Eliran Subag, *Free energy landscapes in spherical spin glasses*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0033): as Parisi functional (admissible right-continuous nondecreasing x reaching 1 before the endpoint)

### Critical exponent of a discrete group

Also: critical exponent; Poincaré exponent; exponent of convergence of the Poincaré series; δ_Γ.  
For a discrete group Γ of isometries of a metric space X (e.g. a rank one symmetric space) and o∈X, the Poincaré series is P_Γ(s,o)=Σ_{γ∈Γ}e^{−s d(o,γo)}, and the critical exponent δ_Γ is the infimum of the s≥0 for which it converges, equivalently limsup_{R→∞}(1/R)log #{γ: d(o,γo)≤R}; it does not depend on o.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GraphsOfSpaces §References](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphsOfSpaces).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Osama Khalil, *Exponential mixing via additive combinatorics*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1076): as Critical exponent (discrete subgroups of Isom(H^d_K) and their parabolic stabilisers)

### Critical probability of percolation

Also: percolation threshold; critical parameter; p_c(G).  
For Bernoulli bond percolation on a countable connected graph G, p_c(G)=sup{p∈[0,1]: P_p(an infinite cluster exists)=0}. By monotone coupling and Kolmogorov’s 0–1 law there is almost surely no infinite cluster for p<p_c and almost surely one for p>p_c, and p_c=inf{p: P_p(|C(o)|=∞)>0} for any vertex o. Site percolation has its own threshold.

Built on: Bernoulli bond percolation; Percolation cluster.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BernoulliPercolation §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BernoulliPercolation) (narrower).  
Status of the work: planned for BernoulliPercolation, after §4.2.  
Needed by 1 paper (not checked):

- [Daniel Contreras, Sébastien Martineau, Vincent Tassion, *Supercritical percolation on graphs of polynomial growth*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0032): as Critical probability of percolation (bond percolation on transitive graphs of polynomial growth)

### Cross-section of a flow

Also: measurable cross-section; Ambrose–Kakutani cross-section; section transformation; special flow representation.  
A measurable cross-section of a measure-preserving flow (S_t) on (Ω,μ) is a measurable set C meeting almost every orbit in a set of times {t: S_tω∈C} that is discrete and unbounded in both directions. The cross-section map is the first-return map to C, preserving an induced measure, and the flow is isomorphic to the special flow built over it under the return-time function; every aperiodic measure-preserving flow has a cross-section (Ambrose–Kakutani).

Built on: Measure-preserving action; First return map.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ClassicalErgodicTheory §3.3 Suspension flows](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory).  
Status of the work: planned for ClassicalErgodicTheory, after §3.3.  
Needed by 1 paper (not checked):

- [Marlies Gerber, Philipp Kunde, *Non-classifiability of ergodic flows up to time change*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01312-x): as Cross-section of a flow (general)

### Crossing symmetry

Also: Crossing relation; Associativity of the operator product expansion.  
A four-point function of a two-dimensional CFT is crossing symmetric if its s-channel conformal-block decomposition, around z = 0, and its t-channel decomposition, around z = 1 with the external points 1 and 3 exchanged, agree. For the Liouville bootstrap function this reads B_{α₁,α₂,α₃,α₄}(z) = B_{α₃,α₂,α₁,α₄}(1 − z) for 0 < z < 1, with the external weights in the blocks permuted accordingly.

Built on: Conformal bootstrap formula.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: probabilistic Liouville conformal field theory and its conformal bootstrap.  
Needed by 1 paper (not checked):

- [Colin Guillarmou, Antti Kupiainen, Rémi Rhodes, Vincent Vargas, *Conformal bootstrap in Liouville theory*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a2): as Crossing symmetry (Liouville bootstrap four-point function, real 0<z<1)

### Crystal basis

Also: local crystal basis; crystal base; (L,B).  
Let M be an integrable U_q(𝔤)-module and A₀⊆ℚ(q) the rational functions regular at q=0. A crystal basis of M is a pair (L,B): L is a free A₀-lattice spanning M over ℚ(q), the sum of its weight components and stable under Kashiwara's operators ẽ_i, f̃_i (defined on i-strings by f̃_i(F_i^{(n)}u)=F_i^{(n+1)}u for u∈ker E_i), and B is a ℚ-basis of L/qL of weight vectors with ẽ_iB, f̃_iB⊆B⊔{0} and f̃_ib=b′ iff ẽ_ib′=b. For V(Λ) one exists and is unique up to isomorphism (Kashiwara), and B is then a seminormal crystal.

Built on: Integrable highest weight module; Seminormal crystal.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [KacMoodyPartII §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoodyPartII) (same).  
Needed by 1 paper (not checked):

- [Jonah Blasiak, Jennifer Morse, Anna Pun, *Demazure crystals and the Schur positivity of Catalan functions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01237-5): as Crystal basis (V(Λ) in affine type A)

### Crystal character

Also: character of a crystal; char(S).  
The character of a finite subset S of a crystal with weight lattice P is char(S)=∑_{b∈S}e^{wt(b)} in the group ring ℤ[P]; for the crystal of an integrable module it is the character of the module. Specialisations of e^λ to monomials transport characters to polynomial or Laurent rings.

Built on: Seminormal crystal.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchubertGeometry §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchubertGeometry); [KacMoody §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody).  
Status of the work: planned for KacMoodyPartII, after §0.3.  
Needed by 1 paper (not checked):

- [Jonah Blasiak, Jennifer Morse, Anna Pun, *Demazure crystals and the Schur positivity of Catalan functions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01237-5): as Crystal character (finite subsets of affine type A crystals, with the paper's specialisation ζ and its inverse char_{x;μ})

### Current

Also: de Rham current; Current of bidegree (p,q).  
A current on a smooth manifold X is a continuous linear functional on the space of compactly supported smooth differential forms of a fixed degree, with the inductive-limit topology of uniform convergence of all derivatives on fixed compact sets; currents of degree p act on test forms of complementary degree. On a complex manifold of dimension k a current of bidegree (p,q) acts on test forms of bidegree (k−p, k−q). Currents converge weakly when all pairings converge, and d, ∂, ∂̄ act on currents by duality, extending their action on forms.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [GeometricCurrents §G1. Test forms, currents and mass](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (narrower); [ComplexComparisonPartII §C5.4 Integration over analytic cycles and the Chern normalisation (CurrentCalculus)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII).  
Status of the work: defined in ComplexComparisonPartII §C5.4.  
Needed by 1 paper (checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Current (complex manifolds, bidegree convention, weak convergence)

### Cut point of a curve

Also: cut time; cut point; cut-point set.  
For a curve η:[0,∞)→ℂ, a point η(t) with t>0 is a cut point if η((0,t)) and η((t,∞)) are disjoint (some authors use η([0,t))); the cut-point set is the set of cut points. For chordal SLE_κ′ with κ′∈(4,8), the cut points are the intersection of the left and right outer boundaries, a nonempty proper subset of the range of Hausdorff dimension 3−3κ′/8.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: probabilistic Liouville conformal field theory and its conformal bootstrap.  
Needed by 1 paper (not checked):

- [Konstantinos Kavvadias, Jason Miller, Lukas Schoug, *Conformal removability of non-simple Schramm-Loewner evolutions*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01427-3): as Cut point of a curve (chordal SLE_κ′, κ′∈(4,8))

### Cutoff phenomenon

Also: Cutoff; Cutoff window; Mixing window w_mix(ε); Abrupt convergence to equilibrium.  
A sequence of Markov chains or processes, indexed by n, exhibits (total-variation) cutoff if t_mix^{(n)}(1 − ε)/t_mix^{(n)}(ε) → 1 for every ε ∈ (0, 1). The mixing window is w_mix(ε) = t_mix(ε) − t_mix(1 − ε) for ε ∈ (0, 1/2), and the sequence has a cutoff window w_n if w_n = o(t_mix^{(n)}) and w_mix^{(n)}(ε) = O(w_n) for each such ε.

Built on: Mixing time.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RandomWalksOnFiniteGroups §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomWalksOnFiniteGroups); [RandomWalksOnFiniteGroups §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomWalksOnFiniteGroups); [MarkovChainMixing §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovChainMixing).  
Status of the work: planned for MarkovChainMixing, after §2.4.  
Needed by 1 paper (not checked):

- [Justin Salez, *Cutoff for non-negatively curved diffusions*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01431-7): as Cutoff phenomenon (continuous-time diffusions, total variation); Mixing window (the mixing window w_mix(ε) = t_mix(ε) − t_mix(1 − ε))

### Cutset separating a vertex from infinity

Also: Cutset from a vertex to infinity; Minimal cutset; Edge cutset; Peierls contour.  
In an infinite connected locally finite graph G = (V,E), a set F ⊆ E of edges is a cutset separating a vertex v from infinity if the connected component of v in (V, E ∖ F) is finite, equivalently if every infinite self-avoiding path from v uses an edge of F. It is minimal if no proper subset is such a cutset; a minimal cutset is the edge boundary of the finite component of v that it cuts off.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BernoulliPercolation §6.1 The closed dual graph and surrounding cycles](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BernoulliPercolation) (narrower).  
Status of the work: planned for BernoulliPercolation, after §6.2.  
Needed by 1 paper (not checked):

- [Philip Easo, Franco Severo, Vincent Tassion, *Counting minimal cutsets and $p_c<1$*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10011): as Cutset from a vertex to infinity (general; F need not be finite, only finite ones are counted); Minimal cutset (inclusion-minimal cutsets with exactly n edges, Q_n(v))

### Cylindrical cell decomposition

Also: cylindrical decomposition; cell decomposition; cylindrical algebraic decomposition (semialgebraic case).  
A cell decomposition of Rⁿ is a finite partition into cells such that, for n≥1, the projections of its cells to Rⁿ⁻¹ form a cell decomposition of Rⁿ⁻¹, and over each base cell the cells are graphs f₁<…<f_m together with the bands between consecutive ones. It is compatible with X₁,…,X_k if each X_i is a union of cells; the cell decomposition theorem provides one for any finitely many definable sets.

Built on: Definable cell.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraVarieties §3.4c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same).  
Needed by 1 paper (not checked):

- [Gal Binyamini, Dmitry Novikov, Benny Zak, *Wilkie’s conjecture for Pfaffian structures*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.5): as Cylindrical cell decomposition (with compatibility with finitely many definable sets)

### Cylindrical functional

Also: smooth cylindrical random variable; cylindrical function; cylinder functional.  
For a random element ξ of a space of distributions (more generally of a locally convex space, with a dual pairing), a smooth cylindrical functional is F(ξ)=f(⟨ξ,ζ₁⟩,…,⟨ξ,ζ_N⟩) with finitely many test functions ζ_j and f∈C^∞(ℝ^N), often with polynomial growth or bounded derivatives. Such functionals form the core on which Malliavin-type derivatives are first defined.

Built on: Tempered distribution.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [WienerChaosAndMalliavinCalculus §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WienerChaosAndMalliavinCalculus) (narrower).  
Status of the work: planned for WienerChaosAndMalliavinCalculus, after §5.1.  
Needed by 1 paper (not checked):

- [Pablo Linares, Felix Otto, Markus Tempelmayr, Pavlos Tsatsoulis, *A diagram-free approach to the stochastic estimates in regularity structures*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01275-z): as Cylindrical functional (Schwartz test functions; noise law on tempered distributions on ℝ²; integrability w.r.t. the noise law)

### Cʳ action of a Lie group on a manifold

Also: Smooth action; Differentiable action; C^r action; Act^r(A, X).  
A Cʳ action (r ≥ 1 or r = ∞) of a Lie group A on a manifold X is a group action A × X → X that is a Cʳ map, so each element acts by a Cʳ diffeomorphism; Act^r(A, X) denotes the set of such actions. For discrete A this is a homomorphism into the Cʳ diffeomorphism group, and for A = ℝ^d on a compact manifold a C^∞ action is the same as a d-tuple of commuting C^∞ vector fields, its generators along a basis of Lie(A).

Built on: Diffeomorphism; Infinitesimal action of a Lie algebra.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HamiltonianReduction §R1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction); [ConvexityToric §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ConvexityToric).  
Status of the work: planned for DifferentialGeometry, after §3.5.  
Needed by 1 paper (not checked):

- [Zhenqi Wang, *Local rigidity of weak or no hyperbolicity algebraic actions*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1058): as Smooth action of a Lie group on a manifold (actions of abelian Lie groups A on compact manifolds, ℝ^d-actions via commuting generating vector fields)

### Cʳ fibre bundle

Also: Differentiable fiber bundle; Smooth fibre bundle; C^{1,θ} fibre bundle.  
A Cʳ fibre bundle with fibre F is a Cʳ surjection π: X → Y between manifolds such that every point of Y has a neighbourhood U and a Cʳ diffeomorphism π^{−1}(U) → U × F commuting with the projections to U. Here r may be an integer, ∞, or a Hölder class such as (1, θ), the transition maps and their inverses then being of that class.

Built on: Diffeomorphism; Cʳ differentiability class.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SmoothBundlesConnections §B1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections); [SurfaceBundlesAndMappingClassGroupsOfSpheres §Layer 5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceBundlesAndMappingClassGroupsOfSpheres); [LocalVariationalFieldTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalVariationalFieldTheory).  
Status of the work: planned for SmoothBundlesConnections, after Conventions.  
Needed by 1 paper (not checked):

- [Ralf Spatzier, Kurt Vinhage, *Cartan actions of higher rank abelian groups and their classification*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1033): as Differentiable fiber bundle (r = ∞ or C^{1,θ}; base possibly a closed submanifold of a product)

### dd^c operator

Also: d^c operator; Complex differential operator; Twisted exterior derivative.  
On a complex manifold the exterior derivative splits as d = ∂ + ∂̄, and the real operator d^c is (i/2π)(∂̄ − ∂), so that dd^c = (i/π)∂∂̄ and dd^c log|z| = δ₀ in ℂ. Both act on currents by duality.

Built on: Current.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [ComplexKahlerGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (same); [Polylogarithms §5.2 Analytic cycles, resolutions and Poincaré–Lelong](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Polylogarithms).  
Status of the work: defined in ComplexKahlerGeometry (Conventions).  
Needed by 1 paper (not checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Complex differential operator (dd^c = (i/π)∂∂̄, d^c = (i/2π)(∂̄ − ∂))

### Decidable decision problem

Also: Decidable problem; Undecidable problem; Computable predicate; Recursive unsolvability.  
A decision problem is a predicate on a set of instances encoded by natural numbers or finite strings; it is decidable if its characteristic function is computable, i.e. some Turing machine (equivalently a total recursive function) halts on every instance and outputs whether the predicate holds, and undecidable otherwise. For structured instances, such as finite matroids or finite sets of CI statements, the notion presupposes a fixed effective encoding.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComputabilityTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComputabilityTheory) (wider).  
Needed by 1 paper (not checked):

- [Lukas Kühne, Geva Yashfe, *On entropic and almost multilinear representability of matroids*, Duke Mathematical Journal 175 (2026), no. 8](https://doi.org/10.1215/00127094-2025-0047): as Algorithmic undecidability of a decision problem (instances: finite matroids with integer rank tables, finite sets of CI statements, access structures, and an effectively given field)

### Decorated permutation

Also: permutation with coloured fixed points.  
A decorated permutation of [n] is a permutation π of [n] together with a colouring of each fixed point by one of two colours (black/white, or loop/coloop). Its anti-excedances are the m with π⁻¹(m)>m together with the fixed points of one specified colour; decorated permutations with k anti-excedances index the positroid cells of Gr^{≥0}_{k,n}.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: positroid combinatorics: plabic graphs, decorated and bounded affine permutations, pipe dreams.  
Needed by 1 paper (not checked):

- [Chaim Even-Zohar, Tsviqa Lakrec, Ran J. Tessler, *The amplituhedron BCFW triangulation*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-025-01316-1): as Decorated permutation (white fixed points counted as anti-excedances)

### Defectless valued field

Also: defectless valuation; defect of an extension; stable valued field.  
For a finite extension L/K of a henselian valued field the defect is d=[L:K]/(e·f), a power of the residue characteristic exponent (Ostrowski); K is defectless if d=1 for every finite extension, i.e. [L:K]=e(L/K)f(L/K). For non-henselian K one compares [L:K] with Σ e_i f_i over all extensions of the valuation.

Built on: Ramification index of an extension of valued fields; Residue degree of an extension of valued fields.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [DefectOfValuedFields §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DefectOfValuedFields) (same); [AdicCoefficientsAndComparisonsPartII §Stability.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisonsPartII) (narrower).  
Status of the work: defined in DefectOfValuedFields §2.1.  
Needed by 1 paper (not checked):

- [Franziska Jahnke, Konstantinos Kartas, *Beyond the Fontaine-Wintenberger theorem*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1056): as Defectless valued field (henselian valued fields)

### Definable cell

Also: cell (o-minimal).  
In an o-minimal expansion of an ordered field R, cells are defined inductively. In R they are points and open intervals; R⁰ has one cell, its point. Over a cell C⊆Rⁿ, the cells of Rⁿ⁺¹ are graphs of continuous definable functions f: C→R, and bands {(x,t): x∈C, f(x)<t<g(x)} with f<g continuous definable, where f may be −∞ and g may be +∞.

Built on: O-minimal structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraVarieties §3.4c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (wider).  
Needed by 1 paper (not checked):

- [Gal Binyamini, Dmitry Novikov, Benny Zak, *Wilkie’s conjecture for Pfaffian structures*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.5): as Definable cell (o-minimal expansions of the real field)

### Definable closure

Also: dcl.  
For a subset A of a structure M, dcl(A) is the set of elements b such that {b} = φ(M) for some formula φ(x) with parameters from A, i.e. b is the unique realization of an A-formula. It is contained in the model-theoretic algebraic closure acl(A).

Built on: Model-theoretic algebraic closure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SaturationAndQuantifierElimination, after §0.2.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Definable closure (general, parameters including the named base)

### Definable curve

Also: o-minimal curve; definable curve in an algebraic group; definable map.  
In a fixed o-minimal expansion of the real field, a definable curve in ℝⁿ is a map φ from an interval, e.g. [0,∞), to ℝⁿ with definable graph; into the real points of an affine variety (e.g. an algebraic group) it means that every regular function composed with φ is definable, equivalently the coordinates of one closed embedding are. Continuity is a separate requirement, automatic on a final segment by the monotonicity theorem.

Built on: O-minimal structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraVarieties §3.4b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (wider); [LogicAndDefinabilityInNumberTheory §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (wider).  
Needed by 1 paper (not checked):

- [Michael Bersudsky, Nimish A. Shah, Hao Xing, *Equidistribution of polynomially bounded o-minimal curves in homogeneous spaces*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0033): as Definable curve in an algebraic group (curves [0,∞)→A(ℝ) in a real algebraic group)

### Definable Cʳ parametrization

Also: Cʳ parametrization; Yomdin–Gromov parametrization.  
For a definable X⊆[0,1]ⁿ of dimension μ and r≥1, a Cʳ parametrization of X is a finite family of definable Cʳ maps φ_η: (0,1)^μ→X whose images cover X and with ‖φ_η‖_r≤1. The maps need not be injective or have smooth inverses. Effective variants also bound the number of maps and the complexity of their graphs.

Built on: Cʳ norm; Dimension of a definable set.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LogicAndDefinabilityInNumberTheory §6.14 Pila–Wilkie rational-point counting](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory); [AbelianSchemesAndArithmeticModuliPartII §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuliPartII).  
Status of the work: planned for AbelianSchemesAndArithmeticModuliPartII, after §B2.25.  
Needed by 1 paper (not checked):

- [Gal Binyamini, Dmitry Novikov, Benny Zak, *Wilkie’s conjecture for Pfaffian structures*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.5): as Definable C^r parametrization (images only required to form an ε-cover of X; complexity of each graph recorded)

### Definable power set

Also: Def(X); Set of first-order definable subsets.  
For a set X, Def(X) is the set of subsets of X definable over the structure (X, ∈) by a first-order formula of set theory with parameters from X. It is the successor step of the constructible hierarchy.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for Forcing, after Layer 4.  
Needed by 1 paper (not checked):

- [Márk Poór, Assaf Rinot, *A Shelah group in ZFC*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.5): as Definable power set (general)

### Definable type

Also: Definable complete type.  
A complete type p(x) over a set B is definable over A if for every formula φ(x;y) there is a formula dφ(y) with parameters from A such that for all tuples b from B, φ(x;b) ∈ p if and only if ⊨ dφ(b). The same scheme of definitions defines a canonical extension of p to every larger parameter set, and a global type definable over A is A-invariant.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: stable theories, forking, Morley rank, strongly minimal sets and stable groups.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Definable type (types over a model definable over A, with their canonical extensions)

### Degree of a circle map

Also: deg f; Topological degree of a circle map; Standard covering χ_d.  
For a continuous f: S¹ → S¹ (S¹ = ℝ/ℤ) with lift F: ℝ → ℝ, deg f = F(x + 1) − F(x), an integer independent of x and of the lift. The standard covering of degree d is χ_d(x) = dx mod 1.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DifferentialGeometry §10.3–10.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry) (narrower); [DifferentialGeometry §10.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry) (wider).  
Needed by 1 paper (not checked):

- [Curtis T. McMullen, *The question mark function, welding, and complex dynamics*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01405-9): as Degree of a circle map (general)

### Degree of a foliation of the projective plane

Also: Degree of a foliation.  
The degree d of a singular holomorphic foliation F of P² is the number of tangencies, counted with multiplicity, between F and a generic line; equivalently its tangent bundle is T_F ≅ O(1 − d). F is then induced by a homogeneous polynomial vector field of degree d on ℂ³, unique up to scaling and adding multiples g·R of the radial field R.

Built on: Singular holomorphic foliation; Foliation induced by a homogeneous polynomial vector field.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicFoliations, after §9.6.  
Needed by 1 paper (not checked):

- [Aurélien Alvarez, Bertrand Deroin, *Stabilité structurelle du feuilletage de Jouanolou de degré 2*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00153-x): as Degree of a foliation (general)

### Degree of a noncommutative polynomial

The degree of a nonzero noncommutative (*-)polynomial P=Σ_w A_w⊗w is the maximal length of a word w with A_w≠0, i.e. its degree for the word-length grading of the free algebra.

Built on: Noncommutative *-polynomial with matrix coefficients.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AmitsurLevitzki §1.1 Standard polynomials, identities, degree and multilinear polynomials](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AmitsurLevitzki) (narrower).  
Status of the work: planned for AmitsurLevitzki, after §1.1.  
Needed by 1 paper (not checked):

- [Chi-Fang Chen, Jorge Garza-Vargas, Joel A. Tropp, Ramon van Handel, *A new approach to strong convergence*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.4): as Degree of a noncommutative polynomial (matrix-coefficient *-polynomials (q₀ in the theorems))

### Degree of polynomial growth

Also: growth degree; growth exponent; degree of polynomial growth of a transitive graph.  
For a connected locally finite vertex-transitive graph of polynomial growth, its growth degree is the integer d≥0 such that c·n^d≤|B(o,n)|≤c⁻¹·n^d for some c>0 and all n≥1. Uniqueness is immediate; existence and integrality follow from the Gromov–Trofimov structure theorem and the Bass–Guivarc’h formula d=Σ_k k·rank(Γ_k/Γ_(k+1)) for a finite-index nilpotent subgroup with lower central series (Γ_k).

Built on: Graph of polynomial growth; Vertex-transitive graph.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Daniel Contreras, Sébastien Martineau, Vincent Tassion, *Supercritical percolation on graphs of polynomial growth*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0032): as Growth exponent of a graph of polynomial growth (transitive graphs of polynomial growth; the paper uses d≥2 (equivalently p_c<1))

### Demazure crystal

Also: B_w(Λ); Demazure subcrystal.  
For a subset S of a crystal and i∈I let 𝔉_iS={f_i^ab: b∈S, a≥0}∖{0}. For a highest weight crystal B(Λ) and w=s_{i₁}⋯s_{i_m} in the (affine) Weyl group, the Demazure crystal is B_w(Λ)=𝔉_{i₁}⋯𝔉_{i_m}{u_Λ}. It does not depend on the reduced word (Kashiwara, Littelmann), and its character is the Demazure character. Extending to 0-Hecke words and to length-zero elements τ defines 𝔉_w for extended affine w.

Built on: Highest weight crystal; 0-Hecke monoid.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for KacMoodyPartII, after §3.5.  
Needed by 1 paper (not checked):

- [Jonah Blasiak, Jennifer Morse, Anna Pun, *Demazure crystals and the Schur positivity of Catalan functions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01237-5): as Demazure crystal (affine type A, 𝔉_w for w in the (extended affine) 0-Hecke monoid)

### Demazure operator

Also: isobaric divided difference operator; π_i; π_w.  
On (Laurent) polynomials in x₁,…,x_ℓ, the Demazure operator is π_i f=(x_i f−x_{i+1}s_i f)/(x_i−x_{i+1}), where s_i swaps x_i and x_{i+1}; equivalently π_i=∂_i∘x_i with ∂_i the divided difference. The π_i satisfy π_i²=π_i and the braid relations, so π_w=π_{i₁}⋯π_{i_m} is well defined for each element w of the 0-Hecke monoid. Coefficients may lie in ℤ[q], with the operators acting coefficientwise.

Built on: 0-Hecke monoid.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [SchubertGeometry §3.3 Integral signed-string operators (S3.3)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchubertGeometry).  
Status of the work: planned for SchubertGeometry, after §3.4.  
Needed by 1 paper (not checked):

- [Jonah Blasiak, Jennifer Morse, Anna Pun, *Demazure crystals and the Schur positivity of Catalan functions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01237-5): as Demazure operator (Laurent polynomials, extended coefficientwise in q)

### Dense graph family

Also: dense sequence of graphs.  
An infinite family ℋ of finite graphs is dense if liminf |E(G)|/|V(G)|²>0 as |V(G)|→∞ within ℋ; for regular graphs this is liminf deg(G)/|V(G)|>0.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DenseGraphLimits, after Layer 0.  
Needed by 1 paper (not checked):

- [Philip Easo, Tom Hutchcroft, *Supercritical percolation on finite transitive graphs I: Uniqueness of the giant component*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0066): as Dense graph family (families of finite vertex-transitive graphs)

### Dense ideal

Also: κ-dense ideal; ω₁-dense ideal.  
An ideal I on a set X is κ-dense if the partial order of nonzero elements of P(X)/I has a dense subset of cardinality κ, i.e. a family of κ many I-positive sets such that every I-positive set contains one of them modulo I.

Built on: Quotient Boolean algebra by an ideal.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorial set theory: clubs, stationary sets, ideals on cardinals and generic ultrapowers.  
Needed by 1 paper (not checked):

- [Dominik Adolf, Grigor Sargsyan, Nam Trang, Trevor M. Wilson, Martin Zeman, *Ideals and strong axioms of determinacy*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1041): as Dense ideal (X=κ=ω₁, countably complete normal ideals)

### Density of a sphere packing

Also: packing density; upper density of a packing; proportion of space covered.  
The (upper) density of a sphere packing 𝒫 in ℝⁿ is limsup_{R→∞}Vol(⋃𝒫∩B(0,R))/Vol(B(0,R)); the packing has a density if the limit exists, and the value does not depend on the centre of the balls B(0,R). For a lattice packing of radius r with lattice L the density exists and equals Vol(rBⁿ)/covol(L).

Built on: Sphere packing; Lattice in a locally compact group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [LatticePackingsAndPerfectForms §1.4 Packing radius, center density, density](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LatticePackingsAndPerfectForms) (narrower).  
Status of the work: planned for GeometryOfNumbersAndQuadraticArithmetic, after §4.4.  
Needed by 1 paper (not checked):

- [Boaz Klartag, *Lattice packing of spheres in high dimensions using a stochastically evolving ellipsoid*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01412-w): as Density of a sphere packing (mainly lattice packings, Vol(rBⁿ)/covol(L))

### Deprit coordinates

Also: Deprit variables; Deprit coordinate; Deprit's reduction of the nodes.  
Deprit's coordinates for the (N+1)-body problem are canonical action–angle-type coordinates defined where all N Jacobi Kepler ellipses have negative energy, 0 < e_j < 1, and the relevant nodes are nonzero. They consist of the Delaunay pairs (ℓ_j, L_j), ℓ_j the mean anomaly and L_j = μ_j√(M_j a_j); the pairs (γ_j, Γ_j) with Γ_j = |C_j| and γ_j the oriented angle in C_j^⊥ from a node ν_j to the pericentre; and the pairs (ψ_j, Ψ_j) with Ψ_j the norms of the partial sums C₁ + ⋯ + C_{j+1} and ψ_j oriented angles between consecutive nodes (cross products of successive partial angular momenta), completed by the vertical component of the total angular momentum C and its conjugate angle. Rotational symmetry is reduced by fixing |C| and C·e₃ and discarding their conjugate angles (reduction of the nodes).

Built on: Jacobi coordinates; Keplerian orbital elements; Angular momentum; Reduced mass; Symplectomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: dynamical systems: symbolic dynamics and Markov partitions, ample groupoids, rotation theory of surface homeomorphisms, caustics and billiards, secular theory of the N-body problem, and escaping sets of entire functions.  
Needed by 1 paper (not checked):

- [Andrew Clarke, Jacques Fejoz, Marcel Guardia, *Why are inner planets not inclined?*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00151-z): as Deprit coordinate (four bodies: ν₁ = ν₂ = C₁×C₂, ν₃ = (C₁+C₂)×C₃, ν₄ = e₃×C; reduced variables (ℓ, L, γ, Γ, ψ₁, Ψ₁))

### Determinacy

Also: Determined game; Determined set; Γ-determinacy; Det(Γ).  
A Gale–Stewart game G(X), or its payoff set X, is determined if one of the two players has a winning strategy. For a class Γ of subsets of Baire space, Γ-determinacy is the statement that every set in Γ is determined (e.g. Borel, Σ¹ₙ or projective determinacy).

Built on: Gale–Stewart game; Strategy in an infinite game.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [J. P. Aguilera, *The metamathematics of separated determinacy*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01322-3): as Determinacy (general; instances Σ¹_{n+1}-determinacy and determinacy of Wadge classes)

### Diamond graph

Also: radial graph; quad-graph; rhombic graph.  
For a plane graph G, the diamond graph has vertex set V(G)⊔F(G), joining each vertex to each face incident to it. Its faces are quadrilaterals, one per edge of G, whose diagonals are that edge and its dual edge. For finite domains, boundary conventions such as splitting the outer face vary.

Built on: Plane graph; Planar dual graph.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PlanarMaps §3.1 Tutte's bijection between maps and quadrangulations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PlanarMaps) (narrower).  
Status of the work: planned for PlanarMaps, after §3.1.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Diamond graph (with split exterior dual vertices on finite domains)

### Difference hierarchy

Also: Hausdorff–Kuratowski difference hierarchy; D_θ(Γ); θ−Γ; α−Σ⁰_ξ; α−Π¹₁.  
For a class Γ of sets and an ordinal θ ≥ 1, D_θ(Γ) consists of the sets D_θ((A_η)_{η<θ}) = {x ∈ ⋃_η A_η : the least η with x ∈ A_η has parity opposite to that of θ} for increasing sequences (A_η)_{η<θ} in Γ. For Γ = Σ⁰_ξ this gives the difference hierarchy inside Δ⁰_{ξ+1}.

Built on: Borel hierarchy; Wadge class.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: classical descriptive set theory: the Borel and projective hierarchies, complete sets, Wadge classes and Borel codes.  
Needed by 1 paper (not checked):

- [J. P. Aguilera, *The metamathematics of separated determinacy*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01322-3): as Difference hierarchy (Louveau's indexing with 0−Σ⁰₁ = {∅} for Σ⁰_ξ; decreasing sequences for Π¹₁; <ω²−Π¹₁ as union over α < ω²)

### Diffusion operator

Also: Diffusion property; Chain rule for Γ; Diffusion Markov semigroup.  
A Markov generator L (or its semigroup) is a diffusion if its carré du champ satisfies the chain rule Γ(φ(f), g) = φ′(f)Γ(f, g) for smooth φ: ℝ → ℝ on a suitable algebra of functions; equivalently L(φ(f)) = φ′(f)Lf + φ″(f)Γ(f).

Built on: Carré du champ operator.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MarkovDiffusionOperators §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovDiffusionOperators) (narrower); [MarkovDiffusionOperators §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovDiffusionOperators) (narrower).  
Status of the work: planned for MarkovDiffusionOperators, after §2.3.  
Needed by 1 paper (not checked):

- [Justin Salez, *Cutoff for non-negatively curved diffusions*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01431-7): as Diffusion property (chain rule required only for f = f_t, g = log f_t, φ = log)

### Dihedral angle

Also: dihedral angle of a polyhedron; angle at an edge.  
The dihedral angle of a Euclidean or hyperbolic polyhedron at an edge is the angle between the two faces meeting along that edge, measured inside the polyhedron in a plane orthogonal to the edge. For an ideal hyperbolic tetrahedron of shape z the angle at the edge (0,∞) is arg z; opposite edges have equal angles and the three angles sum to π.

Built on: Ideal hyperbolic tetrahedron.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EllipticProblemsOnNonsmoothDomains §8.1 The dihedral angle](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticProblemsOnNonsmoothDomains).  
Status of the work: planned for a new roadmap: polyhedral, simplicial and cubical complexes and their links.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Dihedral angle (oriented angle at the edge (z,∞) of an ideal tetrahedron)

### Dilogarithm

Also: Euler dilogarithm; Li₂.  
The dilogarithm is Li₂(z)=Σ_(n≥1)zⁿ/n² for |z|≤1, equivalently Li₂(z)=−∫₀^z log(1−t)dt/t, continued analytically to a multivalued function on ℂ∖{0,1}; with the principal branch it is holomorphic on ℂ∖[1,∞).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PolylogarithmFunctions §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PolylogarithmFunctions) (wider); [PolylogarithmFunctions §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PolylogarithmFunctions) (wider).  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Dilogarithm (general, with a chosen branch)

### Dimer model

Also: Boltzmann dimer measure; weighted perfect-matching measure; dimer measure.  
For a finite graph G with positive edge weights ν and nonempty set of perfect matchings (dimer coverings), the dimer model is the probability giving a matching M probability Z⁻¹∏_(e∈M)ν(e), where the partition function is Z=Σ_M∏_(e∈M)ν(e). Unit weights give the uniform measure; infinite-volume versions are Gibbs measures for this specification.

Built on: Partition function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same); [DimerModelsAndLozengeTilings §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower).  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Dimer model (finite bipartite plane graphs; complex Fock entries converted to positive weights)

### Directed metric

Also: Directed metric of positive sign; Directed metric of negative sign; Asymmetric metric; Extended quasi-metric.  
A directed metric (of positive sign) on a set X is a function e: X × X → ℝ ∪ {∞} with e(x,x) = 0 and e(x,z) ≤ e(x,y) + e(y,z) for all x, y, z; neither symmetry nor nonnegativity is required. It has negative sign if −e is one of positive sign, i.e. e takes values in ℝ ∪ {−∞} and satisfies the reverse triangle inequality; on space-time it is usually only defined for increasing times.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap KPZUniversalityClassDictionary ([pull request #6444](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6444), open).  
Needed by 1 paper (not checked):

- [Sayan Das, Duncan Dauvergne, Bálint Virág, *Upper tail large deviations of the directed landscape*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0071): as Directed metric (both signs; the directed landscape is of negative sign)

### Directed polymer partition function

Also: Point-to-point partition function; Log-gamma polymer; Polymer partition sum.  
Given positive weights w(v) on the vertices of a domain of ℤ², typically independent, the point-to-point directed polymer partition function is z(n, m) = Σ_π Π_{v∈π} w(v) over up-right lattice paths π from a starting vertex to (n, m); with initial data z₀ on an initial path, each path contributes z₀ at its starting vertex times the weights at the later vertices. It satisfies z(n, m) = w(n, m)(z(n−1, m) + z(n, m−1)) in the bulk and is the positive-temperature analogue of last-passage percolation; with inverse-gamma weights it is Seppäläinen's log-gamma polymer.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [NonintersectingPathsAndLGV §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonintersectingPathsAndLGV) (narrower).  
Status of the work: planned for a new roadmap: statistical mechanics of disordered systems: quenched free energies, spin glasses and directed polymers.  
Needed by 1 paper (not checked):

- [Guillaume Barraquand, Ivan Corwin, Zongrui Yang, *Stationary measures for integrable polymers on a strip*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01277-x): as Directed polymer partition function (log-gamma polymer on a diagonal strip: Gamma⁻¹(2α) bulk, Gamma⁻¹(α+u) and Gamma⁻¹(α+v) boundary weights, initial data z₀)

### Direction of a line in the plane

Also: Angle of a line modulo π; θ(ℓ) ∈ ℝ/πℤ; Unoriented direction.  
The direction of a line ℓ ⊆ ℝ² is the angle θ(ℓ) ∈ ℝ/πℤ between ℓ and the x-axis, i.e. its unoriented direction, an element of ℝP¹ ≅ ℝ/πℤ.

Tau Ceti roadmaps: roadmaps use it without defining it (three readings).  
Status of the work: planned for IncidenceGeometryAndTheCrossingLemma, after §2.0.  
Needed by 1 paper (not checked):

- [Alex Cohen, Cosmin Pohoata, Dmitrii Zakharov, *Lower bounds for incidences*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01331-2): as Angle of a line modulo π (general)

### Dirichlet form of a Markov kernel

Also: Dirichlet form; Energy form of a Markov chain.  
For a Markov kernel P on a measurable space, reversible with respect to a probability measure ν, the Dirichlet form is E_P(f,g) = ⟨f,(I − P)g⟩_{L²(ν)}, so that E_P(f,f) = ½∫∫(f(x) − f(y))² P(x,dy) ν(dx) for real f ∈ L²(ν). For a continuous-time chain with generator L it is −⟨f, Lg⟩_ν; on a finite state space the integrals are sums.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MarkovChainMixing §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovChainMixing) (narrower); [KestenAmenabilityAndSpectralRadius §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KestenAmenabilityAndSpectralRadius) (narrower); [MarkovDiffusionOperators §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovDiffusionOperators).  
Status of the work: planned for MarkovDiffusionOperators, after §2.3.  
Needed by 1 paper (not checked):

- [Yuansi Chen, Ronen Eldan, *Localization schemes: A framework for proving mixing bounds for Markov chains*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0063): as Dirichlet form (reversible kernels on general state spaces, quadratic form E_P(f,f))

### Dirichlet–Voronoi cell of a lattice

Also: Voronoi cell; Voronoi polytope; Dirichlet–Voronoi polytope; DV(Λ); Wigner–Seitz cell; Voronoi parallelohedron.  
For a full-rank lattice Λ⊆ℝ^d with a Euclidean inner product and x∈Λ, the Dirichlet–Voronoi cell DV_x(Λ)={y∈ℝ^d: |y−x|≤|y−z| for all z∈Λ}, usually with x=0, is the set of points at least as close to x as to any other lattice point. It is a centrally symmetric convex polytope, and its Λ-translates form a face-to-face tiling of ℝ^d, so it is a parallelohedron. It depends on the inner product, not only on Λ.

Built on: Lattice in a locally compact group; Convex polytope; Parallelohedron; Face-to-face tiling; Centrally symmetric set.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LatticePackingsAndPerfectForms §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LatticePackingsAndPerfectForms) (same).  
Needed by 1 paper (not checked):

- [Alexey Garber, *Voronoi conjecture for five-dimensional parallelohedra*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01325-0): as Dirichlet-Voronoi polytope (general; centred at a lattice point, normally 0)

### Discrepancy of a point configuration

Also: Charge discrepancy; Excess charge; Number discrepancy.  
For a point configuration X, a reference (background or intensity) measure m and a Borel set A with m(A) < ∞, the discrepancy is X(A) − m(A), the number of points in A minus its neutralizing or expected mass. For a stationary process of intensity ρ in ℝ^d and a ball B it is X(B) − ρ|B|.

Built on: Point configuration.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [QuasiMonteCarloSparseGridsAndTractability §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuasiMonteCarloSparseGridsAndTractability) (narrower).  
Status of the work: planned for SpatialPointProcessFoundations, after §7.2.  
Needed by 1 paper (not checked):

- [Thomas Leblé, *The two-dimensional one-component plasma is hyperuniform*, Duke Mathematical Journal 175 (2026), no. 5](https://doi.org/10.1215/00127094-2025-0036): as Discrepancy (Lebesgue background of density one on the disk Σ_N; disks inside Σ_N)

### Discrete logarithm problem

Also: DLP; discrete logarithm in (ℤ/Nℤ)^×.  
For a group G with an efficient encoding, the discrete logarithm problem asks, given g∈G and y in the cyclic subgroup ⟨g⟩, for an integer x with g^x=y; x is unique modulo the order of g. A standard case is G=(ℤ/Nℤ)^× with N given in binary.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ClassicalArithmeticCompletion §5.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion).  
Status of the work: planned for ComputationalNumberTheory, after §1.19.  
Needed by 1 paper (not checked):

- [Cédric Pilatte, *Unconditional correctness of recent quantum algorithms for factoring and computing discrete logarithms*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10023): as Discrete logarithm problem (G=(ℤ/Nℤ)^× with N≤2ⁿ)

### Discrete torus

Also: Periodic box; Nearest-neighbour torus graph; (ℤ/Nℤ)^d.  
For integers N ≥ 1 and d ≥ 1, the discrete torus (ℤ/Nℤ)^d is the graph whose vertices are the classes of ℤ^d modulo Nℤ^d, two classes being adjacent when they differ by the class of ±e_i for a standard basis vector e_i; it is the quotient of the nearest-neighbour lattice ℤ^d and is 2d-regular when N ≥ 3. Points of ℤ^d are identified with their classes, and the norm of a torus point is that of its representative of smallest norm.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ConstructiveFieldTheoryPhi4 §5.1 Periodic measures on the discrete torus](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower); [ConstructiveFieldTheoryPhi4 §Torus and Fourier conventions.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower).  
Status of the work: planned for ConstructiveFieldTheoryPhi4, after §5.1.  
Needed by 1 paper (not checked):

- [Roland Bauerschmidt, Nicholas Crawford, Tyler Helmuth, *Percolation transition for random forests in \(d\geqslant 3\)*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01263-3): as Discrete torus (side length L^N, Λ_N = ℤ^d/L^Nℤ^d)

### Dissipative diffeomorphism

Also: Volume-contracting diffeomorphism; Area-contracting diffeomorphism; Dissipative embedding.  
A C¹ (or Cʳ) diffeomorphism of a manifold, or an embedding of a manifold into itself that is a diffeomorphism onto its image, is dissipative if its Jacobian determinant satisfies |det Df(x)| < 1 at every point, so that it strictly contracts volume. For a compact domain such as a closed disk mapped into its own interior, derivatives at boundary points are those of a Cʳ extension, and the strict inequality on the compact domain gives a uniform bound |det Df| ≤ b < 1.

Built on: Diffeomorphism; Cʳ differentiability class.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HyperbolicDynamicsAndThermodynamicFormalism, after §7.1.  
Needed by 1 paper (not checked):

- [Sylvain Crovisier, Enrique Pujals, Charles Tresser, *Mildly dissipative diffeomorphisms of the disk with zero entropy*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a1): as Dissipative diffeomorphism (Cʳ embedding (r>1) of the closed disk into its interior with |det Df|<1 everywhere, not surjective onto the disk)

### Distal cell decomposition

Also: Distal cell decomposition of a relation.  
For E ⊆ X × Y, a cell decomposition for finite B ⊆ Y is a finite cover T(B) of X by sets that are E-complete over B. E admits a distal cell decomposition if there are k and D ⊆ X × Y^k such that for every finite B ⊆ Y the fibres D_{(b₁,…,b_k)}, b_i ∈ B, that are not crossed by any E_b with b ∈ B form a cell decomposition T(B). It has exponent at most t if |T(B)| ≤ c|B|^t for all finite B; usually E and D are definable in a fixed structure.

Built on: E-complete set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: stable theories, forking, Morley rank, strongly minimal sets and stable groups.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Distal cell decomposition (general, with exponent bound)

### Distal theory

Also: Distal structure.  
A theory T is distal if for every indiscernible sequence I₁ + b + I₂, with I₁ and I₂ infinite and having no endpoint at the cut, and every parameter set A, if I₁ + I₂ is indiscernible over A then I₁ + b + I₂ is indiscernible over A. Here sequences of finite tuples of any sorts are allowed. A structure is distal if its theory is, and o-minimal structures are distal.

Built on: Indiscernible sequence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: stable theories, forking, Morley rank, strongly minimal sets and stable groups.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Distal theory (general)

### Distance to a code

Also: Relative distance to a code; Relative Hamming distance from a word to a code.  
For a word f ∈ Σ^n and a nonempty code C ⊆ Σ^n, dist(f, C) = (1/n)min_{c∈C} d_H(f, c), a number in [0, 1]; f is ε-far from C if dist(f, C) ≥ ε.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BoundsOnCodes, after §1.1.  
Needed by 1 paper (not checked):

- [Irit Dinur, Shai Evra, Ron Livne, Alexander Lubotzky, Shahar Mozes, *Good Locally Testable Codes*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.3): as Distance to a code (binary words, normalized)

### Distribution on a torus

Also: periodic distribution; D′(T^d); generalised function on the torus.  
A distribution on the torus T^d=ℝ^d/ℤ^d with values in a finite-dimensional real vector space E is a continuous linear map C^∞(T^d)→E, for the Fréchet topology of uniform convergence of all derivatives; equivalently a ℤ^d-periodic tempered distribution on ℝ^d, or an E-valued Fourier coefficient sequence of polynomial growth. Smooth functions embed via f↦(ψ↦∫fψ), and ⟨ξ,ψ⟩ denotes the pairing.

Built on: Tempered distribution.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexKahlerGeometry §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (wider).  
Needed by 1 paper (not checked):

- [Ajay Chandra, Ilya Chevyrev, Martin Hairer, Hao Shen, *Stochastic quantisation of Yang–Mills–Higgs in 3D*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01264-2): as Distribution on the torus (d=3, values in the configuration space E)

### Down-up walk

Also: Bases exchange walk; Down-up random walk; High-order random walk.  
For a measure μ on the d-element subsets of a finite set, the down-up walk is the Markov chain that, from a d-set τ with μ(τ) > 0, removes a uniformly random element i ∈ τ and then moves to a d-set σ ⊇ τ ∖ {i} chosen with probability proportional to μ(σ), returning to τ being allowed. It is reversible with respect to μ; for the uniform measure on the bases of a matroid it is the bases-exchange walk, and more general walks go down to a level k < d and back up.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MarkovChainMixing, after §6.1.  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Down-up walk (one-step down-up walk from level d to d−1 and back)

### DOZZ formula

Also: DOZZ structure constant; Dorn–Otto–Zamolodchikov–Zamolodchikov constant; Liouville three-point structure constant.  
With b = γ/2, Q = b + b⁻¹, ℓ(z) = Γ(z)/Γ(1 − z) and ᾱ = α₁ + α₂ + α₃, the DOZZ structure constant is C(α₁,α₂,α₃) = [πμ ℓ(b²) b^{2−2b²}]^{(2Q−ᾱ)/γ} · Υ_b′(0)∏_{j=1}^3 Υ_b(α_j) / (Υ_b(ᾱ/2 − Q)∏_{j=1}^3 Υ_b(ᾱ/2 − α_j)), the positive base being raised to complex powers through the real logarithm. It is a meromorphic function of the charges and is the three-point structure constant of Liouville theory.

Built on: Upsilon function; Background charge.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: probabilistic Liouville conformal field theory and its conformal bootstrap.  
Needed by 1 paper (not checked):

- [Colin Guillarmou, Antti Kupiainen, Rémi Rhodes, Vincent Vargas, *Conformal bootstrap in Liouville theory*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a2): as DOZZ structure constant (probabilistic normalization; used at complex internal charges Q±iP; equals twice the probabilistic three-point function in the paper)

### Dressian

Also: Local Dressian; Dr_J; Dr(d,n).  
The Dressian Dr(d,n) is the set of tropical Plücker vectors on the d-subsets of [n], modulo adding constants, that satisfy the tropical three-term Plücker relations, i.e. the valuated matroids of rank d on [n]; the local Dressian Dr_J of a fixed support J (a matroid or an M-convex set) consists of those with support exactly J, equivalently classes of M-convex functions with domain J. It is the set of tropical-hyperfield points of the Grassmannian and contains the tropical Grassmannian of valuations of realizable points.

Built on: M-convex function; Tropical hyperfield; Grassmannian over a tract.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MatroidOptimization, after §1.2.  
Needed by 1 paper (not checked):

- [Matthew Baker, June Huh, Mario Kummer, Oliver Lorscheid, *Lorentzian polynomials and matroids over triangular hyperfields Part 1: Topological aspects*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10043): as Dressian (local Dressian of an M-convex J, as a subset of ℝ^J/ℝ1, and the reduced Dressian modulo rescalings)

### Dual billiard

Also: Dual billiard structure; Complex dual billiard; Outer billiard (central-symmetry case).  
A dual billiard structure on a regular curve γ in the real (or complex) projective plane is a family, indexed by P ∈ γ, of non-trivial projective involutions σ_P of the projective tangent lines L_P with σ_P(P) = P. The outer billiard of a convex curve in the affine plane is the case where σ_P is the central symmetry about P.

Built on: Projective involution; Tangent line to a plane curve; Germ of a curve.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MathematicalBilliards §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards).  
Status of the work: planned for a new roadmap: dynamical systems: symbolic dynamics and Markov partitions, ample groupoids, rotation theory of surface homeomorphisms, caustics and billiards, secular theory of the N-body problem, and escaping sets of entire functions.  
Needed by 1 paper (not checked):

- [Alexey Glutsyuk, *On rationally integrable planar dual and projective billiards*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01422-8): as Dual billiard structure (real C⁴ curves and germs in ℝP²; complex germs of families on holomorphic germs in ℂP²)

### Dyadic interval

Also: Dyadic rational; ℤ[1/2]; Dyadic midpoint.  
A dyadic interval is [p/2ⁿ, (p+1)/2ⁿ] with p ∈ ℤ and n ≥ 0 (its level); its endpoints are dyadic rationals, the elements of ℤ[1/2], and halving at the midpoint gives the two dyadic intervals of level n + 1.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SeriesOfIndependentRandomVariables §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeriesOfIndependentRandomVariables) (narrower); [CantorSetAndCompactMetricSpaces §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CantorSetAndCompactMetricSpaces) (narrower).  
Status of the work: planned for RealVariableHarmonicAnalysis, after §1.3.  
Needed by 1 paper (not checked):

- [Curtis T. McMullen, *The question mark function, welding, and complex dynamics*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01405-9): as Dyadic interval (general)

### Dynamical degree

For a dominant rational self-map f of a projective d-dimensional variety, the kth dynamical degree is λ_k(f)=lim_(n→∞)deg_(k,H)(fⁿ)^(1/n), with H an ample polarization and 0≤k≤d. In the standard projective setting where the degree-growth theorem applies the limit is independent of H, and a big and nef polarization may be used; polynomial self-maps are treated through their rational extensions to projective compactifications.

Built on: Ample numerical divisor class; Big numerical divisor class; Multidegree of a rational map; Nef numerical class.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DynamicalDegreesOfRationalMaps §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (wider); [DynamicalDegreesOfRationalMaps §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (narrower).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Dynamical degree (normal projective varieties in characteristic zero and polynomial maps of affine space)

### Dynamical potential

Also: Potential; Thermodynamic potential.  
A potential for thermodynamic formalism is a measurable function φ on the phase space whose orbit sums, or time integrals for a flow, weight trajectories. In the extended-valued convention used here φ takes values in ℝ∪{−∞} and is bounded above, so ∫φ dμ is defined in [−∞,∞) for probability measures; continuous real and Hölder potentials are important subclasses.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ClassicalErgodicTheory §Potentials.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Status of the work: being added to ClassicalErgodicTheory (§8.7) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Potential (Borel bounded-above surface potentials, possibly −∞)

### E-complete set

Also: Complete cell; Set not crossed by a fibre; Crossing (cutting lemma).  
For a relation E ⊆ X × Y and B ⊆ Y, a fibre E_b crosses a set Δ ⊆ X if both Δ ∩ E_b and Δ ∖ E_b are nonempty. Δ is E-complete over B if no E_b with b ∈ B crosses it, i.e. each such fibre contains Δ or is disjoint from it. Complete sets need not be disjoint or topological cells.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ShimuraVarieties §3.4c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Status of the work: planned for a new roadmap: stable theories, forking, Morley rank, strongly minimal sets and stable groups.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Complete cell (finite B)

### Eccentricity of an ellipse

Also: numerical eccentricity; e.  
For an ellipse with semiaxes a≥b>0, the eccentricity is e=√(1−b²/a²)∈[0,1), equal to c/a with c the linear eccentricity (half the distance between the foci). It is invariant under similarities, and e=0 exactly for circles.

Built on: Ellipsoid; Linear eccentricity of an ellipse.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Illya Koval, *Local strong Birkhoff conjecture and local spectral uniqueness of almost every ellipse*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01397-y): as Eccentricity (noncircular ellipses, 0<e<1, arbitrary scale)

### Edge expansion

Also: Isoperimetric number; Cheeger constant of a graph.  
For a finite graph G = (V, E), the edge expansion is h(G) = min{|E(S, V ∖ S)|/|S| : S ⊆ V, 0 < |S| ≤ |V|/2}, where E(S, V ∖ S) is the set of edges with exactly one end in S. Weighted and degree-normalized versions (conductance) replace |S| by the volume of S.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ExpanderGraphs §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExpanderGraphs) (same); [KernelsAndSpectralMethods §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KernelsAndSpectralMethods) (narrower).  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Edge expansion (basis exchange graphs; vacuous for a one-vertex graph)

### Edge function of a framework

Also: measurement map; rigidity map; squared edge-length map; f_G.  
For a graph G=(V,E) and d≥1, the edge function (measurement map) m_{d,G}:(ℝ^d)^V→ℝ^E sends a placement p to the squared edge lengths (‖p(u)−p(v)‖²)_{uv∈E}. It is a polynomial map and does not depend on the order of the endpoints of an edge. Some authors use ½ of the squared lengths.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Dániel Garamvölgyi, Tibor Jordán, Csaba Király, Soma Villányi, *Highly connected orientations from edge-disjoint rigid subgraphs*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.4): as Measurement map (squared lengths, unordered edges)

### Edge-to-vertex ratio of a graph

Also: density d(G)=e(G)/v(G); ε(G); half the average degree; edges per vertex.  
For a finite graph G with at least one vertex, its edge-to-vertex ratio is e(G)/v(G), half its average degree. It is the 'density' of extremal minor theory (Mader, Kostochka, Thomason) and differs from the edge density e(G)/binom(v(G),2).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SpectralGraphBounds, after §1.2.  
Needed by 1 paper (not checked):

- [Michelle Delcourt, Luke Postle, *Reducing linear Hadwiger’s conjecture to coloring small graphs*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1047): as Density of a graph (non-empty finite graphs)

### Effective diffusion coefficient

Also: diffusion constant; σ²(α).  
For a family of path measures P̂_T on C([0,T];ℝᵈ), such as the Fröhlich polaron measures, the effective diffusion coefficient is σ²=lim_{T→∞}(dT)⁻¹E_{P̂_T}|B_T|², when the limit exists; standard Brownian motion has σ²=1. Since the measure changes with T, it is not a second moment of a single process.

Built on: Brownian motion.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Mark Sellke, *Almost quartic lower bound for the Fröhlich polaron’s effective mass via Gaussian domination*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0064): as Effective diffusion coefficient (Fröhlich polaron path measures, d=3)

### Effective mass of the Fröhlich polaron

Also: effective mass; polaron effective mass.  
For the Fröhlich polaron at coupling α≥0, the effective mass m_eff(α) is defined by the curvature of the ground-state energy–momentum relation at total momentum zero: E_α(P)=E_α(0)+P²/(2m_eff(α))+o(P²). In the path-integral formulation (Spohn) it equals 1/σ²(α), σ² the effective diffusion coefficient of the polaron path measure, normalised so that free Brownian motion has σ²=1.

Built on: Effective diffusion coefficient.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Mark Sellke, *Almost quartic lower bound for the Fröhlich polaron’s effective mass via Gaussian domination*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0064): as Effective mass (path-integral characterisation m_eff=1/σ²)

### Efron–Stein decomposition

Also: Hoeffding decomposition; ANOVA decomposition; Orthogonal decomposition on a product space; f^{=S}.  
For f ∈ L² of a product probability space Ω_1 × ⋯ × Ω_n and S ⊆ [n], the Efron–Stein component is f^{=S} = Σ_{J⊆S} (−1)^{|S∖J|} E[f | x_J], where E[f | x_J] averages over the coordinates outside J. Then f = Σ_S f^{=S}, each f^{=S} depends only on x_S and E[f^{=S} | x_J] = 0 unless S ⊆ J, so the components are mutually orthogonal, and this decomposition is the unique one with these properties.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MathematicalStatisticsAsymptotic §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalStatisticsAsymptotic) (narrower); [BooleanFunctionAnalysis §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BooleanFunctionAnalysis) (narrower).  
Status of the work: planned for BooleanFunctionAnalysis, after §6.3.  
Needed by 1 paper (not checked):

- [Peter Keevash, Noam Lifshitz, Eoin Long, Dor Minzer, *Hypercontractivity for global functions and sharp thresholds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1027): as Efron–Stein decomposition (general finite product probability spaces)

### Eigenform locus

Also: E_D; E = E_4; locus of pairs of tori glued along a slit (D = 4).  
For a discriminant D>0, McMullen's eigenform locus ΩE_D is the set of genus-two translation surfaces (X,ω) whose Jacobian admits real multiplication by the quadratic order O_D with ω an eigenform. It is a closed SL(2,ℝ)-invariant locus, linear in period coordinates, of complex dimension 3. For D=4, E₄∩H(1,1) consists of the surfaces admitting a degree-2 translation covering of a torus branched over two points. Equivalently they are two copies of a torus slit along a saddle connection joining two marked points, glued crosswise.

Built on: Stratum of translation surfaces; Translation covering; Slit of a translation surface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 1 paper (not checked):

- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Eigenform locus (D=4 in H(1,1) with labelled singularities, intersected with the unit-area locus)

### Eigenvaluation

For an endomorphism F* of a ring or function field, an eigenvaluation is a nontrivial real valuation v and a positive scalar λ such that v(F*a)=λv(a) for every a, using v(0)=∞. When positive rescaling of v preserves the conditions, a normalization is imposed separately to select a representative.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DynamicalDegreesOfRationalMaps, after §6.4.  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Eigenvaluation (polynomial pullback P↦P∘f, λ=λ₁(f), v trivial on K*, v(P)≤0 for nonzero polynomials, minᵢv(xᵢ)=−1)

### Elliptic coordinates

Also: confocal elliptic coordinates; (μ,φ) elliptic coordinates.  
For c>0, planar elliptic coordinates (μ,φ)∈(0,∞)×ℝ/2πℤ are given by (x,y)=(c cosh μ cos φ, c sinh μ sin φ), a diffeomorphism onto ℝ² minus the focal segment [−c,c]×{0}. The curves μ=const are the confocal ellipses with foci (±c,0), and the curves φ=const are branches of the confocal hyperbolas. The ellipse with semiaxes a>b>0 in standard position is μ=μ₀=arcosh(a/c), c=√(a²−b²); for a=1 this is arcosh(1/e).

Built on: Ellipsoid; Linear eccentricity of an ellipse.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpecialFunctionsMathieu §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsMathieu) (same).  
Needed by 1 paper (not checked):

- [Illya Koval, *Local strong Birkhoff conjecture and local spectral uniqueness of almost every ellipse*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01397-y): as Elliptic coordinate (near the reference ellipse)

### Elliptic Hall algebra

Also: Burban–Schiffmann algebra; Schiffmann algebra; Spherical Hall algebra of an elliptic curve.  
The elliptic Hall algebra E (Burban–Schiffmann) is the ℚ(q, t)-algebra with generators indexed by ℤ² ∖ {0} and central elements, subject to explicit relations, obtained as the generic form of (the Drinfeld double of) the spherical Hall algebra of coherent sheaves on an elliptic curve over a finite field. For each coprime pair (m, n) the generators on the ray through (m, n) generate a subalgebra isomorphic to Λ, written Λ(X^{m,n}), so that f[−MX^{m,n}] ∈ E makes sense for f ∈ Λ.

Built on: Ring of symmetric functions; Plethystic substitution.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CountingBundlesAndHallAlgebrasOfCurves §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower); [CountingBundlesAndHallAlgebrasOfCurves §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Status of the work: planned for CountingBundlesAndHallAlgebrasOfCurves, after §4.8.  
Needed by 1 paper (not checked):

- [J. Blasiak, M. Haiman, J. Morse, A. Pun, G. Seelinger, *Dens, nests and the Loehr-Warrington conjecture*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1057): as Elliptic Hall algebra (conventions of the instance's references for Λ(X^{m,n}))

### Empirical process

Also: positive empirical process; uncentered empirical process.  
Given i.i.d. Y₁,…,Y_N with law ν on a measurable space T and a class F of measurable functions, the empirical process is (P_N f)_{f∈F} with P_N f=N⁻¹Σ_i f(Y_i), P_N being the empirical measure. The usual centred and scaled version is √N(P_N f−∫f dν). The positive empirical process is the uncentred one for a class of nonnegative functions.

Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [MathematicalStatisticsAsymptotic §Layer 3: empirical processes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalStatisticsAsymptotic) (same).  
Status of the work: defined in MathematicalStatisticsAsymptotic (Layer 3).  
Needed by 1 paper (not checked):

- [Jinyoung Park, Huy Tuan Pham, *On a conjecture of Talagrand on selector processes and a consequence on positive empirical processes*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.6): as Positive empirical process (uncentred, unscaled, nonnegative functions on a Polish space)

### Endomorphism of projective space

Also: Projective endomorphism; Holomorphic endomorphism of P^k; Algebraic degree.  
An endomorphism of Pᵏ of algebraic degree d ≥ 1 over an algebraically closed field is a morphism f: Pᵏ → Pᵏ given in homogeneous coordinates by f = [F₀ : ⋯ : F_k] with F_i homogeneous of degree d having no common zero other than 0, the tuple being determined up to a common nonzero scalar; equivalently f*O(1) ≅ O(d). Its topological degree is d^k.

Built on: Rational map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DynamicalDegreesOfRationalMaps §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (wider); [ArithmeticDynamics §0.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Projective endomorphism (algebraic degree d, not the topological degree d^k)

### Endorigid abelian group

Also: Endorigid group; Endo-rigid group.  
An abelian group G is endorigid if every endomorphism of G is multiplication by an integer. Equivalently the canonical ring homomorphism ℤ→End(G) is surjective; it need not be injective for a bounded-torsion group.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: infinite groups: self-similar groups and their limit spaces, Röver–Nekrashevych groups, Jónsson and Shelah groups, and endorigid torsion-free abelian groups.  
Needed by 1 paper (not checked):

- [Gianluca Paolini, Saharon Shelah, *Torsion-free abelian groups are Borel complete*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.4): as Endorigid group (countable torsion-free abelian groups)

### Energy of the N-body problem

Also: energy constant; total energy; mechanical energy.  
For a motion x the energy is h=½‖ẋ(t)‖²_M−U(x(t)), kinetic plus potential energy −U; Newton's equations make it constant in t. Expansive motions have h≥0.

Built on: Motion of the N-body problem.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [NBodyProblemAndCentralConfigurations §D.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NBodyProblemAndCentralConfigurations) (same).  
Status of the work: defined in NBodyProblemAndCentralConfigurations §D.2.  
Needed by 1 paper (not checked):

- [Davide Polimeni, Susanna Terracini, *On the existence of minimal expansive solutions to the \(N\)-body problem*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01289-7): as Energy of a motion (general)

### Entire symplectomorphism

Also: entire real symplectic automorphism.  
A real-analytic symplectomorphism F of the cylinder A=(ℝ/ℤ)×ℝ is entire if F and F⁻¹ both extend to holomorphic maps of the complex cylinder A_ℂ=(ℂ/ℤ)×ℂ. The extensions are then mutually inverse holomorphic automorphisms of A_ℂ, preserving dθ∧dy and commuting with complex conjugation.

Built on: Symplectomorphism; Complex cylinder.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CotangentLagrangian, after §1.4.  
Needed by 1 paper (not checked):

- [Pierre Berger, *Analytic pseudo-rotations*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.3): as Entire symplectomorphism (general)

### Entropic polymatroid

Also: Entropic matroid; Entropic vector; Strongly probabilistically representable matroid; Secret-sharing matroid.  
A polymatroid h on a finite set E is entropic if there are jointly distributed discrete random variables (X_e)_{e∈E} with h(S) = H(X_S) for all S ⊆ E, H being the Shannon joint entropy; every such entropy function is a polymatroid (Fujishige). A matroid is entropic if some positive multiple λ·r of its rank function is entropic.

Built on: Polymatroid; Shannon entropy.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MatroidOptimization, after §4.3.  
Needed by 1 paper (not checked):

- [Lukas Kühne, Geva Yashfe, *On entropic and almost multilinear representability of matroids*, Duke Mathematical Journal 175 (2026), no. 8](https://doi.org/10.1215/00127094-2025-0047): as Entropic matroid (matroids, up to a positive scalar λ)

### Entropic Ruzsa distance

Also: d[X;Y]; Ruzsa distance between random variables.  
For random variables X, Y with finitely many values in an abelian group G, d[X;Y]=H[X′−Y′]−H[X′]/2−H[Y′]/2, where X′, Y′ are independent copies of X, Y and H is Shannon entropy. It depends only on the two distributions. It is nonnegative, symmetric and satisfies the triangle inequality, but d[X;X] can be positive.

Built on: Shannon entropy.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlmostPeriodicityAndBohrSets, after §3.1.  
Needed by 1 paper (not checked):

- [W. T. Gowers, Ben Green, Freddie Manners, Terence Tao, *On a conjecture of Marton*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.5): as Entropic Ruzsa distance (finitely supported random variables in an abelian group)
