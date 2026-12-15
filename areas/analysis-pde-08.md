# Analysis & PDE: definitions 701 to 800 of 924

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Quasiregularly elliptic manifold

Also: Quasiregular ellipticity.  
A connected oriented Riemannian n-manifold, n≥2, is quasiregularly elliptic if there exists a nonconstant quasiregular map from all of Euclidean R^n into it. If the distortion bound is fixed to K one says K-quasiregularly elliptic; compactness is a separate hypothesis.

Built on: Quasiregular map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [QuasiregularMaps §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuasiregularMaps) (same).  
Needed by 1 paper (not checked):

- [Susanna Heikkilä, Pekka Pankka, *De Rham algebras of closed quasiregularly elliptic manifolds are Euclidean*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.3): as Quasiregularly elliptic manifold (closed target manifold)

### Radial function

Also: Radial map; ρ_K; Reciprocal gauge.  
For a set K⊂R^n star-shaped with respect to the origin, its radial function is ρ_K(x)=sup{r≥0: rx∈K} for x≠0, usually considered on S^{n−1}. It is homogeneous of degree −1 and ρ_K(x)=1/‖x‖_K, where ‖x‖_K=inf{t>0: x∈tK} is the gauge (Minkowski functional).

Built on: Star-shaped set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integral geometry and geometric tomography: star bodies and intersection bodies, Brascamp–Lieb data, smooth valuations and Crofton measures, and simple manifolds for geodesic X-ray transforms.  
Needed by 1 paper (not checked):

- [Emanuel Milman, Shahar Shabelman, Amir Yehudayoff, *Fixed and periodic points of the intersection body operator*, Inventiones mathematicae 241 (2025), no. 2](https://doi.org/10.1007/s00222-025-01342-z): as Radial function (star-shaped sets, extended (−1)-homogeneously to R^n∖{0})

### Radial Laplacian

Also: Radial part of the Laplacian; Laplacian of a radial function; Laplacian in polar coordinates (radial part).  
For a radial function u(x)=f(|x|) on R^d∖{0} with f∈C²(0,∞), Δu(x)=f''(r)+(d−1)r^{-1}f'(r), r=|x|. The radial Laplacian is the operator Δ_rad f=f''+(d−1)r^{-1}f'=r^{1−d}(r^{d−1}f')' on functions of r>0. Behaviour at r=0 is a separate condition, and in weak or energy classes f' is the weak derivative on (0,∞).

Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [TimeHarmonicScattering §1.1 The fundamental solution](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TimeHarmonicScattering).  
Status of the work: planned for PDE, after §3.1.  
Needed by 1 paper (not checked):

- [Jacek Jendrej, Andrew Lawrie, *Soliton resolution for energy-critical wave maps in the equivariant case*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1012): as Radial Laplacian (d=2: u_rr+r^{-1}u_r on r>0, the origin handled by the finite-energy class)

### Radial vector field

Also: Spherically symmetric vector field; Radially symmetric vector field.  
A (possibly time-dependent) vector field on R^n is radial if u(x)=w(|x|)x/|x| for x≠0 with a scalar amplitude w, equivalently u(Ox)=Ou(x) for all O∈O(n). Such a field is smooth at the origin exactly when u(0)=0 and w extends to a smooth odd function of r; radiality of each Cartesian component is a different condition.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Tristan Buckmaster, Gonzalo Cao-Labora, Javier Gómez-Serrano, *Smooth imploding solutions for 3D compressible fluids*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.12): as Radial vector field (velocity fields on R³ with smooth extension u(0,t)=0)

### Radiation term

Also: Radiation; Free radiation; Residual data; Regular part at blow-up; Dispersive component.  
Let u be a finite-energy solution on its maximal forward interval [0,T₊) and B(t) a given coherent part (e.g. a multi-bubble configuration). A radiation for u relative to B is: if T₊=∞, a finite-energy solution u_L of the associated free (linearized) equation with ‖u(t)−B(t)−u_L(t)‖_E→0 as t→∞; if T₊<∞, a fixed finite-energy state u* with ‖u(t)−B(t)−u*‖_E→0 as t↑T₊. It is the dispersive component of a soliton-resolution decomposition, not an extra bubble.

Built on: Maximal solution; Scattering to a free solution; Multi-bubble configuration; k-equivariant free wave equation.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [IntegrableDispersiveEquations §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegrableDispersiveEquations).  
Status of the work: planned for a new roadmap: partial differential equations: nonlocal operators with jump kernels, elliptic homogenization, the hyperbolic Yang–Mills equation and soliton resolution for critical waves.  
Needed by 1 paper (not checked):

- [Jacek Jendrej, Andrew Lawrie, *Soliton resolution for energy-critical wave maps in the equivariant case*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1012): as Radiation term (k-equivariant wave maps: a solution of v_tt−v_rr−v_r/r+k²v/r²=0 at T₊=∞; a residual pair u0* in an energy sector at T₊<∞)

### Radon–Nikodym derivative of a vector measure

Also: Density of a vector measure; dσ/dθ; Vector Radon–Nikodym derivative.  
If σ is a finite measure with values in R^m (or a finite-dimensional space) and θ is a positive σ-finite measure with |σ|≪θ, the Radon–Nikodym derivative dσ/dθ is the θ-almost-everywhere unique θ-integrable function g with σ(A)=∫_A g dθ for all measurable A. It is obtained coordinatewise from the scalar (signed) Radon–Nikodym theorem.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BanachSpaceTheory §B4.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachSpaceTheory) (narrower); [BochnerSpaces §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BochnerSpaces) (wider); [BanachSpaceTheory §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachSpaceTheory) (narrower).  
Needed by 1 paper (not checked):

- [Karol Bołbotowski, Guy Bouchitté, *KANTOROVICH–RUBINSTEIN DUALITY THEORY FOR THE HESSIAN*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0065): as Radon–Nikodym derivative (finite-dimensional (matrix-valued) vector measures with respect to a positive Radon measure)

### Random operator

Also: Random Hamiltonian; Measurable operator family.  
A random operator on a separable Hilbert space H (e.g. ℓ²(Z^d)) is a map ω↦H_ω from a probability space into bounded (self-adjoint) operators that is weakly measurable: ω↦⟨φ,H_ωψ⟩, in particular every matrix element, is measurable. For unbounded self-adjoint operators measurability is imposed on resolvents or spectral projections.

Built on: Self-adjoint operator.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [VonNeumannAlgebras §V4.0.Fields](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Needed by 1 paper (not checked):

- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Random operator (bounded self-adjoint lattice operators with measurable matrix elements)

### Rank of a bounded symmetric domain

Also: Rank of a Hermitian symmetric space.  
The rank of a bounded symmetric domain is its rank as a Riemannian symmetric space, the maximal dimension of a flat totally geodesic submanifold, equivalently the largest r for which a polydisc Δ^r embeds holomorphically and totally geodesically; it is additive over products. For D_{p,q} with p≥q it equals q.

Built on: Bounded symmetric domain; Cartan domain of type I.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealSemisimpleLieGroups §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (wider).  
Needed by 1 paper (not checked):

- [Sung-Yeon Kim, *Rationality of proper holomorphic maps between bounded symmetric domains of type one*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0060): as Rank of a bounded symmetric domain (type I domains D_{p,q}, rank q)

### Rapid decay property

Also: Property RD; Haagerup inequality.  
A finitely generated group G has property RD if, for the word length of a finite generating set, there is a polynomial P with ‖λ_G(a)‖≤P(r)‖a‖₂ for every a∈CG supported in the ball of radius r; this does not depend on the generating set.

Built on: Left regular representation; Cayley graph.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for OperatorAlgebraDynamics, after §D2.FreeGroups.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Rapid decay property (finitely generated groups)

### Rational homology sphere

A connected closed n-manifold is a rational homology sphere if H_i(M;Q) is Q for i=0,n and zero for all other degrees. This is a homological condition and does not require the manifold to be simply connected or homeomorphic to a sphere.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeegaardFloer §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [CombinatorialHeegaardFloer §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer); [GraphManifolds §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphManifolds).  
Status of the work: planned for AlgebraicTopology, after §6.5.  
Needed by 1 paper (not checked):

- [Susanna Heikkilä, Pekka Pankka, *De Rham algebras of closed quasiregularly elliptic manifolds are Euclidean*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.3): as Rational homology sphere (closed oriented manifold, characterized using intermediate real de Rham cohomology)

### Rationally integrable billiard

Also: Rational integrability.  
A strictly convex planar billiard is rationally integrable in the 1/q-caustic convention if for every integer q≥3 it admits a convex caustic whose associated trajectories are all q-periodic with rotation number 1/q. No caustic of rotation 1/2 is required under this convention.

Built on: Billiard caustic; Billiard rotation number; Periodic billiard trajectory; Strictly convex boundary.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: dynamical systems: symbolic dynamics and Markov partitions, ample groupoids, rotation theory of surface homeomorphisms, caustics and billiards, secular theory of the N-body problem, and escaping sets of entire functions.  
Needed by 1 paper (not checked):

- [Hamid Hezari, Steve Zelditch, *One can hear the shape of ellipses of small eccentricity*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.4): as Rational integrability (near-circle planar table)

### Rayleigh number

Also: Ra.  
The Rayleigh number of a fluid layer of depth d heated from below is Ra=gαΔT d³/(νκ), with gravitational acceleration g, thermal expansion coefficient α, temperature difference ΔT, kinematic viscosity ν and thermal diffusivity κ. In the unit-height nondimensionalisation of Rayleigh–Bénard convection it is the coefficient of the buoyancy term Ra·T e₃.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Sagun Chanillo, Andrea Malchiodi, *Sharp bounds on the Nusselt number in Rayleigh-Bénard convection and a bilinear estimate by Coifman-Meyer*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01326-z): as Rayleigh number (unit-height convention; the height-H convention corresponds to Ra=H³)

### Rayleigh operator

Also: Linearized Euler operator about a shear flow; Rayleigh equation.  
For a shear profile u on [a,b] and a horizontal frequency k≠0, the Rayleigh operator on L²(a,b) is R_{u,k}f=uf−u″Δ_k^{-1}f, where Δ_k^{-1} inverts ∂_y²−k² with Dirichlet conditions at a and b; the linearized Euler vorticity equation about (u(y),0) reads ∂_tω_k+ikR_{u,k}ω_k=0 in Fourier mode k. For ψ=Δ_k^{-1}f the eigenvalue equation R_{u,k}f=cf is Rayleigh's equation (u−c)(ψ″−k²ψ)−u″ψ=0 with ψ(a)=ψ(b)=0.

Built on: Shear flow; Inverse Dirichlet Laplacian.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Nader Masmoudi, Weiren Zhao, *Nonlinear inviscid damping for a class of monotone shear flows in a finite channel*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.3): as Rayleigh operator (nonzero modes k∈Z on [0,1] for a uniformly monotone profile)

### Rayleigh–Bénard convection

Also: Boussinesq equations for Rayleigh–Bénard convection; Infinite-Prandtl-number convection; Rayleigh–Bénard problem.  
Rayleigh–Bénard convection is the Boussinesq system for temperature T, velocity u and pressure p in a fluid layer between two horizontal plates, periodic or unbounded horizontally: Pr^{-1}(∂_tu+u·∇u)+∇p−Δu=Ra·T e₃, div u=0, ∂_tT+u·∇T=ΔT, with no-slip u=0 and T=1, T=0 on the bottom and top plates. In the infinite Prandtl number limit the momentum equation becomes the quasi-static Stokes balance −Δu+∇p=Ra·T e₃.

Built on: Advection–diffusion equation; Stokes equations; Rayleigh number.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Sagun Chanillo, Andrea Malchiodi, *Sharp bounds on the Nusselt number in Rayleigh-Bénard convection and a bilinear estimate by Coifman-Meyer*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01326-z): as Rayleigh-Bénard convection at infinite Prandtl number (infinite Prandtl number, layer of height H with unit buoyancy coefficient (Otto–Seis convention, corresponding to Ra=H³), period cell [0,H]²)

### Rayleigh–Taylor sign condition

Also: Taylor sign condition; Degenerate Rayleigh–Taylor condition.  
For the water-wave equations, the Rayleigh–Taylor sign condition requires the Taylor coefficient a=−∂_nP to be bounded below by a positive constant on the free surface; it is the hyperbolicity condition for well-posedness without surface tension. For interfaces with corners a vanishes at the corner and is replaced by a degenerate version such as inf a(z)/|z−z_*|>0.

Built on: Taylor coefficient; Curvilinear corner.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap FluidInterfacesAndBoundaryLayersDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Diego Córdoba, Alberto Enciso, Nastasia Grubic, *Finite-time singularity formation for angle-crested water waves*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0063): as Rayleigh-Taylor sign condition (degenerate corner version inf σ(α)/|z(α)−z_*|>0, with matching upper bound)

### Real form e₆₍₋₂₆₎

Also: E IV; e_{6(−26)}; Real rank 2 form of E₆.  
The real form of the complex simple Lie algebra of type E₆ whose Cartan decomposition satisfies dim p−dim k=−26. Its maximal compact subalgebra is f₄, its real rank is 2, and its restricted root system is of type A₂ with all multiplicities 8. Cartan's label is E IV.

Built on: Cartan involution; Real rank; Restricted root system.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RealSemisimpleLieGroups, after §1.2.  
Needed by 1 paper (not checked):

- [Christopher Lutsko, Tobias Weich, Lasse L. Wolf, *Polyhedral bounds on the joint spectrum and temperedness of locally symmetric spaces*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2026-0003): as Real form e_6(−26) (excluded case with restricted root system A₂)

### Rectangle

Also: Oriented rectangle; Planar rectangle.  
A rectangle in R² is the set {c+se+te^⊥: |s|<a/2, |t|<b/2}, open, or with ≤ for the closed version, for a center c, an orthonormal frame (e,e^⊥) and side lengths a≥b>0. Its orientation is the direction e of the long side, ambiguous for squares, and a/b is its eccentricity.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Paul Hagelstein, Blanca Radillo-Murguia, Alexander Stokolos, *Probabilistic construction of Kakeya-type sets in R2 associated to separated sets of directions*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0025): as Rectangle (open rectangles of all aspect ratios and positions)

### Reduced complex space

Also: Complex space; Reduced complex analytic space.  
A reduced complex space is a Hausdorff (usually second-countable) topological space X with a sheaf O_X of C-algebras of continuous functions that is locally isomorphic, as a C-ringed space, to an analytic set A in an open subset of C^m with its sheaf of holomorphic functions (ambient holomorphic germs modulo those vanishing on A). Its local rings have no nonzero nilpotents; singular points are allowed.

Built on: Analytic set; Sheaf of holomorphic functions.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexComparisonPartII §C-1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (wider).  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Reduced complex space (general, Hausdorff and second-countable)

### Reduced free product of C*-algebras

Also: Reduced free product; (B₁,ρ₁)∗(B₂,ρ₂).  
For unital C*-algebras B₁,B₂ with states ρ₁,ρ₂ having faithful GNS representations, the reduced free product (B,ρ)=(B₁,ρ₁)∗(B₂,ρ₂) is the C*-algebra generated by the images of B₁ and B₂ acting on the free product of the GNS Hilbert spaces, with ρ the vacuum state. Then B₁ and B₂ are freely independent with respect to ρ, ρ restricts to ρ_i, and (B,ρ) is unique up to state-preserving isomorphism; ρ is faithful when ρ₁,ρ₂ are.

Built on: State on a C*-algebra; Hilbert tensor product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FreeProbability §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeProbability) (wider); [FreeProbability §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeProbability) (same).  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Reduced free product of C*-algebras (faithful states)

### Reflectionless potential

Also: Pure multisoliton; Pure N-soliton; Multisoliton state.  
A potential of a one-dimensional scattering problem is reflectionless if its reflection coefficient vanishes identically on the real line; a decaying reflectionless potential is then determined by its finitely many eigenvalues and norming constants and is an N-soliton profile. For focusing Zakharov–Shabat this means T(z)=∏_{j=1}^N(z−z̄_j)/(z−z_j) with Im z_j>0.

Built on: Transmission coefficient; Discrete spectrum; Norming constant.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IntegrableDispersiveEquations §9.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegrableDispersiveEquations) (narrower); [IntegrableDispersiveEquations §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegrableDispersiveEquations) (narrower).  
Status of the work: planned for IntegrableDispersiveEquations, after §9.4.  
Needed by 1 paper (not checked):

- [Herbert Koch, Daniel Tataru, *Multisolitons for the cubic NLS in 1-d and their stability*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00148-8): as Pure multisoliton state (focusing Zakharov–Shabat, repeated z_j allowed; the set M_N and its restriction to spectra in U)

### Regular matrix pencil

Also: Matrix pencil; Regular pencil; Non-degenerate pencil.  
A matrix pencil is a pair (A,B) of n×n real or complex matrices, viewed as the family bA−aB; it is regular (non-degenerate) if det(bA−aB) is not identically zero in (a,b), equivalently det(A−λB) is not identically zero in λ, equivalently some linear combination of A and B is invertible. Its eigenvalues are the n zeros of the homogeneous polynomial det(bA−aB) in CP¹, counted with multiplicity, ∞ allowed.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [StiffStabilityDAEsAndGeometricIntegration §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StiffStabilityDAEsAndGeometricIntegration) (narrower).  
Needed by 1 paper (not checked):

- [Otte Heinävaara, *Tracial joint spectral measures*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01309-6): as Regular matrix pencil (real n×n pairs; roots in CP¹)

### Regular parabolic Lipschitz function

Also: Regular Lip(1,1/2) function; Regular Lip(1,1/2) graph; Lewis–Murray graph.  
A Lip(1,1/2) function ψ on R^{n−1}×R is regular if its parabolic half-order time derivative D_tψ belongs to parabolic BMO; equivalently ∇_xψ∈L^∞ and the time-only half derivative D_t^{1/2}ψ belongs to parabolic BMO. Its graph and graph domain are called regular Lip(1,1/2); the quantitative bounds are ‖ψ‖_Lip and ‖D_tψ‖_BMO.

Built on: Parabolic Lipschitz graph domain; Parabolic half-order time derivative; BMO space; Fractional Laplacian.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: harmonic measure on rough domains: corkscrews, Harnack chains, NTA, chord-arc and John domains.  
Needed by 1 paper (not checked):

- [Simon Bortz, Steve Hofmann, José María Martell, Kaj Nyström, *Solvability of the \(\mathrm{L}^{p}\) Dirichlet problem for the heat equation is equivalent to parabolic uniform rectifiability in the case of a parabolic Lipschitz graph*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01300-1): as Regular parabolic Lipschitz function (global regular Lip(1,1/2) functions and their graph domains)

### Regular vertex operator algebra

Also: Rational and C₂-cofinite VOA.  
A VOA V is regular if every weak V-module is a direct sum of irreducible ordinary V-modules. For VOAs of CFT type this is equivalent to V being rational (every admissible module completely reducible) and C₂-cofinite (dim V/C₂(V)<∞, C₂(V) spanned by the u_(−2)v); regular V have finitely many irreducible modules and finite-dimensional spaces of intertwining operators.

Built on: Module over a vertex operator algebra.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [VertexOperatorAlgebrasAndTensorCategories §Layer 5: genus-one Zhu theory](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VertexOperatorAlgebrasAndTensorCategories); [VertexOperatorAlgebrasAndTensorCategories §Layer 4: C₂ and finite representation theory](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VertexOperatorAlgebrasAndTensorCategories).  
Status of the work: planned for VertexOperatorAlgebrasAndTensorCategories, after Layer 4.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Regular vertex operator algebra (general, CFT type)

### Reissner–Nordström spacetime

Also: Reissner–Nordström exterior; Subextremal Reissner–Nordström black hole exterior.  
For mass M>0 and charge e with |e|<M (subextremal), let D(r)=1−2M/r+e²/r² and r_±=M±√(M²−e²). The exterior is R_t×(r₊,∞)×S² with metric −D dt²+D^{-1}dr²+r²g_{S²}; in ingoing coordinates v=t+r*, r* a tortoise coordinate, the metric −D dv²+2dv dr+r²g_{S²} extends smoothly to the event horizon r=r₊. The case e=0 is Schwarzschild.

Built on: Tortoise coordinate; Event horizon.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [LorentzianGeometry §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Yakov Shlapentokh-Rothman, Maxime Van de Moortel, *Polynomial time decay for solutions of the Klein–Gordon equation on a subextremal Reissner–Nordström black hole*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0020): as Reissner–Nordström exterior (subextremal exterior including the horizon r=r₊, ingoing coordinates)

### Relative commutant

Also: N′∩M; Relative commutant of an inclusion.  
For a unital inclusion N⊂M of von Neumann algebras, or a subset N of M, the relative commutant is N′∩M={x∈M: xy=yx for all y∈N}, a von Neumann subalgebra of M. The same formula is used with M replaced by a larger algebra containing N, such as a continuous core.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Subfactors §5.1 The standard invariant and extremality](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Subfactors); [VonNeumannAlgebras §Layer 8: Group algebras, actions, and discrete crossed products](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras); [CStarClassification §5.1 Sequence algebras and ultrapowers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarClassification).  
Status of the work: planned for VonNeumannAlgebras, after §1.3.  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Relative commutant (unital inclusions; also with M replaced by the core c(M))

### Relative distance

Also: Relative distance of sets.  
For subsets E,F of a metric space with positive diameters, their relative distance is Δ(E,F)=dist(E,F)/min(diam E,diam F), where dist(E,F)=inf{d(x,y):x∈E,y∈F}. It is the scale-invariant quantity in Loewner-type modulus estimates.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quasiconformal geometry of metric spaces: quasisymmetric invariants, conformal dimension and uniform domains.  
Needed by 1 paper (not checked):

- [Ilia Binder, Hrant Hakobyan, Wen-Bo Li, *Conformal dimension of the Brownian graph*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0059): as Relative distance (general metric spaces)

### Relative metric on a hyperbolically embedded subgroup

Also: d̂_{H_i}; Relative distance d̂; Relative metric d̂.  
Let {H_i} be a family of subgroups of G and X⊂G such that A=X⊔⊔_iH_i generates G. For g,h∈H_i, d̂_i(g,h)∈[0,∞] is the length of a shortest path in the Cayley graph Γ(G,A) from g to h that uses no edge of the subgraph Γ(H_i,H_i) (edges between elements of H_i labelled by letters of H_i), and ∞ if no such path exists. It is an extended metric on H_i.

Built on: Cayley graph.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Ionuţ Chifan, Adrian Ioana, Denis Osin, Bin Sun, *Wreath-like products of groups and their von Neumann algebras II: Outer automorphisms*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0028): as Relative metric d̂ on a subgroup (general)

### Relative periodic orbit

Also: Relative periodic motion; Periodic orbit modulo symmetry; Periodicity in a moving frame.  
For a dynamical system equivariant under a group G acting on its phase space, a solution x(t) is a relative periodic orbit if there are T>0 and g∈G with x(t+T)=g·x(t) for all t, i.e. its image in the quotient by G is periodic; it is a relative equilibrium if its G-orbit does not move. For planar vortex dynamics G consists of translations (and rotations), so the configuration is periodic relative to a moving frame.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PeriodicOrbitsAndThePoincareMap, after §2.1.  
Needed by 1 paper (not checked):

- [Zineb Hassainia, Taoufik Hmidi, Nader Masmoudi, *Rigorous derivation of the leapfrogging motion for planar Euler equations*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01368-3): as Relative periodic motion (translations of the plane; frame centred at the upper-pair centre, whose speed is not constant; nonrigid (not a relative equilibrium))

### Representation category of a conformal net

Also: DHR category; Rep(A); Superselection category; Connes fusion category; Rep^f(A).  
The representations of a conformal net A and their intertwiners form a C*-category Rep(A); Doplicher–Haag–Roberts superselection theory (localized endomorphisms), or equivalently Connes fusion, gives it a tensor product and a unitary braiding, making it a braided C*-tensor category with unit the vacuum representation. Its full subcategory Rep^f(A) of dualizable objects, the representations of finite statistical dimension (finite index), is rigid, and for completely rational nets it is a unitary modular tensor category.

Built on: Representation of a conformal net; Braided C*-tensor category.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as DHR braided tensor category of a conformal net (general); Dualizable representation of a conformal net (dualizable (finite-index) objects, forming the rigid subcategory Rep^f(A))

### Representation category of a regular vertex operator algebra

Also: Rep(V); Huang–Lepowsky tensor category; Fusion product of VOA modules.  
For a regular VOA V of CFT type isomorphic to its contragredient, the category Rep(V) of ordinary V-modules carries the Huang–Lepowsky tensor (fusion) product W_i⊠W_j, characterized by natural isomorphisms Hom_V(W_i⊠W_j,W_k)≅I(W_k;W_i,W_j) with the spaces of intertwining operators, with associativity and braiding isomorphisms built from products and iterates of intertwining operators. Huang proved that it is a modular tensor category.

Built on: Intertwining operator; Regular vertex operator algebra; Modular tensor category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [VertexOperatorAlgebrasAndTensorCategories §Layer 6: ordinary fusion products](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VertexOperatorAlgebrasAndTensorCategories) (same); [VertexOperatorAlgebrasAndTensorCategories §9.2–9.2a and Layer 10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VertexOperatorAlgebrasAndTensorCategories).  
Status of the work: defined in VertexOperatorAlgebrasAndTensorCategories (Layer 6).  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Braided tensor category of modules over a regular vertex operator algebra (regular V; ribbon braided, in fact modular)

### Representation of a conformal net

Also: Sector; A-module; Locally normal representation.  
A representation of a conformal net A is a separable Hilbert space H with normal unital *-representations π_I of A(I) on H for every interval I, compatible with inclusions (π_{I₂} restricted to A(I₁) equals π_{I₁} for I₁⊂I₂). Morphisms are bounded operators intertwining all π_I; the vacuum representation is the defining one on H₀.

Built on: Conformal net.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Representation of a conformal net (separable Hilbert spaces, normal representations; covariance is automatic in the paper's setting)

### Representation of an operator algebra

Also: Completely contractive representation; Unital completely contractive homomorphism.  
For a unital operator algebra A, a norm-closed unital subalgebra of some B(H) with its inherited matrix norms, a representation is a unital completely contractive algebra homomorphism ρ:A→B(K). Restrictions π|_A of *-representations π of a C*-algebra containing A are examples.

Built on: Completely bounded map.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CStarAlgebras §4.4 Wittstock extension, decomposition and Paulsen similarity (C4.4)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarAlgebras).  
Status of the work: planned for CStarAlgebras, after §3.3.  
Needed by 1 paper (not checked):

- [Boris Bilich, Adam Dor-On, *Arveson’s hyperrigidity conjecture is false*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10041): as Operator algebra representation (concrete unital operator algebras)

### Reproducing kernel

Also: Reproducing kernel Hilbert space; RKHS; Normalized reproducing kernel; Bergman kernel; Coherent state.  
A Hilbert space H of functions on a set X in which every point evaluation F↦F(w) is continuous is a reproducing kernel Hilbert space; its reproducing kernel is K(z,w)=K_w(z), where K_w∈H is the Riesz representative of evaluation at w, F(w)=⟨F,K_w⟩. When K(w,w)>0 the normalized kernel is k_w=K_w/‖K_w‖=K_w/√K(w,w).

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [SingularHermitianMetricsAndL2Methods §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods) (narrower); [DiracScatteringAndNonlinearFourierTransform §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiracScatteringAndNonlinearFourierTransform) (narrower); [SpecialFunctionsGroupModels §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsGroupModels) (narrower); [SpecialFunctionsOrthogonalPolynomialsGeneral §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsOrthogonalPolynomialsGeneral) (narrower).  
Needed by 1 paper (not checked):

- [Jaime Gómez, André Guerra, João P. G. Ramos, Paolo Tilli, *Stability of the Faber-Krahn inequality for the short-time Fourier transform*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01248-2): as Normalized reproducing kernel of the Fock space (normalized kernel of the Fock space F²(C^d): K_w(z)=e^{πz·w̄}, F_{z0}=e^{−π|z0|²/2}e^{πz·z̄0})

### Restriction space

Also: Time restriction space; Restriction norm; X(I).  
For a normed space X of functions on the time line (possibly with values in a function space) and an interval I, X(I) is the space of restrictions u=v|_I of elements v∈X with the quotient norm ‖u‖_{X(I)}=inf{‖v‖_X : v|_I=u}. It is a normed space when {v∈X : v|_I=0} is closed, e.g. when X embeds continuously into functions with continuous pointwise-in-time evaluation.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [FourierRestrictionSpacesAndKdV §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierRestrictionSpacesAndKdV) (narrower).  
Needed by 1 paper (not checked):

- [Sebastian Herr, Beomjong Kwak, *Strichartz estimates and global well-posedness of the cubic NLS on $\mathbb {T}^{2}$*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.11): as Restriction space (X=Y^s, compact intervals I)

### Reverse Hölder class

Also: RH_q condition; Reverse Hölder inequality; Gehring class.  
For q>1, a nonnegative locally integrable k on a measure space (Σ,σ) with a family of sets Δ of finite positive measure (cubes, balls, surface balls) belongs to RH_q with constant C if (σ(Δ)^{−1}∫_Δk^qdσ)^{1/q}≤Cσ(Δ)^{−1}∫_Δk dσ for every Δ in the family, equivalently ∫_Δk^qdσ≤C^qσ(Δ)^{1−q}(∫_Δk dσ)^q.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RealVariableHarmonicAnalysis §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealVariableHarmonicAnalysis); [PDE §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE).  
Status of the work: planned for RealVariableHarmonicAnalysis, after §5.3.  
Needed by 1 paper (not checked):

- [Simon Bortz, Steve Hofmann, José María Martell, Kaj Nyström, *Solvability of the \(\mathrm{L}^{p}\) Dirichlet problem for the heat equation is equivalent to parabolic uniform rectifiability in the case of a parabolic Lipschitz graph*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01300-1): as Reverse Hölder condition (surface cubes of a parabolic ADR set, densities of caloric measure, uniform over the family)

### Reversed polynomial

Also: Reflected polynomial; Szegő dual polynomial; Reversed polynomial φ_n*.  
For a polynomial P(z)=∑_{j=0}^na_jz^j of formal degree n with complex coefficients, its reversed (Szegő dual) polynomial is P*(z)=∑_{j=0}^nconj(a_{n−j})z^j, equivalently z^nconj(P(1/conj z)) for z≠0. The degree n is part of the data.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [OrthogonalPolynomialsOnTheUnitCircle §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OrthogonalPolynomialsOnTheUnitCircle) (same).  
Status of the work: defined in OrthogonalPolynomialsOnTheUnitCircle (Conventions).  
Needed by 1 paper (not checked):

- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Reflected polynomial (degree-n orthonormal polynomials on the unit circle)

### Reynolds number

Also: Circulation Reynolds number; Re.  
The Reynolds number is a dimensionless parameter comparing inertial and viscous effects, Re=UL/ν for a velocity scale U, a length scale L and kinematic viscosity ν. For vortex flows the circulation Reynolds number is Re=Γ/ν, with Γ the circulation.

Built on: Circulation.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for IncompressibleFluids, after §4.3.  
Needed by 1 paper (not checked):

- [Thierry Gallay, Vladimír Šverák, *Vanishing viscosity limit for axisymmetric vortex rings*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01261-5): as Circulation Reynolds number (circulation Reynolds number Γ/ν of a vortex filament; δ=1/Re)

### Riemannian covering

A Riemannian covering is a smooth covering map p:(M,g)→(N,h) that is a local isometry. Equivalently, the metric upstairs is g=p*h; no connectedness or finite-degree assumption is built into the term.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [RiemannianGeometry §R4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower); [PseudodifferentialOperators §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudodifferentialOperators) (narrower).  
Needed by 1 paper (not checked):

- [Will Hide, Michael Magee, *Near optimal spectral gaps for hyperbolic surfaces*, Annals of Mathematics 198 (2023), no. 2](https://doi.org/10.4007/annals.2023.198.2.6): as Riemannian covering (finite-sheeted coverings of hyperbolic surfaces)

### Riesz mean of eigenvalues

Also: Riesz means of order γ; Eigenvalue moment; Tr(H−λ)_−^γ.  
For a self-adjoint operator H that is bounded below and whose spectrum below λ consists of eigenvalues λ_n(H) of finite multiplicity, its Riesz mean of order γ>0 at λ is Tr(H−λ)_−^γ=Σ_n(λ−λ_n(H))_+^γ, eigenvalues repeated with multiplicity and x_−=max(−x,0); it is the trace of the operator (H−λ)_−^γ given by functional calculus. Equivalently it equals γ∫_{−∞}^λ(λ−μ)^{γ−1}N(H,μ)dμ with N the eigenvalue counting function, and the limit γ→0 recovers N(H,λ).

Built on: Eigenvalue counting function; Self-adjoint operator; Spectral measure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SchrodingerOperatorsAndSpectralTypes, after §1.6.  
Needed by 1 paper (not checked):

- [Rupert L. Frank, Simon Larson, *Riesz means asymptotics for Dirichlet and Neumann Laplacians on Lipschitz domains*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01352-x): as Riesz mean of eigenvalues (Dirichlet and Neumann Laplacians, γ>0, λ≥0)

### Riesz projection

Also: Spectral projection (Riesz); Riesz–Dunford projection; Riesz spectral projector; Unstable spectral subspace.  
For a closed operator L on a complex Banach space and a bounded part σ₀ of its spectrum that is isolated from the rest by a positively oriented rectifiable contour Γ in the resolvent set, P=(2πi)^{-1}∮_Γ(z−L)^{-1}dz is a bounded projection commuting with L whose range and kernel are L-invariant, with σ(L|_{Ran P})=σ₀. If σ₀ is a finite set of eigenvalues of finite algebraic multiplicity, Ran P is the direct sum of their generalized eigenspaces.

Built on: Spectrum of an operator; Generalized eigenspace.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [UnboundedOperators §5.5 Local analytic perturbation and isolated spectral branches (UO-E04a)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators) (narrower).  
Status of the work: planned for UnboundedOperators, after §3.2.  
Needed by 1 paper (not checked):

- [Jiajie Chen, Giorgio Cialdea, Steve Shkoller, Vlad Vicol, *Vorticity blowup in 2D compressible Euler equations*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0061): as Riesz projection (isolated finite spectral sets of the linearized similarity operator, Bochner integral of bounded operators); Unstable spectral subspace (Π_u for the finite set {Re z>−η}, X_u=Ran Π_u (finite-dimensional) and X_s=Ran(I−Π_u))

### Robin boundary condition

Also: Third boundary condition; Impedance boundary condition; Magnetic Robin condition.  
For a second-order operator in divergence form on a domain with C¹ or Lipschitz boundary, a Robin condition prescribes a linear relation between the conormal derivative and the trace, for the Laplacian ∂_{ν_out}u+βu=0 on ∂Ω; it is the natural boundary condition of the form ∫_Ω|∇u|²+∫_{∂Ω}β|Tr u|² on H¹(Ω). For magnetic operators the normal derivative is replaced by ν·(∇−iA)u.

Built on: Normal derivative; Trace operator; Closed quadratic form; Covariant derivative.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeneralEllipticBoundaryProblems §Layer 8: Neumann, Robin and oblique derivative problems](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralEllipticBoundaryProblems) (narrower); [FunctionSpacesOnDomainsAndBoundaries §4.3 Equivalent norms with a boundary term](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionSpacesOnDomainsAndBoundaries) (narrower).  
Status of the work: planned for GeneralEllipticBoundaryProblems, after §8.1.  
Needed by 1 paper (not checked):

- [Søren Fournais, Rupert L. Frank, Magnus Goffeng, Ayman Kachmar, Mikael Sundqvist, *Counting negative eigenvalues for the magnetic Pauli operator*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0029): as Robin boundary condition (magnetic: ν·(∇−iA)u=gu with inward ν and real g, form term +∫g|Tr u|²)

### Roe algebra

Also: C*_Roe(X;H); C*(X).  
For a uniformly locally finite (or proper) metric space X and a Hilbert space H, the Roe algebra C*_Roe(X;H) is the norm closure in B(ℓ²(X;H)) of the *-algebra of locally compact operators of finite propagation. With H separable infinite-dimensional this is the Roe algebra C*(X) of coarse index theory, and its isomorphism type does not depend on the choice of ample module (theorem).

Built on: Locally compact operator; Finite propagation operator; Uniformly locally finite metric space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [OperatorAlgebraDynamics §D2.BoundedSequenceTranslation. The uniform Roe algebra of the integers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (narrower).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Diego Martínez, Federico Vigolo, *C*-rigidity of bounded geometry metric spaces*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-025-00155-3): as Roe algebra (uniformly locally finite X, coefficient Hilbert space H; C*_Roe(X) for H=ℓ²(N))

### Rokhlin property

Also: Rokhlin flow; Rokhlin property for R^k-actions.  
A continuous action β of R^k on a σ-unital C*-algebra B has the Rokhlin property if for every T>0 there are pairwise commuting unitaries u₁,…,u_k in F_{∞,β}(B) with β̃_{∞,t}(u_j)=exp(2πit_j/T)u_j for all t∈R^k; equivalently there is a unital equivariant *-homomorphism from C((R/TZ)^k) with the translation action into F_{∞,β}(B). For k=1 this is Kishimoto's Rokhlin property for flows; analogous but different definitions exist for actions of Z and of finite groups.

Built on: Central sequence algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for OperatorAlgebraDynamics, after §D1.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Rokhlin property (actions of R^k)

### Rotation matrix

Also: R_θ; Planar rotation matrix.  
R_θ=[[cos2πθ,−sin2πθ],[sin2πθ,cos2πθ]]∈SO(2,R), with angle 2πθ for θ∈R/Z.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpecialFunctionsMotionGroupsBessel §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsMotionGroupsBessel) (same); [CharacteristicClasses §1.1d](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (same).  
Needed by 1 paper (not checked):

- [Rui Han, Wilhelm Schlag, *Nonperturbative localization on the strip and Avila’s almost reducibility conjecture*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10038): as Rotation matrix (normalization by 2π, θ mod 1)

### Row–column square-function norm

Also: Noncommutative square-function norm.  
For a finite sequence X=(X_j) in S_p(H), set C_p(X)=‖(∑X_j*X_j)^{1/2}‖_p and R_p(X)=‖(∑X_jX_j*)^{1/2}‖_p. For p≥2 the row–column intersection norm is max(C_p,R_p), while for 1≤p≤2 the sum norm is inf_{X=A+B}(R_p(A)+C_p(B)); infinite sequences are treated by finite truncations and the resulting sum/intersection spaces.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NoncommutativeIntegration §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeIntegration) (wider).  
Needed by 1 paper (not checked):

- [José M. Conde-Alonso, Adrián M. González-Pérez, Javier Parcet, Eduardo Tablate, *Schur multipliers in Schatten-von Neumann classes*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.5): as Row–column square-function norm (Schatten Littlewood–Paley square functions)

### Saddle point

Also: Saddle-type critical point; Non-extremal critical point.  
A critical point p of a real C¹ function u is a saddle point if it is not a local extremum: every neighbourhood of p (relative to the domain, for boundary points) contains points where u>u(p) and points where u<u(p). For C² functions a nondegenerate critical point is a saddle point iff its Hessian is indefinite.

Built on: Critical point; Strict local extremum.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MorseTheory §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseTheory).  
Status of the work: planned for MorseTheory, after §1.2.  
Needed by 1 paper (not checked):

- [Hongbin Chen, Changfeng Gui, Ruofei Yao, *Uniqueness of critical points of the second Neumann eigenfunctions on triangles*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01398-x): as Saddle point (interior and boundary critical points of a second Neumann eigenfunction on a closed triangle)

### Schatten amplification

Also: Schatten matrix amplification.  
For a linear map T:S_p(H)→S_p(K), its mth Schatten amplification acts on m×m operator blocks by [A_ij]↦[T(A_ij)]. Its domain and target use the Schatten p-norms on C^m⊗₂H and C^m⊗₂K, rather than a coordinatewise norm on blocks.

Built on: Hilbert tensor product.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [SchattenClassesAndSchurMultipliers §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchattenClassesAndSchurMultipliers) (narrower); [SchattenClassesAndSchurMultipliers §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchattenClassesAndSchurMultipliers) (narrower).  
Needed by 1 paper (not checked):

- [José M. Conde-Alonso, Adrián M. González-Pérez, Javier Parcet, Eduardo Tablate, *Schur multipliers in Schatten-von Neumann classes*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.5): as Schatten amplification (finite amplifications of Schur multipliers and square functions)

### Schottky set

Also: Complement of disjoint open disks; Round Sierpiński carpet (special case).  
A Schottky set is a subset of the Riemann sphere (more generally of S^n) of the form Ĉ∖⋃_iD_i for a collection of pairwise disjoint open spherical disks D_i. Round Sierpiński carpets and closures of circle domains without point components are examples.

Built on: Spherical disk.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ConformalMapping, after §5.1.  
Needed by 1 paper (not checked):

- [Dimitrios Ntalampekos, *Quasiconformal characterization of Schottky sets*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01447-z): as Schottky set (Riemann sphere, arbitrary collections of disks)

### Sector in the complex plane

Also: Σ_θ; Open sector; Sector S_{φ,ω}.  
For a vertex ω∈R and a half-opening angle φ∈(0,π], the open sector is S_{φ,ω}={λ∈C∖{ω}: |arg(λ−ω)|<φ}, arg the principal argument in (−π,π]; it is symmetric about the ray ω+[0,∞). Resolvent estimates for generators of analytic semigroups use φ>π/2.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [AsymptoticExpansions §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AsymptoticExpansions) (narrower); [AsymptoticExpansions §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AsymptoticExpansions) (narrower).  
Needed by 1 paper (not checked):

- [Jun Geng, Zhongwei Shen, *Resolvent estimates in \(L^{\infty }\) for the Stokes operator in nonsmooth domains*, Inventiones mathematicae 243 (2026), no. 2](https://doi.org/10.1007/s00222-025-01383-4): as Sector in the complex plane (ω=0, Σ_θ={z≠0: |arg z|<π−θ} with θ∈(0,π/2))

### Sectorial operator

Also: Generator of an analytic semigroup (resolvent characterization).  
A linear operator A:D(A)⊂X→X on a complex Banach space, with D(A) not necessarily dense, is sectorial if there are ω∈R, θ∈(π/2,π) and M>0 such that the resolvent set contains S_{θ,ω}={λ≠ω: |arg(λ−ω)|<θ} and ‖(λ−A)^{−1}‖≤M/|λ−ω| there. Other sources (e.g. in H^∞-calculus) call A sectorial when −A satisfies such a bound, i.e. σ(A) lies in a sector around [0,∞).

Built on: Spectrum of an operator; Sector in the complex plane.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RealVariableHarmonicAnalysis §11.1 Sectorial operators and the holomorphic calculus](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealVariableHarmonicAnalysis) (narrower).  
Status of the work: planned for a new roadmap: operator theory: canonical systems and Krein strings, and sectorial operators and analytic semigroups.  
Needed by 1 paper (not checked):

- [Jun Geng, Zhongwei Shen, *Resolvent estimates in \(L^{\infty }\) for the Stokes operator in nonsmooth domains*, Inventiones mathematicae 243 (2026), no. 2](https://doi.org/10.1007/s00222-025-01383-4): as Sectorial operator (ω=0 with angle arbitrarily close to π (bounds on every Σ_θ))

### Self-adjoint operator

Also: Self-adjoint unbounded operator.  
A densely defined linear operator T:D(T)⊂H→H on a complex Hilbert space is self-adjoint when T equals its Hilbert-space adjoint T*, including equality of their domains. The adjoint domain consists of y for which x↦⟨Tx,y⟩ is bounded in the H norm on D(T), and self-adjoint operators are closed but need not be bounded.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SelfAdjointSpectralTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/SelfAdjointSpectralTheory); [SchrodingerOperatorsAndSpectralTypes §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchrodingerOperatorsAndSpectralTypes).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Yulia Karpeshina, Leonid Parnovski, Roman Shterenberg, *Bethe–Sommerfeld Conjecture and absolutely continuous spectrum of multi-dimensional quasi-periodic Schrödinger operators*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.1): as Self-adjoint unbounded operator (unbounded Schrödinger and Laplace operators)

### Self-similar blow-up

Also: Asymptotically self-similar blowup; Self-similarity of the second kind; Self-similar singularity.  
A solution blowing up at time T is asymptotically self-similar if, in similarity variables such as ξ=x/(T−t)^{1/r} and s=−log(T−t), suitably rescaled unknowns converge as t↑T to a stationary profile. Self-similarity is of the second kind when the scaling exponent r is selected by the profile problem (e.g. regularity of the profile) rather than by dimensional analysis.

Built on: Maximal solution.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CriticalDispersiveScattering §8.4 Rigidity for the wave equation: the global case and self-similar blow-up](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CriticalDispersiveScattering); [CriticalDispersiveScattering §8.5 Self-similar variables](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CriticalDispersiveScattering).  
Status of the work: planned for CompressibleEulerEquations, after §1.2.  
Needed by 1 paper (not checked):

- [Jiajie Chen, Giorgio Cialdea, Steve Shkoller, Vlad Vicol, *Vorticity blowup in 2D compressible Euler equations*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0061): as Asymptotically self-similar blowup (pointwise convergence at each ξ>0 of (U,A,Σ) to (Ū,0,Σ̄), with separate axis normalization of vorticity)

### Self-similar solution

Also: Self-similar profile; Backward self-similar solution; Self-similar implosion.  
For an evolution PDE invariant under a scaling group, a backward self-similar solution with blow-up time T has the form u(x,t)=τ^{−β}U(x/τ^{1/r}), τ=T−t>0, for a time-independent profile U and exponents β, r. In self-similarity of the second kind the exponent r is not fixed by dimensional analysis but selected by a condition on the profile (e.g. smooth crossing of a sonic point).

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricWaveEquations §3.5 Local theory above the scaling regularity](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricWaveEquations); [CriticalDispersiveScattering §8.4 Rigidity for the wave equation: the global case and self-similar blow-up](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CriticalDispersiveScattering).  
Status of the work: planned for CompressibleEulerEquations, after §1.2.  
Needed by 1 paper (not checked):

- [Tristan Buckmaster, Gonzalo Cao-Labora, Javier Gómez-Serrano, *Smooth imploding solutions for 3D compressible fluids*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.12): as Self-similar solution (radial compressible Euler: u=R U(ξ)/(rτ), σ=R S(ξ)/(√α rτ), ξ=log(R/τ^{1/r}), r>1 selected by smooth sonic crossing)

### Selfless C*-algebra

Also: Selfless C*-probability space; Selfless in the sense of Robert.  
A C*-probability space (A,ρ), A unital and ρ a faithful state, is selfless if the first-factor embedding of A into the reduced free product of (A,ρ) with a free group C*-probability space (C*_r(F),τ) is existential. A sufficient criterion is a *-homomorphism (A,ρ)∗(C*_r(Z),τ)→A^U restricting to the diagonal embedding on A, for some free ultrafilter U, i.e. a Haar unitary in A^U freely independent from A with respect to ρ^U.

Built on: State on a C*-algebra; Reduced free product of C*-algebras; Existential embedding of C*-algebras; Ultrapower of a C*-algebra; Haar unitary; Reduced group C*-algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FreeProbability, after §3.6.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Selfless C*-algebra (Robert's definition and criterion, applied to reduced group C*-algebras)

### Semiclassical Lieb–Thirring constant

Also: Semiclassical constant; Weyl constant; L^sc_{γ,d}; Classical phase-space constant.  
For γ≥0 and d≥1, L^sc_{γ,d}=(2π)^{−d}∫_{R^d}(|ξ|²−1)_−^γdξ=Γ(γ+1)/((4π)^{d/2}Γ(γ+d/2+1)), where x_−=max(−x,0) and (x)_−^0 is the indicator of x<0. It is the coefficient in the Weyl asymptotics Tr(−Δ_Ω−λ)_−^γ∼L^sc_{γ,d}|Ω|λ^{γ+d/2} as λ→∞ and the benchmark constant in Lieb–Thirring and Berezin–Li–Yau inequalities.

Built on: Riesz mean of eigenvalues.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for WeylsLawForDirichletEigenvalues, after §3.1.  
Needed by 1 paper (not checked):

- [Rupert L. Frank, Simon Larson, *Riesz means asymptotics for Dirichlet and Neumann Laplacians on Lipschitz domains*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01352-x): as Semiclassical constant (general γ≥0, d≥1)

### Separated boundary condition

Also: Schrödinger boundary condition; Separated self-adjoint boundary condition; Robin boundary condition in angle form.  
At a regular endpoint a of a Sturm–Liouville or Schrödinger equation, a separated self-adjoint boundary condition is cos β f(a)+sin β f′(a)=0 for a fixed angle β∈[0,π); β=0 is the Dirichlet and β=π/2 the Neumann condition, the other angles are Robin conditions. With a condition at the other endpoint, or the limit-point case there, it selects a self-adjoint realization.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Schrödinger boundary condition (left endpoint 0 of the half-line)

### Separated part of the spectrum

Also: Isolated spectral patch; Isolated spectral subset; Spectral island.  
If the spectrum of a closed operator T splits as σ′∪σ″ with σ′ bounded and separated from σ″ by a closed curve Γ (for self-adjoint T: dist(σ′,σ″)>0), the Riesz projection P=(2πi)^{−1}∮_Γ(z−T)^{−1}dz reduces T and σ(T|_{PH})=σ′. For self-adjoint T, P is the spectral projection 1_{σ′}(T).

Built on: Spectrum of an operator; Spectral measure.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [BanachAlgebras §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachAlgebras) (narrower); [SelfAdjointSpectralTheory §E.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/SelfAdjointSpectralTheory) (narrower); [SelfAdjointSpectralTheory §C.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/SelfAdjointSpectralTheory) (narrower); [UnboundedOperators §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators) (narrower).  
Needed by 1 paper (not checked):

- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Isolated spectral patch (finite-volume torus Hamiltonian, patch of possibly several eigenvalues, projector zero-extended to the full torus)

### Sequence algebra

Also: Continuous sequence algebra; A_∞; Asymptotic sequence algebra.  
For a C*-algebra B, the sequence algebra is B_∞=ℓ^∞(N,B)/c₀(N,B), with B embedded as constant sequences. For a continuous action β of a locally compact group, its continuous part B_{∞,β} is the image of the bounded sequences whose orbit map g↦(β_g(b_n))_n is norm continuous into ℓ^∞(N,B); it carries the induced continuous action β_∞.

Built on: Quotient C*-algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CStarClassification §5.1 Sequence algebras and ultrapowers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarClassification) (narrower).  
Status of the work: planned for CStarClassification, after §5.1.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Continuous sequence algebra (β-continuous part B_{∞,β} with induced action)

### Serrin's overdetermined problem

Also: Serrin problem; One-phase overdetermined elliptic problem; Exceptional domain (case f≡0).  
Given a Lipschitz f:R→R, find an open set Ω⊂R^n and u∈C²(Ω)∩C¹(Ω̄) with −Δu=f(u) and u>0 in Ω, u=0 and |∇u|=c (a positive constant, often normalized to 1) on ∂Ω. Serrin proved that for bounded connected C² domains Ω is a ball; unbounded solutions (e.g. periodic Delaunay-type domains) are studied separately, and for f≡0 the domains carrying such a positive harmonic u, necessarily unbounded, are called exceptional domains.

Built on: Laplace operator; Hölder space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: phase transitions and free boundaries: Allen–Cahn, one-phase Bernoulli and blow-up limits.  
Needed by 1 paper (not checked):

- [Juan Dávila, Manuel del Pino, Monica Musso, Miles H. Wheeler, *Overhanging solitary water waves*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01404-w): as Serrin's overdetermined problem (f≡ω constant, unbounded periodic Delaunay-type domains in R², C^{2,α}); Exceptional domain (f≡0: positive harmonic ψ with ψ=0 and |∇ψ|=1 on ∂Ω (exceptional domains))

### Shading

Also: Shading of a family of tubes; τ-dense shading; Uniformly τ-dense shading.  
A shading of a finite family 𝒯 of sets, typically δ-tubes, is a choice of measurable subsets Y(T)⊂T, T∈𝒯. It is τ-dense if Σ_T|Y(T)|≥τΣ_T|T| and uniformly τ-dense if |Y(T)|≥τ|T| for every T; the pair is often written (𝒯,Y)_δ.

Built on: δ-tube.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ProjectionsSlicesAndKakeya, after §5.2.  
Needed by 1 paper (not checked):

- [Hong Wang, Joshua Zahl, *The Assouad dimension of Kakeya sets in \(\mathbb{R}^{3}\)*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01336-x): as Shading (families of δ-tubes, δ^η-dense shadings)

### Sheaf of holomorphic functions

Also: Holomorphic structure sheaf; O_X.  
For an open U⊂C^m or a complex manifold, the sheaf O assigns to each open set the C-algebra of holomorphic functions on it. For an analytic set A⊂U it assigns the functions that are locally restrictions of ambient holomorphic functions, i.e. O_A=O_U/I_A with I_A the ideal sheaf of germs vanishing on A.

Built on: Analytic set.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ComplexComparisonPartII §C0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [ComplexComparisonPartII §C-1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [ComplexKahlerGeometry §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Holomorphic structure sheaf (open sets and reduced analytic sets)

### Shilov boundary

Also: Distinguished boundary; Šilov boundary.  
For a bounded domain D⊂C^n, its Shilov boundary is the smallest closed subset S of the closure of D such that every function holomorphic on D and continuous on its closure attains its maximum modulus on S; its existence is Shilov's theorem for the uniform algebra A(D). For the polydisc it is the torus, for the ball the sphere, and for D_{p,q} it is {Z: Z*Z=I_q}.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Sung-Yeon Kim, *Rationality of proper holomorphic maps between bounded symmetric domains of type one*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0060): as Shilov boundary (type I domains, explicit locus)

### Short-time Fourier transform

Also: STFT; Gabor transform; Windowed Fourier transform; Voice transform; Coherent state transform.  
For a window g∈L²(R^d)∖{0} and f∈L²(R^d), V_gf(x,ω)=∫_{R^d}f(y)\overline{g(y−x)}e^{−2πiy·ω}dy=⟨f,π(x,ω)g⟩ for (x,ω)∈R^{2d}, π the time-frequency shift; V_gf is bounded and continuous and ‖V_gf‖_{L²(R^{2d})}=‖f‖₂‖g‖₂, so V_g is an isometry L²(R^d)→L²(R^{2d}) when ‖g‖₂=1. With a Schwartz window it extends to tempered distributions.

Built on: Time-frequency shift.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [TimeFrequencyAnalysis §1.2 Continuous coefficient, Fourier slice, and covariance](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TimeFrequencyAnalysis) (narrower); [TimeFrequencyAnalysis §1.3 The L² analysis map and mixed-window Moyal](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TimeFrequencyAnalysis).  
Status of the work: defined in TimeFrequencyAnalysis §1.3.  
Needed by 1 paper (not checked):

- [Jaime Gómez, André Guerra, João P. G. Ramos, Paolo Tilli, *Stability of the Faber-Krahn inequality for the short-time Fourier transform*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01248-2): as Short-time Fourier transform (normalized Gaussian window φ, L²(R^d), isometry V:L²(R^d)→L²(R^{2d}))

### Simple vertex operator algebra

Also: Simple VOA; CFT-type VOA (unitary case).  
A vertex operator algebra V is simple if it has no ideals other than 0 and V, equivalently if it is irreducible as a module over itself. V is of CFT type if V(n)=0 for n<0 and V(0)=CΩ; for unitary VOAs simplicity is equivalent to being of CFT type.

Built on: Vertex operator algebra; Module over a vertex operator algebra.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [VertexOperatorAlgebrasAndTensorCategories §Layer 0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VertexOperatorAlgebrasAndTensorCategories).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Simple vertex operator algebra (unitary simple VOAs, equivalently of CFT type)

### Sine kernel

Also: Sinc kernel; Bulk kernel.  
For a>0, the sine kernel is S_a(z,w)=sin(a(z−conj w))/(a(z−conj w)) for z≠conj w and 1 when z=conj w; it is entire in z and anti-entire in w. The choice a=π corresponds to unit mean spacing on the real line.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [RandomMatrices §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices) (narrower); [DiracScatteringAndNonlinearFourierTransform §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiracScatteringAndNonlinearFourierTransform) (narrower).  
Needed by 1 paper (not checked):

- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Sine kernel (a=π on the real line, a=1/2 in the angular unit-circle scaling)

### Single-layer potential

Also: Single-layer operator; Simple-layer potential.  
For a closed set Σ⊂R^d carrying a measure σ (typically a boundary with surface measure) and a density f on Σ, the single-layer potential is Sf(x)=∫_ΣE(x−y)f(y)dσ(y), where E is the fundamental solution of the Laplacian (c_d|x|^{2−d} for d≥3, a multiple of log|x| for d=2). It is harmonic off Σ, and the boundary single-layer operator is given by the same integral at σ-a.e. x∈Σ.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BoundaryIntegralEquationsAndBoundaryElements §2.2 The fundamental solution and the potentials](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BoundaryIntegralEquationsAndBoundaryElements) (narrower).  
Status of the work: planned for BoundaryIntegralEquationsAndBoundaryElements, after §4.1.  
Needed by 1 paper (not checked):

- [Mihalis Mourgoglou, Xavier Tolsa, *The regularity problem for the Laplace equation in rough domains*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0044): as Single-layer potential (boundary operator on an n-AD-regular ∂Ω⊂R^{n+1}, from L^p(σ) to the Hajłasz space W^{1,p})

### Singular continuous spectrum

Also: SC spectrum.  
For a self-adjoint operator T with spectral measure E, let H_sc be the closed reducing subspace of vectors f whose scalar spectral measure μ_f(B)=⟨f,E(B)f⟩ has no atoms and is singular with respect to Lebesgue measure. The singular continuous spectrum σ_sc(T) is the spectrum of the restriction of T to H_sc, empty when H_sc={0}; H=H_pp⊕H_ac⊕H_sc.

Built on: Spectral measure; Absolutely continuous spectrum; Spectrum of an operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchrodingerOperatorsAndSpectralTypes §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchrodingerOperatorsAndSpectralTypes) (same); [UnboundedOperators §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators) (same).  
Needed by 1 paper (not checked):

- [Alexander Pushnitski, Alexander Sobolev, *Hankel operators with band spectra and elliptic functions*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0043): as Singular continuous spectrum (bounded self-adjoint periodic Hankel operators; absence means H_sc={0})

### Singular free-boundary point

Also: Singular point; Singular set of the free boundary; Σ.  
In the obstacle problem with Δu=1_{u>0}, or the Stefan problem in integrated form, a free boundary point z₀ is singular if the quadratic blow-ups of u at z₀ converge to p(x)=½xᵀAx with A symmetric positive semidefinite and tr A=1 (time-independent in the parabolic case), as opposed to regular points with half-space blow-ups ½(x·e)_+²; equivalently the contact set {u=0} has zero density at z₀. The singular set Σ is the set of singular points.

Built on: Free boundary; Blow-up limit; Coincidence set.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CoulombAndRieszGases §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CoulombAndRieszGases).  
Status of the work: planned for a new roadmap: phase transitions and free boundaries: Allen–Cahn, one-phase Bernoulli and blow-up limits.  
Needed by 1 paper (not checked):

- [Alessio Figalli, Xavier Ros-Oton, Joaquim Serra, *The singular set in the Stefan problem*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1026): as Singular point (one-phase Stefan problem, parabolic blow-ups with time-independent quadratic profile)

### Singular support

The singular support of a distribution on a smooth manifold is the complement of the union of open sets on which it is represented by a smooth function, or a smooth density according to the test convention. Thus it records failure of local smoothness and contains no directional cotangent information.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PseudodifferentialOperators §9.1 Wavefront detection and elliptic regularity](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudodifferentialOperators).  
Status of the work: planned for ComplexKahlerGeometry, after §5.2.  
Needed by 1 paper (not checked):

- [Hamid Hezari, Steve Zelditch, *One can hear the shape of ellipses of small eccentricity*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.4): as Singular support (distributional wave trace on the time line)

### Slim geodesic triangle

Also: δ-slim triangle; δ-thin triangle; Rips condition.  
In a geodesic metric space, a geodesic triangle with vertices x,y,z is a choice of geodesic segments [x,y],[y,z],[z,x]; it is δ-slim (δ≥0) if each side lies in the closed δ-neighbourhood of the union of the other two sides.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Christina Karafyllia, Dimitrios Ntalampekos, *Uniformization of Gromov hyperbolic domains by circle domains*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0076): as Thin geodesic triangle (general, all three sides tested)

### Sobolev space of differential forms with exterior derivative

Also: Partial Sobolev space; W^{d,p} space.  
For a Riemannian domain U, degree k and 1≤p≤∞, W^{d,p}(U;Λ^k) consists of L^p k-forms ω whose distributional exterior derivative dω also belongs to L^p. It carries the graph norm ‖ω‖_p+‖dω‖_p, and in top degree dω=0; unlike componentwise W^{1,p}, only exterior differentiation is controlled.

Built on: Weak exterior derivative.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [SobolevDifferentialForms §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevDifferentialForms) (narrower).  
Needed by 1 paper (not checked):

- [Susanna Heikkilä, Pekka Pankka, *De Rham algebras of closed quasiregularly elliptic manifolds are Euclidean*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.3): as Partial Sobolev space (U=B₂^n, p=n/k, the same p on ω and dω)

### Solitary water wave

Also: Solitary wave; Solitary wave with vorticity.  
A solitary water wave is a steady water wave on a horizontally unbounded domain whose fluid domain tends, as x₁→±∞, to a strip {−d<x₂<0} and whose stream function tends to that of a laminar (shear) flow Ψ_S(x₂), for constant vorticity ω the uniform shear Ψ_S=−cx₂−½ωx₂². The mode of convergence at infinity (e.g. uniformly with derivatives on vertical sections) must be specified.

Built on: Steady water wave; Shear flow.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap FluidInterfacesAndBoundaryLayersDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Juan Dávila, Manuel del Pino, Monica Musso, Miles H. Wheeler, *Overhanging solitary water waves*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01404-w): as Solitary water wave (constant vorticity ω, normalized c=d=1, Q=½, β=1−ω/2 (problem (1.8)))

### Soliton resolution

Also: Continuous-time soliton resolution; Sequential soliton resolution; Bubble decomposition; Soliton resolution property.  
A finite-energy solution u on its maximal forward interval [0,T₊) satisfies soliton resolution if, for t near T₊, u(t)=B(t)+R(t)+g(t). Here B(t) is a multi-bubble configuration with a fixed number of bubbles, fixed signs and continuous parameters that are asymptotically separated as t→T₊; R is the radiation (a free solution if T₊=∞, a fixed finite-energy state if T₊<∞); and ‖g(t)‖ in the energy norm tends to 0. The continuous-time version requires this for all t→T₊; the sequential version only along some sequence t_n→T₊, with parameters depending on n.

Built on: Maximal solution; Strong solution; Multi-bubble configuration; Radiation term; Asymptotic scale separation; Homogeneous Sobolev space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CriticalDispersiveScattering §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CriticalDispersiveScattering); [CriticalDispersiveScattering §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CriticalDispersiveScattering).  
Status of the work: planned for a new roadmap: partial differential equations: nonlocal operators with jump kernels, elliptic homogenization, the hyperbolic Yang–Mills equation and soliton resolution for critical waves.  
Needed by 1 paper (not checked):

- [Jacek Jendrej, Andrew Lawrie, *Soliton resolution for energy-critical wave maps in the equivariant case*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1012): as Soliton resolution (k-equivariant wave maps R^{1+2}→S², k≥1, data in an energy sector; continuous time, T₊=∞ (λ_{N+1}=t, N≥0) and T₊<∞ (λ_{N+1}=T₊−t, N≥1))

### Space of a-harmonic functions of polynomial growth

Also: A_k(R^d); Liouville space A_1; a-harmonic functions of first-order growth.  
For a coefficient field a on R^d, an integer k≥0 and θ∈(0,1), A_k(R^d) is the linear space of a-harmonic v∈H¹_loc(R^d) (weak solutions of −∇·a∇v=0 in R^d) with limsup_{r→∞}r^{−(k+θ)}‖v‖_{L̲²(B_r)}=0. For constant a it is the space of a-harmonic polynomials of degree at most k; large-scale Liouville theorems identify it for homogenizing random fields.

Built on: Weak solution of a divergence-form elliptic equation; Volume-normalized norm; Local Sobolev space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EllipticProblemsOnNonsmoothDomains §7.3 The plane and exterior Neumann problems](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticProblemsOnNonsmoothDomains).  
Status of the work: planned for PDE, after §4.1.  
Needed by 1 paper (not checked):

- [Scott Armstrong, Tuomo Kuusi, *Renormalization group and elliptic homogenization in high contrast*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01370-9): as Space of a-harmonic functions of first-order growth (k=1, weighted H¹_{s,loc}, Euclidean balls)

### Space of solenoidal vector fields

Also: L^p_σ(Ω); L^∞_σ(Ω); C_{0,σ}(Ω); Solenoidal Lebesgue space.  
For an open Ω⊂R^d and 1≤p<∞, L^p_σ(Ω) is the closure in L^p(Ω;C^d) of C^∞_{0,σ}(Ω)={F∈C_c^∞(Ω;C^d): div F=0}; for bounded Lipschitz Ω and 1<p<∞ it equals {F∈L^p: div F=0 in Ω, F·n=0 on ∂Ω} with the weak normal trace. For p=∞ the two descriptions differ: L^∞_σ(Ω)={F∈L^∞: div F=0, F·n=0 weakly}, while C_{0,σ}(Ω), the closure of C^∞_{0,σ}(Ω) in the sup norm, equals {F∈C(Ω̄): div F=0, F=0 on ∂Ω} on bounded Lipschitz domains.

Built on: Divergence-free vector field; Normal trace.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IncompressibleFluids §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids) (narrower).  
Status of the work: planned for EllipticSystemsAndElasticity, after §10.1.  
Needed by 1 paper (not checked):

- [Jun Geng, Zhongwei Shen, *Resolvent estimates in \(L^{\infty }\) for the Stokes operator in nonsmooth domains*, Inventiones mathematicae 243 (2026), no. 2](https://doi.org/10.1007/s00222-025-01383-4): as Space of bounded solenoidal vector fields L^∞_σ(Ω) (L^∞_σ(Ω) on bounded Lipschitz and exterior domains); Space C_{0,σ}(Ω) (C_{0,σ}(Ω), uniform closure of C^∞_{0,σ}(Ω))

### Special Lagrangian equation

Also: Special Lagrangian potential equation.  
For a constant phase c∈(−nπ/2,nπ/2), the special Lagrangian equation for u on a domain of R^n is ∑_iarctan λ_i(D²u)=c; for C² solutions the gradient graph of u is a special Lagrangian submanifold of C^n. Nonsmooth solutions are understood in the viscosity sense.

Built on: Lagrangian phase operator; Viscosity solution.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CalibratedGeometry §5.4 Gradient graphs](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry) (narrower).  
Status of the work: planned for CalibratedGeometry, after §5.4.  
Needed by 1 paper (not checked):

- [Connor Mooney, Ovidiu Savin, *Non C1 solutions to the special Lagrangian equation*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2024-0002): as Special Lagrangian equation (n=3, c∈[0,π/2), viscosity solutions)

### Special linear Lie algebra over a division algebra

Also: sl_n(K); sl_n(R); sl_n(C); sl_n(H); su*(2n).  
For K=R, C or the quaternions H, sl_n(K)={X∈M_n(K): Re tr X=0} with the commutator bracket, viewed as a real Lie algebra. For K=R and C this is the usual trace-zero condition, and sl_n(H)≅su*(2n). Its real rank is n−1, and its restricted root system is of type A_{n−1} with multiplicities 1, 2, 4 respectively.

Built on: Restricted root system.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RealSemisimpleLieGroups §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups); [RealSemisimpleLieGroups §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups); [RealSemisimpleLieGroups §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups).  
Status of the work: planned for RealSemisimpleLieGroups, after §1.2.  
Needed by 1 paper (not checked):

- [Christopher Lutsko, Tobias Weich, Lasse L. Wolf, *Polyhedral bounds on the joint spectrum and temperedness of locally symmetric spaces*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2026-0003): as Special linear Lie algebra over a division algebra (n=3: real rank 2 with restricted root system A₂ (excluded cases))

### Spectral band

For an operator decomposed as a direct integral with band functions E_j, the j-th spectral band is the range E_j(Ω) of the band function over the quasimomentum set; for continuous E_j on a compact connected Ω it is a closed bounded interval, degenerate exactly for a flat band. Under such continuity the spectrum of the full operator is the closure of the union of the bands.

Built on: Band function.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SpecialFunctionsMathieu §3.5 Band functions `λ_ν(q)`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsMathieu); [SpecialFunctionsMathieu §7.2 Strict ordering and the band edges](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsMathieu).  
Status of the work: planned for SpecialFunctionsMathieu, after §3.5.  
Needed by 1 paper (not checked):

- [Alexander Pushnitski, Alexander Sobolev, *Hankel operators with band spectra and elliptic functions*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0043): as Spectral band (closed bounded nondegenerate interval traced by a nonconstant band function over [0,ω/2])

### Spectral gap

For a nonnegative self-adjoint operator T with zero in its spectrum, the gap above zero is inf(σ(T)∩(0,∞)), taking inf ∅=+∞; a positive finite value separates zero from the remaining spectrum. This definition includes continuous spectrum and does not require the gap endpoint to be an eigenvalue.

Built on: Self-adjoint operator; Spectrum of an operator.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [SchrodingerOperatorsAndSpectralTypes §3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchrodingerOperatorsAndSpectralTypes) (narrower); [CongruenceSpectralGap §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CongruenceSpectralGap) (narrower).  
Needed by 1 paper (not checked):

- [Will Hide, Michael Magee, *Near optimal spectral gaps for hyperbolic surfaces*, Annals of Mathematics 198 (2023), no. 2](https://doi.org/10.4007/annals.2023.198.2.6): as Spectral gap (Laplacian on a connected finite-area hyperbolic surface)

### Spectral invariant

A spectral invariant is an assignment to specified operators or geometric objects that takes the same value whenever their specified spectral data agree. For compact Laplace problems the data are the eigenvalues with multiplicity and a fixed boundary condition, and invariants valued in distributions may be taken modulo smooth functions if stated.

Built on: Isospectrality.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: spectral geometry of the Laplacian: the Steklov problem, isospectrality, extremal eigenvalues and nodal sets.  
Needed by 1 paper (not checked):

- [Hamid Hezari, Steve Zelditch, *One can hear the shape of ellipses of small eccentricity*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.4): as Spectral invariant (domain invariants and localized wave-trace germs)

### Spectral multiplicity function

Also: Multiplicity function; Hahn–Hellinger multiplicity.  
For a self-adjoint operator A on a separable Hilbert space, the spectral theorem in multiplicity form gives a finite Borel measure μ of maximal spectral type and a measurable ν:R→{1,2,…,∞} such that A is unitarily equivalent to multiplication by x on the direct integral ∫^⊕C^{ν(x)}dμ(x). The function ν is determined μ-a.e. (and μ up to equivalence); the multiplicity of a spectral component, such as the absolutely continuous part, is ν on that component.

Built on: Spectral measure; Direct integral of Hilbert spaces.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SelfAdjointSpectralTheory §B.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/SelfAdjointSpectralTheory) (wider); [VonNeumannAlgebras §V4.0.Multiplication](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (wider).  
Needed by 1 paper (not checked):

- [Alexander Pushnitski, Alexander Sobolev, *Hankel operators with band spectra and elliptic functions*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0043): as Spectral multiplicity function (multiplicity two of the absolutely continuous part of periodic Hankel operators, ν=2 a.e.)

### Spectral stability

Also: Spectrally stable steady state; Linear instability; Spectral instability; Unstable eigenvalue.  
Let a steady state of an evolution equation have linearized operator L, a closed operator on a specified space X of perturbations. It is spectrally stable in X if σ(L) contains no point with positive real part, and linearly (spectrally) unstable if L has an eigenvalue λ with Re λ>0, giving the exponentially growing solution e^{λt}v of ∂_tv=Lv. In Hamiltonian settings σ(L) is symmetric under λ↦−λ and λ↦λ̄, so spectral stability means σ(L)⊂iR; the class of perturbations (e.g. 2π- or 4π-periodic) is part of the statement.

Built on: Spectrum of an operator.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SolitaryWavesAndBlowUp §10.4 Linear instability of radial bound states](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SolitaryWavesAndBlowUp).  
Status of the work: planned for OneParameterSemigroups.  
Needed by 1 paper (not checked):

- [Shasha Liao, Zhiwu Lin, Hao Zhu, *On the stability and instability of Kelvin–Stuart cat’s-eye flows*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01426-4): as Spectral stability (linearized Euler operator about Kelvin–Stuart vortices, for given perturbation classes); Linear instability (linear instability: an eigenvalue with Re λ>0); Coalescence instability (coalescence instability: linear instability of the magnetic-island chain under 4π-periodic (double-period) perturbations of the linearized ideal MHD operator)

### Spectrally determined domain

Also: Spectral determination; Spectral uniqueness.  
A domain is spectrally determined within a specified class if every member of that class with the same Laplace eigenvalue multiset is an ambient isometric image of it. The boundary condition, allowed class and equivalence by isometry are fixed as part of this property.

Built on: Isospectrality.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: spectral geometry of the Laplacian: the Steklov problem, isospectrality, extremal eigenvalues and nodal sets.  
Needed by 1 paper (not checked):

- [Hamid Hezari, Steve Zelditch, *One can hear the shape of ellipses of small eccentricity*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.4): as Spectral determination (smooth bounded planar domains; Dirichlet and Neumann versions)

### Spectrum of a C*-algebra

Also: Unitary dual; Â; Dual of a C*-algebra.  
The spectrum B̂ of a C*-algebra B is the set of unitary-equivalence classes of irreducible *-representations of B, π and σ being equivalent if a unitary U:H_π→H_σ satisfies Uπ(b)=σ(b)U for all b. It carries the topology pulled back from the hull–kernel topology of the primitive ideal space; for commutative B it is the Gelfand spectrum.

Built on: Irreducible representation of a C*-algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [HilbertModules §5.8 The unitary dual, the trace and continuous trace](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModules) (same).  
Status of the work: defined in HilbertModules §5.8.  
Needed by 1 paper (not checked):

- [Boris Bilich, Adam Dor-On, *Arveson’s hyperrigidity conjecture is false*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10041): as Spectrum of a C*-algebra (as a set, no topology needed)

### Spherical disk

Also: Geometric disk in the Riemann sphere; Open spherical disk; Circular disk.  
An open spherical disk is a ball B(a,r)={z∈Ĉ: σ(z,a)<r} of the spherical metric with 0<r<π; equivalently the image of the unit disk under a Möbius transformation, i.e. a Euclidean open disk, the complement of a closed Euclidean disk together with ∞, or an open half-plane. Its boundary is a circle of Ĉ, and closed spherical disks are the closures.

Built on: Spherical metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ConformalMapping, after §4.2.  
Needed by 1 paper (not checked):

- [Dimitrios Ntalampekos, *Quasiconformal characterization of Schottky sets*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01447-z): as Geometric disk in the Riemann sphere (general)

### Spherical harmonic projection

Also: Angular mode; Spherical harmonic decomposition; Projection onto spherical harmonics of degree L.  
For f∈L²(S^{d−1}), its projection onto the space H_L of spherical harmonics of degree L (the eigenspace of −Δ_{S^{d−1}} with eigenvalue L(L+d−2)) is P_Lf=Σ_k⟨f,Y_{L,k}⟩Y_{L,k} for any orthonormal basis (Y_{L,k}) of H_L; the coefficients ⟨f,Y_{L,k}⟩ are the angular modes. For functions on R×I×S^{d−1} the projection acts in the angular variable.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SpecialFunctionsHigherSpheres §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsHigherSpheres); [TimeHarmonicScattering §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TimeHarmonicScattering).  
Status of the work: defined in SpecialFunctionsHigherSpheres §4.1.  
Needed by 1 paper (not checked):

- [Yakov Shlapentokh-Rothman, Maxime Van de Moortel, *Polynomial time decay for solutions of the Klein–Gordon equation on a subextremal Reissner–Nordström black hole*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0020): as Spherical harmonic projection (S², applied for each (t*,r), degeneracy index suppressed)

### Spherical Radon transform

Also: Funk transform; Funk–Radon transform; Minkowski–Funk transform.  
For f∈C(S^{n−1}), (Rf)(u)=∫_{S^{n−1}∩u^⊥}f dσ_u, σ_u the uniform probability measure on the great subsphere orthogonal to u (other sources use (n−2)-dimensional Hausdorff measure). R is symmetric, annihilates odd functions, and with the probability normalization is a contraction on every L^p(S^{n−1}), extending to L^p by density.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SpecialFunctionsHigherSpheres, after §4.3.  
Needed by 1 paper (not checked):

- [Emanuel Milman, Shahar Shabelman, Amir Yehudayoff, *Fixed and periodic points of the intersection body operator*, Inventiones mathematicae 241 (2025), no. 2](https://doi.org/10.1007/s00222-025-01342-z): as Spherical Radon transform (probability normalization, extension to L² and hence to L^∞(S^{n−1}))

### Split property

Also: Split inclusion.  
A conformal net (or any net of von Neumann algebras with vacuum) has the split property if for intervals I,J with the closure of I contained in J there is a type I factor F with A(I)⊂F⊂A(J); equivalently A(I)∨A(J′) is naturally isomorphic to the von Neumann tensor product A(I)⊗̄A(J′).

Built on: Conformal net; Von Neumann tensor product; Von Neumann factor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Split property (conformal nets on S¹)

### Splitting number of a tree

Also: Tree splitting number; split(T).  
For a ray R in a subtree S, split(R) is the number of splitting vertices of S on R, possibly ∞. For S rooted at v, split_S(v)=min_{R∈R_S(v)}split(R). For a tree T and v∈T, split_T(v)=sup split_S(v) over subtrees S⊂T rooted at v, and split(T)=sup_{v∈T}split_T(v).

Built on: Maximal path in a rooted tree; Splitting vertex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BienaymeGaltonWatsonTrees, after §1.3.  
Needed by 1 paper (not checked):

- [Paul Hagelstein, Blanca Radillo-Murguia, Alexander Stokolos, *Probabilistic construction of Kakeya-type sets in R2 associated to separated sets of directions*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0025): as Splitting number (subtrees of the binary tree encoding direction sets)

### Splitting vertex

Also: Branching vertex.  
A vertex v of a subtree T of the rooted binary tree splits in T if both children of v in the ambient tree belong to T. In a general rooted tree, it is a vertex with at least two children in the subtree. Splitting depends on the subtree: passing to a smaller subtree can remove a split.

Built on: Full binary tree.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BienaymeGaltonWatsonTrees, after §1.3.  
Needed by 1 paper (not checked):

- [Paul Hagelstein, Blanca Radillo-Murguia, Alexander Stokolos, *Probabilistic construction of Kakeya-type sets in R2 associated to separated sets of directions*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0025): as Splitting vertex (subtrees of the binary tree)

### Square function

Also: Littlewood–Paley square function; Frequency square function; Rubio de Francia square function.  
For a family of Fourier projections f↦f_θ onto pieces θ of frequency space (smooth or sharp) with f=Σ_θf_θ, the associated square function is Sf(x)=(Σ_θ|f_θ(x)|²)^{1/2}; the classical Littlewood–Paley square function uses dyadic annuli. Square function estimates compare ‖f‖_{L^p} with ‖Sf‖_{L^p}.

Built on: Littlewood–Paley projection.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [NoncommutativeIntegration §6.1 Row and column spaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeIntegration).  
Status of the work: defined in NoncommutativeIntegration §6.1.  
Needed by 1 paper (not checked):

- [Dominique Maldague, *A sharp square function estimate for the moment curve in \(\mathbb{R}^{3}\)*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01282-0): as Square function (pieces θ of a canonical partition of a neighbourhood of the moment curve in R³ at one scale; L⁷ estimate)

### Stable critical point

Also: Stable solution; Stable stationary point; Inner-stable critical point; Semistable solution.  
A stationary point u of an energy E on an open Ω, with respect to a specified class of compactly supported variations (outer variations u+tφ, φ∈C_c^∞(Ω), or inner variations u∘Ψ_t, ξ∈C_c^∞(Ω;R^n)), is stable if the second variation along every variation of that class is nonnegative. Stability is weaker than local minimality, and it is a local condition: it is imposed on every compactly contained subdomain.

Built on: Stationary point under inner variations; Inner variation; Hessian of a functional.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RiemannianGeometry §R5b. General normal second variation and hypersurface stability](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower).  
Status of the work: planned for VariationalMethods, after §2.1.  
Needed by 1 paper (not checked):

- [Hardy Chan, Xavier Fernández-Real, Alessio Figalli, Joaquim Serra, *Global stable solutions to the free boundary Allen–Cahn and Bernoulli problems in 3D are one-dimensional*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1074): as Stable critical point (inner stability: nonnegative second inner variation of the Alt–Caffarelli or step-potential Allen–Cahn energy in every ball, for classical solutions)

### Stable isomorphism of II₁ factors

Also: Stably isomorphic factors.  
II₁ factors M and N are stably isomorphic if M^t≅N for some t>0, equivalently M⊗B(ℓ²)≅N⊗B(ℓ²).

Built on: Amplification of a II₁ factor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FactorRigidity, after §7.2.  
Needed by 1 paper (not checked):

- [Ionuţ Chifan, Adrian Ioana, Denis Osin, Bin Sun, *Wreath-like products of groups and their von Neumann algebras II: Outer automorphisms*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0028): as Stable isomorphism of II_1 factors (general)

### Star body

Also: Star body with respect to the origin; Class S^n of star bodies.  
A star body in R^n is a compact set K that is star-shaped with respect to the origin and whose radial function ρ_K is positive and continuous on S^{n−1}; then 0 is interior to K, int K={rθ: 0≤r<ρ_K(θ)}, and every ray from the origin meets ∂K exactly once. The family of star bodies in R^n is denoted S^n.

Built on: Star-shaped set; Radial function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (wider).  
Needed by 1 paper (not checked):

- [Emanuel Milman, Shahar Shabelman, Amir Yehudayoff, *Fixed and periodic points of the intersection body operator*, Inventiones mathematicae 241 (2025), no. 2](https://doi.org/10.1007/s00222-025-01342-z): as Star body (positive continuous radial function)

### Star-shaped set

Also: Star set; Star-shaped set with respect to the origin; Star-convex set.  
A set K⊂R^n is star-shaped with respect to x₀ if the segment [x₀,x] lies in K for every x∈K (Mathlib's StarConvex ℝ x₀ K). In geometric tomography (x₀=0) one often requires each ray from the origin to meet K in a closed segment [0,ρ_K(θ)θ], so that K={rθ: θ∈S^{n−1}, 0≤r≤ρ_K(θ)} is determined by its radial function.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometryOfNumbersAndQuadraticArithmetic §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Status of the work: planned for a new roadmap: integral geometry and geometric tomography: star bodies and intersection bodies, Brascamp–Lieb data, smooth valuations and Crofton measures, and simple manifolds for geodesic X-ray transforms.  
Needed by 1 paper (not checked):

- [Emanuel Milman, Shahar Shabelman, Amir Yehudayoff, *Fixed and periodic points of the intersection body operator*, Inventiones mathematicae 241 (2025), no. 2](https://doi.org/10.1007/s00222-025-01342-z): as Star-shaped set (Borel sets, closed ray sections, Borel radial function, not necessarily compact)

### Stationary point under inner variations

Also: Stationary point; Stationary critical point; Inner extremal; Domain-stationary point.  
A function u admissible for an energy E on an open Ω (E(u;D)<∞ for every D⊂⊂Ω) is stationary, or an inner extremal, if its first inner variation vanishes along every compactly supported smooth vector field ξ∈C_c^∞(Ω;R^n). For smooth enough u this is equivalent to a divergence identity for the energy–momentum tensor; for free boundary energies it encodes the free-boundary condition.

Built on: Inner variation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Hardy Chan, Xavier Fernández-Real, Alessio Figalli, Joaquim Serra, *Global stable solutions to the free boundary Allen–Cahn and Bernoulli problems in 3D are one-dimensional*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1074): as Stationary point (Alt–Caffarelli and step-potential Allen–Cahn energies, in every ball of the domain; classical solutions are stationary)

### Stationary random field

Also: Statistically homogeneous random field; Z^d-stationary random field; Stationary random coefficient field; Stationary gradient field.  
Let a group G of translations (R^d or Z^d) act measurably on a probability space (Ω,F,P), e.g. on coefficient fields by (T_ya)(x)=a(x+y). P is G-stationary if P∘T_y^{−1}=P for all y∈G, and a random field F(a,x) is stationary if it is translation covariant, F(T_ya,x)=F(a,x+y), so that its law is invariant under the shifts. Ergodicity (every shift-invariant event has probability 0 or 1) is a separate assumption.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SecondOrderRandomFields §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SecondOrderRandomFields) (narrower); [SpatialPointProcessFoundations §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpatialPointProcessFoundations) (narrower).  
Status of the work: planned for SecondOrderRandomFields, after §1.3.  
Needed by 1 paper (not checked):

- [Scott Armstrong, Tuomo Kuusi, *Renormalization group and elliptic homogenization in high contrast*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01370-9): as Stationary random field (Z^d-stationarity of the law of a coefficient field and of fields such as ∇φ_e)

### Steady Euler flow

Also: Stationary Euler solution; Euler steady state; Steady incompressible Euler flow.  
A steady Euler flow on a domain Ω⊂R^n is a time-independent solution (u,p) of the incompressible Euler equations: (u·∇)u+∇p=0, div u=0 in Ω, u·ν=0 on ∂Ω. In two dimensions, with u=∇^⊥ψ, this is equivalent to ∇^⊥ψ·∇Δψ=0 (the vorticity Δψ is constant along streamlines, i.e. {ψ,Δψ}=0), with ψ constant on each boundary component.

Built on: Incompressible Euler equations; Stream function; Perpendicular gradient.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Tarek M. Elgindi, Yupei Huang, Ayman Said, Chunjing Xie, *A classification theorem for steady Euler flows*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0087): as Steady Euler flow (classical planar solution in stream-function form on a bounded domain, ψ constant on ∂Ω)

### Stealthy hyperuniform point set

Also: Stealthy set; Stealthy hyperuniformity.  
A hyperuniform point set is stealthy if its diffraction measure vanishes on a punctured neighbourhood of the origin: γ̂(B_ε(0)∖{0})=0 for some ε>0, i.e. 0 is an isolated point of the diffraction support.

Built on: Hyperuniform point set; Diffraction measure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Lior Alon, Mario Kummer, Pavel Kurasov, Cynthia Vinzant, *Higher dimensional Fourier quasicrystals from Lee–Yang varieties*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01307-8): as Stealthy hyperuniform set (general)

### Stefan problem

Also: One-phase Stefan problem; Parabolic obstacle problem in integrated temperature; Duvaut formulation.  
The one-phase Stefan problem models melting ice: the temperature θ≥0 solves the heat equation in the liquid region {θ>0}, with θ=0 and the Stefan condition (normal velocity of the interface equal to |∇θ|) on the free boundary. Through the Duvaut transform u(x,t)=∫_0^tθ(x,s)ds it becomes the parabolic obstacle problem u≥0, ∂_tu−Δu=−1_{u>0} in D=Ω×(0,T), ∂_tu≥0 and ∂_tu>0 on {u>0}, solved in distributions by bounded u that are locally C^{1,1} in x and Lipschitz in t.

Built on: Free boundary; Hölder space; Schwartz distribution; Laplace operator.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: phase transitions and free boundaries: Allen–Cahn, one-phase Bernoulli and blow-up limits.  
Needed by 1 paper (not checked):

- [Alessio Figalli, Xavier Ros-Oton, Joaquim Serra, *The singular set in the Stefan problem*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1026): as Stefan problem (interior solutions in integrated-temperature form, no initial or boundary data, regular representative)
