# Probability, combinatorics, dynamics & logic: definitions 201 to 300 of 1232

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Pushforward and pullback of currents

Also: Pushforward of a current; Pullback of a current; Push-forward of a current; Direct image of a current; Pushforward of a metric current.  
For a smooth map π: X → Y that is proper on the support of a current T, the pushforward π_*T is defined by ⟨π_*T, φ⟩ = ⟨T, π*φ⟩ for test forms φ on Y. Pullback extends the pullback of smooth forms to positive closed (1,1)-currents under holomorphic maps f: if T = dd^c u locally with u plurisubharmonic and u ∘ f not identically −∞, then f*T = dd^c(u ∘ f), independent of the local potential.

Built on: Current; Plurisubharmonic function; dd^c operator; Positive closed current.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GeometricCurrents §G2. Integer rectifiability, integration, pushforward and slicing](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (narrower); [SingularHermitianMetricsAndL2Methods §2.1 Singular metrics](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods) (narrower).  
Status of the work: planned for ComplexComparisonPartII, after §C5.4.  
Needed by 2 papers (not checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Pushforward of a current (pushforward by smooth maps proper on the support); Pullback of a current (pullback of smooth forms and of positive closed (1,1)-currents with continuous psh potentials by holomorphic maps)
- [Giuliano Basso, Denis Marti, Stefan Wenger, *Geometric and analytic structures on metric spaces homeomorphic to a manifold*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0064): as Pushforward of a metric current (Lipschitz maps, possibly defined only on the support)

### Rotational invariant curve

Also: Essential invariant circle; Invariant rotational curve.  
A rotational invariant curve for a homeomorphism T of an annulus is an embedded essential circle C with T(C)=C, where essential means not null-homotopic in the annulus. If T restricted to C preserves orientation it has a circle rotation number; an orientation of C selects its positive winding convention.

Built on: Rotation number.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (wider).  
Needed by 2 papers (not checked):

- [Misha Bialy, Andrey E. Mironov, *The Birkhoff-Poritsky conjecture for centrally-symmetric billiard tables*, Annals of Mathematics 196 (2022), no. 1](https://doi.org/10.4007/annals.2022.196.1.2): as Rotational invariant curve (billiard invariant circle winding once around the phase cylinder)
- [Illya Koval, *Local strong Birkhoff conjecture and local spectral uniqueness of almost every ellipse*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01397-y): as Invariant caustic curve (the invariant curve of the billiard map formed by one orientation of the trajectories tangent to a convex caustic, a graph over the boundary)

### Saddle connection

On a translation surface (or any flat surface with cone points) a saddle connection is a straight-line segment joining two singular points, possibly equal, with no singular point in its interior. Its holonomy vector is ∫_σ(dx,dy)∈ℝ², its length the Euclidean norm of that vector, and it is horizontal when the vertical component vanishes.

Built on: Translation surface; Holonomy of a translation surface.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MathematicalBilliards §10.4 Directional flows](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards).  
Status of the work: being added to MathematicalBilliards (§10.9) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Saddle connection (translation surfaces, with holonomy vectors)
- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Saddle connection (general, including horizontal saddle connections (zero vertical holonomy))

### Saturated structure

Also: κ-saturated model; Saturated model; Monster model.  
For an infinite cardinal κ, a structure M is κ-saturated if every complete type in finitely many variables over a subset A ⊆ M with |A| < κ that is consistent with the theory of M with constants for A is realized in M. M is saturated if it is |M|-saturated. A monster model of a complete theory is a κ̄-saturated and strongly κ̄-homogeneous model for a very large κ̄, and sets of size < κ̄ are called small.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SaturationAndQuantifierElimination §0.1 Definition](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SaturationAndQuantifierElimination) (narrower).  
Status of the work: planned for SaturationAndQuantifierElimination, after §0.3.  
Needed by 2 papers (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Saturated structure (κ-saturated structures and a monster model; in §§4–5 'small' means cardinality ≤ |L|)
- [Benjamin Castle, *Zilber’s restricted trichotomy in characteristic zero*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1037): as Saturated structure (saturated (|M|-saturated) elementary extensions, used to define Morley rank and one-basedness)

### Shift of finite type

Also: SFT; subshift of finite type; M-step shift of finite type; Subshift of finite type; Edge shift; Topological Markov shift; Σ_Γ; Irreducible subshift of finite type.  
A shift of finite type is a subshift X_F consisting of all sequences in A^ℕ (or A^ℤ) in which no word of a fixed finite set F of forbidden words occurs. It is M-step if F can be chosen with all its words of length M+1. Every SFT is conjugate to a 1-step SFT, which is the vertex shift (topological Markov shift) of a finite directed graph.

Built on: Subshift; Language of a subshift; Countable-state Markov shift.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ClassicalErgodicTheory §8.4 Specification and uniqueness of equilibrium states (Subshifts of finite type.)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Status of the work: planned for ClassicalErgodicTheory, after §8.4.  
Needed by 2 papers (not checked):

- [Wen Huang, Oliver Jenkinson, Leiye Xu, Yiwei Zhang, *Typical periodic optimization for dynamical systems: symbolic dynamics*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01411-x): as Shift of finite type (one-sided, finite alphabet)
- [James Belk, Collin Bleak, Francesco Matucci, Matthew C. B. Zaremsky, *Hyperbolic groups satisfy the Boone–Higman conjecture*, Duke Mathematical Journal 175 (2026), no. 9](https://doi.org/10.1215/00127094-2025-0055): as Subshift of finite type (one-sided edge shifts without isolated points or empty cones); Irreducible subshift of finite type (irreducible in the paper's sense: strongly connected and not a single directed cycle)

### Skew partition

Also: Skew shape; Skew Young diagram; λ/μ.  
A skew partition λ/μ is a pair of integer partitions with μ ⊆ λ (μ_i ≤ λ_i for all i), identified with the skew Young diagram λ ∖ μ; its size is |λ| − |μ|. Different pairs may give the same diagram.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SchurWeyl §7.1 Skew tableaux, jeu de taquin and Knuth equivalence](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SchurWeyl) (same); [SymmetricFunctions §Skew shapes.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions) (same).  
Status of the work: planned for SchurWeyl, after §7.1.  
Needed by 2 papers (not checked):

- [Ben Elias, Dane Miyata, Nicholas Proudfoot, Lorenzo Vecchi, *CATEGORICAL VALUATIVE INVARIANTS OF POLYHEDRA AND MATROIDS*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0065): as Skew partition (general)
- [J. Blasiak, M. Haiman, J. Morse, A. Pun, G. Seelinger, *Dens, nests and the Loehr-Warrington conjecture*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1057): as Skew diagram (French convention, arbitrary integer translates β/α of skew diagrams allowed, with the content c = i − j of a box)

### SL(2,ℝ)-action on a stratum

Also: SL_2(R)-action on a stratum; GL⁺(2,ℝ)-action; affine deformation of a translation surface.  
g∈GL⁺(2,ℝ) acts on a translation surface by post-composing every translation chart with the linear map g of ℝ²≅ℂ; transition translations stay translations. In period coordinates dev(g·q)=g∘dev(q). The action commutes with the mapping class group and descends to each stratum; SL(2,ℝ) preserves area and the unit-area locus.

Built on: Stratum of translation surfaces; Period coordinates.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MathematicalBilliards §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards); [MathematicalBilliards §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 2 papers (not checked):

- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as SL_2(R)-action on a stratum (SL(2,ℝ) on strata)
- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Special linear action on translation surfaces (SL(2,ℝ) acting on translation charts and on ℝ²-valued periods)

### Spherical metric

Also: chordal metric; spherical distance; dist#; chordal distance on the Riemann sphere; Chordal metric; Spherical chordal distance; Chordal distance on the Riemann sphere.  
On the Riemann sphere Ĉ=ℂ∪{∞}, the chordal metric is the Euclidean distance of the images on the unit sphere under inverse stereographic projection, χ(z,w)=2|z−w|/√((1+|z|²)(1+|w|²)) and χ(z,∞)=2/√(1+|z|²); the spherical metric is the geodesic distance of the round unit sphere, with line element 2|dz|/(1+|z|²). The two are bi-Lipschitz equivalent and induce the topology of Ĉ.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [SecondOrderRandomFields §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SecondOrderRandomFields) (narrower).  
Status of the work: planned for ComplexManifolds, after §3.4.  
Needed by 2 papers (not checked):

- [David Martí-Pete, Lasse Rempe, James Waterman, *Eremenko’s conjecture, wandering Lakes of Wada, and maverick points*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1049): as Spherical metric (chordal or spherical version; only the induced uniform structure matters)
- [Behnam Esmayli, Kai Rajala, *Conformal uniformization of domains bounded by quasitripods*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0035): as Chordal metric (normalization of diameter 1)

### Spontaneous magnetization

Also: spontaneous magnetisation.  
For a ferromagnetic spin system, the spontaneous magnetization is m*(β)=lim_(h↓0)E_(β,h)[σ_0], with the infinite-volume state taken before the positive external field is removed. When the plus-phase characterization is available it equals the magnetization of that phase; existence of these limits and equivalence of boundary prescriptions are model-dependent results.

Built on: Gibbs measure.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CurieWeissModel §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CurieWeissModel) (narrower).  
Status of the work: planned for GibbsMeasuresAndTheIsingModel, after §4.3.  
Needed by 2 papers (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Spontaneous magnetization (translation-invariant Ising and scalar ferromagnets)
- [Jian Ding, Yu Liu, Aoteng Xia, *Long range order for three-dimensional random field Ising model throughout the entire low temperature regime*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01283-z): as Spontaneous magnetization (zero-field nearest-neighbour Ising model on ℤ^d, via the plus-boundary-condition limit m*(T)=lim_N μ⁺_{T,Λ_N,0}(σ_o))

### Square lattice

Also: ℤ² lattice graph; square grid.  
The square lattice is the plane graph with vertex set ℤ² and edges between points at Euclidean distance one, its faces being the unit squares. It is bipartite, coloured by the parity of the coordinate sum; rotated and rescaled embeddings are common.

Built on: Plane graph.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [BernoulliPercolation §1.1 The lattice](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BernoulliPercolation) (same); [GibbsMeasuresAndTheIsingModel §5.2 Peierls' argument in two dimensions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GibbsMeasuresAndTheIsingModel) (narrower).  
Status of the work: planned for BernoulliPercolation, after §6.1.  
Needed by 2 papers (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Square lattice (diagonally embedded, rescaled)
- [Jian Ding, Yu Liu, Aoteng Xia, *Long range order for three-dimensional random field Ising model throughout the entire low temperature regime*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01283-z): as Hypercubic lattice (hypercubic lattice ℤ^d with nearest-neighbour (ℓ¹-distance one) edges and boxes Λ_N=[−N,N]^d∩ℤ^d)

### Standard probability space

Also: Lebesgue space; Lebesgue–Rokhlin space; regular probability space; standard Borel probability space; standard non-atomic probability space.  
A probability space (X,ℬ,μ) is standard (a Lebesgue–Rokhlin space) if it is isomorphic modulo null sets to an interval with Lebesgue measure together with at most countably many atoms; it is non-atomic exactly when it is isomorphic mod 0 to ([0,1], Lebesgue). Up to completion this is the same as ℬ being the Borel σ-algebra of a Polish (e.g. compact metrizable) topology with μ a Borel probability.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FactorRigidity §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FactorRigidity); [ClassicalErgodicTheory §0.8 Joinings and relatively independent products](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory).  
Status of the work: being added to ClassicalErgodicTheory (§0.9) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Lebesgue probability space (Borel σ-algebra of a compact metrizable topology with a Borel probability; identities modulo null sets)
- [Marlies Gerber, Philipp Kunde, *Non-classifiability of ergodic flows up to time change*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01312-x): as Standard non-atomic probability space (non-atomic, modelled on [0,1] with Lebesgue measure)

### Stationary measure

Also: μ-stationary measure; μ-stationary probability.  
Let a (semi)group G act measurably on a measurable space X and μ be a probability on G. A probability ν on X is μ-stationary if μ*ν=ν, i.e. ν(A)=∫ν(g⁻¹A)dμ(g) for measurable A, equivalently ∫f dν=∫∫f(gx)dμ(g)dν(x) for bounded measurable f. Invariance under each g is not required; ν is a stationary law of the Markov chain x↦X_n·x.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SubadditiveAndMultiplicativeErgodicTheorems §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SubadditiveAndMultiplicativeErgodicTheorems).  
Status of the work: being added to SubadditiveAndMultiplicativeErgodicTheorems (§6.2b) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (not checked):

- [Richard Aoun, Cagri Sert, *Stationary probability measures on projective spaces 2: The critical case*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0056): as Stationary measure (actions of GL(V) on projective spaces P(V), invariant Borel parts and projective quotients)
- [Anton Gorodetski, Victor Kleptsyn, Grigorii Monakov, *Hölder regularity of stationary measures*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01389-y): as Stationary measure (μ a probability on Diff¹(M) acting on a closed Riemannian manifold M)

### Stratum of translation surfaces

Also: H(r); H(κ); stratum of abelian differentials; moduli space of translation surfaces of type r.  
For g≥1 and integers r₁,…,r_k≥0 with Σr_j=2g−2, the stratum H(r) is the set of translation equivalence classes of compact connected translation surfaces with k labelled singular points of cone angles 2π(r_j+1). It is the quotient H_m(r)/Mod(S,Σ), with the quotient topology and the affine orbifold structure from period coordinates, of complex dimension 2g+k−1.

Built on: Marked translation surface; Period coordinates; Pure mapping class group; Affine orbifold; Translation equivalence.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MathematicalBilliards §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 2 papers (not checked):

- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Stratum of translation surfaces (labelled singularities; H(1,1) and H(0,0))
- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Stratum of translation surfaces (labelled singularities; area-one stratum H(a₁,…,a_k) and its all-area dilation cone, with the period-coordinate orbifold structure)

### Strong asymptotic freeness

Also: Strong convergence; Strong convergence to free Haar unitaries; Strong convergence of unitary representations; Strongly convergent representations; Strong convergence to the regular representation.  
A sequence of d-tuples of random matrices X⁽ⁿ⁾ converges strongly to a d-tuple x in a C*-probability space with faithful trace if it converges in *-distribution to x and moreover ‖P(X⁽ⁿ⁾)‖ → ‖P(x)‖ almost surely for every noncommutative *-polynomial P, equivalently for every such polynomial with matrix coefficients. It is strong asymptotic freeness when x is *-free, e.g. the free Haar unitaries λ(g_i) in the reduced C*-algebra of F_d.

Built on: Asymptotic freeness; Left regular representation.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RandomMatrices §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices); [FreeProbability §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeProbability).  
Status of the work: planned for RandomMatrices, after §6.5.  
Needed by 2 papers (not checked):

- [Charles Bordenave, Benoît Collins, *Strong asymptotic freeness for independent uniform variables on compact groups associated to nontrivial representations*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01259-z): as Strong asymptotic freeness (Haar unitaries in representations of U_n, matrix coefficients, norms on the orthogonal complement of the invariant vectors)
- [Michael Magee, Joe Thomas, *Strongly convergent unitary representations of right-angled Artin groups*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0048): as Strong convergence of unitary representations (convergence to the regular representation of a discrete group)

### Strongly log-concave polynomial

Also: SLC polynomial; Completely log-concave polynomial (homogeneous case); Lorentzian polynomial (homogeneous case).  
A polynomial p ∈ ℝ_{≥0}[x₁, …, x_n] is strongly log-concave if for every multi-index α ∈ ℕ^n, including α = 0, the derivative ∂^α p is log-concave, on the positive orthant in Gurvits's definition and at the point 1 in Anari–Liu–Oveis Gharan–Vinzant. For homogeneous polynomials, strong log-concavity on the orthant coincides with complete log-concavity and with the Lorentzian property of Brändén–Huh.

Built on: Log-concave polynomial.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MatroidHodgeTheory, after §3.2.  
Needed by 2 papers (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Strongly log-concave polynomial (all ∂^α p log-concave at the point 1)
- [Matthew Baker, June Huh, Mario Kummer, Oliver Lorscheid, *Lorentzian polynomials and matroids over triangular hyperfields Part 1: Topological aspects*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10043): as Lorentzian polynomial (homogeneous (Brändén–Huh Lorentzian) case: every partial derivative zero or log-concave on the open positive orthant; zero polynomial included)

### Structural stability

Also: Cᵏ-structural stability; Structurally stable system.  
Given a class of dynamical systems with a topology, such as Cᵏ diffeomorphisms, Cᵏ vector fields, or geodesic flows of Riemannian metrics with the Cᵏ topology on metrics, a member is structurally stable if it has a neighbourhood all of whose members are topologically conjugate to it (for maps) or topologically orbit equivalent to it (for flows). Stability within a restricted class, such as geodesic flows, is weaker than stability among all flows.

Built on: Orbit equivalence of flows; Cᵏ topology; Geodesic flow.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HyperbolicDynamicsAndThermodynamicFormalism §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism).  
Status of the work: planned for a new roadmap: Dynamics beyond Uniform Hyperbolicity.  
Needed by 2 papers (not checked):

- [Gonzalo Contreras, Marco Mazzucchelli, *Proof of the C2-stability conjecture for geodesic flows of closed surfaces*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0010): as Structural stability of a geodesic flow (geodesic flows of smooth metrics on a closed surface, C² topology on metrics, orbit equivalence)
- [Aurélien Alvarez, Bertrand Deroin, *Stabilité structurelle du feuilletage de Jouanolou de degré 2*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00153-x): as Structural stability (degree-d singular holomorphic foliations of P² in the space F_d (analytic topology), up to topological equivalence of foliations)

### Surface tension functional

Also: entropy functional; variational functional I_σ; Entropy functional of a height function; Tiling entropy functional; Surface-tension functional; E(H).  
For a dimer or other height-function model with surface tension σ on the closed slope polygon N and a domain Ω⊆ℝ², the surface tension functional is I_σ(f)=∫_Ω σ(∇f(x))dx on Lipschitz functions f with ∇f∈N almost everywhere and prescribed boundary values. With σ convex, limit shapes minimize it; the entropy convention maximizes ∫(−σ).

Built on: Lozenge entropy density; Tiling slope.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DimerModelsAndLozengeTilings §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings); [DimerModelsAndLozengeTilings §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings).  
Status of the work: planned for a new roadmap: dimer models and lozenge tilings, part II — surface tension, variational limit shapes and phases.  
Needed by 2 papers (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Surface tension functional (Fock-weighted dimers, admissible Lipschitz class with slopes in Δ_S)
- [Amol Aggarwal, Jiaoyang Huang, *Edge Statistics for Lozenge Tilings of Polygons, II: Airy Line Ensemble*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.16): as Entropy functional of a height function (lozenge entropy density σ)

### Symplectomorphism

Also: symplectic diffeomorphism; symplectic map.  
A diffeomorphism φ: (M,ω)→(M′,ω′) of symplectic manifolds is a symplectomorphism if φ*ω′=ω. On a surface, where a symplectic form is an area form, this means preserving area and orientation. Cʳ, C^∞ and real-analytic symplectomorphisms are those of the corresponding regularity.

Built on: Diffeomorphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DGFloer §6.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (wider); [CotangentLagrangian §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/CotangentLagrangian) (narrower); [FukayaTheory §From Tau Ceti](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (same).  
Needed by 2 papers (not checked):

- [Pierre Berger, *Analytic pseudo-rotations*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.3): as Symplectomorphism (smooth and analytic, cylinder and sphere)
- [Andrew Clarke, Jacques Fejoz, Marcel Guardia, *Why are inner planets not inclined?*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00151-z): as Canonical transformation (analytic changes of variables on open collision-free chart domains; action-first ordering of the form in action–angle variables)

### Tangent distribution

Also: continuous distribution; continuous subbundle of the tangent bundle; plane field; invariant distribution.  
A rank-k Cʳ distribution (r≥0) on a smooth manifold X is a choice of k-dimensional subspace E(x)⊆T_xX for each x forming a Cʳ subbundle of TX, i.e. locally spanned by k pointwise independent Cʳ vector fields; r=0 means continuous. It is invariant under a diffeomorphism f if Df_x(E(x))=E(f(x)) for all x. No integrability is assumed.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DifferentialGeometry §4.1 Distributions and frames.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry); [HyperbolicDynamicsAndThermodynamicFormalism §7.1 Hyperbolic sets of diffeomorphisms and Anosov diffeomorphisms](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism).  
Status of the work: planned for DifferentialGeometry, after §4.1.  
Needed by 2 papers (not checked):

- [Danijela Damianović, Ralf Spatzier, Kurt Vinhage, Disheng Xu, *The Zimmer program for partially hyperbolic actions*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n1): as Continuous distribution (continuous (in practice Hölder) subbundles, invariance under diffeomorphisms)
- [Dongchen Li, Dmitry Turaev, *Persistence of heterodimensional cycles*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01255-3): as Continuous vector subbundle (continuous Df-invariant subbundles of T_ΛM over a compact invariant set Λ (stable, unstable, strong bundles))

### Tangent line to a plane curve

Also: Tangent line; Tangent at a nonsingular point; Tangent cone.  
At a nonsingular point p of a plane curve {F = 0} the tangent line is {q : ∇F(p)·(q − p) = 0}, the line through p orthogonal to the gradient. At a singular point the tangent lines are the linear factors of the lowest-degree homogeneous part of F at p (the tangent cone).

Built on: Singular point of a plane curve.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [CanonicalModelsAndGonality §4.5 Multiplicity, tangent cones, ordinary points and nodes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality) (narrower).  
Status of the work: planned for CanonicalModelsAndGonality, after §4.5.  
Needed by 2 papers (not checked):

- [Amol Aggarwal, Jiaoyang Huang, *Edge Statistics for Lozenge Tilings of Polygons, II: Airy Line Ensemble*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.16): as Tangent line to a plane curve (nonsingular points of real curves; slope in ℝ ∪ {∞})
- [Alexey Glutsyuk, *On rationally integrable planar dual and projective billiards*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01422-8): as Projective tangent line (projective tangent line of a C¹ curve or regular holomorphic germ in ℝP² / ℂP²)

### Threshold of an increasing property

Also: Critical probability p_c(F); Median threshold; Threshold.  
For a finite set X and an increasing (upward-closed) family F ⊆ 2^X other than ∅ and 2^X, μ_p(F) = Σ_{S∈F} p^{|S|}(1 − p)^{|X∖S|} is a continuous strictly increasing function of p ∈ [0, 1] from 0 to 1, and the threshold p_c(F) is the unique p with μ_p(F) = 1/2.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BernoulliPercolation, after §2.2.  
Needed by 2 papers (checked):

- [Jinyoung Park, Huy Pham, *A proof of the Kahn–Kalai conjecture*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1028): as Threshold (finite median threshold)
- [Peter Keevash, Noam Lifshitz, Eoin Long, Dor Minzer, *Hypercontractivity for global functions and sharp thresholds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1027): as Critical probability (monotone Boolean functions on the p-biased cube; p_c = inf{p : μ_p(f) ≥ 1/2}, together with t-quantile thresholds inf{p : μ_p(f) ≥ t})

### Topological mixing

A map or flow T on a topological space is topologically mixing if for every pair of nonempty open sets U,V there is a threshold t₀ such that Tᵗ(U)∩V≠∅ for every allowed t≥t₀. Allowed forward times are the nonnegative integers for iterates of a map and the nonnegative reals for a flow, with the relative topology used on an invariant subspace.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [ClassicalErgodicTheory §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower); [HyperbolicDynamicsAndThermodynamicFormalism §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower).  
Status of the work: defined in ClassicalErgodicTheory §5.2.  
Needed by 2 papers (checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Topological mixing (surface diffeomorphism and an iterate on a cyclic component)
- [Masato Tsujii, Zhiyuan Zhang, *Smooth mixing Anosov flows in dimension three are exponentially mixing*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.2): as Topological mixing (smooth real Anosov flow)

### Translation atlas

A translation atlas on an oriented surface away from specified singularities is an atlas of charts into ℂ whose transition maps are z↦z+c on each connected overlap. It determines the globally consistent differential dz there, and an equivalent atlas has the same translation transition property with the original charts.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (same); [MathematicalBilliards §10.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Needed by 2 papers (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Translation atlas (local primitives of a holomorphic one-form away from its zeros)
- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Translation manifold (manifolds of any dimension with charts into a fixed real vector space and translation transitions (Rel leaves))

### Translation flow

Also: Directional flow; Straight-line flow.  
For a translation surface and direction θ, the unit-speed translation flow has local expression z(Fᵗx)=z(x)+te^(iθ) in translation coordinates for as long as the trajectory avoids singularities. For a compact translation surface it defines a measure-preserving flow on the full-area invariant set of trajectories that never hit a singularity in either time direction.

Built on: Flat area measure of a translation surface; Translation atlas; Translation surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §10.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (same).  
Needed by 2 papers (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Translation flow (vertical direction θ=π/2, normalized flat area)
- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Horizontal foliation of a translation surface (horizontal direction; used as the foliation of M∖Σ by its trajectories, with the notions minimal and periodic)

### Translational tiling

Also: translation tiling; tiling equation; A ⊕ F = G; measurable translational tiling; tiling up to null sets.  
Let G be an abelian group and F⊆G. A set A⊆G tiles G by F (A⊕F=G) if every x∈G has exactly one representation x=a+f with a∈A, f∈F, i.e. the translates a+F (a∈A) partition G; F tiles if some such A exists. In a locally compact abelian group with Haar measure, such as ℝᵈ, with a measurable tile Σ of positive finite measure, Λ tiles by Σ if almost every point lies in exactly one translate λ+Σ. Only translations are allowed.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LatticePackingsAndPerfectForms §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LatticePackingsAndPerfectForms).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 2 papers (checked):

- [Rachel Greenfeld, Terence Tao, *A counterexample to the periodic tiling conjecture*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.5): as Translational tiling (nonempty finite tile in a discrete abelian group); Measurable translational tiling (bounded measurable tile in ℝᵈ, modulo null sets)
- [Alexey Garber, *Voronoi conjecture for five-dimensional parallelohedra*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01325-0): as Tiling by translates (a convex polytope (body) tile in ℝ^d: translates cover ℝ^d with pairwise disjoint interiors, equivalent to the modulo-null-sets formulation; face-to-face not required)

### Trapping region

Also: Trapped region; Attracting region; Attracting block; Trapped disk.  
For a continuous map f, an open set U is a trapping region if f(cl U) ⊆ U, and U is trapped by fᵏ if fᵏ(cl U) ⊆ U; for a compact set D the corresponding condition is f(D) ⊆ int D. When cl U is compact, ⋂_{n≥0} fⁿ(cl U) is a compact invariant attracting set.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PoincareBendixson §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PoincareBendixson).  
Status of the work: being added to PoincareBendixson (§2.6) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (checked):

- [Sylvain Crovisier, Enrique Pujals, Charles Tresser, *Mildly dissipative diffeomorphisms of the disk with zero entropy*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a1): as Trapping region (open regions and closed disks trapped by an iterate fᵏ (k ≥ 1) of a disk embedding)
- [Christian Bonatti, Katsutoshi Shinohara, *Aperiodic chain recurrence classes of \(C^{1}\)-generic diffeomorphisms*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01290-0): as Attracting neighborhood (compact attracting neighbourhoods f(A) ⊆ int A, and repelling ones f⁻¹(R) ⊆ int R)

### Triangular lattice

The triangular lattice is the planar graph with vertices indexed by ℤ² and edges of differences ±e₁, ±e₂, ±(e₁+e₂), with the natural triangular faces. It may be drawn equilateral by choosing basis vectors at angle 120°, or sheared with e₁=(1,0), e₂=(0,1), in which the faces are {u,u+e₁,u+e₁+e₂} and {u,u+e₂,u+e₁+e₂}.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same); [DimerModelsAndLozengeTilings §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same).  
Needed by 2 papers (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Triangular lattice (sheared embedding on ℤ² used to specify lozenge types)
- [Amol Aggarwal, Jiaoyang Huang, *Edge Statistics for Lozenge Tilings of Polygons, II: Airy Line Ensemble*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.16): as Triangular lattice (sheared embedding on ℤ² with edges to (x+1,y), (x,y+1), (x+1,y+1))

### Triangulation of a polytope

Also: Triangulation; Lattice triangulation; Unimodular triangulation.  
A triangulation of a polytope P is a polyhedral subdivision of P all of whose cells are simplices. In point-configuration conventions the vertices of the simplices are taken from a prescribed finite set A ⊆ P, possibly including points other than vertices of P. A lattice triangulation uses only lattice points, and a unimodular triangulation is one all of whose (maximal) simplices are unimodular.

Built on: Polyhedral subdivision; Unimodular simplex; Lattice polytope.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [UnimodularTriangulationsAndKnudsenMumfordWaterman §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/UnimodularTriangulationsAndKnudsenMumfordWaterman) (same); [ConeComplexesAndSubdivisions §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConeComplexesAndSubdivisions) (narrower).  
Status of the work: planned for ConeComplexesAndSubdivisions, after §9.3.  
Needed by 2 papers (checked):

- [Spencer Backman, Gaku Liu, *A regular unimodular triangulation of the matroid base polytope*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0015): as Triangulation (extra vertices allowed; lattice triangulations); Unimodular triangulation (unimodular triangulations)
- [Karim A. Adiprasito, Igor Pak, *All triangulations have a common stellar subdivision*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01423-7): as Triangulation (triangulations of an arbitrary geometric polyhedral complex Q (same support, each simplex in a cell), with vertices anywhere in |Q|); Triangulation with vertices in a subfield (triangulations whose vertices have all coordinates in a subfield K ⊆ ℝ)

### Uniform matroid

Also: U_{r,n}.  
For a finite set E and 0 ≤ r ≤ |E|, the uniform matroid U_{r,E} has as bases all r-element subsets of E, so its independent sets are the subsets of size at most r; U_{r,n} denotes the case E = [n].

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MatroidKazhdanLusztigPolynomials §3.1 Uniform coefficient recursion](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MatroidKazhdanLusztigPolynomials) (narrower).  
Status of the work: planned for MatroidKazhdanLusztigPolynomials, after §3.1.  
Needed by 2 papers (checked):

- [Ben Elias, Dane Miyata, Nicholas Proudfoot, Lorenzo Vecchi, *CATEGORICAL VALUATIVE INVARIANTS OF POLYHEDRA AND MATROIDS*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0065): as Uniform matroid (general)
- [Matthew Baker, June Huh, Mario Kummer, Oliver Lorscheid, *Lorentzian polynomials and matroids over triangular hyperfields Part 1: Topological aspects*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10043): as Uniform matroid (U_{d,n} on [n], 0 ≤ d ≤ n)

### Uniformly definable family

Also: Uniform family of definable sets.  
In a fixed first-order language, a formula φ(x;y) with fixed finite tuples of object variables x and parameter variables y defines in each structure M the family of fibers φ(M;b) = {a ∈ M^|x| : M ⊨ φ(a;b)}. A prescribed family is uniformly definable over a class of structures when the same formula, with a specified parameter domain in each structure, gives exactly that family in every structure of the class. Allowing an empty fiber or restricting the parameters is part of the stated convention.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [LogicAndDefinabilityInNumberTheoryPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheoryPartII) (narrower).  
Status of the work: planned for LogicAndDefinabilityInNumberTheory, after §0.2.  
Needed by 2 papers (not checked):

- [Philip Dittmann, Florian Pop, *Characterizing finitely generated fields by a single field axiom*, Annals of Mathematics 198 (2023), no. 3](https://annals.math.princeton.edu/2023/198-3/p04): as Uniformly definable family (Valuation-ring families across the specified class of fields of each fixed Kronecker dimension d; an empty fiber is permitted)
- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Definable family (a single structure: family {D_b : b ∈ Y} of fibres of an A-definable D ⊆ X×Y over an A-definable parameter set Y, members may repeat)

### Unramified extension

Also: Everywhere unramified extension.  
For a finite separable extension L/K of global fields, unramifiedness at a nonarchimedean place v means that every place w above v has ramification index e(w/v) = 1 and separable residue field extension. At a real place it means that every extending place is real, while a complex place imposes no further condition; everywhere unramified means unramified at all places under this convention. An algebraic separable extension, possibly infinite, is unramified at specified places if every finite intermediate extension is unramified there.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [LocalFieldsRamificationPartII §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalFieldsRamificationPartII); [AbhyankarLemma §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbhyankarLemma) (narrower).  
Status of the work: planned for NumberFieldArithmetic, after §1.2.  
Needed by 2 papers (not checked):

- [Yuan Liu, Melanie Matchett Wood, David Zureick-Brown, *A predicted distribution for Galois groups of maximal unramified extensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/237-1): as Unramified extension (Finite and infinite global extensions, with no complexification of real places)
- [Franziska Jahnke, Konstantinos Kartas, *Beyond the Fontaine-Wintenberger theorem*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1056): as Unramified valued-field extension (finite extensions of henselian (possibly non-discretely) valued fields: k_L/k_K separable and [L:K]=[k_L:k_K])

### Upper density along a Følner sequence

Also: upper density with respect to Φ; d̄_Φ; Følner density.  
For a Følner sequence Φ=(Φ_K) in a countable cancellative semigroup S and A⊆S, d̄_Φ(A)=limsup_K |A∩Φ_K|/|Φ_K|∈[0,1]; d_Φ(A) denotes the limit when it exists. For Φ_K={1,…,K} in (ℕ,+) this is the usual upper asymptotic density.

Built on: Følner sequence.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ArithmeticStatisticsPartI §Relative density.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartI) (narrower).  
Status of the work: being added to ClassicalErgodicTheory (§2.5a) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (checked):

- [Nikos Frantzikinakis, Oleksiy Klurman, Joel Moreira, *Partition regularity of Pythagorean pairs*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.27): as Upper density along a Følner sequence (multiplicative Følner sequences in (ℕ,×))
- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Upper density (ℤ^d with centred boxes [−N,N]^d (the paper's symbol is undefined; upper Banach density is the alternative reading))

### Vector matroid

Also: row matroid; linear matroid; represented matroid; M[A]; Representable matroid; Linear matroid; Matroid representable over a field; Binary matroid; Ternary matroid.  
For a matrix A over a field F whose rows (or columns) are indexed by a finite set E, the vector matroid M[A] has ground set E, and I⊆E is independent iff the rows indexed by I are linearly independent. Repeated rows stay distinct elements, and zero rows are loops. A matroid is F-representable if it is isomorphic to some M[A].

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TuttePolynomialAndArrangements §1.4 Universality](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TuttePolynomialAndArrangements).  
Status of the work: planned for TuttePolynomialAndArrangements, after §3.1.  
Needed by 2 papers (checked):

- [Dániel Garamvölgyi, Tibor Jordán, Csaba Király, Soma Villányi, *Highly connected orientations from edge-disjoint rigid subgraphs*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.4): as Row matroid (row version, repeated and zero rows kept as separate elements)
- [Matthew Baker, June Huh, Mario Kummer, Oliver Lorscheid, *Lorentzian polynomials and matroids over triangular hyperfields Part 1: Topological aspects*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10043): as Representable matroid (general, with binary and ternary cases)

### Vertex-transitive graph

Also: vertex-homogeneous graph.  
A graph is vertex-transitive if its automorphism group acts transitively on vertices: for all u, v some automorphism maps u to v. Such a graph is regular.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [GraphSymmetryAndCayleyGraphs §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphSymmetryAndCayleyGraphs) (same); [GraphSymmetryAndCayleyGraphs §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphSymmetryAndCayleyGraphs) (same).  
Needed by 2 papers (checked):

- [Philip Easo, Tom Hutchcroft, *Supercritical percolation on finite transitive graphs I: Uniqueness of the giant component*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0066): as Vertex-transitive graph (finite simple connected graphs)
- [Daniel Contreras, Sébastien Martineau, Vincent Tassion, *Supercritical percolation on graphs of polynomial growth*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0032): as Vertex-transitive graph (infinite connected locally finite transitive graphs (of polynomial growth))

### Virasoro conformal block

Also: Spherical conformal block; Four-point conformal block; s-channel conformal block.  
Virasoro conformal blocks are the chiral functions fixed by Virasoro symmetry alone, built from Verma modules of central charge c with invertible Shapovalov forms. The spherical four-point s-channel block is z^{Δ−Δ₁−Δ₂}Σ_N β_N z^N with β_N as in the text. The torus one-point block with external weight Δ_ext and internal weight Δ is q^{Δ−c/24}Σ_N q^N Σ_{|ν|=|ν′|=N} (G_Δ^{(N)})^{-1}(ν,ν′)⟨L_{−ν′}v_Δ, Φ_{Δ_ext}(1)L_{−ν}v_Δ⟩/⟨v_Δ,Φ_{Δ_ext}(1)v_Δ⟩, the normalized trace of q^{L_0−c/24}Φ_{Δ_ext}(1) over the Verma module. Nome conventions vary (q=e^{2πiτ} or e^{iπτ}).

Built on: Shapovalov form; Verma module; Conformal weight; Central charge.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VertexOperatorAlgebrasAndTensorCategories, after Layer 5.  
Needed by 2 papers (checked and corrected):

- [Colin Guillarmou, Antti Kupiainen, Rémi Rhodes, Vincent Vargas, *Conformal bootstrap in Liouville theory*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a2): as Virasoro conformal block (Liouville central charge, internal weight Δ_{Q+iP}, leading power excluded; convergence for |z|<1 for almost every P)
- [Promit Ghosal, Guillaume Remy, Xin Sun, Yi Sun, *Probabilistic conformal blocks for Liouville CFT on the torus*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0031): as 1-point toric conformal block (torus one-point block F^α_{γ,P}(q) of central charge 1+6Q², external weight (α/2)(Q−α/2), internal weight (Q²+P²)/4, nome q=e^{iπτ}; defined in the paper through the AGT formula as an η-power times the Nekrasov partition function)

### Walsh stochastic integral

Also: Walsh integral; Itô integral against space-time white noise; Integral with respect to the Brownian sheet.  
Given space-time white noise ξ on ℝ_+ × ℝ^d with filtration ℱ_t generated by ξ on [0,t] × ℝ^d, the Walsh integral ∫∫ G(s,y) ξ(ds,dy) is defined for predictable random fields G with E∫∫G² < ∞. On simple fields Σ g_{ij} 1_{(t_i,t_{i+1}]×A_j}, with g_{ij} bounded and ℱ_{t_i}-measurable, it is Σ g_{ij} ξ((t_i,t_{i+1}] × A_j), and it is extended by the Itô isometry E(∫∫Gξ)² = E∫∫G² ds dy.

Built on: Gaussian white noise.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for WienerChaosAndMalliavinCalculus, after §7.2.  
Needed by 2 papers (checked):

- [Jeremy Quastel, Alejandro Ramírez, Bálint Virág, *KPZ fluctuations in the planar stochastic heat equation*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0058): as Walsh stochastic integral (d = 1, simple fields on space-time rectangles; agrees with the Skorokhod integral on such integrands)
- [Guillaume Barraquand, Ivan Corwin, Zongrui Yang, *Stationary measures for integrable polymers on a strip*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01277-x): as Itô integral (integration against space-time white noise on ℝ_+ × [0,L], with localization to locally square-integrable predictable integrands)

### Wandering domain

Also: wandering open set; wandering domain of a homeomorphism.  
For a homeomorphism f of a space X, a domain (connected open set) U is wandering if fⁿ(U)∩U=∅ for every n≠0, equivalently its iterates fⁿ(U), n∈ℤ, are pairwise disjoint. In holomorphic dynamics a wandering domain instead means a Fatou component whose forward images are pairwise distinct Fatou components.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AdicSpaces §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/AdicSpaces).  
Status of the work: being added to ArithmeticDynamics (§2.28a) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (checked):

- [Sergei Merenkov, *On a question of Kwakkel and Markovic on existence of wandering domains with bounded geometry*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0072): as Wandering domain (surface homeomorphisms; topological, not holomorphic, sense)
- [David Martí-Pete, Lasse Rempe, James Waterman, *Eremenko’s conjecture, wandering Lakes of Wada, and maverick points*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1049): as Wandering domain (holomorphic sense: Fatou component of a transcendental entire function that is not eventually periodic); Escaping wandering domain (escaping wandering domain: holomorphic wandering domain contained in the escaping set I(f)); Oscillating wandering domain (oscillating wandering domain: holomorphic wandering domain contained in the bungee set BU(f))

### Warm start

Also: M-warm initial distribution.  
A probability distribution Q₀ is M-warm with respect to a probability π (typically the stationary law of a Markov chain) if Q₀(S)≤Mπ(S) for every measurable S, equivalently Q₀≪π with ‖dQ₀/dπ‖_∞≤M.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MarkovChainMixing, after §1.3.  
Needed by 2 papers (checked):

- [Yin Tat Lee, Santosh S. Vempala, *Eldan’s stochastic localization and the KLS conjecture: Isoperimetry, concentration and mixing*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.2): as Warm start (general)
- [Yuansi Chen, Ronen Eldan, *Localization schemes: A framework for proving mixing bounds for Markov chains*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0063): as Warm start (B = exp(O(n)) warm starts)

### Well-founded tree

A well-founded tree, in the finite-level tree convention, is an order-theoretic tree with no infinite branch, equivalently no sequence x₀<x₁<x₂<⋯. Equivalently its reverse tree order is a well-founded relation; this concerns increasing chains, since the predecessor order is already well-founded by the tree axioms.

Built on: Order-theoretic tree.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [CountableStructureSpaces §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableStructureSpaces) (same).  
Status of the work: defined in CountableStructureSpaces (Conventions).  
Needed by 2 papers (not checked):

- [Gianluca Paolini, Saharon Shelah, *Torsion-free abelian groups are Borel complete*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.4): as Well-founded tree (countable finite-level trees on ω)
- [Marlies Gerber, Philipp Kunde, *Non-classifiability of ergodic flows up to time change*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01312-x): as Ill-founded tree (trees on ℕ (subsets of ℕ^{<ℕ} closed under initial segments); the complementary notion: ill-founded = has an infinite branch)

### Wigner matrix

Also: Real symmetric Wigner matrix; Symmetric iid-entry random matrix; Sym_n(ζ).  
A real symmetric Wigner matrix of size n is a random symmetric matrix A whose entries on and above the diagonal are independent and centered, the off-diagonal ones identically distributed with variance one and the diagonal ones with a fixed law, and A_ji = A_ij. It is often normalized by n^{−1/2}; the ensemble Sym_n(ζ) takes all entries on and above the diagonal i.i.d. with one law ζ.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [RandomMatrices §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices) (wider); [RandomMatrices §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices) (wider).  
Needed by 2 papers (checked):

- [Marcelo Campos, Matthew Jenssen, Marcus Michelen, Julian Sahasrabudhe, *The least singular value of a random symmetric matrix*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2023.29): as Wigner matrix (unnormalized; all upper entries including the diagonal i.i.d. with a mean-zero variance-one law ζ)
- [Marcelo Campos, Matthew Jenssen, Marcus Michelen, Julian Sahasrabudhe, *The singularity probability of a random symmetric matrix is exponentially small*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1042): as Random symmetric sign matrix (Sym_n(ζ) with ζ Rademacher (±1 with probability 1/2), diagonal entries also random signs; uniform measure on symmetric ±1 matrices)

### Zariski closure

Also: algebraic hull; Zariski hull.  
For a subset S of affine space kⁿ over a field k, its Zariski closure is the common zero set of all polynomials over k vanishing on S, the smallest Zariski-closed set containing S. In GL_n(k) one takes the closure in the induced topology of {det≠0}, and in projective space one uses homogeneous polynomials. The Zariski closure of a subsemigroup of GL_n(k) is a subgroup.

Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [Neuromanifolds §4.1 Zariski closure, neurovariety and algebraic image](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Neuromanifolds); [ArithmeticGaloisRepresentations §7.6 Zariski closures, strong irreducibility, projective lifting](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations).  
Status of the work: planned for GroupSchemesOverABase, after §4.6.  
Needed by 2 papers (checked):

- [Richard Aoun, Cagri Sert, *Stationary probability measures on projective spaces 2: The critical case*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0056): as Zariski closure (real Zariski closure in ℝⁿ, GL(V) and P(V)); Algebraic hull (algebraic hull H_μ: Zariski closure in GL(V) of the closed semigroup generated by supp μ)
- [Ian D. Morris, Cagri Sert, *Projections of self-affine fractals*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01439-z): as Real algebraic subvariety of the Grassmannian (Zariski-closed (real algebraic) subsets of the real Grassmannian Gr(k,d), cut out by homogeneous polynomials in Plücker coordinates); Zariski closure of a semigroup of matrices (Zariski closure in GL_d(ℝ) of the semigroup generated by finitely many matrices, a real algebraic group, and its Zariski identity component)

### Zermelo–Fraenkel set theory

Also: ZF; ZFC; ZF+DC.  
The first-order theory in the language {∈} with the axioms of extensionality, empty set, pairing, union, power set, infinity and foundation, and the schemes of separation and replacement; ZFC adds the axiom of choice. A model is a structure (M,E), often a transitive class with E=∈, and extensions such as ZF+AD+DC_ℝ add further axioms over ZF.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [Forcing §Layer 4: Material grounds, names, and the forcing theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Forcing) (narrower).  
Status of the work: planned for Forcing, after Layer 4.  
Needed by 2 papers (checked):

- [Dominik Adolf, Grigor Sargsyan, Nam Trang, Trevor M. Wilson, Martin Zeman, *Ideals and strong axioms of determinacy*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1041): as Zermelo–Fraenkel set theory (ZF without choice (for determinacy models) and ZFC)
- [J. P. Aguilera, *The metamathematics of separated determinacy*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01322-3): as ZFC (statements of provability in ZFC)

### (C, α)-good function

Also: good function; Kleinbock–Margulis good function.  
For C,α>0 and an interval (more generally an open subset) U of ℝ^d, a function f is (C,α)-good on U if for every ball B⊆U and every ε>0, Leb({t∈B: |f(t)|<ε})≤C(ε/sup_B|f|)^α·Leb(B). Polynomials of degree at most k in one variable are (C_k,1/k)-good on ℝ for a constant C_k depending only on k.

Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings). Places: [GeometryOfNumbersAndQuadraticArithmetic §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (wider).  
Status of the work: defined in GeometryOfNumbersAndQuadraticArithmetic §4.2.  
Needed by 1 paper (not checked):

- [Michael Bersudsky, Nimish A. Shah, Hao Xing, *Equidistribution of polynomially bounded o-minimal curves in homogeneous spaces*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0033): as (C, α)-good function (functions on a tail [T₀,∞), multiplied form for a zero supremum)

### (j,ℓ)-configuration

Also: Brown–Erdős–Sós configuration; (v,e)-configuration.  
In a 3-uniform hypergraph (triple system), a (j, ℓ)-configuration is a set of ℓ triples whose union has at most j vertices, and the system contains one if some ℓ of its triples span at most j vertices. The configurations with ℓ = j − 2 are those in Erdős's notion of girth, and analogous notions exist for r-uniform hypergraphs.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SteinerTripleSystemsAndQuasigroups, after §1.2.  
Needed by 1 paper (not checked):

- [Matthew Kwan, Ashwin Sah, Mehtaab Sawhney, Michael Simkin, *High-girth Steiner triple systems*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.4): as (j,l)-configuration (triple systems, mainly ℓ=j−2)

### (n,d,λ)-graph

Also: (n,d,λ)-graph of Alon; Spectral pseudorandom graph; Spectral expander.  
An (n,d,λ)-graph is a d-regular simple graph on n vertices whose second largest absolute eigenvalue λ(G) is at most λ. By the expander mixing lemma, λ much smaller than d forces edge counts between vertex sets close to those of a random graph.

Built on: Second largest absolute eigenvalue of a regular graph.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [QuasirandomGraphs §1.3 Eigenvalues](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuasirandomGraphs) (wider).  
Status of the work: defined in QuasirandomGraphs §1.3.  
Needed by 1 paper (not checked):

- [Nemanja Draganić, Richard Montgomery, David Munhá Correia, Alexey Pokrovskiy, Benjamin Sudakov, *Hamiltonicity of expanders: optimal bounds and applications*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10039): as (n, d, λ)-graph (general)

### A priori bounds

Also: Complex a priori bounds; Beau bounds; Eventually universal a priori bounds.  
An infinitely renormalizable quadratic-like map f has a priori (complex) bounds if there is ε > 0 with mod(Rⁿf) ≥ ε for every n ≥ 1, mod being the modulus of the renormalized germs. A class of such maps has beau bounds if there is μ > 0 such that for every ν > 0 there is N(ν) with mod(Rⁿf) ≥ μ for all n ≥ N(ν) and all maps f in the class with mod(f) ≥ ν.

Built on: Infinitely renormalizable map; Modulus of a quadratic-like map; Feigenbaum map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: renormalization of interval maps, quadratic-like maps and dissipative disc maps.  
Needed by 1 paper (not checked):

- [Dzmitry Dudko, Mikhail Lyubich, *MLC at Feigenbaum points*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.2): as A priori bounds (single infinitely renormalizable map: mod(Rⁿf) ≥ ε at every depth); Beau bounds (beau bounds for Feigenbaum maps of type p̄: μ depends only on p̄, N on p̄ and ν)

### Abel–Jacobi map

Also: Abel map; Abel–Jacobi embedding.  
For a compact Riemann surface R with base point P₀ and normalized holomorphic differentials ω₁,…,ω_g, the Abel–Jacobi map sends P to (∫_(P₀)^P ω_k)_k modulo the period lattice, a holomorphic map R→J(R) independent of the path; it extends additively to divisors, and changing P₀ translates it.

Built on: Jacobian variety; Normalized basis of holomorphic differentials.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [JacobianChallenge §F.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallenge) (narrower).  
Status of the work: planned for ComplexCurveModuli, after §0.1f.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Abel–Jacobi map (general)

### Absolutely continuous invariant probability measure

Also: acip; acim; invariant density; SRB measure of an expanding map.  
For a measurable map f of a manifold (or interval, circle) with Lebesgue or Riemannian volume m, an absolutely continuous invariant probability measure (acip) is an f-invariant probability μ with μ≪m. Its density ρ=dμ/dm is an invariant density, a fixed point of the transfer (Perron–Frobenius) operator. For a C² expanding map of a compact manifold an acip exists and is unique and ergodic, with positive density (smooth when f is), and it is the SRB measure of f.

Built on: Transfer operator; Expanding map of the circle; SRB measure.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HyperbolicDynamicsAndThermodynamicFormalism §11.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism).  
Status of the work: planned for a new roadmap: Dynamics beyond Uniform Hyperbolicity.  
Needed by 1 paper (not checked):

- [Giovanni Canestrari, Carlangelo Liverani, Stefano Olla, *Heat equation from a deterministic dynamics*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01429-1): as Absolutely continuous invariant probability measure (smooth expanding circle maps; unique acip with density ρ_*)

### Absolutely continuous spectrum

Also: Purely absolutely continuous spectrum; Absolutely continuous subspace.  
For a self-adjoint operator H with projection-valued spectral measure E, the absolutely continuous subspace consists of the vectors u whose spectral measure ⟨u, E(·)u⟩ is absolutely continuous with respect to Lebesgue measure on ℝ, and the absolutely continuous spectrum is the spectrum of H restricted to it. H has purely absolutely continuous spectrum if this subspace is the whole Hilbert space, so no point or singular continuous part remains.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchrodingerOperatorsAndSpectralTypes §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchrodingerOperatorsAndSpectralTypes) (same); [SchrodingerOperatorsAndSpectralTypes §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchrodingerOperatorsAndSpectralTypes) (same).  
Needed by 1 paper (not checked):

- [Colin Guillarmou, Antti Kupiainen, Rémi Rhodes, Vincent Vargas, *Conformal bootstrap in Liouville theory*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a2): as Absolutely continuous spectrum (purely absolutely continuous spectrum of a self-adjoint operator)

### Abstract simplicial complex

Also: Simplicial complex; Downward-closed set family.  
An abstract simplicial complex on a finite vertex set V is a family of subsets of V, its faces, closed under taking subsets; here the empty face is included. Conventionally a face with k vertices has dimension k − 1.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Regularity §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Regularity) (same).  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Simplicial complex (finite vertex set with the empty face; faces indexed by size k rather than dimension k−1)

### Access structure

Also: Monotone access structure; Connected access structure.  
An access structure on a finite set P of participants is a family Γ of subsets of P, the authorized sets, that is monotone: A ∈ Γ and A ⊆ B ⊆ P imply B ∈ Γ. It is determined by its minimal authorized sets and is connected if every participant lies in some minimal authorized set.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [InformationTheoreticCryptography §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InformationTheoreticCryptography) (narrower).  
Status of the work: planned for InformationTheoreticCryptography, after §2.1.  
Needed by 1 paper (not checked):

- [Lukas Kühne, Geva Yashfe, *On entropic and almost multilinear representability of matroids*, Duke Mathematical Journal 175 (2026), no. 8](https://doi.org/10.1215/00127094-2025-0047): as Access structure (general, with connectedness)

### Accessibility

Also: accessible partially hyperbolic diffeomorphism; accessibility class; su-path; accessible collection of foliations.  
For finitely many foliations ℱ₁,…,ℱ_r of a manifold X, two points are in the same accessibility class if a path joins them that is a finite concatenation of arcs, each in a single leaf of some ℱ_i. The collection is accessible if there is a single class. A partially hyperbolic diffeomorphism is accessible if {Wˢ,Wᵘ} is accessible, i.e. any two points are joined by an su-path; this depends on the chosen splitting.

Built on: Strong stable foliation; Foliation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HyperbolicDynamicsAndThermodynamicFormalism, after §8.7.  
Needed by 1 paper (not checked):

- [Danijela Damianović, Ralf Spatzier, Kurt Vinhage, Disheng Xu, *The Zimmer program for partially hyperbolic actions*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n1): as Accessibility (collections of (coarse Lyapunov / stable-unstable) foliations, relative to a prescribed centre)

### Ad-invariant inner product

Also: invariant inner product on a Lie algebra; adjoint-invariant inner product; bi-invariant metric.  
For a Lie group G with Lie algebra 𝔤, an Ad-invariant inner product is a positive definite symmetric bilinear form on 𝔤 with ⟨Ad_g x,Ad_g y⟩=⟨x,y⟩ for all g∈G; differentiating gives ⟨[z,x],y⟩=−⟨x,[z,y]⟩. Such inner products exist for compact G (average any inner product over Haar measure) and correspond to bi-invariant Riemannian metrics on G; for compact semisimple G the negative of the Killing form is one.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [YangMillsConnectionsAndCaloricGauge §Structure group.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge) (narrower).  
Status of the work: defined in YangMillsConnectionsAndCaloricGauge.  
Needed by 1 paper (not checked):

- [Ajay Chandra, Ilya Chevyrev, Martin Hairer, Hao Shen, *Stochastic quantisation of Yang–Mills–Higgs in 3D*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01264-2): as Ad-invariant inner product on a Lie algebra (compact Lie group G; fixes the norms, the white-noise covariance and the map B)

### Additive envelope

Also: Rational linear additive envelope; Additive closure; Matrix category Mat(C).  
For a k-linear category C over a field k, its additive envelope Mat(C) has objects the finite formal direct sums (tuples) of objects of C and morphisms the matrices of morphisms of C, with matrix composition; it is universal among k-linear functors from C to additive k-linear categories. For an arbitrary category one first forms the free k-linear category kC, whose Hom spaces have the original Hom sets as bases.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [KhovanovHomology §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KhovanovHomology); [PivotalSpherical §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PivotalSpherical); [SpidersAndWebs §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpidersAndWebs).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Ben Elias, Dane Miyata, Nicholas Proudfoot, Lorenzo Vecchi, *CATEGORICAL VALUATIVE INVARIANTS OF POLYHEDRA AND MATROIDS*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0065): as Rational linear additive envelope (k = ℚ, applied to an arbitrary category: free linearisation then additive envelope)

### Adelic metrized line bundle

Also: Adelic line bundle; Adelic metric.  
An adelic metrized line bundle L̄ on a projective variety X over a number field K is a line bundle L together with, for every place v, a continuous metric ‖·‖_v on L over X_v^an, compatible with complex conjugation at real places, such that for all but finitely many v the metrics are induced by one model of L over the ring of integers. Tensor products, powers, pullbacks and ℚ-line bundles carry induced adelic metrics.

Built on: Berkovich analytification; Model metric; Model of a variety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeightsRationalPointsAndObstructions §5.17b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (same); [ArakelovGeometryAndAbelianHeightsPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (wider); [ArithmeticDynamics §4.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Adelic metrized line bundle (continuous metrics at all places, model metrics at almost all finite places)

### Adjacency tensor of a hypergraph

Also: Adjacency tensor; Symmetric diagonal-vanishing tensor; S_{n,r}; A_{n,r}.  
The adjacency tensor of an r-uniform (possibly weighted) hypergraph H on [n] is the symmetric array A_H: [n]^r → ℝ with A_H(i₁,…,i_r) equal to the weight of {i₁,…,i_r} (1 or 0 if unweighted) when the coordinates are distinct, and 0 when two coordinates agree. The weighted hypergraphs with weights in [0,1] form the convex hull of the adjacency tensors of hypergraphs.

Built on: Weighted hypergraph.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings).  
Status of the work: planned for Regularity, after §0.1.  
Needed by 1 paper (not checked):

- [Nicholas A. Cook, Amir Dembo, Huy Tuan Pham, *Regularity method and large deviation principles for the Erdős–Rényi hypergraph*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0029): as Adjacency tensor (unnormalised; spaces S_{n,r} (symmetric, diagonal-vanishing), A_{n,r} (Boolean), J_{n,r} (complete) and Q_{n,r} (convex hull))

### Admissible height function

Also: Asymptotic height function; Adm(R; h); Admissible function.  
For a planar tiling model whose height functions have slopes in a closed convex polygon N (for lozenges a triangle), an admissible height function on a domain R ⊆ ℝ² is a Lipschitz function H on the closure of R with ∇H(z) ∈ N for almost every z; Adm(R; h) is the set of those with boundary values h. These are the possible limits of rescaled discrete height functions.

Built on: Tiling height function; Tiling slope.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DimerModelsAndLozengeTilings §10.3 The lattice side of Aggarwal's universality theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings).  
Status of the work: planned for a new roadmap: dimer models and lozenge tilings, part II — surface tension, variational limit shapes and phases.  
Needed by 1 paper (not checked):

- [Amol Aggarwal, Jiaoyang Huang, *Edge Statistics for Lozenge Tilings of Polygons, II: Airy Line Ensemble*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.16): as Admissible height function (lozenges on a simply connected open R; slope triangle {0 ≤ s ≤ 1, t ≤ 0, s + t ≥ 0}, 1-Lipschitz)

### Affine dimension of a set

Also: dim A; dimension of a finite subset of a lattice; dimension of the affine span.  
For a nonempty subset A of a real affine space, e.g. A⊆ℤᴰ⊆ℝᴰ, dim A is the dimension of its affine span, i.e. of the linear span of A−A; a point has dimension 0. For A⊆ℤᴰ it equals the rank of the subgroup generated by A−A.

Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings).  
Needed by 1 paper (not checked):

- [W. T. Gowers, Ben Green, Freddie Manners, Terence Tao, *On a conjecture of Marton*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.5): as Dimension of a finite subset of a lattice (finite nonempty A⊆ℤᴰ)

### Affine general position

Also: general position; points in general position.  
A finite set X⊆ℝ^d is in general position if every subset of at most d+1 of its points is affinely independent; for |X|≥d+1 this means that no d+1 points lie on a common affine hyperplane. Stronger variants (e.g. no d+2 points on a sphere) are used elsewhere.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HellyTypeTheoremsAndPiercing, after Conventions.  
Needed by 1 paper (not checked):

- [Cosmin Pohoata, Dmitrii Zakharov, *Convex polytopes from fewer points*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0034): as General position (finite sets with |X|≥d+1)

### Affine geodesic

Also: affine geodesic flow; maximal domain Dom(q,v).  
In a manifold with an affine structure (an atlas with affine transition maps), an affine geodesic is a path γ: I→M on an open interval that is linear, t↦a+tv, in every affine chart. For each point q and tangent vector v there is a unique maximal one with γ(0)=q, γ′(0)=v, defined on an open interval Dom(q,v)∋0, which need not be all of ℝ.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 1 paper (not checked):

- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Affine geodesic (in H_m and strata via period coordinates)

### Affine invariant submanifold

Also: affine invariant manifold; affine invariant subvariety; invariant subvariety; SL(2,ℝ)-orbit closure; linear suborbifold.  
An affine invariant submanifold of a stratum of translation surfaces is a closed subset ℳ that is the image of a properly immersed connected manifold which in period coordinates is locally an open subset of a complex-linear subspace W⊆H¹(S,Σ;ℂ) cut out by linear equations with real coefficients, and that is invariant under GL⁺(2,ℝ); its unit-area part ℳ₁ is closed and SL(2,ℝ)-invariant. Self-intersections of the immersion are allowed, and W (with Rel part W∩R) is its tangent space on the regular locus. By Eskin–Mirzakhani–Mohammadi the unit-area parts are exactly the SL(2,ℝ)-orbit closures, each carrying its flat measure.

Built on: Stratum of translation surfaces; Period coordinates; SL(2,ℝ)-action on a stratum; Rel subspace.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 1 paper (not checked):

- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Affine invariant manifold (SL(2,ℝ)-orbit closures in unit-area strata, with all-area cone and Rel tangent part)

### Affine lattice

Also: grid; translated lattice; affine unimodular lattice; space ASL_d(ℝ)/ASL_d(ℤ).  
An affine lattice (grid) in ℝᵈ is a translate Λ+v of a full lattice Λ; it is unimodular if Λ has covolume 1. The space of unimodular affine lattices is identified with ASL_d(ℝ)/ASL_d(ℤ) via (g,v)↦gℤᵈ+v, and maps onto the space of unimodular lattices by forgetting the translation.

Built on: Unimodular lattice; Special affine group; Homogeneous space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AutomorphicSpectralTheoryPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheoryPartII) (narrower); [ConeComplexesAndSubdivisions §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConeComplexesAndSubdivisions) (narrower).  
Status of the work: planned for GeometryOfNumbersAndQuadraticArithmetic, after §4.2.  
Needed by 1 paper (not checked):

- [Wooyeon Kim, *Effective equidistribution of expanding translates in the space of affine lattices*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2024-0001): as Affine lattice (covolume one; g(ℤᵈ+b) notation)

### Affine orbifold

Also: orbifold with affine structure.  
An affine orbifold is a Hausdorff space covered by charts U_j→U_j/G_j≅W_j, with U_j open in a fixed real vector space V and finite groups G_j acting by affine maps, whose transition maps are affine. Examples are quotients of affine manifolds by properly discontinuous groups of affine automorphisms. Orbifold points are those with nontrivial local group.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for Orbifolds, after §2.2.  
Needed by 1 paper (not checked):

- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Affine orbifold (strata as quotients of H_m by Mod(S,Σ))

### Affine paving

Also: paving by affine spaces; affine stratification.  
An affine paving of a variety X is a finite filtration ∅=X₀⊂X₁⊂⋯⊂X_r=X by closed subvarieties such that each difference X_i∖X_{i−1} is a disjoint union of varieties isomorphic to affine spaces. It need not be a CW structure: cell closures need not be unions of cells. When X has an affine paving, the closures of the cells generate its Chow groups.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricSatakeAndFusion §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion).  
Status of the work: planned for SchemeAndStackFoundations, after §5.2.  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Affine paving (complex varieties, each difference a single affine space ℂ^{d_i})

### Affinely Voronoi parallelohedron

Also: parallelohedron satisfying Voronoi's conjecture; Voronoi conjecture property; affine image of a Dirichlet–Voronoi cell.  
A parallelohedron P⊆ℝ^d is affinely Voronoi, or satisfies Voronoi's conjecture, if some full-rank lattice Λ⊆ℝ^d and affine bijection A of ℝ^d give A(P)=DV_0(Λ) for the standard inner product. Equivalently, up to translation, P is the Dirichlet–Voronoi cell of a lattice for some Euclidean inner product. Voronoi's conjecture asserts that every parallelohedron has this property; by Voronoi, a parallelohedron has it if and only if its face-to-face tiling admits a canonical scaling.

Built on: Parallelohedron; Dirichlet–Voronoi cell of a lattice; Lattice in a locally compact group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Alexey Garber, *Voronoi conjecture for five-dimensional parallelohedra*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01325-0): as Voronoi conjecture property (general; d-dimensional parallelohedra)

### Affinity dimension

Also: singular value dimension; Falconer dimension; dim_aff; zero of the singular value pressure.  
For a finite tuple A=(A_i)_{i∈I} of invertible linear maps of ℝ^d, the singular value pressure is P(A,s)=lim_n (1/n) log Σ_{|i|=n} φ^s(A_{i_1}⋯A_{i_n}), which exists by submultiplicativity. The affinity dimension is dim_aff A=min{d, inf{s≥0: Σ_n Σ_{|i|=n} φ^s(A_i)<∞}}; for contracting A, P(A,·) is strictly decreasing on [0,d] and dim_aff A is its zero when that lies in [0,d], and d otherwise.

Built on: Singular value function.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for SelfAffineCarpets, after §1.4.  
Needed by 1 paper (not checked):

- [Ian D. Morris, Cagri Sert, *Projections of self-affine fractals*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01439-z): as Affinity dimension (linear parts of an affine IFS, capped at d)

### Ahlfors-regular conformal dimension

Also: ARdim; ARdim J_G; conformal dimension (Ahlfors-regular).  
The Ahlfors-regular conformal dimension of a metric space (X,d) is the infimum of the Hausdorff dimensions of the Ahlfors-regular metrics in its conformal gauge, and +∞ if the gauge contains none. It is a quasisymmetry invariant and is at least the topological dimension. Pansu's conformal dimension instead takes the infimum of the Hausdorff dimensions of all quasisymmetric images.

Built on: Conformal gauge; Ahlfors-regular metric space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quasiconformal geometry of metric spaces: quasisymmetric invariants, conformal dimension and uniform domains.  
Needed by 1 paper (not checked):

- [Nicolás Matte Bon, Volodymyr Nekrashevych, Tianyi Zheng, *Liouville property for groups and conformal dimension*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01360-x): as Ahlfors-regular conformal dimension (limit space J_G of a contracting self-similar group, gauge of a visual metric)

### Alcoved polytope

Also: type A alcoved polytope.  
In type A, an alcoved polytope is a convex polytope in the hyperplane ∑_{i=1}^n z_i=c cut out by lower and upper bounds on sums z_i+z_{i+1}+⋯+z_j of consecutive coordinates. Under y_j=z₁+⋯+z_j these become bounds on differences y_j−y_{i−1}, so its facets lie on hyperplanes of the affine type-A root arrangement, and with integral bounds it is a union of alcoves. Lam–Postnikov define alcoved polytopes for any root system as polytopes whose facets lie on hyperplanes {(α,x)=k} with α a root.

Built on: Convex polytope.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CombinatorialConvexPolytopes, after §3.6.  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Alcoved polytope (type A, facet normals interval sums e_i+⋯+e_j modulo the ambient normal)

### Algebra of holomorphic functions continuous up to the boundary

Also: A(Ω); disc algebra; ball algebra; Hardy space (paper usage).  
For a bounded domain Ω⊆ℂ^d, A(Ω) is the space of functions continuous on the closure of Ω and holomorphic in Ω, with the supremum norm; it is a closed subspace of C(Ω̄), hence a Banach space and algebra, contained in H^∞(Ω). Real subspaces are obtained by requiring real values on a real slice.

Built on: Bernstein ellipse.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BanachAlgebras §3.1 Characters and function algebras](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachAlgebras) (narrower); [OperatorKTheory §Examples](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (narrower).  
Status of the work: planned for BanachAlgebras, after §3.1.  
Needed by 1 paper (not checked):

- [Polina L. Vytnova, Caroline L. Wormell, *Hausdorff dimension of the Apollonian gasket*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01311-y): as Hardy space (Ω a Bernstein polyellipse E_r^{(d,p)}, real-valued on [−1,1]^d (real Banach space, complexified for spectra); r=0 the sup norm on the cube)

### Algebraic Chern class

Also: Chern class.  
For an algebraic vector bundle E of rank r, its ith Chern class is the natural operation cᵢ(E):CH_m(X)→CH_(m−i)(X), with c₀=identity and cᵢ=0 for i>r, characterized by the projective-bundle relation and normalized by c₁(L)∩[X] being the divisor class of a line bundle L. The total class obeys the Whitney product formula for short exact sequences, and on a smooth variety the operators are represented by classes in its Chow ring.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Chern class (operators on normal projective varieties and Chow classes on smooth models)

### Algebraic family of endomorphisms of projective space

Also: Algebraic family of endomorphisms; Holomorphic family of endomorphisms.  
An algebraic family of endomorphisms of Pᵏ of degree d over a variety S is a morphism F: Pᵏ × S → Pᵏ × S of the form F(z, t) = (f_t(z), t) such that every f_t is an endomorphism of Pᵏ of algebraic degree d; locally on S it is given by a morphism S → End_d^k. Over ℂ its analytification is a holomorphic family, the setting of bifurcation currents.

Built on: Endomorphism of projective space; Space of endomorphisms of projective space; Complex analytification.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ArithmeticDynamics §6.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower); [ArithmeticDynamics §6.50](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Status of the work: planned for ArithmeticDynamics, after §6.7.  
Needed by 1 paper (not checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Algebraic family of endomorphisms (families over a parameter variety S, complexified to holomorphic families)

### Algebraic family of subvarieties

An algebraic family of subvarieties of an ambient variety Y consists of a parameter variety T and a locally closed subvariety X ⊆ T × Y, with the projection X → T and its fibers viewed as subvarieties of Y. In this incidence-family convention the fibers are considered with their reduced structures when speaking of subvarieties; fixed dimension, geometric irreducibility, flatness, and properness are additional hypotheses. A scheme-theoretic flat family instead retains fiber scheme structures and explicitly requires flatness.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AlgebraicModuliForArithmeticGeometry §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometry, after §2.1.  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Algebraic family of subvarieties (An r-dimensional family in M_d over an irreducible quasiprojective base, with geometrically irreducible generic fiber)

### Algebraic type

Also: Nonalgebraic type; Algebraic over A.  
A complete type p over A is algebraic if it contains a formula with only finitely many realizations, equivalently (in a saturated model) it has finitely many realizations; otherwise it is nonalgebraic. A tuple a is algebraic over A if tp(a/A) is algebraic, i.e. a lies in acl(A) coordinatewise.

Built on: Model-theoretic algebraic closure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SaturationAndQuantifierElimination, after §0.2.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Nonalgebraic type (nonalgebraic types and tuples nonalgebraic over A)

### Algebraically maximal valued field

Also: algebraically maximal field.  
A valued field is algebraically maximal if it has no proper immediate algebraic extension, equivalently no proper finite immediate extension. Algebraically maximal fields are henselian, and henselian defectless fields are algebraically maximal.

Built on: Immediate extension.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AxKochenErshov §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AxKochenErshov) (same).  
Needed by 1 paper (not checked):

- [Franziska Jahnke, Konstantinos Kartas, *Beyond the Fontaine-Wintenberger theorem*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1056): as Algebraically maximal valued field (applied to the coarsening with valuation ring O_v[ϖ⁻¹])

### Almost faithful definable family

Also: Almost faithful family; Almost faithful family of plane curves; Rank of a definable family.  
A definable family (X_t)_{t∈T} of definable sets all of Morley rank r is almost faithful if for each t ∈ T only finitely many t′ ∈ T satisfy RM(X_t ∩ X_{t′}) = r; its rank (dimension) is RM(T). In a strongly minimal structure an almost faithful family of plane curves of rank 2 witnesses failure of local modularity.

Built on: Morley rank.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: stable theories, forking, Morley rank, strongly minimal sets and stable groups.  
Needed by 1 paper (not checked):

- [Benjamin Castle, *Zilber’s restricted trichotomy in characteristic zero*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1037): as Almost faithful family (fibres of fixed Morley rank r, rank of the family RM(T))

### Amplituhedron

Also: tree amplituhedron A_{n,k,m}(Z); amplituhedron map Z̃.  
For k,m≥1 with k+m≤n and Z a real n×(k+m) matrix with all maximal minors positive, the amplituhedron map Z̃:Gr^{≥0}_{k,n}→Gr_{k,k+m} sends the row span of C to the row span of CZ (of rank k, so well defined), and the amplituhedron A_{n,k,m}(Z) is the image Z̃(Gr^{≥0}_{k,n}), a compact subset with the subspace topology. For k=1 it is a cyclic polytope; m=4 is the case of scattering amplitudes.

Built on: Totally nonnegative Grassmannian; Flag variety.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: positroid combinatorics: plabic graphs, decorated and bounded affine permutations, pipe dreams.  
Needed by 1 paper (not checked):

- [Chaim Even-Zohar, Tsviqa Lakrec, Ran J. Tessler, *The amplituhedron BCFW triangulation*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-025-01316-1): as Amplituhedron (m=4 in the theorems)

### Annular continuum

Also: essential annular continuum; U⁺(K); U⁻(K).  
An annular continuum in the open annulus A is a compact connected set K⊆A whose complement has exactly two connected components, each a neighbourhood of one end of A: the upper one U⁺(K) and the lower one U⁻(K). Equivalently, K is an essential filled continuum. Equivalently again, K is the intersection of a decreasing sequence of closed topological annuli, each essential in the previous one.

Built on: Continuum; Essential subset of an annulus; Filled set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MathematicalBilliards, after §5.1.  
Needed by 1 paper (not checked):

- [Alejandro Passeggi, Fábio Armando Tal, *Conditions implying annular chaos*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01438-0): as Essential annular continuum (general)

### Anosov action

Also: Anosov element; Anosov ℝ^k × ℤ^ℓ-action; Higher-rank Anosov action.  
A locally free C¹ action of A = ℝ^k × ℤ^ℓ on a compact manifold is Anosov if some element a ∈ A acts by a diffeomorphism that is normally hyperbolic with respect to the orbit foliation of the ℝ^k-subaction; such an a is an Anosov element. For (k, ℓ) = (1, 0) this is an Anosov flow and for (0, 1) an Anosov diffeomorphism; the action has higher rank if k + ℓ ≥ 2.

Built on: Locally free action; Orbit foliation of a locally free action; Normally hyperbolic diffeomorphism.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HyperbolicDynamicsAndThermodynamicFormalism §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower); [HyperbolicDynamicsAndThermodynamicFormalism §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower).  
Status of the work: planned for HyperbolicDynamicsAndThermodynamicFormalism, after §7.2.  
Needed by 1 paper (not checked):

- [Ralf Spatzier, Kurt Vinhage, *Cartan actions of higher rank abelian groups and their classification*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1033): as Anosov action (ℝ^k × ℤ^ℓ, at least one Anosov element; k + ℓ = 1 allowed)

### Aperiodic tile

Also: aperiodic monotile; weakly aperiodic tile; aperiodic tiling equation.  
A translational tile F (finite in a discrete abelian group, or measurable in ℝᵈ modulo null sets) is aperiodic if it tiles by translations but no translation set A with A⊕F=G is periodic. This is a property of the tile, not of a single tiling.

Built on: Translational tiling; Periodic set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Rachel Greenfeld, Terence Tao, *A counterexample to the periodic tiling conjecture*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.5): as Aperiodic tile (translational tiles in discrete abelian groups and in ℝᵈ)

### Approximate sampler

Also: Approximate sampling algorithm; Fully polynomial almost uniform sampler; FPAUS.  
An approximate sampler for a family of target distributions π_x is a randomized algorithm that, given x and ε > 0, outputs a random object whose law is within total-variation distance ε of π_x. It is fully polynomial, an FPAUS when the targets are uniform, if its running time is polynomial in the size of x and in log(1/ε).

Built on: Randomized polynomial-time algorithm.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: computational complexity: probabilistic, oracle and quantum computation, counting complexity and approximate counting, and locally testable codes.  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Approximate sampler (oracle access where specified; uniform sampling of bases)

### Arboreal gas

Also: Weighted uniform forest model; Random spanning forest measure; q → 0 random-cluster model; Ghost vertex formulation.  
For a finite graph G = (Λ, E) with edge weights β_e > 0, the arboreal gas is the probability measure on spanning forests F ⊆ E with P(F) ∝ Π_{e∈F} β_e; with uniform weight β and external field h ≥ 0 the weight is β^{|F|} Π_T (1 + h|V(T)|), the product over the trees T of F. Equivalently this is the arboreal gas on G extended by a ghost vertex g joined to every vertex by an edge of weight h, after forgetting the edges at g, and for constant β it is Bernoulli bond percolation with p/(1−p) = β conditioned to have no cycles.

Built on: Bernoulli bond percolation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for UniformSpanningTreesAndTransferCurrents, after §1.1.  
Needed by 1 paper (not checked):

- [Roland Bauerschmidt, Nicholas Crawford, Tyler Helmuth, *Percolation transition for random forests in \(d\geqslant 3\)*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01263-3): as Arboreal gas (edge weight β, field h with tree weights 1 + h|V(T)|, and edge-dependent weights β_e); Ghost vertex (ghost-vertex extended graph G^g; events x ↔ g and x ↔ y avoiding g)

### Area Jacobian

Also: Two-dimensional Jacobian; k-dimensional Jacobian of a linear map; Volume expansion factor.  
For a linear map A between inner product spaces and a k-dimensional subspace V on which A is injective, J_k(A|V) = √det(⟨Ae_i, Ae_j⟩)_{i,j≤k} for an orthonormal basis e₁,…,e_k of V, the factor by which A multiplies k-dimensional volume on V. It is independent of the basis. The area Jacobian is the case k = 2.

Tau Ceti roadmaps: two readers disagree on whether the roadmaps cover it (three readings). Places: [HyperbolicDynamicsAndThermodynamicFormalism §11.1 The geometric potential](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower).  
Needed by 1 paper (not checked):

- [Maria Jose Pacifico, Fan Yang, Jiagang Yang, *Equilibrium states for the classical Lorenz attractor and sectional-hyperbolic attractors in higher dimensions*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0067): as Area Jacobian (k = 2, derivative of a flow on a Riemannian manifold)

### Area of a triangle

Also: Triangle area.  
For points p₁, p₂, p₃ ∈ ℝ², the area of the triangle they form is |det(p₂ − p₁, p₃ − p₁)|/2, the Lebesgue measure of their convex hull; it vanishes exactly when the points are collinear.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricCurrents §G3a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (wider).  
Needed by 1 paper (not checked):

- [Alex Cohen, Cosmin Pohoata, Dmitrii Zakharov, *Lower bounds for incidences*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01331-2): as Area of a triangle (general)

### Arithmetic intersection number

Also: Adelic intersection number; Arithmetic intersection of adelic line bundles.  
On a regular projective flat arithmetic variety X over O_K, of absolute dimension d and with smooth generic fibre, the unnormalized intersection of d smooth conjugation-compatible hermitian line bundles is the arithmetic degree of the product of their first arithmetic Chern classes. With Green function −log‖s‖², its recursion subtracts the sum over embeddings K→C of the integrals of log‖s‖ against the remaining Chern forms, while finite contributions use lengths and log #κ(𝔭). On singular projective flat models the line-bundle intersection is defined by Cartier-divisor actions or an equivalent extension construction, rather than assuming an unrestricted arithmetic Chow ring product.

Built on: Adelic metrized line bundle; Semipositive metric; Chambert-Loir measure; Intersection product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [HeightsRationalPointsAndObstructions §5.17b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (same); [HeightsRationalPointsAndObstructions §5.17a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower); [ArakelovGeometryAndAbelianHeightsPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (wider).  
Status of the work: defined in HeightsRationalPointsAndObstructions §5.17b.  
Needed by 1 paper (checked and corrected):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Arithmetic intersection number (semipositive adelic line bundles on cycles over a number field)

### Arithmetic lattice

Also: Arithmetic subgroup.  
A lattice Γ in a semisimple real Lie group G is arithmetic if there are a semisimple algebraic ℚ-group G̃ ⊆ SL_N, often required to be simply connected, and a surjective continuous (real algebraic) homomorphism ρ from G̃(ℝ) or its identity component onto G with compact kernel, such that ρ(G̃(ℤ)) is commensurable with Γ. For example SL(n,ℤ) is an arithmetic lattice in SL(n,ℝ).

Built on: Lattice in a locally compact group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [AdelicAlgebraicGroups §Arithmetic lattices in a real Lie group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups).  
Status of the work: defined in AdelicAlgebraicGroups.  
Needed by 1 paper (checked):

- [Elon Lindenstrauss, Amir Mohammadi, Zhiren Wang, *Effective equidistribution for some one parameter unipotent flows*, Annals of Mathematics 204 (2026), no. 2](https://doi.org/10.4007/annals.2026.204.2.4): as Arithmetic lattice (G̃ simply connected and ρ onto real algebraic, for G=SL₂(ℂ) or SL₂(ℝ)×SL₂(ℝ))

### Arm length and leg length

Also: Arm length; Leg length; Hook data; Relative arm and leg length.  
For a partition λ with conjugate λ′ and a box s = (i,j) (row i, column j) of ℤ²_{>0}, the arm length is a_λ(s) = λ_i − j and the leg length is l_λ(s) = λ′_j − i; for s ∈ λ the hook length is a + l + 1. When s is not a box of λ, as in Nekrasov-type formulas relative to another partition, the values may be negative.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CountingBundlesAndHallAlgebrasOfCurves §5.8 positive-arm plethystic product](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves); [SymmetricFunctions §2.3 Determinantal formulas](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions); [DoubleAffineHeckeAlgebras §3.2 Principal evaluation, Pieri and stable Hall norms](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DoubleAffineHeckeAlgebras).  
Status of the work: planned for SymmetricFunctions, after §2.3.  
Needed by 1 paper (not checked):

- [Promit Ghosal, Guillaume Remy, Xin Sun, Yi Sun, *Probabilistic conformal blocks for Liouville CFT on the torus*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0031): as Arm length and leg length (H_Y(s) = leg length, V_Y(s) = arm length, s not necessarily in Y)

### Asymptotic degree of a definable function

Also: degree of a definable function; deg f.  
In a polynomially bounded o-minimal expansion of the real field, every definable f:(a,∞)→ℝ that is not eventually zero satisfies f(t)/t^r→c as t→+∞ for a unique real r and a unique real c≠0 (Miller); r is the degree of f. It need not be an integer, and eventually-zero germs have no degree.

Built on: Polynomially bounded o-minimal structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LogicAndDefinabilityInNumberTheory, after §6.3.  
Needed by 1 paper (not checked):

- [Michael Bersudsky, Nimish A. Shah, Hao Xing, *Equidistribution of polynomially bounded o-minimal curves in homogeneous spaces*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0033): as Asymptotic degree (definable functions on [0,∞))

### Asymptotic freeness

Also: Asymptotic *-freeness; Convergence in *-distribution to free variables.  
A sequence of d-tuples X⁽ⁿ⁾ = (X₁⁽ⁿ⁾,…,X_d⁽ⁿ⁾) of random n × n matrices is asymptotically free if for every noncommutative *-polynomial P the normalized traces tr_n P(X⁽ⁿ⁾) converge (in expectation, or almost surely) to τ(P(x)) for a *-free d-tuple x in a tracial noncommutative probability space (𝒜, τ). For Haar unitaries the limit is x_i = λ(g_i), the free generators of F_d in the left regular representation, with τ(a) = ⟨aδ_e, δ_e⟩.

Built on: Left regular representation.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FreeProbability §8.6 Asymptotic freeness of Haar unitary matrices](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeProbability); [RandomMatrices §6.5 Asymptotic freeness](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices).  
Status of the work: planned for FreeProbability, after §8.1.  
Needed by 1 paper (not checked):

- [Charles Bordenave, Benoît Collins, *Strong asymptotic freeness for independent uniform variables on compact groups associated to nontrivial representations*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01259-z): as Asymptotic freeness (d-tuples of Haar unitaries (in representations), limit λ(g_i) with the canonical trace of F_d)

### Asymptotic variance of Birkhoff sums

Also: Green–Kubo formula; Green–Kubo coefficient; sum of autocorrelations; CLT variance.  
For a map f preserving a probability μ and an observable b∈L²(μ) with ∫b dμ=0, the asymptotic variance is σ²(b)=lim_{n→∞}n⁻¹∫(∑_{k<n}b∘f^k)²dμ. When the correlations are summable (e.g. Hölder or smooth b under exponential mixing), it equals the Green–Kubo sum ∫b²dμ+2∑_{k≥1}∫b·(b∘f^k)dμ. It is the variance in the central limit theorem for Birkhoff sums.

Built on: Exponential mixing; Absolutely continuous invariant probability measure.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MCMCAsymptoticVariance §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MCMCAsymptoticVariance) (narrower); [CountableMarkovChainErgodicTheoremAndCLT §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableMarkovChainErgodicTheoremAndCLT) (narrower).  
Status of the work: planned for ClassicalErgodicTheory, after §3.6.  
Needed by 1 paper (not checked):

- [Giovanni Canestrari, Carlangelo Liverani, Stefano Olla, *Heat equation from a deterministic dynamics*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01429-1): as Green-Kubo coefficient of an observable (γ=σ²/2 for a smooth zero-mean observable under a smooth expanding circle map with its acip)

### Asymptotically good family of codes

Also: Good code family; Asymptotically good code.  
A family of codes (C_i) with blocklengths n_i → ∞ is asymptotically good if there is ε > 0 such that every C_i has rate at least ε and relative distance at least ε. Discarding finitely many members does not affect the notion.

Built on: Rate of a code; Relative distance of a code.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ExpanderCodes §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExpanderCodes).  
Status of the work: planned for a new roadmap: computational complexity: probabilistic, oracle and quantum computation, counting complexity and approximate counting, and locally testable codes.  
Needed by 1 paper (not checked):

- [Irit Dinur, Shai Evra, Ron Livne, Alexander Lubotzky, Shahar Mozes, *Good Locally Testable Codes*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.3): as Asymptotically good code (binary linear families)

### Attacking inversion

Also: Attacking pair; LLT inversion statistic; inv(T); Adjusted content; Reading order.  
For a tuple ν = (ν^{(1)}, …, ν^{(k)}) of skew diagrams fix ε > 0 with kε < 1 and give a box a ∈ ν^{(i)} the adjusted content c̃(a) = c(a) + iε, c being the content; the reading order lists boxes by increasing c̃, boxes on a common diagonal of one component from south-west to north-east. An attacking pair is a pair a < b in reading order with 0 < c̃(b) − c̃(a) < 1, and an attacking inversion of a filling T is an attacking pair with T(a) > T(b); inv(T) is their number.

Built on: Semistandard Young tableau; Skew partition.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MacdonaldParkingFunctions §1.1 Dyck paths, attacks and touch compositions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MacdonaldParkingFunctions) (narrower).  
Status of the work: planned for MacdonaldParkingFunctions, after §1.2.  
Needed by 1 paper (not checked):

- [J. Blasiak, M. Haiman, J. Morse, A. Pun, G. Seelinger, *Dens, nests and the Loehr-Warrington conjecture*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1057): as Attacking inversion (French diagrams; for negative letters T(a) ≥ T(b) counts)

### Attractor

Also: Attracting set; Topological attractor.  
For a flow (f_t) or map f, an attractor is a compact invariant set Λ with a neighbourhood U, often chosen trapping (f_t(cl U) ⊆ U for t > 0), such that Λ = ⋂_{t>0} f_t(U). Many authors also require Λ to be transitive and call the bare notion an attracting set. Milnor's measure-theoretic attractor is a different notion.

Built on: Trapping region.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HyperbolicDynamicsAndThermodynamicFormalism §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower); [FourierRestrictionSpacesAndKdV §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierRestrictionSpacesAndKdV) (narrower).  
Status of the work: planned for HyperbolicDynamicsAndThermodynamicFormalism, after §10.1.  
Needed by 1 paper (not checked):

- [Maria Jose Pacifico, Fan Yang, Jiagang Yang, *Equilibrium states for the classical Lorenz attractor and sectional-hyperbolic attractors in higher dimensions*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0067): as Attractor (flows; transitivity required)

### Augmented Chow ring of a matroid

Also: Augmented Chow ring.  
For a matroid M on E, the augmented Chow ring is ℚ[y_i (i ∈ E), x_F (F a proper flat)] modulo the relations y_i = Σ_{F ∌ i} x_F, x_F x_G = 0 for incomparable F, G, and y_i x_F = 0 for i ∉ F (Braden–Huh–Matherne–Proudfoot–Wang). All generators have degree one. It is the Chow ring of the augmented Bergman fan, and loops are allowed.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MatroidIntersectionCohomology §1.1 The same augmented Chow ring and degree](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MatroidIntersectionCohomology) (narrower).  
Status of the work: planned for MatroidIntersectionCohomology, after §1.1.  
Needed by 1 paper (not checked):

- [Ben Elias, Dane Miyata, Nicholas Proudfoot, Lorenzo Vecchi, *CATEGORICAL VALUATIVE INVARIANTS OF POLYHEDRA AND MATROIDS*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0065): as Augmented Chow ring (presentation with x_F for all flats including E and the relation Σ_F x_F = 0 (equivalent); monomials y_F over bases of F)

### Automorphism group of a measure space

Also: Aut(X,μ); group of measure-preserving transformations; weak topology on Aut(X,μ); coarse topology; Halmos weak topology.  
For a standard σ-finite measure space (X,μ), Aut(X,μ) is the group under composition of invertible bimeasurable μ-preserving maps of X, two maps being identified when they agree μ-a.e. Its weak (coarse) topology is defined by T_n→T iff μ(T_nAΔTA)→0 for every measurable A of finite measure (equivalently, strong operator convergence of the Koopman operators on L²(μ)); with it Aut(X,μ) is a Polish group.

Built on: Standard probability space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ClassicalErgodicTheory, after §0.1.  
Needed by 1 paper (not checked):

- [Marlies Gerber, Philipp Kunde, *Non-classifiability of ergodic flows up to time change*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01312-x): as Automorphism group of a measure space (([0,1], Lebesgue), the space X of transformations); Weak topology on the automorphism group (its weak topology, making it a Polish group); Automorphism group of an infinite sigma-finite measure space with the weak topology (infinite σ-finite (ℝ, Lebesgue) with the weak topology tested on sets of finite measure)

### Axiom of constructibility

Also: V = L.  
The axiom of constructibility V = L states that every set is constructible, i.e. lies in L_α for some ordinal α. A statement holds 'in L' when it is true relativized to the inner model L; for the statements at hand this amounts to provability in ZFC + V = L.

Built on: Constructible universe.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for Forcing, after Layer 4.  
Needed by 1 paper (not checked):

- [Márk Poór, Assaf Rinot, *A Shelah group in ZFC*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.5): as Axiom of constructibility (results asserted to hold in Gödel's constructible universe)

### Aztec diamond

Also: Aztec diamond graph; A_N.  
The Aztec diamond of order N is the union of the unit lattice squares contained in the region |x|+|y|≤N+1; its domino tilings correspond to the perfect matchings of the Aztec diamond graph, the square-lattice graph dual to these squares. It has 2^(N(N+1)/2) domino tilings.

Built on: Square lattice.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: dimer models and lozenge tilings, part II — surface tension, variational limit shapes and phases.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Aztec diamond (diagonal embedding rescaled to [−1,1]², fixed boundary height)

### Background charge

Also: Liouville background charge; Q.  
In Liouville conformal field theory with coupling constant γ ∈ (0, 2), the background charge is Q = 2/γ + γ/2, equivalently Q = b + b⁻¹ with b = γ/2. It determines the central charge c_L = 1 + 6Q² and the conformal weights Δ_α = (α/2)(Q − α/2); the cosmological constant μ > 0 is a separate parameter.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: probabilistic Liouville conformal field theory and its conformal bootstrap.  
Needed by 1 paper (not checked):

- [Colin Guillarmou, Antti Kupiainen, Rémi Rhodes, Vincent Vargas, *Conformal bootstrap in Liouville theory*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a2): as Background charge (γ∈(0,2), μ>0 separate)

### Bakry–Émery curvature-dimension condition

Also: CD(κ, ∞); Γ₂-criterion; Bakry–Émery criterion; Non-negative curvature CD(0, ∞).  
A Markov semigroup with carré du champ Γ satisfies CD(κ, ∞), κ ∈ ℝ, if Γ₂(f) ≥ κΓ(f) for all f in a suitable algebra; under standard regularity (e.g. for diffusions) this is equivalent to the sub-commutation Γ(P_t f) ≤ e^{−2κt}P_t(Γf) for all t ≥ 0. The dimensional version CD(κ, n) requires Γ₂(f) ≥ κΓ(f) + (Lf)²/n.

Built on: Carré du champ operator; Markov semigroup.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [MarkovDiffusionOperators §4.2 `Γ₂` and the curvature-dimension condition](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovDiffusionOperators) (narrower).  
Status of the work: planned for MarkovDiffusionOperators, after §4.2.  
Needed by 1 paper (not checked):

- [Justin Salez, *Cutoff for non-negatively curved diffusions*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01431-7): as Bakry-Émery curvature-dimension condition CD(kappa, infinity) (stated as the sub-commutation inequality; κ = 0 and κ > 0)

### Balanced weight function

Also: Balanced weight; Induced face weights.  
On a pure simplicial complex with facets of size d, a positive weight function w on faces is balanced if w(τ) = Σ_{σ⊃τ, |σ|=|τ|+1} w(σ) for every nonmaximal face τ. Equivalently w(τ) = (d − |τ|)!Σ_{facets σ⊇τ} w(σ), so the facet weights determine all others.

Built on: Pure simplicial complex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorics: high-dimensional expanders, Zarankiewicz numbers and Sidorenko hypergraphs, and sequencings, Latin transversals and zero-sum partitions.  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Balanced weight (positive weights, pure complex of size d)

### Ball walk

Also: δ-ball walk; Metropolis ball walk.  
For δ>0 and a target density p on ℝⁿ (for a convex body K, the uniform density on K), the ball walk is the Markov chain that from x proposes y uniform in B(x,δ) and moves there with probability min(1,p(y)/p(x)), otherwise stays at x; for a body it moves iff y∈K. It is the Metropolis filter of the uniform ball proposal and is reversible for p. The lazy version first holds with probability 1/2.

Built on: Metropolis filter.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [LangevinAndHamiltonianMonteCarlo §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LangevinAndHamiltonianMonteCarlo) (wider); [LangevinAndHamiltonianMonteCarlo §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LangevinAndHamiltonianMonteCarlo) (wider).  
Status of the work: defined in LangevinAndHamiltonianMonteCarlo §1.2.  
Needed by 1 paper (not checked):

- [Yin Tat Lee, Santosh S. Vempala, *Eldan’s stochastic localization and the KLS conjecture: Isoperimetry, concentration and mixing*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.2): as Ball walk (convex bodies and log-concave densities; step counts include rejected proposals)
