# Analysis & PDE: definitions 501 to 600 of 924

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Inner variation

Also: Domain variation; First inner variation; Second inner variation; Variation of the independent variable.  
Let E(u;Ω) be an energy of functions on an open Ω⊂R^n, e.g. an integral functional. For a vector field ξ∈C_c^∞(Ω;R^n), Ψ_t(x)=x+tξ(x) is, for |t| small, a diffeomorphism of Ω equal to the identity outside supp ξ; the first and second inner variations of E at u along ξ are the first and second derivatives at t=0 of t↦E(u∘Ψ_t;Ω) (or of E(u∘Ψ_t^{-1};Ω)), when they exist. Unlike outer variations u+tφ, they deform the domain and so preserve constraints on the values of u such as u≥0 or |u|≤1.

Built on: Integral functional.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Hardy Chan, Xavier Fernández-Real, Alessio Figalli, Joaquim Serra, *Global stable solutions to the free boundary Allen–Cahn and Bernoulli problems in 3D are one-dimensional*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1074): as Inner variation (Ψ_t=x+tξ with composition u∘Ψ_t, first and second variations of the Alt–Caffarelli and step-potential Allen–Cahn energies)

### Inner variation equation

Also: Inner critical map; Domain variation equation; Energy–momentum equations; Critical point for inner variations.  
For a functional E(u)=∫_ΩF(Du)dx, a map u is inner critical if d/dε|_{ε=0}E(u∘(x+εΦ))=0 for all Φ∈C_c^∞(Ω;R^m), equivalently div(F(Du)I_m−Duᵀ∂F(Du))=0 in distributions (the energy–momentum tensor is divergence free). For the area integrand this reads ∂_i(√(det g)g^{ij})=0, j=1,…,m.

Built on: Non-parametric area functional.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Jonas Hirsch, Connor Mooney, Riccardo Tione, *On the Lawson-Osserman conjecture*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01442-4): as Inner variation equations (area functional of Lipschitz maps B1⊂R²→R^n)

### Inradius

Also: r_in(Ω); Radius of the largest inscribed ball.  
For a nonempty open set Ω⊂R^n, its inradius is r_in(Ω)=sup_{x∈Ω}dist(x,R^n∖Ω)∈(0,∞], the supremum of the radii of open balls contained in Ω. For bounded Ω the supremum is attained at some point of Ω.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RandomTessellations §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomTessellations) (narrower).  
Status of the work: planned for FirstDirichletEigenvalueAndFaberKrahn, after §3.4.  
Needed by 1 paper (not checked):

- [Rupert L. Frank, Simon Larson, *Riesz means asymptotics for Dirichlet and Neumann Laplacians on Lipschitz domains*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01352-x): as Inradius (open sets in R^d, via the distance function d_Ω)

### Interior big pieces of chord-arc domains

Also: IBPCAD.  
An open set Ω⊂R^{n+1} with surface measure σ on ∂Ω has interior big pieces of chord-arc domains if there are η,C>0 and N≥2 such that every x∈Ω with δ(x)=dist(x,∂Ω)<diam(∂Ω) lies in a chord-arc domain Ω_x⊂Ω, with uniform chord-arc constants, such that dist(x,∂Ω_x)≥ηδ(x), diam(Ω_x)≤Cδ(x) and σ(∂Ω_x∩∂Ω∩B(x,Nδ(x)))≥ησ(∂Ω∩B(x,Nδ(x))).

Built on: Chord-arc domain; Ahlfors–David regular set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: harmonic measure on rough domains: corkscrews, Harnack chains, NTA, chord-arc and John domains.  
Needed by 1 paper (not checked):

- [Mihalis Mourgoglou, Xavier Tolsa, *The regularity problem for the Laplace equation in rough domains*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0044): as Interior big pieces of chord-arc domains (bounded corkscrew domains with AD-regular boundary)

### Intersection body

Also: Lutwak intersection body; IK; Intersection body operator; Iterated intersection body.  
For a star body K⊂R^n, its intersection body IK is the star body with radial function ρ_{IK}(θ)=vol_{n−1}(K∩θ^⊥), θ∈S^{n−1}, the volume of the central hyperplane section orthogonal to θ; equivalently ρ_{IK}=(n−1)^{−1}∫_{S^{n−1}∩θ^⊥}ρ_K^{n−1}dH^{n−2}. The map I is the intersection body operator; the formula extends to bounded Borel star-shaped sets, giving star-shaped sets that need not be star bodies.

Built on: Star body; Radial function; Spherical Radon transform.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for a new roadmap: integral geometry and geometric tomography: star bodies and intersection bodies, Brascamp–Lieb data, smooth valuations and Crofton measures, and simple manifolds for geodesic X-ray transforms.  
Needed by 1 paper (not checked):

- [Emanuel Milman, Shahar Shabelman, Amir Yehudayoff, *Fixed and periodic points of the intersection body operator*, Inventiones mathematicae 241 (2025), no. 2](https://doi.org/10.1007/s00222-025-01342-z): as Intersection body (operator I on star bodies, iterates I²K, extension to bounded Borel sets)

### Intertwining operator

Also: Intertwining operator of type (W_k; W_i W_j); Charged field; Fusion rules.  
For modules W_i,W_j,W_k over a VOA V, an intertwining operator of type (W_k; W_i W_j) is a linear map w↦𝒴(w,z)=Σ_sw_(s)z^{−s−1}, w_(s)∈Hom(W_j,W_k), lower-truncated on each vector, satisfying the Jacobi identity with the vertex operators of V on W_j and W_k and the L_{−1}-derivative property d/dz𝒴(w,z)=𝒴(L_{−1}w,z). W_i, W_j, W_k are the charge, source and target spaces; the dimension of the space of such operators is the fusion rule.

Built on: Module over a vertex operator algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [VertexOperatorAlgebrasAndTensorCategories §Layer 1: modules, categories and contragredients](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VertexOperatorAlgebrasAndTensorCategories) (wider).  
Status of the work: defined in VertexOperatorAlgebrasAndTensorCategories (Layer 1).  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Intertwining operator (real exponents s; unitary or irreducible charge, source and target modules; space V(k; i j))

### Inviscid damping

For the two-dimensional Euler equation linearized or perturbed about a shear flow (u(y),0) on a channel or on T×R, inviscid damping is the property that the nonzero horizontal Fourier modes of the velocity perturbation, in particular the whole vertical velocity, tend to zero in L² as t→∞, while the horizontally averaged velocity converges to a limiting shear profile. It is caused by mixing of vorticity, not by viscosity; quantitative versions specify rates such as ⟨t⟩^{-1} for the horizontal and ⟨t⟩^{-2} for the vertical component.

Built on: Incompressible Euler equation; Shear flow; Stream function.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Nader Masmoudi, Weiren Zhao, *Nonlinear inviscid damping for a class of monotone shear flows in a finite channel*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.3): as Inviscid damping (nonlinear, Gevrey-small perturbations of monotone shear flows in T×[0,1], rates ε⟨t⟩^{-1}, ε⟨t⟩^{-2}, mean convergence O(ε²⟨t⟩^{-2}))

### Ionic crystal energy

Also: Born energy; Energy per lattice site of a charged lattice.  
For an admissible N-periodic charge distribution ε on a lattice Λ and a radial interaction p of squared distance, the energy per site is C_{p,Λ}(ε)=N^{−d}Σ_{y∈K_N}Σ_{x∈Λ,x≠y}ε_xε_yp(|x−y|²), assuming convergence; Born's problem minimizes it over all periods N and admissible ε.

Built on: Periodic charge distribution.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Laurent Bétermin, Markus Faulhuber, Stefan Steinerberger, *A variational principle for Gaussian lattice sums*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10040): as Ionic crystal energy (d=2, completely monotone p)

### Irreducible bounded symmetric domain

Also: Irreducible Hermitian symmetric domain.  
A bounded symmetric domain of positive dimension is irreducible if it is not biholomorphic to a product of two bounded symmetric domains of positive dimension, and reducible otherwise.

Built on: Bounded symmetric domain.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Sung-Yeon Kim, *Rationality of proper holomorphic maps between bounded symmetric domains of type one*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0060): as Irreducible bounded symmetric domain (general)

### Irreducible inclusion of von Neumann algebras

Also: Irreducible subfactor; Irreducible inclusion.  
A unital inclusion N⊂M of von Neumann algebras is irreducible if its relative commutant is trivial, N′∩M=C1; then N and M are both factors. A subfactor is a unital inclusion of factors.

Built on: Relative commutant; Von Neumann factor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CategoricalOperatorAlgebras §CA5. Discrete inclusions and internal-algebra realization](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CategoricalOperatorAlgebras) (narrower).  
Status of the work: planned for Subfactors, after §2.1.  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Irreducible inclusion (inclusions of factors)

### Irreducible representation of a C*-algebra

Also: Irreducible *-representation; Irreducible representation.  
A *-representation π:B→B(K) of a C*-algebra B on a Hilbert space K is irreducible if it is nonzero and the only closed subspaces of K invariant under every π(b) are {0} and K; equivalently its commutant π(B)′ is C·1. Closedness of the subspaces is part of the definition (topological irreducibility).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CStarAlgebras §C2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarAlgebras) (same).  
Needed by 1 paper (not checked):

- [Boris Bilich, Adam Dor-On, *Arveson’s hyperrigidity conjecture is false*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10041): as Irreducible representation (general)

### Isosceles triangle

Also: Apex; Apex angle; Base; Symmetry axis of an isosceles triangle.  
A nondegenerate Euclidean triangle is isosceles if at least two of its sides have equal length. If it is not equilateral, the common vertex of the two equal sides is the apex, its angle the apex angle and the opposite side the base; the line through the apex perpendicular to the base is its axis of symmetry.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Hongbin Chen, Changfeng Gui, Ruofei Yao, *Uniqueness of critical points of the second Neumann eigenfunctions on triangles*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01398-x): as Isosceles triangle (general, with apex, base and symmetry axis)

### Isospectrality

Two self-adjoint operators with compact resolvent are isospectral if their eigenvalue multisets agree, including multiplicities. Domains or compact manifolds are called Laplace isospectral when their specified Laplace realizations are isospectral, using the same boundary condition and sign convention.

Built on: Laplace spectrum; Self-adjoint operator.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PseudodifferentialOperators §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudodifferentialOperators); [ArithmeticFuchsianGroups §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticFuchsianGroups); [IntegrableDispersiveEquations §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegrableDispersiveEquations).  
Status of the work: planned for a new roadmap: spectral geometry of the Laplacian: the Steklov problem, isospectrality, extremal eigenvalues and nodal sets.  
Needed by 1 paper (not checked):

- [Hamid Hezari, Steve Zelditch, *One can hear the shape of ellipses of small eccentricity*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.4): as Isospectrality (Dirichlet or Neumann spectra of smooth bounded planar domains)

### Iterated carré du champ operator

Also: Γ₂ operator; Bakry–Émery Γ₂; Gamma_2.  
For a linear operator L with carré du champ Γ, Γ₂(f,g)=½(LΓ(f,g)−Γ(Lf,g)−Γ(f,Lg)); for L=Δ on a Riemannian manifold Bochner's formula gives Γ₂(f,f)=|∇²f|²+Ric(∇f,∇f), and the Bakry–Émery condition CD(ρ,n) reads Γ₂(f,f)≥ρΓ(f,f)+(Lf)²/n. Mixed versions take the outer operator L₁ and the carré du champ of a second operator L₂: ½(L₁Γ_{L₂}(f,g)−Γ_{L₂}(L₁f,g)−Γ_{L₂}(f,L₁g)).

Built on: Carré du champ operator.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MarkovDiffusionOperators §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovDiffusionOperators) (narrower).  
Status of the work: planned for MarkovDiffusionOperators, after §2.3.  
Needed by 1 paper (not checked):

- [Cyril Imbert, Luis Silvestre, Cédric Villani, *On the monotonicity of the Fisher information for the Boltzmann equation*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01376-3): as Iterated carré du champ operator (mixed Γ₂ for the Laplace–Beltrami and spherical linear Boltzmann operators on S^{d−1})

### Jacobian determinant

For a differentiable or weakly differentiable map f between oriented Riemannian manifolds of equal dimension n, the signed Jacobian J_f is defined almost everywhere by (Df_x)*vol_N=J_f(x)vol_M. Thus it is det Df in positively oriented orthonormal frames; in coordinates the determinant is multiplied by the target-to-source volume-density ratio.

Built on: Weak differential.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SobolevMapsBetweenManifolds §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevMapsBetweenManifolds) (same); [SobolevMapsBetweenManifolds §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevMapsBetweenManifolds) (narrower).  
Needed by 1 paper (not checked):

- [Susanna Heikkilä, Pekka Pankka, *De Rham algebras of closed quasiregularly elliptic manifolds are Euclidean*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.3): as Jacobian determinant (weak differential of a quasiregular map)

### Japanese bracket

Also: Bracket weight ⟨x⟩.  
For z in R^n (or a normed space), ⟨z⟩=(1+|z|²)^{1/2}. It is smooth, at least 1 and comparable to 1+|z|, and is the standard weight in symbol and Sobolev estimates; the norm |z| must be specified when it is not Euclidean.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SemilinearWaveEquations §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemilinearWaveEquations) (narrower); [FourierRestrictionSpacesAndKdV §Summary](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierRestrictionSpacesAndKdV) (narrower); [QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups §Semiclassical conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups) (narrower).  
Needed by 1 paper (not checked):

- [Nader Masmoudi, Weiren Zhao, *Nonlinear inviscid damping for a class of monotone shear flows in a finite channel*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.3): as Japanese bracket (scalar time ⟨t⟩ and mixed frequency (k,η) with |k|+|η| as the norm)

### Jiang–Su algebra

Also: 𝒵; Jiang–Su algebra Z.  
The Jiang–Su algebra 𝒵 is the unique simple unital infinite-dimensional C*-algebra with a unique tracial state that is an inductive limit of prime dimension drop algebras and has the K-theory of C (K₀=Z with [1]=1, K₁=0). It is KK-equivalent to C and strongly self-absorbing.

Built on: Dimension drop algebra; Inductive limit of C*-algebras; Tracial state; Simple C*-algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CStarAlgebras, after §5.4.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Jiang-Su algebra (general)

### Jones basic construction

Also: Basic construction; ⟨M,N⟩; ⟨M,e_N⟩.  
For a unital inclusion N⊂M of von Neumann algebras, with M in standard form on L²(M) with modular conjugation J, the basic construction is ⟨M,N⟩=(JNJ)′, a von Neumann algebra on L²(M) containing M. When there is a faithful normal conditional expectation E:M→N it is generated by M and the Jones projection e_N onto L²(N), which satisfies e_Nxe_N=E(x)e_N for x∈M.

Built on: Modular automorphism group; Conditional expectation onto an operator subalgebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FactorRigidity §2.1 The general tracial basic construction](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FactorRigidity) (narrower); [CategoricalOperatorAlgebras §CA9. Complete W*-categories and fusion commutants](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CategoricalOperatorAlgebras) (narrower).  
Status of the work: planned for Subfactors, after §2.1.  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Basic construction (general, standard form)

### Jones index

Also: Index of a subfactor; Jones–Kosaki index; Minimal index; [M:N].  
For a II₁ subfactor N⊂M the Jones index [M:N] is the Murray–von Neumann coupling constant dim_N L²(M)∈[1,∞]. For arbitrary factors, Kosaki's index of a faithful normal conditional expectation E:M→N is Ind E=E^{−1}(1), with E^{−1} the dual operator-valued weight, and the minimal index is the minimum of Ind E over all such E (∞ if none has finite index); for irreducible II₁ subfactors it equals the Jones index.

Built on: Finite-index inclusion of von Neumann algebras; Conditional expectation onto an operator subalgebra; Type II₁ factor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [Subfactors §2.5 The index of a conditional expectation and the minimal index](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Subfactors) (same); [VonNeumannAlgebras §V7.Index — unrestricted normal inclusions.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Status of the work: defined in Subfactors §2.5.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Jones index of a subfactor (type III factors via the minimal conditional expectation (Kosaki, Longo))

### Jost solution

Also: Jost function; Left/right Jost solution.  
For a one-dimensional spectral problem with a potential decaying at ±∞ (Schrödinger, or a 2×2 Zakharov–Shabat/Dirac system), the Jost solutions are the solutions asymptotic to free solutions at one end. For Zakharov–Shabat with Im z>0: ψ_l(x,z)e^{izx}→(1,0)ᵀ as x→−∞ and ψ_r(x,z)e^{−izx}→(0,1)ᵀ as x→+∞; they decay at their normalizing end and depend holomorphically on z in C₊.

Built on: Dirac system; Generalized eigenfunction.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IntegrableDispersiveEquations §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegrableDispersiveEquations) (narrower); [IntegrableDispersiveEquations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegrableDispersiveEquations) (narrower).  
Status of the work: planned for IntegrableDispersiveEquations, after §8.1.  
Needed by 1 paper (not checked):

- [Herbert Koch, Daniel Tataru, *Multisolitons for the cubic NLS in 1-d and their stability*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00148-8): as Jost solution (focusing Zakharov–Shabat, z∈C₊, extended to rough potentials in H^s, s>−1/2)

### Jump discontinuity across a hypersurface

Also: Jump discontinuity; Gradient jump.  
A scalar or vector-valued function on Ω∖Γ, with Γ an oriented hypersurface, has a jump discontinuity across Γ at x∈Γ if its one-sided limits u^±(x) from the two sides exist and differ; the jump is u^+(x)−u^−(x). Applied to ∇u it describes a kink of a function that is continuous across Γ.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HamiltonJacobiAndConservationLaws §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HamiltonJacobiAndConservationLaws); [MixedAndNonconformingFiniteElements §Layer 5: the symmetric interior penalty method](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedAndNonconformingFiniteElements).  
Status of the work: planned for HamiltonJacobiAndConservationLaws, after §5.1.  
Needed by 1 paper (not checked):

- [Connor Mooney, Ovidiu Savin, *Non C1 solutions to the special Lagrangian equation*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2024-0002): as Jump discontinuity (gradient of a viscosity solution across a smooth surface, jump at every interior point, negative jump of the vertical derivative)

### Jump kernel

Also: Jumping kernel; Lévy-type kernel; Symmetric jump kernel.  
A jump kernel on R^d is a measurable function K:R^d×R^d→[0,∞], possibly depending on time, giving the intensity of jumps from x to y; it is symmetric if K(x,y)=K(y,x). Typical ellipticity assumptions bound K above and below by multiples of (2−α)|x−y|^{−d−α}, α∈(0,2).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: partial differential equations: nonlocal operators with jump kernels, elliptic homogenization, the hyperbolic Yang–Mills equation and soliton resolution for critical waves.  
Needed by 1 paper (not checked):

- [Moritz Kassmann, Marvin Weidner, *The parabolic Harnack inequality for nonlocal equations*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2024-0008): as Jumping kernel (time-dependent symmetric kernel)

### k-admissible function

Also: k-convex function; Γ_k-admissible function; Gårding-cone admissible solution; Positive branch of the sigma-2 equation.  
The Gårding cone Γ_k⊂R^n is {λ: σ_1(λ)>0,…,σ_k(λ)>0}, the component of {σ_k>0} containing the positive cone. A C² function u is k-admissible (k-convex) if the eigenvalue vector of D²u lies in Γ_k at every point (in the closed cone for the weak version); on such functions σ_k(D²u) is elliptic.

Built on: k-Hessian operator.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexHessianEquations, after §2.2.  
Needed by 1 paper (not checked):

- [Ravi Shankar, Yu Yuan, *Hessian estimates for the sigma-2 equation in dimension four*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.4): as Positive branch of the sigma-2 equation (k=2, solutions of σ_2(D²u)=1 with Δu>0)

### k-equivariant free wave equation

Also: Linearized equivariant wave-map equation; Free radiation equation; Linearized wave equation; Radial wave equation with inverse-square potential.  
For an integer k≥1, the k-equivariant free wave equation is ∂_t²v−∂_r²v−r^{-1}∂_rv+k²r^{-2}v=0 for v(t,r), r>0. v solves it iff w(t,x)=v(t,|x|)e^{ikθ} solves the free wave equation ∂_t²w−Δw=0 on R^{1+2}, and iff r^{-k}v is a radial free wave on R^{1+(2k+2)}. It is the linearization of the k-equivariant wave-map equation at the constant states u≡mπ; its finite-energy solutions have (v,∂_tv)∈C(R;H×L²((0,∞),r dr)) and conserve ∫(v_t²+v_r²+k²v²/r²)r dr.

Built on: Wave operator; Wave map; Homogeneous Sobolev space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: partial differential equations: nonlocal operators with jump kernels, elliptic homogenization, the hyperbolic Yang–Mills equation and soliton resolution for critical waves.  
Needed by 1 paper (not checked):

- [Jacek Jendrej, Andrew Lawrie, *Soliton resolution for energy-critical wave maps in the equivariant case*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1012): as Linearized wave equation (k≥1, finite-energy solutions in the energy space H×L² with conserved norm; the radiation of global solutions)

### k-equivariant map

Also: Equivariant map (wave maps); Corotational map; k-corotational map; Equivariant ansatz.  
Let S¹ act on R² by rotations R_α and on S²⊂R³ by the rotations ρ_α about the x₃-axis. For an integer k≠0 (usually k≥1), a map Ψ:R²→S², or a time-dependent map Ψ(t,·) on R^{1+2}, is k-equivariant if Ψ(R_αx)=ρ_{kα}Ψ(x) for all α; in polar coordinates such maps are Ψ=(sin u cos(kθ+ψ), sin u sin(kθ+ψ), cos u) with u(t,r) the polar angle and ψ(t,r) a longitude shift. Ψ is corotational when ψ≡0, Ψ(t,r,θ)=(sin u(t,r)cos kθ, sin u(t,r)sin kθ, cos u(t,r)), so the map is encoded by the real lift u, determined up to adding multiples of 2π.

Built on: Minkowski space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricWaveEquations, after §3.1.  
Needed by 1 paper (not checked):

- [Jacek Jendrej, Andrew Lawrie, *Soliton resolution for energy-critical wave maps in the equivariant case*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1012): as Equivariant map (corotational k-equivariant maps R^{1+2}→S², k≥1, real polar-angle lift u(t,r))

### k-Hessian equation

Also: σ_k equation; Sigma-2 equation; Quadratic Hessian equation; 2-Hessian equation.  
The k-Hessian equation on a domain Ω⊂R^n is σ_k(D²u)=f for a given function f, usually positive; a classical solution is a C² function satisfying it pointwise, and the equation is elliptic on k-admissible functions. For k=2 and f≡1 it is the sigma-2 equation σ_2(D²u)=1.

Built on: k-Hessian operator; k-admissible function.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [OptimalTransport §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport); [ComplexHessianEquations §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations).  
Status of the work: planned for PDE, after §9.2.  
Needed by 1 paper (not checked):

- [Ravi Shankar, Yu Yuan, *Hessian estimates for the sigma-2 equation in dimension four*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.4): as Sigma-2 equation (k=2, f=1, smooth classical solutions on the unit ball)

### k-Hessian operator

Also: σ_k Hessian operator; sigma_k(D²u); Sum of principal k×k minors.  
For 1≤k≤n and a real symmetric n×n matrix A, σ_k(A) is the kth elementary symmetric polynomial of its eigenvalues, equivalently the sum of its principal k×k minors, and the k-Hessian operator sends a C² function u to σ_k(D²u). For k=1 it is the Laplacian, for k=n the Monge–Ampère operator, and σ_2(A)=((tr A)²−tr(A²))/2.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [ComplexHessianEquations §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower).  
Status of the work: planned for ComplexHessianEquations, after §2.5.  
Needed by 1 paper (not checked):

- [Ravi Shankar, Yu Yuan, *Hessian estimates for the sigma-2 equation in dimension four*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.4): as k-Hessian operator (general k, used for k=2)

### Katz–Tao (δ,s)-set

Also: Discretized Frostman set; (δ,α;C)-set; (δ,s,C)-set.  
For δ>0, s≥0 and C>0, a set E in a metric space (usually R^d) is a Katz–Tao (δ,s;C)-set if N_δ(E∩B)≤C(r/δ)^s for every ball B of radius r≥δ, where N_δ is the δ-covering number. In the original formulation E is a finite δ-separated set and |E∩B(x,r)|≤C(r/δ)^s; this agrees with the covering version up to constants.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FractalGeometry, after §3.2.  
Needed by 1 paper (not checked):

- [Joshua Zahl, *On maximal functions associated to families of curves in the plane*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0026): as Discretized Frostman set (covering-number version without separation or cardinality lower bound, in a metric space of curves or in R²)

### Kelvin–Saffman vortex-ring speed

Also: Kelvin–Saffman formula; Saffman velocity of a viscous vortex ring.  
For a thin viscous vortex ring of radius r₀ and circulation Γ in a fluid of kinematic viscosity ν, the Kelvin–Saffman formula gives the translation speed at time t>0 as V(t)=Γ/(4πr₀)(log(8r₀/√(νt))−(3/2)log 2−(1−γ_E)/2), γ_E the Euler–Mascheroni constant. This is Kelvin's thin-ring formula with a Gaussian core of width √(4νt).

Built on: Reynolds number; Vortex filament.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Thierry Gallay, Vladimír Šverák, *Vanishing viscosity limit for axisymmetric vortex rings*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01261-5): as Kelvin-Saffman formula (translation a_3(t)=∫_0^tV(s)ds, an improper but convergent integral at 0)

### Kelvin–Stuart vortex

Also: Stuart vortices; Kelvin–Stuart cat's-eye flow; Kelvin–Stuart magnetic island; Fadeev equilibrium.  
For ε∈[0,1), the Kelvin–Stuart family on the periodic strip T_{2π}×R is ψ_ε(x,y)=ln((cosh y+ε cos x)/√(1−ε²)), which solves the Liouville equation −Δψ=g(ψ), g(s)=−e^{−2s}, i.e. −Δψ_ε=−(1−ε²)/(cosh y+ε cos x)²; ε=0 is the hyperbolic-tangent shear layer. As a stream function (u=∇^⊥ψ_ε) it is a steady 2D Euler flow (a row of cat's-eye vortices), and as a magnetic flux function with zero velocity it is a static ideal-MHD equilibrium (a chain of magnetic islands).

Built on: Incompressible Euler equation; Stream function; Periodic channel.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Shasha Liao, Zhiwu Lin, Hao Zhu, *On the stability and instability of Kelvin–Stuart cat’s-eye flows*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01426-4): as Kelvin–Stuart cat's-eye flow (Euler steady state: vorticity ω_ε=g(ψ_ε), velocity u_ε=∇^⊥ψ_ε); Kelvin–Stuart magnetic island (static MHD equilibrium: magnetic potential φ_ε with current J_ε=g(φ_ε), zero velocity)

### Kinematic boundary condition

Also: Free boundary; Moving interface; Kinematic condition.  
In a free-boundary fluid problem the fluid domain Ω(t) is part of the unknown, and the kinematic boundary condition requires its free boundary Γ(t) to move with the fluid in the normal direction: for a parametrization z(α,t) of Γ(t), (∂_tz−v(z,t))·n=0 with n a unit normal, i.e. the normal velocity of Γ(t) equals v·n. The tangential part of ∂_tz is a free choice of parametrization.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap FluidInterfacesAndBoundaryLayersDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Diego Córdoba, Alberto Enciso, Nastasia Grubic, *Finite-time singularity formation for angle-crested water waves*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0063): as Free boundary (boundary of a bounded simply connected water region: simple closed Lipschitz curve, regular off one corner label)

### Kirchberg algebra

A Kirchberg algebra is a separable, nuclear, simple, purely infinite C*-algebra. Unitality is not part of the definition, and neither is the universal coefficient property (the Kirchberg–Phillips classification concerns those satisfying it).

Built on: Nuclear C*-algebra; Purely infinite simple C*-algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CStarClassification §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarClassification) (same); [CStarClassification §Summary](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarClassification) (same).  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Kirchberg algebra (general, unitality not assumed)

### KK-class of a *-homomorphism

Also: Kasparov class of a homomorphism; KK(φ); [φ].  
A *-homomorphism φ:A→B defines KK(φ)=[(B,φ,0)]∈KK(A,B), with B the standard trivially graded right Hilbert B-module and F=0. Equivariantly a cocycle morphism (φ,u):(A,α)→(B,β) defines KK^G(φ,u) by the same cycle, G acting on B by b↦u_gβ_g(b).

Built on: Kasparov cycle; Kasparov group; Cocycle morphism.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [OperatorKTheory §5.4 Degrees, K-theory and K-homology](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (narrower).  
Status of the work: planned for OperatorKTheory, after §7.1.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Kasparov class of a cocycle morphism (G-equivariant cocycle morphisms, also in the Cuntz picture)

### KK-equivalence

Also: Equivariant KK-equivalence.  
An element x∈KK(A,B) is a KK-equivalence if there is y∈KK(B,A) with x⊗_By=1_A and y⊗_Ax=1_B for the Kasparov product; A and B are KK-equivalent if such an x exists. The same definition in KK^G gives G-equivariant KK-equivalence of C*-dynamical systems.

Built on: Kasparov group; Kasparov product.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [OperatorKTheory §6.3 The KK-category, split exactness and quasihomomorphisms](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (narrower).  
Status of the work: planned for OperatorKTheory, after §7.1.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Equivariant KK-equivalence (G-equivariant)

### Klein–Gordon equation

Also: Massive scalar field equation; Massive wave equation.  
For a Lorentzian manifold of signature (−,+,…,+) and mass m>0, the Klein–Gordon equation for a real or complex scalar field φ is (□_g−m²)φ=F, homogeneous when F=0; in Minkowski space −∂_t²φ+Δφ−m²φ=0. Solutions are posed with Cauchy data on a spacelike hypersurface.

Built on: Wave operator; Cauchy data.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SemilinearWaveEquations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemilinearWaveEquations) (narrower); [RelativisticQuantumFieldTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativisticQuantumFieldTheory) (narrower).  
Status of the work: planned for the new roadmap EinsteinEvolutionAndBlackHolesDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Yakov Shlapentokh-Rothman, Maxime Van de Moortel, *Polynomial time decay for solutions of the Klein–Gordon equation on a subextremal Reissner–Nordström black hole*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0020): as Klein–Gordon equation (subextremal Reissner–Nordström exterior, smooth solutions up to the horizon to the future of Σ₀)

### Klein–Gordon propagator

Also: Massive wave propagator; Free Klein–Gordon evolution; Klein–Gordon Duhamel operator; Wave propagator (m=0).  
For mass m≥0 let ⟨∇⟩_m=(m²−Δ)^{1/2} on R^d or T^d. The free Klein–Gordon evolution of Cauchy data (u₀,u₁) is u(t)=cos(t⟨∇⟩_m)u₀+⟨∇⟩_m^{−1}sin(t⟨∇⟩_m)u₁, the solution of ∂_t²u+(m²−Δ)u=0, and the Duhamel operator sends a forcing F to ∫_0^t⟨∇⟩_m^{−1}sin((t−s)⟨∇⟩_m)F(s)ds, the solution with zero data of ∂_t²u+(m²−Δ)u=F (oriented integral for t<0). All are Fourier multipliers; m=0 gives the wave propagators, with sin(t|ξ|)/|ξ| read as t at ξ=0.

Built on: Fourier multiplier; Klein–Gordon equation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SemilinearWaveEquations §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemilinearWaveEquations) (narrower); [RelativisticQuantumFieldTheory §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativisticQuantumFieldTheory) (narrower).  
Status of the work: planned for SemilinearWaveEquations, after §8.1.  
Needed by 1 paper (not checked):

- [Bjoern Bringmann, Yu Deng, Andrea R. Nahmod, Haitian Yue, *Invariant Gibbs measures for the three dimensional cubic nonlinear wave equation*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01254-4): as Klein–Gordon propagator (m=1 on T³; free part written cos(t⟨∇⟩)a+sin(t⟨∇⟩)b in phase variables (b=⟨∇⟩^{-1}u₁))

### Kobayashi pseudodistance

Also: Kobayashi metric; Kobayashi distance.  
On a complex manifold X, the Kobayashi pseudodistance d_X is the largest pseudodistance for which every holomorphic map from the unit disc with its Poincaré distance is distance-decreasing; equivalently d_X(x,y) is the infimum of ∑ρ(a_i,b_i) over chains of holomorphic discs f_i with f_1(a_1)=x, f_i(b_i)=f_{i+1}(a_{i+1}) and f_k(b_k)=y. X is Kobayashi hyperbolic when d_X is a distance.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [BallQuotientsAndComplexHyperbolicLattices §2.5 The Schwarz–Pick contraction between balls](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Sung-Yeon Kim, *Rationality of proper holomorphic maps between bounded symmetric domains of type one*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0060): as Kobayashi pseudodistance (bounded symmetric domains, where it is a distance)

### Koch–Tataru space

Also: BMO⁻¹; BMO^{-1}; bmo⁻¹ (local version).  
BMO⁻¹(R^n) is the space of tempered distributions u with ‖u‖=sup_{x₀,R>0}(R^{−n}∫_0^{R²}∫_{B(x₀,R)}|e^{tΔ}u|²dxdt)^{1/2}<∞, a Carleson-measure condition on the caloric extension; equivalently u=div φ with φ∈BMO(R^n)^n, with equivalent norms. On a torus the same definitions apply to periodic distributions, and the local space bmo⁻¹ restricts to R≤1.

Built on: Bounded mean oscillation; Heat kernel; Divergence of a vector field; Schwartz distribution.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [IncompressibleFluids §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids).  
Status of the work: planned for RealVariableHarmonicAnalysis, after §7.3.  
Needed by 1 paper (not checked):

- [Matei P. Coiculescu, Stan Palasek, *Non-uniqueness of smooth solutions of the Navier–Stokes equations from critical data*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01396-z): as Koch–Tataru space BMO⁻¹ (T³; Carleson-measure definition, used through the characterization u=div φ, φ∈BMO³; BMO⁻¹=bmo⁻¹ on the torus)

### Kohn finite type

Also: Finite type; Kohn type; Bloom–Graham type; D'Angelo type in dimension two.  
For a smooth real hypersurface X⊂C^n, such as a domain boundary, the Kohn (commutator) type at x is the least r such that sections of the complex tangent distribution and their iterated commutators of length at most r span the complexified tangent space at x; x is of finite type if r is finite. In C² this agrees with the Bloom–Graham and D'Angelo types, and strongly pseudoconvex points have type 2.

Built on: Complex tangent space; Bracket-generating distribution.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Nikhil Savale, Ming Xiao, *Kähler–Einstein Bergman metrics on pseudoconvex domains of dimension two*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0071): as Finite type (smooth boundaries of bounded domains in C², maximum over the boundary)

### Kondratiev space

Also: Derivative-weighted Sobolev space; V^k_β space; Kondratiev weighted Sobolev space; Babuška–Kondratiev space.  
For a domain or curve with a distinguished singular point at distance ρ(x) (corner, conical point) and an integer k≥0, the Kondratiev space consists of u with ρ^{γ+|β|−k}D^βu∈L² for all |β|≤k, normed by the sum of these weighted L² norms; each derivative carries one more power of ρ. Index conventions differ by shifts.

Built on: Sobolev space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [EllipticProblemsOnNonsmoothDomains §5.1 Weighted spaces and Hardy's inequality](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticProblemsOnNonsmoothDomains) (narrower); [EllipticProblemsOnNonsmoothDomains §6.1 The Fredholm property](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticProblemsOnNonsmoothDomains) (narrower).  
Status of the work: planned for EllipticProblemsOnNonsmoothDomains, after §5.1.  
Needed by 1 paper (not checked):

- [Diego Córdoba, Alberto Enciso, Nastasia Grubic, *Finite-time singularity formation for angle-crested water waves*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0063): as Kondratiev space (L^j_{2,γ} on an interval (∂_α) or a curve (∂_s), weights γ+l−j for the l-th derivative; interior corner-domain version)

### Korteweg–de Vries equation

Also: KdV equation; Distributional solution of KdV; Weak solution of KdV.  
The Korteweg–de Vries equation for a real q(t,x), x∈R or a circle, is ∂_tq=−∂_x³q+3∂_x(q²), i.e. q_t+q_xxx−6qq_x=0 for classical solutions. A distributional solution on I×R is a locally bounded measurable q with ∫∫q(∂_tφ+∂_x³φ)dxdt=3∫∫q²∂_xφ dxdt for all φ∈C_c^∞(I×R).

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [FourierRestrictionSpacesAndKdV §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierRestrictionSpacesAndKdV) (narrower); [FourierRestrictionSpacesAndKdV §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierRestrictionSpacesAndKdV) (narrower); [FormalConnectionsOpers §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers) (narrower).  
Needed by 1 paper (not checked):

- [Andreia Chapouto, Rowan Killip, Monica Vişan, *Bounded solutions of KdV: Uniqueness and the loss of almost periodicity*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0035): as Korteweg–de Vries equation (real line, normalization q_t+q_xxx−6qq_x=0, divergence form); Distributional solution of KdV (bounded measurable distributional solutions on open time intervals)

### K₀ group of a C*-algebra

Also: K_0-group; Topological K-theory in degree zero.  
For a unital C*-algebra A, K₀(A) is the Grothendieck group of the abelian monoid of stable Murray–von Neumann classes of matrix projections, with block sum as addition. For nonunital A define K₀(A)=ker(K₀(A⁺)→K₀(C)) using the canonical unitization quotient; *-homomorphisms act entrywise on projections.

Built on: K₀ group of a C*-algebra; Murray–von Neumann equivalence.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OperatorKTheory §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (same); [OperatorKTheory §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (same); [OperatorKTheory §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (same); [OperatorKTheory §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (same).  
Needed by 1 paper (not checked):

- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as K_0-group (general); K_1-group (general)

### L^p Fourier transform on a locally compact group

Also: Terp's Fourier transform; Hausdorff–Young map F_q:L_q(G)→L_p(LG); Kunze Fourier transform.  
For a locally compact group G and 1≤q≤2 with conjugate exponent p, F_q:L_q(G)→L_p(LG) is the injective contraction with dense range that sends f∈C_c(G) to the closure of λ(f)Δ^{1/p}. Here Δ is the modular function acting by multiplication on L²(G), in the spatial picture of L_p(LG). For unimodular G it is f↦λ(f); for p≤2 its transpose gives a map L_p(LG)→L_q(G).

Built on: Noncommutative L^p space; Left regular representation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NoncommutativeIntegration, after §3.5.  
Needed by 1 paper (not checked):

- [Javier Parcet, Mikael de la Salle, Eduardo Tablate, *The local geometry of idempotent Schur multipliers*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.6): as L_p Fourier transform on a locally compact group (2≤p<∞, nonunimodular Lie groups)

### L^p regularity problem solvability

Also: (R_p) solvability; Regularity problem; Tangential regularity problem; (R̃_p) solvability.  
For Ω⊂R^{n+1} with n-AD-regular boundary and surface measure σ, and 1≤p<∞, the L^p regularity problem is solvable if there is C such that every compactly supported Lipschitz f on ∂Ω has harmonic extension H_f with ‖N(∇H_f)‖_{L^p(σ)}≤C‖f‖_{Ẇ^{1,p}(∂Ω)}. The boundary seminorm must be specified: the Hajłasz seminorm inf_g‖g‖_{L^p(σ)} over Hajłasz gradients (R_p), or the L^p(σ) norm of the tangential gradient on the rectifiable boundary (classical R̃_p).

Built on: Harmonic extension; Nontangential maximal function; Hajłasz–Sobolev space; Tangential gradient; Ahlfors–David regular set.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EllipticProblemsOnNonsmoothDomains §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticProblemsOnNonsmoothDomains).  
Status of the work: planned for a new roadmap: harmonic measure on rough domains: corkscrews, Harnack chains, NTA, chord-arc and John domains.  
Needed by 1 paper (not checked):

- [Mihalis Mourgoglou, Xavier Tolsa, *The regularity problem for the Laplace equation in rough domains*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0044): as Regularity problem solvability (R_p with the Hajłasz seminorm, bounded domains, Lipschitz test data); Tangential regularity problem solvability (R̃_p with ‖∇_t f‖_p, p≥1 allowed, Lipschitz test data)

### L_∞-space

Also: Script L_∞-space; L_{∞,C}-space; Lindenstrauss–Pełczyński L_∞-space.  
A Banach space X is an L_{∞,C}-space (C≥1) if every finite-dimensional subspace of X is contained in a finite-dimensional subspace F with Banach–Mazur distance d(F,ℓ_∞^{dim F})≤C, and an L_∞-space if this holds for some C. For separable X it is equivalent, up to the constant, to the existence of increasing finite-dimensional subspaces F_n with dense union, each C-isomorphic to ℓ_∞^{dim F_n}; this local property does not mean that X is isomorphic to ℓ_∞.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [BanachSpaceTheory §B4.1. Bourgain–Delbaen spaces and the scalar-plus-compact example](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachSpaceTheory).  
Status of the work: planned for BanachSpaceTheory, after §7.1.  
Needed by 1 paper (not checked):

- [Pavlos Motakis, *Separable spaces of continuous functions as Calkin algebras*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1024): as L-infinity space (separable formulation with an increasing sequence)

### Lacunary tree of finite order

Also: Tree of finite lacunary order; N-lacunary tree; Lacunary set of directions of finite order (tree form).  
A subtree of the binary tree rooted at the root is lacunary of order 0 if it is a single ray from the root. Recursively, it is lacunary of order at most N if all its splitting vertices lie on a subtree that is lacunary of order at most N−1. Through the dyadic coding of directions it corresponds to direction sets that are lacunary of finite order (Sjögren–Sjölin, Alfonseca–Soria–Vargas).

Built on: Full binary tree; Maximal path in a rooted tree; Splitting vertex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ProjectionsSlicesAndKakeya, after §5.3.  
Needed by 1 paper (not checked):

- [Paul Hagelstein, Blanca Radillo-Murguia, Alexander Stokolos, *Probabilistic construction of Kakeya-type sets in R2 associated to separated sets of directions*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0025): as Lacunary tree (exact order N (not of smaller order); finite-height trees included)

### Lagrangian phase operator

Also: Special Lagrangian operator; Lagrangian angle of a Hessian.  
For a real symmetric n×n matrix A with eigenvalues λ_1,…,λ_n counted with multiplicity, the Lagrangian phase operator is F(A)=∑_iarctan λ_i with the principal branch, valued in (−nπ/2,nπ/2), without reduction modulo π. For a function u on R^n, F(D²u) is the Lagrangian angle of the gradient graph {(x,Du(x))}⊂C^n.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CalibratedGeometry §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry) (same); [CalibratedGeometry §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Connor Mooney, Ovidiu Savin, *Non C1 solutions to the special Lagrangian equation*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2024-0002): as Lagrangian phase operator (general n, used for n=3)

### Landau collision kernel

Also: Landau kernel; Landau diffusion matrix; Interaction potential (Landau).  
For an interaction weight α:(0,∞)→[0,∞), the Landau kernel on R³ is the matrix function a(z)=α(|z|)(|z|²I−z⊗z), z≠0, i.e. α(|z|)|z|² times the orthogonal projection onto z^⊥; its value at z=0 is irrelevant. The power law α(r)=r^γ, γ∈[−3,1], covers hard (γ>0), Maxwell-molecule (γ=0) and soft (γ<0) interactions, γ=−3 being the Coulomb case.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Nestor Guillen, Luis Silvestre, *The Landau equation does not blow up*, Acta Mathematica 234 (2025), no. 2](https://doi.org/10.4310/acta.2025.v234.n2.a2): as Interaction potential (the radial weight α itself; differentiable, or power law r^γ with γ∈[−3,1]); Landau collision kernel (general radial weight on R³)

### Landau equation

Also: Landau–Fokker–Planck equation; Fokker–Planck–Landau equation; Landau collision operator; Space-homogeneous Landau equation.  
The Landau equation for a velocity density f(t,x,v)≥0 is ∂_tf+v·∇_xf=Q_L(f,f), where Q_L(g,h)(v)=∑_{i,j}∂_{v_i}∫_{R³}a_ij(v−w)[g(w)∂_{v_j}h(v)−h(v)∂_{w_j}g(w)]dw with the Landau kernel a; in the space-homogeneous case f=f(t,v) and the transport term is absent. For singular kernels the operator is understood through the cancellations of this form.

Built on: Landau collision kernel; Transport operator.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Nestor Guillen, Luis Silvestre, *The Landau equation does not blow up*, Acta Mathematica 234 (2025), no. 2](https://doi.org/10.4310/acta.2025.v234.n2.a2): as Space-homogeneous Landau equation (space-homogeneous, general radial weight including Coulomb)

### Lattice polarization

Also: Polarization of a lattice; Chebyshev constant of a lattice; Lattice polarization problem.  
For a lattice Λ and a lattice potential E_{p,Λ}, the polarization of Λ is P_p(Λ)=inf_{z∈R^d}E_{p,Λ}(z), a minimum when attained; the lattice polarization problem maximizes P_p(Λ) over lattices of fixed covolume.

Built on: Lattice potential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LatticePackingsAndPerfectForms, after §3.4.  
Needed by 1 paper (not checked):

- [Laurent Bétermin, Markus Faulhuber, Stefan Steinerberger, *A variational principle for Gaussian lattice sums*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10040): as Lattice polarization (planar lattices, completely monotone p)

### Lattice potential

Also: Periodic lattice potential; Lattice sum of a radial potential; Translated lattice energy.  
For a lattice Λ⊂R^d and a radial interaction written as a function p:(0,∞)→R of squared distance, the lattice potential is E_{p,Λ}(z)=Σ_{λ∈Λ}p(|λ−z|²), a Λ-periodic function of z defined where the series converges (e.g. if p(r)=O(r^{−d/2−ε}) at infinity). For p singular at 0 its value at lattice points is +∞, or lattice points are excluded.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LatticePackingsAndPerfectForms, after §3.4.  
Needed by 1 paper (not checked):

- [Laurent Bétermin, Markus Faulhuber, Stefan Steinerberger, *A variational principle for Gaussian lattice sums*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10040): as Lattice potential (d=2, completely monotone p of squared distance)

### Lattice vertex operator algebra

Also: V_Λ; V_L.  
For a positive-definite even lattice Λ, V_Λ=M(1)⊗C_ε[Λ] is the Heisenberg VOA on h=C⊗_ZΛ tensored with the twisted group algebra for a 2-cocycle ε with ε(a,b)/ε(b,a)=(−1)^{(a|b)}, with the Frenkel–Lepowsky–Meurman vertex operators. It is simple, unitary and regular, with irreducible modules indexed by Λ°/Λ.

Built on: Heisenberg vertex operator algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [VertexOperatorAlgebrasAndTensorCategories §Layer 0: conformal VOA foundations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VertexOperatorAlgebrasAndTensorCategories) (same).  
Status of the work: defined in VertexOperatorAlgebrasAndTensorCategories (Layer 0).  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Lattice vertex operator algebra (positive-definite even lattices, e.g. √l times the long-root lattice inside L_l(g))

### Lavrentiev gap

Also: Lavrentiev phenomenon; Lavrentiev gap functional; Absence of the Lavrentiev gap.  
For an integral functional ℱ and its relaxation ℱ̄ from a more regular class (e.g. W^{1,q} under (p,q)-growth), the Lavrentiev gap at w is ℒ(w,B)=ℱ̄(w,B)−ℱ(w,B) when ℱ(w,B)<∞, and 0 by convention otherwise; absence of the gap at u means ℒ(u,B)=0 on every ball compactly contained in Ω. The classical Lavrentiev phenomenon is the strict inequality between the infima of ℱ over a larger and a smaller admissible class with the same boundary data.

Built on: Lebesgue–Serrin–Marcellini relaxation; Integral functional.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Cristiana De Filippis, Giuseppe Mingione, *The sharp growth rate in nonuniformly elliptic Schauder theory*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0075): as Lavrentiev gap (pointwise gap functional with W^{1,q} approximations, zero on infinite energy)

### Lebesgue–Serrin–Marcellini relaxation

Also: LSM relaxation; Relaxed functional; Lebesgue–Serrin extension.  
For an integral functional ℱ with (p,q)-growth and w∈W^{1,p}(U), the relaxation is ℱ̄(w,U)=inf{liminf_jℱ(w_j,U): w_j∈W^{1,q}(U), w_j→w weakly in W^{1,p}(U)}∈[0,∞], with inf∅=∞. No boundary condition is imposed on the approximating sequences; using W^{1,q}_loc(U) instead of W^{1,q}(U) gives a different variant.

Built on: Integral functional; Sobolev space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Cristiana De Filippis, Giuseppe Mingione, *The sharp growth rate in nonuniformly elliptic Schauder theory*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0075): as Lebesgue–Serrin–Marcellini relaxation (global W^{1,q}(U) approximations)

### Left logarithmic derivative

Also: Left Maurer–Cartan form pulled back; φ^{−1}dφ; Left-trivialized derivative; Darboux derivative.  
For a smooth map φ:M→G into a Lie group, its left logarithmic derivative is the Lie-algebra-valued 1-form φ*θ, θ_g=d(L_{g^{−1}})_g the left Maurer–Cartan form; in a coordinate direction μ, (φ^{−1}∂_μφ)(x)=d(L_{φ(x)^{−1}})_{φ(x)}(∂_μφ(x)), the matrix product φ^{−1}∂_μφ for matrix groups.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothBundlesConnections §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (narrower); [SmoothBundlesConnections §B3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (same).  
Needed by 1 paper (not checked):

- [Bjoern Bringmann, *Invariant Gibbs measures for \((1+1)\)-dimensional wave maps into Lie groups*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01414-8): as Left logarithmic derivative (maps from open subsets of R^{1+1}, A=φ^{−1}∂_tφ and B=φ^{−1}∂_xφ)

### Legendre transform

Also: Legendre transformation; Classical Legendre transform.  
For a C¹ function w on an open set U⊂R^n, its Legendre transform is the function on ∇w(U) given by w*(y)=x·y−w(x) for any x with ∇w(x)=y; it is single-valued when x·∇w(x)−w(x) is constant on each fiber of ∇w, in particular when ∇w is injective. For convex w it agrees on ∇w(U) with the Legendre–Fenchel conjugate sup_x(x·y−w(x)), which is a different, globally defined notion.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IntegrableSystems §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/IntegrableSystems) (narrower).  
Status of the work: planned for ConvexAnalysisAndDuality, after §4.3.  
Needed by 1 paper (not checked):

- [Connor Mooney, Ovidiu Savin, *Non C1 solutions to the special Lagrangian equation*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2024-0002): as Legendre transform (C² potential whose gradient collapses a set, single-valued by construction)

### Lifted isotopy

Also: Lift of an isotopy to the universal cover; Unwrapped flow.  
For an isotopy (Φ_t)_{t∈[0,T]} of a manifold M with Φ_0=id, its lift to the universal cover M̃ is the unique continuous family of lifts Φ̃_t with Φ̃_0=id, given by homotopy lifting; each Φ̃_t commutes with the deck transformations.

Built on: Flow of a time-dependent vector field.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PoincareBendixson §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PoincareBendixson) (narrower).  
Status of the work: planned for AlgebraicTopology, after §5.8.  
Needed by 1 paper (not checked):

- [Theodore D. Drivas, Tarek M. Elgindi, In-Jee Jeong, *Twisting in Hamiltonian flows and perfect fluids*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01285-x): as Lifted flow (Euler flow on an annulus, evaluated on one fundamental rectangle; lifted angular differences real-valued)

### Light cone

Also: Null cone.  
In Minkowski space with light speed one, the future and past null cones from (T,X) are |x−X|=±(t−T) with ±(t−T)>0. Their timelike interiors replace equality by <, and a narrower timelike subcone has |x−X|<γ|t−T| with 0<γ<1 and a chosen time orientation.

Built on: Minkowski space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [LorentzianGeometry §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (narrower); [LorentzianGeometry §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (narrower); [SemilinearWaveEquations §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemilinearWaveEquations) (narrower).  
Needed by 1 paper (not checked):

- [Sung-Jin Oh, Daniel Tataru, *The threshold conjecture for the energy critical hyperbolic Yang–Mills equation*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.1): as Light cone (open forward/backward cones and narrower subcones in R^{1+4})

### Limit cone

Also: Benoist limit cone; L_Γ; Asymptotic cone of the Cartan projection.  
For a discrete subgroup Γ<G, L_Γ={lim_i t_iμ(γ_i): t_i→0⁺, γ_i∈Γ}⊂ā₊ is the asymptotic cone of μ(Γ). For Zariski-dense Γ it is a convex cone with nonempty interior and equals the closed cone spanned by the Jordan projections (Benoist).

Built on: Cartan projection; Positive Weyl chamber.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Christopher Lutsko, Tobias Weich, Lasse L. Wolf, *Polyhedral bounds on the joint spectrum and temperedness of locally symmetric spaces*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2026-0003): as Benoist limit cone (general; hypothesis L_Γ⊂a₊∪{0})

### Limit-point case

Also: Limit-point condition; Weyl limit-point case.  
A singular endpoint of a formally self-adjoint second-order equation or 2×2 first-order system is in the limit-point case if for some (equivalently every) nonreal z the equation has, up to scalar multiples, only one solution square-integrable near that endpoint in the weighted sense of the equation; otherwise it is limit-circle. No boundary condition is imposed at a limit-point endpoint; for a canonical system on [0,∞) the condition is ∫₀^∞tr H(x)dx=∞.

Built on: Canonical system.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [UnboundedOperators §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators) (narrower).  
Needed by 1 paper (not checked):

- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Limit-point condition (general system: ∫tr(T(x,0)*A(x)T(x,0))dx=∞, canonical gauge ∫tr H=∞; half-line Schrödinger equations)

### Linear cocycle

Also: Matrix cocycle; One-frequency cocycle; Quasiperiodic cocycle.  
A linear cocycle over a map T:Ω→Ω is a pair (T,A) with A:Ω→M_m(C) (or GL(m,·)), acting as the skew product (x,v)↦(Tx,A(x)v) on Ω×C^m. Its iterates are A_n(x)=A(T^{n−1}x)⋯A(x), A_0=I, and A_{−n}(x)=A_n(T^{−n}x)^{−1} when T and A are invertible. One-frequency (quasiperiodic) cocycles have Ω=R/Z and Tx=x+α; regularity of A (measurable, continuous, analytic) is part of the data.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [SubadditiveAndMultiplicativeErgodicTheorems §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SubadditiveAndMultiplicativeErgodicTheorems) (narrower); [SubadditiveAndMultiplicativeErgodicTheorems §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SubadditiveAndMultiplicativeErgodicTheorems) (narrower).  
Needed by 1 paper (not checked):

- [Lingrui Ge, Svetlana Jitomirskaya, Jiangong You, Qi Zhou, *Multiplicative Jensen’s formula and quantitative global theory of one-frequency Schrödinger operators*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10019): as Linear cocycle (continuous matrix cocycles over the rotation x↦x+α on R/Z)

### Linear Korteweg–de Vries equation

Also: Airy equation; Linear KdV equation.  
The linear KdV (Airy) equation on R is ∂_tu=−∂_x³u. A distributional solution satisfies ∫∫u(∂_tφ+∂_x³φ)=0 for all compactly supported smooth φ on space-time, and its Cauchy problem in tempered distributions is solved by the Airy propagator; it is not the Airy ODE y″=xy.

Built on: Airy propagator.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [FourierRestrictionSpacesAndKdV §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierRestrictionSpacesAndKdV) (narrower).  
Status of the work: planned for FourierRestrictionSpacesAndKdV, after §1.3.  
Needed by 1 paper (not checked):

- [Andreia Chapouto, Rowan Killip, Monica Vişan, *Bounded solutions of KdV: Uniqueness and the loss of almost periodicity*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0035): as Airy equation (weak solutions on R with the tempered-distribution Fourier evolution)

### Linearized Boltzmann operator

For a background density f_t, the linearized collision operator acts by h↦Q(f_t,h)+Q(h,f_t). Including free transport, the kinetic generator is L_t h=−v·∇_x h+Q(f_t,h)+Q(h,f_t); for the elastic hard-sphere convention its adjoint on tests is L_t*ψ=v·∇_xψ+∫f_t(x,w)Δψ dμ_{x,v}.

Built on: Boltzmann collision operator; Collision increment; Collision measure; Transport operator.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Thierry Bodineau, Isabelle Gallagher, Laure Saint-Raymond, Sergio Simonella, *Statistical dynamics of a hard sphere gas: fluctuating Boltzmann equation and large deviations*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.3): as Linearized Boltzmann operator (nonstationary Boltzmann background)

### Liouville–von Neumann equation

Also: Von Neumann equation; Quantum Liouville equation.  
For a time-dependent self-adjoint Hamiltonian H(t), an operator-valued function ρ_t (a density operator, or any bounded operator) solves the Liouville–von Neumann equation if i∂_tρ_t=[H(t),ρ_t] (ħ=1); with ρ_{t₀}=ρ the solution is ρ_t=U(t,t₀)ρU(t,t₀)*, U the Schrödinger propagator.

Built on: Evolution family; Density operator.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for QuantumFoundations, after §4.3.  
Needed by 1 paper (not checked):

- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Von Neumann evolution (bounded smooth H(t), initial infinite-rank state P_F at t₀=−1/ε)

### Local energy inequality

Also: Local energy balance; Local admissibility condition; Generalized energy inequality.  
A weak solution (u,p) of the incompressible Euler equations with u∈L³_loc and p∈L^{3/2}_loc satisfies the local energy inequality if ∂_t(|u|²/2)+div((|u|²/2+p)u)≤0 in the sense of distributions, i.e. ∫∫(½|u|²∂_tφ+(½|u|²+p)u·∇φ)≥0 for every non-negative test function φ. Equivalently its Duchon–Robert dissipation measure is non-negative; for Navier–Stokes (suitable weak solutions) the terms −νΔ(|u|²/2)+ν|∇u|² are added.

Built on: Weak solution of the incompressible Euler equations; Positive distribution.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for IncompressibleFlows, after Layer 12.  
Needed by 1 paper (not checked):

- [Vikram Giri, Hyunju Kwon, Matthew Novack, *The $L^3$-based strong Onsager theorem*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.4): as Local energy inequality (Euler on T³×(0,T))

### Local Hausdorff convergence

Also: Hausdorff convergence on compact sets; Local Hausdorff convergence of sets; Convergence of domains.  
Closed sets F_k⊂R^n converge locally in the Hausdorff sense to a closed set F if for every compact K (equivalently every ball B_R) sup_{x∈F_k∩K}dist(x,F)→0 and sup_{x∈F∩K}dist(x,F_k)→0; for compact sets in a fixed ball this is convergence in the Hausdorff distance. Open sets Ω_k→Ω converge locally in the Hausdorff sense when their complements, or their boundaries, so converge, possibly only away from an excluded set; the variant must be specified.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VariationalAnalysisAndMetricRegularity §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VariationalAnalysisAndMetricRegularity) (same).  
Needed by 1 paper (not checked):

- [Juan Dávila, Manuel del Pino, Monica Musso, Miles H. Wheeler, *Overhanging solitary water waves*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01404-w): as Convergence of domains (planar domains, boundaries converging on compact sets away from B_δ(0) and after rescaling by ε⁻¹; the paper leaves the sense unstated and its construction gives C² convergence of boundary curves)

### Local John condition

Also: Local John domain; Two-sided local John condition.  
An open set Ω⊂R^{n+1} satisfies the local John condition if there is θ∈(0,1) such that for every x∈∂Ω and every 0<r<diam(∂Ω) (or another fixed upper scale) there is y∈B(x,r)∩Ω with B(y,θr)⊂Ω such that every z∈∂Ω∩B(x,r) is joined to y by a rectifiable path γ_z⊂Ω∪{z} of length ≤θ^{-1}r satisfying dist(γ_z(t),∂Ω)≥θ|γ_z(t)−z|. The two-sided version requires this for Ω and for R^{n+1}∖Ω̄ with a common θ.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: harmonic measure on rough domains: corkscrews, Harnack chains, NTA, chord-arc and John domains.  
Needed by 1 paper (not checked):

- [Mihalis Mourgoglou, Xavier Tolsa, *The regularity problem for the Laplace equation in rough domains*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0044): as Local John condition (scales 0<r<2diam(Ω), length bound θ^{-1}|x−y|); Two-sided local John condition (two-sided: Ω and its exterior with uniform parameters)

### Local large-deviation principle

Also: Small-ball large-deviation asymptotic.  
For laws P_n on a metric space and speeds a_n→∞, a local large-deviation principle at x with rate I(x) means lim_{δ↓0}liminf_n a_n^{-1}log P_n(B(x,δ))=lim_{δ↓0}limsup_n a_n^{-1}log P_n(B(x,δ))=−I(x). One may specify closed balls instead, but the order of limits and the set of points where the property is asserted are part of the definition.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LargeDeviations §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LargeDeviations).  
Status of the work: planned for LargeDeviations, after §1.4.  
Needed by 1 paper (not checked):

- [Thierry Bodineau, Isabelle Gallagher, Laure Saint-Raymond, Sergio Simonella, *Statistical dynamics of a hard sphere gas: fluctuating Boltzmann equation and large deviations*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.3): as Local large-deviation principle (closed Skorokhod path balls, speed μ_ε, only the admissible regular trajectories)

### Local minimizer of an integral functional

Also: Local minimizer; Relaxed minimizer; Local minimizer of the relaxed functional.  
Given a functional G(·,B) on balls B⊂Ω and a competitor class X₀(B) such as W^{1,1}_0(B) or W^{1,p}_0(B), a function u∈W^{1,1}_loc(Ω) (or W^{1,p}_loc) is a local minimizer of G if for every ball B compactly contained in Ω, G(u,B)<∞ and G(u,B)≤G(w,B) for all w∈u+X₀(B). The competitor class is part of the definition.

Built on: Integral functional; Local Sobolev space; Sobolev space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EllipticSystemsAndElasticity §1.2 Hadamard's necessary condition](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticSystemsAndElasticity).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Cristiana De Filippis, Giuseppe Mingione, *The sharp growth rate in nonuniformly elliptic Schauder theory*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0075): as Local minimizer (original functional, u∈W^{1,p}_loc, competitors in u+W^{1,1}_0(B)); Relaxed minimizer (Lebesgue–Serrin–Marcellini relaxation, competitors in u+W^{1,p}_0(B))

### Local Sobolev space of negative order

Also: H^{-s}_loc; H^{-1}_loc; Dual of the compactly supported Sobolev space.  
For s>0 and U open in R^n, or with included boundary pieces such as [0,L), H^{-s}_loc(U) is the continuous dual of the compactly supported Sobolev space H^s_comp(U) with its inductive-limit topology. On [0,L) its elements may carry point masses and derivative-type distributions at the included endpoint 0, so it is not the dual of test functions vanishing near 0; an element is real if it takes real values on real test functions.

Built on: Compactly supported Sobolev space; Schwartz distribution.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ComplexKahlerGeometry §5.4 The compact-bundle Sobolev scale (K5a)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Status of the work: planned for PDE, after §1.2.  
Needed by 1 paper (not checked):

- [Jonathan Eckhardt, Aleksey Kostenko, *Trace formulas and inverse spectral theory for generalized indefinite strings*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01287-9): as Local negative Sobolev space (s=1 on [0,L), endpoint distributions at 0 allowed; reality defined through the normalized antiderivative)

### Localization operator

Also: Time-frequency localization operator; Daubechies operator; Anti-Wick operator; Toeplitz operator on Fock space.  
For a window g∈L²(R^d) with ‖g‖₂=1 and a bounded measurable symbol F on R^{2d} (typically F=1_Ω), the localization operator is L_F=V_g*∘M_F∘V_g on L²(R^d), V_g the short-time Fourier transform and M_F multiplication by F; equivalently ⟨L_Ff,f⟩=∫F|V_gf|². It is bounded with ‖L_F‖≤‖F‖_∞, and for F=1_Ω it satisfies 0≤L_Ω≤I and is trace class with trace |Ω| when |Ω|<∞. Two-window versions use V_γ*M_FV_g.

Built on: Short-time Fourier transform; Time-frequency shift.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TimeFrequencyAnalysis §Summary.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TimeFrequencyAnalysis).  
Status of the work: planned for TimeFrequencyAnalysis, after §1.4.  
Needed by 1 paper (not checked):

- [Jaime Gómez, André Guerra, João P. G. Ramos, Paolo Tilli, *Stability of the Faber-Krahn inequality for the short-time Fourier transform*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01248-2): as Time-frequency localization operator (Gaussian window, symbol 1_Ω for measurable Ω⊂R^{2d})

### Locally compact operator

Also: Locally compact operator on ℓ²(X;H).  
Let X be a locally finite metric space and H a Hilbert space. T∈B(ℓ²(X;H)) is locally compact if T1_F and 1_FT are compact for every finite (equivalently bounded) F⊂X, where 1_F is the coordinate projection; for locally finite X singletons suffice. For proper metric spaces with an ample X-module one asks fT and Tf compact for every f∈C₀(X).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Diego Martínez, Federico Vigolo, *C*-rigidity of bounded geometry metric spaces*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-025-00155-3): as Locally compact operator (ℓ²(X;H), X uniformly locally finite)

### Locally radial flow

Also: Locally radial stationary flow; Patched circular flow.  
A stationary planar velocity field v is locally radial if its support is a union of closures of pairwise disjoint connected open sets on each of which v(x)=a(|x−c|)(x−c)^⊥ for a center c and a radial profile a, and v=0 off these sets; equivalently the stream function is radial about a center on each piece. Different pieces may have different centers.

Built on: Weak solution of the incompressible Euler equations.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Alberto Enciso, Antonio J. Fernández, David Ruiz, Pieralberto Sicbaldi, *A Schiffer-type problem for annuli with applications to stationary planar Euler flows*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0054): as Locally radial flow (compactly supported stationary weak Euler solutions on R²)

### Locally strongly convex body

Also: Body with locally strongly convex boundary.  
A convex body W⊂R^n is locally strongly convex if near each boundary point, after a rigid motion, ∂W is the graph of a locally strongly convex function over an open subset of R^{n−1}, with W locally on the epigraph side. For C² boundaries this means all principal curvatures are positive.

Built on: Convex body; Locally strongly convex function.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ConvexAnalysisAndDuality, after §4.1.  
Needed by 1 paper (not checked):

- [Daniel Azagra, Marjorie Drake, Piotr Hajłasz, *\(\mathbf{C^{2}}\)-Lusin approximation of strongly convex functions*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01252-6): as Locally strongly convex body (graph function and convexity modulus may vary with the point; W possibly unbounded)

### Locally strongly convex function

Also: Local strong convexity.  
A function u on an open convex set U⊂R^n is locally strongly convex if every x∈U has a ball B(x,r)⊂U on which u is η_x-strongly convex for some η_x>0, i.e. u−(η_x/2)|·|² is convex on B(x,r); the modulus may depend on x. For C² functions this is equivalent to D²u being positive definite everywhere.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ConvexAnalysisAndDuality, after §4.1.  
Needed by 1 paper (not checked):

- [Daniel Azagra, Marjorie Drake, Piotr Hajłasz, *\(\mathbf{C^{2}}\)-Lusin approximation of strongly convex functions*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01252-6): as Locally strongly convex function (open convex U⊂R^n)

### Locally uniform convergence

Also: Uniform convergence on compact sets; Compact convergence; Locally uniform convergence on varying domains.  
Functions f_k converge locally uniformly to f on a set U if they converge uniformly on every compact subset of U. For functions f_k defined on varying open sets Ω_k and f on Ω, f_k→f locally uniformly means that every compact K⊂Ω lies in Ω_k for all large k and sup_K|f_k−f|→0.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConformalMapping §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/ConformalMapping).  
Status of the work: planned for ConformalMapping, after §1.2.  
Needed by 1 paper (not checked):

- [Juan Dávila, Manuel del Pino, Monica Musso, Miles H. Wheeler, *Overhanging solitary water waves*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01404-w): as Locally uniform convergence (including functions on varying planar domains (Ψ_g on Ω_g → Ψ* on Ω*), a sense the paper leaves unstated)

### Loewner energy

Also: Loewner energy of a Jordan curve; I^L(η); Loop Loewner energy.  
The Loewner energy of a chord is the Dirichlet energy ½∫|W′(t)|²dt of its Loewner driving function (∞ unless W is absolutely continuous with W′∈L²); the Loewner energy I^L(η) of a Jordan curve is defined by Rohde–Wang as a limit of chordal energies and is Möbius invariant. Wang's formula gives I^L(η)=D_𝔻(log|f′|)+D_{𝔻*}(log|g′|)+4log(|f′(0)|/|g′(∞)|), with f,g the interior and exterior conformal maps (g(∞)=∞) and D the Dirichlet energy normalized by 1/π.

Built on: Integral functional; Riemann map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: the universal Teichmüller space, the Weil–Petersson class and the universal Liouville action.  
Needed by 1 paper (not checked):

- [Kurt Johansson, Fredrik Viklund, *Coulomb gas and the Grunsky operator on a Jordan domain with corners*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01417-5): as Loewner energy (Jordan curves through Wang's conformal-map formula; finite exactly for Weil–Petersson quasicircles, then equal to −12 log det(I−BB*))

### Logarithmic modulus map

Also: Amoeba map; Log map; Extended logarithmic modulus.  
The logarithmic modulus map Log:(C*)^n→R^n is z↦(log|z_1|,…,log|z_n|); the image of a subvariety is its amoeba. It extends coordinatewise to (P¹)^n with values in [−∞,∞]^n by log|0|=−∞ and log|∞|=+∞.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §4.1.  
Needed by 1 paper (not checked):

- [Lior Alon, Mario Kummer, Pavel Kurasov, Cynthia Vinzant, *Higher dimensional Fourier quasicrystals from Lee–Yang varieties*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01307-8): as Extended logarithmic modulus (extended to (P¹)^n; only the signs of the entries are used)

### Long-time horizontal average

Also: Horizontal and time average; ⟨·⟩ average.  
For a function h(t,x′,x₃) on a horizontally periodic layer with period cell C, its long-time horizontal average is ⟨h⟩(x₃)=limsup_{t₀→∞}t₀^{-1}∫_0^{t₀}(|C|^{-1}∫_Ch(t,x′,x₃)dx′)dt. Variants also average in x₃, or use a limit when it exists.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Sagun Chanillo, Andrea Malchiodi, *Sharp bounds on the Nusselt number in Rayleigh-Bénard convection and a bilinear estimate by Coifman-Meyer*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01326-z): as Long-time horizontal average (period cell [0,H]²)

### Lower density of a measure

Also: Lower k-dimensional density; Θ_*^k(μ,x).  
For a positive Radon measure μ on R^n, k≥0 and x∈R^n, the lower k-dimensional density is Θ_*^k(μ,x)=liminf_{r↓0}μ(B_r(x))/(ω_kr^k), with ω_k the volume of the unit ball of R^k (ω₁=2); the upper density uses limsup, and the density is their common value when they agree. For μ=θH^k restricted to a countably k-rectifiable set S, with θ locally H^k-integrable, the density equals θ at H^k-almost every point of S.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Varifolds §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (wider).  
Needed by 1 paper (not checked):

- [Fabrice Bethuel, *Asymptotics for 2-dimensional vectorial Allen-Cahn systems*, Acta Mathematica 234 (2025), no. 2](https://doi.org/10.4310/acta.2025.v234.n2.a1): as Lower density (k=1 in the plane, denominator 2r)

### Lusin-type C^k approximation

Also: C^k Lusin property; Lusin-type approximation; C^2-Lusin approximation.  
A function u:U→R on an open set U⊂R^n has the C^k Lusin property if for every ε>0 there is v∈C^k(U) with |{x∈U:u(x)≠v(x)}|<ε (Lebesgue measure); v is then a Lusin-type C^k approximant of u at tolerance ε. Additional requirements such as convexity of v are imposed separately.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricMeasureTheory, after §4.1.  
Needed by 1 paper (not checked):

- [Daniel Azagra, Marjorie Drake, Piotr Hajłasz, *\(\mathbf{C^{2}}\)-Lusin approximation of strongly convex functions*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01252-6): as Lusin approximation (k=2, convex u on U, approximant required C² (and convex in the theorem))

### L² distance on the volume-preserving diffeomorphism group

Also: Arnold distance; L² hydrodynamic distance; Right-invariant L² metric on SDiff.  
For a compact Riemannian manifold M with volume form μ, the L² distance on the group D_μ(M) of volume-preserving diffeomorphisms is the infimum of ∫_0^1‖∂_sγ_s‖_{L²}ds over piecewise smooth paths γ_s in D_μ(M) from φ_0 to φ_1. It is the path distance of the right-invariant L² (Arnold) metric, whose geodesics are incompressible Euler flows, not the L² norm of φ_1−φ_0.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Theodore D. Drivas, Tarek M. Elgindi, In-Jee Jeong, *Twisting in Hamiltonian flows and perfect fluids*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01285-x): as L² hydrodynamic distance (area-preserving diffeomorphisms of a surface)

### Magnetic flux

Also: Normalized magnetic flux; Flux of a magnetic field.  
For a magnetic field B on a planar domain, the curvature dA of a real magnetic potential A (curl A=B), the magnetic flux through a bounded region S with positively oriented piecewise C¹ boundary is ∫_SB dx, which by Stokes' theorem equals the circulation ∮_{∂S}A·τ ds. In magnetic spectral theory it is normalized as Φ=(2π)^{-1}∫_SB dx; on multiply connected domains the circulations of A along individual boundary components are additional data not determined by B.

Built on: Connection form; Curvature form; Induced boundary orientation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DifferentialGeometry, after Layer 5.6.  
Needed by 1 paper (not checked):

- [Søren Fournais, Rupert L. Frank, Magnus Goffeng, Ayman Kachmar, Mikael Sundqvist, *Counting negative eigenvalues for the magnetic Pauli operator*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0029): as Magnetic flux (total normalized flux (2π)^{-1}∫_ΩB and circulations Φ_j=(2π)^{-1}∫_{Γ_j}A·τ along boundary components of a smooth planar domain)

### Marked billiard length spectrum

Also: Marked length spectrum; (p,q)-length set.  
For a planar billiard table, its marked billiard length spectrum assigns to a winding and bounce type (p,q) the set of total chord lengths of periodic trajectories of that type. No length multiplicities are included in this set-valued convention, and iterated trajectories retain their actual winding and bounce numbers.

Built on: Billiard rotation number; Periodic billiard trajectory.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MathematicalBilliards, after §6.4.  
Needed by 1 paper (not checked):

- [Hamid Hezari, Steve Zelditch, *One can hear the shape of ellipses of small eccentricity*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.4): as Marked length spectrum (sets L_{1,q} for strictly convex near-circle tables)

### Martingale transport plan

Also: Martingale coupling; MT(μ,ρ).  
For Borel probability measures μ,ρ on R^d with finite first moments, a martingale transport plan is a coupling γ of μ and ρ (a probability measure on R^d×R^d with marginals μ and ρ) whose disintegration (γ_x) with respect to the first coordinate satisfies [γ_x]=x for μ-almost every x. Equivalently E_γ[Y|X]=X, i.e. ∫(y−x)·h(x)dγ(x,y)=0 for every bounded measurable h:R^d→R^d.

Built on: Barycentre of a probability measure; Convex order.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [StochasticOrders §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StochasticOrders) (narrower).  
Status of the work: planned for StochasticOrders, after §4.2.  
Needed by 1 paper (not checked):

- [Karol Bołbotowski, Guy Bouchitté, *KANTOROVICH–RUBINSTEIN DUALITY THEORY FOR THE HESSIAN*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0065): as Martingale transport plan (laws on R^d; also two-step plans whose (x,z) and (y,z) marginals are martingale plans)

### Maximal abelian subalgebra

Also: MASA; Maximal abelian *-subalgebra; Maximal abelian self-adjoint subalgebra.  
A maximal abelian subalgebra of a von Neumann algebra M is an abelian von Neumann subalgebra A⊂M equal to its relative commutant, A′∩M=A; equivalently it is maximal among abelian *-subalgebras of M. The C*-algebraic analogue uses maximal abelian C*-subalgebras.

Built on: Relative commutant.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Subfactors §2.2 Finite bases and the Pimsner–Popa inequality](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Subfactors); [OperatorAlgebraDynamics §D6. Groupoid equivalence and the étale ideal theory](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics); [VonNeumannAlgebras §Layer 8: Group algebras, actions, and discrete crossed products](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras).  
Status of the work: planned for VonNeumannAlgebras, after §1.3.  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Maximal abelian subalgebra (von Neumann algebras)

### Maximal path in a rooted tree

Also: Ray; Branch; Maximal rooted path; R_T(v).  
For a vertex v of a rooted tree T, a ray (branch) from v is a maximal descending path v=v₀,v₁,… with each v_{i+1} a child of v_i in T. It is either infinite, or finite and ending at a leaf of T; it cannot stop at a vertex that still has children in T. R_T(v) is the set of rays from v.

Built on: Full binary tree; Height in a rooted tree.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CountableStructureSpaces §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableStructureSpaces) (narrower).  
Status of the work: planned for BienaymeGaltonWatsonTrees, after §1.3.  
Needed by 1 paper (not checked):

- [Paul Hagelstein, Blanca Radillo-Murguia, Alexander Stokolos, *Probabilistic construction of Kakeya-type sets in R2 associated to separated sets of directions*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0025): as Ray (includes finite maximal paths ending at leaves)

### Maxwellian

Also: Maxwell–Boltzmann distribution; Gaussian velocity distribution.  
A Maxwellian on R^d is a Gaussian velocity profile M(v)=ρ(2πT)^{-d/2}exp(−|v−u|²/(2T)) with density ρ>0, mean velocity u∈R^d and temperature T>0, equivalently any C exp(−β|v−u|²) with C,β>0. Boltzmann and Landau collision operators vanish on Maxwellians.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HardSphereDynamicsAndKineticLimits §9.1 Maxwellians](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HardSphereDynamicsAndKineticLimits) (narrower).  
Status of the work: planned for HardSphereDynamicsAndKineticLimits, after §9.1.  
Needed by 1 paper (not checked):

- [Nestor Guillen, Luis Silvestre, *The Landau equation does not blow up*, Acta Mathematica 234 (2025), no. 2](https://doi.org/10.4310/acta.2025.v234.n2.a2): as Maxwellian (centered, unnormalized C exp(−β|v|²) on R³)

### Metric cross-ratio

Also: Absolute cross-ratio.  
For four distinct points of a metric space (X,d), [x₁,x₂,x₃,x₄]=d(x₁,x₂)d(x₃,x₄)/(d(x₁,x₃)d(x₂,x₄)), a positive real number. With the chordal or Euclidean metric on Ĉ it is the absolute value of a complex cross-ratio, hence Möbius invariant.

Built on: Chordal metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quasiconformal geometry of metric spaces: quasisymmetric invariants, conformal dimension and uniform domains.  
Needed by 1 paper (not checked):

- [Behnam Esmayli, Kai Rajala, *Conformal uniformization of domains bounded by quasitripods*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0035): as Metric cross-ratio (Riemann sphere with the chordal metric)

### Minimal for conformal dimension

Also: Conformally minimal; Minimal space for conformal dimension.  
A metric space is minimal for conformal dimension if its conformal dimension equals its Hausdorff dimension, i.e. no quasisymmetric image has smaller Hausdorff dimension.

Built on: Conformal dimension.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quasiconformal geometry of metric spaces: quasisymmetric invariants, conformal dimension and uniform domains.  
Needed by 1 paper (not checked):

- [Ilia Binder, Hrant Hakobyan, Wen-Bo Li, *Conformal dimension of the Brownian graph*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0059): as Minimality for conformal dimension (general metric spaces)

### Minimal projection

A nonzero projection p in a C*-algebra A is minimal when pAp=Cp. In a von Neumann algebra this is equivalent to saying that no projection q with 0<q<p exists.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [VonNeumannAlgebras §Layer 3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower); [VonNeumannAlgebras §Layer 5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Needed by 1 paper (not checked):

- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as Minimal projection (von Neumann algebras)

### Minimal submanifold

Also: Minimal surface; Minimal immersion.  
An immersed submanifold of a Riemannian manifold is minimal if its mean curvature vector vanishes identically, equivalently if it is a critical point of volume under all compactly supported smooth variations. Area-minimizing submanifolds are minimal, but not conversely.

Built on: Mean curvature vector.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RiemannianGeometry §R5a.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (same); [MinimalSurfaces §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (same).  
Needed by 1 paper (not checked):

- [Connor Mooney, Ovidiu Savin, *Non C1 solutions to the special Lagrangian equation*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2024-0002): as Minimal submanifold (analytic three-dimensional pieces in Euclidean space)

### Minimal surface system

Also: Weak solution of the minimal surface system; Outer critical map; Lawson–Osserman system.  
A Lipschitz map u:Ω⊂R^m→R^n solves the minimal surface system weakly if it is critical for the area functional under outer variations, d/dε|_{ε=0}E(u+εv)=0 for all v∈C_c^∞(Ω;R^n); equivalently ∂_i(√(det g)g^{ij}∂_ju^l)=0 in distributions for l=1,…,n, with g=I+DuᵀDu. For C² maps this is equivalent to the graph of u being a minimal submanifold of R^{m+n}.

Built on: Non-parametric area functional; Mean curvature vector.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MinimalSurfaces §2.1 The minimal-surface equation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (narrower).  
Status of the work: planned for MinimalSurfaces, after §2.1.  
Needed by 1 paper (not checked):

- [Jonas Hirsch, Connor Mooney, Riccardo Tione, *On the Lawson-Osserman conjecture*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01442-4): as Weak solution of the minimal surface system (m=2, Lipschitz maps on the unit disk B1)

### Mixed Dirichlet–Neumann eigenvalue

Also: Zaremba eigenvalue; First mixed eigenvalue λ₁(Ω,Γ_D).  
For a bounded Lipschitz domain Ω and a relatively closed Γ_D⊂∂Ω with Γ_N=∂Ω∖Γ_D, λ is a mixed Dirichlet–Neumann eigenvalue if some nonzero φ∈V={v∈H¹(Ω): trace v=0 on Γ_D} satisfies ∫∇φ·∇v=λ∫φv for all v∈V, the weak form of −Δφ=λφ in Ω, φ=0 on Γ_D, ∂_νφ=0 on Γ_N. The eigenvalues form a nondecreasing sequence with multiplicity; the first is λ₁(Ω,Γ_D)=min of the Rayleigh quotient ∫|∇v|²/∫v² over V∖{0}, positive when Γ_D has positive surface measure.

Built on: Sobolev space; Trace operator; Neumann boundary condition; Laplace spectrum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PDE §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (same).  
Needed by 1 paper (not checked):

- [Hongbin Chen, Changfeng Gui, Ruofei Yao, *Uniqueness of critical points of the second Neumann eigenfunctions on triangles*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01398-x): as Mixed Dirichlet–Neumann eigenvalue (first eigenvalue on triangles with Γ_D a union of sides)

### Mixture of measures

Also: Integral of a family of measures; Integral of a family of vector measures; Superposition of measures; ∫λ_x dμ(x).  
Let μ be a positive measure on X and (λ_x)_{x∈X} a family of finite (positive, signed or vector-valued) measures on Y such that x↦λ_x(A) is measurable for every measurable A⊂Y and ∫|λ_x|(Y)dμ(x)<∞. The mixture ∫λ_x dμ(x) is the measure A↦∫λ_x(A)dμ(x) on Y; the integrability condition gives countable additivity and finite total variation, and for Markov kernels it is the composition (bind) of μ with the kernel.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for BochnerSpaces, after §7.1.  
Needed by 1 paper (not checked):

- [Karol Bołbotowski, Guy Bouchitté, *KANTOROVICH–RUBINSTEIN DUALITY THEORY FOR THE HESSIAN*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0065): as Integral of a family of vector measures (vector (tensor) measures on R^d indexed measurably by points, positive μ with ∫|λ_x|dμ<∞)

### Mobility gap

Also: Region of localization; Localization interval.  
For a (random) self-adjoint Hamiltonian, a mobility gap is an energy interval J, possibly inside the spectrum, on which the spectrum is almost surely pure point with exponentially localized eigenfunctions (or on which dynamical localization holds); the Fermi energy then lies among localized states, not in a spectral gap.

Built on: Pure point spectrum; Exponential localization; Random operator.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete ergodic and quasi-periodic Schrödinger operators.  
Needed by 1 paper (not checked):

- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Mobility gap (open J_loc⊂σ(H), pure point with the localization bound (2.1), almost surely)

### Modular automorphism group

Also: Tomita–Takesaki modular flow; σ^φ; Modular flow.  
For a faithful normal state, or a normal semifinite faithful weight φ, on a von Neumann algebra M, let Δ be the modular operator, the absolute value squared of the closure of xξ_φ↦x*ξ_φ in the GNS representation. The modular automorphism group is σ^φ_t(x)=Δ^{it}xΔ^{-it}, t∈R, an ultraweakly continuous one-parameter automorphism group of M (Tomita's theorem), characterized as the unique such group for which φ satisfies the KMS condition (at inverse temperature −1 in the usual convention).

Built on: Normal semifinite faithful weight; State on a C*-algebra; Ultraweak topology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §V10.ModularTheory](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower); [VonNeumannAlgebras §Layer 11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same).  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Modular automorphism group (faithful normal states and n.s.f. weights; global σ^φ-invariance of subalgebras)

### Modular tensor category

Also: MTC; Nondegenerate ribbon fusion category.  
A modular tensor category is a ribbon fusion category over C whose S-matrix S_{ij}=tr(c_{j,i}c_{i,j}) (quantum trace of the double braiding, i,j running over the simple objects) is invertible; equivalently its braiding is nondegenerate, i.e. its Müger centre is trivial.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [BraidedFusionAndModularData §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BraidedFusionAndModularData); [BraidedFusionAndModularData §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BraidedFusionAndModularData); [ModularDataClassificationCertificates §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularDataClassificationCertificates).  
Status of the work: planned for BraidedFusionAndModularData, after §1.2.  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Modular tensor category (general)

### Modulational instability

Also: Linear modulational instability; Bloch-wave instability; Floquet instability; Subharmonic instability.  
A steady state that is 2π-periodic in x is modulationally unstable at Floquet exponent α∉Z if its linearized operator, restricted to Bloch perturbations v=e^{iαx}ṽ with ṽ 2π-periodic in x, has spectrum with positive real part; conjugating by e^{iαx} turns this into the spectral problem of the α-twisted operator (∂_x replaced by ∂_x+iα) on periodic functions. Rational α correspond to multi-period (subharmonic) perturbations and α near 0 to long-wave modulations.

Built on: Spectral stability.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PDE, after §6.2.  
Needed by 1 paper (not checked):

- [Shasha Liao, Zhiwu Lin, Hao Zhu, *On the stability and instability of Kelvin–Stuart cat’s-eye flows*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01426-4): as Modulational instability (Kelvin–Stuart vortex in 2D Euler: twisted operators J_{ε,α}L_{ε,α} on a weighted L², α∉Z)

### Module over a vertex operator algebra

Also: V-module; Ordinary module; Weak module.  
A weak module over a VOA V is a vector space W with a linear map v↦Y_W(v,z)=Σ_nv_(n)z^{−n−1}, v_(n)∈End W, such that Y_W(v,z)w is lower-truncated, Y_W(Ω,z)=id_W and the Jacobi identity holds. An (ordinary) module is a weak module on which L_0 acts semisimply, W=⊕_sW(s) with finite-dimensional L_0-eigenspaces W(s) vanishing for Re s sufficiently negative; irreducibility, homogeneous vectors and conformal weights are defined as usual, and V is a module over itself (the vacuum module).

Built on: Vertex operator algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [VertexOperatorAlgebrasAndTensorCategories §Layer 1: modules, categories and contragredients](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VertexOperatorAlgebrasAndTensorCategories) (wider).  
Status of the work: defined in VertexOperatorAlgebrasAndTensorCategories (Layer 1).  
Needed by 1 paper (not checked):

- [Bin Gui, *Unbounded field operators in categorical extensions of conformal nets*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01407-7): as Module over a vertex operator algebra (ordinary modules graded by real s, and weak modules; V itself as the vacuum module W_0)
