# Algebraic geometry: definitions 601 to 700 of 1332

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Equivariant point count

For a finite group G acting on a scheme or stack X over F_q, the equivariant point count is the class function σ↦#X^σ(F_q), using the twist by σ and groupoid cardinalities for stacks. When a trace interpretation identifies this function with a virtual character, it may be expressed in the representation ring, with that integrality assertion additional to the definition.

Built on: Point count of an algebraic stack; Twist by a finite-order automorphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [WeilConjectures §1.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures) (same); [WeilConjectures §1.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures) (same); [MotivicStructuresInModuliOfCurves §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves) (narrower).  
Needed by 1 paper (not checked):

- [Jonas Bergström, Carel Faber, Sam Payne, *Polynomial point counts and odd cohomology vanishing on moduli spaces of stable curves*, Annals of Mathematics 199 (2024), no. 3](https://annals.math.princeton.edu/2024/199-3/p07): as Equivariant point count (S_n-actions on markings and the virtual-character trace interpretation)

### Equivariantly perfect stratification

Also: equivariantly perfect Morse stratification; perfect stratification.  
Let G act on a manifold X and let {S_β} be a finite G-invariant stratification by locally closed submanifolds, partially ordered so that the closure of S_β lies in ⋃_{γ≥β}S_γ. It is G-equivariantly perfect over a field k if the equivariant Thom–Gysin long exact sequences of the induced filtration split into short exact sequences, equivalently the equivariant Morse inequalities are equalities: P_t^G(X)=Σ_β t^{λ_β}P_t^G(S_β), λ_β the real codimension of S_β. The Morse stratification of the norm-square of a moment map (Kirwan) and the Atiyah–Bott stratification are equivariantly perfect over Q.

Built on: Equivariant cohomology; Poincaré polynomial; Algebraic stratification.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConvexityToric §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ConvexityToric).  
Status of the work: planned for ConvexityToric, after §2.1.  
Needed by 1 paper (not checked):

- [Gergely Bérczi, Frances Kirwan, *Moment maps and cohomology of non-reductive quotients*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01218-0): as Equivariantly perfect stratification (two-stratum smooth invariant stratification (open min-stable locus and closed UZ_min) for non-reductive group actions, rational coefficients)

### Essential dimension

For an object ξ over a field extension K/k in a functor on fields, its essential dimension over k is the least transcendence degree trdeg_k K₀ among intermediate fields k⊂K₀⊂K to which ξ descends. For a generically finite cover of an integral k-variety this is the essential dimension of its generic finite algebra or torsor, equivalently the smallest dimension of a base from which the cover is pulled back after restricting to a dense open.

Built on: Field of definition.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AbelianSchemesAndArithmeticModuli §References](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli).  
Status of the work: planned for InverseGaloisAndArithmeticFundamentalGroups, after §IG.0.2.  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Essential dimension (finite covers and equivariant G-covers after dense-open restriction)

### Essential hyperplane arrangement

Also: Essential arrangement.  
A central arrangement in K^n is essential if the intersection of its hyperplanes is {0}, i.e. its rank is n (the defining linear forms span the dual space). Every central arrangement is the product of an essential arrangement in V/⋂H (its essentialization) with the empty arrangement on its centre.

Built on: Central hyperplane arrangement; Rank of a hyperplane arrangement.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TuttePolynomialAndArrangements §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TuttePolynomialAndArrangements) (narrower).  
Status of the work: defined in TuttePolynomialAndArrangements §3.1.  
Needed by 1 paper (not checked):

- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Essential hyperplane arrangement (general)

### Essential p-dimension

Also: Essential dimension at p.  
For a prime p, the essential p-dimension of an object over K/k is the minimum of its essential dimension after finite field extensions L/K of degree prime to p. For a finite cover of a variety, this is expressed by passing to a dense open and a finite étale auxiliary cover of prime-to-p degree, then descending to a base of the smallest possible dimension.

Built on: Essential dimension.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for InverseGaloisAndArithmeticFundamentalGroups, after §IG.0.2.  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Essential p-dimension (prime-to-p auxiliary finite étale extensions before compression)

### Euler vector field of a Frobenius manifold

Also: Euler vector field; Euler field.  
On a Frobenius manifold an Euler vector field is a vector field E with ∇∇E=0, i.e. affine in flat coordinates, E=Σ(α_it_i+β_i)∂_i in a homogeneous basis, such that L_E(•)=• and L_Eη=(2−δ)η for a constant δ (the conformal dimension, or charge). Equivalently the potential is quasi-homogeneous, E(F)=(3−δ)F up to quadratic terms; it encodes the grading of quantum cohomology.

Built on: Frobenius manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integrable hierarchies and cohomological field theories: the KP hierarchy and the Sato Grassmannian, Frobenius manifolds, Givental–Teleman actions and topological recursion.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Euler vector field (affine field with coefficientwise conditions on metric and multiplication, conformal dimension δ)

### Exact sequence of Picard stacks

Also: Short exact sequence of Picard stacks; Left exact sequence of Picard stacks.  
A sequence P₁→P₂→P₃ of additive morphisms of strictly commutative Picard stacks with a trivialization of the composite is left exact if it identifies P₁ with the fibre P₂×_{P₃}{0} of P₂→P₃ over the unit object, and exact (0→P₁→P₂→P₃→0) if moreover P₂→P₃ is locally essentially surjective.

Built on: Strictly commutative Picard stack.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchemeAndStackFoundations §3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations).  
Status of the work: planned for SchemeAndStackFoundations, after §3.7.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Exact sequence of Picard stacks (sequences of Picard v-stacks over Perf_K)

### Exact symplectomorphism

Also: Exact symplectic automorphism.  
For a Liouville domain (or exact symplectic manifold) (M,λ), a diffeomorphism φ with φ^*λ−λ exact, φ^*λ−λ=df for a smooth function f, so that φ preserves dλ. It is compactly supported if it is the identity near ∂M; on connected M the function f is unique up to an additive constant.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CotangentLagrangian §3.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/CotangentLagrangian); [ContactGeometry §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry); [DGFloer §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer).  
Status of the work: planned for CotangentLagrangian, after §2.2.  
Needed by 1 paper (not checked):

- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Exact symplectomorphism (compactly supported, Liouville domain)

### Exceptional collection

Also: Exceptional sequence; Full exceptional collection; Maximal exceptional collection.  
An exceptional collection in a k-linear triangulated category is a finite sequence (E_1,…,E_n) of exceptional objects with Hom(E_i,E_j[m])=0 for all i>j and all m∈Z. It is full if the smallest triangulated (thick) subcategory containing all E_i is the whole category, and maximal if it cannot be extended to a longer exceptional collection by further exceptional objects.

Built on: Exceptional object; Admissible subcategory; Semiorthogonal decomposition.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [StratifiedAlgebras §S7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/StratifiedAlgebras) (narrower).  
Status of the work: planned for the new roadmap TriangulatedGenerationAndDecompositionsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Johannes Krah, *A phantom on a rational surface*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01234-0): as Exceptional collection (general; in D^b Coh(X) generating an admissible subcategory); Full exceptional collection (full); Maximal exceptional collection (maximal: no exceptional object can be appended; length 13 = rank K_0(X))

### Exceptional Enriques surface

A simply connected Enriques surface in characteristic two with conductrix C is exceptional if H¹(2C,O_{2C})≠0. Over a nonclosed field the condition is tested after algebraic closure; non-exceptional means its negation.

Built on: Conductrix; Enriques surface; Étale simply connected scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnriquesSurfacesAndIntegralNonexistence §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfacesAndIntegralNonexistence) (same).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Exceptional Enriques surface (geometric exceptional/non-exceptional condition)

### Excisive functor on rings

Also: Excisive functor.  
A functor from commutative rings to an infinity category with finite limits is excisive if it sends every Milnor square to a cartesian square. A contravariant scheme functor is interpreted as the covariant ring functor A↦F(Spec A).

Built on: Milnor square; Cartesian square in an infinity category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArcTopologyAndDescent §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArcTopologyAndDescent) (same); [RefinedTraceMethods §4.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as Excisive functor (commutative-ring Milnor-square excision for enhanced functors)

### Exponential map of a p-adic Lie group

Also: p-adic Lie exponential; Local exponential; Exponential of a rigid-analytic group.  
For a Lie group, e.g. a rigid-analytic group, G over a complete non-archimedean field K of characteristic zero with Lie algebra g, there are an open subgroup g° of g (a lattice ball on which the Baker–Campbell–Hausdorff series converges) and an analytic isomorphism exp:g°→G° onto an open subgroup with derivative the identity at 0 and exp(x)exp(y)=exp(BCH(x,y)); its germ at 0 is unique and its inverse is the local logarithm.

Built on: Rigid-analytic group; Lie algebra of an algebraic group; Baker–Campbell–Hausdorff formula.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PhiGammaModulesAndIwasawaCohomology §0.5 Small lattice groups and Lang descent](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PhiGammaModulesAndIwasawaCohomology); [IntegralIwasawaTheory §4.1a The exponential on its p-adic disc](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralIwasawaTheory).  
Status of the work: planned for AdicSpacesPartII, after §R1.8.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as p-adic Lie exponential (rigid groups over K with a chosen ball g° in the Lie algebra)

### Exponential mixed Hodge structure

Also: EMHS.  
An exponential mixed Hodge structure is a graded-polarizable mixed Hodge module on A^1 whose underlying rational perverse sheaf has vanishing derived global sections. With additive *-convolution, Π(N)=N*j_!Q^H_{G_m}[1] is the projector onto this category, and ordinary mixed Hodge structures enter by applying Π to their skyscraper Hodge modules at zero. The exponential weight convention is W_nΠ(N)=Π(W_nN), rather than the weight filtration of its underlying Hodge module.

Built on: Mixed Hodge module; Perverse sheaf; Additive convolution; Derived global sections.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MixedHodgeModulesAndIrregularHodgeTheory §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (same); [MixedHodgeModulesAndIrregularHodgeTheory §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (same).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Exponential mixed Hodge structure (exponential Hodge structures arising from Kloosterman moments)

### Exponential splitting of the p-adic logarithm

Also: Exponential splitting; Exponential for K; Continuous splitting of the p-adic logarithm.  
For a complete algebraically closed (more generally perfectoid) extension K of Q_p, an exponential for K is a continuous group homomorphism Exp:(K,+)→(1+m_K,×) with log∘Exp=id, where log is the p-adic logarithm; relatively, for a strictly totally disconnected perfectoid Spa(R,R⁺) one asks for (R,+)→(1+R°°,×). It is a non-canonical choice and need not be the exponential series on all inputs.

Built on: p-adic logarithm; Strictly totally disconnected perfectoid space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PadicFunctionalAnalysis, after §4.5.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Exponential splitting (over K and over strictly totally disconnected perfectoid bases)

### Extension by zero

For an open immersion j:U↪X of spaces or topoi, extension by zero j_! on sheaves of modules is the left adjoint to restriction j^*. It agrees with the original sheaf on U and has zero stalks outside U when stalks describe the topos; in the étale setting it is exact and applies degreewise to complexes.

Built on: Derived inverse image.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [EtaleCohomologyFoundations §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations); [DiamondEtaleCohomology §C5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondEtaleCohomology) (narrower); [DiamondEtaleCohomology §Topological open extension by zero](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondEtaleCohomology) (narrower).  
Status of the work: defined in EtaleCohomologyFoundations §0.7.  
Needed by 1 paper (checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Extension by zero (exact extension of étale Λ-sheaves along an open immersion)

### Exterior derivative

Also: Exterior differential; de Rham differential.  
On differential forms (smooth, holomorphic, algebraic Kähler or rational/meromorphic) the exterior derivative d:Ω^p→Ω^{p+1} is the unique additive extension of the universal derivation d:O→Ω^1 with d^2=0 and the graded Leibniz rule d(α∧β)=dα∧β+(−1)^pα∧dβ; in coordinates d(Σ_Ia_Idx_I)=Σ_{i,I}(∂a_I/∂x_i)dx_i∧dx_I. A form ω is closed if dω=0 and exact if ω=dλ.

Built on: Sheaf of Kähler differentials; Holomorphic differential form.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [DerivedDeRhamCohomology §2.7 The ordinary de Rham differential](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (narrower); [ComplexComparisonPartII §C5.1 The ordinary comparison](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower).  
Status of the work: defined in DerivedDeRhamCohomology §2.7.  
Needed by 1 paper (not checked):

- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Exterior derivative (rational and holomorphic forms in coordinates on C^n)

### External tensor product

Also: Exterior tensor product of sheaves; K⊠L.  
For spaces or schemes X and Y with projections pr₁,pr₂ from X×Y and complexes of sheaves K on X and L on Y, the external tensor product is K⊠L=pr₁^*K⊗^L pr₂^*L on X×Y. For field coefficients the derived tensor product is the ordinary one, and ⊠ preserves bounded constructible complexes.

Built on: Derived tensor product; Bounded constructible derived category.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [EtaleCohomologyFoundations §F.2.6 Ordinary finite-coefficient étale Künneth](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [EtaleDualityAndPerverseSheaves §2.8 Products and locally closed intermediate extensions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower).  
Status of the work: defined in EtaleCohomologyFoundations §F.2.6.  
Needed by 1 paper (not checked):

- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as External tensor product of sheaf complexes (bounded constructible complexes on A×A, field coefficients)

### Extremal face of a convex cone

Also: Extremal face; Extremal ray; D-negative extremal face.  
For a closed convex cone N in a finite-dimensional real vector space, a subcone F⊂N is an extremal face if u,v∈N and u+v∈F imply u,v∈F; a one-dimensional extremal face is an extremal ray. For the cone of curves and an R-Cartier divisor D, F is D-negative if D·z<0 for every nonzero z∈F.

Built on: Cone of curves; Real Cartier divisor; Intersection number.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConvexAnalysisAndDuality §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConvexAnalysisAndDuality); [AlgebraicModuliForArithmeticGeometryPartII §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII); [ConeComplexesAndSubdivisions §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConeComplexesAndSubdivisions).  
Status of the work: planned for ConvexAnalysisAndDuality, after §1.2.  
Needed by 1 paper (not checked):

- [Eric Jovinelly, Brian Lehmann, Eric Riedl, *Optimal bounds in Bend-and-Break*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10033): as Extremal face (faces of NE(X), (K_X+Δ)-negative; rays generated by a curve)

### F-rational ring

Also: F-rational singularity; F-rational variety.  
A noetherian local ring of characteristic p>0 is F-rational if every ideal generated by a full system of parameters is tightly closed; a noetherian ring is F-rational if all its localizations are, and a variety has F-rational singularities if its local rings are F-rational. Excellent F-rational rings are normal and Cohen–Macaulay, and (Smith) have rational singularities; F-rationality is the characteristic-p counterpart of rational singularities.

Built on: Tight closure; System of parameters; Rational singularity.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: singularities in positive and mixed characteristic: tight closure and F-singularities, big Cohen–Macaulay test ideals, BCM- and plus-rationality, and perfectoid purity.  
Needed by 1 paper (not checked):

- [Jefferson Baudin, *A Grauert–Riemenschneider vanishing theorem for Witt canonical sheaves*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01441-5): as F-rational singularity (F-finite local rings and varieties in characteristic p)

### F-regular ring

A noetherian ring of characteristic p>0 is weakly F-regular if every ideal is tightly closed, and F-regular if every localization is weakly F-regular. No finiteness assumption on the Frobenius map is part of this definition.

Built on: Tight closure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: singularities in positive and mixed characteristic: tight closure and F-singularities, big Cohen–Macaulay test ideals, BCM- and plus-rationality, and perfectoid purity.  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as F-regular ring (all localizations weakly F-regular, without Frobenius-finiteness)

### F-signature

Also: s(R).  
For a d-dimensional F-finite noetherian local ring (R,m,k) of characteristic p, the F-signature is s(R)=lim_{e→∞} length_R(R/I_e)/p^{ed}, equivalently (k perfect) lim a_e/p^{ed} where a_e is the maximal rank of a free R-summand of F^e_*R; for imperfect k one divides a_e by p^{e(d+α)} with p^α=[k:k^p]. The limit exists (Tucker); s(R)>0 iff R is strongly F-regular, and s(R)=1 iff R is regular.

Built on: Frobenius nonsplitting ideal; Strongly F-regular ring.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: singularities in positive and mixed characteristic: tight closure and F-singularities, big Cohen–Macaulay test ideals, BCM- and plus-rationality, and perfectoid purity.  
Needed by 1 paper (not checked):

- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as F-signature (local rings with perfect residue field; existence of the limit needed)

### Fan structure along a cell

Also: S_τ; open star U_τ; Σ_τ; local fan structure.  
For an integral polyhedral complex (B,P) and a cell τ of codimension k, with open star U_τ the union of the relative interiors of the cells containing τ, a fan structure along τ is a continuous map S_τ:U_τ→R^k with S_τ^{-1}(0)=Int τ, restricting on each Int σ (σ⊇τ) to an integral affine submersion onto its image, such that the cones R_{≥0}S_τ(σ∩U_τ) form a complete fan Σ_τ. Two are equivalent if they differ by an integral linear automorphism of R^k, and S_τ induces fan structures along the cells σ⊇τ.

Built on: Polyhedral complex; Fan.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ScatteringDiagrams, after §1.5.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Fan structure along a cell (fan structures along cells of an integral polyhedral complex)

### Fano index

Also: Index of a Fano variety; Fundamental divisor.  
For a Fano variety X with K_X Cartier, its index is the largest positive integer r such that −K_X is divisible by r in Pic(X), i.e. −K_X≅rH for a line bundle H, then ample and called a fundamental divisor. Variants use Pic(X) modulo torsion or the class group for Q-Fano varieties.

Built on: Fano variety; Invertible sheaf.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §1.7.  
Needed by 1 paper (not checked):

- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Fano index (Fano threefolds with Picard group of rank one; H the positive ample generator)

### Fermionic Fock space

Also: Semi-infinite wedge space; Infinite wedge space; Charged fermion Fock space.  
The fermionic Fock space Λ^{∞/2} is the (completed) span of semi-infinite wedges z^{k_1}∧z^{k_2}∧⋯ with k_1<k_2<⋯ and k_i=i−1+c for i≫0, where c∈Z is the charge; the charge-zero vacuum is |0⟩=z^0∧z^1∧z^2∧⋯ (descending-index conventions are also common). Fermions ψ_k (wedging with z^k) and ψ^†_k (contraction) satisfy {ψ_i,ψ_j}={ψ^†_i,ψ^†_j}=0 and {ψ_i,ψ^†_j}=δ_{ij}, and the vacuum expectation ⟨0|·|0⟩ extracts the coefficient of |0⟩.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RelativisticQuantumFieldTheory §10.3 CAR — orthogonal implementability on the shared fermionic Fock carrier](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativisticQuantumFieldTheory).  
Status of the work: planned for AffineLieAlgebras, after §A7.1.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Fermionic Fock space (completed span, all charges, ascending-index convention)

### Fiberwise symplectic form

Also: Symplectic fibration; Fibrewise symplectic form.  
For a smooth submersion p:M→B, a fiberwise symplectic form is a closed 2-form ω on M whose restriction to every fibre is nondegenerate. It defines a symplectic connection: the horizontal subspace at x is the ω-orthogonal complement of the vertical tangent space ker dp_x.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PainleveEquations §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PainleveEquations) (narrower).  
Status of the work: planned for SymplecticGeometry, after §S0.  
Needed by 1 paper (not checked):

- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Fiberwise symplectic form (general)

### Fiberwise trivial vector bundle

Also: Fibrewise trivial vector bundle.  
For f:X→Y, a vector bundle E on X is geometrically fiberwise trivial if for every geometric point y→Y its restriction to X_y is isomorphic to a finite-rank trivial bundle. The rank may vary between fibers, and the condition concerns the entire geometric fiber scheme rather than the vector-space fiber at a point of X.

Built on: Vector bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricSatakeAndFusion §0.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (same).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Peter Scholze, *Projectivity of the Witt vector affine Grassmannian*, Inventiones Mathematicae (2017)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Fibrewise trivial vector bundle (triviality on every entire geometric fiber)

### Field of dimension at most one

A field k has dimension at most one in the Serre convention if its absolute Galois group has cohomological dimension at most one and, in positive characteristic, Br(K)=0 for every finite separable extension K/k. Equivalently the first clause is vanishing of H^i_et(k,M) for all finite commutative étale group schemes M and i≥2; the extra Brauer clause retains the characteristic-primary condition.

Built on: Étale cohomology; Brauer group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PurityForFlatCohomology §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology) (same).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, *Purity for the Brauer group*, Duke Mathematical Journal (2019)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Field of dimension at most one (cohomological dimension plus the characteristic-primary Brauer condition)

### Filtered derived category

Also: Derived category of filtered complexes.  
For an abelian category (e.g. sheaves of modules), the filtered derived category is the localization of the homotopy category of complexes with finite decreasing filtrations at filtered quasi-isomorphisms, i.e. filtered maps inducing quasi-isomorphisms on all graded pieces Gr_F^p; Gr_F^p descends to functors to the derived category. Variants (Du Bois) allow differentials that are differential operators of order at most one.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [DerivedDeRhamCohomology §1.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (narrower); [AInfCohomology §AI.1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower).  
Status of the work: planned for DerivedDeRhamCohomology, after §1.14.  
Needed by 1 paper (not checked):

- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Filtered derived category (filtered complexes with bounded coherent graded pieces (Du Bois object))

### Filtered isocrystal

Let K_0 be a complete discretely valued field with a specified Frobenius σ and let K/K_0 be an extension. A filtered isocrystal is a finite-dimensional K_0-vector space D with invertible σ-semilinear Φ and an exhaustive separated decreasing integer-indexed filtration on D_K=D⊗K. For G-structures require the data tensor-functorially in representations; the cocharacter convention is Fil^i=the sum of weight spaces of weights at least i.

Built on: Isocrystal with G-structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicLocalLanglandsForGL2Qp §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (wider); [PadicHodgeTheory §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheory) (same).  
Needed by 1 paper (not checked):

- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Filtered isocrystal (filtered isocrystals over finite extensions of the completed unramified p-adic field)

### Finitary presheaf

A presheaf F on qcqs schemes with values in a category admitting filtered colimits is finitary if colim_i F(X_i)→F(lim_i X_i) is an equivalence for every filtered inverse system with affine transition morphisms. Thus the contravariant functor converts these scheme limits into filtered colimits.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArcTopologyAndDescent §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArcTopologyAndDescent) (same).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as Finitary presheaf (presheaves on qcqs schemes and affine-transition inverse limits)

### Finite group scheme

Also: Finite k-group scheme; Finite flat group scheme.  
A group scheme G over a base S is finite (flat) if its structure morphism is finite (and locally free); over a field k this means G=Spec R with R a finite-dimensional commutative Hopf k-algebra, and its order is dim_k R. Neither commutativity of the group law nor étaleness is assumed.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ModularCurves §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurves) (narrower).  
Status of the work: planned for GroupSchemesOverABase, after §0.1.  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Finite group scheme (over a field, not necessarily commutative or étale)

### Finite injective dimension

A complex of R-modules has finite injective dimension if it is quasi-isomorphic to a bounded complex of injective R-modules. For a sheaf complex the locally finite condition requires this on affine neighborhoods, allowing bounds to vary unless a uniform bound is imposed explicitly.

Built on: Derived category.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchemeAndStackFoundations §2.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations).  
Status of the work: planned for DerivedModuleAlgebra, after §0.I.1.  
Needed by 1 paper (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Finite injective dimension (dualizing complexes, imposed locally on affine opens)

### Finite set-theoretic equivalence relation

A set-theoretic equivalence relation on an algebraic space X over S is a pair R⇉X for which R(Ω)→X(Ω)×X(Ω) is injective with equivalence-relation image for every algebraically closed field Ω over S. It is finite if both projections are finite; this pointwise definition does not require the functor R→X×_S X to be a monomorphism on nonreduced test schemes.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SchemeAndStackFoundations, after §1.17.  
Needed by 1 paper (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Finite set-theoretic equivalence relation (general)

### Finite Tor dimension

Also: Finite Tor amplitude.  
A complex M of modules over a ring or ringed site has Tor amplitude in [a,b] if for every module N concentrated in degree zero, H^i(M⊗^L N)=0 for i outside [a,b]. It has finite Tor dimension if some such finite interval works; a locally finite version allows intervals to vary over an open cover and must be distinguished from a uniform bound.

Built on: Derived tensor product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (same); [EtaleCohomologyFoundations §F.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [DerivedModuleAlgebra §1.E.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (narrower).  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Finite Tor dimension (uniform amplitude for étale Λ-complexes)

### Fitting support

Also: Fitting subscheme; Zeroth Fitting support.  
For a finitely presented sheaf F on a scheme X, its Fitting support is the closed subscheme defined by the zeroth Fitting ideal Fitt_0(F), generated locally by the n×n minors of a presentation O^m→O^n→F→0. It is independent of the presentation, has underlying set Supp F, and commutes with base change; for a pure one-dimensional sheaf on a smooth surface it is an effective Cartier divisor whose multiplicities are the generic lengths.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PhiGammaModulesAndIwasawaCohomology §7.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PhiGammaModulesAndIwasawaCohomology).  
Status of the work: planned for SchemeAndStackFoundations, after §0.18.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Fitting support (pure one-dimensional sheaves on a smooth surface (P^2), effective divisor support)

### Fixed-point Floer homology

Also: Floer homology of a symplectomorphism; HF_*(φ).  
For a symplectomorphism φ of a symplectic manifold (here an exact symplectomorphism of a Liouville domain, identity near the boundary, extended to the completion with a small wrapping), HF_*(φ) is the homology of the complex generated by the fixed points of a nondegenerate Hamiltonian perturbation φ̌=φ∘ψ_H^1, with differential counting (mod 2, or with signs) isolated Floer trajectories modulo translation, graded by Conley–Zehnder indices using a grading. Well-definedness requires transversality, compactness, d²=0 and continuation invariance.

Built on: Floer trajectory; Conley–Zehnder index; Grading of a symplectic manifold; Abstract contact open book.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DGFloer §7.G](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower).  
Status of the work: planned for DGFloer, after §7.G.  
Needed by 1 paper (not checked):

- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Fixed-point Floer homology (F_2 coefficients, small negative slope, abstract contact open book)

### Fixed-point subscheme

For an automorphism γ of a scheme Y over S, the fixed-point functor is the equalizer of γ and id on Y-points. When the diagonal of Y/S is a closed immersion, it is the closed subscheme obtained by pulling the diagonal back along (id,γ):Y→Y×_S Y. For a group action the simultaneous equalizer defines the fixed-point functor, when representable; nilpotents are retained.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (same); [EtaleDualityAndPerverseSheaves §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [EtaleDualityAndPerverseSheaves §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [ReductiveGroupsPartII §RG2.0a.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Fixed-point subscheme (scheme-theoretic fixed loci of finite-order automorphisms)

### Flat cohomology

Also: Fppf cohomology.  
For a scheme X and an abelian fppf sheaf F, flat cohomology is H^i_fppf(X,F)=H^iRΓ(X_fppf,F). For animated affine schemes and a commutative group functor, use the D(Z)-valued fppf sheafification of its derived functor of points, whose evaluation may have negative cohomological degrees.

Built on: Animated ring; Derived flat topology; Derived global sections.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [SchemeAndStackFoundations §2.9a Cohomology on the big fppf site and fppf cohomology with supports](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [PurityForFlatCohomology §0.2 Flat cohomology with supports](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology); [PrismaticCohomologyPartIII §6.35 Flat cohomology of animated rings](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartIII) (narrower).  
Status of the work: defined in SchemeAndStackFoundations §2.9a.  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Flat cohomology (finite locally free commutative coefficients over ordinary and animated rings)

### Flat cohomology with support

Also: Fppf cohomology with supports.  
For a closed subset Z⊂X and U=X\Z, define RΓ_Z(X,F)=fib(RΓ_fppf(X,F)→RΓ_fppf(U,F)) and H^i_Z=H^iRΓ_Z. For an animated affine X=Spec A, Z lies in Spec π₀A and U is its derived open complement.

Built on: Animated ring; Derived category; Flat cohomology.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [SchemeAndStackFoundations §Cohomology with supports.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [PurityForFlatCohomology §0.2 Flat cohomology with supports](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology) (same); [PurityForFlatCohomology §3.2 Flat cohomology of animated rings with supports](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology) (wider).  
Status of the work: defined in SchemeAndStackFoundations.  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Flat cohomology with support (ordinary and animated support cohomology)

### Flat morphism of formal schemes

Also: flat formal scheme; flat formal O_k-scheme.  
A morphism of locally noetherian formal schemes is flat if the induced maps of local rings are flat; for adic morphisms Spf B→Spf A of noetherian adic rings this is flatness of B over A. A formal scheme over a discrete valuation ring O_k is flat if and only if its coordinate rings are π-torsion-free.

Built on: Formal scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AdicSpacesPartIII §R2.2 admissible formal schemes and admissible blow-ups, type (S) and `FS_C`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower); [AdicSpacesPartIII §R2.1 algebras topologically of finite presentation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower).  
Status of the work: planned for AdicSpacesPartIII, after §F0.4.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Flat formal scheme (formal schemes over a DVR O_k (torsion-freeness))

### Floor decomposed tropical curve

Also: floor; elevator; floor decomposition; floor diagram.  
A parametrized tropical curve h:Γ→R² is floor decomposed (for the vertical direction) if the x-component of the slope of every edge and leg is 0 or ±1. Its elevators are the non-contracted edges whose slope has x-component 0, and its floors are the connected components of Γ minus the interiors of all elevators that contain a non-contracted edge; the incidence of floors and elevators is recorded by a floor diagram.

Built on: Parametrized tropical curve.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic curves and their moduli: quasi-smooth derived stacks, compactified Jacobians and double ramification, stable quasimaps, Severi varieties and tropical plane curves, the prime form and real algebraic curves.  
Needed by 1 paper (not checked):

- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as Floor decomposed tropical curve (plane curves, floors and elevators for the horizontal projection)

### Flow on a graph

Also: integer flow; 1-chain; Flow(Γ); A-valued flow.  
For a finite graph Γ (loops and multiple edges allowed), let E⃗(Γ) be its set of oriented edges, each edge e having two orientations e,ē. A flow with values in an abelian group A is a function f:E⃗(Γ)→A with f(ē)=−f(e); flows form a group isomorphic to A^{E(Γ)} after choosing orientations, i.e. the 1-chains C_1(Γ;A).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [FreeGroupsAndLimitGroups §2.2a Finite cycle spaces and independent cycles](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups) (narrower); [ColemanIntegrationPartII §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ColemanIntegrationPartII).  
Status of the work: defined in ColemanIntegrationPartII §1.1.  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Flow on a graph (Z-valued flows, with Z/rZ and general abelian-group variants)

### Foliated discrepancy

Also: a(E,F,Δ); Discrepancy of a foliated pair.  
For a foliated pair (F,Δ) on X and a proper birational morphism π:Y→X from a normal variety, with pulled back foliation G=π^{−1}F, strict transform Δ_Y of Δ and K_G chosen with π_*K_G=K_F, write K_G+Δ_Y=π^*(K_F+Δ)+Σ_E a(E,F,Δ)E, the sum over π-exceptional prime divisors E. The number a(E,F,Δ) depends only on the divisorial valuation of E, not on π.

Built on: Foliated pair; Pulled back foliation; Birational morphism; Canonical divisor of a foliation; Prime divisor over a variety; Strict transform.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for AlgebraicFoliations, after §11.1.  
Needed by 1 paper (not checked):

- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Foliated discrepancy (general)

### Foliated pair

Also: Foliated log pair; (F,Δ).  
A foliated pair (F,Δ) on a normal variety X consists of a foliation F and an effective Q-divisor (or R-divisor) Δ such that K_F+Δ is Q-Cartier (resp. R-Cartier). For F=T_X it is a log pair (X,Δ).

Built on: Foliation; Canonical divisor of a foliation; Q-divisor; Rational Cartier divisor; Log pair.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Foliated pair (rank r, effective Q-boundary)

### Formal coherent sheaf

For a compatible tower of closed thickenings X_n, a formal coherent sheaf is a sequence of coherent sheaves F_n on X_n together with isomorphisms F_{n+1}|_{X_n}≅F_n satisfying compatibility. Its morphisms are compatible families of sheaf morphisms, so these objects form the categorical inverse limit of the coherent-sheaf categories.

Built on: Coherent sheaf; Infinitesimal neighborhood.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SchemeAndStackFoundations §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [AdicSpacesPartIII §Coherent modules on a locally noetherian formal scheme as compatible systems.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §4.8.  
Needed by 1 paper (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Inverse limit of coherent-sheaf categories (infinitesimal neighborhoods of a closed residual gerbe)

### Formal dg category

Also: Formality.  
A dg category A is formal if it is connected by a zigzag of quasi-equivalences to its cohomology category H^*(A) with zero differential and induced composition; equivalently its minimal A∞-model has vanishing higher compositions up to A∞-isomorphism.

Built on: Differential graded algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DGAInfinity §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (narrower).  
Status of the work: planned for DGAInfinity, after §3.4.  
Needed by 1 paper (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Formal dg category (full multi-object subcategory on a Σ-collection)

### Formal fiber

For a noetherian local ring (R,m) and q∈Spec R, the formal fiber at q is Spec(R̂⊗_R κ(q)), where R̂ is the m-adic completion. Formal fibers of a locally noetherian scheme are the formal fibers of its local rings.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §0.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, *Macaulayfication of Noetherian schemes*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Formal fiber (m-adic completion fibers of noetherian local rings)

### Formal gluing property

Also: Formal glueing property.  
A contravariant scheme functor F satisfies formal gluing if, for every ring map R→S and finitely generated ideal I⊂R with R/Iⁿ≅S/IⁿS for all n≥1, the natural map F(Spec R)→F(Spec S)×_{F(Spec S\V(IS))}F(Spec R\V(I)) is an equivalence. The fiber product is taken in the target category, homotopy coherently for infinity-category-valued F.

Built on: Cartesian square in an infinity category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArcTopologyAndDescent §8.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArcTopologyAndDescent) (same); [ArcTopologyAndDescent §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArcTopologyAndDescent) (same).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as Formal glueing property (all I-adic quotient isomorphisms without flatness or noetherianity)

### Formal group law

Also: Commutative formal group law; g-dimensional formal group law; Non-commutative formal group law (Nori).  
A formal group law of dimension g over a commutative ring R is a g-tuple F(X;Y)=(F_1,…,F_g) of power series in R[[X_1,…,X_g,Y_1,…,Y_g]] with F(X;0)=X=F(0;X) and F(F(X;Y);Z)=F(X;F(Y;Z)); it is commutative if F(X;Y)=F(Y;X), and inverses exist automatically. Nori's non-commutative variant takes F_i in completed power series where the X-variables do not commute among themselves (nor the Y's) but each X_i commutes with each Y_j, with the same unit and associativity identities.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.1.12 Commutative formal Lie groups, their dimension and `p`-divisibility](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (narrower); [HeightsRationalPointsAndObstructions §1.15a Integral commutative formal groups](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower).  
Status of the work: planned for FiniteFlatGroupsAndIntegralPadicHodgeTheory, after §R07.1.12.  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Formal group law (commutative g-dimensional over a field; also Nori's non-commutative variant)

### Formal microdifferential operator

Also: Sheaf of formal microdifferential operators; Ê_X.  
On the projective cotangent bundle P^*X of a complex manifold X, Ê_X is the sheaf of C-algebras whose local sections are formal total symbols P=Σ_{j≤m}p_j(x,ξ), p_j holomorphic and homogeneous of degree j in ξ, with arbitrarily many negative-degree terms and no growth condition; the product is the Leibniz rule P∘Q=Σ_α(1/α!)∂_ξ^αP·∂_x^αQ. The order filtration has associated graded the sheaf of homogeneous holomorphic functions; Ê_X(0) denotes the operators of order ≤0.

Built on: Projectivized cotangent bundle; D-module.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Formal microdifferential operator (formal version on P*X)

### Formal smoothing of a log space

Also: smoothing over C[[q]]; formal toric degeneration; divisorial deformation; compatible system of k-th order thickenings.  
For a log space X_0† over the standard log point, log smooth off a closed subset Z, a formal smoothing is a compatible system (X_k†)_{k≥0} of log spaces flat over S_k†=Spec(C[q]/q^{k+1})† and log smooth off Z, with X_k×_{S_k}S_{k−1}≅X_{k−1} compatibly with log structures and X_0† the given space. In Gross–Siebert's divisorial setting each X_k† is required to be locally isomorphic to the k-th order thickening of a local model.

Built on: Log structure; Local model of a toric degeneration; Complex analytic space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CrystallineCohomology, after §CR.5:log-algebra.4.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Smoothing over C[[q]] (k-th order thickenings kX† of 0X† over C[q]/q^{k+1}, locally isomorphic to local smoothing models)

### Formal WKB solution

Also: WKB solution; formal Airy function; Baker–Akhiezer function of a quantum curve.  
For a linear ODE in x with a small parameter ħ, such as (ħ²d²/dx²−Q(x))ψ=0 or P(x,ħd/dx)ψ=0, a formal WKB solution is a formal expression ψ=exp(S(x)/ħ)·Σ_{k≥0}ħ^kψ_k(x) with (multivalued) analytic coefficients, satisfying the equation order by order in ħ; S solves the leading (eikonal) equation and the ψ_k are fixed recursively through the Riccati equation for ψ′/ψ, up to normalization (e.g. Wronskian 1). For the Airy equation ħ²ψ″=xψ the two solutions are exp(∓(2/3)x^{3/2}/ħ)(x^{−1/4}/√2)Σc_k(∓ħ/((2/3)x^{3/2}))^k with c_k=(6k)!/(864^k(2k)!(3k)!).

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [BorelSummabilityAndResurgence §Beyond this roadmap (a roadmap for a roadmap; do not implement)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BorelSummabilityAndResurgence); [AsymptoticExpansions §10.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AsymptoticExpansions); [AsymptoticExpansions §11.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AsymptoticExpansions).  
Status of the work: planned for AsymptoticExpansions, after §11.4.  
Needed by 1 paper (not checked):

- [Bertrand Eynard, Elba Garcia-Failde, Alessandro Giacchetto, Paolo Gregori, Danilo Lewanski, *Resurgent large genus asymptotics of intersection numbers*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10037): as Formal WKB solution of the Airy equation (Airy, Bessel ((xħd/dx)²−x) and r-Airy ((ħd/dx)^r−x) equations, explicit series, Wronskian normalization)

### Free graded-commutative algebra

Also: free supercommutative algebra; SSym; graded symmetric algebra; superderivation.  
For a Z-graded (or Z/2-graded) vector space V over a field of characteristic 0, the free graded-commutative algebra SSym(V) is the quotient of the tensor algebra by vw−(−1)^{|v||w|}wv, i.e. Sym(V_even)⊗Λ(V_odd) with parity the degree mod 2; it is free among unital graded-commutative algebras, so every degree-preserving linear map on V extends uniquely to an algebra map and every degree-r map V→A extends uniquely to a superderivation D (D(vw)=D(v)w+(−1)^{r|v|}vD(w)). A completed version takes the product over degrees.

Built on: Graded exterior power.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [SymplecticFieldTheory §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory) (narrower); [RationalHomotopyModels §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RationalHomotopyModels) (narrower).  
Status of the work: planned for RationalHomotopyModels, after §1.1.  
Needed by 1 paper (not checked):

- [Arkadij Bojko, Woonam Lim, Miguel Moreira, *Virasoro constraints for moduli of sheaves and vertex algebras*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01245-5): as Free supercommutative algebra (SSym[C_•] of a Z-graded complex vector space, its degree completion SSym[[C^•]], superderivations and cap product)

### Free Lie algebra in a symmetric monoidal category

Also: free Lie algebra; free Lie algebra object; Free Lie algebra in a tensor category.  
In a Q-linear (idempotent-complete) symmetric monoidal additive category, a Lie algebra object is an object L with a map [,]:L⊗L→L satisfying antisymmetry [,]∘(1+σ)=0 and the Jacobi identity with the symmetry σ (Koszul signs for graded objects). The free Lie algebra on an object V is the left adjoint to the forgetful functor, realized as the Lie subobject of the tensor algebra T(V) generated by V; for N-graded V it is graded.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RationalHomotopyModels §5.1 DG Lie algebras](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RationalHomotopyModels) (narrower).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 1 paper (not checked):

- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Free Lie algebra in a tensor category (N-graded perverse sheaves on the disjoint union of moduli spaces with proper direct-sum convolution as tensor product)

### Free oriented cohomology theory

Also: Free theory; Coefficient-change theory Ω^*⊗_L A.  
Given a commutative graded ring A with a formal group law, i.e. a graded ring map L→A from the Lazard ring, the free theory is A^*(X)=Ω^*(X)⊗_L A, with pullbacks, products and push-forwards induced from algebraic cobordism; it is the universal oriented theory with that formal group law. Chow groups (additive law) and K_0[β^{±1}] (multiplicative law) are free theories by theorems of Levine–Morel.

Built on: Algebraic cobordism; Oriented cohomology theory.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §4.11.  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Free oriented cohomology theory (general coefficient ring classified by L→A)

### Free Poisson algebra

Also: Pois(x_1,…,x_n); Poisson operad; multilinear part of the free Poisson algebra.  
The free Poisson algebra on a vector space V is the symmetric algebra Sym(Lie(V)) on the free Lie algebra of V, with the bracket extended from Lie(V) as a biderivation. Its multilinear part in x_1,…,x_n, the arity-n space Pois(n) of the Poisson operad, has dimension n! and is spanned by products of Lie words using each x_i once; it is graded by the number of Lie-word factors.

Built on: Poisson algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 1 paper (not checked):

- [Sam Payne, Thomas Willwacher, *Weight 2 compactly supported cohomology of moduli spaces of curves*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0003): as Free Poisson algebra (multilinear parts Pois_k(x_1,…,x_n) with k Lie-word factors)

### Frobenius kernel of the Witt vector group scheme

Also: W[F]; Kernel of Frobenius on Witt vectors; G_a^♯ (in one convention).  
Over a field k of characteristic p, let W be the affine commutative ring scheme of p-typical Witt vectors, R↦W(R), with Frobenius endomorphism F (on F_p-algebras (a_0,a_1,…)↦(a_0^p,a_1^p,…)). W[F] is its kernel as a group scheme, W[F](R)={(a_i): a_i^p=0 for all i} with Witt vector addition; it is a commutative unipotent affine group scheme not of finite type, Cartier dual to the formal additive group Ĝ_a.

Built on: Unipotent group scheme; Cartier dual of an affine group scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PrismaticCohomologyPartII §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (wider); [AnalyticStacks §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStacks) (narrower).  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Frobenius kernel of the Witt vector group scheme (over a perfect field of characteristic p, notably p=2)

### Frobenius manifold

Also: Dubrovin–Frobenius manifold; Formal Frobenius manifold.  
A Frobenius manifold is a complex (or formal) manifold M with a flat nondegenerate symmetric metric η and a commutative associative product • on tangent spaces with η invariant (η(X•Y,Z)=η(X,Y•Z)) and structure constants given in flat coordinates by third derivatives of a potential, η(∂_i•∂_j,∂_k)=∂_i∂_j∂_kF. Dubrovin also requires a flat unit field and an Euler vector field; weaker conventions omit these. A point is semisimple if (T_pM,•) is a semisimple algebra.

Built on: Frobenius potential.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for a new roadmap: integrable hierarchies and cohomological field theories: the KP hierarchy and the Sato Grassmannian, Frobenius manifolds, Givental–Teleman actions and topological recursion.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Dubrovin–Frobenius manifold (formal neighbourhood or complex domain in V with constant η; unit not required to be flat; semisimple points)

### Frobenius nonsplitting ideal

Also: I_e; Splitting ideal I_e.  
For an F-finite noetherian local ring (R,m) of characteristic p and e≥1, I_e={r∈R : φ(F^e_*r)∈m for every R-linear φ:F^e_*R→R}; it is an ideal containing m^{[p^e]}, proper iff R is F-split. When the residue field is perfect, length_R(R/I_e) is the maximal rank of a free R-module direct summand of F^e_*R.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: singularities in positive and mixed characteristic: tight closure and F-singularities, big Cohen–Macaulay test ideals, BCM- and plus-rationality, and perfectoid purity.  
Needed by 1 paper (not checked):

- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as Frobenius nonsplitting ideal (F-finite local domains; encodes the free-summand count of R^{1/p^e})

### Frobenius potential

Also: Genus-zero primary potential; Prepotential; WDVV potential.  
For a CohFT (V,η,Ω), the genus-zero primary potential is the formal series F(t)=Σ_{n≥3}(1/n!)∫_{M̄_{0,n}}Ω_{0,n}(t,…,t) in linear coordinates t on V, defined up to polynomials of degree at most two; its third derivatives raised with η^{−1} define a commutative associative product on tangent spaces (the WDVV equations). More generally a Frobenius potential on a domain of a vector space with constant metric η is any function whose third derivatives satisfy WDVV.

Built on: Cohomological field theory; Integration over a proper Deligne–Mumford stack.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for a new roadmap: integrable hierarchies and cohomological field theories: the KP hierarchy and the Sato Grassmannian, Frobenius manifolds, Givental–Teleman actions and topological recursion.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Frobenius potential (genus-zero potential of a CohFT, formal or convergent)

### Frobenius twist functor

Also: Frobenius twist; Frobenius power functor; I^(r); F^q.  
Over a field k of characteristic p and q=p^r, the Frobenius twist I^(r) is the homogeneous strict polynomial functor of degree q given by V↦V^(r)=k⊗_{φ^r,k}V. For perfect k it is isomorphic to the subfunctor F^q of Sym^q with F^q(V)={v^q : v∈V} (a subspace), and it is the simple functor L_(q).

Built on: Polynomial functor; Symmetric power.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ModularSchurWeyl §Layer 2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularSchurWeyl); [LanglandsParameterStacks §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks); [ReductiveGroups §10C](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups).  
Status of the work: planned for ModularSchurWeyl, after Layer 2.  
Needed by 1 paper (not checked):

- [Claudiu Raicu, Keller VandeBogert, *Stable sheaf cohomology on flag varieties*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1071): as Frobenius power functor (subfunctor of Sym^q spanned by q-th powers, k algebraically closed)

### Fujiki constant

Also: Fujiki constant c_X.  
For an irreducible holomorphic symplectic manifold X of dimension 2n with Beauville–Bogomolov–Fujiki form q_X, the Fujiki constant is the unique positive rational number c_X with ∫_Xα^{2n}=c_Xq_X(α)^n for all α∈H^2(X); it depends on the normalization of q_X (primitive integral in the standard convention). For K3^[n]-type, c_X=(2n)!/(n!2^n), so c_X=3 for n=2.

Built on: Beauville–Bogomolov–Fujiki form; Irreducible holomorphic symplectic manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Olivier Debarre, Daniel Huybrechts, Emanuele Macrì, Claire Voisin, *Computing Riemann–Roch polynomials and classifying hyper-Kähler fourfolds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1016): as Fujiki constant (primitive integral normalization; 3 for K3^[2]-type)

### Fundamental set

For a discrete group Γ acting on X, a fundamental set in the finite-overlap convention is a subset F such that ΓF=X and {γ∈Γ:γF∩F≠∅} is finite. It need not contain exactly one representative of each orbit.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AdelicAlgebraicGroups §Siegel property.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups); [AdelicAlgebraicGroups §Triple domains are fundamental sets.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups).  
Status of the work: planned for AdelicAlgebraicGroups, after §3.6.  
Needed by 1 paper (not checked):

- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Fundamental set (semialgebraic finite-overlap sets in G/M)

### Fundamental solution of the quantum differential equation

For a descendant theory with pairing η, dual bases e_α,e^α and parameter τ, the normalized S-operator is S_τ(z)x=x+Σ_{α,k≥0}(1/k!)e_α⟨x/(z−ψ),e^α,τ,…,τ⟩_{0,k+2}, with the unstable identity term separated. The expansion at z=∞ defines its usual formal calibration; any other expansion or unstable convention is part of the specified theory.

Built on: Cotangent line class; Gromov–Witten invariant.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for AlgebraicGromovWittenTheory, after §9.4.  
Needed by 1 paper (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as S-matrix (S^M, S^Q and point-theory S matrices)

### Futaki invariant

Also: Donaldson–Futaki invariant; Log Futaki invariant; Futaki character.  
Originally a character on holomorphic vector fields of a Fano manifold obstructing Kähler–Einstein metrics; for a test configuration of a polarized variety the Donaldson–Futaki invariant is a normalized combination ±(b_0a_1−b_1a_0)/a_0^2 of the leading coefficients of dim H^0(X_0,L_0^k)=a_0k^n+a_1k^{n−1}+⋯ and of the total weight w_k=b_0k^{n+1}+b_1k^n+⋯ (sign conventions vary). For a log Fano cone (X,Δ,ξ) and a special test configuration with central fibre (X_0,Δ_0,ξ) and induced vector η, the log Futaki invariant is, up to a positive normalization, the derivative at t=0 of vol(wt_{ξ+tη′}) with η′=η−(A(η)/A(ξ))ξ, the sign chosen so that K-semistability means Fut≥0.

Built on: Test configuration; Volume of a valuation; Normalized volume of a valuation; Log discrepancy; Reeb vector; Log Fano cone singularity.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Futaki invariant (log Futaki invariant of special test configurations of log Fano cones via the derivative of volume; only its sign and vanishing are used)

### G-constellation

For a finite group G acting linearly on V=C^n, a G-constellation is a G-equivariant coherent sheaf (finite-dimensional C[V]-module) F on V whose underlying G-representation H⁰(F) is isomorphic to the regular representation C[G]; in particular dim H⁰(F)=|G|. Morphisms are G-equivariant module maps. Structure sheaves of G-clusters (G-invariant subschemes Z with H⁰(O_Z)≅C[G]) are examples.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [McKaySkewGroup §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/McKaySkewGroup) (narrower).  
Status of the work: planned for McKaySkewGroup, after §7.4.  
Needed by 1 paper (not checked):

- [Ryo Yamagishi, *Moduli of G-constellations and crepant resolutions II: The Craw–Ishii conjecture*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0028): as G-constellation (finite G⊂SL₃(C) acting on V=C³)

### Galois action on algebraic cycles

Also: Galois-invariant cycle class.  
For X over k and a Galois extension K/k, each σ∈Gal(K/k) induces an automorphism of X_K over X, and pushforward along it defines an action of Gal(K/k) on Z_*(X_K) that descends to Chow groups and to groups of cycles modulo algebraic equivalence. A class is Galois-invariant if it is fixed by every σ; a representative need not be invariant.

Built on: Group of cycles modulo algebraic equivalence; Chow functoriality.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §0.4.  
Needed by 1 paper (not checked):

- [János Kollár, Zhiyu Tian, *Stable maps of curves and algebraic equivalence of 1-cycles*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0045): as Galois-invariant cycle class (classes in A₁(X_K) fixed by Gal(K/k), invariance of the class only)

### Gauge form

For a smooth morphism X→S of pure relative dimension d, a gauge form is a nowhere-vanishing section of Ω_{X/S}^d, equivalently a trivialization of the relative canonical line bundle. On a smooth group scheme it is translation-invariant when every translation pulls it back to itself. Over a nonarchimedean local field a gauge form defines its absolute-value measure in analytic coordinates.

Built on: Dualizing sheaf; Measure from a pluricanonical form.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [TopologicalMirrorSymmetryForHitchinSystems §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower); [LogicAndDefinabilityInNumberTheory §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (narrower); [AdelicAlgebraicGroups §2.4 Gauge forms and Tamagawa normalization](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower).  
Status of the work: defined in TopologicalMirrorSymmetryForHitchinSystems §2.3.  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Gauge form (relative translation-invariant gauge forms in an abelian Hitchin system)

### Generalized cone complex

Also: Cone space.  
A generalized cone complex is the colimit (with its integral structure) of a finite diagram of rational polyhedral cones whose arrows are isomorphisms onto faces; unlike a cone complex, a cone may be glued to itself or to another cone along several face maps, so the indexing category need not be a poset. Equivalently: a collection of cones with face maps, closed under composition and identities, in which each face of each cone occurs exactly once up to the indexing.

Built on: Cone complex.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [ConeComplexesAndSubdivisions §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConeComplexesAndSubdivisions) (same).  
Status of the work: defined in ConeComplexesAndSubdivisions §6.1.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Cone space (cone spaces with multiple face identifications)

### Generalized Donaldson–Thomas invariant

Also: Joyce–Song invariant; Generalised DT invariant.  
For a Calabi–Yau threefold X, Gieseker stability and a class α, the Joyce–Song invariant is the rational number obtained by integrating ε(α) against the Behrend function: writing ε(α)=Σ_ia_i[Z_i×[Spec C/G_m]→M] with quasi-projective Z_i, it is −Σ_ia_iχ(Z_i,ρ_i^*ν_M), where ν_M is the Behrend function of the stack of coherent sheaves. It does not depend on the presentation, and equals Thomas's invariant χ(M^s_α,ν) when every semistable sheaf of class α is stable.

Built on: Joyce epsilon stack function; Behrend function; Weighted Euler characteristic; Calabi–Yau variety.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Donaldson–Thomas theory: Behrend functions and BPS sheaves.  
Needed by 1 paper (not checked):

- [S. Feyzbakhsh, R. P. Thomas, *Rank r DT theory from rank 0*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0050): as Generalized Donaldson–Thomas invariant (J(α) for Gieseker-semistable sheaves on a Calabi–Yau threefold)

### Generalized Springer correspondence

Also: Lusztig’s generalized Springer correspondence; Cuspidal local system; Cuspidal datum.  
For a connected reductive G over C (or an algebraically closed field of good characteristic), Lusztig’s bijection between pairs (O,E) of a nilpotent orbit and an irreducible G-equivariant local system on it (equivalently an irreducible representation of A_G(e)=Z_G(e)/Z_G(e)°) and the disjoint union, over G-conjugacy classes of cuspidal data (L,O_L,E_L) with L a Levi subgroup and E_L cuspidal, of the irreducible representations of N_G(L)/L. For the regular orbit, A_G(O_reg)=Z(G)/Z(G)°, so a character χ of it determines a Levi L_χ up to conjugacy.

Built on: Levi subgroup; Nilpotent cone; Centre of an algebraic group; Relative Weyl group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NilpotentOrbits, after §9.1.  
Needed by 1 paper (not checked):

- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Generalized Springer correspondence (regular nilpotent orbit and characters of Z(G)/Z(G)°)

### Generalized theta line bundle

Also: Theta line bundle; Determinant line bundle on a moduli space of bundles; Generalized theta divisor.  
On the moduli space SU_C(r,Λ) of (semi)stable rank-r bundles with fixed determinant on a smooth projective curve C of genus ≥2, the Picard group is infinite cyclic (Drezet–Narasimhan) and the theta line bundle θ is its ample generator. It is constructed as the inverse of the determinant of cohomology, (det Rπ_*(𝓔⊗π_C^*F))^{−1}, for a family 𝓔 and a vector bundle F with χ(E⊗F)=0, which descends to the moduli space; its sections are generalized theta functions.

Built on: Moduli space of stable vector bundles on a curve; Invertible sheaf; Relatively ample divisor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TopologicalMirrorSymmetryForHitchinSystems, after §3.1.  
Needed by 1 paper (not checked):

- [Jenia Tevelev, Sebastián Torres, *The BGMN conjecture via stable pairs*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0016): as Theta line bundle (ample generator of Pic(N)≅Z for N=SU_C(2,Λ), deg Λ odd)

### Generalized u-invariant

Also: Elman–Lam u-invariant; Torsion u-invariant.  
For a field K of characteristic different from two, the generalized u-invariant is the supremum of the dimensions of anisotropic quadratic forms whose signatures vanish at every ordering of K, with value infinity if unbounded. For nonreal fields the signature condition is empty and this is the usual u-invariant.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [RealSurfacePeriodIndex §0.6 The Elman–Lam u-invariant](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSurfacePeriodIndex).  
Status of the work: defined in RealSurfacePeriodIndex §0.6.  
Needed by 1 paper (not checked):

- [Olivier Benoist, *The period-index problem for real surfaces*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as u-invariant (signature-zero anisotropic quadratic forms, including real fields)

### Generated t-structure

Also: t-structure generated by a set of objects.  
In a triangulated category T with small coproducts, let A be a class of objects with ΣA⊂A, and let Coprod(A) be the smallest full subcategory containing A and closed under small coproducts and extensions. If (Coprod(A),(ΣCoprod(A))^⊥) is a t-structure (aisle T^{≤0}, coaisle T^{≥0}), it is the t-structure generated by A; an object G generates the t-structure with A={Σ^nG : n≥0}. Existence is not automatic; it holds when A is the closure under positive suspension of a set of compact objects.

Built on: Compact object.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings).  
Status of the work: planned for the new roadmap TriangulatedGenerationAndDecompositionsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Amnon Neeman, *Bounded $t$-structures on the category of perfect complexes*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a2): as Generated t-structure (generated by a class stable under positive suspension, or by one object)

### Generation time

Also: Generation time of an object; Triangulated generation stage; ⟨E⟩_k.  
In a triangulated category T and for an object E, let ⟨E⟩_0 be the smallest full subcategory containing E and closed under shifts, finite direct sums and direct summands, and ⟨E⟩_k the closure under direct summands of the objects occurring as cones of morphisms between objects of ⟨E⟩_{k−1} and ⟨E⟩_0 (extensions of one by the other). The generation time of E is the least k with ⟨E⟩_k=T, and ∞ if there is none.

Built on: Derived infinity-category.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap TriangulatedGenerationAndDecompositionsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Generation time (bounded derived categories of coherent sheaves on toric stacks; stages indexed from 0)

### Generic Newton class

For a family of isocrystals with G-structure on an irreducible base having Newton stratification, its generic Newton class is the class at the geometric generic point, equivalently the class on the dense open Newton stratum when it exists. For an Iwahori double coset IwI it is the unique maximal class among the classes meeting IwI, ordered by equal Kottwitz invariant and dominance of Newton points. Existence of this maximum or dense open stratum is a hypothesis or theorem in the relevant setting, not a definition for arbitrary subsets.

Built on: Newton stratum; Isocrystal with G-structure; Kottwitz invariant; Dominance order on coweights.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [HeckeStacksAndLocalShtukasPartII §4.2 Generic Newton class of an Iwahori cell](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukasPartII) (narrower).  
Status of the work: defined in HeckeStacksAndLocalShtukasPartII §4.2.  
Needed by 1 paper (not checked):

- [Xuhua He, *Cordial elements and dimensions of affine Deligne–Lusztig varieties*, Forum of Mathematics, Pi (2021)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A0F34FDF4105CBC68BD961812700E85E): as Generic Newton class (generic sigma-conjugacy class of an Iwahori double coset)

### Generic rank

Also: Generic X-rank; Subgeneric rank; X-rank.  
For a nondegenerate X⊂P^N, the X-rank of p∈P^N is the least r such that p lies in the span of r points of X; the generic rank is the least g with Sec_g(X)=P^N (the rank of a general point), and h is subgeneric if 1≤h<g.

Built on: Secant variety; Nondegenerate projective variety.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LowRankRandomizedAndTensorApproximation §Beyond this roadmap](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LowRankRandomizedAndTensorApproximation).  
Status of the work: planned for GenericDoublePointInterpolation, after §3.2.  
Needed by 1 paper (not checked):

- [Alex Massarenti, Massimiliano Mella, *Bronowski’s conjecture and the identifiability of projective varieties*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2023-0072): as Generic rank (Segre–Veronese varieties of perfect format)

### Generic semisimplicity of quantum cohomology

Also: semisimple quantum cohomology; generically semisimple Frobenius manifold.  
The quantum cohomology of X is generically semisimple if, at a generic parameter τ (over the fraction field of the formal coefficient ring and then its algebraic closure), the algebra (H^*(X),•_τ) is semisimple, i.e. a finite product of copies of that field. In a convergent setting this means the quantum product is semisimple on a dense open set of parameters.

Built on: Quantum cohomology.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for AlgebraicGromovWittenTheory, after §8.3.  
Needed by 1 paper (not checked):

- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Generic semisimplicity (big quantum cohomology of the base B)

### Generic stabilizer

Also: principal isotropy group; stabilizer in general position; generic stabilizer order.  
For an action of an algebraic group G on an irreducible variety X, a generic stabilizer exists if there is a dense open G-stable subset U⊂X all of whose points have conjugate stabilizers; their conjugacy class is the generic stabilizer, and when it is finite its order is the generic stabilizer order. In characteristic zero generic stabilizers exist for reductive groups acting on smooth affine varieties (Richardson); the compact-group analogue is the principal orbit type.

Built on: Group scheme action; Stabilizer group scheme.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [VirtualFundamentalClassPartII §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §1.14.  
Needed by 1 paper (not checked):

- [Gergely Bérczi, Frances Kirwan, *Moment maps and cohomology of non-reductive quotients*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01218-0): as Generic stabilizer order (order of the finite generic stabilizer of H and of its torus T^H on a dense open set; the correction n₀ is their ratio)

### Genus expansion

Also: Topological expansion; Genus expansion of a partition function; Free energy expansion.  
A formal partition function Z(ℏ;t) has a genus expansion if log Z=Σ_{g≥0}ℏ^{g−1}F_g(t) (some authors use ℏ^{2g−2}), each F_g a formal power series in the times, typically F_g=Σ_nF_{g,n}/n! with F_{g,n} homogeneous of degree n and symmetric in the time labels; Z is interpreted coefficientwise. Stable conventions keep only 2g−2+n>0, excluding unstable and constant terms.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicGromovWittenTheory, after §7.1.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Genus expansion (ℏ^{g−1} normalization, only stable (g,n) with n≥1, constant term one)

### Genus-one fibration

A genus-one fibration is a proper morphism f:S→B from a smooth proper surface to a smooth curve with f_*O_S=O_B and integral regular generic fiber of arithmetic genus one. It is elliptic when that generic fiber is smooth, and quasi-elliptic when it is geometrically a cuspidal rational curve; a section is not required.

Built on: Algebraic surface; Arithmetic genus.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NeronModelsAndSemistableAbelianVarietiesPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (same); [EnriquesSurfacesAndIntegralNonexistence §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfacesAndIntegralNonexistence) (narrower).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Genus-one fibration (elliptic genus-one fibrations, possibly without section)

### Geometric quotient by a finite equivalence relation

For a finite set-theoretic equivalence relation R⇉X, a finite geometric quotient is a finite morphism q:X→Y coequalizing the two projections, universal for invariant maps in the specified category of algebraic spaces, and with fibers on algebraically closed points exactly the R-equivalence classes. The ambient category is part of the definition; one may impose separated finite-type objects over a base as in the instance.

Built on: Finite set-theoretic equivalence relation.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchemeAndStackFoundations §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations).  
Status of the work: planned for SchemeAndStackFoundations, after §1.17.  
Needed by 1 paper (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Geometric quotient by a finite equivalence relation (general)

### Geometric Whittaker character

Also: Whittaker character; non-degenerate character of Bun_N^Ω; ψ:Bun_N^Ω→A¹.  
Let G be reductive with Borel B=TN and X a smooth projective curve, and let Bun_N^Ω be the stack of B-bundles whose induced T-bundle is ρ̌(Ω_X) (using a theta characteristic if needed). Projecting along N→N/[N,N]≅∏_{simple α}G_a gives Ω_X-torsors with classes in H¹(X,Ω_X); summing them and applying the Serre trace H¹(X,Ω_X)→k defines ψ:Bun_N^Ω→A¹, which depends on a pinning and is non-degenerate (nonzero on each simple-root component).

Built on: Moduli stack of principal bundles; Grothendieck trace; Moduli space of r-spin curves; Based root datum.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for EndoscopicTransferAndUnitaryTraceComparison, after §3.1.  
Needed by 1 paper (not checked):

- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Whittaker character (pinned, Ω-twisted unipotent bundles on a smooth projective curve)

### Geometrically indecomposable vector bundle

Also: Absolutely indecomposable vector bundle.  
A vector bundle E on a k-scheme X is indecomposable if it is nonzero and cannot be expressed as a direct sum of two nonzero vector bundles. It is geometrically indecomposable if its pullback to X over an algebraic closure of k is indecomposable. Indecomposability over k alone is weaker and does not suffice.

Built on: Vector bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CountingBundlesAndHallAlgebrasOfCurves §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (same).  
Needed by 1 paper (not checked):

- [Olivier Schiffmann, *Indecomposable vector bundles and stable Higgs bundles over smooth projective curves*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p06): as Geometrically indecomposable vector bundle (bundles on a finite-field curve indecomposable after algebraic closure)

### Geometrically rational surface

A geometrically rational surface over k is a proper geometrically integral surface whose base change to an algebraic closure of k is birational to P². This does not require the surface itself to be k-rational.

Built on: Algebraic surface.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [NeronModelsAndSemistableAbelianVarietiesPartII §4.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII); [WeilConjectures §7.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures).  
Status of the work: planned for EllipticSurfacesAndUniruledness, after §1.5.  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Geometrically rational surface (surfaces over nonclosed fields)

### Gevrey-1 series

Also: 1-Gevrey formal power series; Gevrey series of order 1.  
A formal power series Σφ_mħ^m is Gevrey-1 if |φ_m|≤CA^m m! for some constants C,A>0; equivalently its Borel transform has positive radius of convergence.

Built on: Borel transform.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [BorelSummabilityAndResurgence §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BorelSummabilityAndResurgence) (wider).  
Status of the work: defined in BorelSummabilityAndResurgence §1.1.  
Needed by 1 paper (not checked):

- [Bertrand Eynard, Elba Garcia-Failde, Alessandro Giacchetto, Paolo Gregori, Danilo Lewanski, *Resurgent large genus asymptotics of intersection numbers*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10037): as Gevrey-1 series (|φ_m|=O(m!a^{−m}))

### GIT chamber

Also: Stability chamber; Chamber of the GIT fan.  
For a reductive group acting on an affine (or projective-over-affine) variety, the real character space is divided by finitely many rational walls into GIT chambers: maximal open cones on which the semistable locus, hence the GIT quotient, is constant. A generic parameter lies in a chamber; replacing it by a rational, then integral, parameter in the same chamber does not change the quotient.

Built on: GIT semistable locus; King stability.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for SchemeAndStackFoundations, after §1.17.  
Needed by 1 paper (not checked):

- [Ryo Yamagishi, *Moduli of G-constellations and crepant resolutions II: The Craw–Ishii conjecture*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0028): as GIT chamber (chambers in the parameter space Θ for θ-stable G-constellations)

### GIT semistable locus

Also: χ-semistable locus; GIT stable locus.  
For a reductive group H acting on an affine variety Z and a character χ of H, the χ-semistable locus Z^{χ-ss} is the set of points z where some semi-invariant f∈C[Z] of weight χ^k, k>0, satisfies f(z)≠0. A χ-semistable point is χ-stable if its H-orbit is closed in Z^{χ-ss} and its stabilizer is finite (or, in King's convention for quiver moduli, finite modulo the generic stabilizer).

Built on: Affine GIT quotient.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CountingBundlesAndHallAlgebrasOfCurves §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §1.17.  
Needed by 1 paper (not checked):

- [Ryo Yamagishi, *Moduli of G-constellations and crepant resolutions II: The Craw–Ishii conjecture*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0028): as GIT stable locus (linear reductive group actions on affine varieties of modules)

### Givental symplectic loop space

Also: symplectic loop space; Givental symplectic space; Givental's loop space.  
For a Z/2-graded module H over a coefficient ring with a nondegenerate graded-symmetric pairing (·,·) (e.g. H=H^*(X) with the Poincaré pairing), the Givental space is ℋ=H((z^{-1})) with the symplectic form Ω(f,g)=Res_{z=0}(f(−z),g(z))dz, the residue being the coefficient of z^{-1}. It has the Lagrangian polarization ℋ_+=H[z], ℋ_−=z^{-1}H[[z^{-1}]], identifying ℋ with the cotangent space of ℋ_+.

Built on: Poincaré duality pairing; Lagrangian polarization.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for AlgebraicGromovWittenTheory, after §9.3.  
Needed by 1 paper (not checked):

- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Symplectic loop space (H=H^*(X;Ξ) with the graded Poincaré pairing, Laurent series in z^{-1})

### Gonality

The k-gonality of a smooth proper geometrically integral curve C over k is the least degree of a nonconstant k-morphism C→P¹_k. For an integral open or singular curve use the smooth projective model of its function field when available, and distinguish k-gonality from gonality after algebraic closure.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CanonicalModelsAndGonality §Normalizations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality) (same); [CanonicalModelsAndGonality §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality) (same); [CanonicalModelsAndGonality §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality) (same).  
Needed by 1 paper (not checked):

- [Benjamin Bakker, Jacob Tsimerman, *p-torsion monodromy representations of elliptic curves over geometric function fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p02): as Gonality (smooth curves and normalized projective completions of image curves)

### Good quotient

Also: Good categorical quotient; Seshadri good quotient; X//G.  
For a reductive group G acting on a scheme X of finite type over a field, a good quotient is a G-invariant, affine, surjective morphism π:X→Y with O_Y→(π_*O_X)^G an isomorphism such that π maps disjoint closed G-stable subsets to disjoint closed subsets (for reductive G the last condition follows from the others). It is a categorical quotient, hence unique up to unique isomorphism, written X//G; the affine GIT quotient is the affine case.

Built on: Reductive group; Affine morphism; Affine GIT quotient.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ArithmeticGaloisRepresentations §1.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower); [CountingBundlesAndHallAlgebrasOfCurves §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §1.17.  
Needed by 1 paper (not checked):

- [Lukas Braun, Daniel Greb, Kevin Langlois, Joaquín Moraga, *Reductive quotients of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01280-2): as Good quotient (reductive G acting on separated finite-type K-schemes)

### Gorenstein measure

Also: μ^Gor; motivic Gorenstein measure; Jacobian-type ideal J_{Y,m}.  
For an m-Gorenstein finite-type k-scheme Y of dimension d, let J_{Y,m} be the ideal sheaf with image((Ω^d_Y)^{⊗m}→ω_{Y,m})=J_{Y,m}·ω_{Y,m}. For a measurable D⊂L(Y), μ_Y^Gor(D)=∫_D L^{(1/m)ord_{J_{Y,m}}}dμ_Y∈M̂_k[L^{1/m}] when the integral converges (e.g. if the order is bounded on D, or Y is log terminal); for smooth Y it equals μ_Y.

Built on: Q-Gorenstein scheme; Motivic measure; Motivic integral; Order of an ideal along an arc.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Matthew Satriano, Jeremy Usatine, *Crepant resolutions of log-terminal singularities via Artin stacks*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0021): as Gorenstein measure (general)

### Graded category O

Also: Graded principal block; Koszul grading of category O.  
Graded category O is the graded lift of the principal block O_0 (Beilinson–Ginzburg–Soergel): finitely generated graded modules over the Koszul-graded algebra A=End(P)^{op}, P a projective generator of O_0, with a degree-forgetting functor to O_0≃mod-A and graded lifts of Verma, simple and projective modules. Graded Ext groups are computed there, and it is equivalent to a mixed (Frobenius-weight) category of B-orbit-constructible sheaves on the flag variety.

Built on: Principal block of category O; Derived category of mixed ℓ-adic complexes; Standard sheaf on a flag variety.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for LieHighestWeight, after §7.1.  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Graded principal block (internal grading fixed through Frobenius weights on Ext between standard sheaves on the flag variety over F̄_q)

### Graded exterior power

Also: exterior power with Koszul signs; super exterior power; exterior square of a graded vector space.  
For a Z-graded (or multigraded with a chosen parity) vector space U, the graded exterior power Λ^nU is the quotient of U^{⊗n} by the relations u⊗u′+(−1)^{|u||u′|}u′⊗u in adjacent positions, i.e. the sign-twisted coinvariants of S_n acting with Koszul signs; it inherits the total (multi)grading. On odd elements it behaves like a symmetric power.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DGAInfinity, after §0.1.  
Needed by 1 paper (not checked):

- [Sam Payne, Thomas Willwacher, *Weight 2 compactly supported cohomology of moduli spaces of curves*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0003): as Exterior square of a graded vector space (Λ^2 of the bigraded space ⊕W_0H_c^k(M_{g,1}), parity from k, bigrading by total genus and degree)

### Graded residue field

Also: graded reduction (Temkin); H̃(x); graded transcendence degree d(x).  
For a point x of a k-analytic space with completed residue field H(x), its graded reduction is the R-graded ring ⊕_{r}{f:v(f(x))≥r}/{f:v(f(x))>r} (computed on O_{X,x} or on H(x), with the same result); every nonzero homogeneous element is invertible, so it is a graded field over the graded reduction k̃ of k. The graded transcendence degree d(x) is the maximal size of a homogeneous family algebraically independent over k̃; it equals the transcendence degree of the residue field of H(x) over that of k plus the Q-rank of |H(x)^×|/|k^×|.

Built on: Berkovich analytic space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AlgebraicModuliForArithmeticGeometry §7.10.2 Nonarchimedean local models and étale quotients](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §0.15.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Graded residue field (general, with homogeneous polynomial relations)

### Grading of a symplectic manifold

Also: Seidel grading; Graded symplectic manifold; Graded symplectomorphism.  
A grading of a symplectic 2d-manifold M is a lift of its symplectic frame bundle to a principal bundle for the universal covering group of Sp(2d,R); it exists iff c_1(M)=0 and then corresponds to a homotopy class of nowhere-vanishing sections (trivializations) of the canonical line bundle. A graded symplectomorphism is a symplectomorphism with a lift of its action on frames to the graded bundle; gradings fix absolute integer Conley–Zehnder indices.

Built on: Symplectic frame bundle; Canonical bundle; First Chern class.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FukayaTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory); [FukayaTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory); [GaugeQuiltFieldTheory §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaugeQuiltFieldTheory).  
Status of the work: planned for FukayaTheory, after §1.1.  
Needed by 1 paper (not checked):

- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Grading of a symplectic manifold (integer grading, c_1=0)

### Grading operator

Also: Virasoro grading operator; l_0.  
For a target X of complex dimension D with H=H^*(X), let μ act on H^r by (r−D)/2 and let ρ be cup product with c_1(TX). On the Givental space the grading operator is l_0=z d/dz+1/2+μ+ρ/z, coefficients being treated as degree zero; a symplectic transformation M between two loop spaces respects the grading if l_0″=M l_0′ M^{-1}.

Built on: Givental symplectic loop space; Chern class; Cup product in sheaf cohomology.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integrable hierarchies and cohomological field theories: the KP hierarchy and the Sato Grassmannian, Frobenius manifolds, Givental–Teleman actions and topological recursion.  
Needed by 1 paper (not checked):

- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Grading operator (μ from half the cohomological degree measured from the middle; ρ=c_1(TX)∪)

### Grassmannian permutation

A permutation w∈S_n is k-Grassmannian if it has at most one descent, at position k: w(1)<⋯<w(k) and w(k+1)<⋯<w(n). These are the minimal-length representatives of the cosets of S_k×S_{n−k}, and they index the Schubert cells of Gr(k,n).

Built on: Minimal parabolic coset representative.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraData §3.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (wider); [KacMoody §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody) (wider).  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Grassmannian permutation (left convention: the conditions are imposed on w^{-1})

### Grothendieck duality functor

Also: Coherent duality functor; Serre–Grothendieck dual.  
For a scheme X with a dualizing complex ω^•_X (e.g. f^!k for X of finite type over a field k), the Grothendieck duality functor is D_X=RHom_X(−,ω^•_X) on D^b_coh(X), an anti-equivalence with D_X∘D_X≅id. Shift conventions vary: some sources use RHom(−,ω^•_X)[−dim X], so that D_X(O_X)=ω_X for X Cohen–Macaulay of pure dimension.

Built on: Dualizing complex; Derived Hom.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §2.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 1 paper (not checked):

- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Grothendieck duality functor (shifted convention D_X(A)=RHom(A,ω^•_X)[−dim X])

### Group of cycles modulo algebraic equivalence

Also: B_d(X); A_d(X); Griffiths-type quotient Z_d/alg.  
For a scheme X of finite type over a field, B_d(X)=Z_d(X)/Z_d(X)_alg is the group of d-dimensional cycles modulo algebraic equivalence; it is a quotient of the Chow group CH_d(X) and inherits proper pushforward and flat pullback.

Built on: Algebraic equivalence of cycles.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCycles §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (same).  
Needed by 1 paper (not checked):

- [János Kollár, Zhiyu Tian, *Stable maps of curves and algebraic equivalence of 1-cycles*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0045): as Group of cycles modulo algebraic equivalence (d=1 (one-cycles))
