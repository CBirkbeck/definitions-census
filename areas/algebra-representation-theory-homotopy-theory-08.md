# Algebra, representation theory & homotopy theory: definitions 701 to 800 of 1101

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Line field

Also: Grading structure; Graded surface.  
A line field on a surface S (possibly with marked points or punctures removed) is a continuous section of the projectivized tangent bundle P(TS), i.e. a continuous choice of an unoriented real tangent line at each point. A graded surface is a surface with a line field, used as grading structure for immersed curves and for Z-graded Fukaya categories of surfaces.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FukayaTheory, after §1.1.  
Needed by 1 paper (not checked):

- [Fabian Haiden, *3-d Calabi–Yau categories for Teichmüller theory*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0016): as Line field (on S∖M, as grading structure for immersed curves)

### Linear part of a quadratic functor

Also: Linear part; Λ_Q; Goodwillie linearization of a quadratic functor.  
For a quadratic functor Q:C^op→Sp with symmetric bilinear part B_Q, the linear part is the exact functor Λ_Q(X)=cofib(B_Q(X,X)_{hC₂}→Q(X)), the map being the canonical one from the homotopy orbits of the diagonal of the bilinear part. Q is recovered as the pullback of Λ_Q(X)→B_Q(X,X)^{tC₂}←B_Q(X,X)^{hC₂}, and this classification of quadratic functors by (B_Q,Λ_Q, Λ_Q→B_Q^{tC₂}) is unique up to equivalence.

Built on: Quadratic functor; Symmetric bilinear functor; Homotopy orbit; Tate construction; Homotopy cartesian square.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometryOfNumbersAndQuadraticArithmetic §6.8a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Status of the work: planned for HermitianKTheoryOfPoincareCategories, after §0.2.  
Needed by 1 paper (not checked):

- [Fabian Hebestreit, Wolfgang Steimle, Yonatan Harpaz, *Stable moduli spaces of Hermitian forms*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10032): as Linear part (general reduced quadratic functors on small stable ∞-categories)

### Linear reflection representation of a Coxeter group

Also: Geometric representation; Tits representation; Tits cone; Realization of W as a reflection group; Vinberg representation.  
For a Coxeter system (W,S), a linear reflection representation is a faithful representation W→GL(V) on a finite-dimensional real vector space in which each s∈S acts as a linear reflection, together with a W-invariant open convex cone Ω (the interior of the Tits cone) on which W acts properly discontinuously with a closed polyhedral-cone fundamental chamber bounded by the reflection hyperplanes. Tits' geometric representation on R^S, with B(e_s,e_t)=−cos(π/m_st) and s acting by v↦v−2B(e_s,v)e_s (Tits cone taken in the dual), is the standard example; spherical, Euclidean and hyperbolic types recover reflection actions on a sphere, an affine space and a hyperbolic space.

Built on: Real hyperbolic space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [KacMoody §2.1 Simple reflections and the Weyl group as a Coxeter group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody) (narrower); [KacMoody §2.2 Tits cone, dominant chamber and inversion sets](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody) (narrower).  
Status of the work: planned for RootSystems, after §1.5.  
Needed by 1 paper (not checked):

- [Thomas Haettel, Jingyin Huang, *New Garside structures and applications to Artin groups*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0062): as Linear reflection representation of a Coxeter group (faithful reflection representations with invariant cone, in spherical, Euclidean and hyperbolic types)

### Local character expansion

Also: Harish-Chandra–Howe local character expansion; Local character expansion coefficient; c_O(π); Germ expansion of a character.  
For an admissible representation π of a reductive p-adic group G (characteristic zero, or under suitable hypotheses in positive characteristic), there are unique constants c_O(π), indexed by the nilpotent G(F)-orbits O in g, such that Θ_π(exp X)=Σ_O c_O(π)μ̂_O(X) for regular semisimple X in a sufficiently small neighbourhood of 0, equivalently Θ_π(f)=Σ_O c_O(π)μ̂_O(f∘exp) for f supported near 1. The coefficients depend on the normalizations of the orbital measures, the additive character and the pairing.

Built on: Harish-Chandra character; Orbital integral; Fourier transform on a p-adic vector space; Nilpotent orbit; Matrix logarithm near the identity.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §2.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison).  
Status of the work: planned for SmoothRepresentationsOfLocalGroups, after §SR.0.4.  
Needed by 1 paper (not checked):

- [Cheng-Chiang Tsai, *Geometric wave-front set may not be a singleton*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1031): as Local character expansion coefficient (coefficients for p-adic U_7, with exp or the Cayley chart near 1)

### Local root number

For a local representation or Langlands parameter with a local epsilon factor and a fixed nontrivial additive character ψ, its local root number is ε(1/2,π,ψ)/|ε(1/2,π,ψ)|. In self-dual unitary settings this may be a sign, while in general it is a complex number of modulus one.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [ArtinRepresentations §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArtinRepresentations) (narrower).  
Status of the work: defined in ArtinRepresentations §2.4.  
Needed by 1 paper (not checked):

- [Paul D. Nelson, *Quantum variance on quaternion algebras, III*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.3): as Local root number (unitary PGL₂ local representation, sign at finite places)

### Local stable infinity-category

Also: L-local stable ∞-category; L-local category; Cat_perf^L.  
For a localization L of spectra (for example a Bousfield localization), a small idempotent-complete stable ∞-category C is L-local if all its mapping spectra map_C(X,Y) are L-local. The L-local ones form a full subcategory of Cat_perf.

Built on: Infinity-category of idempotent-complete stable infinity-categories; Mapping spectrum; Bousfield localization; Stable infinity-category; Idempotent completion.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for StableInfinityCategories, after §6.1.  
Needed by 1 paper (not checked):

- [Shay Ben-Moshe, Shachar Carmeli, Tomer Schlank, Lior Yanovski, *Descent and cyclotomic redshift for chromatically localized algebraic 𝐾-theory*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1052): as Local stable ∞-category (L=L_n^f (finite chromatic localization))

### Local system on a space

Also: Local system; ∞-categorical local system; Parametrized object; Local system of modules.  
For a space A (viewed as an ∞-groupoid) and an ∞-category C, a C-valued local system on A is a functor A→C; its global sections are lim_A and its colimit colim_A plays the role of homology. A local system of modules over an algebra-valued local system R:A→Alg(C) assigns to each point a an R(a)-module with coherent transport; for A=BG a local system is an object with a coherent G-action.

Built on: Spectrum with group action; Homotopy colimit; Module spectrum.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeneralizedCohomology §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Status of the work: planned for GeneralizedCohomology, after §2.11.  
Needed by 1 paper (not checked):

- [Tobias Barthel, Shachar Carmeli, Tomer M. Schlank, Lior Yanovski, *The Chromatic Fourier Transform*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.5): as Local system (local systems of objects and of modules over varying coefficients)

### Localization functor

Also: Reflective localization; Exact localization; Idempotent monad.  
A localization of a category or ∞-category C is an endofunctor L with a natural transformation η:id→L such that Lη and ηL:L→LL agree and are equivalences; equivalently L is the composite of the inclusion of a reflective full subcategory (the L-local objects) with its left adjoint. In the stable or triangulated setting L is exact, its acyclics are the X with LX≃0, and the local objects are those right orthogonal to all acyclics.

Built on: Stable infinity-category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §E0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (same); [EnhancedDerivedSheaves §E3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower); [BordismFormalGroups §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Gregory Arone, Tobias Barthel, Drew Heard, Beren Sanders, *The spectrum of excisive functors*, Inventiones mathematicae 241 (2025), no. 2](https://doi.org/10.1007/s00222-025-01338-9): as Localization (exact localizations of stable ∞-categories, with their acyclics)

### Localization of a ring spectrum at an element

Also: Inverting a homotopy element; R[x^{-1}]; Telescope localization of a ring spectrum.  
For an E_n-ring spectrum R with n≥2 (or x central) and x∈π_kR, the localization R[x^{−1}] is the R-algebra universal among those in which x becomes invertible; its underlying spectrum is the telescope colim(R→Σ^{−k}R→Σ^{−2k}R→⋯) of multiplication by x, so π_*R[x^{−1}]=(π_*R)[x^{−1}]. It is again an E_n-ring (E∞ if R is).

Built on: E-n ring spectrum; Telescope spectrum; Stable homotopy group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeneralizedCohomology §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Status of the work: planned for GeneralizedCohomology, after §2.8.  
Needed by 1 paper (not checked):

- [Hood Chatham, Jeremy Hahn, Allen Yuan, *Wilson spaces, snaith constructions, and elliptic orientations*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01239-3): as Localization of a ring spectrum at a homotopy element (E_n-rings, n≥2, and E∞-rings)

### Locally indicable group

A group is locally indicable if every nontrivial finitely generated subgroup admits a surjective homomorphism onto the infinite cyclic group Z.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorial group theory: Garside elements, automatic structures, Hopf properties and Boone–Higman embeddings.  
Needed by 1 paper (not checked):

- [Andrei Jaikin-Zapirain, Marco Linton, *On the coherence of one-relator groups and their group algebras*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.4): as Locally indicable group (general)

### Long root

Also: Short root; Long simple restricted root.  
In an irreducible reduced root system with a W-invariant inner product, either all roots have the same length or there are exactly two lengths; in the latter case (types B_n, C_n, F_4, G_2) the roots of greater length are long and the others short, and simple roots are classified accordingly. In a nonreduced system of type BC_n there are three root lengths and the convention must be stated.

Built on: Restricted root system; Simple root.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RootSystems §6.2 Positive invariant forms and squared lengths](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/RootSystems); [QuantumGroupsAtRootsOfUnity §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumGroupsAtRootsOfUnity).  
Status of the work: planned for RootSystems, after §6.2.  
Needed by 1 paper (not checked):

- [Olivier Guichard, Anna Wienhard, *Generalizing Lusztig’s total positivity*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01303-y): as Long root (restricted root systems, inner product from the Killing form; Θ the long simple roots)

### Loop category of a monoidal bicategory

Also: ΩC; Endomorphism category of the tensor unit; End_C(I).  
For a monoidal bicategory C with unit I, ΩC=End_C(I) is the category of 1-endomorphisms of I and 2-morphisms between them; composition and ⊠ give it a braided monoidal structure (Eckmann–Hilton), which is symmetric when C is braided.

Built on: Monoidal bicategory; Braided monoidal bicategory.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [VStackSheavesAndLisseCategoriesPartII §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategoriesPartII) (narrower).  
Status of the work: planned for Foams, after §3.1.  
Needed by 1 paper (not checked):

- [Theo Johnson-Freyd, David Reutter, *Minimal nondegenerate extensions*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1023): as Endomorphism category of the tensor unit (ΩZ(ΣB), identified with the Müger centre of B)

### Loop space

Also: Ω; Based loop space; ΩA.  
For a pointed space (A,a), its loop space ΩA is the space of loops based at a, equivalently the homotopy pullback *×_A*; concatenation makes it a grouplike E₁-space, and π_kΩA≅π_{k+1}(A,a). In a pointed ∞-category with pullbacks, ΩX=0×_X0.

Built on: Homotopy cartesian square.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicTopology §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (same); [EnhancedDerivedSheaves §E0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower); [EnhancedDerivedSheaves §E5:presentability.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Needed by 1 paper (not checked):

- [Tobias Barthel, Shachar Carmeli, Tomer M. Schlank, Lior Yanovski, *The Chromatic Fourier Transform*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.5): as Loop space (based loop spaces, including Ω(Ω^∞M))

### Lower central series of a Lie algebra

Also: Lower central series; Descending central series.  
For a Lie algebra g (or a graded or dg Lie algebra), the lower central series is L¹g=g and L^{n+1}g=[g,L^n g], the span of brackets. Each term is an ideal (a dg ideal in the dg case), and the series is descending.

Built on: Differential graded Lie algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ZagierConjecturePolylogarithms §3.9 Hodge correlators](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZagierConjecturePolylogarithms) (narrower).  
Status of the work: planned for RationalHomotopyModels, after §5.1.  
Needed by 1 paper (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Lower central series (ordinary and dg Lie algebras, indexed from L¹g=g)

### Lower unitriangular matrix

Also: Unitriangular matrix.  
A lower unitriangular matrix over a unital ring is a square matrix with all entries above the diagonal zero and every diagonal entry equal to one. In a block lower unitriangular matrix, the diagonal blocks are identity matrices and blocks above them vanish.

Tau Ceti roadmaps: roadmaps use it without defining it (four readings). Places: [ArithmeticInterpolationDeterminants §3.2 Unitriangular row changes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticInterpolationDeterminants).  
Status of the work: planned for ModularCharactersAndBlocks, after §2.4.  
Needed by 1 paper (not checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Unitriangular matrix (square distinguished submatrix of a potentially rectangular decomposition matrix)

### Lusztig a-invariant of a character

Also: Lusztig a-invariant; a-value.  
For an irreducible representation E of a finite Weyl group with equal-parameter generic degree D_E(t), the character a-invariant a(E) is the smallest exponent of t occurring with nonzero coefficient in D_E(t). Equivalently it is its valuation at t=0 in this normalization.

Built on: Generic degree.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Lusztig a-invariant (general)

### Lusztig canonical basis

Also: Canonical basis of V^λ; Lower global basis; Global crystal basis; V^λ(R).  
For a symmetrizable Kac–Moody datum, Lusztig's canonical basis (equivalently Kashiwara's lower global basis) is a distinguished Z[q^{±1}]-basis of the integral form of U_q^−(g), characterized by bar-invariance and a triangularity (crystal) condition, whose non-zero images u↦u·v_λ form a basis of the integral form of each irreducible integrable highest weight module V_q(λ). Specializing at q=1 gives a basis of V^λ, whose real span V^λ(R) is a real form.

Built on: Quantized enveloping algebra; Integrable highest weight module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [KacMoodyPartII §5.1 Balanced triples](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoodyPartII) (narrower); [KacMoodyPartII §6.3 Bar-unitriangularity, integrality of the global basis, and Lusztig's normalization](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoodyPartII); [KacMoodyPartII §6.4 The integral comparison with Lusztig's divided-power form](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoodyPartII).  
Status of the work: defined in KacMoodyPartII §6.3.  
Needed by 1 paper (not checked):

- [Huanchen Bao, Xuhua He, *Product structure and regularity theorem for totally nonnegative flag varieties*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01256-2): as Canonical basis (specialization at q=1 in V^λ, used for a real form and a Euclidean norm)

### Lusztig canonical quotient

Also: Canonical quotient; Abar_Fcal.  
For a special unipotent class O attached to a Weyl-group family F and u∈O, let A_G(u) be the component group of its centralizer. Lusztig’s canonical quotient for F is A_G(u) divided by the intersection of kernels of those irreducible representations ψ of A_G(u) whose Springer pair (O,ψ) corresponds to a Weyl representation in F.

Built on: Centralizer component group; Lusztig family of Weyl-group representations; Special unipotent class; Springer correspondence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NilpotentOrbits, after §9.1.  
Needed by 1 paper (not checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Lusztig canonical quotient (canonical quotient of a Frobenius-stable special family)

### Lusztig family of Weyl-group representations

Also: Lusztig family; Family of Weyl-group characters.  
Lusztig families partition Irr(W) recursively, starting with the singleton family for the trivial group. Generate an equivalence relation by connecting E,E′ when they occur with unchanged a-value in induction from two members of one family of a common proper standard parabolic subgroup, and also allowing this condition for E⊗sgn and E′⊗sgn; its equivalence classes are the families.

Built on: Weyl group; a-truncated induction.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Lusztig family (equal-parameter finite Weyl group, F-stable families)

### Lusztig parameter set

Also: M(A); Conjugacy-class character pair.  
For a finite group A, M(A) is the set of A-conjugacy classes of pairs (a,ψ), where a∈A and ψ is an irreducible character of C_A(a), with conjugation transporting the character. For an automorphism F of A, the twisted version uses elements aF in the coset A·F of A⋊⟨F⟩ and irreducible characters of their centralizers in A, again modulo A-conjugation.

Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [HopfBraidingAndDoubles §Actual centralizer-induced modules](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HopfBraidingAndDoubles); [QuasiHopfAlgebrasAndTwists §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuasiHopfAlgebrasAndTwists).  
Status of the work: planned for HopfBraidingAndDoubles.  
Needed by 1 paper (not checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Lusztig parameter set (canonical quotient of a unipotent family, with possible Frobenius twist)

### Lusztig–Vogan bijection

Also: Lusztig–Vogan correspondence; Θ_LV.  
For a connected reductive group G over an algebraically closed field of characteristic zero (or of good positive characteristic), the Lusztig–Vogan bijection matches dominant weights λ with pairs (O,V) of a nilpotent orbit O and an irreducible representation V of the reductive part of the centralizer of a point of O. Following Bezrukavnikov, λ corresponds to (O,V) when the image of the canonical map Δ_λ→∇_λ in the perverse-coherent heart on the nilpotent cone is IC(O,V).

Built on: Perverse-coherent t-structure; Perverse-coherent intersection cohomology complex; Nilpotent orbit; Springer resolution; Associated bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NilpotentOrbits, after §7.1.  
Needed by 1 paper (not checked):

- [Pramod N. Achar, William Hardesty, *Silting complexes of coherent sheaves and the Humphreys conjecture*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0060): as Lusztig–Vogan bijection (normalization with no grading shift; tilting-bundle labels)

### Lyndon word

Also: Lyndon–Shirshov word; Standard word.  
Over a totally ordered alphabet, a Lyndon word is a nonempty word strictly smaller in lexicographic order than each of its nontrivial cyclic rotations (equivalently, than each of its proper suffixes); in particular it is primitive. Lyndon words with prescribed letter multiplicities index a basis of the corresponding multigraded part of the free Lie algebra.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CombinatoricsOfWords §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatoricsOfWords) (same).  
Needed by 1 paper (not checked):

- [D. Lukas B. Brantner, Akhil Mathew, *Deformation theory and partition Lie algebras*, Acta Mathematica 235 (2025), no. 1](https://doi.org/10.4310/acta.2025.v235.n1.a1): as Lyndon word (words in x₁<⋯<x_m with prescribed multiplicities (n₁,…,n_m))

### Magical sl2-triple

Also: magical triple.  
Let (f,h,e) be an sl₂-triple in a complex semisimple Lie algebra, with g=⊕_{j≥0}W_j its isotypic decomposition and V_j the highest-weight subspace of W_j. Define a linear involution σ to be +1 on W₀ and (−1)^{k+1} on (ad f)^k V_j for j>0; the triple is magical when σ is a Lie algebra automorphism.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NilpotentOrbits, after §2.2.  
Needed by 1 paper (not checked):

- [Steven Bradlow, Brian Collier, Oscar García-Prada, Peter B. Gothen, André Oliveira, *A general Cayley correspondence and higher rank Teichmüller spaces*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.1): as Magical sl2-triple (complex simple Lie algebra)

### Mass of a Lipschitz chain

Also: Mass.  
For a finite Lipschitz chain α=Σ_i c_iσ_i written with distinct simplices and nonzero integer coefficients, mass(α)=Σ_i |c_i|vol_d(σ_i). Identical parametrized simplices are combined first, but different simplices are not cancelled merely because their images overlap.

Built on: Parametrized volume; Singular Lipschitz chain.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricCurrents §G3a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (same); [CalibratedGeometry §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Enrico Leuzinger and Robert Young, *Filling functions of arithmetic groups*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.2): as Mass (general)

### Matrix logarithm near the identity

Also: Local logarithm; p-adic matrix logarithm; Exponential chart; Cayley chart.  
For a p-adic field F and a linear algebraic group G⊆GL_n, the series log g=Σ_{m≥1}(−1)^{m+1}(g−1)^m/m converges for g sufficiently close to 1 and gives a G-equivariant analytic isomorphism from a neighbourhood of 1 in G(F) onto a neighbourhood of 0 in g(F), inverse to the exponential. In character-expansion arguments it may be replaced by other equivariant charts such as the inverse Cayley transform g↦2(g−1)(g+1)^{−1}.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [HermitianFormsAndLattices §2.5 Compactness, strong approximation and rescaling](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower).  
Status of the work: defined in HermitianFormsAndLattices §2.5.  
Needed by 1 paper (not checked):

- [Cheng-Chiang Tsai, *Geometric wave-front set may not be a singleton*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1031): as Local logarithm (inverse of the p-adic exponential on U_7 near 1, or the inverse Cayley chart)

### Maximal extendibility

Also: Maximal extendibility with respect to X ⊴ A; Extension map.  
For finite groups X ⊴ A and an A-stable subset T ⊆ Irr(X), maximal extendibility holds for T with respect to X ⊴ A if every χ ∈ T extends to its stabilizer A_χ. An extension map is a choice of such extensions, often required to be equivariant under a further group of automorphisms.

Built on: Extension of a character; Automorphism action on characters and blocks.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for InductionRestriction, after §7.5.  
Needed by 1 paper (not checked):

- [Marc Cabanes, Britta Späth, *The McKay Conjecture on character degrees*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.5): as Maximal extendibility (general)

### Maximal isotypic quotient

For an irreducible representation π and a representation V in a setting where the quotient is π-isotypic, the maximal π-isotypic quotient is V divided by the intersection of kernels of all equivariant maps V→π. It is universal among π-isotypic quotients and, for admissible smooth representations with End_G(π)=C in the theta-correspondence setting, has the form π⊗M with M its multiplicity space.

Tau Ceti roadmaps: roadmaps use it without defining it (four readings). Places: [MetaplecticAutomorphicForms §3.4 Big theta module](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms); [ExceptionalThetaCorrespondencesForG2 §2.5 Exceptional big and small theta modules](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExceptionalThetaCorrespondencesForG2); [LocallyAnalyticDistributionsPartII §3.10 Microlocalisation preserves W-isotypic quotients](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticDistributionsPartII).  
Status of the work: planned for SmoothRepresentationsOfLocalGroups, after §SR.0.4.  
Needed by 1 paper (not checked):

- [Wee Teck Gan, Gordan Savin, *Howe duality and dichotomy for exceptional theta correspondences*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/232-1): as Maximal isotypic quotient (quotients of an ambient representation with a commuting second group action)

### Maximal split central torus

The maximal split central torus of a reductive k-group G is the largest k-split subtorus of its center. It is uniquely determined and its cocharacter space provides the central translation directions in the enlarged building over a local field.

Built on: Cocharacter.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [SmoothRepresentationsOfLocalGroups §SR.3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower); [AdelicAlgebraicGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower).  
Status of the work: defined in SmoothRepresentationsOfLocalGroups §SR.3.3.  
Needed by 1 paper (not checked):

- [Jessica Fintzen, *Types for tame p-adic groups*, Annals of Mathematics 193 (2021), no. 1](https://annals.math.princeton.edu/2021/193-1/p04): as Maximal split central torus (centers of twisted Levi subgroups)

### Measurable cocycle

For a measurable right action of Γ on (X,ν) and a measurable group H, an H-valued cocycle is a measurable function c with c(e,x)=1 and c(γδ,x)=c(δ,x·γ)c(γ,x) almost everywhere. The convention gives the skew product (x,y)·γ=(x·γ,c(γ,x)y) when H acts on Y on the left.

Built on: Measure-preserving automorphism.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SpecialFunctionsGroupModels §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsGroupModels) (narrower).  
Status of the work: planned for ClassicalErgodicTheory, after §0.8.  
Needed by 1 paper (not checked):

- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Measurable cocycle (Aut(Y,η)-valued cocycle for a discrete group)

### Measurable conjugacy of actions

Also: Measurable conjugacy; Measurable isomorphism of actions.  
Two measured group actions are measurably conjugate if there is an invertible measure-space isomorphism modulo null sets intertwining the actions almost everywhere for each group element. If only measure classes rather than measures are prescribed, use a nonsingular isomorphism instead and state that convention.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalErgodicTheory §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (same).  
Needed by 1 paper (not checked):

- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Measurable conjugacy (measure-preserving isomorphism of measured actions)

### Measurable field of Hilbert spaces

Also: Measurable family of Hilbert spaces.  
A measurable field of Hilbert spaces over a measure space X is a family (H_x) of separable Hilbert spaces with a vector space M of sections such that x↦⟨s(x),t(x)⟩ is measurable for s,t∈M, any section whose inner products with all elements of M are measurable lies in M, and a countable subset of M is fibrewise dense. A field of bounded operators is measurable if it preserves measurable sections.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [OperatorAlgebraDynamics §D5.Fields](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (narrower).  
Status of the work: planned for VonNeumannAlgebras, after §V4.0.Fields.  
Needed by 1 paper (not checked):

- [Benjamin Harris, Yoshiki Oshima, *On the asymptotic support of Plancherel measures for homogeneous spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0061): as Measurable field of Hilbert spaces (general)

### Measure-preserving automorphism

A measure-preserving automorphism of a standard probability space (Y,η) is an invertible measurable transformation modulo null sets preserving η, with transformations identified almost everywhere. These form the group Aut(Y,η) under composition, equipped with the usual weak topology or its standard Borel structure.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ClassicalErgodicTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Status of the work: planned for ClassicalErgodicTheory, after §0.2.  
Needed by 1 paper (not checked):

- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Measure-preserving automorphism (general)

### Meromorphic quadratic differential

Also: Quadratic differential; GMN differential.  
On a Riemann surface S, a meromorphic quadratic differential is a meromorphic section φ of K_S^{⊗2}; locally φ = f(z)dz² with f meromorphic, and under a coordinate change f(z) = g(w(z))·w′(z)². Its zeros and poles have orders. The input's case has only simple zeros and simple poles.

Built on: Canonical bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ArithmeticDynamics §3.16 Rational quadratic differentials on the complex plane](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Status of the work: planned for TeichmullerGeometry, after §7.5.  
Needed by 1 paper (not checked):

- [Fabian Haiden, *3-d Calabi–Yau categories for Teichmüller theory*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0016): as Meromorphic quadratic differential (simple zeros and simple poles)

### Metaplectic covering group

Also: Metaplectic cover; Brylinski–Deligne cover; n-fold cover of a p-adic group; Matsumoto central extension.  
Let G be a split simply connected semisimple group over a local field F containing μ_n, and Q a Weyl-invariant integer-valued quadratic form on the cocharacter lattice with associated bilinear form B. The n-fold metaplectic cover is the central extension 1 → μ_n → G~ → G(F) → 1 obtained by pushing Matsumoto's universal (K_2-valued Steinberg) central extension of G(F) out along the n-th Hilbert symbol raised to the powers dictated by Q; in Steinberg generators the root-subgroup lifts satisfy the Chevalley relations and the torus lifts satisfy h_α(s)h_α(t) = h_α(st)(s,t)_n^{Q(α∨)}, with torus commutators given by B. Brylinski–Deligne extend this to reductive groups via central extensions by K_2.

Built on: Hilbert symbol; Simply connected almost simple algebraic group; Chevalley generators; Root datum.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MetaplecticAutomorphicForms §2.4b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower).  
Status of the work: planned for MetaplecticAutomorphicForms, after §2.4c.  
Needed by 1 paper (not checked):

- [Valentin Buciumas, Manish M. Patnaik, *Metaplectic covers of p-adic groups and quantum groups at roots of unity*, Duke Mathematical Journal 174 (2025), no. 16](https://doi.org/10.1215/00127094-2025-0022): as Metaplectic cover (n-fold cover of a split simply connected simple group over a nonarchimedean local field with q ≡ 1 mod 2n, via the tame Hilbert symbol, with tame splittings over G(O))

### Microlocal lift of an automorphic eigenfunction

Also: Microlocal lift; Zelditch lift.  
In the spherical unitary principal series of PGL₂(R), choose a unit weight-zero vector φ₀, put s=1/2+it with t>0, and choose weight vectors by iXφ_q=(s+q)φ_{q+1} and iYφ_q=(s−q)φ_{q−1}. The Zelditch microlocal lift is the functional μ_π(Ψ)=Σ_q⟨φ₀Ψ,φ_q⟩ on smooth K-finite observables, with the sum finite by K-type considerations.

Built on: Hecke–Maass cusp form; K-type; Raising and lowering operator.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups, after §8.1.  
Needed by 1 paper (not checked):

- [Paul D. Nelson, *Quantum variance on quaternion algebras, III*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.3): as Microlocal lift (principal-series microlocal lift with λ_π=−t²)

### Milnor–Witt K-theory

Also: K^MW_*(F); Milnor–Witt K-theory of a field.  
For a field F, K^MW_*(F) is the Z-graded associative ring generated by symbols [a] (a ∈ F^×) in degree 1 and η in degree −1, subject to [a][1−a] = 0 (a ≠ 0,1), [ab] = [a]+[b]+η[a][b], η[a] = [a]η and η(2+η[−1]) = 0. By Morel's theorem K^MW_n(F) ≅ [1, Σ^{n,n}1]_{SH(F)}, so the 0-line of the motivic sphere is Milnor–Witt K-theory, and every π_{*,*}E is a K^MW-module.

Built on: Milnor K-theory; Motivic stable homotopy group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for QuadraticFormInvariantsPartII, after §3.2.  
Needed by 1 paper (not checked):

- [Oliver Röndigs, Markus Spitzweck, Paul Arne Østvær, *The second stable homotopy groups of motivic spheres*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0023): as Milnor–Witt K-theory of a field (fields; module structure on the lines of the sphere and kq)

### Minimal groupoid

Also: Minimal étale groupoid.  
A topological groupoid G is minimal if every orbit G·x = r(s⁻¹(x)) is dense in G^(0), equivalently G^(0) has no closed invariant subsets other than ∅ and G^(0). For a transformation groupoid Γ ⋉ X this is minimality of the action.

Built on: Topological groupoid.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [OperatorAlgebraDynamics §D6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics).  
Status of the work: planned for LieGroupoidsPoisson, after §G0.0.  
Needed by 1 paper (not checked):

- [Xin Li, *Ample Groupoids, Topological Full groups, Algebraic K-theory Spectra and Infinite Loop Spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.31): as Minimal groupoid (general)

### Minimal Kac–Moody group

Also: Split minimal Kac–Moody group; Tits' constructive functor; Kac–Peterson group; Kac–Moody group over a field.  
For a Kac–Moody root datum D and a field k, Tits' (split, minimal) Kac–Moody group G_D(k) is the group generated by the torus T(k)=Y⊗k^× and root subgroups U_{±α_i}≅(k,+), i∈I, subject to Tits' relations, equivalently the value at k of Tits' constructive functor. It comes with a pinning x_i:k→U_{α_i}, y_i:k→U_{−α_i} such that upper and lower unitriangular matrices and diag(b,b^{−1})↦α_i^∨(b) define homomorphisms SL_2(k)→G, and with subgroups U^± generated by the positive (resp. negative) real root subgroups; for a finite-type datum that is the based root datum of a split reductive group it recovers the k-points of that group.

Built on: Kac–Moody root datum.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [KacMoody §7.1 The minimal split Kac–Moody group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody) (narrower).  
Status of the work: planned for KacMoody, after §7.1.  
Needed by 1 paper (not checked):

- [Huanchen Bao, Xuhua He, *Product structure and regularity theorem for totally nonnegative flag varieties*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01256-2): as Minimal Kac–Moody group (over R (with complex points also used), pinned; U^± and an adjoint-type auxiliary group)

### Minimal length double coset representative

Also: Minimal double-coset representative; Shortest double coset representative; w_λ.  
For a Coxeter group (or an extended affine Weyl group) W with standard parabolic subgroups W_I and W_J, each double coset W_I w W_J contains a unique element of minimal length, characterized as the element that is minimal in both W_I w and w W_J. For the extended affine Weyl group with I=J the finite Weyl group, the double coset W t_λ W depends only on the W-orbit of λ and its minimal element is written w_λ.

Built on: Extended affine Weyl group; Weyl group.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (four readings). Places: [ReductiveGroupsPartII §RG2.4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Status of the work: defined in ReductiveGroupsPartII §RG2.4.2.  
Needed by 1 paper (not checked):

- [Pramod N. Achar, William Hardesty, *Silting complexes of coherent sheaves and the Humphreys conjecture*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0060): as Minimal double-coset representative (double cosets W t_λ W in the extended affine Weyl group)

### Minimal number of generators of a group

Also: Rank of a group; d(G).  
The rank d(G) of a group G is the least cardinality of a generating set. It is a nonnegative integer for finitely generated groups and an infinite cardinal otherwise.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FreeGroupsAndLimitGroups §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups); [FreeGroupsAndLimitGroups §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups).  
Status of the work: planned for FreeGroupsAndLimitGroups, after §2.11.  
Needed by 1 paper (not checked):

- [Andrei Jaikin-Zapirain, Marco Linton, *On the coherence of one-relator groups and their group algebras*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.4): as Rank of a group (finitely generated subgroups, with extended values for infinite generation)

### Minimal rational split Levi containing a semisimple element

Also: Minimal 1-split Levi associated to s.  
For a rational semisimple element s in a connected reductive group with Frobenius F, choose a maximal F-split torus S in C_G(s)⁰. The centralizer C_G(S) is a minimal 1-split Levi containing s, specified up to the rational conjugacy supplied by the choice of S.

Built on: Algebraic centralizer; Dual finite reductive group; Finite reductive group; Levi subgroup.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ReductiveGroups, after Layer 7b.  
Needed by 1 paper (not checked):

- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Minimal 1-split Levi associated to s (dual group Levi L₀*, then its dual L₀)

### Minimal resonant codimension

Also: r(G); r(g).  
For a real semisimple Lie algebra with restricted roots, the resonant codimension of a subalgebra saturated by coarse root spaces is the number of coarse root spaces not contained in it. The minimal resonant codimension is the minimum of this number over maximal proper standard parabolic subalgebras; if there are no such subalgebras one may leave the minimum undefined or adopt +∞.

Built on: Coarse restricted root; Standard parabolic subalgebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RealSemisimpleLieGroups, after §4.4.  
Needed by 1 paper (not checked):

- [Aaron Brown, David Fisher, Sebastian Hurtado, *Zimmer's conjecture: Subexponential growth, measure rigidity, and strong property (T)*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.1): as Minimal resonant codimension (noncompact semisimple groups, minimum over noncompact simple factors)

### Minimal vector of a positive definite quadratic form

Also: Minimal vectors M_Q; Shortest lattice vectors.  
For a positive definite real quadratic form Q on R^g, the minimal vectors are the nonzero λ∈Z^g at which Q attains its minimum over Z^g∖0; they form a finite set M_Q, closed under λ↦−λ.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LatticePackingsAndPerfectForms §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LatticePackingsAndPerfectForms) (same).  
Needed by 1 paper (not checked):

- [Francis Brown, *Bordifications of the moduli spaces of tropical curves and abelian varieties, and unstable cohomology of \(\mathrm{GL}_{g}(\mathbb{Z})\) and \(\mathrm{SL}_{g}(\mathbb{Z})\)*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01335-y): as Minimal vector of a quadratic form (standard lattice Z^g)

### Minimally ramified Galois deformation

Also: Minimally ramified deformation.  
Away from the coefficient prime, a minimally ramified deformation is a lift of a residual Galois representation satisfying the minimal inertial deformation condition: its prime-to-coefficient-characteristic inertial type is the canonical lift of the residual type, and its unipotent inertia part preserves the prescribed invariant submodule and its rank. In particular an unramified residual representation has unramified minimal lifts; determinant and exceptional residual-type restrictions are separate inputs.

Built on: Galois deformation; Unramified Galois representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocalGaloisDeformationRings §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (same); [GL2ModularityLiftingPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GL2ModularityLiftingPartII) (narrower).  
Needed by 1 paper (not checked):

- [Srikanth B. Iyengar, Chandrashekhar B. Khare, Jeffrey Manning, *Congruence modules and the Wiles-Lenstra-Diamond numerical criterion in higher codimensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/238-3): as Minimally ramified deformation (two-dimensional non-vexing local deformation condition cited in IKM §12.1)

### Modular functor

Also: C-extended modular functor; Modular functor (Bakalov–Kirillov).  
For a finite semisimple k-linear category C of labels, a C-extended modular functor assigns to each compact oriented extended surface Σ with boundary circles labelled by objects of C a finite-dimensional vector space τ(Σ;X_1,…,X_n), functorial in the labels and under homeomorphisms (hence carrying mapping class group actions), multiplicative under disjoint union, normalized on the sphere and discs, and with gluing isomorphisms τ(glued Σ)≅⊕_X τ(Σ;…,X,X^*,…) along boundary circles satisfying coherence axioms. Modular tensor categories give modular functors by the Reshetikhin–Turaev construction.

Built on: Fusion category.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quantum algebra and tensor categories: quantization of Lie bialgebras, monoidal bicategories and fusion 2-categories, Grothendieck–Verdier categories and modular functors.  
Needed by 1 paper (not checked):

- [Pavel Etingof, David Penneys, *Rigidity of non-negligible objects of moderate growth in braided categories*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10020): as Modular functor (Bakalov–Kirillov extended modular functors on a finite split semisimple category)

### Modular Lusztig series

Also: p-series and block associated to a semisimple element; E_ℓ(G,s); E₂(G,s).  
For a finite reductive group G^F, a prime ℓ distinct from the defining characteristic and a rational semisimple ℓ′-element s in the dual group, define E_ℓ(G^F,s)=⋃_t E(G^F,st), where t runs over ℓ-elements in the finite centralizer C_{G*}(s)^{F*}. A block is associated to s if all its ordinary irreducible characters belong to this union.

Built on: Block of a finite group; Dual finite reductive group; Rational Lusztig series.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DeligneLusztigTheory, after §1.8.  
Needed by 1 paper (not checked):

- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as p-series and block associated to a semisimple element (ℓ=2 and odd-order s)

### Modular reduction of a representation

Also: Modular reduction; ell-reduction; Decomposition map.  
For a finite group G and a splitting p-modular system (K,O,k), choose a G-stable full O-lattice in a finite-dimensional KG-module and reduce it modulo the maximal ideal of O. Its semisimplified kG-module, or its class in the Grothendieck group, is the modular reduction and is independent of the chosen lattice.

Built on: Splitting modular system.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularCharactersAndBlocks §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularCharactersAndBlocks) (wider); [ModularCharactersAndBlocks §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularCharactersAndBlocks) (wider); [ArithmeticGaloisDuality §R02.4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisDuality) (narrower).  
Needed by 1 paper (not checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Modular reduction (ordinary representations used to define decomposition numbers)

### Module over a linear category

Also: R-linear functor category; Mod-B; Hom_R(B^op, R-Mod); R-linear presheaf.  
For a commutative ring R and a small (or essentially small) R-linear category B, a right B-module is an R-linear functor B^op → R-Mod and a left B-module is an R-linear functor B → R-Mod; with natural transformations they form the abelian Grothendieck category Mod-B (resp. B-Mod), a full subcategory of the functor category. For B with one object this is the category of modules over its endomorphism ring.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NoncommutativeFlatness §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeFlatness) (wider); [ArtinAlgebras §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ArtinAlgebras) (narrower).  
Needed by 1 paper (not checked):

- [Amnon Neeman, *Triangulated categories with a single compact generator, and two Brown representability theorems*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01401-5): as Category of R-linear functors (Hom_R([T^c]^op, R-Mod) and Hom_R(T^b_c, R-Mod) for subcategories of an R-linear triangulated category)

### Moduli scheme of Langlands parameters

Also: Scheme of L-parameters; Langlands parameter scheme; Z^1(W_F^0/P_F^e,Ĝ); Cocycle scheme.  
For a p-adic field F, a pinned dual group Ĝ over Z[1/p] with W_F acting through a finite quotient, a discretization W_F^0 of the Weil group and an open subgroup P_F^e of wild inertia, Z^1(W_F^0/P_F^e,Ĝ) is the affine Z[1/p]-scheme representing R↦{1-cocycles W_F^0/P_F^e→Ĝ(R)}, with Ĝ acting by twisted conjugation. The same functor for a finitely generated group Γ with a map to the Weil quotient (e.g. a free group F_n, giving noncanonically Ĝ^n) is also representable.

Built on: Langlands dual group; Weil–Deligne representation; Twisted conjugation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (same); [LanglandsParameterStacks §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (narrower).  
Needed by 1 paper (not checked):

- [Jean-François Dat, David Helm, Robert Kurinczuk, Gilbert Moss, *Finiteness for Hecke algebras of 𝑝-adic groups*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1034): as Langlands parameter scheme (finite wild level e over Z[1/p], and cocycle schemes of free groups)

### Moduli space of stable maps

Also: Kontsevich moduli space; \bar M_{0,n}(X,β); Graph space; Evaluation map.  
For a smooth projective variety X, β ∈ H_2(X,Z) and n ≥ 0, the moduli space \bar M_{0,n}(X,β) parametrizes isomorphism classes of n-pointed genus-zero nodal curves with a map to X of class β having finite automorphism group (stability). It is a proper Deligne–Mumford stack with evaluation maps ev_j at the marked points (for homogeneous X such as G/B its coarse space is a normal projective variety with quotient singularities); graph spaces are \bar M_{0,n}(P^1×X,(1,β)).

Built on: Flag variety.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for AlgebraicGromovWittenTheory, after §3.4.  
Needed by 1 paper (not checked):

- [Syu Kato, *Loop structure on equivariant $K$-theory of semi-infinite flag manifolds*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.2): as Moduli space of genus zero stable maps (X = G/B, β ∈ Q^∨_+, coarse spaces and graph spaces with (G_m×H)-actions)

### Moduli space of tropical abelian varieties

Also: A^trop_g; Perfect cone compactification (tropical); LA^trop_g; D^perf_g.  
The moduli space of tropical principally polarized abelian varieties of dimension g is the generalized cone complex A^trop_g=P^rt_g/GL_g(Z) obtained by gluing the cones σ/Stab(σ) of an admissible decomposition (here the perfect cone decomposition), i.e. positive semi-definite forms with rational kernel up to GL_g(Z). Its link LA^trop_g is the quotient of the link of P^rt_g, the cone point removed and scaling divided out.

Built on: Perfect cone decomposition; Voronoi cone of a quadratic form; Rational closure of the positive definite cone.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ConeComplexesAndSubdivisions, after §6.1.  
Needed by 1 paper (not checked):

- [Francis Brown, *Bordifications of the moduli spaces of tropical curves and abelian varieties, and unstable cohomology of \(\mathrm{GL}_{g}(\mathbb{Z})\) and \(\mathrm{SL}_{g}(\mathbb{Z})\)*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01335-y): as Moduli space of tropical abelian varieties (perfect cone decomposition, presented as a functor from the category D^perf_g of perfect-cone classes to polyhedral linear configurations)

### Moduli stack of vector bundles

Also: Vect_n; BGL_n; Pic; Vect_∞; Stack of vector bundles.  
Vect_n is the (pre)stack on schemes sending X to the groupoid (∞-groupoid) of rank-n finite locally free O_X-modules and their isomorphisms; Vect = ⊔_n Vect_n and Pic = Vect_1. Vect_n ≃ BGL_n = [*/GL_n] and Pic ≃ BG_m; the stabilization Vect_∞ = colim(Vect_0 → Vect_1 → ⋯) along E ↦ E ⊕ O carries a direct-sum multiplication and maps to rank-zero K-theory by E ↦ [E] − [O^n].

Built on: Finite locally free sheaf; Quotient stack; Presheaf of spaces; Core of an ∞-category.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AlgebraicModuliForArithmeticGeometry §7.3 Picard stack carriers and algebraic representability inputs](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower); [ComplexComparisonPartII §C3.2c Algebraicity of the coherent-sheaf stack](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (wider).  
Status of the work: planned for QuasicoherentSheavesOnPrestacks, after §7.4.  
Needed by 1 paper (not checked):

- [Toni Annala, Marc Hoyois, Ryomei Iwasa, *Algebraic cobordism and a Conner–Floyd isomorphism for algebraic K-theory*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1045): as Stack of vector bundles (presheaves of anima on schemes, with Pic under tensor product and Vect_∞ under direct sum)

### Moment map

Also: Momentum map; Cotangent moment map; Moment map of a cotangent lift.  
For a Lie group G acting on a symplectic manifold (M,ω) by symplectomorphisms, a moment map is a G-equivariant smooth map μ:M→g^* with d⟨μ,Y⟩=ι_{Y_M}ω for every Y∈g (sign conventions vary). For the cotangent lift of an action on a manifold X it is μ(x,η)(Y)=η(Y_X(x)) on T^*X; for X=G/H this identifies T^*_xX with (g/g_x)^*⊂g^*.

Built on: Cotangent bundle; Coadjoint orbit; Homogeneous space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HamiltonianReduction §R1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction) (same); [HamiltonianReduction §R1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction) (same); [SpringerResolutionAndCharacteristicCycles §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (narrower).  
Needed by 1 paper (not checked):

- [Benjamin Harris, Yoshiki Oshima, *On the asymptotic support of Plancherel measures for homogeneous spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0061): as Cotangent moment map (cotangent lift for homogeneous spaces, real and complex)

### Monad on an infinity-category

Also: Homotopy-coherent monad; ∞-monad.  
A monad on an ∞-category C is an associative algebra object in the monoidal ∞-category End(C) of endofunctors under composition: an endofunctor T with unit id→T and multiplication TT→T together with all higher coherence data.

Built on: Functor of infinity-categories; Monoidal infinity-category.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EnhancedDerivedSheaves §E5:abstract.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves); [MotivesAndAlgebraicCyclesPartII §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII).  
Status of the work: planned for EnhancedDerivedSheaves, after §E5:abstract.2.  
Needed by 1 paper (not checked):

- [D. Lukas B. Brantner, Akhil Mathew, *Deformation theory and partition Lie algebras*, Acta Mathematica 235 (2025), no. 1](https://doi.org/10.4310/acta.2025.v235.n1.a1): as Homotopy-coherent monad (monads on module ∞-categories)

### Monoid of self-homotopy equivalences of a sphere

Also: G(d); hAut(S^{d−1}); SG(d); BSG(d); Classifying space of spherical fibrations.  
G(d) is the topological monoid, with the compact-open topology, of self-homotopy equivalences of S^{d−1}, and SG(d) its submonoid of degree-one maps; BG(d) (resp. BSG(d)) classifies (oriented) fibrations with fibre homotopy equivalent to S^{d−1}. Unreduced suspension gives G(d)→G(d+1), taking sphere bundles gives BSTop(d)→BSG(d), and a model with better functoriality is the monoid of proper homotopy self-equivalences of R^d.

Built on: Classifying space of a topological group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeneralizedCohomology, after §G2.9.  
Needed by 1 paper (not checked):

- [Manuel Krannich, Oscar Randal-Williams, *Diffeomorphisms of discs and the second Weiss derivative of BTop(–)*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01436-2): as Monoid of homotopy self-equivalences of a sphere (G(d), SG(d), BSG(d) and the maps from BSTop(d))

### Monoidal bicategory

Also: Monoidal 2-category; One-object tricategory.  
A monoidal bicategory is a bicategory C with a tensor pseudofunctor ⊠:C×C→C, a unit object I, pseudonatural adjoint equivalences for associativity and the unit laws, and invertible modifications (the pentagonator and unit modifications) satisfying the coherence axioms of a tricategory with one object. In the k-linear setting ⊠ is bilinear on Hom categories.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [Foams §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Foams) (narrower).  
Status of the work: planned for Foams, after §3.1.  
Needed by 1 paper (not checked):

- [Theo Johnson-Freyd, David Reutter, *Minimal nondegenerate extensions*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1023): as Monoidal bicategory (k-linear, with bilinear tensor)

### Monoidal seed

Also: Admissible monoidal seed; Λ-admissible monoidal seed; Cluster variable module; Mutation of a monoidal seed.  
In a full subcategory C of C_g (more generally of a monoidal abelian category with exact tensor product) containing 1 and stable under tensor products, subquotients and extensions, a monoidal seed is S=({M_i}_{i∈K},B̃;K,K^ex) with {M_i} pairwise commuting real simple objects and B̃ an exchange matrix. It is admissible if for each k∈K^ex there is a simple M′_k in C with an exact sequence 0→⊗_{b_ik>0}M_i^{⊗b_ik}→M_k⊗M′_k→⊗_{b_ik<0}M_i^{⊗(−b_ik)}→0 and M′_k commuting with all M_i, i≠k; its mutation μ_k(S) replaces M_k by M′_k and B̃ by μ_k(B̃), and [S]=({[M_i]},−Λ^S,B̃) with Λ^S=(Λ(M_i,M_j)) is its class in the Grothendieck ring.

Built on: Real simple object; Exchange matrix; Matrix mutation; Λ-invariant of a pair of modules; Grothendieck group; Seed of a cluster algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quantum affine and quantum loop algebras: finite-dimensional modules, R-matrix invariants, shuffle algebras and category O.  
Needed by 1 paper (not checked):

- [Masaki Kashiwara, Myungho Kim, Se-jin Oh, Euiyong Park, *Monoidal categorification and quantum affine algebras II*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01249-1): as Monoidal seed (in subcategories of C_g, with the Λ-invariant)

### Motivic cohomology

Also: H^{p,q}(X;R); Higher Chow groups; Integral motivic cohomology.  
For X smooth over a field and integers p, q, H^{p,q}(X;R) = [Σ^∞X_+, Σ^{p,q}MR]_{SH}. Equivalently it is the Nisnevich hypercohomology H^p(X,R(q)) of Voevodsky's motivic complex, or Bloch's higher Chow group CH^q(X,2q−p;R). H^{p,q} = 0 for q < 0, and H^{n,n}(F) ≅ K^M_n(F) for a field F (Nesterenko–Suslin, Totaro).

Built on: Motivic Eilenberg–MacLane spectrum; Stable motivic homotopy category; Milnor K-theory.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCycles §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (same); [KTheoryFiniteLocalFields §3.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KTheoryFiniteLocalFields) (same); [MotivesAndAlgebraicCycles §4.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (same); [MotivesAndAlgebraicCycles §4.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (same).  
Needed by 1 paper (not checked):

- [Oliver Röndigs, Markus Spitzweck, Paul Arne Østvær, *The second stable homotopy groups of motivic spheres*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0023): as Motivic cohomology (X = Spec F; integral groups H^{1−n,2−n}(F) and their quotient by 24 (not mod-24 cohomology))

### Motivic Donaldson–Thomas invariant

Also: Motivic DT weight; A_mot(γ); Motivic DT series.  
For an ind-constructible 3CY category with orientation data and a stability condition, the motivic weight of an object E is w(E) = L^{(Σ_{i≤1}(−1)^i dim Ext^i(E,E) − rk Q_E)/2}·(1 − MF(E))·(1 − MF_0(Q_E)), with MF(E) the motivic Milnor fibre of the minimal potential of E. The motivic DT invariant A_mot(γ) integrates w over the semistable objects of class γ and phase Arg Z(γ); its generating series lives in a completed motivic quantum torus.

Built on: Motivic Milnor fiber; Orientation data; Bridgeland stability condition; Grothendieck ring of varieties; Ind-constructible category.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [BridgelandStability §References](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BridgelandStability); [MixedHodgeModulesAndIrregularHodgeTheory §References](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Fabian Haiden, *3-d Calabi–Yau categories for Teichmüller theory*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0016): as Motivic Donaldson–Thomas weight (weight w(E) and integration over semistable objects of class γ)

### Motivic Eilenberg–MacLane spectrum

Also: MZ; Motivic HZ; MR; MΛ.  
For a commutative ring R, MR ∈ SH(S) is the motivic spectrum representing motivic cohomology with R-coefficients. Over a field (Voevodsky), its n-th space is the presheaf with transfers R_tr((P^1)^{∧n}), a model of K(R(n),2n). Over Dedekind bases one uses Spitzweck's spectrum. It is a commutative motivic ring spectrum.

Built on: Stable motivic homotopy category; Motivic ring spectrum.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MotivesAndAlgebraicCyclesPartII §10.2 Étale motives with and without transfers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Oliver Röndigs, Markus Spitzweck, Paul Arne Østvær, *The second stable homotopy groups of motivic spheres*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0023): as Motivic Eilenberg–MacLane spectrum (over a field, integral and Λ-coefficients)

### Motivic filtration on topological Hochschild homology

Also: BMS filtration; Fil^*_BMS; Motivic filtration on TC⁻ and TP.  
For quasisyntomic rings A, the BMS filtrations on THH(A;Z_p), TC⁻(A;Z_p), TP(A;Z_p) (and on HH, HC⁻, HP relative to a perfectoid base) are the unique filtrations by quasisyntomic sheaves restricting on quasiregular semiperfectoid S to the double-speed Postnikov filtration τ_{≥2n} (these theories being even there). The graded pieces are described by Nygaard-completed prismatic cohomology with Breuil–Kisin twists, e.g. gr^n TP(A;Z_p) ≃ \hat Δ_A{n}[2n].

Built on: Topological Hochschild homology; Quasisyntomic ring; Negative cyclic homology; Filtered object in a stable infinity-category; Connective cover; Sheaf of spectra.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [RefinedTraceMethods §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (wider); [RefinedTraceMethods §Negative and periodic cyclic homology from derived de Rham.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower); [RefinedTraceMethods §1.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower).  
Status of the work: defined in RefinedTraceMethods §6.5.  
Needed by 1 paper (not checked):

- [Baptiste Morin, *Topological Hochschild homology and zeta values*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0067): as BMS filtration (THH, TP, TC⁻ and HH, HP, HC⁻ relative to R, p-completed, with gr^n HH = (LΛ^n L)^∧_p[n])

### Motivic Hopf map

Also: η; ν; Second motivic Hopf map; Algebraic Hopf map.  
The first motivic Hopf map η ∈ π_{1,1}(1) is the stable class of the Hopf map A^2∖0 → P^1. The second, ν ∈ π_{3,2}(1), is the stable class of the Hopf construction on SL_2 (the quaternionic Hopf map), and σ ∈ π_{7,4}(1) is the octonionic analogue. Over C their realisations are the classical Hopf maps.

Built on: Motivic stable homotopy group; Motivic sphere; Motivic sphere spectrum.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Oliver Röndigs, Markus Spitzweck, Paul Arne Østvær, *The second stable homotopy groups of motivic spheres*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0023): as Motivic Hopf map (η and ν over a field; ν and ν^2 generate summands of the 1- and 2-lines as K^MW-modules)

### Motivic Milnor fiber

Also: Motivic Milnor fibre; Motivic nearby fiber; Motivic vanishing cycle.  
For a regular function (or formal power series) f on a smooth variety and a point x of f^{−1}(0), the Denef–Loeser motivic Milnor fibre MF_{f,x} is the element of the monodromic Grothendieck ring obtained as minus the limit T → ∞ of the motivic zeta function of arcs based at x, graded by their order of contact with f^{−1}(0) and their angular component. It realizes the Euler characteristic and Hodge spectrum of the Milnor fibre with its monodromy; 1 − MF is the motivic vanishing cycle.

Built on: Grothendieck ring of varieties.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Fabian Haiden, *3-d Calabi–Yau categories for Teichmüller theory*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0016): as Motivic Milnor fiber (formal minimal A∞ potential W_E(α) = Σ_{n≥3}⟨m_{n−1}(α,…,α),α⟩ at the origin, plus a quadratic form Q_E for the orientation correction)

### Motivic ring spectrum

Also: Commutative monoid in SH(S); Homotopy commutative motivic ring spectrum; E_∞ motivic ring spectrum.  
A motivic ring spectrum over S is a monoid object in the symmetric monoidal category SH(S): a motivic spectrum E with a unit 1 → E and a multiplication E∧E → E that are associative and unital up to homotopy, and commutative if the multiplication commutes with the twist. Highly structured versions are E_1- or E_∞-algebras in the symmetric monoidal ∞-category SH(S).

Built on: Stable motivic homotopy category; Motivic sphere spectrum; E-infinity algebra.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MotivesAndAlgebraicCyclesPartII §10.2 Étale motives with and without transfers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Oliver Röndigs, Markus Spitzweck, Paul Arne Østvær, *The second stable homotopy groups of motivic spheres*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0023): as Motivic ring spectrum (homotopy ring spectra; only the unit map 1 → E is used)

### Motivic sphere

Also: S^{s,t}; Bigraded sphere; Tate circle; Simplicial circle.  
In pointed motivic spaces over S, S^{1,0} is the constant simplicial circle Δ^1/∂Δ^1 and S^{1,1} = (G_m,1) = (A^1∖0,1). For s ≥ t ≥ 0, S^{s,t} = (S^{1,0})^{∧(s−t)} ∧ G_m^{∧t}, with first index the topological degree and second the weight. P^1 pointed at ∞ is equivalent to T = A^1/(A^1∖0) and to S^{2,1}. After stabilisation, S^{s,t} and Σ^{s,t} are defined for all integers s, t.

Built on: Unstable motivic homotopy category; Smash product of pointed spaces.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [KTheoryFiniteLocalFields §6.12a The dyadic field homotopy-limit theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KTheoryFiniteLocalFields); [MotivesAndAlgebraicCyclesPartII §10.2 Étale motives with and without transfers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Oliver Röndigs, Markus Spitzweck, Paul Arne Østvær, *The second stable homotopy groups of motivic spheres*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0023): as Motivic sphere (over a field; the paper also writes S^{s,t} = S^{s−t+(t)})

### Motivic sphere spectrum

Also: 1_S; S^{0,0}; Unit of SH(S).  
The motivic sphere spectrum over S is the P^1-suspension spectrum Σ^∞_{P^1}(S_+) of the base with a disjoint basepoint, the unit of the symmetric monoidal structure on SH(S). For a subring Λ ⊆ Q (e.g. Z[1/c]), its Λ-localisation 1_Λ is the unit of Λ-local SH(S), with π_{s,w}(1_Λ) = π_{s,w}(1)⊗Λ.

Built on: Stable motivic homotopy category; Suspension spectrum.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MotivesAndAlgebraicCyclesPartII §10.2 Étale motives with and without transfers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Oliver Röndigs, Markus Spitzweck, Paul Arne Østvær, *The second stable homotopy groups of motivic spheres*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0023): as Motivic sphere spectrum (over a field F, with its Z[1/c]-localisation)

### Motivic stable homotopy group

Also: Bigraded stable motivic homotopy group; π_{s,w}(E); Motivic stable stem; k-line.  
For a motivic spectrum E over S and integers s, w, π_{s,w}(E) = [Σ^{s,w}1, E]_{SH(S)}, with s the topological degree and w the weight. The homotopy sheaves are the Nisnevich sheafifications of U ↦ [Σ^{s,w}Σ^∞U_+, E]. For the sphere these groups are the motivic stable stems, and the k-line of E is ⊕_n π_{n+k,n}(E).

Built on: Stable motivic homotopy category; Motivic sphere spectrum; Motivic sphere.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Oliver Röndigs, Markus Spitzweck, Paul Arne Østvær, *The second stable homotopy groups of motivic spheres*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0023): as Bigraded stable motivic homotopy group (over a field, groups of F-points (not sheaves); the 1- and 2-lines of 1 and kq and maps induced by maps of spectra)

### Multigraph

Also: Graph; Finite graph with multiple edges and loops; Edge contraction G/e; Subgraph given by an edge set.  
A finite multigraph G consists of finite sets V_G of vertices and E_G of edges, each edge having one or two endpoints, so multiple edges and self-loops are allowed. A subgraph is determined by a subset of edges, and contracting a set of edges γ gives G/γ, where contracting a self-loop deletes it.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PolynomialMethodInCombinatorics §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PolynomialMethodInCombinatorics) (same); [TemperleyLiebOperatorAlgebras §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TemperleyLiebOperatorAlgebras) (narrower); [GraphConnectivityAndFlows §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphConnectivityAndFlows) (same).  
Needed by 1 paper (not checked):

- [Francis Brown, *Bordifications of the moduli spaces of tropical curves and abelian varieties, and unstable cohomology of \(\mathrm{GL}_{g}(\mathbb{Z})\) and \(\mathrm{SL}_{g}(\mathbb{Z})\)*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01335-y): as Graph (finite multigraphs with self-edges, subgraphs by edge sets, contractions)

### Mutation type

Also: Cluster type; Mutation class; Mutation-equivalence class of an exchange matrix or quiver.  
The mutation class of a skew-symmetrizable exchange matrix (or quiver) consists of all matrices obtained from it by finite sequences of matrix mutations, up to simultaneous relabelling of indices. A cluster algebra has (cluster or mutation) type X, e.g. a finite Dynkin type or an affine type such as A_2^(1), when the principal part of the exchange matrix of one (hence every) seed is mutation equivalent to an exchange matrix whose Cartan companion is of type X; frozen variables do not enter the type.

Built on: Seed mutation; Skew-symmetrizable matrix; Quiver of an exchange matrix.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ClusterAlgebras §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (narrower).  
Status of the work: planned for ClusterAlgebras, after §4.3.  
Needed by 1 paper (not checked):

- [Sabin Cautis, Harold Williams, *Canonical bases for Coulomb branches of 4d \(\mathcal{N} =2\) gauge theories*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01416-6): as Cluster type (affine type A_2^(1) of the principal part, with one frozen variable)

### Müger centralizer

Also: Centralizer in a braided category; Müger centre; Symmetric centre; Transparent subcategory; Z_2(C); C′.  
For a braided monoidal category C with braiding c and a subcategory D (or a fully faithful braided functor i:D→C), the Müger centralizer of D in C is the full subcategory of objects Y with c_{i(X),Y}∘c_{Y,i(X)}=id_{Y⊗i(X)} for all X in D; it is a braided monoidal (fusion, when C is fusion) subcategory. The Müger centre Z_2(C) is the centralizer of C in itself, a symmetric subcategory.

Built on: Braided tensor category.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [BraidedFusionAndModularData §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BraidedFusionAndModularData) (narrower).  
Status of the work: defined in BraidedFusionAndModularData §0.1.  
Needed by 1 paper (not checked):

- [Theo Johnson-Freyd, David Reutter, *Minimal nondegenerate extensions*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1023): as Centralizer (centralizer of a fully faithful braided functor B→C); Müger centre (Müger centre: centralizer of the identity inclusion)

### n-excisive approximation

Also: Goodwillie approximation; P_nF; Taylor tower; Goodwillie tower; Excisive approximation.  
For C with finite colimits and a final object and D with finite limits and sequential colimits commuting with finite limits (e.g. D stable presentable), the n-excisive approximation of F:C→D is a natural transformation F→P_nF to an n-excisive functor that is initial among such, i.e. P_n is left adjoint to the inclusion Exc^n(C,D)⊆Fun(C,D); Goodwillie constructs it as the colimit of F→T_nF→T_n²F→⋯. The induced maps P_nF→P_{n−1}F form the Taylor tower of F.

Built on: n-excisive functor; Functor ∞-category; Homotopy colimit.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RefinedTraceMethods §4.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower).  
Status of the work: planned for a new roadmap: algebraic topology: Goodwillie and orthogonal functor calculus, equivariant stable and global homotopy theory, GKM graphs and equivariant elliptic cohomology, and smoothing theory and pseudo-isotopy.  
Needed by 1 paper (not checked):

- [Gregory Arone, Tobias Barthel, Drew Heard, Beren Sanders, *The spectrum of excisive functors*, Inventiones mathematicae 241 (2025), no. 2](https://doi.org/10.1007/s00222-025-01338-9): as Goodwillie approximation (functors from finite spectra to Sp, Sp_(p) or Mod_HZ, with their Taylor towers)

### n-excisive functor

Also: d-excisive functor; Polynomial functor of degree ≤ n (Goodwillie calculus); Excisive functor; Exc_n.  
Let C have finite colimits and a final object and D have finite limits. A functor F:C→D is n-excisive if it carries every strongly cocartesian (n+1)-cube in C to a cartesian cube in D; 1-excisive functors are the excisive ones (pushouts to pullbacks) and 0-excisive functors are the essentially constant ones. Exc^n(C,D) is the full subcategory of Fun(C,D) on n-excisive functors, often restricted to reduced ones.

Built on: Cubical diagram; Functor ∞-category; Reduced functor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RefinedTraceMethods §4.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (same); [GeometryOfNumbersAndQuadraticArithmetic §6.8a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower); [HermitianKTheoryOfPoincareCategories §7.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HermitianKTheoryOfPoincareCategories) (narrower).  
Needed by 1 paper (not checked):

- [Gregory Arone, Tobias Barthel, Drew Heard, Beren Sanders, *The spectrum of excisive functors*, Inventiones mathematicae 241 (2025), no. 2](https://doi.org/10.1007/s00222-025-01338-9): as d-excisive functor (reduced d-excisive functors Sp^c→D with D=Sp, Sp_(p) or Mod_HZ)

### Namikawa–Weyl group

Also: Namikawa Weyl group; W_Y.  
For a conical symplectic singularity Y with Q-factorial terminalization X, the Namikawa–Weyl group W_Y is the finite reflection group acting on H^2(X^reg;C) such that the base of the universal graded Poisson deformation of Y is H^2(X^reg;C)/W_Y. It is a product of Weyl groups attached to the codimension-two symplectic leaves. For Y = (h⊕h^*)/W with W a real reflection group, it is a product of copies of Z/2, one per W-conjugacy class of reflections, acting by sign changes.

Built on: Symplectic singularity; Q-factorial terminalization; Weyl group; First Chern class.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: brane diagrams, bow varieties and attractive line bundles for elliptic stable envelopes.  
Needed by 1 paper (not checked):

- [Pablo Boixeda Alvarez, Ivan Losev, *Affine Springer fibers, Procesi bundles, and Cherednik algebras*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0027): as Namikawa–Weyl group (quotient singularity: one Z/2 per conjugacy class of reflections, sign changes in the basis c_1(O(D_s)); classifies normalized Procesi choices)

### Negligible morphism

Also: Tensor ideal of negligible morphisms; Negligible ideal.  
In a k-linear rigid monoidal category with End(1)=k and a quantum trace Tr (spherical, ribbon, or braided with the Drinfeld isomorphism), a morphism f:X→Y is negligible if Tr(f∘g)=0 for all g:Y→X. Negligible morphisms form a tensor ideal (closed under composition and tensoring with arbitrary morphisms) when the trace is compatible with the monoidal structure; if traces of nilpotent endomorphisms vanish, an indecomposable object is negligible iff its quantum dimension is zero.

Built on: Quantum trace.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TemperleyLieb §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TemperleyLieb) (narrower).  
Status of the work: planned for PivotalSpherical, after §10.1.  
Needed by 1 paper (not checked):

- [Pavel Etingof, David Penneys, *Rigidity of non-negligible objects of moderate growth in braided categories*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10020): as Negligible morphism (rigid braided linear categories)

### Nerve of a topological groupoid

Also: Space of composable n-tuples; G^(ν); Simplicial nerve of a groupoid.  
For a topological groupoid G, G^(ν) = {(g_1,…,g_ν) : s(g_μ) = r(g_{μ+1})} ⊆ G^ν (G^(0) for ν = 0) with the subspace topology; with face maps d_0 (drop g_1), d_μ (replace g_μ, g_{μ+1} by g_μ g_{μ+1}, 0 < μ < ν), d_ν (drop g_ν) and degeneracies inserting units, these form a simplicial space, the nerve, whose realization models the classifying space BG. For étale G all face maps are local homeomorphisms.

Built on: Topological groupoid.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [LieGroupoidsPoisson §G0.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieGroupoidsPoisson) (narrower).  
Status of the work: planned for LieGroupoidsPoisson, after §G0.2.  
Needed by 1 paper (not checked):

- [Xin Li, *Ample Groupoids, Topological Full groups, Algebraic K-theory Spectra and Infinite Loop Spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.31): as Space of composable n-tuples of a groupoid (étale/ample groupoids, with the cover by fibre products of open bisections)

### Nil double affine Hecke algebra

Also: Nil-DAHA; Level zero nil-DAHA; Nil double affine Hecke algebra of level zero.  
For a simple simply connected group with weight lattice P and affine Weyl group W_af, the level-zero nil-DAHA is the algebra generated by the group algebra of P (elements e^λ) and Demazure-type operators D_i (i ∈ I ∪ {0}). The relations are D_i² = D_i, the braid relations of W_af, and the Demazure commutation rule D_i e^λ − e^{s_i λ} D_i = (e^λ − e^{s_i λ})/(1 − e^{α_i}), where α_0 acts at level zero as −θ and s_0 acts as s_θ. It embeds in the smash product of the fraction field of C[P] with C[W_af] via D_i ↦ (1−e^{α_i})^{−1}(1−e^{α_i}s_i).

Built on: Affine Weyl group; Root datum; Iwahori–Hecke algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DoubleAffineHeckeAlgebras, after §1.2.  
Needed by 1 paper (not checked):

- [Syu Kato, *Loop structure on equivariant $K$-theory of semi-infinite flag manifolds*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.2): as Level zero nil-DAHA (complex coefficients, acting on equivariant K-groups of affine flag varieties)

### Nilpotent group action on an abelian group

Also: Nilpotent action; Nilpotent G-module.  
An action of a group G on an abelian group M is nilpotent if M has a finite filtration M=M₀⊇M₁⊇…⊇M_n=0 by G-stable subgroups such that G acts trivially on each quotient M_i/M_{i+1}; equivalently, a finite power of the augmentation ideal of Z[G] annihilates M.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CohomologyOfGroups, after Conventions.  
Needed by 1 paper (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Nilpotent group action (actions of π₁ on higher homotopy groups)

### Nilpotent Lie algebra

Also: Degreewise nilpotent dg Lie algebra; Nilpotent dg Lie algebra.  
A Lie algebra (or dg Lie algebra) g is nilpotent if L^n g=0 for some n, where L^• is the lower central series. A Z-graded dg Lie algebra is degreewise nilpotent if for each degree k there is n(k) with (L^{n(k)}g)_k=0; this is weaker, since no uniform bound is required.

Built on: Lower central series of a Lie algebra; Differential graded Lie algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [NilpotentLieHeightsAndFiltrations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentLieHeightsAndFiltrations) (narrower).  
Status of the work: planned for RationalHomotopyModels, after §5.1.  
Needed by 1 paper (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Nilpotent differential graded Lie algebra (degreewise nilpotent dg Lie algebras)

### Nilpotent space

A path-connected pointed space X is nilpotent if π₁(X) is a nilpotent group and its natural action on each π_n(X), n≥2, is nilpotent. The length of the filtration may depend on n.

Built on: Nilpotent group action on an abelian group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for StableHomotopyKTheory, after §3.14.  
Needed by 1 paper (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Nilpotent space (general)

### Noetherian tensor-triangulated category

Also: Noetherian tt-category; Noetherian R-linear triangulated category.  
A rigidly-compactly generated tensor-triangulated category T is Noetherian if the graded ring End^*(1) is Noetherian and End^*(C) is a finitely generated End^*(1)-module for every compact object C. More generally (Benson–Iyengar–Krause) a compactly generated triangulated category with a central action of a graded-commutative Noetherian ring R is Noetherian if Hom^*(C,D) is finitely generated over R for all compact C, D.

Built on: Rigidly-compactly generated tensor-triangulated category; Graded endomorphism ring of the unit; Compact object.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap TensorTriangularGeometryDictionary ([pull request #6567](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6567), open).  
Needed by 1 paper (not checked):

- [Tobias Barthel, Natàlia Castellana, Drew Heard, Niko Naumann, Luca Pol, *Quillen stratification in equivariant homotopy theory*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01301-0): as Noetherian tt-category (R=End^*(1))

### Non-positive immersions

Also: Nonpositive immersions property.  
A 2-complex X has non-positive immersions if for every combinatorial immersion Y→X with Y a compact connected 2-complex, either χ(Y)≤0 or π₁(Y) is trivial.

Built on: Combinatorial immersion; Euler characteristic of a finite CW complex; Combinatorial 2-complex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorial group theory: Garside elements, automatic structures, Hopf properties and Boone–Higman embeddings.  
Needed by 1 paper (not checked):

- [Andrei Jaikin-Zapirain, Marco Linton, *On the coherence of one-relator groups and their group algebras*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.4): as Non-positive immersions (general)

### Noncommutative deformation algebra

Also: NC deformation algebra; Λ_def; Prorepresenting hull of noncommutative deformations.  
For an object E with End(E)=k in a k-linear abelian category (e.g. coherent sheaves on a k-scheme), the noncommutative deformation functor sends a finite-dimensional local augmented associative k-algebra A (A/m=k) to the set of isomorphism classes of pairs (F,φ) with F an A-flat family (an object with a left A-action) and φ:k⊗_A F≅E. When this functor is prorepresentable, the prorepresenting complete local augmented k-algebra is the noncommutative deformation algebra of E; its abelianization prorepresents the commutative deformations, and finite collections of objects are handled with k^n-augmented algebras.

Built on: Flat module; Abelianization of an associative algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DGAInfinity, after §8.2.  
Needed by 1 paper (not checked):

- [Gavin Brown, Michael Wemyss, *Local Normal Forms of Noncommutative Functions*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.2): as Noncommutative deformation algebra (deformations of O_C(−1) (or a collection of exceptional curve sheaves) on a threefold)

### Noncommutative formal power series ring

Also: Completed free algebra; Noncommutative power series ring; k⟨⟨x_1,…,x_d⟩⟩; Complete path algebra of the one-loop quiver.  
For a commutative ring k and noncommuting variables x_1,…,x_d, k⟨⟨x_1,…,x_d⟩⟩ consists of all formal sums Σ_w a_w w over words w in the letters (including the empty word), with a_w∈k, added coefficientwise and multiplied by (Σa_u u)(Σb_v v)=Σ_w(Σ_{uv=w}a_u b_v)w. It is the completion of the free associative algebra k⟨x_1,…,x_d⟩ at its augmentation ideal (x_1,…,x_d); more generally the complete path algebra of a quiver is the analogous completion of the path algebra, this ring being the case of one vertex with d loops.

Built on: Adic topology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FreeProbability §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeProbability) (same); [AnabelianGeometryAndNonabelianChabauty §Word algebra and shuffle coordinates](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower).  
Needed by 1 paper (not checked):

- [Gavin Brown, Michael Wemyss, *Local Normal Forms of Noncommutative Functions*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.2): as Noncommutative formal power series (k=ℂ, finitely many letters)

### Noncompact almost-simple factor

A noncompact almost-simple factor of a connected semisimple real group is the connected analytic normal subgroup associated to a noncompact simple ideal of its Lie algebra. The factors are considered up to central isogeny, with finite central product covers available when the ambient center is finite.

Built on: Almost simple Lie group; Analytic subgroup; Semisimple Lie group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealSemisimpleLieGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same).  
Needed by 1 paper (not checked):

- [Aaron Brown, David Fisher, Sebastian Hurtado, *Zimmer's conjecture: Subexponential growth, measure rigidity, and strong property (T)*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.1): as Noncompact almost-simple factor (rank conditions on the noncompact factors only)

### Nondegenerate extension of a braided fusion category

Also: Nondegenerate extension; Minimal nondegenerate extension; Minimal modular extension; Modular extension.  
A nondegenerate extension of a braided fusion category B is a nondegenerate braided fusion category M together with a fully faithful braided monoidal functor i:B→M; it is minimal if the canonical functor from the Müger centre Z_2(B) to the Müger centralizer of i(B) in M is an equivalence. Equivalences of extensions are braided equivalences of the targets with a monoidal natural isomorphism identifying the embeddings; a minimal modular extension of a super-modular category is the ribbon version with modular target.

Built on: Fusion category; Braided tensor category; Müger centralizer.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BraidedFusionAndModularData, after §1.2.  
Needed by 1 paper (not checked):

- [Theo Johnson-Freyd, David Reutter, *Minimal nondegenerate extensions*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1023): as Nondegenerate extension (general nondegenerate extension); Minimal nondegenerate extension (minimal nondegenerate extension); Minimal modular extension (minimal modular extension of a super-modular category, ribbon embedding into a pseudo-unitary modular category)

### Nonuniform lattice

Also: Noncocompact lattice.  
A nonuniform lattice in a locally compact group G is a lattice Γ whose quotient G/Γ is noncompact. Thus it has finite covolume but is not a uniform lattice.

Built on: Lattice in a locally compact group; Uniform lattice.  
Tau Ceti roadmaps: two readers disagree on whether the roadmaps cover it (four readings). Places: [VonNeumannAlgebras §Layer 9: Lattice modules and discrete series](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras).  
Needed by 1 paper (not checked):

- [Enrico Leuzinger and Robert Young, *Filling functions of arithmetic groups*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.2): as Nonuniform lattice (lattices in semisimple real groups)

### Normalized R-matrix

Also: R^norm_{M,N_z}; Universal coefficient a_{M,N}(z); Denominator d_{M,N}(z).  
For simple M,N in C_g with dominant extremal weight vectors u, v, the universal coefficient a_{M,N}(z)∈k((z))^× is defined by R^univ(u⊗v_z)=a_{M,N}(z)(v_z⊗u), and the normalized R-matrix R^norm_{M,N_z}=a_{M,N}(z)^{−1}R^univ_{M,N_z} is defined over k(z): it is the unique k(z)⊗U_q′(g)-linear map sending u⊗v_z to v_z⊗u. The denominator d_{M,N}(z) is the monic polynomial of least degree with d_{M,N}(z)R^norm(M⊗N_z)⊂N_z⊗M, so that R^ren=d_{M,N}R^norm and c_{M,N}=d_{M,N}/a_{M,N} up to units.

Built on: Universal R-matrix; Extremal weight vector; Renormalized R-matrix.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quantum affine and quantum loop algebras: finite-dimensional modules, R-matrix invariants, shuffle algebras and category O.  
Needed by 1 paper (not checked):

- [Masaki Kashiwara, Myungho Kim, Se-jin Oh, Euiyong Park, *Monoidal categorification and quantum affine algebras II*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01249-1): as Normalized R-matrix (general)

### NP-hardness

Also: NP-hard problem; NP-completeness.  
A language B is NP-hard if every language in NP has a polynomial-time many-one reduction to B, and NP-complete if moreover B∈NP. NP-hardness itself does not assert membership in NP.

Built on: NP; Polynomial-time many-one reduction.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SatisfiabilityComplexity §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SatisfiabilityComplexity) (same).  
Needed by 1 paper (not checked):

- [Christian Ikenmeyer, Greta Panova, *All Kronecker coefficients are reduced Kronecker coefficients*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.23): as NP-hardness (under polynomial-time many-one reductions)

### Nygaard filtration on topological cyclic homology

Also: Nygaard filtration.  
In the topological convention, the decreasing Nygaard filtration on TC⁻(X)=X^{hS¹} and TP(X)=X^{tS¹} is obtained by applying the respective functor to the equivariant connective-cover tower τ_≥jX→X. On homotopy groups N^≥j is the image of the corresponding filtered term, giving the filtration by the homotopy degree j of X in the homotopy-fixed-point or Tate spectral sequence. When X has only even homotopy, the reindexed convention N^≥i uses τ_≥2iX, so the two conventions differ by a factor of two.

Built on: Connective cover; Negative topological cyclic homology; Periodic topological cyclic homology; Stable homotopy group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [AInfCohomology §AI.7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower).  
Status of the work: planned for AInfCohomology, after §AI.7.2.  
Needed by 1 paper (not checked):

- [Ruochuan Liu, Guozhen Wang, *Topological cyclic homology of local fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Nygaard filtration (THH-degree filtration on relative TC⁻ and TP; initially unreindexed, then divided by two)

### Odd Feynman category

Also: F^odd; Odd operad over a Feynman category.  
For a cubical Feynman category F, the odd version F^odd is the linear (abelian-group-enriched) Feynman category with the same vertex groupoid. Its morphism groups are generated by chains of degree-one morphisms, modulo the degree-0 identifications and σ·c = sgn(σ)c for the cubical S_n-actions, and composition concatenates chains. Operads and cooperads over F^odd (odd F-operads) have the correspondingly signed compositions.

Built on: Cubical Feynman category; Operad.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 1 paper (not checked):

- [Basile Coron, *MATROIDS, FEYNMAN CATEGORIES, AND KOSZUL DUALITY*, Duke Mathematical Journal 174 (2025), no. 11](https://doi.org/10.1215/00127094-2024-0077): as Odd Feynman category (LBS and its shuffle variant)

### Oligomorphic group

Also: Oligomorphic permutation group.  
A group G acting faithfully on a set Ω is oligomorphic if it has finitely many orbits on Ω^n for every n≥0. It is topologized by taking the pointwise stabilizers G(A) of finite subsets A⊂Ω as a neighbourhood basis of the identity, which makes it a non-archimedean topological group; for countable Ω the closed oligomorphic groups are the automorphism groups of countable ω-categorical structures.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CountableStructureSpaces, after §1.1.  
Needed by 1 paper (not checked):

- [Nate Harman, Andrew Snowden, Noah Snyder, *The Delannoy category*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0012): as Oligomorphic group (general, with the pointwise-stabilizer topology)

### Open bisection

Also: G-set; Local bisection; Slice; Compact open bisection.  
An open bisection of a topological groupoid G is an open subset U ⊆ G on which r and s are injective (in the étale case, homeomorphisms onto open subsets of G^(0)); a compact open bisection is one that is moreover compact. Bisections form an inverse semigroup under στ = {gh : g ∈ σ, h ∈ τ, s(g) = r(h)} and σ⁻¹ = {g⁻¹}, and each acts as the partial homeomorphism s(σ) → r(σ), x ↦ r(g) for the unique g ∈ σ with s(g) = x.

Built on: Topological groupoid; Étale groupoid.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [LieGroupoidsPoisson §G0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieGroupoidsPoisson) (narrower).  
Status of the work: planned for OperatorAlgebraDynamics, after §D6.  
Needed by 1 paper (not checked):

- [Xin Li, *Ample Groupoids, Topological Full groups, Algebraic K-theory Spectra and Infinite Loop Spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.31): as Open bisection (étale groupoids, including compact open bisections)

### Oper

Also: G-oper; Regular oper; Unramified oper; Drinfeld–Sokolov oper.  
For a reductive group H with Borel subgroup B and a smooth curve, formal disc D or punctured disc D^×, an H-oper is a triple of an H-torsor, a connection on it and a B-reduction such that the connection is in maximal transverse position: modulo b its one-form lies in the open B-orbit of Σ_i f_i, the elements of (g^{−1}+b)/b with nonzero component on every negative simple root space. With a coordinate t and a pinning this is the Drinfeld–Sokolov space of gauge classes of ∂_t+Σ_i f_i+v(t), v∈b((t)) (resp. b[[t]]), modulo N((t)) (resp. N[[t]]); an oper on D^× is regular if it extends to D, so Op^reg=Op(D)⊂Op(D^×).

Built on: Principal connection; Parabolic subgroup of a reductive algebraic group; Ind-scheme.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [FormalConnectionsOpers §4.1 Intrinsic opers (F4.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers) (narrower); [FormalConnectionsOpers §4.4 Regular and punctured opers; central isogenies (F4.4)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers) (narrower).  
Status of the work: defined in FormalConnectionsOpers §4.1.  
Needed by 1 paper (not checked):

- [Sam Raskin, David Yang, *Affine Beilinson-Bernstein localization at the critical level*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.2): as Oper (Ĝ-opers on the formal and punctured formal disc, Drinfeld–Sokolov description); Regular oper (regular opers: opers on D^× extending to D, a closed subscheme)

### Operadic filtration of an algebra over an operad

Also: Operadic filtration; Arity filtration; Canonical filtration of a P-algebra.  
For a nonunital algebra A over a reduced operad P (P(0)=0), F^nA is the image of the structure maps ⊕_{m≥n}P(m)⊗A^{⊗m}→A; it is a descending filtration by P-algebra ideals with F¹A=A. For an operad generated in arity two it is the image of P(n)⊗A^{⊗n}; for P=Lie it is the lower central series and for P=Ass the span of n-fold products.

Built on: Algebra over an operad; Ideal of an algebra over an operad; Lower central series of a Lie algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 1 paper (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Operadic filtration (nonunital algebras over binary operads, F^n the image of P(n)⊗A^{⊗n})

### Operadic suspension

Also: Operadic suspension of a symmetric sequence; Suspension of an operad.  
The operadic suspension of a dg symmetric sequence P is (ΣP)(n)=s^{1−n}P(n)⊗sgn_n, with inverse using s^{n−1} and the same sign representation; operad and cooperad structures are transported with Koszul signs. Equivalently it is the aritywise tensor product with the endomorphism operad of a one-dimensional space in degree one.

Built on: Symmetric sequence; Operad.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 1 paper (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Operadic suspension (homological suspension s, dg symmetric sequences, operads and cooperads)

### Opposition involution

Also: ι(α)=−w_Δ(α); −w_0; Duality involution of the Dynkin diagram.  
For a finite root system with base Δ and longest Weyl group element w_0, the opposition involution is ι:Δ→Δ, ι(α)=−w_0(α), an automorphism of the Dynkin diagram. The opposite of a standard parabolic subgroup of type Θ is conjugate to the standard parabolic of type ι(Θ), so pairs of flags in G/P_Θ×G/P_{ι(Θ)} can be compared, and ι(Θ)=Θ is the self-opposite case.

Built on: Simple root; Positive root system.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LieHighestWeight §5.1 Opposition, ordinary duality and self-duality](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieHighestWeight); [LieHighestWeightPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieHighestWeightPartII).  
Status of the work: planned for RootSystems, after §5.1.  
Needed by 1 paper (not checked):

- [Olivier Guichard, Anna Wienhard, *Generalizing Lusztig’s total positivity*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01303-y): as Opposition involution (restricted root systems of real semisimple groups)

### Orbifold injectivity radius

Also: Injectivity radius.  
For an effective properly discontinuous isometric action of a discrete group Λ on a simply connected complete nonpositively curved manifold X, the orbifold injectivity radius at the image of x is ½ inf_{γ∈Λ\{1}}d(x,γx). The infimum of the empty set is +∞, and the value is zero at points with nontrivial stabilizer.

Built on: Locally symmetric orbifold.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [RealSemisimpleLieGroups §5.6 Quotients by discrete subgroups](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Status of the work: defined in RealSemisimpleLieGroups §5.6.  
Needed by 1 paper (not checked):

- [Mikolaj Fraczyk, Tsachik Gelander, *Infinite volume and infinite injectivity radius*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.6): as Injectivity radius (Λ\X for a noncompact symmetric space)

### Order of a formal power series

Also: Order; Adic valuation of a power series; ord(f).  
For a formal power series f, commutative or in noncommuting variables, graded by total degree (word length), its order ord(f) is the least n such that the homogeneous component f_n is nonzero, with ord(0)=∞. One has ord(f+g)≥min(ord f,ord g) and ord(fg)≥ord f+ord g, and ord(f)≥r iff f lies in the r-th power of the augmentation ideal; O_r denotes an unspecified series of order ≥r.

Built on: Noncommutative formal power series ring.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FreeProbability §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeProbability); [ArithmeticDynamics §3.26](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics).  
Status of the work: planned for QuiverRepresentations, after §0.1.  
Needed by 1 paper (not checked):

- [Gavin Brown, Michael Wemyss, *Local Normal Forms of Noncommutative Functions*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.2): as Order of a power series (noncommutative power series in d letters over ℂ; homogeneous components f_i)

### Ordinary irreducible character belonging to a block

Also: Ordinary character in a block; Irr(B); ordinary irreducible character belonging to a block.  
For a finite group G with a splitting p-modular system and block b of kG, an ordinary irreducible character χ belongs to b when the lifted block idempotent acts as identity on its characteristic-zero representation. Equivalently its reduced central character takes value one on b, or χ’s class-sum central-character values give the reduction character of b.

Built on: Block of a finite group; Central character of a block; Splitting modular system.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularCharactersAndBlocks §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularCharactersAndBlocks) (same).  
Needed by 1 paper (not checked):

- [Gunter Malle, Gabriel Navarro, A. A. Schaeffer Fry, Pham Huu Tiep, *Brauer’s Height Zero Conjecture*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.4): as Ordinary character in a block (general)

### Orientation data

Also: Orientation data on a 3CY category.  
For an ind-constructible 3-Calabi–Yau category, orientation data is an ind-constructible super line bundle √D on the space of objects with an isomorphism (√D)^{⊗2} ≅ D, where D_E is the super determinant of Ext^*(E,E). It must be compatible with exact triangles (extensions) in the sense of Kontsevich–Soibelman. It fixes the sign/square-root ambiguity in the motivic weights.

Built on: Calabi–Yau A-infinity category; Ind-constructible category; Determinant line.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Fabian Haiden, *3-d Calabi–Yau categories for Teichmüller theory*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0016): as Orientation data (using D⁺ = Det Ext^{*,0} supplied by the extra parity, compatibility checked on hearts and semistable loci)
