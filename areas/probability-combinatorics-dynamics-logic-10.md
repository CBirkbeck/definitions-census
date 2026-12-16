# Probability, combinatorics, dynamics & logic: definitions 901 to 1000 of 1232

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Petersen graph

Also: Kneser graph K(5,2).  
The Petersen graph is the simple graph whose vertices are the ten 2-element subsets of a 5-element set, two being adjacent exactly when they are disjoint; it is 3-regular with 15 edges and girth 5. As a topological space one takes its geometric realization, a one-dimensional cell complex with one closed interval per edge.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [GraphSpectra §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphSpectra) (narrower); [TopologicalCombinatorics §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalCombinatorics) (narrower); [GraphsOfSpaces §2.1 Graphs of spaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphsOfSpaces) (wider); [GraphsOfSpaces §2.2 The total space](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphsOfSpaces) (wider).  
Status of the work: defined in GraphsOfSpaces §2.1.  
Needed by 1 paper (not checked):

- [Matthew Baker, June Huh, Mario Kummer, Oliver Lorscheid, *Lorentzian polynomials and matroids over triangular hyperfields Part 1: Topological aspects*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10043): as Petersen graph (geometric realization, embedded in the boundary sphere of a 5-ball)

### Pfaffian chain

A Pfaffian chain of length ℓ and degree α on an open domain U⊆ℝⁿ is a sequence of real-analytic functions f₁,…,f_ℓ on U satisfying a triangular system ∂f_i/∂x_j=P_{ij}(x,f₁,…,f_i) with polynomials P_{ij} of degree ≤α. The format (n,ℓ,α) controls the complexity bounds of Khovanskii's theory.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LogicAndDefinabilityInNumberTheory, after §6.2.  
Needed by 1 paper (not checked):

- [Gal Binyamini, Dmitry Novikov, Benny Zak, *Wilkie’s conjecture for Pfaffian structures*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.5): as Pfaffian chain (on an open box U)

### Pfaffian function

A Pfaffian function on U with a given Pfaffian chain f₁,…,f_ℓ is x↦Q(x,f₁(x),…,f_ℓ(x)) for a polynomial Q. Its degree is deg Q, and its format consists of n, ℓ, the chain degree and deg Q. A function may admit several chains, so complexity is attached to a presentation.

Built on: Pfaffian chain.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LogicAndDefinabilityInNumberTheory, after §6.2.  
Needed by 1 paper (not checked):

- [Gal Binyamini, Dmitry Novikov, Benny Zak, *Wilkie’s conjecture for Pfaffian structures*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.5): as Pfaffian function (general)

### Phantom map

Also: phantom map of the second kind; weakly null map.  
A map f:X→P of pointed spaces, or of pairs (X,A)→(P,*), is a phantom map (of the second kind) if its restriction to every compact subspace K, as a map of (K,K∩A), is null-homotopic; equivalently f is weakly homotopic to the constant map. On CW complexes this means null on every finite subcomplex; phantom maps of the first kind (null on every skeleton) are a different notion.

Built on: Weak homotopy of maps.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [StableHomotopyKTheory §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (narrower); [GeneralizedCohomology §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Status of the work: planned for StableHomotopyKTheory, after §4.11.  
Needed by 1 paper (not checked):

- [Jeffrey Bergfalk, Martino Lupini, Aristotelis Panagiotopoulos, *The definable content of homological invariants II: Čech cohomology and homotopy classification*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.7): as Phantom map (second kind, maps of locally compact pairs into pointed spaces)

### Piecewise-linear circle homeomorphism

Also: PL homeomorphism of the circle; PL circle map.  
An orientation-preserving homeomorphism h of S¹ = ℝ/ℤ is piecewise linear if there are finitely many break points outside of which a lift of h is affine, x ↦ ax + b with a > 0.

Built on: Orientation-preserving circle homeomorphism.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RiemannianGeometry §R4.9.0.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry); [GeometricTopology §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology).  
Status of the work: planned for CircleHomeomorphismsAndDenjoy, after Conventions.  
Needed by 1 paper (not checked):

- [Curtis T. McMullen, *The question mark function, welding, and complex dynamics*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01405-9): as Piecewise-linear homeomorphism of the circle (general)

### Pinched negative curvature

Also: δ-pinched negative sectional curvature; δ-pinching.  
A Riemannian manifold has δ-pinched negative sectional curvature, 0 < δ ≤ 1, if there is K > 0 with −K ≤ κ(σ) ≤ −δK for every tangent 2-plane σ; after rescaling the metric, −1 ≤ κ ≤ −δ. The case δ = 1 is constant negative curvature.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RiemannianGeometry, after §R6.  
Needed by 1 paper (not checked):

- [Mihajlo Cekić, Thibault Lefeuvre, Andrei Moroianu, Uwe Semmelmann, *On the ergodicity of the frame flow on even-dimensional manifolds*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01297-7): as Pinched negative sectional curvature (pinching ratio δ > δ(n), curvature ratios rather than their square roots)

### Planar graph

Also: Planar embedding; Graph embeddable in the plane.  
A graph (loops and multiple edges allowed) is planar if it admits an embedding in the plane: vertices go to distinct points and edges to simple arcs joining their endpoints and meeting only at common endpoints. For finite connected graphs this is equivalent to admitting a combinatorial map of genus 0.

Built on: Map on a surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Duncan Dauvergne, *The 27 geodesic networks in the directed landscape*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01355-8): as Planar graph (finite directed multigraphs (planarity of the underlying graph))

### Planar space

Also: planar.  
A topological space is planar if it admits a topological embedding into the Euclidean plane ℝ². Using the 2-sphere instead changes the notion only for spaces homeomorphic to S² itself.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: topology of continua and surfaces: continuum theory, surfaces of infinite type, and asymmetric metrics with Thurston's Lipschitz metric.  
Needed by 1 paper (not checked):

- [Gianluca Basso, Alessandro Codenotti, Andrea Vaccaro, *Surfaces and other Peano continua with no generic chains*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0010): as Planar space (general)

### Plane algebraic curve

Also: Real plane algebraic curve; Affine plane curve.  
A plane algebraic curve over a field k is the zero set in k² of a nonconstant polynomial F ∈ k[x,y], often identified with F up to scalars or with its reduced form; its degree is that of the reduced defining polynomial. Over ℝ the real zero set may be small, e.g. a point for x² + y².

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GroebnerEliminationAndBezout §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroebnerEliminationAndBezout); [CanonicalModelsAndGonality §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality); [AlgebraicCurves §10.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicCurves).  
Status of the work: planned for GroebnerEliminationAndBezout, after §6.5.  
Needed by 1 paper (not checked):

- [Amol Aggarwal, Jiaoyang Huang, *Edge Statistics for Lozenge Tilings of Polygons, II: Airy Line Ensemble*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.16): as Plane algebraic curve (real plane, zero set of a nonzero polynomial; arcs of such curves)

### Plane binary forest

Also: ordered binary forest; binary forest; Forest_n.  
A plane (ordered) binary forest is a finite sequence of plane binary trees, i.e. rooted trees in which every internal node has an ordered left and right child. Its leaves are labelled 1,…,n from left to right across the forest, so each tree carries a consecutive interval of labels. The trivial forest has no internal nodes (n one-leaf trees).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [BienaymeGaltonWatsonTrees §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BienaymeGaltonWatsonTrees) (wider).  
Status of the work: defined in BienaymeGaltonWatsonTrees (Conventions).  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Binary forest (forests with n leaves in total, all internal nodes coloured black (no nesting))

### Plane curve in a strongly minimal structure

Also: Plane curve; Definable plane curve.  
In a strongly minimal structure M, a plane curve is a subset of M² definable with parameters of Morley rank 1. No irreducibility (Morley degree one) or algebraic-geometric condition is imposed; definable families of plane curves are the basic objects in Zilber's trichotomy.

Built on: Strongly minimal structure; Morley rank.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: stable theories, forking, Morley rank, strongly minimal sets and stable groups.  
Needed by 1 paper (not checked):

- [Benjamin Castle, *Zilber’s restricted trichotomy in characteristic zero*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1037): as Plane curve (Morley rank one, no degree condition)

### Plane graph

Also: embedded planar graph; planar embedding.  
A plane graph is a graph embedded in the plane: vertices are distinct points and edges are simple arcs meeting only at common endpoints. Its faces are the components of the complement, and the embedding fixes the cyclic order of edges at each vertex and around each face; infinite locally finite plane graphs such as periodic lattices are embedded without accumulation points.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings).  
Status of the work: planned for SurfaceTopology, after Layer 10.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Plane graph (locally finite bipartite lattices and finite simply connected patches)

### Plethystic substitution

Also: Plethystic evaluation; Plethysm notation; f[A]; Plethystic alphabet.  
For f ∈ Λ and an expression A in a ring of formal series or rational functions in indeterminates (including parameters such as q, t), f[A] is obtained by writing f as a polynomial in the power sums p_k and replacing each p_k by p_k[A], the result of substituting a^k for every indeterminate a in A (numerical constants are left fixed). With X = x_1 + x_2 + ⋯ one has f[X] = f, and f[−MX] with M = (1 − q)(1 − t) is the image of f under the automorphism p_k ↦ −(1 − q^k)(1 − t^k)p_k.

Built on: Ring of symmetric functions.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SymmetricFunctions §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions) (wider); [SymmetricFunctions §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions) (same); [SymmetricFunctions §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions) (same).  
Needed by 1 paper (not checked):

- [J. Blasiak, M. Haiman, J. Morse, A. Pun, G. Seelinger, *Dens, nests and the Loehr-Warrington conjecture*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1057): as Plethystic evaluation (q, t treated as indeterminates; f[−MX])

### Plurisubharmonic function

Also: Psh function; Plurisubharmonic potential.  
A function u: Ω → [−∞, ∞) on an open subset of ℂⁿ or on a complex manifold is plurisubharmonic if it is upper semicontinuous and its restriction to every holomorphic disc is subharmonic or identically −∞, subharmonic meaning the sub-mean-value inequality on relatively compact discs; many authors exclude u ≡ −∞ on a component. For smooth u this means i∂∂̄u ≥ 0, and in general dd^c u is a positive closed (1,1)-current, every such current being locally of this form.

Built on: dd^c operator; Positive closed current.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SingularHermitianMetricsAndL2Methods §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods) (same); [SingularHermitianMetricsAndL2Methods §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods) (wider).  
Needed by 1 paper (not checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Plurisubharmonic function (continuous finite-valued local potentials of positive closed (1,1)-currents)

### Point configuration

Also: Locally finite counting measure; Particle configuration; Conf.  
A point configuration on a locally compact Polish space E (e.g. ℝ^d) is a locally finite Borel measure with values in ℕ ∪ {∞}, equivalently a locally finite multiset of points written X = Σ_i δ_{x_i}; it is simple if every point has mass at most one. The space of configurations carries the vague topology, whose Borel σ-algebra is generated by the counts X(A), and translations act by pushforward.

Built on: Vague topology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpatialPointProcessFoundations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpatialPointProcessFoundations) (same); [SpatialPointProcessFoundations §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpatialPointProcessFoundations) (same); [SpatialPointProcessFoundations §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpatialPointProcessFoundations) (same).  
Needed by 1 paper (not checked):

- [Thomas Leblé, *The two-dimensional one-component plasma is hyperuniform*, Duke Mathematical Journal 175 (2026), no. 5](https://doi.org/10.1215/00127094-2025-0036): as Point configuration (ℝ², vague topology and its Borel σ-algebra; finitely many points in bounded sets)

### Poisson extension

Also: Harmonic extension; Poisson integral of a boundary distribution.  
The Poisson extension of a distribution ϕ on the unit circle with Fourier coefficients (ϕ_n) is the harmonic function Pϕ(z) = Σ_{n≥0} ϕ_n zⁿ + Σ_{n≥1} ϕ_{−n} z̄ⁿ on the open unit disk, equivalently the convolution of ϕ with the Poisson kernel; its distributional boundary value is ϕ. It is extended to the exterior of the disk by the reflection z ↦ 1/z̄.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [ToeplitzOperators §1.2 Analytic model, least majorants and uniqueness](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/ToeplitzOperators) (narrower).  
Status of the work: planned for PDE, after §3.4.  
Needed by 1 paper (not checked):

- [Colin Guillarmou, Antti Kupiainen, Rémi Rhodes, Vincent Vargas, *Conformal bootstrap in Liouville theory*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a2): as Poisson extension (zero-average real circle GFF, extended to |z|>1 by reflection)

### Poisson point process

Also: Poisson random measure; PRM; Poisson process with intensity μ.  
Given a σ-finite measure μ on a measurable space E, a Poisson point process (Poisson random measure) with intensity μ is a random counting measure Π such that Π(A) has the Poisson law with mean μ(A) whenever μ(A)<∞, and Π(A₁),…,Π(A_k) are independent for disjoint A₁,…,A_k. Such a process exists and its law is unique.

Built on: Point process.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpatialPointProcessFoundations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpatialPointProcessFoundations) (wider); [SpatialPointProcessFoundations §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpatialPointProcessFoundations) (same).  
Needed by 1 paper (not checked):

- [Laure Dumaz, Cyril Labbé, *Localization crossover for the continuous Anderson Hamiltonian in 1-d*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01225-1): as Poisson random measure (intensities dλ du and dλ du σ(dw))

### Poisson–Dirichlet distribution

Also: PD(α,θ); Pitman–Yor distribution; Two-parameter Poisson–Dirichlet distribution.  
For 0 ≤ α < 1 and θ > −α, PD(α,θ) is the law of the decreasing rearrangement of P_i = V_i ∏_{j<i}(1 − V_j), where the V_i are independent with V_i ~ Beta(1 − α, θ + iα). It is a law on decreasing sequences in [0,1] summing to 1 almost surely. PD(α,0) arises from the normalized jumps of an α-stable subordinator.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for StandardDistributions, after §5.6.  
Needed by 1 paper (not checked):

- [Eliran Subag, *Free energy landscapes in spherical spin glasses*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0033): as Poisson–Dirichlet distribution (one-parameter stable case PD(α,0), 0 < α < 1)

### Polish cochain complex

Also: cochain complex of Polish groups; complex of Polish abelian groups.  
A Polish cochain complex is a ℤ-indexed sequence of Polish abelian groups Cⁿ with continuous homomorphisms δⁿ:Cⁿ→C^{n+1} such that δ^{n+1}∘δⁿ=0. Its cocycle groups ker δⁿ are closed and its coboundary groups im δ^{n−1} are Polishable subgroups, so each cohomology group is a group with a Polish cover, treated as a definable group rather than a topological group.

Built on: Polishable subgroup.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: descriptive set theory and second-order arithmetic: countable Borel equivalence relations and Borel graphs, Polish group actions and turbulence, the analytical hierarchy, recursive ordinals and subsystems of arithmetic.  
Needed by 1 paper (not checked):

- [Jeffrey Bergfalk, Martino Lupini, Aristotelis Panagiotopoulos, *The definable content of homological invariants II: Čech cohomology and homotopy classification*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.7): as Polish cochain complex (general)

### Polishable subgroup

Also: Polishable group; Polishable normal subgroup.  
A subgroup N of a Polish group G is Polishable if N admits a Polish group topology whose Borel sets are exactly the Borel subsets of G contained in N, equivalently a Polish group topology making the inclusion N→G continuous; such a topology is unique. It may be strictly finer than the subspace topology, so N need not be closed, but it is Borel in G.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: descriptive set theory and second-order arithmetic: countable Borel equivalence relations and Borel graphs, Polish group actions and turbulence, the analytical hierarchy, recursive ordinals and subsystems of arithmetic.  
Needed by 1 paper (not checked):

- [Jeffrey Bergfalk, Martino Lupini, Aristotelis Panagiotopoulos, *The definable content of homological invariants II: Čech cohomology and homotopy classification*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.7): as Polishable subgroup (general)

### Polymatroid

Also: Polymatroid rank function; Polymatroidal set function; Submodular rank function.  
A polymatroid on a finite set E is a function r: 2^E → ℝ_{≥0} that is normalized (r(∅) = 0), monotone (A ⊆ B ⇒ r(A) ≤ r(B)) and submodular (r(A ∪ B) + r(A ∩ B) ≤ r(A) + r(B)); it is integral if r is integer-valued, and matroid rank functions are the integral polymatroids with r({e}) ≤ 1. Its independence polytope is {x ≥ 0 : Σ_{e∈A} x_e ≤ r(A) for all A}.

Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [MatroidOptimization §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MatroidOptimization); [MatroidOptimization §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MatroidOptimization); [MatroidOptimization §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MatroidOptimization).  
Status of the work: planned for MatroidOptimization, after §4.1.  
Needed by 1 paper (not checked):

- [Lukas Kühne, Geva Yashfe, *On entropic and almost multilinear representability of matroids*, Duke Mathematical Journal 175 (2026), no. 8](https://doi.org/10.1215/00127094-2025-0047): as Polymatroid (real-valued, r(∅) = 0 not imposed)

### Polynomial hierarchy

Also: PH; Σᵖ_m; levels of the polynomial hierarchy; Πᵖ_m.  
For m≥1, Σᵖ_m is the class of languages L with x∈L iff ∃y₁∀y₂…Q_my_m R(x,y₁,…,y_m), the quantifiers alternating and each y_i ranging over {0,1}^(p(|x|)) for a fixed polynomial p, with R polynomial-time decidable; Σᵖ_0=P and Πᵖ_m=coΣᵖ_m. The polynomial hierarchy is PH=⋃_mΣᵖ_m, and it collapses to level m if PH=Σᵖ_m.

Built on: Complexity class P; Complexity class NP.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: computational complexity: probabilistic, oracle and quantum computation, counting complexity and approximate counting, and locally testable codes.  
Needed by 1 paper (not checked):

- [Swee Hong Chan, Igor Pak, *Equality cases of the Alexandrov–Fenchel inequality are not in the polynomial hierarchy*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.20): as Polynomial hierarchy level (the levels Σᵖ_m); Polynomial hierarchy (the union PH and its collapse to a finite level)

### Polynomial progression

Also: Polynomial configuration; Polynomial pattern; Nonlinear Roth configuration.  
Given polynomials P₁,…,P_m ∈ ℤ[y] with zero constant term, a polynomial progression in ℤ, or in an abelian group, is a tuple (x, x + P₁(y), …, x + P_m(y)); it is nontrivial if y ≠ 0, and a set A is free of the progression if it contains no nontrivial one. Arithmetic progressions are the case P_i(y) = iy, and the nonlinear Roth configuration is (x, x + y, x + y²).

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GowersUniformityNorms §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GowersUniformityNorms).  
Status of the work: planned for FourierAnalyticAdditiveCombinatorics, after §1.3.  
Needed by 1 paper (not checked):

- [Sarah Peluse, Sean Prendiville, *Quantitative bounds in the nonlinear Roth theorem*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01293-x): as Polynomial progression (integer polynomial progressions, nontrivial when y ≠ 0); Nonlinear Roth configuration (nonlinear Roth configuration x, x + y, x + y² with y ≠ 0, negative y allowed)

### Polynomial representation of the elliptic Hall algebra

Also: Schiffmann–Vasserot action; Action of the elliptic Hall algebra on symmetric functions; ζ · 1.  
Schiffmann and Vasserot construct an action of the elliptic Hall algebra E on Λ_{ℚ(q,t)}, realized on the equivariant K-theory of the Hilbert schemes of points in ℂ², in which the modified Macdonald polynomials are joint eigenvectors of one of the axis subalgebras; for ζ ∈ E, ζ·1 denotes the image of 1 ∈ Λ. In the normalization used for the shuffle theorems, the subalgebras Λ(X^{m,1}) act on 1 through powers of the nabla operator.

Built on: Elliptic Hall algebra; Ring of symmetric functions; Nabla operator; Modified Macdonald polynomial.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DAHAQuantumInvariants §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DAHAQuantumInvariants); [DAHAQuantumInvariants §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DAHAQuantumInvariants).  
Status of the work: planned for DAHAQuantumInvariants, after §2.2.  
Needed by 1 paper (not checked):

- [J. Blasiak, M. Haiman, J. Morse, A. Pun, G. Seelinger, *Dens, nests and the Loehr-Warrington conjecture*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1057): as Action of the elliptic Hall algebra on symmetric functions (normalization with f[−MX^{m,1}]·1 = ∇^m f)

### Polynomial-like map

Also: Quadratic-like map; Quadratic-like mapping; ql map.  
A polynomial-like map of degree d ≥ 2 is a proper holomorphic map f: U → V of degree d, where U and V are topological discs (simply connected domains, often Jordan domains) in ℂ with U compactly contained in V. It is quadratic-like when d = 2; it then has exactly one critical point, usually normalized to 0.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: renormalization of interval maps, quadratic-like maps and dissipative disc maps.  
Needed by 1 paper (not checked):

- [Dzmitry Dudko, Mikhail Lyubich, *MLC at Feigenbaum points*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.2): as Quadratic-like map (quadratic-like: degree two between Jordan domains, critical point at 0)

### Polynomially bounded o-minimal structure

Also: polynomially bounded structure; polynomially bounded expansion.  
An o-minimal expansion of the real field is polynomially bounded if every definable f:ℝ→ℝ satisfies |f(t)|≤t^N for some N∈ℕ and all sufficiently large t. By Miller’s dichotomy an o-minimal expansion of the real field is either polynomially bounded or defines the exponential function.

Built on: O-minimal structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LogicAndDefinabilityInNumberTheory, after §6.3.  
Needed by 1 paper (not checked):

- [Michael Bersudsky, Nimish A. Shah, Hao Xing, *Equidistribution of polynomially bounded o-minimal curves in homogeneous spaces*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0033): as Polynomially bounded structure (general)

### Polypositroid

A polypositroid is a convex polytope in a hyperplane ∑z_i=c of ℝⁿ that is both a generalized permutahedron and a type-A alcoved polytope.

Built on: Generalized permutahedron; Alcoved polytope.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CombinatorialConvexPolytopes, after §3.6.  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Polypositroid (general)

### Positive operator

Also: positivity-preserving operator; cone-preserving operator; positive linear map.  
A linear operator L on an ordered vector space, e.g. a space of real functions or a Banach lattice, or more generally a space with a closed cone K, is positive if it maps the cone into itself: φ≥0 implies Lφ≥0 (LK⊆K). Strictly positive variants require that strictly positive functions (interior points of K) are mapped to strictly positive ones. Positive operators satisfy Perron–Frobenius/Krein–Rutman-type statements about their spectral radius.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [OperatorsOnBochnerSpaces §2.1 Positive operators](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorsOnBochnerSpaces) (narrower).  
Status of the work: planned for PositiveOperatorsAndMuntzTheorems, after §1.1.  
Needed by 1 paper (not checked):

- [Polina L. Vytnova, Caroline L. Wormell, *Hausdorff dimension of the Apollonian gasket*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01311-y): as Positive operator (real-valued functions on the cube, tested on strictly positive functions; also applied to −∂_sL_s)

### Positroid cell

Also: open positroid cell; positroid stratum; positroid; positroid cell of a decorated permutation.  
For a collection M of k-subsets of [n], S_M={C∈Gr^{≥0}_{k,n}: Δ_I(C)>0 for I∈M, Δ_I(C)=0 for I∉M}; the nonempty S_M are the positroid cells (M is then a positroid). They partition Gr^{≥0}_{k,n}, each is homeomorphic to an open ball ℝ^d_{>0}, and they are in bijection with decorated permutations of [n] with k anti-excedances (Postnikov): S_π consists of the C whose columns satisfy that, for π(i)=j≠i, j is the first index cyclically after i with C_i∈span(C_{i+1},…,C_j), with zero columns at fixed points of one colour and columns outside the span of the others at fixed points of the other colour.

Built on: Totally nonnegative Grassmannian; Decorated permutation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: positroid combinatorics: plabic graphs, decorated and bounded affine permutations, pipe dreams.  
Needed by 1 paper (not checked):

- [Chaim Even-Zohar, Tsviqa Lakrec, Ran J. Tessler, *The amplituhedron BCFW triangulation*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-025-01316-1): as Positroid cell (matroid-stratum definition; ball structure gives the cell dimension); Positroid cell of a decorated permutation (cell S_π of a decorated permutation (Postnikov's bijection), black fixed points = zero columns)

### Precipitous ideal

Also: precipitousness.  
An ideal I on a set X (typically countably complete, e.g. on ω₁ or on P_ω₁(Y)) is precipitous if for every V-generic filter G on the nonzero part of P(X)/I the generic ultrapower Ult(V,G) is well founded in V[G].

Built on: Generic ultrapower.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorial set theory: clubs, stationary sets, ideals on cardinals and generic ultrapowers.  
Needed by 1 paper (not checked):

- [Dominik Adolf, Grigor Sargsyan, Nam Trang, Trevor M. Wilson, Martin Zeman, *Ideals and strong axioms of determinacy*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1041): as Precipitous ideal (general)

### Preperiodic point

Also: Preper(f); Eventually periodic point.  
A point x is preperiodic for a self-map f if fᵐ(x) = fⁿ(x) for some integers m > n ≥ 0, equivalently its forward orbit {fⁿ(x) : n ≥ 0} is finite, equivalently some iterate of x is periodic. Periodic points are the case n = 0, and Preper(f) denotes the set of preperiodic points.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticDynamics §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (same).  
Needed by 1 paper (not checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Preperiodic point (points of Pᵏ under an endomorphism)

### Prime form

Also: Schottky–Klein prime form; E(x,y).  
The prime form of a compact Riemann surface is E(x,y)=θ[δ](∫_x^y ω)/(h_δ(x)h_δ(y)) for a nonsingular odd half-integer characteristic δ, a (−1/2,−1/2)-form on R×R, multivalued with multipliers along b-cycles (single-valued on the universal cover). It is independent of δ, antisymmetric, and vanishes exactly to first order on the diagonal.

Built on: Theta function with half-integer characteristic; Holomorphic half-order differential; Abel–Jacobi map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic curves and their moduli: quasi-smooth derived stacks, compactified Jacobians and double ramification, stable quasimaps, Severi varieties and tropical plane curves, the prime form and real algebraic curves.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Prime form (expressed in the paper’s trivializations)

### Prime orbit counting function

Also: Periodic orbit counting function; π(T).  
For a flow with isolated periodic orbits, its prime orbit counting function π(T) is the cardinality of distinct periodic trajectories whose least positive period is at most T. Each geometric orbit is counted once, with repeated traversals excluded; the value may be infinite unless a finiteness hypothesis is supplied.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PoincareBendixson, after §3.1.  
Needed by 1 paper (not checked):

- [Masato Tsujii, Zhiyuan Zhang, *Smooth mixing Anosov flows in dimension three are exponentially mixing*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.2): as Prime orbit counting function (unweighted periodic-orbit count of a compact Anosov flow)

### Primitive closed geodesic

Also: prime closed geodesic.  
On a Riemannian manifold, a closed geodesic is a nonconstant geodesic γ: ℝ→X with γ(t+T)=γ(t), considered up to shift of parameter. It is primitive if T is its least period; on a closed negatively curved manifold this holds iff its free homotopy class is not a proper power. Orientation is part of the data. On a closed negatively curved manifold each nontrivial free homotopy class contains exactly one closed geodesic up to shift.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AnalyticNumberTheoryPartII §6.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartII); [RiemannianGeometry §R4.9.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry); [DGFloerPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloerPartII).  
Status of the work: planned for RiemannianGeometry, after §R4.6.  
Needed by 1 paper (not checked):

- [Nguyen Viet Dang, Gabriel Rivière, *Poincaré series and linking of Legendrian knots*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2023-0008): as Primitive closed geodesic (oriented, on a closed negatively curved surface; a marked point allowed for the trivial class)

### Pro-C completion of a group with operators

Also: Equivariant pro-C completion.  
Let Γ act by continuous automorphisms on a topological group G and let C be a class of finite discrete Γ-groups, with C̄ its closure under isomorphisms, finite direct products, Γ-stable subgroups, and equivariant quotients. The equivariant pro-C completion is the inverse limit G^C = lim_N G/N over open normal Γ-stable subgroups N for which G/N lies in C̄, with its inverse-limit topology and induced Γ-action. A group is of level C if its canonical map G → G^C is an isomorphism of topological Γ-groups; for trivial Γ this reduces to ordinary pro-C completion with this closure convention.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ProfiniteProPGroups §Layer 4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/ProfiniteProPGroups) (narrower).  
Status of the work: planned for ProfiniteProPGroups, after Layer 4.  
Needed by 1 paper (not checked):

- [Yuan Liu, Melanie Matchett Wood, David Zureick-Brown, *A predicted distribution for Galois groups of maximal unramified extensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/237-1): as Pro-C completion of a group with operators (Profinite Γ-groups and classes of finite Γ-groups closed under equivariant subquotients and finite products)

### Product condition

Also: Peres' product condition; λ·t_mix → ∞; t_rel = o(t_mix).  
A sequence of reversible Markov chains or processes satisfies the product condition if gap_n · t_mix^{(n)}(ε) → ∞ for some fixed ε ∈ (0, 1), where gap_n is the spectral gap, i.e. the relaxation time is o(t_mix). It is necessary for cutoff and, by Peres' conjecture, sufficient in many natural classes.

Built on: Mixing time; Spectral gap of a Markov chain.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MarkovChainMixing, after §2.4.  
Needed by 1 paper (not checked):

- [Justin Salez, *Cutoff for non-negatively curved diffusions*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01431-7): as Product condition (spectral gap λ_n, and the analogue κ_n t_mix^{(n)}(ε) → ∞ with the curvature κ_n)

### Product-free set

Also: Product-free subset of a group; Sum-free set (additive notation); Product-free triple; Cross product-free sets.  
A subset A of a group G is product-free if there are no a, b, c ∈ A, not necessarily distinct, with ab = c; in additive notation such sets are sum-free. More generally a triple (A, B, C) of subsets is (cross) product-free if ab = c has no solution with a ∈ A, b ∈ B, c ∈ C, so A is product-free exactly when (A, A, A) is.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SidonSetsAndLinearEquations §Sum-free sets.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SidonSetsAndLinearEquations) (narrower).  
Status of the work: planned for SidonSetsAndLinearEquations, after §3.1.  
Needed by 1 paper (not checked):

- [Peter Keevash, Noam Lifshitz, Dor Minzer, *On the largest product-free subsets of the alternating groups*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01273-1): as Product-free set (subsets of alternating groups); Product-free triple (cross version: triples (A, B, C) with no solution of ab = c)

### Projective billiard

Also: Projective billiard structure; Projective billiard reflection; Transversal line field; Tabachnikov projective billiard.  
A projective billiard is a planar curve C (or germ, or domain boundary) equipped with a transversal line field N: a line N(Q) through each Q ∈ C distinct from the tangent line T_QC. The reflection at Q acts on lines through Q as the projective involution fixing T_QC and N(Q), so lines a, b are exchanged iff (T_QC, N(Q), a, b) is harmonic; equivalently it is induced by the affine involution fixing T_QC pointwise and acting on N(Q) as central symmetry about Q. Euclidean billiards are the case where N is the normal line field.

Built on: Harmonic quadruple; Projective involution; Tangent line to a plane curve.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MathematicalBilliards, after §2.1.  
Needed by 1 paper (not checked):

- [Alexey Glutsyuk, *On rationally integrable planar dual and projective billiards*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01422-8): as Transversal line field on a curve (the transversal line field N itself, continuous, C^k or analytic); Projective billiard (general)

### Projective hierarchy

Also: Σ¹ₙ, Π¹ₙ, Δ¹ₙ; Analytic set; Coanalytic set; Projective set.  
In a Polish space X, Σ¹₁ is the class of analytic sets (projections of closed subsets of X × ℕ^ℕ), Π¹ₙ consists of the complements of Σ¹ₙ sets, Σ¹_{n+1} of the projections of Π¹ₙ subsets of X × ℕ^ℕ, and Δ¹ₙ = Σ¹ₙ ∩ Π¹ₙ (boldface). By Suslin's theorem Δ¹₁ is the class of Borel sets; the projective sets are the union over n.

Built on: Borel hierarchy.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [BorelEquivalenceRelations §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BorelEquivalenceRelations); [CountableStructureSpaces §Layer 3 — Trees, boundedness and the tree representation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableStructureSpaces); [CountableStructureSpaces §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableStructureSpaces).  
Status of the work: planned for a new roadmap: classical descriptive set theory: the Borel and projective hierarchies, complete sets, Wadge classes and Borel codes.  
Needed by 1 paper (not checked):

- [J. P. Aguilera, *The metamathematics of separated determinacy*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01322-3): as Projective hierarchy (subsets of Baire space and its powers)

### Projective involution

Also: Involutive homography; Projective involution of a line.  
A projective involution of a projective line L over ℝ or ℂ is a projective transformation σ of L with σ ∘ σ = id and σ ≠ id. Over ℂ it has exactly two fixed points, over ℝ two or none; it is determined by two swapped pairs, or by a fixed point and one swapped pair.

Built on: Möbius transformation.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ArithmeticDynamics §6.4 Translation by a 2-torsion point acts on the x-line by a Möbius involution](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics).  
Status of the work: planned for ProjectiveConfigurationTheorems, after §1.3.  
Needed by 1 paper (not checked):

- [Alexey Glutsyuk, *On rationally integrable planar dual and projective billiards*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01422-8): as Projective involution (real and complex projective lines)

### Projective special linear group

Also: PSL(n, ℝ); PSL(2, ℝ); PSL_n.  
PSL(n, K) is the quotient of SL(n, K) by its centre, the scalar matrices ζI with ζⁿ = 1. For K = ℝ it is a connected real Lie group with Lie algebra sl(n, ℝ), and PSL(2, ℝ) = SL(2, ℝ)/{±I} acts faithfully on the upper half-plane by Möbius transformations.

Built on: Special linear group as a Lie group; Möbius transformation.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FuchsianOrbifolds §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifolds); [FiniteTwoTransitiveGroups §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteTwoTransitiveGroups).  
Status of the work: planned for LieGroups, after §5.3.  
Needed by 1 paper (not checked):

- [Ralf Spatzier, Kurt Vinhage, *Cartan actions of higher rank abelian groups and their classification*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1033): as Projective special linear group (PSL(2, ℝ) and PSL(n, ℝ) as real Lie groups)

### Proximal sampler

Also: Restricted Gaussian dynamics; Restricted Gaussian oracle sampler; Alternating Gaussian sampler.  
For a probability measure ν on ℝⁿ and step size η > 0, the proximal sampler is the Markov chain whose step from x draws y ~ N(x, ηI) and then draws x′ from the probability measure proportional to exp(−‖x′ − y‖²/(2η)) ν(dx′) (the restricted Gaussian oracle). It is the x-marginal of the two-block Gibbs sampler for the joint law ν(dx) N(x, ηI)(dy), hence reversible with respect to ν.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LangevinAndHamiltonianMonteCarlo, after §1.4.  
Needed by 1 paper (not checked):

- [Yuansi Chen, Ronen Eldan, *Localization schemes: A framework for proving mixing bounds for Markov chains*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0063): as Restricted Gaussian dynamics (arbitrary probability ν on ℝⁿ, step η; the composite update P_RGD,η(ν))

### Pseudo-effective numerical cycle class

Also: Pseudo-effective class.  
A numerical cycle class on a projective variety is pseudo-effective if it belongs to the closure of the convex cone generated by classes of effective cycles in the relevant real numerical cycle space. The associated order is α≤β exactly when β−α is pseudo-effective; for a Weil b-class in the modelwise convention, require every incarnation on a smooth projective model to be pseudo-effective.

Built on: Numerical cycle space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [SingularHermitianMetricsAndL2Methods §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §1.5.  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Pseudo-effective class (numerical cycles, divisors and Weil b-classes over projective models)

### Pseudo-rotation

Also: irrational pseudo-rotation.  
An area- and orientation-preserving diffeomorphism (or homeomorphism) of an annulus, disc or sphere whose periodic points are only those forced by topology, as for an irrational rotation. That is: none on the annulus, exactly one fixed point and no other periodic point on the disc, exactly two fixed points and no other periodic point on the sphere. No Diophantine condition on the rotation number is imposed in general.

Built on: Symplectomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: dynamical systems: symbolic dynamics and Markov partitions, ample groupoids, rotation theory of surface homeomorphisms, caustics and billiards, secular theory of the N-body problem, and escaping sets of entire functions.  
Needed by 1 paper (not checked):

- [Pierre Berger, *Analytic pseudo-rotations*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.3): as Pseudo-rotation (analytic, on the cylinder/annulus and the sphere)

### Pullback and pushforward of numerical class

A proper morphism f:X→Y induces pushforward on numerical cycle classes by pushing an integral cycle to its degree times its image when dimensions agree and to zero otherwise; pullback on dual numerical classes is characterized by ⟨f^*α,z⟩=⟨α,f_*z⟩. On smooth projective varieties this is the usual intersection adjunction, while on singular varieties dual pullback is realized by pulling back vector bundles and their Chern classes; a flat morphism also has cycle pullback by inverse-image cycles with their multiplicities.

Built on: Algebraic Chern class; Intersection product; Numerical cycle space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [MotivesAndAlgebraicCycles §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §0.5.  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Pullback and pushforward of numerical class (projective morphisms between smooth models and Chern-class pullbacks on normal varieties)

### Pure simplicial complex

Also: Pure complex.  
A finite simplicial complex is pure if all its maximal faces (facets) have the same size d, equivalently if every face is contained in a face of size d.

Built on: Abstract simplicial complex.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [ConnectedLayerFamilies §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConnectedLayerFamilies) (same); [QuasiregularMaps §6.1 Smooth triangulations of boundaryless manifolds](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuasiregularMaps).  
Status of the work: defined in ConnectedLayerFamilies (Conventions).  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Pure simplicial complex (facets of size d)

### Quadratic-like germ

Also: Polynomial-like germ.  
Two quadratic-like maps f: U → V and f′: U′ → V′ with connected filled Julia sets define the same quadratic-like germ if K(f) = K(f′) and f = f′ on some neighbourhood of this set. Germs are usually considered up to affine conjugacy, normalized by putting the critical point at 0 (and fixing a linear scale), and renormalization operators act on germs.

Built on: Polynomial-like map; Filled Julia set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: renormalization of interval maps, quadratic-like maps and dissipative disc maps.  
Needed by 1 paper (not checked):

- [Dzmitry Dudko, Mikhail Lyubich, *MLC at Feigenbaum points*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.2): as Quadratic-like germ (connected filled Julia set, critical point normalized by affine rescaling)

### Quadratic-like renormalization

Also: Douady–Hubbard renormalization; DH renormalization; Primitive renormalization; Satellite renormalization; Prerenormalization.  
A quadratic-like map f with connected filled Julia set is renormalizable with period p > 1 if a restriction fᵖ: U₁ → V₁ of the p-th iterate, with U₁ containing the critical point, is quadratic-like with connected filled Julia set K₁ (the little Julia set) and the sets fⁱ(K₁), 0 ≤ i < p, are pairwise disjoint except that they may touch at their β-fixed points. Such a restriction is a prerenormalization, and its germ up to affine rescaling is the renormalization Rf, taken with the least admissible period. It is primitive if the little Julia sets fⁱ(K₁) are pairwise disjoint and satellite if they touch.

Built on: Polynomial-like map; Filled Julia set; Quadratic-like germ; β-fixed point.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: renormalization of interval maps, quadratic-like maps and dissipative disc maps.  
Needed by 1 paper (not checked):

- [Dzmitry Dudko, Mikhail Lyubich, *MLC at Feigenbaum points*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.2): as Douady–Hubbard renormalization (Douady–Hubbard renormalization, smallest next eligible period, germ up to linear rescaling); Primitive renormalization (primitive type: little filled Julia sets pairwise disjoint); Satellite renormalization (satellite type: little filled Julia sets meeting at their β-fixed points)

### Quadrature domain

Also: Domain of quadrature; Domain with a Schwarz function.  
A domain Ω ⊊ ℂ̂ is a quadrature domain if it admits a Schwarz function: a continuous function S on cl Ω, meromorphic in Ω, with S(z) = z̄ on ∂Ω. A simply connected domain is a quadrature domain iff its Riemann map from the disc is a rational function.

Built on: Riemann map; Riemann sphere.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for ConformalMapping, after §4.2.  
Needed by 1 paper (not checked):

- [Curtis T. McMullen, *The question mark function, welding, and complex dynamics*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01405-9): as Quadrature domain (simply connected, defined by a rational Riemann map)

### Quantized enveloping algebra

Also: quantum group; Drinfeld–Jimbo quantum group; U_q(𝔤); U′_q(𝔤).  
For a symmetrizable Cartan datum (finite or Kac–Moody, e.g. affine) with weight lattice P and dual lattice P^∨, U_q(𝔤) is the ℚ(q)-algebra generated by E_i, F_i (i∈I) and K_h (h∈P^∨). The relations are K₀=1, K_hK_{h′}=K_{h+h′}, K_hE_iK_{−h}=q^{⟨h,α_i⟩}E_i, K_hF_iK_{−h}=q^{−⟨h,α_i⟩}F_i, [E_i,F_j]=δ_ij(K_i−K_i^{−1})/(q_i−q_i^{−1}) with K_i=K_{d_iα_i^∨}, and the quantum Serre relations ∑_{r=0}^{1−a_ij}(−1)^rE_i^{(r)}E_jE_i^{(1−a_ij−r)}=0 for i≠j (likewise for F), with divided powers in q_i-integers. The derived algebra U′_q uses only h in the span of the coroots.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [QuantumEnvelopingAlgebras §1.3a The Serre presentation theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumEnvelopingAlgebras) (same); [QuantumEnvelopingAlgebras §1.1 The presentation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumEnvelopingAlgebras) (same).  
Status of the work: planned for QuantumEnvelopingAlgebras, after §1.3a.  
Needed by 1 paper (not checked):

- [Jonah Blasiak, Jennifer Morse, Anna Pun, *Demazure crystals and the Schur positivity of Catalan functions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01237-5): as Quantized enveloping algebra (affine type A datum and its derived subalgebra; finite sl_ℓ, gl_ℓ data)

### Quantum circuit

Also: quantum circuit family; uniform quantum circuit family; circuit size; gate complexity; circuit width; number of qubits.  
A quantum circuit on m qubits is a finite sequence of gates from a fixed gate set, applied to the register initialised to |x⟩|0⋯0⟩ (classical input plus ancillas) and followed by computational-basis measurement of designated output qubits; a run yields a random output string with the Born-rule distribution. Its size (gate complexity) is the number of gates and its width (space) is the number m of qubits including ancillas. A family (C_n) indexed by input length is uniform if C_n is computable from n in classical polynomial time.

Built on: Qubit; Quantum gate; Computational-basis measurement.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: computational complexity: probabilistic, oracle and quantum computation, counting complexity and approximate counting, and locally testable codes.  
Needed by 1 paper (not checked):

- [Cédric Pilatte, *Unconditional correctness of recent quantum algorithms for factoring and computing discrete logarithms*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10023): as Quantum circuit (uniform families indexed by bit length n, with measurement); Gate complexity of a quantum circuit (its size: number of elementary gates as a function of n); Space complexity of a quantum circuit (its width: total number of qubits including ancillas as a function of n)

### Quantum gate

Also: elementary gate; universal gate set; unitary gate.  
A quantum gate on an n-qubit register is a unitary operator acting as U⊗I, for a unitary U on a bounded number (typically one to three) of chosen qubits and the identity on the others. Elementary gates come from a fixed finite gate set (e.g. Hadamard, phase/T, CNOT, Toffoli), which is universal if circuits over it approximate every unitary arbitrarily well.

Built on: Qubit.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [QuantumOptimization §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumOptimization).  
Status of the work: planned for a new roadmap: computational complexity: probabilistic, oracle and quantum computation, counting complexity and approximate counting, and locally testable codes.  
Needed by 1 paper (not checked):

- [Cédric Pilatte, *Unconditional correctness of recent quantum algorithms for factoring and computing discrete logarithms*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10023): as Quantum gate (fixed finite universal gate set on 1–3 qubits)

### Quantum surface

Also: LQG surface; γ-quantum surface; beaded quantum surface.  
For γ∈(0,2] and Q=2/γ+γ/2, a γ-quantum surface is an equivalence class of pairs (D,h), with D⊆ℂ a domain and h a distribution (typically a GFF variant), possibly with marked interior or boundary points. (D,h)∼(D̃,h̃) if some conformal map ψ:D→D̃ taking marked points to marked points satisfies h=h̃∘ψ+Q log|ψ′|. The LQG measures transform covariantly, so area and boundary length are intrinsic to the class. A beaded quantum surface is a countable ordered chain of doubly marked quantum surfaces.

Built on: Liouville quantum gravity measure; Gaussian free field.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: probabilistic Liouville conformal field theory and its conformal bootstrap.  
Needed by 1 paper (not checked):

- [Konstantinos Kavvadias, Jason Miller, Lukas Schoug, *Conformal removability of non-simple Schramm-Loewner evolutions*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01427-3): as Quantum surface (general, including beaded surfaces)

### Quantum wedge

Also: α-quantum wedge; weight-W quantum wedge; thick quantum wedge; thin quantum wedge.  
Fix γ∈(0,2) and Q=2/γ+γ/2. For α<Q, the (thick) α-quantum wedge is the doubly marked quantum surface (ℍ,h,0,∞) whose field, in the circle-average embedding, has semicircle average B_{2s}+αs on the semicircle of radius e^{−s} for s≥0 (B a standard Brownian motion). For s<0 the average is an independent drifted Brownian motion conditioned on a positivity event, and the lateral part is independent and distributed as that of a free-boundary GFF on ℍ. For α∈(Q,Q+γ/2) the thin wedge is the beaded quantum surface with one doubly marked bead per excursion from 0 of a Bessel process of dimension δ=2+2(Q−α)/γ. Both are also parametrised by the weight W=γ(γ/2+Q−α); the wedge is thick iff W≥γ²/2.

Built on: Quantum surface; Gaussian free field; Brownian motion; Bessel process; Circle average of a distribution.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: probabilistic Liouville conformal field theory and its conformal bootstrap.  
Needed by 1 paper (not checked):

- [Konstantinos Kavvadias, Jason Miller, Lukas Schoug, *Conformal removability of non-simple Schramm-Loewner evolutions*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01427-3): as Quantum wedge (thick and thin wedges; weights 3γ²/2−2 and 2−γ²/2 used for the cut-point measure)

### Quartic single-site measure

Also: φ⁴ a priori measure; quartic a priori distribution.  
A quartic single-site measure is the probability law on ℝ with density Z⁻¹exp(−λt⁴+bt²+ht) relative to Lebesgue measure, where λ>0 and b,h are real. Its unnormalized weight may instead be used as an a priori measure in a Gibbs specification, since the finite positive scalar Z is absorbed by the full partition function.

Built on: Partition function.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [ConstructiveFieldTheoryPhi4 §0.2 The φ⁴, Gaussian and Ising single-site measures](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower).  
Status of the work: defined in ConstructiveFieldTheoryPhi4 §0.2.  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Quartic single-site measure (even law h=0, λ>0 and b∈ℝ)

### Quasi-attractor

A quasi-attractor of a homeomorphism f is a compact invariant set with a basis of neighbourhoods U each of which is a trapping region, f(cl U) ⊆ U. In the C¹-generic literature it is in addition required to be a chain-recurrence class.

Built on: Trapping region; Chain-recurrence class.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PoincareBendixson, after §2.3.  
Needed by 1 paper (not checked):

- [Sylvain Crovisier, Enrique Pujals, Charles Tresser, *Mildly dissipative diffeomorphisms of the disk with zero entropy*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a1): as Quasi-attractor (compact invariant set with a basis of trapping neighbourhoods; applied to generalized odometer classes)

### Quasicircle

Also: K-quasicircle; quasiconformal circle.  
A quasicircle is a Jordan curve in the Riemann sphere that is the image of the unit circle under a quasiconformal self-homeomorphism of the sphere. It is a K-quasicircle if that map can be chosen K-quasiconformal. By Ahlfors' criterion, a bounded Jordan curve in ℂ is a quasicircle iff there is C such that, for any two of its points z and w, the smaller-diameter arc between them has diameter at most C|z−w|.

Built on: Quasiconformal map; Interior of a Jordan curve.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §7.4.  
Needed by 1 paper (not checked):

- [Willie Rush Lim, *A priori bounds and degeneration of Herman rings with bounded type rotation number*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01369-2): as Quasicircle (general)

### Quasimodular form

Also: Quasi-modular form.  
A quasimodular form of weight k and depth ≤ p for a finite-index subgroup Γ ⊆ SL₂(ℤ) is a holomorphic f on the upper half-plane, of moderate growth at the cusps, with holomorphic f₀ = f, f₁, …, f_p such that (cτ+d)^{−k} f(γτ) = Σ_{j=0}^{p} f_j(τ)(c/(cτ+d))^j for all γ ∈ Γ. Equivalently f is the constant term in 1/Im τ of an almost holomorphic modular form. For SL₂(ℤ) they form the ring ℂ[E₂,E₄,E₆].

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularFormsPartII §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularFormsPartII) (same).  
Needed by 1 paper (not checked):

- [Philip Engel, Peter Smillie, Jan Goedgebeur, *Exact enumeration of fullerenes*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0037): as Quasimodular form (weight 2, level t: a modular form plus a multiple of E₂, E₂(q^t) of level t)

### Quasisymmetric coinvariant ring

Also: QSCoinv_n; ring of quasisymmetric coinvariants.  
QSCoinv_n=ℤ[x₁,…,x_n]/J_n, where J_n is the ideal of the full polynomial ring generated by the quasisymmetric polynomials without constant term (the f−f(0), f∈QSym_n). It is a graded ring, analogous to the classical coinvariant ring for symmetric polynomials, and Aval–Bergeron–Bergeron showed its rank is the Catalan number C_n.

Built on: Quasisymmetric polynomial.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SymmetricFunctions, after §5.1.  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Quasisymmetric coinvariant ring (integer coefficients)

### Quasisymmetric polynomial

Also: QSym_n; quasisymmetric function.  
A polynomial f∈R[x₁,…,x_n] (R commutative, typically ℤ) is quasisymmetric if, for every sequence (a₁,…,a_k) of positive integers, the coefficient of x_{i₁}^{a₁}⋯x_{i_k}^{a_k} is the same for all i₁<⋯<i_k. These polynomials form a subring QSym_n containing the symmetric polynomials, with basis the monomial quasisymmetric polynomials M_α, ℓ(α)≤n. Letting n→∞ gives the ring QSym of quasisymmetric functions.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SymmetricFunctions §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions) (same).  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Quasisymmetric polynomial (integer coefficients, n variables)

### Qubit

Also: quantum bit; n-qubit register; state space of n qubits; computational basis.  
The state space of an n-qubit register is the Hilbert space (ℂ²)^{⊗n}≅ℂ^{{0,1}ⁿ}, with orthonormal computational basis |x⟩, x∈{0,1}ⁿ. A pure state is a unit vector, taken up to a global phase where relevant, and a single qubit is the case n=1.

Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [QuantumErrorCorrection §States and operators.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumErrorCorrection) (same); [QuantumOptimization §Qubits.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumOptimization) (same).  
Status of the work: defined in QuantumErrorCorrection.  
Needed by 1 paper (not checked):

- [Cédric Pilatte, *Unconditional correctness of recent quantum algorithms for factoring and computing discrete logarithms*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10023): as Qubit (n-qubit pure states)

### Quotient Boolean algebra by an ideal

Also: P(X)/I; ideal forcing P_I; forcing with I-positive sets.  
For an ideal I on a set X, P(X)/I is the quotient of the Boolean algebra P(X) by I: A and B are identified when A△B∈I, and [A]≤[B] iff A∖B∈I. As a forcing notion one uses its nonzero elements, the classes of I-positive sets (sets not in I).

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Forcing §Measure algebra and random forcing](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Forcing).  
Status of the work: planned for BooleanAlgebrasAndStoneDuality, after §2.2.  
Needed by 1 paper (not checked):

- [Dominik Adolf, Grigor Sargsyan, Nam Trang, Trevor M. Wilson, Martin Zeman, *Ideals and strong axioms of determinacy*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1041): as Quotient Boolean algebra of an ideal (forcing with the nonzero elements)

### Quotient of a simplicial complex by a group action

Also: Simplicial quotient; Orbit complex; Γ\X.  
For a group Γ acting by simplicial automorphisms on a simplicial complex X, the quotient Γ\X has the Γ-orbits of vertices as vertices and the images of faces of X as faces. It is a simplicial complex with the local structure of X when the quotient map is injective on every closed vertex star (e.g. when each nontrivial element moves every vertex to distance at least 3 in the 1-skeleton); then links in Γ\X are isomorphic to the corresponding links of X, and Γ\X is finite when Γ has finitely many orbits of faces.

Built on: Abstract simplicial complex; Link of a face; Simplicial isomorphism.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CoboundaryExpansion §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CoboundaryExpansion).  
Status of the work: planned for GeometricTopology, after §11.1.  
Needed by 1 paper (not checked):

- [Shai Evra, Tali Kaufman, *Bounded degree cosystolic expanders of every dimension*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1019): as Simplicial quotient (locally finite complexes, quotient map injective on stars so links are preserved, finitely many faces)

### R-sequenceable group

Also: R-sequencing.  
An R-sequencing of a finite group G of order n is an ordering b₁ = e, b₂, …, b_n of its elements such that the partial products b₁, b₁b₂, …, b₁⋯b_{n−1} are pairwise distinct and b₁b₂⋯b_n = e; G is R-sequenceable if it has an R-sequencing.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SteinerTripleSystemsAndQuasigroups, after §2.3.  
Needed by 1 paper (not checked):

- [Alp Müyesser, Alexey Pokrovskiy, *A random Hall-Paige conjecture*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01328-x): as R-sequenceable group (general)

### Radical discriminant

Also: Discriminant radical norm.  
Let L/K be a finite separable extension of global fields and choose the ring of integers O_K, or a ring of functions regular away from specified infinite places in the function-field case. Its radical discriminant is N(rad(𝔡_(L/K))), where 𝔡_(L/K) is the relative discriminant ideal in this ring, so it equals the product of the absolute norms of the distinct finite primes ramified in L/K. In a function field with chosen constant field F_q this is q raised to the sum of the degrees of the finite ramified places, and ramification multiplicities are discarded.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ArithmeticStatisticsPartVIII §Counting unramified h extensions via semidirect extensions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartVIII) (narrower); [InverseGaloisAndArithmeticFundamentalGroups §The marked extension count over `𝔽_q(t)`.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (narrower).  
Status of the work: planned for GlobalFields, after §1.6.  
Needed by 1 paper (not checked):

- [Yuan Liu, Melanie Matchett Wood, David Zureick-Brown, *A predicted distribution for Galois groups of maximal unramified extensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/237-1): as Radical discriminant (Products of distinct ramified rational primes over Q, or q to the sum of finite ramified-place degrees over F_q(t))

### Ramanujan complex

Also: Ramanujan complex of type Ã_d; Ramanujan quotient of a Bruhat–Tits building.  
Let B be the Bruhat–Tits building of PGL_m(F), F a nonarchimedean local field with residue field of size q, with colour adjacency operators A_1, …, A_{m−1} (A_k joins vertices whose colours differ by k; its valency is the Gaussian binomial [m choose k]_q). A finite quotient X = Γ\B by a group of automorphisms preserving edge colours (differences of vertex colours), with links preserved, is a Ramanujan complex if every joint eigenvalue of (A_k) on functions on X, other than the trivial ones of colour-character eigenfunctions, lies in the joint ℓ²-spectrum of (A_k) on B, namely {(q^{k(m−k)/2} e_k(z_1, …, z_m))_k : |z_i| = 1, ∏ z_i = 1}. For m = 2 these are the Ramanujan graphs: (q+1)-regular graphs whose nontrivial eigenvalues lie in [−2√q, 2√q].

Built on: Bruhat–Tits building of PGL_n; Quotient of a simplicial complex by a group action; Gaussian binomial coefficient.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IharaZetaFunction §5.3 Ramanujan graphs and the Riemann hypothesis](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IharaZetaFunction) (narrower).  
Status of the work: planned for a new roadmap: combinatorics: high-dimensional expanders, Zarankiewicz numbers and Sidorenko hypergraphs, and sequencings, Latin transversals and zero-sum partitions.  
Needed by 1 paper (not checked):

- [Shai Evra, Tali Kaufman, *Bounded degree cosystolic expanders of every dimension*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1019): as Ramanujan complex (type Ã_{m−1}, colour adjacency operators, explicit joint spectrum; m = d + 2 in the instance)

### Ramification index of an extension of valued fields

Also: e(L/K); ramification index; index of value groups.  
For an extension (L,w)/(K,v) of valued fields, the ramification index is e=[w(L^×):v(K^×)], the index of the value group of K in that of L; it is finite, at most [L:K], when L/K is finite. For discrete valuations it is the exponent of the prime in the factorisation of the extended maximal ideal.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [DefectOfValuedFields §0.1 Ramification index and residue degree of a prolongation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DefectOfValuedFields).  
Status of the work: defined in DefectOfValuedFields §0.1.  
Needed by 1 paper (not checked):

- [Franziska Jahnke, Konstantinos Kartas, *Beyond the Fontaine-Wintenberger theorem*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1056): as Ramification index (possibly non-discrete value groups)

### Random walk

Also: Random walk with i.i.d. increments; Partial-sum process.  
A random walk on ℝ^d, or on an abelian group, with step law ν started at 0 is the sequence S₀ = 0, S_j = X₁ + ⋯ + X_j, where X₁, X₂, … are independent with common law ν; finite-horizon versions stop at j = N, and a walk started at x adds x. On a nonabelian group the increments are multiplied on the right.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [RandomWalksConditionedToStayPositive §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomWalksConditionedToStayPositive) (narrower); [LocalLimitTheorems §Summands.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalLimitTheorems) (narrower); [RandomWalksOnFiniteGroups §1.1 Convolution powers and the walk](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomWalksOnFiniteGroups) (narrower).  
Status of the work: defined in RandomWalksConditionedToStayPositive (Conventions).  
Needed by 1 paper (not checked):

- [Guillaume Barraquand, Ivan Corwin, Zongrui Yang, *Stationary measures for integrable polymers on a strip*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01277-x): as Random walk (finite horizon on ℝ with geometric or log-inverse-gamma increments; two independent walks)

### Random walk entropy

Also: Garsia entropy; Avez entropy; Asymptotic entropy; Entropy rate of a random walk.  
For a probability measure ν with finite Shannon entropy on a countable semigroup, its random walk entropy is h(ν) = lim_n H(ν^{*n})/n = inf_n H(ν^{*n})/n, the limit existing by subadditivity (natural logarithms). For an iterated function system with probabilities p, the Garsia entropy is the random walk entropy of Σ_j p_j δ_{f_j} in the semigroup of maps: lim_n H(f_{ξ₁}∘⋯∘f_{ξₙ})/n for i.i.d. ξ_k of law p, outcomes being identified only when the composed maps are equal.

Built on: Shannon entropy.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for KestenAmenabilityAndSpectralRadius, after §3.4.  
Needed by 1 paper (not checked):

- [Ariel Rapaport, Péter P. Varjú, *Self-similar measures associated to a homogeneous system of three maps*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0019): as Garsia entropy (homogeneous IFS on ℝ, jointly over a parameter set U: the random translation sums are taken as functions on U, equal only when equal on all of U)

### Rank of a hypergraph

Also: ℓ-bounded hypergraph; Bounded-rank hypergraph; Maximum edge size.  
The rank of a hypergraph is the maximum size of its edges; a hypergraph is ℓ-bounded if every edge has at most ℓ vertices, with no uniformity required.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for Regularity, after §0.1.  
Needed by 1 paper (not checked):

- [Jinyoung Park, Huy Pham, *A proof of the Kahn–Kalai conjecture*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1028): as Bounded-rank hypergraph (ℓ-bounded hypergraphs)

### Rank of a parabolic fixed point

Also: rank of a cusp; k_p; k_max; k_min.  
For a parabolic limit point p of a discrete group Γ of isometries of a rank one symmetric space, the rank of p is often defined as 2δ_{Γ_p}, twice the critical exponent of its stabiliser. In real hyperbolic space this equals the rank of a finite-index free abelian subgroup of Γ_p, the usual rank of the cusp; in complex, quaternionic and octonionic hyperbolic spaces, where Γ_p acts on a generalised Heisenberg group, it is a weighted rank and can differ from the virtual rank of Γ_p.

Built on: Parabolic limit point; Critical exponent of a discrete group.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Osama Khalil, *Exponential mixing via additive combinatorics*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1076): as Rank of a parabolic fixed point (2δ_{Γ_p}; k_max and k_min over the cusps of Γ)

### Ranked cluster sizes

Also: largest cluster size; second-largest cluster size; |K₁|, |K₂|; ranked component sizes.  
For a finite graph, e.g. the open subgraph of a percolation configuration, list its connected components (clusters) K₁,K₂,… in nonincreasing order of vertex number, ties broken arbitrarily. |K_i| is the i-th largest cluster size, set to 0 if there are fewer than i components. Only the sizes are canonical.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [BranchingProcessesAndRandomGraphs §Random graphs.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BranchingProcessesAndRandomGraphs) (narrower).  
Status of the work: planned for BranchingProcessesAndRandomGraphs, after §4.2.  
Needed by 1 paper (not checked):

- [Philip Easo, Tom Hutchcroft, *Supercritical percolation on finite transitive graphs I: Uniqueness of the giant component*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0066): as Ranked cluster size (largest and second-largest open clusters in Bernoulli percolation)

### Rate of a code

Also: Code rate; Information rate.  
The rate of a code C ⊆ Σ^n of positive blocklength n over an alphabet of size q is ρ(C) = log_q|C|/n. For a linear code over 𝔽_q it equals dim(C)/n.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [ExpanderCodes §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExpanderCodes) (narrower).  
Status of the work: defined in ExpanderCodes (Conventions).  
Needed by 1 paper (not checked):

- [Irit Dinur, Shai Evra, Ron Livne, Alexander Lubotzky, Shahar Mozes, *Good Locally Testable Codes*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.3): as Rate (nonempty binary linear codes)

### Rational Kronecker factor

Also: K_rat(T); rational spectrum factor.  
For a measure-preserving transformation T, the rational Kronecker factor K_rat(T) is the factor whose L² space is the closed linear span of the eigenfunctions of T with eigenvalues roots of unity (f∘T=e^{2πit}f with t∈ℚ/ℤ); equivalently the closure of the union of the spaces of T^r-invariant functions, r≥1. For non-ergodic T it contains the nonconstant T-invariant functions.

Built on: Factor of a measure-preserving system; Measurable eigenfrequency of a flow.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ClassicalErgodicTheory, after §2.3.  
Needed by 1 paper (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Rational Kronecker factor (general, without ergodicity)

### Rational polygon

A simple Euclidean polygon is rational if every interior angle is a rational multiple of π. Equivalently, the group generated by the linear reflections in its side directions is finite; this is a condition on angles and directions, not on rational coordinates of vertices.

Built on: Polygonal domain.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (same).  
Needed by 1 paper (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Rational polygon (planar billiard polygons, distinguished from non-rational tables)

### Rationally smooth point

Also: ℚ-smooth point; Rationally nonsingular point.  
A point x of an n-dimensional complex algebraic variety X is rationally smooth if for all y in a neighbourhood of x, H^i(X, X ∖ {y}; ℚ) is ℚ for i = 2n and 0 otherwise. A point of a toric variety X_Σ is rationally smooth iff it lies in the open set of a simplicial cone.

Built on: Simplicial fan.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Orbifolds §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds); [WeilConjectures §6.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures); [DeligneWeightsAndPurity §7.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity).  
Status of the work: planned for Orbifolds, after §5.4.  
Needed by 1 paper (not checked):

- [Karim A. Adiprasito, Igor Pak, *All triangulations have a common stellar subdivision*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01423-7): as Rationally smooth point (toric varieties)

### RCA₀

Also: Recursive comprehension axiom; RCA_0; Base theory of reverse mathematics.  
RCA₀ is the subsystem of second-order arithmetic whose axioms are the basic axioms for (ℕ, 0, 1, +, ·, <) as a discrete ordered semiring, the Σ⁰₁-induction scheme, and the Δ⁰₁-comprehension scheme. Its ω-models are exactly the Turing ideals.

Built on: Language of second-order arithmetic.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: descriptive set theory and second-order arithmetic: countable Borel equivalence relations and Borel graphs, Polish group actions and turbulence, the analytical hierarchy, recursive ordinals and subsystems of arithmetic.  
Needed by 1 paper (not checked):

- [J. P. Aguilera, *The metamathematics of separated determinacy*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01322-3): as Recursive Comprehension RCA0 (base theory of the instance's results)

### Real exponential field

Also: ℝ_exp; (ℝ,<,+,·,exp).  
The structure (ℝ,<,+,·,0,1,exp), the ordered real field expanded by the total exponential function. Its definable sets allow arbitrary real parameters and quantifiers. It is model complete and o-minimal (Wilkie).

Built on: O-minimal structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LogicAndDefinabilityInNumberTheory §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (same).  
Needed by 1 paper (not checked):

- [Gal Binyamini, Dmitry Novikov, Benny Zak, *Wilkie’s conjecture for Pfaffian structures*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.5): as Real exponential field (definability with real parameters)

### Real oval

Also: oval; real component.  
For a compact Riemann surface R with antiholomorphic involution τ, the real ovals are the connected components of the fixed-point set R^τ; each is a smoothly embedded circle.

Built on: Antiholomorphic involution.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic curves and their moduli: quasi-smooth derived stacks, compactified Jacobians and double ramification, stable quasimaps, Severi varieties and tropical plane curves, the prime form and real algebraic curves.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Real oval (M-curves, with a distinguished oval X₀)

### Real Rel flow

Also: Real REL flow; horizontal Rel flow; Rel_{tv}.  
For v in the real Rel subspace Z of a stratum (k≥2 labelled singularities), the real Rel flow is the partially defined flow (t,q)↦Rel_{tv}(q) obtained by integrating the locally constant vector field v in period coordinates, so dev(Rel_{tv}q)=dev(q)+tv while absolute periods and all vertical periods stay fixed; its domain is the set of (t,q) for which the integral curve exists. By Bainbridge–Smillie–Weiss it is defined for all t∈ℝ on the invariant set of surfaces without horizontal saddle connections, where it gives an action of the additive group Z commuting with the horocycle flow.

Built on: Rel subspace; Rel foliation; Period coordinates; Saddle connection; Stratum of translation surfaces; Horocycle flow on a stratum.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 1 paper (not checked):

- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Real Rel flow (the Z-action on surfaces without horizontal saddle connections, restricted to a conull invariant set)

### Real stable polynomial

Also: Stable polynomial; Polynomial with the half-plane property.  
A polynomial f ∈ ℝ[z₁,…,z_n] is (real) stable if f ≡ 0 or f(z) ≠ 0 whenever Im z_i > 0 for all i. Homogeneous stable polynomials with nonnegative coefficients have M-convex support and are Lorentzian.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [RamanujanGraphs §2.1 Three closure properties](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RamanujanGraphs) (narrower).  
Status of the work: defined in RamanujanGraphs §2.1.  
Needed by 1 paper (not checked):

- [Matthew Baker, June Huh, Mario Kummer, Oliver Lorscheid, *Lorentzian polynomials and matroids over triangular hyperfields Part 1: Topological aspects*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10043): as Stable polynomial (homogeneous with nonnegative coefficients and support exactly J; spaces S_J modulo positive scalars and variable rescalings)

### Real-normalized differential

Also: imaginary-normalized differential of the third kind; real-normalized abelian differential; differential of the third kind with imaginary periods.  
On a compact Riemann surface, given distinct points p_j and real numbers r_j with Σr_j=0, the imaginary-normalized differential of the third kind is the unique meromorphic differential with simple poles of residue r_j at the p_j, holomorphic elsewhere, all of whose periods along closed cycles are purely imaginary. Multiplying by i gives the real-normalized differential (imaginary residues, real periods). Uniqueness holds because a holomorphic differential with only imaginary periods vanishes.

Built on: Meromorphic differential; Residue of a meromorphic differential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexCurveModuli, after §0.3.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Imaginary-normalized differential of the third kind (imaginary-normalized version on M-curves)

### Realization space of a matroid

Also: Rescaling class space; Space of rescaling classes; Grbar_J(F).  
The realization space of a matroid M over a field K is its thin Schubert cell modulo the torus (K^×)ⁿ rescaling coordinates, equivalently the configurations of vectors realizing M modulo GL_d and rescaling of the individual vectors. Over a tract F and for an M-convex support J ⊆ Δ_n^d, (t₀,…,t_n) acts on representations by ρ(α) ↦ t₀∏ t_i^{α_i} ρ(α), and the orbits are the rescaling classes, with the quotient topology.

Built on: Thin Schubert cell.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: matroids and arrangements: tracts, Grassmannians over tracts and Lorentzian polynomials, matroid base polytopes and valuative invariants, and wonderful models of subspace arrangements.  
Needed by 1 paper (not checked):

- [Matthew Baker, June Huh, Mario Kummer, Oliver Lorscheid, *Lorentzian polynomials and matroids over triangular hyperfields Part 1: Topological aspects*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10043): as Rescaling class (strong and weak versions over tracts; also the analogous quotient of Lorentzian polynomials with support J)

### Recurrent point

Also: Positively recurrent point; Poisson stable point (one-sided).  
A point x is (positively) recurrent for a continuous map or flow (φ_t) on a topological space if for every neighbourhood U of x and every T > 0 there is t ≥ T with φ_t(x) ∈ U, equivalently x lies in its own ω-limit set ω(x). This concerns returns of the orbit of x itself and is stronger than x being nonwandering.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PoincareBendixson §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PoincareBendixson); [ClassicalErgodicTheory §From Mathlib](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory).  
Status of the work: planned for PoincareBendixson, after §1.1.  
Needed by 1 paper (not checked):

- [Andrew Clarke, Jacques Fejoz, Marcel Guardia, *Why are inner planets not inclined?*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00151-z): as Recurrent point (future secular flow; non-recurrent set taken among points whose forward orbit is defined)

### Recursive ordinal

Also: Computable ordinal; Constructive ordinal; ω₁^CK; Ordinal notation.  
An ordinal α is recursive if it is the order type of a well-ordering of a subset of ℕ that is a recursive (computable) relation; relativizing to a real x gives the x-recursive ordinals. The least non-recursive ordinal is the Church–Kleene ordinal ω₁^CK.

Built on: Decidable decision problem.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for a new roadmap: descriptive set theory and second-order arithmetic: countable Borel equivalence relations and Borel graphs, Polish group actions and turbulence, the analytical hierarchy, recursive ordinals and subsystems of arithmetic.  
Needed by 1 paper (not checked):

- [J. P. Aguilera, *The metamathematics of separated determinacy*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01322-3): as Recursive ordinal (ordinals given by recursive (in x) well-orderings, assumed provably well-founded where used)

### Reduced group C*-algebra

Also: C*_red(G); C*_λ(G); reduced C*-norm.  
For a discrete group G, the reduced group C*-algebra C*_red(G) is the norm closure in B(ℓ²(G)) of the image of the group algebra ℂ[G] under the left regular representation. For matrix-coefficient polynomials, ‖P(s,s*)‖ is the norm in M_D(ℂ)⊗C*_red(G), i.e. the operator norm on ℂᴰ⊗ℓ²(G).

Built on: Left regular representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §V8.RegularL2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same); [AmenableTracesOnCStarAlgebras §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AmenableTracesOnCStarAlgebras) (narrower).  
Needed by 1 paper (not checked):

- [Chi-Fang Chen, Jorge Garza-Vargas, Joel A. Tropp, Ramon van Handel, *A new approach to strong convergence*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.4): as Reduced group C*-algebra (free group F_d; only the norm is used)

### Reduced mass

The reduced mass of two bodies of positive masses m and m′ is μ = mm′/(m + m′) = (1/m + 1/m′)⁻¹, the mass of the equivalent one-body problem for their relative position. In Jacobi coordinates the j-th pair consists of body j and the cluster of bodies 0,…,j−1, giving μ_j = m_j M_{j−1}/M_j with M_j = m₀ + ⋯ + m_j.

Built on: Jacobi coordinates.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [QuantumFoundations §9.5 Coulomb wave functions and the hydrogen atom](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumFoundations) (same).  
Status of the work: defined in QuantumFoundations §9.5.  
Needed by 1 paper (not checked):

- [Andrew Clarke, Jacques Fejoz, Marcel Guardia, *Why are inner planets not inclined?*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00151-z): as Reduced mass (j-th Jacobi pair: μ_j = m_j M_{j−1}/M_j)

### Reduced suspension

Also: ΣX; relative reduced suspension; suspension of X/A.  
For a pointed space (X,x₀) the reduced suspension is ΣX=X×[0,1]/(X×{0}∪X×{1}∪{x₀}×[0,1]) with the quotient topology, i.e. the smash product S¹∧X. For a pair (X,A) the relative version Σ(X,A)=X×[0,1]/(X×{0,1}∪A×[0,1]) collapses all three pieces to one basepoint. It is Σ(X/A) for nonempty A and Σ(X₊) (X with a disjoint basepoint) for A=∅, not the unreduced suspension.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [AlgebraicTopology §4.4 Pointed quotients and suspension](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (narrower); [AlgebraicTopology §4.8 Compact generation and the pointed adjunction](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (narrower).  
Status of the work: defined in AlgebraicTopology §4.4.  
Needed by 1 paper (not checked):

- [Jeffrey Bergfalk, Martino Lupini, Aristotelis Panagiotopoulos, *The definable content of homological invariants II: Čech cohomology and homotopy classification*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.7): as Relative reduced suspension (relative version Σ(X,A) for locally compact pairs, including A=∅)

### Reflection positivity

Also: Osterwalder–Schrader positivity; OS positivity.  
A Euclidean field theory, given by a (possibly infinite) measure or expectation ⟨·⟩ on field configurations, is reflection positive for an involutive reflection θ of space-time, such as reflection in a hyperplane or in the unit circle z ↦ 1/z̄, if ⟨ΘF · G⟩ is a positive semidefinite Hermitian form on observables F, G supported on one side, where Θ is the antilinear map induced by θ. Quotienting by the null space and completing gives the physical Hilbert space.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RelativisticQuantumFieldTheory §7.1 Euclidean Green functions and the free Schwinger functions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativisticQuantumFieldTheory) (narrower); [ConstructiveFieldTheoryPhi4 §5.2 Reflection positivity and the chessboard estimate](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower).  
Status of the work: planned for RelativisticQuantumFieldTheory, after §7.1.  
Needed by 1 paper (not checked):

- [Colin Guillarmou, Antti Kupiainen, Rémi Rhodes, Vincent Vargas, *Conformal bootstrap in Liouville theory*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a2): as Reflection positivity (Liouville path integral, θ(z)=1/z̄, ΘF(φ)=conj F(φ∘θ−2Q log|·|), observables of the disk)

### Regular definable set

Also: definable C¹ submanifold; regular set.  
A definable set X⊆ℝⁿ in an o-minimal expansion of the real field is regular of dimension d if it is an embedded C¹ submanifold of ℝⁿ of dimension d without boundary: near each point some coordinate projection to ℝ^d restricts to a C¹ chart.

Built on: Dimension of a definable set; O-minimal structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [AbelianSchemesAndArithmeticModuliPartII §B2.25 Block covering of rational points in definable families](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuliPartII).  
Status of the work: defined in AbelianSchemesAndArithmeticModuliPartII §B2.25.  
Needed by 1 paper (not checked):

- [Gal Binyamini, Dmitry Novikov, Benny Zak, *Wilkie’s conjecture for Pfaffian structures*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.5): as Regular definable set (C¹ regularity)

### Regular polynomial endomorphism

Also: Regular polynomial map; Regular polynomial endomorphism of C^k.  
A polynomial map P = (P₁,…,P_k): A^k → A^k of degree d ≥ 2 is regular if it extends to an endomorphism of Pᵏ, equivalently if the homogeneous degree-d parts of its components have no common zero other than 0. The extension then has algebraic degree d and the hyperplane at infinity is totally invariant.

Built on: Endomorphism of projective space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DynamicalDegreesOfRationalMaps, after §6.4.  
Needed by 1 paper (not checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Regular polynomial endomorphism (total degree d, homogenization in a fixed affine chart)

### Regular system of parameters

In a Noetherian regular local ring (A,m) of Krull dimension d, a regular system of parameters is a sequence x₁,…,x_d generating m. Equivalently, their residue classes form a basis of the vector space m/m² over A/m; the empty sequence is used when d = 0.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [LocalUniformization §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalUniformization) (same).  
Status of the work: defined in LocalUniformization (Conventions).  
Needed by 1 paper (not checked):

- [Philip Dittmann, Florian Pop, *Characterizing finitely generated fields by a single field axiom*, Annals of Mathematics 198 (2023), no. 3](https://annals.math.princeton.edu/2023/198-3/p04): as Regular system of parameters (Local parameters defining simple normal crossings on regular local rings)

### Regular tree

Also: T_Δ; Δ-regular tree; Bethe lattice.  
For an integer Δ≥2, the Δ-regular tree T_Δ is the unique connected acyclic graph in which every vertex has degree Δ; it is countably infinite. It is the Cayley graph of the free product of Δ copies of ℤ/2 with respect to the Δ involutive generators.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ExpanderGraphs §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExpanderGraphs) (same); [ReductiveGroupsPartII §RG2.2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Sebastian Brandt, Yi-Jun Chang, Jan Grebík, Christoph Grunau, Václav Rozhoň, Zoltán Vidnyánszky, *ON HOMOMORPHISM GRAPHS*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.8): as Regular tree (rooted, edge-labelled Cayley graph of *_(i<Δ)ℤ/2)

### Regularly dense ordered abelian group

Also: regularly dense group; dense regular ordered abelian group.  
An ordered abelian group Γ is regularly dense if for all γ₁<γ₂ in Γ and every integer n≥1 there is γ∈Γ with γ₁<nγ<γ₂. Such groups are exactly the dense regular ordered abelian groups, regular meaning elementarily equivalent to an archimedean ordered group (Robinson–Zakon).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SaturationAndQuantifierElimination, after §3.3.  
Needed by 1 paper (not checked):

- [Franziska Jahnke, Konstantinos Kartas, *Beyond the Fontaine-Wintenberger theorem*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1056): as Regularly dense ordered abelian group (general)

### Rel foliation

Also: kernel foliation; isoperiodic foliation; absolute period foliation; Rel leaves; real Rel foliation.  
On a stratum of translation surfaces, the Rel foliation is the foliation whose plaques in period coordinates are the pieces of affine translates q+R of the Rel subspace R inside chart domains, so that leaves locally consist of surfaces with the same absolute periods. It is defined on the marked stratum, descends to the stratum (an orbifold), is invariant under the mapping class group, and its leaves carry translation structures modelled on R; Rel deformations preserve area. A linear subspace of R, e.g. the real Rel subspace, gives a subfoliation (the real Rel foliation), and the same construction applies inside affine invariant submanifolds using W∩R.

Built on: Rel subspace; Period coordinates; Stratum of translation surfaces; Foliation; Orbifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 1 paper (not checked):

- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Rel foliation (general, with subfoliations for subspaces of Rel)

### Rel subspace

Also: Rel; REL kernel; space of relative periods; real Rel subspace; horizontal Rel subspace.  
For a compact oriented surface S with a set Σ of k labelled points, the Rel subspace is the kernel R of the restriction map H¹(S,Σ;ℝ²)→H¹(S;ℝ²) (equivalently with ℂ-coefficients), the relative classes vanishing on all absolute cycles; it has real dimension 2(k−1), and the pure mapping class group acts trivially on it. Writing ℝ²=ℝ_x⊕ℝ_y, its real (horizontal) part is Z=R∩H¹(S,Σ;ℝ_x), of dimension k−1; for an affine invariant submanifold with tangent space W one uses W∩R.

Built on: Period coordinates; Pure mapping class group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 1 paper (not checked):

- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Rel subspace (general, ℝ²-coefficients); Real Rel subspace (real (horizontal) part Z=R∩H¹(S,Σ;ℝ_x), dimension k−1)

### Relative density with respect to a reference set

Also: relative lower density; relative upper density; density relative to the shifted primes.  
For an infinite reference set Q⊆ℕ (e.g. the shifted primes P−1) and S⊆Q, the relative lower and upper densities of S in Q are liminf_N and limsup_N of |S∩[1,N]|/|Q∩[1,N]|.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticStatisticsPartI §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartI) (wider).  
Needed by 1 paper (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Relative lower density (relative lower density with Q=P−1 or P+1)

### Relative distance of a code

Also: Relative minimum distance; Normalized distance.  
The relative distance of a code C ⊆ Σ^n with at least two codewords is δ(C) = d(C)/n, where d(C) is the minimum Hamming distance between distinct codewords, for a linear code the minimum weight of a nonzero codeword. Codes with a single codeword need a separate convention.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [ExpanderCodes §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExpanderCodes) (narrower).  
Status of the work: defined in ExpanderCodes (Conventions).  
Needed by 1 paper (not checked):

- [Irit Dinur, Shai Evra, Ron Livne, Alexander Lubotzky, Shahar Mozes, *Good Locally Testable Codes*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.3): as Relative minimum distance (binary linear codes of positive blocklength)

### Relaxation of a stressed flat

Also: Stressed-flat relaxation; Stressed hyperplane relaxation; Circuit-hyperplane relaxation.  
For a matroid M of rank k on E and a stressed flat F of rank r, the relaxation of F is the matroid on E whose bases are those of M together with the cusp of F, i.e. all k-subsets S ⊆ E with |S ∩ F| = r + 1. It generalizes circuit-hyperplane relaxation (F a circuit-hyperplane, the cusp being {F}). Relaxing several stressed flats, e.g. an orbit under automorphisms, is done successively.

Built on: Stressed flat.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: matroids and arrangements: tracts, Grassmannians over tracts and Lorentzian polynomials, matroid base polytopes and valuative invariants, and wonderful models of subspace arrangements.  
Needed by 1 paper (not checked):

- [Ben Elias, Dane Miyata, Nicholas Proudfoot, Lorenzo Vecchi, *CATEGORICAL VALUATIVE INVARIANTS OF POLYHEDRA AND MATROIDS*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0065): as Relaxation of a stressed flat (single stressed flats and Γ-orbits of them)

### Reliability polynomial

Also: All-terminal reliability polynomial; Matroid reliability polynomial.  
For a matroid M of rank r on an n-element ground set whose elements fail independently with probability p, the reliability polynomial is the probability that the surviving elements span M, C_M(p) = Σ_{S : rank(S) = r}(1 − p)^{|S|}p^{n−|S|}. For the cycle matroid of a connected graph it is the all-terminal reliability, the probability that the surviving edges form a connected spanning subgraph.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [AgeingClassesAndCoherentSystems §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AgeingClassesAndCoherentSystems) (wider).  
Status of the work: defined in AgeingClassesAndCoherentSystems (Conventions).  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Reliability polynomial (p is the deletion probability)
