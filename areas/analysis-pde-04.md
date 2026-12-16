# Analysis & PDE: definitions 301 to 400 of 924

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Classical symbol

Also: Polyhomogeneous symbol.  
A classical symbol of order m on a coordinate domain is a smooth a(x,ξ) with an asymptotic expansion ∑_{j≥0}a_{m−j}(x,ξ), whose terms are positively homogeneous of degree m−j for large |ξ|. After subtracting the first N terms, all derivatives satisfy |∂_x^α∂_ξ^β r_N|≤C_{K,α,β,N}⟨ξ⟩^{m−N−|β|} for x in compact K; the leading homogeneous term is the principal symbol.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PseudodifferentialOperators §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudodifferentialOperators) (wider).  
Needed by 1 paper (not checked):

- [Hamid Hezari, Steve Zelditch, *One can hear the shape of ellipses of small eccentricity*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.4): as Classical symbol (order zero, positive one-dimensional frequency, smooth parameters t,s)

### Clock spacing

Also: Clock behavior of zeros.  
The zeros of real orthogonal polynomials p_n exhibit clock spacing at ξ if, labelled increasingly with ξ_{−1}^{(n)}<ξ≤ξ_0^{(n)} and no omitted zeros, a normalization N_n(ξ) (such as f(ξ)K_n(ξ,ξ), or n times the density of zeros) satisfies N_n(ξ)(ξ_{j+1}^{(n)}−ξ_j^{(n)})→1 for every fixed j∈Z.

Built on: Orthonormal polynomial; Christoffel–Darboux kernel.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ZerosOfOrthogonalPolynomials, after §4.2.  
Needed by 1 paper (not checked):

- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Clock spacing (real-line orthonormal polynomials with normalization f(ξ)K_n(ξ,ξ))

### Coarse equivalence

Also: Coarsely equivalent metric spaces; Coarse inverse.  
A bornologous f:X→Y is a coarse equivalence if some bornologous g:Y→X has g∘f close to id_X and f∘g close to id_Y. X and Y are coarsely equivalent if such an f exists. Between geodesic spaces coarse equivalences are quasi-isometries (theorem).

Built on: Bornologous map; Close maps.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Diego Martínez, Federico Vigolo, *C*-rigidity of bounded geometry metric spaces*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-025-00155-3): as Coarse equivalence (general metric spaces)

### Coarse self-equivalence group

Also: CE(X); Group of coarse equivalences modulo closeness.  
CE(X) is the set of coarse equivalences X→X modulo closeness, a group under composition, with inverses given by coarse inverses.

Built on: Coarse equivalence; Close maps.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Diego Martínez, Federico Vigolo, *C*-rigidity of bounded geometry metric spaces*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-025-00155-3): as Coarse self-equivalence group (uniformly locally finite metric spaces)

### Cocycle conjugacy

Continuous actions α:G↷A and β:G↷B are cocycle conjugate if there are a *-isomorphism φ:A→B and a β-cocycle u with φ∘α_g=Ad(u_g)∘β_g∘φ for all g, i.e. α is conjugate to the cocycle perturbation β^u; equivalently there is a cocycle morphism (φ,u):(A,α)→(B,β) with φ an isomorphism. The cocycle may take values in U(M(B)) and need not be proper.

Built on: Unitary cocycle; Cocycle morphism.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [VonNeumannAlgebras §11.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower); [CategoricalOperatorAlgebras §CA9.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CategoricalOperatorAlgebras) (narrower).  
Status of the work: planned for OperatorAlgebraDynamics, after §D1.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Cocycle conjugacy (general)

### Cocycle morphism

Also: Cocycle representation; Proper cocycle morphism; Cocycle embedding.  
For continuous actions α:G↷A and β:G↷B, a cocycle representation (φ,u) consists of a *-homomorphism φ:A→M(B) and a β-cocycle u with φ∘α_g=Ad(u_g)∘β_g∘φ for all g; it is a cocycle morphism when φ(A)⊂B, proper when u takes values in U(1+B) (u_g−1∈B), and a cocycle embedding when φ is injective.

Built on: Unitary cocycle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [VonNeumannAlgebras §11.16 Flow realization and the discrete decomposition](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Status of the work: planned for OperatorAlgebraDynamics, after §D1.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Cocycle representation (general cocycle representations into M(B) and cocycle morphisms); Proper cocycle embedding (proper cocycle embedding: φ injective, cocycle in U(1+B), hence norm continuous)

### Collision increment

Also: Collision difference.  
For an additive one-particle observable h and a binary collision (v,w)↦(v′,w′), the collision increment is Δh=h(x,v′)+h(x,w′)−h(x,v)−h(x,w). Thus its sign is post-collision minus pre-collision, and for observables depending on time that variable is held fixed.

Built on: Elastic binary collision.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HardSphereDynamicsAndKineticLimits §10.2 The Boltzmann collision operator](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HardSphereDynamicsAndKineticLimits).  
Status of the work: planned for HardSphereDynamicsAndKineticLimits, after §10.2.  
Needed by 1 paper (not checked):

- [Thierry Bodineau, Isabelle Gallagher, Laure Saint-Raymond, Sergio Simonella, *Statistical dynamics of a hard sphere gas: fluctuating Boltzmann equation and large deviations*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.3): as Collision increment (local hard-sphere collisions)

### Commutant vertex operator algebra

Also: Coset vertex operator algebra; Coset VOA; V^c; Parafermion vertex operator algebra.  
For a vertex subalgebra V of a VOA U (containing the vacuum, with its own conformal vector), the commutant is V^c={u∈U: v_(n)u=0 for all v∈V, n≥0}, again a vertex subalgebra; for a unitary sub-VOA (invariant under θ and L₁) of a unitary U it is a unitary sub-VOA, and V is a coset if V^{cc}=V. The parafermion VOA K_l(g) is the commutant in L_l(g) of the Heisenberg sub-VOA generated by a Cartan subalgebra.

Built on: Vertex operator algebra; Unitary vertex operator algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VertexOperatorAlgebrasAndTensorCategories, after Layer 0.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Commutant vertex operator algebra (unitary sub-VOAs of unitary VOAs; regularity of V^c is a hypothesis of the theorem); Parafermion vertex operator algebra (parafermion K_l(g): commutant of the Cartan Heisenberg sub-VOA (equivalently of a lattice sub-VOA) in L_l(g), regular)

### Compact dual of a Hermitian symmetric space

Also: Compact dual; Compact dual Hermitian symmetric space.  
For a Hermitian symmetric space of noncompact type D=G/K, such as a bounded symmetric domain, its compact dual is the Hermitian symmetric space of compact type X=G_u/K, with G_u the compact real form of the complexification of G; the Borel embedding realizes D as an open subset of X. For D_{p,q} it is Gr(q,C^{p+q}), with D embedded by Z↦graph(Z).

Built on: Bounded symmetric domain; Grassmannian.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [ShimuraData §3.8 Compact dual](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (narrower).  
Status of the work: defined in ShimuraData §3.8.  
Needed by 1 paper (not checked):

- [Sung-Yeon Kim, *Rationality of proper holomorphic maps between bounded symmetric domains of type one*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0060): as Compact dual (type I, X=Gr(q,C^{p+q}))

### Compact perturbation of the identity

Also: Compact perturbation; Compact perturbation of the inclusion; Compact vector field (Leray–Schauder).  
Let Y⊂X be Banach spaces with continuous inclusion ι (possibly Y=X). A possibly nonlinear map N:D⊂Y→X is a compact perturbation of the inclusion if N−ι is continuous and maps bounded sets to relatively compact sets, i.e. N−ι is a compact map. Leray–Schauder degree theory applies to such maps.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PDE §From Tau Ceti](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE).  
Status of the work: planned for BanachAlgebras, after §8.2.  
Needed by 1 paper (not checked):

- [Sameer Iyer, Nader Masmoudi, *Reversal in the Stationary Prandtl Equations*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.31): as Compact perturbation (nonlinear maps from a constrained subset of a weighted Sobolev space into its ambient space)

### Compactly supported Sobolev space

Also: H^s_comp; H¹_c; W^{k,p}_c; Compactly supported Sobolev test function.  
For an open set U⊂R^n, or a manifold with boundary such as a half-open interval [0,L), the compactly supported Sobolev space H^s_comp(U) (W^{k,p}_c(U)) consists of the Sobolev functions whose support is a compact subset of U. It is the union over compact K⊂U of the closed subspaces of elements supported in K, with the locally convex inductive-limit topology; compactness is relative to U, so on [0,L) the functions need not vanish at the included endpoint 0.

Built on: Sobolev space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PDE §1.2 Density and zero-boundary spaces (A2)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE); [FunctionSpacesOnDomainsAndBoundaries §1.2 Extension of order `0 < s < 1` and the restriction spaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionSpacesOnDomainsAndBoundaries).  
Status of the work: planned for PDE, after §1.2.  
Needed by 1 paper (not checked):

- [Jonathan Eckhardt, Aleksey Kostenko, *Trace formulas and inverse spectral theory for generalized indefinite strings*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01287-9): as Compactly supported Sobolev test function (H¹_c[0,L): H¹ functions with compact support in [0,L), not required to vanish at 0; also H¹_c(R))

### Complementary-component decomposition space

Also: Component-collapse quotient; Decomposition space Ω̂; Quotient sphere.  
For a domain Ω⊂Ĉ, Ω̂ is the quotient of Ĉ obtained by collapsing each complementary component to a point while keeping the points of Ω, with the quotient topology and projection π_Ω. By Moore's theorem Ω̂ is homeomorphic to the 2-sphere (not part of the definition).

Built on: Point component.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: topology of continua and surfaces: continuum theory, surfaces of infinite type, and asymmetric metrics with Thurston's Lipschitz metric.  
Needed by 1 paper (not checked):

- [Behnam Esmayli, Kai Rajala, *Conformal uniformization of domains bounded by quasitripods*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0035): as Component-collapse quotient (general domain in Ĉ)

### Complete holomorphic vector field

Also: C-complete holomorphic vector field.  
A holomorphic vector field V on a complex manifold or reduced complex space Y is C-complete if its flow exists for all complex times: there is a holomorphic Φ:C×Y→Y with Φ(0,y)=y, Φ(s+t,y)=Φ(s,Φ(t,y)) and ∂_tΦ(t,y)=V(Φ(t,y)). Equivalently V is the generator of a holomorphic action of (C,+) on Y by automorphisms.

Built on: Holomorphic vector field.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Complete holomorphic vector field (complex manifolds and reduced complex spaces)

### Complete isomorphism

Also: Completely bounded isomorphism.  
A complete isomorphism of operator spaces is a linear bijection T such that both T and T^{-1} are completely bounded. Its complete distortion is ‖T‖_cb‖T^{-1}‖_cb, so equivalent norms under this convention have constants uniform at every matrix level.

Built on: Completely bounded map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CStarAlgebras, after §3.2.  
Needed by 1 paper (not checked):

- [José M. Conde-Alonso, Adrián M. González-Pérez, Javier Parcet, Eduardo Tablate, *Schur multipliers in Schatten-von Neumann classes*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.5): as Complete isomorphism (Schatten-amplified row–column square-function comparison)

### Completely rational conformal net

Also: Completely rational net.  
A conformal net is completely rational if it has the split property, is strongly additive and has finite μ-index. Kawahigashi–Longo–Müger proved that it then has finitely many irreducible representations, all of finite index, and that its representation category is a unitary modular tensor category.

Built on: Conformal net; Split property; Strong additivity; μ-index of a conformal net.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Completely rational conformal net (general)

### Complex Radon measure

Also: Locally finite complex measure; Complex measure of locally finite variation.  
A complex Radon measure on a locally compact Hausdorff space X, such as R^d, is a continuous linear functional on C_c(X) with its inductive-limit topology; equivalently a complex set function on relatively compact Borel sets, countably additive within each compact set, whose total variation is finite on compact sets. Its total variation may be infinite globally; a measure Σ_ξ c_ξδ_ξ with locally finite support has total variation Σ_ξ|c_ξ|δ_ξ.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BanachSpaceTheory §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachSpaceTheory) (narrower).  
Status of the work: planned for BanachSpaceTheory, after §5.4.  
Needed by 1 paper (not checked):

- [Lior Alon, Mario Kummer, Pavel Kurasov, Cynthia Vinzant, *Higher dimensional Fourier quasicrystals from Lee–Yang varieties*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01307-8): as Locally finite complex measure (R^d, measures with locally finite support)

### Complex tangent space

Also: CR tangent space; Levi distribution; Complex tangential distribution; Holomorphic tangent space of a real hypersurface.  
For a real C¹ hypersurface X⊂C^n with local defining function ρ, the complex tangent space at x is H_xX=T_xX∩J(T_xX), the largest complex subspace of T_xX, of real dimension 2n−2. Its (1,0) part is T^{1,0}_xX={v∈C^n: ∑_j∂ρ/∂z_j(x)v_j=0}, its complexification is T^{1,0}_xX⊕T^{0,1}_xX, and as x varies these form the Levi (CR) distribution HX.

Built on: Defining function.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Nikhil Savale, Ming Xiao, *Kähler–Einstein Bergman metrics on pseudoconvex domains of dimension two*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0071): as Complex tangent space ((1,0) version at boundary points); Levi distribution (real rank-two distribution on a three-dimensional boundary)

### Compressible Navier–Stokes equations

Also: Isentropic compressible Navier–Stokes equations; Barotropic Navier–Stokes system.  
For a density ρ and velocity u, the isentropic compressible Navier–Stokes equations are ∂_tρ+div(ρu)=0 and ∂_t(ρu)+div(ρu⊗u)+∇p(ρ)=μΔu+(μ+λ)∇div u, with a pressure law p and constant Lamé viscosity coefficients μ>0 and λ. A condition on λ must be stated, e.g. 2μ+λ>0 (ellipticity of the Lamé operator) or the physical 2μ+nλ≥0.

Built on: Polytropic pressure law; Compressible Euler equations.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HyperbolicSystemsOfConservationLaws §10.1 Symmetric hyperbolic–parabolic systems](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicSystemsOfConservationLaws) (narrower).  
Status of the work: planned for HyperbolicSystemsOfConservationLaws, after §10.1.  
Needed by 1 paper (not checked):

- [Tristan Buckmaster, Gonzalo Cao-Labora, Javier Gómez-Serrano, *Smooth imploding solutions for 3D compressible fluids*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.12): as Isentropic compressible Navier–Stokes equation (R³, p=ρ^γ/γ, density-independent μ₁>0, μ₂ with 2μ₁+μ₂>0)

### Conditional expectation onto an operator subalgebra

Also: Conditional expectation (von Neumann algebras); Projection of norm one; Faithful normal conditional expectation.  
For a C*-subalgebra B⊂A, a conditional expectation is a linear projection E:A→B onto B of norm one; by Tomiyama's theorem it is then positive, completely positive and B-bimodular, E(bxb′)=bE(x)b′, and in the unital case a unital positive B-bimodular projection onto B is one. For von Neumann algebras one adds, when stated, that E be normal (ultraweakly continuous) and faithful (E(x*x)=0 implies x=0).

Built on: Ultraweak topology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FreeProbability §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeProbability) (narrower); [VonNeumannAlgebras §13.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same).  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Conditional expectation (von Neumann algebras) (von Neumann subalgebra N⊂M, with normal and faithful as qualifiers)

### Conformal dimension

Also: Quasisymmetric conformal dimension.  
The conformal dimension of a metric space X is the infimum, in [0,∞], of the Hausdorff dimensions of the metric spaces quasisymmetrically homeomorphic to X. The Ahlfors-regular conformal dimension restricts the infimum to Ahlfors-regular spaces.

Built on: Quasisymmetric map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quasiconformal geometry of metric spaces: quasisymmetric invariants, conformal dimension and uniform domains.  
Needed by 1 paper (not checked):

- [Ilia Binder, Hrant Hakobyan, Wen-Bo Li, *Conformal dimension of the Brownian graph*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0059): as Conformal dimension (ordinary version, no Ahlfors regularity)

### Conformal net

Also: Local conformal net on S¹; Diffeomorphism covariant net; Möbius covariant net.  
A conformal net assigns to every nonempty non-dense open interval I⊂S¹ a von Neumann algebra A(I) on a fixed separable Hilbert space H₀ with: isotony (I₁⊂I₂ ⇒ A(I₁)⊂A(I₂)); locality (A(I₁),A(I₂) commute for disjoint intervals); covariance under a strongly continuous projective unitary representation U of Diff₊(S¹), restricting to a unitary representation of PSU(1,1), with U(g)A(I)U(g)*=A(gI) and U(g)∈A(I) when g fixes the complement of I pointwise; positivity of the generator of rotations; and a unique (up to phase) U-invariant unit vector Ω that is cyclic for the algebras A(I). A Möbius covariant net asks covariance only under PSU(1,1).

Built on: Diffeomorphism group of the circle; Möbius transformation; Projective unitary representation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Conformal net (diffeomorphism covariant local nets on S¹)

### Conformal net of a strongly local vertex operator algebra

Also: A_V; CKLW net.  
For a strongly local unitary VOA V with Hilbert-space completion H₀, A_V(I) is the von Neumann algebra on H₀ generated by the closed smeared vertex operators Y(v,f), v∈V homogeneous, f∈C_c^∞(I). With the positive-energy representation of Diff₊(S¹) integrating the Virasoro action and the vacuum Ω, I↦A_V(I) is a conformal net (Carpi–Kawahigashi–Longo–Weiner).

Built on: Strongly local vertex operator algebra; Conformal net; Energy bounds.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Conformal net of a strongly local vertex operator algebra (general)

### Conformally rigid circle domain

Also: Conformal rigidity; Rigid circle domain.  
A circle domain D is conformally rigid if every conformal homeomorphism of D onto a circle domain is the restriction of a Möbius transformation. When ∞∈D is fixed and the maps are normalised at ∞, the allowed transformations reduce to affine maps.

Built on: Circle domain; Möbius transformation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ConformalMapping, after §5.1.  
Needed by 1 paper (not checked):

- [Christina Karafyllia, Dimitrios Ntalampekos, *Uniformization of Gromov hyperbolic domains by circle domains*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0076): as Conformal rigidity (general (uniqueness clause of Koebe-type uniformization))

### Continuous core of a von Neumann algebra

Also: Continuous core; Core c(M); Noncommutative flow of weights; Core of an inclusion with expectation.  
For a von Neumann algebra M with a normal semifinite faithful weight φ, the continuous core is c(M)=M⋊_{σ^φ}R with its canonical normal semifinite faithful trace τ and the dual action θ of R^*_+ scaling it, τ∘θ_λ=λ^{-1}τ; by Connes' cocycle theorem it is independent of φ up to canonical isomorphism, and M is the fixed-point algebra of θ. For an inclusion N⊂M with a faithful normal conditional expectation E, the trace-preserving equivariant embedding c(N)⊂c(M) that is the identity on N and sends φ^{it} to (φ∘E)^{it} is the core of the inclusion.

Built on: Von Neumann crossed product; Modular automorphism group; Normal semifinite faithful weight; Conditional expectation onto an operator subalgebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §Layer 11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same); [NoncommutativeIntegration §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeIntegration) (narrower).  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Core of a von Neumann algebra (faithful normal states or n.s.f. weights, with trace and trace-scaling action); Core of an inclusion with expectation (inclusion version c_E(N)⊂c(M) for an inclusion with expectation)

### Convex body

Also: Convex domain (closed); Solid convex set.  
A convex body in R^n is a closed convex set with nonempty interior. Most texts also require compactness, and some (e.g. Schneider) instead define it as a nonempty compact convex set without the interior condition.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IntegralGeometryOfConvexBodies §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralGeometryOfConvexBodies) (narrower).  
Status of the work: planned for ConvexAnalysisAndDuality, after §1.1.  
Needed by 1 paper (not checked):

- [Daniel Azagra, Marjorie Drake, Piotr Hajłasz, *\(\mathbf{C^{2}}\)-Lusin approximation of strongly convex functions*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01252-6): as Convex body (closed convex with nonempty interior, possibly unbounded)

### Convex order

Also: Convex stochastic order; Convex dominance; Choquet order.  
For Borel probability measures μ,ρ on R^d with finite first moments, μ is smaller than ρ in the convex order, μ≼_cρ, if ∫φdμ≤∫φdρ for every convex φ:R^d→R; the integrals are well defined in (−∞,∞] because convex functions have affine minorants. The relation implies equal barycentres and is a partial order on such measures.

Built on: Barycentre of a probability measure.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MeansMajorizationAndDiscreteInequalities §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MeansMajorizationAndDiscreteInequalities) (narrower).  
Status of the work: planned for StochasticOrders, after §4.2.  
Needed by 1 paper (not checked):

- [Karol Bołbotowski, Guy Bouchitté, *KANTOROVICH–RUBINSTEIN DUALITY THEORY FOR THE HESSIAN*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0065): as Convex order (laws on R^d with finite first moments, finite-valued convex test functions)

### Corkscrew condition

Also: Interior corkscrew condition; Exterior corkscrew condition; Two-sided corkscrew condition; Corkscrew domain.  
An open set Ω⊂R^{n+1} satisfies the (interior) corkscrew condition if there is c∈(0,1) such that for every x∈∂Ω and every 0<r<diam(∂Ω) (all r>0 for unbounded boundaries, or another fixed upper scale) some ball B(y,cr) is contained in B(x,r)∩Ω. The exterior corkscrew condition is the same condition for R^{n+1}∖Ω̄, and the two-sided condition requires both with a common constant.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: harmonic measure on rough domains: corkscrews, Harnack chains, NTA, chord-arc and John domains.  
Needed by 1 paper (not checked):

- [Mihalis Mourgoglou, Xavier Tolsa, *The regularity problem for the Laplace equation in rough domains*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0044): as Corkscrew condition (interior, scales 0<r<2diam(Ω), all r>0 for unbounded Ω); Two-sided corkscrew condition (two-sided: Ω and its exterior with uniform constants)

### Corner of a Jordan curve

Also: Corner; Corner of opening angle πα; Interior opening angle.  
Let η=f(T) be a Jordan curve, f the conformal map of the disc onto its interior extended to the closure. η has a corner at w=f(e^{it}) of interior opening angle πα, 0<α<2, if there is β∈R with arg(f(e^{i(t+s)})−w)→β as s→0⁺ and →β+πα as s→0⁻ (continuous branches); this does not depend on the conformal map, α=1 meaning a tangent and the exterior angle being π(2−α).

Built on: Riemann map.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ConformalMapping §6.1 Orientation, turning and sector data of a simple polygon](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/ConformalMapping) (narrower).  
Status of the work: planned for ConformalMapping, after §6.1.  
Needed by 1 paper (not checked):

- [Kurt Johansson, Fredrik Viklund, *Coulomb gas and the Grunsky operator on a Jordan domain with corners*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01417-5): as Corner of a Jordan curve (0<α<2 with α≠1 (angle π excluded))

### Corrector

Also: First-order corrector; φ_e; Cell problem solution; Stationary gradient field ∇φ_e.  
For a stationary random (or periodic) uniformly elliptic coefficient field a on R^d and e∈R^d, the first-order corrector is a random function φ_e∈H¹_loc(R^d) whose gradient ∇φ_e is a stationary random field with mean zero and finite second moment, and which weakly solves −∇·a(e+∇φ_e)=0 in R^d, so that x↦e·x+φ_e(x) is a-harmonic. It is unique up to an additive random constant; in the periodic case it is the periodic solution of the cell problem.

Built on: Stationary random field; Weak solution of a divergence-form elliptic equation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: partial differential equations: nonlocal operators with jump kernels, elliptic homogenization, the hyperbolic Yang–Mills equation and soliton resolution for critical waves.  
Needed by 1 paper (not checked):

- [Scott Armstrong, Tuomo Kuusi, *Renormalization group and elliptic homogenization in high contrast*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01370-9): as First-order corrector (Z^d-stationary gradient, possibly degenerate a, φ_e∈H¹_{s,loc})

### Coulomb gas partition function

Also: Partition function of the two-dimensional Coulomb gas; β-ensemble partition function; Log-gas partition function.  
For a domain D⊂C (hard wall), n≥1 and inverse temperature β≥0, the planar Coulomb (log-)gas partition function is Z_{n,β}(D)=(1/n!)∫_{D^n}∏_{k<l}|z_k−z_l|^β d²z_1⋯d²z_n with Lebesgue area measure; more generally the area measure is replaced by a confining weight, and some authors omit 1/n!. For β=2 Andreief's identity gives Z_{n,2}(D)=det(∫_Dz^{k−1}conj(z)^{l−1}d²z)_{k,l≤n}.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CoulombAndRieszGases §2.2 The large deviation principle](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CoulombAndRieszGases); [RandomMatrices §9.2 Beta gases and the logarithmic energy](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices).  
Status of the work: planned for CoulombAndRieszGases, after §2.2.  
Needed by 1 paper (not checked):

- [Kurt Johansson, Fredrik Viklund, *Coulomb gas and the Grunsky operator on a Jordan domain with corners*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01417-5): as Planar Coulomb gas partition function (β=2, hard wall on a Jordan domain, Lebesgue measure, factor 1/n!; free energy log Z_n)

### Countably decomposable von Neumann algebra

Also: σ-finite von Neumann algebra.  
A von Neumann algebra is countably decomposable (σ-finite) if every family of mutually orthogonal nonzero projections in it is countable; equivalently it admits a faithful normal state.

Built on: State on a C*-algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §V4.Core](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same).  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Countably decomposable von Neumann algebra (general)

### Critical one-frequency cocycle

Also: Critical cocycle; Critical energy; Critical regime.  
An analytic one-frequency SL(2,R) cocycle that is not uniformly hyperbolic is critical in Avila's sense if its Lyapunov exponent vanishes but it is not subcritical, equivalently L=0 and acceleration ω>0. An energy E in the spectrum is critical if its Schrödinger cocycle is.

Built on: Lyapunov exponent; Acceleration of an analytic cocycle; Subcritical one-frequency cocycle; Uniformly hyperbolic cocycle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SubadditiveAndMultiplicativeErgodicTheorems, after §4.2.  
Needed by 1 paper (not checked):

- [Lingrui Ge, Svetlana Jitomirskaya, Jiangong You, Qi Zhou, *Multiplicative Jensen’s formula and quantitative global theory of one-frequency Schrödinger operators*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10019): as Critical energy (energy E in the spectrum with L(E)=0 and ω(E)>0)

### Critical value of a holomorphic map

Also: Branched value; Branch value; Critical value.  
For a nonconstant holomorphic map f:X→Y between Riemann surfaces (e.g. Y=Ĉ), a point x∈X is a critical (branch) point if the local degree of f at x is at least 2, i.e. f′(x)=0 in local coordinates, and w∈Y is a critical (branched) value if w=f(x) for some critical point x.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BelyiMaps §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (same).  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, Lasse Rempe, *Non-compact Riemann surfaces are equilaterally triangulable*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01375-4): as Branched value (maps X→Ĉ)

### Cube complex

Also: Cubical complex; Cubed complex.  
A cube complex is a cell complex obtained from a disjoint union of Euclidean unit cubes [0,1]^n, of possibly varying dimensions, by gluing along faces via isometries. It carries the induced piecewise Euclidean length metric.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CombinatorialHeegaardFloer §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer); [GeometricTopology §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [ClassifyingSpaces §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassifyingSpaces).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Michael Magee, Joe Thomas, *Strongly convergent unitary representations of right-angled Artin groups*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0048): as Cube complex (general)

### Cumulant-generating functional

Also: Log-Laplace functional.  
For a random measure Ξ, the cumulant-generating functional is K(h)=log E exp(∫h dΞ), on test functions for which this expectation is finite. For a point process its expansion in powers of exp(h)−1 uses factorial cumulant measures, and a chosen intensity μ may be used to normalize K by μ^{-1}.

Built on: Factorial cumulant.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ShotNoiseAndCampbellTheorem §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShotNoiseAndCampbellTheorem); [ShotNoiseAndCampbellTheorem §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShotNoiseAndCampbellTheorem).  
Status of the work: planned for SpatialPointProcessFoundations, after §4.2.  
Needed by 1 paper (not checked):

- [Thierry Bodineau, Isabelle Gallagher, Laure Saint-Raymond, Sergio Simonella, *Statistical dynamics of a hard sphere gas: fluctuating Boltzmann equation and large deviations*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.3): as Cumulant-generating functional (μ_ε^{-1} log-Laplace functional of the particle-path counting measure)

### Cuntz algebra

Also: O_n; O₂; O_∞.  
For 2≤n<∞ the Cuntz algebra O_n is the universal unital C*-algebra generated by isometries s₁,…,s_n with ∑_i s_is_i*=1; O_∞ is the universal unital C*-algebra generated by isometries s₁,s₂,… with s_i*s_j=δ_ij1 (hence ∑_{i≤n}s_is_i*≤1 for every n). These algebras are simple, purely infinite and nuclear, and do not depend on the chosen generators. For an infinite-dimensional separable Hilbert space H, O_H≅O_∞ is generated by a linear isometric map s:H→O_H with s(ξ)*s(η)=⟨ξ,η⟩1.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [OperatorAlgebraDynamics §D6.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (narrower); [OperatorKTheory §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (narrower).  
Status of the work: defined in OperatorAlgebraDynamics §D6.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Cuntz algebra (O₂ and O_∞)

### Cuntz pair

Also: Quasi-homomorphism; Kasparov quasi-homomorphism; Equivariant Cuntz pair.  
For C*-algebras A,B, a Cuntz pair from A to B is a pair of *-homomorphisms φ,ψ:A→M(B⊗K) with φ(a)−ψ(a)∈B⊗K for all a∈A. In the G-equivariant setting φ and ψ are the algebra parts of cocycle representations (φ,u),(ψ,v) from (A,α) to (M(B⊗K),β⊗id_K), with in addition u_g−v_g∈B⊗K for all g. Homotopy classes of Cuntz pairs give the Cuntz picture of KK(A,B) (resp. KK^G) for separable A and σ-unital B.

Built on: Cocycle morphism; Minimal C*-tensor product; Compact Hilbert-module operator; Strict topology.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [OperatorKTheory §6.3 The KK-category, split exactness and quasihomomorphisms](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (narrower).  
Status of the work: planned for OperatorKTheory, after §7.1.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Equivariant Cuntz pair (G-equivariant pairs of cocycle representations, separable A, σ-unital B)

### Cuntz semigroup

Also: Cu(A); Complete Cuntz semigroup; W(A).  
The Cuntz semigroup Cu(A) of a C*-algebra A is the set of Cuntz equivalence classes of positive elements of A⊗K, with addition [a]+[b]=[a⊕b] (orthogonal sum through an isomorphism M_2(K)≅K) and the order induced by Cuntz subequivalence; it is a positively ordered abelian monoid satisfying the axioms of an abstract Cu-semigroup. The original W(A) uses M_∞(A) instead of A⊗K.

Built on: Cuntz subequivalence; Stabilization of a C*-algebra.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CStarClassification §4.1 Cuntz subequivalence](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarClassification).  
Status of the work: planned for CStarClassification, after §4.1.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Cuntz semigroup (general)

### Cuntz subequivalence

Also: Cuntz comparison; a≾b; Cuntz equivalence.  
For positive elements a,b of a C*-algebra B, a is Cuntz subequivalent to b, a≾b, if there is a sequence (v_n) in B with ‖v_n*bv_n−a‖→0; a and b are Cuntz equivalent if a≾b and b≾a. Positive matrices over A are compared in A⊗K or M_∞(A).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CStarClassification §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarClassification) (same).  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Cuntz subequivalence (B=A⊗K)

### Cuntz sum

Also: Cuntz addition.  
Given isometries t₁,t₂ in M(B⊗K) with t₁t₁*+t₂t₂*=1 (fixed by β⊗id_K in the equivariant case), the Cuntz sum of *-homomorphisms φ,ψ:A→M(B⊗K) is (φ⊕ψ)(a)=t₁φ(a)t₁*+t₂ψ(a)t₂*; cocycles are added by the same formula and Cuntz pairs componentwise. On homotopy classes the result does not depend on the choice of t₁,t₂.

Built on: Cuntz pair; Homotopy of Cuntz pairs; Cuntz algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CStarClassification §7.1 Full and image-full homomorphisms; Cuntz sums](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarClassification) (narrower).  
Status of the work: planned for OperatorKTheory, after §7.1.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Cuntz sum (equivariant pairs of cocycle representations)

### Current operator

Also: Charge current across a hyperplane.  
For a Hamiltonian H and a switch function Λ, the current operator across the hypersurface where Λ switches is J=i[H,Λ], the Heisenberg time derivative of Λ; sign conventions vary.

Built on: Switch function.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete ergodic and quasi-periodic Schrödinger operators.  
Needed by 1 paper (not checked):

- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Current operator (current across x₁=0, J=i[H,Λ₁])

### Curvature form

Also: Field strength; Curvature tensor.  
The curvature of a connection A is the adjoint-bundle-valued two-form F=dA+(1/2)[A∧A]. In coordinates F_αβ=∂_αA_β−∂_βA_α+[A_α,A_β], with weak derivatives when needed; the connection is flat when F=0.

Built on: Connection form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [YangMillsConnectionsAndCaloricGauge §6.4 The instanton number for `SU(2)`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge); [YangMillsConnectionsAndCaloricGauge §3.1 Rough bundles, connections and curvature](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge); [GeometricWaveEquations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricWaveEquations).  
Status of the work: defined in YangMillsConnectionsAndCaloricGauge §6.4.  
Needed by 1 paper (not checked):

- [Sung-Jin Oh, Daniel Tataru, *The threshold conjecture for the energy critical hyperbolic Yang–Mills equation*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.1): as Curvature form (weak spatial or spacetime connection)

### Curvilinear corner

Also: Corner point; Corner; Angled crest.  
A point z_* of a closed Lipschitz curve Γ is a curvilinear corner if Γ is C^{1,λ} (or C^k) up to z_* on each side, with one-sided unit tangents that are distinct; the interior opening angle A∈(0,2π)∖{π} is measured inside the domain bounded by Γ.

Built on: Hölder space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EllipticProblemsOnNonsmoothDomains §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticProblemsOnNonsmoothDomains) (narrower).  
Status of the work: planned for EllipticProblemsOnNonsmoothDomains, after §4.2.  
Needed by 1 paper (not checked):

- [Diego Córdoba, Alberto Enciso, Nastasia Grubic, *Finite-time singularity formation for angle-crested water waves*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0063): as Curvilinear corner (one corner with opening 0<A_c<π/2, C^{1,λ} arcs; periodic variant modulo horizontal translation)

### Darboux transformation

Also: Bäcklund transformation; Dressing transformation.  
Given a Lax operator L(u) (e.g. Zakharov–Shabat) and a solution ψ of L(u)ψ=zψ, a Darboux transformation produces a new potential v and a first-order operator D with L(v)D=DL(u) whose kernel contains ψ (and its symmetry partner at z̄). It adds the eigenvalues z, z̄ or removes them if ψ is an eigenfunction, and maps solutions of the associated integrable flows to solutions.

Built on: Dirac system; Generalized eigenfunction.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SpecialFunctionsOrthogonalPolynomialsGeneral §6.7 The Darboux factorization of the Jacobi matrix](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsOrthogonalPolynomialsGeneral) (narrower).  
Status of the work: planned for IntegrableDispersiveEquations, after §9.4.  
Needed by 1 paper (not checked):

- [Herbert Koch, Daniel Tataru, *Multisolitons for the cubic NLS in 1-d and their stability*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00148-8): as Bäcklund transformation (focusing Zakharov–Shabat at z∈C₊ with partner (ψ̄₂,−ψ̄₁); v=B(u,z,ψ))

### Data-to-solution map

Also: Solution map; Nonlinear flow map; Solution operator; Φ(t,u₀).  
For an evolution equation whose Cauchy problem has, for every datum u₀ in a class X₀, a unique solution in a specified class on an interval I(u₀)∋0, the data-to-solution map sends (t,u₀) with t∈I(u₀) to u(t) (or u₀ to the trajectory in C(I;X)). When all solutions are global it is a map R×X₀→X₀, a group of nonlinear maps for autonomous equations; well-posedness is the continuity of this map in specified topologies, and well-posedness in a larger space X in the extension sense asks that it extend continuously from smooth data to X.

Built on: Cauchy data.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FourierRestrictionSpacesAndKdV §4.2 Nonlinear equations in restriction spaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierRestrictionSpacesAndKdV) (narrower); [PDE §6.2 Galerkin existence for linear parabolic equations (F25)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (narrower).  
Status of the work: planned for PDE, after §6.2.  
Needed by 1 paper (not checked):

- [Rowan Killip, Thierry Laurens, Monica Vişan, *Sharp well-posedness for the Benjamin–Ono equation*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01250-8): as Data-to-solution map (Benjamin–Ono on R and on T: global map R×H^∞→H^∞ for real data)

### Defining function

Also: Boundary defining function; Local defining function.  
For a domain D in a manifold such as C^n and a boundary point p, a local C^k defining function is a real C^k function ρ on a neighbourhood U of p with D∩U={ρ<0}, ∂D∩U={ρ=0} and dρ≠0 on ∂D∩U; a global defining function has U a neighbourhood of the closure of D.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [RiemannianManifoldsWithConvexBoundary §1.3 Boundary defining functions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (narrower); [RiemannianManifoldsWithConvexBoundary §3.3 Defining functions on the collar extension and the double](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (narrower).  
Status of the work: defined in RiemannianManifoldsWithConvexBoundary §1.3.  
Needed by 1 paper (not checked):

- [Nikhil Savale, Ming Xiao, *Kähler–Einstein Bergman metrics on pseudoconvex domains of dimension two*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0071): as Boundary defining function (smooth, negative inside)

### Deflection angle

Also: Scattering angle; Classical deflection angle as a function of impact parameter; Classical differential cross-section.  
For two particles interacting through a repulsive central potential φ(r), with relative speed u and impact parameter p, the deflection angle of the relative velocity is θ(p,u)=π−2∫_{r₀}^∞ p dr/(r²√(1−p²/r²−4φ(r)/u²)) for two unit masses (reduced mass 1/2), r₀ being the distance of closest approach (largest zero of the radicand). The associated collision kernel B(u,cosθ) is defined by B(u,cosθ)sin^{d−2}θ dθ=u p^{d−2}dp, i.e. u times the classical differential cross-section.

Built on: Collision measure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for IntegrableSystems, after §4.2.  
Needed by 1 paper (not checked):

- [Cyril Imbert, Luis Silvestre, Cédric Villani, *On the monotonicity of the Fisher information for the Boltzmann equation*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01376-3): as Deflection angle in classical two-body scattering (any dimension d≥2; used to define inverse power-law collision kernels)

### Degree of a loop in SL(2,R)

Also: deg(A); Topological degree of a cocycle conjugacy; Degree of a map T→SL(2,R).  
Every continuous A:T→SL(2,R) is homotopic to x↦R_{nx} for a unique n∈Z, the degree deg A. Equivalently, n is the class of A in π₁(SL(2,R))≅Z, since SL(2,R) deformation retracts onto SO(2).

Built on: Rotation matrix.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicTopology, after §1.6.  
Needed by 1 paper (not checked):

- [Rui Han, Wilhelm Schlag, *Nonperturbative localization on the strip and Avila’s almost reducibility conjecture*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10038): as Degree of a map from the circle to SL(2,R) (continuous conjugacies of SL(2,R) cocycles)

### Density operator

Also: Density matrix; Mixed state; Quantum state.  
A density operator on a complex Hilbert space H is a positive semidefinite trace-class operator ρ with tr ρ=1. By the spectral theorem ρ=Σ_jp_j|ψ_j⟩⟨ψ_j| with p_j≥0, Σ_jp_j=1 and (ψ_j) orthonormal; ρ is a pure state when it is a rank-one projection.

Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [QuantumFoundations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumFoundations) (same); [TraceInequalitiesAndQuantumEntropy §States and channels.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TraceInequalitiesAndQuantumEntropy) (narrower).  
Status of the work: defined in QuantumFoundations (Conventions).  
Needed by 1 paper (not checked):

- [Fabio Nicola, Federico Riccardi, Paolo Tilli, *The Wehrl-type entropy conjecture for symmetric SU(N) coherent states: Cases of equality and stability*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0070): as Density operator (finite-dimensional H)

### Density property

Also: Fibered density property; Fibred density property.  
A complex manifold Y has the density property if the Lie algebra generated by the C-complete holomorphic vector fields on Y is dense, in the compact-open topology, in the Lie algebra of all holomorphic vector fields on Y. For a holomorphic submersion π:Y→B the fibered density property asks the same for vertical fields (those annihilating π*O_B); the absolute notion is the case of a point base. The volume density property is a separate variant.

Built on: Complete holomorphic vector field; Holomorphic vector field; Holomorphic submersion.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Density property (absolute, no volume condition); Fibered density property (fibered version for vertical fields of a holomorphic submersion, imposed locally over the base)

### Determinate measure

Also: Determinate Hamburger moment problem; Moment determinacy; Moment-determinate measure.  
A positive Borel measure μ on R with all moments ∫t^n dμ finite is (Hamburger) determinate if every positive Borel measure on R with the same moments equals μ; otherwise it is indeterminate.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [JacobiOperatorsAndIndeterminateMomentProblems §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobiOperatorsAndIndeterminateMomentProblems) (narrower).  
Status of the work: planned for HankelFormsAndRealMomentProblems, after §2.2.  
Needed by 1 paper (not checked):

- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Determinate Hamburger moment problem (finite positive measures on R, no support or exponential-moment assumption)

### Diagonal operator

Also: Diagonal operator with respect to a basis; Diagonal multiplier.  
For a Banach space X with a Schauder basis (d_γ), a bounded operator D on X is diagonal with respect to the basis if Dd_γ=λ_γd_γ for every γ, for scalars λ_γ. Boundedness is part of the requirement: for a conditional basis a bounded scalar family need not define a bounded operator, whereas for an unconditional basis every bounded family does.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SNumbers §SN-E04 Diagonal operators, same exponent](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SNumbers) (narrower).  
Status of the work: planned for BanachSpaceTheory, after §3.3.  
Needed by 1 paper (not checked):

- [Pavlos Motakis, *Separable spaces of continuous functions as Calkin algebras*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1024): as Diagonal operator (Schauder basis of a Bourgain–Delbaen space)

### Diffeomorphism group of the circle

Also: Diff₊(S¹); Orientation-preserving diffeomorphism group of the circle; Universal cover of Diff₊(S¹).  
Diff₊(S¹) is the group of orientation-preserving C^∞ diffeomorphisms of the circle with the C^∞ topology, a Fréchet Lie group whose Lie algebra is the smooth vector fields on S¹. One also uses its universal cover, central extensions by T arising from projective representations, and the subgroups Diff_I(S¹) of diffeomorphisms fixing the complement of an interval I pointwise.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricTopology §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for GeometricTopology, after §3.1.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Group of orientation-preserving diffeomorphisms of the circle (with universal cover, central extension G_A and local subgroups Diff_I(S¹))

### Diffraction measure

Also: Diffraction; Diffraction spectrum.  
For a point set or measure with autocorrelation γ, the diffraction measure is the distributional Fourier transform γ̂, a positive translation-bounded measure because γ is positive definite. Its support is the diffraction spectrum and its atoms are the Bragg peaks.

Built on: Autocorrelation measure; Schwartz distribution.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Lior Alon, Mario Kummer, Pavel Kurasov, Cynthia Vinzant, *Higher dimensional Fourier quasicrystals from Lee–Yang varieties*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01307-8): as Diffraction measure (point sets; support as complement of the largest open null set)

### Dimension drop algebra

Also: Prime dimension drop algebra; Z_{p,q}.  
For integers p,q≥1, the dimension drop algebra is Z_{p,q}={f∈C([0,1],M_p⊗M_q): f(0)∈M_p⊗1, f(1)∈1⊗M_q}. It is prime if gcd(p,q)=1, in which case it has no projections other than 0 and 1.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CStarAlgebras §2.10 Endpoint matrix algebras and their primitive spaces (C2.10)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarAlgebras) (narrower).  
Status of the work: planned for CStarAlgebras, after §2.10.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Dimension drop algebra (general, prime case)

### Dimension function of a quasitrace

Also: d_τ; Rank function; Dimension function of a trace.  
For a 2-quasitrace or tracial state τ on A, extended to (A⊗K)_+ by τ⊗Tr with values in [0,∞], the associated dimension function is d_τ(a)=lim_{n→∞}τ(a^{1/n}) for positive a. It is monotone for Cuntz subequivalence and generalizes the rank of a positive matrix.

Built on: 2-quasitrace; Tracial state; Stabilization of a C*-algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TracesOnCStarAlgebras, after §1.3.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Dimension function of a trace (traces and quasitraces on A⊗K)

### Dirac scattering coefficient

Also: Scattering coefficient; Dirac scattering function.  
For a real locally integrable half-line potential f, let G(t,z) solve G′=[[0,e^{−2izt}f(t)],[e^{2izt}f(t),0]]G with G(0,z)=I, and set a(t,z)=G₂₂(t,z), b(t,z)=G₂₁(t,z). Equivalently, for the Dirac fundamental matrix M=[[A,B],[C,D]], put E=A−iC, Ẽ=B−iD and a=e^{itz}(E+iẼ)/2, b=e^{itz}(E−iẼ)/2; G=[[a#,b#],[b,a]] with h#(z)=conjugate(h(conjugate(z))).

Built on: Dirac system; Fundamental matrix.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiracScatteringAndNonlinearFourierTransform §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiracScatteringAndNonlinearFourierTransform) (wider).  
Needed by 1 paper (not checked):

- [Alexei Poltoratski, *Pointwise convergence of the non-linear Fourier transform*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.4): as Scattering coefficient (real potential and the a,b normalization used by the half-line transform)

### Direct integral of Hilbert spaces

Also: Direct integral of operators; Decomposable operator; Fibered operator; Floquet–Bloch decomposition.  
Given a σ-finite measure space (Ω,μ) and a measurable field k↦H(k) of separable Hilbert spaces, the direct integral ∫^⊕_ΩH(k)dμ(k) is the Hilbert space of classes of measurable sections F with ∫‖F(k)‖²dμ<∞; for a constant fiber H it is L²(Ω;H). An essentially bounded measurable field of operators A(k) defines the decomposable operator (AF)(k)=A(k)F(k), and an operator decomposes as ∫^⊕A(k)dk if it is unitarily equivalent to one.

Built on: Bochner space.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [VonNeumannAlgebras §V4.0.Fields — Hilbert and operator fields.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Status of the work: defined in VonNeumannAlgebras §V4.0.Fields.  
Needed by 1 paper (not checked):

- [Alexander Pushnitski, Alexander Sobolev, *Hankel operators with band spectra and elliptic functions*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0043): as Direct integral of operators (constant fiber ℓ²(Z), Ω=[−ω/2,ω/2), trace-norm continuous fibers)

### Directional maximal operator

Also: Geometric directional maximal operator; M_Ω; Kakeya-type maximal operator along directions.  
For a set Ω of directions in the plane and locally integrable f on R², M_Ωf(x)=sup_R |R|^{-1}∫_R|f|, the supremum over rectangles R containing x whose longest side points in a direction of Ω; the value +∞ is allowed.

Built on: Rectangle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ProjectionsSlicesAndKakeya, after §5.3.  
Needed by 1 paper (not checked):

- [Paul Hagelstein, Blanca Radillo-Murguia, Alexander Stokolos, *Probabilistic construction of Kakeya-type sets in R2 associated to separated sets of directions*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0025): as Directional maximal operator (open rectangles containing x (not necessarily centred), directions given by slopes)

### Dirichlet Green function

Also: Dirichlet Green kernel; Green's function of the Dirichlet problem.  
For a domain Ω⊂R^n, the Dirichlet Green function is G_Ω(x,y)=Φ(x−y)−h_y(x), where Φ is the fundamental solution of Δ and h_y is harmonic in Ω with boundary values Φ(·−y), so that Δ_xG_Ω(·,y)=δ_y in Ω and G_Ω(·,y)=0 on ∂Ω; on unbounded domains a normalization at infinity is prescribed. It is the integral kernel of the inverse Dirichlet Laplacian; on the half-plane it is the logarithmic kernel minus its reflected image, and kernels for −Δ differ by a sign.

Built on: Inverse Dirichlet Laplacian; Dirichlet boundary condition; Schwartz distribution.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [CapacityAndFinePotentialTheory §2.1 Greenian sets and the Green function](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CapacityAndFinePotentialTheory) (wider).  
Status of the work: defined in CapacityAndFinePotentialTheory §2.1.  
Needed by 1 paper (not checked):

- [Andrej Zlatoš, *Maximal double-exponential growth for the Euler equation on the half-plane*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01374-5): as Dirichlet Green function (planar domains including the half-plane, kernel for Δ)

### Discrete Laplacian

Also: Lattice Laplacian; Graph Laplacian of Z^d.  
On ℓ²(Z^d), (Δψ)(x)=∑_{|y−x|=1}(ψ(y)−ψ(x)); −Δ is bounded and nonnegative with spectrum [0,4d]. Some authors call the adjacency operator ψ↦∑_{|y−x|=1}ψ(y) the discrete Laplacian; the two differ by 2d·I.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [FiniteDifferenceStabilityAndMethodOfLines §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteDifferenceStabilityAndMethodOfLines) (narrower).  
Status of the work: defined in FiniteDifferenceStabilityAndMethodOfLines §5.2.  
Needed by 1 paper (not checked):

- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Discrete Laplacian (d=1, with the diagonal term −2ψ(x))

### Discrete probability-measure-preserving groupoid

Also: Discrete pmp groupoid; Discrete measured groupoid; Countable measured groupoid.  
A discrete pmp groupoid is a groupoid 𝒢 whose arrow space and unit space 𝒢⁽⁰⁾ are standard Borel spaces, with Borel structure maps and countable source and target fibres, together with a probability measure μ on 𝒢⁽⁰⁾ such that every Borel bisection induces a measure-preserving partial bijection between its source and target sets. Countable pmp equivalence relations and pmp actions of countable groups (via the transformation groupoid) are examples.

Built on: Bisection.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VonNeumannAlgebras, after §11.15.  
Needed by 1 paper (not checked):

- [Milan Donvil, Stefaan Vaes, *\(\mathrm{W}^{*}\)-Superrigidity for cocycle twisted group von Neumann algebras*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01320-5): as Discrete probability-measure-preserving groupoid (no ergodicity or principality assumed)

### Discrete Schrödinger operator

Also: One-dimensional discrete Schrödinger operator; Jacobi matrix with unit off-diagonal; Lattice Schrödinger operator.  
For a bounded real potential V:Z→R, the discrete Schrödinger operator on ℓ²(Z) is (Hψ)(n)=ψ(n+1)+ψ(n−1)+V(n)ψ(n), a bounded self-adjoint operator; versions on ℓ²(Z^d) sum over nearest neighbours. It is the lattice analogue of the index's Schrödinger operator, written here as Δ+V rather than −Δ+V.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [JacobiOperatorsAndIndeterminateMomentProblems §2.1 The minimal and maximal operators](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobiOperatorsAndIndeterminateMomentProblems) (narrower).  
Status of the work: planned for a new roadmap: discrete ergodic and quasi-periodic Schrödinger operators.  
Needed by 1 paper (not checked):

- [Artur Avila, Yoram Last, Mira Shamis, Qi Zhou, *On the abominable properties of the almost Mathieu operator with well-approximated frequencies*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0022): as Discrete Schrödinger operator (Z, bounded real potential)

### Domain deformation

Also: Deformation of a domain.  
A deformation of a smooth domain is a family of boundary embeddings γ_t of a fixed manifold, with prescribed regularity in t and the boundary variables, whose images bound domains Ω_t. It is trivial up to ambient isometry when Ω_t=I_t(Ω_0) for ambient isometries I_t; spectral rigidity in a class means that every isospectral deformation in that class is trivial.

Built on: Isospectrality; Smooth domain.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: spectral geometry of the Laplacian: the Steklov problem, isospectrality, extremal eigenvalues and nodal sets.  
Needed by 1 paper (not checked):

- [Hamid Hezari, Steve Zelditch, *One can hear the shape of ellipses of small eccentricity*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.4): as Deformation of a domain (C¹ parameter families of smooth planar domains in a C⁸ neighborhood)

### Dominating spray

Also: Dominating holomorphic spray.  
A holomorphic spray on a complex manifold Y is a holomorphic vector bundle p:E→Y with a holomorphic map s:E→Y satisfying s(0_y)=y for all y. It is dominating if for every y the differential of s at 0_y, restricted to the fibre E_y, maps E_y onto T_yY.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Dominating spray (general)

### Doubling measure

Also: Doubling condition.  
A Borel measure μ on a metric space is doubling if there is C≥1 with 0<μ(B(x,2r))≤Cμ(B(x,r))<∞ for every x and every r>0. Local versions require this only for radii below a fixed scale.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [RealVariableHarmonicAnalysis §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealVariableHarmonicAnalysis) (same).  
Status of the work: defined in RealVariableHarmonicAnalysis (Conventions).  
Needed by 1 paper (not checked):

- [Ilia Binder, Hrant Hakobyan, Wen-Bo Li, *Conformal dimension of the Brownian graph*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0059): as Doubling measure (global in the radius, open balls)

### Duchon–Robert dissipation measure

Also: Duchon–Robert distribution; D[u]; Anomalous dissipation measure; Defect distribution.  
For a weak solution (u,p) of the incompressible Euler equations with u∈L³_loc and p∈L^{3/2}_loc, D[u]=lim_{ℓ→0}¼∫∇φ_ℓ(z)·δ_zu|δ_zu|²dz, with δ_zu(x,t)=u(x+z,t)−u(x,t) and φ_ℓ=ℓ^{-n}φ(·/ℓ) for an even mollifier φ of unit mass, exists in the sense of distributions, does not depend on φ, and satisfies ∂_t(|u|²/2)+div((|u|²/2+p)u)=−D[u]. It is a non-negative Radon measure exactly when the local energy inequality holds.

Built on: Weak solution of the incompressible Euler equations; Distribution; Positive distribution.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings).  
Needed by 1 paper (not checked):

- [Vikram Giri, Hyunju Kwon, Matthew Novack, *The $L^3$-based strong Onsager theorem*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.4): as Duchon–Robert dissipation distribution (Euler on T³×(0,T))

### Dyadic cube

Also: Standard dyadic cube; Dyadic grid; D_δ(R^d); Dyadic δ-cube.  
For n∈Z, the standard dyadic cubes of side 2^{-n} in R^d are the half-open cubes ∏_{i=1}^d[k_i2^{-n},(k_i+1)2^{-n}), k∈Z^d; for fixed n they partition R^d, and any two dyadic cubes are either nested or disjoint. For δ=2^{-n} and P⊂R^d, D_δ(P) denotes the dyadic δ-cubes meeting P, and the dyadic covering number |P|_δ=#D_δ(P) is comparable, with constants depending only on d, to the covering number of P by δ-balls.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RealVariableHarmonicAnalysis §1.3 Dyadic cubes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealVariableHarmonicAnalysis); [PDE §2.1 The Hardy–Littlewood maximal function (B8)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE).  
Status of the work: planned for FractalGeometry, after §2.1.  
Needed by 1 paper (not checked):

- [Tuomas Orponen, Pablo Shmerkin, *Projections, Furstenberg sets, and the 𝐴𝐵𝐶 sum-product problem*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1073): as Dyadic cube (standard half-open dyadic cubes of R^d, together with D_δ(P) and the count |P|_δ)

### Eigenvalue of an operator

Also: Point spectrum; Eigenfunction; L² eigenvalue.  
For a linear operator T:D(T)⊂X→X on a complex Banach or Hilbert space, λ∈C is an eigenvalue if ker(T−λ)={u∈D(T): Tu=λu}≠{0}; its nonzero elements are eigenvectors (eigenfunctions), and the set of eigenvalues is the point spectrum σ_p(T)⊂σ(T). For differential operators an eigenfunction must lie in the operator domain, unlike a generalized eigenfunction.

Built on: Spectrum of an operator.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [UnboundedOperators §Layer 3: spectrum, spectral types, and pure-point approximation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators) (narrower).  
Status of the work: defined in UnboundedOperators (Layer 3).  
Needed by 1 paper (not checked):

- [Dong Li, Kai Yang, *The linearized cubic NLS has no embedded eigenvalue*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01419-3): as Eigenvalue of an unbounded operator (closed non-self-adjoint matrix operator on L²(R³;C²), eigenfunctions in L² (hence H²))

### Elastic binary collision

Also: Hard-sphere scattering law; Specular binary collision.  
For two smooth hard particles of masses m₁,m₂, contact normal ω, and velocities v,w, an elastic collision sends v to v−(2m₂/(m₁+m₂))((v−w)·ω)ω and w to w+(2m₁/(m₁+m₂))((v−w)·ω)ω. Positions remain fixed at impact; this is the frictionless normal reflection law conserving total momentum and kinetic energy.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [HardSphereDynamicsAndKineticLimits §2.1 The scattering map](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HardSphereDynamicsAndKineticLimits) (narrower).  
Status of the work: defined in HardSphereDynamicsAndKineticLimits §2.1.  
Needed by 1 paper (not checked):

- [Thierry Bodineau, Isabelle Gallagher, Laure Saint-Raymond, Sergio Simonella, *Statistical dynamics of a hard sphere gas: fluctuating Boltzmann equation and large deviations*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.3): as Elastic binary collision (equal-mass hard spheres)

### Elementary spherical function

Also: Harish-Chandra spherical function; φ_λ; Ξ=φ₀.  
For λ∈a*_C, the elementary spherical function is the bi-K-invariant joint eigenfunction φ_λ of D(G/K) with φ_λ(e)=1. Harish-Chandra's formula is φ_λ(g)=∫_K e^{(iλ−ρ)(H(gk))}dk. Moreover φ_λ=φ_{λ′} iff λ′∈Wλ.

Built on: Iwasawa decomposition; Half-sum of positive restricted roots; Algebra of invariant differential operators on a symmetric space; Restricted Weyl group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SpecialFunctionsGroupModels §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsGroupModels) (narrower); [SpecialFunctionsRankOneSymmetricSpaces §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsRankOneSymmetricSpaces) (narrower); [AutomorphicSpectralTheory §2.26](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Status of the work: planned for RealSemisimpleLieGroups, after §5.6.  
Needed by 1 paper (not checked):

- [Christopher Lutsko, Tobias Weich, Lasse L. Wolf, *Polyhedral bounds on the joint spectrum and temperedness of locally symmetric spaces*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2026-0003): as Elementary spherical function (convention φ_λ(g)=∫_K e^{−(λ+ρ)H(g^{-1}k)}dk; Ξ=φ₀)

### Elliptic function

An elliptic function for a lattice Λ=Zω₁+Zω₂⊂C, with ω₁,ω₂ linearly independent over R, is a meromorphic function f on C with f(z+ω)=f(z) for all ω∈Λ. Λ need not be the full period lattice of f, and constants count as degenerate elliptic functions.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EllipticFunctionsLiouvilleTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticFunctionsLiouvilleTheory) (same).  
Needed by 1 paper (not checked):

- [Alexander Pushnitski, Alexander Sobolev, *Hankel operators with band spectra and elliptic functions*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0043): as Elliptic function (periods ω and 2i, not necessarily a primitive basis; constants separated)

### Elliptic manifold

Also: Gromov-elliptic manifold.  
A complex manifold Y is (Gromov) elliptic if it admits a dominating holomorphic spray, defined on some holomorphic vector bundle of finite rank over Y. Elliptic manifolds are Oka manifolds.

Built on: Dominating spray.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Elliptic manifold (general; nonellipticity means no bundle with a dominating spray exists)

### Elliptic paraboloid

Also: Paraboloid; Solid elliptic paraboloid.  
A solid elliptic paraboloid in R^N is the image under a Euclidean isometry of the epigraph {(x′,s)∈R^{N−1}×R: s≥Q(x′)} of a positive definite quadratic form Q; equivalently {(x′,s): s≥0, x′∈√s E′} for a solid ellipsoid E′⊂R^{N−1} centred at the origin. Its boundary is the elliptic paraboloid hypersurface s=Q(x′).

Built on: Ellipse.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RiemannianGeometry §R5a.3.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower); [DispersiveHarmonicAnalysis §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DispersiveHarmonicAnalysis) (narrower).  
Status of the work: planned for ConvexAnalysisAndDuality, after §1.1.  
Needed by 1 paper (not checked):

- [Simon Eberle, Alessio Figalli, Georg S. Weiss, *Complete classification of global solutions to the obstacle problem*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.3): as Paraboloid (closed solid version of the instance's Definition 2.11)

### Empirical fluctuation field

Also: Fluctuation field; Centered empirical fluctuation.  
For a random empirical measure π_a=a^{-1}∑_iδ_{Z_i}, its centered fluctuation field at central-limit scale is ζ_a=√a(π_a−Eπ_a). It acts on a test function h by a^{-1/2}(∑_i h(Z_i)−E∑_i h(Z_i)), with the distribution space and class of tests specified separately.

Built on: Empirical measure.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MathematicalStatisticsAsymptotic §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalStatisticsAsymptotic) (narrower).  
Status of the work: planned for SpatialPointProcessFoundations, after §4.2.  
Needed by 1 paper (not checked):

- [Thierry Bodineau, Isabelle Gallagher, Laure Saint-Raymond, Sergio Simonella, *Statistical dynamics of a hard sphere gas: fluctuating Boltzmann equation and large deviations*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.3): as Fluctuation field (time-dependent hard-sphere empirical field with a=μ_ε)

### Energy bounds

Also: Energy-bounded intertwining operator; Polynomial energy bounds; Linear energy bounds; Energy-bounded VOA or module.  
Let 𝒴 be an intertwining operator (or the vertex operator) between unitary modules of a unitary VOA and w a homogeneous vector. 𝒴(w,z) satisfies a-th order energy bounds if there are M,b≥0 with ‖w_(s)η‖≤M(1+|s|)^b‖(1+L_0)^aη‖ for all modes s and all η in the source module; it is energy-bounded if this holds for some a, and 𝒴 (resp. a VOA or a module) is energy-bounded if every homogeneous w is. Energy bounds make the smeared operators 𝒴(w,f), f smooth on S¹, well-defined closable operators on the Hilbert-space completions.

Built on: Intertwining operator; Unitary module over a unitary vertex operator algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VertexOperatorAlgebrasAndTensorCategories, after Layer 1.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Energy bounds (unitary intertwining operators, modules and the VOA itself; linear bounds a=1 as a special case)

### Enhanced dissipation

Also: Dissipation enhancement; Dissipation-enhancing velocity field.  
A divergence-free velocity field u on T^d (or a compact manifold) is dissipation enhancing if there are a rate δ(ν)>0 with ν/δ(ν)→0 as ν→0 and C≥1 independent of ν such that every solution of ∂_tf+u·∇f=νΔf satisfies ‖f(t)−f̄‖_{L²}≤Ce^{−δ(ν)t}‖f₀−f̄‖_{L²} for all t≥0, f̄ the conserved mean. The decay time scale is 1/δ(ν).

Built on: Advection–diffusion equation; Divergence-free vector field.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for IncompressibleFlows, after Layer 4.  
Needed by 1 paper (not checked):

- [Tarek M. Elgindi, Kyle Liss, Jonathan C. Mattingly, *Optimal enhanced dissipation and mixing for a time-periodic, Lipschitz velocity field on T2*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0057): as Enhanced dissipation (time-periodic Lipschitz field on T², δ(ν)=c/|log ν| for small ν)

### Equilateral triangulation

Also: Conformally equilateral triangulation; Equilateral surface; Equilaterally triangulable Riemann surface.  
A triangulation of a Riemann surface X is equilateral if each triangle T has a homeomorphism φ_T onto a Euclidean equilateral triangle Δ, conformal in the interior and sending vertices to vertices, such that for triangles sharing an edge the two maps agree on it up to a reflection symmetry of Δ. Equivalently X is conformally equivalent to an equilateral surface, obtained by gluing copies of Δ edge to edge by orientation-reversing symmetries of Δ, with finitely many triangles at each vertex, and carrying the induced conformal structure; X is equilaterally triangulable if it admits one, which holds iff X carries a Belyi function (a theorem).

Built on: Triangulation of a surface; Belyi function.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BelyiMaps, after §8.7.  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, Lasse Rempe, *Non-compact Riemann surfaces are equilaterally triangulable*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01375-4): as Equilateral triangulation (equilateral triangulation of a given Riemann surface); Equilateral surface (equilateral surface glued from equilateral triangles, with its canonical conformal structure); Equilaterally triangulable Riemann surface (equilaterally triangulable Riemann surface (conformally equivalent to an equilateral surface))

### Essential spectrum

Also: σ_ess(T); Essential spectrum of a non-self-adjoint operator.  
For a self-adjoint operator T the essential spectrum is σ(T)∖σ_dis(T), equivalently the set of λ for which T−λ is not Fredholm, or for which a singular Weyl sequence exists. For non-self-adjoint closed operators the standard definitions (via semi-Fredholmness, Fredholmness, Weyl sequences, Fredholmness with index zero, or the complement of the discrete spectrum) differ, and the variant must be specified.

Built on: Spectrum of an operator; Discrete spectrum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [UnboundedOperators §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators) (same); [OperatorKTheory §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (narrower).  
Needed by 1 paper (not checked):

- [Dong Li, Kai Yang, *The linearized cubic NLS has no embedded eigenvalue*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01419-3): as Essential spectrum (σ(T)∖σ_dis(T) for a non-self-adjoint operator)

### Essential support of the absolutely continuous part of a measure

Also: Σ_ac; Essential support of the a.c. spectrum; Minimal support of μ_ac.  
For a positive Borel measure μ on R with absolutely continuous part f(x)dx, an essential support of μ_ac is a Borel set S, determined up to Lebesgue-null sets, with μ_ac(R∖S)=0 and f>0 almost everywhere on S. A standard representative is {x: the density f(x) exists, as a derivative of μ or as the boundary value of Im m_μ/π, and 0<f(x)<∞}.

Built on: Stieltjes transform; Nontangential boundary value.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SchrodingerOperatorsAndSpectralTypes, after §1.4.  
Needed by 1 paper (not checked):

- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Essential support of the absolutely continuous spectrum (representative via nontangential boundary values of the Weyl/Stieltjes function)

### Euclidean cone

Also: Flat cone; Cone of angle α; Conical singularity.  
For α>0, the Euclidean cone of total angle α is the quotient of [0,∞)×(R/αZ) obtained by collapsing {0}×(R/αZ) to an apex, with the length metric of the line element ds²=dr²+r²dθ² away from the apex; equivalently the metric cone over a circle of length α. For α=2π it is the Euclidean plane.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [MathematicalBilliards §10.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Status of the work: defined in MathematicalBilliards §10.2.  
Needed by 1 paper (not checked):

- [Rikard Bøgvad, Boris Shapiro, Guillaume Tahar, Sangsan Warakkagun, *The translation geometry of Pólya’s shires*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0066): as Euclidean cone (α=2π(a+1) at a zero of order a of a differential)

### Euler–Reynolds system

Also: Euler–Reynolds subsolution; Subsolution of the Euler equation; Reynolds stress.  
A solution of the Euler–Reynolds system on a space-time region is a triple (v,p,R) of a vector field v, a scalar pressure p and a symmetric matrix field R, the Reynolds stress, satisfying ∂_tv+div(v⊗v)+∇p=div R and div v=0, smoothly or in distributions. In convex-integration usage R is taken trace-free (its trace absorbed into p) and the triple is called a subsolution; some authors also impose an energy or positivity condition on R.

Built on: Incompressible Euler equation; Divergence of a matrix field.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for IncompressibleFlows, after Layer 12.  
Needed by 1 paper (not checked):

- [Alberto Enciso, Javier Peñafiel-Tomás, Daniel Peralta-Salas, *An extension theorem for weak solutions of the 3d incompressible Euler equations and applications to singular flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10012): as Reynolds stress (the trace-free symmetric Reynolds stress R of a smooth triple); Euler–Reynolds subsolution (smooth triples with trace-free R, no energy inequality)

### Even reflection extension

Also: Neumann reflection.  
For a function u defined on one side of a hyperplane H, its even reflection extension equals u on that side and u∘r_H on the other side, where r_H is orthogonal reflection across H. Boundary values, when needed, are given by the trace or a specified continuous representative; regularity and preservation of a PDE across H require additional hypotheses.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [FunctionSpacesOnDomainsAndBoundaries §1.2 Extension of order `0 < s < 1` and the restriction spaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionSpacesOnDomainsAndBoundaries) (narrower); [PseudoholomorphicCurveAnalysis §1.1 Vector-valued local Sobolev classes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudoholomorphicCurveAnalysis) (narrower).  
Status of the work: planned for FunctionSpacesOnDomainsAndBoundaries, after §1.2.  
Needed by 1 paper (not checked):

- [Chris Judge, Sugata Mondal, *Euclidean triangles have no hot spots*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.3): as Even reflection extension (Neumann eigenfunction reflected across an open triangle side)

### Existential embedding of C*-algebras

Also: Existential inclusion.  
An embedding ι:A→B of C*-algebras is existential if every existential formula of continuous logic with parameters in A has the same value in A as in B. For separable algebras this holds if and only if, for a free ultrafilter U on N, there is a *-homomorphism B→A^U whose composition with ι is the diagonal embedding of A.

Built on: Ultrapower of a C*-algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CStarClassification, after §5.1.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Existential embedding of C*-algebras (ultrapower characterization)

### Exponent pair

Also: van der Corput exponent pair.  
In van der Corput's method, a pair (κ,λ) with 0≤κ≤1/2≤λ≤1 is an exponent pair if, for every phase f in a specified class of smooth functions on [N,2N] whose derivatives behave like those of a monomial of size F, one has Σ_{N<n≤N′≤2N}e^{if(n)}≪(F/N)^κN^λ uniformly. Formulations differ in the admissible phase class and in the parametrization of F.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ExplicitZetaBounds §Not owned here](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExplicitZetaBounds).  
Status of the work: planned for ExplicitZetaBounds, after §4.5.  
Needed by 1 paper (not checked):

- [Yakov Shlapentokh-Rothman, Maxime Van de Moortel, *Polynomial time decay for solutions of the Klein–Gordon equation on a subextremal Reissner–Nordström black hole*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0020): as Exponent pair (phases in F(σ,T,δ,N,J) with bound C(T/N^σ)^aN^b; conjectural pair (ε,1/2+ε))

### Exponential mixing of a passive scalar

Also: Exponential scalar mixing; Universal exponential mixing; Almost-sure exponential mixing.  
A (possibly random) divergence-free velocity field u on a torus or compact manifold mixes passive scalars exponentially if the solutions φ_t of ∂_tφ+u·∇φ=0 with mean-zero data satisfy ‖φ_t‖_{H^{−s}}≤Ce^{−γt}‖φ_0‖_{H^{s′}} for all t≥0, for fixed s,s′>0 and a deterministic rate γ>0. For random velocities C is a random constant, almost surely finite and usually with finite moments; it may depend on φ_0, and the mixing is universal when one C serves all data on the same event.

Built on: Advection–diffusion equation; Bessel potential space; Divergence-free vector field.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ClassicalErgodicTheory §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [William Cooperman, Keefer Rowan, *Exponential scalar mixing for the 2D Navier–Stokes equations with degenerate stochastic forcing*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01384-3): as Exponential scalar mixing (H^{−1} decay of H¹ data on T², velocity from 2D stochastic Navier–Stokes; data-dependent (Thm 1.2) and universal (Cor 1.3) prefactor with prescribed finite moments)

### Exterior domain

Also: Exterior Lipschitz domain; Exterior C¹ domain; Exterior C^{1,α} domain.  
An exterior domain in R^d is a connected open set Ω whose complement R^d∖Ω is a nonempty compact set. It is an exterior Lipschitz (C¹, C^{1,α}, smooth) domain if its compact boundary is locally, after a rotation and with a uniform chart radius, the graph of a Lipschitz (C¹, C^{1,α}, smooth) function with Ω on one side.

Built on: Smooth domain.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EllipticProblemsOnNonsmoothDomains §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticProblemsOnNonsmoothDomains) (narrower).  
Status of the work: planned for PDE, after §1.6.  
Needed by 1 paper (not checked):

- [Jun Geng, Zhongwei Shen, *Resolvent estimates in \(L^{\infty }\) for the Stokes operator in nonsmooth domains*, Inventiones mathematicae 243 (2026), no. 2](https://doi.org/10.1007/s00222-025-01383-4): as Exterior domain (Lipschitz, C¹ and C^{1,α} exterior domains)

### Factorial cumulant

Also: Truncated correlation function; Ursell function; Factorial cumulant measure.  
For factorial moment measures α^{(n)}, the nth factorial cumulant measure is κ^{(n)}=∑_π(−1)^{|π|−1}(|π|−1)! ⊗_{B∈π}α^{(|B|)}, where π runs over partitions of {1,…,n} and each factor occupies its block coordinates. If densities exist these are the truncated correlation or Ursell functions, and further powers of an intensity may be used for rescaling.

Built on: Factorial moment measure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SpatialPointProcessFoundations, after §4.2.  
Needed by 1 paper (not checked):

- [Thierry Bodineau, Isabelle Gallagher, Laure Saint-Raymond, Sergio Simonella, *Statistical dynamics of a hard sphere gas: fluctuating Boltzmann equation and large deviations*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.3): as Factorial cumulant (μ_ε^{n−1} times the cumulant of rescaled path correlations)

### Factorial moment measure

Also: Factorial moment measure of a point process; Correlation measure; n-point correlation function.  
For a random point configuration Ξ=∑_iδ_{Z_i} on a measurable space, its nth factorial moment measure α^{(n)} is characterized by ∫h dα^{(n)}=E∑_{i₁,…,i_n distinct}h(Z_{i₁},…,Z_{i_n}) for nonnegative measurable h. If a reference product measure is fixed, its density when it exists is the n-point correlation function; an intensity scale μ gives the rescaled measure μ^{−n}α^{(n)}.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpatialPointProcessFoundations §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpatialPointProcessFoundations) (same); [HardSphereDynamicsAndKineticLimits §9.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HardSphereDynamicsAndKineticLimits) (narrower).  
Needed by 1 paper (not checked):

- [Thierry Bodineau, Isabelle Gallagher, Laure Saint-Raymond, Sergio Simonella, *Statistical dynamics of a hard sphere gas: fluctuating Boltzmann equation and large deviations*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.3): as Correlation function (rescaled phase-space correlation densities F_n^ε); Trajectory correlation measure (rescaled factorial moment measures of full particle paths)

### Falkner–Skan profile

Also: Falkner–Skan similarity solution; Reversed Falkner–Skan profile; Falkner–Skan equation.  
For a pressure-gradient parameter β, a solution f of the Falkner–Skan equation f‴+ff″+β(1−(f′)²)=0 on (0,∞), with f(0)=f′(0)=0 and f′(∞)=1, gives the self-similar stationary Prandtl solution u(x,y)=x^mf′(y/x^{(1−m)/2}) with outer flow u_E=x^m and m=β/(2−β); v follows from incompressibility. β=0 is the Blasius profile.

Built on: Prandtl equations.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap FluidInterfacesAndBoundaryLayersDictionary ([pull request #6530](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6530), open).  
Needed by 1 paper (not checked):

- [Sameer Iyer, Nader Masmoudi, *Reversal in the Stationary Prandtl Equations*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.31): as Falkner–Skan profile (reversed branch β*<β<0 with f″(0)<0, f′<0 below its zero and >0 above (Stewartson))

### Fermi projection

Also: Fermi sea projection; P_F.  
For a self-adjoint one-particle Hamiltonian H and Fermi energy E_F, the Fermi projection is P_F=1_{(−∞,E_F)}(H) (some authors use (−∞,E_F]), the zero-temperature one-particle density operator of the noninteracting Fermi gas; in infinite volume it usually has infinite rank.

Built on: Spectral measure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [SelfAdjointSpectralTheory §SA-E03](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/SelfAdjointSpectralTheory) (wider).  
Status of the work: defined in SelfAdjointSpectralTheory §SA-E03.  
Needed by 1 paper (not checked):

- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Fermi projection (strict inequality at E_F)

### Fine approximation

Also: C^0-fine approximation; Whitney approximation; Approximation in the strong topology.  
Given a continuous positive function ε on U, a function v ε-finely approximates u in C^0 if |u(x)−v(x)|<ε(x) for every x∈U; C^k-fine approximation also bounds the derivatives up to order k by ε(x). These are the neighbourhoods of the Whitney (strong, fine) C^k topology.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MorseTheory §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseTheory); [MorseTheory §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseTheory); [AffineMorseLefschetz §Layer 3: Pseudoconvex exhaustions and their topology (A3)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AffineMorseLefschetz).  
Status of the work: planned for MorseTheory, after §3.1.  
Needed by 1 paper (not checked):

- [Daniel Azagra, Marjorie Drake, Piotr Hajłasz, *\(\mathbf{C^{2}}\)-Lusin approximation of strongly convex functions*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01252-6): as Fine approximation (C^0, tolerance ε(x)≤1)

### Finite momentum-transfer condition

Also: Momentum-transfer cross-section condition; Non-cutoff integrability condition on the angular kernel.  
An angular collision kernel b:[−1,1]→[0,∞) on S^{d−1}, d≥2, satisfies the finite momentum-transfer condition if ∫_{S^{d−1}}(1−(e·σ)²)b(e·σ)dσ<∞ for one (equivalently every) unit vector e, i.e. ∫_0^π b(cosθ)sin²θ sin^{d−2}θ dθ<∞. It allows a non-integrable grazing singularity of b (non-cutoff kernels, for which the collision operator is defined through cancellations), in contrast with Grad's angular cutoff ∫b dσ<∞.

Built on: Collision measure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Cyril Imbert, Luis Silvestre, Cédric Villani, *On the monotonicity of the Fisher information for the Boltzmann equation*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01376-3): as Finite momentum-transfer condition on the angular kernel (weight 1−(e·σ)² in any d≥2; excludes the borderline 3D Coulomb case)

### Finite radical

Also: K(G); Maximal finite normal subgroup.  
The finite radical K(G) of a group G is its largest finite normal subgroup, when one exists (for instance for acylindrically hyperbolic groups, by Dahmani–Guirardel–Osin). G has trivial finite radical if it has no nontrivial finite normal subgroup, a condition meaningful for every group.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FactorRigidity §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FactorRigidity).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Finite radical (acylindrically hyperbolic groups; triviality for all groups)

### Finite-index inclusion of von Neumann algebras

Also: Pimsner–Popa finite index; Finite-index conditional expectation; Locally finite index.  
A faithful normal conditional expectation E:M→N has finite (Pimsner–Popa) index if there is κ>0 with E(x)≥κx for all positive x∈M, and N⊂M has finite index if such an E exists. The inclusion has locally finite index if there is an increasing net of projections p_i∈N′∩M with supremum 1 such that each Np_i⊂p_iMp_i has finite index.

Built on: Conditional expectation onto an operator subalgebra; Relative commutant.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Subfactors §2.2 Finite bases and the Pimsner–Popa inequality](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Subfactors); [Subfactors §2.5 The index of a conditional expectation and the minimal index](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Subfactors).  
Status of the work: planned for Subfactors, after §2.5.  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Finite index inclusion (general, with the locally finite variant)

### First positive Laplace eigenvalue

Also: First nonzero Laplace eigenvalue.  
For a nonnegative self-adjoint Laplace realization having a least strictly positive eigenvalue, its first positive Laplace eigenvalue is that least value. On a connected closed manifold the eigenvalues are listed with multiplicity as 0=λ₀<λ₁≤λ₂≤⋯, so this value is λ₁.

Built on: Self-adjoint Laplace–Beltrami operator.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [RiemannianGeometry §R5c. Schrödinger operators on compact manifolds: spectrum, principal eigenfunction and Dirichlet problem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower).  
Status of the work: defined in RiemannianGeometry §R5c.  
Needed by 1 paper (not checked):

- [Will Hide, Michael Magee, *Near optimal spectral gaps for hyperbolic surfaces*, Annals of Mathematics 198 (2023), no. 2](https://doi.org/10.4007/annals.2023.198.2.6): as First positive Laplace eigenvalue (connected closed hyperbolic surface)

### Flat Hermitian vector bundle of a unitary representation

Also: E_π; Flat unitary bundle; Local system of a unitary representation.  
Let M be a manifold with universal cover M̃ and Λ=π₁(M) acting by deck transformations, and let π:Λ→U(N) be a unitary representation. Then E_π=Λ\(M̃×C^N), with γ(z,w)=(γz,π(γ)w), is a smooth Hermitian vector bundle with a flat metric connection. Its sections are the π-equivariant maps f:M̃→C^N, f(γz)=π(γ)f(z).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothBundlesConnections §B5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (wider); [SmoothBundlesConnections §B2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (wider); [FoliationCStarAlgebras §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FoliationCStarAlgebras) (narrower).  
Needed by 1 paper (not checked):

- [Michael Magee, Joe Thomas, *Strongly convergent unitary representations of right-angled Artin groups*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0048): as Flat Hermitian vector bundle associated to a unitary representation (M=Λ\H³ closed hyperbolic 3-manifold, finite-dimensional π)

### Flat metric of a meromorphic differential

Also: Singular flat metric; |ω|-metric; Flat metric with conical singularities.  
For a nonzero meromorphic differential ω on a Riemann surface X, the flat metric |ω| on X* = X minus the poles has line element |a(z)||dz| in a chart where ω=a(z)dz, and the distance between two points is the infimum of the |ω|-lengths of paths joining them. It is locally Euclidean in the flat coordinates away from the zeros, has a cone point of angle 2π(k+1) at a zero of order k, and the poles lie at infinite distance.

Built on: Meromorphic differential; Order of a meromorphic differential; Euclidean cone; Translation surface.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MathematicalBilliards §10.3 Flat area](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards); [MathematicalBilliards §10.1 The translation groupoid](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards).  
Status of the work: planned for MathematicalBilliards, after §10.2.  
Needed by 1 paper (not checked):

- [Rikard Bøgvad, Boris Shapiro, Guillaume Tahar, Sangsan Warakkagun, *The translation geometry of Pólya’s shires*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0066): as Singular flat metric (meromorphic ω on a compact Riemann surface; metric on the complement of the poles)

### Flow of weights

Also: Connes–Takesaki flow of weights; Smooth flow of weights.  
The flow of weights of a von Neumann algebra M is the restriction of the trace-scaling dual action θ of R^*_+ on the continuous core c(M) to its centre Z(c(M)), viewed as a flow on the corresponding measure space; by the Connes–Takesaki relative commutant theorem Z(c(M))=M′∩c(M). It determines the type III_λ subtypes.

Built on: Continuous core of a von Neumann algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §Layer 11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same).  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Flow of weights (general)

### Fock space

Also: Bargmann–Fock space; Segal–Bargmann space; Bargmann space; F²(C^d).  
With the weight e^{−π|z|²}, the Fock space F²(C^d) is the Hilbert space of entire functions F on C^d with ‖F‖²=∫_{C^d}|F(z)|²e^{−π|z|²}dz<∞ (Lebesgue measure on C^d=R^{2d}) and the corresponding inner product; the constant 1 has norm 1. It is a reproducing kernel Hilbert space with kernel K_w(z)=e^{πz·w̄}, and the Bargmann transform is a unitary map L²(R^d)→F² that turns the Gaussian-window short-time Fourier transform into multiplication by a weight.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ThetaKernelsForUnitaryDualPairs §3.45](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/ThetaKernelsForUnitaryDualPairs) (same); [WeilRepresentationsOnBanachSpacesOfData §10.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/WeilRepresentationsOnBanachSpacesOfData) (same).  
Needed by 1 paper (not checked):

- [Jaime Gómez, André Guerra, João P. G. Ramos, Paolo Tilli, *Stability of the Faber-Krahn inequality for the short-time Fourier transform*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01248-2): as Fock space (weight e^{−π|z|²}, d complex dimensions)
