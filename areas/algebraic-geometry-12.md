# Algebraic geometry: definitions 1101 to 1200 of 1332

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Ring of germs along a compact subset

Also: O(K); M(K); ring of holomorphic germs on K; Stein algebra of a compactum.  
For a compact subset K of a (complex or real) analytic space X, O(K)=colim_{U⊃K}O(U) over open neighbourhoods of K under restriction, and similarly M(K)=colim_{U⊃K}M(U) for meromorphic functions. For connected nonempty Stein compacta in a normal space O(K) is a domain and M(K)=Frac O(K); for semianalytic Stein compacta O(K) is noetherian (Frisch).

Built on: Complex analytic space; Real-analytic space; Meromorphic function on an analytic space; Stein compactum.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [Hyperfunctions §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Hyperfunctions) (narrower).  
Status of the work: planned for ComplexComparisonPartII, after §C1.5.  
Needed by 1 paper (not checked):

- [Olivier Benoist, *Étale cohomology of algebraic varieties over Stein compacta*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01323-2): as Ring of analytic germs along a compact subset (complex and real-analytic versions; M(K)=Frac O(K) for connected K in a normal Stein space)

### Ruled variety

Also: birationally ruled variety; ruled.  
An irreducible variety X of dimension n over a field k is ruled if it is birational to Z×P^1 for some variety Z of dimension n−1, and uniruled if it is dominated by such a product (over algebraically closed fields of characteristic 0, covered by rational curves). Ruled implies uniruled but not conversely.

Built on: Algebraic variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EllipticSurfacesAndUniruledness §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticSurfacesAndUniruledness) (narrower).  
Status of the work: planned for EllipticSurfacesAndUniruledness, after §2.1.  
Needed by 1 paper (not checked):

- [Andriy Regeta, Christian Urech, Immanuel van Santen, *Group theoretical characterizations of rationality*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01348-7): as Ruled variety (general)

### Ruling of a quadric surface

Also: Ruling; Family of lines on a quadric surface.  
A smooth quadric surface E over an algebraically closed field is isomorphic to P^1×P^1, and a ruling is one of its two families of lines, the fibres of one projection, with divisor classes O(1,0) or O(0,1); lines of one ruling are pairwise disjoint and meet each line of the other once. For a family E→S of smooth quadric surfaces a ruling is a section of the relative Picard sheaf Pic_{E/S} that is one of these two classes on every geometric fibre; over a non-closed field the two rulings may be exchanged by Galois.

Built on: Relative Picard functor; Invertible sheaf.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MotivicStructuresInModuliOfCurves §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves); [AlgebraicModuliForArithmeticGeometryPartII §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §2.7.  
Needed by 1 paper (not checked):

- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Ruling of a quadric (exceptional quadric of a node blowup and families thereof, via sections of Pic_{E/S})

### Rupture divisor

Also: Rupture component; Rupture vertex.  
In an embedded resolution of a plane curve germ obtained by point blowups (in particular the minimal one), a rupture divisor is an exceptional prime divisor whose vertex in the dual graph of the reduced total transform has valence at least three, counting edges to strict-transform branches. A plane branch with g Puiseux pairs has exactly g rupture divisors in its minimal embedded resolution, ordered by creation.

Built on: Weighted dual graph; Log resolution; Puiseux characteristic.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ResolutionOfSingularitiesCharacteristicZero, after §5.2.  
Needed by 1 paper (not checked):

- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Rupture divisor (irreducible plane branches; labels preserved by further separating blowups)

### Sato Grassmannian

Also: Sato–Segal–Wilson Grassmannian; Sato big cell; Universal Grassmann manifold.  
The Sato Grassmannian is the space of subspaces H of the formal Laurent series C((z^{−1})) (or of a Hilbert-space completion, Segal–Wilson) comparable with C[z], i.e. the projection H→C[z] along z^{−1}C[[z^{−1}]] is Fredholm; its index is the charge. The big cell consists of the H for which this projection is an isomorphism, and such H has a unique basis Φ_i=z^{i−1}+(lower powers), i≥1. Points correspond by the Plücker embedding to decomposable semi-infinite wedges, hence to KP tau functions.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integrable hierarchies and cohomological field theories: the KP hierarchy and the Sato Grassmannian, Frobenius manifolds, Givental–Teleman actions and topological recursion.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Sato Grassmannian (formal big cell in C((z^{−1})) with normalized basis, coefficients extended formally in ℏ^{1/2})

### Saturated morphism of monoids

Also: saturated homomorphism of monoids; saturated log morphism.  
An integral homomorphism P→Q of saturated integral monoids is saturated if for every saturated monoid P′ and homomorphism P→P′ the pushout Q⊕_PP′ is again saturated (and integral). A morphism of fs log schemes is saturated if its maps on geometric stalks of characteristic monoids are; this is stronger than source and target being saturated.

Built on: Integral morphism of monoids; Fine saturated monoid.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ToroidalSemistableReduction §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalSemistableReduction).  
Status of the work: planned for CrystallineCohomology, after §CR.5:log-algebra.2.  
Needed by 1 paper (not checked):

- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Saturated morphism of monoids (saturated monoid maps and saturated log morphisms)

### Saturation of a module with respect to an ideal

Also: B-saturation; Saturated module; Ideal quotient N:B^∞.  
For an ideal B of a commutative ring S and a submodule N of an S-module F, the saturation is N:B^∞={u∈F : B^r u⊆N for some r}, and N is B-saturated if N=N:B^∞; equivalently, for M=F/N, the B-torsion H^0_B(M)={m∈M : B^r m=0 for some r} vanishes. A stronger convention, used for section modules, also requires H^1_B(M)=0.

Built on: Irrelevant ideal.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AdicSpacesPartIII §Saturated submodules of finite free modules over tft algebras are finitely generated.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower); [GroebnerGeometry §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroebnerGeometry) (narrower).  
Status of the work: planned for GroebnerGeometry, after §1.7.  
Needed by 1 paper (not checked):

- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Saturated module (graded submodules of free Cox-ring modules, B the irrelevant ideal)

### Scattering diagram

Also: wall structure; k-th order scattering diagram; support |D|; joint; chamber.  
A (k-th order) scattering diagram on an integral affine manifold (with singularities) B is a collection D of walls, finite modulo q^{k+1} on compact sets, any two meeting in codimension at least two. Its support |D| is the union of its walls; joints are the codimension-two cells of the induced polyhedral decomposition of |D| and chambers the connected components of B∖|D|.

Built on: Wall of a scattering diagram; Integral affine manifold with singularities.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ScatteringDiagrams §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ScatteringDiagrams) (same); [ScatteringDiagrams §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ScatteringDiagrams) (narrower); [ScatteringDiagrams §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ScatteringDiagrams) (narrower); [ScatteringDiagrams §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ScatteringDiagrams) (narrower).  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Scattering diagram (relaxed version: countably many walls and slabs, locally finite on W_0, no direction condition)

### Secant defectiveness

Also: Expected dimension of a secant variety; h-defectiveness; Secant defect.  
For an n-dimensional X⊂P^N the expected dimension of Sec_h(X) is min(h(n+1)−1,N), a parameter count; X is h-defective if dim Sec_h(X) is strictly smaller, and the h-secant defect is δ_h=min(h(n+1)−1,N)−dim Sec_h(X)≥0.

Built on: Secant variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GenericDoublePointInterpolation §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GenericDoublePointInterpolation) (narrower).  
Status of the work: planned for GenericDoublePointInterpolation, after §3.2.  
Needed by 1 paper (not checked):

- [Alex Massarenti, Massimiliano Mella, *Bronowski’s conjecture and the identifiability of projective varieties*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2023-0072): as Expected dimension of a secant variety (the expected-dimension number); Secant defectiveness (the defectiveness predicate)

### Secant variety

Also: Higher secant variety; h-secant variety; Sec_h(X); σ_h(X).  
For a projective variety X⊂P^N and h≥1, Sec_h(X) is the Zariski closure of the union of the (h−1)-planes spanned by h linearly independent points of X; Sec_1(X)=X and Sec_2(X) is the classical secant variety. The closure adds limits of secant planes and points of lower rank.

Built on: Projective variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GenusOneCurvesAndJacobians §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GenusOneCurvesAndJacobians) (narrower).  
Status of the work: planned for GenericDoublePointInterpolation, after §3.2.  
Needed by 1 paper (not checked):

- [Alex Massarenti, Massimiliano Mella, *Bronowski’s conjecture and the identifiability of projective varieties*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2023-0072): as Secant variety (h counts points)

### Segre embedding

Also: Segre map; Segre variety.  
For vector spaces V_1,…,V_r, the Segre embedding P(V_1)×…×P(V_r)→P(V_1⊗…⊗V_r) sends ([v_1],…,[v_r]) to [v_1⊗…⊗v_r]; in coordinates its entries are all products of one coordinate from each factor. It is a closed embedding whose image is the variety of rank-one tensors.

Built on: Projective variety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DeligneWeightsAndPurityPartII §4.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurityPartII) (same); [TensorProductCombinatorics §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TensorProductCombinatorics) (narrower).  
Needed by 1 paper (not checked):

- [Alex Massarenti, Massimiliano Mella, *Bronowski’s conjecture and the identifiability of projective varieties*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2023-0072): as Segre embedding (general)

### Segre–Veronese variety

Also: Segre–Veronese embedding; Variety of partially symmetric rank-one tensors.  
For positive integers n_i,d_i (i=1,…,r), the Segre–Veronese variety is the image of P^{n_1}×…×P^{n_r} under the embedding by O(d_1,…,d_r): the degree-d_i Veronese embeddings of the factors followed by the Segre embedding, i.e. all products of degree-d_i monomials in the coordinates of factor i, into P^M with M=∏binom(n_i+d_i,d_i)−1.

Built on: Segre embedding; Projective variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DeligneWeightsAndPurityPartII §4.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurityPartII) (narrower); [GenericDoublePointInterpolation §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GenericDoublePointInterpolation) (narrower).  
Status of the work: planned for GenericDoublePointInterpolation, after §3.2.  
Needed by 1 paper (not checked):

- [Alex Massarenti, Massimiliano Mella, *Bronowski’s conjecture and the identifiability of projective varieties*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2023-0072): as Segre–Veronese variety (coordinate definition)

### Semialgebraic dimension

The dimension of a nonempty semialgebraic subset S⊂R^n is the largest d for which some coordinate projection of S to R^d has nonempty interior. Equivalently it is the largest dimension of a cell in a semialgebraic cell decomposition; set dim ∅=−1.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraVarieties §3.4d](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (wider); [AffineMorseLefschetz §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AffineMorseLefschetz) (same).  
Needed by 1 paper (not checked):

- [David Masser, Umberto Zannier, *Abelian varieties isogenous to no Jacobian*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.7): as Real dimension (real dimension of real algebraic subsets of R²)

### Semialgebraic space

A semialgebraic space over a real closed field is a space locally modeled by semialgebraic subsets of affine spaces with semialgebraic transition maps, with a specified admissible atlas. Its semialgebraic site uses open semialgebraic subspaces and finite coverings; finiteness, separation, or local completeness hypotheses are stated when needed.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MotivesAndAlgebraicCycles §7.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §7.6a.  
Needed by 1 paper (not checked):

- [Olivier Benoist, Olivier Wittenberg, *On the integral Hodge conjecture for real varieties, I*, Inventiones Mathematicae (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Semialgebraic space (locally complete semialgebraic spaces over real closed fields)

### Semialgebraic triangulation

A semialgebraic triangulation of a semialgebraic space S over a real closed field is a semialgebraic homeomorphism from a union of open simplices of a finite simplicial complex onto S. For closed bounded S the entire finite complex may be used, and compatibility with specified semialgebraic subsets means they are unions of images of open simplices.

Built on: Semialgebraic space.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [RealAnalyticGeometry §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealAnalyticGeometry) (narrower).  
Status of the work: defined in RealAnalyticGeometry §2.1.  
Needed by 1 paper (not checked):

- [Olivier Benoist, *The period-index problem for real surfaces*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Semialgebraic triangulation (finite triangulations of closed bounded projective real point sets)

### Semidirect product of algebraic groups

Also: semidirect product of group schemes; U⋊R.  
Given group schemes U and R over a base S and an action of R on U by group automorphisms (a morphism R×U→U that is an action and a homomorphism in U), the semidirect product U⋊R is the scheme U×_S R with multiplication (u,r)(v,s)=(u·(r·v),rs). It is a group scheme containing U as a normal closed subgroup with quotient R; conversely a group scheme H with normal closed subgroup U and closed subgroup R for which multiplication U×R→H is an isomorphism is U⋊R for the conjugation action.

Built on: Group scheme action.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CohomologyOfGroupSchemesAndCurrentAlgebras §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CohomologyOfGroupSchemesAndCurrentAlgebras); [AdelicAlgebraicGroups §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups).  
Status of the work: planned for GroupSchemesOverABase, after §0.1.  
Needed by 1 paper (not checked):

- [Gergely Bérczi, Frances Kirwan, *Moment maps and cohomology of non-reductive quotients*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01218-0): as Semidirect product (complex linear algebraic groups with algebraic action of R on U)

### Semisimple cohomological field theory

Also: Semisimple CohFT; Semisimple Frobenius algebra.  
A CohFT is semisimple (at the origin, or at a point of the Frobenius manifold of its genus-zero potential) if, after extending scalars to an algebraically closed field such as C, its quantum product algebra (V,•) has a basis of pairwise orthogonal idempotents e_i•e_j=δ_{ij}e_i, i.e. is isomorphic to a product of copies of the field. Semisimplicity at a given point and generic semisimplicity after shifts are different conditions; Teleman's classification applies to semisimple CohFTs.

Built on: Quantum product of a cohomological field theory; Cohomological field theory.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GromovWittenTheory, after §7.2.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Semisimple cohomological field theory (semisimplicity of the quantum product at the point in question, after scalar extension to C)

### Semisimple object

Also: Polystable object (fixed-slope category).  
An object of an abelian category is semisimple if it is isomorphic to a finite direct sum of simple objects (nonzero objects with no nonzero proper subobjects); in a finite-length category, equivalently every subobject is a direct summand.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EtaleDualityAndPerverseSheaves §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (same).  
Needed by 1 paper (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Semisimple object (finite-length categories of semistable objects of fixed slope, where semisimple = polystable)

### Semistable fiber of a curve fibration

A geometric fiber of a curve fibration is semistable if it is reduced and connected with at worst ordinary nodes. For a relatively minimal elliptic fibration this includes smooth type I₀ and multiplicative types I_n with n≥1; the singular semistable fibers are exactly the latter.

Built on: Genus-one fibration; Kodaira fiber type.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NeronModelsAndSemistableAbelianVarietiesPartII §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (narrower); [StableReduction §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (wider).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Semistable fiber (singular multiplicative fibers only; smooth I₀ excluded)

### Semistable pointed curve

Also: Quasi-stable curve (no unstable rational tails); Semistable curve; Prestable curve without rational tails.  
A connected nodal pointed curve is semistable if every smooth rational component has at least two special points (markings and branches of nodes), i.e. it has no unstable rational tails. The unstable components are then rational bridges with exactly two special points, which stabilization contracts.

Built on: Stable pointed curve; Stabilization morphism; Arithmetic genus.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [StableReduction §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (narrower); [ModularCurvesPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurvesPartII) (narrower).  
Status of the work: planned for StableReduction, after §3.3.  
Needed by 1 paper (not checked):

- [Aitor Iribar López, *Noether-Lefschetz cycles on the moduli space of abelian varieties*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10018): as Quasi-stable curve (the paper's 'quasi-stable' genus-one targets: rational bridges and cycles allowed, no unstable rational tails)

### Separable morphism

Also: separable covering; generically étale finite morphism; separable morphism of curves.  
A dominant morphism (or rational map) f:X→Y of integral varieties over a field is separable if the function-field extension K(X)/f^*K(Y) is separably generated; for generically finite f this means K(X)/K(Y) is a finite separable extension, equivalently f is étale over a dense open subset of Y. For finite morphisms of smooth curves it is the hypothesis of the Riemann–Hurwitz formula; the Frobenius morphism is the basic inseparable example.

Built on: Generically finite rational map; Étale morphism.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [PurityOfBranchLocus §2.2 The global corollary](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityOfBranchLocus) (narrower).  
Status of the work: defined in PurityOfBranchLocus §2.2.  
Needed by 1 paper (not checked):

- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as Separable morphism of curves (finite morphisms of curves C→P¹ (function-field extension separable, equivalently generically étale))

### Serre condition

Also: S_n condition.  
For a coherent module M on a locally noetherian scheme, Serre’s condition S_n requires depth(M_x)≥min(n,dim Supp(M_x)) at every point x. A scheme satisfies S_n when its structure sheaf does, and zero stalks are treated as satisfying the condition.

Built on: Coherent sheaf.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [SchemeAndStackFoundations §0.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations); [SchemeAndStackFoundations §0.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations); [PurityForFlatCohomology §From TauCetiRoadmap.SchemeAndStackFoundations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, *Macaulayfication of Noetherian schemes*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Serre condition (S₂ for coherent modules and structure sheaves)

### Serre functor

Also: relative Serre functor.  
For a k-linear triangulated category T with finite-dimensional Hom spaces, a Serre functor is an exact autoequivalence S with isomorphisms Hom(E,F)≅Hom(F,S(E))^∨ natural in E and F; it is unique up to unique isomorphism when it exists. For X smooth projective of dimension n, S=(−)⊗ω_X[n] on D^b(X). For a category linear over a base M with structure map π, a relative Serre functor represents the O_M-dual of π_*RHom(E,F).

Built on: Proper dg category; Bounded derived category of coherent sheaves; Dualizing sheaf; Good moduli space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DGAInfinity §9.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity).  
Status of the work: planned for DGAInfinity, after §9.2.  
Needed by 1 paper (not checked):

- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Serre functor (absolute and M-linear (good moduli space) versions; S_absolute=S_relative[dim M])

### Serre locus

The Serre S_n locus of a coherent module M on a locally noetherian scheme X is the set of x for which M_x satisfies S_n as an O_X,x-module, including all its prime localizations. It is viewed as an open subscheme only under hypotheses ensuring openness, and is distinct from testing just a single depth inequality at x.

Built on: Serre condition; Coherent sheaf.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SchemeAndStackFoundations, after §0.19.  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, *Macaulayfication of Noetherian schemes*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Serre locus (S₂ locus, including localizations of each stalk)

### Serre twisting sheaf

Also: O(1); Hyperplane line bundle; O(k); Dual of the tautological line bundle.  
On projective space P^N_S=Proj S[x_0,…,x_N] (more generally on Proj of a graded ring generated in degree one) O(1) is the invertible sheaf associated with the graded module shifted by one, whose global sections over a field are the linear forms, and O(k)=O(1)^{⊗k} for k∈Z. Over C, O(−1) is the tautological line subbundle with fibre ℓ at [ℓ]⊂C^{N+1} and O(1) is its dual; for f:X→P^N, f^*O(1) is the pulled-back line bundle.

Built on: Projective bundle; Invertible sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexComparisonPartII §C1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [AlgebraicModuliForArithmeticGeometry §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (wider); [SchemeAndStackFoundations §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 1 paper (not checked):

- [Olivier Debarre, Daniel Huybrechts, Emanuele Macrì, Claire Voisin, *Computing Riemann–Roch polynomials and classifying hyper-Kähler fourfolds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1016): as Hyperplane line bundle (holomorphic O_{P^N}(1), its powers O(k), and pullbacks f^*O(1) along holomorphic maps to P^N)

### Set-theoretic complete intersection

A closed subvariety Y of pure codimension c in a specified ambient scheme X is a set-theoretic complete intersection if its support is the intersection of c hypersurfaces in X. Affinely this means its defining radical ideal is the radical of an ideal generated by c elements; in projective space the equations are homogeneous, possibly of different degrees. Equality of reduced supports is required, not equality of the original closed subscheme structures.

Built on: Codimension; Algebraic hypersurface.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [DeligneWeightsAndPurityPartII §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurityPartII) (narrower); [DeligneWeightsAndPurityPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurityPartII) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §0.7.  
Needed by 1 paper (not checked):

- [Peter Scholze, *Perfectoid spaces*, Publications mathématiques de l'IHÉS 116 (2012), 245–313](https://arxiv.org/abs/1111.4914): as Set-theoretic complete intersection (closed subvarieties cut out set-theoretically by codimension-many projective hypersurfaces)

### Severi variety

Also: V^irr_{g,L}; V_{g,Δ}; Severi variety of a polarized surface.  
For a projective surface S with a line bundle L over an algebraically closed field, the Severi variety V^irr_{g,L}⊂|L| is the locus of integral curves of geometric genus g, often also required to avoid the singular points of S; it is locally closed. Under hypotheses such as S toric it is empty or equidimensional of dimension −L·K_S+g−1; classical variants use reduced curves, or δ-nodal curves in |O_{P²}(d)|.

Built on: Linear system; Geometric genus; Toric variety.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic curves and their moduli: quasi-smooth derived stacks, compactified Jacobians and double ramification, stable quasimaps, Severi varieties and tropical plane curves, the prime form and real algebraic curves.  
Needed by 1 paper (not checked):

- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as Severi variety (integral curves of genus g avoiding Sing S on a polarised (toric) surface, any characteristic; V_{g,Δ}=V_{g,L_Δ})

### Sheaf of twisted differential operators

Also: Twisted differential operators; TDO; Half-twisted differential operators; D_X^{half}; D_X^L.  
For a line bundle L on a complex manifold or smooth variety X, D_X^L=L⊗_{O_X}D_X⊗_{O_X}L^{−1} is the sheaf of differential operators acting on sections of L; more generally a TDO is a sheaf of filtered algebras locally isomorphic to D_X with associated graded Sym T_X. For a formal power L^λ (e.g. λ=1/2, L=K_X) the local algebras glue even if L^λ does not exist globally; the half-twisted D_X^{K_X^{1/2}} carries a canonical adjoint anti-involution. The same twisting applies to microdifferential and WKB algebras.

Built on: D-module; Square root of a line bundle; Canonical bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SpringerResolutionAndCharacteristicCycles §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (narrower).  
Status of the work: planned for ComplexComparisonPartII, after §C5.1.  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Half-twisted differential operator (twist by K_X^{1/2} (half-forms), also for Ê_X, E_X and Ŵ_X; lisse modules are flat bundles)

### Sheaf on an algebraic stack

Also: Quasi-coherent sheaf on an algebraic stack; Lisse-étale sheaf; O-module on a stack.  
A sheaf on an algebraic stack X is a sheaf on its lisse-étale site (schemes smooth over X, étale coverings), or on the big site; an O_X-module is quasi-coherent if its restrictions to smooth charts U→X are quasi-coherent and the comparison maps along morphisms of charts are isomorphisms. Equivalently, quasi-coherent sheaves are quasi-coherent sheaves on a smooth atlas U with descent data on U×_XU satisfying the cocycle condition.

Built on: Algebraic stack; Coherent sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [VirtualFundamentalClass §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (same); [GlobalShtukasAndFunctionFieldLanglands §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower).  
Needed by 1 paper (not checked):

- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Sheaf on an algebraic stack (sheaves and quasi-coherent modules on the lisse-étale site of algebraic and DM stacks)

### Sheafification of a Cox-graded module

Also: Cox sheafification; M↦M̃ on a toric variety.  
For a toric variety X_Σ with Cox ring S graded by Cl(X_Σ) (or Pic), a graded S-module M defines a quasi-coherent sheaf M̃ on X_Σ whose sections on the affine chart U_σ are the degree-zero part (M_{x^{σ̂}})_0 of the localization at x^{σ̂}=∏_{ρ∉σ(1)}x_ρ, glued along chart inclusions. The functor is exact, sends S(α) to O_X(D) with [D]=α for smooth X, and kills B-torsion modules.

Built on: Cox ring; Irrelevant ideal; Toric variety.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AnalyticToricGeometryPartII, after §0.6.  
Needed by 1 paper (not checked):

- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Cox sheafification (Pic-graded modules over the Cox ring of a smooth toric variety or stack)

### Sheaves with nilpotent singular support

Also: Shv_Nilp(Bun_G); automorphic sheaves with nilpotent singular support; nilpotent singular-support category.  
For a smooth algebraic stack Y and a closed conical substack N⊂T^*Y, Shv_N(Y) is the full subcategory of the sheaf category (ind-constructible sheaves or D-modules) of objects whose singular support is contained in N. For Y=Bun_G and N the global nilpotent cone this is Shv_Nilp(Bun_G), the setting of the restricted geometric Langlands conjecture; variants use the everywhere-irregular subcone and the tempered and anti-tempered parts.

Built on: Characteristic variety; Global nilpotent cone; Ind-constructible sheaf; Cotangent bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Nilpotent singular-support category (ind-constructible sheaves on Bun_G with singular support in Nilp, and in the irregular subcone)

### Shimura stack

At a compact open level K, the Shimura stack is the stack retaining the stabilizers of the Shimura quotient. In the finite-refinement setting, choose a normal neat subgroup K₁⊂K and define it as [Sh_{K₁}/(K/K₁)], with different such refinements giving equivalent stacks.

Built on: Neat subgroup; Quotient stack; Shimura variety.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [ShimuraVarietiesPartII §0.2 Integral Shimura stacks](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarietiesPartII) (narrower); [ShimuraVarieties §4.6 AGHMP torus stack and coarse model](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Status of the work: defined in ShimuraVarietiesPartII §0.2.  
Needed by 1 paper (not checked):

- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as Shimura stack at non-neat level (possibly non-neat prime-to-p levels)

### Shrunken Weyl chamber

Fix an affine root apartment and a base alcove. For each root direction, remove the critical strip between the two adjacent affine-root walls of that direction bounding the band containing the base alcove; the connected remaining regions are the shrunken Weyl chambers. With the negative-base-alcove normalization in the input these strips are −1<⟨v,α⟩<0 for positive roots of the reduced affine root system; boundary inclusion does not affect whether an open alcove lies entirely in a chamber.

Built on: Bruhat–Tits building; Relative root system.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeckeStacksAndLocalShtukasPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukasPartII) (same).  
Needed by 1 paper (not checked):

- [Xuhua He, *Cordial elements and dimensions of affine Deligne–Lusztig varieties*, Forum of Mathematics, Pi (2021)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A0F34FDF4105CBC68BD961812700E85E): as Shrunken Weyl chamber (opposite base chamber and critical strips −1<⟨v,α⟩<0)

### Siegel moduli space

Also: Moduli space of principally polarized abelian varieties; A_g.  
The Siegel moduli space A_g is the coarse algebraic moduli space of principally polarized abelian varieties of dimension g. Its complex analytification is Sp_{2g}(Z)\H_g and its dimension is g(g+1)/2; level structures produce finer moduli problems.

Built on: Coarse moduli space; Complex analytification; Principally polarized abelian variety; Siegel upper half-space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PELModuli §M6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (wider); [PELModuli §M6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (wider); [PELModuli §M5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (wider).  
Needed by 1 paper (not checked):

- [David Masser, Umberto Zannier, *Abelian varieties isogenous to no Jacobian*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.7): as Siegel moduli space (coarse A_g over Q and its complex points)

### Siegel Shimura datum

For a rational symplectic space (V,ψ), the Siegel double space is the space of complex structures J on V_R preserving ψ for which ψ(v,Jw) is positive or negative definite. With the homomorphism h:S→GSp(V,ψ)_R associated to this weight-minus-one homology structure, this conjugacy class and GSp(V,ψ) form the Siegel Shimura datum.

Built on: Hodge homomorphism; Shimura datum; Symplectic similitude group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PELModuli §M5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (same); [PELModuli §M0.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (wider); [ShimuraVarieties §P.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same).  
Needed by 1 paper (not checked):

- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as Symplectic similitude group and Siegel datum (Siegel double space and Hodge embeddings)

### Simple branched covering

Also: simple covering; simple d-sheeted covering; simply branched cover.  
A finite separable morphism φ:C→P¹ of degree d from a smooth proper irreducible curve over an algebraically closed field is simple if over each branch point there is exactly one ramification point, and it is simple: ramification index 2 when the characteristic is not 2 (Fulton's notion, equivalently every fibre has at least d−1 points). Simple covers of genus g then have 2g−2+2d branch points by Riemann–Hurwitz. In characteristic 2, where such covers do not exist, one asks instead for local degree 2 with Ω_{C/P¹} of length 2 at the ramification point.

Built on: Separable morphism; Sheaf of Kähler differentials; Generically finite rational map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicCurves, after §7.4.  
Needed by 1 paper (not checked):

- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as Simple covering (Fulton's notion in characteristic ≠2, with the paper's modified condition (local degree 2, length-2 differentials) in characteristic 2)

### Simple integral tropical manifold

Also: simplicity; strongly simple.  
A positive integral tropical manifold (B,P) is simple if for every cell τ there are disjoint nonempty sets Ω_1,…,Ω_p of edges of τ and R_1,…,R_p of codimension-one cells containing τ such that κ_{ωρ}≠0 exactly when ω∈Ω_i and ρ∈R_i for some i, Δ_ρ(τ) (ρ∈R_i) and Ď_ω(τ) (ω∈Ω_i) are independent of the choice up to translation (call them Δ_i(τ), Ď_i(τ)), and Conv(∪_iΔ_i(τ)×{e_i}) and Conv(∪_iĎ_i(τ)×{e_i}) are elementary simplices. Gross–Siebert also use the stronger condition of strong simplicity.

Built on: Monodromy polytope; Positive integral tropical manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Simple integral tropical manifold (simplicity and strong simplicity as standing hypotheses)

### Simple microdifferential module

Also: Simple holonomic module; Simple E-module along a Legendrian.  
A coherent E_X- (or Ê_X-) module M supported on a smooth Legendrian Λ is simple along Λ if it is locally generated by a section u whose annihilator ideal has principal symbols generating the reduced ideal of Λ; equivalently M is regular along Λ and its de Rham microlocalization along Λ is of rank one (a twisted line bundle). Its order along Λ is the class modulo Z of the eigenvalue of the Euler-type operator on a simple generator.

Built on: Regular holonomic microdifferential module; de Rham microlocalization along a Legendrian; Legendrian submanifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Simple microdifferential module (smooth Legendrian, regular along Λ, microlocalization a line bundle; order modulo Z)

### Simple normal crossing scheme

Also: snc scheme; strict normal crossing variety; snc variety.  
A geometrically reduced scheme Y of finite type and pure dimension n over a field k, with irreducible components (Y_i)_{i∈I}, is a simple normal crossing scheme if for every nonempty J⊆I the scheme-theoretic intersection Y_J=∩_{j∈J}Y_j is smooth over k and, if nonempty, of pure dimension n+1−|J|. It is the intrinsic analogue of the special fibre of a strictly semistable degeneration.

Built on: Smooth morphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SchemeAndStackFoundations, after §4.17.  
Needed by 1 paper (not checked):

- [Jan Lange, Stefan Schreieder, *On the rationality problem for low degree hypersurfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10016): as Simple normal crossing scheme (geometrically reduced algebraic schemes over a field)

### Simple parametrized tropical curve

Also: simple tropical curve; self-intersection point of a tropical curve.  
A parametrized tropical curve (Γ,h) is simple (Mikhalkin) if Γ is weightless and 3-valent, h is an immersion (no contracted edges), every point of N_R has at most two preimages, and no vertex of Γ has the same image as another point of Γ. Points of N_R with two preimages are its self-intersection points, transverse crossings of two edges.

Built on: Parametrized tropical curve.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic curves and their moduli: quasi-smooth derived stacks, compactified Jacobians and double ramification, stable quasimaps, Severi varieties and tropical plane curves, the prime form and real algebraic curves.  
Needed by 1 paper (not checked):

- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as Simple parametrized tropical curve (general)

### Simple polynomial functor

Also: L_λ; Simple module of highest weight λ; Irreducible polynomial functor.  
For a partition λ of d, L_λ is the unique simple subfunctor (the socle) of the Schur functor S_λ, equivalently the unique simple quotient of the Weyl functor W_λ (the image of the natural map W_λ→S_λ). The L_λ with |λ|=d form a complete irredundant set of simple objects of P_d, and L_λ(k^n) is the simple GL_n-module of highest weight λ (zero if λ has more than n parts).

Built on: Schur functor; Weyl functor; Polynomial functor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ReductiveGroups §10B](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower).  
Status of the work: planned for ModularSchurWeyl, after Layer 2.  
Needed by 1 paper (not checked):

- [Claudiu Raicu, Keller VandeBogert, *Stable sheaf cohomology on flag varieties*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1071): as Simple polynomial functor (general)

### Simple resurgent function

Also: resurgent function; resurgent series; endlessly continuable germ; simple resurgent series; minor.  
A germ φ̂ holomorphic at 0 in the Borel plane is resurgent (endlessly continuable) if for every L>0 there is a finite set Ω_L such that φ̂ continues analytically along every path of length <L starting at 0 and avoiding Ω_L. It is simple if near every singular point ω each continuation has the form a/(2πi(ζ−ω))+φ̂_ω(ζ−ω)log(ζ−ω)/(2πi)+(holomorphic), with φ̂_ω holomorphic at 0 (the minor). A formal series is (simple) resurgent if it is Gevrey-1 and its Borel transform is.

Built on: Borel transform; Gevrey-1 series.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BorelSummabilityAndResurgence, after §6.1.  
Needed by 1 paper (not checked):

- [Bertrand Eynard, Elba Garcia-Failde, Alessandro Giacchetto, Paolo Gregori, Danilo Lewanski, *Resurgent large genus asymptotics of intersection numbers*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10037): as Simple resurgent series (ray-wise continuability, singular parts −(S_A/2π)φ̂_A(s−A)log(s−A))

### Simplicial mapping space

Also: pointed function complex; Map_*(F,G); derived mapping space (after replacement).  
For (pointed) simplicial presheaves F and G, Map_*(F,G) is the simplicial set whose n-simplices are pointed maps F∧Δ[n]_+→G, with faces and degeneracies induced from Δ. This makes simplicial presheaves a simplicial model category; for F cofibrant and G fibrant it computes the derived mapping space, whose π_0 is the set of homotopy classes of maps.

Built on: Local injective model structure.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for BousfieldLocalization, after §3.2.  
Needed by 1 paper (not checked):

- [Jean Fasel, *Suslin’s cancellation conjecture in the smooth case*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0076): as Simplicial mapping space (pointed simplicial presheaves on Sm_k, mapping into Nisnevich-local fibrant objects)

### Singular support of a coherent complex

Also: coherent singular support; spectral singular support; Sing(Y).  
For a quasi-smooth derived scheme Y, Sing(Y)=Spec_{Y^cl}Sym(H¹(T_Y)) is the classical scheme of singularities, H¹(T_Y) being the first cohomology of the tangent complex. The cohomological operators Γ(Y,Sym H¹(T_Y)) act on Ext^*(F,F) for coherent F, and the singular support of F is the support of this graded module, a closed conical subset of Sing(Y); it extends to IndCoh by colimits and to quasi-smooth stacks by descent, and support in the zero section characterises perfect complexes.

Built on: Derived stack; Cotangent complex; Conical subset; Quasi-coherent sheaf.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [LanglandsParameterStacks §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (narrower); [LanglandsParameterStacks §1.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (narrower).  
Status of the work: planned for LanglandsParameterStacks, after §1.17.  
Needed by 1 paper (not checked):

- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Singular support of a coherent complex (quasi-smooth derived schemes and stacks)

### Singular support of an étale complex

Also: Singular support; Microsupport; SS(F).  
For a constructible étale complex F on a smooth scheme X over a field, its singular support SS(F) is the smallest closed conical C⊂T*X such that f is locally acyclic relative to h^*F for every C-transversal test pair X←h W→f Y of smooth schemes. Use coefficients prime to the base characteristic in the setting where existence holds, and for perfect complexes over finite local coefficients use derived reduction to the residue field.

Built on: Cotangent transversality; Local acyclicity; Derived inverse image; Derived tensor product.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for EtaleCohomologyFoundations, after §F.2.3.  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Singular support (general)

### Skeleton of a Berkovich analytic space

Also: Ducros skeleton; Σ(X,f); skeleton attached to toric coordinates.  
For a k-analytic space X pure of dimension n and toric coordinates f=(f_1,…,f_r), Σ(X,f) is the purely n-dimensional part of the union, over all n-element subtuples q of f, of the preimages of the standard skeleton under f_q:X→(G_m^n)^an; it is a closed piecewise-linear subspace on which t_f is piecewise linear. Its weighted version gives a top cell σ the pullback of the standard weight along t_{q∘f} multiplied by the local analytic degree d_{σ,q} of f_q, for generic monomial projections q, independent of q.

Built on: Standard skeleton of a torus; Tropicalization map; Piecewise linear space; Polyhedral weight; Dimension of a Berkovich analytic space; Boundary of a Berkovich analytic space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §4.1.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Skeleton (weighted skeleton with the sheaf generated by the components of t_f)

### Slab function

Also: slab functions f_{vρ}; section of LS^+_pre; log structure on a maximally degenerate Calabi–Yau space; 0X†.  
On X_0=X_0(B,P,s) let LS^+_pre=⊕_ρ (push-forward of N_ρ=κ_ρ^*O(1)), over codimension-one cells ρ, where κ_ρ:X_ρ→P^{r_ρ} is the toric morphism given by the monodromy polytope Δ(ρ). A section is a family of functions (f_{vρ}) on the charts V(v) obeying the change-of-vertex formula; it is normalized if f_{vρ}=1 at the zero-dimensional stratum of v, and when it satisfies the multiplicative condition around codimension-two cells it determines a log structure on X_0∖Z (Z its zero locus in the singular locus), log smooth over the standard log point, and the f_{vρ} are called slab functions.

Built on: Maximally degenerate Calabi–Yau space; Log structure; Monodromy polytope; Open gluing data.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Slab function and the log structure on 0X (normalized sections of LS^+_pre and the induced log structure 0X† off Z)

### Small birational morphism

Also: Small morphism.  
A proper birational morphism of normal schemes is small if its exceptional locus has codimension at least two in the source. It therefore contracts no prime divisor, although it may contract subvarieties of higher codimension.

Built on: Birational morphism.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §5.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII); [GroupSchemesOverABase §7.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroupSchemesOverABase).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §5.8.  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Small morphism (proper birational maps with exceptional locus of codimension at least two)

### Small Higgs bundle

Also: Small G-Higgs bundle.  
With Y, a toric chart f, the integral lattice Ω̃⁺_{Y,f}⊂Ω̃_Y from the Kummer tower and a small lattice g_c⊂Lie G as above, a G-Higgs bundle (E,θ) on Y_ét is small if E is trivial and in some trivialization θ is a section of g_c⊗Ω̃⁺_{Y,f}, i.e. θ is divisible by a sufficiently high power of p relative to the integral structure.

Built on: Higgs bundle; Kummer tower of a toric chart; Hodge–Tate differential sheaf; Lie algebra of an algebraic group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HodgeTateAndCanonicalSubgroups, after §7.21.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Small Higgs bundle (threshold c from the paper's integral smallness datum, fixed toric chart)

### Small v-bundle

Also: Small principal bundle; Small generalized representation; Small v-G-bundle.  
Let Y be a smoothoid (e.g. smooth rigid) space over a perfectoid extension of Q_p with a toric chart and Kummer tower Y_∞→Y, and let G be a rigid group with a small open subgroup G_c=exp(g_c), g_c a sufficiently divisible lattice ball in Lie G. A v-G-bundle (generalized representation) on Y is small if it admits a reduction of structure group to G_c, i.e. it is trivial on Y_∞ with descent cocycle valued in G_c.

Built on: Torsor; Kummer tower of a toric chart; Exponential map of a p-adic Lie group; Rigid-analytic group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HodgeTateAndCanonicalSubgroups, after §7.21.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Small principal bundle (threshold c from the paper's integral smallness datum, fixed toric chart)

### Smooth form on a Berkovich analytic space

Also: Chambert-Loir–Ducros form; smooth analytic form; A_X^{p,q}.  
On a k-analytic space X a smooth (p,q)-form is locally, on an open U with toric coordinates f:U→G_m^r, a pullback t_f^*α of a smooth superform α on a neighbourhood of t_f(U)⊂R^r, two presentations being equal when their restrictions to the tropical images agree after common refinement of the coordinates. These glue to a bigraded sheaf A_X^{p,q} of differential graded algebras with d′ and d″.

Built on: Tropicalization map; Superform; Tropicalization of a Berkovich analytic space; Berkovich analytic space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §4.1.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Smooth analytic form (general)

### Smooth pointed curve

Also: family of smooth n-pointed genus-g curves; n-marked smooth curve; smooth n-pointed curve of genus g.  
Over a base scheme S, a smooth n-pointed curve of genus g is a proper smooth morphism C→S of relative dimension one whose geometric fibres are connected of genus g (dim H^1(C_s̄,O)=g), together with n sections S→C with pairwise disjoint images; isomorphisms are S-isomorphisms respecting the ordered sections. These are the objects of the moduli stack M_{g,n}.

Built on: Smooth morphism; Arithmetic genus.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SchemeAndStackFoundations §4.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [MotivicStructuresInModuliOfCurves §Stacks.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §4.15.  
Needed by 1 paper (not checked):

- [Sam Payne, Thomas Willwacher, *Weight 2 compactly supported cohomology of moduli spaces of curves*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0003): as Smooth pointed curve of genus g (general)

### Smoothable cycle class

Also: Smoothable cycle.  
A class in CH_d(X) of a variety X is smoothable if it is an integral linear combination of fundamental classes of smooth closed d-dimensional subvarieties of X. A single smooth representative is not required, and negative coefficients are allowed.

Built on: Chow functoriality.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SchemeAndStackFoundations, after §5.1.  
Needed by 1 paper (not checked):

- [János Kollár, Claire Voisin, *Flat pushforwards of Chern classes and the smoothability of cycles below the middle dimension*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.7): as Smoothable cycle class (integral Chow groups of smooth varieties in characteristic zero)

### Smoothing of a variety

Also: Smoothing; Formal smoothing; Semistable smoothing.  
A smoothing of a scheme X_0 over a field k is a flat morphism π:X→Δ, with Δ a pointed smooth curve germ, the spectrum of a DVR such as k[[t]], or the formal disc Spf k[[t]], whose special fibre is X_0 and whose generic fibre is smooth; for formal X, smoothness of the rigid-analytic generic fibre (rig-smoothness). It is a semistable smoothing if X is regular and X_0 is a reduced normal crossing divisor in X.

Built on: Formal scheme; Normal crossing divisor; Strictly semistable morphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SchemeAndStackFoundations, after §4.20.  
Needed by 1 paper (not checked):

- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Formal smoothing (formal smoothings over Spf C[[t]] with rig-smooth generic fibre; semistable case)

### Sousperfectoid ring

Also: Sousperfectoid algebra; Sousperfectoid adic space; Sousperfectoid Tate ring.  
A complete Tate ring R over Z_p (e.g. a Tate K-algebra) is sousperfectoid if there are a perfectoid Tate ring S and a continuous R-linear injection R→S that splits as a map of topological R-modules; an adic space is sousperfectoid if it is locally Spa(R,R⁺) with R sousperfectoid. Sousperfectoid Huber pairs are sheafy, which makes the notion suitable for spaces like X×T with X smooth rigid and T perfectoid.

Built on: Perfectoid space; Perfectoid Tate algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P3.17a.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same); [PerfectoidSpaces §P3.17a.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same).  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Sousperfectoid algebra (complete Tate K-algebras with an open integrally closed R⁺)

### Special formal scheme

Also: special formal O_k-scheme; Berkovich special formal scheme.  
Over a complete discrete valuation ring O_k, a special formal scheme is a locally noetherian adic formal O_k-scheme covered by Spf A with A special: A has an ideal of definition J with A/J finitely generated over O_k; equivalently A is a quotient of O_k{T_1,…,T_m}[[S_1,…,S_n]] with the (π,S)-adic topology.

Built on: Formal scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicSpacesPartIII §R2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (wider); [DiamondsAndVStacksPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacksPartII) (narrower).  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Special formal scheme (general)

### Special orthogonal group scheme

For a nondegenerate quadratic form q on a finite locally free module over a base with 2 invertible, O(q) is the group scheme preserving q and SO(q) is the kernel of det:O(q)→μ₂. The split SO_n is defined by a split nonsingular form of rank n, and SO₁ is trivial.

Built on: Vector bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroups §9B.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (wider).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, *Grothendieck–Serre in the quasi-split unramified case*, Forum of Mathematics, Pi (2022)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Special orthogonal group scheme (split SO_n with 2 invertible, including SO₁)

### Specialization of cycles

Also: Specialization map; Specialization of a cycle class.  
For a flat scheme X over a discrete valuation ring (or a smooth curve germ) with generic fibre X_η and closed fibre X_0 (a principal effective Cartier divisor), specialization sends an integral cycle V on X_η to the intersection of its closure V̄⊂X with the closed fibre, X_0·[V̄], a cycle on X_0; it is extended linearly and descends to Chow groups and to cycles modulo algebraic equivalence.

Built on: Refined Gysin map; Fundamental cycle of a scheme; Group of cycles modulo algebraic equivalence.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MotivesAndAlgebraicCycles §7.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles); [MotivesAndAlgebraicCycles §4.8a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles).  
Status of the work: planned for SchemeAndStackFoundations, after §5.5.  
Needed by 1 paper (not checked):

- [János Kollár, Zhiyu Tian, *Stable maps of curves and algebraic equivalence of 1-cycles*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0045): as Specialization of a cycle class (one-cycles modulo algebraic equivalence over a DVR)

### Spectral action

Also: spectral decomposition of the automorphic category; action of QCoh(LS_{G^∨}) on D(Bun_G).  
The spectral action is the continuous monoidal action of QCoh(LS_{G^∨}) on D(Bun_G) compatible with the Hecke functors: for V∈Rep(G^∨) and x∈X, the tautological vector bundle V_x on LS_{G^∨} (the universal local system at x, in the representation V) acts by H_{V,x}, compatibly with tensor products and with x varying. Analogously QCoh(LS^restr_{G^∨}) acts on Shv_Nilp(Bun_G).

Built on: De Rham local system; Quasi-coherent sheaf; Hecke functor; Tensor product of presentable categories; Restricted local system prestack.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AutomorphicGaloisRepresentationsPartII §AG2.6.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicGaloisRepresentationsPartII) (narrower).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Spectral action (QCoh(LS_{G^∨}) on D(Bun_G), and QCoh(LS^restr) on Shv_Nilp(Bun_G))

### Spectral curve for topological recursion

Also: Eynard–Orantin spectral curve; Spectral curve (topological recursion).  
A spectral curve in the sense of Eynard–Orantin is a tuple (Σ,x,y,B) of a Riemann surface Σ, meromorphic functions x,y on Σ such that the zeros α_i of dx (ramification points) are finitely many and simple with dy(α_i)≠0, and a symmetric meromorphic bidifferential B on Σ×Σ with a double pole of biresidue 1 on the diagonal and no other poles. Near each α_i there is a unique non-identity local involution σ_i with x∘σ_i=x. Variants allow higher ramification or local spectral curves; this is not the spectral curve of a Higgs bundle.

Built on: Meromorphic multidifferential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integrable hierarchies and cohomological field theories: the KP hierarchy and the Sato Grassmannian, Frobenius manifolds, Givental–Teleman actions and topological recursion.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Spectral curve (simple ramification; x=z^r/r−εz, y=−1/z, B=dz₁dz₂/(z₁−z₂)² on P¹)

### Spherical Hecke category

Also: spherical category; H^sph_x; Satake category.  
For a reductive group G and a point x of a curve, the spherical Hecke category H^sph_x is the monoidal category of L_x^+G-equivariant sheaves (D-modules, or ℓ-adic or constructible sheaves) on the affine Grassmannian Gr_{G,x}=L_xG/L_x^+G, i.e. sheaves on L_x^+G\L_xG/L_x^+G, with convolution product; its perverse part is the Satake category. It acts on sheaf categories on Bun_G by Hecke modifications at x.

Built on: Loop group; Witt vector affine Grassmannian; Equivariant derived category; Convolution morphism.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricSatakeAndFusion §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower); [GlobalShtukasAndFunctionFieldLanglands §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [GeometricSatakeAndFusion §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Spherical Hecke category (presentable DG category of L_x^+G-equivariant D-modules on Gr_{G,x} with convolution)

### Spin group

Also: Spin_N.  
For a nondegenerate quadratic space (V,q) of dimension N over a field of characteristic ≠2, Spin(V,q) is the subgroup of units of the even Clifford algebra C⁺(V,q) consisting of even Clifford elements x with xVx^{-1}=V and spinor norm x·x^t=1; it is a connected double cover of SO(V,q) with kernel μ₂, simply connected for N≥3. Spin_{2n+1} has type B_n and Spin_{2n} type D_n.

Built on: Special orthogonal group scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OrthogonalTamagawaAndLatticeMass §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OrthogonalTamagawaAndLatticeMass) (same); [ReductiveGroups §9B.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (wider).  
Needed by 1 paper (not checked):

- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Spin group (split Spin_N in characteristic zero, types B_n and D_n)

### Split polynomial endomorphism

Also: Split polynomial map; Product of one-variable polynomial maps.  
A split polynomial endomorphism of affine space A^N_k is a morphism (x_1,…,x_N)↦(f_1(x_1),…,f_N(x_N)) with f_i∈k[x]; it is dominant iff no f_i is constant, and deg f_i are its coordinate degrees. Analogously a split endomorphism of (P^1)^N is a product of self-maps of the factors.

Built on: Algebraic variety.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ArithmeticDynamics §6.90 The dynamical Mordell–Lang theorem for lines under split polynomial maps (Ghioca–Tucker–Zieve Theorem 1.4)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics).  
Status of the work: planned for DynamicalDegreesOfRationalMaps, after §6.4.  
Needed by 1 paper (not checked):

- [Junyi Xie, *The existence of Zariski dense orbits for endomorphisms of projective surfaces*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1004): as Split polynomial endomorphism of affine space (A^N_k over a field of characteristic zero)

### Square root of a line bundle

Also: Half-canonical bundle; Theta characteristic; K^{1/2}; Orientation (square-root convention).  
For a line bundle K on a space X (holomorphic, algebraic, or on a stack), a square root is a pair (R,α) of a line bundle R and an isomorphism α:R⊗R≅K; isomorphisms of square roots must intertwine the α's, so each square root has automorphisms ±1 and square roots, when they exist, form a torsor under 2-torsion line bundles. For K=K_X this is a half-canonical bundle (a theta characteristic on a curve); a square root of the virtual canonical bundle of a d-critical locus is called an orientation.

Built on: Invertible sheaf; Canonical bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FunctionFieldArithmetic §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionFieldArithmetic) (narrower); [ExoticMonoidalStructuresAndAbstractAutomorphicity §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExoticMonoidalStructuresAndAbstractAutomorphicity) (narrower).  
Status of the work: planned for AlgebraicVectorBundles, after §3.3.  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Square root of a line bundle (holomorphic: canonical bundles of Lagrangians/Legendrians and virtual canonical bundles of d-critical loci; the isomorphism is part of the data)

### Stability condition for compactified Jacobians

Also: Kass–Pagani stability condition; numerical polarization; θ of type (g,n) and degree d; universal stability condition.  
A (universal) stability condition of type (g,n) and degree d assigns to every vertex v of every stable graph Γ of type (g,n) a real number θ(v), with Σ_vθ(v)=d on each Γ and compatible with edge contractions (θ of a vertex of the contracted graph is the sum over its preimage), extended by 0 to exceptional vertices of quasi-stable graphs. On a single nodal curve this is a numerical polarization in the sense of Oda–Seshadri and Esteves; examples are θ=0 and the canonical θ_K(v)=2g(v)−2+n(v) (rescaled to degree d).

Built on: Morphism of stable graphs; Quasi-stable graph.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NeronModelsAndSemistableAbelianVarieties, after §3.8.  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Stability condition (rational-valued θ, trivial θ_tr and canonical θ_K)

### Stabilizer of a closed subscheme

Also: Translation stabilizer; Stab_A(X).  
For a group scheme G acting on a scheme Y over k and a closed subscheme X⊂Y, the stabilizer Stab_G(X) is the subgroup functor of g with g·X=X (scheme-theoretically, after base change); when Y is proper, or more generally the relevant Hilbert scheme exists, it is represented by a closed subgroup scheme. For an abelian variety acting on itself by translation, Stab_A(X)={a: X+a=X}.

Built on: Fixed-point subscheme.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [HeightsRationalPointsAndObstructions §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower).  
Status of the work: defined in HeightsRationalPointsAndObstructions §5.2.  
Needed by 1 paper (not checked):

- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Translation stabilizer (translation stabilizer of a closed subvariety of an abelian variety; geometric version after field extension)

### Stabilizer parahoric

Also: Stabilizer-parahoric.  
A connected parahoric subgroup associated to a facet of the enlarged Bruhat–Tits building is a stabilizer parahoric if it equals the full pointwise stabilizer of that facet in G(F). Equivalently, the full facet fixer has no extra components contributing additional F-points beyond the connected parahoric. This is an extra condition on a parahoric, not part of the definition of all parahoric subgroups.

Built on: Parahoric group scheme; Bruhat–Tits building.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [ReductiveGroupsPartII §Full fixers versus connected parahorics](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII).  
Status of the work: planned for ReductiveGroupsPartII, after §RG2.4.2.  
Needed by 1 paper (not checked):

- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Stabilizer-parahoric (connected parahoric equal to the full pointwise facet stabilizer)

### Stabilizer-preserving morphism

A morphism of algebraic stacks is stabilizer-preserving at a specified geometric point if the induced homomorphism from its stabilizer to the stabilizer of its image is an isomorphism. A globally stabilizer-preserving morphism has this property at the prescribed set of points, or, in the stronger inertia convention, induces an isomorphism of the relative inertia square.

Built on: Fiber product of stacks; Point of an algebraic stack; Stabilizer group scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StackPointsAndResidualGerbes §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (same).  
Needed by 1 paper (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Stabilizer-preserving morphism (specified closed pointed-stack morphisms)

### Stable isomorphism of vector bundles

Also: stably isomorphic vector bundles; stabilization map.  
Two vector bundles E, F on a scheme X are stably isomorphic if E⊕O_X^r≅F⊕O_X^r for some r≥0; the stabilization map sends the isomorphism class of a rank-n bundle E to that of E⊕O_X. On an affine scheme Spec A, bundles of equal rank are stably isomorphic exactly when their projective modules have the same class in K_0(A).

Built on: Vector bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ClassicalArithmeticCompletion §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower).  
Status of the work: planned for AlgebraicVectorBundles, after §3.3.  
Needed by 1 paper (not checked):

- [Jean Fasel, *Suslin’s cancellation conjecture in the smooth case*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0076): as Stable isomorphism of vector bundles (equal-rank algebraic bundles, the same trivial rank added on both sides)

### Stable motivic homotopy category

Also: SH(k); Morel–Voevodsky stable homotopy category.  
SH(S) is the localization of the category of motivic P¹-spectra over S at the stable motivic weak equivalences (the homotopy category of the stable motivic model structure); with the smash product it is a tensor triangulated category in which T=(P¹,∞) is ⊗-invertible, with unit the sphere spectrum and SH(S)^c its compact objects.

Built on: Motivic P¹-spectrum; Stable motivic weak equivalence; Tensor triangulated category; Compact object.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MotivesAndAlgebraicCyclesPartII §10.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Stable motivic homotopy category (over a field; compact part and the motive functor to DM)

### Stable motivic weak equivalence

Also: Stable equivalence of motivic spectra.  
A map f:E→F of motivic P¹-spectra is a stable motivic weak equivalence if, for every motivic Ω-spectrum Z, it induces a bijection [F,Z]→[E,Z] of maps in the levelwise motivic homotopy category (after cofibrant replacement), equivalently weak equivalences of derived mapping spaces into all Ω-spectra.

Built on: Motivic Ω-spectrum; Motivic P¹-spectrum.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Stable equivalence (P¹-prespectra)

### Stable pair

Also: Pandharipande–Thomas pair; PT pair.  
On a quasi-projective scheme Y, a stable pair (F,s) is a coherent sheaf F pure of dimension one with a section s:O_Y→F whose cokernel is zero-dimensional; equivalently the two-term complex I^•=[O_Y→F] in degrees 0 and 1. On projective Y, stable pairs with fixed curve class and χ(F) have a fine projective moduli space.

Built on: Pure sheaf; Coherent sheaf; Derived infinity-category.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Stable pair (relative stable pairs on S×C with trivial determinant and admissibility at nodes and markings)

### Stable-map obstruction theory

For a smooth target X and the universal map f:C→X over the stable-map stack M with curve projection π, the standard relative obstruction theory over the stack of prestable curves is (Rπ_*f*T_X)∨→L_{M/𝔐}. Combining it with the deformations of the source gives the absolute theory; with source fixed the tangent and obstruction spaces are H⁰(C,f*T_X) and H¹(C,f*T_X).

Built on: Cotangent complex; Derived category; Moduli stack of stable maps; Perfect obstruction theory.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VirtualFundamentalClassPartII §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (wider).  
Needed by 1 paper (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Stable-map obstruction theory (ordinary stable-map theory for a smooth quintic)

### Stably rational variety

Also: stable rationality.  
A variety X of dimension n over a field k is stably rational if X×_kP^m_k is birational over k to P^{n+m}_k for some m≥0.

Built on: Algebraic variety.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for EllipticSurfacesAndUniruledness, after §1.5.  
Needed by 1 paper (not checked):

- [Jan Lange, Stefan Schreieder, *On the rationality problem for low degree hypersurfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10016): as Stably rational variety (integral varieties over k)

### Stack of filtered quiver representations

Also: Flag stack; Stack of extensions.  
For a quiver (possibly with relations) and a decomposition d=d_1+…+d_k, the stack of representations of dimension d with a flag 0=V_0⊂…⊂V_k=V of subrepresentations with dim V_i/V_{i−1}=d_i; it is the quotient of the space of block upper-triangular representations by the parabolic subgroup P_{d_•}⊂GL_d, with maps to ∏Rep_{d_i} (graded pieces) and to Rep_d (total). Relations such as commuting matrices are imposed as a derived zero locus.

Built on: Quotient stack; Derived quotient.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Donaldson–Thomas theory: Behrend functions and BPS sheaves.  
Needed by 1 paper (not checked):

- [Tudor Pădurariu, Yukinobu Toda, *Categorical and K-theoretic Donaldson–Thomas theory of C3 (part I)*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0048): as Flag stack (quiver representations and pairs of commuting matrices)

### Stack-theoretic Proj

Also: stacky Proj; 𝒫roj.  
For a quasi-coherent N-graded O_X-algebra A with A_0=O_X, finitely generated, 𝒫roj_X(A)=[(Spec_X A∖V(A_+))/G_m], with G_m acting through the grading. Its coarse space is the ordinary Proj_X A, and the two agree when A is generated in degree 1; otherwise it retains cyclic stabilizers. Extended to stack bases by descent; applied to Rees algebras it gives stack-theoretic (weighted, Kummer) blowups.

Built on: Quotient stack; Multiplicative group sheaf; Blowup; Coarse moduli space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Stack-theoretic Proj (graded algebras on schemes and stacks (Rees algebras))

### Stacky fan

Also: Stacky fan (Geraschenko–Satriano).  
A stacky fan is a pair (Σ,β) of a fan Σ of strongly convex rational polyhedral cones in L⊗R, for a lattice L, and a lattice homomorphism β:L→N with finite cokernel. A morphism (Σ,β:L→N)→(Σ',β':L'→N') is a pair of lattice homomorphisms Φ:L→L', φ:N→N' with β'Φ=φβ such that Φ_R maps every cone of Σ into some cone of Σ'.

Built on: Toric variety.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ConeComplexesAndSubdivisions, after §2.4.  
Needed by 1 paper (not checked):

- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Stacky fan (general, Geraschenko–Satriano convention)

### Standard Borel subgroup of the Cremona group

Also: B_n; standard Borel subgroup of Bir(A^n).  
B_n⊂Bir(A^n)=Bir(P^n) is the group of birational maps (x_1,…,x_n)↦(c_1x_1+d_1,c_2x_2+d_2,…,c_nx_n+d_n) with c_i∈k(x_1,…,x_{i−1})^× and d_i∈k(x_1,…,x_{i−1}). It is solvable of derived length 2n and is a Borel subgroup of the Cremona group (Popov).

Built on: Birational automorphism group; Borel subgroup; Derived length.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Andriy Regeta, Christian Urech, Immanuel van Santen, *Group theoretical characterizations of rationality*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01348-7): as Standard Borel subgroup of the Cremona group (general)

### Standard boundary coefficient

Also: Standard coefficient.  
The standard set of boundary coefficients is {1}∪{1−1/m:m∈Z_{>0}}, including 0 when m=1. A rational boundary has standard coefficients when every coefficient belongs to this set. This convention is a condition on the boundary, independent of any singularity class of the pair.

Built on: Log pair.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LogCalabiYauPairs, after §2.3.  
Needed by 1 paper (not checked):

- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Standard coefficient (boundary coefficients 1 or 1−1/m)

### Standard sheaf on a flag variety

Also: Standard object; Standard perverse sheaf Δ_w.  
For the inclusion of a Schubert cell i_w:BwB/B→G/B, the standard object is Δ_w=i_{w!}k[ℓ(w)], with the Tate twist (ℓ(w)/2) in the mixed ℓ-adic setting, and the costandard object is ∇_w=i_{w*}k[ℓ(w)]. Both are perverse and B-equivariant, hence B-orbit-constructible.

Built on: Schubert cell; Direct image with proper support; Tate twist; Coxeter length; Perverse t-structure.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SpringerResolutionAndCharacteristicCycles §11.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles).  
Status of the work: planned for SpringerResolutionAndCharacteristicCycles, after §11.3.  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Standard sheaf (mixed ℓ-adic, with shift [ℓ(w)] and half Tate twist (ℓ(w)/2); also after forgetting equivariance)

### Standard skeleton of a torus

Also: skeleton of G_m^r; Gauss points of the analytic torus.  
For w∈R^r the Gauss point η_w of (G_m^r)^an is the multiplicative seminorm with v(Σ_m a_mT^m)=min_m(v(a_m)+⟨m,w⟩) on Laurent polynomials, extended by continuity. The standard skeleton is {η_w:w∈R^r}; the tropicalization map by the coordinates restricts to a homeomorphism from it onto R^r.

Built on: Berkovich spectrum; Algebraic torus; Tropicalization map.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [TropicalAndBerkovichArithmetic §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §4.1.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Standard skeleton (with the standard weight of R^r)

### Standard t-structure

Also: Canonical t-structure.  
On D_qc(X), D_qc,Z(X), D^b_coh(X) or D(R), the standard t-structure has aisle D^{≤0}={E : H^i(E)=0 for i>0} and coaisle D^{≥0}={E : H^i(E)=0 for i<0}, in cohomological indexing; its truncation functors are the canonical truncations and its heart is the category of quasi-coherent (resp. coherent) sheaves.

Built on: Derived category of quasi-coherent complexes; Bounded derived category of coherent sheaves.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SchemeAndStackFoundations §2.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [EnhancedDerivedSheaves §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §2.18.  
Needed by 1 paper (not checked):

- [Amnon Neeman, *Bounded $t$-structures on the category of perfect complexes*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a2): as Standard t-structure (on D_qc,Z(X) and D^b_coh,Z(X))

### Standard trace on a Hecke algebra

Also: Canonical Hecke trace; Symmetrizing trace; Standard trace.  
The standard trace on the Iwahori–Hecke algebra of a Coxeter system is the linear functional ε with ε(T_e)=1 and ε(T_w)=0 for w≠e, i.e. the coefficient of T_e in the standard basis. It is a nondegenerate symmetrizing trace, ε(hh')=ε(h'h); in type A it differs from Ocneanu's Markov trace.

Built on: Iwahori–Hecke algebra.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TypeAHeckeAlgebras §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TypeAHeckeAlgebras); [TypeAHeckeAlgebras §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TypeAHeckeAlgebras).  
Status of the work: planned for KazhdanLusztigCombinatorics, after §1.2.  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Canonical Hecke trace (finite Weyl group, C[q^{±1}]-linear)

### Steenrod square

The Steenrod squares are the canonical natural operations Sqⁱ:Hᵐ(-,F₂)→H^{m+i}(-,F₂), defined by the cup-i construction and its sheaf-cohomological version. The convention is Sq⁰=id, Sqⁱ=0 for i<0 or i>m, and Sqᵐ(x)=x∪x.

Built on: Cup product in sheaf cohomology.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [MotivesAndAlgebraicCycles §7.26 Steenrod squares with supports, and their equivariant form](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower); [TangentialBordism §4.1 Higher diagonals and squares (B4.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TangentialBordism) (narrower).  
Status of the work: defined in MotivesAndAlgebraicCycles §7.26.  
Needed by 1 paper (not checked):

- [Olivier Benoist, Olivier Wittenberg, *On the integral Hodge conjecture for real varieties, I*, Inventiones Mathematicae (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Steenrod square (mod-two operations on the semialgebraic site)

### Stein compactum

Also: Stein compact set; Stein compact subset.  
A compact subset K of a complex space X is a Stein compactum if it has a fundamental system of Stein open neighbourhoods, i.e. every open set containing K contains a Stein open neighbourhood of K. K need not be an analytic subset.

Built on: Complex analytic space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexComparisonPartII, after §C1.5.  
Needed by 1 paper (not checked):

- [Olivier Benoist, *Étale cohomology of algebraic varieties over Stein compacta*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01323-2): as Stein compactum (compact subsets of complex spaces)

### Stein manifold

A complex manifold X is Stein if it is holomorphically convex and holomorphically separable (global holomorphic functions separate points and give local coordinates). Equivalently (Grauert) it admits a smooth exhausting strictly plurisubharmonic function, and equivalently it is biholomorphic to a closed complex submanifold of some C^N.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealAnalyticGeometry §3.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealAnalyticGeometry) (same); [RealAnalyticGeometry §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealAnalyticGeometry) (same); [ComplexComparisonPartII §C1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (same).  
Needed by 1 paper (not checked):

- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Stein manifold (with a chosen exhausting strictly psh function)

### Stokes constant

Also: Stokes coefficient; Stokes multiplier; S_A.  
For a simple resurgent series whose Borel transform has a logarithmic singularity at ω, with singular part proportional to φ̂_ω(ζ−ω)log(ζ−ω) where φ̂_ω is the Borel transform of a fixed normalized series (e.g. another formal solution of the same ODE), the Stokes constant S_ω is the proportionality constant; equivalently the coefficient in the alien derivative Δ_ωφ=S_ωφ_ω, or the jump of lateral Borel sums across a Stokes ray. For exponential integrals it is an intersection number of Lefschetz thimbles.

Built on: Simple resurgent function; Formal WKB solution; Borel transform.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AsymptoticExpansions §10.4 Irregular singularity of rank one at infinity](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AsymptoticExpansions) (narrower); [IrregularSingularitiesOfLinearSystems §3.1 Stokes matrices](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IrregularSingularitiesOfLinearSystems) (narrower).  
Status of the work: planned for BorelSummabilityAndResurgence, after §6.1.  
Needed by 1 paper (not checked):

- [Bertrand Eynard, Elba Garcia-Failde, Alessandro Giacchetto, Paolo Gregori, Danilo Lewanski, *Resurgent large genus asymptotics of intersection numbers*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10037): as Stokes constant (Airy, r-Airy (value 1 up to signs) and Bessel (value 2) formal solutions, normalization −S_A/(2π))

### Stratum of a simple normal crossings divisor

Also: Boundary stratum; Open stratum; Closed stratum.  
For a simple normal crossings divisor D=⋃_{i∈S}E_i on a smooth variety X and I⊂S, an open stratum is a connected component of (⋂_{i∈I}E_i)∖⋃_{j∉I}E_j (for I=∅, of X∖D), and closed strata are their closures. Strata are smooth, locally closed, of codimension |I|, partition X, and are the loci where the characteristic monoid of the divisorial log structure is constant.

Built on: Simple normal crossing divisor; Divisorial log structure.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ToroidalEmbeddings §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalEmbeddings) (wider); [SchemeAndStackFoundations §4.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for CrystallineCohomology, after §CR.5:log-algebra.1.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Boundary stratum (snc pairs, including the open complement; logarithmic strata of expansions)

### Strict transform of a coherent sheaf

Also: Pure transform of a coherent sheaf.  
For a blowup π:Bl_I X→X and a coherent module M, its strict transform is the sheaf on Proj_X(⊕Iⁿ) associated to the graded module ⊕IⁿM. On a blowup chart R[I/a] it is the submodule of M[1/a] generated by the image of M, equivalently π^*M modulo sections supported on the exceptional divisor.

Built on: Coherent sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DeformationAndDerivedPatchingAlgebraPartII §K3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebraPartII) (wider); [SchemeAndStackFoundations §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [AdicSpacesPartIII §admissible-blow-up](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, *Macaulayfication of Noetherian schemes*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Strict transform of a coherent sheaf (blowups and the Rees module ⊕I^nM)

### Stringy point count

For a smooth tame quotient stack over F_q with Frobenius-compatible inertia sectors Z and chosen age convention, its stringy point count is Σ_Z q^{age(Z)} Σ_{[x]∈Z(F_q)} Tr(Frob_x,L_x)/|Aut(x)|. Here L is the transgression local system of a finite gerbe, or the constant rank-one sheaf in the untwisted case. If roots of unity or conjugacy sectors are not defined over F_q, sectors and rational objects must be formed with Frobenius descent, using cyclotomic inertia as appropriate.

Built on: Age of a finite-order automorphism; Inertia stack; Cyclotomic inertia stack; Groupoid cardinality; Transgression of a gerbe to inertia.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (four readings). Places: [TopologicalMirrorSymmetryForHitchinSystems §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower); [TopologicalMirrorSymmetryForHitchinSystems §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower).  
Status of the work: defined in TopologicalMirrorSymmetryForHitchinSystems §0.6.  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Stringy point count (tame quotient stacks over finite fields, with optional gerbe trace coefficients)

### Strongly F-regular ring

In the purity convention, a noetherian reduced ring R of characteristic p>0 is strongly F-regular if for every c outside its minimal primes there exists e>0 such that R→F_*^eR, 1↦c, is pure. When Frobenius is finite, purity here is equivalent to splitting; without that hypothesis the purity and splitting conventions must be distinguished.

Built on: Pure module homomorphism.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchubertGeometry §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchubertGeometry).  
Status of the work: planned for a new roadmap: singularities in positive and mixed characteristic: tight closure and F-singularities, big Cohen–Macaulay test ideals, BCM- and plus-rationality, and perfectoid purity.  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Strongly F-regular ring (excellent local purity convention, not unrestricted splitting)

### Structure sheaf on the perfectoid v-site

Also: Integral structure sheaf on the v-site.  
On the perfectoid v-site the structure sheaf O and integral structure sheaf O+ assign to an affinoid Spa(R,R+) the rings R and R+, respectively, with the natural restriction maps. Their restrictions to the slice v-site of a perfectoid space or small v-sheaf are its v-site coefficient sheaves.

Built on: Perfectoid space; v-cover; v-sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondsAndVStacks §D2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (same); [DiamondsAndVStacks §D2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Structural sheaf on the v-site (general)

### Subdivision of a cone stack

Also: subdivision of a fan; refinement; subdivision of a cone complex.  
A subdivision of a cone stack Σ is a morphism of cone stacks Σ̃→Σ such that for every cone σ→Σ the base change Σ̃×_Σσ→σ is a subdivision of σ, i.e. a finite fan of rational cones mapping linearly into σ, injective on supports and covering σ. For a fan this is the usual refinement; for Σ_{M̄_{g,n}} it is a family of fans Σ̃_Γ with support σ_Γ compatible with all face maps.

Built on: Cone stack; Fan.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [ConeComplexesAndSubdivisions §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConeComplexesAndSubdivisions) (narrower); [ConeComplexesAndSubdivisions §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConeComplexesAndSubdivisions) (narrower).  
Status of the work: defined in ConeComplexesAndSubdivisions §6.2.  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Subdivision of a cone stack (subdivisions of Σ_{M̄_{g,n}} as compatible families of finite fans)

### Supercurrent

Also: Lagerberg current; current on a PL space; (p,q)-supercurrent.  
On an open U⊂R^r, or on a pure n-dimensional PL space with linear functions L, a (p,q)-supercurrent is a continuous linear functional on compactly supported smooth superforms of bidegree (n−p,n−q) (with n=r on U), for the inductive-limit test-form topology. Derivatives are defined by duality, (dT)(η)=(−1)^{p+q+1}T(dη) for d=d′,d″, and properly supported pushforward is dual to pullback; integration over a weighted polyhedron is the basic example.

Built on: Superform; Polyhedral weight; Piecewise linear space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Supercurrent (PL spaces with linear functions L and Euclidean space)

### Superform

Also: Lagerberg superform; Lagerberg form; (p,q)-superform.  
On an open subset U⊂R^r a smooth (p,q)-superform is a section of C^∞(U)⊗Λ^p(R^r)^*⊗Λ^q(R^r)^*, written Σ f_{IJ} d′x_I∧d″x_J with all d′x_i, d″x_j anticommuting. The operators d′ and d″ differentiate the coefficients and add d′x_i, resp. d″x_i; the restriction to a polyhedron is taken modulo forms vanishing on its tangent space.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §4.4.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Lagerberg superform (total-degree Koszul signs)

### Support morphism of one-dimensional sheaves

Also: Hilbert–Chow morphism (one-dimensional sheaves); Fitting support map; Le Potier support morphism.  
For a moduli space M of pure one-dimensional semistable sheaves on a smooth projective surface S with fixed curve class β, the support morphism sends F to its Fitting support, an effective divisor of class β; it is a proper morphism from M to the Chow variety or linear system of such divisors. For S=P^2 and β=rH the target is the linear system P H^0(P^2,O(r)).

Built on: Fitting support; Moduli space of semistable sheaves.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Hilbert–Chow morphism (M_{r,χ}→P H^0(P^2,O(r)))

### Support of a proper map

Also: Full support; Support of the decomposition theorem; Ngô support.  
Let f:X→Y be a proper morphism of complex varieties or DM stacks with X smooth, so that by the decomposition theorem every perverse cohomology sheaf ^pH^i(Rf_*Q_X) is semisimple. A support of f is an irreducible closed subset Z⊂Y that is the support of a simple summand of some ^pH^i(Rf_*Q_X); for irreducible Y, f has full support if Y is its only support, i.e. every simple summand is the intermediate extension of a local system on a dense open subset of Y.

Built on: Perverse sheaf; Perverse t-structure; Derived direct image; Support of a sheaf; Intermediate extension.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison); [EndoscopicTransferAndUnitaryTraceComparison §3.18b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison); [EtaleDualityAndPerverseSheaves §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves).  
Status of the work: planned for EtaleDualityAndPerverseSheaves, after §5.6.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Full support (full support of (parabolic) Hitchin maps)

### Suspension of a pointed object

Also: Suspension functor; ΣX; Loop object; ΩX; Loop stack.  
In a pointed ∞-category with finite limits and colimits (e.g. pointed sheaves of spaces), the loop object of X is ΩX=*×_X* and the suspension is ΣX=*⊔_X*; Σ is left adjoint to Ω. For pointed sheaves of spaces on a site, ΣX is the sheafification of the objectwise suspension and ΩX the objectwise loop space.

Built on: ∞-category; Limit in an infinity category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Suspension of a pointed higher stack (pointed higher stacks over a field, with the induced suspension maps π_i^U(X)→π_{i+1}^U(ΣX) on unipotent homotopy group schemes)

### Symbolic power

For an ideal I in a noetherian ring R, its n-th symbolic power in the associated-prime convention is the contraction of IⁿR_W, where W is the complement of the union of Ass(R/I). For a pure height-one ideal in a normal domain this equals the intersection of IⁿR_P∩R over height-one primes P, giving the divisorial power.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DeformationAndDerivedPatchingAlgebra §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra) (narrower).  
Status of the work: planned for DeformationAndDerivedPatchingAlgebra, after §3.6.  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Symbolic power (pure height-one ideals in normal noetherian domains and their symbolic Rees algebras)

### Symmetric power

For a module M over a commutative ring, Sym^n(M) is the quotient of M^{⊗n} by the relations identifying tensors permuted by S_n; Sym^0(M) is the base ring. This construction sheafifies, and compatible group actions or connections descend from the tensor power by the Leibniz rule. In general it is the coinvariant quotient, not the invariant submodule unless an appropriate symmetrization is available.

Built on: Vector bundle; Flat connection.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SlopesOfHermitianVectorBundles §1.3a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SlopesOfHermitianVectorBundles) (same); [KloostermanMomentsAndPotentialAutomorphy §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy) (narrower); [SmoothRepresentationsOfLocalGroups §WD parameter operations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Symmetric power (symmetric powers of vector spaces, vector bundles with connection, and etale local systems)
