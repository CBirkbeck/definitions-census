# Algebraic geometry: definitions 801 to 900 of 1332

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Lagrangian intersection

Also: Oriented Lagrangian intersection; d-critical structure on a Lagrangian intersection.  
For holomorphic Lagrangian submanifolds L,M of a holomorphic symplectic manifold S, the Lagrangian intersection is the complex analytic intersection X=L∩M (ideal I_L+I_M) with Bussi's canonical d-critical structure: locally in a Darboux chart S≅T^*L with M the graph of df, f|_{X_red}=0, X=Crit(f) and s=f+I^2. Its virtual canonical bundle is (K_L⊗K_M)|_{X_red}, so square roots of K_L and K_M induce an orientation; reversing the ordered pair (L,M) negates s.

Built on: Lagrangian submanifold; Complex analytic space; d-critical locus; Virtual canonical bundle of a d-critical locus; Square root of a line bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Donaldson–Thomas theory: Behrend functions and BPS sheaves.  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Lagrangian intersection (ordered pair of holomorphic Lagrangians with chosen square roots)

### Lagrangian polarization

Also: polarization of a symplectic vector space; Lagrangian splitting.  
A Lagrangian polarization of a symplectic vector space (or module) (V,Ω) is a decomposition V=V_+⊕V_− into two Lagrangian (maximal isotropic) subspaces; Ω then identifies V_− with the dual of V_+ and V with T^*V_+, giving Darboux coordinates (q,p). In infinite dimension the splitting is taken in the relevant topological or formal sense.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [WeilRepresentationsOnBanachSpacesOfData §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/WeilRepresentationsOnBanachSpacesOfData) (narrower); [MetaplecticAutomorphicForms §0.9a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower).  
Status of the work: planned for MetaplecticAutomorphicForms, after §0.9a.  
Needed by 1 paper (not checked):

- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Lagrangian polarization (ℋ_+=H[z], ℋ_−=z^{-1}H[[z^{-1}]] in Givental's loop space; graded and infinite-dimensional)

### Lagrangian submanifold

Also: Lagrangian subvariety; Holomorphic Lagrangian submanifold.  
In a real or holomorphic symplectic manifold (S,ω) of dimension 2n, a Lagrangian submanifold is an embedded submanifold L of dimension n with ω|_{TL}=0. In the holomorphic setting a Lagrangian subvariety is a locally closed complex analytic subvariety of pure dimension n whose smooth locus is isotropic. Extra data such as a square root of K_L (a complex orientation) are not part of the notion.

Built on: Holomorphic symplectic manifold; Complex analytic subset.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CotangentLagrangian §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/CotangentLagrangian); [FukayaTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory).  
Status of the work: planned for ComplexKahlerGeometry, after §3.4.  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Lagrangian submanifold (holomorphic embedded submanifolds; square root of K_L chosen separately); Lagrangian subvariety (holomorphic Lagrangian subvarieties (pure dimension, isotropic smooth locus); finite unions as supports)

### Landweber ideal

Also: Invariant prime ideal of BP; I(m); I_n.  
For a prime p and 0≤m≤∞, I(m)⊂BP_*=Z_(p)[v_1,v_2,…] is the ideal (v_0,v_1,…,v_{m−1}) with v_0=p; I(0)=0 and I(∞)=(p,v_1,v_2,…). These ideals are prime and invariant under the Landweber–Novikov operations, do not depend on the choice of generators v_i, and (Landweber's theorem) are the only invariant prime ideals.

Built on: Brown–Peterson theory.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BordismFormalGroups §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (same).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Landweber ideal (1≤m≤∞ in BP_*)

### Langlands decomposition

Also: Horospherical decomposition.  
Given a rational parabolic P of a reductive Q-group and a maximal compact subgroup K of its real points, use the Cartan involution to lift the Levi quotient to a θ-stable Levi subgroup. Writing N_P for the unipotent radical, A_P for the positive real points of the Q-split central torus of the Levi quotient, and M_P for the real points of the intersection of kernels of squared rational characters, gives P(R)=N_P(R)A_PM_P and the associated horospherical decomposition G(R)=N_P(R)A_PM_PK.

Built on: Cartan involution.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdelicAlgebraicGroups §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower); [ArithmeticLocallySymmetricSpaces §ALS.2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (same); [RealSemisimpleLieGroups §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Needed by 1 paper (not checked):

- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Langlands decomposition (rational parabolic, Q-split central factor and Cartan-stable Levi lift)

### Lattice vertex algebra

Also: lattice vertex superalgebra; V_Λ; generalized lattice vertex algebra; Kac conformal element.  
For a lattice Λ with an integral symmetric bilinear form Q, the lattice vertex (super)algebra is V_Λ=C[Λ]⊗Sym(t^{−1}h[t^{−1}]), h=Λ⊗C, with fields of e^α given by the standard vertex operators e^αz^{α_0}exp(−Σ_{n<0}α_nz^{−n}/n)exp(−Σ_{n>0}α_nz^{−n}/n) twisted by a 2-cocycle sign. Generalised versions allow a Z/2-graded space Λ_0⊕Λ_1 with odd generators contributing fermionic exterior factors and a lattice mapping to Λ_0; when Q is nondegenerate, a conformal vector is built from dual bases (Kac).

Built on: Vertex algebra; Conformal vector; Free graded-commutative algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [VertexOperatorAlgebrasAndTensorCategories §Layer 0: conformal VOA foundations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VertexOperatorAlgebrasAndTensorCategories) (narrower).  
Status of the work: planned for VertexOperatorAlgebrasAndTensorCategories, after Layer 0.  
Needed by 1 paper (not checked):

- [Arkadij Bojko, Woonam Lim, Miguel Moreira, *Virasoro constraints for moduli of sheaves and vertex algebras*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01245-5): as Lattice vertex algebra (generalized lattice vertex superalgebra C[Λ_sst]⊗SSym from Λ_0⊕Λ_1 with pairing Q, cocycle signs, and Kac’s conformal element for a splitting of Λ_1 into maximal isotropic subspaces)

### Least concave majorant

Also: Upper concave envelope; Concave hull of a function; Upper polygon.  
For a function h:S→R∪{−∞} on a subset S of R^n (in the instance, finitely many points of R), its least concave majorant is the pointwise smallest concave function ĥ on conv(S) with values in R∪{−∞} and ĥ≥h on S; explicitly ĥ(x)=sup{Σλ_i h(s_i) : x=Σλ_i s_i, s_i∈S with h(s_i)>−∞, λ_i≥0, Σλ_i=1}, with sup∅=−∞. For finitely many points of R it is the upper polygon through the points of finite height.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MathematicalStatisticsNonparametric §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalStatisticsNonparametric) (narrower); [SlopesOfHermitianVectorBundles §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SlopesOfHermitianVectorBundles) (narrower).  
Status of the work: planned for ConvexAnalysisAndDuality, after §2.3.  
Needed by 1 paper (not checked):

- [Junyi Xie, *Numerical spectrums control cohomological spectrums*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0080): as Least concave majorant (finitely many abscissae in R with heights in R∪{−∞}; upper polygon, possibly identically −∞)

### Lefschetz defect

Also: δ_X.  
For a projective variety X with N₁(X) finite-dimensional (originally a Fano manifold), the Lefschetz defect is δ_X=max codim_{N₁(X)} N₁(D,X), the maximum over all prime divisors D⊂X of the codimension of the subspace N₁(D,X) spanned by curves in D. It vanishes when every prime divisor carries curves spanning N₁(X).

Built on: Numerical curve subspace of a subvariety; Numerical equivalence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §1.4.  
Needed by 1 paper (not checked):

- [C. Casagrande, *Fano 4-folds with \(b_{2}>12\) are products of surfaces*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01236-6): as Lefschetz defect (smooth complex Fano 4-folds)

### Lefschetz–Verdier trace

Also: Verdier pairing; Cohomological trace.  
For a correspondence c=(c₁,c₂):C→X×_S X and a cohomological correspondence u:c₂^*F→c₁^!F, the Lefschetz–Verdier trace is the class on Fix(c)=C×_{X×_S X}X obtained by restricting the kernel corresponding to u to the diagonal and applying the evaluation F⊗D_X/S F→K_X/S. It lies in H⁰(Fix(c),K_Fix(c)/S) whenever the duality and base-change identifications hold, for example for the constructible finite-Tor ULA objects in the relative setting.

Built on: Verdier dual; Relative dualizing object; Universal local acyclicity; Derived tensor product; Exceptional inverse image.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EtaleDualityAndPerverseSheaves §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [GL2AutomorphicRepresentationsAndTransfer §R17.6.3a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GL2AutomorphicRepresentationsAndTransfer) (narrower).  
Status of the work: planned for EtaleDualityAndPerverseSheaves, after §6.3.  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Lefschetz–Verdier trace (general)

### Left Calabi–Yau structure

Also: Smooth Calabi–Yau structure; Left nCY structure.  
For a smooth dg category A over k, a left n-Calabi–Yau structure is a negative cyclic class η:k[n]→CC^−(A) whose image in Hochschild homology induces a quasi-isomorphism of A-bimodules between the inverse dualizing bimodule A^!=RHom_{A^e}(A,A^e) and the diagonal bimodule, shifted by n. The negative cyclic lift is part of the data.

Built on: Smooth dg category; Negative cyclic complex; Hochschild chain complex; Differential graded module.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DGAInfinity §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (narrower).  
Status of the work: planned for DGAInfinity, after §9.2.  
Needed by 1 paper (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Left Calabi–Yau structure (n=2)

### Left completion of a t-structure

Also: Left-completed derived category.  
For a stable infinity-category C with a t-structure, its left completion consists of towers X_n∈C_{≥−n} with compatible equivalences τ_{≥−n}X_{n+1}≃X_n. The natural functor sends X to its truncation tower; when the relevant limits exist, left completeness says X≃lim_n τ_{≥−n}X for every X.

Built on: Stable infinity-category; Limit in an infinity category.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [EnhancedDerivedSheaves §E2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Status of the work: defined in EnhancedDerivedSheaves §E2.3.  
Needed by 1 paper (not checked):

- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Left-completed derived category (standard t-structure on a derived infinity-category)

### Lift to B_dR^+/ξ²

Also: First-order de Rham lift; B⁺dR/ξ²-lift.  
Let K be a perfectoid extension of Q_p and ξ a generator of ker(θ:B_dR^+→K), so that B_dR^+/ξ² is a square-zero thickening of K. A lift of an adic space X locally of finite type over K (e.g. a smooth rigid curve) is a flat adic space X̃ over Spa(B_dR^+/ξ²) together with an isomorphism X̃×_{B_dR^+/ξ²}K≅X; the choice of lift is extra data.

Built on: De Rham period ring; Smooth morphism of rigid-analytic spaces.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AInfCohomology §AI.6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology).  
Status of the work: planned for AInfCohomology, after §AI.6.5.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as First-order de Rham lift (flat lifts of a smooth projective curve over K)

### Lifting to characteristic zero

Also: Lift to characteristic zero.  
A lifting of a k-scheme X to a specified mixed-characteristic ring R with residue field k is a flat R-scheme Xcal together with an isomorphism Xcal×_R k≅X. Proper, projective or smooth lifting requires that property of Xcal→Spec R; flatness alone is the basic convention. A lifting of a morphism or diagram includes compatible maps whose special fibers recover the given diagram.

Built on: Mixed-characteristic local ring; Projective morphism.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EnriquesSurfacesAndIntegralNonexistence §8.3a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfacesAndIntegralNonexistence); [SchemeAndStackFoundations §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations).  
Status of the work: planned for SchemeAndStackFoundations, after §4.6.  
Needed by 1 paper (not checked):

- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Lift to characteristic zero (flat projective lifts over a fixed mixed-characteristic DVR, with compatible diagrams)

### Line bundle associated to a Cartier divisor

Also: O(D); Divisor line bundle; Invertible sheaf of a Cartier divisor.  
For a Cartier divisor D with local equations f_i, O_X(D) is the invertible subsheaf of K_X generated on U_i by f_i^{−1}; for effective D it is the dual of the ideal sheaf of D and has a canonical section. D↦O_X(D) is a homomorphism from Cartier divisors to Pic(X) whose kernel is the principal divisors, and one writes L(D)=L⊗O_X(D).

Built on: Cartier divisor; Invertible sheaf.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ArakelovGeometryAndAbelianHeights §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §3.4.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Divisor line bundle (O(Σa_ix_i) for marking sections of curve families and twists L(D))

### Line bundle endowed with a map

Also: Endowed with a map; EWM.  
A nef line bundle L on a proper S-scheme X is endowed with a map if there is a proper S-morphism f:X→Y to a proper algebraic space such that an integral closed subscheme V is contracted precisely when L|_V is not relatively big. Here contraction means that the image has strictly smaller dimension on the generic fiber over the image of V in S; the condition specifies the contracted subvarieties, not a chosen power of L as a pullback.

Built on: Nef divisor; Big divisor; Proper morphism of algebraic stacks.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §3.4.  
Needed by 1 paper (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Endowed with a map (relative EWM for a proper scheme over S)

### Linear category over a scheme

Also: S-linear category; S-linear triangulated category; Perf(S)-module category.  
For a scheme S, an S-linear category is an enhanced (pretriangulated dg or stable ∞-) triangulated category C with a module structure over the symmetric monoidal category Perf(S): an action Perf(S)⊗C→C, exact in each variable, with associativity and unit data. For f:X→S, D^b(X) and Perf(X) are S-linear via E⊗^L Lf^*P; a full triangulated subcategory is S-linear if closed under this action, and a semiorthogonal decomposition is S-linear if all its components are.

Built on: Perfect complex; Derived direct and inverse image; Derived tensor product of modules; Pretriangulated dg category; Semiorthogonal decomposition.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeneralAlgebraicKTheoryPartII §8.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheoryPartII) (narrower).  
Status of the work: planned for GeneralAlgebraicKTheoryPartII, after §8.1a.  
Needed by 1 paper (not checked):

- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Linear category over a scheme (subcategories of D^b(X) closed under ⊗^L Lf^*Perf(S); S-linear semiorthogonal decompositions)

### Linear projection

Also: Projection from a linear subspace.  
For a linear subspace W⊂V with centre Λ=P(W)⊂P(V), the linear projection P(V)⇢P(V/W), [v]↦[v mod W], is the rational map defined off Λ; for X⊂P(V) not contained in Λ, its restriction to X has image the closure of the image of X∖Λ.

Built on: Projective variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SchemeAndStackFoundations §4.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §4.18.  
Needed by 1 paper (not checked):

- [Alex Massarenti, Massimiliano Mella, *Bronowski’s conjecture and the identifiability of projective varieties*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2023-0072): as Linear projection (restriction to an embedded variety)

### Linearly compact topological Hopf algebra

Also: Hopf algebra object of Pro(Vect^fd_k); Complete Hopf algebra; Linearly compact Hopf algebra; Profinite Hopf algebra.  
Over a field k, linearly compact topological vector spaces, equivalently Pro(Vect_k^{fd}), are anti-equivalent to Vect_k by continuous duality and carry the completed tensor product. A linearly compact topological Hopf algebra is a Hopf algebra object in this symmetric monoidal category; continuous duality gives an anti-equivalence with ordinary Hopf algebras over k, exchanging commutative and cocommutative.

Built on: Pro-object.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [NonsymmetricTannakaReconstruction §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonsymmetricTannakaReconstruction); [NonsymmetricTannakaReconstruction §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonsymmetricTannakaReconstruction); [AnabelianGeometryAndNonabelianChabauty §Completed path algebra](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty).  
Status of the work: planned for a new roadmap: quantum algebra and tensor categories: quantization of Lie bialgebras, monoidal bicategories and fusion 2-categories, Grothendieck–Verdier categories and modular functors.  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Linearly compact topological Hopf algebra (over a field)

### Liouville domain

Also: Liouville cobordism; Liouville filling; Liouville vector field; exact symplectic filling.  
A Liouville cobordism is a compact manifold W with a 1-form λ such that dλ is symplectic and the Liouville vector field X_λ (ι_{X_λ}dλ=λ) is transverse to ∂W, pointing outward along ∂_+W and inward along ∂_−W, with ∂W=−∂_−W⊔∂_+W; λ then restricts to contact forms on ∂_±W. A Liouville domain is a Liouville cobordism with ∂_−W=∅, and a Liouville filling of a contact manifold (M,ξ) is a Liouville domain with ∂W=M and ker(λ|_M)=ξ; its completion attaches the positive half of the symplectisation of M.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SymplecticFieldTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory) (same); [DGFloer §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower).  
Needed by 1 paper (not checked):

- [Chi Li, Zhengyi Zhou, *Kähler compactification of \(\mathbb{C}^{n}\) and Reeb dynamics*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01377-2): as Liouville filling (Liouville cobordisms and fillings of contact manifolds (M,ξ))

### Liouville fibration

A Liouville fibration is a proper smooth submersion p:M→B from a manifold with corners, together with a 1-form θ on M such that dθ is fiberwise symplectic and every fibre with the restriction of θ is a Liouville domain; ∂M splits into the vertical boundary p^{-1}(∂B) and the horizontal boundary formed by the fibre boundaries, near which the fibration is standard (trivial with θ the pulled-back Liouville form).

Built on: Fiberwise symplectic form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Liouville sectors, stops and partially wrapped Fukaya categories.  
Needed by 1 paper (not checked):

- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Liouville fibration (general)

### Local acyclicity

A morphism f:X→Y is locally acyclic relative to an étale complex F if for every geometric point x of X and every geometric generization t of f(x) in its strict localization, the specialization map F_x→RΓ(X_(x)×_{Y_(f(x))}t,F) is an equivalence. Here X_(x) and Y_(f(x)) are strict localizations, and the condition ranges over all such local geometric fibers.

Built on: Derived global sections; Derived inverse image.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [EtaleCohomologyFoundations §F.2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [VStackSheavesAndLisseCategories §Local acyclicity and universal local acyclicity](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (narrower).  
Status of the work: defined in EtaleCohomologyFoundations §F.2.3.  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Local acyclicity (general)

### Local Artinian algebraic stack

Using the noetherian-stack convention, an Artinian algebraic stack is a noetherian algebraic stack whose topological space is discrete. It is local Artinian if this space consists of a single point; more generally the input calls a quasi-compact quasi-separated stack local when it has a unique closed point.

Built on: Noetherian algebraic stack; Point of an algebraic stack; Quasi-compact morphism; Quasi-separated algebraic stack.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for StackPointsAndResidualGerbes, after §3.1.  
Needed by 1 paper (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Local artinian stack (one-point Artinian stacks)

### Local finite group scheme

A finite group scheme over a field is local if its finite-dimensional coordinate algebra is a local Artinian ring. Equivalently its underlying finite scheme has one point; for a group scheme its unique residue field is the ground field because of the identity section.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (narrower).  
Status of the work: planned for GroupSchemesOverABase, after §4.6.  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Local finite group scheme (finite local group schemes in characteristic two)

### Local injective model structure

Also: Nisnevich-local model structure; Jardine model structure; injective local model structure.  
On (pointed) simplicial presheaves on a site, the local injective model structure has as cofibrations the objectwise monomorphisms, as weak equivalences the local weak equivalences, and as fibrations the maps with the right lifting property against trivial cofibrations; every object is cofibrant. Its fibrant objects are objectwise Kan and satisfy descent for the topology (for the Nisnevich topology, Brown–Gersten descent).

Built on: Local weak equivalence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BousfieldLocalization, after §3.2.  
Needed by 1 paper (not checked):

- [Jean Fasel, *Suslin’s cancellation conjecture in the smooth case*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0076): as Nisnevich-local model structure (Nisnevich site of Sm_k, pointed simplicial presheaves)

### Local model of a toric degeneration

Also: local smoothing model; P_v, P_{τ,x}; k-th order thickening kV†.  
For a polarized integral tropical manifold (B,P,φ) with central fibre X_0†, the local model near a point of X_0∖Z in the chart V(v) is the toric morphism Spec C[P_v]→Spec C[q], q=z^{(0,1)}, with P_v the integral points of the cone over the graph of φ_v in Q_v⊕Z (central fibre V(v)); near a point of Z in the stratum of τ it is Spec C[P_{τ,x}], P_{τ,x}={(m,a_0,…,a_l): a_i≥ψ_{x,i}(m)}, built from φ and the dual monodromy polytopes. The k-th order thickening is the base change to C[q]/q^{k+1} with its divisorial log structure.

Built on: Slab function; Monodromy polytope; Log structure; Multivalued piecewise linear function.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ScatteringDiagrams §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ScatteringDiagrams) (narrower).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Local smoothing model (analytic local models and their k-th order thickenings used to glue smoothings)

### Local system of geometric origin

Also: Local system arising from geometry; Local system of geometric origin (BBD).  
A complex local system V on a smooth complex algebraic variety X is of geometric origin if there are a dense Zariski-open U⊂X and a smooth proper morphism f:Y→U such that V|_U is a direct summand, as a local system, of R^if_*C for some i≥0. Variants allow subquotients or the class stable under standard operations (as in Beilinson–Bernstein–Deligne's 'd'origine géométrique' for perverse sheaves).

Built on: Derived direct image; Smooth morphism; Algebraic variety; Analytification; Monodromy representation of a local system.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MappingClassGroupsAndCanonicalRepresentations §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (same); [EtaleDualityAndPerverseSheaves §5.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (wider).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Local system of geometric origin (direct summand of R^if_*C over a dense Zariski-open subset)

### Localization of a hyperplane arrangement

Also: Localized arrangement; A_E; A_X; Subarrangement at a flat.  
For an edge E∈L(A), the localization A_E={H∈A : E⊂H} is the subarrangement of hyperplanes containing E; after translating a point of E to the origin it is central, with defining polynomial f_E=∏_{H⊃E}α_H. It describes the arrangement near a generic point of E.

Built on: Hyperplane arrangement; Intersection lattice of an arrangement.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TuttePolynomialAndArrangements §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TuttePolynomialAndArrangements).  
Status of the work: defined in TuttePolynomialAndArrangements §3.2.  
Needed by 1 paper (not checked):

- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Localized arrangement (proper edges)

### Localized Chern character

Also: Chern character with supports; Localized Chern character of a complex.  
For a bounded complex E• of vector bundles on a scheme Y that is exact off a closed subscheme X, the localized Chern character ch_X^Y(E•) is a bivariant class in A(X→Y)_Q, built by MacPherson's graph construction. Its image in A(Y→Y)_Q is ch(Σ_i(−1)^iE^i), and it is independent of the choices made.

Built on: Bivariant Chow group; Chern character.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ArithmeticVolumesAndIntegralFormsOnUnitaryShimuraVarieties §8.15e](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/ArithmeticVolumesAndIntegralFormsOnUnitaryShimuraVarieties).  
Status of the work: planned for VirtualFundamentalClass, after §2.5.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Localized Chern character (bounded locally free complexes on a smooth ambient Y exact off X)

### Localizing subcategory

Also: Localizing tensor ideal.  
In a triangulated category with arbitrary small coproducts, a localizing subcategory is a full triangulated subcategory closed under isomorphisms and small coproducts (hence thick); the localizing subcategory generated by a class S is the smallest one containing S. In a tensor triangulated setting, a localizing tensor ideal is moreover closed under tensoring with arbitrary objects.

Built on: Tensor triangulated category.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DGAInfinity §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity); [MotivesAndAlgebraicCycles §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles).  
Status of the work: planned for the new roadmap TriangulatedGenerationAndDecompositionsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Localizing subcategory (also as tensor ideals in motivic localizations)

### Locally equidimensional scheme

A locally noetherian scheme X is locally equidimensional if every local spectrum Spec O_X,x has all its irreducible components of the same dimension. This local condition is not replaced by requiring only equality of dimensions of the global irreducible components.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [KTheoryFiniteLocalFields §3.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KTheoryFiniteLocalFields).  
Status of the work: planned for SchemeAndStackFoundations, after §0.7.  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, *Macaulayfication of Noetherian schemes*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Locally equidimensional scheme (equidimensionality of every local spectrum)

### Locally finite field

A field is locally finite if every finitely generated subfield is finite. Equivalently it is algebraic over a finite prime field F_p, and hence is isomorphic to a subfield of an algebraic closure of F_p.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §2.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII).  
Status of the work: planned for a new roadmap: fields and their Galois cohomology: primary, purely transcendental and locally finite extensions, differential fields, essential dimension, and Kato's ramification of Galois cohomology classes.  
Needed by 1 paper (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Locally finite field (general)

### Locally nilpotent twisted endomorphism

Let C be a stable category with sequential colimits and an invertible tensor object L. A twisted endomorphism N:M→M⊗L is locally nilpotent in the telescope convention if the colimit of M→M⊗L→M⊗L²→⋯, using the iterates of N, is zero; if N is defined only after rationalization, impose this condition on M_Q.

Built on: Stable infinity-category; Tensor-invertible object; Rationalization; Limit in an infinity category.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (four readings). Places: [MotivesAndAlgebraicCyclesPartII §11.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII) (narrower).  
Status of the work: planned for MotivesAndAlgebraicCyclesPartII, after §11.6.  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Locally nilpotent monodromy operator (rational Tate-twisted monodromy N:M→M⊗Q(−1))

### Locally planar curve

Also: Curve with planar singularities.  
A reduced curve over a field is locally planar if at every closed point its local ring has embedding dimension at most two. Over an algebraically closed field this means every completed local ring at a singular point is k[[x,y]]/(f) for a nonzero reduced f; smooth points are allowed.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison).  
Status of the work: planned for SchemeAndStackFoundations, after §4.13.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Locally planar curve (reduced complex curves, e.g. integral spectral curves)

### Locally trivial deformation

Also: Locally trivial family.  
A deformation X→S of a scheme X_0 over a local base is locally trivial if every point of X_0 has an (étale or analytic) neighbourhood U such that the induced deformation of U is isomorphic to the trivial deformation U×S. Such deformations preserve the local singularity types.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SchemeAndStackFoundations, after §4.6.  
Needed by 1 paper (not checked):

- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Locally trivial deformation (normal crossing varieties)

### Locus of local isomorphism of a birational map

Also: lociso(φ); isomorphism locus.  
For a birational map φ:X⇢Y of varieties, lociso(φ) is the largest open subset U of X on which φ is defined and is a local isomorphism, i.e. each point of U has an open neighbourhood mapped isomorphically by φ onto an open subset of Y.

Built on: Algebraic variety; Birational automorphism group.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ResolutionOfSingularitiesCharacteristicZero §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ResolutionOfSingularitiesCharacteristicZero); [SchemeAndStackFoundations §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations).  
Status of the work: planned for SchemeAndStackFoundations, after §4.11.  
Needed by 1 paper (not checked):

- [Andriy Regeta, Christian Urech, Immanuel van Santen, *Group theoretical characterizations of rationality*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01348-7): as Locus of local isomorphism of a birational map (general)

### Log Calabi–Yau pair

Also: Log Calabi–Yau surface; Looijenga pair; Anticanonical pair; Maximal log Calabi–Yau pair; Polarized log Calabi–Yau surface.  
A log Calabi–Yau pair (X,D) is a log canonical pair with X proper (usually projective) and D a reduced effective divisor such that K_X+D∼0. Some conventions only ask for Q-linear or numerical triviality. A Looijenga pair is the case of a smooth projective surface with D a nodal anticanonical cycle of rational curves. The pair is maximal if D has a zero-dimensional stratum, i.e. for surfaces D is nonempty and singular; a polarization is an additional ample line bundle on X.

Built on: Log canonical pair; Canonical divisor; Projective variety.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [LogCalabiYauPairs §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs); [LogCalabiYauPairs §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower); [LogCalabiYauPairs §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower); [LogCalabiYauPairs §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower).  
Status of the work: planned for LogCalabiYauPairs, after §5.3.  
Needed by 1 paper (not checked):

- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Log Calabi–Yau surface (projective surfaces, D reduced with K_Y+D∼0, always maximal; smooth case with normal crossing D); Polarized log Calabi–Yau surface (polarized: a log Calabi–Yau surface with an ample line bundle L)

### Log canonical foliated pair

Also: Foliated log canonical singularities; Canonical foliation singularities; Terminal foliation singularities; Canonical foliated pair.  
A foliated pair (F,Δ) on a normal variety X is terminal, canonical or log canonical if for every proper birational morphism π:Y→X and every π-exceptional prime divisor E one has a(E,F,Δ)>0, ≥0 or ≥−ε(E) respectively, where ε(E)=0 if E is invariant under the pulled back foliation and 1 otherwise. A Q-Gorenstein foliation F is terminal (canonical, log canonical) if (F,0) is; for F=T_X every ε(E)=1 and the usual notions for X are recovered.

Built on: Foliated discrepancy; Invariant subvariety of a foliation; Foliated pair; Prime divisor over a variety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Log canonical foliated pair (terminal, canonical and log canonical foliated pairs; rank-one foliations on threefolds)

### Log canonical place

Also: lc place; Log canonical center.  
For a log canonical pair (X,Δ), an lc place is a nontrivial (divisorial, or more generally real) valuation v with log discrepancy A_{X,Δ}(v)=0; a log canonical center is the center on X of a divisorial lc place, i.e. of a prime divisor E over X with A(E,X,Δ)=0. The lc places form a cone LC(X,Δ) in the valuation space.

Built on: Log canonical pair; Log discrepancy; Center of a valuation; Prime divisor over a variety.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [LogCalabiYauPairs §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower).  
Status of the work: planned for LogCalabiYauPairs, after §3.2.  
Needed by 1 paper (not checked):

- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Log canonical place (nontrivial valuations of log discrepancy zero, the cone LC(X,Δ), and lc centers)

### Log étale morphism

Also: Logarithmically étale morphism.  
A morphism of fine log schemes is log étale if it is locally of finite presentation and has the infinitesimal lifting property with unique lifts for strict square-zero thickenings; equivalently, étale locally it has a chart P→Q with kernel and cokernel of P^gp→Q^gp finite of order invertible on the base and X→Y×_{Spec Z[P]}Spec Z[Q] étale.

Built on: Log smooth morphism; Étale morphism; Toric monoid.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CrystallineCohomology §CR.5:log-algebra.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (same); [HodgeTateAndCanonicalSubgroups §6.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower).  
Needed by 1 paper (not checked):

- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Logarithmically étale morphism (fs log schemes over C, chart criterion in characteristic zero)

### Logarithmic canonical bundle

Also: log canonical bundle; ω^log; ω_{C/S}(Σx_i); log dualizing sheaf.  
For a pointed prestable curve π:C→S with markings x_1,…,x_n, the log canonical bundle is ω^log=ω_{C/S}(x_1+⋯+x_n), the relative dualizing sheaf (invertible since π is lci) twisted by the marking divisor; its degree on a component v of a fibre is 2g(v)−2+n(v), n(v) counting node branches and markings. It is the determinant of the log cotangent sheaf of the associated log curve, and a pointed prestable curve is stable iff ω^log is relatively ample.

Built on: Dualizing sheaf; Prestable curve; Stable pointed curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableReductionPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII) (same).  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Log canonical bundle (pointed prestable curves, relative dualizing sheaf twisted by markings)

### Logarithmic Chow ring

Also: logCH^*; log Chow ring.  
For a log smooth (e.g. toroidal) DM stack X, logCH^*(X) is the colimit, with Q-coefficients, of the Chow rings CH^*(X̃) over log modifications X̃→X with X̃ smooth (equivalently of the operational Chow rings over all log modifications), with transition maps the pullbacks along refinements. For smooth X the pullback CH^*(X)→logCH^*(X) is injective.

Built on: Logarithmic modification; Chow ring; Bivariant Chow group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ToroidalEmbeddings, after §4.4.  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Logarithmic Chow ring (logCH^*(M̄_{g,n}))

### Logarithmic connection

Also: Connection with logarithmic poles; Logarithmic flat bundle.  
For a complex manifold (or smooth variety) X with a normal crossings divisor D, a logarithmic connection on a vector bundle E is a C-linear map ∇:E→E⊗Ω^1_X(log D) satisfying the Leibniz rule; near a component {z=0} its connection matrix has at most a simple pole of the form A(z)dz/z. It is integrable if ∇^2=0; integrable logarithmic connections have regular singularities, and a fixed meromorphic connection may have many logarithmic lattices (Deligne's canonical extension is one choice).

Built on: Connection on a vector bundle; Logarithmic de Rham complex; Simple normal crossing divisor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CrystallineCohomology §CR.5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (wider).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Logarithmic connection (pointed curves (C,D), the specified logarithmic lattice)

### Logarithmic derivation

Also: log derivation; logarithmic tangent sheaf; D_{Y/Z}; T_{Y/Z}(−log).  
For a morphism of log schemes f:(Y,M_Y)→(Z,M_Z) and an O_Y-module L, a log derivation is a pair (∂,δ) of an f^{−1}O_Z-linear derivation ∂:O_Y→L and a monoid homomorphism δ:M_Y→L vanishing on the image of f^{−1}M_Z, with ∂(α(m))=α(m)δ(m). The sheaf D_{Y/Z} of log derivations with values in O_Y is dual to the log differentials Ω^1_{Y/Z}(log); for a normal-crossing divisor it is the sheaf of vector fields tangent to the divisor.

Built on: Log structure; Sheaf of Kähler differentials; Logarithmic de Rham complex.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings). Places: [CrystallineCohomology §CR.DDR.6.3 Derived logarithmic derivations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (same); [CrystallineCohomology §CR.5.1 Log differentials, residues and the Cartier isomorphism](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (same).  
Status of the work: defined in CrystallineCohomology §CR.DDR.6.3.  
Needed by 1 paper (not checked):

- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Logarithmic derivation (étale sheaf of relative log derivations on possibly non-finite-type log schemes)

### Logarithmic double ramification cycle

Also: log DR cycle; logDR_{g,A}.  
For A=(a_1,…,a_n) with Σa_i=k(2g−2+n), choose a log modification ρ:M̃→M̄_{g,n} with an open U⊂M̃ on which the Abel–Jacobi section extends to a morphism aj_A:U→ρ^*J with aj_A^{-1}(e) proper (e.g. Holmes’ universal σ-extending modification); the refined pullback aj_A^![e] of the zero section gives a class in CH^g(M̃) and hence logDR_{g,A}∈logCH^g(M̄_{g,n}), independent of choices. It pushes forward to DR_{g,A}.

Built on: Double ramification cycle; Logarithmic Chow ring; Abel–Jacobi section; Refined Gysin map; Logarithmic modification; Relative Picard functor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MotivicStructuresInModuliOfCurves, after §0.1.  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Logarithmic double ramification cycle (k-twisted log DR in logCH^g(M̄_{g,n}) via Holmes’ modification)

### Logarithmic order of an ideal

Also: log order; relative logarithmic order; logord.  
For an ideal sheaf I on a log regular scheme (or toroidal DM stack) X and a point x, logord_x(I) is the least a such that D^{≤a}(I)_x=O_{X,x}, where D^{≤a} denotes logarithmic differential operators of order ≤a, and ∞ if there is none; a nonzero monomial ideal has infinite order along its vanishing log strata. For a log regular morphism Y→B the relative version uses relative log differential operators, which in the instance is the ordinary order at y of I restricted to the logarithmic fibre through y (a connected component of the fibre of Y→Log_B). The global order is the supremum, and for a marked ideal (I,a) the cosupport is {logord≥a}.

Built on: Logarithmic derivation; Logarithmically regular scheme; Logarithmically regular morphism; Ideal sheaf; Monomial ideal of a log scheme; Stack of log structures.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ResolutionOfSingularitiesCharacteristicZero §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ResolutionOfSingularitiesCharacteristicZero) (narrower).  
Status of the work: planned for ResolutionOfSingularitiesCharacteristicZero, after §1.2.  
Needed by 1 paper (not checked):

- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Relative logarithmic order (relative logarithmic order over a log regular morphism Y→B, via logarithmic fibres)

### Logarithmic point

Also: Log point; Standard log point; Spec C_P.  
For a sharp toric (or fine) monoid P and a field k, the log point Spec(P→k) is Spec k with the log structure associated to P→k, 0↦1 and P∖{0}↦0; equivalently the pullback of the toric log structure of Spec k[P] to its torus-fixed point. The standard log point is P=N, from 0∈A^1.

Built on: Logarithmic structure; Toric monoid; Toric variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CrystallineCohomology §CR.DDR.6.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower).  
Status of the work: planned for CrystallineCohomology, after §CR.DDR.6.19.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Logarithmic point (over C, P toric)

### Logarithmic stable map

Also: Log stable map; Log-stable map.  
A logarithmic stable map over an fs log scheme S to a log scheme X is a pointed log curve C/S with a log morphism f:C→X over S whose underlying map is stable; in the basic (minimal) convention S carries the minimal log structure (Gross–Siebert, Abramovich–Chen). Contact orders at markings and nodes record tangency with the log boundary. Kim's variant maps to expansions of the target, with matching contact orders on the two branches of nodes over the singular locus.

Built on: Logarithmic structure; Fine saturated log structure; Stable map.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Aitor Iribar López, *Noether-Lefschetz cycles on the moduli space of abelian varieties*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10018): as Logarithmic stable map (genus-g one-pointed sources over quasi-stable genus-one targets, matching positive contact orders at nodes)

### Logarithmic stratum

Also: Log stratum; Stratum of a log scheme; Z_σ.  
For a fine (e.g. fs) log scheme X, the logarithmic strata are the connected components of the maximal locally closed subsets on which the characteristic sheaf M̄_X is locally constant, each with its reduced subscheme structure; they form a stratification of X whose closure relations correspond to generization maps of characteristic monoids. For the divisorial log structure of an snc divisor D=ΣD_i on a smooth variety, the strata are the connected components of ∩_{i∈I}D_i∖∪_{j∉I}D_j.

Built on: Log structure; Algebraic stratification; Divisorial log structure; Simple normal crossing divisor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ToroidalEmbeddings §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalEmbeddings) (narrower); [ToroidalEmbeddings §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalEmbeddings) (narrower).  
Status of the work: planned for ToroidalEmbeddings, after §3.5.  
Needed by 1 paper (not checked):

- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Logarithmic stratum (fs log schemes; snc boundary strata; Z_σ the stratum closure)

### Logarithmic tautological ring

Also: logR^*(M̄_{g,n}); log tautological ring.  
The logarithmic tautological ring logR^*(M̄_{g,n})⊂logCH^*(M̄_{g,n}) is the subring generated by the tautological ring R^*(M̄_{g,n})⊂CH^*(M̄_{g,n})⊂logCH^*(M̄_{g,n}) and the image of the piecewise polynomial functions on the tropical moduli cone stack under Φ:PP(Σ_{M̄_{g,n}})→logCH^*(M̄_{g,n}).

Built on: Logarithmic Chow ring; Tautological Chow ring of pointed-curve moduli; Operational Chow class of a piecewise polynomial; Piecewise polynomial function on a cone stack.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MotivicStructuresInModuliOfCurves, after §0.1.  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Logarithmic tautological ring (general)

### Logarithmically regular morphism

Also: log regular morphism; generically log regular morphism; log regularity locus.  
A morphism f:Y→Z of locally noetherian fs log schemes (or log DM stacks) is logarithmically regular if the induced morphism Y→Log_Z to Olsson's stack is regular; equivalently, in a neat chart Y→Z×_{Spec Z[P]}Spec Z[Q], that chart map is regular. Log regular morphisms locally of finite presentation are log smooth; the set of points where f (or a log scheme) is log regular is open, and f is generically log regular if it contains all generic points.

Built on: Stack of log structures; Regular morphism; Chart of a log structure; Logarithmically regular scheme; Log structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CrystallineCohomology, after §CR.5:log-algebra.9.  
Needed by 1 paper (not checked):

- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Logarithmically regular morphism (general, with chart formulation); Logarithmic regularity locus (the open log-regularity locus and generic log regularity / log smoothness)

### Lower Conley–Zehnder index

Also: µ_LCZ; McLean's lower Conley–Zehnder index.  
For a path ϕ:[0,1]→Sp(2n,R) with ϕ(0)=id, McLean's lower Conley–Zehnder index is µ_LCZ(ϕ)=µ_RS(ϕ)−½dim ker(ϕ(1)−id). It is an integer, coincides with µ_CZ when ϕ(1) has no eigenvalue 1, and is the lower semicontinuous extension of µ_CZ to degenerate paths; it grades possibly degenerate Reeb orbits.

Built on: Robbin–Salamon index; Conley–Zehnder index.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HeegaardFloer, after §3.4.  
Needed by 1 paper (not checked):

- [Chi Li, Zhengyi Zhou, *Kähler compactification of \(\mathbb{C}^{n}\) and Reeb dynamics*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01377-2): as Lower Conley–Zehnder index (general)

### Maslov index of a loop of symplectic matrices

Also: Maslov index of a symplectic loop; µ(ψ).  
For a loop ψ:S¹→Sp(2n,R), its Maslov index µ(ψ)∈Z is the degree of the composite S¹→Sp(2n,R)→U(n)→U(1)=S¹, where the middle map is a retraction of Sp(2n,R) onto its maximal compact subgroup U(n) (e.g. via polar decomposition) and the last map is det_C. It is a homotopy invariant, additive under pointwise products and direct sums, and identifies π_1(Sp(2n,R)) with Z.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DGFloer §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (same).  
Needed by 1 paper (not checked):

- [Chi Li, Zhengyi Zhou, *Kähler compactification of \(\mathbb{C}^{n}\) and Reeb dynamics*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01377-2): as Maslov index of a loop of symplectic matrices (general)

### Matlis dual

For a local ring (R,m) with injective hull E of its residue field, the Matlis dual of an R-module M is Hom_R(M,E). A graded version uses the graded injective hull and graded Hom, retaining the chosen grading and degree convention.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [DerivedModuleAlgebra §1.M.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (narrower); [DerivedModuleAlgebra §1.M.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (narrower); [ArtinAlgebras §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ArtinAlgebras) (narrower).  
Status of the work: planned for DerivedModuleAlgebra, after §1.M.2.  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Matlis dual (ordinary and graded local duality)

### Matrix factorization

Also: Category of matrix factorizations; MF(Y,f); Graded matrix factorization; MF^gr.  
For a scheme or quotient stack Y and an invariant function f, a matrix factorization is a Z/2-graded (equivariant) coherent sheaf P=P_0⊕P_1 with an odd endomorphism d satisfying d²=f·id, i.e. maps α:P_0→P_1, β:P_1→P_0 with βα=f and αβ=f; they form a Z/2-graded dg category (Hom differential d_Q a−(−1)^{|a|}a d_P), and MF(Y,f) is its dg quotient by absolutely acyclic objects. In the graded variant an extra G_m-action, commuting with G, with −1 acting trivially and f of weight 2, is used and d:P→P(1).

Built on: Equivariant coherent sheaf; Absolutely acyclic object; Differential graded quotient; Twist of an equivariant sheaf by a character.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [StablePeriodicCurved §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StablePeriodicCurved).  
Status of the work: planned for StablePeriodicCurved, after §7.7.  
Needed by 1 paper (not checked):

- [Tudor Pădurariu, Yukinobu Toda, *Categorical and K-theoretic Donaldson–Thomas theory of C3 (part I)*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0048): as Matrix factorization (equivariant, on quotient stacks, absolute derived dg category); Graded matrix factorization (graded (extra C* with f of weight 2), T-equivariant)

### Maximal Albanese dimension

A smooth proper geometrically connected variety has maximal Albanese dimension if the image of its Albanese morphism has dimension equal to that of the variety. Changing the base point translates the image and does not change this condition.

Built on: Albanese morphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LogicAndDefinabilityInNumberTheoryPartII, after §0.8a.  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Maximal Albanese dimension (smooth proper connected varieties)

### Maximal pro-étale quotient of an affine group scheme

Also: Pro-étale group scheme; G^{proét}; π_0(G); Group scheme of connected components; Étale group scheme.  
An affine group scheme over a field k is étale if it is étale over Spec k, and pro-étale if it is a cofiltered limit of finite étale group schemes (equivalently its Hopf algebra is a union of finite étale k-algebras). Every affine group scheme G has a maximal pro-étale quotient G→π_0(G)=G^{proét}, the limit of all homomorphisms from G to étale affine group schemes; it is faithfully flat, universal among homomorphisms from G to pro-étale group schemes, and its kernel is the identity component G°.

Built on: Profinite group scheme; Finite group scheme; Étale morphism; Quotient homomorphism of affine group schemes.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [NeronModelsAndSemistableAbelianVarieties §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarieties) (narrower); [GroupSchemesOverABase §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroupSchemesOverABase) (narrower).  
Status of the work: planned for GroupSchemesOverABase, after §4.8.  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Pro-étale group scheme and maximal pro-étale quotient (affine group schemes over a field)

### Maximal proper totally geodesic subvariety

A maximal proper totally geodesic subvariety of a ball quotient S is a positive-dimensional totally geodesic closed irreducible subvariety W≠S not strictly contained in any other proper totally geodesic subvariety. Maximality is under inclusion of closed subvarieties and does not count parametrizations or immersions separately.

Built on: Complex ball quotient; Totally geodesic subvariety.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [BallQuotientsAndComplexHyperbolicLattices §12.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices).  
Status of the work: planned for BallQuotientsAndComplexHyperbolicLattices, after §12.1.  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Maximal proper totally geodesic subvariety (maximal positive-dimensional proper subvarieties)

### Maximally degenerate Calabi–Yau space

Also: Gross–Siebert cone construction; 0X(B,P,s); X_0(B,P,s); toric log Calabi–Yau space.  
For an integral tropical manifold (B,P) and open gluing data s, X_0(B,P,s) is the colimit (as a scheme or analytic space) over τ∈P of V(τ)=Spec C[τ^{-1}Σ_v], glued along the open embeddings V(τ)→V(ω) (ω⊆τ) induced by the monoid maps and twisted by s_{ωτ}^{-1}. For compact B its irreducible components are the projective toric varieties of the maximal cells, glued along toric strata as prescribed by P.

Built on: Open gluing data; Monoid ring of a fan; Toric variety; Complex analytic space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Gross-Siebert cone construction (analytic central fibre 0X(B,P,s))

### Meridian of a hypersurface component

Also: Meridian; Normal meridian; Meridian loop.  
For a hypersurface D=⋃D_k in a complex manifold X with complement U and a base point in U, a meridian of D_k is the class in π_1(U) of a loop formed by a path from the base point to the boundary circle of a small complex disc meeting D transversally at one smooth point of D_k lying on no other component, the circle traversed once counterclockwise, and back. Its conjugacy class is independent of choices when D_k is irreducible; local monodromy of a local system around D_k is the action of a meridian.

Built on: Complex analytic subset.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [ComplexTori §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexTori) (narrower).  
Status of the work: planned for ComplexComparisonPartII, after §C-1.4.  
Needed by 1 paper (not checked):

- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Meridian (hyperplane arrangement complements, counterclockwise orientation)

### Meromorphic differential form with poles along a divisor

Also: Ω^p(*D); Rational differential form with poles along a divisor; Forms with arbitrary poles along D.  
For a complex manifold or smooth variety X and a hypersurface D with local reduced equation f, Ω^p_X(*D)=Ω^p_X⊗_{O_X}O_X[1/f] is the sheaf of meromorphic p-forms with poles of arbitrary order only along D, locally η/f^m with η holomorphic; algebraically, on X=Spec R it is Ω^p_R[1/f]. It is closed under d and wedge product and contains the logarithmic forms. It does not allow poles outside D.

Built on: Holomorphic differential form; Sheaf of Kähler differentials; Weil divisor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [QDifferenceIsomonodromy §1.6 Relative difference connections, base change, and descent](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QDifferenceIsomonodromy).  
Status of the work: defined in QDifferenceIsomonodromy §1.6.  
Needed by 1 paper (not checked):

- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Meromorphic differential form (along a hyperplane arrangement; analytic sheaves and algebraic (rational) modules)

### Meromorphic function on an analytic space

Also: sheaf of meromorphic functions; M_X; real-analytic meromorphic function.  
On a ringed space (X,O_X) such as a complex or real-analytic space, the sheaf of meromorphic functions M_X has as sections over U the families of local quotients a/b of sections of O_X with b a non-zero-divisor in every stalk, agreeing on overlaps (the sheaf of total quotient rings); a meromorphic function is a section of M_X. On a reduced irreducible complex space the meromorphic functions form a field, and meromorphic functions need not have pointwise values everywhere.

Built on: Complex analytic space; Real-analytic space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BelyiMaps §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (narrower).  
Status of the work: planned for ComplexComparisonPartII, after §C-1.1.  
Needed by 1 paper (not checked):

- [Olivier Benoist, *Étale cohomology of algebraic varieties over Stein compacta*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01323-2): as Meromorphic function (meromorphic functions on reduced complex spaces); Real-analytic meromorphic function (real-analytic meromorphic functions near a compact set)

### Meromorphic multidifferential

Also: Meromorphic n-differential; Bidifferential; Multidifferential.  
On a Riemann surface (or smooth complex curve) Σ, a meromorphic n-differential is a meromorphic section of K_Σ^{⊠n}=p_1^*K_Σ⊗⋯⊗p_n^*K_Σ on Σ^n; locally f(z_1,…,z_n)dz_1⋯dz_n with f meromorphic, transforming as a differential in each variable separately (not an n-form). For n=2 a bidifferential is symmetric if invariant under swapping the factors, and a fundamental bidifferential has a double pole on the diagonal with leading term dz_1dz_2/(z_1−z_2)^2 (biresidue 1) and no other poles.

Built on: Holomorphic differential form; External tensor product.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integrable hierarchies and cohomological field theories: the KP hierarchy and the Sato Grassmannian, Frobenius manifolds, Givental–Teleman actions and topological recursion.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Meromorphic multidifferential (rational multidifferentials on P¹ and the standard bidifferential with biresidue 1)

### Metric graph

Also: Metric graph with legs; Abstract tropical curve; Abstract 1-complex.  
A metric graph with legs is a finite graph (vertices, bounded edges, and legs: unbounded rays attached to vertices) with a positive real length for each bounded edge; its realization glues intervals [0,ℓ(e)] and half-lines R_{≥0} at the vertices, giving both a metric space and a one-dimensional polyhedral complex. Variants allow loops and multiple edges, vertex weights (genera) and integral lengths.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [TropicalAndBerkovichArithmetic §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower); [ProetaleCohomologyOfPAdicCurvesAndTowers §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProetaleCohomologyOfPAdicCurvesAndTowers) (narrower); [LaplacianSpectraAndSpanningTrees §Metric graphs.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LaplacianSpectraAndSpanningTrees) (narrower).  
Status of the work: defined in TropicalAndBerkovichArithmetic §3.1.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Metric graph with legs (finite simple graphs with legs and positive real edge lengths)

### Microdifferential algebroid

Also: Kashiwara algebroid; E_Y; Ê_Y; Quantization of a contact manifold.  
On a complex contact manifold Y, Kashiwara's microdifferential algebroid E_Y (resp. Ê_Y) is the C-algebroid stack locally equivalent to the half-twisted sheaf of microdifferential operators transported along local contact embeddings U↪P^*X; transition data are quantized contact transformations (filtered algebra isomorphisms lifting the contact map on principal symbols and preserving the adjoint anti-involution), with inner conjugations on triple overlaps. It exists and is unique up to equivalence.

Built on: Algebroid stack; Microdifferential operator; Formal microdifferential operator; Sheaf of twisted differential operators; Holomorphic contact manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Microdifferential algebroid (analytic E_Y and formal Ê_Y)

### Microdifferential operator

Also: Sheaf of microdifferential operators; E_X; Analytic microdifferential operator.  
The subsheaf E_X⊂Ê_X of formal microdifferential operators Σ_{j≤m}p_j whose negative-order symbols satisfy the growth condition: for every compact set there is C>0 with |p_{−j}|≤C^{j+1}j! for all j≥0 (Sato–Kawai–Kashiwara). It is a filtered sheaf of rings containing the pullback of D_X, and Ê_X is its formal completion in negative order; the analytic versus formal distinction matters.

Built on: Formal microdifferential operator; Projectivized cotangent bundle.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SheafConvolutionOnAbelianVarieties §From TauCetiRoadmap.SpringerResolutionAndCharacteristicCycles](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Microdifferential operator (analytic E_X on P*X)

### Mikhalkin multiplicity

Also: multiplicity of a tropical curve; vertex multiplicity; unimodular tropical curve.  
For a 3-valent vertex v of a parametrized plane tropical curve h:Γ→N_R≅R², mult(v)=|det(u_1,u_2)| for the slopes u_1,u_2 of any two of its three edges (independent of the choice by balancing), twice the area of the dual triangle. The Mikhalkin multiplicity of a simple curve is the product of mult(v) over its vertices, and the curve is unimodular when all these determinants equal 1.

Built on: Simple parametrized tropical curve.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic curves and their moduli: quasi-smooth derived stacks, compactified Jacobians and double ramification, stable quasimaps, Severi varieties and tropical plane curves, the prime form and real algebraic curves.  
Needed by 1 paper (not checked):

- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as Mikhalkin multiplicity (vertex and curve multiplicities of simple plane curves; unimodular curves)

### Milnor fiber

Also: Milnor fibre.  
For a holomorphic function germ f at a point x of a complex manifold, the Milnor fibre is MF_x(f)=B_ε(x)∩f^{−1}(f(x)+δ) for 0<|δ|≪ε≪1. Its diffeomorphism type does not depend on these choices, and it has the homotopy type of a finite CW complex, so χ(MF_x(f)) is defined.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AlgebraicTopologyPartII §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopologyPartII); [MixedHodgeModulesAndIrregularHodgeTheory §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory); [FourManifolds §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [S. Feyzbakhsh, R. P. Thomas, *Rank r DT theory from rank 0*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0050): as Milnor fiber (holomorphic germs; Euler characteristic)

### Milnor number

Also: μ(f).  
For a holomorphic germ f:(C^n,0)→(C,0), or f∈C[[z_1,…,z_n]], the Milnor number is μ(f)=dim_C O/J_f, the dimension of the Milnor algebra; it is finite exactly when 0 is an isolated critical point (or not a critical point), and then equals the rank of the reduced middle homology of the Milnor fibre. It is a natural number only under this finiteness, and is infinite otherwise.

Built on: Jacobian ideal.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Milnor number (formal power series, finite case)

### Milnor square

Also: Excision datum; Excision square.  
A Milnor square is a cartesian square of rings A→A/I, B→B/J with the horizontal arrows surjective and a map A→B identifying I with J as nonunital rings. Equivalently it is the pullback along a surjective ring map B→B/J, with A/I mapping to B/J; the square is also a pushout.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicKTheory §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicKTheory) (wider); [RefinedTraceMethodsPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethodsPartII) (same).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as Excision datum (general)

### Minimal exponent

Also: Microlocal log canonical threshold.  
For a nonzero function f with f(x)=0 on a smooth complex variety, the minimal exponent α̃_{f,x} is minus the largest root of the reduced Bernstein–Sato polynomial b_{f,x}(s)/(s+1), and +∞ if that polynomial is 1; the global α̃_f is the minimum over points of the zero locus. It depends only on the hypersurface, satisfies min(α̃_f,1)=lct(f), and α̃_f>1 exactly when the reduced hypersurface has rational singularities (Saito).

Built on: Bernstein–Sato polynomial.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SpringerResolutionAndCharacteristicCycles, after §9.1.  
Needed by 1 paper (not checked):

- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Minimal exponent (local and global minimal exponents of hypersurfaces)

### Minimal model of a foliated pair

Also: Foliated minimal model.  
For a foliated pair (F,Δ) on a normal projective variety X, a minimal model is a birational contraction ψ:X⇢Y to a normal projective variety such that, with G=ψ_*F and Γ=ψ_*Δ, K_G+Γ is Q-Cartier and nef and ψ is (K_F+Δ)-negative: a(E,F,Δ)<a(E,G,Γ) for every ψ-exceptional prime divisor E on X. For F=T_X this is a minimal model of the pair (X,Δ) without Q-factorial dlt requirements.

Built on: Foliated pair; Pulled back foliation; Nef divisor; Birational morphism; Foliated discrepancy; Log minimal model.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicFoliations, after §11.3.  
Needed by 1 paper (not checked):

- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Minimal model of a foliated pair (rank-one foliations on threefolds, output of a foliated MMP)

### Minimal model program with scaling

Also: MMP with scaling.  
Fix a log pair and a divisor A with K_X+Δ+A nef over S. A minimal model program with scaling uses at each step λ=inf{t≥0:K+Δ+tA is nef over S} and a (K+Δ)-negative extremal ray on which K+Δ+λA has degree zero, then transforms A along the contraction or flip.

Built on: Minimal model program; Nef divisor; Cone of curves.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MinimalModelProgramDictionary ([pull request #6482](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6482), open).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Minimal model program with scaling (scaling by an ample effective R-Cartier divisor)

### Minimal resolution

Also: Minimal resolution of a normal surface; Minimal desingularization.  
For a normal surface X, the minimal resolution is a resolution g:Y→X through which every resolution of X factors uniquely. It exists, is unique up to unique isomorphism, and is characterized as the resolution with no (−1)-curve in its exceptional locus, equivalently with K_Y g-nef.

Built on: Resolution of singularities; Nef divisor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [LogCalabiYauPairs §9.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower); [McKaySkewGroup §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/McKaySkewGroup) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §4.5.  
Needed by 1 paper (not checked):

- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Minimal resolution of a surface (normal surfaces)

### Minuscule coweight

A coweight µ of a reduced root datum is minuscule if ⟨α,µ⟩∈{−1,0,1} for every root α. When a positive system is fixed one normally chooses the dominant representative; the condition is invariant under the Weyl group and allows central coweights with all pairings zero.

Built on: Based root datum; Dominant coweight.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroupsPartII §Minuscule coweights and the dominance order](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same).  
Needed by 1 paper (not checked):

- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Minuscule coweight (general)

### Minuscule parabolic subgroup

Also: Cominuscule parabolic subgroup; Minuscule maximal parabolic.  
For an almost simple group G with Borel subgroup B and simple roots indexed by Dynkin nodes, the standard maximal parabolic P_i⊃B omitting node i is minuscule if the fundamental weight ϖ_i is minuscule (|⟨ϖ_i,α^∨⟩|≤1 for all coroots), and cominuscule if the fundamental coweight ϖ_i^∨ is minuscule (equivalently α_i has coefficient one in the highest root). Langlands duality exchanges the two; G/P_i for minuscule P_i is the closed orbit of the highest-weight line in P(V_{ϖ_i}).

Built on: Minuscule coweight; Flag variety of a reductive group; Based root datum; Langlands dual group.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchubertGeometry §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchubertGeometry).  
Status of the work: planned for FlagVarieties, after §2.2.  
Needed by 1 paper (not checked):

- [Thomas Lam, Nicolas Templier, *The mirror conjecture for minuscule flag varieties*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0007): as Minuscule parabolic subgroup (standard maximal parabolics at minuscule or cominuscule nodes)

### Mixed Hodge polynomial

For a complex algebraic variety X, the mixed Hodge polynomial is H(X;x,y,t)=Σ_{p,q,k}h^{p,q;k}(X)x^py^qt^k with h^{p,q;k}=dim_C Gr_F^pGr^W_{p+q}H^k(X;C); a compactly supported version uses H_c^k. It specializes to the Poincaré polynomial at x=y=1 and, in the compactly supported version, to the E-polynomial at t=−1; for varieties of Hodge–Tate type it depends only on xy and t.

Built on: Mixed Hodge structure on algebraic cohomology; Hodge number; Poincaré polynomial; Hodge–Deligne polynomial.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TopologicalMirrorSymmetryForHitchinSystems §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems).  
Status of the work: planned for TopologicalMirrorSymmetryForHitchinSystems, after §0.1.  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Mixed Hodge polynomial (normalized P(Y;q,t)=Σq^{p−k/2}t^{(d−k)/2}dim H^{k,(p,p)} for smooth d-dimensional Y of Hodge–Tate type)

### Mod-p homology cover

Also: Mod p homology cover.  
For a connected locally path-connected semilocally simply connected space X with finite-dimensional H₁(X,F_p), its mod-p homology cover is the connected cover associated to ker(π₁(X)→H₁(X,F_p)). It is a finite Galois cover with deck group H₁(X,F_p), the maximal elementary abelian p-quotient of π₁(X); for smooth proper complex varieties use the corresponding finite étale algebraic cover.

Built on: Galois cover; Complex analytification.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [HeightsRationalPointsAndObstructions §3.8c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions).  
Status of the work: defined in HeightsRationalPointsAndObstructions §3.8c.  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Mod p homology cover (smooth proper complex varieties and their algebraic finite étale covers)

### Modification

Also: proper birational morphism; T-supported modification.  
A modification of a reduced noetherian scheme (or algebraic stack) X is a proper morphism Y→X that is an isomorphism over a dense open U⊂X whose preimage is dense in Y. It is supported in a closed T if it is an isomorphism over X∖T.

Built on: Proper morphism of algebraic stacks.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchemeAndStackFoundations §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations).  
Status of the work: planned for SchemeAndStackFoundations, after §4.11.  
Needed by 1 paper (not checked):

- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Modification (possibly nonrepresentable modifications of DM stacks, with log structures on both sides)

### Module of formal powers

Also: F^S-module; O_X[1/f,s]F^s; Twisted meromorphic power module; Module of formal complex powers; O_X(*f)f^λ.  
For holomorphic (or polynomial) functions f_1,…,f_r on a complex manifold or smooth variety X, f=∏f_k, and either indeterminates s=(s_1,…,s_r) or complex numbers λ, the module of formal powers is the free rank-one O_X[1/f][s]- (resp. O_X[1/f]-) module on a symbol F^s=∏f_k^{s_k} (resp. f^λ), with vector fields acting by δ(aF^s)=(δa+aΣ_ks_kδ(f_k)/f_k)F^s; this makes it a left D_X[s]- (resp. D_X-) module with s central. No branch of f^λ is chosen; for numerical λ it is the rank-one meromorphic connection d+Σλ_kdf_k/f_k on O_X(*f).

Built on: D-module; Meromorphic differential form with poles along a divisor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SpringerResolutionAndCharacteristicCycles, after §9.1.  
Needed by 1 paper (not checked):

- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Twisted meromorphic power module (numerical exponents λ∈C^d along a hyperplane arrangement; also the union of cyclic submodules D_Xf^{λ−p}); Formal parameter power module (indeterminates S=(s_1,…,s_r), local at 0, factorization F of an arrangement equation)

### Module spectrum

Also: Module over a ring spectrum; MGL-module.  
For an associative (homotopy coherently, e.g. E∞) ring spectrum E in a symmetric monoidal stable model or ∞-category of spectra, such as motivic spectra, an E-module is an object M with an action E∧M→M satisfying coherent unit and associativity conditions. The E-modules form a stable category (symmetric monoidal when E is commutative), and extension of scalars M↦E∧M is left adjoint to the forgetful functor.

Built on: Commutative ring spectrum; Symmetric monoidal infinity-category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §E5:abstract.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (same); [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [EnhancedDerivedSheaves §E5:spectra-comparison](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Module spectrum (MGL-modules and isotropic MGL-modules; v_m acting nilpotently)

### Moduli space of local p-adic shtukas

Also: Local shtuka space; Moduli space of p-adic shtukas.  
For a local shtuka datum (G,b,{μ}), the infinite-level local shtuka v-sheaf over the completed reflex field classifies an untilt divisor and a modification of the b-associated G-bundle on the relative Fargues–Fontaine curve of relative position bounded by μ, together with a trivialization of the resulting fiberwise trivial bundle. Equivalently it is the torsor of trivializations of the universal G(Q_p)-local system on the b-admissible de Rham Grassmannian. For compact open K⊂G(Q_p), level K is the quotient by K; μ need not be minuscule.

Built on: Local shtuka datum; de Rham affine Grassmannian; Fargues–Fontaine curve; Torsor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeckeStacksAndLocalShtukas §HS2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (same); [HeckeStacksAndLocalShtukas §HS2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (wider); [HeckeStacksAndLocalShtukas §HS2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (same); [HeckeStacksAndLocalShtukas §HS2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (wider).  
Needed by 1 paper (not checked):

- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Moduli space of p-adic shtukas (one-leg p-adic shtukas of arbitrary cocharacter bound and all compact-open levels)

### Moduli space of parametrized tropical curves

Also: M^trop_{g,n,∇}; moduli space of tropical maps; combinatorial type of a parametrized tropical curve.  
For a lattice N, genus g, degree ∇ and n contracted marked legs, M^trop_{g,n,∇} is the generalized polyhedral cone complex of isomorphism classes of stable parametrized tropical curves of genus g and degree ∇ in N_R with n contracted legs. Curves of a fixed combinatorial type Θ (weighted graph with ordered legs and the slopes of all edges) form the relative interior M_Θ of a polyhedron in R_{>0}^{E(G)}×N_R^{V(G)} (edge lengths and vertex positions, subject to h(v')−h(v)=ℓ(e)u_e), the strata are M_Θ/Aut(Θ), and faces correspond to edge contractions.

Built on: Parametrized tropical curve; Degree of a parametrized tropical curve; Cone stack; Moduli space of tropical curves.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic curves and their moduli: quasi-smooth derived stacks, compactified Jacobians and double ramification, stable quasimaps, Severi varieties and tropical plane curves, the prime form and real algebraic curves.  
Needed by 1 paper (not checked):

- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as Moduli space of parametrized tropical curves (degree ∇ dual to a lattice polygon, n contracted legs, strata M_Θ/Aut(Θ))

### Moduli space of stable pairs

Also: KSBA moduli space; Moduli stack of stable pairs; Kollár–Shepherd-Barron–Alexeev moduli.  
For fixed dimension, coefficients and volume, the moduli stack of stable pairs assigns to a base S the groupoid of stable families of pairs over S (flat, proper, with Kollár's base-change condition). In characteristic zero it is a proper Deligne–Mumford stack of finite type with projective coarse moduli space.

Built on: Stable family; Stable variety; Deligne–Mumford stack; Coarse moduli space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SchemeAndStackFoundations §4.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: in the new roadmap MinimalModelProgramDictionary ([pull request #6482](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6482), open).  
Needed by 1 paper (not checked):

- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as KSBA moduli space of stable pairs (pairs (Y,D+εC) with fixed invariants and coefficients)

### Moduli space of stable vector bundles on a curve

Also: Moduli space of stable bundles; M_C(r,d); SU_C(r,Λ); Fixed-determinant moduli space.  
For a smooth projective curve C of genus g≥2 over an algebraically closed field, r≥1, d∈Z and optionally a line bundle Λ of degree d, M_C(r,d) (resp. SU_C(r,Λ)) is the coarse moduli scheme of stable vector bundles of rank r and degree d (resp. with det E≅Λ): it corepresents the functor of flat families of such bundles over S, taken modulo tensoring with line bundles pulled back from S, and its geometric points are the isomorphism classes of such bundles. It is quasi-projective; when gcd(r,d)=1 it is smooth and projective and a Poincaré family exists.

Built on: Slope-stable vector bundle; Coarse moduli space; Vector bundle; Invertible sheaf.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SchemeAndStackFoundations §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for CountingBundlesAndHallAlgebrasOfCurves, after §7.3.  
Needed by 1 paper (not checked):

- [Jenia Tevelev, Sebastián Torres, *The BGMN conjecture via stable pairs*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0016): as Moduli space of stable vector bundles (rank two with fixed determinant Λ over C; deg Λ odd for smoothness, projectivity and a Poincaré family)

### Moduli space of tropical curves

Also: M_{g,n}^trop; Σ_{M̄_{g,n}}; moduli stack of tropical curves; cone stack of M̄_{g,n}.  
The moduli space of n-marked tropical curves of genus g is the 2-colimit, as a cone stack (or the colimit as a generalized cone complex), over the category G_{g,n} of stable graphs of the edge-length cones σ_Γ=R_{≥0}^{E(Γ)}, with face maps ι_φ:σ_{Γ′}→σ_Γ extending by zero on contracted edges. It is a tropicalization (skeleton) of the toroidal pair (M̄_{g,n},∂M̄_{g,n}).

Built on: Cone stack; Morphism of stable graphs; Tropicalization of a logarithmic scheme; Boundary divisor of the moduli space of stable curves.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConeComplexesAndSubdivisions §References](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConeComplexesAndSubdivisions).  
Status of the work: planned for ConeComplexesAndSubdivisions, after §6.1.  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Tropical moduli cone stack of M̄_{g,n} (cone stack Σ_{M̄_{g,n}} used as a (non-canonical) tropicalization of M̄_{g,n})

### Moduli stack of branchvarieties

Also: Branch_P(X); stack of branchvarieties.  
For a projective scheme X over k with ample O_X(1) and a polynomial P, Branch_P(X) is the stack whose objects over a k-scheme T are proper flat finitely presented families Y→T with geometrically reduced fibres (equidimensional in the equidimensional variant) and a finite T-morphism Y→X×T whose fibres have Hilbert polynomial P for the pullback of O_X(1); arrows are isomorphisms over X×T and pullback gives the fibred structure.

Built on: Branchvariety; Stack; Algebraic stack; Hilbert polynomial.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometry, after §2.1.  
Needed by 1 paper (not checked):

- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Moduli stack of branchvarieties (equidimensional branchvarieties with fixed Hilbert polynomial P, characteristic zero)

### Moduli stack of Gieseker semistable sheaves

Also: Moduli stack of semistable sheaves; Moduli of Gieseker semistable sheaves.  
For a projective scheme S (or a quasi-projective one, with proper supports) with an ample class H and a fixed numerical class v (Hilbert polynomial or Mukai vector), the stack assigns to a test scheme T the groupoid of T-flat coherent sheaves on S×T with support proper over T whose geometric fibres are pure and H-Gieseker semistable of class v. It is an algebraic stack of finite type with a good moduli space whose closed points are S-equivalence classes, represented by polystable sheaves.

Built on: Gieseker stability; Algebraic stack; Good moduli space; Hilbert polynomial; Mukai vector.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SchemeAndStackFoundations §3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometry, after §7.3.  
Needed by 1 paper (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Moduli stack of Gieseker semistable sheaves (surfaces, fixed Mukai vector or Hilbert polynomial, proper support, possibly real ample H)

### Moduli stack of objects in a dg category

Also: Derived moduli stack of objects; Moduli of pseudo-perfect modules; Toën–Vaquié moduli stack.  
For a dg category A of finite type over k, the derived moduli stack of objects M_A sends a connective cdga R to the ∞-groupoid of pseudo-perfect A^op⊗R-modules (perfect over R objectwise) and their equivalences; it is locally geometric and locally of finite presentation. One often restricts to open substacks of objects in the heart of a t-structure, which are 1-Artin, and takes classical truncations.

Built on: Derived stack; Differential graded module; Perfect complex; Commutative differential graded algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Derived moduli stack of objects (1-Artin open substacks of objects in an abelian subcategory of H^0(A), classical truncation)

### Moduli stack of perfect complexes

Also: Toën–Vaquié moduli of objects; M_Perf(X); stack of perfect complexes; rigidified moduli stack.  
For a smooth proper scheme X over a field k (more generally a smooth proper dg category), the moduli stack of perfect complexes M_X is the higher (derived) stack sending a (derived) affine scheme Spec A to the ∞-groupoid of perfect complexes on X×Spec A; it is locally geometric and locally of finite presentation (Toën–Vaquié) and contains Coh_X as an open substack of its truncation. It carries a universal complex on M_X×X, the direct-sum map M_X×M_X→M_X and a BG_m-action by scalar automorphisms, whose quotient is the rigidification M_X^rig.

Built on: Perfect complex; Derived stack; Moduli stack of coherent sheaves; Topological K-theory of a dg category.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Arkadij Bojko, Woonam Lim, Miguel Moreira, *Virasoro constraints for moduli of sheaves and vertex algebras*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01245-5): as Moduli stack of perfect complexes (smooth projective complex X: components M_α indexed by K^0_sst(X), rigidification and stack of pairs P_X=M_X×M_X)

### Moduli stack of punctured maps

Also: Moduli stack of basic punctured maps; M(X,β); Moduli stack of basic stable log maps.  
For an fs log scheme X over a log base S and discrete data β (genus, labelled marks and punctures, curve class, contact orders), M(X/S,β) is the stack whose objects over a scheme W are basic stable punctured maps to X over W (with its basic log structure) of type β, and whose arrows are cartesian isomorphisms of punctured curves compatible with maps, markings and log structures. It carries the universal basic log structure and universal punctured curve, its underlying stack is a Deligne–Mumford stack, and the analogous stack of prestable basic maps to the Artin fan is an Artin stack; with no punctures it is the stack of basic stable log maps.

Built on: Basic punctured map; Algebraic stack; Deligne–Mumford stack; Log structure; Moduli stack of stable maps; Artin fan.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Moduli stack of basic punctured maps (basic stable punctured maps with discrete data β, also the Artin-fan variant)

### Moduli stack of quiver representations

Also: Representation moduli stack; Representation stack; Stack of representations of a quiver with relations.  
For a quiver Q, a finitely presented quotient A=CQ/I of its path algebra and a dimension vector d, Rep_d(A)⊂∏_{a:i→j}Hom(C^{d_i},C^{d_j}) is the closed subscheme cut out by the relations, and the moduli stack is [Rep_d(A)/GL_d] with GL_d=∏_iGL_{d_i} acting by change of basis. For a stability condition one takes the open substack of semistable representations, whose good moduli space is the GIT quotient; its closed points are polystable representations, and the map sends a representation to its semisimplification in the category of semistable objects of the same slope.

Built on: Quotient stack; King stability; Good moduli space; Semisimple object; Semisimplification.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CountingBundlesAndHallAlgebrasOfCurves §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves).  
Status of the work: planned for a new roadmap: Donaldson–Thomas theory: Behrend functions and BPS sheaves.  
Needed by 1 paper (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Representation moduli stack (finitely presented quiver algebras, classical relations, King-semistable loci)

### Moduli stack of r-spin structures

Also: Moduli stack of r-th roots; Moduli of r-spin curves; Spin-curve moduli stack; M̄^{r,s}_{g;a}.  
For integers r≥1, s and a_1,…,a_n with Σa_i≡s(2g−2+n) mod r, M̄^{r,s}_{g;a} is the proper Deligne–Mumford stack of stable twisted n-pointed genus-g curves C (balanced, with cyclic stabilizers of order r at markings and nodes) together with a line bundle L and an isomorphism L^{⊗r}≅ω_log^{⊗s}(−Σa_ix_i), where ω_log=ω_C(Σx_i). The forgetful map to M̄_{g,n} remembers the coarse stable pointed curve; the stack carries a universal twisted curve and universal root. Classical r-spin structures are s=1; Jarvis' torsion-free-sheaf compactification and representable-root variants give equivalent models up to normalization.

Built on: Twisted curve; Dualizing sheaf; Invertible sheaf; Moduli stack of stable curves; Deligne–Mumford stack.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for StableReductionPartII, after §0.7.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Moduli stack of r-spin structures (s=−1 and a_i≥0 (negative r-spin), with universal twisted curve and universal root)

### Moduli stack of semistable objects

Also: moduli stack of Bridgeland semistable objects; M^σ(v); moduli stack of semistable sheaves.  
For a smooth projective variety X, a stability condition σ (Bridgeland, with heart A, or Gieseker) and a class v, M^σ(v) is the stack whose T-points are relatively perfect (universally gluable) complexes on X×T whose fibres over geometric points are σ-semistable of class v (with phase in a fixed interval, e.g. objects of A, or of A∪A[1] per convention), with isomorphisms as arrows; for Gieseker stability it is the open substack of Coh_X of semistable flat families with fixed numerical class or Hilbert polynomial. It is an open substack of the stack of objects, often admits a good moduli space whose points are S-equivalence (polystable) classes, and has a derived enhancement as an open substack of the derived moduli of objects.

Built on: Bridgeland stability condition; Gieseker stability; Moduli stack of coherent sheaves; Perfect complex; Derived stack; Mukai vector; Good moduli space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Moduli stack of semistable objects (derived moduli stacks of σ-semistable objects with Mukai vector v on K3 and abelian surfaces, and Gieseker sheaves)

### Moment polytope of a polarized toric variety

Also: Momentum polytope; Polytope of an ample torus-invariant divisor; Lattice polygon of a polarized toric surface.  
For a projective toric variety X_Σ with an ample torus-invariant Cartier divisor D=Σa_ρD_ρ, P_D={m∈M_R : ⟨m,u_ρ⟩≥−a_ρ for all rays ρ} is a lattice polytope with normal fan Σ, and its lattice points index a basis of torus-eigensections of O(D). Facets correspond to boundary divisors, and on a surface the lattice length of the edge of D_ρ is D·D_ρ. P_D is defined up to translation by M and is the image of the moment map.

Built on: Toric variety; Relatively ample divisor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [AnalyticToricGeometryPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticToricGeometryPartII) (narrower); [AnalyticToricGeometryPartII §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticToricGeometryPartII) (narrower); [ConvexityToric §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ConvexityToric) (narrower).  
Status of the work: planned for AnalyticToricGeometryPartII, after §0.8.  
Needed by 1 paper (not checked):

- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Momentum polytope (polarized projective toric surfaces; edges with lattice lengths L̄·D̄_i)

### Monodromic sheaf

Also: H-monodromic sheaf; Bimonodromic sheaf.  
For a torus H acting on a complex variety or stack X, a sheaf (complex) F on X is H-monodromic if its cohomology sheaves are locally constant along the H-orbits; bimonodromic sheaves on U\G/U are monodromic for both the left and right H-actions. Equivalently, in the sheaf-theoretic setting, F is equivariant for the universal cover of H.

Built on: Infinity-categorical sheaf.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [VStackSheavesAndLisseCategories §VS1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (narrower).  
Status of the work: planned for SheafTheoreticSmithTheory, after §6.1.  
Needed by 1 paper (not checked):

- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Monodromic sheaf (H-bimonodromic sheaves on U\G/U)

### Monodromy of an integral affine structure

Also: affine monodromy; monodromy transformation T_γ; κ_{ωρ}; monodromy of the local system Λ.  
For an integral affine manifold with singularities, the monodromy along a loop γ in B_0 based at x is parallel transport T_γ∈GL(Λ_x) of integral tangent vectors (the monodromy representation of Λ). For an integral tropical manifold, a loop through two vertices of an edge ω and two maximal cells adjacent along a codimension-one cell ρ⊇ω has monodromy m↦m+κ_{ωρ}⟨m,ď_ρ⟩d_ω, defining integers κ_{ωρ}; the vectors m^ρ_{vv′} and n^{σσ′}_ω record the corresponding transvection data.

Built on: Integral affine manifold with singularities; Integral tropical manifold.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ScatteringDiagrams §1.5 Integral-affine bases and exponent data](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ScatteringDiagrams) (narrower).  
Status of the work: planned for ScatteringDiagrams, after §1.5.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Monodromy of an integral affine structure (parallel transport along loops through vertices and maximal cells; κ_{ωρ}, m^ρ_{vv′}, n^{σσ′}_ω)

### Monodromy operator of an l-adic representation

Also: Monodromy operator.  
Let V be a continuous l-adic representation of a local Galois group, l different from the residue characteristic, whose inertia action is quasi-unipotent. Its monodromy operator is the nilpotent map N:V→V(−1) characterized on a sufficiently small open inertia subgroup by ρ(σ)=exp(t_l(σ)N), where t_l:I→Z_l(1) is the tame character defined from compatible l-power roots of a uniformizer. It is independent of the chosen small subgroup; choosing a generator of Z_l(1) turns it into a scalar-normalized nilpotent endomorphism.

Built on: Tate twist.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LefschetzPencilsAndVanishingCycles §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Perfectoid spaces*, Publications mathématiques de l'IHÉS 116 (2012), 245–313](https://arxiv.org/abs/1111.4914): as Monodromy operator (l-adic inertia logarithm N:V→V(−1) for l distinct from residue characteristic)

### Monodromy polytope

Also: Δ(ρ); Δ_ρ(τ); dual monodromy polytope Ď_ω(τ).  
For an integral tropical manifold (B,P) and a codimension-one cell ρ with a fixed vertex v_0, the monodromy polytope Δ(ρ) is the convex hull of the vectors m^ρ_{v_0v}, v a vertex of ρ, in Λ_{ρ,R}; for a cell τ⊆ρ, Δ_ρ(τ) uses only the vertices of τ. Dually, for an edge ω⊆τ and a fixed maximal σ_0, Ď_ω(τ) is the convex hull of the n^{σ_0σ}_ω over maximal σ⊇τ; all are defined up to translation, independently of v_0 and σ_0.

Built on: Monodromy of an integral affine structure; Rational convex polyhedron.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Monodromy polytope (Δ(ρ), Δ_ρ(τ) and dual Ď_ω(τ), up to translation)

### Monoid ring of a fan

Also: C[Σ]; fan ring; face ring of a fan.  
For a fan Σ in M_R and a ring R, R[Σ] is the free R-module on symbols z^p, p∈|Σ|∩M, with z^p·z^q=z^{p+q} if p and q lie in a common cone of Σ and 0 otherwise. Its spectrum is the union of the affine toric varieties Spec R[σ∩M] of the maximal cones σ, glued along toric strata.

Built on: Fan; Toric variety.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Monoid ring of a fan (C[Σ] and Spec_an C[Σ] for fans in M_R, including localized fans)

### Monomial ideal of a log scheme

Also: monomial ideal; log ideal; Kummer monomial ideal.  
On a log scheme (X,M_X) a monomial ideal is an ideal sheaf of O_X locally generated by elements α(m) with m sections of M_X; equivalently it is generated by an ideal of the monoid sheaf M_X (for fs log structures, an ideal of M̄_X). Kummer monomial ideals, on the Kummer étale site, may be generated by positive rational powers of monomials. The zero ideal corresponds to the empty monoid ideal.

Built on: Log structure; Ideal sheaf; Kummer étale morphism.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ToroidalEmbeddings §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalEmbeddings) (narrower); [LefschetzPencilsAndVanishingCycles §0.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles); [ToroidalEmbeddings §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalEmbeddings) (narrower).  
Status of the work: planned for ToroidalEmbeddings, after §5.1.  
Needed by 1 paper (not checked):

- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Monomial ideal (monomial and Kummer monomial ideals)
