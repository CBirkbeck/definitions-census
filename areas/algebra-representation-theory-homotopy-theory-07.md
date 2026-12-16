# Algebra, representation theory & homotopy theory: definitions 601 to 700 of 1101

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Green ring

Also: Split Grothendieck ring; Representation ring of an additive monoidal category; Green algebra.  
For a Krull–Schmidt additive monoidal category C (e.g. finite-dimensional modules over a group or Hopf algebra), the Green ring is the split Grothendieck group—the free abelian group on isomorphism classes of indecomposables, with [X⊕Y]=[X]+[Y]—with product [X][Y]=[X⊗Y]. The indecomposables form a Z_+-basis; for a semisimple category it is the Grothendieck ring, and quotients by tensor ideals, e.g. the one spanned by negligible indecomposables, are often used.

Built on: Grothendieck group.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ModularInduction §From Tau Ceti](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularInduction); [ClassicalGroupsPartII §CG.1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalGroupsPartII); [McKaySkewGroup §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/McKaySkewGroup).  
Status of the work: planned for GrothendieckEulerForms, after §2.1.  
Needed by 1 paper (not checked):

- [Pavel Etingof, David Penneys, *Rigidity of non-negligible objects of moderate growth in braided categories*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10020): as Green ring (K(C): Green ring modulo the ideal spanned by negligible indecomposables)

### Grothendieck pair

Also: Proper Grothendieck pair.  
A Grothendieck pair is an inclusion P ↪ G of finitely generated residually finite groups whose induced map P̂ → Ĝ of profinite completions is an isomorphism; it is proper if P ≠ G. Grothendieck asked whether proper pairs of finitely presented groups exist; Bridson–Grunewald constructed them.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ProfiniteProPGroups, after Layer 0.  
Needed by 1 paper (not checked):

- [Martin R. Bridson, Alan W. Reid, Ryan Spitler, *Absolute profinite rigidity, direct products, and finite presentability*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0027): as Grothendieck pair (equality allowed unless 'proper' is specified)

### Grothendieck–Verdier category

Also: r-category; *-autonomous category; Weakly rigid category; GV-category.  
A Grothendieck–Verdier category is a monoidal category C with an object K (dualizing object) such that for every X the functor Z↦Hom(Z⊗X,K) is representable, by DX, and the resulting contravariant functor D is an anti-equivalence. An r-category (Boyarchenko–Drinfeld) is one with K the unit: Hom(Z⊗X,1)≅Hom(Z,X^*) with *:C→C^{mop} an equivalence; every rigid monoidal category is an r-category, and Barr's *-autonomous categories are the closed symmetric analogues.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quantum algebra and tensor categories: quantization of Lie bialgebras, monoidal bicategories and fusion 2-categories, Grothendieck–Verdier categories and modular functors.  
Needed by 1 paper (not checked):

- [Pavel Etingof, David Penneys, *Rigidity of non-negligible objects of moderate growth in braided categories*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10020): as r-category (r-category: dualizing object the unit)

### Group action on a tree

Also: G-tree; Action on a tree without inversions.  
A group G acts on a tree T by graph automorphisms; the action is without inversions if no element exchanges the endpoints of an edge, which can always be arranged by barycentric subdivision. Vertex and edge stabilizers G_v, G_e are the elements fixing v or e; this is the setting of Bass–Serre theory.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FreeGroupsAndLimitGroups §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups) (same).  
Needed by 1 paper (not checked):

- [Andrei Jaikin-Zapirain, Marco Linton, *On the coherence of one-relator groups and their group algebras*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.4): as Group action on a tree (actions with prescribed vertex stabilizers, no freeness condition)

### Group object in spaces

Also: ∞-group; Grouplike E₁-space; Grouplike A∞-space; Loop space; Higher group.  
A group object in the ∞-category of spaces is a simplicial space G_• with G_0 contractible satisfying the Segal condition G_n≃G_1^{×n} and whose induced monoid structure on G=G_1 is grouplike (π₀G is a group); equivalently a grouplike E₁(A∞)-monoid in spaces. Looping and the classifying space give inverse equivalences between group objects in spaces and pointed connected spaces, G≃ΩBG; topological and simplicial groups give examples.

Built on: Infinity-category of spaces; Homotopy limit.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Shay Ben-Moshe, Shachar Carmeli, Tomer Schlank, Lior Yanovski, *Descent and cyclotomic redshift for chromatically localized algebraic 𝐾-theory*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1052): as Group object in spaces (general; groups G acting through their deloopings BG)

### Groupoid homology

Also: Crainic–Moerdijk homology; Matui homology H_*(G, C); Homology of an ample groupoid.  
For an ample groupoid G and an abelian group C, H_*(G,C) is the homology of the chain complex with B_ν = 𝒞(G^(ν), C) and differential ∂_ν = Σ_{μ=0}^{ν} (−1)^μ (d_μ)_* (pushforward along the face maps of the nerve); H_*(G) means C = Z. It agrees with Crainic–Moerdijk homology of étale groupoids with constant coefficients and, for a transformation groupoid Γ ⋉ X, with group homology H_*(Γ, C_c(X,C)).

Built on: Ample groupoid; Nerve of a topological groupoid; Compactly supported locally constant functions on a locally Hausdorff space; Pushforward of compactly supported functions along a local homeomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: dynamical systems: symbolic dynamics and Markov partitions, ample groupoids, rotation theory of surface homeomorphisms, caustics and billiards, secular theory of the N-body problem, and escaping sets of entire functions.  
Needed by 1 paper (not checked):

- [Xin Li, *Ample Groupoids, Topological Full groups, Algebraic K-theory Spectra and Infinite Loop Spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.31): as Groupoid homology (ample groupoids with locally compact Hausdorff unit space, G possibly non-Hausdorff)

### Groupoid of unimodular forms

Also: Moduli space of unimodular forms; Unimod^λ(R); Form groupoid; Category of nondegenerate forms.  
For a ring R with a form parameter λ (ε-symmetric or ε-quadratic forms, ε=±1, or more generally forms valued in a module with involution), the groupoid of unimodular forms has as objects finitely generated projective R-modules with a unimodular form of type λ and as morphisms the isometries. Its nerve is an E∞-monoid in spaces under orthogonal sum, whose group completion is the classical Grothendieck–Witt space.

Built on: Symmetric form; Quadratic form with duality; Orthogonal sum; E-infinity algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §6.8a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (wider); [GeometryOfNumbersAndQuadraticArithmetic §6.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (wider).  
Needed by 1 paper (not checked):

- [Fabian Hebestreit, Wolfgang Steimle, Yonatan Harpaz, *Stable moduli spaces of Hermitian forms*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10032): as Moduli space of unimodular forms (the four types λ=±symmetric, ±quadratic over a ring, nerve with its E∞ structure from orthogonal sum)

### Gröbner basis of an operadic ideal

Also: Operadic Gröbner basis; Gröbner basis for shuffle operads; Quadratic Gröbner basis.  
For an ideal I of a free shuffle operad with an admissible ordering of tree monomials, B ⊆ I is a Gröbner basis if the leading monomial of every nonzero element of I is divisible by the leading monomial of some element of B. It is quadratic if B consists of elements of weight two (Feynman degree one); an operad with a quadratic Gröbner basis is Koszul.

Built on: Tree monomial; Admissible ordering of tree monomials; Ideal of an operad.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 1 paper (not checked):

- [Basile Coron, *MATROIDS, FEYNMAN CATEGORIES, AND KOSZUL DUALITY*, Duke Mathematical Journal 174 (2025), no. 11](https://doi.org/10.1215/00127094-2024-0077): as Operadic Gröbner basis (ideals of free shuffle LBS-operads; quadratic means Feynman degree one)

### Haar measure with coefficients

Also: Integral Haar normalization; Rational Haar measure.  
Fix a compact open subgroup K₀ of a locally profinite group G; the rational Haar normalization μ(K₀)=1 assigns a compact open K volume [K:K∩K₀]/[K₀:K∩K₀]. If these volumes lie in a coefficient ring R, finite compact-open decompositions define integrals of compactly supported locally constant R-valued functions; for pro-p K₀ they lie in Z[1/p].

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (same).  
Needed by 1 paper (not checked):

- [Xuhua He, *Cocenters of p-adic groups, I: Newton decomposition*, Forum of Mathematics, Pi (2018)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/01F1E9B6DCF4D2EE542DC17AC8197077): as Integral Haar normalization (Z[1/p]-valued left Haar measure with pro-p Iwahori volume one)

### Half twist

Also: Garside half twist; Garside element; Δ_n; Positive half twist.  
The half twist Δ_n ∈ B_n is the positive braid lifting the longest element w_0 of S_n under the canonical section from permutations to positive braids, e.g. Δ_n = (σ_1σ_2⋯σ_{n−1})(σ_1⋯σ_{n−2})⋯(σ_1σ_2)σ_1. It does not depend on the reduced word for w_0, and conjugation by Δ_n sends σ_i to σ_{n−i}.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same).  
Needed by 1 paper (not checked):

- [Ben Elias, Matthew Hogancamp, *Categorical diagonalization of full twists*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0078): as Half twist (general)

### Half-sum of positive roots

Also: Weyl vector; ρ; ρ_P; ρ(u); Half-sum of the roots in g/p.  
For a root system with positive system Φ⁺, the Weyl vector is ρ=½Σ_{α∈Φ⁺}α; it satisfies ⟨ρ,α∨⟩=1 for every simple root α. For a parabolic subalgebra p=l⊕u containing the chosen Borel, ρ_P=ρ(u) is the half-sum of the roots of h in u, equivalently of the positive roots not in l, so ρ_P=ρ−ρ_L with ρ_L the Weyl vector of the Levi.

Built on: Positive root system; Root datum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [AdelicAlgebraicGroups §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (wider); [QuantumGroupsAtRootsOfUnity §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumGroupsAtRootsOfUnity) (narrower); [AutomorphicBundles §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicBundles) (narrower).  
Status of the work: defined in AdelicAlgebraicGroups §3.1.  
Needed by 1 paper (not checked):

- [Dougal Davis, Lucas Mason-Brown, *The fundamental parallelepiped conjecture for real reductive groups*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2025-0088): as Half-sum of the roots in g/p (ρ_P=ρ−ρ_L, half-sum of the roots of h in g/p)

### Harish–Chandra series

For a finite reductive group G^F, an F-stable parabolic P=L⋉U and a cuspidal irreducible character λ of L^F, the Harish–Chandra series of (L,λ) consists of the constituents of Ind_{P^F}^{G^F}(infl λ). Cuspidal means not occurring in Harish–Chandra induction from a proper rational Levi.

Built on: Finite reductive group; Levi subgroup; Parabolic subgroup of a reductive algebraic group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FiniteReductiveGroups §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/FiniteReductiveGroups) (same); [FiniteReductiveGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/FiniteReductiveGroups) (same).  
Needed by 1 paper (not checked):

- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Harish–Chandra series (general)

### Harmonic metric on a flat principal bundle

Also: Harmonic metric and flat monodromy.  
For a flat principal real reductive G-bundle on a Riemannian manifold, a metric is a reduction to a maximal compact K, or equivalently an equivariant map M̃→G/K. It is harmonic if this map is harmonic; with the Cartan splitting D=A+Ψ this can be written d_A*Ψ=0, and parallel transport of D gives its monodromy up to conjugation.

Built on: Cartan involution; Maximal compact subgroup; Principal connection; Riemannian symmetric space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anosov representations, convex cocompact actions and properly convex projective domains.  
Needed by 1 paper (not checked):

- [Steven Bradlow, Brian Collier, Oscar García-Prada, Peter B. Gothen, André Oliveira, *A general Cayley correspondence and higher rank Teichmüller spaces*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.1): as Harmonic metric and flat monodromy (harmonic reductions associated to polystable surface Higgs bundles)

### Harrison homology

Also: Harr_*; Harrison complex; Commutative algebra homology.  
For a commutative (or graded-commutative, with Koszul signs) algebra Λ over a commutative ring, the Harrison complex is the quotient of the reduced Hochschild chain complex by the subcomplex spanned by nontrivial shuffle products, i.e. the indecomposables of the bar construction under the shuffle product. Harrison homology Harr_*(Λ) is its homology and inherits any internal grading. Over Q it is a direct summand of Hochschild homology (the weight-one Hodge piece) and agrees with André–Quillen homology up to a shift by one.

Built on: Derived Hochschild homology; Cotangent complex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HochschildHomologyAndHKR, after §2.1.  
Needed by 1 paper (not checked):

- [Søren Galatius, Alexander Kupers, Oscar Randal-Williams, *E∞-cells and general linear groups of infinite fields*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0005): as Harrison homology (graded-commutative Q-algebras with internal grading; Harr_3(Λ)_n)

### Hecke–Maass cusp form

Also: Hecke–Maass form; Maass cusp form.  
A Hecke–Maass cusp form is a smooth square-integrable cuspidal automorphic function on a rank-one arithmetic locally symmetric space that is simultaneously an eigenfunction of the Laplace operator and the commuting Hecke operators. One often requires spherical archimedean type and fixes L² norm one; on compact quotients the constant representation is excluded when a mean-zero spectrum is intended.

Built on: Hecke operator; Locally symmetric orbifold.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MaassForms §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MaassForms) (narrower); [MaassForms §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MaassForms) (narrower); [MaassForms §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MaassForms) (narrower).  
Status of the work: planned for MaassForms, after §7.4.  
Needed by 1 paper (not checked):

- [Paul D. Nelson, *Quantum variance on quaternion algebras, III*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.3): as Hecke–Maass form (unit L² norm, K₁-fixed, mean zero, Laplace eigenvalue >1/4)

### Height of an ordinary irreducible character

Also: Character height; p-height; height of an ordinary irreducible character.  
If χ belongs to a p-block b of a finite group G with defect group D, its height is h(χ)=v_p(χ(1))−v_p(|G|)+v_p(|D|). Equivalently χ(1)_p=|G:D|_p p^{h(χ)}, using p-parts of positive integers.

Built on: Defect group of a block; Ordinary irreducible character belonging to a block.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularCharactersAndBlocksPartII §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCharactersAndBlocksPartII) (same).  
Needed by 1 paper (not checked):

- [Gunter Malle, Gabriel Navarro, A. A. Schaeffer Fry, Pham Huu Tiep, *Brauer’s Height Zero Conjecture*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.4): as Character height (general)

### Height-zero character

Also: Irr₀(b).  
An ordinary irreducible character χ in a p-block b with defect group D is of height zero when χ(1)_p=|G:D|_p. Thus Irr₀(b) is the subset of Irr(b) on which the character height vanishes.

Built on: Defect group of a block; Height of an ordinary irreducible character; Ordinary irreducible character belonging to a block.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularCharactersAndBlocksPartII §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCharactersAndBlocksPartII) (same).  
Needed by 1 paper (not checked):

- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Height-zero character (general)

### Hermitian K-theory motivic spectrum

Also: KQ; Motivic KO; BO; Motivic hermitian K-theory spectrum.  
For a regular Noetherian separated base S of finite Krull dimension with 2 invertible, KQ ∈ SH(S) is the motivic (commutative ring) spectrum representing hermitian K-theory. For X ∈ Sm_S, the groups [Σ^{s,w}Σ^∞X_+, KQ] are the higher Grothendieck–Witt groups of X with duality shifted by w, in a degree determined by s and w. It is (8,4)-periodic, and its forgetful and hyperbolic maps relate it to algebraic K-theory KGL.

Built on: Stable motivic homotopy category; Grothendieck–Witt spectrum of a Poincaré infinity-category; Motivic ring spectrum; Smooth scheme over a base.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Oliver Röndigs, Markus Spitzweck, Paul Arne Østvær, *The second stable homotopy groups of motivic spheres*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0023): as Hermitian K-theory motivic spectrum (over a field of characteristic ≠ 2; unit map 1 → KQ)

### Hermitian Q-construction

Also: Hermitian Q-construction Q_n(C,Q); Q_•(C,Q).  
For a hermitian (Poincaré) ∞-category (C,Q) and n≥0, Q_n(C) is the stable ∞-category of diagrams F:TwAr([n])→C in which every square coming from i≤j≤k≤l is bicartesian, with the hermitian structure Q_n(F)=lim_{TwAr([n])^op}Q∘F. As n varies this gives a simplicial Poincaré ∞-category whose underlying categories Q_n(C) are the ∞-categories of n-fold composable spans, as in Quillen's Q-construction.

Built on: Quadratic functor; Twisted arrow category; Homotopy limit; Homotopy cartesian square; Stable infinity-category.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometryOfNumbersAndQuadraticArithmetic §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Status of the work: planned for HermitianKTheoryOfPoincareCategories, after §0.2.  
Needed by 1 paper (not checked):

- [Fabian Hebestreit, Wolfgang Steimle, Yonatan Harpaz, *Stable moduli spaces of Hermitian forms*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10032): as Hermitian Q-construction (Poincaré ∞-categories, and its iterates Q^{(i)} used to deloop GW)

### Hermitian transfer

Also: Scharlau transfer.  
For a finite extension E/F of fields of characteristic different from two with compatible involutions and a nonzero F-linear functional λ:E→F commuting with them, the transfer of an E-valued ε-hermitian form h is the F-valued form λ∘h on the same vector space regarded over F. This operation preserves nondegeneracy and hyperbolic classes and defines λ_*:W_ε(E)→W_ε(F). The functional is part of the data: for E=F[β] one may use the constant-coefficient functional in the basis 1,β,…,β^{d−1}, when it is involution-compatible, without assuming separability.

Built on: Symmetric form; Witt group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GeometryOfNumbersAndQuadraticArithmetic §2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Status of the work: planned for GeometryOfNumbersAndQuadraticArithmetic, after §2.9.  
Needed by 1 paper (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Hermitian transfer (involution-compatible transfer, including inseparable extensions and the coefficient functional λ_β)

### Hernandez–Jimbo category O

Also: Category O for a Borel subalgebra of a quantum loop algebra; Category O for A^≥; Hernandez–Jimbo category O.  
For the Borel subalgebra A^≥ of a quantum loop (or quantum toroidal) algebra, category O consists of the A^≥-modules V that are direct sums of finite-dimensional weight spaces V_ω = {v : κ_i v = q^{(ω,ς_i)} v ∀i}, with ω ranging over a finite union of cones ω_s − N^I in C^I (for quantum toroidal gl_1: a C-grading with finite-dimensional pieces supported in finitely many translates of −N, compatible with the horizontal degree). Its simple objects are the simple modules L(ψ) of highest ℓ-weight ψ with ψ rational (Hernandez–Jimbo).

Built on: Borel subalgebra of a quantum loop algebra; ℓ-weight.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quantum affine and quantum loop algebras: finite-dimensional modules, R-matrix invariants, shuffle algebras and category O.  
Needed by 1 paper (not checked):

- [Andrei Neguț, *Category O for quantum loop algebras*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0062): as Category O (Borel subalgebra A^≥ of a quantum loop algebra of arbitrary symmetrizable type; U_q(b̂+) in finite type); Category O for quantum toroidal gl_1 (quantum toroidal gl_1, together with its highest ℓ-weights (ψ(z),m), modules L(ψ) and q-characters)

### Hernandez–Leclerc category

Also: Skeleton category C_g^0; C_g^-; C_g^{<t}; C_g^N; σ(g), σ_0(g).  
Let σ(g)=(I_0×k^×)/∼ index the fundamental modules V(ϖ_i)_x up to isomorphism, viewed as a graph with an edge between two vertices when the corresponding fundamental modules do not commute, and let σ_0(g) be a chosen connected component. The Hernandez–Leclerc category C_g^0 is the smallest full subcategory of C_g containing the V(ϖ_i)_a, (i,a)∈σ_0(g), and stable under subquotients, extensions and tensor products; with a parametrization V(i,p), (i,p)∈Î_g, of these modules, C_g^−, C_g^{<t} and C_g^N are generated in the same way by the V(i,p) with p≤0, p<t, and −2N+1≤p≤0 respectively.

Built on: Fundamental module of a quantum affine algebra; Real simple object; Category of finite-dimensional integrable modules over a quantum affine algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quantum affine and quantum loop algebras: finite-dimensional modules, R-matrix invariants, shuffle algebras and category O.  
Needed by 1 paper (not checked):

- [Masaki Kashiwara, Myungho Kim, Se-jin Oh, Euiyong Park, *Monoidal categorification and quantum affine algebras II*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01249-1): as Hernandez-Leclerc category (C_g^0, C_g^-, C_g^{<t}, C_g^N for all affine types)

### Higher cyclotomic extension

Also: Height-n cyclotomic extension; Chromatic cyclotomic extension; R[ω_{p^r}^{(n)}].  
Fix a prime p, a height n≥0 and r≥1, and let R be an algebra in a p-local ∞-semiadditive presentably symmetric monoidal stable ∞-category in which |B^nC_p| is invertible (e.g. T(n)- or K(n)-local spectra). R[ω^{(n)}_{p^r}] is the direct factor of the higher group algebra R[B^nC_{p^r}] complementary to R[B^nC_{p^{r−1}}]; equivalently R[ω^{(n)}_p] is the complement of the augmentation factor R split off by the normalized integral idempotent over B^nC_p, and R[ω^{(n)}_{p^r}]=R[B^nC_{p^r}]⊗_{R[B^nC_p]}R[ω^{(n)}_p]. It carries a (ℤ/p^r)^×-action from automorphisms of C_{p^r}, and R[ω^{(n)}_{p^∞}]=colim_r R[ω^{(n)}_{p^r}] carries a ℤ_p^×-action; for n=0 it is the classical cyclotomic extension R⊗ℚ(ζ_{p^r}).

Built on: Monoid ring spectrum; Eilenberg–Mac Lane space; Higher semiadditive integral; Higher semiadditive infinity-category; Bousfield localization; Telescope spectrum.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ChromaticHomotopyTheory, after §4.2.  
Needed by 1 paper (not checked):

- [Shay Ben-Moshe, Shachar Carmeli, Tomer Schlank, Lior Yanovski, *Descent and cyclotomic redshift for chromatically localized algebraic 𝐾-theory*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1052): as Higher cyclotomic extension (T(n)-local ring spectra R, finite levels p^r and the p^∞ colimit with ℤ_p^×-action)

### Higher root of unity

Also: Primitive higher root of unity; Height-n p^r-th root of unity.  
For an E∞-ring R and integers n≥0, r≥1, a height-n p^r-th root of unity in R is a map of connective spectra Σ^nH(Z/p^r)→gl_1R, equivalently an E∞-map S[Σ^nH(Z/p^r)]→R from the spectral group algebra; for n=0 this is a p^r-th root of unity in π_0R. It is primitive if the base change of R along the map induced by the reduction Σ^nH(Z/p^r)→Σ^nH(Z/p^{r−1}) is the zero algebra.

Built on: Spectrum of units; Eilenberg–Mac Lane spectrum; Monoid ring spectrum; E-n ring spectrum.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeneralizedCohomology, after §G2.11.  
Needed by 1 paper (not checked):

- [Tobias Barthel, Shachar Carmeli, Tomer M. Schlank, Lior Yanovski, *The Chromatic Fourier Transform*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.5): as Higher root of unity (height-n primitive p^r-th roots over a base E∞-ring)

### Higher semiadditive integral

Also: Ambidextrous integration; Higher semiadditive cardinality; |A|; ∫_A.  
Let A be a space that is ambidextrous in an ∞-category C, so that for q:A→pt the norm Nm_q:q_!→q_* is invertible. The integral of a map f:q^*X→q^*Y of constant A-diagrams is ∫_A f: X→q_*q^*X ≃(Nm_q^{−1}) q_!q^*X →(q_!f) q_!q^*Y→Y (unit, inverse norm, q_!f, counit). The cardinality |A|=∫_A id is a natural endomorphism of the identity (an element of π₀End(1) when C is symmetric monoidal); when |A| is invertible, |A|^{−1}∫_A yields idempotents such as the augmentation idempotent of the group algebra 1[A].

Built on: Higher semiadditive infinity-category; π-finite space; Homotopy limit; Homotopy colimit.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ChromaticHomotopyTheory §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ChromaticHomotopyTheory) (wider).  
Needed by 1 paper (not checked):

- [Shay Ben-Moshe, Shachar Carmeli, Tomer Schlank, Lior Yanovski, *Descent and cyclotomic redshift for chromatically localized algebraic 𝐾-theory*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1052): as Higher semiadditive integral (normalized integral over B^nC_p in T(n)-local spectra, giving the augmentation idempotent of R[B^nC_p])

### Highest-weight category

Also: Highest weight category; Quasi-hereditary category.  
A highest-weight category over a field k is a k-linear abelian category with finite-dimensional Hom spaces and objects of finite length (or, in Cline–Parshall–Scott's version, a locally finite category) whose simple objects L_λ are indexed by a poset Λ with finite lower sets, such that for each finite lower set the Serre subcategory it defines has projective covers P_λ and standard objects Δ_λ (projective covers of L_λ among objects with composition factors labelled ≤λ). The kernel of P_λ→Δ_λ must have a filtration with subquotients Δ_μ, μ>λ, End(Δ_λ) is a division ring, and the other composition factors of Δ_λ have labels <λ; dually for costandard objects ∇_λ and injective hulls.

Built on: Projective cover; Injective hull.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [StratifiedAlgebras §S2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/StratifiedAlgebras) (narrower).  
Status of the work: planned for SemiInfiniteHighestWeightCategories, after §2.1.  
Needed by 1 paper (not checked):

- [Pramod N. Achar, William Hardesty, *Silting complexes of coherent sheaves and the Humphreys conjecture*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0060): as Highest-weight category (finite-length version; labels may be irreducible representations of component groups)

### Hilbert–Samuel multiplicity

Also: Samuel multiplicity; Multiplicity.  
For a finite module M over a Noetherian local ring (R,m) and an m-primary ideal I, the Hilbert–Samuel multiplicity e_I(M) is d! times the leading coefficient of the eventual polynomial length_R(M/I^{n+1}M), where d=dim Supp(M). Set e_I(0)=0; the unqualified e_R(M) means I=m and e(R)=e_m(R).

Built on: Krull dimension.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicLocalLanglandsForGL2Qp §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (wider); [DeformationAndDerivedPatchingAlgebra §3.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra) (same); [DeformationAndDerivedPatchingAlgebra §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra) (same).  
Needed by 1 paper (not checked):

- [Srikanth B. Iyengar, Chandrashekhar B. Khare, Jeffrey Manning, *Congruence modules and the Wiles-Lenstra-Diamond numerical criterion in higher codimensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/238-3): as Hilbert–Samuel multiplicity (maximal-ideal multiplicities of finite modules)

### HKR filtration

Also: Hochschild–Kostant–Rosenberg filtration; Fil^*_HKR; Beilinson filtration on HC⁻ and HP; Antieau filtration.  
For a map of commutative rings R → A, the HKR filtration on HH(A/R) is the functorial complete, exhaustive, multiplicative, T-equivariant filtration with gr^n ≃ LΛ^n L_{A/R}[n], obtained by left Kan extension of the Postnikov filtration from polynomial R-algebras. Antieau's (Beilinson-type) filtrations on HC⁻(A/R) and HP(A/R) have gr^n ≃ \hat{LΩ}^{≥n}_{A/R}[2n] and \hat{LΩ}_{A/R}[2n] (Hodge-completed derived de Rham complex).

Built on: Derived Hochschild homology; Cotangent complex; Derived de Rham cohomology; Negative cyclic homology; Filtered object in a stable infinity-category.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [RefinedTraceMethods §1.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower); [RefinedTraceMethods §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower).  
Status of the work: planned for RefinedTraceMethods, after §1.10.  
Needed by 1 paper (not checked):

- [Baptiste Morin, *Topological Hochschild homology and zeta values*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0067): as HKR filtration (R = Z, with Antieau's filtrations on HC⁻ and HP)

### Hochschild–Kostant–Rosenberg antisymmetrization map

Also: Hochschild–Kostant–Rosenberg map; HKR antisymmetrization.  
For a commutative k-algebra A and n! invertible in k, the degree-n HKR cochain map sends D₁∧⋯∧D_n∈∧ⁿ_A Der_k(A) to (a₁,…,a_n)↦(1/n!)Σ_{σ∈S_n}sgn(σ)∏_i D_{σ(i)}(a_i). Omitting 1/n! defines the unnormalized alternating map over any k; the normalized map lands in Hochschild cocycles.

Built on: Hochschild cochain complex.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HochschildHomologyAndHKR §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HochschildHomologyAndHKR) (same); [HochschildHomologyAndHKR §8.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HochschildHomologyAndHKR) (narrower).  
Needed by 1 paper (not checked):

- [Alice Rizzardo, Michel Van den Bergh, *A k-linear triangulated category without a model*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.3): as Hochschild–Kostant–Rosenberg map (top-degree polynomial polyvectors, characteristic 0 or greater than n)

### Hodge filtration

Also: Derived Hodge filtration.  
The decreasing Hodge filtration on an ordinary de Rham complex has F^iΩ^•=Ω^{≥i}, the subcomplex of forms of degree at least i. On derived de Rham cohomology use derived polynomial extension of these filtered complexes, and on cohomology take the images of the maps from filtered hypercohomology.

Built on: Algebraic de Rham cohomology; Derived de Rham cohomology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DerivedDeRhamCohomology §2.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (same); [DerivedDeRhamCohomology §2.26](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (same); [DerivedDeRhamCohomology §2.25](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Hodge filtration (p-completed derived filtration without Hodge completion)

### Holomorphic principal bundle

A holomorphic principal H-bundle over a complex manifold X is a holomorphic H-space E→X locally H-equivariantly biholomorphic to U×H over X. Equivalently it is given by holomorphic H-valued transition functions satisfying the cocycle condition; morphisms are holomorphic H-equivariant maps over X.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ComplexKahlerGeometry §8.2 Nilpotent central reduction (K8.NilpotentCentralReduction)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry).  
Status of the work: planned for ComplexKahlerGeometry, after §4.1.  
Needed by 1 paper (not checked):

- [Steven Bradlow, Brian Collier, Oscar García-Prada, Peter B. Gothen, André Oliveira, *A general Cayley correspondence and higher rank Teichmüller spaces*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.1): as Holomorphic principal bundle (complex reductive H over a compact Riemann surface)

### Homogeneous action on a parabolic quotient

Also: Standard projective action; Standard boundary action; Homogeneous projective action.  
For a Lie group G, parabolic subgroup Q and subgroup Γ≤G, the homogeneous projective action is the right action of Γ on Q\G given by (Qg)·γ=Qgγ. The quotient has its smooth homogeneous-space structure and its smooth measure class; Q=G yields the one-point action.

Built on: Homogeneous space; Parabolic subgroup of a real semisimple Lie group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SpecialFunctionsGroupModels §2.1 The principal series of `SU(1,1)` on the circle](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsGroupModels) (narrower).  
Status of the work: planned for RealSemisimpleLieGroups, after §4.4.  
Needed by 1 paper (not checked):

- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Standard projective action (lattice action on a real parabolic quotient)

### Homogeneous functor

Also: n-homogeneous functor; d-homogeneous functor; Homogeneous layer D_nF.  
A functor F (between ∞-categories as for n-excisive approximation) is n-homogeneous if it is n-excisive and P_{n−1}F is final (zero for a stable target). For any F the n-th layer of its Taylor tower, D_nF=fib(P_nF→P_{n−1}F), is n-homogeneous.

Built on: n-excisive approximation; Homotopy fiber.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic topology: Goodwillie and orthogonal functor calculus, equivariant stable and global homotopy theory, GKM graphs and equivariant elliptic cohomology, and smoothing theory and pseudo-isotopy.  
Needed by 1 paper (not checked):

- [Gregory Arone, Tobias Barthel, Drew Heard, Beren Sanders, *The spectrum of excisive functors*, Inventiones mathematicae 241 (2025), no. 2](https://doi.org/10.1007/s00222-025-01338-9): as Homogeneous functor (reduced d-homogeneous functors and layers D_dF of functors from finite spectra)

### Homological filling function

Also: Filling volume function; Filling volume function of a group.  
For a metric space with Lipschitz chains and mass, its d-dimensional homological filling function is FV_X^d(V)=sup{FV_X^d(α):α a Lipschitz (d−1)-cycle, mass(α)≤V}. For a group with an appropriate sufficiently connected cocompact geometric model, the group filling function is the coarse-equivalence class of this function on that model.

Built on: Coarse equivalence of filling functions; Filling volume of a cycle; Mass of a Lipschitz chain; Singular Lipschitz chain.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GeometricCurrents §G3a. Lipschitz chains in metric spaces, mass and filling volume](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (narrower).  
Status of the work: planned for CoarseGeometryOfGroupsDictionary.  
Needed by 1 paper (not checked):

- [Enrico Leuzinger and Robert Young, *Filling functions of arithmetic groups*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.2): as Filling volume function (Lipschitz-chain filling for d≥2); Filling volume function of a group (group invariant using a contractible manifold or bounded-geometry model)

### Homological functor

Also: Cohomological functor; B-homological functor.  
An additive functor H from a triangulated category T to an abelian category is homological if it takes every distinguished triangle X → Y → Z → ΣX to an exact sequence H(X) → H(Y) → H(Z), hence (using shifts) to a long exact sequence; a cohomological functor is a contravariant functor with the dual property. For a full subcategory B closed under Σ^{±1}, a B-homological functor need only satisfy this for triangles with all vertices in B.

Built on: Module over a linear category.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [NoncommutativeFlatness §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeFlatness); [StableHomotopyKTheory §5.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory); [EtaleDualityAndPerverseSheaves §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves).  
Status of the work: planned for the new roadmap TriangulatedGenerationAndDecompositionsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Amnon Neeman, *Triangulated categories with a single compact generator, and two Brown representability theorems*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01401-5): as Homological functor (R-linear B-homological and B-cohomological functors to R-Mod on a shift-closed subcategory B (e.g. T^c, T^b_c))

### Homologically coherent group

Also: Homological coherence.  
A group is homologically coherent (over a ring k, by default Z) if every finitely generated subgroup is of type FP₂(k).

Built on: Coherent group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FinitenessAndDualityOfGroups, after §1.4.  
Needed by 1 paper (not checked):

- [Andrei Jaikin-Zapirain, Marco Linton, *On the coherence of one-relator groups and their group algebras*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.4): as Homologically coherent group (over Z)

### Homotopy category of injective modules

Also: K(Inj R); K Inj(kG); Stable derived category (Krause).  
For a ring R, K(Inj R) is the homotopy category of unbounded complexes of injective R-modules, a triangulated category with coproducts. For R noetherian it is compactly generated with compact part equivalent to D^b(mod R); for a finite group and R=kG with ⊗_k it is a rigidly-compactly generated tt-category with compact part D^b(kG).

Built on: Derived category of an abelian category; Compact object; Rigidly-compactly generated tensor-triangulated category.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DerivedInfinityCategories, after §6.3.  
Needed by 1 paper (not checked):

- [Paul Balmer, Martin Gallauer, *The geometry of permutation modules*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01350-z): as Homotopy category of injectives (R=kG for a finite group, with the localization functor from the derived permutation category)

### Homotopy complete algebra over an operad

Also: Homotopy complete algebra.  
A dg algebra A over an operad P is homotopy complete if the completion map QA→(QA)^∧ is a quasi-isomorphism for a (equivalently any) cofibrant replacement QA. Then A and its homotopy completion have the same quasi-isomorphism type.

Built on: Homotopy completion of an algebra over an operad; Cofibrant replacement.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 1 paper (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Homotopy complete algebra (dg Lie algebras and other binary operadic algebras in characteristic zero)

### Homotopy completion of an algebra over an operad

Also: Homotopy completion.  
For a dg algebra A over an operad P, its homotopy completion is A^{h∧}=(QA)^∧, the operadic completion of a cofibrant replacement QA. Completion preserves quasi-isomorphisms between cofibrant algebras, so A^{h∧} is well defined up to quasi-isomorphism; for dg Lie algebras the completion is along the lower central series.

Built on: Cofibrant replacement; Completion of an algebra over an operad; Quasi-isomorphism of differential graded algebras.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 1 paper (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Homotopy completion (dg Lie algebras and binary Koszul operads over a characteristic-zero field)

### Homotopy t-structure

Also: Homotopy t-structure on SH(k); Connective motivic spectrum; SH(k)_{≥0}; Morel's t-structure.  
On SH(S), the homotopy t-structure has connective part SH(S)_{≥0} generated under colimits and extensions by the Σ^{s,w}Σ^∞X_+ with X ∈ Sm_S and s − w ≥ 0. Over a field (Morel), E is connective iff its homotopy sheaves π_{s,w}(E) vanish for s < w, and the heart is the category of homotopy modules. The truncation E_{≥0} → E is the connective cover.

Built on: t-structure; Stable motivic homotopy category; Motivic stable homotopy group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Oliver Röndigs, Markus Spitzweck, Paul Arne Østvær, *The second stable homotopy groups of motivic spheres*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0023): as Homotopy t-structure on the stable motivic homotopy category (over a field F; connective covers E_{≥0})

### Honda formal group law

Also: Honda formal group; Height-n Honda formal group law.  
For a prime p and n≥1, the Honda formal group law of height n is the p-typical one-dimensional formal group law over F_p with [p](x)=x^{p^n}; it is obtained from the universal p-typical (BP) formal group law by v_n↦1 and v_i↦0 for i≠n. It has height exactly n, every formal group law of height n over the algebraic closure of F_p is isomorphic to it, and its endomorphism ring over F_{p^n} is the maximal order in the central division algebra of invariant 1/n over Q_p.

Built on: p-typical formal group law; Brown–Peterson coefficient ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BordismFormalGroups §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (same).  
Needed by 1 paper (not checked):

- [Hood Chatham, Jeremy Hahn, Allen Yuan, *Wilson spaces, snaith constructions, and elliptic orientations*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01239-3): as Honda formal group law (over F_p)

### Hopf invariant one element h_j

Also: h_j; Hopf class; Kervaire class h_j^2.  
For j≥0, h_j∈Ext_A^{1,2^j}(F_2,F_2) is the class represented in the cobar complex of the mod 2 dual Steenrod algebra by the primitive element [ξ_1^{2^j}] (dually, by the indecomposable Sq^{2^j} of the Steenrod algebra); these classes form a basis of Ext^1. The products h_j^2 (Kervaire classes) and h_j^3 are Yoneda powers, and h_{j+1}=Sq^0(h_j).

Built on: Dual Steenrod algebra; Ext group; Cobar complex; Yoneda algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BordismFormalGroups, after §2.2.  
Needed by 1 paper (not checked):

- [Robert Burklund, Zhouli Xu, *The Adams differentials on the classes \(h_{j}^{3}\)*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01298-6): as Hopf class h_j (with h_j^2, h_j^3)

### Hopf pairing

Also: Bialgebra pairing; Drinfeld pairing; Skew-Hopf pairing.  
A Hopf pairing between Hopf algebras A and B over k is a bilinear form ⟨·,·⟩: A ⊗ B → k with ⟨a, b_1b_2⟩ = ⟨Δ(a), b_1 ⊗ b_2⟩, ⟨a_1a_2, b⟩ = ⟨a_1 ⊗ a_2, Δ^op(b)⟩ (skew convention; the non-skew one uses Δ(b)), ⟨a,1⟩ = ε(a), ⟨1,b⟩ = ε(b), and compatibility with the antipodes. A pairing yields the Drinfeld double A ⊗ B with cross relations given by the pairing; quotienting by the radicals of a degenerate pairing is how quantum groups are obtained from their Borel halves.

Built on: Topological Hopf algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [QuantumEnvelopingAlgebras §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumEnvelopingAlgebras) (narrower); [QuantumEnvelopingAlgebras §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumEnvelopingAlgebras) (narrower); [CountingBundlesAndHallAlgebrasOfCurves §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Status of the work: planned for a new roadmap: quantum algebra and tensor categories: quantization of Lie bialgebras, monoidal bicategories and fusion 2-categories, Grothendieck–Verdier categories and modular functors.  
Needed by 1 paper (not checked):

- [Andrei Neguț, *Category O for quantum loop algebras*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0062): as Hopf pairing (skew pairing between the halves of (topological) quantum loop and toroidal algebras, compatible with antipodes)

### Hughes-free division ring

Also: Hughes-free embedding; D_{K[G]}.  
For a locally indicable group G and a field K, an embedding φ:K[G]→D into a division ring D that is the division closure of φ(K[G]) is Hughes-free if for every N◁H≤G with H/N≅Z the multiplication map D_N⊗_{K[N]}K[H]→D is injective, where D_N is the division closure of φ(K[N]). By Hughes' theorem such an embedding is unique up to K[G]-isomorphism.

Built on: Division closure; Locally indicable group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: group theory: virtual and residual properties, polycyclic groups and the Tits alternative, separability and profinite rigidity, orderable groups and Hughes-free division rings.  
Needed by 1 paper (not checked):

- [Andrei Jaikin-Zapirain, Marco Linton, *On the coherence of one-relator groups and their group algebras*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.4): as Hughes-free division ring (all pairs N◁H≤G, without finite generation of H)

### Hurwitz action

Also: Braiding action on monodromy tuples.  
The Hurwitz action of the braid group B_n on G^n is determined by σ_i:(g_i,g_{i+1})↦(g_i g_{i+1}g_i^{-1},g_i), leaving other coordinates unchanged. It preserves the ordered product and generated subgroup, and restricts to tuples in a conjugacy-invariant subset of G.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [InverseGaloisAndArithmeticFundamentalGroups §IG.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (same).  
Needed by 1 paper (not checked):

- [Jordan S. Ellenberg, Akshay Venkatesh, Craig Westerland, *Homological stability for Hurwitz spaces and the Cohen-Lenstra conjecture over function fields*, Annals of Mathematics 183 (2016), no. 3](https://annals.math.princeton.edu/2016/183-3/p01): as Hurwitz action (tuples of local monodromies in a finite group)

### Hypercompletion

Hypercompletion of a sheaf of spaces or spectra is its reflection into the full subcategory of hypercomplete sheaves. The unit F→F^h is universal among maps from F to sheaves satisfying hyperdescent, and is distinct from ordinary Čech sheafification.

Built on: Hypercomplete sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Hypercompletion (general)

### Hölder diffeomorphism

Also: C¹ Hölder diffeomorphism; C^(1+β) diffeomorphism; C^(1+Hölder) diffeomorphism.  
A C^{k,α} diffeomorphism, k≥1 and 0<α≤1, is a bijection of smooth manifolds whose map and inverse are C^k and whose order-k derivatives are locally α-Hölder in smooth charts. The notation C^{1+α} means C^{1,α}.

Built on: Hölder regularity of a tensor field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HolderMapsBetweenManifolds §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HolderMapsBetweenManifolds) (same); [HolderMapsBetweenManifolds §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HolderMapsBetweenManifolds) (same); [HolderMapsBetweenManifolds §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HolderMapsBetweenManifolds) (same).  
Needed by 1 paper (not checked):

- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as C¹ Hölder diffeomorphism (C^{1,β} diffeomorphisms in a group action)

### Hölder regularity of a tensor field

Also: Hölder regularity C^s of a tensor field; C^{m,β} regularity.  
A tensor field is of class C^{m,α}, m≥0 and 0<α≤1, if its coordinate coefficients have m continuous derivatives whose order-m derivatives are locally α-Hölder in smooth charts. For noninteger s=m+α with 0<α<1 write C^s=C^{m,α}, while integer C^m retains its ordinary differentiability meaning.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HolderMapsBetweenManifolds §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HolderMapsBetweenManifolds) (wider); [PseudodifferentialOperators §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudodifferentialOperators) (narrower); [HolderMapsBetweenManifolds §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HolderMapsBetweenManifolds) (narrower).  
Needed by 1 paper (not checked):

- [Aaron Brown, David Fisher, Sebastian Hurtado, *Zimmer's conjecture: Subexponential growth, measure rigidity, and strong property (T)*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.1): as Hölder regularity C^s of a tensor field (an invariant metric lying in every C^s for 0<s<k−1)

### Ideal of an algebra over an operad

Also: Operadic algebra ideal; P-algebra ideal.  
For an algebra A over an operad P, an ideal is a sub-object I⊆A (a subcomplex in the dg case) such that every operation of P with at least one input in I has its value in I. The quotient A/I inherits a P-algebra structure.

Built on: Algebra over an operad.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 1 paper (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Operadic algebra ideal (dg P-algebras, for the completion tower)

### Identity component of an algebraic group

Also: G°; Algebraic identity component; Neutral component.  
For a group scheme G locally of finite type over a field k, the identity component G° is the connected component of G containing the identity section; it is an open and closed normal subgroup scheme, geometrically connected, of finite index when G is of finite type, and its formation commutes with field extension. Over a local field the group G°(k) is in general not the topological identity component of G(k).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GroupSchemesOverABase §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroupSchemesOverABase) (same); [ReductiveGroups §Layer 3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower); [GroupSchemesOverABase §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroupSchemesOverABase) (narrower).  
Needed by 1 paper (not checked):

- [Loren Spice, *Explicit asymptotic expansions in \(p\)-adic harmonic analysis II*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01410-y): as Algebraic identity component (identity component of possibly disconnected algebraic groups over a nonarchimedean local field)

### Imaginary quadratic function field

Fix a global function field K and a distinguished place ∞; a quadratic extension L/K is called imaginary when ∞ has a unique extension to L. In the ramified imaginary convention one additionally requires ramification at ∞, as for L=F_q(t)(√f) with q odd and squarefree f of odd degree.

Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [ArithmeticStatisticsPartI §0.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartI) (narrower); [ArithmeticStatisticsPartI §0.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartI) (same).  
Status of the work: defined in ArithmeticStatisticsPartI §0.11.  
Needed by 1 paper (not checked):

- [Jordan S. Ellenberg, Akshay Venkatesh, Craig Westerland, *Homological stability for Hurwitz spaces and the Cohen-Lenstra conjecture over function fields*, Annals of Mathematics 183 (2016), no. 3](https://annals.math.princeton.edu/2016/183-3/p01): as Imaginary quadratic function field (quadratic extensions of F_q(t) ramified at infinity)

### Ind-constructible category

Also: Ind-constructible A∞-category.  
An ind-constructible A∞-category over a field of characteristic zero is an A∞-category whose objects form an ind-constructible set (a countable union of constructible sets of schemes), with morphism complexes forming constructible families of finite-dimensional complexes and with constructible A∞-operations. This permits motivic integration over spaces of objects.

Built on: A-n category.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DGAInfinity, after §2.3.  
Needed by 1 paper (not checked):

- [Fabian Haiden, *3-d Calabi–Yau categories for Teichmüller theory*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0016): as Ind-constructible category (general)

### Indecomposable Soergel bimodule

Also: B_w; Self-dual indecomposable Soergel bimodule.  
For w ∈ W with a reduced expression (s_1,…,s_l), BS(s_1,…,s_l) has a unique indecomposable summand B_w, up to isomorphism, that does not occur up to shift as a summand of any shorter Bott–Samelson bimodule. It is independent of the reduced expression and self-dual under the graded duality, which fixes its grading shift. Every indecomposable Soergel bimodule is some B_w(k).

Built on: Soergel bimodule; Bott–Samelson bimodule; Graded dual bimodule.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Artin groups and Hecke categories: parabolic subgroups, Garside structures and the K(π,1) property, Soergel bimodules, Rouquier complexes and triply graded link homology.  
Needed by 1 paper (not checked):

- [Ben Elias, Matthew Hogancamp, *Categorical diagonalization of full twists*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0078): as Indecomposable Soergel bimodule (type A, S_n)

### Indecomposables of a module over an augmented algebra

Also: Module indecomposables; Minimal generators; k⊗_A M.  
For an augmented algebra K over a field k, with augmentation ideal K_+ (e.g. a connected graded algebra with K_0 = k), and a K-module N, the indecomposables of N are k⊗_K N = N/K_+N. For connected graded K and bounded-below graded N, a homogeneous basis of k⊗_K N lifts to a minimal generating set of N (graded Nakayama lemma).

Built on: Augmented algebra; Tor functor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [InverseGaloisAndArithmeticFundamentalGroupsPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroupsPartII) (narrower); [InverseGaloisAndArithmeticFundamentalGroupsPartII §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroupsPartII) (narrower); [InverseGaloisAndArithmeticFundamentalGroupsPartII §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroupsPartII) (narrower).  
Status of the work: planned for GrothendieckEulerForms, after §3.7.  
Needed by 1 paper (not checked):

- [Søren Galatius, Alexander Kupers, Oscar Randal-Williams, *E∞-cells and general linear groups of infinite fields*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0005): as Indecomposables of a graded module (connected graded Q-algebras and graded modules)

### Induced building set on an interval

Also: Induced building set; Restriction of a building set to an interval; Ind_{[a,b]}(G).  
For a building set G of a geometric lattice L and a ≤ b in L, the interval [a,b] is a geometric lattice and Ind_{[a,b]}(G) = {a∨g : g ∈ G} ∩ (a,b] is a building set of it; for a = 0̂ this is G ∩ (0̂,b]. Iterating restriction to nested intervals agrees with restricting directly.

Built on: Building set; Geometric lattice.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MatroidZetaFunctions, after §2.2.  
Needed by 1 paper (not checked):

- [Basile Coron, *MATROIDS, FEYNMAN CATEGORIES, AND KOSZUL DUALITY*, Duke Mathematical Journal 174 (2025), no. 11](https://doi.org/10.1215/00127094-2024-0077): as Induced building set (general)

### Induced module over a Lie algebra

Also: Induced Lie algebra representation; Induced representation of a Lie algebra; Vacuum module.  
For a Lie algebra g over k, a subalgebra h and an h-module V, the induced g-module is Ind_h^g V=U(g)⊗_{U(h)}V, left adjoint to restriction. For a central extension ĝ_κ of a loop algebra and a subalgebra h⊂g((t)) on which it splits, one induces from h⊕k·1 with 1 acting as the identity; with h the Lie algebra of a compact open subgroup and V trivial this gives vacuum-type modules, regarded as smooth modules.

Built on: Critical level; Compact open subgroup of a loop group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AffineLieAlgebras §A2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AffineLieAlgebras) (narrower); [AffineLieAlgebras §A6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AffineLieAlgebras) (narrower).  
Status of the work: planned for AffineLieAlgebras, after §A2.4.  
Needed by 1 paper (not checked):

- [Sam Raskin, David Yang, *Affine Beilinson-Bernstein localization at the critical level*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.2): as Induced Lie algebra representation (trivial module of a compact open subalgebra induced to ĝ_crit, in smooth modules)

### Inductive Alperin–McKay condition

Also: iAM-condition; AM-good block; strong iAM-bijection.  
In the blockwise noncentral-defect version for a quasisimple group H, block b and defect group D, put Γ=Aut(H)_{D,b} and require a proper Γ-stable subgroup N_H(D)≤M<H and a Γ-equivariant bijection Ψ:Irr₀(b)→Irr₀(B), where B is the defect-D block of M inducing b. For each χ, with Z=ker(χ)∩Z(H), require Ψ(χ) to factor through M/Z and require the quotient triples (H/Z⋊Γ_χ,H/Z,χ̄) and (M/Z⋊Γ_χ,M/Z,Ψ(χ)̄) to satisfy the block-isomorphism relation ≥_b.

Built on: Automorphism action on characters and blocks; Block isomorphism of character triples; Brauer correspondent; Height-zero character; Quasisimple group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Inductive Alperin–McKay condition (strong blockwise condition for noncentral defect)

### Inductive McKay condition

Also: iMK; McKay-good simple group; Inductive McKay condition for a prime ℓ.  
A finite group X (usually the universal covering of a nonabelian simple group) satisfies the inductive McKay condition for a prime ℓ if, for a Sylow ℓ-subgroup S and Γ = Aut(X)_S, there is a Γ-stable subgroup N with N_X(S) ≤ N ≤ X (and N ≠ X if N_X(S) ≠ X) and a Γ-equivariant bijection Ω: Irr_{ℓ′}(X) → Irr_{ℓ′}(N) such that (X⋊Γ_χ, X, χ) ≥_c (N⋊Γ_χ, N, Ω(χ)) for all χ. By the Isaacs–Malle–Navarro reduction, the condition for all simple groups implies the McKay conjecture.

Built on: Character of p′-degree; Central isomorphism of character triples; Automorphism action on characters and blocks.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Marc Cabanes, Britta Späth, *The McKay Conjecture on character degrees*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.5): as Inductive McKay condition (Späth's character-triple formulation via ≥_c, for arbitrary finite X)

### Infinite affine space

Also: A^∞; A^∞ − 0.  
A^∞ = colim_n A^n is the colimit of affine spaces along the standard coordinate inclusions, taken in presheaves or ind-schemes, and A^∞ − 0 = colim_n (A^n − 0). In A^1-homotopy theory A^∞ − 0 is contractible and its G_m-quotient P^∞ models BG_m.

Built on: Affine space over a scheme; Ind-scheme.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RationalAnalyticPrismatization §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RationalAnalyticPrismatization); [VirtualFundamentalClass §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass).  
Status of the work: planned for QuasicoherentSheavesOnPrestacks, after §2.1.  
Needed by 1 paper (not checked):

- [Toni Annala, Marc Hoyois, Ryomei Iwasa, *Algebraic cobordism and a Conner–Floyd isomorphism for algebraic K-theory*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1045): as Infinite affine space (presheaves on schemes over a base, no A^1-invariance assumed)

### Infinitesimal bimodule over an operad

Also: Infinitesimal P-bimodule; Weak bimodule over an operad.  
For an operad P, an infinitesimal P-bimodule is a symmetric sequence M with a right P-action (substituting P-operations into the inputs of M) and a left infinitesimal action inserting exactly one element of M among the inputs of a P-operation, both equivariant, unital and associative, and commuting with each other. An operad map f:P→Q makes Q an infinitesimal P-bimodule by substitution.

Built on: Operad; Symmetric sequence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 1 paper (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Infinitesimal operadic bimodule (dg operads; Q as an infinitesimal P-bimodule via f:P→Q, with a retraction s of bimodules)

### Infinity-category of idempotent-complete stable infinity-categories

Also: Cat_perf; Cat_∞^perf; Category of perfect stable categories; ∞-category of small idempotent-complete stable ∞-categories.  
Cat_perf is the ∞-category whose objects are small, stable, idempotent-complete ∞-categories and whose morphisms are exact functors. It has all small limits and colimits and the Lurie tensor product, under which exact functors C⊗D→E correspond to functors C×D→E exact in each variable, with unit the finite spectra.

Built on: Stable infinity-category; Idempotent completion; Exact functor of stable infinity-categories; Monoidal infinity-category; Presentable infinity-category.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RefinedTraceMethods §Localizing and truncating invariants](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods); [GeneralAlgebraicKTheoryPartII §8.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheoryPartII); [GeneralAlgebraicKTheoryPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheoryPartII).  
Status of the work: planned for StableInfinityCategories, after §6.2.  
Needed by 1 paper (not checked):

- [Shay Ben-Moshe, Shachar Carmeli, Tomer Schlank, Lior Yanovski, *Descent and cyclotomic redshift for chromatically localized algebraic 𝐾-theory*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1052): as Category of perfect stable categories (general; limits and colimits over BG giving C^{hG} and C_{hG})

### Inner product of class functions

Also: Character inner product; [α,β]_G; Scalar product of characters.  
For a finite group G and complex class functions α,β, [α,β]_G=|G|^{−1}Σ_{g∈G}α(g)·conj(β(g)). The irreducible characters form an orthonormal basis of class functions, so [χ,ψ] is the multiplicity of the irreducible ψ in a character χ; for characters, β(g^{−1}) may replace the complex conjugate.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CharacterTheory §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/CharacterTheory) (narrower); [CompactGroups §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/CompactGroups) (wider).  
Needed by 1 paper (not checked):

- [Robert M. Guralnick, Michael Larsen, Pham Huu Tiep, *Character levels and character bounds for finite classical groups*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01221-5): as Character inner product (complex class functions of finite groups)

### Integrable module of type one over a quantum group

Also: Type-one integrable module; Integrable type-one quantum group module; Rep(U̇_ζ).  
For the modified divided-power quantum group U̇ of a root datum specialized at q = ζ, an integrable module of type one is a U̇_ζ-module M = ⊕_λ 1_λ M (weights λ in the character lattice, so the torus acts without extra sign characters) on which the divided powers E_i^(r) and F_i^(r) act locally nilpotently. Finite-dimensional such modules, with U̇_ζ-linear maps and tensor products via the coproduct, form a rigid monoidal abelian category, the quantum analogue of rational representations of the algebraic group.

Built on: Lusztig divided-power form; Quantized enveloping algebra.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [QuantumGroupsAtRootsOfUnity §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumGroupsAtRootsOfUnity) (narrower); [QuantumEnvelopingAlgebras §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumEnvelopingAlgebras) (narrower).  
Status of the work: defined in QuantumGroupsAtRootsOfUnity §1.1.  
Needed by 1 paper (not checked):

- [Valentin Buciumas, Manish M. Patnaik, *Metaplectic covers of p-adic groups and quantum groups at roots of unity*, Duke Mathematical Journal 174 (2025), no. 16](https://doi.org/10.1215/00127094-2025-0022): as Integrable type-one quantum group module (finite-dimensional complex U̇_ζ-modules at a root of unity, full subcategory closed under direct sums)

### Integrable module over a Kac–Moody algebra

Also: Integrable representation; Integrable g-module; O^int.  
A module V over a Kac–Moody algebra g is integrable if it is a weight module on which all Chevalley generators e_i, f_i act locally nilpotently. Then λ(h_i)∈Z for all weights λ, V is a direct sum of finite-dimensional modules over each sl_2 spanned by e_i,f_i,h_i, and the set of weights and their multiplicities are Weyl-group invariant.

Built on: Weight module; Kac–Moody algebra.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [KacMoody §3.2 Integrable modules and the Weyl intertwiners](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody) (narrower).  
Status of the work: defined in KacMoody §3.2.  
Needed by 1 paper (not checked):

- [Andrea Appel, Valerio Toledano Laredo, *Monodromy of the Casimir connection of a symmetrisable Kac–Moody algebra*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01242-8): as Integrable module (integrable modules in category O and O_∞)

### Integral smooth representation

Also: Integral representation; ℓ-integral representation.  
An irreducible (or admissible) smooth representation of a locally profinite group over Q̄_ℓ is integral if it admits an admissible G-stable Z̄_ℓ-lattice. Integral representations admit reduction modulo ℓ.

Built on: Stable lattice in a smooth representation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IgusaVarietiesAndTorsionConcentration §7.9b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IgusaVarietiesAndTorsionConcentration) (narrower); [SmoothRepresentationsOfLocalGroups §Maximal distinguished cuspidal types](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Status of the work: planned for SmoothRepresentationsOfLocalGroups.  
Needed by 1 paper (not checked):

- [Jean-François Dat, David Helm, Robert Kurinczuk, Gilbert Moss, *Finiteness for Hecke algebras of 𝑝-adic groups*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1034): as Integral representation (irreducible Q̄_ℓ-representations; integrality of supercuspidal pairs (M,σ))

### Interval group

Also: Interval group of a labelled poset; Group of a positive partial multiplication; Garside interval group.  
Given a poset P with an edge labelling λ that is compatible with composition along chains (a group-like labelling), the interval group is the group generated by the labels subject to λ(x,y)λ(y,z)=λ(x,z) for x≤y≤z, equivalently the fundamental group of the interval complex of P. The basic case is the interval [1,g] of an element g of a group with generating set S under the prefix order, giving the group generated by [1,g] with relations ab=c whenever a,c∈[1,g], a≤c and b=a^{-1}c; when the interval is a lattice this is a Garside group (e.g. dual Artin groups).

Built on: Divisibility order in a monoid; Garside group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Artin groups and Hecke categories: parabolic subgroups, Garside structures and the K(π,1) property, Soergel bimodules, Rouquier complexes and triply graded link homology.  
Needed by 1 paper (not checked):

- [Thomas Haettel, Jingyin Huang, *New Garside structures and applications to Artin groups*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0062): as Interval group (interval-labelled posets and positive partial multiplications G_U=⟨U | uv=w if u·v=w⟩)

### Invariant category of a strong group action

Also: Equivariant category; C^H; Invariants of a categorical action.  
For a strong action of H on a DG category C, the invariant (equivariant) category C^H is the category of D(H)-module functors Vect→C, where Vect carries the trivial D(H)-module structure; equivalently it is the totalization of the cosimplicial category C⇉D(H)⊗C⇛⋯ built from the coaction. For H of finite type and C=D(X) it recovers the H-equivariant derived category of D-modules on X; coinvariants C_H are defined dually.

Built on: Strong group action on a DG category; Homotopy colimit; Module category over a monoidal category.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EnhancedDerivedSheaves §Coherent group actions and continuous fixed points](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower); [SheafTheoreticSmithTheory §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafTheoreticSmithTheory) (narrower).  
Status of the work: planned for GeometricRepresentationCategories, after §1.2.  
Needed by 1 paper (not checked):

- [Sam Raskin, David Yang, *Affine Beilinson-Bernstein localization at the critical level*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.2): as Equivariant category (H=G[[t]])

### Invariant Hermitian form on a (g,K)-module

Also: (g_R,K_R)-invariant Hermitian form; Hermitian (g,K)-module; Unitary (g,K)-module; Unitarizable Harish-Chandra module.  
For a real reductive group G_R with complexified Lie algebra g and maximal compact K_R, an invariant Hermitian form on a (g,K)-module M is a Hermitian form ⟨,⟩ with ⟨Xv,w⟩=−⟨v,X̄w⟩ for X∈g (bar the conjugation fixing g_R, so g_R acts skew-Hermitian) and ⟨kv,kw⟩=⟨v,w⟩ for k∈K_R. An irreducible M is Hermitian if it admits a nonzero, hence nondegenerate, invariant Hermitian form, and unitary (unitarizable) if it admits a positive-definite one, in which case its completion is an irreducible unitary representation of G_R.

Built on: Harish-Chandra module; Real reductive group; Maximal compact subgroup; Unitary globalization.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AutomorphicFormsOnReductiveGroups §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups); [AutomorphicFormsOnReductiveGroups §2.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups); [ThetaKernelsForUnitaryDualPairs §3.46](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/ThetaKernelsForUnitaryDualPairs).  
Status of the work: planned for AutomorphicFormsOnReductiveGroups, after §2.7.  
Needed by 1 paper (not checked):

- [Dougal Davis, Lucas Mason-Brown, *The fundamental parallelepiped conjecture for real reductive groups*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2025-0088): as Invariant Hermitian form ((g_R,K_R)-invariant Hermitian forms on (g,K)-modules); Unitary (g, K)-module (irreducible modules with a positive-definite invariant form); Hermitian (g, K)-module (irreducible modules with a nondegenerate invariant form)

### Invariant measure of an étale groupoid

Also: G-invariant measure on the unit space; M(G).  
For an étale groupoid G, a Radon measure μ on G^(0) is invariant if μ(r(U)) = μ(s(U)) for every open bisection U (for ample G it suffices to test compact open bisections); M(G) commonly denotes the set of nonzero invariant Radon measures, or the invariant probability measures when G^(0) is compact. For a transformation groupoid these are the Γ-invariant measures.

Built on: Étale groupoid; Open bisection.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LieGroupoidsPoisson, after §G0.2.  
Needed by 1 paper (not checked):

- [Xin Li, *Ample Groupoids, Topological Full groups, Algebraic K-theory Spectra and Infinite Loop Spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.31): as Invariant Radon measure of an étale groupoid (nonzero invariant Radon measures, M(G))

### Invariant random subgroup

Also: IRS.  
An invariant random subgroup of a locally compact group G is a conjugation-invariant Borel probability measure on the Chabauty space Sub(G). It is discrete if it assigns full measure to the discrete subgroups.

Built on: Chabauty topology.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Mikolaj Fraczyk, Tsachik Gelander, *Infinite volume and infinite injectivity radius*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.6): as Invariant random subgroup (semisimple real Lie groups)

### Irreducible constituent

Also: Constituent; Irreducible component of a representation.  
An irreducible constituent of a finite-length representation V of a group (or module over an algebra) is a simple module occurring as a composition factor of V. For finite groups over ℂ constituents are direct summands, and the irreducible ψ is a constituent of the character χ iff [χ,ψ]>0; in characteristic ℓ one uses composition factors, detected by Brauer characters.

Built on: Object of finite length; Inner product of class functions; Brauer character.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticGaloisRepresentations §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (wider); [FiniteReductiveGroups §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/FiniteReductiveGroups) (narrower); [ModularInduction §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularInduction) (narrower).  
Needed by 1 paper (not checked):

- [Robert M. Guralnick, Michael Larsen, Pham Huu Tiep, *Character levels and character bounds for finite classical groups*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01221-5): as Irreducible constituent (complex and characteristic-ℓ representations of finite groups)

### Isospectral Hilbert scheme

Also: X_n; Haiman's isospectral Hilbert scheme.  
For n ≥ 1, the isospectral Hilbert scheme X_n is the reduced fiber product (Hilb^n(C^2) ×_{Sym^n(C^2)} (C^2)^n)_red, with S_n acting on the second factor and a finite map ρ: X_n → Hilb^n(C^2). Haiman proved that X_n is normal, Cohen–Macaulay and Gorenstein, so ρ is flat and ρ_*O_{X_n} is a rank n! vector bundle with S_n-action and commutative algebra structure (the Procesi bundle). A centred version uses the centred Hilbert scheme.

Built on: Hilbert scheme of points.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MacdonaldParkingFunctions §Checks and boundaries](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MacdonaldParkingFunctions).  
Status of the work: planned for MacdonaldParkingFunctions, after Layer 3.  
Needed by 1 paper (not checked):

- [Pablo Boixeda Alvarez, Ivan Losev, *Affine Springer fibers, Procesi bundles, and Cherednik algebras*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0027): as Isospectral Hilbert scheme (general, with centred variant and Haiman's Procesi bundle π_*O)

### Jacobson–Morozov parabolic

Also: Parabolic determined by a real nilpotent.  
For a nilpotent e in a characteristic-zero semisimple Lie algebra, complete e to an sl₂-triple (f,h,e) and form the parabolic subalgebra ⊕_{j≥0}g_j for the ad(h)-grading. Its parabolic subgroup is the stabilizer of the associated weight filtration, or the normalizer of this subalgebra in the specified real or complex group.

Built on: Nilpotent element of a reductive Lie algebra; Parabolic subalgebra of a real semisimple Lie algebra; Parabolic subgroup of a reductive algebraic group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [NilpotentOrbits §2.2 Gradings, weighted Dynkin diagrams and the open orbit in degree two](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentOrbits) (narrower).  
Status of the work: planned for RealSemisimpleLieGroups, after §4.4.  
Needed by 1 paper (not checked):

- [Steven Bradlow, Brian Collier, Oscar García-Prada, Peter B. Gothen, André Oliveira, *A general Cayley correspondence and higher rank Teichmüller spaces*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.1): as Parabolic determined by a real nilpotent (real nilpotent obtained from a magical triple by Cayley transform)

### Join of Coxeter graphs

Also: Graph join Γ1*Γ2; Reducible Coxeter presentation graph.  
A Coxeter presentation graph Γ (edges labelled by m_st≥2, non-edges meaning m_st=∞) is the join of induced subgraphs Γ_1 and Γ_2 if its vertex set is the disjoint union of theirs and every vertex of Γ_1 is joined to every vertex of Γ_2 by an edge labelled 2. Then W_Γ=W_{Γ_1}×W_{Γ_2} and A_Γ=A_{Γ_1}×A_{Γ_2}; in the Coxeter-diagram convention (label-2 edges omitted) this means the diagram is disconnected.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [RootSystems §3.4 Components of the Coxeter graph and products](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/RootSystems) (narrower).  
Status of the work: defined in RootSystems §3.4.  
Needed by 1 paper (not checked):

- [Thomas Haettel, Jingyin Huang, *New Garside structures and applications to Artin groups*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0062): as Join of Coxeter presentation graphs (joins with all new edges labelled 2)

### Jointly conservative family of functors

Also: Collectively conservative family; Family detecting vanishing of objects.  
A family of functors F_i:C→C_i is jointly conservative if a morphism f of C is an isomorphism whenever every F_i(f) is. For exact functors of triangulated or stable categories this is equivalent to detecting zero objects: F_i(X)≃0 for all i implies X≃0.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HabiroRings §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HabiroRings); [AdicEtaleGeometry §A1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry).  
Status of the work: planned for InfinityCategoryFoundations, after §7.1.11.  
Needed by 1 paper (not checked):

- [Paul Balmer, Martin Gallauer, *The geometry of permutation modules*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01350-z): as Jointly conservative family of functors (triangulated functors detecting vanishing of objects)

### Jordan decomposition of characters

Also: Lusztig's Jordan decomposition; Jordan decomposition bijection.  
For a connected reductive G with Frobenius F, dual (G*,F*) and semisimple s∈G*^{F*}, a Jordan decomposition is a bijection J_s from the rational Lusztig series E(G^F,s) onto the unipotent characters of the possibly disconnected centralizer C_{G*}(s)^{F*}, compatible up to the sign ε_Gε_{C°(s)} with Deligne–Lusztig induction from maximal tori containing s and satisfying χ(1)=[G^F:C_{G*}(s)^{F*}]_{p′}J_s(χ)(1). Such bijections exist by Lusztig's theorem and are unique only under extra conditions.

Built on: Rational Lusztig series; Unipotent character; Dual finite reductive group; Deligne–Lusztig induction; Centralizer component group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Britta Späth, *Extensions of characters in type D and the inductive McKay condition, II*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01354-9): as Jordan decomposition of characters (G simple simply connected, bijections equivariant for Out(G^F))

### k-large simplicial complex

Also: 6-large complex; k-largeness; Locally k-large complex.  
For k≥4, a flag simplicial complex is k-large if every cycle of length ℓ with 4≤ℓ<k in its 1-skeleton has a chord (diagonal), equivalently it has no full subcomplex that is a cycle of such length. It is locally k-large if all vertex links are k-large.

Built on: Flag simplicial complex; Chord of a cycle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: polyhedral, simplicial and cubical complexes and their links.  
Needed by 1 paper (not checked):

- [Thomas Haettel, Jingyin Huang, *New Garside structures and applications to Artin groups*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0062): as k-large simplicial complex (k=6: every 4- and 5-cycle has a diagonal)

### K-theoretic Gromov–Witten invariant

Also: K-theoretic GW correlator; Equivariant K-theoretic Gromov–Witten invariant.  
For a smooth projective variety X with a torus action and classes ξ_1,…,ξ_n in K_H(X), the genus-zero K-theoretic Gromov–Witten invariant of degree β is the equivariant Euler characteristic χ(\bar M_{0,n}(X,β), O^{vir} ⊗ ⊗_j ev_j^*ξ_j). Here O^{vir} is the virtual structure sheaf, equal to the structure sheaf for homogeneous X. The correlator ⟨ξ_1,…,ξ_n⟩ is the generating series Σ_β Q^β of these over effective classes, in Novikov variables.

Built on: Moduli space of stable maps; Equivariant Grothendieck group of coherent sheaves.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for AlgebraicGromovWittenTheory, after §5.2.  
Needed by 1 paper (not checked):

- [Syu Kato, *Loop structure on equivariant $K$-theory of semi-infinite flag manifolds*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.2): as K-theoretic Gromov-Witten invariant (X = G/B, H-equivariant, obtained as the q=1 specialization of graph-space invariants with conventions for β=0, n<3)

### K-theory spectrum of a symmetric monoidal category

Also: Segal K-theory spectrum; K(𝔅); Algebraic K-theory spectrum of a permutative category; Direct-sum K-theory.  
For a small permutative category 𝔅 (or a symmetric monoidal category after strictification), its K-theory spectrum K(𝔅) is the connective spectrum produced by Segal's machine from the special Γ-space A ↦ N𝔅(A): its n-th space is the diagonal of the bisimplicial set (p,q) ↦ N_p 𝔅(S^n_q) for the simplicial n-sphere, with structure maps induced by S^n_q ∧ S¹ → S^{n+1}_q. Its infinite loop space is the group completion ΩB|N𝔅| of the E_∞-space |N𝔅|, and K is functorial for strict symmetric monoidal functors.

Built on: Permutative category; Segal's Γ-category of a permutative category; Γ-space; Spectrum; Group completion of an E-infinity space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [StableHomotopyKTheory §4.25](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (narrower); [StableHomotopyKTheory §4.24](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (narrower).  
Needed by 1 paper (not checked):

- [Xin Li, *Ample Groupoids, Topological Full groups, Algebraic K-theory Spectra and Infinite Loop Spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.31): as Algebraic K-theory spectrum of a permutative category (point-set sequential spectrum of simplicial sets X_n = N𝔅(S^n))

### K-type

A K-type of a representation is an isomorphism class of irreducible continuous representations of a compact subgroup K occurring in its restriction to K. For a circle subgroup these are the integer characters θ↦e^{iqθ}, with the angular parameter determining the relation to classical weights.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicFormsOnReductiveGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (same).  
Needed by 1 paper (not checked):

- [Paul D. Nelson, *Quantum variance on quaternion algebras, III*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.3): as K-type (K₁-weight q, corresponding to classical weight 2q)

### Karoubi U-theory spectrum

Also: Karoubi U-spectrum; U-theory; U(C,Q).  
For a Poincaré ∞-category (C,Q), the Karoubi U-theory spectrum is U(C,Q)=fib(hyp:K(C)→GW(C,Q)), the fiber of the hyperbolic map. For rings with involution one uses the classical (genuine) Grothendieck–Witt spectra; Karoubi's fundamental theorem relates U and V up to a shift of the form parameter.

Built on: Grothendieck–Witt spectrum of a Poincaré infinity-category; Hyperbolic map in hermitian K-theory; Connective algebraic K-theory; Fiber sequence.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HermitianKTheoryOfPoincareCategories §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HermitianKTheoryOfPoincareCategories) (same); [HermitianKTheoryOfPoincareCategories §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HermitianKTheoryOfPoincareCategories) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §6.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Needed by 1 paper (not checked):

- [Baptiste Calmès, Yonatan Harpaz, Markus Land, Denis Nardin, Wolfgang Steimle, Emanuele Dotto, Fabian Hebestreit, Kristian Moi, Thomas Nikolaus, *Hermitian K-theory for stable $\infty$-categories II: Cobordism categories and additivity*, Acta Mathematica 235 (2025), no. 2](https://doi.org/10.4310/acta.2025.n235.n2.a1): as Karoubi U-spectrum (Poincaré ∞-categories and rings with genuine r-form parameters)

### Karoubi V-theory spectrum

Also: Karoubi V-spectrum; V-theory; V(C,Q).  
For a Poincaré ∞-category (C,Q), the Karoubi V-theory spectrum is V(C,Q)=fib(fgt:GW(C,Q)→K(C)), the fiber of the forgetful map. For rings with involution one uses the classical (genuine) Grothendieck–Witt spectra.

Built on: Grothendieck–Witt spectrum of a Poincaré infinity-category; Connective algebraic K-theory; Fiber sequence.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HermitianKTheoryOfPoincareCategories §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HermitianKTheoryOfPoincareCategories) (same); [HermitianKTheoryOfPoincareCategories §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HermitianKTheoryOfPoincareCategories) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §6.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Needed by 1 paper (not checked):

- [Baptiste Calmès, Yonatan Harpaz, Markus Land, Denis Nardin, Wolfgang Steimle, Emanuele Dotto, Fabian Hebestreit, Kristian Moi, Thomas Nikolaus, *Hermitian K-theory for stable $\infty$-categories II: Cobordism categories and additivity*, Acta Mathematica 235 (2025), no. 2](https://doi.org/10.4310/acta.2025.n235.n2.a1): as Karoubi V-spectrum (Poincaré ∞-categories and rings with genuine r-form parameters)

### Kazhdan–Lusztig bar involution

Also: Bar involution of a Hecke algebra; Kazhdan–Lusztig involution.  
For a Coxeter system (W,S) with Hecke algebra H over Z[v,v⁻¹], the bar involution is the ring involution with v ↦ v⁻¹ and H_w ↦ (H_{w⁻¹})⁻¹; it is semilinear and the Kazhdan–Lusztig basis is the unique bar-invariant basis congruent to the standard basis modulo v⁻¹Z[v⁻¹] (or vZ[v], by convention). Compatible bar involutions are transported to modules such as the spherical and antispherical modules, giving their canonical bases.

Built on: Iwahori–Hecke algebra; Antispherical module.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [KazhdanLusztigCombinatorics §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KazhdanLusztigCombinatorics) (narrower); [SpringerResolutionAndCharacteristicCycles §11.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (narrower).  
Status of the work: planned for KazhdanLusztigCombinatorics, after §1.3.  
Needed by 1 paper (not checked):

- [Valentin Buciumas, Manish M. Patnaik, *Metaplectic covers of p-adic groups and quantum groups at roots of unity*, Duke Mathematical Journal 174 (2025), no. 16](https://doi.org/10.1215/00127094-2025-0022): as Kazhdan–Lusztig bar involution (affine Hecke algebra over Z[τ,τ⁻¹], extended to Gauss-sum parameters by g_k ↦ g_k⁻¹, transported to antispherical and spherical modules via a Gauss-rescaled basis)

### Kazhdan–Lusztig basis

Also: Canonical basis of the Hecke algebra; C′_w basis.  
For a Coxeter system (W,S) and its Hecke algebra over Z[v,v^{-1}] with standard basis H_w normalized by (H_s+v)(H_s−v^{-1})=0, the Kazhdan–Lusztig basis is the unique basis {H̲_w} with H̲_w invariant under the bar involution (v↦v^{-1}, H_w↦H_{w^{-1}}^{-1}) and H̲_w∈H_w+Σ_{y<w}vZ[v]H_y; its coefficients are the Kazhdan–Lusztig polynomials. For extended affine Weyl groups W_aff⋊Ω one puts H̲_{wω}=H̲_wH_ω.

Built on: Iwahori–Hecke algebra; Extended affine Weyl group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SpringerResolutionAndCharacteristicCycles §11.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (narrower); [KazhdanLusztigCombinatorics §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KazhdanLusztigCombinatorics) (narrower).  
Status of the work: planned for KazhdanLusztigCombinatorics, after §1.3.  
Needed by 1 paper (not checked):

- [Pramod N. Achar, William Hardesty, *Silting complexes of coherent sheaves and the Humphreys conjecture*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0060): as Kazhdan–Lusztig basis (extended affine Hecke algebra, Soergel normalization)

### Kazhdan–Lusztig cell

Also: Left cell; Right cell; Two-sided cell; KL cell.  
For a Coxeter group W with Kazhdan–Lusztig basis {b_w} of its Hecke algebra, the left, right and two-sided KL preorders are generated by x ≤ y when b_x occurs with nonzero coefficient in h·b_y, b_y·h, or h·b_y·h' respectively. The cells are the equivalence classes. In type A, via the Robinson–Schensted correspondence, left and right cells are the sets with one of the two tableaux fixed, and two-sided cells are the sets with fixed shape, ordered by the dominance order.

Built on: Iwahori–Hecke algebra; Indecomposable Soergel bimodule.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for KazhdanLusztigCombinatorics, after §1.3.  
Needed by 1 paper (not checked):

- [Ben Elias, Matthew Hogancamp, *Categorical diagonalization of full twists*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0078): as Kazhdan–Lusztig cell (type A via Robinson–Schensted shapes and tableaux, with dominance order and Soergel cell subcategories)

### Koszul dual cooperad

Also: P^¡; Quadratic dual cooperad.  
For a quadratic operad P=F(E)/(R), its Koszul dual cooperad P^¡ is the sub-cooperad of the cofree conilpotent cooperad on the suspension sE that is universal among sub-cooperads whose weight-two part lies in s²R. This determines all higher weights by compatibility with decomposition.

Built on: Quadratic operad; Cofree conilpotent cooperad; Cooperad.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 1 paper (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Koszul dual cooperad (binary quadratic operads)

### Kottwitz invariant of an extended affine Weyl group

Also: Affine Kottwitz invariant.  
Let W̃ have affine Weyl subgroup W_a and abelian length-zero quotient Ω=W̃/W_a, and let θ preserve this data. The affine Kottwitz invariant is the projection κ_θ:W̃→Ω_θ=Ω/(θ−1)Ω, which is constant on θ-conjugacy classes.

Built on: Iwahori–Weyl group; Twisted conjugation.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [BunGAndNewtonStrata §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata) (wider).  
Status of the work: defined in BunGAndNewtonStrata §1.8.  
Needed by 1 paper (not checked):

- [Xuhua He, *Cocenters of p-adic groups, I: Newton decomposition*, Forum of Mathematics, Pi (2018)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/01F1E9B6DCF4D2EE542DC17AC8197077): as Kottwitz invariant (affine-group invariant indexing twisted Newton strata)

### Kronecker coefficient

Also: g(λ,μ,ν); k(λ,μ,ν); Tensor-product multiplicity of the symmetric group.  
For partitions λ,μ,ν of the same n, the Kronecker coefficient g(λ,μ,ν) is the multiplicity of the Specht module S^ν in S^λ⊗S^μ, i.e. ⟨χ^λχ^μ,χ^ν⟩=(1/n!)Σ_{σ∈S_n}χ^λ(σ)χ^μ(σ)χ^ν(σ). It is a nonnegative integer, symmetric in its three arguments, and the structure constant of the internal product of Schur functions s_λ*s_μ=Σ_ν g(λ,μ,ν)s_ν.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SymmetricFunctions §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions) (same).  
Needed by 1 paper (not checked):

- [Christian Ikenmeyer, Greta Panova, *All Kronecker coefficients are reduced Kronecker coefficients*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.23): as Kronecker coefficient (equal-size triples of partitions)

### Krull dimension

The Krull dimension of a topological space is the supremum of lengths n of strict chains Z₀⊊⋯⊊Z_n of nonempty irreducible closed subsets. For a commutative ring use its prime spectrum, equivalently chains of prime ideals, and for a spectral algebraic space use its underlying ordinary topological space.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AdicEtaleGeometry §A2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry); [DiamondEtaleCohomology §C8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondEtaleCohomology).  
Status of the work: planned for SchemeAndStackFoundations, after §0.7.  
Needed by 1 paper (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Krull dimension (finite dimension of qcqs ordinary and spectral spaces)

### Krull–Schmidt category

Also: Krull–Schmidt additive category.  
An additive category is Krull–Schmidt if every object is a finite direct sum of objects with local endomorphism rings. Equivalently, it is idempotent complete and every object decomposes into finitely many indecomposables, each with local endomorphism ring. Such decompositions are then unique up to isomorphism and permutation.

Built on: Idempotent completion.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArtinAlgebras §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ArtinAlgebras) (same).  
Needed by 1 paper (not checked):

- [Ben Elias, Matthew Hogancamp, *Categorical diagonalization of full twists*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0078): as Krull–Schmidt category (graded Soergel bimodules with degree-zero morphisms, grading shifts included among objects)

### Landweber exact module

Also: Landweber exactness; Landweber exact ring spectrum; Landweber exact BP_*-module.  
A BP_*-module M at a prime p is Landweber exact if for every n≥0 multiplication by v_n is injective on M/(p,v_1,…,v_{n−1})M (with v_0=p); an MU_*-module is Landweber exact if this holds at every prime. By Landweber's exact functor theorem X↦BP_*X⊗_{BP_*}M is then a homology theory, and a homotopy commutative ring spectrum A with a ring map BP→A is called Landweber exact when π_*A is.

Built on: Brown–Peterson coefficient ring; Brown–Peterson spectrum; Complex orientation.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [BordismFormalGroups §5.4 Landweber's exact functor theorem (F5.4)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (same).  
Status of the work: defined in BordismFormalGroups §5.4.  
Needed by 1 paper (not checked):

- [Hood Chatham, Jeremy Hahn, Allen Yuan, *Wilson spaces, snaith constructions, and elliptic orientations*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01239-3): as Landweber exactness (π_*R_h as a BP_*-module via homotopy commutative ring maps BP→R_h)

### Lang map

Also: Lang–Steinberg map; L_F(g) = g^{−1}F(g).  
For a connected algebraic group G over an algebraic closure of a finite field and a Steinberg (e.g. Frobenius) endomorphism F, the Lang map is L_F: G → G, g ↦ g^{−1}F(g). The Lang–Steinberg theorem says L_F is surjective.

Built on: Steinberg endomorphism.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [FiniteReductiveGroups §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/FiniteReductiveGroups) (narrower); [ReductiveGroups §7a.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower).  
Status of the work: defined in FiniteReductiveGroups §4.1.  
Needed by 1 paper (not checked):

- [Marc Cabanes, Britta Späth, *The McKay Conjecture on character degrees*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.5): as Lang map (Frobenius endomorphisms of Spin_{2l} and its regular embedding)

### Langlands dual seed

Also: Dual seed; Fock–Goncharov dual seed; Langlands dual exchange matrix; Langlands dual cluster variety.  
Two seeds (I, I^uf, ε, d) and (Ĩ, Ĩ^uf, ε̃, d̃) are Langlands dual if there is a bijection I → Ĩ matching the unfrozen indices with ε̃_ij = −ε_ji and d̃_i = c d_i^{-1} for a constant c > 0. In Fomin–Zelevinsky terms the dual of a skew-symmetrizable B is −B^T; a skew-symmetric seed is its own dual. The Langlands dual cluster varieties A^∨ and X^∨ are those of the dual seed, and Fock–Goncharov duality pairs A with X^∨ and X with A^∨.

Built on: Exchange matrix; Matrix mutation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ClusterAlgebras, after §3.3.  
Needed by 1 paper (not checked):

- [Roger Casals, Eugene Gorsky, Mikhail Gorsky, Ian Le, Linhui Shen, José Simental, *Cluster structures on braid varieties*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1048): as Langlands dual seed (weave seeds for G and for G^∨; the dual braid variety X^∨(β))

### Large group

Also: Largeness in the sense of Pride.  
A group is large if some finite-index subgroup surjects onto a non-abelian free group, equivalently onto the free group of rank two.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FreeGroupsAndLimitGroups, after §2.11.  
Needed by 1 paper (not checked):

- [Larsen Louder, Henry Wilton, *Uniform negative immersions and the coherence of one-relator groups*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01246-4): as Large group (general)

### Lattice invariant random subgroup

Also: Random conjugate of a lattice; ν_Γ.  
For a lattice Γ in a locally compact group H, its lattice invariant random subgroup is the pushforward of normalized H-invariant measure on H/Γ by hΓ↦hΓh⁻¹. It can be viewed as a law on Sub(G) when H≤G, provided the ambient conjugation action preserves this law.

Built on: Homogeneous space; Invariant random subgroup; Lattice in a locally compact group; Semisimple factor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Mikolaj Fraczyk, Tsachik Gelander, *Infinite volume and infinite injectivity radius*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.6): as Lattice invariant random subgroup (lattice in a normal semisimple factor H of G; trivial factor gives δ_{1})

### Lax equalizer

For functors F,G:C→D of infinity-categories, their lax equalizer is C×_{D×D}Fun(Δ¹,D), where C→D×D is (F,G) and the other map evaluates an arrow at its source and target. Thus an object is (c,u:F(c)→G(c)), and morphisms carry the coherent commutativity data; u is not required to be an equivalence.

Built on: Homotopy limit.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RefinedTraceMethods §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (same).  
Needed by 1 paper (not checked):

- [Thomas Nikolaus, Peter Scholze, *On topological cyclic homology*, Acta Mathematica 221 (2018)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Lax equalizer (lax equalizer defining Frobenius–Tate cyclotomic spectra)

### Lie bialgebra

Also: Lie coalgebra; Cobracket; Standard Lie bialgebra structure.  
A Lie bialgebra is a Lie algebra b with a Lie coalgebra structure δ:b→Λ²b (antisymmetric, satisfying co-Jacobi) obeying the cocycle condition δ([x,y])=ad_x δ(y)−ad_y δ(x). For a symmetrizable Kac–Moody algebra the standard structure has δ|_h=0, δ(e_i)=d_ih_i∧e_i, δ(f_i)=d_ih_i∧f_i, with Borel subalgebras as sub-bialgebras arising from a Manin triple.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for KacMoody, after §1.4.  
Needed by 1 paper (not checked):

- [Andrea Appel, Valerio Toledano Laredo, *Monodromy of the Casimir connection of a symmetrisable Kac–Moody algebra*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01242-8): as Lie bialgebra (standard structure on symmetrizable Kac–Moody g and its Borel parts b_∓)

### Lie group of Hermitian type

Also: Hermitian Lie group; Hermitian symmetric space G/K.  
A connected noncompact simple real Lie group G with finite center and maximal compact subgroup K is of Hermitian type if its Riemannian symmetric space G/K admits a G-invariant complex structure, i.e. is a Hermitian symmetric space; equivalently the Lie algebra of K has non-zero center, and G/K is biholomorphic to a bounded symmetric domain. Its restricted root system is of type C_r or BC_r.

Built on: Riemannian symmetric space; Maximal compact subgroup; Cartan involution; Restricted root system.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AutomorphicFormsOnReductiveGroups §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower).  
Status of the work: planned for RealSemisimpleLieGroups, after §5.3.  
Needed by 1 paper (not checked):

- [Olivier Guichard, Anna Wienhard, *Generalizing Lusztig’s total positivity*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01303-y): as Lie group of Hermitian type (simple, finite center)

### Lim-perfectoid injective ring

Also: Lim-perfectoid injective singularities.  
A Noetherian ring R with p in its Jacobson radical is lim-perfectoid injective if for every maximal ideal m and every i the map H^i_m(R)→H^i_m(R_perfd) on local cohomology is injective. In characteristic p this is equivalent to F-injectivity.

Built on: Perfectoidization; Local cohomology.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: singularities in positive and mixed characteristic: tight closure and F-singularities, big Cohen–Macaulay test ideals, BCM- and plus-rationality, and perfectoid purity.  
Needed by 1 paper (not checked):

- [Linquan Ma, Peter M. McDonald, Rebecca R.G., Karl Schwede, *The Briançon-Skoda theorem for pseudo-rational and Du Bois singularities and uniformity in excellent rings*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10035): as Lim-perfectoid injective ring (mixed and positive characteristic)

### Lim-perfectoid pure ring

Also: Lim-perfectoid pure singularities.  
A Noetherian ring R with p in its Jacobson radical is lim-perfectoid pure if the canonical map R→R_perfd to its perfectoidization is pure in D(R). In characteristic p this is equivalent to F-purity.

Built on: Perfectoidization; Pure morphism in the derived category.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: singularities in positive and mixed characteristic: tight closure and F-singularities, big Cohen–Macaulay test ideals, BCM- and plus-rationality, and perfectoid purity.  
Needed by 1 paper (not checked):

- [Linquan Ma, Peter M. McDonald, Rebecca R.G., Karl Schwede, *The Briançon-Skoda theorem for pseudo-rational and Du Bois singularities and uniformity in excellent rings*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10035): as Lim-perfectoid pure ring (mixed and positive characteristic)
