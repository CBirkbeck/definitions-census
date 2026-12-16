# Algebraic geometry: definitions 201 to 300 of 1332

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Arc space

Also: Arc scheme; Scheme of formal arcs; L(X); L_∞(X).  
For a scheme X over a field k, the arc space L(X) represents A↦Hom_k(Spec A[[t]],X) on k-algebras; it is the inverse limit of the jet schemes L_m(X) along the affine truncation maps, so it is a scheme, usually not of finite type. A K-point is an arc Spec K[[t]]→X, and its centre γ(0) is the image of the closed point.

Built on: Jet scheme; Truncation morphism of jet schemes.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [JetSchemesAndArcSpaces §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces).  
Status of the work: planned for JetSchemesAndArcSpaces, after §4.4.  
Needed by 2 papers (not checked):

- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Arc space (complex varieties; arcs centred at γ(0))
- [Matthew Satriano, Jeremy Usatine, *Crepant resolutions of log-terminal singularities via Artin stacks*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0021): as Arc scheme (finite-type k-schemes); Arc stack (finite-type Artin stacks over k (jet stacks by Weil restriction))

### Beauville–Bogomolov–Fujiki form

Also: Beauville–Bogomolov form; Beauville form; BBF form; q_X.  
For an irreducible holomorphic symplectic manifold X of dimension 2n, the Beauville–Bogomolov–Fujiki form is the unique primitive integral nondegenerate quadratic form q_X on H^2(X,Z) such that ∫_Xα^{2n}=c_Xq_X(α)^n for all α with a constant c_X>0 (the Fujiki constant) and q_X is positive on Kähler classes (fixing the sign). It has signature (3,b_2−3); Beauville's formula defines a real multiple of it from a holomorphic symplectic form σ normalized by ∫(σσ̄)^n=1.

Built on: Irreducible holomorphic symplectic manifold; Singular cohomology.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 2 papers (not checked):

- [Olivier Debarre, Daniel Huybrechts, Emanuele Macrì, Claire Voisin, *Computing Riemann–Roch polynomials and classifying hyper-Kähler fourfolds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1016): as Beauville–Bogomolov–Fujiki form (primitive integral normalization on irreducible holomorphic symplectic manifolds, fourfolds)
- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Beauville–Bogomolov form (primitive integral complex form; canonical l-adic/lifted form on K3 sheaf moduli in characteristic p)

### Bernstein–Sato polynomial

Also: b-function; Bernstein polynomial; b_f(s).  
For a nonzero holomorphic germ f at x (or a polynomial), b_{f,x}(s) is the monic generator of the ideal of b(s)∈C[s] admitting a functional equation b(s)f^s=P(s)·f^{s+1} with P(s)∈D_{X,x}[s], i.e. of the Bernstein–Sato ideal for r=1. This ideal is nonzero (Bernstein; Björk and Kashiwara in the analytic case), which is needed for the generator to exist.

Built on: Bernstein–Sato ideal; Module of formal powers.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MixedHodgeModulesAndIrregularHodgeTheory §4.2 The rational Kashiwara–Malgrange filtration](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory); [SpringerResolutionAndCharacteristicCycles §9.1 Transfer modules and D-module operations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles).  
Status of the work: planned for SpringerResolutionAndCharacteristicCycles, after §9.1.  
Needed by 2 papers (not checked):

- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Bernstein–Sato polynomial (local b-function at 0 of an arrangement equation)
- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Bernstein–Sato polynomial (local polynomials of reduced hypersurface equations at points of the hypersurface)

### Birational automorphism group

Also: Bir(X); Group of birational transformations; Cremona group.  
For a variety X over a field k, Bir(X) is the group of birational maps X⇢X over k under composition, the inverse being the inverse rational map; Aut(X) is a subgroup. The Cremona group Cr_n(k)=Bir(P^n_k) is the k-automorphism group of the function field k(x_1,…,x_n).

Built on: Birational map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for WeakFactorizationOfBirationalMaps, after §0.1.  
Needed by 2 papers (not checked):

- [Hsueh-Yung Lin, Evgeny Shinder, *Motivic invariants of birational maps*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.6): as Birational automorphism group (general); Cremona group (X=P^n_k (Cremona group))
- [Andriy Regeta, Christian Urech, Immanuel van Santen, *Group theoretical characterizations of rationality*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01348-7): as Group of birational transformations (general, for irreducible X); Cremona group (X=P^n (Cremona group))

### Birational map

Also: Birational equivalence; Birational groupoid.  
For integral varieties X,Y over a field k, a birational map X⇢Y is an equivalence class of k-isomorphisms U→V between dense open subschemes U⊂X, V⊂Y, two being identified when they agree on a common dense open subset; equivalently a dominant rational map with a rational inverse, or a k-isomorphism of function fields k(Y)≅k(X). Birational maps compose by restriction to common dense opens and form the birational groupoid of k-varieties; X and Y are birationally equivalent if a birational map exists.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DynamicalDegreesOfRationalMaps §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (same).  
Needed by 2 papers (not checked):

- [Hsueh-Yung Lin, Evgeny Shinder, *Motivic invariants of birational maps*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.6): as Birational map (germ of an isomorphism of dense opens over k); Birational groupoid (groupoid of k-varieties and birational maps)
- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Birational morphism (birational morphisms of integral complex varieties (dominant, isomorphism of function fields))

### Bivariant Chow group

Also: Operational Chow group; Bivariant class; A^p(X→Y).  
For a morphism f:X→Y, a bivariant class of degree p is a collection of homomorphisms CH_k(Y')→CH_{k−p}(X×_Y Y'), one for each morphism Y'→Y, compatible with proper pushforward, flat pullback and refined Gysin maps for regular embeddings; they form A^p(X→Y). Operational classes are A^p(X)=A^p(X→X), and bivariant classes have products, pushforwards and pullbacks.

Built on: Chow functoriality; Refined Gysin map.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [VirtualFundamentalClass §2.5 Bivariant orientations and comparison](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower).  
Status of the work: defined in VirtualFundamentalClass §2.5.  
Needed by 2 papers (not checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Bivariant Chow class (rational bivariant classes, values of localized Chern characters)
- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Operational Chow ring (operational Chow rings CH^*_op(M) of possibly singular algebraic stacks (log modifications of M̄_{g,n}, Pic_g), Q-coefficients)

### Borel–Moore homology

Also: Locally finite homology; Homology with closed supports; H^BM_*.  
For a locally compact space X (e.g. the analytification of a complex variety), H_i^BM(X;R) is the homology of locally finite singular chains, equivalently H^{−i}(X,ω_X) of the dualizing complex, or H_i(X̄,X̄∖X) for a suitable compactification X̄. It is covariant for proper maps, contravariant for open inclusions, and equals ordinary homology for compact X; for DM stacks one uses rational coefficients via an atlas groupoid.

Built on: Singular cohomology; Dualizing complex.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [AffineMorseLefschetz §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AffineMorseLefschetz) (narrower); [MotivicStructuresInModuliOfCurves §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves) (narrower).  
Status of the work: planned for MotivicStructuresInModuliOfCurves, after §0.6.  
Needed by 2 papers (not checked):

- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Borel–Moore homology (rational BM homology of DM moduli stacks and of the universal expansion)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Borel–Moore homology (complex Artin stacks via quotient-stack approximations, H^BM=H_c^∨ with mixed Hodge structures; normalized by T^{χ/2})

### Bott element

Also: Bott class; β.  
In complex topological K-theory the Bott element β∈K̃^0(S^2)=π_2KU is the class of the reduced tautological line bundle [H]−1 on CP^1≅S^2 (up to a conventional sign), and multiplication by β gives Bott periodicity. In semi-topological K-theory of C the corresponding class lies in π_2K^st(C); inverting it yields Blanc's topological K-theory.

Built on: Spectrum; Topological K-theory of a dg category; Vector bundle; Topological realization of an algebraic stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [TopologicalKTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalKTheory) (narrower).  
Status of the work: planned for GeneralizedCohomology, after §5.4.  
Needed by 2 papers (not checked):

- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Bott element (degree-two class of semi-topological K-theory of C)
- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Bott class (degree-two generator of ku paired to +1 by c₁)

### Canonical singularity

Also: Canonical singularities; Gorenstein canonical singularity; Du Val singularity; ADE singularity; Rational double point.  
A normal variety X has canonical singularities if K_X is Q-Cartier and every exceptional prime divisor E over X has discrepancy a(E,X,0)≥0 (log discrepancy ≥1). It is Gorenstein canonical if moreover K_X is Cartier and X is Cohen–Macaulay. In dimension two the canonical singularities are exactly the Du Val (ADE) rational double points.

Built on: Log discrepancy; Q-Gorenstein scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [JetSchemesAndArcSpaces §Canonical and rational singularities.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces) (narrower).  
Status of the work: planned for JetSchemesAndArcSpaces, after §7.4.  
Needed by 2 papers (not checked):

- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Canonical singularity (general; Gorenstein case; Du Val surface singularities)
- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Canonical singularity (Gorenstein case with K_X Cartier)

### Categorical Hall product

Also: Categorical Hall algebra; Hall product.  
For a moduli stack M of objects (quiver representations, possibly with potential, or commuting matrices) with stack of filtrations M_{d_•}, q:M_{d_•}→∏M_{d_i} (successive quotients) and p:M_{d_•}→M_d (total object), the categorical Hall product is Rp_*Lq^* applied to external products of D^b(M_{d_i}), with p proper and q quasi-smooth; for potentials the analogous functor on matrix factorizations uses the sum of the potentials. Associativity comes from base change.

Built on: Stack of filtered quiver representations; Derived direct and inverse image; Tensor product of dg categories; Matrix factorization.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Donaldson–Thomas theory: Behrend functions and BPS sheaves.  
Needed by 2 papers (not checked):

- [Tudor Pădurariu, Yukinobu Toda, *Categorical and K-theoretic Donaldson–Thomas theory of C3 (part I)*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0048): as Categorical Hall product (quivers with potential, framed and commuting-matrix versions)
- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Categorical Hall product (moduli stacks of semistable objects of a fixed phase on K3/abelian surfaces, v=Σv_i)

### Chevalley morphism

Also: Adjoint quotient of a Lie algebra.  
For a reductive group G with Lie algebra g, the Chevalley morphism is the invariant quotient χ:g→c=Spec O(g)^G. In characteristic zero or a characteristic where Chevalley restriction holds, a maximal torus gives c≅t/W. The scalar action on g induces the weighted action on c, so outer forms and line-bundle twists of the quotient map descend compatibly.

Built on: Reductive group scheme; Invariant ring; Adjoint Lie algebra bundle.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.3 The Chevalley quotient and the characteristic map](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (same); [ReductiveGroups §11C. Algebraic invariant quotient and the discriminant base.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower).  
Status of the work: defined in EndoscopicTransferAndUnitaryTraceComparison §3.3.  
Needed by 2 papers (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Chevalley morphism (Lie-algebra invariant quotient and its outer and line-bundle twists)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Chevalley morphism (reductive G over a characteristic-zero p-adic field, with G_m-grading on c)

### Cohomological field theory

Also: CohFT.  
A cohomological field theory consists of a graded state space H with an even nondegenerate graded-symmetric pairing and classes Ω_{g,n}:H^{⊗n}→H*(M̄_{g,n}) for stable (g,n), equivariant with Koszul signs and satisfying the separating and nonseparating gluing identities by contraction with the inverse pairing. In the flat-unit version an element 1∈H satisfies Ω_{0,3}(1,a,b)=η(a,b) and insertion of 1 is pullback along the forgetting map; versions without a flat unit retain the gluing axioms.

Built on: Gluing morphism of stable curves; Moduli stack of stable curves; Singular cohomology.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [GromovWittenTheory §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory).  
Status of the work: planned for GromovWittenTheory, after §6.1.  
Needed by 2 papers (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Cohomological field theory (generalized unit version of the NMSP theory)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Cohomological field theory (CohFT on an ungraded rational state space without flat unit (negative r-spin Theta classes)); Flat unit (the optional flat-unit axiom: a vector 1 with Ω_{0,3}(u,v,1)=η(u,v) and insertion of 1 equal to forgetful pullback)

### Compactified Jacobian

Also: Altman–Kleiman compactified Jacobian.  
For an integral projective curve C over a field, the degree-d compactified Jacobian J̄^d_C is the projective moduli space of rank-one torsion-free coherent sheaves of degree d on C. For a flat projective family of integral curves C→T it parametrizes T-flat families of such sheaves modulo line bundles from the base, rigidified for instance by a section through the smooth locus. It contains the generalized Jacobian Pic^d_C of line bundles as an open subscheme, which is dense when C has locally planar singularities.

Built on: Torsion-free sheaf; Degree of a line bundle; Flat family of coherent sheaves; Relative Picard functor; Coarse moduli space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PotentialModularityAndCompatibleSystems §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialModularityAndCompatibleSystems) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §3.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Status of the work: planned for JacobianChallengePartII, after §0.3.  
Needed by 2 papers (not checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Compactified Jacobian (integral projective curves and families, d=0 unless specified, rigidified by a section)
- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Compactified universal Jacobian (fine compactified universal Jacobian P^θ_{g,n}→M̄_{g,n} of θ-stable admissible line bundles on quasi-stable models, nondegenerate θ, n≥1, rigidified along x_1)

### Conductor divisor

For a finite normalization ν:X̃→X of a reduced scheme, the conductor is Ann_OX(ν_*O_X̃/O_X), an ideal both on X and on X̃. When its ideal on X̃ is invertible, write it as O_X̃(−D); the resulting effective Cartier divisor D is the conductor divisor.

Built on: Invertible sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EnriquesSurfacesAndIntegralNonexistence §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfacesAndIntegralNonexistence) (narrower); [NeronModelsAndSemistableAbelianVarietiesPartII §1.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (narrower).  
Status of the work: planned for NeronModelsAndSemistableAbelianVarietiesPartII, after §1.16.  
Needed by 2 papers (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Conductor divisor (conductor on the normalization of an Enriques canonical cover)
- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Conductor divisor (codimension-one conductor boundary of the normalization of a demi-normal scheme)

### Cone complex

Also: Rational polyhedral cone complex; Conical polyhedral complex.  
A rational polyhedral cone complex is a topological space Σ with a finite collection of closed subsets, each identified with a rational polyhedral cone together with its lattice of integral linear functions, such that every face of a cone is a cone of the collection, two cones meet in a common face, and Σ is their union glued along these face identifications. Morphisms are continuous maps sending each cone into some cone by integral linear maps; fans in N_R are the embedded examples.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [ConeComplexesAndSubdivisions §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConeComplexesAndSubdivisions) (wider).  
Status of the work: defined in ConeComplexesAndSubdivisions §1.1.  
Needed by 2 papers (not checked):

- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Cone complex (smooth orthant cones meeting in faces, no global embedding)
- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Cone complex (no self-identifications of faces, but distinct cones may meet along a union of faces)

### Cone stack

Also: stacky fan; combinatorial cone stack; generalized cone complex.  
A cone stack is a category fibred in groupoids over the category RPC^f of rational polyhedral cones with face embeddings, satisfying descent and admitting a cover by cones (a geometric stack in this site); combinatorial cone stacks are 2-colimits of diagrams of cones along face embeddings. Generalized cone complexes (Abramovich–Caporaso–Payne) are their coarse spaces, and cone stacks are 2-equivalent to Artin fans.

Built on: Fan; Rational convex polyhedron.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ConeComplexesAndSubdivisions §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConeComplexesAndSubdivisions) (narrower).  
Status of the work: planned for ConeComplexesAndSubdivisions, after §6.1.  
Needed by 2 papers (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Cone stack (cone stacks over RPC^f and combinatorial cone stacks)
- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as Generalized polyhedral cone complex (generalized cone complexes with integral structure (colimits of rational polyhedral cones along face maps, self-gluings allowed), i.e. the coarse-space side)

### Connected Hodge variety

Also: Connected Hodge manifold.  
For a connected Mumford–Tate domain D and an arithmetic subgroup Γ of its adjoint rational acting group preserving D, the connected Hodge variety is the complex analytic quotient Γ\D. With torsion-free Γ it is a complex manifold; the terminology does not assert that the quotient is algebraic.

Built on: Mumford–Tate domain; Arithmetic subgroup.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ShimuraVarieties §1.2 Complex analytic structure of the tower](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Status of the work: planned for ShimuraVarieties, after §1.2.  
Needed by 2 papers (not checked):

- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Connected Hodge variety (torsion-free arithmetic quotient of the generic Mumford–Tate domain)
- [Gregorio Baldi, Bruno Klingler, Emmanuel Ullmo, *On the distribution of the Hodge locus*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01226-0): as Hodge variety (Γ\D for a connected MT domain; special Hodge subvarieties Γ_{G′}\D′ from Hodge subdata)

### Conormal sheaf

Also: Conormal bundle; I/I².  
For an immersion i:X→A with ideal sheaf I (of X in an open of A where it is closed), the conormal sheaf is the O_X-module C_{X/A}=I/I²=i^*I. For a regular immersion (e.g. X and A smooth) it is locally free of rank the codimension and fits into the conormal exact sequence I/I²→i^*Ω_A→Ω_X→0, exact on the left as well in the smooth case.

Built on: Sheaf of Kähler differentials.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [SchemeAndStackFoundations §5.5 Normal cones, deformation to the normal cone and refined Gysin maps](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: defined in SchemeAndStackFoundations §5.5.  
Needed by 2 papers (not checked):

- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Conormal sheaf (smooth closed subvarieties of a smooth variety)
- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Conormal line (conormal line I/I² of a marked section x_out:W→C of a curve family, an invertible sheaf on the base (cotangent line at the marking))

### Constant group scheme

For a group Γ and a base scheme S, the constant group scheme Γ_S is the disjoint union of copies of S indexed by Γ, with group operations induced by those of Γ. A group scheme is constant if it is isomorphic to Γ_S; finiteness of Γ is not required.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ReductiveGroupsPartII §RG2.5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [ModularCurves §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurves) (narrower).  
Status of the work: planned for GroupSchemesOverABase, after §0.1.  
Needed by 2 papers (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Constant group scheme (including Z^10⊕Z/2 over a field)
- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Constant group scheme (finite group over a field; also the pro-constant group scheme lim(Γ_i)_k of a profinite group)

### Coxeter length

Also: Length function.  
For a Coxeter system (W,S), ℓ(w) is the smallest number of simple reflections whose product is w, with ℓ(1)=0. For an extension W⋊Ω preserving S, extend by ℓ(wω)=ℓ(w). In an affine Weyl group this also counts separating affine-root hyperplanes between the base alcove and its translate.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (four readings). Places: [ReductiveGroupsPartII §RG2.4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Status of the work: defined in ReductiveGroupsPartII §RG2.4.1.  
Needed by 2 papers (not checked):

- [Xuhua He, *Cordial elements and dimensions of affine Deligne–Lusztig varieties*, Forum of Mathematics, Pi (2021)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A0F34FDF4105CBC68BD961812700E85E): as Length function (finite and affine Coxeter length, extended by length zero on Omega)
- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Length function and Bruhat order on the extended affine Weyl group (length on the extended affine Weyl group W^a⋊Ω with ℓ(Ω)=0, together with the extended Bruhat order)

### Critical locus

Also: Critical space; Crit(f); Critical scheme.  
For a holomorphic function f on a complex manifold U (or a regular function on a smooth variety), Crit(f) is the closed analytic subspace (subscheme) defined by the ideal generated by the first partial derivatives of f in local coordinates, i.e. the zero locus of the section df of T^*U; it is intrinsic and may be nonreduced. Its underlying set is the set of critical points, and f is locally constant on Crit(f)_red.

Built on: Jacobian ideal; Complex analytic space; Holomorphic differential form.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LogCalabiYauPairs §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs); [AlgebraicTopologyPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopologyPartII).  
Status of the work: planned for ComplexComparisonPartII, after §C-1.1.  
Needed by 2 papers (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Critical locus (complex analytic, nonreduced structure retained)
- [S. Feyzbakhsh, R. P. Thomas, *Rank r DT theory from rank 0*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0050): as Critical locus (holomorphic functions on complex manifolds, with analytic scheme structure)

### Crystalline representation

For a complete discretely valued characteristic-zero field K with perfect residue field k and K_0=W(k)[1/p], a continuous finite-dimensional Q_p-representation V of G_K is crystalline if dim_{K_0}(B_cris⊗V)^{G_K}=dim_Qp V. Its invariant space D_cris(V) carries Frobenius and, after extension to K, the filtration induced from B_dR. A G(Q_p)-valued representation is crystalline when every algebraic representation of G yields a crystalline linear representation.

Built on: Crystalline period ring; De Rham period ring; Filtered isocrystal.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [PadicPeriodRings §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicPeriodRings); [PadicPeriodRings §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicPeriodRings) (same).  
Status of the work: planned for PadicHodgeTheory, after §3.6.  
Needed by 2 papers (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Crystalline representation (Q_p-linear crystalline representations of local Galois groups)
- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Crystalline representation (also reductive-group-valued representations and finite extensions of the completed unramified field)

### Curious hard Lefschetz property

Also: curious hard Lefschetz; curious Lefschetz; Curious Lefschetz property; Curious hard Lefschetz; Curious Poincaré duality; Curious Poincaré symmetry.  
Let X be a complex variety whose mixed Hodge structures on H_c^*(X) have only even weights, and let ω∈W_4H^2(X) (typically of type (2,2)). X satisfies curious hard Lefschetz with middle weight d (usually d=dim_C X) if for all j and m≥0 cup product with ω^m induces isomorphisms Gr^W_{d−2m}H_c^j(X)≅Gr^W_{d+2m}H_c^{j+2m}(X).

Built on: Mixed Hodge structure on algebraic cohomology; Compactly supported cohomology; Cup product in sheaf cohomology; Mixed Hodge structure of Tate type.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TopologicalMirrorSymmetryForHitchinSystems, after §0.1.  
Needed by 2 papers (not checked):

- [Anton Mellit, *Toric stratifications of character varieties*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00158-0): as Curious hard Lefschetz property (character varieties, ω∈W_4H^2(X,C), d=dim_C X, even weights)
- [Pavel Galashin, Thomas Lam, Melissa Sherman-Bennett, *Braid variety cluster structures, II: general type*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01390-5): as Curious Lefschetz property (smooth affine (cluster) varieties of even dimension with respect to the class of the cluster 2-form)

### Cyclic complex

Also: Cyclic homology; Homotopy orbit complex; HC_*; HC.  
For a mixed complex (C,b,B) the cyclic complex is the homotopy orbit complex C_{hS^1}=C⊗^L_{k[B]}k, modelled by (C[u^{−1}],b+uB) with u of homological degree −2; its homology is cyclic homology. In characteristic zero, for the Hochschild complex of an algebra or dg category, it is quasi-isomorphic to Connes' complex of cyclic coinvariants.

Built on: Hochschild chain complex.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RefinedTraceMethods §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (same); [PrismaticCohomologyPartIII §7.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartIII) (narrower); [KTheoryFiniteLocalFields §4.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KTheoryFiniteLocalFields) (narrower).  
Needed by 2 papers (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Cyclic complex (dg categories over C; target of right CY traces)
- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Cyclic homology (derived cyclic homology over Z with spectral completions)

### Cylinder in an arc space

Also: Arc cylinder; Cylinder set.  
A subset C⊂L(X) of the form π_m^{-1}(B) for some m≥0 and a constructible subset B⊂L_m(X). Cylinders are closed under finite unions, finite intersections and complements.

Built on: Arc space; Jet scheme; Truncation morphism of jet schemes.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [JetSchemesAndArcSpaces §7.1 Cylinders in arc spaces of smooth varieties](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces) (narrower).  
Status of the work: planned for JetSchemesAndArcSpaces, after §7.1.  
Needed by 2 papers (not checked):

- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Cylinder in an arc space (general)
- [Matthew Satriano, Jeremy Usatine, *Crepant resolutions of log-terminal singularities via Artin stacks*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0021): as Cylinder in an arc space (schemes and stacks)

### Dedekind scheme

Also: Dedekind ring (non-domain convention).  
A Dedekind scheme in the dimension-at-most-one convention is a noetherian normal scheme of Krull dimension at most one. A Dedekind ring in the corresponding non-domain convention is a ring whose spectrum is such a scheme; it may be a finite product of Dedekind domains and fields.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [SchemeAndStackFoundations §0.8 Flatness over Dedekind bases, spreading out, étale coordinates and quasi-sections](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §0.8.  
Needed by 2 papers (not checked):

- [Kęstutis Česnavičius, *Macaulayfication of Noetherian schemes*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Dedekind scheme (integral noetherian normal schemes of dimension at most one)
- [Kęstutis Česnavičius, *Grothendieck–Serre in the quasi-split unramified case*, Forum of Mathematics, Pi (2022)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Dedekind ring (affine case, including fields and finite products of domains)

### Defect of an isocrystal with group structure

Also: Defect.  
For b∈G(L), its defect is def_G(b)=rank_F G−rank_F J_b, where J_b is its sigma-centralizer and ranks mean dimensions of maximal F-split tori. It depends only on the sigma-conjugacy class of b. Absolute rank is not substituted for split rank in this definition.

Built on: Relative rank of an algebraic group; Sigma-centralizer; Isocrystal with G-structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BunGAndNewtonStrata §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata) (same).  
Needed by 2 papers (not checked):

- [Xuhua He, *Cordial elements and dimensions of affine Deligne–Lusztig varieties*, Forum of Mathematics, Pi (2021)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A0F34FDF4105CBC68BD961812700E85E): as Defect (split-rank defect of a sigma-conjugacy class)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Defect (general)

### Derived equivalence

Also: Derived equivalent varieties; Fourier–Mukai partners; Fourier–Mukai equivalence.  
Smooth projective varieties X and Y over a field k are derived equivalent if there is a k-linear exact equivalence D^b(Coh X)≃D^b(Coh Y) of triangulated categories (for smooth projective varieties these coincide with D_perf). By Orlov's theorem every such equivalence is a Fourier–Mukai transform whose kernel in D^b(X×Y) is unique up to isomorphism.

Built on: Perfect complex; Bounded derived category of coherent sheaves; Fourier–Mukai transform.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MacdonaldParkingFunctions §Checks and boundaries](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MacdonaldParkingFunctions); [McKaySkewGroup §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/McKaySkewGroup).  
Status of the work: planned for SchemeAndStackFoundations, after §2.18.  
Needed by 2 papers (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Derived equivalence of varieties (smooth projective varieties over a field, equivalences of D_perf)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, Ruxuan Zhang, *The \(D\)-equivalence conjecture for hyper-Kähler varieties via hyperholomorphic bundles*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01339-8): as Derived equivalence (ℂ-linear exact equivalences of (twisted) bounded derived categories of hyper-Kähler varieties)

### Derived pullback

Also: Left derived inverse image; Lf^*; Derived inverse image.  
For a morphism f:X→Y of ringed spaces (e.g. schemes), Lf^*:D^-(O_Y)→D^-(O_X), or D(O_Y)→D(O_X) using K-flat resolutions, is the left derived functor of f^*=O_X⊗_{f^{-1}O_Y}f^{-1}(−). It agrees with f^* on flat modules and for flat f, and preserves bounded coherent complexes when f has finite Tor dimension (e.g. any morphism between smooth varieties).

Built on: Bounded derived category of coherent sheaves.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §E1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (wider); [SchemeAndStackFoundations §2.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 2 papers (not checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Derived pullback (projections of products of smooth varieties over a base, coherent complexes)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Derived inverse image (étale restriction and pullback with adic and stack coefficients)

### Descendant invariant of a cohomological field theory

Also: Descendant integral; Descendant intersection number; Descendant correlator; Descendant integral of a cohomological field theory; correlator of a CohFT; intersection number ⟨τ_{d_1}⋯τ_{d_n}⟩_g; Witten–Kontsevich intersection number; descendant correlator.  
For a CohFT Ω on (V,η), stable (g,n), inputs v_{a_i}∈V and k_i≥0, the descendant invariant is ⟨τ_{k_1}(v_{a_1})⋯τ_{k_n}(v_{a_n})⟩_g=∫_{M̄_{g,n}}Ω_{g,n}(v_{a_1},…,v_{a_n})∏ψ_i^{k_i}, which vanishes unless the integrand has a top-degree (complex degree 3g−3+n) component. For the trivial CohFT these are the Witten–Kontsevich intersection numbers and for Gromov–Witten theory the descendant invariants; their exponential generating series with genus parameter is the descendant potential.

Built on: Cohomological field theory; Cotangent line class; Integration over a proper Deligne–Mumford stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GromovWittenTheory §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (narrower).  
Status of the work: planned for GromovWittenTheory, after §8.3.  
Needed by 2 papers (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Descendant integral (Theta classes Θ^r and deformed Θ^{r,ε}, primary labels 1≤a_i≤r−1)
- [Bertrand Eynard, Elba Garcia-Failde, Alessandro Giacchetto, Paolo Gregori, Danilo Lewanski, *Resurgent large genus asymptotics of intersection numbers*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10037): as Psi-class intersection number (trivial CohFT: ∫ψ_1^{d_1}⋯ψ_n^{d_n}, g fixed by Σd_i=3g−3+n); Theta-class intersection number (Norbury's Theta class, g fixed by Σd_i=g−1); r-spin intersection number (Witten's r-spin class, g fixed by r|d|+|a|=(r+1)(2g−2+n))

### Descent of a vector bundle

For f:X→Y and a vector bundle E on X, a descent of E is a vector bundle F on Y with an isomorphism f^*F≅E. Effective descent of a prescribed datum additionally requires that this isomorphism induce its cocycle isomorphism over X×_Y X, and uniqueness means uniqueness compatible with the specified identification.

Built on: Vector bundle.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricSatakeAndFusion §0.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion); [SchemeAndStackFoundations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations); [ProjectiveModelsAndPeriodBoundsOnShimuraVarieties §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/ProjectiveModelsAndPeriodBoundsOnShimuraVarieties).  
Status of the work: planned for SchemeAndStackFoundations, after §1.1.  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Peter Scholze, *Projectivity of the Witt vector affine Grassmannian*, Inventiones Mathematicae (2017)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Descent of a vector bundle (descent along proper maps with uniqueness compatible with pullback)
- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Descent of a line bundle (line bundles along a good moduli space morphism; rational classes up to a divisible power)

### Different of a log pair

Also: Different.  
Let (X,S+B) have S a reduced coefficient-one divisor and K_X+S+B Q-Cartier, and let ν:S^ν→S be the normalization. The different Diff_{S^ν}(B) is the divisor specified by the residue form in divisorial adjunction (K_X+S+B)|_{S^ν}=K_{S^ν}+Diff_{S^ν}(B), using compatible canonical divisors.

Built on: Log pair; Canonical divisor; Rational Cartier divisor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LogCalabiYauPairs, after §2.3.  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Different (divisorial adjunction to the normalization of a coefficient-one divisor)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Different (residue adjunction on normalization of a coefficient-one boundary)

### Dilaton shift

Also: dilaton-shifted coordinates; q(z)=t(z)−z.  
In descendant Gromov–Witten theory the dilaton shift is the affine change of variables q(z)=t(z)−z·1 from descendant variables t(z)=Σ_k t_kz^k to coordinates on ℋ_+, so q_1=t_1−1 and q_k=t_k for k≠1. A potential formal near t=0 becomes a formal function near q=−z·1, and the dilaton equation becomes homogeneity of F^g of degree 2−2g.

Built on: Gromov–Witten potential; Givental symplectic loop space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GromovWittenTheory, after §8.4.  
Needed by 2 papers (not checked):

- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Dilaton shift (q(z)=t(z)−z·1_X on cohomology-valued descendant variables)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Dilaton shift (J_l↦J_l−δ_{l,−r+1} on twisted W-modes (shift of t_{r−1} by 1/(r−1)), via conjugation by exp(−J_{r−1}/((r−1)ℏ)))

### Divisorial log structure

For an open immersion j:U↪X, the divisorial log structure is the submonoid sheaf O_X∩j_*O_U^× of j_*O_U, with its natural map to O_X. Thus its sections are regular functions on X that become invertible on U; when U=X∖D it is called the log structure associated to the boundary D.

Built on: Log structure.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [CrystallineCohomology §CR.5:log-algebra.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower); [AInfCohomology §AI.6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower).  
Status of the work: planned for CrystallineCohomology, after §CR.5:log-algebra.4.  
Needed by 2 papers (not checked):

- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as Divisorial log structure (general)
- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Divisorial log structure (divisorial log structure of a reduced point s₀ on the base curve; trivial log structure on Spec k)

### Dlt modification

For a boundary pair (X,Δ), a nef dlt modification is a projective birational morphism f:Y→X with Y Q-factorial, Δ_Y=f_*^{-1}Δ+Exc(f)_red, (Y,Δ_Y) dlt and K_Y+Δ_Y nef over X. For log canonical input, the usual crepant dlt-modification convention additionally requires K_Y+Δ_Y=f^*(K_X+Δ). These conventions agree under suitable extraction hypotheses but crepancy is not imposed in the general non-log-canonical variant.

Built on: Divisorially log terminal pair; Q-factorial scheme; Strict transform; Nef divisor; Projective morphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MinimalModelProgramDictionary ([pull request #6482](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6482), open).  
Needed by 2 papers (not checked):

- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Dlt modification (nef dlt modification for input pairs not assumed log canonical)
- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Dlt modification (reduced boundary D, Δ = strict transform of D + Ex(μ), no Q-factoriality imposed)

### Du Bois complex

Also: Deligne–Du Bois complex; Filtered de Rham complex of a singular variety; Ω^0_X (underlined).  
For a complex algebraic variety X with a smooth proper hyperresolution ε:X_•→X, the Du Bois complex is the filtered complex Ω̲^•_X=Rε_*(Ω^•_{X_•},σ) in the filtered derived category (differentials of order at most one), independent of the hyperresolution up to canonical isomorphism. Its graded pieces Ω̲^p_X=Gr_F^pΩ̲^•_X[p] lie in D^b_coh(X) and receive natural maps Ω^p_X→Ω̲^p_X; for smooth X they are Ω^p_X, and for proper X they compute the Hodge filtration of Deligne's mixed Hodge structure.

Built on: Hyperresolution; Algebraic de Rham complex; Filtered derived category; Derived direct image.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MixedHodgeModulesAndIrregularHodgeTheory, after §5.1.  
Needed by 2 papers (not checked):

- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Deligne–Du Bois complex (filtered complex and its graded pieces Ω̲^p_X)
- [Linquan Ma, Peter M. McDonald, Rebecca R.G., Karl Schwede, *The Briançon-Skoda theorem for pseudo-rational and Du Bois singularities and uniformity in excellent rings*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10035): as Deligne-Du Bois complex (the zeroth graded piece, as an object of D(X))

### Dynkin type of an algebraic group

Also: Cartan–Killing type; Dynkin type.  
The absolute Dynkin type of a connected semisimple algebraic group is the isomorphism type of the Dynkin diagram of its root system over an algebraic closure. For a reductive group use its derived semisimple group, and distinguish this absolute type from the relative root system over a nonclosed field.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ReductiveGroups §9B.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups); [ClassicalGroups §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ClassicalGroups); [ShimuraData §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData).  
Status of the work: planned for ReductiveGroups, after §7.2.  
Needed by 2 papers (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Dynkin type (absolute complex types A–D and E₆)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Dynkin type (irreducible geometric type of an almost simple group)

### Elliptic curve

Also: Elliptic curve over a scheme.  
An elliptic curve over a field k is a smooth proper geometrically connected curve of genus one with a k-rational point O; with O as identity it is a one-dimensional abelian variety. Over a base S it is a proper smooth morphism with a section whose geometric fibres are connected genus-one curves, equivalently an abelian scheme of relative dimension one.

Built on: Abelian scheme; Arithmetic genus.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularCurves §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurves) (same).  
Needed by 2 papers (not checked):

- [Aitor Iribar López, *Noether-Lefschetz cycles on the moduli space of abelian varieties*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10018): as Elliptic curve (over C and in families; the nodal compactified family is treated separately)
- [Tommaso Maria Botta, Richárd Rimányi, *Bow varieties: Stable envelopes and their 3d mirror symmetry*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0002): as Elliptic curve (complex Tate uniformization E=C^×/q^Z, with powers and symmetric powers)

### Enriques surface

An Enriques surface over an algebraically closed field is a smooth proper connected surface with numerically trivial canonical bundle and second ℓ-adic Betti number 10, for ℓ different from the characteristic. Over an arbitrary field the condition is imposed after algebraic closure, and in characteristic two it includes classical, ordinary, and supersingular types.

Built on: Algebraic surface; Canonical bundle; Numerically trivial line bundle; Smooth morphism; ℓ-adic Betti number.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [WeilConjectures §7.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures) (same); [EnriquesSurfacesAndIntegralNonexistence §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfacesAndIntegralNonexistence) (same); [RealSurfacePeriodIndex §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSurfacePeriodIndex) (narrower); [EnriquesSurfaces §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfaces) (same).  
Needed by 2 papers (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Enriques surface (arbitrary characteristic, especially characteristic two)
- [Olivier Benoist, *The period-index problem for real surfaces*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Enriques surface (real surfaces with characteristic-zero geometric fibers)

### Equivariant sheaf

Also: G-sheaf; G-equivariant sheaf; sheaf with G-action.  
For a group G acting on a topological space, site or scheme X, a G-equivariant sheaf is a sheaf F with isomorphisms φ_g:g^*F→F for all g (for an algebraic group, one isomorphism a^*F≅pr_2^*F on G×X) satisfying φ_e=id and the cocycle condition φ_{gh}=φ_h∘h^*φ_g. For discrete G this is a sheaf with a G-action compatible with the action on X; for a real structure the action on analytic coefficients is semilinear.

Built on: Group scheme action; Equivariant vector bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SchemeAndStackFoundations §2.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [EquivariantIntersectionTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantIntersectionTheory) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §2.23.  
Needed by 2 papers (not checked):

- [Olivier Benoist, *Étale cohomology of algebraic varieties over Stein compacta*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01323-2): as Equivariant sheaf (abelian sheaves on complex spaces with a Gal(C/R)-action)
- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Equivariant sheaf (sheaves on toric varieties equivariant for the stacky-fan group G_β)

### Exceptional divisor

Also: Exceptional prime divisor; f-exceptional divisor.  
For a proper birational morphism f:Y→X of normal varieties, a prime divisor E⊂Y is f-exceptional if f(E) has codimension at least two in X (equivalently, dim f(E)<dim E); the exceptional locus Exc(f) is the closed set where f is not a local isomorphism. A prime divisor over X is exceptional if it is exceptional on some (any) model carrying it.

Built on: Resolution of singularities; Prime divisor over a variety; Codimension.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SchemeKTheoryOperations §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperations) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §4.11.  
Needed by 2 papers (not checked):

- [Ryo Yamagishi, *Moduli of G-constellations and crepant resolutions II: The Craw–Ishii conjecture*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0028): as Exceptional prime divisor (prime divisors of a crepant resolution X→V/G contracted to codimension ≥2)
- [C. Casagrande, *Fano 4-folds with \(b_{2}>12\) are products of surfaces*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01236-6): as Exceptional locus (exceptional locus Exc(f) of a proper birational morphism, with reduced image)

### Exceptional object

In a k-linear triangulated category with finite-dimensional Hom spaces, an object E is exceptional if Hom(E,E)=k (spanned by the identity) and Hom(E,E[m])=0 for all integers m≠0.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [StratifiedAlgebras §S7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/StratifiedAlgebras) (narrower).  
Status of the work: planned for StratifiedAlgebras, after §S7.4.  
Needed by 2 papers (not checked):

- [Johannes Krah, *A phantom on a rational surface*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01234-0): as Exceptional object (C-linear triangulated categories)
- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Exceptional object (k-linear triangulated categories; also ordered exceptional pairs)

### Face of a convex polyhedron

Also: face; facet; vertex; edge; relative interior; Face of a convex polytope; Face; Edge; Vertex; Facet; Lower face.  
A face of a convex polyhedron σ is σ itself or an intersection σ∩H with a supporting hyperplane H (σ lying in one closed half-space of H); faces are polyhedra, facets are faces of codimension one, edges faces of dimension one and vertices faces of dimension zero. The relative interior of σ is its interior in its affine span.

Built on: Rational convex polyhedron.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ScatteringDiagrams §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ScatteringDiagrams) (narrower).  
Status of the work: planned for CombinatorialConvexPolytopes, after §1.1.  
Needed by 2 papers (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Face of a polyhedron (faces, facets, vertices and relative interiors of rational polyhedra)
- [Spencer Backman, Gaku Liu, *A regular unimodular triangulation of the matroid base polytope*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0015): as Edge (edges: faces with one-dimensional affine span, and their directions); Lower face (lower faces of a lifted polytope, with their subfaces)

### Fiber product of fs log schemes

Also: fs fiber product; saturated base change; fs base change.  
The category of fs log schemes has fiber products: X×^{fs}_Z Y is obtained from the log fiber product by integralization and saturation. In charts P→Q, P→Q′ its underlying scheme is the base change of X×_Z Y along Spec Z[(Q⊕_PQ′)^{sat}]→Spec Z[Q⊕_PQ′], so the underlying scheme maps finitely to, but need not equal, the scheme fiber product.

Built on: Chart of a log structure; Fine saturated monoid; Fine saturated log structure.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [CrystallineCohomology §Log fiber products.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (same).  
Status of the work: planned for CrystallineCohomology, after §CR.5:log-algebra.2.  
Needed by 2 papers (not checked):

- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Saturated logarithmic fiber product (fs fiber products of log schemes and log DM stacks)
- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Fine saturated fiber product (fs log schemes and stacks, including strict base change)

### Finite correspondence

Also: Bi-finite correspondence; Finite cohomological correspondence; Elementary correspondence.  
For varieties X and Y over a field, X irreducible (or componentwise), an elementary finite correspondence from X to Y is an integral closed subscheme W⊂X×Y that is finite and surjective over X; a finite correspondence is a formal linear combination of these (Z coefficients in Voevodsky's Cor(X,Y), Q when stipulated), effective if all coefficients are ≥0, and bi-finite if each W is also finite over Y. A class of correspondences (e.g. modulo homological equivalence) is called finite or bi-finite if it has such a representative.

Built on: Algebraic correspondence; Chow group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MotivesAndAlgebraicCycles §4.1 Finite correspondences on smooth schemes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (same); [AlgebraicModuliForArithmeticGeometry §5.3 Finite correspondences](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §4.1.  
Needed by 2 papers (not checked):

- [Junyi Xie, *Numerical spectrums control cohomological spectrums*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0080): as Finite correspondence (effective rational d-cycles on X×X finite over the first factor, bi-finite variant; finiteness of a cohomological correspondence via some representative)
- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Finite correspondence (Voevodsky's finite correspondences between smooth k-schemes, Z or R coefficients, with composition (category Cor_k))

### Finite-type morphism of algebraic stacks

Also: Finite type algebraic stack.  
A morphism of algebraic stacks is of finite type if it is locally of finite type and quasi-compact. Local finite type is tested using smooth presentations of source and target, and an algebraic stack is of finite type over a base when its structure morphism is.

Built on: Morphism locally of finite type; Quasi-compact morphism; Algebraic stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Finite type algebraic stack (stable-surface moduli stacks and algebraic spaces)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Finite type morphism of algebraic spaces (algebraic spaces)

### First Betti number of a graph

Also: genus of a graph; loop order; cyclomatic number; circuit rank; h^1 of a graph.  
For a finite graph with vertex set V, edge set E (loops and multiple edges allowed) and c connected components, its first Betti number is |E|−|V|+c, the rank of the first homology of its geometric realization (the dimension of its cycle space). For a connected graph it is |E|−|V|+1, called its genus or loop order.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FreeGroupsAndLimitGroups §2.2a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups) (same); [LaplacianSpectraAndSpanningTrees §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LaplacianSpectraAndSpanningTrees) (narrower).  
Needed by 2 papers (not checked):

- [Sam Payne, Thomas Willwacher, *Weight 2 compactly supported cohomology of moduli spaces of curves*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0003): as Genus of a graph (finite connected graphs)
- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as First homology of a graph (the integral cycle lattice H_1(Γ,Z)=ker(div:Flow(Γ)→Z^{V(Γ)}) and its rank h^1(Γ)=|E|−|V|+1)

### Fourier–Mukai transform

Also: Integral transform; Fourier–Mukai functor; Φ_K.  
For smooth projective varieties X,Y over a field and a kernel K∈D^b(X×Y), Φ_K:D^b(X)→D^b(Y) is Φ_K(A)=Rp_{Y*}(Lp_X^*A⊗^L K), with p_X,p_Y the projections; more generally X,Y proper (or K perfect, p_Y proper) suffices for D^b_coh to be preserved. Mukai's original transform uses the Poincaré bundle on A×Â of an abelian variety.

Built on: Bounded derived category of coherent sheaves; Derived direct and inverse image; Derived tensor product of modules.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [AnalyticStacks §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStacks) (wider).  
Status of the work: defined in AnalyticStacks §0.7.  
Needed by 2 papers (not checked):

- [Jenia Tevelev, Sebastián Torres, *The BGMN conjecture via stable pairs*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0016): as Fourier–Mukai transform (kernel a vector bundle on Sym^iC×N, X=Sym^iC, Y=N)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Fourier–Mukai transform (relative over a smooth base B, smooth X_i proper over B, flatness ensuring bounded kernels)

### Frobenius weight

Also: Deligne weight; ι-weight; Weight of a Frobenius eigenvalue; Iota-weight.  
Fix a prime power q and an isomorphism ι:Q̄_ℓ≅C. An element λ∈Q̄_ℓ^× has weight r relative to q if |ι(λ)|=q^{r/2}. A Q̄_ℓ-sheaf on a scheme X_0 over F_q is ι-pure of weight r if at every closed point x the eigenvalues of geometric Frobenius on the stalk have weight r relative to q^{deg x}, and mixed if it has a finite filtration with pure subquotients. On a Frobenius module (e.g. a stalk or Ext group) the weight-r part is the sum of the generalized eigenspaces whose eigenvalues have weight r.

Built on: Constructible sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DeligneWeightsAndPurity §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (wider); [DeligneWeightsAndPurity §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (same); [DeligneWeightsAndPurity §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (same); [DeligneWeightsAndPurity §0.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (same); [DeligneWeightsAndPurity §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (same); [DeligneWeightsAndPurity §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (wider).  
Needed by 2 papers (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Frobenius weight (stalks and Ext spaces of complexes on varieties over F_q, with a fixed k≅C)
- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Iota-weight (real weights of stalk Frobenius eigenvalues relative to N(x))

### Galois cover

Also: Finite étale G-cover.  
A finite étale Galois cover with group G is a surjective finite étale map Y→X with a finite group G acting over X and making G×Y→Y×_X Y an isomorphism. It is equivalently a torsor under the constant finite group scheme G; connectedness of Y is an additional condition.

Built on: Torsor; Constant group scheme; Étale morphism.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [CohomologyOfFunctorsOnTestRings §8.7 Galois coverings and finite étale Galois coverings](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/CohomologyOfFunctorsOnTestRings) (narrower); [AdicCoefficientsAndComparisonsPartII §3.2 Galois alterations and tame Galois coverings.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisonsPartII) (wider); [SchemeAndStackFoundations §1.15 Torsors, torsor classes and the multiplicative group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Status of the work: defined in CohomologyOfFunctorsOnTestRings §8.7.  
Needed by 2 papers (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Galois cover (finite étale G-torsors, permitting disconnected pullbacks)
- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as Tame Galois covering (finite separable Galois alteration with tame inertia; ramification allowed)

### Gauss map

Also: tangent-space map.  
For a generically smooth pure d-dimensional variety X embedded in affine n-space, its Gauss map sends a smooth point x to its embedded tangent d-plane, translated to the origin and regarded as a point of Gr(d,n) over κ(x). Equivalently it classifies the rank-d cotangent quotient of the trivial rank-n bundle on the smooth locus.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NashBlowups §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups) (same).  
Needed by 2 papers (not checked):

- [Federico Castillo, Daniel Duarte, Maximiliano Leyton-Álvarez, Alvaro Liendo, *Nash blowup fails to resolve singularities in dimensions four and higher*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.7): as Gauss map (affine varieties over arbitrary base fields with dense smooth locus)
- [Alex Massarenti, Massimiliano Mella, *Bronowski’s conjecture and the identifiability of projective varieties*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2023-0072): as Gauss map (projective version: X⊂P^N, x ↦ embedded projective tangent n-plane in G(n,N))

### Generic fiber of a formal scheme

Also: Raynaud–Berkovich generic fiber; 𝔛_η; specialization map sp.  
For a special formal scheme 𝔛 over O_k, its generic fibre 𝔛_η is the k-analytic space glued from (Spf A)_η, the bounded multiplicative seminorms on A extending the norm of O_k and strictly less than 1 on an ideal of definition. The specialization map sp:𝔛_η→𝔛 sends x to the open prime {f:|f(x)|<1} and is anticontinuous; closed formal subschemes give closed analytic subspaces of the generic fibre.

Built on: Special formal scheme; Berkovich analytic space; Berkovich spectrum; Closed analytic subspace.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicSpacesPartIII §R2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (same); [AdicSpacesPartIII §R2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower); [AdicSpacesPartIII §R2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (same).  
Needed by 2 papers (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Formal generic fiber (special formal O_k-schemes, with the specialization map)
- [Veronika Ertl, Alberto Vezzani, *Berthelot’s conjecture via homotopy theory*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0021): as Generic fiber of a formal scheme (Q_p-generic fibre of formal W(k)-schemes, including non-adic structure maps (e.g. Spf W(k)[[T]] gives the open unit disc))

### Geometric genus

For an integral proper curve over a perfect field, the geometric genus is h¹(O) of its smooth proper normalization, equivalently of its smooth projective function-field model. More generally, for a smooth proper d-dimensional variety the geometric genus p_g is h⁰(ω_X); singular higher-dimensional variants require a chosen resolution convention.

Built on: Dualizing sheaf.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [ComplexKahlerGeometry §7.7 Compact Riemann surfaces and the integral dictionary](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 2 papers (not checked):

- [Olivier Benoist, Olivier Wittenberg, *On the integral Hodge conjecture for real varieties, I*, Inventiones Mathematicae (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Geometric genus (geometrically integral possibly singular proper curves in characteristic zero)
- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as Geometric genus of an integral curve (integral projective curves over an algebraically closed field of any characteristic: genus of the normalisation)

### GIT quotient with respect to a character

Also: King quotient; twisted GIT quotient; X//_χ G; King stability; χ-stable point.  
For a reductive group G acting on an affine variety X=Spec A and a character χ of G, X//_χG=Proj⊕_{n≥0}A^{G,χ^n}, where A^{G,χ^n} are the χ^n-semi-invariants; it is projective over the affine quotient Spec A^G and is a good quotient of the χ-semistable locus. By King's criterion, with G acting on X×A^1 by g·(x,z)=(gx,χ^{−1}(g)z), x is χ-semistable if the orbit closure of (x,z), z≠0, misses X×{0}, and χ-stable if moreover that orbit is closed with finite stabilizer; on the stable locus the quotient is geometric.

Built on: Affine GIT quotient; Group scheme action.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [CountingBundlesAndHallAlgebrasOfCurves §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Status of the work: planned for EquivariantIntersectionTheory, after §1.1.  
Needed by 2 papers (not checked):

- [Tommaso Maria Botta, Richárd Rimányi, *Bow varieties: Stable envelopes and their 3d mirror symmetry*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0002): as GIT quotient (free action on the stable locus, smooth quotient projective over the affine quotient)
- [Gergely Bérczi, Frances Kirwan, *Moment maps and cohomology of non-reductive quotients*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01218-0): as GIT stability (Mumford (semi)stability for an ample linearisation of a reductive group on a projective variety (invariant sections of positive powers), and its non-reductive analogue); GIT quotient (projective non-reductive GIT quotient X//H=Proj⊕H⁰(X,L^k)^H for H=U⋊R with internally graded unipotent radical and well-adapted twisted linearisation)

### Givental R-matrix action

Also: Givental action.  
For a CohFT with pairing η and a formal series R(z)=1+O(z) satisfying R(z)R*(−z)=1, the R-action is the sum over stable graphs with R^{-1}(ψ) on legs and edge tensor [η^{-1}−(R^{-1}(z)⊗R^{-1}(w))η^{-1}]/(z+w). Vertex classes are contracted with these tensors, pushed forward by gluing, and divided by graph automorphism orders; preserving a flat unit uses the translation T(z)=z(1−R^{-1}(z)1).

Built on: Ancestor class; Cohomological field theory; Gluing morphism of stable curves.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GromovWittenTheory, after §7.1.  
Needed by 2 papers (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as R-matrix action (NMSP graph action with generalized translation and descendant calibration)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Givental R-matrix (the symplectic R-matrix R(u)=Id+ΣR_m u^m with R(u)R†(−u)=Id and its edge bivector, the input datum of the action); Givental R-action (general R-action on CohFTs without flat unit, via stable-graph sums weighted by 1/|Aut Γ|)

### Global nilpotent cone

Also: Laumon's global nilpotent cone; Nilpotent cone of the Hitchin fibration.  
For a smooth projective curve C and a reductive group (e.g. GL_r), the global nilpotent cone is the closed substack of the Higgs moduli stack (or subscheme of the moduli space) of Higgs bundles or sheaves with nilpotent Higgs field, i.e. the fibre of the Hitchin map over 0, taken reduced or with its fibre scheme structure according to convention.

Built on: Hitchin fibration; Moduli stack of Higgs bundles; Higgs sheaf.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CountingBundlesAndHallAlgebrasOfCurves §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Status of the work: planned for CountingBundlesAndHallAlgebrasOfCurves, after §7.3.  
Needed by 2 papers (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Global nilpotent cone (semistable GL_r Higgs sheaves; fibre of h∘p over zero)
- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Global nilpotent cone (pointwise-nilpotent Higgs fields, the Ω-twisted mapping stack to N/G)

### Grothendieck ring of varieties

Also: K_0(Var/k); Truncated Grothendieck group; K_0(Var_{≤n}/k).  
K_0(Var/k) is the abelian group generated by isomorphism classes [X] of separated finite-type k-schemes modulo the scissor relations [X]=[Z]+[X∖Z] for closed subschemes Z⊂X (so [X]=[X_red]), with product [X][Y]=[X×_k Y] and unit [Spec k]. For an integer n, the truncated group K_0(Var_{≤n}/k) is defined by the same generators and relations restricted to schemes of dimension at most n (zero for n<0); it is not defined as a subgroup of K_0(Var/k).

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MotivesAndAlgebraicCycles §4.20 The scissor ring and motivic measure](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (same).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §4.20.  
Needed by 2 papers (not checked):

- [Hsueh-Yung Lin, Evgeny Shinder, *Motivic invariants of birational maps*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.6): as Grothendieck ring of varieties (general ring); Truncated Grothendieck group (dimension-truncated additive group)
- [Matthew Satriano, Jeremy Usatine, *Crepant resolutions of log-terminal singularities via Artin stacks*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0021): as Grothendieck ring of varieties (with M̂_k[L^{1/m}] and classes of finite-type stacks with affine geometric stabilizers)

### Group of cycles modulo numerical equivalence

Also: N^i(X); N_i(X); Numerical cycle group; Group of numerical classes.  
For a smooth projective variety X of dimension d over a field, N^i(X) is the group of codimension-i cycles modulo numerical equivalence, i.e. CH^i(X) modulo the left kernel of the intersection pairing CH^i(X)×CH^{d−i}(X)→Z; N_i(X)=N^{d−i}(X) indexes by dimension, and N^i(X)_R=N^i(X)⊗R. The intersection pairing on N^i(X)_R×N^{d−i}(X)_R is nondegenerate, and finite generation of N^i(X) (so finite-dimensionality of N^i(X)_R) is a theorem.

Built on: Numerical equivalence; Chow group; Chow ring.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MotivesAndAlgebraicCycles §0.5 Adequate and numerical relations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower); [SchemeAndStackFoundations §Numerical equivalence.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §0.5.  
Needed by 2 papers (not checked):

- [Junyi Xie, *Numerical spectrums control cohomological spectrums*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0080): as Numerical cycle group (N^i(X) and N^i(X)_R of a smooth projective variety; also dimension-indexed N_i)
- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Numerical Chow group (mod-p numerical Chow group Ch_Num^*(X): CH^*(X)/p modulo the radical of the mod-p degree pairing, with products)

### Groupoid cardinality

The cardinality of a groupoid with finitely many isomorphism classes and finite automorphism groups is the rational number Σ_[x]1/|Aut(x)|. The sum is over isomorphism classes, so it is invariant under equivalence of groupoids.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [WeilConjectures §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures) (same); [TopologicalMirrorSymmetryForHitchinSystems §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower).  
Needed by 2 papers (not checked):

- [Jonas Bergström, Carel Faber, Sam Payne, *Polynomial point counts and odd cohomology vanishing on moduli spaces of stable curves*, Annals of Mathematics 199 (2024), no. 3](https://annals.math.princeton.edu/2024/199-3/p07): as Groupoid cardinality (general)
- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Weighted groupoid cardinality (cyclotomic inertia with weight q^(-w(x)))

### h-topology

On schemes of finite presentation over a base, the h-topology is generated by finitely presented v-covers. On qcqs perfect schemes use perfectly finitely presented v-covers instead, so that perfections of h-covers are permitted.

Built on: v-cover; Perfectly finitely presented morphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §E2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (same); [SchemeKTheoryOperations §4.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperations) (narrower); [ArcTopologyAndDescent §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArcTopologyAndDescent) (narrower); [EtaleDualityAndPerverseSheavesPartII §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheavesPartII) (narrower).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Peter Scholze, *Projectivity of the Witt vector affine Grassmannian*, Inventiones Mathematicae (2017)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as h-topology (perfectly finitely presented v-covers on qcqs perfect schemes)
- [Jakub Witaszek, *Relative semiampleness in mixed characteristic*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0053): as h-topology (Voevodsky's h-topology on finite-type S-schemes, S noetherian: finite families with universally submersive total map)

### Hecke correspondence

For Γ acting on a homogeneous domain D and g in its commensurator, the Hecke correspondence is Γ\D←(Γ∩g⁻¹Γg)\D→Γ\D, with maps [x]↦[x] and [x]↦[gx]. On algebraic arithmetic quotients use the induced algebraic correspondence, and on a specified compactification take its closure; modular-curve versions describe isogenies with compatible level structure.

Built on: Arithmetic quotient.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdelicAlgebraicGroups §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (same); [ShimuraVarieties §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same); [ShimuraVarieties §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same); [ModularCurvesPartII §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurvesPartII) (narrower); [ShimuraCompactifications §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications) (narrower).  
Needed by 2 papers (not checked):

- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Hecke correspondence (double-coset correspondence on arithmetic quotients)
- [Benjamin Bakker, Jacob Tsimerman, *p-torsion monodromy representations of elliptic curves over geometric function fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p02): as Hecke correspondence (cyclic degree-m isogenies on compactified modular curves with projective level p, (m,p)=1)

### Height of a formal group law

Also: Formal group height; Height; Height of a formal group; Formal group of finite height; Connected p-divisible group of height n.  
Let F be a formal group law over a ring R of characteristic p and [p]_F(x) its p-fold formal sum. Over a field, F has height ∞ if [p]_F(x)=0 and otherwise height h, where [p]_F(x)=a x^{p^h}+(higher terms) with a≠0 (the leading degree is a power of p, a theorem). Over an F_p-algebra one says F has height exactly h if the coefficients of [p]_F below degree p^h vanish and the coefficient of x^{p^h} is a unit; for a p-typical law this means v_1=…=v_{h−1}=0 and v_h invertible.

Built on: p-typical formal group law.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeneralAlgebraicKTheoryPartII §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheoryPartII) (narrower).  
Status of the work: planned for BordismFormalGroups, after §1.5.  
Needed by 2 papers (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Height of a formal group law (laws over F_p-algebras such as F_p[v_m^{±1}], height m uniformly)
- [Tobias Barthel, Natàlia Castellana, Drew Heard, Niko Naumann, Luca Pol, *Quillen stratification in equivariant homotopy theory*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01301-0): as Formal group of finite height (one-dimensional, finite height n≥1, over a perfect field of characteristic p)

### Henselization of a valued field

Also: Henselization; henselization of a valued field; K^h; henselian hull.  
For a valued field (K,v) with a chosen extension of v to a separable closure, its henselization K^h is the minimal intermediate henselian valued field, unique up to the unique compatible K-isomorphism. Its valuation ring is the henselization of the valuation ring of K, and K^h/K is separable algebraic and immediate.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocalFieldsRamificationPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalFieldsRamificationPartII) (same).  
Needed by 2 papers (not checked):

- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as Henselization of a valued field (general)
- [Franziska Jahnke, Konstantinos Kartas, *Beyond the Fontaine-Wintenberger theorem*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1056): as Henselization (F_p(t) with the t-adic valuation, inside F_p((t)))

### Hermitian volume form

On an almost Hermitian real 2n-manifold with positive fundamental (1,1)-form ω, its top power ω^n is a positive volume form in the complex orientation. With g(u,v)=ω(u,Jv), ω^n=n!dV_g; for ω=i g_{j k̄}dz^j∧dz̄^k in complex coordinates its density is n!2^n det(g_{j k̄}) against Euclidean volume.

Built on: Real (1,1)-form.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ComplexHessianEquations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower).  
Status of the work: planned for ComplexKahlerGeometry, after §1.3.  
Needed by 2 papers (checked):

- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as Kähler volume and density (Kähler measures and normalized exponential densities)
- [Bin Guo, Duong H. Phong, *On L^infinity estimates for fully non-linear partial differential equations*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.6): as Hermitian volume form (Hermitian and almost-Hermitian volume)

### Hilbert series

Also: Hilbert–Poincaré series; Graded dimension; Bigraded Hilbert series; Multigraded Hilbert series.  
For a vector space V=⊕_dV_d graded by Z^m (or by half-integers) with finite-dimensional pieces and support suitably bounded below, its Hilbert series is the formal series Σ_d dim V_d·x^d in Laurent or power series in x_1,…,x_m. For a graded complex one takes the series of its cohomology, or the alternating sum, by convention.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [KLRAlgebras §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KLRAlgebras) (narrower); [GroebnerGeometry §4.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroebnerGeometry) (narrower).  
Status of the work: planned for GroebnerGeometry, after §4.9.  
Needed by 2 papers (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Bigraded Hilbert series (bigraded spaces V^{k,(p)} with the series Σq^{k/2}t^{p+k/2}dim V^{k,(p)})
- [Brendon Rhoades, Andrew Timothy Wilson, *The Hilbert series of the superspace coinvariant ring*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.14): as Bigraded Hilbert series (finite-dimensional bigraded spaces, q bosonic and z fermionic degree)

### Hodge structure of an abelian variety

For a complex abelian variety A, H¹(A(C),Q) carries the weight-one Hodge decomposition H¹(A(C),C)=H⁰(Aᵃⁿ,Ω¹)⊕overline{H⁰(Aᵃⁿ,Ω¹)}. These are the (1,0) and (0,1) summands; dualizing gives the weight-minus-one homology convention.

Built on: Complex analytification; Holomorphic differential form; Singular cohomology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [AbelianSchemesAndArithmeticModuli §A5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (same).  
Status of the work: defined in AbelianSchemesAndArithmeticModuli §A5.2.  
Needed by 2 papers (checked):

- [David Masser, Umberto Zannier, *Abelian varieties isogenous to no Jacobian*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.7): as Hodge structure of an abelian variety (weight-one cohomology or dual weight-minus-one homology)
- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as Canonical Hodge structure of an abelian variety (canonical Betti realization for Mumford–Tate groups)

### Hodge-generic abelian variety

Also: Hodge-generic point.  
A complex abelian variety is Hodge-generic if its full Mumford–Tate group is the symplectic similitude group of a polarization on H¹. For an abelian variety over a subfield of C this is imposed after the chosen embedding, and relative to a smaller ambient Hodge locus one instead compares with that locus’s generic Mumford–Tate group.

Built on: Hodge structure of an abelian variety; Mumford–Tate group; Polarization of an abelian scheme; Symplectic similitude group.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [ShimuraData §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (same); [MappingClassGroupsAndCanonicalRepresentations §5.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (wider).  
Status of the work: defined in ShimuraData §1.5.  
Needed by 2 papers (not checked):

- [David Masser, Umberto Zannier, *Abelian varieties isogenous to no Jacobian*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.7): as Hodge generic abelian variety (principally polarized g-dimensional abelian varieties with MT=GSp_{2g})
- [Gregorio Baldi, Bruno Klingler, Emmanuel Ullmo, *On the distribution of the Hodge locus*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01226-0): as Hodge-generic point (general polarizable VHS: point (or subvariety) of Y whose MT group equals the generic MT group of Y)

### Homogeneous line bundle on a flag variety

Also: O(λ); L(λ); Line bundle associated to a weight; Induced line bundle; Equivariant line bundle on the flag variety; O(μ); Homogeneous line bundle G×^B C_μ; Pic^G(G/B)≅X^*(H).  
For a split reductive group G with Borel subgroup B⊃T and a character λ of T (extended to B), the homogeneous line bundle L(λ) on G/B is the G-equivariant line bundle G×^B k_λ associated to the one-dimensional B-representation of weight ±λ; every G-equivariant line bundle on G/B is of this form, and H^0(G/B,L(λ)) is the induced module H^0(λ). Sign and Borel conventions must be fixed: in the instance's convention, for G=GL_n, H^0(Fl_n,O(λ))≠0 iff λ_1≥…≥λ_n, and then equals S_λ(k^n).

Built on: Flag variety of a reductive group; Equivariant coherent sheaf; Invertible sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchubertGeometry §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchubertGeometry) (same); [SchubertGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchubertGeometry) (same); [GroupSchemesOverABase §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroupSchemesOverABase) (wider); [LieGroups §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups) (narrower).  
Needed by 2 papers (not checked):

- [Claudiu Raicu, Keller VandeBogert, *Stable sheaf cohomology on flag varieties*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1071): as Homogeneous line bundle on the flag variety (G=GL_n, all weights λ∈Z^n, paper's sign convention)
- [Dougal Davis, Lucas Mason-Brown, *The fundamental parallelepiped conjecture for real reductive groups*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2025-0088): as Equivariant line bundle on the flag variety (complex flag variety, normalized so dominant μ gives semi-ample O(μ))

### Ind-coherent sheaf

Also: IndCoh.  
For a (derived) scheme or stack X locally almost of finite type over a field of characteristic 0, IndCoh(X) is the ind-completion of the bounded coherent category D^b_coh(X), extended to stacks by descent; it is a compactly generated presentable stable category. For quasi-smooth X, IndCoh_N(X) is the full subcategory with singular support in a closed conic N (Arinkin–Gaitsgory).

Built on: Bounded derived category of coherent sheaves; Presentable infinity-category.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LanglandsParameterStacks §4.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks).  
Status of the work: planned for QuasicoherentSheavesOnPrestacks, after §6.4.  
Needed by 2 papers (not checked):

- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Ind-coherent sheaf (on Steinberg-type stacks, with convolution)
- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Ind-coherent sheaf (affine derived schemes of finite type, prestacks by !-descent, IndCoh_N on quasi-smooth stacks)

### Integral affine manifold with singularities

Also: Integral affine structure with singularities; Affine manifold with singularities; Focus-focus singularity.  
A topological manifold B, possibly with boundary, with a closed subset Δ of codimension at least two (discrete in dimension two) and an atlas on B∖Δ whose transition maps lie in GL_n(Z)⋉R^n, or in GL_n(Z)⋉Z^n when integral points (points with integral coordinates) are to be defined. In dimension two, a focus-focus singularity is a point of Δ around which the monodromy is conjugate to [[1,1],[0,1]].

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ScatteringDiagrams §1.5 Integral-affine bases and exponent data](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ScatteringDiagrams) (narrower); [ScatteringDiagrams §6.3 Worked example: the focus-focus slab and its theta basis](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ScatteringDiagrams) (narrower); [LogCalabiYauPairs §6.4 The tropicalisation of a cycle pair](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower).  
Status of the work: planned for ScatteringDiagrams, after §1.5.  
Needed by 2 papers (not checked):

- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Integral affine manifold with singularities (surfaces with boundary, focus-focus singularities, integral points B_Z)
- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Integral affine manifold with singularities (affine structure of an integral tropical manifold, extended over the complement of the amoeba)

### Integration over a proper Deligne–Mumford stack

Also: Degree map; Pushforward to a point.  
For a proper Deligne–Mumford stack X over C carrying a rational fundamental class (e.g. smooth), integration ∫_X:H^*(X;Q)→Q evaluates the top-degree part of a class on [X]; on a quotient chart [U/G] it equals (1/|G|)∫_U, so stabilizers contribute reciprocal orders. Relative and equivariant integration are proper pushforward to the base, resp. to H_T^*(pt).

Built on: Deligne–Mumford stack; Singular cohomology; Fundamental class; Proper morphism of algebraic stacks.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [VirtualFundamentalClassPartII §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (narrower); [Orbifolds §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (narrower); [GromovWittenTheory §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (narrower).  
Status of the work: planned for VirtualFundamentalClassPartII, after §5.4.  
Needed by 2 papers (not checked):

- [Thomas Lam, Nicolas Templier, *The mirror conjecture for minuscule flag varieties*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0007): as Integration on a Deligne–Mumford stack (proper smooth complex DM stacks of genus-zero stable maps, also equivariant)
- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Degree of a zero-cycle on a stack (degree of rational Chow zero-cycles on proper DM stacks over a field k, with stabilizer orders and residue degrees)

### Intersection lattice of an arrangement

Also: Intersection poset; Intersection semilattice; L(A); Lattice of flats; Flat of a hyperplane arrangement; Intersection lattice element; L(𝒜).  
For a hyperplane arrangement A in V, L(A) is the set of nonempty intersections ⋂_{H∈B}H over subsets B⊂A (B=∅ giving V), ordered by reverse inclusion; its elements are called flats or edges. It is a geometric lattice for central arrangements and a geometric meet-semilattice in general, ranked by codimension.

Built on: Hyperplane arrangement.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (four readings). Places: [TuttePolynomialAndArrangements §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TuttePolynomialAndArrangements) (narrower).  
Status of the work: defined in TuttePolynomialAndArrangements §3.1.  
Needed by 2 papers (not checked):

- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Intersection lattice (affine arrangements; only proper edges enter the paper's weight conditions)
- [Spencer Backman, Gaku Liu, *A regular unimodular triangulation of the matroid base polytope*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0015): as Flat of a hyperplane arrangement (central arrangements in ℝ^m, dimension as linear subspace)

### Isotrivial elliptic curve

An elliptic curve over a function field K/k is isotrivial over k if after a finite extension L/K it becomes isomorphic to the base change of an elliptic curve over k. A family over an integral base is isotrivial when its generic fiber is; over algebraically closed constants in characteristic zero this is equivalent to constancy of its j-invariant.

Built on: Abelian scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [EllipticSurfacesAndUniruledness §The j-invariant.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticSurfacesAndUniruledness) (narrower); [ShimuraCompactifications §7.33](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications) (narrower); [ArakelovGeometryAndAbelianHeights §5.0b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (narrower).  
Status of the work: being added to AbelianSchemesAndArithmeticModuli (§A1.6a) in [pull request #6292](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6292) (open).  
Needed by 2 papers (not checked):

- [Benjamin Bakker, Jacob Tsimerman, *p-torsion monodromy representations of elliptic curves over geometric function fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p02): as Isotrivial elliptic curve (elliptic curves over function fields with algebraically closed characteristic-zero constants)
- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Isotrivial family (isotrivial families in general, especially abelian schemes: constant after a finite étale base change)

### Kashiwara–Malgrange filtration

Also: V-filtration.  
Along a smooth divisor t=0, the rational V-filtration of a specializable left D-module with quasi-unipotent monodromy is a discrete exhaustive decreasing filtration by coherent V^0D-submodules, left-continuous in its index α, with tV^α⊂V^{α+1}, ∂_tV^α⊂V^{α−1}, and tV^α=V^{α+1} for α>0. Here V^0D consists of operators preserving all powers of the divisor ideal, and ∂_t t−α must act nilpotently on Gr_V^α=V^α/⋃_{β>α}V^β. For a general function apply this construction after the graph embedding; replacing ∂_t t by t∂_t shifts the indexing by one.

Built on: D-module.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (four readings). Places: [MixedHodgeModulesAndIrregularHodgeTheory §4.2 The rational Kashiwara–Malgrange filtration](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (narrower).  
Status of the work: planned for MixedHodgeModulesAndIrregularHodgeTheory, after §4.2.  
Needed by 2 papers (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Kashiwara–Malgrange filtration (decreasing rational V-filtration for quasi-unipotent left D-modules)
- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as V-filtration (microlocal V-filtration of regular holonomic Ê_X-modules along a smooth Legendrian, via b-functions of an Euler operator)

### King stability

Also: θ-stability; Slope stability for quiver representations; King semistability.  
For a quiver Q and θ∈Q^{Q_0}, a representation M with θ·dim M=0 is θ-semistable if θ·dim N has a fixed sign (≤0 in one convention, ≥0 in King's) for every subrepresentation N, and θ-stable if the inequality is strict for nonzero proper N. Equivalently, for ζ∈Q^{Q_0} and slope μ_ζ(e)=ζ·e/∑_ie_i, M is ζ-semistable if μ_ζ(N)≤μ_ζ(M) for every nonzero subrepresentation N, and stable with strict inequality for proper ones.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [CountingBundlesAndHallAlgebrasOfCurves §7.4 character quotients for products of general linear groups](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Status of the work: planned for QuiverRepresentations, after §3.3.  
Needed by 2 papers (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as King stability (slope form with ζ; equivalently θ(e)≤0 after normalizing θ(d)=0)
- [Ryo Yamagishi, *Moduli of G-constellations and crepant resolutions II: The Craw–Ishii conjecture*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0028): as King stability (G-constellations, θ on the representation ring with θ(C[G])=0)

### Klt type pair

Also: Variety of klt type; Potentially klt pair; Klt type singularity; Potentially klt variety; Klt type singularities.  
A normal variety X is of klt type if there is an effective Q-divisor D such that K_X+D is Q-Cartier and (X,D) is klt. More generally an effective pair (X,Δ), with K_X+Δ not assumed Q-Cartier, is of klt type if there is an effective Q-divisor D, globally or locally on X according to the convention, such that (X,Δ+D) is klt.

Built on: Kawamata log terminal pair; Log pair; Rational Cartier divisor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MultiplierIdealsOfPairsAndPointSeparation, after §9.10a.  
Needed by 2 papers (not checked):

- [Ziquan Zhuang, *Direct summands of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01281-1): as Klt type singularity (global version for affine X; local version for pairs)
- [Lukas Braun, Daniel Greb, Kevin Langlois, Joaquín Moraga, *Reductive quotients of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01280-2): as Variety of klt type (normal quasi-projective varieties)

### Lambda_g pairing

Also: λ_g-pairing on M_g^ct; Lambda pairing on curve moduli.  
For α∈CH^k(M_{g,n}^ct)_Q and β∈CH^{2g−3+n−k}(M_{g,n}^ct)_Q, set ⟨α,β⟩=∫_{M̄_{g,n}} ᾱ·β̄·λ_g for any extensions ᾱ, β̄ to M̄_{g,n}. This is well-defined because λ_g vanishes on the complement of the compact-type locus.

Built on: Moduli stack of stable curves; Stable curve of compact type; Hodge bundle; Chern class; Chow ring; Chow functoriality.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MotivicStructuresInModuliOfCurves, after §0.2.  
Needed by 2 papers (not checked):

- [Aitor Iribar López, *Noether-Lefschetz cycles on the moduli space of abelian varieties*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10018): as Lambda pairing on curve moduli (n=0, degrees k and 2g−3−k; no perfection assumed)
- [Samir Canning, Dragos Oprea, Rahul Pandharipande, *Tautological and non-tautological cycles on the moduli space of Abelian varieties*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01367-4): as Lambda_g-pairing (unpointed M_g^ct, R^k×R^{2g−3−k}→Q on tautological classes)

### Lie algebra of an algebraic group

Also: Lie G; Adjoint representation.  
For an algebraic group G over a field k, Lie(G) is the kernel of G(k[ε]/ε²)→G(k), the tangent space at the identity, with the Lie bracket of left-invariant derivations; Ad:G→GL(Lie G) is the differential of conjugation. One writes g,t,b,u for the Lie algebras of G,T,B,U.

Built on: Tangent space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ReductiveGroups §Layer 2: Lie algebra and the adjoint representation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups).  
Status of the work: planned for GroupSchemesOverABase, after §0.2.  
Needed by 2 papers (not checked):

- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Lie algebra of an algebraic group (complex reductive groups and subgroups)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Lie algebra of an algebraic group (reductive groups over a characteristic-zero field and relative smooth group schemes over a base)

### Linear system

Also: linear series; base-point-free linear system; complete linear system |L|.  
For a line bundle L on a scheme X over a field, a linear system is a finite-dimensional subspace V⊆H^0(X,L); in a family π:X→S it is a finite locally free O_S-module V with a map V→π_*L. It is base-point free if the evaluation map π^*V→L is surjective, and then it defines a morphism X→P(V) to the projective bundle of one-dimensional quotients of V with L the pullback of O(1); the complete linear system is V=H^0(X,L).

Built on: Invertible sheaf; Relatively globally generated line bundle; Projective bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EnriquesSurfaces §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfaces) (narrower); [AlgebraicModuliForArithmeticGeometry §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower); [CanonicalModelsAndGonality §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometry, after §1.4.  
Needed by 2 papers (not checked):

- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Linear system (subspaces of sections and relative versions; base-point-free systems and their morphisms to projective space)
- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as Complete linear system (complete linear system |L| on a projective surface, as the projective space of effective divisors D with O(D)≅L)

### Local shtuka datum

A local shtuka datum consists of a connected reductive group G over a p-adic field, an element b∈G(L) up to σ-conjugacy, and a geometric conjugacy class {μ} of cocharacters. The acceptable variant imposes [b]∈B(G,{μ}). A local Shimura datum is the acceptable minuscule case, while local shtuka data need not be minuscule.

Built on: Isocrystal with G-structure; Acceptable σ-conjugacy class.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeckeStacksAndLocalShtukas §HS2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas); [HeckeStacksAndLocalShtukas §HS2.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas).  
Status of the work: planned for HeckeStacksAndLocalShtukas, after Conventions.  
Needed by 2 papers (not checked):

- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Local shtuka datum (local shtuka data with arbitrary μ; minuscule case is local Shimura data)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Rapoport–Zink datum of Hodge type (unramified local Shimura/Rapoport–Zink datum of Hodge type with integral tensor embedding)

### Local weak equivalence

Also: Nisnevich-local weak equivalence; stalkwise weak equivalence of simplicial presheaves; Local weak equivalence of simplicial presheaves.  
For a site C, a map F→G of (pointed) simplicial presheaves is a local weak equivalence if it induces an isomorphism of the sheafified π_0 and, for every object U and base point in F(U), isomorphisms of the sheafified homotopy groups. When the topos has enough points (as for the Nisnevich site of Sm_k) this is equivalent to being a weak equivalence of simplicial sets on every stalk.

Built on: Nisnevich topology.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchemeKTheoryOperations §6.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperations).  
Status of the work: planned for BousfieldLocalization, after §3.2.  
Needed by 2 papers (not checked):

- [Jean Fasel, *Suslin’s cancellation conjecture in the smooth case*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0076): as Local weak equivalence (Nisnevich site of Sm_k, pointed simplicial presheaves)
- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Nisnevich local weak equivalence (smooth Nisnevich site over a field)

### Localization of a Picard groupoid

Also: Picard groupoid with p inverted.  
For a Picard groupoid P and an integer p>0, P[1/p] is the filtered 2-colimit of P under the p-fold tensor-power functor. It has objects (L,n), n≥0, and morphisms colim_{N≥n,m} Isom(L^{⊗p^{N−n}},M^{⊗p^{N−m}}), with transition maps given by p-fold tensor power and the induced composition and monoidal structure.

Built on: Strictly commutative Picard stack; Limit in an infinity category.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SchemeAndStackFoundations, after §3.4.  
Needed by 2 papers (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Picard groupoid with p inverted (invert multiplication by p in the Picard groupoid of line bundles)
- [Jakub Witaszek, *Relative semiampleness in mixed characteristic*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0053): as Rationalisation of a Picard groupoid (inverting all nonzero integers (A⊗Q), applied objectwise to pseudofunctors)

### Log curve

Also: Logarithmic curve; Log smooth curve; Marked log curve; log curve; log smooth curve.  
A log curve over an fs log scheme W is a log smooth, integral and saturated morphism π:C→W of fs log schemes whose underlying morphism is a proper flat family of (marked) nodal curves with connected fibres. Étale locally the characteristic of C is pulled back from W away from marks and nodes, is M̄_W⊕N at a marked point, and at a node is M̄_W⊕_N N² with the two branch generators summing to the smoothing parameter ρ∈M̄_W; the marks are disjoint sections in the smooth locus.

Built on: Log structure; Log smooth morphism; Fine saturated log structure.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AnabelianGeometryAndNonabelianChabauty §Admissible stable log-cover system](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower).  
Status of the work: planned for CrystallineCohomology, after §CR.5:log-algebra.3.  
Needed by 2 papers (not checked):

- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Log curve (marked nodal curves over fs log bases)
- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Logarithmic curve (vertical log curves over log schemes/stacks; underlying prestable curves with tropical edge lengths)

### Log Fano cone singularity

Also: Log Fano cone; Fano cone singularity; Fano cone; isolated Fano cone singularity; log Fano cone singularity; orbifold cone over a Fano orbifold.  
A log Fano cone singularity (X,Δ;ξ) is a normal affine klt log pair x∈(X,Δ) with an effective action of an algebraic torus T preserving Δ, whose unique closed T-orbit is the fixed point x, together with a Reeb vector ξ in the Reeb cone. Its log discrepancy A_{X,Δ}(wt_ξ) is positive and computed from the T-weight of an equivariant pluricanonical form; the normalization A(ξ)=n is common.

Built on: Log pair; Kawamata log terminal pair; Reeb vector.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 2 papers (not checked):

- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Log Fano cone singularity (general, with the normalization A(ξ)=n available)
- [Chi Li, Zhengyi Zhou, *Kähler compactification of \(\mathbb{C}^{n}\) and Reeb dynamics*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01377-2): as Isolated Fano cone singularity (isolated klt cone singularities with a Kähler cone structure; quasi-regular case an orbifold cone over a Fano orbifold)

### Logarithmic modification

Also: Log modification; Log blowup; Toroidal modification.  
A logarithmic modification is a morphism X′→X of fs log schemes (or stacks) that is proper, log étale and birational (an isomorphism over the locus of trivial log structure); étale locally it is the base change of the toric morphism given by a subdivision of the cones of the tropicalization of X. Log blowups along log ideals are the projective examples.

Built on: Log étale morphism; Cone complex; Proper morphism of algebraic stacks; Tropicalization of a simple normal crossings pair.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ToroidalEmbeddings §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalEmbeddings) (narrower); [LefschetzPencilsAndVanishingCycles §0.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles) (narrower).  
Status of the work: planned for ToroidalEmbeddings, after §4.4.  
Needed by 2 papers (not checked):

- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Logarithmic modification (subdivisions of cone complexes; also open pieces given by subdivisions of smaller support)
- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Logarithmic modification (log modifications of M̄_{g,n} from subdivisions of Σ_{M̄_{g,n}}, e.g. iterated blowups of boundary strata)

### Logarithmic moment of a density

Also: p-th Nash entropy.  
For a measurable g≥0 and p>0, the logarithmic p-moment is the extended nonnegative integral ∫g|log g|^p dμ, with the integrand set to zero at g=0. Adding ∫g dμ gives an equivalent finiteness condition when g already has finite mass (in particular for a probability density), or when μ is finite, but not on an arbitrary measure space without such a hypothesis. If g=exp(qF) for real q, its moment is |q|^p∫exp(qF)|F|^p dμ, with q^p valid when q>0.

Built on: Hermitian volume form.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ComplexHessianEquations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower).  
Status of the work: planned for DifferentialEntropyAndEntropyPower, after §1.1.  
Needed by 2 papers (checked and corrected):

- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as Logarithmic integrability and generalized entropy (normalized Kähler entropy with q=n)
- [Bin Guo, Duong H. Phong, *On L^infinity estimates for fully non-linear partial differential equations*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.6): as Nash entropy (Hermitian Nash entropy with q=n or 2n, including the mass term)

### Lubin–Tate space

Also: Lubin–Tate deformation space; Lubin–Tate tower; M_n.  
Fix a formal O_F-module 𝕏 of height H over the residue field of F̆, the completed maximal unramified extension. The Lubin–Tate space M_n represents the functor on Spf O_{F̆}-schemes S of isomorphism classes of (X,ρ,α): X a formal O_F-module over S, ρ:X_{S̄}→𝕏_{S̄} an O_F-linear quasi-isogeny of height zero over the special fibre, and α a Drinfeld level-π^n structure. It is a regular local formal scheme, M_0≅Spf O_{F̆}[[u_1,…,u_{H−1}]], and M_n→M_0 is finite flat.

Built on: Formal O-module; Isogeny of formal O-modules; Drinfeld level structure; Formal scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §12.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (wider); [EndoscopicTransferAndUnitaryTraceComparison §10.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [LubinTateFormalModulesAndQuasiCanonicalLifts §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (narrower).  
Needed by 2 papers (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Lubin–Tate deformation space (height H=2h, level π^n)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Lubin–Tate tower (one-dimensional formal O_F-modules of height two, framed, with full level)

### Measure from a pluricanonical form

Also: Orbifold measure (quotient log-canonical convention).  
On a smooth n-dimensional analytic manifold over a nonarchimedean local field F, a pluricanonical form ω=f(dx_1∧⋯∧dx_n)^{⊗r} defines the measure |f|^{1/r}dμ_Haar, with μ_Haar(O_F^n)=1; the Jacobian rule makes it coordinate independent. For a normal integral model and Q-Cartier log canonical divisor K+D, use local integral generators of O(r(K+D)) on the smooth generic locus to define its model measure, omitting singular loci of measure zero. For a finite quotient Y→M take D determined by pullback of K_M+D to K_Y and restrict to the designated free generic integral-point locus, extending by zero as required.

Built on: Canonical divisor; Rational Cartier divisor; Nonarchimedean analytic manifold; Dualizing sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [LogicAndDefinabilityInNumberTheory §2.7 Measures attached to gauge forms](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (narrower); [AdelicAlgebraicGroups §2.4 Gauge forms and Tamagawa normalization](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower).  
Status of the work: planned for LogicAndDefinabilityInNumberTheory, after §2.7.  
Needed by 2 papers (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Orbifold measure (orbifold measure from the quotient log-canonical Q-line bundle on integral points)
- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Measure from a pluricanonical form (pluricanonical densities on nonarchimedean analytic charts)

### Microsupport of a sheaf

Also: Kashiwara–Schapira singular support; Micro-support; Singular support of a sheaf on a manifold.  
For a complex F of sheaves of k-modules on a smooth manifold X, SS(F)⊂T^*X is the closed conic set whose complement consists of covectors p having a neighbourhood U such that for every (x,ξ)∈U and every C^1 function φ with φ(x)=0, dφ(x)=ξ, one has (RΓ_{\{φ≥0\}}F)_x=0 (sections do not propagate in such codirections). For a closed conic Λ, Sh_Λ(X) is the full subcategory of sheaves with SS(F)⊂Λ; on smooth stacks it is defined by smooth descent, and SS(F) lies in the zero section iff F has locally constant cohomology.

Built on: Cotangent bundle; Conical subset.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for Hyperfunctions, after §3a.3.  
Needed by 2 papers (not checked):

- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Singular support of a sheaf (sheaves on smooth complex manifolds and stacks, no constructibility)
- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Microsupport (complexes on real manifolds; complex cotangent directions identified with real ones)

### Minimal log discrepancy

Also: mld; minimal discrepancy; md(o,C).  
For a pair (X,Δ) with K_X+Δ R-Cartier and a point or closed subset Z⊂X, mld(Z;X,Δ) is the infimum of the log discrepancies A(E,X,Δ) over prime divisors E over X whose centre lies in Z (or equals Z, depending on convention); for a closed point o of a normal variety of dimension ≥2 all such E are exceptional. The minimal (non-log) discrepancy is md(o;X)=mld(o;X,0)−1, the infimum of ordinary discrepancies a(E)=A(E)−1, and X is klt near o exactly when mld(o;X)>0.

Built on: Log discrepancy; Kawamata log terminal pair; Resolution of singularities.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [JetSchemesAndArcSpaces §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces).  
Status of the work: defined in JetSchemesAndArcSpaces §7.4.  
Needed by 2 papers (not checked):

- [Chi Li, Zhengyi Zhou, *Kähler compactification of \(\mathbb{C}^{n}\) and Reeb dynamics*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01377-2): as Minimal discrepancy (zero boundary, isolated Q-Gorenstein singularity: md(o,C)=min of the discrepancies a(E_i,C) over exceptional divisors of a log resolution centred at o)
- [Yusuke Nakamura, Kohsuke Shibata, *A counterexample to the PIA conjecture for minimal log discrepancies*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0057): as Minimal log discrepancy (pairs (X,a) with ℝ-ideals on Q-Gorenstein varieties, mld_W and mld_x)

### Minimal model program

Also: MMP.  
A minimal model program for a log pair (X,Δ) over S is a sequence of birational steps consisting of divisorial contractions or flips of (K_X+Δ)-negative extremal rays, transporting the boundary by strict transform. A terminating program ends with a model on which K+Δ is nef over S or with a Mori fiber space.

Built on: Log pair; Cone of curves; Flip; Nef divisor; Mori fiber space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII).  
Status of the work: in the new roadmap MinimalModelProgramDictionary ([pull request #6482](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6482), open).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Minimal model program (relative log MMP with divisorial contractions and flips)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Minimal model program (relative divisorial contractions and flips)

### Mirror map

Near a large-complex-structure point, a mirror map is the formal or analytic change from a parameter q to a flat coordinate Q=exp(Π₁/Π₀), with a normalized holomorphic period Π₀ and logarithmic period Π₁. In one parameter, writing Π₁=Π₀ log q+I₁ and Π₀=I₀ with I₀(0)=1 and I₁(0)=0 gives Q=q exp(I₁/I₀) and an invertible formal coordinate change.

Built on: Quintic I-function.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PeriodsAndSpecialValues §PS.8.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PeriodsAndSpecialValues) (narrower).  
Status of the work: planned for PeriodsAndSpecialValues, after §PS.8.9.  
Needed by 2 papers (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Mirror map (one-parameter quintic mirror map)
- [Huai-Liang Chang, Shuai Guo, Jun Li, *BCOV Feynman rule of the quintic threefold*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0038): as Mirror map (one-parameter quintic mirror map Q=q·exp J_1(q))

### Mixed Hodge module

A graded-polarizable rational mixed Hodge module on a complex algebraic variety consists locally on smooth ambient embeddings of a regular holonomic D-module with good Hodge filtration F, a rational perverse sheaf identified with its de Rham realization, and a finite weight filtration W whose graded objects are polarizable pure Hodge modules. It satisfies Saito’s local admissibility conditions: on a dense smooth locus it is an admissible variation, and along local functions the F,W,V filtrations are compatible, nearby cycles admit the relative monodromy filtration, and nearby and vanishing cycles satisfy the same conditions inductively on support dimension. Pure pieces have strict-support decompositions into intermediate extensions of polarizable pure variations, with a weight-w variation on a smooth d-dimensional support giving Hodge-module weight w+d.

Built on: Regular holonomic D-module; Good filtration; Perverse sheaf; Polarized variation of Hodge structure; Kashiwara–Malgrange filtration; Relative monodromy filtration; Intermediate extension; Nearby cycle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MixedHodgeModulesAndIrregularHodgeTheory §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (same).  
Needed by 2 papers (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Mixed Hodge module (graded-polarizable rational algebraic mixed Hodge modules)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Mixed Hodge module (algebraic graded-polarizable rational mixed Hodge modules); Pure Hodge module (pure polarizable Hodge modules of weight w (weight filtration in one degree), strict-support decomposition)

### Mixed Hodge structure of Tate type

Also: Hodge–Tate structure; Mixed Tate Hodge structure; Hodge–Tate type.  
A rational mixed Hodge structure H is of Tate type (Hodge–Tate) if its Deligne splitting H_C=⊕I^{p,q} has I^{p,q}=0 for p≠q. Equivalently Gr^W_{odd}H=0 and each Gr^W_{2p}H is a direct sum of copies of Q(−p), i.e. h^{p,q}=0 for p≠q. A variety is of Hodge–Tate type if its cohomology (or compactly supported cohomology) is.

Built on: Mixed Hodge structure on algebraic cohomology; Hodge number; Tate twist.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ZagierConjecturePolylogarithms §3.6 Framed mixed Hodge–Tate structures](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZagierConjecturePolylogarithms) (wider).  
Status of the work: planned for ZagierConjecturePolylogarithms, after §3.6.  
Needed by 2 papers (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Hodge–Tate structure (cohomology of open positroid and Richardson varieties)
- [Anton Mellit, *Toric stratifications of character varieties*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00158-0): as Hodge–Tate structure (compactly supported cohomology of complex varieties (Tate varieties)); Split Tate structure (split variant: Tate type with F^i=F̄^i for all i)

### Mixed-characteristic local ring

Also: Mixed characteristic.  
A local ring (R,m) has mixed characteristic (0,p) if char(R)=0 and char(R/m)=p>0. For a local domain this is equivalently characteristic zero of its fraction field and positive characteristic p of its residue field.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [DirectSummandsAndBigCohenMacaulay §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DirectSummandsAndBigCohenMacaulay).  
Status of the work: planned for DirectSummandsAndBigCohenMacaulay, after Conventions.  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Mixed characteristic (local domains of characteristic zero and residue characteristic p)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Mixed characteristic (connected schemes with nonempty characteristic-zero and positive-characteristic fibers)

### Moduli space of r-spin curves

Also: moduli of spin curves; moduli of r-th roots; M̄^{1/r}_{g,n}; M̄^{spin}_{g,n}; spin structure on a curve.  
For r≥2 and integer weights, the moduli of r-spin curves is the proper Deligne–Mumford stack of tuples (C,p_1,…,p_n,L,φ) with C a balanced twisted stable curve (cyclic stabilizers at nodes and markings), L a line bundle on C and φ:L^{⊗r}≅ω_C(Σ p_i)⊗O(−Σ m_i p_i) an isomorphism to a twisted log-canonical bundle; the forgetful map π to M̄_{g,n} is finite. Spin curves are r=2.

Built on: Twisted curve; Moduli stack of stable curves; Dualizing sheaf; Deligne–Mumford stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ExoticMonoidalStructuresAndAbstractAutomorphicity §11.1 Unramified spin structure](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExoticMonoidalStructuresAndAbstractAutomorphicity) (narrower); [FunctionFieldArithmetic §0.4 Rational theta characteristics](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionFieldArithmetic) (narrower).  
Status of the work: planned for StableReductionPartII, after §3.14.  
Needed by 2 papers (not checked):

- [Bertrand Eynard, Elba Garcia-Failde, Alessandro Giacchetto, Paolo Gregori, Danilo Lewanski, *Resurgent large genus asymptotics of intersection numbers*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10037): as Moduli space of spin curves (Norbury's spin curves L^2=ω_C(Σp_i) and r-spin curves L^r=ω_C(−Σa_ip_i), a_i∈{1,…,r−1})
- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Theta characteristic (a single theta characteristic (spin structure) L with L^{⊗2}≅Ω¹_X on a smooth projective curve: r=2, no markings)

### Moduli space of semistable sheaves

Also: Simpson moduli space; Gieseker–Maruyama moduli space.  
For a projective scheme X over a field with ample O(1) and a polynomial P, the moduli space M_X(P) is the projective scheme that corepresents the functor of flat families of Gieseker semistable sheaves with Hilbert polynomial P, its points being S-equivalence classes. The stable locus M^s is open and is a coarse moduli space for stable sheaves, fine (universal family unique up to a line bundle from M^s) under coprimality conditions; for one-dimensional sheaves on a surface one fixes the support class β and χ.

Built on: Gieseker stability; Flat family of coherent sheaves; Coarse moduli space; Hilbert polynomial.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SchemeAndStackFoundations §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometry, after §7.3.  
Needed by 2 papers (not checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Moduli space of stable sheaves (M_{r,χ}: pure one-dimensional O(1)-stable sheaves on P^2 with support class rH and Euler characteristic χ, gcd(r,χ)=1)
- [Arkadij Bojko, Woonam Lim, Miguel Moreira, *Virasoro constraints for moduli of sheaves and vertex algebras*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01245-5): as Moduli space of semistable sheaves (bundles of rank r and degree d on curves, torsion-free sheaves (r,c_1,c_2) on polarized surfaces for slope or Gieseker stability, one-dimensional sheaves (β,n); universal sheaf)

### Moduli stack of coherent sheaves

Also: Stack of coherent sheaves; Coh_X.  
For a projective scheme X over a field k, the moduli stack Coh_X assigns to a k-scheme S the groupoid of S-flat finitely presented coherent sheaves on X×S and their isomorphisms, with pullback as base change. It is an algebraic stack locally of finite type with affine stabilizers, and for a numerical class α the substack of Gieseker-semistable sheaves of class α is open and of finite type.

Built on: Algebraic stack; Flat family of coherent sheaves; Gieseker stability.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexComparisonPartII §C3.2c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (wider); [AlgebraicModuliForArithmeticGeometry §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (wider).  
Needed by 2 papers (not checked):

- [S. Feyzbakhsh, R. P. Thomas, *Rank r DT theory from rank 0*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0050): as Moduli stack of coherent sheaves (over C on a Calabi–Yau threefold, with the Gieseker-semistable substack of class α)
- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Moduli stack of coherent sheaves (sheaves of numerical class v on a smooth projective surface; stable locus M(v))

### Moduli stack of line bundles

Also: Picard stack of a scheme; derived Picard stack; stack of line bundles; Pic_X.  
For a proper flat X→S, the Picard stack sends T to the groupoid of line bundles on X×_S T; it is an algebraic stack and, when f_*O_X=O_S universally, a G_m-gerbe over the Picard algebraic space. Its derived enhancement is the derived mapping stack to BG_m, with tangent complex RΓ(X,O_X)[1] at any point; components are indexed by the class in NS. For a K3 surface over C each component is Spec C[ε]/G_m with deg ε=−1, with classical truncation BG_m.

Built on: Relative Picard functor; Invertible sheaf; Derived stack; Classifying stack; Néron–Severi group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AlgebraicModuliForArithmeticGeometry §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower); [SchemeAndStackFoundations §3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometry, after §7.3.  
Needed by 2 papers (not checked):

- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Derived Picard stack (derived Picard stack of a complex K3 surface, component of first Chern class β)
- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Universal Picard stack (universal Picard stack Pic_g of pairs (prestable genus-g curve, degree-0 line bundle) over the stack of prestable curves, with classifying maps φ_L)

### Monomial valuation

Also: Weight valuation; Toric valuation.  
Given coordinates x_1,…,x_n of affine space (or a regular system of parameters) and nonnegative real weights a_j, the monomial valuation is ν(Σc_αx^α)=min{Σ_j a_jα_j : c_α≠0} on polynomials (or power series), extended to the fraction field by ν(f/q)=ν(f)−ν(q). It is a valuation, Z-valued for integral weights, and depends only on the induced weight filtration.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [LocalUniformization §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalUniformization) (same); [LocalUniformization §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalUniformization); [LocalUniformization §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalUniformization) (narrower).  
Status of the work: planned for NormalizedLinksAndModelFunctions, after §5.4.  
Needed by 2 papers (not checked):

- [Ryo Yamagishi, *Moduli of G-constellations and crepant resolutions II: The Craw–Ishii conjecture*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0028): as Monomial valuation (eigen-coordinates of g∈G with weights a_j from r=ord(g); restricted to C(V)^G)
- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Quasi-monomial valuation (quasi-monomial valuations on log smooth (and abelian-toroidal) models and the cones QM(Y,E))
