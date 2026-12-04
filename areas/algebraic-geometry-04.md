# Algebraic geometry: definitions 301 to 400 of 536

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Infinity-categorical sheaf

Also: ∞-categorical sheaf; Sheaf with values in an infinity category.  
For a Grothendieck site and an infinity category C with the required limits, a C-valued sheaf is a presheaf satisfying descent: its value on each object is the limit of its values on the Čech nerve of every covering family. On scheme sites expressed by single covering morphisms, also require finite disjoint unions to be carried to finite products; hyperdescent is a separate stronger requirement.

Built on: Limit in an infinity category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArcTopologyAndDescent §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArcTopologyAndDescent) (narrower); [EnhancedDerivedSheaves §E2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower); [SolidAnalyticRings §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SolidAnalyticRings) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as ∞-categorical sheaf (Čech descent for infinity-category-valued presheaves on qcqs schemes)

### Integral local Shimura variety

Also: Integral local shtuka space.  
For a parahoric model Gcal and a local datum (G,b,{μ}), the integral local shtuka v-sheaf over Spd O_breveE classifies a Gcal-torsor on the relative Witt-vector space with a leg given by an untilt, a Frobenius isomorphism away from that leg bounded by μ, and a quasi-isogeny to the b-framing shtuka. Isomorphisms preserve both Frobenius and framing, and the definition uses v-descent over test perfectoid spaces. The name integral local Shimura variety is standard in the minuscule case; arbitrary bounds give integral local shtuka spaces, and formal-scheme representability is an additional assertion.

Built on: Local shtuka datum; Parahoric group scheme; Diamondification; Torsor; Moduli space of local p-adic shtukas.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ShimuraVarietiesPartII §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarietiesPartII); [ShimuraVarietiesPartII §From TauCetiRoadmap.HeckeStacksAndLocalShtukas](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarietiesPartII); [HeckeStacksAndLocalShtukas §HS2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas).  
Needed by 1 paper (not checked):

- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Integral local Shimura variety (integral parahoric one-leg local shtuka v-sheaves, not necessarily minuscule)

### Integral point of a linear algebraic group

For a linear algebraic group G over a number field K, choose a faithful K-representation on V and a full O_K-lattice L⊂V. Its integral subgroup consists of g∈G(K) satisfying gL=L; different such choices give commensurable subgroups, though not literally the same subset.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdelicAlgebraicGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (wider); [AdelicAlgebraicGroups §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (wider).  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Integral points of a linear algebraic group (Q- and number-field groups used in arithmeticity and period quotients)

### Interior cohomology

Also: Middle cohomology; Inner cohomology.  
For a cohomology theory with a natural proper-support map H_c^i(X,E)→H^i(X,E), its interior cohomology is the image of this map in the coefficient abelian category. It inherits any functorial Hodge, Galois or other realization structure; identification with cohomology of an intermediate extension requires additional hypotheses and is not the definition.

Built on: Derived global sections.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [KloostermanMomentsAndPotentialAutomorphy §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy) (narrower); [KloostermanMomentsAndPotentialAutomorphy §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy) (narrower); [ArithmeticLocallySymmetricSpaces §ALS.5b.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower); [HilbertModularVarietiesAndShimuraCurves §R18.4.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (narrower).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Middle cohomology (de Rham, etale and Hodge realizations for a curve)

### Intermediate extension

Also: Middle extension.  
For an open immersion j:U→X and a perverse sheaf P, its intermediate extension j_!*P is the image of ^pH^0(j_!P)→^pH^0(Rj_*P) in the perverse heart. It is the extension with no nonzero subobject or quotient supported on X\U. The analogous functor for regular holonomic D-modules or mixed Hodge modules is defined in its corresponding abelian heart and agrees under realization.

Built on: Perverse sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EtaleDualityAndPerverseSheaves §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (wider); [EtaleDualityAndPerverseSheaves §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (same); [MixedHodgeModulesAndIrregularHodgeTheory §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (same); [SpringerResolutionAndCharacteristicCycles §9.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (same); [MixedHodgeModulesAndIrregularHodgeTheory §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (narrower).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Intermediate extension (perverse and mixed-Hodge-module intermediate extensions)

### Intrinsic normal cone

For a Deligne–Mumford stack X, the intrinsic normal cone is the cone stack locally given by [C_{U/M}/T_M|_U] for an étale chart U embedded in a smooth scheme M. These descriptions glue independently of the embeddings inside the intrinsic normal sheaf h¹/h⁰(L_X∨).

Built on: Cotangent complex; Deligne–Mumford stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VirtualFundamentalClass §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (same); [VirtualFundamentalClass §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (same).  
Needed by 1 paper (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Intrinsic normal cone (cone for the NMSP virtual class)

### Inverse limit of topoi

For an inverse diagram of Grothendieck topoi and geometric morphisms, its inverse limit is the 2-categorical, or pseudolimit, topos equipped with a compatible cone of geometric morphisms. Its universal property identifies geometric morphisms from any test topos with compatible cones to the diagram, including the coherence isomorphisms. In a presentation by sites this may be constructed by a suitable limit site; it is not the inverse limit of spaces or of their point sets.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P7.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower); [DiamondsAndVStacks §D0.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower); [AnalyticToricGeometryPartII §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticToricGeometryPartII) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Perfectoid spaces*, Publications mathématiques de l'IHÉS 116 (2012), 245–313](https://arxiv.org/abs/1111.4914): as Inverse limit of étale topoi (2-limit of etale topoi along coordinate p-power maps)

### Invertible sheaf

Also: Line bundle.  
An invertible sheaf on a ringed space, scheme, or algebraic stack is an O-module locally free of rank one. On a stack the descent data include the stabilizer action on each fiber, which is not discarded by passing to a coarse space.

Built on: Vector bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AlgebraicModuliForArithmeticGeometry §7.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower); [EquivariantIntersectionTheory §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantIntersectionTheory) (narrower).  
Needed by 1 paper (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Invertible sheaf (line bundles on possibly twisted curves)

### Isogeny of modules

Also: Witt vector isogeny.  
For a ring A with distinguished element p, a p-isogeny of A-modules is an A-linear map that becomes an isomorphism after inverting p. For finite projective modules over a p-torsion-free ring this is injective with cokernel killed by a power of p, and the sheaf version is imposed locally.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [CrystallineCohomologyPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomologyPartII) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Peter Scholze, *Projectivity of the Witt vector affine Grassmannian*, Inventiones Mathematicae (2017)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Witt vector isogeny (finite projective W(R)-modules and W(O_X)-module inclusions)

### Isolated characteristic point

For a closed conical C⊂T*X and a morphism f:X→Y between smooth schemes, a point x is C-characteristic if f is not C-transversal at x. It is an isolated C-characteristic point if f is C-transversal on a punctured neighborhood of x; étale localization of X is allowed when forming test maps.

Built on: Cotangent transversality; Conical subset.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Isolated characteristic point (C=SS(F) and test maps to smooth curves)

### Isotrivial elliptic curve

An elliptic curve over a function field K/k is isotrivial over k if after a finite extension L/K it becomes isomorphic to the base change of an elliptic curve over k. A family over an integral base is isotrivial when its generic fiber is; over algebraically closed constants in characteristic zero this is equivalent to constancy of its j-invariant.

Built on: Abelian scheme.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ShimuraCompactifications §7.33](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications) (narrower).  
Needed by 1 paper (not checked):

- [Benjamin Bakker, Jacob Tsimerman, *p-torsion monodromy representations of elliptic curves over geometric function fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p02): as Isotrivial elliptic curve (elliptic curves over function fields with algebraically closed characteristic-zero constants)

### Isotropic algebraic group

A connected reductive group over F is F-isotropic if it contains a positive-dimensional F-split torus, and anisotropic if it contains none. For a semisimple group, requiring each F-simple factor to be isotropic is stronger than isotropy of the whole group. When a convention discards the center, isotropy is instead tested on the derived or adjoint group and must be specified.

Built on: Reductive group scheme; Algebraic torus.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [AdelicAlgebraicGroups §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups); [ReductiveGroupsPartII §RG2.1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII); [ArithmeticLocallySymmetricSpaces §ALS.2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces).  
Needed by 1 paper (not checked):

- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Isotropic group (every F-simple factor of an adjoint group required isotropic)

### Jacobian elliptic fibration

Also: Elliptic fibration with section.  
A Jacobian elliptic fibration is an elliptic genus-one fibration together with a chosen section. The section gives the smooth generic fiber its origin and hence its elliptic-curve group structure; the term can also refer to the fibration obtained from the Jacobian of a genus-one generic fiber.

Built on: Genus-one fibration.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NeronModelsAndSemistableAbelianVarietiesPartII §4.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (same); [NeronModelsAndSemistableAbelianVarietiesPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Jacobian fibration (elliptic surface with section, up to allowed base and coordinate changes)

### Kashiwara–Malgrange filtration

Also: V-filtration.  
Along a smooth divisor t=0, the rational V-filtration of a specializable left D-module with quasi-unipotent monodromy is a discrete exhaustive decreasing filtration by coherent V^0D-submodules, left-continuous in its index α, with tV^α⊂V^{α+1}, ∂_tV^α⊂V^{α−1}, and tV^α=V^{α+1} for α>0. Here V^0D consists of operators preserving all powers of the divisor ideal, and ∂_t t−α must act nilpotently on Gr_V^α=V^α/⋃_{β>α}V^β. For a general function apply this construction after the graph embedding; replacing ∂_t t by t∂_t shifts the indexing by one.

Built on: D-module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MixedHodgeModulesAndIrregularHodgeTheory §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (narrower).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Kashiwara–Malgrange filtration (decreasing rational V-filtration for quasi-unipotent left D-modules)

### Kloosterman connection

In characteristic zero put f(x_1,…,x_n)=x_1+⋯+x_n and π(x_1,…,x_n)=x_1⋯x_n on G_m^n. With left D-module direct image, define Kl_n=H^0π_+(O,d+df); this is the rank-n connection on G_m whose cyclic equation is (z∂_z)^n−z=0. The exponential direct-image construction specifies its geometric realization as well as the differential equation.

Built on: Exponential connection; Direct image of a D-module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [KloostermanMomentsAndPotentialAutomorphy §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy) (same).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Kloosterman connection (rank-two exponential Gauss–Manin connection on G_m)

### Kloosterman sheaf

Over a finite field k, with nontrivial additive character ψ and l≠char(k), put f=Σx_i and π=∏x_i on G_m^n. The rank-n Kloosterman sheaf is Kl_n=R^{n−1}π_!f^*L_ψ, equivalently Rπ_!f^*L_ψ[n−1] concentrated in degree zero. Its geometric Frobenius trace at a is (−1)^{n−1}Kl_n(a;ψ), with the unsigned finite sum convention and no Tate normalization.

Built on: Artin–Schreier sheaf; Kloosterman sum; Derived global sections.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CongruenceSpectralGap §4.2b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CongruenceSpectralGap) (same); [KloostermanMomentsAndPotentialAutomorphy §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy) (same).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Kloosterman sheaf (rank-two sheaf with geometric Frobenius trace −Kl_2)

### Kloosterman sum

Also: Hyper-Kloosterman sum.  
For a finite field k, an additive character ψ:k→C× (or an l-adic coefficient field), n≥2 and a∈k×, the hyper-Kloosterman sum is Kl_n(a;ψ)=Σ_{x_1⋯x_n=a}ψ(x_1+⋯+x_n), with all x_i∈k×. No leading sign or power-of-|k| normalization is included; for n=2 this is Σ_{x≠0}ψ(x+a/x).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CongruenceSpectralGap §4.2a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CongruenceSpectralGap) (wider); [CharacterSumsOverFiniteFields §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacterSumsOverFiniteFields) (narrower); [KloostermanMomentsAndPotentialAutomorphy §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy) (narrower).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Kloosterman sum (rank two over F_q, nontrivial character induced from F_p, without a leading minus sign)

### Kodaira fiber type

For a relatively minimal genus-one fibration, the Kodaira type records the geometric fiber after removing its overall multiplicity: I₀ is smooth, I₁ nodal rational, I_n for n≥2 a cycle of rational curves, II cuspidal rational, III two rational curves tangent with intersection number two, and IV three concurrent rational curves. The types I_n*, IV*, III*, II* have affine D_{n+4}, E₆, E₇, E₈ configurations, respectively, with multiplicities the primitive positive null vector of the intersection matrix.

Built on: Genus-one fibration; Relatively minimal surface fibration; Weighted dual graph.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NeronModelsAndSemistableAbelianVarietiesPartII §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (same); [NeronModelsAndSemistableAbelianVarietiesPartII §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (same).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Kodaira fiber type (geometric types in characteristic two)

### Kummer comparison map

Also: Kummer–Betti comparison map.  
For n invertible on a scheme X, the Kummer exact sequence defines H²_et(X,μ_n)→H²_et(X,G_m)[n], with kernel Pic(X)/n. For real or complex varieties, transporting this map through the étale–Betti comparison gives the corresponding (equivariant for real varieties) Betti map with the roots-of-unity Tate coefficient system.

Built on: Multiplicative group sheaf; Cohomological Brauer group; Equivariant cohomology; Tate twist.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealSurfacePeriodIndex §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSurfacePeriodIndex) (same); [SchemeAndStackFoundations §2.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Olivier Benoist, *The period-index problem for real surfaces*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Kummer–Betti comparison map (mod-two equivariant Betti map to Br(X)[2] for smooth real X)

### Kummer sequence

For a positive integer m the sequence 1→μ_m→G_m→G_m→1, with last map u↦u^m, is exact on the fppf site. When m is invertible on the base it is also exact on the étale site, and the connecting map Pic(X)=H¹(X,G_m)→H²(X,μ_m) gives the Kummer first Chern class.

Built on: Roots-of-unity sheaf; Multiplicative group sheaf; Derived global sections.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [ClassicalAdicEtaleCohomology §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Kummer sequence (étale sequence for invertible m and first Chern classes)

### Kähler form

Also: Kähler metric.  
A Kähler form on a complex manifold is a smooth real closed (1,1)-form with positive-definite Hermitian coefficient matrix at every point. It determines the Kähler metric by g(u,v)=ω(u,Jv).

Built on: Real (1,1)-form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexKahlerGeometry §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (same).  
Needed by 1 paper (not checked):

- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as Kähler form (compact Kähler backgrounds)

### Langlands decomposition

Also: Horospherical decomposition.  
Given a rational parabolic P of a reductive Q-group and a maximal compact subgroup K of its real points, use the Cartan involution to lift the Levi quotient to a θ-stable Levi subgroup. Writing N_P for the unipotent radical, A_P for the positive real points of the Q-split central torus of the Levi quotient, and M_P for the real points of the intersection of kernels of squared rational characters, gives P(R)=N_P(R)A_PM_P and the associated horospherical decomposition G(R)=N_P(R)A_PM_PK.

Built on: Cartan involution.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdelicAlgebraicGroups §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower); [ArithmeticLocallySymmetricSpaces §ALS.2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (same); [RealSemisimpleLieGroups §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Needed by 1 paper (not checked):

- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Langlands decomposition (rational parabolic, Q-split central factor and Cartan-stable Levi lift)

### Lefschetz motive

Also: Lefschetz object.  
The Lefschetz motive L is the complementary summand to the unit in the motive of P¹, with the cohomological convention that its realization is H²(P¹). Thus it has Hodge type (1,1), weight two, and realizations Q(-1) and Q_ell(-1); L^a denotes tensor power.

Built on: Tate twist.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCycles §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (same); [MotivesAndAlgebraicCycles §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Needed by 1 paper (not checked):

- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Lefschetz motive (H²(P¹), with weight two and inverse cyclotomic ell-adic realization)

### Lefschetz–Verdier trace

Also: Verdier pairing; Cohomological trace.  
For a correspondence c=(c₁,c₂):C→X×_S X and a cohomological correspondence u:c₂^*F→c₁^!F, the Lefschetz–Verdier trace is the class on Fix(c)=C×_{X×_S X}X obtained by restricting the kernel corresponding to u to the diagonal and applying the evaluation F⊗D_X/S F→K_X/S. It lies in H⁰(Fix(c),K_Fix(c)/S) whenever the duality and base-change identifications hold, for example for the constructible finite-Tor ULA objects in the relative setting.

Built on: Verdier dual; Relative dualizing object; Universal local acyclicity; Derived tensor product; Exceptional inverse image.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [EtaleDualityAndPerverseSheaves §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [VStackSheavesAndLisseCategoriesPartII §8.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategoriesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Lefschetz–Verdier trace (general)

### Left completion of a t-structure

Also: Left-completed derived category.  
For a stable infinity-category C with a t-structure, its left completion consists of towers X_n∈C_{≥−n} with compatible equivalences τ_{≥−n}X_{n+1}≃X_n. The natural functor sends X to its truncation tower; when the relevant limits exist, left completeness says X≃lim_n τ_{≥−n}X for every X.

Built on: Stable infinity-category; Limit in an infinity category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §E2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Left-completed derived category (standard t-structure on a derived infinity-category)

### Lifting to characteristic zero

Also: Lift to characteristic zero.  
A lifting of a k-scheme X to a specified mixed-characteristic ring R with residue field k is a flat R-scheme Xcal together with an isomorphism Xcal×_R k≅X. Proper, projective or smooth lifting requires that property of Xcal→Spec R; flatness alone is the basic convention. A lifting of a morphism or diagram includes compatible maps whose special fibers recover the given diagram.

Built on: Mixed-characteristic local ring; Projective morphism.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [EnriquesSurfacesAndIntegralNonexistence §8.3a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfacesAndIntegralNonexistence); [K3SurfacesAndSymplecticBoundedness §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3SurfacesAndSymplecticBoundedness); [AbelianSchemesAndArithmeticModuli §A4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli).  
Needed by 1 paper (not checked):

- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Lift to characteristic zero (flat projective lifts over a fixed mixed-characteristic DVR, with compatible diagrams)

### Line bundle endowed with a map

Also: Endowed with a map; EWM.  
A nef line bundle L on a proper S-scheme X is endowed with a map if there is a proper S-morphism f:X→Y to a proper algebraic space such that an integral closed subscheme V is contracted precisely when L|_V is not relatively big. Here contraction means that the image has strictly smaller dimension on the generic fiber over the image of V in S; the condition specifies the contracted subvarieties, not a chosen power of L as a pullback.

Built on: Nef divisor; Big divisor; Proper morphism of algebraic stacks.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Endowed with a map (relative EWM for a proper scheme over S)

### Local acyclicity

A morphism f:X→Y is locally acyclic relative to an étale complex F if for every geometric point x of X and every geometric generization t of f(x) in its strict localization, the specialization map F_x→RΓ(X_(x)×_{Y_(f(x))}t,F) is an equivalence. Here X_(x) and Y_(f(x)) are strict localizations, and the condition ranges over all such local geometric fibers.

Built on: Derived global sections; Derived inverse image.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EtaleCohomologyFoundations §F.2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [VStackSheavesAndLisseCategories §VS1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (narrower); [LefschetzPencilsAndVanishingCycles §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles) (narrower).  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Local acyclicity (general)

### Local Artinian algebraic stack

Using the noetherian-stack convention, an Artinian algebraic stack is a noetherian algebraic stack whose topological space is discrete. It is local Artinian if this space consists of a single point; more generally the input calls a quasi-compact quasi-separated stack local when it has a unique closed point.

Built on: Noetherian algebraic stack; Point of an algebraic stack; Quasi-compact morphism; Quasi-separated algebraic stack.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Local artinian stack (one-point Artinian stacks)

### Local finite group scheme

A finite group scheme over a field is local if its finite-dimensional coordinate algebra is a local Artinian ring. Equivalently its underlying finite scheme has one point; for a group scheme its unique residue field is the ground field because of the identity section.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (narrower).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Local finite group scheme (finite local group schemes in characteristic two)

### Localization of a Picard groupoid

Also: Picard groupoid with p inverted.  
For a Picard groupoid P and an integer p>0, P[1/p] is the filtered 2-colimit of P under the p-fold tensor-power functor. It has objects (L,n), n≥0, and morphisms colim_{N≥n,m} Isom(L^{⊗p^{N−n}},M^{⊗p^{N−m}}), with transition maps given by p-fold tensor power and the induced composition and monoidal structure.

Built on: Strictly commutative Picard stack; Limit in an infinity category.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Picard groupoid with p inverted (invert multiplication by p in the Picard groupoid of line bundles)

### Locally equidimensional scheme

A locally noetherian scheme X is locally equidimensional if every local spectrum Spec O_X,x has all its irreducible components of the same dimension. This local condition is not replaced by requiring only equality of dimensions of the global irreducible components.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [EtaleDualityAndPerverseSheavesPartII §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheavesPartII); [DeformationAndDerivedPatchingAlgebra §Layer 8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra); [CrystallineLocalGlobalCompatibilityCM §Layer 8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineLocalGlobalCompatibilityCM).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, *Macaulayfication of Noetherian schemes*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Locally equidimensional scheme (equidimensionality of every local spectrum)

### Locally finite field

A field is locally finite if every finitely generated subfield is finite. Equivalently it is algebraic over a finite prime field F_p, and hence is isomorphic to a subfield of an algebraic closure of F_p.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §2.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII).  
Needed by 1 paper (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Locally finite field (general)

### Locally nilpotent twisted endomorphism

Let C be a stable category with sequential colimits and an invertible tensor object L. A twisted endomorphism N:M→M⊗L is locally nilpotent in the telescope convention if the colimit of M→M⊗L→M⊗L²→⋯, using the iterates of N, is zero; if N is defined only after rationalization, impose this condition on M_Q.

Built on: Stable infinity-category; Tensor-invertible object; Rationalization; Limit in an infinity category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCyclesPartII §11.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Locally nilpotent monodromy operator (rational Tate-twisted monodromy N:M→M⊗Q(−1))

### Log canonical pair

Also: Lc pair.  
An effective pair (X,Δ) with K_X+Δ R-Cartier is log canonical if A(E,X,Δ)≥0 for every prime divisor over X. Testing divisors on X already forces every boundary coefficient to be at most one.

Built on: Log pair; Log discrepancy.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [MultiplierIdealsOfPairsAndPointSeparation §9.10a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/MultiplierIdealsOfPairsAndPointSeparation) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Log canonical pair (effective R-boundaries with nonnegative log discrepancies)

### Logarithmic de Rham complex

For a smooth variety or DM stack X with a normal-crossing divisor D, Ω¹_X(log D) is locally generated by dz₁/z₁,…,dz_r/z_r,dz_{r+1},…,dz_d where D has equation z₁⋯z_r=0. Its exterior algebra with exterior derivative is Ω•_X(log D), with decreasing filtration F by form degree and increasing filtration W_r by at most r logarithmic factors; for D=0 it is the ordinary de Rham complex.

Built on: Normal-crossing divisor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AlgebraicModuliForArithmeticGeometry §9.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower); [CrystallineCohomology §CR.5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (wider); [AdicSpacesPartIV §F1.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIV) (narrower); [ComplexComparisonPartII §C5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (wider); [MotivicEtaleKTheory §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicEtaleKTheory) (narrower).  
Needed by 1 paper (not checked):

- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Logarithmic de Rham complex (smooth complex varieties and DM stacks, normal-crossing boundary)

### Matlis dual

For a local ring (R,m) with injective hull E of its residue field, the Matlis dual of an R-module M is Hom_R(M,E). A graded version uses the graded injective hull and graded Hom, retaining the chosen grading and degree convention.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [DerivedModuleAlgebra §1.M.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (narrower); [DerivedModuleAlgebra §1.M.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Matlis dual (ordinary and graded local duality)

### Maximal Albanese dimension

A smooth proper geometrically connected variety has maximal Albanese dimension if the image of its Albanese morphism has dimension equal to that of the variety. Changing the base point translates the image and does not change this condition.

Built on: Albanese morphism.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Maximal Albanese dimension (smooth proper connected varieties)

### Maximal proper totally geodesic subvariety

A maximal proper totally geodesic subvariety of a ball quotient S is a positive-dimensional totally geodesic closed irreducible subvariety W≠S not strictly contained in any other proper totally geodesic subvariety. Maximality is under inclusion of closed subvarieties and does not count parametrizations or immersions separately.

Built on: Complex ball quotient; Totally geodesic subvariety.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [BallQuotientsAndComplexHyperbolicLattices §12.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices); [BallQuotientsAndComplexHyperbolicLattices §12.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices).  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Maximal proper totally geodesic subvariety (maximal positive-dimensional proper subvarieties)

### Milnor square

Also: Excision datum; Excision square.  
A Milnor square is a cartesian square of rings A→A/I, B→B/J with the horizontal arrows surjective and a map A→B identifying I with J as nonunital rings. Equivalently it is the pullback along a surjective ring map B→B/J, with A/I mapping to B/J; the square is also a pushout.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicKTheory §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicKTheory) (wider); [RefinedTraceMethodsPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethodsPartII) (same).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as Excision datum (general)

### Minimal model program with scaling

Also: MMP with scaling.  
Fix a log pair and a divisor A with K_X+Δ+A nef over S. A minimal model program with scaling uses at each step λ=inf{t≥0:K+Δ+tA is nef over S} and a (K+Δ)-negative extremal ray on which K+Δ+λA has degree zero, then transforms A along the contraction or flip.

Built on: Minimal model program; Nef divisor; Cone of curves.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Minimal model program with scaling (scaling by an ample effective R-Cartier divisor)

### Minuscule coweight

A coweight µ of a reduced root datum is minuscule if ⟨α,µ⟩∈{−1,0,1} for every root α. When a positive system is fixed one normally chooses the dominant representative; the condition is invariant under the Weyl group and allows central coweights with all pairings zero.

Built on: Based root datum; Dominant coweight.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroupsPartII §Minuscule coweights and the dominance order](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same).  
Needed by 1 paper (not checked):

- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Minuscule coweight (general)

### Mirror map

Near a large-complex-structure point, a mirror map is the formal or analytic change from a parameter q to a flat coordinate Q=exp(Π₁/Π₀), with a normalized holomorphic period Π₀ and logarithmic period Π₁. In one parameter, writing Π₁=Π₀ log q+I₁ and Π₀=I₀ with I₀(0)=1 and I₁(0)=0 gives Q=q exp(I₁/I₀) and an invertible formal coordinate change.

Built on: Quintic I-function.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [PeriodsAndSpecialValues §PS.8.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PeriodsAndSpecialValues) (narrower).  
Needed by 1 paper (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Mirror map (one-parameter quintic mirror map)

### Mixed Hodge module

A graded-polarizable rational mixed Hodge module on a complex algebraic variety consists locally on smooth ambient embeddings of a regular holonomic D-module with good Hodge filtration F, a rational perverse sheaf identified with its de Rham realization, and a finite weight filtration W whose graded objects are polarizable pure Hodge modules. It satisfies Saito’s local admissibility conditions: on a dense smooth locus it is an admissible variation, and along local functions the F,W,V filtrations are compatible, nearby cycles admit the relative monodromy filtration, and nearby and vanishing cycles satisfy the same conditions inductively on support dimension. Pure pieces have strict-support decompositions into intermediate extensions of polarizable pure variations, with a weight-w variation on a smooth d-dimensional support giving Hodge-module weight w+d.

Built on: Regular holonomic D-module; Good filtration; Perverse sheaf; Polarized variation of Hodge structure; Kashiwara–Malgrange filtration; Relative monodromy filtration; Intermediate extension; Nearby cycle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MixedHodgeModulesAndIrregularHodgeTheory §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (same).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Mixed Hodge module (graded-polarizable rational algebraic mixed Hodge modules)

### Mod-p homology cover

Also: Mod p homology cover.  
For a connected locally path-connected semilocally simply connected space X with finite-dimensional H₁(X,F_p), its mod-p homology cover is the connected cover associated to ker(π₁(X)→H₁(X,F_p)). It is a finite Galois cover with deck group H₁(X,F_p), the maximal elementary abelian p-quotient of π₁(X); for smooth proper complex varieties use the corresponding finite étale algebraic cover.

Built on: Galois cover; Complex analytification.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Mod p homology cover (smooth proper complex varieties and their algebraic finite étale covers)

### Moduli space of local p-adic shtukas

Also: Local shtuka space; Moduli space of p-adic shtukas.  
For a local shtuka datum (G,b,{μ}), the infinite-level local shtuka v-sheaf over the completed reflex field classifies an untilt divisor and a modification of the b-associated G-bundle on the relative Fargues–Fontaine curve of relative position bounded by μ, together with a trivialization of the resulting fiberwise trivial bundle. Equivalently it is the torsor of trivializations of the universal G(Q_p)-local system on the b-admissible de Rham Grassmannian. For compact open K⊂G(Q_p), level K is the quotient by K; μ need not be minuscule.

Built on: Local shtuka datum; de Rham affine Grassmannian; Fargues–Fontaine curve; Torsor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeckeStacksAndLocalShtukas §HS2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (same); [HeckeStacksAndLocalShtukas §HS2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (wider); [HeckeStacksAndLocalShtukas §HS2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (same); [HeckeStacksAndLocalShtukas §HS2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (wider).  
Needed by 1 paper (not checked):

- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Moduli space of p-adic shtukas (one-leg p-adic shtukas of arbitrary cocharacter bound and all compact-open levels)

### Moduli stack of stable maps

For a projective target X and a fixed curve class β, M̄_{g,n}(X,β) is the stack of families of n-pointed stable maps of genus g and class β, with cartesian isomorphisms of pointed sources commuting with the target map. Fixing only the degree relative to a chosen ample line bundle gives the union over curve classes of that degree.

Built on: Degree of a line bundle; Deligne–Mumford stack; Stable map.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [VirtualFundamentalClassPartII §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII); [StableReduction §10.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction); [AnalyticStableMaps §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps).  
Needed by 1 paper (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Moduli stack of stable maps (degree-d stable maps to a smooth quintic over C)

### Monodromy operator of an l-adic representation

Also: Monodromy operator.  
Let V be a continuous l-adic representation of a local Galois group, l different from the residue characteristic, whose inertia action is quasi-unipotent. Its monodromy operator is the nilpotent map N:V→V(−1) characterized on a sufficiently small open inertia subgroup by ρ(σ)=exp(t_l(σ)N), where t_l:I→Z_l(1) is the tame character defined from compatible l-power roots of a uniformizer. It is independent of the chosen small subgroup; choosing a generator of Z_l(1) turns it into a scalar-normalized nilpotent endomorphism.

Built on: Tate twist.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LefschetzPencilsAndVanishingCycles §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Perfectoid spaces*, Publications mathématiques de l'IHÉS 116 (2012), 245–313](https://arxiv.org/abs/1111.4914): as Monodromy operator (l-adic inertia logarithm N:V→V(−1) for l distinct from residue characteristic)

### Morphism locally of finite type

A scheme morphism is locally of finite type if locally on affine source and target its coordinate algebra is finitely generated over the target algebra. For algebraic spaces and stacks the property is tested on smooth presentations, and finite type means locally of finite type and quasi-compact.

Built on: Algebraic stack; Quasi-compact morphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Locally finite type morphism (possibly nonrepresentable morphisms of algebraic stacks)

### Morphism of algebraic spaces

A morphism of algebraic spaces is a morphism between their underlying fppf sheaves. Properties such as flatness, smoothness and finite presentation are tested on étale scheme charts, while proper means separated, of finite type and universally closed.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Morphism of algebraic spaces (families whose total space is an algebraic space)

### Motivic weight filtration

In the rational Nori category over a field embedded in C, the motivic weight filtration is the functorial finite increasing filtration W by submotives whose Betti Hodge realizations are Deligne’s weight filtration. Its graded pieces are pure of the indexed weights, and the l-adic realization has the corresponding geometric weight filtration. This is a structure in this specified motivic category, not an asserted filtration in an arbitrary conjectural category of mixed motives.

Built on: Mixed Hodge structure on algebraic cohomology.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [KloostermanMomentsAndPotentialAutomorphy §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy); [KloostermanMomentsAndPotentialAutomorphy §From TauCetiRoadmap.MotivesAndAlgebraicCycles](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Motivic weight filtration (canonical weights in the rational Nori category, compatible with realizations)

### Mumford–Tate-valued ℓ-adic representation

For an abelian variety A over a subfield E⊂C, use Betti–étale comparison to identify H¹_et(A_Ē,Q_ℓ) with H¹_B(A(C),Q)⊗Q_ℓ. If the Galois action preserves the Hodge tensors defining G=MT(A), its factorization ρ_ℓ^G:Gal(Ē/E)→G(Q_ℓ) is the Mumford–Tate-valued representation.

Built on: Hodge structure of an abelian variety; Hodge tensor; Mumford–Tate group; ℓ-adic cohomological realization of an abelian variety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraVarieties §7.0i.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Needed by 1 paper (not checked):

- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as Betti–etale comparison and Mumford–Tate-valued Galois representation (number-field abelian varieties after fixing absolute Hodge tensors)

### Nash blowup

Also: Nash modification; Semple–Nash modification; Nash transformation.  
For a reduced pure d-dimensional variety X with dense smooth locus, its Nash blowup is the reduced closure of the rank-d identity cotangent quotient over X_sm inside Grass_d(Ω¹_X), projected to X. Under an affine embedding it is the closure of the graph of the Gauss map, and this intrinsic construction can be iterated.

Built on: Gauss map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NashBlowups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups) (wider); [NashBlowups §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups) (wider); [NashBlowups §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups) (same).  
Needed by 1 paper (not checked):

- [Federico Castillo, Daniel Duarte, Maximiliano Leyton-Álvarez, Alvaro Liendo, *Nash blowup fails to resolve singularities in dimensions four and higher*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.7): as Nash blowup (integral affine varieties and iterated Nash modifications)

### Noetherian algebraic stack

An algebraic stack is locally noetherian if it has a smooth atlas by locally noetherian schemes. It is noetherian if it is also quasi-compact and quasi-separated.

Built on: Algebraic stack; Quasi-compact morphism; Quasi-separated algebraic stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SchemeAndStackFoundations §1.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Noetherian algebraic stack (stack-theoretic noetherianity)

### Non-split multiplicative fiber

A multiplicative genus-one fiber is non-split over its residue field when the rank-one torus of the smooth identity component of its Jacobian fiber is non-split. For type I₁ this means the two branches of the node are exchanged over a quadratic extension; for the I₂ form with rational components it means their two intersection points are conjugate.

Built on: Jacobian elliptic fibration; Kodaira fiber type.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NeronModelsAndSemistableAbelianVarietiesPartII §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (narrower); [NeronModelsAndSemistableAbelianVarietiesPartII §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (narrower); [EllipticCurves §Layer 4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurves) (narrower).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Non-split multiplicative fiber (non-split I₁ and I₂ fibers over F₂)

### Nonarchimedean analytic manifold

Also: p-adic analytic manifold (characteristic-zero case).  
For a complete nonarchimedean field F, an F-analytic manifold is a Hausdorff space with an atlas to open subsets of F^n whose transition maps and inverses are locally given by convergent power series. Dimensions may be specified componentwise, and analytic maps are defined in these charts. When F is a local field, chartwise Haar measure and top-degree differential forms give analytic integration.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [AdicSpacesPartV §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartV); [LogicAndDefinabilityInNumberTheory §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory); [ReductiveGroupsPartII §RG2.0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as p-adic analytic manifold (analytic manifolds over local fields, including equal characteristic)

### Nonunital algebraic K-theory

For a nonunital ring I, its nonconnective algebraic K-theory is fib(K(Z⊕I)→K(Z)), using the canonical unitization and augmentation. This definition makes sense without Tor-unitality; Tor-unitality is the additional condition under which it agrees with fib(K(A)→K(A/I)) for any unital ambient ring containing I as an ideal.

Built on: Algebraic K-theory; Tor-unital ring; Cofiber.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralAlgebraicKTheory §13.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (same); [GeneralAlgebraicKTheory §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (narrower); [GeneralAlgebraicKTheory §8.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (narrower); [MotivesAndAlgebraicCyclesPartII §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Nonunital algebraic K-theory (Tor-unital rings, for which relative excision applies)

### Normal representation at a stack point

Also: Normal space.  
At a closed rational point x of a locally noetherian algebraic stack, let I define its residual gerbe BG_x. The conormal sheaf I/I² is a G_x-module, and its linear dual is the normal representation N_x, also regarded as its associated affine space.

Built on: Classifying stack; Noetherian algebraic stack; Quasi-coherent sheaf; Residual gerbe.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StackPointsAndResidualGerbes §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (same).  
Needed by 1 paper (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Normal representation (finite-dimensional normal representation at a closed rational point)

### Normalization

For a reduced scheme X, its normalization is formed locally by taking the integral closure of the coordinate ring in its total ring of fractions, then gluing; on an integral scheme this uses its function field. For locally noetherian algebraic stacks in the usual representable normalization setting, normalize a smooth atlas and descend the normalized groupoid. Selecting a component dominating a specified base is an additional operation and is not part of normalization itself.

Built on: Algebraic stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AlgebraicModuliForArithmeticGeometry §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Normalization (normalization of schemes and stacks, with a chosen dominating component)

### Normalized Nash blowup

Also: normalized Nash transformation.  
The normalized Nash blowup of X is the normalization of its Nash blowup followed by the Nash projection to X. Its iterates apply this whole operation at every step, starting with X, rather than normalizing only once at the end.

Built on: Nash blowup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NashBlowups §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups) (same); [NashBlowups §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups) (same).  
Needed by 1 paper (not checked):

- [Federico Castillo, Daniel Duarte, Maximiliano Leyton-Álvarez, Alvaro Liendo, *Nash blowup fails to resolve singularities in dimensions four and higher*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.7): as Normalized Nash blowup (iteration with normalization at every step)

### Null locus of a nef line bundle

Also: Exceptional locus of a nef line bundle.  
For a nef line bundle L on a proper scheme X over S, its relative null locus is the union of closed integral subschemes V⊂X for which L|_V is not big on the generic fiber over its image in S. Whenever this union is closed, equip it with its reduced induced structure; over a field in the projective case the condition is equivalently vanishing of the top self-intersection of L on V.

Built on: Nef divisor; Big divisor; Intersection number.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [GeometricSatakeAndFusion §0.26](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower).  
Needed by 1 paper (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Exceptional locus of a nef line bundle (relative null locus on proper schemes)

### Numerically trivial line bundle

A line bundle L on a proper scheme is numerically trivial if its restriction to every integral proper curve has degree zero. For geometric numerical triviality the condition is applied after extension to an algebraic closure.

Built on: Degree of a line bundle; Invertible sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (wider).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Numerically trivial invertible sheaf (canonical bundles and Picard groups of surfaces)

### Numerically trivial Picard subgroup

Also: Picard tau subgroup.  
For a proper scheme with representable Picard functor, Pic^τ is the subgroup parametrizing line bundles with numerically trivial geometric class. In the usual smooth proper setting it is the union of components whose image in the Néron–Severi group is torsion, and is an open subgroup of the Picard scheme.

Built on: Numerically trivial line bundle; Picard scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (same); [AlgebraicModuliForArithmeticGeometryPartII §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (wider); [TopologicalMirrorSymmetryForHitchinSystems §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (wider).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Numerically trivial Picard subgroup (length-two Pic^τ of Enriques surfaces)

### O-minimal structure

An expansion of a dense linear order without endpoints is o-minimal if every definable subset of its underlying line, with parameters allowed, is a finite union of points and intervals. An o-minimal expansion of a real closed field additionally includes its ordered-field operations.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraVarieties §3.4b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same); [LogicAndDefinabilityInNumberTheory §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (narrower).  
Needed by 1 paper (not checked):

- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as O-minimal structure (expansions of the ordered real field)

### Orbifold Hodge number

Also: Stringy Hodge number.  
The compact-support orbifold cohomology with a finite gerbe twist is, as a graded Hodge object, the direct sum over inertia sectors Z of H_c^i(Z,L_α), assigning total degree i+2age(Z) and shifting each Hodge bidegree by (age(Z),age(Z)). Its Hodge numbers are the dimensions of the corresponding Hodge and weight graded pieces, keeping cohomological degree when the cohomology is mixed. Rationally indexed bidegrees are bookkeeping for fractional ages, not an assertion that fractional Tate twists exist as ordinary Hodge structures.

Built on: Inertia stack; Age of a finite-order automorphism; Hodge number; Transgression of a gerbe to inertia.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TopologicalMirrorSymmetryForHitchinSystems §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Stringy Hodge number (gerbe-twisted sector Hodge numbers with compact supports)

### Orbifold Hodge–Deligne polynomial

Also: Twisted stringy E-polynomial; Orbifold E-polynomial.  
For a smooth complex Deligne–Mumford quotient stack X with finite stabilizers and a finite banded gerbe α, let L_α be its transgressed character local system on inertia. Define E_orb,c(X,α;u,v)=Σ_Z E_c(Z,L_α;u,v)(uv)^{age(Z)}, over connected inertia sectors Z. Rational exponents are allowed; trivial α gives the untwisted invariant, and the term stringy E-polynomial here uses this quotient-orbifold convention.

Built on: Inertia stack; Transgression of a gerbe to inertia; Age of a finite-order automorphism; Hodge–Deligne polynomial.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TopologicalMirrorSymmetryForHitchinSystems §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (same); [TopologicalMirrorSymmetryForHitchinSystems §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Twisted stringy E-polynomial (μ_r-gerbe-twisted compact-support orbifold E-polynomial of a smooth tame quotient)

### Outer automorphism sheaf

For a reductive group scheme G over S, Aut(G) is the sheaf of group-scheme automorphisms on the base-change site, and Inn(G) is the image of conjugation, identified with G/Z(G). The outer automorphism sheaf is the quotient Out(G)=Aut(G)/Inn(G). For a split pinned form, pinning-preserving automorphisms give a section and identify Out(G) with automorphisms of its based root datum.

Built on: Reductive group scheme; Adjoint group; Based root datum.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ReductiveGroups §Layer 9D](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups); [ReductiveGroupsPartII §RG2.5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII); [EndoscopicTransferAndUnitaryTraceComparison §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Outer automorphism sheaf (outer-automorphism quotient sheaf split by a pinning)

### Outer form of a reductive group

Also: Pinned outer form.  
For a split pinned reductive group G_0, the pinning gives a section Out(G_0)→Aut(G_0). An outer form associated to an Out(G_0)-torsor P is the descended group P×^{Out(G_0)}G_0, using that section. It inherits the descended Borel, torus and pinning data; a general form may require an additional inner twist.

Built on: Pinning; Outer automorphism sheaf; Contracted product.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison); [GlobalShtukasAndFunctionFieldLanglands §0.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands); [ReductiveGroups §Layer 9D](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Outer form (outer twist of a split pinned group by an Out-torsor on a curve)

### p-complete arc topology

A ring map A→B is a p-complete arc cover if every map A→V to a p-adically complete valuation ring of rank at most one lifts to B after a faithfully flat extension V→V′ of valuation rings of rank at most one. These covers generate the p-complete arc topology, with families interpreted by the corresponding lifting condition.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArcTopologyAndDescent §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArcTopologyAndDescent) (wider).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as p-complete arc topology (general)

### p-incompressible cover

Also: p-incompressibility.  
A finite cover Y→X of an integral variety is p-incompressible if its essential p-dimension equals dim X. Thus allowing prime-to-p auxiliary extensions does not permit descent to a base of smaller dimension.

Built on: Essential p-dimension.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as p-incompressibility (finite covers of varieties with maximal essential p-dimension)

### P-number

Also: π-number.  
For a set P of prime numbers, a P-number is a positive integer all of whose prime divisors belong to P. The integer 1 is a P-number for every P, including the empty set.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocalFieldsRamificationPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalFieldsRamificationPartII) (same); [AdicCoefficientsAndComparisonsPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisonsPartII) (same).  
Needed by 1 paper (not checked):

- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as P-number (general)

### Partially proper morphism of v-stacks

A separated morphism f:Y→X of v-stacks is partially proper if every compatible square with Spa(R,R°)→Y and Spa(R,R+)→X admits a unique extension Spa(R,R+)→Y. Here R is a perfectoid Tate ring and R+⊂R° is any open integrally closed subring; quasicompactness is not part of this condition.

Built on: Separated morphism of v-stacks; Perfectoid space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondEtaleCohomology §C4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondEtaleCohomology) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Partially proper morphism of v-stacks (general)

### Perfect algebraic space

An algebraic space X in characteristic p is perfect if its absolute Frobenius F_X is an isomorphism. Equivalently it admits an étale cover by perfect schemes; over a perfect base field the absolute Frobenius condition is understood on the underlying characteristic-p space, with twists used for relative morphisms.

Built on: Perfection of a scheme.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [GeometricSatakeAndFusion §0.31](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion); [HeckeStacksAndLocalShtukasPartII §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukasPartII); [SchemeAndStackFoundations §0.24](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations).  
Needed by 1 paper (not checked):

- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Perfect algebraic space (general)

### Perfect derived pairing

An R-complex is perfect if it is locally quasi-isomorphic to a bounded complex of finite projective modules, and over an affine ring it can be represented by such a complex. A pairing A⊗ᴸ_R B→R[m] of perfect complexes is perfect if its adjoint A→RHom_R(B,R[m]) is an isomorphism, equivalently if the other adjoint is an isomorphism.

Built on: Derived category; Derived tensor product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalAdicEtaleCohomologyPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomologyPartII) (same); [ClassicalAdicEtaleCohomologyPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomologyPartII) (narrower); [VirtualFundamentalClass §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower).  
Needed by 1 paper (not checked):

- [Bogdan Zavyalov, *Mod-p Poincaré Duality in p-adic analytic geometry*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.2): as Perfect complex and perfect derived pairing (duality over Z_p and Q_p with shift −2d)

### Perfect obstruction theory

For a Deligne–Mumford morphism X→S, a perfect obstruction theory is a morphism E→L_{X/S} with E perfect of Tor-amplitude [−1,0], inducing an isomorphism on h⁰ and a surjection on h^{−1}. The obstruction sheaf is h¹(E∨), and for an absolute theory the virtual dimension is rank(E).

Built on: Cotangent complex; Derived category; Vector bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [VirtualFundamentalClass §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower); [VirtualFundamentalClass §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower); [VirtualFundamentalClassPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (same); [VirtualFundamentalClassPartII §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (same).  
Needed by 1 paper (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Perfect obstruction theory (equivariant NMSP and ordinary stable-map theories)

### Perfectoid Tate algebra

Also: Completed root polynomial algebra.  
For a complete nonarchimedean field K of residue characteristic p, K⟨T₁^{1/p^∞},…,T_d^{1/p^∞}⟩ is the separated Gauss-norm completion of the union of the polynomial algebras with compatible p-power roots of the variables. Its integral version is the analogous completion over K°; when K is perfectoid this is a perfectoid K-algebra.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P1.30](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower).  
Needed by 1 paper (not checked):

- [Yves André, *Le lemme d’Abhyankar perfectoïde*, Publications Mathématiques de l'IHÉS (2018)](https://pmihes.centre-mersenne.org/volume/PMIHES_2018__127_/): as Completed root polynomial algebra (one variable with all compatible p-power roots; also its integral uncompleted subalgebra)

### Period domain

Fix a lattice, weight, Hodge numbers, and polarizing bilinear form. The period domain is the open subset of the corresponding compact dual consisting of filtrations opposed to their complex conjugates and satisfying the Hodge–Riemann positivity conditions, with its homogeneous complex manifold structure.

Built on: Compact dual of a period domain.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SheafConvolutionOnAbelianVarieties §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties) (narrower); [K3Surfaces §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3Surfaces) (narrower).  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Period domain of polarized Hodge structures (domains of polarized pure Hodge structures)

### Plethystic exponential

In a complete filtered Q-algebra with continuous Adams operations ψ^m that make the following sums converge, define Exp(f)=exp(Σ_{m≥1}ψ^m(f)/m) for f in the augmentation ideal. It maps addition to multiplication and takes the augmentation ideal into 1 plus that ideal. Convergence holds, for example, when ψ^m raises positive formal-variable degree by a factor of m.

Built on: Adams operation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [HabiroCyclotomicCompletions §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HabiroCyclotomicCompletions) (narrower); [SymmetricFunctions §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions) (narrower).  
Needed by 1 paper (not checked):

- [Olivier Schiffmann, *Indecomposable vector bundles and stable Higgs bundles over smooth projective curves*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p06): as Plethystic exponential (formal Q-lambda-ring series with Adams substitutions on z and T)

### Plethystic logarithm

In the same complete filtered Q-algebra with Adams operations, define Log(g)=Σ_{m≥1}μ(m)ψ^m(log g)/m for g in 1 plus the augmentation ideal, where μ is the number-theoretic Mobius function. Under the formal-degree convergence hypotheses it is inverse to the plethystic exponential. The inner log is the ordinary power-series logarithm, while Log is the plethystic operation.

Built on: Adams operation; Plethystic exponential.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivicStructuresInModuliOfCurves §From HabiroNahmSeries](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves) (same); [SymmetricFunctions §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions) (narrower); [HabiroNahmSeries §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HabiroNahmSeries) (narrower).  
Needed by 1 paper (not checked):

- [Olivier Schiffmann, *Indecomposable vector bundles and stable Higgs bundles over smooth projective curves*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p06): as Plethystic logarithm (Möbius inverse of the plethystic exponential on formal series)

### Poincaré duality pairing

For a closed d-dimensional oriented manifold and a coefficient ring R, the Poincaré pairing is (a,b)↦⟨a∪b,[X]⟩ on H^i(X,R)×H^{d-i}(X,R). Use the orientation local system when needed, or F₂ coefficients without orientability; sum over connected components, and use semialgebraic duality for real closed fields.

Built on: Fundamental class; Cup product in sheaf cohomology.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [DifferentialGeometry §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry) (narrower); [FourManifolds §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower).  
Needed by 1 paper (not checked):

- [Olivier Benoist, Olivier Wittenberg, *On the integral Hodge conjecture for real varieties, I*, Inventiones Mathematicae (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Poincaré duality pairing (mod-two degrees d−1 and 1 on compact smooth real loci)

### Point count of an algebraic stack

For an algebraic stack X over F_q with a finite groupoid of rational points, its stack point count is #X(F_q)=Σ_[x∈X(F_q)]1/|Aut_Fq(x)|. It counts rational objects up to rational isomorphism and need not equal the number of rational points of a coarse moduli space.

Built on: Algebraic stack; Groupoid cardinality.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [WeilConjectures §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures) (same); [WeilConjectures §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures) (wider); [WeilConjectures §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures) (same).  
Needed by 1 paper (not checked):

- [Jonas Bergström, Carel Faber, Sam Payne, *Polynomial point counts and odd cohomology vanishing on moduli spaces of stable curves*, Annals of Mathematics 199 (2024), no. 3](https://annals.math.princeton.edu/2024/199-3/p07): as Point count of an algebraic stack (finite-field rational objects of pointed-curve moduli stacks)

### Point of an algebraic stack

A field-valued point of an algebraic stack X is an object of X(Spec K), or equivalently a morphism Spec K→X. Topological points are equivalence classes under becoming isomorphic after a common field extension, and their topology is the quotient topology from a smooth atlas.

Built on: Algebraic stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [StackPointsAndResidualGerbes §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (same); [StackPointsAndResidualGerbes §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (narrower).  
Needed by 1 paper (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Point of an algebraic stack (closed, rational and pointed stack objects)

### Polarized complex variation of Hodge structure

A polarized complex variation of Hodge structure consists of a complex local system with a smooth decomposition E=⊕E^p and a flat nondegenerate Hermitian form making the summands orthogonal with alternating definite signs. The filtration F^p=⊕_{r≥p}E^r is holomorphic and transverse for the flat connection, with the conjugate transversality for the opposite filtration; no underlying real structure identifying conjugate pieces is required.

Built on: Griffiths transversality.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MappingClassGroupsAndCanonicalRepresentations §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (same).  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Polarized complex variation of Hodge structure (complex homogeneous variations on ball quotients)

### Polynomial point count

A scheme or algebraic stack over Z has polynomial point count if a polynomial P(t)∈Q[t] gives its point count over every finite field as P(q). Variants over a smaller base or excluding finitely many characteristics must state that restriction explicitly; for stacks use groupoid-weighted counts.

Built on: Point count of an algebraic stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [WeilConjectures §5.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures) (same).  
Needed by 1 paper (not checked):

- [Jonas Bergström, Carel Faber, Sam Payne, *Polynomial point counts and odd cohomology vanishing on moduli spaces of stable curves*, Annals of Mathematics 199 (2024), no. 3](https://annals.math.princeton.edu/2024/199-3/p07): as Polynomial point count (one Q-polynomial for all finite fields and all characteristics)

### Positive (1,1)-current

Also: positive current.  
A (1,1)-current on a complex n-manifold is a distributional degree-two form acting on compactly supported smooth (n−1,n−1)-forms. It is positive if it is nonnegative on strongly positive test forms, locally nonnegative sums of products iα₁∧ᾱ₁∧⋯∧iα_{n−1}∧ᾱ_{n−1}; closedness is a separate condition.

Built on: Dolbeault operator; Real (1,1)-form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexComparisonPartII §C5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (wider).  
Needed by 1 paper (not checked):

- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as Positive (1,1)-current (distributional positivity for plurisubharmonic potentials)

### Presentable infinity-category

An infinity-category is presentable if it admits all small colimits and is accessible: for some regular cardinal κ it is generated under κ-filtered colimits by an essentially small subcategory of κ-compact objects. An object is κ-compact when its mapping-space functor preserves κ-filtered colimits.

Built on: Limit in an infinity category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §E0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Presentable infinity-category (general)

### Prime-to-characteristic roots-of-unity group

Also: Prime-to-p profinite roots of unity.  
Over a field of characteristic p, define hatμ^(p′)=lim_{(n,p)=1}μ_n with transition μ_m→μ_n given by the (m/n)-th power whenever n divides m. It is a pro-etale diagonalizable group with character group (Q/Z)_{p′}; in characteristic zero take all positive n. A map from it to a finite group scheme factors through a finite μ_n, but no choice of geometric generator is canonical.

Built on: Multiplicative group sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Prime-to-characteristic roots-of-unity group (prime-to-p profinite multiplicative roots-of-unity group)

### Principal congruence cover

Also: Principal p-congruence cover.  
For an integral model of an algebraic group and an arithmetic level Γ, the principal congruence subgroup of an ideal I is the kernel of reduction modulo I on Γ, and the corresponding quotient inclusion defines the principal congruence cover. In the adelic p-level version with K=G(Z_p)K^p, replace G(Z_p) by ker(G(Z_p)→G(F_p)) while holding K^p fixed, and intersect with the rational subgroup preserving the chosen domain.

Built on: Arithmetic locally symmetric variety; Arithmetic subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroupsPartII §RG2.0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [ArithmeticLocallySymmetricSpaces §ALS.0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower); [ArithmeticLocallySymmetricSpaces §ALS.0.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower); [AdelicAlgebraicGroups §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower); [HilbertModularForms §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularForms) (narrower).  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Principal p-congruence cover (full hyperspecial level G(Z_p), reduction kernel modulo p, fixed away-from-p level)

### Principally polarized abelian variety

Also: PPAV.  
A principally polarized abelian variety is a pair (A,λ) consisting of an abelian variety and a principal polarization. Its isomorphisms are abelian-variety isomorphisms f with f∨λ′f=λ.

Built on: Principal polarization.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AbelianSchemesAndArithmeticModuli §A2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (wider); [ArithmeticStatisticsPartI §0.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartI) (narrower); [PELModuli §M6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (wider).  
Needed by 1 paper (not checked):

- [David Masser, Umberto Zannier, *Abelian varieties isogenous to no Jacobian*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.7): as Principally polarized abelian variety (objects classified by A_g)

### Prismatic Dieudonné module

Also: Covariant prismatic Dieudonné module.  
For a finite locally free commutative p-power-order group G over a perfectoid ring A, its covariant prismatic Dieudonné module is Ext¹_{A_Δ}(G*,O_Δ), where G* is the Cartier dual. After choosing ξ generating ker(θ:A_inf(A)→A), its module realization has Frobenius-semilinear F and inverse-Frobenius-semilinear V with FV=φ(ξ) and VF=ξ; in this torsion setting the module is finitely presented, p-power torsion, and of projective dimension at most one.

Built on: Weil pairing.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PurityForFlatCohomology §From TauCetiRoadmap.PrismaticCohomologyPartII](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology) (same); [PurityForFlatCohomology §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology) (same); [PrismaticCohomologyPartIII §6.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartIII) (narrower).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Prismatic Dieudonné module (finite flat p-power torsion groups over a perfectoid ring)

### Pro-étale site of a rigid-analytic space

The rigid pro-étale site is Scholze’s site of pro-objects in the étale site which locally have presentations by inverse systems of étale spaces with transition maps eventually finite étale and surjective. The topology is the rigid pro-étale covering topology of Scholze, including its transfinite presentation condition, rather than a topology on arbitrary inverse limits.

Built on: Small étale site of a rigid-analytic space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicEtaleGeometry §A1.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry) (wider).  
Needed by 1 paper (not checked):

- [Bogdan Zavyalov, *Mod-p Poincaré Duality in p-adic analytic geometry*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.2): as Pro-étale site of a rigid space (Scholze pro-étale site for rigid p-adic duality)

### Pro-étale topology on perfectoid spaces

On the category of perfectoid spaces (optionally in characteristic p or over a fixed base), use pro-étale morphisms as admissible maps. A family {X_i→X} covers if each quasicompact open U of X is covered by the images of finitely many quasicompact opens in members of the family; the resulting Grothendieck topology is the pro-étale topology.

Built on: Perfectoid space; Pro-étale morphism of perfectoid spaces.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondsAndVStacks §D2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (same); [DiamondsAndVStacks §D2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Pro-étale topology on perfectoid spaces (general)

### Projective unitary group

For a nondegenerate Hermitian form h of signature (p,q), U(p,q) is its group of complex linear isometries, and PU(p,q) is the quotient by the unit scalar subgroup. These are real algebraic groups with their associated real Lie group structures, and SU(p,q) maps onto PU(p,q) with finite central kernel.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealSemisimpleLieGroups §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower); [BallQuotientsAndComplexHyperbolicLattices §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (narrower).  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Projective indefinite unitary group PU(1,n) (PU(1,n), including the finite cover SU(1,n))

### Proper group action

Also: Proper action.  
An action a:G×_S X→X of a group scheme on an algebraic space is proper if (a,pr_2):G×_S X→X×_S X is a proper morphism. Properness of G or of the action map a by itself is not this condition.

Built on: Proper morphism of algebraic stacks.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Proper action (general)

### Proper morphism of rigid-analytic spaces

A locally finite-type morphism of rigid-analytic spaces is proper if it is quasi-compact and partially proper in the adic valuative sense. Partial properness includes separatedness and the unique extension of compatible maps from Spa(k,k°) across Spa(k,k⁺) for the valuation fields used in the adic valuative criterion.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicSpacesPartII §R0.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (wider).  
Needed by 1 paper (not checked):

- [Bogdan Zavyalov, *Mod-p Poincaré Duality in p-adic analytic geometry*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.2): as Proper morphism of rigid-analytic spaces (structural morphisms of smooth proper rigid spaces)

### Pullback of a Cartier divisor

If D is a Cartier divisor on Y with local meromorphic equations g_i and f:X→Y is a morphism for which their pullbacks are defined and remain non-zero-divisors, the pulled-back equations define f^*D. This applies in particular to dominant morphisms of integral schemes, and for a Q-Cartier divisor set f^*D=(1/m)f^*(mD) for any positive Cartier multiple, independent of the choice of m.

Built on: Rational Cartier divisor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MultiplierIdealsOfPairsAndPointSeparation §9.10a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/MultiplierIdealsOfPairsAndPointSeparation) (narrower); [SchemeKTheoryOperationsPartII §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperationsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Pullback of a Cartier divisor (dominant maps of integral schemes; Q-Cartier extension)

### Pure dimension of an adic space

Also: pure-dimensional adic space.  
For a locally spectral space, its dimension is the supremum of lengths of strict specialization chains. In the topological equidimensionality convention used here, it is pure of dimension d if every nonempty open subspace has dimension d.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicEtaleGeometry §A2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry) (same).  
Needed by 1 paper (not checked):

- [Bogdan Zavyalov, *Mod-p Poincaré Duality in p-adic analytic geometry*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.2): as Pure dimension of an adic space (pure-dimensional smooth proper adic spaces)

### Pure Galois representation

An l-adic representation of the Galois group of a number field or finite field is pure of weight w if, at the specified unramified finite places v, every eigenvalue of geometric Frobenius is algebraic and has absolute value |k(v)|^{w/2} under every complex embedding. For a compatible system the same condition is required at all common good places. Algebraic integrality of eigenvalues is an additional condition, not included in this weight convention.

Built on: Geometric Frobenius conjugacy class; Weil number.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [WeightsInEtaleCohomology §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeightsInEtaleCohomology) (narrower); [DeligneWeightsAndPurity §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (narrower).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Pure Galois representation (pure l-adic Kloosterman-moment representations of weight k+1)

### Pure module homomorphism

An R-linear map u:M→N is pure if Q⊗_R M→Q⊗_R N is injective for every R-module Q. A pure ring homomorphism is one whose underlying module map is pure.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpacesPartII §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpacesPartII) (same).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Pure module homomorphism (ring maps including Frobenius maps tested on every module)

### Pure Nori motive

For a field k embedded in C, the rational Nori category of mixed motives is the universal Q-linear abelian category with faithful exact Betti realization factoring the singular cohomology diagram of algebraic pairs, including functoriality and boundary arrows, with the Tate object inverted. A pure Nori motive of weight w is an object M with W_{w−1}M=0 and W_wM=M for the canonical motivic weight filtration. This specifies the Nori notion of purity and does not substitute numerical or Chow motives.

Built on: Singular cohomology; Tate twist; Motivic weight filtration.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [KloostermanMomentsAndPotentialAutomorphy §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy); [KloostermanMomentsAndPotentialAutomorphy §From TauCetiRoadmap.MotivesAndAlgebraicCycles](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy); [MotivesAndAlgebraicCycles §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Pure motive (pure objects in rational Nori motives over Q)
