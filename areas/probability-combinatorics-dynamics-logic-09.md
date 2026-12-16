# Probability, combinatorics, dynamics & logic: definitions 801 to 900 of 1232

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Meromorphic differential

Also: abelian differential; meromorphic 1-form; holomorphic differential.  
A meromorphic differential on a Riemann surface is a meromorphic section of the holomorphic cotangent bundle: locally f(z)dz with f meromorphic, coefficients transforming by f₁(z₁)=f₂(z₂)·dz₂/dz₁ on overlaps. Its order at a point is the order of f there; holomorphic differentials (of the first kind) have no poles.

Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [ModularForms §10B Compact-Riemann-surface cohomology](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularForms); [PrincipalPartsOfVectorValuedModularForms §3.1 Dual weight and finite constant-term pairing](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrincipalPartsOfVectorValuedModularForms).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Meromorphic differential (compact Riemann surfaces)

### Metropolis filter

Also: Metropolis chain; Metropolis–Hastings acceptance.  
Given a proposal kernel q(x,dy) symmetric with respect to the reference measure and a target density p, the Metropolis chain moves from x to a proposed y with probability min(1,p(y)/p(x)) and otherwise stays at x, so rejection gives an atom at x. It is reversible with respect to p. The Metropolis–Hastings variant handles nonsymmetric q with acceptance min(1,p(y)q(y,x)/(p(x)q(x,y))).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LangevinAndHamiltonianMonteCarlo §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LangevinAndHamiltonianMonteCarlo) (wider); [LangevinAndHamiltonianMonteCarlo §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LangevinAndHamiltonianMonteCarlo) (wider); [MathematicalStatisticsFoundations §9.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalStatisticsFoundations) (narrower); [SimulatedAnnealing §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SimulatedAnnealing) (narrower).  
Needed by 1 paper (not checked):

- [Yin Tat Lee, Santosh S. Vempala, *Eldan’s stochastic localization and the KLS conjecture: Isoperimetry, concentration and mixing*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.2): as Metropolis filter (symmetric proposals on ℝⁿ)

### Minimal parabolic subgroup

Also: Langlands decomposition P=MAN; Iwasawa data K, A, M, N; M=Z_K(A); opposite horospherical subgroups N^±.  
For a connected real semisimple Lie group G with finite centre, Cartan decomposition 𝔤=𝔨⊕𝔭, maximal split abelian 𝔞⊆𝔭 and a positive Weyl chamber, let K be the maximal compact subgroup with Lie algebra 𝔨, A=exp 𝔞, M=Z_K(A), and N (resp. N⁻) the connected subgroup whose Lie algebra is the sum of the positive (resp. negative) restricted root spaces. P=MAN is a minimal parabolic subgroup, P⁻=MAN⁻ its opposite, G=KAN (Iwasawa), and G/P≅K/M is the Furstenberg boundary; in real rank one, with A={g_t}, N and N⁻ are the horospherical subgroups of g_1 and G/P is the boundary at infinity of the symmetric space.

Built on: Semisimple Lie group; Cartan decomposition; Maximal split abelian subalgebra; Restricted root system; Weyl chamber; Horospherical subgroup; Rank one symmetric space of noncompact type.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LieGroupsPartII §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieGroupsPartII) (wider); [RealSemisimpleLieGroups §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same); [AutomorphicFormsOnReductiveGroups §2.3a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower); [LieGroupsPartII §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieGroupsPartII) (wider).  
Needed by 1 paper (not checked):

- [Osama Khalil, *Exponential mixing via additive combinatorics*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1076): as Isometry group of hyperbolic space and its subgroups K, A, M, N^+, N^- (real rank one: G=Isom°(H^d_K), K stabiliser of a base point, A inducing the geodesic flow, P^±=N^±AM)

### Minkowski question mark function

Also: ?(x); Minkowski's function; Question mark map; Denjoy–Minkowski function.  
The question mark function is the increasing homeomorphism ? of ℝ with ?(n) = n for n ∈ ℤ and ?((p+r)/(q+s)) = (?(p/q) + ?(r/s))/2 whenever p/q, r/s are Farey neighbours (q, s > 0); on [0,1], ?([0; a₁, a₂, …]) = 2 Σ_{k≥1} (−1)^{k+1} 2^{−(a₁+⋯+a_k)}. It commutes with x ↦ x + 1, maps ℚ onto ℤ[1/2] and Farey intervals onto dyadic intervals, and descends to a homeomorphism of ℝ/ℤ.

Built on: Farey interval; Dyadic interval; Orientation-preserving circle homeomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CircleHomeomorphismsAndDenjoy, after Conventions.  
Needed by 1 paper (not checked):

- [Curtis T. McMullen, *The question mark function, welding, and complex dynamics*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01405-9): as Minkowski question mark function (as a circle homeomorphism of ℝ/ℤ)

### Mixed p-spin Hamiltonian

Also: Mixed p-spin model; Spherical mixed p-spin model; Ising mixed p-spin model; Mixed p-spin Gaussian field.  
Given a mixture ξ(t) = Σ γ_p² t^p, the mixed p-spin Hamiltonian is the centered Gaussian process H_N(σ) = Σ_{p≥1} γ_p N^{−(p−1)/2} Σ_{i₁,…,i_p=1}^{N} J^{(p)}_{i₁…i_p} σ_{i₁}⋯σ_{i_p}, with i.i.d. standard Gaussian J over all ordered multi-indices. Its covariance is E H_N(σ)H_N(τ) = N ξ(R(σ,τ)). In the spherical model σ ranges over the sphere of radius √N in ℝ^N, in the Ising model over {−1,1}^N.

Built on: Mixture of a mixed p-spin model; Overlap.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: statistical mechanics of disordered systems: quenched free energies, spin glasses and directed polymers.  
Needed by 1 paper (not checked):

- [Eliran Subag, *Free energy landscapes in spherical spin glasses*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0033): as Spherical mixed p-spin Hamiltonian (spherical, defined on the ball of radius √N)

### Mixed tensor representation of the unitary group

Also: Mixed tensor power representation; Rational tensor representation; Ū^{⊗q₋} ⊗ U^{⊗q₊}.  
For integers q₊, q₋ ≥ 0, the mixed tensor representation of U_n is the unitary representation on (ℂⁿ)^{⊗(q₋+q₊)} given by U ↦ Ū^{⊗q₋} ⊗ U^{⊗q₊}, where Ū is the entrywise complex conjugate, i.e. the contragredient of the defining representation. For GL_n(ℂ) one uses (U^{−1})ᵀ in place of Ū; the commutant is described by the walled Brauer algebra.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchurWeyl §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SchurWeyl); [AutomorphicBundles §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicBundles).  
Status of the work: defined in SchurWeyl §10.1.  
Needed by 1 paper (not checked):

- [Charles Bordenave, Benoît Collins, *Strong asymptotic freeness for independent uniform variables on compact groups associated to nontrivial representations*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01259-z): as Mixed tensor power representation of the unitary group (U_n acting on (ℂⁿ)^{⊗(q₋+q₊)})

### Mixed volume

Also: Minkowski mixed volume; V(K₁,…,K_n).  
For convex bodies K₁,…,K_m in ℝⁿ and t_i≥0, Vol_n(t₁K₁+⋯+t_mK_m) is a homogeneous polynomial of degree n (Minkowski), written Σ V(K_(i₁),…,K_(i_n))t_(i₁)⋯t_(i_n) with coefficients symmetric in the indices; these coefficients are the mixed volumes. Equivalently V(K₁,…,K_n) is 1/n! times the coefficient of t₁⋯t_n in Vol_n(Σt_iK_i), so V(K,…,K)=Vol_n(K).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [BernsteinKushnirenkoRootCounts §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BernsteinKushnirenkoRootCounts).  
Status of the work: defined in BernsteinKushnirenkoRootCounts (Conventions).  
Needed by 1 paper (not checked):

- [Swee Hong Chan, Igor Pak, *Equality cases of the Alexandrov–Fenchel inequality are not in the polynomial hierarchy*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.20): as Mixed volume (convex polytopes given by inequalities)

### Mixing of all orders

Also: multiple mixing; mixing of order k; k-fold mixing.  
A probability-preserving action of a locally compact second countable group G on (X,μ) is mixing of order k≥2 if for all bounded measurable f₁,…,f_k, ∫∏_i f_i(g_i^{(n)}·x)dμ(x)→∏_i∫f_i dμ for every choice of sequences with (g_i^{(n)})⁻¹g_j^{(n)}→∞ (leaving every compact set) for all i≠j. It is mixing of all orders if this holds for every k. For ℤ- or ℝ-actions this asks that pairwise time differences tend to infinity in absolute value; order 2 is ordinary (strong) mixing.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalErgodicTheory §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (same).  
Needed by 1 paper (not checked):

- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Mixing of all orders (real flow (real Rel time parameter); one of the g_i may be fixed to the identity)

### Mixture of a mixed p-spin model

Also: Mixture function; Covariance mixture; ξ(t).  
A mixture is a power series ξ(t) = Σ_{p≥1} γ_p² t^p with γ_p ≥ 0 and Σ_p γ_p²(1+ε)^p < ∞ for some ε > 0, so that ξ is analytic on a neighbourhood of [−1,1]. It is the covariance function of the mixed p-spin Hamiltonian: E H_N(σ)H_N(τ) = N ξ(R(σ,τ)).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: statistical mechanics of disordered systems: quenched free energies, spin glasses and directed polymers.  
Needed by 1 paper (not checked):

- [Eliran Subag, *Free energy landscapes in spherical spin glasses*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0033): as Mixture function (exponentially decaying γ_p, odd powers and a 1-spin term allowed)

### Model-theoretic algebraic closure

Also: acl; Algebraic closure (model theory).  
For a subset A of a structure M (in practice of a monster model, possibly in M^eq), acl(A) is the set of elements b such that b ∈ φ(M) for some formula φ(x) with parameters from A that has only finitely many realizations. It is a closure operator, and in a field it contains, but in general differs from, the field-theoretic algebraic closure of the generated subfield.

Built on: Imaginary expansion.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PadicallyClosedFields §Layer 4: quantifier elimination](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicallyClosedFields).  
Status of the work: planned for SaturationAndQuantifierElimination, after §0.2.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Algebraic closure (in home and imaginary sorts)

### Model-theoretic connected component

Also: G⁰; Connected type-definable group; Connected component of a stable group.  
For a group G type-definable over A in a monster model, G⁰_A is the intersection of all relatively A-definable subgroups of finite index, and G⁰⁰_A is the smallest subgroup type-definable over A of bounded index. In a stable theory these coincide and do not depend on A, giving G⁰. G is connected if G = G⁰, equivalently it has no proper relatively definable subgroup of finite index, equivalently (stable case) no proper type-definable subgroup of bounded index.

Built on: Type-definable group; Stable theory; Saturated structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: stable theories, forking, Morley rank, strongly minimal sets and stable groups.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Connected type-definable group (stable type-definable groups; bounded means smaller than the monster saturation)

### Modified logarithmic Sobolev constant

Also: MLSI constant; Modified log-Sobolev inequality; Entropy contraction coefficient.  
For a Markov kernel P reversible with respect to ν, the modified log-Sobolev constant is the largest ρ ≥ 0 with ρ·Ent_ν(f) ≤ E_P(f, log f) for all positive f, the continuous-time convention that gives entropy decay e^{−ρt} for the semigroup e^{t(P−I)}. The discrete-time variant is the entropy-contraction constant ρ = 1 − sup Ent_ν(Pf)/Ent_ν(f) over nonnegative f with 0 < Ent_ν(f) < ∞, so that Ent_ν(Pf) ≤ (1 − ρ)Ent_ν(f).

Built on: Entropy of a function with respect to a measure; Dirichlet form of a Markov kernel.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LogSobolevForMarkovChains, after §1.2.  
Needed by 1 paper (not checked):

- [Yuansi Chen, Ronen Eldan, *Localization schemes: A framework for proving mixing bounds for Markov chains*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0063): as Modified logarithmic Sobolev constant (discrete-time entropy-contraction convention ρ_LS(P))

### Modified Macdonald polynomial

Also: H̃_μ(X; q, t); Transformed Macdonald polynomial; Garsia–Haiman modified Macdonald polynomial.  
For a partition μ of n, the modified Macdonald polynomial H̃_μ(X; q, t) is the unique element of Λ_{ℚ(q,t)} such that H̃_μ[X(1 − q); q, t] lies in the span of the s_λ with λ ≥ μ, H̃_μ[X(1 − t); q, t] lies in the span of the s_λ with λ ≥ μ′ (dominance order, μ′ conjugate), and ⟨H̃_μ, s_(n)⟩ = 1. The H̃_μ form a basis of Λ_{ℚ(q,t)}; they are a plethystic renormalization of Macdonald's integral forms J_μ (Garsia–Haiman).

Built on: Ring of symmetric functions; Schur function; Plethystic substitution; Hall inner product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [MacdonaldParkingFunctions §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MacdonaldParkingFunctions) (same).  
Status of the work: defined in MacdonaldParkingFunctions (Conventions).  
Needed by 1 paper (not checked):

- [J. Blasiak, M. Haiman, J. Morse, A. Pun, G. Seelinger, *Dens, nests and the Loehr-Warrington conjecture*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1057): as Modified Macdonald polynomial (characterization by triangularity and normalization)

### Moduli space of polynomial endomorphisms

Also: P_d^k; Moduli space of polynomial maps.  
For k ≥ 1 and d ≥ 2, P_d^k is the quotient of the space Poly_d^k of regular polynomial endomorphisms of A^k of degree d by conjugation by the affine group GL_k ⋉ A^k, taken as a geometric quotient that is an affine variety over ℚ; its complex points correspond to affine conjugacy classes of such maps. For k = 1 it is the moduli space of degree-d polynomials.

Built on: Regular polynomial endomorphism; Space of endomorphisms of projective space; Geometric quotient.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ArithmeticDynamics, after §0.29.  
Needed by 1 paper (not checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Moduli space of polynomial endomorphisms (regular polynomial endomorphisms of A^k under affine conjugacy; k = 2 in the main theorem)

### Modulus of a quadratic-like map

Also: Modulus of a quadratic-like germ; mod(f).  
The modulus of a polynomial-like map f: U → V is mod(f) = mod(V ∖ cl U), the conformal modulus of its fundamental annulus. The modulus of a quadratic-like germ is the supremum of mod(f) over its representatives; a lower bound on it measures the room the map has around its filled Julia set.

Built on: Modulus of an annulus; Quadratic-like germ; Polynomial-like map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: renormalization of interval maps, quadratic-like maps and dissipative disc maps.  
Needed by 1 paper (not checked):

- [Dzmitry Dudko, Mikhail Lyubich, *MLC at Feigenbaum points*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.2): as Modulus of a quadratic-like germ (germ version: supremum over representatives)

### Modulus of an annulus

Also: Conformal modulus; Modulus of a doubly connected domain.  
Every doubly connected domain A in ℂ (or in a Riemann surface) is conformally equivalent to a round annulus {r < |z| < R} with 0 ≤ r < R ≤ ∞, and its conformal modulus is mod(A) = (1/2π) log(R/r), independent of the choice of uniformization; it equals +∞ when A is a punctured disc or the punctured plane.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ComplexCurveModuli §6.1 Annuli, collars and Deligne–Mumford convergence](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexCurveModuli) (narrower).  
Status of the work: planned for ComplexCurveModuli, after §6.1.  
Needed by 1 paper (not checked):

- [Dzmitry Dudko, Mikhail Lyubich, *MLC at Feigenbaum points*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.2): as Conformal modulus (doubly connected planar domains, extended value for punctured discs)

### Moment of inertia of a configuration

Also: Moment of inertia; Polar moment of inertia; I(q).  
For n bodies with masses m_i and positions q_i, the moment of inertia about the origin is I(q) = Σ_i m_i |q_i|² = ‖q‖²_m; taken about the centre of mass it measures the size of the configuration, with size coordinate r = √I. Some texts include a factor ½.

Built on: Mass inner product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [NBodyProblemAndCentralConfigurations §D.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NBodyProblemAndCentralConfigurations) (same); [NBodyProblemAndCentralConfigurations §Moment of inertia](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NBodyProblemAndCentralConfigurations) (same).  
Status of the work: defined in NBodyProblemAndCentralConfigurations §D.2.  
Needed by 1 paper (not checked):

- [Richard Moeckel, Richard Montgomery, *No infinite spin for planar total collision*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1044): as Moment of inertia (about the centre-of-mass origin, no factor ½)

### Moment polytope

Also: momentum polytope; weight polytope of a T-variety; P(X;λ).  
For a torus T acting linearly on a vector space V and an irreducible T-invariant projective subvariety X⊆P(V), the moment polytope is the convex hull of the weights of the T-fixed points of X. By Atiyah and Guillemin–Sternberg it is the image of X under the moment map, and for a T-orbit closure it is the polytope of that toric variety. For a T-invariant subvariety X of the flag variety embedded by a dominant weight λ, it is P(X;λ)=conv{w·λ: wB∈X^T}.

Built on: Convex polytope; Flag variety; Flag Plücker coordinates.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConvexityToric §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ConvexityToric); [ConvexityToric §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ConvexityToric); [TensorProductCombinatorics §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TensorProductCombinatorics).  
Status of the work: planned for ConvexityToric, after §3.1.  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Moment polytope (T_n-invariant flag subvarieties with the Plücker embedding of weight λ; (w·λ)_j=λ_{w⁻¹(j)})

### Monotone induction

Also: Γ-MI; Monotone induction axiom; Π¹_{m+1}-MI; Σ¹₁-monotone induction.  
For a class Γ of formulas of second-order arithmetic, Γ-monotone induction (Γ-MI) is the axiom scheme stating that every monotone operator Φ: P(ℕ) → P(ℕ) whose graph is defined by a Γ formula (with parameters) has an inductive fixed point, i.e. the stages and their union exist as a set (via a prewellordering).

Built on: Inductive fixed point of a monotone operator; Language of second-order arithmetic.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: descriptive set theory and second-order arithmetic: countable Borel equivalence relations and Borel graphs, Polish group actions and turbulence, the analytical hierarchy, recursive ordinals and subsystems of arithmetic.  
Needed by 1 paper (not checked):

- [J. P. Aguilera, *The metamathematics of separated determinacy*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01322-3): as Monotone induction axiom (Γ = Π¹_{m+1}, and operators in ⅁Γ)

### Morley product of types

Also: Tensor product of types; p⊗q; Product of invariant types.  
For global types p(x) and q(y) invariant over a small set A, p ⊗ q is the global type of (a,b) where, for any small B ⊇ A, b realizes q|B and a realizes p|Bb. Equivalently φ(x,y;c) ∈ p ⊗ q iff φ(x,b;c) ∈ p for some (any) b ⊨ q|Ac. It is A-invariant, and p and q commute if p ⊗ q equals q ⊗ p after swapping the variables.

Built on: Definable type.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: stable theories, forking, Morley rank, strongly minimal sets and stable groups.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Morley product (definable (hence invariant) types, used through unique stationary extensions)

### Morley rank

Also: RM; Finite Morley rank.  
In an ω-saturated structure the Morley rank of a definable set X is defined by: RM(X) ≥ 0 iff X ≠ ∅; RM(X) ≥ α + 1 iff X contains infinitely many pairwise disjoint definable subsets of rank ≥ α; RM(X) ≥ λ for limit λ iff RM(X) ≥ α for all α < λ. RM(X) is the largest such α, −∞ (or −1) for X = ∅ and ∞ if there is no largest; for an arbitrary structure it is computed in an ω-saturated elementary extension, and in M^eq for interpretable sets. A structure has finite Morley rank if its universe does.

Built on: Saturated structure; Imaginary expansion.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: stable theories, forking, Morley rank, strongly minimal sets and stable groups.  
Needed by 1 paper (not checked):

- [Benjamin Castle, *Zilber’s restricted trichotomy in characteristic zero*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1037): as Morley rank (definable sets of saturated extensions, also in imaginary sorts; finite Morley rank of the universe)

### Mostowski collapse

Also: transitive collapse; Mostowski collapsing isomorphism; collapsing lemma.  
For a well-founded, extensional, set-like relation E on a class A, the Mostowski collapse is the map π defined by well-founded recursion as π(x)={π(y): y E x}. It is the unique isomorphism of (A,E) onto a transitive class with ∈, a transitive set when A is a set.

Built on: Transitive class.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for Forcing, after Layer 4.  
Needed by 1 paper (not checked):

- [Dominik Adolf, Grigor Sargsyan, Nam Trang, Trevor M. Wilson, Martin Zeman, *Ideals and strong axioms of determinacy*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1041): as Mostowski collapse (class-sized, applied to well-founded generic ultrapowers)

### Motion of the N-body problem

Also: solution of Newton's equations; N-body motion; half-entire motion.  
A motion is a C² curve x:I→Ω on an interval with Mẍ=∇U(x), i.e. m_ir̈_i=−∑_{j≠i}m_im_j(r_i−r_j)/|r_i−r_j|³. One may allow a collision configuration at an endpoint of I, the equation being required on the interior. Energy, linear and angular momentum are conserved along motions.

Built on: Newtonian potential of the N-body problem; Mass inner product; Collision set.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [NBodyProblemAndCentralConfigurations §D.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NBodyProblemAndCentralConfigurations) (wider).  
Status of the work: defined in NBodyProblemAndCentralConfigurations §D.3.  
Needed by 1 paper (not checked):

- [Davide Polimeni, Susanna Terracini, *On the existence of minimal expansive solutions to the \(N\)-body problem*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01289-7): as Motion of the N-body problem (motions on [1,∞), continuous at t=1 with arbitrary (possibly colliding) x(1)=x⁰, Newton's equation for t>1)

### Multiaffine polynomial

Also: Multilinear polynomial; Square-free polynomial.  
A polynomial in variables x₁, …, x_n is multiaffine if each variable has degree at most one in every monomial with nonzero coefficient. Equivalently it is a linear combination of the square-free monomials x^S = ∏_{i∈S} x_i, S ⊆ [n].

Tau Ceti roadmaps: two readers disagree on whether the roadmaps cover it (three readings). Places: [DecisionTreeComplexity §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DecisionTreeComplexity); [ArithmeticLocallySymmetricSpacesPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpacesPartII); [RamanujanGraphs §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RamanujanGraphs).  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Multiaffine polynomial (general)

### Multidegree of a rational map

Also: Degree of rational map.  
For a dominant rational map f:X⇢Y of projective d-folds with divisor polarizations H_X,H_Y, its kth multidegree is deg_k(f;H_X,H_Y)=∫_[Γ_f] π₁^*H_X^(d−k)·π₂^*H_Y^k, for 0≤k≤d. The intersection is taken on the graph closure, or on a proper birational model of it; for a self-map write deg_(k,H)(f) using the same polarization on both factors.

Built on: Ample numerical divisor class; Big numerical divisor class; Intersection product; Nef numerical class; Pullback and pushforward of numerical class.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DynamicalDegreesOfRationalMaps §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (same).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Degree of rational map (self-map of a normal projective variety, with a big and nef real polarization and a smooth graph resolution)

### Multiple correlation sequence

Also: multicorrelation sequence; multiple polynomial correlation sequence.  
For a system with commuting measure-preserving transformations T₁,…,T_l, integer sequences (typically polynomials) p₁,…,p_l and bounded f₀,…,f_l, the multiple correlation sequence is n↦∫f₀·∏_{j=1}^lf_j∘T_j^{p_j(n)}dμ.

Built on: Measure-preserving action.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ClassicalErgodicTheory §Spectral measures.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Status of the work: planned for ClassicalErgodicTheory, after §2.5.  
Needed by 1 paper (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Multiple correlation sequence (commuting system, polynomial iterates)

### Multiple ergodic average

Also: nonconventional ergodic average; multiple ergodic average along sequences.  
For a system with commuting measure-preserving transformations T₁,…,T_l, integer sequences a₁,…,a_l (e.g. polynomials) and bounded f₁,…,f_l, the multiple ergodic averages are (1/|F_N|)∑_{n∈F_N}∏_jf_j∘T_j^{a_j(n)} over finite sets F_N, usually {1,…,N} or a Følner sequence, possibly with weights w(n). Their L² (or pointwise) limits are the subject of multiple ergodic theorems.

Built on: Measure-preserving action; Følner sequence.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GowersUniformityNorms §References](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GowersUniformityNorms).  
Status of the work: planned for ClassicalErgodicTheory, after §2.5.  
Needed by 1 paper (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Multiple ergodic average (general finite sets F (initial segments, primes, I_N), unweighted and weighted)

### Multiplicative Jordan decomposition

Also: Jordan-Chevalley decomposition in a semisimple Lie group; complete multiplicative Jordan decomposition; real Jordan decomposition; elliptic–hyperbolic–unipotent decomposition; g = k a n.  
In a connected real semisimple Lie group G, every g is a product g=e·h·u of pairwise commuting elements with e elliptic (Ad e diagonalisable over ℂ with eigenvalues of modulus 1, equivalently conjugate into K), h hyperbolic (Ad h diagonalisable over ℝ with positive eigenvalues, equivalently conjugate into A=exp 𝔞), and u unipotent (Ad u unipotent). In GL(𝔤), Ad(g) has a unique such decomposition, which already determines the conjugacy class of the hyperbolic part in A. Uniqueness of the factors in G holds for linear groups and modulo the centre.

Built on: Semisimple Lie group; Maximal split abelian subalgebra; ℝ-semisimple element.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RealSemisimpleLieGroups, after §2.4.  
Needed by 1 paper (not checked):

- [Danijela Damianović, Ralf Spatzier, Kurt Vinhage, Disheng Xu, *The Zimmer program for partially hyperbolic actions*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n1): as Jordan-Chevalley decomposition in a semisimple Lie group (existence of g=kan with commuting Ad-compact, ℝ-semisimple and Ad-unipotent parts)

### Möbius disjointness

Also: Möbius orthogonality; Sarnak property; Polynomial Möbius disjointness.  
A topological dynamical system (X, T) is Möbius disjoint if (1/N)Σ_{n≤N} f(Tⁿx)μ(n) → 0 for every continuous f: X → ℂ and every x ∈ X, μ being the Möbius function; Sarnak's conjecture asserts this for every system of zero topological entropy. The polynomial variant replaces Tⁿ by T^{P(n)} for integer polynomials P that are nonnegative at the positive integers.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RotationDiscrepancy §References](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RotationDiscrepancy).  
Status of the work: planned for ClassicalErgodicTheory, after §5.2.  
Needed by 1 paper (not checked):

- [Adam Kanigowski, Mariusz Lemańczyk, Maksym Radziwiłł, *Prime number theorem for analytic skew products*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.2): as Möbius disjointness (linear times, no entropy assumption); Polynomial Möbius disjointness (polynomial times T^{P(n)}; refuted for P(n)=n² through a nonzero subsequential limit)

### N-soliton solution

Also: multi-soliton solution; reflectionless potential; N-soliton of focusing NLS.  
For the focusing NLS equation, the N-soliton with distinct eigenvalues λ₁,…,λ_N in the upper half-plane and norming constants c_k≠0 is the solution whose Zakharov–Shabat scattering data are ρ≡0 with these eigenvalues and constants. It is ψ(x,t)=2i lim_(z→∞) z X₁₂(z;x,t), X the solution of the meromorphic Riemann–Hilbert problem with simple poles at λ_k and conj λ_k and the corresponding residue conditions, and it is an explicit ratio of determinants.

Built on: Scattering data of the Zakharov–Shabat operator; Riemann–Hilbert problem; Focusing nonlinear Schrödinger equation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [IntegrableDispersiveEquations §9.4 N-solitons](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegrableDispersiveEquations) (same).  
Status of the work: defined in IntegrableDispersiveEquations §9.4.  
Needed by 1 paper (not checked):

- [Manuela Girotti, Tamara Grava, Kenneth D. T.-R. McLaughlin, Joseph Najnudel, *Law of Large Numbers and Central Limit Theorem for random sets of solitons of the focusing nonlinear Schrödinger equation*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0050): as N-soliton solution (general N, distinct eigenvalues)

### Nabla operator

Also: ∇; Bergeron–Garsia nabla operator.  
The nabla operator is the ℚ(q, t)-linear operator on Λ_{ℚ(q,t)} diagonal in the modified Macdonald basis, ∇H̃_μ = t^{n(μ)} q^{n(μ′)} H̃_μ, where n(μ) = Σ_i (i − 1)μ_i and μ′ is the conjugate partition.

Built on: Modified Macdonald polynomial.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [MacdonaldParkingFunctions §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MacdonaldParkingFunctions) (same).  
Status of the work: defined in MacdonaldParkingFunctions (Conventions).  
Needed by 1 paper (not checked):

- [J. Blasiak, M. Haiman, J. Morse, A. Pun, G. Seelinger, *Dens, nests and the Loehr-Warrington conjecture*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1057): as Nabla operator (general)

### Nekrasov partition function

Also: Instanton partition function; AGT combinatorial formula.  
The Nekrasov instanton partition function of a 4d N=2 gauge theory in the Ω-background (ε₁,ε₂) is a formal q-series summing over tuples of Young diagrams products of factors built from arm and leg lengths. For SU(2) with an adjoint hypermultiplet of mass m: Z(q) = Σ_{(Y₁,Y₂)} q^{|Y₁|+|Y₂|} ∏_{i,j=1}^{2} ∏_{s∈Y_i} (E_{ij}(s) − m)(ε₁+ε₂ − E_{ij}(s) − m)/(E_{ij}(s)(ε₁+ε₂ − E_{ij}(s))). Here E_{ij}(s) = a_i − a_j − ε₁ l_{Y_j}(s) + ε₂(a_{Y_i}(s) + 1), with l the leg and a the arm length.

Built on: Arm length and leg length.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: probabilistic Liouville conformal field theory and its conformal bootstrap.  
Needed by 1 paper (not checked):

- [Promit Ghosal, Guillaume Remy, Xin Sun, Yi Sun, *Probabilistic conformal blocks for Liouville CFT on the torus*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0031): as Nekrasov partition function (SU(2) N=2*: ε₁ = γ/2, ε₂ = 2/γ, a₁ − a₂ = iP, m = α, expansion variable q²)

### Nerve of a cover

Also: Čech nerve; nerve of a family of sets.  
The nerve of a family 𝒰=(U_i)_{i∈I} of subsets of a space is the abstract simplicial complex with vertex set {i: U_i≠∅} whose simplices are the finite nonempty J⊆I with ⋂_{j∈J}U_j≠∅. For Čech cochains one also uses the ordered version, whose n-simplices are the tuples (i₀,…,i_n), repetitions allowed, with nonempty common intersection.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TopologicalDataAnalysis §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalDataAnalysis) (narrower).  
Status of the work: planned for TopologicalDataAnalysis, after §6.2.  
Needed by 1 paper (not checked):

- [Jeffrey Bergfalk, Martino Lupini, Aristotelis Panagiotopoulos, *The definable content of homological invariants II: Čech cohomology and homotopy classification*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.7): as Nerve of a cover (open covers, with the ordered (repetitions allowed) model for cochains)

### Neumann boundary condition

Also: homogeneous Neumann condition; Neumann eigenvalue problem; natural boundary condition.  
A function u on a domain Ω⊆ℝⁿ with C¹ boundary satisfies the homogeneous Neumann boundary condition if its outward normal derivative vanishes: ∂_nu=∇u·n=0 on ∂Ω. The Neumann eigenvalue problem is −Δu=λu in Ω with ∂_nu=0; its weak form asks for u∈H¹(Ω) with ∫∇u·∇v=λ∫uv for all v∈H¹(Ω). Constants are Neumann eigenfunctions with λ=0.

Built on: Domain with smooth boundary.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [PDE §4.6 Mixed and Neumann spectra (D21)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE); [PDE §4.5 Mixed and Neumann problems (D20)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (wider); [GeneralEllipticBoundaryProblems §Layer 8: Neumann, Robin and oblique derivative problems](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralEllipticBoundaryProblems).  
Status of the work: defined in PDE §4.6.  
Needed by 1 paper (checked):

- [Illya Koval, *Local strong Birkhoff conjecture and local spectral uniqueness of almost every ellipse*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01397-y): as Neumann boundary condition (bounded smooth planar domains)

### Newtonian potential of the N-body problem

Also: force function; U; gravitational potential (positive sign).  
U(x)=∑_{i<j}m_im_j/|r_i−r_j| for x∈Ω, extended by +∞ on the collision set. It is positive and homogeneous of degree −1, the potential energy is −U, and Newton's equations read Mẍ=∇U(x). The exponent 1 is used in every dimension d.

Built on: Collision set; Mass inner product.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [NBodyProblemAndCentralConfigurations §D.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NBodyProblemAndCentralConfigurations) (narrower); [NBodyProblemAndCentralConfigurations §Units](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NBodyProblemAndCentralConfigurations) (same).  
Status of the work: planned for NBodyProblemAndCentralConfigurations, after §D.2.  
Needed by 1 paper (not checked):

- [Davide Polimeni, Susanna Terracini, *On the existence of minimal expansive solutions to the \(N\)-body problem*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01289-7): as Newtonian potential of the N-body problem (positive-sign convention, value +∞ on collisions)

### Nil-plus-null decomposition

Also: nil+null decomposition; Bergelson–Host–Kra decomposition.  
A bounded sequence c admits an s-step nil-plus-null decomposition if c=b+z with b an s-step nilsequence and z a null sequence. That multiple correlation sequences admit such decompositions is a theorem (Bergelson–Host–Kra for linear iterates of ergodic systems, Leibman for polynomial iterates).

Built on: Nilsequence; Null sequence; Multiple correlation sequence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NilmanifoldsAndNilsequences, after §5.2.  
Needed by 1 paper (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Nil plus null decomposition (multiple correlation sequences of commuting systems, s depending only on the system and the polynomials)

### Nilsequence

Also: basic nilsequence; s-step nilsequence.  
A basic s-step nilsequence is n↦F(gⁿx) with X=G/Γ an s-step nilmanifold, g∈G, x∈X and F:X→ℂ continuous; an s-step nilsequence is a uniform limit of basic s-step nilsequences, the nilmanifolds being allowed to vary.

Built on: Nilmanifold.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for NilmanifoldsAndNilsequences, after §5.2.  
Needed by 1 paper (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Nilsequence (general)

### Noise operator

Also: Bonami–Beckner noise operator; T_ρ; Noise semigroup; Ornstein–Uhlenbeck operator on a product space.  
On a product probability space (Ωⁿ, π^{⊗n}) and for 0 ≤ ρ ≤ 1, the noise operator is T_ρ f(x) = E[f(y)], where y is a ρ-correlated copy of x: independently for each i, y_i = x_i with probability ρ and otherwise y_i is drawn afresh from π (Bernoulli(p) on the p-biased cube). It is a self-adjoint Markov contraction with T_ρT_σ = T_{ρσ}, and T_ρ f = Σ_S ρ^{|S|} f^{=S} in the Efron–Stein decomposition.

Built on: Efron–Stein decomposition.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BooleanFunctionAnalysis §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BooleanFunctionAnalysis) (narrower).  
Status of the work: planned for BooleanFunctionAnalysis, after §6.3.  
Needed by 1 paper (not checked):

- [Peter Keevash, Noam Lifshitz, Eoin Long, Dor Minzer, *Hypercontractivity for global functions and sharp thresholds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1027): as Noise operator (general finite products, in particular the p-biased cube)

### Noise sensitivity

Also: Asymptotic noise sensitivity; Noise-sensitive sequence; Relative noise sensitivity.  
A sequence of Boolean functions f_n on product spaces (e.g. the p_n-biased cube) is noise sensitive if for every fixed ρ ∈ (0, 1), Stab_ρ(f_n) − E[f_n]² → 0, i.e. f_n(x) and f_n(y) become asymptotically uncorrelated for ρ-correlated x, y (Benjamini–Kalai–Schramm). For sparse sequences (E f_n → 0) the relative version requires Stab_ρ(f_n) − E[f_n]² = o(E[f_n]).

Built on: Noise stability.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [BooleanFunctionAnalysis §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BooleanFunctionAnalysis).  
Status of the work: planned for BooleanFunctionAnalysis, after §6.3.  
Needed by 1 paper (not checked):

- [Peter Keevash, Noam Lifshitz, Eoin Long, Dor Minzer, *Hypercontractivity for global functions and sharp thresholds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1027): as Noise sensitivity (relative sparse convention: Stab_ρ(f_n) − μ_{p_n}(f_n)² = o(μ_{p_n}(f_n)) for every fixed ρ ∈ (0,1))

### Noise stability

Also: Stab_ρ(f).  
For f ∈ L²(π^{⊗n}) and ρ ∈ [0, 1], the noise stability is Stab_ρ(f) = E[f(x) f(y)] for a ρ-correlated pair (x, y), i.e. ⟨f, T_ρ f⟩ = Σ_S ρ^{|S|} ‖f^{=S}‖² in the Efron–Stein decomposition.

Built on: Noise operator; Efron–Stein decomposition.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BooleanFunctionAnalysis §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BooleanFunctionAnalysis) (narrower).  
Status of the work: planned for BooleanFunctionAnalysis, after §6.3.  
Needed by 1 paper (not checked):

- [Peter Keevash, Noam Lifshitz, Eoin Long, Dor Minzer, *Hypercontractivity for global functions and sharp thresholds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1027): as Noise stability (p-biased cube)

### Non-autonomous basin of attraction

Also: basin of attraction of a sequence of maps; non-autonomous basin.  
For a sequence (f_n)_{n≥1} of holomorphic automorphisms of ℂ^k (or self-maps of a space) fixing a point p, its non-autonomous basin of attraction is {z: f_n∘f_{n−1}∘⋯∘f₁(z)→p as n→∞}, f₁ being applied first. For a constant sequence it is the basin of attraction of an attracting fixed point.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Sayani Bera, Kaushal Verma, *Uniform non-autonomous basins of attraction*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01295-9): as Non-autonomous basin of attraction (holomorphic automorphisms of ℂ^k fixing the origin)

### Non-degenerate singularity

Also: Nondegenerate zero; Simple singularity.  
A singularity σ of a C¹ vector field X is non-degenerate if DX(σ) is invertible, i.e. has no zero eigenvalue. Hyperbolic singularities are non-degenerate, but not conversely.

Built on: Singularity of a vector field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MorseNovikov §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseNovikov) (same).  
Needed by 1 paper (not checked):

- [Maria Jose Pacifico, Fan Yang, Jiagang Yang, *Equilibrium states for the classical Lorenz attractor and sectional-hyperbolic attractors in higher dimensions*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0067): as Non-degenerate singularity (general)

### Non-elementary discrete group

Also: non-elementary group; elementary group.  
A discrete group of isometries of a proper Gromov hyperbolic space is elementary if its limit set is finite (it then has at most two points) and non-elementary otherwise; the limit set of a non-elementary group is infinite, indeed perfect.

Built on: Limit set of a discrete group of isometries.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FuchsianOrbifoldsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII) (narrower).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Osama Khalil, *Exponential mixing via additive combinatorics*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1076): as Non-elementary group (discrete subgroups of Isom(H^d_K))

### Non-intersecting Bernoulli walk ensemble

Also: Non-intersecting Bernoulli paths; Family of non-intersecting Bernoulli walks.  
A non-intersecting Bernoulli walk ensemble is a finite family (q_ℓ, …, q_m) of Bernoulli walks with q_i(r) < q_j(r) whenever i < j and r lies in both time spans. Lozenge tilings of suitable domains correspond bijectively to such ensembles, the walks following two of the three lozenge types.

Built on: Bernoulli walk.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [NonintersectingPathsAndLGV §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonintersectingPathsAndLGV) (narrower).  
Status of the work: planned for NonintersectingPathsAndLGV, after §1.1.  
Needed by 1 paper (not checked):

- [Amol Aggarwal, Jiaoyang Huang, *Edge Statistics for Lozenge Tilings of Polygons, II: Airy Line Ensemble*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.16): as Non-intersecting Bernoulli walk ensemble (individual time spans, indices ℓ,…,m)

### Non-wandering set

Also: Ω(f); non-wandering point; wandering point; non-wandering homeomorphism; Homeo_{0,nw}(A).  
For a continuous map, homeomorphism or flow f of a topological space X, a point x is wandering if some neighbourhood U of x has fⁿ(U)∩U=∅ for all n≥1, and non-wandering otherwise. The non-wandering set Ω(f), the set of non-wandering points, is closed, and invariant for homeomorphisms. f is non-wandering if Ω(f)=X, e.g. when f preserves a finite measure of full support; Homeo_{0,nw}(A) denotes the non-wandering homeomorphisms of the annulus isotopic to the identity.

Built on: Group of homeomorphisms isotopic to the identity.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [MathematicalBilliards §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [ConesOfRankKAndMonotoneFlows §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConesOfRankKAndMonotoneFlows) (narrower).  
Status of the work: defined in MathematicalBilliards §4.4.  
Needed by 1 paper (not checked):

- [Alejandro Passeggi, Fábio Armando Tal, *Conditions implying annular chaos*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01438-0): as Non-wandering homeomorphism (homeomorphisms of the open annulus isotopic to the identity)

### Noncommutative *-polynomial with matrix coefficients

Also: matrix-valued noncommutative polynomial; element of M_D(ℂ) ⊗ ℂ⟨s,s*⟩.  
A noncommutative *-polynomial in d variables with coefficients in M_D(ℂ) is a finite sum P=Σ_w A_w⊗w over words w in s₁,…,s_d, s₁*,…,s_d*, with A_w∈M_D(ℂ): an element of M_D(ℂ)⊗ℂ⟨s,s*⟩. Its evaluation at a d-tuple X of bounded operators on H is Σ_w A_w⊗w(X,X*) on ℂᴰ⊗H. P is self-adjoint if fixed by (A⊗w)*=A*⊗w*, where * reverses words and swaps s_i and s_i*.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FreeProbability §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeProbability).  
Status of the work: planned for FreeProbability, after Conventions.  
Needed by 1 paper (not checked):

- [Chi-Fang Chen, Jorge Garza-Vargas, Joel A. Tropp, Ramon van Handel, *A new approach to strong convergence*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.4): as Noncommutative *-polynomial with matrix coefficients (general)

### Nondegenerate curve

Also: Nondegenerate smooth curve; Nondegenerate map (Kleinbock–Margulis).  
A smooth map ψ from an interval I ⊆ ℝ to ℝ^n is nondegenerate at r ∈ I if the derivatives ψ^{(j)}(r), j ≥ 1, span ℝ^n, equivalently finitely many of them do, and nondegenerate if this holds at every point (in some sources almost every point). Kleinbock and Margulis define the analogous notion for maps from open subsets of ℝ^k through partial derivatives.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometryOfNumbersAndQuadraticArithmetic, after §4.2.  
Needed by 1 paper (not checked):

- [Lei Yang, *Effective version of Ratner’s equidistribution theorem for ${\mathrm {SL}}(3,{\mathbb {R}})$*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.3): as Nondegenerate curve (plane curves ψ:I→ℝ², at every parameter)

### Nonintersecting Brownian bridge ensemble

Also: non-intersecting Brownian bridges; avoiding Brownian bridge ensemble; Q^{u;v}_{f;g}.  
Fix a<b, strictly decreasing n-tuples u and v, and continuous barriers f<g on [a,b] with values in [−∞,∞) and (−∞,∞], strictly clearing the endpoints: f(a)<u_n, u₁<g(a), and likewise at b. The nonintersecting Brownian bridge ensemble is the law of n independent Brownian bridges B_i on [a,b] from u_i to v_i, with common variance σ, conditioned on f(t)<B_n(t)<⋯<B₁(t)<g(t) for all t∈[a,b]. Under these strict conditions the event has positive probability, so the conditioning is elementary.

Built on: Brownian bridge; Line ensemble.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap KPZUniversalityClassDictionary ([pull request #6444](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6444), open).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, Jiaoyang Huang, *Strong characterization for the Airy line ensemble*, Inventiones mathematicae 243 (2026), no. 2](https://doi.org/10.1007/s00222-025-01381-6): as Nonintersecting Brownian bridge ensemble (strict endpoint data, barriers possibly ±∞)

### Nonstationary ideal

Also: NS_κ; NS_ω₁; NS_{ω₁,X}; stationary set.  
For a regular uncountable cardinal κ, NS_κ is the ideal of subsets of κ disjoint from some club, and a set is stationary if it is not in NS_κ; likewise on P_κ(X), e.g. P_ω₁(ℝ), using clubs of P_κ(X). These ideals are proper, κ-complete and normal, and fine on P_κ(X).

Built on: Closed unbounded set; Normal ideal; Fine ideal.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorial set theory: clubs, stationary sets, ideals on cardinals and generic ultrapowers.  
Needed by 1 paper (not checked):

- [Dominik Adolf, Grigor Sargsyan, Nam Trang, Trevor M. Wilson, Martin Zeman, *Ideals and strong axioms of determinacy*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1041): as Nonstationary ideal on an ordinal (NS_ω₁ on ω₁); Nonstationary ideal on countable subsets (nonstationary ideal on P_ω₁(ℝ))

### Nonsymmetric Macdonald polynomial

Also: E_α(x;q,t); nonsymmetric Macdonald polynomial at t=0.  
For α∈ℕ^ℓ, the nonsymmetric Macdonald polynomial E_α(x;q,t) is the polynomial with leading monomial x^α that is a simultaneous eigenfunction of the Cherednik operators (with triangularity in a Bruhat-type order on compositions). Equivalently, it is determined by E_0=1, intertwiner recursions for s_iα, and the affine rotation recurrence relating E_{(α_ℓ+1,α₁,…,α_{ℓ−1})} to x₁E_α evaluated at rotated, q-shifted variables. At t=0 the intertwiner recursion becomes a Demazure-operator recursion E_{s_iα}=π_iE_α for the appropriate inequality between α_i and α_{i+1}; conventions (q↔q^{−1}, order of variables) differ between sources.

Built on: Demazure operator.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DoubleAffineHeckeAlgebras §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DoubleAffineHeckeAlgebras) (narrower).  
Status of the work: planned for DoubleAffineHeckeAlgebras, after §2.1.  
Needed by 1 paper (not checked):

- [Jonah Blasiak, Jennifer Morse, Anna Pun, *Demazure crystals and the Schur positivity of Catalan functions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01237-5): as Nonsymmetric Macdonald polynomial (t=0 specialisation, with the paper's rotation recurrence and the twisted version Ẽ_α)

### Normal family

Also: Montel normal family; normal family of meromorphic functions.  
A family ℱ of meromorphic functions on an open set U⊆ℂ (holomorphic maps from U, or from a Riemann surface, to the Riemann sphere) is normal if every sequence in ℱ has a subsequence converging locally uniformly on U in the spherical metric; the limit may be identically ∞. For holomorphic functions one may instead ask for locally uniform convergence in ℂ or uniform divergence to ∞.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ArithmeticDynamics §2.8 Spherical meromorphic Montel](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics); [ConformalMapping §1.1 The compactness criterion in the space of continuous maps](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/ConformalMapping).  
Status of the work: planned for ArithmeticDynamics, after §2.1.  
Needed by 1 paper (not checked):

- [Nicolás Matte Bon, Volodymyr Nekrashevych, Tianyi Zheng, *Liouville property for groups and conformal dimension*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01360-x): as Normal family (meromorphic maps U→ℂP¹, spherical metric)

### Normal ideal

Also: normal ideal on a cardinal; normal ideal on P_κ(Y); ideal closed under diagonal unions.  
An ideal I on a regular uncountable cardinal κ is normal if it is closed under diagonal unions: for every family (A_ξ)_{ξ<κ} in I, {α<κ: ∃ξ<α, α∈A_ξ}∈I (equivalently every regressive function on an I-positive set is constant on an I-positive set). On P_κ(Y), e.g. P_ω₁(Y), the diagonal union of (A_y)_{y∈Y} is {σ: ∃y∈σ, σ∈A_y}; usual conventions also make the ideal proper, κ-complete and containing singletons.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorial set theory: clubs, stationary sets, ideals on cardinals and generic ultrapowers.  
Needed by 1 paper (not checked):

- [Dominik Adolf, Grigor Sargsyan, Nam Trang, Trevor M. Wilson, Martin Zeman, *Ideals and strong axioms of determinacy*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1041): as Normal ideal (ideals on cardinals and on P_ω₁(Y))

### Normalized basis of holomorphic differentials

Also: normalized holomorphic differentials; normalized abelian differentials of the first kind.  
For a compact Riemann surface of genus g≥1 with a canonical homology basis (a_j,b_j), the normalized basis of the g-dimensional space of holomorphic differentials is the unique basis ω₁,…,ω_g with ∫_(a_j)ω_k=δ_jk.

Built on: Canonical homology basis; Meromorphic differential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexCurveModuli, after §0.3.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Normalized holomorphic differential (general)

### Normally hyperbolic diffeomorphism

Also: Normal hyperbolicity with respect to a foliation; Diffeomorphism normally hyperbolic to a foliation.  
A C¹ diffeomorphism f of a compact manifold X is normally hyperbolic with respect to an f-invariant continuous foliation F with C¹ leaves if there are a continuous Df-invariant splitting TX = E^s ⊕ TF ⊕ E^u and constants C > 0, λ₁ > λ₂ > 0 such that for all n ≥ 0, ‖Dfⁿv‖ ≤ Ce^{−λ₁n}‖v‖ on E^s, ‖Df^{−n}v‖ ≤ Ce^{−λ₁n}‖v‖ on E^u and ‖Df^{±n}v‖ ≥ C^{−1}e^{−λ₂n}‖v‖ on TF. Thus contraction and expansion transverse to the leaves dominate any growth along them; for the foliation by points this is an Anosov diffeomorphism.

Built on: Foliation; Continuous invariant splitting; Diffeomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HyperbolicDynamicsAndThermodynamicFormalism, after §7.1.  
Needed by 1 paper (not checked):

- [Ralf Spatzier, Kurt Vinhage, *Cartan actions of higher rank abelian groups and their classification*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1033): as Normally hyperbolic diffeomorphism (continuous foliation with C¹ leaves, exponential rates λ₁ > λ₂ > 0)

### Null sequence

Also: null-sequence; sequence of zero uniform density.  
A bounded sequence z:ℕ→ℂ is a null sequence if (1/|I_N|)∑_{n∈I_N}|z(n)|²→0 for every sequence of intervals I_N with |I_N|→∞, equivalently along every Følner sequence of ℕ; for bounded z, using |z| instead of |z|² gives the same notion.

Built on: Følner sequence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ClassicalErgodicTheory, after §2.5.  
Needed by 1 paper (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Null-sequence (averages along every Følner sequence of finite subsets of ℕ)

### Number of incidences

Also: Incidence count; I(P, L); Point–line incidences; Point–tube incidences.  
For a finite set or multiset P of points and a finite family L of geometric objects (lines, curves, δ-tubes), an incidence is a pair (p, ℓ) ∈ P × L with p ∈ ℓ, and I(P, L) is the number of incidences.

Built on: δ-tube.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for IncidenceGeometryAndTheCrossingLemma, after §2.0.  
Needed by 1 paper (not checked):

- [Alex Cohen, Cosmin Pohoata, Dmitrii Zakharov, *Lower bounds for incidences*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01331-2): as Incidence count (points and lines or δ-tubes in the plane)

### Number operator

Also: Oscillator number operator; Bosonic number operator; Second quantization dΓ(A); Weighted number operator.  
On the Gaussian (bosonic Fock) space L²(Ω, P) of countably many independent standard Gaussian coordinates x_n, the number operator is the nonnegative self-adjoint operator that is diagonal in the orthonormal basis of normalized Hermite products ∏_n He_{k_n}(x_n)/√(k_n!) with eigenvalue the total degree Σ_n k_n. More generally, for mode frequencies ω_n ≥ 0, the weighted number operator, the second quantization of A = diag(ω_n), has eigenvalue Σ_n ω_n k_n there and is the closure of Σ_n ω_n(−∂_{x_n} + x_n)∂_{x_n} on smooth cylinder functions.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [QuantumFoundations §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumFoundations) (wider); [QuantumFoundations §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumFoundations) (narrower); [WienerChaosAndMalliavinCalculus §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WienerChaosAndMalliavinCalculus) (narrower).  
Needed by 1 paper (not checked):

- [Colin Guillarmou, Antti Kupiainen, Rémi Rhodes, Vincent Vargas, *Conformal bootstrap in Liouville theory*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a2): as Number operator (coordinates (x_n,y_n), n≥1, frequency n for both: P=Σ_n n(N_{x_n}+N_{y_n}))

### Numerical cycle space

Also: Néron–Severi space (codimension one).  
For a projective variety X, N_k(X) is the real vector space of k-dimensional algebraic cycles modulo numerical equivalence, and its dual numerical-class space is denoted Nᵏ(X). On a smooth d-fold the intersection pairing identifies Nᵏ(X) with numerical codimension-k cycles; on singular varieties use degree-k products of Chern-class operators modulo their annihilator on k-cycles for the dual description.

Built on: Algebraic Chern class; Intersection product; Numerical equivalence.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §1.1 The relative numerical group Num(X/S)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [AlgebraicModuliForArithmeticGeometryPartII §1.4 Relative 1-cycles N₁(X/S) and the cone of curves NE(X/S)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [MotivesAndAlgebraicCycles §3.1 Finite numerical groups and trace radicals](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §0.5.  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Numerical cycle space (finite-dimensional real Nᵏ on normal projective varieties and smooth models)

### Odometer

Also: Adding machine; Adic odometer.  
For integers p₁ | p₂ | ⋯ with p_n → ∞, the odometer is the homeomorphism x ↦ x + 1 of the Cantor group lim← ℤ/p_nℤ, and a homeomorphism of a Cantor space is an odometer if it is topologically conjugate to such a map. Equivalently it admits clopen partitions K₀, h(K₀), …, h^{p−1}(K₀) cyclically permuted by h with arbitrarily small mesh. It is uniquely ergodic, and its invariant probability (Haar measure) gives mass 1/p to each atom of such a partition.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for ClassicalErgodicTheory, after §0.3.  
Needed by 1 paper (not checked):

- [Sylvain Crovisier, Enrique Pujals, Charles Tresser, *Mildly dissipative diffeomorphisms of the disk with zero entropy*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a1): as Odometer (homeomorphism of a Cantor set characterized by cyclic clopen partitions, with its unique invariant measure)

### Omega involution

Also: ω; Standard involution on symmetric functions.  
The involution ω is the ring automorphism of Λ with ω(e_n) = h_n for all n. It satisfies ω² = id, ω(p_k) = (−1)^{k−1} p_k and ω(s_λ) = s_{λ′} with λ′ the conjugate partition, and it is an isometry for the Hall inner product.

Built on: Ring of symmetric functions; Schur function; Hall inner product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchurWeyl §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SchurWeyl) (same).  
Needed by 1 paper (not checked):

- [J. Blasiak, M. Haiman, J. Morse, A. Pun, G. Seelinger, *Dens, nests and the Loehr-Warrington conjecture*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1057): as Omega involution (general)

### One-arm event

Also: connection event to the boundary of a ball; o ↔ ∂B_n; truncated one-arm event.  
For a percolation configuration on a graph with root o, the one-arm event {o↔∂B(o,n)} is the event that an open path joins o to a vertex at graph distance n from o; its probability is the one-arm probability. The truncated one-arm event is its intersection with {|C(o)|<∞}. Conventions differing by one in the radius (reaching distance n or crossing an edge of the edge boundary of B(o,n)) are common.

Built on: Percolation cluster; Bernoulli bond percolation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BernoulliPercolation, after §4.2.  
Needed by 1 paper (not checked):

- [Daniel Contreras, Sébastien Martineau, Vincent Tassion, *Supercritical percolation on graphs of polynomial growth*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0032): as Connection event to the boundary of a ball (truncated one-arm event in supercritical Bernoulli bond percolation)

### One-based theory

Also: 1-based theory; One-basedness; 1-based structure.  
A stable theory T is one-based if, in its monster model, for all tuples a and all sets B, a is independent from B over acl^eq(a) ∩ acl^eq(B) (equivalently, every canonical base Cb(stp(a/B)) lies in acl^eq(a)). For structures of finite Morley rank this is equivalent (Hrushovski–Pillay) to every strongly minimal set in M^eq, with its full induced structure, being locally modular; one evaluates this in a saturated elementary extension.

Built on: Stable theory; Forking independence; Imaginary expansion; Model-theoretic algebraic closure; Strongly minimal structure; Full induced structure; Locally modular strongly minimal set; Saturated structure; Morley rank.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: stable theories, forking, Morley rank, strongly minimal sets and stable groups.  
Needed by 1 paper (not checked):

- [Benjamin Castle, *Zilber’s restricted trichotomy in characteristic zero*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1037): as One-based structure (finite Morley rank, characterized by local modularity of the strongly minimal sets of N^eq in a saturated extension)

### One-component plasma

Also: Jellium; Two-dimensional one-component plasma; 2DOCP; Coulomb gas with neutralizing background.  
The one-component plasma with N particles in ℝ^d at inverse temperature β > 0 is the Gibbs probability measure on configurations (x₁,…,x_N) with density Z⁻¹exp(−βF_N), where F_N is the Coulomb energy of N unit charges interacting with each other and with a uniform neutralizing background of total charge −N. In the hard-wall version the particles are confined to the support of the background (in d = 2 a disk of area N); other versions let them range over ℝ^d, confined by the background's potential.

Built on: Coulomb energy with neutralizing background; Partition function; Point process.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CoulombAndRieszGases §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CoulombAndRieszGases) (narrower).  
Status of the work: planned for CoulombAndRieszGases, after §2.2.  
Needed by 1 paper (not checked):

- [Thomas Leblé, *The two-dimensional one-component plasma is hyperuniform*, Duke Mathematical Journal 175 (2026), no. 5](https://doi.org/10.1215/00127094-2025-0036): as One-component plasma (d = 2, particles confined to the disk Σ_N = D(0,√(N/π)) carrying the unit-density background; the unlabeled configuration as a point process)

### One-parameter unipotent subgroup

Also: Unipotent flow; Unipotent one-parameter subgroup.  
A one-parameter unipotent subgroup of a real linear Lie group G is a continuous homomorphism r ↦ u_r = exp(rN) from ℝ to G with N a nonzero nilpotent element of the Lie algebra, so that every u_r − I is nilpotent in a faithful linear representation. Its action x ↦ u_r x on a homogeneous space G/Γ is a unipotent flow; the standard example in SL₂ is u_r = [[1, r], [0, 1]].

Built on: Homogeneous space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (wider).  
Needed by 1 paper (not checked):

- [Elon Lindenstrauss, Amir Mohammadi, Zhiren Wang, *Effective equidistribution for some one parameter unipotent flows*, Annals of Mathematics 204 (2026), no. 2](https://doi.org/10.4007/annals.2026.204.2.4): as One-parameter unipotent subgroup (u_r=[[1,r],[0,1]] in the distinguished SL₂ subgroup H acting on G/Γ)

### Onsager reaction term

Also: Onsager correction.  
In the Thouless–Anderson–Palmer free energy of a mean-field spin glass at a magnetization m with self-overlap q, the Onsager reaction term is the correction added to the energy and entropy terms. For the spherical mixed p-spin model with mixture ξ it equals (β²/2)(ξ(1) − ξ(q) − (1 − q)ξ′(q)).

Built on: Mixture of a mixed p-spin model.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: statistical mechanics of disordered systems: quenched free energies, spin glasses and directed polymers.  
Needed by 1 paper (not checked):

- [Eliran Subag, *Free energy landscapes in spherical spin glasses*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0033): as Onsager reaction term (spherical mixed p-spin at self-overlap q, without the entropy term (1/2)log(1 − q))

### Open cone

Also: Open cone in a real vector space; Positively homogeneous open set.  
An open cone in a finite-dimensional real vector space V is an open subset C with tC ⊆ C for every t > 0. It need not be convex, and it contains 0 only if C = V.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealSurfacePeriodIndex §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSurfacePeriodIndex) (same).  
Needed by 1 paper (not checked):

- [Ralf Spatzier, Kurt Vinhage, *Cartan actions of higher rank abelian groups and their classification*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1033): as Open cone (open cones of time directions in ℝ^{k+ℓ})

### Oracle Turing machine

Also: oracle algorithm; algorithm with oracle calls; query algorithm; hybrid classical–quantum algorithm; sampling oracle.  
An oracle machine is a (deterministic or probabilistic) Turing machine with a query tape and a query instruction that, given a query string y, receives an answer in one step. The answer is f(y) for a function oracle, or an independent sample from a prescribed distribution D_y for a sampling oracle, such as the output distribution of a fixed quantum circuit on input y. Its query complexity is the number of oracle calls.

Built on: Probabilistic polynomial-time algorithm; Quantum circuit.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ComputabilityTheory §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComputabilityTheory) (narrower).  
Status of the work: planned for a new roadmap: computational complexity: probabilistic, oracle and quantum computation, counting complexity and approximate counting, and locally testable codes.  
Needed by 1 paper (not checked):

- [Cédric Pilatte, *Unconditional correctness of recent quantum algorithms for factoring and computing discrete logarithms*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10023): as Algorithm with calls to a quantum circuit (probabilistic polynomial-time machine with a sampling oracle given by a fixed quantum circuit; query count)

### Orbifold

Also: smooth orbifold; V-manifold.  
An n-dimensional smooth orbifold is a paracompact Hausdorff space with an atlas of orbifold charts Ũ→U, where Ũ⊆ℝⁿ is open and a finite group G acts smoothly on Ũ with Ũ/G≅U, and where charts over overlapping sets admit compatible smooth equivariant embeddings into common refinements. Quotients M/Γ of manifolds by properly discontinuous smooth actions with finite stabilisers are orbifolds; points with nontrivial local group are orbifold points. Conventions differ on whether local actions must be effective.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Orbifolds §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (wider); [Orbifolds §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (same).  
Needed by 1 paper (not checked):

- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Orbifold (strata of translation surfaces: quotients of marked strata by the mapping class group, stabilisers possibly nontrivial)

### Orbit equivalence of flows

Also: Topological orbit equivalence; Topological equivalence of flows.  
Two flows φ_t on X and ψ_t on Y are (topologically) orbit equivalent if there is a homeomorphism h: X → Y mapping each orbit of φ onto an orbit of ψ; usually h is also required to preserve the time orientation of orbits, while the time parametrization may change. A conjugacy, h ∘ φ_t = ψ_t ∘ h, is the special case preserving time.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Dynamics beyond Uniform Hyperbolicity.  
Needed by 1 paper (not checked):

- [Gonzalo Contreras, Marco Mazzucchelli, *Proof of the C2-stability conjecture for geodesic flows of closed surfaces*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0010): as Topological orbit equivalence of flows (orientation preservation not stated)

### Order of local emergence

Also: local emergence order; OE_loc.  
For a map F preserving a probability μ, with ergodic decomposition measure ê on the space of probabilities metrised by the Wasserstein distance W₁, OE_loc(F)=limsup_{ε↓0}∫ log|log ê(B(ν,ε))|/|log ε| dê(ν), B(ν,ε) the W₁-ball. It is the limsup of the integral, not the integral of pointwise limsups.

Built on: Ergodic decomposition.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ClassicalErgodicTheory, after §4.10.  
Needed by 1 paper (not checked):

- [Pierre Berger, *Analytic pseudo-rotations*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.3): as Order of local emergence (area-preserving maps of the cylinder; value 2 asserted)

### Ordinary cusp

Also: Cusp; Simple cusp; A₂ singularity.  
A point p of a plane curve is an ordinary cusp if the curve near p is analytically equivalent to y² = x³: a double point with a single tangent line and one analytic branch, meeting its tangent with intersection multiplicity three. In terms of F, the quadratic part at p is ℓ² for a linear form ℓ and the cubic part is not divisible by ℓ.

Built on: Singular point of a plane curve.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CanonicalModelsAndGonality §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality); [StableReduction §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction); [AdicCoefficientsAndComparisonsPartII §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisonsPartII).  
Status of the work: planned for CanonicalModelsAndGonality, after §4.5.  
Needed by 1 paper (not checked):

- [Amol Aggarwal, Jiaoyang Huang, *Edge Statistics for Lozenge Tilings of Polygons, II: Airy Line Ensemble*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.16): as Ordinary cusp (singular points of real algebraic arctic curves)

### Orientation-preserving circle homeomorphism

Also: Homeo⁺(S¹); Circle homeomorphism; Lift of a circle homeomorphism.  
A homeomorphism of S¹ = ℝ/ℤ is orientation-preserving if it has a lift F: ℝ → ℝ that is an increasing homeomorphism with F(x + 1) = F(x) + 1. These form the group Homeo⁺(S¹) under composition; S¹ may equivalently be taken as the unit circle in ℂ via x ↦ e^{2πix}.

Tau Ceti roadmaps: roadmaps use it without defining it (three readings).  
Needed by 1 paper (not checked):

- [Curtis T. McMullen, *The question mark function, welding, and complex dynamics*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01405-9): as Orientation-preserving homeomorphism of the circle (general)

### Orientation-preserving isomorphism of maps

Also: Oriented map isomorphism; Aut⁺; Oriented isomorphism.  
Two maps on oriented surfaces are isomorphic as oriented maps if an orientation-preserving homeomorphism of the surfaces carries one embedded graph onto the other; combinatorially, a bijection of darts commuting with the edge involution and the vertex rotation. Aut⁺ of a map is its group of orientation-preserving automorphisms, and a chiral map is not isomorphic to its mirror image in this sense.

Built on: Map on a surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BelyiMaps §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (wider).  
Needed by 1 paper (not checked):

- [Philip Engel, Peter Smillie, Jan Goedgebeur, *Exact enumeration of fullerenes*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0037): as Orientation-preserving isomorphism of maps (maps on S²; oriented fullerenes as classes, enantiomers distinct)

### Orlik–Solomon algebra

Also: OS algebra.  
For a matroid M on E (e.g. of a hyperplane arrangement) and a commutative ring k (often ℚ or ℤ), OS(M) is the exterior algebra on generators e_x (x ∈ E) modulo the ideal generated by ∂(e_{x₁}∧⋯∧e_{x_m}) = Σ_j (−1)^{j−1} e_{x₁}∧⋯∧ê_{x_j}∧⋯∧e_{x_m} for every circuit {x₁,…,x_m}. A loop gives the relation 1 = 0, hence the zero algebra. For a complex arrangement it is isomorphic to the cohomology ring of the complement.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TuttePolynomialAndArrangements §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TuttePolynomialAndArrangements).  
Status of the work: planned for TuttePolynomialAndArrangements, after §2.2.  
Needed by 1 paper (not checked):

- [Ben Elias, Dane Miyata, Nicholas Proudfoot, Lorenzo Vecchi, *CATEGORICAL VALUATIVE INVARIANTS OF POLYHEDRA AND MATROIDS*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0065): as Orlik–Solomon algebra (over ℚ)

### Orthogonal representation of a Lie group

Also: finite-dimensional unitary representation; derivative representation; differential of a representation; infinitesimal representation.  
A finite-dimensional orthogonal representation of a Lie group G is a continuous (automatically smooth) homomorphism ρ:G→O(V) into the orthogonal group of a real inner-product space V; its derivative at the identity dρ:𝔤→𝔬(V) is a Lie algebra representation by skew-symmetric maps, written x·v=dρ(x)v. A complex unitary representation is regarded as a real orthogonal one using the real part of the Hermitian product.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [GeometricWaveEquations §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricWaveEquations) (narrower).  
Status of the work: defined in GeometricWaveEquations §9.1.  
Needed by 1 paper (not checked):

- [Ajay Chandra, Ilya Chevyrev, Martin Hairer, Hao Shen, *Stochastic quantisation of Yang–Mills–Higgs in 3D*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01264-2): as Orthogonal representation and its derivative representation (compact G acting on the Higgs space V (dim V≥0 allowed), with its derivative representation)

### Osculating orbit

Also: Osculating Keplerian ellipse; Osculating elements.  
For a perturbed Kepler problem, a Hamiltonian H = H_Kep + perturbation in canonical coordinates (q, p), the osculating orbit at a phase point is the Kepler orbit of the unperturbed problem through the same position q and momentum p; for negative Kepler energy and C ≠ 0 it is an ellipse. Its orbital elements, the osculating elements, are functions on phase space that vary along the perturbed trajectory.

Built on: Keplerian orbital elements.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: dynamical systems: symbolic dynamics and Markov partitions, ample groupoids, rotation theory of surface homeomorphisms, caustics and billiards, secular theory of the N-body problem, and escaping sets of entire functions.  
Needed by 1 paper (not checked):

- [Andrew Clarke, Jacques Fejoz, Marcel Guardia, *Why are inner planets not inclined?*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00151-z): as Osculating orbit (osculating Kepler ellipse of each Jacobi pair (q_j, p_j) along the four-body flow)

### Outer Minkowski content

Also: boundary measure; weighted perimeter; μ⁺(S).  
For a Borel measure μ on a metric space and a Borel set S, the outer Minkowski content (boundary measure) is μ⁺(S)=liminf_{ε↓0}(μ(S_ε)−μ(S))/ε with S_ε={x: dist(x,S)<ε}. For μ with a continuous density p on ℝⁿ and S with smooth boundary it equals the surface integral ∫_{∂S}p dHⁿ⁻¹. It is not μ of the topological boundary.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [MarkovDiffusionOperators §Layer 10: Bobkov and Gaussian isoperimetric inequalities under curvature](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovDiffusionOperators) (narrower); [Isoperimetry §2.1 Steiner symmetrization does not increase perimeter](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Isoperimetry) (narrower).  
Status of the work: defined in MarkovDiffusionOperators (Layer 10).  
Needed by 1 paper (not checked):

- [Yin Tat Lee, Santosh S. Vempala, *Eldan’s stochastic localization and the KLS conjecture: Isoperimetry, concentration and mixing*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.2): as Outer Minkowski content (measures with density p on ℝⁿ)

### Overlap

Also: Replica overlap; Normalized scalar product; Self-overlap.  
For σ, τ ∈ ℝ^N the overlap is R(σ,τ) = N⁻¹ Σ_i σ_i τ_i, and R(m,m) = ‖m‖²/N is the self-overlap. On {±1}^N or on the sphere of radius √N it takes values in [−1,1].

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HopfieldModelThermodynamics §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HopfieldModelThermodynamics) (narrower).  
Status of the work: planned for a new roadmap: statistical mechanics of disordered systems: quenched free energies, spin glasses and directed polymers.  
Needed by 1 paper (not checked):

- [Eliran Subag, *Free energy landscapes in spherical spin glasses*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0033): as Overlap (configurations and magnetizations in the ball of radius √N)

### p-adic solenoid

Also: solenoid; Vietoris solenoid; a-adic solenoid; Σ_p.  
For an integer p≥2, the p-adic solenoid Σ_p is the inverse limit of the sequence of circles S¹←S¹←⋯ with bonding maps z↦z^p. It is a compact connected one-dimensional metrisable abelian group, isomorphic to the Pontryagin dual of the discrete group ℤ[1/p]; more generally a sequence a=(a_n) of integers ≥2 gives the a-adic solenoid. It is not the ring ℤ_p of p-adic integers, which is the kernel of the projection Σ_p→S¹ onto the first circle when p is prime.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for LocallyCompactAbelianGroups, after §1.7.  
Needed by 1 paper (not checked):

- [Jeffrey Bergfalk, Martino Lupini, Aristotelis Panagiotopoulos, *The definable content of homological invariants II: Čech cohomology and homotopy classification*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.7): as p-adic solenoid (integer p≥2, prime p in the paper's Theorem 1.4)

### Pairwise independent family of polynomials

Also: pairwise linearly independent polynomials; pairwise independent polynomial family.  
A family of polynomials p₁,…,p_l∈ℚ[t] is pairwise independent if p_i and p_j are linearly independent over ℚ for all i≠j; for nonzero polynomials with zero constant term this says that p_i/p_j is nonconstant. It is weaker than linear independence of the whole family.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DiophantineApproximationAndTranscendence §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiophantineApproximationAndTranscendence).  
Status of the work: planned for PolynomialOrbitsAndCubeGroups, after §7.2.  
Needed by 1 paper (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Pairwise linear independence (integer polynomials, distinct indices)

### Parabolic limit point

Also: parabolic fixed point; bounded parabolic point; cusp point; parabolic stabiliser Γ_p.  
For a discrete group Γ of isometries of a pinched Hadamard manifold (e.g. a rank one symmetric space), a point p∈Λ_Γ is a parabolic limit point if its stabiliser Γ_p is infinite and fixes no other point of the boundary (contains no loxodromic element); in G=Isom(H^d_K) this means Γ_p is conjugate to an unbounded subgroup of MN. It is bounded parabolic if Γ_p acts cocompactly on Λ_Γ∖{p}.

Built on: Limit set of a discrete group of isometries; Minimal parabolic subgroup.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BallQuotientsAndComplexHyperbolicLattices §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (narrower).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Osama Khalil, *Exponential mixing via additive combinatorics*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1076): as Parabolic fixed point (rank one symmetric spaces; bounded parabolic points)

### Parabolic motion

Also: completely parabolic motion.  
An expansive motion is (completely) parabolic if its asymptotic velocity vanishes, x(t)=o(t), equivalently ẋ(t)→0; its energy is then 0, and in the instance all mutual distances are comparable to t^{2/3}. Examples are the homothetic motions βt^{2/3}b with b a normalised central configuration and β=(9U(b)/2)^{1/3}.

Built on: Expansive motion; Central configuration.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NBodyProblemAndCentralConfigurations, after §3.1.  
Needed by 1 paper (not checked):

- [Davide Polimeni, Susanna Terracini, *On the existence of minimal expansive solutions to the \(N\)-body problem*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01289-7): as Parabolic motion (x(t)=O(t^{2/3}), a=0, mutual distances ≍t^{2/3})

### Parabolic periodic point

Also: Parabolic fixed point; Rationally indifferent periodic point.  
A periodic point z₀ of period n of a holomorphic map f is parabolic if its multiplier λ = (fⁿ)′(z₀) is a root of unity (for a fixed point, λ = f′(z₀)); for rational maps of degree ≥ 2 the iterate fⁿ is then not of finite order near z₀.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ArithmeticDynamics §3.35](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics); [ArithmeticDynamics §3.49](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics).  
Status of the work: planned for ArithmeticDynamics, after §2.14.  
Needed by 1 paper (not checked):

- [Curtis T. McMullen, *The question mark function, welding, and complex dynamics*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01405-9): as Parabolic fixed point (fixed point of z^d + c; the instance may intend multiplier exactly 1)

### Parallelohedron

Also: parallelotope (Voronoi–Delone usage); space-filling polytope by translations; translative tiling polytope.  
A parallelohedron is a convex polytope P⊆ℝ^d with nonempty interior that tiles ℝ^d by translations: there is a set T⊆ℝ^d with ⋃_{t∈T}(P+t)=ℝ^d and the interiors of distinct translates pairwise disjoint. By Minkowski, Venkov and McMullen this is equivalent to: P is centrally symmetric, every facet of P is centrally symmetric, and the projection of P along each (d−2)-face is a parallelogram or a centrally symmetric hexagon. A face-to-face lattice tiling by translates of P then exists.

Built on: Convex polytope; Translational tiling; Centrally symmetric set; Face-to-face tiling.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Alexey Garber, *Voronoi conjecture for five-dimensional parallelohedra*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01325-0): as Parallelohedron (general; d-dimensional parallelohedra in ℝ^d)

### Parisi measure

Also: Parisi distribution; Parisi order parameter; Functional order parameter.  
For a mean-field spin glass whose limiting free energy is given by a Parisi-type variational formula (the Parisi functional for Ising spins, the Crisanti–Sommers functional for spherical spins), the Parisi measure is the probability measure on [0,1] whose distribution function is the minimizer x_β. The minimizer is unique, and for generic models the Parisi measure describes the limiting overlap distribution.

Built on: Crisanti–Sommers functional.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: statistical mechanics of disordered systems: quenched free energies, spin glasses and directed polymers.  
Needed by 1 paper (not checked):

- [Eliran Subag, *Free energy landscapes in spherical spin glasses*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0033): as Parisi measure (spherical, minimizer of the Crisanti–Sommers functional, also for the band mixtures ν_q; q_P = max of the support)

### Parity check

Also: Linear test; Parity-check equation; Dual codeword test.  
A linear test is a vector t ∈ 𝔽_q^n, viewed as the test that accepts a word f when Σ_i t_i f_i = 0; it accepts every codeword of a linear code C exactly when t lies in the dual code C^⊥, i.e. is a parity check of C. The test reads only the coordinates in the support of t, so its query complexity is the Hamming weight of t.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [AlgebraicCodingTheory §Layer 2: Hamming data and dual codes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/AlgebraicCodingTheory) (same).  
Status of the work: defined in AlgebraicCodingTheory (Layer 2).  
Needed by 1 paper (not checked):

- [Irit Dinur, Shai Evra, Ron Livne, Alexander Lubotzky, Shahar Mozes, *Good Locally Testable Codes*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.3): as Linear test (binary, q-sparse tests)

### Partially hyperbolic action

Also: partially hyperbolic ℝᵏ-action; partially hyperbolic G-action.  
A smooth action of a group (typically ℤᵏ, ℝᵏ or a Lie group) on a compact manifold is partially hyperbolic if at least one group element acts by a partially hyperbolic diffeomorphism. Often its centre distribution is prescribed, e.g. required to contain or equal the orbit distribution.

Built on: Partially hyperbolic diffeomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Dynamics beyond Uniform Hyperbolicity.  
Needed by 1 paper (not checked):

- [Danijela Damianović, Ralf Spatzier, Kurt Vinhage, Disheng Xu, *The Zimmer program for partially hyperbolic actions*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n1): as Partially hyperbolic action (general: some element acts partially hyperbolically)

### Partially hyperbolic set

Also: Partial hyperbolicity; Weakly partially hyperbolic set; Centre-stable/unstable splitting.  
A compact invariant set Λ of a C¹ diffeomorphism f is partially hyperbolic if T_ΛM has a dominated splitting E^s ⊕ E^c ⊕ E^u with E^s uniformly contracted and E^u uniformly expanded by Df (‖Dfⁿv‖ ≥ C⁻¹λⁿ‖v‖ with λ > 1), at least one of E^s, E^u nonzero. In the weak versions E^{cs} ⊕ E^u (resp. E^s ⊕ E^{cu}) only the extreme bundle E^u is required to be uniformly expanded (resp. E^s uniformly contracted), with no hyperbolicity imposed on the centre bundle.

Built on: Dominated splitting; Uniformly contracting subbundle; Continuous invariant splitting.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Dynamics beyond Uniform Hyperbolicity.  
Needed by 1 paper (not checked):

- [Christian Bonatti, Katsutoshi Shinohara, *Aperiodic chain recurrence classes of \(C^{1}\)-generic diffeomorphisms*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01290-0): as Partial hyperbolicity (weak version E^{cs} ⊕ E^u with dim E^{cs} = 2, dim E^u = 1, no contraction on E^{cs}; also via an expanding invariant cone field on rectangles)

### Partially hyperbolic toral automorphism

Also: Quasi-hyperbolic toral automorphism.  
A toral automorphism L ∈ GL(d, ℤ) is partially hyperbolic (in the toral sense) if some, but not all, of its eigenvalues have modulus 1. The remaining eigenvalues then lie both inside and outside the unit circle, giving an invariant splitting E^s ⊕ E^c ⊕ E^u.

Built on: Affine map of the torus.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PeriodicPointsOfHyperbolicToralAutomorphisms, after §0.2.  
Needed by 1 paper (not checked):

- [Boris Kalinin, Victoria Sadovskaya, Zhenqi Jenny Wang, *Global smooth rigidity for toral automorphisms*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01424-6): as Partially hyperbolic toral automorphism (general; ergodicity is a separate hypothesis in the instance)

### Partition relation

Also: Erdős–Rado arrow notation; κ → (λ)^n_m; Ordinary partition relation; Ramsey partition relation.  
For cardinals κ, λ, m and a natural number n, κ → (λ)^n_m means that for every colouring c: [κ]^n → m of the n-element subsets of κ there is H ⊆ κ of cardinality λ that is homogeneous for c, i.e. c is constant on [H]^n. Ramsey's theorem is ℵ₀ → (ℵ₀)^n_k for finite n, k.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [HanfNumbers §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HanfNumbers) (same).  
Status of the work: defined in HanfNumbers §0.1.  
Needed by 1 paper (not checked):

- [Márk Poór, Assaf Rinot, *A Shelah group in ZFC*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.5): as Ordinary partition relation (κ → (κ)²₂ and ℵ₀ → (ℵ₀)^n_k)

### PCF-special subvariety

Also: Postcritically finite special subvariety.  
An irreducible algebraic subvariety of a moduli space of rational maps is PCF-special if the points representing postcritically finite maps are Zariski dense in it. The same terminology for a parameterized algebraic family refers to Zariski density of its postcritically finite parameters; zero-dimensional subvarieties are allowed.

Built on: Moduli space of rational maps; Postcritically finite map.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ArithmeticDynamics §0.29](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics); [ArithmeticDynamics §6.50](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics).  
Status of the work: planned for ArithmeticDynamics, after §6.5.  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as PCF-special subvariety (Irreducible subvarieties of M_d over C; the finiteness theorem restricts to positive dimension)

### Peano continuum

Also: locally connected continuum.  
A Peano continuum is a locally connected continuum. By the Hahn–Mazurkiewicz theorem these are exactly the nonempty Hausdorff spaces that are continuous images of [0,1].

Built on: Continuum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Gianluca Basso, Alessandro Codenotti, Andrea Vaccaro, *Surfaces and other Peano continua with no generic chains*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0010): as Peano continuum (general)

### Pencil of conics

Also: Linear pencil of conics; Conical pencil; Base points of a pencil.  
A pencil of conics is a one-parameter linear family C_λ = {⟨(B − λA)x, x⟩ = 0} (homogeneously, s⟨Bx, x⟩ + t⟨Ax, x⟩ = 0 with [s : t] ∈ P¹) spanned by two quadratic forms; its basic (base) set is the set of points of ℂP² lying on the complexifications of all members, generically four points.

Built on: Conic.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LefschetzPencilsAndVanishingCycles §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles) (wider).  
Needed by 1 paper (not checked):

- [Alexey Glutsyuk, *On rationally integrable planar dual and projective billiards*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01422-8): as Pencil of conics (real symmetric A, B with B non-degenerate)

### Percolation probability

Also: Percolation function; θ(p); θ_v(p); Density of the infinite cluster.  
For Bernoulli percolation on a graph G and a vertex v, the percolation probability is θ_v(p) = P_p(v ↔ ∞), nondecreasing in p, and the critical parameter is p_c = sup{p : θ_v(p) = 0}, which does not depend on v when G is connected. On transitive graphs θ_v does not depend on v; otherwise one also uses sup_v θ_v or, for uniform statements, inf_v θ_v.

Built on: Open cluster; Bernoulli bond percolation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BernoulliPercolation §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BernoulliPercolation) (narrower).  
Status of the work: planned for BernoulliPercolation, after §4.2.  
Needed by 1 paper (not checked):

- [Philip Easo, Franco Severo, Vincent Tassion, *Counting minimal cutsets and $p_c<1$*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10011): as Percolation probability (θ_v(p) and the uniform version θ*(p) = inf_v θ_v(p))

### Perfect hull of a valued field

Also: perfect closure of a valued field; K^{perf}; K^{1/p^∞}.  
For a valued field (K,v) of characteristic p>0, the valuation extends uniquely to the perfect hull K^{1/p^∞}=⋃_n K^{1/p^n}, by v(x^{1/p^n})=v(x)/p^n. The value group becomes Γ[1/p]={γ/p^n} inside the divisible hull, and the residue field becomes the perfect hull of the residue field.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DefectOfValuedFields §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DefectOfValuedFields); [AxKochenErshov §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AxKochenErshov); [ClassicalAdicEtaleCohomology §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology).  
Status of the work: defined in LocalFieldsRamificationPartII §2.10.  
Needed by 1 paper (not checked):

- [Franziska Jahnke, Konstantinos Kartas, *Beyond the Fontaine-Wintenberger theorem*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1056): as Valuation on a perfect closure (t-adic valuations on F_p(t) and F_p((t)), Γ=ℤ)

### Period matrix of a Riemann surface

Also: Riemann period matrix; normalized period matrix; B.  
For a compact Riemann surface of genus g≥1 with a canonical homology basis and the normalized holomorphic differentials ω_k, the period matrix is B=(∫_(b_j)ω_k)_(j,k). By Riemann’s bilinear relations it is symmetric with positive definite imaginary part. Another convention normalizes ∫_(a_j)ω_k=2πiδ_jk, giving a matrix with negative definite real part.

Built on: Normalized basis of holomorphic differentials; Canonical homology basis.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ComplexCurveModuli §0.3 Genus zero and genus one](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexCurveModuli) (narrower).  
Status of the work: planned for ComplexCurveModuli, after §0.3.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Period matrix (general)

### Period of a homoclinic class

Also: Period of homoclinic class.  
For a hyperbolic saddle periodic orbit O, the homoclinic-class period ℓ(O) is the greatest common divisor of the least periods of all hyperbolic periodic orbits homoclinically related to O. The reference orbit belongs to this family, so the gcd is a positive integer.

Built on: Homoclinic relation; Hyperbolic periodic orbit.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Dynamics beyond Uniform Hyperbolicity.  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Period of homoclinic class (surface saddle homoclinic class)

### Period of an irreducible Markov shift

Also: Period of Markov shift.  
For an irreducible Markov shift with a nonempty family of directed cycles, its period is the greatest common divisor of the positive lengths of all directed closed paths in its presenting graph. Equivalently it is the gcd of positive return lengths to any fixed vertex; period one is the aperiodic case.

Built on: Irreducible Markov shift.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PeriodicNonnegativeMatrices §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PeriodicNonnegativeMatrices) (narrower).  
Status of the work: planned for ClassicalErgodicTheory, after §8.4.  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Period of Markov shift (irreducible countable-state two-sided shift)

### Periodic optimization property

Also: unique periodic maximizing measure; periodic optimization.  
A continuous function f on a compact dynamical system (X,T) has the periodic optimization property if its unique maximizing measure is supported on a periodic orbit. That is, for some periodic-orbit measure m, ∫f dm>∫f dμ for every T-invariant probability μ≠m.

Built on: Maximizing measure; Occupation measure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ClassicalErgodicTheory, after §8.1.  
Needed by 1 paper (not checked):

- [Wen Huang, Oliver Jenkinson, Leiye Xu, Yiwei Zhang, *Typical periodic optimization for dynamical systems: symbolic dynamics*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01411-x): as Periodic optimization property (continuous functions on compact metric systems)

### Permutation model of random regular graphs

Also: random 2d-regular graph (permutation model); random Schreier graph of S_N on N points.  
For d,N≥1 let σ₁,…,σ_d be independent uniform random permutations of {1,…,N}. The permutation model is the random 2d-regular multigraph on {1,…,N}, loops and multiple edges allowed, with adjacency matrix A=Σ_i(P_{σ_i}+P_{σ_i}ᵀ), P_σ the permutation matrix. Its nontrivial spectrum is that of A restricted to the orthogonal complement of the constant vector.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ExpanderGraphsPartII, after §3.2.  
Needed by 1 paper (not checked):

- [Chi-Fang Chen, Jorge Garza-Vargas, Joel A. Tropp, Ramon van Handel, *A new approach to strong convergence*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.4): as Permutation model of random regular graphs (adjacency matrix restricted to {1_N}^⊥)
