# Algebra, representation theory & homotopy theory: definitions 201 to 300 of 1101

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Integrated representation

For a strongly continuous unitary representation π of a locally compact group with fixed left Haar measure, its integrated representation sends f∈L¹(G) to π(f)v=∫_G f(g)π(g)v dg. This is a bounded operator defined by vector integration, equivalently by integrating all matrix coefficients.

Built on: Convolution; Strongly continuous unitary representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SmoothBanachRepresentations §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SmoothBanachRepresentations); [AutomorphicFormsOnReductiveGroups §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups); [HolomorphicDiscreteSeriesOfUnitaryGroups §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/HolomorphicDiscreteSeriesOfUnitaryGroups) (narrower).  
Status of the work: defined in SmoothBanachRepresentations §1.3.  
Needed by 2 papers (checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Integrated representation (Schwartz test functions and right regular action)
- [Paul D. Nelson, *Quantum variance on quaternion algebras, III*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.3): as Integrated representation (smooth compactly supported functions in admissible real-group representations)

### Intertwining of subgroup representations

Also: Intertwining; Intertwining set.  
For subgroups H₁,H₂ of a group G and representations λ₁,λ₂ over a common field, g∈G intertwines them if Hom_{gH₁g⁻¹∩H₂}(λ₁^g,λ₂)≠0, where λ₁^g(ghg⁻¹)=λ₁(h). The set of such g is their intertwining set; conjugacy of the pairs additionally requires gH₁g⁻¹=H₂ and an isomorphism λ₁^g≅λ₂.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.3a.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower); [InductionRestriction §Layer 4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/InductionRestriction) (narrower).  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Intertwining (smooth representations and characters of compact open subgroups)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Intertwining (smooth complex representations and characters of compact open subgroups)

### Inverse image of a sheaf

Also: Inverse image; Pullback of a sheaf.  
For a morphism of topoi f, the inverse-image functor f⁻¹ is the left exact left adjoint of direct image, and is exact on abelian sheaves with a fixed coefficient ring. For a morphism of ringed topoi the module pullback is O_X⊗_{f⁻¹O_Y}f⁻¹(−), which need not be exact; étale constant-coefficient pullback uses the former exact functor.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [SchemeAndStackFoundations §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [AdicEtaleGeometry §A1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry) (narrower); [EtaleCohomologyFoundations §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [EtaleCohomologyFoundations §F.4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower).  
Needed by 2 papers (not checked):

- [Meinolf Geck, *Green functions and Glauberman degree-divisibility*, Annals of Mathematics 192 (2020), no. 1](https://doi.org/10.4007/annals.2020.192.1.4): as Inverse image (étale torsion and adic coefficient pullback)
- [Pramod N. Achar, William Hardesty, *Silting complexes of coherent sheaves and the Humphreys conjecture*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0060): as Derived pullback (left derived pullback Lf^* of (equivariant) coherent complexes)

### Invertible module with involution

Also: Module with involution; Coefficient duality.  
For an E₁-algebra R over a commutative ring spectrum k, an invertible module with involution is an R⊗_kR-module M with a C₂-action refining the flip of the two R-factors, such that M is compact as an R-module in each variable and R→hom_R(M,M) is an equivalence. Then hom_R(−,M) is a duality on compact R-modules; for an ordinary ring with anti-involution and an invertible bimodule this is discrete data, and −M denotes the sign-twisted involution.

Built on: Module spectrum; Compact object; Spectrum with group action; Duality on a stable infinity-category.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [HermitianKTheoryOfPoincareCategories §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HermitianKTheoryOfPoincareCategories) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §6.8a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Needed by 2 papers (not checked):

- [Baptiste Calmès, Yonatan Harpaz, Markus Land, Denis Nardin, Wolfgang Steimle, Emanuele Dotto, Fabian Hebestreit, Kristian Moi, Thomas Nikolaus, *Hermitian K-theory for stable $\infty$-categories II: Cobordism categories and additivity*, Acta Mathematica 235 (2025), no. 2](https://doi.org/10.4310/acta.2025.n235.n2.a1): as Invertible module with involution (E₁-k-algebras R, including ordinary rings, with a duality-stable control subgroup c⊆K₀(R))
- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable $\infty $-categories III: Grothendieck—Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.2): as Invertible module with involution (discrete case: ordinary ring R with an invertible R⊗R-module M with involution)

### Irreducible character of p′-degree

Also: p′-character; Irr_{p′}(G); Character of degree prime to p; Character of p′-degree; p′-degree character; ℓ′-degree character.  
For a finite group G and a prime p, an irreducible complex character χ of G has p′-degree if p does not divide χ(1); Irr_{p′}(G) is the set of these. The McKay conjecture compares |Irr_{p′}(G)| with |Irr_{p′}(N_G(P))| for a Sylow p-subgroup P.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ModularCharactersAndBlocksPartII §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCharactersAndBlocksPartII); [ModularCharactersAndBlocksPartII §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCharactersAndBlocksPartII).  
Status of the work: planned for CharacterTheory, after §4.3.  
Needed by 2 papers (not checked):

- [Britta Späth, *Extensions of characters in type D and the inductive McKay condition, II*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01354-9): as Irreducible character of p′-degree (p=3)
- [Marc Cabanes, Britta Späth, *The McKay Conjecture on character degrees*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.5): as Character of degree prime to l (prime ℓ, for X and N_X(S))

### Irreducible unitary representation

A unitary representation on a complex Hilbert space is irreducible if its Hilbert space is nonzero and has no nonzero proper closed invariant subspace. For topological groups strong continuity is required.

Built on: Strongly continuous unitary representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroupsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroupsPartII) (same).  
Needed by 2 papers (not checked):

- [Paul D. Nelson, *Quantum variance on quaternion algebras, III*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.3): as Irreducible unitary representation (irreducible automorphic representations of PGL₂(R))
- [Benjamin Harris, Yoshiki Oshima, *On the asymptotic support of Plancherel measures for homogeneous spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0061): as Irreducible unitary representation (general, for real reductive groups)

### Kac–Moody root datum

Also: Cartan datum; Affine Cartan datum; Realization of a generalized Cartan matrix; D=(I,A,X,Y,(α_i),(α_i^∨)); Affine root datum (A,P,Π,P^∨,Π^∨).  
For a generalized Cartan matrix A indexed by a finite set I, a Kac–Moody root datum is a free Z-module X of finite rank (weight lattice) with dual Y=Hom(X,Z), simple roots α_i∈X and simple coroots α_i^∨∈Y (i∈I) with ⟨α_i^∨,α_j⟩=a_ij. Variants (Kac's realization, Lusztig's and Kashiwara's Cartan data) further require the α_i and α_i^∨ to be linearly independent, fix a symmetric invariant form normalized by the symmetrizer, and choose fundamental weights Λ_i with ⟨α_j^∨,Λ_i⟩=δ_ij; for affine A one derives the null root δ, the canonical central element c, ρ, and the classical weight lattice P_cl=P/(P∩Qδ).

Built on: Generalized Cartan matrix.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [QuantumEnvelopingAlgebras §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumEnvelopingAlgebras) (narrower); [KacMoody §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody) (narrower); [KacMoody §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody) (narrower).  
Needed by 2 papers (not checked):

- [Masaki Kashiwara, Myungho Kim, Se-jin Oh, Euiyong Park, *Monoidal categorification and quantum affine algebras II*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01249-1): as Affine Cartan datum (affine A; with linear independence, fundamental weights Λ_i, δ, c, P_cl, ρ, ρ^∨, the invariant form, W and the classical part I_0)
- [Huanchen Bao, Xuhua He, *Product structure and regularity theorem for totally nonnegative flag varieties*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01256-2): as Kac–Moody root datum (symmetrizable A, no linear-independence or rank condition; dominant regular weights X^{++})

### Koszul dual operad

Also: Quadratic dual operad; P^!.  
For a finite-type binary quadratic operad P=F(E)/(R), its Koszul dual operad P^! is the quadratic operad generated by E^∨=E*⊗sgn₂ with relations the orthogonal complement R^⊥ under the standard signed pairing on the arity-three part of the free operad. Equivalently it is the operadic desuspension of the aritywise linear dual of P^¡. An operad map P→Q induces Q^!→P^! contravariantly.

Built on: Quadratic operad; Koszul dual cooperad; Operadic suspension.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 2 papers (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Koszul dual operad (finite-type binary quadratic operads)
- [Basile Coron, *MATROIDS, FEYNMAN CATEGORIES, AND KOSZUL DUALITY*, Duke Mathematical Journal 174 (2025), no. 11](https://doi.org/10.1215/00127094-2024-0077): as Quadratic dual operad (LBS-operads: P^! = F^odd(M^∨)/(R^⊥) over the odd Feynman category, with codual cooperad (P^!)^∨ in the aritywise finite-dimensional case)

### Koszul operad

A quadratic operad P is Koszul if the canonical operad morphism Ω(P^¡)→P from the cobar construction of its Koszul dual cooperad, induced by the generators, is a quasi-isomorphism in each arity. Ass, Com and Lie are binary Koszul operads.

Built on: Quadratic operad; Koszul dual cooperad; Cobar construction of a cooperad.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 2 papers (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Koszul operad (binary quadratic operads in characteristic zero)
- [Basile Coron, *MATROIDS, FEYNMAN CATEGORIES, AND KOSZUL DUALITY*, Duke Mathematical Journal 174 (2025), no. 11](https://doi.org/10.1215/00127094-2024-0077): as Koszul operad (quadratic LBS-operads: the map (P^!)^∨ → BP into the bar construction is an aritywise quasi-isomorphism (diagonal bar homology))

### Lattice sequence

Also: Periodic lattice sequence.  
A lattice sequence on a finite-dimensional vector space over a discretely valued field F is a decreasing map Λ:Z→{full O_F-lattices} equipped with a positive period e such that Λ(k+e)=π_FΛ(k); repeated terms are permitted. An O_E-lattice sequence for a finite field extension is stable under O_E and periodic under π_E, and for E=∏E_i one requires splitting by the central idempotents and imposes these conditions on each summand. In the product convention set e(Λ_E)=gcd_i e(Λ_i|O_{E_i}); for a common O_F-period this is e(Λ|O_F)/lcm_i e(E_i/F).

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ReductiveGroupsPartII §RG2.2.4 classical groups, the tree and examples](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Status of the work: planned for ReductiveGroupsPartII, after §RG2.2.4.  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Lattice sequence (possibly non-strict O_F- and O_E-sequences, including products of field extensions)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Lattice sequence (possibly non-strict self-dual sequences with the stated indexing normalization)

### Lax symmetric monoidal functor

A lax symmetric monoidal functor F:C→D between symmetric monoidal infinity-categories is a functor with coherent comparison maps 1_D→F(1_C) and F(X₁)⊗⋯⊗F(X_n)→F(X₁⊗⋯⊗X_n), compatible with all unit, associativity and permutation operations. The comparisons need not be equivalences, and a lax symmetric monoidal natural transformation is a natural transformation respecting all this structure coherently.

Built on: Monoidal infinity-category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [EnhancedDerivedSheaves §E5:abstract.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (wider).  
Needed by 2 papers (not checked):

- [Thomas Nikolaus, Peter Scholze, *On topological cyclic homology*, Acta Mathematica 221 (2018)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Lax symmetric monoidal functor (Tate functors and compatible lax symmetric monoidal natural transformations)
- [Shay Ben-Moshe, Shachar Carmeli, Tomer Schlank, Lior Yanovski, *Descent and cyclotomic redshift for chromatically localized algebraic 𝐾-theory*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1052): as Lax symmetric monoidal functor (general; algebraic K-theory and the cyclotomic comparison as lax symmetric monoidal)

### Localizing invariant

A localizing invariant of small stable categories is a functor, invariant under idempotent completion or defined on idempotent-complete categories, which preserves filtered colimits and sends exact sequences to fiber sequences in a stable target. Omitting filtered-colimit preservation gives the weakly localizing convention.

Built on: Exact sequence of stable infinity-categories; Fiber sequence.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RefinedTraceMethods §4.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (wider); [RefinedTraceMethods §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (wider); [RefinedTraceMethods §4.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (same).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Localizing invariant (spectrum-valued invariants of Perf(X)-linear categories)
- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable $\infty $-categories III: Grothendieck—Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.2): as Verdier-localizing invariant (Verdier-localizing (weakly localizing) invariants of Poincaré ∞-categories)

### Lusztig divided-power form

Also: Lusztig integral form; Divided-power quantum group; Modified quantum group; U̇.  
For U_q(g) attached to a root datum, Lusztig's integral form U_A over A = Z[q,q^{−1}] is the A-subalgebra generated by the divided powers E_i^{(m)} = E_i^m/[m]_{q_i}! and F_i^{(m)}, the toral elements K_μ and the quantum binomial toral elements. Its specialisation at a root of unity ε is U_ε = U_A ⊗_A k(ε). The modified form U̇ replaces the torus by orthogonal idempotents 1_λ indexed by weights.

Built on: Quantized enveloping algebra; Root datum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [QuantumEnvelopingAlgebras §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumEnvelopingAlgebras) (same); [QuantumEnvelopingAlgebras §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumEnvelopingAlgebras) (same).  
Needed by 2 papers (not checked):

- [Pablo Boixeda Alvarez, Ivan Losev, *Affine Springer fibers, Procesi bundles, and Cherednik algebras*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0027): as Lusztig integral form (specialised at a root of unity ε, and the modified version with idempotents 1_λ; adjoint action used on the centre of the small quantum group)
- [Valentin Buciumas, Manish M. Patnaik, *Metaplectic covers of p-adic groups and quantum groups at roots of unity*, Duke Mathematical Journal 174 (2025), no. 16](https://doi.org/10.1215/00127094-2025-0022): as Divided-power quantum enveloping algebra (root-datum version over Z[u,u⁻¹], divided powers formed in the generic algebra before specialization); Modified quantum group (modified form U̇ with weight idempotents 1_λ, specialized at a root of unity ζ)

### Mapping space in an ∞-category

Also: Mapping space; Hom_C(X,Y); Map_C(X,Y); Mapping space in an infinity-category; Space of E∞-ring maps; E∞-Alg(A,B).  
For objects X,Y of an ∞-category C, the mapping space Map_C(X,Y) is the space (∞-groupoid) of morphisms X→Y together with their homotopies and higher homotopies; in a quasicategory it can be modelled by the right (or left) mapping Kan complex Hom^R_C(X,Y), all models being canonically equivalent. Its set of components is the hom-set of the homotopy category.

Built on: Infinity-category of spaces.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 2 papers (not checked):

- [Fabian Hebestreit, Wolfgang Steimle, Yonatan Harpaz, *Stable moduli spaces of Hermitian forms*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10032): as Mapping space (general quasicategories, right mapping simplicial set model)
- [Hood Chatham, Jeremy Hahn, Allen Yuan, *Wilson spaces, snaith constructions, and elliptic orientations*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01239-3): as Space of E-infinity ring maps (∞-category of E∞-ring spectra; unions of path components)

### Matrix mutation

Also: Quiver mutation; Fomin–Zelevinsky mutation μ_k.  
For an exchange matrix B̃ and k∈K^ex, the mutation μ_k(B̃)=(b′_ij) has b′_ij=−b_ij if i=k or j=k, and b′_ij=b_ij+(|b_ik|b_kj+b_ik|b_kj|)/2 otherwise (equivalently b_ij+sgn(b_ik)max(b_ikb_kj,0)). It is an involution, and in the skew-symmetric case it is quiver mutation at k.

Built on: Exchange matrix.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClusterAlgebras §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (same); [ClusterAlgebras §Ice quivers and amalgamation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (wider); [ClusterAlgebras §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (wider).  
Needed by 2 papers (not checked):

- [Masaki Kashiwara, Myungho Kim, Se-jin Oh, Euiyong Park, *Monoidal categorification and quantum affine algebras II*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01249-1): as Matrix mutation (general)
- [Roger Casals, Eugene Gorsky, Mikhail Gorsky, Ian Le, Linhui Shen, José Simental, *Cluster structures on braid varieties*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1048): as Seed mutation (mutation of Fock–Goncharov seeds (full square matrix including the frozen–frozen block); mutation equivalence)

### McKay graph

Also: Tensor-product graph; McKay quiver; Representation graph.  
For a finite group G and a complex character χ, the McKay graph of χ has vertex set Irr(G) and a directed edge β→η whenever η is a constituent of χβ, i.e. ⟨χβ,η⟩≠0; the weighted version takes ⟨χβ,η⟩ as edge multiplicity. For χ the natural character of a finite subgroup of SU(2) the weighted graphs are the extended Dynkin diagrams of the McKay correspondence.

Built on: Faithful character.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [McKaySkewGroup §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/McKaySkewGroup) (narrower); [McKaySkewGroup §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/McKaySkewGroup) (narrower).  
Status of the work: planned for CharacterTheory, after §3.8.  
Needed by 2 papers (not checked):

- [Michael Larsen, Pham Huu Tiep, *Uniform character bounds for finite classical groups*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.1): as McKay graph (unweighted directed adjacency relation)
- [Ryo Yamagishi, *Moduli of G-constellations and crepant resolutions II: The Craw–Ishii conjecture*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0028): as McKay quiver (finite G⊂SL₃(C), using V* with arrows ρ→ρ′ counted by dim Hom_G(V*⊗ρ,ρ′))

### Minimal complex

Also: Radical complex.  
A complex over an additive Krull–Schmidt category is minimal if all its differentials lie in the Jacobson radical of the category, equivalently no component of a differential between indecomposable summands is an isomorphism; then it has no nonzero contractible summand. Every bounded (and, under finiteness hypotheses, bounded-above) complex is homotopy equivalent to a minimal complex, unique up to non-canonical isomorphism.

Built on: Krull–Schmidt category.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [DeformationAndDerivedPatchingAlgebra §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra) (narrower); [StablePeriodicCurved §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StablePeriodicCurved) (narrower); [NoncommutativeFlatness §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeFlatness) (narrower).  
Needed by 2 papers (not checked):

- [Ben Elias, Matthew Hogancamp, *Categorical diagonalization of full twists*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0078): as Minimal complex (complexes of Soergel bimodules)
- [Keller VandeBogert, Mark E. Walker, *The total rank conjecture in characteristic 2*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0027): as Minimal free resolution (free resolutions of finite modules over a Noetherian local ring (differentials vanish after ⊗k), possibly infinite)

### Mixed Hodge structure

Also: MHS; Mixed Hodge structure with Q-de Rham structure; Betti–de Rham realization.  
A (rational) mixed Hodge structure is a finite-dimensional Q-vector space M with an increasing weight filtration W on M and a decreasing Hodge filtration F on M⊗C such that F induces a pure Hodge structure of weight n on each graded piece Gr^W_n. A variant used for realizations of motives adds a Q-vector space M_dR with weight and Hodge filtrations and a comparison isomorphism M_dR⊗C≅M⊗C respecting them.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MixedHodgeModulesAndIrregularHodgeTheory §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (wider); [ZagierConjecturePolylogarithms §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZagierConjecturePolylogarithms) (narrower); [MotivicEtaleKTheory §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicEtaleKTheory) (narrower).  
Needed by 2 papers (not checked):

- [Francis Brown, *Bordifications of the moduli spaces of tropical curves and abelian varieties, and unstable cohomology of \(\mathrm{GL}_{g}(\mathbb{Z})\) and \(\mathrm{SL}_{g}(\mathbb{Z})\)*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01335-y): as Mixed Hodge structure with Q-de Rham structure (with a Q-de Rham structure and comparison isomorphism, as a choice of H_Q)
- [Pavel Galashin, Thomas Lam, Melissa Sherman-Bennett, *Braid variety cluster structures, II: general type*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01390-5): as Mixed Hodge structure (Deligne's mixed Hodge structure on H^k(X) of a complex variety (integral lattice), with the mixed Tate condition)

### Module category over a monoidal category

Also: Module category; Comodule category.  
For a monoidal (infinity-)category A, a left A-module category is a category C with an action A⊗C→C (in Pr^L or DGCat_cont: colimit-preserving in each variable) and coherent associativity and unit data, i.e. a left module over the algebra object A in the symmetric monoidal infinity-category of categories. Dually, for a comonoidal A, a comodule category has a coaction C→C⊗A compatible with comultiplication and counit.

Built on: Monoidal infinity-category; Lurie tensor product; Module spectrum.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [EnhancedDerivedSheaves §E5:abstract.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (wider); [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (wider); [OcneanuRigidity §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OcneanuRigidity) (narrower); [OcneanuRigidity §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OcneanuRigidity) (narrower).  
Needed by 2 papers (not checked):

- [Sam Raskin, David Yang, *Affine Beilinson-Bernstein localization at the critical level*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.2): as Module category (monoidal DG categories with infinity-categorical coherences; comodule categories included)
- [Theo Johnson-Freyd, David Reutter, *Minimal nondegenerate extensions*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1023): as Module category (finite semisimple right module categories over a fusion category)

### Monoidal categorification of a cluster algebra

Also: Λ-monoidal categorification; Hernandez–Leclerc monoidal categorification.  
A monoidal abelian category C as for monoidal seeds is a (Λ-)monoidal categorification of a cluster algebra A if K(C)≅A and there is a monoidal seed S in C that stays admissible after every finite sequence of mutations (completely Λ-admissible: 𝔡(M_k,M′_k)=1 at each mutation) and whose class [S] is an initial seed of A; then cluster monomials are classes of real simple objects. Hernandez–Leclerc's original version asks that cluster monomials be classes of real simple objects and cluster variables classes of real prime simple objects.

Built on: Monoidal seed; Cluster algebra; Grothendieck group; d-invariant of a pair of simple modules.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ClusterAlgebras §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras).  
Status of the work: planned for KLRAlgebras, after §5.2.  
Needed by 2 papers (not checked):

- [Masaki Kashiwara, Myungho Kim, Se-jin Oh, Euiyong Park, *Monoidal categorification and quantum affine algebras II*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01249-1): as Monoidal categorification of a cluster algebra (Λ-monoidal categorification via a completely Λ-admissible monoidal seed)
- [Sabin Cautis, Harold Williams, *Canonical bases for Coulomb branches of 4d \(\mathcal{N} =2\) gauge theories*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01416-6): as Quantum monoidal cluster categorification (quantum (KKKO) version on a category graded by loop shifts, quantum cluster algebra of affine type A_2^(1) with one frozen variable)

### Motivic algebraic cobordism spectrum

Also: MGL; Voevodsky's algebraic cobordism spectrum; Algebraic cobordism spectrum.  
MGL is the motivic Thom spectrum in SH(S) whose n-th space is the Thom space of the tautological rank-n bundle over the infinite Grassmannian Gr(n,∞), with bonding maps induced by γ_n⊕O→γ_{n+1}. It is an E∞ (commutative) motivic ring spectrum, the motivic analogue of MU, and over a field of characteristic zero MGL^{2*,*}(k)≅L, the Lazard ring.

Built on: Stable motivic homotopy category; Thom space; Complex cobordism spectrum.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RefinedTraceMethods §References](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods).  
Status of the work: planned for the new roadmap MotivicHomotopyAndCobordismDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Peng Du, Alexander Vishik, *On the Balmer spectrum of the Morel–Voevodsky category*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0051): as Motivic algebraic cobordism spectrum MGL (over a field, as an E∞-ring in SH(k))
- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Algebraic cobordism spectrum (over a characteristic-zero field, with its E∞ structure)

### Motivic spectrum

Also: Motivic P¹-spectrum; T-spectrum; P¹-suspension spectrum Σ^∞_{P¹}; P¹-spectrum.  
A motivic P¹-spectrum over S is a sequence (E_n) of pointed motivic spaces with bonding maps P¹∧E_n→E_{n+1} (P¹ pointed at ∞; T=A¹/(A¹−0) gives an equivalent theory). Stable A¹-equivalences are the maps inducing isomorphisms on all bigraded stable homotopy sheaves, which makes P¹∧− invertible; the P¹-suspension spectrum of a pointed motivic space X is (X, P¹∧X, (P¹)^{∧2}∧X, …).

Built on: Motivic space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MotivesAndAlgebraicCyclesPartII §10.2 Étale motives with and without transfers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII); [KTheoryFiniteLocalFields §6.12a The dyadic field homotopy-limit theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KTheoryFiniteLocalFields).  
Status of the work: planned for the new roadmap MotivicHomotopyAndCobordismDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Peng Du, Alexander Vishik, *On the Balmer spectrum of the Morel–Voevodsky category*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0051): as Motivic P^1-spectrum (P¹-spectra over a field k and P¹-suspension spectra)
- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Projective-line spectrum (P¹-spectra over a field, considered up to stable equivalence)

### Nested set

Also: G-nested set; Nested set complex.  
For a building set G of a finite lattice, S ⊆ G is nested if for every antichain {x_1,…,x_k} ⊆ S with k ≥ 2 the join x_1∨…∨x_k does not lie in G. Nested sets form a simplicial complex. A nested set is spanning if it contains all maximal elements of G; for irreducible (L,G) this means 1̂ ∈ S.

Built on: Building set.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MatroidZetaFunctions §2.1 Finite flag expansion](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MatroidZetaFunctions) (narrower).  
Status of the work: planned for MatroidZetaFunctions, after §2.1.  
Needed by 2 papers (not checked):

- [Basile Coron, *MATROIDS, FEYNMAN CATEGORIES, AND KOSZUL DUALITY*, Duke Mathematical Journal 174 (2025), no. 11](https://doi.org/10.1215/00127094-2024-0077): as Nested set (geometric lattices, with spanning nested sets by default)
- [Andrea Appel, Valerio Toledano Laredo, *Monodromy of the Casimir connection of a symmetrisable Kac–Moody algebra*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01242-8): as Nested set on a diagram (building set of connected subdiagrams of a Dynkin diagram (compatible = nested or orthogonal); maximal nested sets and relative nested sets Mns(B,B′))

### Norm map

Also: Spectral norm; Stable norm map.  
For a finite group G and a spectrum X with coherent G-action, the norm Nm_G:X_{hG}→X^{hG} is the canonical stable transfer from left to right Kan extension along BG→*, constructed using the finite fibers of the diagonal of BG and finite-sum/finite-product duality in spectra. On ordinary degree-zero coefficients it induces the algebraic norm from coinvariants to invariants, [x]↦Σ_{g∈G}gx; for a normal subgroup of a larger acting group the construction retains the residual quotient action.

Built on: Spectrum with group action; Homotopy orbit; Homotopy fixed point.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ChromaticHomotopyTheory §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ChromaticHomotopyTheory) (wider); [BordismFormalGroups §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (same).  
Needed by 2 papers (not checked):

- [Thomas Nikolaus, Peter Scholze, *On topological cyclic homology*, Acta Mathematica 221 (2018)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Norm map (finite-group spectral transfer, including residual quotient equivariance)
- [Baptiste Calmès, Yonatan Harpaz, Markus Land, Denis Nardin, Wolfgang Steimle, Emanuele Dotto, Fabian Hebestreit, Kristian Moi, Thomas Nikolaus, *Hermitian K-theory for stable $\infty$-categories II: Cobordism categories and additivity*, Acta Mathematica 235 (2025), no. 2](https://doi.org/10.4310/acta.2025.n235.n2.a1): as Norm map (finite groups, chiefly C₂, as the input of the Tate construction)

### NP

Also: Nondeterministic polynomial time; Complexity class NP.  
NP is the class of languages A⊆Σ* for which there are a polynomial p and a polynomial-time verifier V(x,w) such that x∈A iff some witness w with |w|≤p(|x|) has V(x,w)=1. Equivalently A is decided by a nondeterministic Turing machine in polynomial time.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SatisfiabilityComplexity §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SatisfiabilityComplexity) (same).  
Needed by 2 papers (not checked):

- [Christian Ikenmeyer, Greta Panova, *All Kronecker coefficients are reduced Kronecker coefficients*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.23): as NP (general)
- [Swee Hong Chan, Igor Pak, *Equality cases of the Alexandrov–Fenchel inequality are not in the polynomial hierarchy*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.20): as Nondeterministic polynomial-time decision class (general)

### Object of finite length

Also: Finite-length object; Composition series; Composition factor; Artinian and Noetherian object; Jordan–Hölder filtration; Filtration with simple subquotients; Composition factors.  
An object X of an abelian category has finite length if it has a composition series 0=X_0⊂X_1⊂⋯⊂X_n=X with simple quotients X_i/X_{i−1}, equivalently X is both Artinian and Noetherian. By the Jordan–Hölder theorem the length n and the composition factors with multiplicities, [X:L] for simple L, do not depend on the series.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BridgelandStability §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BridgelandStability) (same).  
Needed by 2 papers (not checked):

- [Pavel Etingof, David Penneys, *Rigidity of non-negligible objects of moderate growth in braided categories*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10020): as Object of finite length (objects of abelian categories; composition factors)
- [Claudiu Raicu, Keller VandeBogert, *Stable sheaf cohomology on flag varieties*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1071): as Composition series (in the abelian category P_d of polynomial functors)

### Omega group

Also: Ω(Q); Omega subgroup; Ω_n^ε(q).  
For a nondegenerate quadratic form Q on a finite-dimensional vector space over a field K, Ω(Q) is the kernel of the spinor norm SO(Q)→K^×/K^{×2} when char K≠2, and the kernel of the Dickson invariant O(Q)→Z/2 when char K=2 and dim V is even. Over a finite field and in dimension at least two it has index two in SO(Q), resp. in O(Q), and coincides with the commutator subgroup of O(Q) apart from finitely many small cases.

Built on: Dickson invariant; Witt index.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [ReductiveGroups §9B.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower); [ReductiveGroups §9B.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower).  
Needed by 2 papers (not checked):

- [Michael Larsen, Pham Huu Tiep, *Uniform character bounds for finite classical groups*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.1): as Omega group (finite fields, spinor-norm kernel for odd q and Dickson-invariant kernel for even q)
- [Robert M. Guralnick, Michael Larsen, Pham Huu Tiep, *Character levels and character bounds for finite classical groups*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01221-5): as Omega group (finite orthogonal groups; commutator subgroup = spinor-norm kernel (odd q) or Dickson kernel (even q), not divided by centre)

### Orbit category

The orbit category O(G) of a discrete group G has transitive G-sets G/H as objects and G-equivariant maps as morphisms. A map G/H→G/K is represented by a coset gK with g⁻¹Hg⊂K, and for a family F of subgroups O_F(G) is the corresponding full subcategory. For a topological group one may instead use closed subgroups and the spaces of continuous equivariant maps, specifying that enriched convention.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for CohomologyOfGroups, after §1.4.  
Needed by 2 papers (not checked):

- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Orbit category (discrete G and the full subcategory on cyclic subgroups)
- [Tobias Barthel, Natàlia Castellana, Drew Heard, Niko Naumann, Luca Pol, *Quillen stratification in equivariant homotopy theory*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01301-0): as Orbit category (finite G; O_F(G) for a family F, and the Quillen category O^Q_F(G))

### p-adic equivalence

Also: p-completion equivalence.  
For a prime p, a map of spectra is a p-adic equivalence if its reduction modulo p is an equivalence. Equivalently it induces an equivalence on derived p-completions, with reduction defined by the cofiber of multiplication by p.

Built on: Finite-coefficient spectrum; Derived p-completion.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableHomotopyKTheoryPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheoryPartII) (same).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, Matthew Morrow, *K-theory and topological cyclic homology of henselian pairs*, Journal of the American Mathematical Society (2021)](https://math.uchicago.edu/~amathew/): as p-adic equivalence (general)
- [Fabian Hebestreit, Wolfgang Steimle, Yonatan Harpaz, *Stable moduli spaces of Hermitian forms*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10032): as 2-adic equivalence (p=2, for maps of spectra and of their infinite loop spaces)

### p-complete Tor-amplitude

For a commutative ring R and prime p, an object M∈D(R) has p-complete Tor-amplitude in [a,b] if (M⊗^L_R R/p)⊗^L_{R/p}N has cohomology only in degrees a,…,b for every discrete R/p-module N. Here R/p denotes the ordinary quotient and the tensor products are derived; completeness of M is a separate requirement.

Built on: Derived tensor product; Derived category of an A-infinity algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DerivedModuleAlgebra §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (wider).  
Needed by 2 papers (not checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as p-complete Tor-amplitude (cotangent complexes of amplitude [−1,0])
- [Baptiste Morin, *Topological Hochschild homology and zeta values*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0067): as Tor-amplitude (ordinary Tor-amplitude and its p-complete version; p-complete flatness)

### Parabolic subalgebra of a real semisimple Lie algebra

Also: Parabolic subalgebra.  
A parabolic subalgebra of a real semisimple Lie algebra g is a real subalgebra whose complexification contains a Borel subalgebra of g_C. Equivalently it is conjugate to a subalgebra containing m⊕a⊕n for Cartan data, where m=Z_k(a) and n is the sum of positive restricted root spaces.

Built on: Cartan involution; Maximal split Cartan subspace; Positive root system; Restricted root system; Simple root.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealSemisimpleLieGroups §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same); [LieGroupsPartII §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieGroupsPartII) (wider); [RealSemisimpleLieGroups §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Needed by 2 papers (not checked):

- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Parabolic subalgebra (real parabolic subalgebras, particularly maximal proper ones)
- [Benjamin Harris, Yoshiki Oshima, *On the asymptotic support of Plancherel measures for homogeneous spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0061): as Parabolic subalgebra (complex parabolic subalgebras q=l⊕n of a complex reductive Lie algebra)

### Parity sheaf

Also: Parity complex; Even complex.  
On a variety with a stratification satisfying parity conditions (e.g. a Schubert stratification by affine spaces), with coefficients in a field or complete local principal ideal domain k, a constructible complex F is even if for every stratum inclusion i_λ the stalks H^j(i_λ^*F) and costalks H^j(i_λ^!F) are free local systems vanishing for odd j, odd if F[1] is even, and a parity complex if it is the direct sum of an even and an odd complex. Indecomposable parity sheaves are determined, up to shift, by a stratum and a local system on it (Juteau–Mautner–Williamson).

Built on: Constructible adic derived category; Schubert stratification; Exceptional inverse image.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SheafTheoreticSmithTheory §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafTheoreticSmithTheory) (same); [SheafTheoreticSmithTheory §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafTheoreticSmithTheory) (same); [SheafTheoreticSmithTheory §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafTheoreticSmithTheory) (same).  
Needed by 2 papers (not checked):

- [Pramod N. Achar, William Hardesty, *Silting complexes of coherent sheaves and the Humphreys conjecture*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0060): as Parity complex (Iwahori-equivariant parity complexes on the affine flag variety, normalized extensions of either parity)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Parity complex (dimension pariversity and free stalk/costalk cohomology); Parity sheaf (indecomposable normalized extensions, called parity sheaves)

### Perverse coherent t-structure

Also: Perverse coherent sheaves; Coherent Satake category; Arinkin–Bezrukavnikov t-structure; Perverse-coherent t-structure; Middle perverse-coherent t-structure.  
Let X be a scheme or stack with an action of an algebraic group H with finitely many orbits (or a suitable stratification), and p a perversity function on the orbits satisfying the monotonicity conditions. The perverse coherent t-structure on Coh^H(X) has F ∈ D^{≤0} iff i_O^*F ∈ D^{≤p(O)} and F ∈ D^{≥0} iff i_O^!F ∈ D^{≥p(O)} for the inclusions of all orbits (at generic points); with middle perversity p(O) = −½ dim O on the G_O-equivariant affine Grassmannian its heart is the coherent Satake category.

Built on: t-structure; Bounded derived category of coherent sheaves; Affine Grassmannian; Schubert variety; Derived direct image.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SheafConvolutionOnAbelianVarieties §0.8 The Fourier–Mukai transform for D-modules on an abelian variety](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties).  
Status of the work: planned for SchemeAndStackFoundations, after §2.20.  
Needed by 2 papers (not checked):

- [Sabin Cautis, Harold Williams, *Canonical bases for Coulomb branches of 4d \(\mathcal{N} =2\) gauge theories*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01416-6): as Perverse coherent t-structure (middle perversity on Coh^{Ĝ_O}(Gr_G), unique t-structure making all i_{S*} t-exact, with half-integer gradings on odd-dimensional orbits)
- [Pramod N. Achar, William Hardesty, *Silting complexes of coherent sheaves and the Humphreys conjecture*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0060): as Perverse-coherent t-structure (middle perversity on D^b Coh^{G×G_m}(N), characterized by the objects Δ_λ, ∇_λ)

### Positive root system

Also: System of positive roots; Simple restricted roots and positive roots.  
For a finite crystallographic real root system, possibly nonreduced, a positive system is the set of roots on which a fixed functional, nonzero on every root, is positive. Its simple roots are the positive roots not expressible as a sum of two positive roots; every root is an integral combination of these with coefficients all nonnegative or all nonpositive.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [RealSemisimpleLieGroups §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups).  
Status of the work: defined in RealSemisimpleLieGroups (Conventions).  
Needed by 2 papers (checked and corrected):

- [Aaron Brown, David Fisher, Sebastian Hurtado, *Zimmer's conjecture: Subexponential growth, measure rigidity, and strong property (T)*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.1): as Simple restricted roots and positive roots (possibly nonreduced restricted roots)
- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Positive root system (possibly nonreduced restricted roots)

### Potential on a quiver

Also: Potential; Superpotential; Quiver with potential; QP.  
For a quiver Q with complete path algebra k⟨⟨Q⟩⟩, a potential is an element of the closure of the span of the nontrivial cyclic paths, usually considered up to cyclic equivalence (modulo the closure of the span of commutators). For the one-vertex quiver with d loops every word is cyclic, so a potential is an element f of k⟨⟨x_1,…,x_d⟩⟩; in classification problems only its part of order at least two matters, since constants do not affect cyclic derivatives and a nonzero linear term makes a cyclic derivative a unit.

Built on: Noncommutative formal power series ring.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ZigzagPreprojective §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZigzagPreprojective); [ZigzagPreprojective §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZigzagPreprojective).  
Status of the work: planned for QuiverRepresentations, after §0.1.  
Needed by 2 papers (not checked):

- [Gavin Brown, Michael Wemyss, *Local Normal Forms of Noncommutative Functions*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.2): as Potential (element of ℂ⟨⟨x_1,…,x_d⟩⟩, studied through its part of order ≥2)
- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Quiver with potential (finite loop-free quivers over C; quadratic terms and oriented 2-cycles allowed)

### Projective general linear group

Also: Projective multiplicative group; PGL₁ of a central simple algebra.  
For a central simple algebra A of degree n over a field F, PGL_1(A) is the algebraic quotient GL_1(A)/G_m by scalar units, an inner form of PGL_n. When A=M_n(F) this gives the usual PGL_n, and on local-field points the quotient A×/F× carries the quotient topology.

Built on: Central quotient of an algebraic group.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricSatakeAndFusionPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusionPartII); [ExceptionalThetaCorrespondencesForG2 §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExceptionalThetaCorrespondencesForG2); [LocalLanglandsCorrespondenceForG2 §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalLanglandsCorrespondenceForG2).  
Status of the work: planned for ReductiveGroups, after §9D.8.  
Needed by 2 papers (not checked):

- [Wee Teck Gan, Gordan Savin, *Howe duality and dichotomy for exceptional theta correspondences*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/232-1): as Projective multiplicative group (PGL_1(D) for a degree-three division algebra)
- [Srikanth B. Iyengar, Chandrashekhar B. Khare, Jeffrey Manning, *Congruence modules and the Wiles-Lenstra-Diamond numerical criterion in higher codimensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/238-3): as Projective general linear group (split PGL₂ over fields and adèles)

### Projective space of a vector space

Also: P(V); Projectivization; P^n_k.  
For a finite-dimensional vector space V over a field k, P(V) is the projective space of lines in V, regarded as the k-scheme Proj of the symmetric algebra of V^*; each subspace W⊆V gives a linear subspace P(W)⊆P(V), and its K-points for a field K⊇k are the lines in V⊗K.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AlgebraicModuliForArithmeticGeometry §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (wider); [SchemeAndStackFoundations §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [FunctorOfPoints §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctorOfPoints) (narrower).  
Needed by 2 papers (not checked):

- [Francis Brown, *Bordifications of the moduli spaces of tropical curves and abelian varieties, and unstable cohomology of \(\mathrm{GL}_{g}(\mathbb{Z})\) and \(\mathrm{SL}_{g}(\mathbb{Z})\)*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01335-y): as Projective space of a vector space (Q-vector spaces, notably the space of symmetric matrices Q(V), with real points)
- [Toni Annala, Marc Hoyois, Ryomei Iwasa, *Algebraic cobordism and a Conner–Floyd isomorphism for algebraic K-theory*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1045): as Projective bundle (relative projective bundles P_X(E)=Proj_X Sym(E) of finite locally free sheaves on derived schemes (rank-one quotient convention), with O(1), P^n=P(O^{n+1}))

### Quadratic operad

Also: Binary quadratic operad; Quadratic presentation of an operad.  
A quadratic operad is P=F(E)/(R), the quotient of the free operad on generators E by the operadic ideal generated by relations R in the weight-two part of F(E). It is binary when E is concentrated in arity two, so that R lies in arity three.

Built on: Free operad; Ideal of an operad.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 2 papers (not checked):

- [Ricardo Campos, Dan Petersen, Daniel Robert-Nicoud, Felix Wierstra, *Lie, associative and commutative quasi-isomorphism*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a1): as Binary quadratic operad (binary quadratic operads without arity-zero generators)
- [Basile Coron, *MATROIDS, FEYNMAN CATEGORIES, AND KOSZUL DUALITY*, Duke Mathematical Journal 174 (2025), no. 11](https://doi.org/10.1215/00127094-2024-0077): as Quadratic operad (LBS-operads: relations in the Feynman-degree-one part of the free operad (composites of two generators))

### Quadratic Poincaré structure

With B_M(X) the derived spectrum of coefficient-valued bilinear forms on a perfect complex, the quadratic Poincaré structure is Q^q_M(X)=B_M(X)_hC₂. Its associated symmetric form is obtained by the norm to B_M(X)^hC₂, using transpose, coefficient involution and Koszul signs.

Built on: Symmetric Poincaré structure; Homotopy orbit.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §6.8a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (same); [HermitianKTheoryOfPoincareCategories §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HermitianKTheoryOfPoincareCategories) (wider).  
Needed by 2 papers (not checked):

- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Quadratic Poincaré structure (general)
- [Baptiste Calmès, Yonatan Harpaz, Markus Land, Denis Nardin, Wolfgang Steimle, Emanuele Dotto, Fabian Hebestreit, Kristian Moi, Thomas Nikolaus, *Hermitian K-theory for stable $\infty$-categories II: Cobordism categories and additivity*, Acta Mathematica 235 (2025), no. 2](https://doi.org/10.4310/acta.2025.n235.n2.a1): as Quadratic Poincaré structure (general: E₁-algebra R over k with an invertible module with involution M)

### Quantum Frobenius morphism

Also: Quantum Frobenius; Lusztig's Frobenius homomorphism.  
For a root of unity ε of order ℓ, Lusztig's quantum Frobenius is the Hopf algebra homomorphism from the specialised divided-power form U_ε to the (divided-power) enveloping algebra of a classical Lie algebra g' of the same or Langlands-dual type (depending on ℓ and the d_i). It sends E_i^{(m)} to e_i^{(m/ℓ_i)} if ℓ_i divides m and to 0 otherwise, and likewise for F. Its kernel is generated by the augmentation ideal of the small quantum group, so the adjoint action of U_ε on the centre of u_ε factors through it and integrates to the algebraic group of g'.

Built on: Lusztig divided-power form; Small quantum group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [QuantumEnvelopingAlgebras §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumEnvelopingAlgebras) (narrower); [QuantumEnvelopingAlgebras §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumEnvelopingAlgebras) (narrower); [QuantumEnvelopingAlgebras §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumEnvelopingAlgebras) (narrower).  
Needed by 2 papers (not checked):

- [Pablo Boixeda Alvarez, Ivan Losev, *Affine Springer fibers, Procesi bundles, and Cherednik algebras*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0027): as Quantum Frobenius morphism (from the Lusztig form at ε to U(g^∨); used to integrate the adjoint action on the small-quantum-group centre to G^∨)
- [Valentin Buciumas, Manish M. Patnaik, *Metaplectic covers of p-adic groups and quantum groups at roots of unity*, Duke Mathematical Journal 174 (2025), no. 16](https://doi.org/10.1215/00127094-2025-0022): as Quantum Frobenius functor (modified-form homomorphism U̇_ζ → U̇ and the induced exact tensor functor Fr: Rep(G∨_ℓ) → Rep(U̇_ζ))

### Quasi-compact quasi-separated algebraic space

Also: qcqs algebraic space.  
An algebraic space is quasi-compact if it admits a finite jointly surjective étale atlas by affine schemes, and quasi-separated if its diagonal is quasi-compact. A spectral algebraic space is called qcqs when its underlying ordinary algebraic space has these properties.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SchemeAndStackFoundations §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Quasi-compact quasi-separated algebraic space (ordinary and spectral algebraic spaces)
- [Toni Annala, Marc Hoyois, Ryomei Iwasa, *Algebraic cobordism and a Conner–Floyd isomorphism for algebraic K-theory*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1045): as Quasi-compact quasi-separated scheme (qcqs derived schemes (via the classical truncation), no noetherian hypothesis)

### Quasi-excellent ring

Also: Quasi-excellent Noetherian ring.  
A Noetherian ring is quasi-excellent if it is a G-ring (all formal fibers of its local rings are geometrically regular) and J-2 (every finite type algebra has open regular locus); excellent rings are the universally catenary quasi-excellent rings.

Built on: J-2 ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §0.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 2 papers (not checked):

- [Linquan Ma, Peter M. McDonald, Rebecca R.G., Karl Schwede, *The Briançon-Skoda theorem for pseudo-rational and Du Bois singularities and uniformity in excellent rings*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10035): as Quasi-excellent ring (general)
- [Amnon Neeman, *Triangulated categories with a single compact generator, and two Brown representability theorems*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01401-5): as Excellent ring (excellent rings (quasi-excellent and universally catenary); the cited strong-generation theorem only needs quasi-excellence)

### Random walk on a group

Also: Random walk on a finite group; Conjugacy-class random walk; Left-invariant random walk.  
For a probability measure P on a group G (finite, or locally compact with P a Borel measure), the random walk driven by P is the Markov chain X_m=x g_1⋯g_m with independent increments g_i of law P; started at the identity, the law of X_m is the convolution power P^{*m}, with P^{*0}=δ_1. When P=U_S is uniform on a finite subset S, e.g. a conjugacy class, it is the simple random walk on the Cayley digraph Cay(G,S).

Built on: Cayley graph.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [RandomWalksOnFiniteGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomWalksOnFiniteGroups) (narrower); [RandomWalksOnFiniteGroups §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomWalksOnFiniteGroups) (narrower).  
Needed by 2 papers (not checked):

- [Michael Larsen, Pham Huu Tiep, *Uniform character bounds for finite classical groups*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.1): as Random walk on a group (finite group, increments uniform on a subset S (e.g. a conjugacy class))
- [Robert M. Guralnick, Michael Larsen, Pham Huu Tiep, *Character levels and character bounds for finite classical groups*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01221-5): as Conjugacy class random walk (finite group, increments uniform on a conjugacy class, started at the identity)

### Rank of an algebraic group

Also: Rank; Absolute rank; Reductive rank; Absolute rank of a reductive group.  
The rank of a smooth connected affine algebraic group G over an algebraically closed field is the dimension of a maximal torus, independent of the choice since maximal tori are conjugate. Over a general field one uses the rank after base change to an algebraic closure (absolute rank), distinguished from the k-rank, the dimension of a maximal k-split torus.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GroupSchemesOverABase §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroupSchemesOverABase) (wider).  
Needed by 2 papers (not checked):

- [Robert M. Guralnick, Michael Larsen, Pham Huu Tiep, *Character levels and character bounds for finite classical groups*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01221-5): as Rank of an algebraic group (over an algebraically closed field)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Absolute rank (general)

### Rational Lusztig series

Also: E(G,s).  
For a connected finite reductive group G^F and a rational semisimple conjugacy class of s in its dual group, the rational Lusztig series E(G^F,s) consists of irreducible characters having nonzero inner product with some R_T^G(θ) for a rational torus-character pair dual to s. The parameter is a rational dual-group conjugacy class, not merely a geometric one.

Built on: Deligne–Lusztig induction; Dual finite reductive group; Rational conjugacy class.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FiniteReductiveGroups §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/FiniteReductiveGroups) (narrower).  
Status of the work: planned for DeligneLusztigTheory, after §1.8.  
Needed by 2 papers (not checked):

- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Rational Lusztig series (general)
- [Britta Späth, *Extensions of characters in type D and the inductive McKay condition, II*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01354-9): as Rational Lusztig series (general; Irr(G^F) as disjoint union of the series)

### Rational representation of an affine group scheme

Also: Representation category; Rep(H); Rational representation; Comodule over the coordinate ring.  
A rational representation of an affine group scheme H over a field k is a k-vector space V with a coaction V→V⊗k[H] satisfying the comodule axioms, equivalently a functorial linear action of H(A) on V⊗A for all k-algebras A; it is the union of its finite-dimensional subrepresentations. Rep(H) denotes the abelian tensor category of these, or in derived settings the presentable stable symmetric monoidal category QCoh(BH) with that heart; it is not the category of abstract representations of H(k).

Built on: Classifying stack; Quasi-coherent module.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ReductiveGroups §Layer 1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (same); [ReductiveGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (same); [SchemeAndStackFoundations §1.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [LanglandsParameterStacks §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (narrower); [BordismFormalGroups §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (narrower).  
Needed by 2 papers (not checked):

- [Sam Raskin, David Yang, *Affine Beilinson-Bernstein localization at the critical level*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.2): as Representation category (derived presentable tensor category Rep(H)=QCoh(BH))
- [Robert Burklund, Zhouli Xu, *The Adams differentials on the classes \(h_{j}^{3}\)*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01298-6): as Comodule (graded comodules over the dual Steenrod algebra over F_2 (abelian, enough injectives))

### Rationalization of a spectrum

The rationalization of a spectrum E is E_Q=E∧HQ, with the natural map induced by the unit of HQ. It is the localization inverting multiplication by every nonzero integer, and satisfies π_i(E_Q)=π_i(E)⊗Z Q.

Built on: Smash product of spectra; Eilenberg–Mac Lane spectrum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [StableHomotopyKTheory §7.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (same); [BordismFormalGroups §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (same).  
Needed by 2 papers (not checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Rationalization of a spectrum (rationalization, often after derived p-completion)
- [Manuel Krannich, Oscar Randal-Williams, *Diffeomorphisms of discs and the second Weiss derivative of BTop(–)*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01436-2): as Rationalisation of a space or spectrum (rationalisation of nilpotent spaces as well as of spectra (rationalised infinite loop spaces))

### Relative algebraic K-theory

Also: Relative K-theory; K-theory of a pair.  
For a map of rings, schemes or stable categories inducing K(X)→K(Y), relative algebraic K-theory is the fiber K(X,Y)=fib(K(X)→K(Y)). For an ideal I⊂R this means K(R,I)=fib(K(R)→K(R/I)), with the connective or nonconnective convention specified before taking the fiber.

Built on: Connective algebraic K-theory; Homotopy fiber.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralAlgebraicKTheory §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (same); [RefinedTraceMethods §4.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (same).  
Needed by 2 papers (not checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Relative K-theory (connective K-theory of (R,(p)), completed or rationalized)
- [Dustin Clausen, Akhil Mathew, Matthew Morrow, *K-theory and topological cyclic homology of henselian pairs*, Journal of the American Mathematical Society (2021)](https://math.uchicago.edu/~amathew/): as Relative algebraic K-theory (connective K-theory of ring–ideal pairs before finite coefficients)

### Relative tensor product of module categories

Also: Relative tensor product of categories; Balanced tensor product; C⊗_A D.  
For a monoidal presentable (e.g. DG) category A, a right A-module category C and a left A-module category D, the relative tensor product C⊗_A D is the geometric realization in Pr^L (resp. DGCat_cont) of the two-sided bar construction with n-simplices C⊗A^{⊗n}⊗D. It corepresents colimit-preserving functors out of C⊗D equipped with A-balancing data.

Built on: Module category over a monoidal category; Lurie tensor product; Homotopy colimit.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [TensorMoritaAndCentres §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TensorMoritaAndCentres) (narrower); [EnhancedDerivedSheaves §E5:abstract.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Status of the work: planned for EnhancedDerivedSheaves, after §E5:presentability.2.  
Needed by 2 papers (not checked):

- [Sam Raskin, David Yang, *Affine Beilinson-Bernstein localization at the critical level*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.2): as Relative tensor product of categories (general)
- [Theo Johnson-Freyd, David Reutter, *Minimal nondegenerate extensions*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1023): as Relative tensor product of module categories (finite semisimple module categories over a (braided) fusion category)

### Renormalized R-matrix

Also: R^ren_{M,N_z}; R-matrix r_{M,N}; Renormalizing coefficient c_{M,N}(z); Rationally renormalizable.  
For M,N in C_g, R^univ_{M,N_z} is rationally renormalizable if f(z)R^univ_{M,N_z}(M⊗N_z)⊂N_z⊗M for some f∈k((z))^×; then there is c_{M,N}(z)∈k((z))^×, unique up to k[z^{±1}]^×, such that R^ren_{M,N_z}:=c_{M,N}(z)R^univ_{M,N_z}: M⊗N_z→N_z⊗M has non-zero specialization at every z=x∈k^×. Its specialization r_{M,N}: M⊗N→N⊗M at z=1 is the R-matrix, non-zero and well defined up to a non-zero scalar; simple modules are rationally renormalizable.

Built on: Universal R-matrix; Spectral parameter shift.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for QuantumEnvelopingAlgebras, after §2.3.  
Needed by 2 papers (not checked):

- [Masaki Kashiwara, Myungho Kim, Se-jin Oh, Euiyong Park, *Monoidal categorification and quantum affine algebras II*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01249-1): as Renormalized R-matrix (general)
- [Sabin Cautis, Harold Williams, *Canonical bases for Coulomb branches of 4d \(\mathcal{N} =2\) gauge theories*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01416-6): as Renormalized r-matrix (abstract system of renormalized r-matrices on a graded monoidal category, with shifts {Λ}, obtained from a factorization structure on the coherent Satake category)

### Rigidly-compactly generated tensor-triangulated category

Also: Big tt-category; Rigidly-compactly generated tt-category.  
A rigidly-compactly generated tensor-triangulated category is a tensor-triangulated category T with arbitrary coproducts, whose tensor product preserves coproducts in each variable and is closed, such that T is compactly generated, the unit is compact, and compact objects coincide with rigid (strongly dualizable) objects. Then T^c is an essentially small rigid tt-category; homotopy categories of Sp, Sp_G, D(R) and Mod_G(R) are examples.

Built on: Tensor triangulated category; Compact object.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MotivesAndAlgebraicCyclesPartII §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII).  
Status of the work: planned for the new roadmap TensorTriangularGeometryDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Tobias Barthel, Natàlia Castellana, Drew Heard, Niko Naumann, Luca Pol, *Quillen stratification in equivariant homotopy theory*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01301-0): as Rigidly-compactly generated tt-category (general)
- [Paul Balmer, Martin Gallauer, *The geometry of permutation modules*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01350-z): as Rigidly-compactly generated tensor-triangulated category (general)

### Segal space

Also: Complete Segal space; Rezk completion.  
A Segal space is a simplicial space X:Δ^op→S whose Segal maps X_n→X₁×_{X₀}⋯×_{X₀}X₁ are equivalences for n≥2. It is complete if the subspace of equivalences in X₁ is equivalent to X₀ via the degeneracy; every Segal space has a Rezk completion, the associated ∞-category.

Built on: Infinity-category of spaces; Homotopy limit.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [EnhancedDerivedSheaves §E0.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Status of the work: planned for PresentableInfinityCategories, after §6.7.  
Needed by 2 papers (not checked):

- [Baptiste Calmès, Yonatan Harpaz, Markus Land, Denis Nardin, Wolfgang Steimle, Emanuele Dotto, Fabian Hebestreit, Kristian Moi, Thomas Nikolaus, *Hermitian K-theory for stable $\infty$-categories II: Cobordism categories and additivity*, Acta Mathematica 235 (2025), no. 2](https://doi.org/10.4310/acta.2025.n235.n2.a1): as Segal space (Segal spaces of Poincaré objects, not necessarily complete)
- [Fabian Hebestreit, Wolfgang Steimle, Yonatan Harpaz, *Stable moduli spaces of Hermitian forms*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10032): as Complete Segal space (complete Segal spaces as models of ∞-categories (Rezk nerve))

### Self-dual semisimple character

Also: Self-dual simple character.  
Over a nonarchimedean local field of odd residual characteristic, let a self-dual semisimple stratum define σ(g)=(g*)⁻¹ on GL(V). A self-dual semisimple character is the restriction to H^{r+1}∩U(h) of a σ-invariant semisimple character of H^{r+1}; the invariant lift is unique by the coprime-action correspondence. A skew semisimple character has a skew supporting stratum, and the simple case has one field block.

Built on: Self-dual stratum; Semisimple character; Glauberman correspondence; Classical group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SmoothRepresentationsOfLocalGroups, after §SR.5.2.  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Self-dual semisimple character (general self-dual characters, including the simple and skew cases)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Self-dual semisimple character (complex self-dual characters, particularly skew semisimple characters)

### Self-dual stratum

A stratum [Λ,n,r,β] in a nondegenerate ε-hermitian space is self-dual when Λ is a self-dual lattice sequence and the adjoint anti-involution satisfies β*=−β. For a semisimple stratum this involution permutes the field blocks; the stratum is called skew semisimple when every block is fixed, equivalently its splitting is orthogonal.

Built on: Stratum; Semisimple stratum; Dual lattice; Symmetric form.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MetaplecticAutomorphicFormsPartII §1.4 Fully ramified characters (Stone–von Neumann with a cyclic centre)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicFormsPartII).  
Status of the work: planned for SmoothRepresentationsOfLocalGroups, after §SR.5.2.  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Self-dual stratum (self-dual semisimple strata with both fixed and exchanged field blocks)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Self-dual stratum (self-dual strata, especially skew semisimple strata)

### Semisimple character

For a semisimple stratum and a fixed additive character ψ_F of conductor p_F, a semisimple character is a character θ of H^{r+1}(β,Λ) whose diagonal-block restrictions are simple characters, whose restrictions to the two off-diagonal unipotent factors are trivial, and which satisfies the approximation recursion. The order defining H^m=H(β,Λ)^×∩P^m is H(β,Λ)=b₀+(H(γ,Λ)∩a_{⌊q/2⌋+1}) at q=−k₀, with minimal base b₀+a_{⌊n/2⌋+1}; at level zero the recursive condition is θ=θ₀ψ_{β−γ} on H^{⌊q/2⌋+1}, for θ₀∈C(Λ,0,γ) and ψ_b(1+x)=ψ_F(Tr_F(bx)), where Tr_F is the ordinary matrix trace on End_F(V). Higher-level families are restrictions of level-zero families, and the null family contains only the trivial character.

Built on: Semisimple stratum; Simple character; Stratum approximation; Endomorphism filtration of a lattice sequence.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometryOfNumbersAndQuadraticArithmetic §2.9 Signed hermitian forms over a local field of odd residue characteristic](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic).  
Status of the work: planned for SmoothRepresentationsOfLocalGroups, after §SR.5.2.  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Semisimple character (general semisimple lattice-sequence characters)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Semisimple character (complex semisimple characters for classical-group constructions)

### Semisimple factor

A semisimple factor of a connected semisimple Lie group is a connected closed normal subgroup associated to a sum of simple ideals in its Lie algebra. In a center-free group it is the product of a subset of the simple direct factors; with finite center the corresponding decomposition is a finite central product.

Built on: Almost simple Lie group; Semisimple Lie group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RealSemisimpleLieGroups §2.1 Real rank, factors and higher rank](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Status of the work: planned for RealSemisimpleLieGroups, after §2.1.  
Needed by 2 papers (checked):

- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Semisimple factor (general)
- [Mikolaj Fraczyk, Tsachik Gelander, *Infinite volume and infinite injectivity radius*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.6): as Semisimple factor (general)

### Semisimple stratum

A non-null stratum [Λ,n,r,β] is semisimple if ν_Λ(β)=−n and there is a decomposition V=⊕_iV_i splitting Λ and β such that each [Λ_i,n_i,r,β_i] is simple, where n_i=max(−ν_{Λ_i}(β_i),r). For distinct i,j, the combined stratum [Λ_i⊕Λ_j,max(n_i,n_j),r,β_i⊕β_j] must not be equivalent to a simple stratum; include the null stratum as well. The resulting coefficient algebra F[β] is a product of the fields F[β_i].

Built on: Stratum; Simple stratum.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MetaplecticAutomorphicFormsPartII §1.4 Fully ramified characters (Stone–von Neumann with a cyclic centre)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicFormsPartII); [MetaplecticAutomorphicFormsPartII §3.4 Isotropic induction for fully ramified characters](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicFormsPartII).  
Status of the work: planned for SmoothRepresentationsOfLocalGroups, after §SR.5.2.  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Semisimple stratum (general direct-sum field blocks, possibly inseparable)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Semisimple stratum (semisimple strata supporting classical-group types)

### Separable algebra object

Also: Separable algebra; Separable monoid; Separable ring object.  
In a monoidal (additive) category, an algebra A with multiplication μ:A⊗A→A is separable if μ admits a section σ:A→A⊗A that is a morphism of A–A-bimodules, i.e. (μ⊗1)(1⊗σ)=σμ=(1⊗μ)(σ⊗1). For modules over a commutative ring R this is the classical separable R-algebra, A projective over A⊗_R A^op; in tensor-triangular geometry one uses commutative separable algebras in a tt-category.

Built on: Monoidal infinity-category; Tensor triangulated category.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TensorGroupActionsAndEquivariantization §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TensorGroupActionsAndEquivariantization); [DGAInfinity §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity).  
Status of the work: planned for FiniteTensorAndExactModuleCategories, after §1.2.  
Needed by 2 papers (not checked):

- [Gregory Arone, Tobias Barthel, Drew Heard, Beren Sanders, *The spectrum of excisive functors*, Inventiones mathematicae 241 (2025), no. 2](https://doi.org/10.1007/s00222-025-01338-9): as Separable algebra object (algebra objects in a symmetric monoidal (tensor triangulated) category)
- [Theo Johnson-Freyd, David Reutter, *Minimal nondegenerate extensions*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1023): as Separable monad (separable monads: separable algebras in End_C(X) of a linear bicategory, and their splitting through adjunctions); Separable algebra object (algebra objects in a fusion category, including half-braided algebras)

### Sheaf of spaces

Also: Space-valued sheaf.  
A sheaf of spaces on a site is a functor to homotopy types on the opposite site category which takes every covering sieve to a limit diagram. Equivalently it satisfies Čech descent, including products for covering families; hyperdescent is a further condition.

Built on: Homotopy limit.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §E2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (same).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Sheaf of spaces (infinity-categorical sheaves on algebraic sites)
- [Toni Annala, Marc Hoyois, Ryomei Iwasa, *Algebraic cobordism and a Conner–Floyd isomorphism for algebraic K-theory*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1045): as Zariski sheaf (Zariski sheaves of anima (or of spectra) on (derived) schemes)

### Shifted duality

Also: Shifted duality coefficient.  
If D is an exact duality on a stable category, its j-shifted duality is D_j(X)=D(X)[j], with the biduality identification transported using the signed symmetry of shifts. For coefficient dualities D_M(X)=RHom_R(X,M) this is the duality with coefficient M[j]; the Koszul rule (−1)^{ab} governs interchange of homogeneous degrees a,b.

Built on: Derived category of an A-infinity algebra; Derived tensor product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §6.8a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (same).  
Needed by 2 papers (not checked):

- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Shifted duality coefficient (coefficient shifts M[j], especially residue coefficient shifted by −1)
- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable $\infty $-categories III: Grothendieck—Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.2): as Shifted coefficient duality (coefficient shifts M[j], e.g. the residue coefficient (M/pM)[−1])

### Shilov-boundary parabolic

Also: Shilov-boundary parabolic and isotropic flag.  
For a bounded Hermitian symmetric domain of tube type, the Shilov boundary is the minimal closed subset of its boundary on which every function holomorphic in the domain and continuous on its closure attains its maximum modulus. The stabilizer of a Shilov-boundary point in the real automorphism group is its Shilov-boundary parabolic, a maximal real parabolic.

Built on: Hermitian symmetric space of tube type; Parabolic subgroup of a reductive algebraic group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ShimuraData, after §2.2.  
Needed by 2 papers (not checked):

- [Steven Bradlow, Brian Collier, Oscar García-Prada, Peter B. Gothen, André Oliveira, *A general Cayley correspondence and higher rank Teichmüller spaces*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.1): as Shilov-boundary parabolic and isotropic flag (tube-type Shilov boundary; input also specifies orthogonal isotropic flags)
- [Olivier Guichard, Anna Wienhard, *Generalizing Lusztig’s total positivity*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01303-y): as Shilov boundary (Shilov boundary G/P_{α_r} of a Hermitian symmetric space of tube type)

### Short symmetric L-group

Also: Nonperiodic symmetric L-group; Ranicki original symmetric L-group.  
For n≥0, the short symmetric L-group is the abelian group of length-n symmetric Poincaré chain complexes modulo bordism by length-(n+1) symmetric Poincaré pairs. Addition is orthogonal sum and the inverse reverses the symmetric structure; no 4-periodic identification is imposed.

Built on: Symmetric Poincaré chain complex; Symmetric Poincaré pair.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HermitianKTheoryOfPoincareCategories §4.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HermitianKTheoryOfPoincareCategories) (wider).  
Needed by 2 papers (not checked):

- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Short symmetric L-group (general)
- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable $\infty $-categories III: Grothendieck—Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.2): as Short symmetric L-group (general; its spectrum is τ_≥0 L^gs)

### Smashing localization

A localization L of a monoidal category is smashing if there is a natural equivalence L(X)≃X⊗L(1) compatible with its unit X→L(X). In the stable spectral setting this identifies the localization with tensoring by the idempotent object L(1).

Built on: Monoidal infinity-category.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeneralAlgebraicKTheoryPartII §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheoryPartII); [BordismFormalGroups §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups).  
Status of the work: planned for the new roadmap TensorTriangularGeometryDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Smashing localization (localizations of spectral sheaves with sheafified smash product)
- [Gregory Arone, Tobias Barthel, Drew Heard, Beren Sanders, *The spectrum of excisive functors*, Inventiones mathematicae 241 (2025), no. 2](https://doi.org/10.1007/s00222-025-01338-9): as Smashing localization (exact tensor-compatible localizations preserving coproducts, LX≃L1⊗X)

### Spectrum of units

Also: gl₁; gl₁R; Unit spectrum; R^×; GL₁R.  
For an E∞-ring spectrum R, GL_1R⊆Ω^∞R is the union of the components of π_0-classes invertible in π_0R, a grouplike E∞-space under multiplication, and gl_1R is the corresponding connective spectrum. Thus π_0gl_1R=(π_0R)^× and π_kgl_1R≅π_kR for k≥1, although gl_1R and τ_{≥1}R are in general not equivalent as spectra.

Built on: E-n ring spectrum; Infinite loop space; Connective spectrum; Group completion of an E-infinity space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EllipticCohomology §Layer 5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCohomology) (same).  
Needed by 2 papers (not checked):

- [Tobias Barthel, Shachar Carmeli, Tomer M. Schlank, Lior Yanovski, *The Chromatic Fourier Transform*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.5): as Spectrum of units (gl₁ of E∞-rings)
- [Hood Chatham, Jeremy Hahn, Allen Yuan, *Wilson spaces, snaith constructions, and elliptic orientations*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01239-3): as Units spectrum of an E-infinity ring (gl_1 and GL_1 of E∞ rings, BGL_1, adjunction with Σ^∞_+Ω^∞)

### Spherical Witt vector

Also: Spherical Witt ring.  
For a perfect commutative F_p-algebra k, its spherical Witt ring W_S(k) is the connective p-complete E∞-ring lifting k over the p-complete sphere, characterized by a specified equivalence W_S(k)∧_S HF_p≃Hk in the spherical Witt lifting construction. It has π₀W_S(k)=W(k), a natural truncation map to HW(k), and a functorial Frobenius induced by the Frobenius of k; the lifting property, rather than π₀ alone, specifies the object.

Built on: E-n ring spectrum; Derived p-completion; Eilenberg–Mac Lane spectrum; Smash product of spectra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RefinedTraceMethods §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (same); [StableHomotopyKTheoryPartII §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheoryPartII) (narrower).  
Needed by 2 papers (not checked):

- [Ruochuan Liu, Guozhen Wang, *Topological cyclic homology of local fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Spherical Witt vector (perfect characteristic-p coefficient ring k and its spherical Witt lift)
- [Shachar Carmeli, Thomas Nikolaus, Allen Yuan, *Maps between spherical group rings*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01446-0): as Spherical Witt vectors (general (perfect F_p-algebras κ), characterised by its universal property among p-complete E∞-rings)

### Splitting modular system

Also: ell-modular system; ℓ-modular system.  
A p-modular system is a triple (K,O,k) with O a complete discrete valuation ring, fraction field K of characteristic zero and residue field k of characteristic p. It is splitting for the finite groups under consideration if both K and k are splitting fields for all those groups, meaning their simple modules are absolutely irreducible.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ModularCharactersAndBlocks §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularCharactersAndBlocks) (narrower); [ModularCharactersAndBlocks §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularCharactersAndBlocks) (narrower).  
Status of the work: planned for ModularCharactersAndBlocks, after §1.1.  
Needed by 2 papers (checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Splitting modular system (sufficiently large ℓ-adic system for nondefining-characteristic theory)
- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Splitting modular system (splitting ℓ-modular system for all groups and subgroups involved)

### Springer correspondence

Let G be connected reductive over an algebraically closed field of characteristic different from l, and use representations and local systems over an algebraic closure of Q_l. The ordinary Springer correspondence injects irreducible representations of its Weyl group into pairs consisting of a geometric unipotent orbit and an irreducible G-equivariant l-adic local system, using the commuting Weyl and centralizer-component-group actions on top Springer-fiber cohomology. Normalize the Weyl action so that the trivial representation corresponds to the regular unipotent orbit with trivial local system.

Built on: Centralizer component group; Lisse l-adic sheaf; Springer fiber; Unipotent conjugacy class; Weyl group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NilpotentOrbits, after §9.1.  
Needed by 2 papers (checked and corrected):

- [Meinolf Geck, *Green functions and Glauberman degree-divisibility*, Annals of Mathematics 192 (2020), no. 1](https://doi.org/10.4007/annals.2020.192.1.4): as Springer correspondence (geometric decomposition and Grothendieck-cover normalization)
- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Springer correspondence (pairs (O,ψ) via component-group representations)

### Springer resolution

Also: Springer map; Ñ.  
For a connected reductive group G with Borel subgroup B and n the Lie algebra of its unipotent radical, the Springer resolution is the proper G-equivariant map π:Ñ=G×^B n→N, [g,x]↦Ad(g)x, onto the nilpotent cone; Ñ is identified with T^*(G/B) when a nondegenerate invariant form identifies (g/b)^* with n. It is a resolution of singularities whose fibres are the Springer fibres, and it is equivariant for the dilation action of G_m.

Built on: Nilpotent cone; Flag variety; Cotangent bundle; Associated bundle; Springer fiber.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [NilpotentOrbits §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentOrbits) (narrower); [SpringerResolutionAndCharacteristicCycles §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (narrower); [SpringerResolutionAndCharacteristicCycles §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (narrower).  
Needed by 2 papers (not checked):

- [Pramod N. Achar, William Hardesty, *Silting complexes of coherent sheaves and the Humphreys conjecture*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0060): as Springer resolution (G×G_m-equivariant, weight −2 dilation on N)
- [David Ben-Zvi, Harrison Chen, David Helm, David Nadler, *Coherent Springer theory and the categorical Deligne-Langlands correspondence*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01224-2): as Springer resolution (reduced incidence variety Ñ=G×^B n ≅ T^*(G/B) over the nilpotent cone)

### Stratum

Also: Lattice stratum.  
Over a nonarchimedean local field, a lattice stratum is a quadruple [Λ,n,r,β] with Λ a lattice sequence, integers n≥r≥0 and β∈a_{−n}(Λ). Strata with the same Λ,n,r are equivalent when their final entries differ by a_{−r}(Λ); a null stratum is [Λ,r,r,0].

Built on: Endomorphism filtration of a lattice sequence.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SmoothRepresentationsOfLocalGroups §Maximal distinguished cuspidal types](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups).  
Status of the work: planned for SmoothRepresentationsOfLocalGroups, after §SR.5.2.  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Stratum (lattice sequences in End_F(V), including null strata)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Stratum (lattice sequences in End_F(V), including null strata)

### Stratum approximation

Also: Simple approximation; Semisimple approximation.  
For a nonminimal simple or semisimple stratum with q=−k₀(β,Λ), an approximation at critical depth is a simple or semisimple stratum [Λ,n,q,γ] equivalent to [Λ,n,q,β], so β−γ∈a_{−q}(Λ). In the semisimple case γ is chosen block diagonal for the original splitting, although its own splitting may be coarser; the approximation has smaller critical exponent, allowing recursive descent. At the minimal base q=n use the null approximation γ=0.

Built on: Simple stratum; Semisimple stratum; Critical exponent of a stratum; Minimal element of a local field extension.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SmoothRepresentationsOfLocalGroups, after §SR.5.2.  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Stratum approximation (simple and semisimple block-compatible approximations)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Stratum approximation (simple and semisimple approximations for character recursion)

### Strong generator

Also: Strongly generating object; Rouquier dimension; Strong generation with coproducts; Dimension of a triangulated category; Rdim.  
An object G of a triangulated category T is a strong generator if T = ⟨G⟩_N for some N, i.e. every object is a summand of one built from finite sums of shifts of G by at most N−1 extensions; the least such N−1 is the Rouquier dimension. In a category with coproducts the coproduct variant asks T = closure ⟨G⟩^{(−∞,∞)}_N with arbitrary coproducts of shifts in place of finite sums.

Built on: Subcategory generated in finitely many steps.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap TriangulatedGenerationAndDecompositionsDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Amnon Neeman, *Triangulated categories with a single compact generator, and two Brown representability theorems*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01401-5): as Strong generator (coproduct version T = ⟨G'⟩-bar^{(−∞,∞)}_N, e.g. D_qc(X) with G' ∈ D^b_coh(X) for X over a quasi-excellent ring of finite Krull dimension)
- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Rouquier dimension (D^b(Coh) of toric varieties and stacks)

### Sullivan polynomial de Rham forms

Also: A_PL; Piecewise polynomial differential forms; Sullivan's polynomial forms; Sullivan polynomial differential form algebra; Sullivan polynomial forms.  
For q ≥ 0 let (A_PL)_q = Λ(t_0,…,t_q, dt_0,…,dt_q)/(Σ t_i − 1, Σ dt_i), the free graded-commutative Q-algebra with |t_i| = 0, |dt_i| = 1 and d(t_i) = dt_i modulo these relations; these form a simplicial CDGA. For a simplicial set K, A_PL(K) is the CDGA of simplicial maps K → A_PL (compatible polynomial forms on the simplices of K), and for a space X, A_PL(X) = A_PL(Sing X); this contravariant functor is connected to rational singular cochains by natural quasi-isomorphisms of dg algebras.

Built on: Commutative differential graded algebra; Singular cochain algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RationalHomotopyModels §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RationalHomotopyModels) (wider); [RationalHomotopyModels §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RationalHomotopyModels) (wider); [RationalHomotopyModels §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RationalHomotopyModels) (wider); [RationalHomotopyModels §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RationalHomotopyModels) (wider).  
Needed by 2 papers (not checked):

- [Pedro Boavida de Brito, Joana Cirici, Geoffroy Horel, *Equivariant formality of the little disks operad*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10029): as Sullivan polynomial forms (spaces via singular simplicial sets, rational coefficients)
- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Sullivan polynomial differential form (rational homotopy type of complex algebraic varieties)

### Symmetric Poincaré chain complex

For a ring with coefficient duality, an n-dimensional symmetric Poincaré chain complex is a bounded finite projective chain complex C with a cycle representing a class in H_n(Hom_R(DC,C)^hC₂) whose leading term gives a chain homotopy equivalence DC[n]→C. In the short version, n≥0 and C is supported in homological degrees 0,…,n; the C₂-action is the graded transpose with the coefficient involution.

Built on: Symmetric Poincaré structure; Homotopy fixed point.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HermitianKTheoryOfPoincareCategories §4.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HermitianKTheoryOfPoincareCategories) (same); [SymplecticReidemeisterTorsionModSquares §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticReidemeisterTorsionModSquares) (narrower).  
Needed by 2 papers (not checked):

- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Symmetric Poincaré chain complex (short length-n complexes)
- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable $\infty $-categories III: Grothendieck—Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.2): as Symmetric Poincaré complex (short n-dimensional complexes)

### Symmetric Poincaré pair

An (n+1)-dimensional symmetric Poincaré pair is a chain map f:C→D with a relative symmetric cycle (δφ,φ) whose boundary φ makes C an n-dimensional symmetric Poincaré complex and whose relative duality map D^{n+1−*}→Cone(f) is a chain homotopy equivalence. In the short convention C and D are finite projective and supported in degrees 0,…,n and 0,…,n+1 respectively; the relative cycle includes the nullhomotopy making the boundary structure extend over D.

Built on: Symmetric Poincaré chain complex; Homotopy cofiber.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HermitianKTheoryOfPoincareCategories §4.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HermitianKTheoryOfPoincareCategories) (same).  
Needed by 2 papers (not checked):

- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Symmetric Poincaré pair (short finite-projective symmetric pairs)
- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable $\infty $-categories III: Grothendieck—Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.2): as Poincaré pair (short finite-projective pairs)

### Tate diagonal

Also: Relative Tate diagonal; Δ_p.  
For a spectrum X and a prime p, the Tate diagonal Δ_p: X→(X^{⊗p})^{tC_p} (C_p permuting the factors) is the natural transformation of exact functors Sp→Sp whose value on 𝕊 is the canonical map 𝕊→𝕊^{hC_p}→𝕊^{tC_p}; equivalently, it is the unique lax symmetric monoidal transformation id→(−^{⊗p})^{tC_p}. Over a commutative ring spectrum k and for a k-module R, the relative Tate diagonal R→(R⊗_kR)^{tC_p} is Δ_p followed by the map induced by R⊗R→R⊗_kR. For p=2 it gives the R-module structure on M^{tC₂} for an R⊗_kR-module M with involution.

Built on: Tate construction; Topological Singer construction; Smash product of spectra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AInfCohomology §AI.7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower); [StableHomotopyKTheoryPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheoryPartII) (narrower).  
Status of the work: planned for AInfCohomology, after §AI.7.2.  
Needed by 2 papers (checked and corrected):

- [Baptiste Calmès, Yonatan Harpaz, Markus Land, Denis Nardin, Wolfgang Steimle, Emanuele Dotto, Fabian Hebestreit, Kristian Moi, Thomas Nikolaus, *Hermitian K-theory for stable $\infty$-categories II: Cobordism categories and additivity*, Acta Mathematica 235 (2025), no. 2](https://doi.org/10.4310/acta.2025.n235.n2.a1): as Tate diagonal (p=2, relative over k: R→(R⊗_kR)^{tC₂}, giving the R-module structure on M^{tC₂})
- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable $\infty $-categories III: Grothendieck—Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.2): as Tate diagonal (p=2, HR→(HR⊗_HZ HR)^tC₂, giving the R-module structure on HM^tC₂)

### Telescope conjecture for a tensor-triangulated category

Also: Generalized telescope conjecture; Smashing conjecture.  
A rigidly-compactly generated tensor-triangulated category T satisfies the telescope conjecture if every smashing localizing ⊗-ideal, i.e. the kernel of a coproduct-preserving (smashing) Bousfield localization, is generated by the compact objects it contains; equivalently every smashing localization is a finite localization. For Sp it implies Ravenel's telescope conjecture.

Built on: Rigidly-compactly generated tensor-triangulated category; Smashing localization; Thick tensor ideal; Compact object.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap TensorTriangularGeometryDictionary (in preparation).  
Needed by 2 papers (checked):

- [Tobias Barthel, Natàlia Castellana, Drew Heard, Niko Naumann, Luca Pol, *Quillen stratification in equivariant homotopy theory*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01301-0): as Telescope conjecture (as a property) (as a property of T)
- [Gregory Arone, Tobias Barthel, Drew Heard, Beren Sanders, *The spectrum of excisive functors*, Inventiones mathematicae 241 (2025), no. 2](https://doi.org/10.1007/s00222-025-01338-9): as Tensor telescope conjecture (as a property of the category of excisive functors)

### Tits extended Weyl group

Also: Tits extension; Triple exponential operators; s̃_i=exp(e_i)exp(−f_i)exp(e_i); Braid group action on integrable modules.  
On an integrable module V over a Kac–Moody algebra, the operators s̃_i=exp(e_i)exp(−f_i)exp(e_i) are well defined (e_i,f_i act locally nilpotently), map V[λ] to V[s_iλ], and satisfy the braid relations of the Weyl group, so S_i↦s̃_i defines an action of the generalized braid group B_W. The group they generate (in the adjoint representation) is Tits' extension W̃ of W by an elementary abelian 2-group.

Built on: Integrable module over a Kac–Moody algebra; Weyl group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [KacMoody §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody) (narrower); [ReductiveGroups §Layer 7C](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower).  
Needed by 2 papers (checked):

- [Andrea Appel, Valerio Toledano Laredo, *Monodromy of the Casimir connection of a symmetrisable Kac–Moody algebra*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01242-8): as Triple exponential operators (integrable modules over symmetrizable Kac–Moody algebras)
- [Pavel Galashin, Thomas Lam, Melissa Sherman-Bennett, *Braid variety cluster structures, II: general type*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01390-5): as Lift of a Weyl group element (group-level Tits lifts ṡ_i=φ_i([[0,−1],[1,0]]) ∈ N_G(H) and ẇ via reduced words in a pinned simple group (Fomin–Zelevinsky sign))

### Topological full group

Also: Full group; [[G]]; F(G); [[G | X]]; Full group of homeomorphisms.  
For an ample groupoid G with compact unit space, the topological full group F(G) = [[G]] is the group of compact open bisections σ with r(σ) = s(σ) = G^(0) under multiplication of bisections; for locally compact unit space it is the directed union of the F(G|_U) over compact open U ⊆ G^(0), extending by the identity bisection. For a group Γ of homeomorphisms of a space X, the full group [[Γ | X]] is the group of homeomorphisms of X that locally agree with elements of Γ (for compact X, piecewise given by elements of Γ on a finite open cover, clopen for Cantor spaces); it is the topological full group of the groupoid of germs, and the two notions agree as homeomorphism groups for effective groupoids.

Built on: Ample groupoid; Open bisection; Restriction of a groupoid to a subset of the unit space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: being added to OperatorAlgebraDynamics (§D6.FullGroups) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 2 papers (checked):

- [James Belk, Collin Bleak, Francesco Matucci, Matthew C. B. Zaremsky, *Hyperbolic groups satisfy the Boone–Higman conjecture*, Duke Mathematical Journal 175 (2026), no. 9](https://doi.org/10.1215/00127094-2025-0055): as Full group (full group of a group of homeomorphisms (germ groupoid), mainly on Cantor spaces; Γ is full if [[Γ | X]] = Γ)
- [Xin Li, *Ample Groupoids, Topological Full groups, Algebraic K-theory Spectra and Infinite Loop Spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.31): as Topological full group (ample groupoids without effectiveness (a group of bisections), locally compact unit space via the inductive limit)

### Tor functor

Also: Tor group; Tor_i^R(M,N).  
For a ring R, a right R-module M and a left R-module N, Tor_i^R(M,N) is the i-th homology of M⊗_RP_• for a projective resolution P_•→N; it is independent of the resolution and can be computed by resolving either variable. These are the left derived functors of ⊗_R.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DeformationAndDerivedPatchingAlgebra §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra); [InverseGaloisAndArithmeticFundamentalGroupsPartII §From TauCetiRoadmap.DGAInfinity](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroupsPartII); [InverseGaloisAndArithmeticFundamentalGroupsPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroupsPartII).  
Status of the work: planned for NoncommutativeFlatness, after §1.1.  
Needed by 2 papers (checked):

- [Andrei Jaikin-Zapirain, Marco Linton, *On the coherence of one-relator groups and their group algebras*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.4): as Tor group (general)
- [Søren Galatius, Alexander Kupers, Oscar Randal-Williams, *E∞-cells and general linear groups of infinite fields*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0005): as Graded Tor (graded Tor over the N-graded ring Γ_Z[x] (augmentation module Z), with its internal (rank) grading)

### Transfer of semisimple characters

Also: Canonical transfer of characters.  
For realizations of the same semisimple coefficient element β with floor(r/e(Λ_E))=floor(r′/e(Λ′_E)), transfer is the canonical bijection C(Λ,r,β)→C(Λ′,r′,β). On a common underlying space it pairs a character with the unique target character intertwined by the identity, equivalently by the β-centralizer; across spaces it is defined by compatible transfers of the corresponding simple blocks. Transfer commutes with the adjoint involution and therefore restricts to self-dual character families.

Built on: Semisimple character; Self-dual semisimple character; Intertwining of subgroup representations; Lattice sequence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SmoothRepresentationsOfLocalGroups, after §SR.5.2.  
Needed by 2 papers (checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Transfer of semisimple characters (ordinary and self-dual transfer with E-period-normalized levels)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Transfer of semisimple characters (complex ordinary and self-dual transfer; corrected E-period denominator)

### Triangulated category of motives

Also: DM(k); Voevodsky's category of motives; DM_gm(k); Geometric motives; DM(k;F_p); Motivic functor SH(k)→DM(k); Voevodsky triangulated category of motives; DM(k;R); Stable motivic category; Big category of motives.  
Over a perfect field k with coefficient ring R, DM^eff(k,R) is the A¹-localization of the derived category of Nisnevich sheaves of R-modules with transfers on Sm/k. DM(k,R) is obtained from it by ⊗-inverting the Tate object R(1) (Tate spectra); it is a compactly generated tensor triangulated category whose compact part DM_gm(k,R) is the thick subcategory generated by the twists M(X)(n), X smooth, n∈Z. In characteristic zero DM(k) is equivalent to HZ-modules in SH(k), and the free HZ-module functor is the motivic functor SH(k)→DM(k).

Built on: Stable motivic homotopy category; Tensor triangulated category; Nisnevich site.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MotivesAndAlgebraicCycles §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower); [MotivesAndAlgebraicCycles §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Needed by 2 papers (checked and corrected):

- [Peng Du, Alexander Vishik, *On the Balmer spectrum of the Morel–Voevodsky category*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0051): as Voevodsky triangulated category of motives (DM(k), DM^c(k) and DM(k;F_p), with the motivic functor from SH(k))
- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Voevodsky motivic category (integral coefficients and change of coefficients R→F_p; compact part used)

### Truncated Brown–Peterson spectrum

Also: BP⟨n⟩.  
At a prime p and for chosen polynomial generators v_i∈π_{2(p^i−1)}BP, the truncated Brown–Peterson spectrum BP⟨n⟩ is the BP-module quotient by v_{n+1},v_{n+2},… formed by iterated homotopy cofibers and a sequential colimit. For n≥0 its homotopy ring is Z_(p)[v₁,…,v_n], with BP⟨0⟩≃HZ_(p); any associative or higher multiplication is additional compatible structure, not specified by the coefficients alone.

Built on: Brown–Peterson spectrum; Module spectrum; Homotopy cofiber; Homotopy colimit.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [BordismFormalGroups §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (same).  
Needed by 2 papers (checked):

- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Truncated Brown–Peterson spectrum (BP⟨n⟩ with chosen associative multiplications)
- [Hood Chatham, Jeremy Hahn, Allen Yuan, *Wilson spaces, snaith constructions, and elliptic orientations*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01239-3): as Truncated Brown-Peterson spectrum (BP⟨h⟩=BP/(v_{h+1},v_{h+2},…) with Hazewinkel generators)

### Twisted conjugation

Also: θ-conjugacy.  
For a group G and automorphism θ, twisted conjugation is the action x·g=xgθ(x)^{-1}. Its orbits are θ-conjugacy classes, and θ=id recovers ordinary conjugacy.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [BunGAndNewtonStrata §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata) (same); [AutomorphicSpectralTheory §7.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower); [SmoothRepresentationsOfLocalGroups §SR.4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 2 papers (checked):

- [Xuhua He, *Cocenters of p-adic groups, I: Newton decomposition*, Forum of Mathematics, Pi (2018)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/01F1E9B6DCF4D2EE542DC17AC8197077): as Twisted conjugation (local reductive groups and Iwahori–Weyl groups with finite-order apartment action)
- [Jean-François Dat, David Helm, Robert Kurinczuk, Gilbert Moss, *Finiteness for Hecke algebras of 𝑝-adic groups*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1034): as Twisted conjugacy quotient (Ĝ acting by twisted conjugation on the coset Ĝ⋊θ, θ a Frobenius lift; its affine GIT quotient)

### Twisted D-module

Also: Critically twisted D-module; Critical D-module; D_crit(Gr_G).  
Given a twisting on X (a sheaf of twisted differential operators, or a twisting defined by a line bundle, a multiple of one, or a central extension of a group acting on X), a twisted D-module is a module over the corresponding TDO that is quasi-coherent over O_X, or in derived settings a twisted crystal. On the affine Grassmannian the critical twisting is the one attached to the critical level κ_crit=−½κ_Kil, and D_crit(Gr_G) carries a compatible G((t))-action at critical level.

Built on: Sheaf of twisted differential operators; D-module; Critical level; Affine Grassmannian.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SpringerResolutionAndCharacteristicCycles §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles); [PadicFamiliesPartII §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamiliesPartII).  
Status of the work: planned for SpringerResolutionAndCharacteristicCycles, after §8.1.  
Needed by 2 papers (checked):

- [Sam Raskin, David Yang, *Affine Beilinson-Bernstein localization at the critical level*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.2): as Critically twisted D-module (critically twisted D-modules on the affine Grassmannian)
- [Dougal Davis, Lucas Mason-Brown, *The fundamental parallelepiped conjecture for real reductive groups*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2025-0088): as D-module (quasi-coherent D_λ-modules on the flag variety and the strongly K-equivariant ones Mod(D_λ,K))

### Twisted Levi subgroup

A twisted Levi subgroup of a connected reductive k-group G is a smooth closed k-subgroup H that becomes a Levi subgroup of G after a finite separable extension of k. It is tamely ramified if such an extension can be chosen tame; H need not itself be a Levi of a k-parabolic.

Built on: Levi subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ReductiveGroupsPartII §RG2.2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same); [ReductiveGroupsPartII §RG2.3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same).  
Needed by 2 papers (checked):

- [Jessica Fintzen, *Types for tame p-adic groups*, Annals of Mathematics 193 (2021), no. 1](https://annals.math.princeton.edu/2021/193-1/p04): as Twisted Levi subgroup (tamely ramified twisted Levi subgroups over a local field)
- [Loren Spice, *Explicit asymptotic expansions in \(p\)-adic harmonic analysis II*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01410-y): as Tame twisted Levi subgroup (tamely ramified twisted Levi subgroups and nested tame twisted Levi sequences G0⊆…⊆Gℓ=G)

### Unipotent block

Also: Unipotent ell-block; Unipotent Brauer character; Unipotent character and block.  
A unipotent ℓ-block of a connected finite reductive group is a block containing at least one ordinary unipotent character. For a specified finite group of rational points with normal connected-component subgroup, the disconnected convention uses blocks covering a unipotent block of that subgroup; unipotent characters there mean characters lying over unipotent characters of the connected component.

Built on: Block of a finite group; Unipotent character.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DeligneLusztigTheory, after §1.11.  
Needed by 2 papers (checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Unipotent block (connected finite reductive group, all modular simples in a unipotent block)
- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Unipotent character and block (connected and companion disconnected groups; bundled unipotent-character convention)

### Unipotent character

Also: Ordinary unipotent character.  
An ordinary irreducible character χ of a connected finite reductive group is unipotent if ⟨χ,R_T^G(1)⟩≠0 for some F-stable maximal torus T. Equivalently χ lies in the rational Lusztig series E(G,1).

Built on: Deligne–Lusztig induction; Rational Lusztig series.  
Tau Ceti roadmaps: two readers disagree on whether the roadmaps cover it. Places: [FiniteReductiveGroups §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/FiniteReductiveGroups) (wider).  
Needed by 2 papers (checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Unipotent character (general)
- [Britta Späth, *Extensions of characters in type D and the inductive McKay condition, II*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01354-9): as Unipotent character (connected reductive K: the series E(K^F,1)); Unipotent characters of a disconnected centralizer (disconnected centralizers C_H(s)^F: constituents of induced unipotent characters of C°_H(s)^F)

### Unipotent conjugacy class

Also: Geometric unipotent class; Unipotent orbit.  
A unipotent conjugacy class of an algebraic group over an algebraically closed field is an orbit of a unipotent element under the group’s conjugation action. Its closure order is O₁≤O₂ when O₁⊂closure(O₂) in the Zariski topology.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [NilpotentOrbits §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentOrbits) (narrower); [NilpotentOrbits §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentOrbits) (narrower); [FiniteReductiveGroups §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/FiniteReductiveGroups) (narrower).  
Status of the work: planned for ReductiveGroups, after §4.1.  
Needed by 2 papers (checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Unipotent conjugacy class (geometric unipotent classes and strict closure comparisons)
- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Unipotent orbit (classical partition labels and generalized doubling characters)

### Universal R-matrix

Also: R^univ; R^univ_{M,N_z}; Universal R-matrix acting on M⊗N_z; Quasitriangular structure.  
For a quasitriangular (possibly topological) Hopf algebra H, the universal R-matrix is an invertible element R of a completion of H⊗H with Δ^op(x)=RΔ(x)R^{−1}, (Δ⊗id)(R)=R_13R_23 and (id⊗Δ)(R)=R_13R_12; the flip composed with R gives natural isomorphisms M⊗N→N⊗M satisfying the hexagon and Yang–Baxter identities. For a quantum affine algebra the universal R-matrix of U_q(g) does not act on M⊗N for M,N in C_g but converges z-adically on M⊗N_z, giving a k((z))⊗U_q′(g)-linear isomorphism R^univ_{M,N_z}: k((z))⊗(M⊗N_z)→k((z))⊗(N_z⊗M), natural in M and N.

Built on: Quantum affine algebra; Spectral parameter shift; Category of finite-dimensional integrable modules over a quantum affine algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HopfBraidingAndDoubles §1.1 R-matrices and their API](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HopfBraidingAndDoubles) (narrower); [QuantumGroupsAtRootsOfUnity §Braiding.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumGroupsAtRootsOfUnity) (narrower); [QuasiHopfAlgebrasAndTwists §3.1 The quasi-hexagon equations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuasiHopfAlgebrasAndTwists) (narrower).  
Status of the work: planned for HopfBraidingAndDoubles, after §1.1.  
Needed by 2 papers (checked):

- [Masaki Kashiwara, Myungho Kim, Se-jin Oh, Euiyong Park, *Monoidal categorification and quantum affine algebras II*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01249-1): as Universal R-matrix of a quantum affine algebra (quantum affine algebras, acting on M⊗N_z after z-adic completion)
- [Andrea Appel, Valerio Toledano Laredo, *Monodromy of the Casimir connection of a symmetrisable Kac–Moody algebra*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01242-8): as Universal R-matrix of the quantum group (U_ℏ g of a symmetrizable Kac–Moody algebra, acting on category O_∞)

### Universal vector bundle

For a topological group GL_n(F), a universal rank-n F-vector bundle is the associated bundle to a universal principal GL_n(F)-bundle over BGL_n(F), classifying numerable vector bundles by pullback. In the complex case one may use the tautological bundle over the infinite Grassmannian BU(n)=colim_N Gr_n(C^N).

Built on: Associated bundle.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [TopologicalKTheory §T1.6a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalKTheory) (narrower).  
Needed by 2 papers (checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Universal vector bundle (universal complex bundles and their stabilization)
- [Gregory Arone, Tobias Barthel, Drew Heard, Beren Sanders, *The spectrum of excisive functors*, Inventiones mathematicae 241 (2025), no. 2](https://doi.org/10.1007/s00222-025-01338-9): as Universal complex vector bundle (complex rank n via the Grassmannian colimit BU(n); CP^∞=BU(1))

### Unramified character

A smooth character of a reductive p-adic group G is unramified if it is trivial on the subgroup G⁰ generated by compact open subgroups. This is the Bernstein-theory convention used for twisting supercuspidal support, and differs from stronger conventions defined using the full kernel of a Kottwitz map.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SmoothRepresentationsOfLocalGroups §SR.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (same).  
Needed by 2 papers (checked):

- [Jessica Fintzen, *Types for tame p-adic groups*, Annals of Mathematics 193 (2021), no. 1](https://annals.math.princeton.edu/2021/193-1/p04): as Unramified character (complex unramified characters of rational Levi groups)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Unramified character (smooth complex characters of reductive p-adic groups; determinant valuation for GL_n)

### Waldhausen A-theory

Also: A(X); A(*); Algebraic K-theory of spaces; K(S); Algebraic K-theory of the sphere spectrum; Waldhausen A-theory spectrum; A-theory spectrum.  
A(X) is the K-theory spectrum (S•-construction) of the Waldhausen category R_f(X) of finite retractive spaces over X, with weak homotopy equivalences as weak equivalences. Using finitely dominated retractive spaces gives a variant that agrees in positive degrees but whose K_0 is K_0(ℤ[π_1X]) rather than ℤ (for connected X). For connected X, A(X) ≃ K(S[ΩX]) with S[ΩX]=Σ^∞_+ΩX (finitely generated free, respectively compact, modules). So A(*) ≃ K(S), and the linearization K(S)→K(ℤ) is induced by the unit S→Hℤ.

Built on: Connective algebraic K-theory; Waldhausen category; Sphere spectrum; Monoid ring spectrum.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GeneralAlgebraicKTheoryPartII §1.4 Waldhausen A-theory](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheoryPartII) (narrower).  
Needed by 2 papers (checked and corrected):

- [Manuel Krannich, Oscar Randal-Williams, *Diffeomorphisms of discs and the second Weiss derivative of BTop(–)*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01436-2): as Waldhausen A-theory of a point (A(*)=K(S) and the linearization K(S)→K(Z))
- [Baptiste Calmès, Yonatan Harpaz, Markus Land, Denis Nardin, Wolfgang Steimle, Emanuele Dotto, Fabian Hebestreit, Kristian Moi, Thomas Nikolaus, *Hermitian K-theory for stable $\infty$-categories II: Cobordism categories and additivity*, Acta Mathematica 235 (2025), no. 2](https://doi.org/10.4310/acta.2025.n235.n2.a1): as A-theory spectrum (K-theory of compact parametrised spectra with the ξ-twisted duality action)

### Wavefront set

For an admissible representation of a reductive p-adic group admitting a local character expansion, its wavefront set is the set of maximal nilpotent orbits with nonzero coefficient in that expansion in Fourier transforms of orbital measures. Maximality is measured by orbit-closure order, and one must specify whether rational or geometric orbits are being recorded.

Built on: Harish–Chandra character; Nilpotent orbit.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ExceptionalThetaCorrespondencesForG2 §1.10 Finite cubic models for nongeneric G₂](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExceptionalThetaCorrespondencesForG2).  
Status of the work: planned for SmoothRepresentationsOfLocalGroupsPartII, after §3.1.  
Needed by 2 papers (checked):

- [Wee Teck Gan, Gordan Savin, *Howe duality and dichotomy for exceptional theta correspondences*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/232-1): as Wavefront set (geometric nilpotent wavefront support used to characterize exceptional minimal representations)
- [Cheng-Chiang Tsai, *Geometric wave-front set may not be a singleton*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1031): as Wave-front set (rational wave-front set of a representation of p-adic U_7); Geometric wave-front set (geometric wave-front set: images of the rational wave-front orbits in geometric orbits)

### Čech nerve

Also: Čech simplicial scheme; Čech conerve; Amitsur complex; C(Q).  
For a morphism U→X in an (∞-)category with finite fibre products, the Čech nerve is the simplicial object [n]↦U×_X⋯×_X U ((n+1) factors), with faces the projections and degeneracies the diagonals; e.g. for a k-scheme Q it is the simplicial scheme [n]↦Q^{×_k(n+1)}. Dually, for a map A→B of commutative algebras (e.g. commutative ring spectra) the Amitsur complex (Čech conerve) is the cosimplicial A-algebra [q]↦B^{⊗_A(q+1)}, with cofaces inserting units and codegeneracies multiplying adjacent factors; its partial totalizations Tot_s are limits over the cosimplicial degrees ≤s.

Tau Ceti roadmaps: two readers disagree on whether the roadmaps cover it. Places: [EnhancedDerivedSheaves §Layer E5:descent](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (wider); [PerfectoidSpaces §P0.25](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower).  
Needed by 2 papers (checked):

- [Peng Du, Alexander Vishik, *On the Balmer spectrum of the Morel–Voevodsky category*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0051): as Cech simplicial scheme (simplicial scheme C(Q) of Q→Spec k and its suspension spectrum in SH(k))
- [Tobias Barthel, Shachar Carmeli, Tomer M. Schlank, Lior Yanovski, *The Chromatic Fourier Transform*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.5): as Amitsur complex (Amitsur complex of S→HF_p and its partial totalizations S_{p,s})

### π-finite space

Also: Homotopy-finite space; m-finite space; n-finite space.  
A space A is π-finite if π_0A is finite and, at every basepoint, all homotopy groups are finite and vanish above a uniform bound; it is m-finite if moreover it is m-truncated. For example BG is 1-finite for a finite group G, and K(M,n) is n-finite for a finite abelian group M.

Built on: Postnikov truncation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ChromaticHomotopyTheory §4.2 Higher semiadditivity of chromatic local categories](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ChromaticHomotopyTheory) (same); [EtaleHomotopyTypes §6.1 p-finite spaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleHomotopyTypes) (narrower).  
Needed by 2 papers (checked):

- [Tobias Barthel, Shachar Carmeli, Tomer M. Schlank, Lior Yanovski, *The Chromatic Fourier Transform*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.5): as π-finite space (π-finite and n-finite spaces)
- [Shay Ben-Moshe, Shachar Carmeli, Tomer Schlank, Lior Yanovski, *Descent and cyclotomic redshift for chromatically localized algebraic 𝐾-theory*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1052): as π-finite space (general, with m-finite and p-finite variants); π-finite p-group (group objects G with BG a connected π-finite p-space; n-finite p-groups (BG (n+1)-truncated) in Corollary 1.4)

### #P-hardness

Also: #P-hard; #P-completeness; Strong #P-hardness.  
A function g is #P-hard under a class of reductions (parsimonious, or more generally polynomial-time Turing reductions) if every function in #P reduces to g, and #P-complete if moreover g∈#P. Hardness under parsimonious reductions is the strongest common variant, and strong #P-hardness additionally requires numerical inputs to be given in unary.

Built on: #P; Parsimonious reduction; Unary encoding.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: computational complexity: probabilistic, oracle and quantum computation, counting complexity and approximate counting, and locally testable codes.  
Needed by 1 paper (not checked):

- [Christian Ikenmeyer, Greta Panova, *All Kronecker coefficients are reduced Kronecker coefficients*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.23): as #P-hardness (under parsimonious reductions, strong (unary) version)

### A-infinity enhancement

Also: A∞-enhancement.  
An A-infinity enhancement of a k-linear triangulated category T is a pretriangulated k-linear A-infinity category A together with an exact equivalence H⁰(A) ≃ T. We use strict units; a differential graded enhancement is the special case with all operations of arity greater than two zero.

Built on: Cohomology category; Pretriangulated A-infinity category.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ZigzagPreprojective §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZigzagPreprojective); [SmoothRepresentationsOfLocalGroups §SR.0d.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups).  
Status of the work: planned for DGAInfinity, after §5.4.  
Needed by 1 paper (not checked):

- [Alice Rizzardo, Michel Van den Bergh, *A k-linear triangulated category without a model*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.3): as A-infinity enhancement (strictly unital k-linear enhancement; graded and degree-zero formulations)

### A-n bimodule

Also: A_n b–a bimodule.  
For A-n categories A and B over a commutative ring, an A-n B–A bimodule is a graded family M(B,A) with higher left and right actions having one module input and at most n total inputs. After suspension these actions and the category operations define a degree-one bicomodule coderivation whose square vanishes in every permitted arity; in the strictly unital variant binary unit actions are identities and higher unit insertions vanish.

Built on: A-n category.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DGAInfinity, after §2.4.  
Needed by 1 paper (not checked):

- [Alice Rizzardo, Michel Van den Bergh, *A k-linear triangulated category without a model*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.3): as A-n bimodule (strictly unital bimodule over a field; total-input truncation)

### A-n category

Also: A_n-category; Truncated A-infinity category.  
For 0 ≤ n ≤ ∞, an A-n category over a commutative ring has graded morphism modules and operations m_r of degree 2−r for 1 ≤ r ≤ n, satisfying the Stasheff identities in input lengths at most n. We fix cohomological suspension s of degree −1, so b_r=s m_r(s⁻¹)^{⊗r} has degree one and the identities say b²=0 on the truncated tensor coalgebra, with Koszul tensor signs. Strict units, when required, are degree-zero two-sided units for m₂ and annihilate the other operations.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DGAInfinity, after §2.3.  
Needed by 1 paper (not checked):

- [Alice Rizzardo, Michel Van den Bergh, *A k-linear triangulated category without a model*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.3): as A-n category (strictly unital Z-graded category over a field)

### a-truncated induction

Also: Truncated induction.  
For a standard parabolic subgroup W_I of a finite Weyl group W and an irreducible representation E of W_I, a-truncated induction is the sum of those constituents E′ of Ind_{W_I}^W E for which a(E′)=a(E), retaining their multiplicities. It is extended additively when needed.

Built on: Lusztig a-invariant of a character; Weyl group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for InductionRestriction, after Layer 2.  
Needed by 1 paper (not checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Truncated induction (general)
