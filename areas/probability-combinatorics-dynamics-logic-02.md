# Probability, combinatorics, dynamics & logic: definitions 101 to 200 of 1232

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Chambert-Loir measure

Also: Curvature measure; Mixed first-Chern measure; c₁(L̄₁)⋯c₁(L̄_q); Non-archimedean Monge–Ampère measure; MA(φ); NA Monge–Ampère measure.  
For a q-dimensional subvariety Y and semipositive metrized line bundles L̄₁,…,L̄_q, the Chambert-Loir measure c₁(L̄₁) ∧ ⋯ ∧ c₁(L̄_q) on Y_v^an is a positive measure of total mass (L₁⋯L_q | Y). At an archimedean place it is the Bedford–Taylor product of the curvature currents dd^c(−log‖e‖) of local frames e; at a non-archimedean place, for model metrics from models ℒ_i of L_i^{e_i}, it is Σ_V m_V (ℒ₁⋯ℒ_q | V)/(e₁⋯e_q) δ_{x_V} over the irreducible components V of the special fibre of the model of Y, with multiplicities m_V and divisorial points x_V, and it extends to semipositive metrics by continuity.

Built on: Semipositive metric; Berkovich analytification; Bedford–Taylor product; Intersection product; Model of a variety.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [TropicalAndBerkovichArithmetic §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower); [TropicalAndBerkovichArithmetic §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower); [ArakelovGeometryAndAbelianHeightsPartII §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (narrower).  
Status of the work: defined in ArakelovGeometryAndAbelianHeightsPartII §2.6.  
Needed by 2 papers (not checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Curvature measure (archimedean curvature products and non-archimedean Dirac sums at divisorial points)
- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Non-archimedean Monge–Ampère measure (model metrics of semipositive model line bundles and continuous semipositive metrics)

### Chow variety

Also: Chow parameter space.  
For a projective variety X ⊆ P^N over a field and integers r, δ ≥ 0, the Chow variety Chow_{r,δ}(X) is the projective parameter space whose geometric points represent effective r-dimensional algebraic cycles of degree δ supported on X, using their Chow coordinates. A bounded-degree Chow space is the finite disjoint union over 0 ≤ δ ≤ D. For an open subset U of X one can further take the open locus of cycles whose support meets U, which is a different condition from requiring every component to meet U.

Built on: Degree of a projective variety; Chow form.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [AlgebraicModuliForArithmeticGeometry §1.6 Chow parameters and numerical boundedness](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometry, after §1.6.  
Needed by 2 papers (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Chow variety (Bounded-degree cycles in a projective closure, then the open locus whose support intersects the original quasiprojective variety)
- [Matthew Baker, June Huh, Mario Kummer, Oliver Lorscheid, *Lorentzian polynomials and matroids over triangular hyperfields Part 1: Topological aspects*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10043): as Chow variety (complex projective algebraic sets with their complex topology; construction via Chow forms)

### Closed quadratic form

Also: Closed sesquilinear form; Closed form; Closed semibounded quadratic form; Closed form bounded below.  
A densely defined Hermitian sesquilinear form q, nonnegative or bounded below, on a Hilbert space is closed if its domain D(q) is complete for the form norm (‖u‖² + q(u, u))^{1/2}. By Kato's representation theorem a closed nonnegative form determines a unique nonnegative self-adjoint operator H with D(H) ⊆ D(q) and q(u, v) = ⟨Hu, v⟩ for u ∈ D(H), v ∈ D(q); conversely each such H has a unique closed form, with domain D(H^{1/2}).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [UnboundedOperators §4.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators) (same).  
Needed by 2 papers (not checked):

- [Colin Guillarmou, Antti Kupiainen, Rémi Rhodes, Vincent Vargas, *Conformal bootstrap in Liouville theory*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a2): as Closed quadratic form (nonnegative forms and their associated positive self-adjoint operators)
- [Morris Brooks, Robert Seiringer, *The Fröhlich polaron at strong coupling: Part II — Energy-momentum relation and effective mass*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00150-0): as Closed semibounded quadratic form (forms defining singular Hamiltonians, e.g. the Fröhlich Hamiltonian)

### Coarse Lyapunov distribution

Also: coarse Lyapunov space E^λ; coarse Lyapunov foliation W^λ; Coarse Lyapunov foliation; Coarse Lyapunov subspace.  
For an ℝᵏ- or ℤᵏ-action with an ergodic invariant measure and a coarse Lyapunov exponent λ, the coarse Lyapunov distribution E^λ(x) is the sum of the Oseledets spaces E_χ(x) over the functionals χ in λ. Equivalently it is the intersection of the stable distributions of the elements a with λ(a)<0. For Anosov or totally partially hyperbolic actions these spaces are Hölder continuous and integrate to Hölder foliations with smooth leaves.

Built on: Coarse Lyapunov exponent; Oseledets splitting; Foliation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: being added to SubadditiveAndMultiplicativeErgodicTheorems (§5.6) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Danijela Damianović, Ralf Spatzier, Kurt Vinhage, Disheng Xu, *The Zimmer program for partially hyperbolic actions*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n1): as Coarse Lyapunov distribution (totally partially hyperbolic ℝᵏ-action, TX=Eᶜ⊕⨁_λE^λ, with foliations W^λ)
- [Ralf Spatzier, Kurt Vinhage, *Cartan actions of higher rank abelian groups and their classification*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1033): as Coarse Lyapunov foliation (geometric definition via intersections of stable foliations, no invariant measure)

### Coarse Lyapunov exponent

Also: coarse Lyapunov functional; coarse weight; the set Δ of coarse Lyapunov classes; Coarse Lyapunov weight; Lyapunov hyperplane; Weight of an Anosov action.  
For a C¹ action of ℝᵏ or ℤᵏ preserving an ergodic probability measure, a coarse Lyapunov exponent is a class of nonzero Lyapunov functionals χ: ℝᵏ→ℝ under positive proportionality (χ~cχ′ with c>0). Each class λ has a common kernel hyperplane ker λ and a positive half-space. Δ denotes the finite set of classes.

Built on: Lyapunov exponent.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: being added to SubadditiveAndMultiplicativeErgodicTheorems (§5.5) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Danijela Damianović, Ralf Spatzier, Kurt Vinhage, Disheng Xu, *The Zimmer program for partially hyperbolic actions*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n1): as Coarse Lyapunov functional (ℝᵏ-action preserving volume)
- [Ralf Spatzier, Kurt Vinhage, *Cartan actions of higher rank abelian groups and their classification*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1033): as Coarse Lyapunov weight (functional up to positive scalar whose positive half-space expands W); Lyapunov hyperplane (its kernel, the Lyapunov hyperplane, for totally Anosov ℝ^k-actions)

### Conformally removable set

Also: conformal removability; CH-removable set; removable set for conformal homeomorphisms.  
A set K⊆ℂ, usually compact, is conformally removable if every homeomorphism φ:ℂ→ℂ that is conformal on ℂ∖K is conformal on ℂ, and hence complex affine. In the relative version, for a domain D and a relatively closed X⊆D, every homeomorphism of D onto its image that is conformal on D∖X is conformal on D.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConformalMapping §4.3 Removability of a rectifiable arc](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/ConformalMapping).  
Status of the work: planned for ConformalMappingPartII, after §1.1.  
Needed by 2 papers (not checked):

- [Konstantinos Kavvadias, Jason Miller, Lukas Schoug, *Conformal removability of non-simple Schramm-Loewner evolutions*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01427-3): as Conformally removable set (global and relative versions, for SLE ranges)
- [Curtis T. McMullen, *The question mark function, welding, and complex dynamics*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01405-9): as Conformally removable set (general (Jordan curves))

### Conical singularity

Also: cone point; cone-angle singularity.  
A point p of a surface whose punctured neighbourhood has a flat metric isometric to a punctured neighbourhood of the apex of a Euclidean cone of total angle θ>0, the cone angle. On translation surfaces θ=2π(r+1) with integer r≥0, realised by the (r+1)-fold cyclic branched cover of a disc, i.e. the flat structure of z^r dz at 0. r=0 is a regular (marked) point.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [MathematicalBilliards §10.2 Translation surfaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Status of the work: defined in MathematicalBilliards §10.2.  
Needed by 2 papers (not checked):

- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Conical singularity (translation-surface cone angles 2π(r+1))
- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Euclidean cone singularity (translation-surface cone points of angle 2π(a+1), a≥0; a=0 is a marked regular point)

### Constructible universe

Also: Gödel's L; Constructible hierarchy; L_α.  
The constructible hierarchy is L₀ = ∅, L_{α+1} = Def(L_α) and L_γ = ⋃_{α<γ} L_α for limit γ; the constructible universe L is the class of sets lying in some L_α. It is the smallest inner model of ZF containing all ordinals, and it satisfies ZFC and GCH.

Built on: Definable power set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for Forcing, after Layer 4.  
Needed by 2 papers (not checked):

- [Márk Poór, Assaf Rinot, *A Shelah group in ZFC*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.5): as Constructible universe (general)
- [J. P. Aguilera, *The metamathematics of separated determinacy*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01322-3): as Constructible hierarchy (the hierarchy L_α itself (L₀ = ∅, successor = definable subsets with parameters, unions at limits))

### Continuum

Also: metric continuum; nondegenerate continuum.  
A continuum is a nonempty compact connected metrizable space; it is nondegenerate if it has more than one point. Some authors replace metrizable by Hausdorff, and some include nondegeneracy in the definition.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 2 papers (not checked):

- [Gianluca Basso, Alessandro Codenotti, Andrea Vaccaro, *Surfaces and other Peano continua with no generic chains*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0010): as Continuum (metric continua; the paper does not exclude a one-point space)
- [David Martí-Pete, Lasse Rempe, James Waterman, *Eremenko’s conjecture, wandering Lakes of Wada, and maverick points*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1049): as Continuum (compact connected subsets of the plane; non-degenerate (positive area) where needed)

### Critical height

For a rational self-map f of P¹ over the algebraic closure of a global field, of degree d ≥ 2 and with a finite ramification locus, its critical height in the ramification-index convention is ĥ_crit(f) = Σ_c (e_c(f)−1)ĥ_f(c). The canonical heights use a fixed global logarithmic height normalization; in characteristic zero this weights the full critical divisor and is invariant under projective conjugacy, hence defines a function on M_d.

Built on: Canonical height; Ramification point; Moduli space of rational maps.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ArithmeticDynamics §6.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Status of the work: planned for ArithmeticDynamics, after §6.8.  
Needed by 2 papers (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Critical height (Nonnegative critical height on M_d(Qbar), using the absolute logarithmic normalization)
- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Critical height (endomorphisms of P^k: canonical height of the critical divisor, h_crit(f) = ĥ_f(Crit f), degree-normalized, as a function on M_d^k(Q̄))

### Critical inverse temperature

Also: critical point; critical temperature (reciprocal convention); β_c.  
For a specified ferromagnetic spin system with fixed interaction and single-site law, define β_c=inf{β≥0:m*(β)>0}, where m* is spontaneous magnetization and inf ∅=∞. Alternative thresholds based on susceptibility or correlation length require separate equivalence results and are not assumed as definitions here.

Built on: Spontaneous magnetization.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GibbsMeasuresAndTheIsingModel §5.3 The critical inverse temperature](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GibbsMeasuresAndTheIsingModel); [ConstructiveFieldTheoryPhi4 §4.3 Two-point function, susceptibility and critical point](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 2 papers (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Critical inverse temperature (zero-field nearest-neighbor ferromagnet on ℤ⁴)
- [Jian Ding, Yu Liu, Aoteng Xia, *Long range order for three-dimensional random field Ising model throughout the entire low temperature regime*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01283-z): as Critical temperature of the Ising model (nearest-neighbour Ising model on ℤ^d, coupling 1, no field, stated as critical temperature T_c=1/β_c=sup{T: m*(T)>0})

### Cʳ differentiability class

Also: Hölder differentiability class; C^{k,α} regularity; C^{k+α} regularity; Differentiability class.  
For real r ≥ 0 write r = k + α with k an integer and 0 ≤ α < 1. A map between open subsets of Euclidean spaces, or between manifolds in charts, is of class Cʳ if it is k times continuously differentiable and, when α > 0, its kth derivative is locally α-Hölder; for integer r this is the usual Cᵏ class, and C^∞ means Cᵏ for every k. On a compact domain the Hölder bounds may be taken uniform after extending to a neighbourhood.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HolderMapsBetweenManifolds §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HolderMapsBetweenManifolds) (same); [HolderMapsBetweenManifolds §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HolderMapsBetweenManifolds) (narrower); [SemiRiemannianFoundations §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (narrower).  
Needed by 2 papers (not checked):

- [Sylvain Crovisier, Enrique Pujals, Charles Tresser, *Mildly dissipative diffeomorphisms of the disk with zero entropy*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a1): as Differentiability class (integer and noninteger r on a closed disk; the hypothesis r>1 means C^{1+α} for some α>0)
- [Ralf Spatzier, Kurt Vinhage, *Cartan actions of higher rank abelian groups and their classification*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1033): as Hölder differentiable map (C^{1,θ}, 0 < θ < 1, for maps and for diffeomorphisms (inverse also C^{1,θ}))

### Description complexity of a semialgebraic set

Also: Semialgebraic complexity; Description complexity; Complexity of a semialgebraic set; Semialgebraic set of complexity at most E.  
A semialgebraic set S ⊆ ℝ^d has description complexity at most D if d ≤ D and S is defined by a Boolean combination of at most D polynomial equations and inequalities, each polynomial of degree at most D. It bounds a presentation, not a canonical invariant, and ignores the size of coefficients.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RealAlgebraicGeometry, after Layer 3.  
Needed by 2 papers (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Description complexity (bound on a given presentation, including the ambient dimension)
- [Shaoming Guo, Hong Wang, Ruixiang Zhang, *A dichotomy for Hörmander-type oscillatory integral operators*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01288-8): as Complexity of a semialgebraic set (general)

### Directed landscape

Also: Directed landscape L; Rescaled landscape L_ε.  
The directed landscape is the random continuous function L on ℝ⁴_↑ = {(x,s;y,t) : s < t}, unique in law, such that L(·,t; ·,t+s³) is an Airy sheet of scale s for all t and s > 0, its restrictions to disjoint time intervals are independent, and almost surely L(x,r;y,t) = max_z [L(x,r;z,s) + L(z,s;y,t)] for r < s < t (metric composition). It is a random directed metric of negative sign.

Built on: Airy sheet; Directed metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap KPZUniversalityClassDictionary ([pull request #6444](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6444), open).  
Needed by 2 papers (not checked):

- [Sayan Das, Duncan Dauvergne, Bálint Virág, *Upper tail large deviations of the directed landscape*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0071): as Directed landscape (with the rescalings L_ε(x,s;y,t) = εL(ε^{−1/2}x, s; ε^{−1/2}y, t))
- [Duncan Dauvergne, *The 27 geodesic networks in the directed landscape*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01355-8): as Directed landscape (general)

### Double coset space

Also: biquotient; K\H/Γ.  
For a group H and subgroups K, Γ, the double coset space K\H/Γ is the set of double cosets KhΓ, the orbit space of the K×Γ action (k,γ)·h=khγ⁻¹. For a Lie group H and closed K, Γ it carries the quotient topology. It is a smooth manifold, with H→K\H/Γ a submersion, when K acts freely and properly on H/Γ (e.g. K compact acting freely).

Built on: Homogeneous space; Lattice in a locally compact group.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AdelicAlgebraicGroups §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups); [FiniteTwoTransitiveGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteTwoTransitiveGroups).  
Status of the work: planned for SmoothBundlesConnections, after §B1.4.  
Needed by 2 papers (not checked):

- [Danijela Damianović, Ralf Spatzier, Kurt Vinhage, Disheng Xu, *The Zimmer program for partially hyperbolic actions*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n1): as Double coset space (K compact, Γ a cocompact lattice)
- [Osama Khalil, *Exponential mixing via additive combinatorics*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1076): as Unit tangent bundle of a locally symmetric space (M\G/Γ with M=Z_K(A) compact and Γ discrete, identified with the unit tangent bundle T¹(H/Γ) of a rank one locally symmetric orbifold; Hopf coordinates on T¹H)

### Effective equidistribution

Also: quantitative equidistribution; equidistribution with a rate.  
A family (μ_t) of probability measures on X equidistributes effectively towards a probability m with rate E(t)→0, with respect to a norm S on test functions, if there is C with |μ_t(f)−m(f)|≤C·S(f)·E(t) for all test functions f and all large t. Which data C and the rate may depend on is part of each statement. When the test class is dense in C_c(X), it implies weak* convergence μ_t→m.

Built on: Sobolev norm on a homogeneous space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for GeometryOfNumbersAndQuadraticArithmetic, after §4.2.  
Needed by 2 papers (not checked):

- [Wooyeon Kim, *Effective equidistribution of expanding translates in the space of affine lattices*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2024-0001): as Effective equidistribution (orbit measures on ASL_d(ℝ)/ASL_d(ℤ), weighted Sobolev norm, rates exp(−δt/(M+1)) or via a Diophantine scale)
- [Lei Yang, *Effective version of Ratner’s equidistribution theorem for ${\mathrm {SL}}(3,{\mathbb {R}})$*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.3): as Effective equidistribution (expanded unipotent orbit pieces on SL(3,ℝ)/SL(3,ℤ); first alternative at a specified time and base point)

### Eilenberg–Mac Lane space

Also: K(G,n); Eilenberg–MacLane space; K(A,n).  
For n≥1 and a group G (abelian if n≥2), an Eilenberg–Mac Lane space K(G,n) is a path-connected space with π_n≅G and π_i=0 for all other i≥1; for n=0 one takes G discrete. CW models exist and are unique up to homotopy equivalence. For abelian G they can be chosen to be topological abelian groups (hence abelian H-groups), and they represent cohomology: [X,K(G,n)]≅Hⁿ(X;G) for CW complexes X.

Built on: H-group.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [AlgebraicTopology §8.8c Functorial abelian Eilenberg–MacLane models](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (narrower).  
Status of the work: defined in AlgebraicTopology §8.8c.  
Needed by 2 papers (not checked):

- [Jeffrey Bergfalk, Martino Lupini, Aristotelis Panagiotopoulos, *The definable content of homological invariants II: Čech cohomology and homotopy classification*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.7): as Eilenberg–Mac Lane space (countable abelian G, with countable locally finite polyhedral H-group models; n=0 discrete)
- [Alexander Kupers, Oscar Randal-Williams, *On diffeomorphisms of even-dimensional discs*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1040): as Eilenberg–Mac Lane space (K(Z,2n) and the map BSTOP(2n)→K(Z,2n) representing the Euler class)

### Ellipsoid

Also: ellipse; elliptical domain; solid ellipsoid; origin-symmetric ellipsoid; centred ellipsoid; E_A.  
A solid ellipsoid in ℝⁿ is the image c+T(Bⁿ) of the closed (or open) unit ball under an invertible affine map x↦c+Tx; its boundary is the ellipsoid surface. It is origin-symmetric (centred) if c=0, i.e. E_A={x: x·Ax<1} (open) or ≤1 (closed) with A=(TTᵀ)⁻¹ positive-definite symmetric, and Vol(E_A)=det(A)^{−1/2}Vol(Bⁿ). In the plane the boundary is an ellipse, in suitable rigid-motion coordinates {x²/a²+y²/b²=1} with semiaxes a≥b>0 (the singular values of T); it is a circle iff a=b.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [BanachSpaceTheory §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachSpaceTheory) (narrower).  
Status of the work: planned for BanachSpaceTheory, after §7.2.  
Needed by 2 papers (not checked):

- [Illya Koval, *Local strong Birkhoff conjecture and local spectral uniqueness of almost every ellipse*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01397-y): as Ellipse (planar ellipse curve and its interior, arbitrary position and scale, usually noncircular)
- [Boaz Klartag, *Lattice packing of spheres in high dimensions using a stochastically evolving ellipsoid*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01412-w): as Origin-symmetric ellipsoid (open origin-symmetric ellipsoids in ℝⁿ)

### Exact-dimensional measure

Also: exact dimensional measure; dimension of an exact-dimensional measure.  
A locally finite Borel measure ν on a metric space is exact-dimensional if there is a constant α such that the local dimension of ν exists and equals α at ν-almost every point; α is then called the dimension of ν, and it equals the Hausdorff and packing dimensions of ν.

Built on: Local dimension of a measure.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for DimensionOfMeasuresAndDigitSets, after §2.2.  
Needed by 2 papers (not checked):

- [Ian D. Morris, Cagri Sert, *Projections of self-affine fractals*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01439-z): as Exact-dimensional measure (Borel probability measures on ℝ^d (projections of shift-invariant measures))
- [Ariel Rapaport, Péter P. Varjú, *Self-similar measures associated to a homogeneous system of three maps*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0019): as Exact-dimensional measure (Borel probabilities on ℝ, intervals as balls)

### Exponential mixing

Also: Exponential decay of correlations.  
A measure-preserving map or flow is exponentially mixing for a specified class of observables if there is κ>0 such that |∫A(B∘Tᵗ)dμ−∫A dμ∫B dμ|≤C_(A,B)e^(−κt) for all nonnegative times and all A,B in that class. Time is integral for a map and real for a flow, and the rate may depend on the system, measure and regularity class but is independent of A,B.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ClassicalErgodicTheory §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Status of the work: planned for ClassicalErgodicTheory, after §3.6.  
Needed by 2 papers (not checked):

- [Masato Tsujii, Zhiyuan Zhang, *Smooth mixing Anosov flows in dimension three are exponentially mixing*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.2): as Exponential mixing (equilibrium measures of transitive Anosov flows, for each positive Hölder regularity)
- [Osama Khalil, *Exponential mixing via additive combinatorics*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1076): as Exponential mixing (geodesic flow on T¹(H/Γ) with the BMS probability measure, compactly supported C^k observables, constants controlled by C^k norms)

### Factor of a dynamical system

Also: Topological factor; Semiconjugacy; Factor map; Toral factor.  
A system (Y, S), a map, flow or group action, is a factor of (X, T) if there is a continuous surjection π: X → Y with π ∘ T_g = S_g ∘ π for every element g of the acting group. For measure-preserving systems π is measurable, pushes the measure forward, and the identity holds almost everywhere.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ClassicalErgodicTheory §0.1 Factors and isomorphism mod 0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Status of the work: being added to ClassicalErgodicTheory (§0.11) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Danijela Damjanović, Bassam Fayad, Maria Saprykina, *KAM-rigidity for parabolic affine Abelian actions*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01415-7): as Factor of an action (affine ℤ²-actions on tori with surjective affine factor maps onto quotient tori)
- [Ralf Spatzier, Kurt Vinhage, *Cartan actions of higher rank abelian groups and their classification*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1033): as Rank-one factor (Cˢ submersion onto a locally free faithful action of a compact extension of ℝ or ℤ, intertwining through a surjective homomorphism of the acting groups (rank-one factor)); Kronecker factor (rank-one factor onto a torus 𝕋^d on which the factor group acts transitively by translations (toral, Kronecker factor))

### Filled set

Also: filling; Fill(B); fill of a set.  
For a subset B of the open annulus A (or of the plane), the filling Fill(B) is B together with all bounded connected components of A∖B, bounded meaning relatively compact in A. B is filled if Fill(B)=B, i.e. A∖B has no bounded component.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConformalMapping §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/ConformalMapping); [DifferentialGeometry §Layer 5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry).  
Status of the work: planned for PlanarTopology, after Layer 2.  
Needed by 2 papers (not checked):

- [Alejandro Passeggi, Fábio Armando Tal, *Conditions implying annular chaos*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01438-0): as Filled set (subsets of the open annulus)
- [David Martí-Pete, Lasse Rempe, James Waterman, *Eremenko’s conjecture, wandering Lakes of Wada, and maverick points*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1049): as Full compact set (compact subsets X of ℂ with ℂ∖X connected (full compact sets), i.e. compact filled subsets of the plane)

### Filtrating set

Also: Filtrating neighbourhood; Filtrating region.  
For a homeomorphism f, a filtrating set is an open set U = V ∩ W where V and W are open with f(cl V) ⊆ V and f⁻¹(cl W) ⊆ W. Thus V is a trapping region for f and W one for f⁻¹, and the full orbits contained in U are those of the intersection of an attracting and a repelling set.

Built on: Trapping region.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: being added to PoincareBendixson (§2.7) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Sylvain Crovisier, Enrique Pujals, Charles Tresser, *Mildly dissipative diffeomorphisms of the disk with zero entropy*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a1): as Filtrating set (disk embedding; full orbits in U used for a relative generalized Morse–Smale condition)
- [Christian Bonatti, Katsutoshi Shinohara, *Aperiodic chain recurrence classes of \(C^{1}\)-generic diffeomorphisms*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01290-0): as Filtrating set (compact version U = A ∩ R of an attracting and a repelling neighbourhood)

### First integral

Also: Integral of motion; Invariant function.  
A first integral of a discrete-time system T is a function F constant along its orbits, equivalently F∘T=F; for a flow require F∘gᵗ=F for every t. In differentiable dynamics its regularity is specified, and a C¹ first integral is regular on a region if dF is nowhere zero there.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DGFloer §Conservation along integral curves.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower).  
Status of the work: being added to MathematicalBilliards (§5.7) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Misha Bialy, Andrey E. Mironov, *The Birkhoff-Poritsky conjecture for centrally-symmetric billiard tables*, Annals of Mathematics 196 (2022), no. 1](https://doi.org/10.4007/annals.2022.196.1.2): as First integral (C¹ real integral of a billiard map, regular on the specified invariant annulus)
- [Alexey Glutsyuk, *On rationally integrable planar dual and projective billiards*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01422-8): as Rational first integral of a foliation (non-constant rational first integral of a foliation of ℝP² (constant on leaves)); First integral of a flow (first integral of the projective billiard flow)

### Flat measure of an affine invariant submanifold

Also: Masur–Veech measure (whole stratum); μ_E; natural SL(2,ℝ)-invariant measure.  
For an affine invariant submanifold ℳ of a stratum (a closed SL(2,ℝ)-invariant suborbifold, linear in period coordinates), its flat measure is the SL(2,ℝ)-invariant ergodic probability on the unit-area locus ℳ₁ obtained by coning: μ(B)∝Leb_ℳ({tq: q∈B, 0<t≤1}), Leb_ℳ being Lebesgue measure on the linear subspace in period coordinates. For a whole stratum this is the Masur–Veech measure. By Eskin–Mirzakhani(–Mohammadi), every SL(2,ℝ)-invariant ergodic probability arises this way, with support ℳ₁.

Built on: Stratum of translation surfaces; Period coordinates; SL(2,ℝ)-action on a stratum.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 2 papers (not checked):

- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Flat measure of the eigenform locus (ℳ=E₄ in H(1,1), μ_E on its unit-area part)
- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Flat measure (affine invariant manifolds (self-intersections allowed), normalised to a probability on the unit-area locus by the cone construction); Masur–Veech measure (whole stratum (connected component): Masur–Veech measure, Lebesgue measure normalised by the integral lattice, then to mass one)

### Free energy

Also: Finite-volume free energy; Pressure per spin; Quenched free energy; Limiting free energy; Thermodynamic free energy.  
For a finite-volume partition function Z_{N,β} of a system of size N, possibly random, the free energy in the probabilists' convention is F_N(β) = N⁻¹ log Z_{N,β}; physicists use −(βN)⁻¹ log Z_{N,β}. For disordered systems the quenched free energy is E F_N(β), and the limiting free energy is F(β) = lim_N E F_N(β) when it exists, often also the almost-sure limit of F_N(β).

Built on: Partition function.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CurieWeissModel §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CurieWeissModel); [HopfieldModelThermodynamics §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HopfieldModelThermodynamics); [CoulombAndRieszGases §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CoulombAndRieszGases).  
Status of the work: planned for a new roadmap: statistical mechanics of disordered systems: quenched free energies, spin glasses and directed polymers.  
Needed by 2 papers (not checked):

- [Eliran Subag, *Free energy landscapes in spherical spin glasses*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0033): as Free energy (random finite-N free energy N⁻¹ log Z_{N,β}, no sign or 1/β); Thermodynamic free energy (limit of the expected free energy for spherical mixed p-spin models)
- [Guillaume Barraquand, Ivan Corwin, Zongrui Yang, *Stationary measures for integrable polymers on a strip*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01277-x): as Free energy (unnormalized point-to-point polymer free energy h(n,m) = log z(n,m), no 1/N and no inverse temperature)

### Følner sequence

Also: Følner net; multiplicative Følner sequence; Følner sequence of a semigroup.  
In a countable cancellative semigroup (or discrete group) S, a left Følner sequence is a sequence (Φ_K) of finite nonempty subsets with |sΦ_K∩Φ_K|/|Φ_K|→1 for every s∈S, equivalently |sΦ_K△Φ_K|/|Φ_K|→0 since left translations are injective; right Følner sequences use Φ_K s. In (ℕ,+) intervals of lengths tending to infinity qualify. In the multiplicative semigroup (ℕ,×) the condition is asymptotic invariance under every dilation n↦xn.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [ClassicalErgodicTheory §Følner conventions.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Status of the work: planned for AmenableGroups, after §5.1.  
Needed by 2 papers (not checked):

- [Nikos Frantzikinakis, Oleksiy Klurman, Joel Moreira, *Partition regularity of Pythagorean pairs*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.27): as Følner sequence (the multiplicative semigroup (ℕ,×), intersection form)
- [Bryna Kra, Joel Moreira, Florian Richter, Donald Robertson, *Infinite sumsets in sets with positive density*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1030): as Følner sequence ((ℕ,+), condition |(Φ_N−t)∩Φ_N|/|Φ_N|→1 for each t; no nesting or temperedness)

### Game quantifier

Also: ∂Δ¹₁; game-quantifier pointclass; ∂Γ.  
For a pointclass Γ and a Polish space X, A⊆X belongs to ∂Γ if there is B⊆X×ℕ^ℕ in Γ such that x∈A iff player I has a winning strategy in the Gale–Stewart game with payoff B_x={y: (x,y)∈B}. The class ∂Δ¹₁ (B Borel) contains the Borel sets and, by Borel determinacy, is contained in Δ¹₂.

Built on: Gale–Stewart game; Winning strategy.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for InfiniteGamesAndDeterminacy, after §1.1.  
Needed by 2 papers (not checked):

- [Sebastian Brandt, Yi-Jun Chang, Jan Grebík, Christoph Grunau, Václav Rozhoň, Zoltán Vidnyánszky, *ON HOMOMORPHISM GRAPHS*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.8): as Game-quantifier pointclass (∂Δ¹₁ on Polish or standard Borel spaces)
- [J. P. Aguilera, *The metamathematics of separated determinacy*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01322-3): as Game quantifier (general, with iterates ⅁ⁿ)

### Gauge group

Also: gauge transformation; group of gauge transformations; gauge action; gauge orbit; gauge equivalence of connections; Gauge transformation.  
The gauge group of a principal G-bundle P is the group of G-equivariant automorphisms of P covering the identity; for the trivial bundle M×G it is the group of maps g:M→G of a chosen regularity (C^∞, Hölder C^ρ, …) under pointwise multiplication. It acts on configurations by A^g=Ad_gA−(dg)g⁻¹ and Φ^g=gΦ (side and sign conventions vary); configurations in one orbit are gauge equivalent, and the orbit set is the configuration space modulo gauge.

Built on: Connection on a principal bundle; Higgs field.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SmoothBundlesConnections §B4.2 The gauge group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (narrower); [YangMillsConnectionsAndCaloricGauge §2.1 Vector-valued Sobolev classes and `G^{k,p}`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge) (narrower); [GeometricWaveEquations §9.1 The Yang–Mills–Higgs system](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricWaveEquations) (narrower).  
Status of the work: planned for SmoothBundlesConnections, after §B4.2.  
Needed by 2 papers (not checked):

- [Ajay Chandra, Ilya Chevyrev, Martin Hairer, Hao Shen, *Stochastic quantisation of Yang–Mills–Higgs in 3D*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01264-2): as Gauge transformation (Hölder gauge groups G^ρ, G^{0,ρ}, G^∞ of maps T³→G acting on (possibly distributional) configurations, products by Young multiplication); Gauge equivalence of smooth configurations (gauge equivalence of smooth configurations under G^∞ and the orbit space O^∞)
- [Sung-Jin Oh, Daniel Tataru, *The threshold conjecture for the energy critical hyperbolic Yang–Mills equation*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.1): as Gauge transformation (spatial and spacetime Sobolev gauge maps)

### Gaussian free field

Also: GFF; zero-boundary GFF; Dirichlet GFF; free-boundary GFF; whole-plane GFF.  
For a domain D⊆ℂ with harmonically nontrivial boundary, let H₀(D) be the completion of C_c^∞(D) for the Dirichlet inner product (f,g)_∇=(2π)⁻¹∫∇f·∇g. The zero-boundary GFF is h=∑_nα_nφ_n for an orthonormal basis (φ_n) of H₀(D) and i.i.d. standard Gaussians α_n. The series converges almost surely in a space of distributions (e.g. H^{−ε}_loc), and h is the centred Gaussian random distribution with (h,φ)_∇∼N(0,‖φ‖²_∇). A GFF with boundary data f adds the harmonic extension of f; free-boundary and whole-plane GFFs use finite-Dirichlet-energy functions modulo constants and are defined modulo additive constants.

Built on: Sobolev space H¹₀; Generalized random field.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ConstructiveFieldTheoryPhi4 §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower).  
Status of the work: planned for ConstructiveFieldTheoryPhi4, after §7.4.  
Needed by 2 papers (not checked):

- [Konstantinos Kavvadias, Jason Miller, Lukas Schoug, *Conformal removability of non-simple Schramm-Loewner evolutions*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01427-3): as Gaussian free field (planar domains; zero-boundary, boundary-data, free-boundary and whole-plane versions)
- [Colin Guillarmou, Antti Kupiainen, Rémi Rhodes, Vincent Vargas, *Conformal bootstrap in Liouville theory*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a2): as Gaussian free field (general centered Gaussian random distribution with logarithmic Green covariance); Pinned whole-plane Gaussian free field (whole plane, pinned by zero average on the unit circle); Gaussian free field with Dirichlet boundary condition (Dirichlet boundary condition on the unit disk); Circle Gaussian free field (trace on the unit circle: zero-average circle field given by its Fourier series)

### Generalized random field

Also: random distribution; Euclidean random field.  
A generalized random field on a domain is a linear map Φ from a specified topological vector space of test functions into random variables modulo almost-sure equality, continuous in probability for the chosen test topology. It is considered through the joint laws of (Φ(f₁),…,Φ(f_n)); the common distribution-valued version uses smooth compactly supported tests, while a field may extend to continuous compactly supported tests under stronger local bounds.

Tau Ceti roadmaps: two readers disagree on whether the roadmaps cover it (three readings). Places: [ConstructiveFieldTheoryPhi4 §6.1 Random fields indexed by test functions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4); [RelativisticQuantumFieldTheory §Provenance: existing formalizations outside Tau Ceti](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativisticQuantumFieldTheory); [GaussianMarkovRandomFieldsAndTheSPDELink §Beyond this roadmap (a roadmap for a roadmap; do not implement)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaussianMarkovRandomFieldsAndTheSPDELink).  
Needed by 2 papers (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Generalized random field (real C_c(ℝ⁴) tests with the local continuity and integrability used in the scaling limit)
- [Pablo Linares, Felix Otto, Markus Tempelmayr, Pavlos Tsatsoulis, *A diagram-free approach to the stochastic estimates in regularity structures*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01275-z): as Stationary random distribution (stationary (translation-invariant, here also reflection-invariant) law on real tempered distributions on ℝ²)

### Geodesic in a directed metric

Also: Geodesic; Shortest path; e-geodesic; L-geodesic; Directed geodesic.  
A path γ from p to q is a geodesic for a directed metric e if its length equals the distance between its endpoints, |γ|_e = e(p,q): a length-minimizing path for positive sign and an optimal (maximizing) path for negative sign, as in last-passage models. For random directed metrics such as the directed landscape, the geodesic between fixed endpoints is almost surely unique.

Built on: Length of a path in a directed metric; Directed metric.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HopfRinow §Layer 4: corollaries and downstream theory](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/HopfRinow) (narrower).  
Status of the work: planned for HopfRinow, after Layer 4.  
Needed by 2 papers (not checked):

- [Sayan Das, Duncan Dauvergne, Bálint Virág, *Upper tail large deviations of the directed landscape*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0071): as Geodesic in a directed metric (general directed metric e with endpoints u; D_u(f) the set of e for which f is a geodesic); Geodesic of the directed landscape (e = directed landscape L, almost surely unique geodesic between fixed endpoints)
- [Duncan Dauvergne, *The 27 geodesic networks in the directed landscape*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01355-8): as Geodesic in the directed landscape (e = directed landscape L)

### Gibbs measure

Also: Infinite-volume dimer Gibbs measure; Infinite-volume Gibbs state; thermodynamic limit; Gibbs equilibrium state; DLR state.  
For a lattice or locally finite spin system with a specification γ_Λ of finite-region conditional probability kernels, a Gibbs measure is a probability μ whose conditional law in every finite Λ given the exterior is γ_Λ, μ-almost surely. The kernels may be Boltzmann laws with a Hamiltonian and a priori measure, or uniform laws on compatible tiling fillings; boundary conditions and a choice of phase are additional data when selecting a particular infinite-volume state.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [DimerModelsAndLozengeTilings §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same); [DimerModelsAndLozengeTilings §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower); [GibbsSpecificationsGeneralSpinAndPseudolikelihood §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GibbsSpecificationsGeneralSpinAndPseudolikelihood) (narrower); [GibbsMeasuresAndTheIsingModel §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GibbsMeasuresAndTheIsingModel) (narrower).  
Status of the work: defined in DimerModelsAndLozengeTilings §4.5.  
Needed by 2 papers (checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Infinite-volume Gibbs state (zero-field Ising or scalar-spin DLR state selected by free-boundary thermodynamic limits)
- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Gibbs measure (unweighted full-plane dimer specification: uniform compatible fillings)

### Height of a subvariety

Also: Normalized height of a subvariety; Canonical height of a subvariety; Zhang's height of a cycle; Dynamical height of a subvariety; height of a subvariety; geometric subvariety height; intersection-theoretic height.  
For a q-dimensional effective cycle Y on a projective variety over a number field K and an ample line bundle L with a semipositive adelic metric, the normalized height of Y is h_{L̄}(Y) = (L̄^{q+1} | Y)/((q+1)[K:ℚ] deg_L(Y)), with deg_L(Y) = (L^q | Y); it is unchanged under finite extensions of K. For a point it is the height of the point attached to the metric. When L̄ is the canonical metric of a polarized endomorphism f, h_{L̄}(Y) is the canonical height ĥ_f(Y).

Built on: Arithmetic intersection number; Semipositive metric; Adelic metrized line bundle; Intersection product; Canonical adelic metric.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeightsRationalPointsAndObstructions §5.17b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (wider); [ArakelovGeometryAndAbelianHeightsPartII §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (wider); [ArakelovGeometryAndAbelianHeightsPartII §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (narrower); [ArithmeticDynamics §4.3a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (wider); [HeightsRationalPointsAndObstructions §0.31](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower); [HeightsRationalPointsAndObstructionsPartII §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructionsPartII) (narrower).  
Needed by 2 papers (not checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Height of a projective subvariety (normalized arithmetic height for a semipositive adelic metric, degree-weighted for effective cycles); Canonical height of a subvariety (canonical height ĥ_f(Y) for O(1) with the canonical adelic metric of an endomorphism of Pᵏ; ĥ_f(f_*Y) = d ĥ_f(Y))
- [Niki Myrto Mavraki, Harry Schmidt, *On the dynamical Bogomolov conjecture for families of split rational maps*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0041): as Geometric subvariety height (function-field case: closure in a projective model over B_F with a model line bundle extending L)

### Heterodimensional cycle

Also: heterodimensional dynamics; cycle of different indices; coindex of a heterodimensional cycle.  
A heterodimensional cycle of a diffeomorphism or flow consists of two transitive hyperbolic sets Λ₁, Λ₂ (typically hyperbolic periodic orbits) of different indices with heteroclinic orbits in both directions: W^u(Λ₁)∩W^s(Λ₂)≠∅ and W^u(Λ₂)∩W^s(Λ₁)≠∅. Its coindex is |ind Λ₁−ind Λ₂|≥1. No transversality or other nondegeneracy is part of the definition (by dimension count one of the intersections cannot be transverse).

Built on: Index of a hyperbolic set; Heteroclinic orbit; Stable manifold; Hyperbolic set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: being added to HyperbolicDynamicsAndThermodynamicFormalism (§8.12) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Dongchen Li, Dmitry Turaev, *Persistence of heterodimensional cycles*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01255-3): as Heterodimensional cycle (two hyperbolic periodic orbits with one heteroclinic orbit in each direction; coindex one, no nondegeneracy assumed); Heterodimensional dynamics (between two transitive uniformly hyperbolic sets (stable and unstable sets intersecting both ways)); Coindex (the coindex |ind₁−ind₂| of the cycle or dynamics)
- [Christian Bonatti, Katsutoshi Shinohara, *Aperiodic chain recurrence classes of \(C^{1}\)-generic diffeomorphisms*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01290-0): as Robust heterodimensional cycle (robust cycles between hyperbolic sets of stable indices two and one)

### Highest-weight irreducible representation of the unitary group

Also: Irreducible representation of U_n with highest weight; Signature; Dominant weight; V_{n,ρ}; Rational Weyl module.  
The irreducible continuous finite-dimensional representations of U_n, equivalently the irreducible rational representations of GL_n(ℂ), are classified by their highest weights, the signatures l = (l₁ ≥ l₂ ≥ ⋯ ≥ l_n) ∈ ℤⁿ; V_l denotes the one of highest weight l, made unitary by an invariant inner product. A pair of partitions ρ = (λ, μ) with ℓ(λ) + ℓ(μ) ≤ n determines the signature (λ₁,…,λ_{ℓ(λ)},0,…,0,−μ_{ℓ(μ)},…,−μ₁), which describes the representations uniformly in n.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ReductiveGroups §10B. Induction, Weyl modules and simple heads](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups); [ClassicalGroups §3.2 Dominant weights; 3.3 Highest weight and the classification; 4.3 The rational character is Laurent](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ClassicalGroups).  
Status of the work: planned for ClassicalGroups, after §3.3.  
Needed by 2 papers (not checked):

- [Charles Bordenave, Benoît Collins, *Strong asymptotic freeness for independent uniform variables on compact groups associated to nontrivial representations*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01259-z): as Signature of a representation of the unitary group (signatures as pairs of Young diagrams (λ, μ), nontrivial unless both empty); Irreducible representation of the unitary group with given highest weight (V_{n,ρ} attached to a signature ρ)
- [J. Blasiak, M. Haiman, J. Morse, A. Pun, G. Seelinger, *Dens, nests and the Loehr-Warrington conjecture*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1057): as Irreducible character of GL_l (characters χ_λ of irreducible rational GL_l-representations as symmetric Laurent polynomials, via the Weyl symmetrization χ_λ = σ(z^λ))

### Highest-weight vector

Also: Primary state; Primary vector; primary state; physical state; Virasoro primary.  
In a module over the Virasoro algebra of central charge c, a highest-weight (primary) vector of weight h is a nonzero v with L₀v = hv, Kv = cv and L_n v = 0 for all n > 0; for a Lie algebra with triangular decomposition it is a weight vector annihilated by n₊. Its descendants are the vectors L_{−ν_k}⋯L_{−ν₁}v indexed by partitions ν = (ν₁ ≥ ⋯ ≥ ν_k > 0), the empty partition giving v, and |ν| is their level.

Built on: Virasoro algebra.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [KacMoody §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody); [LieHighestWeight §9.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieHighestWeight); [VertexOperatorAlgebrasAndTensorCategories §Layer 5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VertexOperatorAlgebrasAndTensorCategories).  
Status of the work: planned for AffineLieAlgebras, after §A2.1.  
Needed by 2 papers (not checked):

- [Colin Guillarmou, Antti Kupiainen, Rémi Rhodes, Vincent Vargas, *Conformal bootstrap in Liouville theory*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a2): as Highest-weight vector (Virasoro, h=Δ_α, with descendant states)
- [Arkadij Bojko, Woonam Lim, Miguel Moreira, *Virasoro constraints for moduli of sheaves and vertex algebras*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01245-5): as Primary state (P_i={a∈V_i^ω:L_na=0,n≥1} and its image P̌_0 in V_1^ω/T(V_0^ω))

### Holonomy of a translation surface

Also: period map; developing map; hol; dev; holonomy vector.  
For a translation surface M with singular set Σ, hol_M=(hol^(x),hol^(y))∈H¹(M,Σ;ℝ²)≅H¹(M,Σ;ℂ) is the relative cohomology class obtained by integrating (dx,dy), equivalently ω=dx+i dy, along closed curves and paths joining points of Σ. For a marked surface (M,φ), dev(M,φ)=φ*hol_M∈H¹(S,Σ;ℝ²) depends only on the marking class.

Built on: Translation surface; Marked translation surface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: being added to MathematicalBilliards (§10.8) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Holonomy of a translation surface (general)
- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Translation holonomy (general; holonomy of relative cycles and of closed paths)

### Holonomy pseudogroup

Also: Holonomy pseudogroup of a foliation; Holonomy group of a leaf.  
For a foliation and a complete transversal T (meeting every leaf), the holonomy pseudogroup is the pseudogroup of local homeomorphisms of T (biholomorphisms for transversely holomorphic foliations) generated by the holonomy maps obtained by continuing plaques along leafwise paths between points of T. The germs at a base point of holonomy maps of leafwise loops form the holonomy group of the leaf.

Built on: Transversal to a foliation; Leaf of a foliation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [FoliationCStarAlgebras §1.3 Holonomy groups and the holonomy pseudogroup (Fo1.3)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FoliationCStarAlgebras) (narrower); [FoliationCStarAlgebras §1.2 Holonomy germs of leafwise paths (Fo1.2)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FoliationCStarAlgebras) (narrower).  
Status of the work: planned for FoliationCStarAlgebras, after §1.3.  
Needed by 2 papers (not checked):

- [Aurélien Alvarez, Bertrand Deroin, *Stabilité structurelle du feuilletage de Jouanolou de degré 2*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00153-x): as Holonomy pseudogroup (regular part of singular holomorphic foliations of P², holomorphic transverse discs)
- [Ralf Spatzier, Kurt Vinhage, *Cartan actions of higher rank abelian groups and their classification*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1033): as Holonomy map (individual holonomy maps between transverse fibres along leaf paths, including stable/unstable holonomies of dynamical foliations)

### Homoclinic relation

Also: Homoclinic equivalence.  
Two hyperbolic saddle periodic orbits O₁,O₂ of a diffeomorphism are homoclinically related if Wᵘ(O₁) meets Wˢ(O₂) transversely and Wᵘ(O₂) meets Wˢ(O₁) transversely. Here each manifold of an orbit is the union of the corresponding manifolds of its points; both directions of intersection are required.

Built on: Hyperbolic periodic orbit; Stable manifold; Transverse intersection.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: being added to HyperbolicDynamicsAndThermodynamicFormalism (§8.11) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Homoclinic relation (surface saddle periodic orbits)
- [Christian Bonatti, Katsutoshi Shinohara, *Aperiodic chain recurrence classes of \(C^{1}\)-generic diffeomorphisms*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01290-0): as Homoclinic relation (hyperbolic periodic orbits of diffeomorphisms of closed manifolds)

### Hyperbolic continuation

Also: continuation of a hyperbolic set; continuation of a hyperbolic periodic orbit.  
If Λ is a locally maximal hyperbolic set of a C¹ diffeomorphism f with isolating neighbourhood U, every g sufficiently C¹-close to f has the locally maximal hyperbolic set Λ_g=⋂_{n∈ℤ}gⁿ(U), its continuation, and a homeomorphism h_g:Λ→Λ_g close to the inclusion with h_g∘f=g∘h_g on Λ; for flows the conjugacy is replaced by an orbit equivalence (conjugacy up to time change). The continuation of a hyperbolic periodic orbit is the unique nearby periodic orbit of the same period.

Built on: Hyperbolic set; Locally maximal invariant set.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: being added to HyperbolicDynamicsAndThermodynamicFormalism (§8.10) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Dongchen Li, Dmitry Turaev, *Persistence of heterodimensional cycles*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01255-3): as Hyperbolic continuation (locally maximal hyperbolic sets and hyperbolic periodic orbits of diffeomorphisms and flows)
- [Christian Bonatti, Katsutoshi Shinohara, *Aperiodic chain recurrence classes of \(C^{1}\)-generic diffeomorphisms*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01290-0): as Hyperbolic continuation (hyperbolic periodic points and locally maximal hyperbolic sets under C¹ perturbation)

### Hyperbolic singularity

Also: Hyperbolic equilibrium; Hyperbolic zero.  
A singularity σ of a C¹ vector field X is hyperbolic if the linearization DX(σ): T_σM → T_σM has no eigenvalue with zero real part. Near σ the flow is then topologically conjugate to its linearization (Hartman–Grobman).

Built on: Singularity of a vector field.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for HartmanGrobmanTheorem, after §1.1.  
Needed by 2 papers (not checked):

- [Maria Jose Pacifico, Fan Yang, Jiagang Yang, *Equilibrium states for the classical Lorenz attractor and sectional-hyperbolic attractors in higher dimensions*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0067): as Hyperbolic singularity (general)
- [Aurélien Alvarez, Bertrand Deroin, *Stabilité structurelle du feuilletage de Jouanolou de degré 2*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00153-x): as Source (source: all eigenvalues of the linearization of a real smooth vector field have positive real part)

### Hyperfinite Borel graph

Also: hyperfinite graph; hyperfinite equivalence relation.  
A Borel graph G on a standard Borel space is hyperfinite if it is the increasing union of Borel subgraphs G₀⊆G₁⊆⋯ all of whose connected components are finite. For locally countable G this is equivalent to its connectedness relation being hyperfinite, an increasing union of finite Borel equivalence relations.

Built on: Borel graph; Locally countable graph.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [VonNeumannAlgebras §11.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Status of the work: planned for a new roadmap: descriptive set theory and second-order arithmetic: countable Borel equivalence relations and Borel graphs, Polish group actions and turbulence, the analytical hierarchy, recursive ordinals and subsystems of arithmetic.  
Needed by 2 papers (not checked):

- [Sebastian Brandt, Yi-Jun Chang, Jan Grebík, Christoph Grunau, Václav Rozhoň, Zoltán Vidnyánszky, *ON HOMOMORPHISM GRAPHS*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.8): as Hyperfinite graph (general)
- [Jeffrey Bergfalk, Martino Lupini, Aristotelis Panagiotopoulos, *The definable content of homological invariants II: Čech cohomology and homotopy classification*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.7): as Hyperfinite equivalence relation (countable Borel equivalence relations (increasing union of finite Borel equivalence relations)); Essentially hyperfinite equivalence relation (essentially hyperfinite: Borel reducible to a hyperfinite countable Borel equivalence relation, classes possibly uncountable)

### Hyperuniformity

Also: Hyperuniform point process; Superhomogeneity; Hyperuniform point set; Hyperuniform set; Superhomogeneous point set.  
A stationary point process in ℝ^d is hyperuniform if the variance of the number of points in a ball of radius R is o(R^d) as R → ∞, i.e. grows more slowly than the volume; under integrability of the pair correlation this is equivalent to vanishing of the structure factor at the origin. Finite-volume versions require the same along sequences of bulk windows, and stronger classes require O(R^{d−1}).

Built on: Point process; Stationary point process.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SpatialPointProcessFoundations, after §7.3.  
Needed by 2 papers (not checked):

- [Thomas Leblé, *The two-dimensional one-component plasma is hyperuniform*, Duke Mathematical Journal 175 (2026), no. 5](https://doi.org/10.1215/00127094-2025-0036): as Hyperuniformity (finite-volume 2D plasma: Var of counts in bulk disks D(x_N,R_N) is o(R_N²) for every R_N → ∞; not the O(R_N) class)
- [Lior Alon, Mario Kummer, Pavel Kurasov, Cynthia Vinzant, *Higher dimensional Fourier quasicrystals from Lee–Yang varieties*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01307-8): as Hyperuniform set (Fourier-space convention)

### Imaginary expansion

Also: M^eq; Imaginary sort; Eq-expansion; Elimination of imaginaries.  
For a structure M, M^eq is the many-sorted expansion with, for each ∅-definable equivalence relation E on some M^n, a new sort M^n/E and the quotient map M^n → M^n/E. Elements of the new sorts are imaginaries, and definable sets, types and closures can be taken in M^eq. A theory eliminates imaginaries if every imaginary is interdefinable with a tuple from the home sort.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [LogicAndDefinabilityInNumberTheory §0.1 Interpretations on definable quotients](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (narrower).  
Status of the work: planned for LogicAndDefinabilityInNumberTheory, after §0.2.  
Needed by 2 papers (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Imaginary expansion (sorts D/E for definable equivalence relations on definable sets, with induced relations)
- [Benjamin Castle, *Zilber’s restricted trichotomy in characteristic zero*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1037): as Interpretable set (interpretable sets D/E for definable D and definable E (with parameters), i.e. definable sets of M^eq); Imaginary expansion (general, parameters from imaginary sorts allowed)

### Infinitely renormalizable map

Also: Infinite renormalizability; Infinitely renormalizable diffeomorphism.  
A map f is infinitely renormalizable if it admits a nested sequence of renormalization domains D₁ ⊋ D₂ ⊋ ⋯ whose periods tend to infinity. In one-dimensional dynamics the domains are restrictive intervals around the critical point; for dissipative disk maps they are periodic disks, usually required to be trapped by their return maps.

Built on: Renormalization domain; Trapping region.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: being added to ArithmeticDynamics (§2.28b) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Sylvain Crovisier, Enrique Pujals, Charles Tresser, *Mildly dissipative diffeomorphisms of the disk with zero entropy*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a1): as Infinite renormalizability (nested attracting (trapped) periodic topological disks of a dissipative disk embedding with unbounded periods)
- [Dzmitry Dudko, Mikhail Lyubich, *MLC at Feigenbaum points*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.2): as Infinitely renormalizable map (quadratic-like maps admitting Douady–Hubbard renormalizations at every depth, absolute periods p_n)

### Intersection product

On a smooth variety X the intersection product CHᵖ(X)×CHᑫ(X)→CH^(p+q)(X) is the pullback of the external product along the diagonal using the refined Gysin map. On a projective d-fold the degree of a codimension-d product is its intersection number; on singular varieties products of operational classes, including Chern-class operators, act on cycles rather than giving an unrestricted product of arbitrary cycles.

Built on: Algebraic Chern class.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [DynamicalDegreesOfRationalMaps §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (narrower).  
Needed by 2 papers (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Intersection product (smooth projective models, numerical quotients, and Chern-operator intersections on normal varieties)
- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Intersection number of line bundles (intersection numbers (L₁⋯L_q|Y) of line bundles on a q-dimensional proper variety or cycle, via successive Cartier divisors and the degree of a 0-cycle)

### Invariant cone field

Also: cone field; stable cone field; unstable cone field; cone criterion.  
A cone field on a set U⊆M assigns to each x a closed cone C(x)⊆T_xM, typically C(x)={v₁+v₂∈E(x)⊕F(x): ‖v₁‖≤γ‖v₂‖} for a continuous splitting and γ>0. An unstable cone field is forward invariant if Df_x(C(x))⊆int C(f(x))∪{0} whenever x,f(x)∈U, and uniformly expanding if ‖Dfᵐv‖≥μ‖v‖ for some μ>1 and v∈C(x); stable cone fields are the corresponding notions for f⁻¹. Invariant expanding/contracting cone fields on a neighbourhood characterise hyperbolicity (and domination) of invariant sets in it.

Built on: Tangent distribution; Hyperbolic set.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HyperbolicDynamicsAndThermodynamicFormalism §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism); [HyperbolicDynamicsAndThermodynamicFormalism §8.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism); [HyperbolicDynamicsAndThermodynamicFormalism §11.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism).  
Status of the work: being added to HyperbolicDynamicsAndThermodynamicFormalism (§7.11) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Dongchen Li, Dmitry Turaev, *Persistence of heterodimensional cycles*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01255-3): as Invariant cone field (continuous cones on a neighbourhood of a hyperbolic set, strictly invariant with uniform expansion/contraction; narrower strong cones C^ss, C^uu)
- [Christian Bonatti, Katsutoshi Shinohara, *Aperiodic chain recurrence classes of \(C^{1}\)-generic diffeomorphisms*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01290-0): as Invariant cone field (cones around a one-dimensional unstable direction, strictly invariant and uniformly expanded)

### Isomorphism of measure-preserving systems

An isomorphism of measure-preserving systems is a measure-preserving bimeasurable bijection between invariant conull subsets of their probability spaces that intertwines their transformations. For flows or group actions it must intertwine every acting element on the chosen invariant subsets, under the stated mod-zero realization convention.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalErgodicTheory §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (same).  
Needed by 2 papers (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Isomorphism of measure-preserving systems (invertible discrete-time systems, including Bernoulli factors)
- [Marlies Gerber, Philipp Kunde, *Non-classifiability of ergodic flows up to time change*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01312-x): as Isomorphism of measure-preserving transformations (single automorphisms of standard non-atomic spaces, including automorphisms of (ℝ, Lebesgue) with infinite σ-finite measure); Isomorphism of flows (measure-preserving flows, intertwining all times t on invariant full-measure sets)

### Kardar–Parisi–Zhang equation

Also: KPZ equation; Hopf–Cole solution; Cole–Hopf solution.  
The KPZ equation ∂_t h = ½∂_x²h + ½(∂_x h)² + ξ, with space-time white noise ξ on ℝ_+ × ℝ, is classically ill-posed. Its Hopf–Cole solution is h = log z, with z the mild solution of the multiplicative stochastic heat equation ∂_t z = ½∂_x²z + zξ (Bertini–Giacomin); formally it solves KPZ with an infinite renormalisation constant. Initial data z₀ = δ₀ is called narrow wedge, and the coefficients of the terms vary between conventions.

Built on: Mild solution of the stochastic heat equation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap KPZUniversalityClassDictionary ([pull request #6444](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6444), open).  
Needed by 2 papers (not checked):

- [Jeremy Quastel, Alejandro Ramírez, Bálint Virág, *KPZ fluctuations in the planar stochastic heat equation*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0058): as KPZ equation (Hopf–Cole solution, used only through its one-point law)
- [Guillaume Barraquand, Ivan Corwin, Zongrui Yang, *Stationary measures for integrable polymers on a strip*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01277-x): as Hopf–Cole solution (open KPZ equation on [0,L] with Neumann boundary slopes u at 0 and −v at L; Hopf–Cole solution h = log Z)

### Last passage value across a line ensemble

Also: Line-ensemble last passage percolation; Brownian last passage percolation; f[(x,k) → (y,1)].  
For continuous functions f₁, f₂, … on ℝ, indices k ≥ ℓ and x ≤ y, the last passage value is f[(x,k) → (y,ℓ)] = sup over x = t_k ≤ t_{k−1} ≤ ⋯ ≤ t_{ℓ−1} = y of Σ_{i=ℓ}^k (f_i(t_{i−1}) − f_i(t_i)), the largest total increment collected by a path that runs along line i on [t_i, t_{i−1}] and jumps from line k up to line ℓ. With independent Brownian motions as lines this is Brownian last passage percolation.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap KPZUniversalityClassDictionary ([pull request #6444](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6444), open).  
Needed by 2 papers (not checked):

- [Sayan Das, Duncan Dauvergne, Bálint Virág, *Upper tail large deviations of the directed landscape*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0071): as Last passage value across a line ensemble (paths ending on the top line, ℓ = 1)
- [Duncan Dauvergne, *The 27 geodesic networks in the directed landscape*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01355-8): as Last passage value across a line ensemble (lines indexed by an integer interval, paths from line n down to line m, as non-increasing càdlàg paths)

### Least common denominator of a vector

Also: LCD; Essential least common denominator.  
For v ∈ ℝⁿ and parameters α, γ ∈ (0,1), the (essential) least common denominator is LCD_{α,γ}(v) = inf{θ > 0 : dist(θv, ℤⁿ) < min(γ‖θv‖₂, α)}; it measures arithmetic structure of v, and small-ball probabilities of Σ v_i ξ_i decay like 1/LCD. Variants change the threshold (e.g. √(αn) in place of α) or use a non-strict inequality.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RandomMatrices, after §10.1.  
Needed by 2 papers (not checked):

- [Marcelo Campos, Matthew Jenssen, Marcus Michelen, Julian Sahasrabudhe, *The least singular value of a random symmetric matrix*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2023.29): as Least common denominator (threshold min(γφ‖v‖₂, √(αn)) with non-strict inequality)
- [Marcelo Campos, Matthew Jenssen, Marcus Michelen, Julian Sahasrabudhe, *The singularity probability of a random symmetric matrix is exponentially small*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1042): as Least common denominator of a vector (D_α(v) = inf{φ > 0 : dist(φv, ℤ^d ∖ {0}) ≤ √(αd)}, and a variant with threshold min(φ‖v‖₂/2, …))

### Left regular representation

Also: λ: G → B(ℓ²(G)).  
For a discrete group G, the left regular representation is the unitary representation λ on ℓ²(G) with λ(g)δ_h=δ_{gh}, i.e. (λ(g)ξ)(h)=ξ(g⁻¹h). For a locally compact group it acts on L²(G, Haar) by left translation.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BanachAlgebras §A7.RegularL2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachAlgebras) (same); [VonNeumannAlgebras §Layer 8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Needed by 2 papers (not checked):

- [Chi-Fang Chen, Jorge Garza-Vargas, Joel A. Tropp, Ramon van Handel, *A new approach to strong convergence*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.4): as Left regular representation of a discrete group (free group F_d; limiting operators s_i=λ(g_i))
- [Charles Bordenave, Benoît Collins, *Strong asymptotic freeness for independent uniform variables on compact groups associated to nontrivial representations*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01259-z): as Left regular representation of a discrete group (discrete groups, in particular free groups F_d); Matrix-valued element of the group algebra acting in the regular representation (matrix-amplified elements P_* = Σ a_g ⊗ λ(g) on ℂ^r ⊗ ℓ²(F_d) and their images Σ a_g ⊗ π(g); A_* supported on the identity, generators and inverses)

### Length of a path in a directed metric

Also: Path length; e-length; |γ|_e; Induced length of a curve.  
For a directed metric e of positive sign and a path γ: [a,b] → X, the length is |γ|_e = sup over partitions a = r₀ < ⋯ < r_k = b of Σ_i e(γ(r_{i−1}), γ(r_i)), which is at least e(γ(a), γ(b)); for a metric this is the usual length of a curve. For a directed metric of negative sign on space-time and a time-parametrized path γ: [s,t] → ℝ one takes the infimum of Σ_i e(γ(r_{i−1}), r_{i−1}; γ(r_i), r_i) instead, which is at most e(γ(s), s; γ(t), t).

Built on: Directed metric.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HopfRinow §Layer 4: corollaries and downstream theory](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/HopfRinow) (narrower).  
Status of the work: planned for HopfRinow, after Layer 4.  
Needed by 2 papers (not checked):

- [Sayan Das, Duncan Dauvergne, Bálint Virág, *Upper tail large deviations of the directed landscape*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0071): as Path length in a directed metric (negative-sign directed metrics on space-time, infimum over partitions)
- [Duncan Dauvergne, *The 27 geodesic networks in the directed landscape*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01355-8): as Path length in the directed landscape (directed landscape L, infimum over partitions of time-parametrized paths)

### Lift of a map to a covering space

Also: lift to the universal cover; lift of a torus map; lift of a circle map.  
Given a covering p:X̃→X and a continuous map f:X→X, a lift of f is a continuous F:X̃→X̃ with p∘F=f∘p. For the universal cover of a connected, locally path-connected space, lifts exist and any two differ by a deck transformation; for f:𝕋^d→𝕋^d homotopic to the identity and p:ℝ^d→𝕋^d, a lift has the form F(x)=x+φ(x) with φ ℤ^d-periodic, unique up to adding an integer vector.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [MathematicalBilliards §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [MathematicalBilliards §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Status of the work: planned for UniversalCovers, after Stage 2.  
Needed by 2 papers (not checked):

- [Marlies Gerber, Philipp Kunde, *Non-classifiability of ergodic flows up to time change*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01312-x): as Lift of a torus map (maps of T² homotopic to the identity, lifts to ℝ²)
- [Alejandro Passeggi, Fábio Armando Tal, *Conditions implying annular chaos*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01438-0): as Lift of an annulus homeomorphism (homeomorphisms of the open annulus isotopic to the identity, lifted to ℝ²; lifts commute with the deck translation (1,0) and differ by integer horizontal translations)

### Limit set of a discrete group of isometries

Also: limit set; Λ_Γ; limit set of a Kleinian group; Limit set of a Kleinian group; Limit set; Limit set of a Fuchsian group.  
For a discrete group Γ of isometries of a proper Gromov hyperbolic space X (e.g. a rank one symmetric space), the limit set Λ_Γ⊆∂X is the set of accumulation points in ∂X of an orbit Γo; it does not depend on o and is closed and Γ-invariant.

Built on: Gromov hyperbolic space; Rank one symmetric space of noncompact type.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [FuchsianOrbifoldsPartII §0.1 Limit set](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII) (narrower).  
Status of the work: planned for CoarseGeometryOfGroupsDictionary.  
Needed by 2 papers (not checked):

- [Osama Khalil, *Exponential mixing via additive combinatorics*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1076): as Limit set (discrete subgroups of Isom(H^d_K))
- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Limit set (Fuchsian groups acting on H)

### Limit set of an iterated function system

Also: attractor; IFS attractor; Hutchinson attractor.  
For a finite iterated function system of continuous maps v_j:D→D of a compact set D, the limit set is Λ=⋂_{m≥1}⋃_{|σ|=m}v_σ(D), a nonempty compact set with Λ=⋃_jv_j(Λ). If all v_j are contractions it is the unique nonempty compact set with this property and does not depend on D; for countable systems one uses the image of the coding map instead.

Built on: Iterated function system.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [FractalGeometry §1.1 Systems and attractors](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FractalGeometry) (narrower).  
Status of the work: planned for FractalGeometry, after §1.1.  
Needed by 2 papers (not checked):

- [Polina L. Vytnova, Caroline L. Wormell, *Hausdorff dimension of the Apollonian gasket*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01311-y): as Limit set of an iterated function system (finite families of self-maps of a compact domain, no uniform contraction)
- [Ian D. Morris, Cagri Sert, *Projections of self-affine fractals*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01439-z): as Attractor of an iterated function system (attractor of a finite contracting IFS on ℝ^d (self-affine set in the affine case); Hutchinson existence/uniqueness)

### Liouville measure

The Liouville volume of a 2n-dimensional symplectic manifold is ωⁿ/n!, and its standard energy-shell version on a Riemannian unit tangent bundle is base volume times unit-sphere measure. For a Euclidean billiard this latter measure is pushed through the boundary reflection quotient; in a planar table P its probability normalization is (2π area(P))⁻¹ times the pushforward of dx dy dθ.

Built on: Billiard flow phase space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [MathematicalBilliards §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [SmoothBundlesConnections §B2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (narrower).  
Status of the work: planned for RiemannianGeometry, after §R4.6.  
Needed by 2 papers (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Liouville measure (all positions and all directions in a polygonal billiard)
- [Mihajlo Cekić, Thibault Lefeuvre, Andrei Moroianu, Uwe Semmelmann, *On the ergodicity of the frame flow on even-dimensional manifolds*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01297-7): as Liouville measure (unit tangent bundle of a closed Riemannian manifold; normalization irrelevant); Natural frame-bundle measure (lift to the oriented orthonormal frame bundle: Liouville on SM times Haar probability on SO(n−1) fibres)

### Lobachevsky function

The Lobachevsky function in the hyperbolic-volume convention is Λ(x)=−∫₀ˣ log|2 sin u|du for real x, with Λ(0)=0. Its logarithmic singularities are integrable, so the integral is read as an improper or Lebesgue integral.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Polylogarithms §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Polylogarithms) (same).  
Needed by 2 papers (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Lobachevsky function (arguments in [0,π] for lozenge entropy density)
- [Amol Aggarwal, Jiaoyang Huang, *Edge Statistics for Lozenge Tilings of Polygons, II: Airy Line Ensemble*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.16): as Lobachevsky function (stated for x ≥ 0)

### Local rigidity of a group action

Also: Locally rigid action; KAM-rigidity; Tame local rigidity.  
A smooth action ρ of a finitely generated group Γ on a manifold M is locally rigid if every smooth action η that is sufficiently C^∞-close to ρ on a generating set is smoothly conjugate to ρ: there is a diffeomorphism h with h ∘ ρ(g) ∘ h⁻¹ = η(g) for all g ∈ Γ. Variants restrict the perturbations (e.g. volume-preserving), allow conjugacy up to an automorphism of Γ or a translation, or require tame estimates on h (KAM-type rigidity).

Built on: Diffeomorphism; Cᵏ topology.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for GeometricTopology, after §3.2.  
Needed by 2 papers (not checked):

- [Danijela Damjanović, Bassam Fayad, Maria Saprykina, *KAM-rigidity for parabolic affine Abelian actions*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01415-7): as Local rigidity of a group action (ℤ^k-actions on 𝕋^d, C^∞ topology on generators; the instance's theorems use tame KAM-rigidity under volume-preserving perturbations)
- [Zhenqi Wang, *Local rigidity of weak or no hyperbolicity algebraic actions*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1058): as C^{∞,ℓ,∞} local rigidity (C^{∞,ℓ,∞} local rigidity of translation actions of A ≅ ℝ^k on G/Γ: C^ℓ-close C^∞ perturbations are C^∞-conjugate up to an automorphism of A)

### Locally free action

A smooth action of a Lie group H on a manifold X is locally free if every stabiliser is discrete, equivalently the infinitesimal action 𝔥→T_xX, Y↦d/dt|₀ exp(tY)·x, is injective at every x. The orbits are then immersed submanifolds of dimension dim H forming a foliation, the orbit foliation.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [FoliationCStarAlgebras §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FoliationCStarAlgebras) (wider).  
Status of the work: defined in FoliationCStarAlgebras §3.1.  
Needed by 2 papers (not checked):

- [Danijela Damianović, Ralf Spatzier, Kurt Vinhage, Disheng Xu, *The Zimmer program for partially hyperbolic actions*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n1): as Locally free action (general)
- [Ralf Spatzier, Kurt Vinhage, *Cartan actions of higher rank abelian groups and their classification*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1033): as Locally free action (ℝ^k × ℤ^ℓ-actions, condition on the ℝ^k directions)

### Lozenge tiling

Also: Lozenge covering.  
A lozenge tiling of a domain made of triangular-lattice faces is a partition of those faces into pairs sharing a full edge, equivalently a perfect matching of the graph of face adjacency. Each pair is a lozenge, and its type is determined by one of the three possible directions of its shared edge; the same definition applies to the whole plane.

Built on: Planar dual graph; Triangular lattice.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same); [DimerModelsAndLozengeTilings §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same).  
Needed by 2 papers (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Lozenge tiling (finite simply connected domains and full-plane tilings in the sheared triangular lattice)
- [Amol Aggarwal, Jiaoyang Huang, *Edge Statistics for Lozenge Tilings of Polygons, II: Airy Line Ensemble*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.16): as Lozenge tiling (finite lattice domains, as perfect matchings of the face-adjacency (dual) graph; tileability of a domain)

### Marked translation surface

Also: marking; marked surface; H_m(r).  
Fix a compact model surface S of genus g with a set Σ of k labelled points. A marking of a translation surface M of the same type is a label-preserving homeomorphism φ: (S,Σ)→(M,Σ_M). Markings (M,φ), (M′,φ′) are equivalent if some translation equivalence h: M→M′ makes h∘φ isotopic to φ′ relative to Σ. A marked translation surface is an equivalence class; forgetting the marking maps H_m(r) onto the stratum H(r).

Built on: Translation surface; Translation equivalence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 2 papers (not checked):

- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Marked translation surface (general, labelled singularities)
- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Marked translation surface (general, labelled singularities)

### Markov process

Also: Markov family; time-homogeneous Markov process; transition function; Markov semigroup.  
A time-homogeneous Markov process on a measurable state space S is a family (P^z)_{z∈S} of probability measures on a path space (e.g. continuous or càdlàg paths) such that z↦P^z(A) is measurable, X₀=z P^z-a.s., and P^z(X_{s+·}∈A | ℱ_s)=P^{X_s}(A) almost surely for all s≥0 and measurable A (Markov property). Its transition kernels P_t(z,·)=P^z(X_t∈·) form a semigroup (Chapman–Kolmogorov).

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [StochasticCalculus §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StochasticCalculus) (narrower); [PositiveSelfSimilarMarkovProcesses §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveSelfSimilarMarkovProcesses) (narrower); [MarkovChainsAndRenewal §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovChainsAndRenewal) (narrower).  
Status of the work: planned for StochasticCalculus, after §6.1.  
Needed by 2 papers (not checked):

- [Ajay Chandra, Ilya Chevyrev, Martin Hairer, Hao Shen, *Stochastic quantisation of Yang–Mills–Higgs in 3D*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01264-2): as Markov process (continuous paths in a non-Hausdorff topological state space with its Borel σ-algebra)
- [Justin Salez, *Cutoff for non-negatively curved diffusions*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01431-7): as Markov process associated with a semigroup (only the marginal laws δ_xP_t from a deterministic start are used)

### Mass inner product

Also: mass scalar product; mass metric; kinetic metric.  
On (ℝ^d)^N with masses m_i>0 the mass inner product is ⟨x,y⟩_M=∑_im_i⟨r_i,s_i⟩, i.e. given by M=diag(m₁I_d,…,m_NI_d), with norm ‖x‖_M; the kinetic energy of a motion is ½‖ẋ‖²_M. The centred configuration space is the M-orthogonal complement of the diagonal translations.

Built on: Configuration space of the N-body problem.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [NBodyProblemAndCentralConfigurations §D.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NBodyProblemAndCentralConfigurations); [NBodyProblemAndCentralConfigurations §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NBodyProblemAndCentralConfigurations); [NBodyProblemAndCentralConfigurations §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NBodyProblemAndCentralConfigurations).  
Status of the work: planned for NBodyProblemAndCentralConfigurations, after §D.2.  
Needed by 2 papers (not checked):

- [Davide Polimeni, Susanna Terracini, *On the existence of minimal expansive solutions to the \(N\)-body problem*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01289-7): as Mass inner product (on the centred configuration space)
- [Richard Moeckel, Richard Montgomery, *No infinite spin for planar total collision*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1044): as Mass inner product (planar, real and Hermitian versions, pulled back to centre-of-mass coordinates)

### Matroid base polytope

Also: Base polytope; Basis polytope; Matroid polytope.  
For a matroid M on a finite set E, P(M) = conv{e_B : B a basis of M} ⊆ ℝ^E, where e_B is the indicator vector of B. Its edges are parallel to vectors e_i − e_j (Gelfand–Goresky–MacPherson–Serganova), and its dimension is |E| minus the number of connected components of M.

Built on: Convex polytope.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MatroidOptimization §4.3 The base polytope](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MatroidOptimization) (wider).  
Status of the work: planned for MatroidOptimization, after §4.3.  
Needed by 2 papers (not checked):

- [Ben Elias, Dane Miyata, Nicholas Proudfoot, Lorenzo Vecchi, *CATEGORICAL VALUATIVE INVARIANTS OF POLYHEDRA AND MATROIDS*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0065): as Base polytope (with its affine dimension d(M))
- [Spencer Backman, Gaku Liu, *A regular unimodular triangulation of the matroid base polytope*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0015): as Matroid base polytope (matroids on [n])

### Matroid subdivision

Also: Matroid decomposition; Matroid polytope subdivision.  
A matroid subdivision of a matroid M on E is a polyhedral subdivision of the base polytope P(M) all of whose cells are base polytopes P(N) of matroids N on E. Equivalently it is a polyhedral subdivision of P(M) in which every edge of every cell is parallel to some e_i − e_j.

Built on: Matroid base polytope; Polyhedral subdivision.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MatroidOptimization, after §4.3.  
Needed by 2 papers (not checked):

- [Ben Elias, Dane Miyata, Nicholas Proudfoot, Lorenzo Vecchi, *CATEGORICAL VALUATIVE INVARIANTS OF POLYHEDRA AND MATROIDS*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0065): as Matroid subdivision (internal cells and dimensions inherited from the polytopes)
- [Matthew Baker, June Huh, Mario Kummer, Oliver Lorscheid, *Lorentzian polynomials and matroids over triangular hyperfields Part 1: Topological aspects*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10043): as Regular polymatroid subdivision (regular subdivisions of the base polytope of an M-convex set induced by an M-convex height function; regular matroid subdivisions for square-free J)

### Maximum degree of a hypergraph

Also: Maximum vertex degree; Δ(H).  
The degree of a vertex v of a hypergraph H is the number of edges containing v, and the maximum degree Δ(H) is the maximum of the vertex degrees (0 for an edgeless hypergraph).

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CombinatorialDiscrepancy §2.2 The Beck–Fiala theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialDiscrepancy).  
Status of the work: planned for CombinatorialDiscrepancy, after Conventions.  
Needed by 2 papers (not checked):

- [Nicholas A. Cook, Amir Dembo, Huy Tuan Pham, *Regularity method and large deviation principles for the Erdős–Rényi hypergraph*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0029): as Maximum vertex degree (uniform hypergraphs with nonempty edge sets)
- [Shai Evra, Tali Kaufman, *Bounded degree cosystolic expanders of every dimension*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1019): as Bounded degree (simplicial complex viewed as the hypergraph of its faces: vertex-link size |X_v| (= number of faces containing v) at most Q, uniformly over a family)

### Measurable eigenfrequency of a flow

Also: Eigenvalue of a flow; Eigenfrequency; Measurable eigenvalue.  
A real number α is an L² eigenfrequency of a probability-preserving flow F if a nonzero complex f∈L² satisfies f∘Fᵗ=e^(2πiαt)f as an L² identity for every t∈ℝ. One common eigenfunction must work for all t; α=0 means an invariant function and is excluded when referring to a nonzero frequency.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §12.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (same); [ClassicalErgodicTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (same).  
Needed by 2 papers (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Eigenvalue of a flow (real billiard and translation flows)
- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Eigenfunction (discrete time: L² eigenfunctions f∘T=e^{2πit}f of a single invertible measure-preserving map, t∈ℝ/ℤ; rational eigenfunctions t∈ℚ/ℤ)

### Measure of maximal entropy

Also: Maximal-entropy measure; m.m.e..  
For a continuous map T of a compact metric space, a measure of maximal entropy is a T-invariant Borel probability μ with h_μ(T)=h_top(T). For a real flow use the entropy of its time-one map and require μ to be invariant under all flow times; existence, ergodicity and uniqueness are additional properties.

Built on: Kolmogorov–Sinai entropy.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalErgodicTheory §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (same).  
Needed by 2 papers (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Measure of maximal entropy (C∞ self-diffeomorphism of a closed surface, with finite topological entropy)
- [Maria Jose Pacifico, Fan Yang, Jiagang Yang, *Equilibrium states for the classical Lorenz attractor and sectional-hyperbolic attractors in higher dimensions*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0067): as Measure of maximal entropy (flow restricted to a compact invariant set Λ; equilibrium state of the zero potential)

### Measure-preserving action

Also: measure-preserving system; commuting measure-preserving system; measure-preserving flow; measurable flow; ℤ^l-system.  
A measure-preserving action of a locally compact second countable group G on a measure space (X,μ) is an action (g,x)↦T_gx that is jointly measurable G×X→X with each T_g preserving μ. For G=ℤ^l this amounts to l commuting invertible measure-preserving maps T₁,…,T_l; for G=ℝ it is a measure-preserving flow (T_t) with T_{t+s}=T_t∘T_s.

Built on: Standard probability space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalErgodicTheory §Actions and flows](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (wider); [ClassicalErgodicTheory §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Needed by 2 papers (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Commuting measure-preserving system (ℤ^l given by an ordered family of commuting invertible maps on a regular probability space)
- [Marlies Gerber, Philipp Kunde, *Non-classifiability of ergodic flows up to time change*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01312-x): as Measure-preserving flow (ℝ-actions: jointly measurable measure-preserving flows, also on σ-finite spaces)

### Mild solution of the stochastic heat equation

Also: Multiplicative stochastic heat equation; Itô solution of the SHE; Fundamental solution of the SHE.  
For space-time white noise ξ on ℝ_+ × ℝ, ν, β > 0 and an initial finite measure z₀, a mild solution of ∂_t z = (ν/2)∂_x² z + β z ξ is a predictable random field z on (0,T] × ℝ with z(t,x) = ∫ p_t(x−y) z₀(dy) + β ∫₀ᵗ∫ p_{t−s}(x−y) z(s,y) ξ(ds,dy) a.s. for each (t,x). Here p is the heat kernel of (ν/2)∂_x² and the integral is Walsh's. With z₀ = δ_{x₀} at time t₀ (narrow wedge) one obtains the point-to-point partition function z(x₀,t₀; x,t).

Built on: Walsh stochastic integral; Gaussian white noise.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap KPZUniversalityClassDictionary ([pull request #6444](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6444), open).  
Needed by 2 papers (not checked):

- [Jeremy Quastel, Alejandro Ramírez, Bálint Virág, *KPZ fluctuations in the planar stochastic heat equation*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0058): as Mild solution of the one-dimensional stochastic heat equation (1+1 dimensions, delta initial data, parameters ν and β, four-parameter field z(x₀,t₀;x,t))
- [Guillaume Barraquand, Ivan Corwin, Zongrui Yang, *Stationary measures for integrable polymers on a strip*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01277-x): as Stochastic heat equation (SHE on [0,L] with Robin boundary parameters μ = u − 1/2, ν = 1/2 − v, Robin heat kernel, positive initial data Z₀)

### Model of a variety

Also: Integral model; Model of a line bundle; Model of a variety over a discrete valuation ring; Model; SNC model; Model metric; Metric induced by a model; Standard metric on O(1).  
For a projective variety X over the fraction field K of a valuation ring or Dedekind domain R, a model of X is a flat projective R-scheme 𝒳 with an isomorphism of its generic fibre with X; a model of a line bundle L (or of L^e for some e ≥ 1) is a line bundle on 𝒳 restricting to L (resp. L^e). Over a number field one uses models over O_K or over the ring of integers away from finitely many places.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [TropicalAndBerkovichArithmetic §6.1 Formal and model metrics](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower); [StableReduction §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (narrower).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §6.1.  
Needed by 2 papers (not checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Model of a variety (flat projective models over valuation rings or over O_K away from finitely many primes, with models of L or L^e); Model metric (models of L^e over valuation rings and the standard metric on O(1))
- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Model of a variety over a discrete valuation ring (models over C[[t]], SNC models, model line bundles and model metrics)

### Moduli space of rational maps

Also: Rational-map moduli space.  
For an integer d ≥ 2, let Rat_d be the open subscheme of projective (2d+1)-space consisting of pairs of degree-d binary forms with nonzero resultant, modulo common scaling. The moduli space M_d is the geometric quotient of Rat_d by PGL₂ acting by conjugation; its geometric points represent degree-d self-maps of the projective line up to change of projective coordinate. One may form this quotient over the integers and then use its base changes.

Built on: Rational map; Möbius transformation; Geometric quotient.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticDynamics §0.28](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (same); [ArithmeticDynamics §0.29](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 2 papers (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Moduli space of rational maps (Degree d ≥ 2; complex moduli and its arithmetic model over Qbar)
- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Moduli space of projective endomorphisms (endomorphisms of P^k of degree d modulo PGL_{k+1}: M_d^k = End_d^k/PGL_{k+1}, affine over Q)

### Multiplier of a periodic orbit

Also: Floquet multiplier; characteristic multiplier; multiplier; Floquet multipliers; Characteristic multipliers; Eigenvalues of the linearized Poincaré map.  
For a periodic point p of least period n of a C¹ map f, the multipliers of its orbit are the eigenvalues, with algebraic multiplicity, of Dfⁿ(p); they do not depend on the chosen orbit point. For a periodic orbit of a C¹ flow they are the eigenvalues of the derivative at p of the Poincaré (first-return) map of a transverse section through p, i.e. of the time-T derivative acting on T_pM/ℝX(p), the trivial multiplier 1 of the flow direction being omitted.

Built on: First return map.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ArithmeticDynamics §2.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Status of the work: planned for PeriodicOrbitsAndThePoincareMap, after §2.2.  
Needed by 2 papers (not checked):

- [Dongchen Li, Dmitry Turaev, *Persistence of heterodimensional cycles*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01255-3): as Multiplier (eigenvalues of the derivative of the return map at a periodic point; transverse return map for flows)
- [Gonzalo Contreras, Marco Mazzucchelli, *Proof of the C2-stability conjecture for geodesic flows of closed surfaces*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0010): as Floquet multipliers of a closed orbit (closed Reeb orbits on a contact 3-manifold)

### Möbius transformation

Also: Fractional linear transformation; Linear fractional transformation.  
Over a field k, a Möbius transformation is the automorphism of P¹_k induced by an invertible matrix [[a,b],[c,d]], acting on homogeneous coordinates by [x:y] ↦ [ax+by:cx+dy]. Matrices differing by a nonzero scalar determine the same transformation, so the group is PGL₂(k); on the affine chart the formula is z ↦ (az+b)/(cz+d), with poles and infinity interpreted projectively.

Built on: Rational map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticDynamics §0.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (same).  
Needed by 2 papers (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Möbius transformation (PGL₂ conjugation of degree-d rational maps)
- [Curtis T. McMullen, *The question mark function, welding, and complex dynamics*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01405-9): as Mobius transformation (the group Mob of Möbius maps preserving the unit circle (disc automorphisms ≅ PSL₂(ℝ)) restricted to S¹); Projective general linear group (the subgroup PGL₂⁺(ℚ) (rational coefficients, ad − bc > 0) acting on ℝ̂)

### Nearest-neighbor ferromagnetic interaction

Also: n.n.f. interaction; ferromagnetic coupling.  
A nearest-neighbor ferromagnetic pair interaction on a graph has symmetric couplings J_xy≥0 on edges, zero couplings on nonedges and no self-interaction, contributing −J_xyσ_xσ_y once per unoriented edge to the Hamiltonian. On ℤᵈ the nearest-neighbor graph has edges ||x−y||₁=1, and the translation-invariant isotropic convention sets all edge couplings equal to one constant J.

Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [ConstructiveFieldTheoryPhi4 §Couplings and the Hamiltonian.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (same).  
Status of the work: defined in ConstructiveFieldTheoryPhi4.  
Needed by 2 papers (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Nearest-neighbor ferromagnetic interaction (ℤ⁴, uniform J>0, no other couplings)
- [Yuansi Chen, Ronen Eldan, *Localization schemes: A framework for proving mixing bounds for Markov chains*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0063): as Ferromagnetic interaction (arbitrary pair couplings J_ij ≥ 0 on [n], i.e. nearest-neighbour on the support graph of J; external field unrestricted)

### Nef numerical class

Also: Nef class.  
A numerical codimension-k class is nef if its pairing with every effective k-dimensional cycle is nonnegative, equivalently with every class in the closed effective cone of such cycles. For divisor b-classes over a projective variety, a Cartier b-class is nef when represented by a nef divisor class on a determining model, and a Weil b-class is nef in the input convention when it lies in the closure of Cartier nef b-classes for modelwise convergence.

Built on: Intersection product; Numerical cycle space; Pseudo-effective numerical cycle class.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §1.5 Relatively nef invertible sheaves and ℝ-Cartier classes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [DynamicalDegreesOfRationalMaps §2.3 Real coefficients](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §1.5.  
Needed by 2 papers (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Nef class (higher numerical classes on smooth models and Cartier/Weil b-divisors)
- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Nef line bundle (nef line bundles (degree ≥ 0 on integral curves), and relative nefness for models over a valuation ring)

### Newtonian N-body problem

Also: Gravitational N-body problem; Planetary N-body problem; Planetary regime.  
For N bodies with positive masses m_j at pairwise distinct positions x_j ∈ ℝ^d (usually d = 3) and gravitational constant 1, the Newtonian N-body problem is the system ẍ_j = Σ_{i≠j} m_i(x_i − x_j)/|x_i − x_j|³. Equivalently it is the Hamiltonian system of H(x,y) = Σ_j |y_j|²/(2m_j) − Σ_{i<j} m_i m_j/|x_i − x_j|, y_j = m_j ẋ_j, on the collision-free phase space. In the planetary regime one mass m₀ (the sun) is fixed and the others are m_j = ρ m̃_j with fixed m̃_j > 0 and ρ → 0⁺.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [NBodyProblemAndCentralConfigurations §D.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NBodyProblemAndCentralConfigurations); [NBodyProblemAndCentralConfigurations §D.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NBodyProblemAndCentralConfigurations) (same).  
Status of the work: planned for NBodyProblemAndCentralConfigurations, after §D.2.  
Needed by 2 papers (not checked):

- [Andrew Clarke, Jacques Fejoz, Marcel Guardia, *Why are inner planets not inclined?*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00151-z): as Newtonian N-body problem (four bodies in ℝ³, Hamiltonian form on the collision-free phase space); Planetary regime (planetary regime: m₀ fixed, m_j = ρm̃_j with ρ → 0⁺, hierarchical semimajor axes chosen independently of small ρ)
- [Richard Moeckel, Richard Montgomery, *No infinite spin for planar total collision*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1044): as Newtonian potential (planar force function U = Σ_{i<j} m_i m_j/|q_i − q_j| > 0 (potential energy −U) on collision-free configurations); Newtonian n-body solution (planar C² solutions m_i q̈_i = ∇_i U up to the first collision, centre-of-mass frame with zero linear momentum)

### Nilmanifold

Also: compact nilmanifold; s-step nilmanifold.  
A nilmanifold is a quotient X=G/Γ of a finite-dimensional real nilpotent Lie group G by a discrete cocompact subgroup Γ; it is s-step if G has nilpotency class at most s. G acts on X by left translations, and with the Haar probability these translations give nilsystems.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for NilmanifoldsAndNilsequences, after §2.6.  
Needed by 2 papers (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Nilmanifold (no connectedness or simple connectedness of G assumed)
- [Ralf Spatzier, Kurt Vinhage, *Cartan actions of higher rank abelian groups and their classification*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1033): as Nilmanifold (compact quotients of simply connected nilpotent Lie groups; nilmanifold structures on fibres via transitive Cʳ actions)

### Numerical equivalence

Also: Numerical equivalence of line bundles.  
A k-cycle on a projective variety is numerically trivial if every degree-k polynomial in Chern-class operators of vector bundles has degree zero when applied to it, and two cycles are numerically equivalent if their difference is trivial. On a smooth projective d-fold this agrees with vanishing of all complementary intersection numbers; dually, expressions in Chern classes are identified when they act with the same degree on every k-cycle.

Built on: Algebraic Chern class; Intersection product.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MotivesAndAlgebraicCycles §0.5 Adequate and numerical relations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower); [SchemeAndStackFoundations §Numerical equivalence.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [AlgebraicModuliForArithmeticGeometryPartII §0.4 Relative numerical triviality and the subgroup Pic^τ(X/S)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §0.5.  
Needed by 2 papers (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Numerical equivalence (smooth cycle pairing and dual Chern-class quotient on normal varieties)
- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Numerical equivalence (K3 surfaces, where the convention agrees with the relevant Néron–Severi quotient)

### O-minimal dimension

Also: Definable dimension; Dimension of a definable set; o-minimal dimension; dim X.  
In an o-minimal structure M, the dimension of a nonempty definable X ⊆ M^n is the largest k such that some coordinate projection of X to M^k has nonempty interior, equivalently the largest dimension of a cell in a cell decomposition of X; dim ∅ = −∞. For a tuple a and parameters A, dim(a/A) is the least dimension of an A-definable set containing a, and a type-definable set has the least dimension of a definable set containing it.

Built on: O-minimal structure; Type-definable set.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ShimuraVarieties §3.4d Definable dimension](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Status of the work: planned for ShimuraVarieties, after §3.4d.  
Needed by 2 papers (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as O-minimal dimension (definable sets, tuples over A and type-definable sets)
- [Gal Binyamini, Dmitry Novikov, Benny Zak, *Wilkie’s conjecture for Pfaffian structures*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.5): as O-minimal dimension (definable subsets of ℝⁿ)

### Occupation measure

Also: time-average measure; empirical measure of a trajectory.  
For a measurable curve c:[0,∞)→X and T>0, the occupation measure μ_T is the pushforward of the normalized Lebesgue measure T⁻¹Leb|_[0,T] under c, so ∫f dμ_T=T⁻¹∫₀ᵀ f(c(t))dt; for a discrete orbit one uses N⁻¹Σ_(n<N)δ_(Tⁿx).

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Equidistribution §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Equidistribution); [ClassicalErgodicTheory §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory); [DimensionOfBrownianPaths §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimensionOfBrownianPaths).  
Status of the work: being added to ClassicalErgodicTheory (§3.4a) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Michael Bersudsky, Nimish A. Shah, Hao Xing, *Equidistribution of polynomially bounded o-minimal curves in homogeneous spaces*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0033): as Occupation measure (curves t↦φ(t)x in G/Γ)
- [Wen Huang, Oliver Jenkinson, Leiye Xu, Yiwei Zhang, *Typical periodic optimization for dynamical systems: symbolic dynamics*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01411-x): as Periodic measure (orbit of a periodic point of least period n averaged over N=n, the invariant periodic-orbit measure; Per(X,T) the set of these)

### Orbit foliation of a locally free action

Also: Orbit foliation; Foliation by orbits; Orbit distribution of a locally free action; orbit distribution; distribution tangent to the orbits; orbit direction; orbit foliation.  
For a locally free Cʳ action of ℝ^k (or of a connected Lie group) on a manifold, the orbits are injectively immersed k-dimensional submanifolds that form a foliation with the regularity of the action, whose tangent bundle is spanned at each point by the infinitesimal generators of a basis of the Lie algebra. For actions of ℝ^k × ℤ^ℓ the orbit foliation is that of the ℝ^k-subaction; the ℤ^ℓ-directions do not contribute leaves.

Built on: Locally free action; Foliation; Infinitesimal action of a Lie algebra.  
Tau Ceti roadmaps: two readers disagree on whether the roadmaps cover it (four readings). Places: [LieGroupoidsPoisson §G2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieGroupoidsPoisson) (narrower); [FoliationCStarAlgebras §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FoliationCStarAlgebras) (narrower); [FoliationCStarAlgebras §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FoliationCStarAlgebras) (narrower).  
Needed by 2 papers (not checked):

- [Ralf Spatzier, Kurt Vinhage, *Cartan actions of higher rank abelian groups and their classification*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1033): as Orbit foliation (ℝ^k-orbits of a locally free ℝ^k × ℤ^ℓ action)
- [Danijela Damianović, Ralf Spatzier, Kurt Vinhage, Disheng Xu, *The Zimmer program for partially hyperbolic actions*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n1): as Orbit distribution (tangent spaces to ℝᵏ-orbits and to C_G(A)-orbits, used as centre distribution)

### Order-theoretic tree

Also: Tree.  
An order-theoretic tree is a set with a strict partial order such that the predecessors of each element are linearly well-ordered by that order. Its height levels are given by the order types of predecessor sets; the finite-level version requires every predecessor set to be finite, and a rooted tree has exactly one minimal element.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [CountableStructureSpacesPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableStructureSpacesPartII) (narrower); [CountableStructureSpacesPartII §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableStructureSpacesPartII) (narrower).  
Status of the work: planned for CountableStructureSpacesPartII, after §3.5.  
Needed by 2 papers (not checked):

- [Gianluca Paolini, Saharon Shelah, *Torsion-free abelian groups are Borel complete*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.4): as Tree (countable finite-level trees on ω, possibly with multiple roots)
- [J. P. Aguilera, *The metamathematics of separated determinacy*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01322-3): as Tree on N (trees on ℕ: subsets of ℕ^{<ω} closed under initial segments, ordered by extension, with body [T] of infinite branches)

### Parallel transport

Also: Parallel translation; Parallel vector field along a curve; Parallel field along a curve; Parallel vector field.  
Given a connection ∇ on a vector bundle, for instance the Levi-Civita connection on TM, and a piecewise C¹ curve γ: [a, b] → M, parallel transport sends w in the fibre over γ(a) to V(b), where V is the unique section along γ with ∇_{γ̇}V = 0 and V(a) = w. It is a linear isomorphism, an isometry for metric connections, and for the Levi-Civita connection of an oriented manifold it preserves orientation.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothBundlesConnections §B5.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (wider); [SemiRiemannianFoundations §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (wider).  
Needed by 2 papers (not checked):

- [Mihajlo Cekić, Thibault Lefeuvre, Andrei Moroianu, Uwe Semmelmann, *On the ergodicity of the frame flow on even-dimensional manifolds*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01297-7): as Parallel transport (Levi-Civita connection along geodesics)
- [Stephan Stadler, *CAT(0) spaces of higher rank II*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01230-4): as Parallel vector field (Levi-Civita connection along geodesics (parallel Jacobi fields))

### Part-preserving subgraph containment

Also: Sided graph copy; Ordered bipartite containment; Bipartite containment respecting sides.  
For bipartite graphs with distinguished ordered bipartitions (left part, right part), H = (A′, B′, E′) is contained part-preservingly in G = (A, B, E) if there is an injective edge-preserving map sending A′ into A and B′ into B. Thus G contains a sided K_{s,t} when some s left vertices are all joined to some t right vertices, equivalently when its biadjacency matrix has an s × t all-ones submatrix.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for Regularity, after §0.3.  
Needed by 2 papers (not checked):

- [Boris Bukh, *Extremal graphs without exponentially small bicliques*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0043): as Part-preserving subgraph containment (forbidden sided K_{s,t})
- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Complete bipartite subgraph exclusion (forbidden sided K_{d,ν} in a binary relation E ⊆ X×Y read as a bipartite graph with left side X and right side Y (sides possibly infinite); the reversed orientation is a different hypothesis)

### Partially hyperbolic diffeomorphism

Also: pointwise partially hyperbolic diffeomorphism; E^c-partially hyperbolic diffeomorphism.  
A C¹ diffeomorphism f of a compact manifold X is (pointwise) partially hyperbolic if it has a continuous Df-invariant splitting TX=Eˢ⊕Eᶜ⊕Eᵘ, a Riemannian metric, and continuous functions ν,ν̂<1 and γ,γ̂ with ν<γ<γ̂⁻¹<ν̂⁻¹ such that for unit vectors at x: ‖Df vˢ‖<ν(x)<γ(x)<‖Df vᶜ‖<γ̂(x)⁻¹<ν̂(x)⁻¹<‖Df vᵘ‖. The absolute variant uses constants instead of functions.

Built on: Tangent distribution; Diffeomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: being added to HyperbolicDynamicsAndThermodynamicFormalism (§7.12) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Danijela Damianović, Ralf Spatzier, Kurt Vinhage, Disheng Xu, *The Zimmer program for partially hyperbolic actions*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n1): as Partially hyperbolic diffeomorphism (pointwise version, Eᶜ prescribed in advance, Eˢ and Eᵘ both nonzero)
- [Dongchen Li, Dmitry Turaev, *Persistence of heterodimensional cycles*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01255-3): as Partial hyperbolicity (centre-stable (or, reversing time, centre-unstable) partial hyperbolicity E^ss⊕E^cs⊕E^u over a hyperbolic set, domination after N iterates with a constant η<1)

### Percolation cluster

Also: open cluster; cluster of o; C_o; infinite cluster; Open cluster; Cluster of a vertex; Infinite open cluster; Event v ↔ ∞.  
Given a percolation configuration ω on a graph G, its clusters are the connected components of the spanning subgraph of open edges; C(o) is the cluster of the vertex o and |C(o)|∈ℕ∪{∞} its number of vertices. An open path is a path all of whose edges are open, and o is connected to infinity when C(o) is infinite.

Built on: Bernoulli bond percolation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [BernoulliPercolation §Clusters.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BernoulliPercolation) (narrower).  
Status of the work: planned for BernoulliPercolation, after §1.4.  
Needed by 2 papers (not checked):

- [Daniel Contreras, Sébastien Martineau, Vincent Tassion, *Supercritical percolation on graphs of polynomial growth*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0032): as Percolation cluster (clusters of Bernoulli bond percolation; finite or infinite cluster of a root o)
- [Philip Easo, Franco Severo, Vincent Tassion, *Counting minimal cutsets and $p_c<1$*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10011): as Infinite open cluster (infinite clusters in locally finite graphs, defined through infinite open self-avoiding paths)

### Periodic billiard orbit

Also: periodic billiard trajectory; closed billiard trajectory; length of a periodic billiard orbit; Periodic billiard trajectory.  
A periodic billiard orbit of period q≥1 is a phase point (x₀,φ₀) of the billiard map T with T^q(x₀,φ₀)=(x₀,φ₀), recorded by its cyclic sequence of collision points x₀,…,x_{q−1}∈∂Ω and the straight segments joining consecutive points. Its length is ∑_j|x_{j+1}−x_j|, indices mod q. q need not be the least period, so iterates of a primitive orbit count with multiplied lengths; the orbit also has a rotation (winding) number p/q.

Built on: Billiard map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (same); [MathematicalBilliards §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (same); [MathematicalBilliards §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [CotangentLagrangian §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/CotangentLagrangian) (narrower).  
Needed by 2 papers (not checked):

- [Illya Koval, *Local strong Birkhoff conjecture and local spectral uniqueness of almost every ellipse*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01397-y): as Periodic billiard orbit (positive period, repetitions retained)
- [Hamid Hezari, Steve Zelditch, *One can hear the shape of ellipses of small eccentricity*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.4): as Periodic billiard trajectory (planar q-reflection trajectories with marked winding p)

### Periodic orbit in a homogeneous space

Also: periodic homogeneous orbit; closed orbit of finite volume; periodic orbit.  
Let Γ be a lattice in a Lie group G and L a closed subgroup. For x=gΓ∈G/Γ, the orbit Lx is periodic if it is closed and carries an L-invariant Borel probability; for a closed orbit this means that L∩gΓg⁻¹ is a lattice in L, and the invariant probability is then unique.

Built on: Lattice in a locally compact group; Homogeneous space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GeometryOfNumbersAndQuadraticArithmetic §Linearization of singular homogeneous orbits.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Status of the work: planned for GeometryOfNumbersAndQuadraticArithmetic, after §4.2.  
Needed by 2 papers (not checked):

- [Michael Bersudsky, Nimish A. Shah, Hao Xing, *Equidistribution of polynomially bounded o-minimal curves in homogeneous spaces*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0033): as Periodic homogeneous orbit (orbits of closed subgroups L on G/Γ)
- [Elon Lindenstrauss, Amir Mohammadi, Zhiren Wang, *Effective equidistribution for some one parameter unipotent flows*, Annals of Mathematics 204 (2026), no. 2](https://doi.org/10.4007/annals.2026.204.2.4): as Periodic orbit (H≅SL₂(ℝ) in G=SL₂(ℂ) or SL₂(ℝ)×SL₂(ℝ))

### Periodic set

Also: fully periodic set; full-rank periodic set; Periodic point set; Discrete periodic set; Crystallographic point set; Fully periodic set.  
A subset A of an abelian group G is (fully) periodic if A+H=A for some finite-index subgroup H, equivalently A is a finite union of cosets of such an H. In ℝᵈ a set is periodic if it is a finite union of cosets of one full-rank lattice. Weakly periodic sets are invariant only under some nonzero, possibly infinite-index, subgroup.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 2 papers (not checked):

- [Rachel Greenfeld, Terence Tao, *A counterexample to the periodic tiling conjecture*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.5): as Periodic set (discrete abelian groups and translation sets in ℝᵈ)
- [Lior Alon, Mario Kummer, Pavel Kurasov, Cynthia Vinzant, *Higher dimensional Fourier quasicrystals from Lee–Yang varieties*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01307-8): as Periodic point set (general)

### Planar dual graph

Also: Face-adjacency graph.  
The planar dual of an embedded planar graph has one vertex for each face and an edge across every primal edge joining its incident faces, allowing loops and multiple edges when necessary. For a triangular-face domain, the interior face-adjacency graph is the dual with the exterior-face vertex and its incident edges removed, so its vertices are exactly the allowed triangles.

Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings). Places: [PlanarMaps §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PlanarMaps) (wider); [DimerModelsAndLozengeTilings §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower); [DimerModelsAndLozengeTilings §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower).  
Status of the work: defined in PlanarMaps §1.4.  
Needed by 2 papers (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Planar dual graph (bounded triangular-face adjacency graph with exterior face omitted)
- [Philip Engel, Peter Smillie, Jan Goedgebeur, *Exact enumeration of fullerenes*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0037): as Dual map (dual of a map on S² taken as a map (with its embedding); the dual of a triangulation is trivalent)

### Poincaré constant

Also: spectral-gap inverse; C_P.  
For a probability μ on ℝⁿ, the Poincaré constant C_P(μ) is the least C≥0 with Var_μ(g)≤C∫|∇g|²dμ for all smooth (or locally Lipschitz) g of finite energy. When finite, 1/C_P is the spectral gap of the associated weighted Laplacian. The standard Gaussian has C_P=1.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MarkovDiffusionOperators §Layer 7: Poincaré inequalities and spectral gap under curvature](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovDiffusionOperators).  
Status of the work: planned for MarkovDiffusionOperators, after Layer 7.  
Needed by 2 papers (not checked):

- [Yin Tat Lee, Santosh S. Vempala, *Eldan’s stochastic localization and the KLS conjecture: Isoperimetry, concentration and mixing*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.2): as Poincaré constant (log-concave measures; not the square-root convention)
- [Pablo Linares, Felix Otto, Markus Tempelmayr, Pavlos Tsatsoulis, *A diagram-free approach to the stochastic estimates in regularity structures*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01275-z): as Spectral gap inequality (infinite-dimensional: a noise law on tempered distributions on ℝ², cylindrical functionals, gradient measured in the dual anisotropic Sobolev norm H*, constant 1)

### Polygonal domain

Also: Polygonal table; Billiard table.  
A planar polygonal domain is a bounded region with nonempty interior whose boundary is a finite collection of disjoint simple closed polygonal curves, with its closure included when using the closed-domain convention. A simple polygonal domain has one boundary component and can be represented by cyclically ordered vertices whose nonadjacent sides do not intersect.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (same).  
Needed by 2 papers (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Polygonal domain (closed simple n-vertex table, n≥3, not assumed convex)
- [Amol Aggarwal, Jiaoyang Huang, *Edge Statistics for Lozenge Tilings of Polygons, II: Airy Line Ensemble*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.16): as Simple polygon (simple (one boundary component, simply connected) polygon, compact or open)

### Postcritical set

Also: P_f; postcritical set of a rational map.  
For a rational map f of the Riemann sphere, or more generally a branched self-covering of a surface, the postcritical set P_f is the closure of ⋃_{n≥1}fⁿ(C_f), where C_f is the set of critical points; equivalently the closure of the forward orbits of the critical values. f is postcritically finite exactly when P_f is finite.

Built on: Rational map; Ramification point; Postcritically finite map.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ArithmeticDynamics §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Status of the work: planned for ArithmeticDynamics, after §6.5.  
Needed by 2 papers (not checked):

- [Nicolás Matte Bon, Volodymyr Nekrashevych, Tianyi Zheng, *Liouville property for groups and conformal dimension*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01360-x): as Postcritical set (rational maps of ℂP¹)
- [Dzmitry Dudko, Mikhail Lyubich, *MLC at Feigenbaum points*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.2): as Postcritical set (quadratic maps; for superattracting centres the finite critical orbit)

### Postcritically finite map

Also: PCF map.  
A nonconstant self-map of a smooth projective curve over an algebraically closed field is postcritically finite if the union of the forward orbits of its ramification points is finite. For a degree-at-least-two rational map in characteristic zero, this says that every critical point is preperiodic, including critical points at poles and at infinity.

Built on: Rational map; Ramification point.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ArithmeticDynamics §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Status of the work: planned for ArithmeticDynamics, after §6.5.  
Needed by 2 papers (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Postcritically finite map (Rational self-maps of P¹_C of degree d ≥ 2; their conjugacy classes form PCF_d)
- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Postcritically finite map (endomorphisms of P^k: the union of the images f^n(Crit f), n ≥ 1, is algebraic)

### Probabilistic polynomial-time algorithm

Also: randomised polynomial-time algorithm; PPT algorithm; probabilistic Turing machine; success probability; Randomized polynomial-time algorithm; Randomized polynomial-time oracle algorithm.  
A probabilistic Turing machine is a Turing machine that may also read independent uniform random bits. It runs in polynomial time if some polynomial p bounds its running time by p(|x|) on every input x and every outcome of the random bits. For a search or decision problem, its success probability on a valid input x is the probability over its random bits, and over any oracle randomness, that the output is correct; it succeeds with probability Ω(1) if this is bounded below by a positive constant uniformly in x.

Built on: Complexity class P.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: computational complexity: probabilistic, oracle and quantum computation, counting complexity and approximate counting, and locally testable codes.  
Needed by 2 papers (not checked):

- [Cédric Pilatte, *Unconditional correctness of recent quantum algorithms for factoring and computing discrete logarithms*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10023): as Randomised polynomial-time algorithm (general); Success probability of a randomised algorithm (success probability over random bits and quantum measurement outcomes, Θ(1) meaning bounded below by a constant)
- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Randomized polynomial-time oracle algorithm (oracle algorithms polynomial in n, r, 1/ε and log(1/δ))

### Pseudo-orbit

Also: ε-chain; ε-pseudo-orbit.  
For ε > 0 and a map f of a metric space, an ε-pseudo-orbit is a finite or infinite sequence (x_i) with d(f(x_i), x_{i+1}) < ε for every i. An ε-chain from x to y is a finite ε-pseudo-orbit x = x₀, …, x_N = y of length N ≥ 1.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HyperbolicDynamicsAndThermodynamicFormalism §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower).  
Status of the work: planned for HyperbolicDynamicsAndThermodynamicFormalism, after §6.2.  
Needed by 2 papers (not checked):

- [Sylvain Crovisier, Enrique Pujals, Charles Tresser, *Mildly dissipative diffeomorphisms of the disk with zero entropy*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a1): as Pseudo-orbit (ε-chains in the closed disk or in a compact invariant subset)
- [Christian Bonatti, Katsutoshi Shinohara, *Aperiodic chain recurrence classes of \(C^{1}\)-generic diffeomorphisms*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01290-0): as Pseudo-orbit (diffeomorphisms of closed manifolds; finite or infinite ε-pseudo-orbits)

### Pure mapping class group

Also: Mod(S,Σ); PMod(S,Σ).  
For a compact oriented surface S and finite Σ⊆S, the pure mapping class group is the group of isotopy classes, relative to Σ, of orientation-preserving homeomorphisms of S fixing each point of Σ. The full mapping class group allows permutations of Σ.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MappingClassGroupsAndCanonicalRepresentations §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (wider); [MappingClassGroupsAndCanonicalRepresentations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (same).  
Needed by 2 papers (not checked):

- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Pure mapping class group (acting on markings by precomposition, properly discontinuously and affinely)
- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Mapping class group (pure, orientation-preserving homeomorphisms of (S,Σ) fixing each labelled point, modulo isotopy rel Σ)
