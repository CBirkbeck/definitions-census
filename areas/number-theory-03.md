# Number theory: definitions 201 to 300 of 1838

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### F-crystal

On a characteristic-p scheme over a divided-power base with Frobenius, an F-crystal is a crystal M of finite locally free modules with a morphism F^*M→M that becomes an isomorphism after inverting p. In the isogeny-category version one specifies only the resulting Frobenius isomorphism after inverting p, and retains an integral lattice only if explicitly required.

Built on: Crystalline site; Frobenius twist.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [CrystallineCohomology §CR.1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower).  
Needed by 5 papers (checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as F-crystal (Frobenius isomorphism after inverting p on crystalline realizations)
- [Marco D’Addezio, *Parabolicity conjecture of F-isocrystals*, Annals of Mathematics 198 (2023), no. 2](https://annals.math.princeton.edu/2023/198-2/p03): as Frobenius isocrystal (isogeny-category F^n-isocrystal, with no integral lattice retained)
- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as F-isocrystal (isogeny-category F^f-isocrystal, allowing positive Frobenius iterates)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as F-isocrystal (rational isogeny-category F-isocrystal with simultaneous Frobenius on scheme and Witt base)
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as F-crystal (integral crystal with rational Frobenius; weight-zero normalization allows negative slopes)

### Finite étale torsor

For a finite étale group scheme G over S, a G-torsor T→X is a finite étale surjective morphism with a G-action such that G×_S T→T×_X T, (g,t)↦(gt,t), is an isomorphism. Equivalently it is locally isomorphic to G×_S X in the étale topology.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [SchemeAndStackFoundations §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [RelativeFarguesFontaine §7.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontaine) (wider).  
Needed by 5 papers (checked):

- [L. Alexander Betts, Jakob Stix, *Galois sections and p-adic period mappings*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.2): as Finite étale torsor (possibly noncommutative finite groups)
- [Manjul Bhargava, Benedict H. Gross, Xiaoheng Wang, appendix by Tim Dokchitser and Vladimir Dokchitser, *A positive proportion of locally soluble hyperelliptic curves over Q have no point over any odd degree extension*, Journal of the American Mathematical Society (2017)](https://collaborate.princeton.edu/en/publications/a-positive-proportion-of-locally-soluble-hyperelliptic-curves-ove/): as Principal homogeneous space (fppf torsors under smooth algebraic groups, including Jacobians)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Etale double cover (constant Z/2-torsor, including split double covers)
- [Stavros Garoufalidis, Peter Scholze, Campbell Wheeler and Don Zagier, *The Habiro ring of a number field*, arXiv:2412.04241](https://arxiv.org/abs/2412.04241): as Kummer torsor (Kummer m-th-root torsor of a unit; fppf variant when m is not invertible)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Principal bundle (algebraic principal G-bundles, locally trivial for the fppf or étale topology)

### First Chern class

For a complex line bundle L on a paracompact locally contractible Hausdorff space X, c₁(L) is the exponential connecting class for the sheaves of continuous complex functions and their units, using exp(2πif), identified with singular H²(X,Z). It satisfies ∫_{P¹}c₁(O(1))=1 with the complex orientation; for a complex vector bundle E set c₁(E)=c₁(det E). For a G-equivariant line bundle use the associated line bundle on EG×_G X to define its Borel-equivariant first Chern class.

Built on: Étale Tate twist; Kummer symbol; Determinant of a coefficient object.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need. Places: [CharacteristicClasses §3.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (narrower); [SmoothBundlesConnections §B6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (narrower); [ComplexKahlerGeometry §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Needed by 5 papers (checked and corrected):

- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as First Chern class (integral complex and l-adic twisted classes, including determinants of torsion-free sheaves)
- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as First Chern class (étale Kummer class of a line bundle with Q_ℓ(1) coefficients); Kummer connecting homomorphism (finite-coefficient first Chern class: Kummer boundary Pic(X)→H^2(X,μ_n))
- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Chern class (Chow intersection operator of an automorphic line bundle; sign in the extraction unresolved)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as First Chern class operator (Chow-theoretic operator c1(L) cap - lowering cycle dimension by one)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as First Chern class (Chow c_1 of a line bundle via a rational section and its iterated intersection action)

### Frobenius module

Given a field K with an endomorphism φ, a Frobenius module is a K-vector space D with a φ-semilinear endomorphism Φ, so Φ(ax)=φ(a)Φ(x). Finite dimension and invertibility are additional conditions; an invertible linearization gives the usual isocrystal version.

Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [PhiGammaModulesAndIwasawaCohomology §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PhiGammaModulesAndIwasawaCohomology) (narrower); [PhiGammaModulesAndIwasawaCohomology §1.0b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PhiGammaModulesAndIwasawaCohomology) (narrower).  
Needed by 5 papers (checked):

- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Frobenius module (K₀ or Q_p^nr with possibly noninvertible Frobenius)
- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as Frobenius module over a period ring (finite free B or B+ module with bijective semilinear Frobenius)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Isocrystal (E-isocrystal: finite-dimensional over completed maximal unramified E, bijective q-Frobenius)
- [Kiran S. Kedlaya and Ruochuan Liu, *Relative p-adic Hodge theory: foundations*, Astérisque 371 (2015)](https://arxiv.org/abs/1301.0792): as Frobenius module (finite locally free phi^a-module over a period ring or period sheaf)
- [Nobuo Tsuzuki, *Minimal slope conjecture of F-isocrystals*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-1): as Frobenius module (finite projective modules over Frobenius lift rings with invertible linearization)

### Hermitian algebraic line bundle

Also: Continuous hermitian line bundle.  
A hermitian algebraic line bundle on an arithmetic scheme is an algebraic line bundle with a norm on every complex fiber varying continuously and invariant under complex conjugation. Smoothness or semipositivity of the metric is an additional condition, and isometries must preserve both the algebraic bundle and its metrics.

Built on: Complex analytification.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [ArakelovGeometryAndAbelianHeightsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (narrower); [ArakelovGeometryAndAbelianHeights §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (narrower); [ArakelovGeometryAndAbelianHeights §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (narrower); [ArakelovGeometryAndAbelianHeights §1.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (narrower).  
Needed by 5 papers (checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Continuous hermitian algebraic line bundle (continuous conjugation-invariant metrics)
- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Hermitian line bundle (smooth metrics and étale descent on arithmetic stacks)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Hermitian line bundle (invertible O_K-module with conjugation-invariant archimedean norms)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Smooth hermitian line bundle (smooth conjugation-invariant metric on an arithmetic model)
- [Xinyi Yuan, Shou-Wu Zhang, *On the averaged Colmez conjecture*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p04): as Hermitian line bundle (smooth conjugation-invariant metrics, including descent on arithmetic stacks)

### Hermitian lattice

Fix a quadratic extension E/F with its involution and an involution-stable integral subring O_E with fraction field E, for example the ring of integers in the number-field or nonarchimedean local-field setting. In a finite-dimensional nondegenerate Hermitian E-space V, a Hermitian lattice is a finitely generated O_E-submodule Λ spanning V, and its Hermitian dual is {x∈V : h(x,Λ)⊆O_E}. Integrality means Λ⊆Λ∨ and self-duality means equality; duals formed using a trace or an additive character require those extra choices.

Built on: Unitary group.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [HermitianFormsAndLattices §4.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower); [HermitianFormsAndLattices §4.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Needed by 5 papers (checked and corrected):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Hermitian lattice (local integral lattices in Hermitian spaces, their duals and the self-dual condition)
- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Dual hermitian lattice (hermitian dual L-sharp); Integral hermitian lattice (integrality L contained in L-sharp)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Hermitian dual lattice (trace-dual and additive-character-dual lattices, with inverse different/conductor retained)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Hermitian lattice (arbitrary full O_F lattice in a hermitian space; integrality not assumed); Dual lattice (hermitian dual L^∨={x:h(x,L)⊂O_F})
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Hermitian lattice (projective O_K-lattices, perfect at p)

### Hodge determinant line bundle

Also: Hodge line bundle.  
For an abelian scheme A/S the Hodge determinant line is det(e*Ω¹_{A/S}), the top exterior power of invariant differentials. For a stable curve π:C→S it is det π_*ω_{C/S}, agreeing with the invariant-differential determinant of the corresponding semistable Jacobian model.

Built on: Abelian scheme; Relative dualizing sheaf of a curve; Semiabelian scheme; Stable curve.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [AbelianSchemesAndArithmeticModuli §A6.38](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower); [JacobianChallengePartII §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallengePartII) (narrower); [StableReductionPartII §5.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII) (narrower); [PELModuli §M6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower).  
Needed by 5 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Hodge line bundle (universal abelian scheme in a PEL moduli space)
- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Hodge determinant line bundle of a family of stable curves (stable curve family λ=det π_*ω)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Hodge bundle (determinant of invariant differentials of the smooth Néron model)
- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Determinant Hodge bundle (parallel-weight-one Hilbert Hodge line and its toroidal extension)
- [Peter Scholze, *On torsion in the cohomology of locally symmetric varieties*, Annals of Mathematics 182 (2015), 945–1066](https://annals.math.princeton.edu/wp-content/uploads/annals-v182-n3-p03-p.pdf): as Hodge line bundle (Siegel determinant, extension to minimal compactification and Hodge-type pullback)

### Hodge–Tate period map

For an infinite-p-level Shimura tower equipped with its Hodge–Tate G-filtration, the Hodge–Tate period map is the G(ℚ_p)-equivariant map to the flag variety of the relevant cocharacter type classifying that filtration. In PEL or Hodge-type realizations its value is obtained by transporting the Hodge–Tate filtration through a tensor- and polarization-compatible Tate-module trivialization. Extensions to compactifications require a separate construction.

Built on: Hodge–Tate filtration; Infinite-level modular curve; Isotropic flag variety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [HodgeTateAndCanonicalSubgroups §2.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower); [AutomorphicBundles §10.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicBundles) (narrower); [PerfectoidShimuraVarieties §1.27](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidShimuraVarieties) (narrower); [PerfectoidShimuraVarieties §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidShimuraVarieties) (wider).  
Needed by 5 papers (checked and corrected):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Hodge–Tate period map (infinite-level PEL Shimura varieties and compactifications)
- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Hodge–Tate period map (infinite-level modular curve)
- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Hodge–Tate period map (tensor-compatible Hodge-type Shimura variety)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Hodge–Tate period map (period map from a trivialized etale realization and the trace filtration of a period lattice)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Hodge–Tate period map (Genus-two perfectoid tower and toroidal-boundary extension)

### Hyodo–Kato cohomology

For a semistable log scheme over a perfect residue field k, Hyodo–Kato cohomology is its logarithmic crystalline (or log-rigid in the overconvergent version) cohomology over the standard log Witt base after inverting p. It carries Frobenius Φ and logarithmic monodromy N with NΦ=pΦN; geometric versions pass through semistable models over finite extensions and rescale N compatibly with ramification before extending to the maximal unramified coefficient field.

Built on: Semistable scheme; Crystalline cohomology; Rigid cohomology; (φ,N)-module.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [CrystallineCohomology §CR.6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower); [CrystallineCohomology §CR.6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower); [CohomologyComparisons §4.9a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CohomologyComparisons) (narrower); [ProetaleCohomologyOfPAdicCurvesAndTowers §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProetaleCohomologyOfPAdicCurvesAndTowers) (narrower).  
Needed by 5 papers (checked):

- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Hyodo–Kato cohomology (log-rigid and geometric Hyodo–Kato complexes with normalized monodromy)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Overconvergent Hyodo–Kato cohomology (overconvergent log-rigid cohomology with locally convex topology)
- [Pierre Colmez, Wiesława Nizioł, *Syntomic complexes and p-adic nearby cycles*, Inventiones Mathematicae (2017)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Hyodo–Kato cohomology (log-crystalline models and descended geometric dagger complexes over F^nr)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Hyodo–Kato cohomology (log-crystalline models and descended geometric dagger complexes over F^nr)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Hyodo–Kato cohomology (nonproper rigid curves; overconvergent analytic theory, descent and tower colimits)

### Ind-scheme

An ind-scheme is a functor represented as a filtered colimit of schemes, with transition maps and the topology or functor category specified. In the strict convention the transition maps are closed immersions, and ind-projective means that such a presentation can be chosen with projective terms.

Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [SheafTheoreticSmithTheory §3.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafTheoreticSmithTheory) (narrower).  
Needed by 5 papers (checked):

- [Mark Kisin, Georgios Pappas, *Integral models of Shimura varieties with parahoric level structure*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Ind-scheme (strict ind-projective affine Grassmannian)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Ind-scheme (closed-immersion system of Schubert-bounded Grassmannian pieces)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Ind-scheme (strict closed-immersion presentation; ind-proper variant)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Ind-scheme (closed-embedding presentations, ind-projective Grassmannians and bounded supports)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Ind-scheme (closed-immersion filtered presentations of the affine Grassmannian)

### Inertial type

Also: Galois type.  
For a nonarchimedean local field K and a coefficient field E, an inertial type is an isomorphism class of finite-dimensional continuous E-representations of I_K with open kernel that admit an extension to W_K. It is tame if wild inertia acts trivially; the coefficient characteristic is part of the datum, and characteristic-zero lifts of tame residual characters use Teichmüller representatives.

Built on: Inertia subgroup; Local Weil group.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [LocalGaloisDeformationRings §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (narrower); [LocalGaloisDeformationRings §3.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (narrower).  
Needed by 5 papers (checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Inertial type (rank n, including tame types and residual coefficient variants)
- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Inertial type (finite-image local Galois/Weil types, including tame types)
- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Inertial type (open-kernel inertia representation extending to the Weil group in a potentially crystalline condition)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Inertial type (tame GL_3 types with open inertia kernel)
- [Najmuddin Fakhruddin, Chandrashekhar Khare, Stefan Patrikis, *Lifting and automorphy of reducible mod p Galois representations over global fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Inertial type (G^0-conjugacy class of the inertia representation of a potentially semistable lift)

### Inner form

Also: Inner twist.  
Fix a separable closure kˢ of k and k-groups G and H. An inner twist is a kˢ-isomorphism ψ:G_{kˢ}→H_{kˢ} for which ψ⁻¹σ(ψ) is inner for every σ∈Gal(kˢ/k); H is an inner form when such a ψ exists, and the marking is retained modulo compatible k-isomorphisms and inner conjugation. For connected reductive G this gives an adjoint-valued descent cocycle, not a chosen G-valued cocycle; over a perfect field one may write k̄ instead of kˢ.

Built on: Reductive group scheme.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [EndoscopicTransferAndUnitaryTraceComparison §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Needed by 5 papers (checked and corrected):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Inner form (connected reductive group over a p-adic field; GL_m(D) for GL_n)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Inner form (identification with a quasi-split inner form)
- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Inner form of type A (adjoint inner type A: PGL_m(D), and restriction of scalars)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Inner form (general)
- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Inner twist (inner twists with their descent isomorphisms)

### Isobaric automorphic representation

An isobaric automorphic representation of GL_n is a Langlands sum π₁⊞⋯⊞π_r of cuspidal automorphic representations whose ranks sum to n. At each place its parameter or Langlands constituent is formed from the direct sum of the local inducing data, with any specified real twists included.

Built on: Cuspidal automorphic representation; Langlands quotient; Normalized parabolic induction.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [AutomorphicLFunctionsAndLocalFactors §AL.R.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower).  
Needed by 5 papers (checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Isobaric automorphic representation (GL_m over a number field)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Isobaric sum (Langlands sum of conjugate-self-dual cuspidal GL_n constituents)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Isobaric sum (sum of distinct unitary cuspidal GL blocks)
- [Patrick B. Allen, Frank Calegari, Ana Caraiani, Toby Gee, David Helm, Bao V. Le Hung, James Newton, Peter Scholze, Richard Taylor, Jack A. Thorne, *Potential automorphy over CM fields*, Annals of Mathematics 197 (2023), no. 3](https://annals.math.princeton.edu/2023/197-3/p02): as Isobaric automorphic representation (Langlands sum of cuspidal GL_n constituents)
- [George Boxer, Frank Calegari, Toby Gee, Vincent Pilloni, *Abelian surfaces over totally real fields are potentially modular*, arXiv:1812.09269](https://arxiv.org/abs/1812.09269): as Isobaric sum (isobaric sum of cuspidal GL_n constituents)

### Isocrystal with G-structure

Also: G-isocrystal.  
Let E be a p-adic field with residue field F_q, let k be a perfect field with a specified F_q-embedding, and put L_k=W_{O_E}(k)[1/π], with the E-linear q-Frobenius σ. An isocrystal with G-structure is an E-linear exact tensor functor Rep_E(G)→Isoc_E(k), equivalently a G-torsor over L_k with a Frobenius isomorphism. If its underlying torsor is trivialized it is represented by bσ with b∈G(L_k), modulo σ-conjugacy; L_k is the completed maximal unramified E only when k is the corresponding algebraic closure of F_q.

Built on: Frobenius module.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [BunGAndNewtonStrata §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata) (wider); [VStackSheavesAndLisseCategories §VS4.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (narrower).  
Needed by 5 papers (checked and corrected):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Isocrystal with G-structure (G/Q_p and algebraically closed residue field)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as G-isocrystal (exact faithful tensor functor Rep_E(G) to E-isocrystals)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Isocrystal with group structure (reductive G over a p-adic field)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as G-isocrystal (exact tensor functor for connected possibly nonreductive G)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Isocrystal with G-structure (pointwise G-isocrystals over perfect residue fields)

### Jacquet module

Also: Jacquet functor.  
For P=MN and a smooth representation V of a reductive nonarchimedean group, the unnormalized Jacquet module is V_N=V/span{nv-v:n in N,v in V}, with its induced M-action. The normalized Jacquet module is delta_P^(-1/2) tensor V_N, so the two conventions have the same vanishing but different M-actions.

Built on: Smooth representation; Parabolic modulus character.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [SmoothRepresentationsOfLocalGroups §SR.2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (wider).  
Needed by 5 papers (checked):

- [Colin J. Bushnell and Guy Henniart, *Higher ramification and the local Langlands correspondence*, Annals of Mathematics 185 (2017), no. 3](https://annals.math.princeton.edu/2017/185-3/p05): as Jacquet module (unnormalized GL_n coinvariants used to test supercuspidality)
- [Dan Ciubotaru, Michael Harris, *On the generalized Ramanujan and Arthur conjectures over function fields*, Annals of Mathematics 204 (2026), no. 2](https://annals.math.princeton.edu/2026/204-2/p03): as Jacquet module (normalized Jacquet functor for reductive local groups)
- [Gabriel Dospinescu, Arthur-César Le Bras, *Revêtements du demi-plan de Drinfeld et correspondance de Langlands p-adique*, Annals of Mathematics 186 (2017), no. 2](https://annals.math.princeton.edu/2017/186-2/p01): as Jacquet module (unnormalized upper-unipotent coinvariants for GL₂(Q_p))
- [Jaime Lust and Shaun Stevens, *On depth zero L-packets for classical groups*, Proceedings of the London Mathematical Society 121 (2020), 1083–1120](https://arxiv.org/abs/1611.08421): as Jacquet module (unnormalized Jacquet coinvariants and their normalized twist)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Jacquet module (GL₂ upper-unipotent coinvariants; only vanishing is used)

### Lift of a residual Galois representation

Also: Galois representation lift; Lift of a residual representation; Characteristic-zero lift.  
For a residual continuous homomorphism rho-bar:G_K→G(k) and a complete local coefficient algebra A with residue field extending k, a lift is a continuous homomorphism rho:G_K→G(A) whose reduction is identified with the scalar extension of rho-bar. A framed lift uses equality in the chosen frame, while an unframed lift retains an isomorphism class with its stated equivalence relation; a fixed-multiplier lift also has prescribed projection to G/G^der. The same definition applies to a global restricted-ramification Galois group and to integral coefficient rings O_E.

Built on: Galois representation; Residual representation; Multiplier of a Galois representation.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [PadicLocalLanglandsForGL2Qp §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (narrower); [LocalGaloisDeformationRings §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (narrower).  
Needed by 5 papers (checked):

- [Najmuddin Fakhruddin, Chandrashekhar Khare, Stefan Patrikis, *Lifting and automorphy of reducible mod p Galois representations over global fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Lift of a Galois representation (smooth group-valued O-prime lift with fixed multiplier and chosen frame)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (I)*, Inventiones mathematicae 178 (2009), 485–504](https://www.math.ucla.edu/~shekhar/papers/results.pdf): as Lift of a residual representation (GL_2(O_E) lift after coefficient enlargement, actual residual isomorphism)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (II)*, Inventiones mathematicae 178 (2009), 505–586](https://www.math.ucla.edu/~shekhar/papers/proofs.pdf): as Lift of a residual representation (GL_2(O_E) lift after coefficient enlargement, actual residual isomorphism)
- [Gebhard Böckle, Ashwin Iyengar, Vytautas Paškūnas, *On local Galois deformation rings*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Characteristic-zero lift (characteristic-zero lattice lift over a finite coefficient extension)
- [Alexander Merkurjev, Federico Scavia, *Galois representations modulo p that do not lift modulo p^2*, Journal of the American Mathematical Society (2026)](https://www.math.univ-paris13.fr/~scavia/): as Lift modulo p² (continuous lifts from GL_n(F_p) to GL_n(Z/p^2))

### Local theta lift

For a fixed smooth complex representation Ω of commuting nonarchimedean groups G and H and an irreducible admissible π of G, define Θ(π) by the universal maximal π-isotypic quotient Ω→π⊗Θ(π); Ω is the chosen oscillator representation in the classical case and the specified minimal representation in an exceptional case. Under this quotient, Hom_G(Ω,π) identifies with the full algebraic dual Θ(π)*, with H-action (h·f)(w)=f(Ω(h⁻¹)w); replacing this dual by its smooth part must be stated separately. When Θ(π) has finite length, its small lift is its maximal semisimple quotient, which is zero or irreducible in the applicable Howe-duality setting.

Built on: Weil representation; Admissible representation; Contragredient representation.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [MetaplecticAutomorphicForms §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [MetaplecticAutomorphicForms §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [ExceptionalThetaCorrespondencesForG2 §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExceptionalThetaCorrespondencesForG2) (narrower).  
Needed by 5 papers (checked and corrected):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Local theta lift (unitary lift realized as Hom_G(S(V^r),π), with the paper’s induced H-action)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Local theta lift (unitary dual pairs; small irreducible lift and restricted product of finite local lifts)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Theta lift (unitary dual pairs; small irreducible lift and restricted product of finite local lifts)
- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Local theta lift (oscillator lift from Mp to odd orthogonal groups, then restriction to SO)
- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Theta lift (exceptional dual pairs and a fixed minimal representation); Classical similitude theta lift (symplectic–orthogonal similitude correspondence with matching multipliers)

### Locally constant sheaf

Also: Local system; Lisse sheaf.  
A sheaf F on a site is locally constant if every object has a covering on whose members the restriction of F to the corresponding slice site is isomorphic to a constant sheaf, namely a sheafification of a constant presheaf. When the site has a terminal object, it suffices to impose this on a covering of that object; module-valued versions may separately require finite-type or finite-free constant values. Adic lisse coefficient systems are defined through compatible finite-level locally constant systems, rather than by treating the adic coefficient field as a discrete constant sheaf.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [EtaleCohomologyFoundations §F.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (same).  
Needed by 5 papers (checked and corrected):

- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Locally constant sheaf (étale torsion module sheaves with finitely generated stalks)
- [Kiran S. Kedlaya and Ruochuan Liu, *Relative p-adic Hodge theory: foundations*, Astérisque 371 (2015)](https://arxiv.org/abs/1301.0792): as Finite étale local system (finite etale sheaf of sets, F_p-vector spaces or p-primary groups)
- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Finite étale local system (finite étale F_p or p-primary coefficient sheaf)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Local system (finite free étale coefficient systems and compatible adic systems)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Étale local system (lisse finite-rank Qbar_ell-sheaves and group-valued variants)

### Loop group

Also: Positive loop group.  
For a group scheme G on a relative curve and a relative effective divisor D, the positive loop group is the sheaf of sections of G on the formal completion along D, and the loop group is the sheaf of sections on its punctured formal completion. In a trivial formal disk these are R to G(R[[t]]) and R to G(R((t))); analytic de Rham loops instead use the completed period rings at untilt divisors.

Built on: Formal completion; Cartier divisor.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [GeometricSatakeAndFusion §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower); [FormalConnectionsOpers §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers) (narrower); [SheafTheoreticSmithTheory §3.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafTheoreticSmithTheory) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Needed by 5 papers (checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Loop group (relative v-sheaf groups LG and L+G at finitely many divisors on the Fargues–Fontaine curve)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Loop group (GL_n loops in v+p for the Iwahori group scheme model; positive loops impose triangularity modulo v)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Loop group (algebraic formal loops and positive loops)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Loop group (Laurent-series loop functor); Positive loop group (power-series positive loop functor)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Mixed-characteristic loop group (Witt-vector loops, positive parahoric loops and length-m Witt truncations)

### Modular abelian variety

Also: Automorphic abelian variety.  
Relative to a specified automorphic correspondence, an abelian variety A/F is modular when its first cohomological Galois realization is isomorphic to the realization of the required automorphic data; the L-function formulation requires equality of its Hasse–Weil function with the corresponding automorphic function in arithmetic normalization. The group, degree-2dim(A) representation of its L-group, weight and cuspidality condition are part of the convention, and equivalence of the two formulations requires the appropriate compatibility theorems. For elliptic curves use classical weight two, and state separately any convention admitting CM curves without a cuspidal realization over the base field.

Built on: Automorphic Galois representation; Hasse–Weil L-function of an abelian variety; Automorphic L-function; Abelian scheme with complex multiplication.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [EllipticCurveModularity §R29.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurveModularity) (narrower); [EllipticCurveModularityImaginaryQuadratic §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurveModularityImaginaryQuadratic) (narrower).  
Needed by 5 papers (checked):

- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Modular abelian variety (Abelian surfaces over Q: cuspidal GL4 transfer of weight-two GSp4 data)
- [Christophe Breuil, Brian Conrad, Fred Diamond and Richard Taylor, *On the modularity of elliptic curves over Q: wild 3-adic exercises*, Journal of the American Mathematical Society 14 (2001), 843–939](https://www.ams.org/journals/jams/2001-14-04/S0894-0347-01-00370-8/): as Modular elliptic curve (Elliptic curves over Q: one Tate-module realization attached to a cuspidal eigenform)
- [Ana Caraiani and James Newton, *On the modularity of elliptic curves over imaginary quadratic fields*, arXiv:2301.10509](https://arxiv.org/abs/2301.10509): as Modular elliptic curve (Elliptic curves over F: CM, or dual Tate module of a cuspidal regular algebraic weight-zero GL2 representation)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (I)*, Inventiones mathematicae 178 (2009), 485–504](https://www.math.ucla.edu/~shekhar/papers/results.pdf): as Modular abelian variety (actual Q-quotient of J_1(N), not just an isogeny-class formulation)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Modular elliptic curve (modular elliptic curves over totally real fields)

### Odd Galois representation

For a finite-dimensional Galois representation over a field of characteristic different from two, call it odd in the general linear convention when at every real place the dimensions of the +1 and −1 eigenspaces of complex conjugation differ by at most one. For dimension two this is equivalent to determinant −1 at each such conjugation; complex places impose no condition. In positive characteristic the eigenspace condition is the definition, since a trace computed modulo p can lose the multiplicities.

Built on: Galois representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [ArithmeticGaloisRepresentations §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower); [ArithmeticGaloisDuality §R02.6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisDuality) (same); [GlobalGaloisDeformationsPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalGaloisDeformationsPartII) (narrower).  
Needed by 5 papers (checked):

- [Frank Calegari, David Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Inventiones Mathematicae (2018)](https://math.uchicago.edu/~fcale/research.html): as Odd Galois representation (GL_n in characteristic zero and residual odd characteristic)
- [Najmuddin Fakhruddin, Chandrashekhar Khare, Stefan Patrikis, *Lifting and automorphy of reducible mod p Galois representations over global fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Odd Galois representation (reductive-group adjoint fixed-space oddness; GL_2 determinant -1)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (I)*, Inventiones mathematicae 178 (2009), 485–504](https://www.math.ucla.edu/~shekhar/papers/results.pdf): as Odd representation (two-dimensional determinant oddness, including characteristic two)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (II)*, Inventiones mathematicae 178 (2009), 505–586](https://www.math.ucla.edu/~shekhar/papers/proofs.pdf): as Odd representation (two-dimensional determinant oddness, including characteristic two)
- [Kentaro Nakamura, *Zeta morphisms for rank two universal deformations*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Odd representation (two-dimensional representations of G_Q)

### Ordinary automorphic representation

Also: ι-ordinary automorphic representation.  
For an algebraic automorphic representation of GL_n and an identification ι:Qpbar→C, ι-ordinarity requires each component at v|p to be the generic constituent of normalized Borel induction from ordered characters χ_{v,i} whose slopes match the algebraic weight. With v_p(p)=1 and weight λ of the dual algebraic representation, the condition is v_p(ι⁻¹χ_{v,i}(ϖ_v))=(1/e_v)Σ_{τ:F_v→Qpbar}(λ_{ιτ,n+1−i}−(n−1)/2+i−1).

Built on: Generic representation; Local component of an automorphic representation; Normalized parabolic induction; Regular algebraic automorphic representation.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [PotentialAutomorphyInfrastructure §3.44](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialAutomorphyInfrastructure) (narrower); [OrdinaryAutomorphicFormsAndModularityLifting §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OrdinaryAutomorphicFormsAndModularityLifting) (narrower).  
Needed by 5 papers (checked):

- [James Newton, Jack A. Thorne, *Symmetric power functoriality for Hilbert modular forms*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.4): as Ordinary automorphic representation (GL_n, ordered p-adic slopes)
- [Patrick B. Allen, Frank Calegari, Ana Caraiani, Toby Gee, David Helm, Bao V. Le Hung, James Newton, Peter Scholze, Richard Taylor, Jack A. Thorne, *Potential automorphy over CM fields*, Annals of Mathematics 197 (2023), no. 3](https://annals.math.princeton.edu/2023/197-3/p02): as Ordinary automorphic representation (GL_n ordinary part at deep Iwahori level; lowest-weight-normalized unit U-eigenvalues)
- [George Boxer, Frank Calegari, Toby Gee, Vincent Pilloni, *Abelian surfaces over totally real fields are potentially modular*, arXiv:1812.09269](https://arxiv.org/abs/1812.09269): as Ordinary automorphic representation (GSp₄ weight (2,2), Iwahori unit eigenvalues)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Ordinary automorphic representation (iota-ordinary GL_n with weight-normalized unit U-eigenvalues)
- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Ordinary automorphic representation (nearly ordinary quaternionic GL_2 with specified ordinary line at split p-places)

### p-adic avatar of a Hecke character

The p-adic avatar of an algebraic Hecke character is the continuous p-adic idèle-class, or Galois, character obtained by transporting its algebraic values to Qpbar and replacing the infinity-type contribution by the corresponding p-adic embedding monomial. It agrees with the embedded ideal character on primes away from p and the conductor, with reciprocity and the principal-ideal sign convention fixed.

Built on: Ray class tower.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [AutomorphicGaloisRepresentationsPartII §AG2.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicGaloisRepresentationsPartII) (same); [IdelicReciprocityCountsAndCyclotomicClassGroups §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/IdelicReciprocityCountsAndCyclotomicClassGroups) (narrower).  
Needed by 5 papers (checked):

- [Guido Kings, Johannes Sprang, *Eisenstein–Kronecker classes, integrality of critical values of Hecke L-functions and p-adic interpolation*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.1): as p-adic avatar of a Hecke character (algebraic characters with conductor dividing p^∞f)
- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as p-adic avatar (CM character with Lubin–Tate torsion normalization)
- [Francesc Castella, Giada Grossi, Jaehoon Lee, Christopher Skinner, *On the anticyclotomic Iwasawa theory of rational elliptic curves at Eisenstein primes*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-2): as p-adic avatar (Anticyclotomic Hecke characters evaluated on Gamma)
- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Algebraic Hecke character (locally algebraic p-adic Hecke character of a CM field)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as p-adic avatar of a Hecke character (CM character avatar with fixed complex/p-adic comparison)

### PEL datum

A rational PEL datum consists of a finite-dimensional semisimple Q-algebra B with positive involution, a finite faithful B-module V with a nondegenerate alternating Q-valued form ψ satisfying ψ(bv,w)=ψ(v,b*w), and a compatible B-linear real complex structure J for which ψ(v,Jw) is symmetric positive definite. Its algebraic group consists of B-linear similitudes of ψ; it is not required to centralize J, which specifies the Hodge homomorphism. Integral variants add a star-stable order and stable lattice, with level, connectedness and determinant conditions specified for the intended moduli problem.

Built on: Positive involution; Similitude group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [PELModuli §M0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (same); [PELModuli §M0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (wider); [IgusaVarietiesAndTorsionConcentration §0.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IgusaVarietiesAndTorsionConcentration) (narrower); [HeckeStacksAndLocalShtukas §HS3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (narrower).  
Needed by 5 papers (checked and corrected):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as PEL datum (connected types A and C, unramified self-dual integral data at p)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as PEL Shimura datum (rational PEL Shimura datum with compatible Hodge homomorphism)
- [Stéphane Bijakowski, Vincent Pilloni, Benoît Stroh, *Classicité de formes modulaires surconvergentes*, Annals of Mathematics 183 (2016), no. 3](https://annals.math.princeton.edu/2016/183-3/p05): as PEL datum (PEL types A and C with an integral order and stable lattice)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as PEL datum (unitary integral PEL datum with perfect pairing and maximal order at p)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as PEL datum (local p-adic PEL data with self-dual periodic lattice chains and inverse μ convention)

### Pontryagin dual

For a Hausdorff locally compact abelian group A, its Pontryagin dual is Hom_cont(A,R/Z), with the compact-open topology and pointwise addition. For a complete DVR O with finite residue field, fraction field L, and L/O given the discrete topology, the coefficient-linear functor Hom_cont,O(−,L/O) exchanges discrete torsion O-modules and compact profinite O-modules with continuous O-action. Continuous group actions are transported by (g·f)(a)=f(g⁻¹a).

Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [PadicLocalLanglandsForGL2Qp §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (narrower); [SelmerIwasawaCohomology §2.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SelmerIwasawaCohomology) (narrower).  
Needed by 5 papers (checked and corrected):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Pontryagin dual (O_L-linear p-primary dual Hom_cont(W,L/O_L), with compact-open topology)
- [Frank Calegari, David Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Inventiones Mathematicae (2018)](https://math.uchicago.edu/~fcale/research.html): as O-linear Pontryagin dual (O-linear dual of localized arithmetic cohomology)
- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Pontryagin dual (O-linear dual of ordinary torsion coherent sections)
- [Francesc Castella, Giada Grossi, Jaehoon Lee, Christopher Skinner, *On the anticyclotomic Iwasawa theory of rational elliptic curves at Eisenstein primes*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-2): as Pontryagin dual (Z_p-linear dual with contragredient Iwasawa action)
- [Samit Dasgupta, Mahesh Kakde, *On the Brumer–Stark conjecture*, Annals of Mathematics 197 (2023), no. 1](https://annals.math.princeton.edu/2023/197-1/p05): as Pontryagin dual (finite abelian G-module; Q/Z-valued dual with contragredient G-action)

### Principal congruence subgroup

For an affine group scheme G over a ring R and ideal I, the principal congruence subgroup of level I is ker(G(R)→G(R/I)). In GL_d(Z_p) at level p^n, n≥1, it is 1+p^nM_d(Z_p).

Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [ReductiveGroupsPartII §RG2.0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [LocallyAnalyticDistributionsPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticDistributionsPartII) (narrower).  
Needed by 5 papers (checked):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Congruence subgroup, Borel and infinitesimal action (Γ(p^n)⊂GL₂(Z_p), with Borel and infinitesimal actions)
- [George Boxer, Vincent Pilloni, *Higher Hida theory for Siegel modular forms*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-1): as Principal congruence subgroup (Γ(N) in Sp_2g(Z), p divides N)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Principal congruence subgroup (kernel of reduction at a finite subscheme of a function-field curve)
- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Principal congruence subgroup (GL₂(O_K), K/Q_p unramified)
- [Samit Dasgupta, Mahesh Kakde, *On the Brumer–Stark conjecture*, Annals of Mathematics 197 (2023), no. 1](https://annals.math.princeton.edu/2023/197-1/p05): as Congruence S-unit group (G_m over O_(H,V): kernel of reduction at T; unrestricted H_T^times uses the semilocal ring at T)

### Proper adic morphism

In Huber’s analytic adic setting where the required fibre products exist (in particular for locally noetherian adic spaces), a morphism is proper if it is quasi-compact, locally of +weakly finite type, separated and universally closed. Equivalently in this setting it is quasi-compact and partially proper, where partial properness means locally of +weakly finite type, separated and universally specializing; the comparison with rigid properness applies in the corresponding classical rigid range.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [AdicSpacesPartII §R0.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (same); [AdicEtaleGeometry §A2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry) (narrower).  
Needed by 5 papers (checked and corrected):

- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Proper adic morphism (analytic adic spaces locally of finite type)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Proper analytic morphism (locally finite-type rigid/adic proper morphisms)
- [Ben Heuer, *A p-adic Simpson correspondence for smooth proper rigid varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Proper morphism (locally finite-type rigid spaces; partially proper and quasi-compact)
- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as Proper analytic morphism (locally finite-type rigid/adic spaces)
- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Proper morphism of rigid analytic spaces (rigid analytic properness, including the boundary condition)

### Proper pushforward of algebraic cycles

Also: Proper pushforward of cycles.  
For a proper map f and an integral cycle Z, put f_*[Z]=0 if dim f(Z)<dim Z, and otherwise put f_*[Z]=deg(Z/f(Z))[f(Z)], extending linearly. For schemes this degree is the generic function-field degree; for Deligne–Mumford stacks with rational coefficients it includes the generic stabilizer ratio, so a point has degree [k(x):k]/|Aut(x)|. The operation descends to Chow groups.

Built on: Algebraic cycle; Chow group; Deligne–Mumford stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [SchemeAndStackFoundations §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [VirtualFundamentalClassPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (same).  
Needed by 5 papers (checked):

- [Vivek Shende and Jacob Tsimerman, *Equidistribution in Bun_2(P^1)*, Duke Mathematical Journal (2017)](https://www.math.toronto.edu/jacobt/): as Pushforward of a divisor (finite maps of smooth curves: divisor pushforward with residue degrees)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Proper pushforward of algebraic cycles (rational cycles on DM stacks, including generic stabilizer weights)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Proper pushforward of cycles (Proper maps of Deligne–Mumford stacks, rational generic stabilizer degree, and proper-support cycles)
- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Proper pushforward of zero-cycles (proper pushforward on CH_0)
- [Yonatan Harpaz and Olivier Wittenberg, *Zéro-cycles sur les espaces homogènes et problème de Galois inverse*, Journal of the American Mathematical Society (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Norm on a Chow group (finite-extension norm on CH_0; complex-to-real norm at infinity)

### Quasi-polarization of a p-divisible group

Also: Quasi-polarization.  
A quasi-polarization of a p-divisible group G is a quasi-isogeny λ:G→G∨ which is antisymmetric under Cartier duality, λ∨=−λ, with the alternating convention imposed on the induced pairings when required at p=2. A principal quasi-polarization is an actual isomorphism, and extra endomorphism structures require the induced adjoint involution to equal the prescribed involution.

Built on: p-divisible group; Quasi-isogeny; Cartier dual.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [IgusaVarietiesAndTorsionConcentration §3.0b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IgusaVarietiesAndTorsionConcentration) (narrower).  
Needed by 5 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Quasi-polarization (PEL compatibility and principal alternating convention, including p=2)
- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Principal quasi-polarization (principal quasi-polarization in the strict O_F0-module category)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Polarization of a p-divisible group (integral alternating isogeny, compatible O_E action; principal or prescribed finite kernel)
- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Principal quasi-polarization (Principal antisymmetric isomorphism, with Rosati involution restricting to conjugation on O_F)
- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Quasi-polarization (anti-self-dual quasi-isogeny of a p-divisible group, principal when an isomorphism)

### Quasisyntomic ring

Also: Quasi-syntomic ring.  
A quasisyntomic ring is a p-complete ring with bounded p-primary torsion whose cotangent complex over Z_p has p-complete Tor amplitude in [−1,0]. A quasisyntomic map is p-completely flat with relative cotangent amplitude in [−1,0], and is a cover when additionally p-completely faithfully flat.

Built on: Adically completely flat algebra; Bounded primary torsion; Cotangent complex; Tor amplitude.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [DerivedDeRhamCohomology §1.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (same); [DerivedDeRhamCohomology §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (same).  
Needed by 5 papers (checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Quasisyntomic ring (p-complete rings and faithfully flat covers)
- [Johannes Anschütz, Arthur-César Le Bras, *Prismatic Dieudonné Theory*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Quasisyntomic ring (p-complete rings with bounded p-power torsion); Quasisyntomic morphism (relative quasisyntomic morphism)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Quasisyntomic ring (p-complete rings); Quasisyntomic morphism (relative quasisyntomic morphism); p-quasisyntomic ring (p-quasisyntomic rings without completeness)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Quasi-syntomic morphism (relative quasisyntomic maps and local scheme version)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Quasisyntomic morphism (relative morphisms and faithfully flat covers); Quasisyntomic ring (p-complete rings of bounded p-primary torsion)

### Quaternion algebra with maximal order

A quaternion algebra over a field is a central simple algebra of dimension four, split when isomorphic to M₂ and otherwise a division algebra. Over a number field its ramification set consists of places where the local algebra is division, and a maximal order is an integral lattice subring maximal among orders.

Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [QuaternionArithmetic §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuaternionArithmetic) (narrower); [QuaternionArithmetic §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuaternionArithmetic) (narrower).  
Needed by 5 papers (checked):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Quaternion algebra with specified ramification and maximal order (Q-algebra ramified exactly at p and infinity, and its local maximal order)
- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Maximal order (maximal O_F-order in a quaternion algebra and localizations)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Maximal order (unique maximal order in a local quaternion division algebra); Quaternion division algebra (quaternion division algebra over a p-adic field, invariant 1/2)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Quaternion division algebra (quaternion division algebra over a p-adic field, invariant 1/2)
- [Xinyi Yuan, Shou-Wu Zhang, *On the averaged Colmez conjecture*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p04): as Quaternion ramification (local ramification of coherent or incoherent quaternion data; finite reduced discriminant and its norm)

### Rapoport–Zink space

Fix a p-divisible framing object over a residue field, endomorphism/polarization or crystalline-tensor data, and an allowed Hodge type. The Rapoport–Zink functor on schemes with locally nilpotent uniformizer assigns isomorphism classes of deformations with those structures and a structure-compatible quasi-isogeny from their closed-fiber restriction to the framing object; its representing formal moduli space, when it exists, is the Rapoport–Zink space. The base reflex ring, height or similitude restriction, signature and any additional integral conditions are part of the moduli datum, and strict O-modules use relative duality.

Built on: p-divisible group; Quasi-isogeny; Adic formal scheme; Local Shimura datum; Crystalline Tate tensor; Relative Cartier dual.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [IgusaVarietiesAndTorsionConcentration §0.27](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IgusaVarietiesAndTorsionConcentration) (narrower); [HeckeStacksAndLocalShtukas §HS3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (narrower).  
Needed by 5 papers (checked):

- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Relative Rapoport–Zink space (relative ramified unitary exotic moduli with height-zero polarized framing)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Rapoport–Zink space (Hodge-type GSpin moduli with crystalline Tate tensors)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Unitary Rapoport–Zink space (unramified unitary signature (1,n−1), principal relative polarization)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Rapoport–Zink space (unpolarized p-divisible groups framed over an algebraically closed field); Drinfeld formal moduli space (Drinfeld special formal O_D-module datum, including height-zero component)
- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Unitary Rapoport–Zink space (Unitary signature (n-1,1), principal quasi-polarization, height-2n dimension-n groups and height-zero framing)

### Relative de Rham period sheaf

On the pro-étale site of a p-adic analytic space, the relative de Rham period sheaf B_dR⁺ is obtained on perfectoid affinoids by completing A_inf[1/p] along the kernel of its Fontaine map to the completed structure sheaf. It has filtration t^iB_dR⁺ and a localized version B_dR=B_dR⁺[1/t], compatible under restriction.

Built on: Perfectoid space; Pro-étale site; de Rham period ring.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [AInfCohomology §AI.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower); [PadicHodgeTheory §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheory) (same); [PadicHodgeTheory §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheory) (narrower).  
Needed by 5 papers (checked):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Relative de Rham period sheaf (period lifts over an infinite-level modular curve)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as De Rham period sheaf (Frobenius-shifted Fontaine map theta composed with phi^(-1), and O B_dR with connection)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Period sheaf (B_dR^+ and B_dR on perfectoid untilts with v-descent)
- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as De Rham period sheaf (structural O B_dR, its connection, saturated filtration and gr^0)
- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as de Rham period sheaf (nonstructural B_dR^+ and B_dR on the analytic pro-étale site); Structural de Rham period sheaf (structural O B_dR over a discretely valued ground field)

### Restricted-ramification Galois group

Also: Galois group unramified outside S; Galois group with restricted ramification.  
For a global field F and a specified set S of finite places, F_S is the maximal separable extension in a fixed separable closure unramified at every finite place outside S. The restricted-ramification Galois group G_(F,S)=Gal(F_S/F) carries its profinite quotient topology; any conditions at real places are stated separately.

Built on: Galois representation.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [ArithmeticGaloisDuality §R02.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisDuality) (narrower); [ArithmeticGaloisDuality §R02.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisDuality) (narrower).  
Needed by 5 papers (checked):

- [Ana Caraiani and James Newton, *On the modularity of elliptic curves over imaginary quadratic fields*, arXiv:2301.10509](https://arxiv.org/abs/2301.10509): as Restricted-ramification Galois group (Number field F and finite set T)
- [Najmuddin Fakhruddin, Chandrashekhar Khare, Stefan Patrikis, *Lifting and automorphy of reducible mod p Galois representations over global fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Galois group unramified outside a finite set (global fields with fixed finite ramification set)
- [Joaquín Rodrigues Jacinto and Chris Williams, *An introduction to p-adic L-functions*, arXiv:2309.15692](https://arxiv.org/abs/2309.15692): as Maximal abelian pro-p extension unramified outside a set (maximal abelian pro-p quotient over F_infinity-plus)
- [Melanie Matchett Wood (appendix with Philip Matchett Wood), *Nonabelian Cohen–Lenstra moments*, Duke Mathematical Journal (2019)](https://people.math.harvard.edu/~mmwood/Publications/): as Maximal unramified infinity-split extension (maximal extension unramified at finite places and completely split over infinity; nonabelian allowed)
- [Peter Scholze, *On torsion in the cohomology of locally symmetric varieties*, Annals of Mathematics 182 (2015), 945–1066](https://annals.math.princeton.edu/wp-content/uploads/annals-v182-n3-p03-p.pdf): as Galois group unramified outside a finite set (number field F, finite set S, maximal extension unramified outside S)

### Semiabelian scheme

A semiabelian scheme is a smooth separated commutative group scheme whose geometric fibers are extensions of abelian varieties by algebraic tori. In the constant toric-rank extension setting it fits into 1→T→G→A→1 over the base, with T a torus and A an abelian scheme.

Built on: Abelian scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [ArakelovGeometryAndAbelianHeights §2.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (same); [ShimuraCompactifications §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications) (same); [NeronModelsAndSemistableAbelianVarieties §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarieties) (narrower).  
Needed by 5 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Semiabelian scheme (extensions in toroidal boundary charts)
- [George Boxer, Vincent Pilloni, *Higher Hida theory for Siegel modular forms*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-1): as Semi-abelian scheme (toroidal degenerations with varying torus rank)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Semistable reduction (semistable reduction: the Néron identity model is fiberwise semiabelian)
- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Semiabelian scheme (Variable torus rank along the boundary)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Semiabelian scheme (variable toric rank along toroidal boundary)

### Serre weight

Also: Mod-p weight.  
For a reductive group with a fixed integral model over a local field of residue characteristic p, a Serre weight is an isomorphism class of irreducible representations of its finite reductive residue group over an algebraically closed characteristic-p field. It is inflated to the integral compact subgroup; for GL_n the weights are described by p-restricted highest weights across the residue embeddings with the usual central-character identifications.

Built on: Highest weight.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [ModpRepresentationsOfGL2OverLocalFields §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModpRepresentationsOfGL2OverLocalFields) (narrower); [CompletedCohomologyAndLocalGlobalCompatibility §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompletedCohomologyAndLocalGlobalCompatibility) (narrower); [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.5.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (narrower); [PadicLocalLanglandsForGL2Qp §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (narrower).  
Needed by 5 papers (checked):

- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Serre weight (GL₂(k) over a sufficiently large characteristic-p coefficient field)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Serre weight (products of GL_3 residue groups and p-restricted highest weights)
- [Frank Calegari, David Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Inventiones Mathematicae (2018)](https://math.uchicago.edu/~fcale/research.html): as Serre weight (The paper’s integer-weight convention and weight-two level N versus Np distinction)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (I)*, Inventiones mathematicae 178 (2009), 485–504](https://www.math.ucla.edu/~shekhar/papers/results.pdf): as Serre weight (original local Serre integer; k=2 or 4 at p=2, not weight-one refinement)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (II)*, Inventiones mathematicae 178 (2009), 505–586](https://www.math.ucla.edu/~shekhar/papers/proofs.pdf): as Serre weight (original local Serre integer; k=2 or 4 at p=2)

### Siegel Whittaker functional

Also: Siegel Fourier functional.  
For a section f_s of a Siegel degenerate principal series and a nonsingular parameter T in the dual of its abelian unipotent radical N, the Siegel Whittaker functional is W_T(f_s)=∫_N f_s(w n)ψ(−⟨T,n⟩) dn. The measure and Weyl representative w are fixed, and the integral is continued meromorphically when needed; in the unitary case N is the additive space of Hermitian matrices and ⟨T,b⟩=tr(Tb).

Built on: Normalized parabolic induction; Siegel parabolic subgroup.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [FunctionFieldArithmetic §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionFieldArithmetic) (narrower); [GrossZagierAndArithmeticHeights §6.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (narrower).  
Needed by 5 papers (checked):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Siegel Whittaker functional (unitary Hermitian parameter T, m=2r in doubling, with self-dual measure)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Whittaker coefficient of a Siegel section (unitary Siegel section, kernel ψ(−tr(Tb)), self-dual measure and meromorphic continuation)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Whittaker coefficient of a Siegel section (unitary Siegel section, kernel ψ(−tr(Tb)), self-dual measure and meromorphic continuation)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Local Whittaker function (orthogonal–symplectic series, w_n^(-1), kernel ψ(−tr(Tb)/2))
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Whittaker function (unitary series, w_n^(-1), kernel ψ(−tr(Tb)); derivative at s=0)

### Simple normal crossings divisor

Also: Strict normal crossings divisor; Simple normal crossing divisor; SNC divisor.  
A simple normal crossings divisor on a smooth variety is a reduced divisor with smooth irreducible components such that each intersection of distinct components is smooth of the expected codimension. Equivalently, locally in the étale topology it is cut out by a product of distinct members of a regular coordinate system, and the components have no self-intersections.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [SchemeAndStackFoundations §4.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 5 papers (checked):

- [Marco D’Addezio, *Parabolicity conjecture of F-isocrystals*, Annals of Mathematics 198 (2023), no. 2](https://annals.math.princeton.edu/2023/198-2/p03): as Simple normal crossings divisor (boundary divisor on a smooth compactification)
- [Uwe Jannsen, *Hasse principles for higher-dimensional fields*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p01): as Simple normal crossings divisor (general)
- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Simple normal crossing divisor (regular schemes and reduced support of an R-boundary)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Simple normal crossings divisor (support of a boundary on a regular scheme)
- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as Simple normal crossings divisor (regular schemes with reduced boundary)

### Simply connected central cover

Also: Simply connected cover of a semisimple group; Simply connected cover.  
A simply connected central cover of a semisimple group scheme G is a central isogeny G_sc→G whose source is semisimple and simply connected. Here simply connected means that every central isogeny onto G_sc from a semisimple group is an isomorphism; the cover is considered with its map to G and is unique up to unique compatible isomorphism in the usual reductive-group setting.

Built on: Central isogeny.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [ReductiveGroups §9D](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower).  
Needed by 5 papers (checked):

- [Vytautas Paškūnas and Julian Quast, *On local Galois deformation rings: generalised reductive groups*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Simply connected central cover (semisimple derived group over a coefficient DVR)
- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Simply connected cover (central simply connected cover of the derived semisimple group)
- [Anna Cadoret, Chun-Yin Hui, Akio Tamagawa, *Geometric monodromy — semisimplicity and maximality*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p05): as Simply connected cover (central covering isogeny of a semisimple group)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Simply connected cover (semisimple characteristic-zero group)
- [Ilya Khayutin, *Joint equidistribution of CM points*, Annals of Mathematics 189 (2019), no. 1](https://annals.math.princeton.edu/2019/189-1/p04): as Simply connected cover (B¹→PB× and the image on adelic points)

### Smooth vector

A smooth vector of a Lie-group representation is a vector whose orbit map is infinitely differentiable. For a totally disconnected group the analogous condition is that the orbit map be locally constant, equivalently that its stabilizer be open.

Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [SmoothRepresentationsOfLocalGroups §SR.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower); [SmoothRepresentationsOfLocalGroupsPartII §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroupsPartII) (narrower); [AutomorphicFormsOnReductiveGroups §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower); [SmoothBanachRepresentations §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SmoothBanachRepresentations) (narrower).  
Needed by 5 papers (checked):

- [James Newton, Jack A. Thorne, *Symmetric power functoriality for Hilbert modular forms*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.4): as Smooth vector (real Lie groups and nonarchimedean local groups)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Smooth Galois-equivariant Hom (smooth vectors in continuous Hom_Qp(V,B_st) under conjugation by G_K; pointwise topology)
- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Adelic smooth function (right-regular functions on adelic groups and quotients)
- [George Boxer, Frank Calegari, Toby Gee, *Cuspidal cohomology classes for GL_n(Z)*, Journal of the American Mathematical Society (2025)](https://math.uchicago.edu/~fcale/research.html): as Smooth vector (adelic GL_n: smooth at infinity and open compact stabilizer finitely)
- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Smooth vector (archimedean derived action and nonarchimedean open stabilizers)

### Stable Faltings height

After a finite extension K′ where an abelian variety has semistable reduction, its stable Faltings height is the degree of the Hodge determinant of its semistable Néron identity model, using the Faltings metric at archimedean places. Divide its arithmetic degree by [K′:Q] for number fields, or its degree over the constant field by [K′:K] for function fields; the height of a curve is that of its Jacobian.

Built on: Arithmetic degree; Arithmetic model; Faltings metric; Hodge determinant line bundle; Semiabelian scheme.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [ArakelovGeometryAndAbelianHeights §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (narrower); [ArakelovGeometryAndAbelianHeightsPartII §13.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (narrower).  
Needed by 5 papers (in doubt):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Stable Faltings height (curves via their Jacobians, over number and function fields)
- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Faltings height (CM abelian variety; squared norm |integral α∧bar α|)
- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Faltings height (elliptic curves, semistable Néron model and normalized L² metric)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Faltings height (normalized arithmetic Hodge degree after semistable extension; metric constant unspecified)
- [Xinyi Yuan, Shou-Wu Zhang, *On the averaged Colmez conjecture*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p04): as Faltings height (CM abelian variety after good-reduction base change; squared norm (2pi)^(-g) times the absolute integral)

### Symmetric line bundle

A line bundle L on an abelian scheme A is symmetric if pullback by inversion satisfies [−1]^*L≅L. The existence of such an isomorphism is the condition; a chosen normalized symmetry, rigidification or ampleness is extra data.

Built on: Abelian scheme.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [AbelianSchemesAndArithmeticModuli §A1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower).  
Needed by 5 papers (checked):

- [Vesselin Dimitrov, Ziyang Gao, Philipp Habegger, *Uniformity in Mordell–Lang for curves*, Annals of Mathematics 194 (2021), no. 1](https://annals.math.princeton.edu/2021/194-1/p04): as Symmetric line bundle (symmetric ample line bundles and their powers for projective embeddings)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Symmetric line bundle (ample symmetrization L tensor [-1]^*L on an abelian variety)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Symmetric line bundle (abelian varieties and fiberwise symmetric line bundles in a family)
- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Symmetric line bundle (line bundle on an abelian variety used for quadratic heights)
- [Junyi Xie, Xinyi Yuan, *Geometric Bogomolov conjecture in arbitrary characteristics*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/229-2): as Symmetric line bundle (symmetric ample line bundles without a chosen symmetry isomorphism)

### Tamagawa measure

For a smooth connected linear algebraic group over a global field, Tamagawa measure is the adelic Haar measure obtained from a nonzero invariant top differential form using the fixed global-field normalization and the prescribed local convergence factors together with their global normalization. The product formula makes it independent of rescaling the form by a nonzero element of the global field. Extending this terminology to nonsmooth or disconnected group schemes requires additional conventions.

Built on: Adelic point group.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [AdelicAlgebraicGroups §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower); [OrbitMeasuresOnAdelicGroups §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/OrbitMeasuresOnAdelicGroups) (narrower).  
Needed by 5 papers (checked and corrected):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Tamagawa measure (global unitary periods and Petersson norms)
- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Tamagawa measure (Gross convergence factors including global leading Laurent coefficient)
- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Tamagawa measure (Gross factors and all archimedean factors)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Tamagawa measure (global Tamagawa normalization with specified finite local volumes)
- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Tamagawa measure (canonical adelic measures for G and H)

### Top self-intersection number

Also: Self-intersection number.  
For a line bundle L on a projective pure n-dimensional variety X over a field, its top self-intersection is the degree of c1(L)^n capped with the fundamental cycle of X. It equals n! times the coefficient of m^n in the polynomial chi(X,L^m), including when that coefficient is zero and the polynomial has lower degree. It depends only on the numerical equivalence class, hence also is invariant under algebraic equivalence.

Built on: Intersection number of line bundles; Néron–Severi group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [CyclotomicClassGroupsAndStickelberger §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CyclotomicClassGroupsAndStickelberger) (wider); [SchemeAndStackFoundations §5.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 5 papers (checked and corrected):

- [Brian Lawrence, Will Sawin, *The Shafarevich conjecture for hypersurfaces in abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.1): as Self-intersection number (Néron–Severi classes on abelian varieties)
- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Degree of a projective variety (degree in a fixed projective embedding, O(1)^dim)
- [Jerson Caro, Hector Pasten, *A Chabauty–Coleman bound for surfaces*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-3): as First Chern number (canonical self-intersection K_X² on a smooth projective surface)
- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Top self-intersection number (algebraic varieties and holomorphic line bundles on compact complex manifolds)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Degree with respect to a line bundle (degree of a subvariety; sum over distinct reduced components when dimensions differ)

### Tor amplitude

A complex M of A-modules has Tor amplitude in [a,b] if H^i(M⊗ᴸ_A N)=0 for i outside [a,b] for every discrete A-module N. Its p-complete Tor amplitude is tested after derived reduction modulo p, as a complex over A/p.

Built on: Derived category; Derived tensor product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [DerivedModuleAlgebra §1.E.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (same); [DerivedModuleAlgebra §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (wider); [SchemeKTheoryOperations §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperations) (wider).  
Needed by 5 papers (checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Tor amplitude (ordinary and p-complete intervals)
- [Johannes Anschütz, Arthur-César Le Bras, *Prismatic Dieudonné Theory*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as p-complete Tor-amplitude (p-complete amplitude tested on discrete A/p-modules)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as p-complete Tor-amplitude (p-complete amplitude)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Tor amplitude (ordinary and p-complete Tor amplitude)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Tor-amplitude (cochain degrees [0,1] tested by derived tensor)

### Torus embedding

Also: Toric embedding.  
Over a field, a torus embedding is a normal separated variety with a specified dense open torus and an extension of its translation action. For a split torus with character lattice M, strongly convex rational polyhedral cones in the real cocharacter space give the charts Spec R[sigma-dual intersect M], and a fan glues them to a relative toric scheme; over arbitrary R the total scheme need not be normal. A torsor under that torus gives the corresponding twisted embedding by descent, with the torsor as its dense open part.

Built on: Rational polyhedral fan.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [ShimuraCompactifications §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications) (narrower); [ShimuraCompactifications §0.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications) (narrower); [TropicalAndBerkovichArithmetic §4.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower).  
Needed by 5 papers (checked and corrected):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Torus embedding (toric charts and embeddings of torus torsors)
- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Toric variety (smooth projective split toric variety from a fan)
- [George Boxer, Vincent Pilloni, *Higher Hida theory for Siegel modular forms*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-1): as Torus embedding (split torus embeddings and relative torsors)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Torus embedding (relative torus-torsor embeddings at Shimura boundary)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Toric embedding (relative integral toric charts and twists by torus torsors)

### Unramified character of a local torus

Also: Unramified local character.  
A smooth character of T(K), for a torus over a nonarchimedean local field, is unramified in the maximal-compact convention if it is trivial on T(K)_c, the maximal compact subgroup. It thus factors through T(K)/T(K)_c; for a split torus valuation identifies this quotient with X_*(T), so such complex characters are points of the dual torus.

Built on: Local field.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [SmoothRepresentationsOfLocalGroups §SR.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 5 papers (checked):

- [Dan Ciubotaru, Michael Harris, *On the generalized Ramanujan and Arthur conjectures over function fields*, Annals of Mathematics 204 (2026), no. 2](https://annals.math.princeton.edu/2026/204-2/p03): as Unramified character (characters parametrizing spherical principal series)
- [Wee Teck Gan, Michael Harris, Will Sawin, Raphaël Beuzart-Plessis, *Local parameters of supercuspidal representations*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Unramified character (general reductive local group; trivial on subgroup generated by compact open subgroups)
- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Unramified character (characters of general Levi groups; real positive exponents)
- [Jaime Lust and Shaun Stevens, *On depth zero L-packets for classical groups*, Proceedings of the London Mathematical Society 121 (2020), 1083–1120](https://arxiv.org/abs/1611.08421): as Unramified character (characters of reductive local groups trivial on the subgroup generated by compact subgroups)
- [David Treumann and Akshay Venkatesh, *Functoriality, Smith theory, and the Brauer homomorphism*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p04): as Unramified character of a torus (torus characters valued in a characteristic-p coefficient field)

### Untilt of a perfectoid space

Also: Untilting.  
For a characteristic-p perfectoid space S, an untilt over a chosen nonarchimedean base E is a perfectoid E-space Ssharp together with an isomorphism (Ssharp)^flat to S, where the tilt is formed affinoid locally and glued. Isomorphisms of untilts must respect this identification; quotienting by Frobenius gives a further equivalence relation only when explicitly requested.

Built on: Perfectoid space; Tilt of a perfectoid field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [PerfectoidSpaces §P1.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower); [DiamondsAndVStacks §D6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (same).  
Needed by 5 papers (checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Untilting (perfectoid F_q-base and untilts over the local coefficient field E)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Tilt and untilt (mixed-characteristic untilt over F and its characteristic-p tilt)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Tilting (geometric tilting and untilting of perfectoid spaces)
- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Untilting (untilt over the local reflex field)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Untilting (general)

### Weil number

For q>1 a prime power and an integer w, a q-Weil number of weight w is a nonzero algebraic number α such that every complex embedding has absolute value q^(w/2). In the convention here no algebraic-integrality condition is included; a Weil integer additionally requires α to be an algebraic integer.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [DeligneWeightsAndPurity §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (wider); [ArithmeticGaloisRepresentations §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (wider); [AbelianSchemesAndArithmeticModuliPartII §F0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuliPartII) (narrower); [CurvesOverFiniteFields §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CurvesOverFiniteFields) (narrower); [ReductiveGroupsPartIII §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartIII) (narrower).  
Needed by 5 papers (checked):

- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Weil number (weight w, without an algebraic-integrality requirement)
- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Weil number (integer weight, without an algebraic-integrality requirement)
- [Dan Ciubotaru, Michael Harris, *On the generalized Ramanujan and Arthur conjectures over function fields*, Annals of Mathematics 204 (2026), no. 2](https://annals.math.princeton.edu/2026/204-2/p03): as Weil number (nonintegral algebraic Weil numbers of arbitrary integer weight)
- [Wee Teck Gan, Michael Harris, Will Sawin, Raphaël Beuzart-Plessis, *Local parameters of supercuspidal representations*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Weil number (arbitrary weights, without algebraic-integrality requirement)
- [Hongjie Yu, *Comptage des systèmes locaux ℓ-adiques sur une courbe*, Annals of Mathematics 197 (2023), no. 2](https://annals.math.princeton.edu/2023/197-2/p01): as Weil integer (integral q-Weil numbers of weight one)

### Étale (φ,Γ)-module

A (φ,Γ)-module over a Robba ring is étale if it descends to a module over the bounded ring with a stable integral lattice on which the Frobenius linearization is invertible. This is the slope-zero condition in the field-coefficient theory; D_rig(V) denotes the étale overconvergent module attached to a continuous p-adic Galois representation.

Built on: (φ,Γ)-module.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [PhiGammaModulesAndIwasawaCohomology §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PhiGammaModulesAndIwasawaCohomology) (narrower).  
Needed by 5 papers (checked):

- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Étale (phi,Gamma)-module (Robba realization D_rig of a p-adic Galois representation)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Étale (φ,Γ)-module (finite-projective integral cyclotomic families with continuous Γ-action)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Étale (φ,Γ)-module (finite free modules over the cyclotomic field E_L)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Étale (phi,Gamma)-module (integral, torsion and coefficient-family cyclotomic modules)
- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Étale (φ,Γ)-module (slope-zero modules over the Robba ring); Robba module of a Galois representation (associated overconvergent Robba module D_rig†(V))

### Étale cycle class map

Also: Etale cycle class.  
For a smooth variety X and ℓ invertible on its base, the étale cycle class map sends a codimension-r algebraic cycle to its degree-2r étale cohomology class with twist r, using the local purity/Gysin fundamental class of each integral component. These classes descend through rational equivalence to CH^r(X), and continuous ℓ-adic and rational maps are obtained by compatible passage through finite coefficients.

Built on: Étale cohomology of an adic space; Étale Tate twist.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [EtaleDualityAndPerverseSheaves §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [EtaleDualityAndPerverseSheaves §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [EtaleCohomologyFoundations §0.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [MotivesAndAlgebraicCycles §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower); [MotivesAndAlgebraicCycles §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Needed by 5 papers (checked):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Etale cycle class (absolute p-adic cycle class before Hochschild–Serre projection)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Cohomological cycle class (codimension-r cycle classes, arithmetic and geometric ℓ-adic, supported and de Rham realizations)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Cycle class map (codimension-r cycle classes, arithmetic and geometric ℓ-adic, supported and de Rham realizations)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Étale cycle class (proper cycles on smooth DM stacks giving compactly supported classes)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Étale cycle class (Proper r-cycles on smooth 2r-dimensional Deligne–Mumford stacks, valued in H_c^(2r)(-,Qellbar(r)))

### Abel–Jacobi morphism

Let C→S be a smooth proper curve with geometrically connected fibres, and let α be an actual line bundle of constant relative degree d. The morphism C→Pic⁰(C/S) sends a T-point x to [O_{C_T}(dΓ_x)⊗α_T⁻¹]; for a relative effective Cartier divisor D of degree d, the translated Abel map sends D to [O(D)⊗α_T⁻¹].

Built on: Jacobian scheme; Smooth projective relative curve.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [JacobianChallengePartII §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallengePartII) (narrower); [JacobianChallenge §F.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallenge) (narrower); [SchemeAndStackFoundations §3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [RelativeJacobiansAndIntegralCurveModels §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeJacobiansAndIntegralCurveModels) (narrower).  
Needed by 4 papers (checked and corrected):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Abel–Jacobi morphism with a line-bundle base point (line-bundle base point of degree d, including d=2g−2)
- [Vesselin Dimitrov, Ziyang Gao, Philipp Habegger, *Uniformity in Mordell–Lang for curves*, Annals of Mathematics 194 (2021), no. 1](https://annals.math.princeton.edu/2021/194-1/p04): as Abel–Jacobi map (P↦O(P−P_0) after the field extension defining P_0)
- [Jennifer S. Balakrishnan, Netan Dogra, J. Steffen Müller, Jan Tuitman and Jan Vonk, *Explicit Chabauty–Kim for the split Cartan modular curve of level 13*, Annals of Mathematics 189 (2019)](https://arxiv.org/abs/1711.05846): as Abel–Jacobi map (pointed curve x↦O(x−b), also composed with the p-adic abelian logarithm)
- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Abel–Jacobi map (degree-one base divisor P; x maps to O(x-P))

### Adjoint representation

The adjoint representation of an algebraic or Lie group G is its action on Lie(G) obtained by differentiating conjugation. For a linear representation ρ:G→GL(V), pullback of this action is g·T=ρ(g)Tρ(g)⁻¹ on End(V); the invariant trace-zero subspace defines ad⁰ρ.

Built on: Lie algebra of a group scheme.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [ReductiveGroups §Layer 2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower); [ArithmeticGaloisRepresentations §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower).  
Needed by 4 papers (checked):

- [Patrick B. Allen, Frank Calegari, Ana Caraiani, Toby Gee, David Helm, Bao V. Le Hung, James Newton, Peter Scholze, Richard Taylor, Jack A. Thorne, *Potential automorphy over CM fields*, Annals of Mathematics 197 (2023), no. 3](https://annals.math.princeton.edu/2023/197-3/p02): as Adjoint representation (general)
- [Frank Calegari, David Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Inventiones Mathematicae (2018)](https://math.uchicago.edu/~fcale/research.html): as Adjoint representation (Conjugation on End and its trace-zero subrepresentation)
- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Adjoint symplectic representation (Conjugation on sp_4, rank ten; adjoint of PGSp4, not trace-zero End of rank fifteen)
- [Najmuddin Fakhruddin, Chandrashekhar Khare, Stefan Patrikis, *Lifting and automorphy of reducible mod p Galois representations over global fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Adjoint Galois module (Lie(G^der) with Ad rho-bar, restricted to F_p)

### Affine Grassmannian

For a reductive group G over a field, its affine Grassmannian Gr_G is the fpqc sheafification of A↦G(A((t)))/G(A[[t]]). Equivalently it classifies G-torsors on the formal disc with a trivialization on the punctured disc; it is represented by an ind-scheme and has the positive-loop orbit stratification.

Built on: Loop group; Ind-scheme.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [SheafTheoreticSmithTheory §3.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafTheoreticSmithTheory) (narrower); [GeometricSatakeAndFusion §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower); [GeometricSatakeAndFusion §0.29](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower); [GlobalShtukasAndFunctionFieldLanglands §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower).  
Needed by 4 papers (checked):

- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Affine Grassmannian (fpqc quotient of loops by positive loops for a reductive group)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Affine Grassmannian (relative B_dR^+ affine Grassmannian and multiple legs)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Affine Grassmannian (fpqc loop quotient, ind-projective for reductive G)
- [Gebhard Böckle, Michael Harris, Chandrashekhar Khare, Jack A. Thorne, *Ĝ-local systems on smooth projective curves are potentially automorphic*, Acta Mathematica (2019)](https://www.maths.cam.ac.uk/person/jat58?page=2): as Affine Grassmannian (split group, including moving multi-point Beilinson–Drinfeld Grassmannians)

### Algebraic normalizer quotient

For an algebraic subgroup J of H, the normalizer N_H(J) represents elements whose conjugation preserves J after base change. The algebraic quotient N_H(J)/J is the group quotient as a group scheme or algebraic group, when representable.

Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [ReductiveGroups §Layer 3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower); [HorosphericalHomogeneousSpaces §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HorosphericalHomogeneousSpaces) (narrower).  
Needed by 4 papers (checked):

- [Uri Bader, David Fisher, Nicholas Miller, Matthew Stover, *Arithmeticity, superrigidity, and totally geodesic submanifolds*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.4): as Algebraic normalizer quotient (N_H(J)/J over a local field)
- [Manjul Bhargava, Benedict H. Gross, Xiaoheng Wang, appendix by Tim Dokchitser and Vladimir Dokchitser, *A positive proportion of locally soluble hyperelliptic curves over Q have no point over any odd degree extension*, Journal of the American Mathematical Society (2017)](https://collaborate.princeton.edu/en/publications/a-positive-proportion-of-locally-soluble-hyperelliptic-curves-ove/): as Group scheme quotient (general fppf quotient H/N by a normal subgroup scheme)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Weyl group (absolute Weyl group N_G(T)/T for a geometric maximal torus)
- [Rodolphe Richard, Andrei Yafaev, *Generalised André-Pink-Zannier conjecture for Shimura varieties of Abelian type*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__141_/): as Adjoint group (adjoint quotient G/Z(G) of a connected reductive group)

### Almost simple algebraic group

Also: Almost k-simple group; Simple algebraic group; k-simple algebraic group.  
A connected semisimple k-group is almost k-simple if it is nontrivial and has no nontrivial proper connected normal k-subgroup of positive dimension. This permits finite central normal subgroups; absolute almost simplicity asks for the same condition after algebraic closure, and an adjoint almost simple group is often called simple.

Built on: Semisimple group scheme.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [ReductiveGroupsPartII §RG2.4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Needed by 4 papers (checked):

- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Almost simple algebraic group (Q-simple adjoint factors in a Shimura datum)
- [Christian Klevdal, Stefan Patrikis, *Compatibility of canonical ℓ-adic local systems on adjoint Shimura varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/242-1): as Simple algebraic group (Q-simple factors; not necessarily absolutely simple)
- [Xuhua He, *Cordial elements and dimensions of affine Deligne–Lusztig varieties*, Forum of Mathematics, Pi (2021)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A0F34FDF4105CBC68BD961812700E85E): as Simple algebraic group (F-simple semisimple groups; finite central normal subgroups allowed)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Simple algebraic group (Q-simple adjoint group; absolute simplicity not required)

### Arithmetic intersection number

On a regular projective flat arithmetic variety X over O_K, of absolute dimension d and with smooth generic fibre, the unnormalized intersection of d smooth conjugation-compatible hermitian line bundles is the arithmetic degree of the product of their first arithmetic Chern classes. With Green function −log‖s‖², its recursion subtracts the sum over embeddings K→C of the integrals of log‖s‖ against the remaining Chern forms, while finite contributions use lengths and log #κ(𝔭). On singular projective flat models the line-bundle intersection is defined by Cartier-divisor actions or an equivalent extension construction, rather than assuming an unrestricted arithmetic Chow ring product.

Built on: Arithmetic Cartier divisor; Arithmetic degree; First Chern form; Intersection number of line bundles.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [HeightsRationalPointsAndObstructions §5.17a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (wider); [HeightsRationalPointsAndObstructions §5.17b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (wider); [GrossZagierAndArithmeticHeights §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (narrower).  
Needed by 4 papers (checked and corrected):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Arithmetic intersection number (continuous integrable extensions of smooth model intersections)
- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Intersection product (Gillet–Soulé product and degree for arithmetic cycles of complementary codimensions)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Arithmetic intersection number (metrized line bundles on proper arithmetic models, recursive section convention)
- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Arithmetic intersection number (local derived intersection: alternating O_breveF-lengths, without log q)

### Asai L-function

For an automorphic representation π of GL_n(A_E) and a quadratic extension of global fields E/F, define L(s,π,As±) as the product of the local factors of the signed tensor-induction parameters, including the archimedean factors when taking the completed function. The Asai representations of (GL_n(C)×GL_n(C))⋊Gal(E/F) act on V⊗V by (g,h)↦g⊗h and send the order-two semidirect-product generator to the factor swap or its negative. Composing with the actual local parameters gives the two choices, which differ by the quadratic character of E/F.

Built on: Automorphic L-function; Local Langlands parameter.  
Tau Ceti roadmaps: no roadmap defines it. Places: [TwistedAutomorphicDescents §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TwistedAutomorphicDescents); [GanGrossPrasadUnitaryGroups §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups); [EndoscopicTransferAndUnitaryTraceComparison §11.0h](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison).  
Needed by 4 papers (checked and corrected):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Asai L-function (quadratic extension and sign (−1)^m)
- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Asai L-function (completed Asai plus/minus factors; Hermitian sign (-1)^(d+1))
- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Asai L-function (completed tensor-induction L-function with sign (-1)^(n+1))
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Asai L-function (plus and minus tensor-induction signs)

### Bernstein center

The Bernstein center of the category of smooth representations of a locally profinite group H over Lambda is the ring of natural endomorphisms of its identity functor. In the derived convention take degree-zero natural endomorphisms of the identity on the enhanced derived category, with the chosen coefficient and smoothness conditions fixed.

Built on: Smooth representation; Derived infinity-category; Compact induction.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [SmoothRepresentationsOfLocalGroups §SR.0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower); [SmoothRepresentationsOfLocalGroups §SR.1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 4 papers (checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Bernstein center (derived smooth Lambda-representations, described using centers of compact-induction endomorphism algebras)
- [Gal Dor, *Exotic Monoidal Structures and Abstractly Automorphic Representations for GL(2)*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Bernstein center (smooth complex representations, and the finite-component-support nonunital variant)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Bernstein center (smooth characteristic-p representations of local groups)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Bernstein center (categorical center and essentially compact invariant distribution realization)

### Bernstein inertial equivalence class

Also: Inertial equivalence class; Bernstein inertial class.  
A supercuspidal pair for a reductive local group G is a Levi subgroup M together with an irreducible supercuspidal representation sigma of M(F). Two pairs are inertially equivalent if one is G(F)-conjugate to the other after twisting its representation by an unramified character of the Levi; their equivalence class is a Bernstein inertial class.

Built on: Supercuspidal representation; Levi quotient; Unramified character of a local torus.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [SmoothRepresentationsOfLocalGroups §SR.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 4 papers (checked):

- [Wee Teck Gan, Michael Harris, Will Sawin, Raphaël Beuzart-Plessis, *Local parameters of supercuspidal representations*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Inertial equivalence class (supercuspidal pair (H,sigma) in H itself)
- [Jaime Lust and Shaun Stevens, *On depth zero L-packets for classical groups*, Proceedings of the London Mathematical Society 121 (2020), 1083–1120](https://arxiv.org/abs/1611.08421): as Inertial equivalence (cuspidal pairs modulo conjugacy and unramified twists)
- [Jessica Fintzen, *Types for tame p-adic groups*, Annals of Mathematics 193 (2021), no. 1](https://annals.math.princeton.edu/2021/193-1/p04): as Inertial equivalence class (general)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Inertial equivalence (complex supercuspidal pairs and their conjugates and unramified twists)

### Brauer–Manin obstruction

For a proper variety X over a global field K, the Brauer–Manin set consists of adelic points (P_v) for which Σ_v inv_v(α(P_v))=0 for every α∈Br′(X), using the local invariant maps to Q/Z. A Brauer–Manin obstruction to the Hasse principle occurs when X has adelic points but this orthogonal set is empty.

Built on: Cohomological Brauer group; Adelic point group; Hasse principle.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [HeightsRationalPointsAndObstructions §2.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower); [InverseGaloisAndArithmeticFundamentalGroups §IG.4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (narrower).  
Needed by 4 papers (checked):

- [Manjul Bhargava, Benedict H. Gross, Xiaoheng Wang, appendix by Tim Dokchitser and Vladimir Dokchitser, *A positive proportion of locally soluble hyperelliptic curves over Q have no point over any odd degree extension*, Journal of the American Mathematical Society (2017)](https://collaborate.princeton.edu/en/publications/a-positive-proportion-of-locally-soluble-hyperelliptic-curves-ove/): as Brauer–Manin obstruction (proper Q-varieties and the full cohomological Brauer group)
- [Martin Bright, Rachel Newton, *Evaluating the wild Brauer group*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-2): as Brauer–Manin pairing (Brauer–Manin pairing and obstruction to weak approximation)
- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Brauer–Manin set (full Brauer-orthogonal adelic set)
- [Yonatan Harpaz and Olivier Wittenberg, *Zéro-cycles sur les espaces homogènes et problème de Galois inverse*, Journal of the American Mathematical Society (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Brauer–Manin set (orthogonality to a subgroup B, including the unramified Brauer group)

### Cohomological Brauer group

Also: Brauer group.  
For a scheme X, Br′(X) is the torsion subgroup of H²_et(X,G_m). An Azumaya algebra defines a class in H²_et(X,G_m); it is torsion when its degrees have a common bound, in particular on a quasi-compact or connected scheme, but need not be torsion on an arbitrary disconnected scheme. Over a field this identifies the central-simple-algebra Brauer group with Br′, whereas equality for general schemes requires additional hypotheses.

Built on: Étale cohomology of an adic space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [SchemeAndStackFoundations §2.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 4 papers (checked and corrected):

- [Manjul Bhargava, Benedict H. Gross, Xiaoheng Wang, appendix by Tim Dokchitser and Vladimir Dokchitser, *A positive proportion of locally soluble hyperelliptic curves over Q have no point over any odd degree extension*, Journal of the American Mathematical Society (2017)](https://collaborate.princeton.edu/en/publications/a-positive-proportion-of-locally-soluble-hyperelliptic-curves-ove/): as Brauer group (torsion H²_et(−,G_m) and evaluation on points)
- [Martin Bright, Rachel Newton, *Evaluating the wild Brauer group*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-2): as Cohomological Brauer group (H²_et(X,G_m), torsion for the regular schemes in the paper)
- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Cohomological Brauer group (smooth varieties: full H^2_et(G_m), which is torsion)
- [Yonatan Harpaz and Olivier Wittenberg, *Zéro-cycles sur les espaces homogènes et problème de Galois inverse*, Journal of the American Mathematical Society (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Cohomological Brauer group (full cohomological Brauer group of a smooth variety)

### Compatible system of Galois representations

Also: Weakly compatible system; Very weakly compatible system.  
Fix number fields F and M, a finite set S, and continuous semisimple representations r_λ over specified finite extensions of M_λ, unramified at v outside S with v not dividing the residue characteristic of λ, whose geometric-Frobenius characteristic polynomials are the same monic Q_v in M[X]. Weak compatibility additionally fixes labelled Hodge–Tate multisets H_τ and requires every member to be de Rham at coefficient-prime places, with those weights, and crystalline there outside S. Very weak compatibility instead requires the full crystalline and labelled-weight conditions for every λ above a density-one set of rational primes, and requires the determinant to be Hodge–Tate with the prescribed summed weights for every λ.

Built on: Galois representation; Unramified Galois representation; Frobenius element; de Rham representation; Potentially crystalline representation; Hodge–Tate representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [AutomorphicGaloisRepresentationsPartII §AG2.P](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicGaloisRepresentationsPartII) (same); [AutomorphicGaloisRepresentationsPartII §AG2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicGaloisRepresentationsPartII) (same); [PotentialModularityAndCompatibleSystems §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialModularityAndCompatibleSystems) (narrower).  
Needed by 4 papers (checked and corrected):

- [George Boxer, Frank Calegari, Toby Gee, James Newton and Jack A. Thorne, *The Ramanujan and Sato–Tate Conjectures for Bianchi modular forms*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Very weakly compatible system (very weak compatibility: crystalline weights for density-one residue characteristics, determinant weights for all)
- [George Boxer, Frank Calegari, Toby Gee, Vincent Pilloni, *Abelian surfaces over totally real fields are potentially modular*, arXiv:1812.09269](https://arxiv.org/abs/1812.09269): as Weakly compatible system (weak compatibility: de Rham at every λ and crystalline outside S)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (I)*, Inventiones mathematicae 178 (2009), 485–504](https://www.math.ucla.edu/~shekhar/papers/results.pdf): as Compatible system (E-rational common Weil–Deligne parameters at all finite places; fixed crystalline weights for sufficiently large ell)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (II)*, Inventiones mathematicae 178 (2009), 505–586](https://www.math.ucla.edu/~shekhar/papers/proofs.pdf): as Compatible system (E-rational common local Weil–Deligne parameters and eventual crystalline weights)

### Complex CM period

Also: CM period.  
Let A over the algebraic closure of Q, embedded in C, have CM by a field L of degree 2 dim A, and choose an L-linear isomorphism ξ:L→H₁(A(C),Q) and an algebraic eigenbasis ω_σ of invariant differentials. Its based complex periods are Ω_σ=∫_{ξ(1)}ω_σ; changes between algebraic eigenbases and L-linear rational framings multiply these components by algebraic scalars. Periods of the dual use its own algebraic differential basis and the dual framing, with the trace and Tate-factor conventions fixed explicitly.

Built on: Abelian scheme with complex multiplication; CM type; Dual abelian scheme; Period pairing.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [AutomorphicPadicLFunctionsPartII §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicPadicLFunctionsPartII) (narrower); [NonordinaryCMSpecialValues §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonordinaryCMSpecialValues) (narrower).  
Needed by 4 papers (checked and corrected):

- [Guido Kings, Johannes Sprang, *Eisenstein–Kronecker classes, integrality of critical values of Hecke L-functions and p-adic interpolation*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.1): as Complex period (chosen eigenbases and CM homology framings)
- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as CM period (CM elliptic period with lattice O_K Omega and chosen differential)
- [Francesc Castella, Giada Grossi, Jaehoon Lee, Christopher Skinner, *On the anticyclotomic Iwasawa theory of rational elliptic curves at Eisenstein primes*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-2): as CM period (Paired complex and p-adic CM periods with compatible differential and embeddings)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as CM period (CM torus automorphic-line rational-structure comparison scalar)

### Constructible adic sheaf

Also: Adic constructible sheaf; Constructible l-adic sheaf; Constructible ℓ-adic sheaf.  
For a complete noetherian local coefficient ring R, a constructible R-adic sheaf is a system F_I of constructible R/I-sheaves over open ideals, with reduction isomorphisms F_J⊗_R R/I≅F_I for J⊂I. For the integers of a finite extension E/Q_ℓ, rational coefficients are obtained by inverting ℓ, and Qbar_ℓ coefficients require descent to some finite E before scalar extension.

Built on: Constructible sheaf.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [EtaleCohomologyFoundations §F.4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [EtaleCohomologyFoundations §F.4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [EtaleCohomologyFoundations §F.4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [EtaleDualityAndPerverseSheaves §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [AdicCoefficientsAndComparisons §L0/rational-constructible-coefficients](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisons) (narrower).  
Needed by 4 papers (checked):

- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Constructible adic sheaf (Deligne adic coefficient systems, including finite-field descent for algebraic ℓ-adic coefficients)
- [Mark Kisin, Georgios Pappas, *Integral models of Shimura varieties with parahoric level structure*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Constructible l-adic complex (bounded constructible l-adic derived complex)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Constructible adic sheaf (constructible adic complexes on schemes and shtuka stacks)
- [Meinolf Geck, *Green functions and Glauberman degree-divisibility*, Annals of Mathematics 192 (2020), no. 1](https://doi.org/10.4007/annals.2020.192.1.4): as Constructible l-adic sheaf (constructible Q̄_ℓ-sheaves)

### Convolution

For a locally compact group with left Haar measure, convolution is (f*g)(x)=∫f(y)g(y⁻¹x)dy whenever the integral exists. On a unimodular group this also equals ∫f(xh⁻¹)g(h)dh, the convention used by the input.

Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [AlmostPeriodicityAndBohrSets §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlmostPeriodicityAndBohrSets) (narrower); [SmoothRepresentationsOfLocalGroups §SR.1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower); [BanachAlgebras §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachAlgebras) (narrower).  
Needed by 4 papers (checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Convolution (Haar convolution on unimodular reductive groups)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Convolution (locally constant test functions, distributions, and transpose action)
- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Hecke module convolution (Hecke algebra action on functions on a group space by convolution)
- [Hongjie Yu, *Comptage des systèmes locaux ℓ-adiques sur une courbe*, Annals of Mathematics 197 (2023), no. 2](https://annals.math.princeton.edu/2023/197-2/p01): as Convolution (Haar convolution and compatible right action)

### Current

On an oriented real m-manifold, a degree-r current is a continuous linear functional on compactly supported smooth (m−r)-forms with their test-function topology. Complex manifolds also have bidegree currents, and exterior and Dolbeault differentials are defined by duality with the corresponding signs.

Built on: Differential form.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [GeometricCurrents §G1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (narrower); [ComplexComparisonPartII §C5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower).  
Needed by 4 papers (checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Current (complex currents and integration over algebraic cycles)
- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Distribution (smooth distributions, including differential-form currents)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Current (complex-bidegree currents, integration currents and dual differential operators)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Current (complex-bidegree currents, integration currents and dual differential operators)

### Degree of a zero-dimensional Deligne–Mumford stack

Also: Stack degree.  
For a proper zero-dimensional Deligne–Mumford stack over a field, its degree is the sum of residual-field degrees times local lengths divided by the orders of the geometric stabilizers. For a reduced stack over an algebraically closed field this is Σ_[x]1/|Aut(x)|; base-change or summation over embeddings must be specified separately.

Built on: Deligne–Mumford stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [VirtualFundamentalClassPartII §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (wider); [VirtualFundamentalClass §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (wider).  
Needed by 4 papers (checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Stack degree (geometric degree at one fixed complex embedding)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Degree of a zero-cycle (degree of a zero-cycle on a proper scheme; trivial stabilizers)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Degree of a zero-cycle (linear degree map on CH_0 of a proper variety, with trivial stabilizers)
- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Degree of a zero-cycle (degree of an integral zero-cycle on a proper variety, extended linearly)

### Determinant of a coefficient object

For a locally free coefficient object E of rank r, its determinant is the rank-one object ∧^r E, with the induced connection, descent and Frobenius structures whenever present. The rank is the local coefficient-module rank, and the determinant has finite order if some positive tensor power is isomorphic to the tensor unit.

Built on: Overconvergent isocrystal.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [PadicMeasuresIwasawaAlgebras §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicMeasuresIwasawaAlgebras) (narrower).  
Needed by 4 papers (checked):

- [Tomoyuki Abe, *Langlands correspondence for isocrystals and the existence of crystalline companions for curves*, Journal of the American Mathematical Society (2018)](https://www.ams.org/jams/2018-31-04/S0894-0347-2018-00898-7/): as Rank and determinant of an isocrystal (overconvergent isocrystals over specified coefficient fields)
- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Determinant of a coherent sheaf (torsion-free coherent sheaves on smooth surfaces and alternating determinants of locally free resolutions)
- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as Determinant (vector bundles, flat bundles, local systems and Frobenius isocrystals)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Determinant of a perfect complex (perfect complexes; alternating tensor of determinant lines)

### Differential form

A differential p-form on a smooth manifold is a section of the pth exterior power of its cotangent bundle, with real or complex coefficients as specified. On a complex manifold forms decompose into bidegrees, and a holomorphic p-form is a holomorphic section of the holomorphic cotangent exterior power.

Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [ComplexKahlerGeometry §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Needed by 4 papers (checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Differential form (smooth complex-valued forms and (p,q)-forms)
- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Differential form (holomorphic forms, including nondegenerate holomorphic two-forms)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Analytic differential form (continuous analytic and overconvergent forms with their global-section topology)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Complex differential form (smooth complex-valued forms and their (p,q)-decomposition)

### Discriminant sign of a hermitian space

Also: Sign of a hermitian space.  
For a nondegenerate n-dimensional hermitian space over a quadratic local extension E/F, its signed discriminant is (-1)^(n(n-1)/2)det(h) in F^times/N_(E/F)(E^times). Applying the quadratic norm character gives its sign in {+1,-1}; basis change multiplies the determinant by a norm, and a lattice inherits the sign of its ambient space.

Built on: Hermitian lattice; Quadratic character of a global field extension.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [HermitianFormsAndLattices §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (wider).  
Needed by 4 papers (checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Sign of a hermitian space (local hermitian sign chi((-1)^(n(n-1)/2)det h))
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Hasse invariant of a hermitian form (η((-1)^(n(n−1)/2)det h); n=2r gives η((-1)^r det h))
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Hasse invariant of a Hermitian space (η((-1)^(n(n−1)/2)det h); n=2r gives η((-1)^r det h))
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Split hermitian space (the paper calls sign +1 split; in odd dimension this is stronger than maximal Witt index)

### Drinfeld tower

For a p-adic field F and the division algebra D/F of invariant 1/n, begin with the formal moduli of special formal O_D-modules, of dimension n and O_F-height n², equipped with a quasi-isogeny from a fixed framing object; the tower over its analytic generic fibre is given by compatible finite O_D-linear torsion-frame covers. Quasi-isogeny height decomposes this tower into open-and-closed pieces, but higher-level geometric connected components can refine the height decomposition. For n=2 the height-zero level-zero space is the Drinfeld upper half-plane after the usual unramified base extension, and the level covers trivialize the corresponding finite quotients of its Tate local system.

Built on: Adic generic fiber; Drinfeld upper half-space; Special formal O_D-module; Tate module.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [EndoscopicTransferAndUnitaryTraceComparison §12.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Needed by 4 papers (checked and corrected):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Drinfeld tower and height-zero component (height-zero component for the quaternion division algebra over Q_p)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Drinfeld tower (quaternionic tower at full uniformizer-power level, with GL₂, D× and Weil actions)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Drinfeld tower (quaternionic tower at full uniformizer-power level, with GL₂, D× and Weil actions)
- [Gabriel Dospinescu, Arthur-César Le Bras, *Revêtements du demi-plan de Drinfeld et correspondance de Langlands p-adique*, Annals of Mathematics 186 (2017), no. 2](https://annals.math.princeton.edu/2017/186-2/p01): as Drinfeld tower (quaternionic tower over Q_p; p^n=uniformizer_D^(2n) level)

### Décalage functor

Also: Lη functor.  
For a nonzerodivisor d and a d-torsion-free representative complex (K,∂), define (η_dK)^i={x∈d^iK^i:∂x∈d^{i+1}K^{i+1}} inside K[1/d]. The inherited differential gives Lη_d on the derived category, and the local constructions glue for an invertible ideal I.

Built on: Derived category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [AInfCohomology §AI.1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower); [AInfCohomology §AI.1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (same); [CrystallineCohomology §CR.4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower).  
Needed by 4 papers (checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Décalage functor (invertible ideals and derived complexes)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Décalage functor (Lη_f on complexes and sheaves)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Décalage functor (Lη_f on complexes for a non-zero-divisor; f=μ)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Décalage functor (nonzerodivisor décalage L eta_f)

### Endoscopic datum

In the ordinary extension-form convention, an endoscopic datum consists of a quasi-split connected reductive H, a semisimple s in Ghat, a split topological extension Hcal of W_F by Hhat inducing the outer action prescribed by H, and a continuous embedding Hcal into the L-group of G over W_F, algebraic on Hhat and identifying it with Cent(s,Ghat)^0; the resulting central cocycle is required to have trivial class. Isomorphism identifies the embedded extensions by Ghat-conjugation and identifies s only modulo Z(Ghat). A refined datum additionally specifies the central covering group and a compatible lift of s, retaining the refinement in its equivalence relation.

Built on: Langlands dual group; L-group; Quasi-split reductive group; Refined parameter centralizer.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [EndoscopicTransferAndUnitaryTraceComparison §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Needed by 4 papers (checked and corrected):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Endoscopic datum (parameter-induced datum and its refined lift sdot)
- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Endoscopic datum (untwisted extension-form datum with central equivalence)
- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Elliptic endoscopic datum (elliptic unitary datum U(a) times U(b), with ordered blocks)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Endoscopic group (quasi-split endoscopic groups for unitary groups)

### Endoscopic transfer factor

For an endoscopic datum and matching strongly regular elements, the Langlands–Shelstad transfer factor is the scalar formed from the splitting-invariant pairing, the root factors supplied by a-data and chi-data, the torus-cohomology pairing and the square root of the ratio of Weyl discriminants. A Whittaker datum fixes the absolute normalization through the associated local epsilon factor, and for a rigid inner form the factor is corrected by pairing its rigid invariant with the refined endoscopic element. The factor is zero for nonmatching pairs; choices of reciprocity, geometric versus arithmetic normalization and the direction of transfer must be fixed together.

Built on: Endoscopic datum; Endoscopic matching; Whittaker datum; Rigid inner twist; a-data; chi-data; Tate–Nakayama pairing; Local epsilon factor.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [EndoscopicTransferAndUnitaryTraceComparison §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §2.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Needed by 4 papers (in doubt):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Endoscopic transfer factor (Whittaker- and rigid-inner-twist-normalized Langlands–Shelstad factor)
- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Absolute transfer factor (absolute factors with scalar normalization and rigid-inner-twist transport); Whittaker-normalized transfer factor (Whittaker-normalized Delta-prime and positive rigid-pairing exponent)
- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Endoscopic transfer factor (unitary Lie-algebra factor eta(D)|D| times kappa(inv), and relative pullback)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Transfer factor (normalized unitary transfer factors on matching strongly regular classes)

### Essentially square-integrable representation

Also: Essentially discrete series representation.  
An irreducible unitary representation of a reductive local group is square-integrable modulo the center if its matrix coefficients have square-integrable absolute values on the quotient by the center, with its Haar measure. An irreducible admissible representation is essentially square-integrable if twisting by a character makes it unitary and square-integrable modulo the center; for noncomplex characteristic-zero coefficients use a specified comparison with complex coefficients.

Built on: Admissible representation; Matrix coefficient; Central character.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [AutomorphicFormsOnReductiveGroups §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower); [SmoothRepresentationsOfLocalGroups §SR.3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 4 papers (checked):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Essentially square-integrable representation (essentially square-integrable smooth representation over Qbar_ell, interpreted via complex coefficients)
- [Atsushi Ichino, Kartik Prasanna, *Hodge classes and the Jacquet–Langlands correspondence*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Discrete series representation (unitary discrete series modulo the center, at local places)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Discrete series representation (unitary real discrete series, holomorphic member of U(r,r) with lowest K-type κ^r)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Essentially square-integrable representation (real GL_2 discrete series up to twist, allowing mixed parity)

### Finite vector

Also: K-finite vector; Compact-finite vector; Z-finite vector.  
For a group or algebra acting linearly on V, a vector is finite if the subspace generated by its orbit, or cyclic algebra module, is finite dimensional. In particular K-finite means dim span(Kv)<infinity, whereas Z-finite refers to the cyclic module for the center of an enveloping algebra; the acting object must always be specified.

Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [AutomorphicFormsOnReductiveGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower).  
Needed by 4 papers (checked):

- [George Boxer, Frank Calegari, Toby Gee, *Cuspidal cohomology classes for GL_n(Z)*, Journal of the American Mathematical Society (2025)](https://math.uchicago.edu/~fcale/research.html): as Compact-finite vector (K=O(n) compact-finite vectors)
- [Gaëtan Chenevier, Olivier Taïbi, *Discrete series multiplicities for classical groups over Z and level 1 algebraic cusp forms*, Publications Mathématiques de l'IHÉS (2020)](https://pmihes.centre-mersenne.org/volume/PMIHES_2020__131_/): as Finite vector (K-finite and Z(U(g))-finite automorphic vectors)
- [Weibo Fu, *Sharp bounds for multiplicities of Bianchi modular forms*, Annals of Mathematics 200 (2024), no. 1](https://annals.math.princeton.edu/2024/200-1/p03): as K-finite vector (K∞-finite vectors); Z-finite vector (finite under the center of the archimedean enveloping algebra)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Finite vector (maximal compact and enveloping-algebra center actions)

### Fontaine integral period ring

Also: A_inf; Period sheaf A_inf; Fontaine period ring A_inf.  
For an integral perfectoid ring R with tilt R^flat=lim_(x↦x^p) R/p, set A_inf(R)=W(R^flat), with Witt Frobenius and the Fontaine map theta(sum p^i[x_i])=sum p^i x_i^sharp. On a perfectoid or pro-étale analytic site apply this construction to the completed integral structure sheaf, with its natural functorial actions.

Built on: Pro-étale site; Perfectoid space.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [AInfCohomology §AI.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower); [PadicPeriodRings §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicPeriodRings) (narrower).  
Needed by 4 papers (checked):

- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Period sheaf A_inf (pro-étale sheaf A_inf of a generic fiber)
- [Gebhard Böckle, Ashwin Iyengar, Vytautas Paškūnas, *On local Galois deformation rings*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Fontaine integral period ring (A_inf=W(O_Cp^flat) with Fontaine map)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Fontaine period ring A_inf (weak (p,μ)-adic topology for a cyclotomic μ)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Fontaine ring (W(O_Cp^flat), with Fontaine θ and the compatible-root cyclotomic period)

### Frobenius element

Also: Arithmetic Frobenius; Geometric Frobenius.  
For a local field with residue field F_q, arithmetic Frobenius is x↦x^q in the unramified Galois quotient, and geometric Frobenius is its inverse. A Frobenius element is a lift of the specified one to a decomposition group, determined modulo inertia and, globally, up to conjugacy.

Built on: Local field.  
Tau Ceti roadmaps: two readers disagree on whether a roadmap covers it. Places: [IdelicReciprocityCountsAndCyclotomicClassGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/IdelicReciprocityCountsAndCyclotomicClassGroups) (narrower); [ArithmeticGaloisRepresentations §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower).  
Needed by 4 papers (checked):

- [Christopher Skinner, *A converse to a theorem of Gross, Zagier, and Kolyvagin*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.1): as Geometric Frobenius (geometric Frobenius in L-functions)
- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Frobenius element (arithmetic Frobenius in a Hecke polynomial)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Geometric Frobenius (geometric residue Frobenius and its decomposition-group lifts)
- [Amina Abdurrahman, Akshay Venkatesh, *Symplectic L-functions and symplectic Reidemeister torsion (mod squares)*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-3): as Geometric Frobenius (geometric Frobenius over a finite field and at closed points)

### Fundamental character of tame inertia

Also: Fundamental character; Serre fundamental character; Fundamental character of inertia.  
Let K have residue field F_q and choose a uniformizer π and a (q^m−1)st root α of π in a separable closure. The reduction of g(α)/α for g∈I_K, followed by a chosen embedding of F_(q^m), is a fundamental character of niveau m relative to F_q. These characters kill wild inertia; choosing another residue embedding Frobenius-conjugates the character, and the characteristic-zero version is its Teichmüller lift.

Built on: Inertia subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [PadicLocalLanglandsForGL2Qp §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (same); [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.1.26](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (narrower).  
Needed by 4 papers (checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Fundamental character (unramified K of residue degree f, higher niveaux and Teichmüller lifts)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (II)*, Inventiones mathematicae 178 (2009), 505–586](https://www.math.ucla.edu/~shekhar/papers/proofs.pdf): as Fundamental character (K=Q_q, levels one and two, with Teichmuller lifts transported to other coefficient fields)
- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Fundamental character (unramified local extensions and residue embeddings; geometric reciprocity)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Fundamental character (unramified K/Q_p; specified residue embeddings and Teichmuller lifts)

### Global G-shtuka

Also: Global shtuka.  
Let S be an F_q-scheme and let σ_S be its q-power absolute Frobenius. A global G-shtuka with ordered legs x_i:S→C consists of G-torsors E_0,…,E_r on C×_(F_q)S, isomorphisms E_(i−1)≅E_i off the graph of x_i, and an isomorphism E_r≅(id_C×σ_S)^*E_0. Bounds, levels, Hermitian structures and any terminal boundary twist are separate specified data.

Built on: Principal G-bundle; Modification of a principal bundle; Hermitian form on a vector bundle.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [GlobalShtukasAndFunctionFieldLanglands §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [GlobalShtukasAndFunctionFieldLanglands §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower).  
Needed by 4 papers (checked and corrected):

- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Hermitian shtuka (unitary/Hermitian shtukas, with paired elementary modifications and omega-valued Hermitian forms)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Global G-shtuka (multi-leg, bounded global shtukas with level and ordered modifications)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Drinfeld shtuka (iterated GL_n shtukas with base Frobenius, n=1,2)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Shtuka with Iwahori level structure (PGL_2 shtukas with Iwahori flags and prescribed fractional boundary twist in the terminal Frobenius identification); T-shtuka (Torus shtukas from line-bundle chains on a quadratic cover, modulo Pic_X(k), with prescribed infinity twist)

### Hodge realization of cohomology

For a smooth projective complex variety, its degree-j Hodge realization is Betti cohomology equipped with the Hodge filtration obtained from the truncated algebraic de Rham complex under the Betti–de Rham comparison. With coefficients in a polarizable pure variation, use the filtered de Rham complex of its flat bundle and the corresponding Betti local system; the resulting structure has weight j plus the coefficient weight.

Built on: Hodge structure with coefficients; Algebraic de Rham cohomology; Variation of Hodge structure; Cohomology with local coefficients.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [ComplexComparisonPartII §C5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [MixedHodgeModulesAndIrregularHodgeTheory §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (wider).  
Needed by 4 papers (checked):

- [Atsushi Ichino, Kartik Prasanna, *Hodge classes and the Jacquet–Langlands correspondence*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Hodge structure on geometric cohomology (smooth projective cohomology and the specified homogeneous algebraic coefficient local systems)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Geometric Hodge structure (canonical rational Hodge structure on smooth proper/projective complex cohomology)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Betti cohomology (canonical rational Hodge structure on smooth proper/projective complex cohomology)
- [Brian Lawrence, Akshay Venkatesh, *Diophantine problems and p-adic period mappings*, Inventiones mathematicae 221 (2020)](https://arxiv.org/abs/1807.02721): as Geometric Hodge structure (canonical rational Hodge structure on smooth proper/projective complex cohomology)

### Hodge–Tate filtration

For a p-divisible group G over O_C, the Hodge–Tate filtration is the canonical exact sequence 0→Lie(G)⊗C(1)→T_pG⊗C→Lie(G∨)*⊗C→0. Endomorphisms act compatibly, and a polarization supplies the corresponding isotropy condition on its subspace.

Built on: Cartier dual; Lie algebra of a group scheme; Principal polarization; Tate module; p-divisible group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [HodgeTateAndCanonicalSubgroups §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (same); [HodgeTateAndCanonicalSubgroups §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower).  
Needed by 4 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Hodge–Tate filtration (p-divisible groups over O_C with PEL structures)
- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Hodge–Tate filtration (abelian varieties with PEL/Hodge tensors)
- [Peter Scholze, *On torsion in the cohomology of locally symmetric varieties*, Annals of Mathematics 182 (2015), 945–1066](https://annals.math.princeton.edu/wp-content/uploads/annals-v182-n3-p03-p.pdf): as Hodge–Tate filtration (abelian-variety Tate sequence; Lie(A)(1) subspace)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Hodge–Tate subspace (subspace Lie(G)⊗C(1) inside T_pG⊗C)

### Holomorphic discrete series representation

Also: Holomorphic discrete series.  
For a real reductive group of Hermitian type and a choice of positive complex structure on its symmetric domain, a holomorphic discrete series is an irreducible unitary representation realized by square-integrable holomorphic sections of a homogeneous holomorphic vector bundle on that domain. Its lowest K-type and the chosen holomorphic chamber determine the parameter convention; square-integrability is modulo the center when necessary.

Built on: Hermitian symmetric domain; Admissible representation.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [DiscreteSeriesCoefficientsAndAutomorphicMetrics §6.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/DiscreteSeriesCoefficientsAndAutomorphicMetrics) (same); [AutomorphicFormsOnReductiveGroups §6.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower); [AutomorphicLFunctionsAndLocalFactorsPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactorsPartII) (narrower).  
Needed by 4 papers (checked):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Holomorphic discrete series (specified holomorphic Harish–Chandra parameter for real unitary groups)
- [Atsushi Ichino, Kartik Prasanna, *Hodge classes and the Jacquet–Langlands correspondence*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Holomorphic discrete series representation (GL_2(R) lowest weight, full-group holomorphic/antiholomorphic pair and norm twist)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Holomorphic discrete series (U(r,r), scalar lowest K-type κ^r)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Holomorphic discrete series (unitary similitude group with specified K_h and lowest algebraic type)

### Homogeneous space

A homogeneous space for an algebraic group G over k is a nonempty k-scheme or algebraic space X with G-action such that the map G times X to X times X, (g,x) to (gx,x), is faithfully flat and locally of finite presentation. Given a subgroup scheme H, the quotient G/H is the fppf sheafification of T to G(T)/H(T), represented by a homogeneous scheme or algebraic space when the standard quotient hypotheses hold; a general homogeneous space need not have a k-point or a stabilizer defined over k.

Built on: Principal G-bundle.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [FlagVarieties §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FlagVarieties) (narrower); [ShimuraData §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (narrower).  
Needed by 4 papers (checked):

- [Philippe Gille, Raman Parimala, *A local-global principle for twisted flag varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Homogeneous space (G/P for a smooth parabolic subgroup, represented by a smooth projective variety)
- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Homogeneous space (geometrically transitive variety, possibly without a rational point)
- [Yonatan Harpaz and Olivier Wittenberg, *Zéro-cycles sur les espaces homogènes et problème de Galois inverse*, Journal of the American Mathematical Society (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Homogeneous space (geometrically transitive variety with finite geometric stabilizer)
- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Projective homogeneous space (projective quotient G/P by a parabolic)

### Hyodo–Kato comparison morphism

Also: Hyodo–Kato comparison map; ι_HK.  
Let K be a complete discretely valued field of characteristic zero with perfect residue field k of characteristic p, and K₀=Frac W(k); for a proper semistable logarithmic model, a uniformizer π specifies the map RΓ_HK⊗ᴸ_{K₀}K → RΓ_log-dR of its generic fibre. The target is ordinary de Rham when the generic log structure is trivial, as for a model with only vertical boundary. Analytic and overconvergent variants must specify the semistable descent realization, coefficient embeddings and derived completed scalar extension to K, C or B_dR⁺, retaining the comparison normalization.

Built on: Hyodo–Kato cohomology; Algebraic de Rham cohomology; Completed scalar extension; de Rham period ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [CrystallineCohomology §CR.6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower); [CohomologyComparisons §4.9a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CohomologyComparisons) (narrower).  
Needed by 4 papers (checked and corrected):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Hyodo–Kato comparison map (uniformizer-dependent topological comparison and projection by θ)
- [Pierre Colmez, Wiesława Nizioł, *Syntomic complexes and p-adic nearby cycles*, Inventiones Mathematicae (2017)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Hyodo–Kato comparison map (semistable logarithmic comparison)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Hyodo–Kato comparison map (geometric completed derived comparison over C or B_dR^+)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Hyodo–Kato comparison map (completed scalar extension to C and comparison on tower multiplicity spaces)

### Hypersheaf

Also: Hypercomplete sheaf; Hyperdescent.  
A presheaf F on a site with values in an infinity-category admitting limits is a hypersheaf if, for every hypercover U_•→X, the map F(X)→lim_[n∈Δ]F(U_n) is an equivalence. For complexes the limit is a derived homotopy limit; this is hyperdescent rather than only descent for ordinary covering families.

Built on: Derived infinity-category.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [EnhancedDerivedSheaves §E2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower); [SolidAnalyticRings §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SolidAnalyticRings) (narrower).  
Needed by 4 papers (checked):

- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Hypersheaf (étale hyperdescent for rational complexes)
- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Hypercomplete sheaf (space-valued and spectrum-valued sheaves on algebraic sites)
- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Hyperdescent (D(Z)-valued functors on animated flat and p-complete arc sites)
- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Hypersheaf (hypersheaves of anima, spectra or complexes)

### Incoherent hermitian space

For a separable quadratic extension E/F of global fields, take nondegenerate hermitian spaces V_v of one fixed dimension over E⊗_F F_v at every place, standard/unramified at almost all finite places, with their actual real signatures. The collection is incoherent if no hermitian E-space has these localizations. With the usual local determinant/norm signs ε_v, global compatibility requires ∏_v ε_v=1, and an incoherent collection has product −1; one must not impose this global compatibility on its determinant data in advance.

Built on: Hermitian lattice; Discriminant sign of a hermitian space.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [HermitianFormsAndLattices §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower); [MetaplecticAutomorphicForms §6.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower).  
Needed by 4 papers (checked and corrected):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Incoherent hermitian space (finite localizations of a global space but positive definite at every real place)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Incoherent hermitian space (totally positive definite adelic collection with product of local signs −1)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Incoherent Hermitian space (totally positive definite adelic collection with product of local signs −1)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Incoherent hermitian space (totally positive definite adelic collection with product of local signs −1)

### Intersection number of line bundles

Also: Geometric intersection number.  
For a projective pure d-dimensional scheme X over a specified field k, put χ_k(X,F)=Σ_i(−1)^i dim_k H^i(X,F) and define (L₁⋯L_d)_k as the coefficient of n₁⋯n_d in χ_k(X,⊗_i L_i^{n_i}). It equals Σ_{I⊆{1,…,d}}(−1)^{d−|I|}χ_k(X,⊗_{i∈I}L_i), and extends multilinearly to Pic(X)⊗ℚ; the same definition works for proper k-schemes of dimension d.

Built on: Rational line bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [CyclotomicClassGroupsAndStickelberger §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CyclotomicClassGroupsAndStickelberger) (wider); [DynamicalDegreesOfRationalMaps §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (wider); [SchemeAndStackFoundations §5.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 4 papers (checked and corrected):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Geometric intersection number of line bundles (projective schemes over a field and rational coefficients)
- [Jerson Caro, Hector Pasten, *A Chabauty–Coleman bound for surfaces*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-3): as Intersection number (mixed divisor intersections on surfaces and ambient abelian varieties)
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Intersection pairing (two divisor classes on a smooth proper surface)
- [Junyi Xie, Xinyi Yuan, *Geometric Bogomolov conjecture in arbitrary characteristics*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/229-2): as Intersection number (mixed top intersection on a proper integral variety)

### Irreducible representation

A representation is irreducible if its space is nonzero and it has no nonzero proper invariant subobject in the specified representation category. For algebraic or smooth modules these are invariant linear subspaces; for unitary Hilbert representations these are closed invariant subspaces.

Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [SmoothRepresentationsOfLocalGroupsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroupsPartII) (narrower); [LocallyAnalyticRepresentationsOfLocalGroups §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticRepresentationsOfLocalGroups) (narrower); [MetaplecticAutomorphicForms §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower).  
Needed by 4 papers (checked):

- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Irreducible unitary representation (unitary Hilbert representation, using closed invariant subspaces)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Irreducible representation (algebraic, smooth admissible and Hilbert conventions)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Irreducible representation (residual constituents over an algebraically closed field)
- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Irreducible unitary representation (topological irreducibility of a unitary Hilbert representation)

### Isocrystal

An isocrystal on a crystalline site is an object of the isogeny category of coherent crystals, obtained by inverting p in the morphism groups and taking the prescribed rational coefficient category. Its realizations have p inverted, and no Frobenius structure is included unless one is specified separately.

Built on: Crystal.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [CrystallineCohomology §CR.1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower); [VectorBundlesAndIsocrystals §Layer 1, Coefficient category and rational blocks](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (narrower).  
Needed by 4 papers (checked):

- [Marco D’Addezio, *Parabolicity conjecture of F-isocrystals*, Annals of Mathematics 198 (2023), no. 2](https://annals.math.princeton.edu/2023/198-2/p03): as Isocrystal (crystalline isocrystals on smooth characteristic-p varieties)
- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as Isocrystal (coherent crystalline coefficients on a smooth proper variety over k)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Isocrystal (coherent crystalline coefficients with p inverted in morphisms)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Isocrystal (E_breve-vector space with bijective q-Frobenius-semilinear map, and G-structured version)

### Kuga–Satake abelian scheme

For a polarized rational Hodge structure of K3 type, the chosen full- or even-Clifford spin construction gives a polarizable weight-one Hodge structure and, after compatible integral lattice and polarization choices, an abelian variety. In families one works on a suitable GSpin Shimura cover with sufficiently small level, where this realization gives an abelian scheme carrying the specified Clifford action and grading. Extension to an integral canonical model is additional data under its stated integral hypotheses; the weight-minus-one homology convention is dual to weight-one cohomology.

Built on: Abelian scheme; Orthogonal Shimura variety.  
Tau Ceti roadmaps: no roadmap defines it. Places: [ComplexMultiplicationAndExplicitReciprocityPartII §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexMultiplicationAndExplicitReciprocityPartII).  
Needed by 4 papers (checked and corrected):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Kuga–Satake abelian scheme (full Clifford module, right action, parity grading and integral extension)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Kuga–Satake abelian scheme (universal polarized Clifford family over the GSpin integral canonical model)
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Kuga–Satake abelian scheme (full Clifford representation and extension over the integral model)
- [Ananth N. Shankar, Arul Shankar, Yunqing Tang, Salim Tayou, *Exceptional jumps of Picard ranks of reductions of K3 surfaces over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Kuga–Satake abelian scheme (full-Clifford representation, parity splitting and integral abelian-scheme extension)

### Local doubling zeta integral

For a classical group G, its doubling embedding ι:G×G→G^□, a matrix coefficient c of π and a section f_s of the Siegel degenerate principal series of G^□, the local doubling integral is Z(s,c,f_s)=∫_G c(g)f_s(δ·ι(g,1)) dg. Here δ specifies the open-orbit representative and dg is fixed; the integral is initially taken in a domain of convergence and otherwise interpreted by its meromorphic continuation.

Built on: Matrix coefficient; Normalized parabolic induction; Siegel parabolic subgroup.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [MetaplecticAutomorphicForms §6.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [AutomorphicLFunctionsAndLocalFactorsPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactorsPartII) (narrower).  
Needed by 4 papers (checked):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Local doubling zeta integral (unitary doubling with the specified w_r, dual-vector pairing and vol(K_r,v)=1)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Doubling zeta integral (unitary doubling integral of a matrix coefficient and Siegel section, fixed open-orbit representative and measure)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Local doubling zeta integral (unitary doubling integral of a matrix coefficient and Siegel section, fixed open-orbit representative and measure)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Local doubling zeta integral (unitary doubling integral, split p-place GL_n coordinates and specified local pairings)

### Local representation density

Also: Hermitian local density.  
For lattices L,M over a quadratic local extension, the local hermitian representation density is the limit of normalized counts of form-preserving maps from L into M modulo increasing powers of the base uniformizer. For ranks n,m and base residue cardinality q, the integral nonsingular normalization is q^(-d(2mn-n^2)) times the count modulo pi_0^d; with fractional-pairing clearing exponent a and inverse-different congruences use maps modulo pi_0^(d+a) and the factor q^(-[2(d+a)mn-dn^2]).

Built on: Hermitian representation scheme; Hermitian lattice.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [HermitianFormsAndLattices §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Needed by 4 papers (in doubt):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Local representation density (hermitian lattices, including fractional pairings)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Local representation density (hermitian form-preserving maps modulo base uniformizer powers, divided by q^(level times generic dimension))
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Local representation density (hermitian form-preserving maps modulo base uniformizer powers, divided by q^(level times generic dimension))
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Local representation density (quadratic lattice density with generic dimension n(2m−n−1)/2)

### Local-field topology on rational points

Also: Topology on rational points.  
For a finite-type scheme X over a local field K, give each affine chart its K-point topology as a subspace of K^n via a closed embedding, and glue over affine opens. The resulting topology is independent of charts and embeddings and makes morphisms continuous.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [ReductiveGroupsPartII §RG2.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (wider); [ComplexComparisonPartII §C-1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower).  
Needed by 4 papers (checked):

- [Jerson Caro, Hector Pasten, *A Chabauty–Coleman bound for surfaces*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-3): as Topology on rational points (p-adic points of varieties and abelian varieties)
- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Topology on local points (real, complex and nonarchimedean local points)
- [Yonatan Harpaz and Olivier Wittenberg, *Zéro-cycles sur les espaces homogènes et problème de Galois inverse*, Journal of the American Mathematical Society (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Local-point topology (local points of a variety over a number-field completion)
- [David Treumann and Akshay Venkatesh, *Functoriality, Smith theory, and the Brauer homomorphism*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p04): as Topology on local points (general)

### Locally analytic vector

Also: Subgroup-analytic vector.  
Fix finite extensions L⊆E of Q_p, a locally L-analytic group G and a continuous E-linear representation on a specified Hausdorff locally convex space V, using convergent power series in Banach subspaces to define V-valued analyticity. A vector is locally L-analytic when its orbit map is locally L-analytic; for a chosen rigid analytic subgroup chart it is subgroup-analytic when that orbit map extends analytically to the chart. In the Banach/LB setting with the specified analytic stages, give the analytic-vector space the locally convex inductive-limit topology over shrinking charts and the applicable Banach stages; the Q_p-analytic convention means L=Q_p.

Built on: LB-space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [CompletedCohomologyPartII §F.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompletedCohomologyPartII) (same); [LocallyAnalyticRepresentationsOfLocalGroups §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticRepresentationsOfLocalGroups) (narrower); [LocallyAnalyticRepresentationsOfLocalGroups §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticRepresentationsOfLocalGroups) (wider).  
Needed by 4 papers (checked and corrected):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Locally analytic and subgroup-analytic vectors (p-adic Banach and LB representations, including subgroup-analytic vectors)
- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Locally analytic representation (locally convex representations all of whose orbit maps are locally Q_p-analytic)
- [Gabriel Dospinescu, Arthur-César Le Bras, *Revêtements du demi-plan de Drinfeld et correspondance de Langlands p-adique*, Annals of Mathematics 186 (2017), no. 2](https://annals.math.princeton.edu/2017/186-2/p01): as Locally analytic vector (locally Q_p-analytic vectors of p-adic Banach representations, with analytic-vector topology)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Locally analytic representation (Locally analytic representations and derived locally analytic vectors in solid coefficients)

### Logarithmic de Rham–Witt sheaf

Also: Logarithmic Hodge–Witt sheaf.  
For a characteristic-p scheme X, W_r Omega^n_(X,log) is the additive étale subsheaf of W_r Omega_X^n generated locally by dlog[u_1]∧⋯∧dlog[u_n] for units u_i. Its infinite-level version on the specified site is lim_r W_r Omega^n_(X,log) under restriction; placing it in degree n means the shift [-n] in cohomological indexing.

Built on: de Rham–Witt complex.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [CrystallineCohomology §CR.4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower).  
Needed by 4 papers (checked):

- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Logarithmic de Rham–Witt sheaf (étale logarithmic forms and pro-étale inverse limit)
- [Uwe Jannsen, *Hasse principles for higher-dimensional fields*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p01): as Logarithmic de Rham–Witt sheaf (geometric stalks as Galois modules)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Logarithmic Hodge–Witt sheaf (étale logarithmic forms modulo p^n, including degree zero)
- [Martin Bright, Rachel Newton, *Evaluating the wild Brauer group*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-2): as Logarithmic de Rham–Witt sheaf (étale W_s Omega^r_log on smooth characteristic-p schemes)

### Matching test functions

Also: Matching functions; Transfer of test functions; Endoscopic transfer; Base-change transfer.  
Test functions on groups linked by an inner twist or endoscopic datum match if their orbital integrals satisfy the specified transfer-factor identity on corresponding strongly regular classes. For an inner form G of its quasi-split form G_star in the signed stable convention, require SO_(gamma_star)(f_star)=e(G) SO_gamma(f), and require SO_(gamma_star)(f_star)=0 on classes with no match in G. Haar measures on matching centralizer tori and any discriminant normalization are identified.

Built on: Stable orbital integral; Inner form; Kottwitz sign.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [EndoscopicTransferAndUnitaryTraceComparison §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [AutomorphicSpectralTheory §7.0b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Needed by 4 papers (checked):

- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Matching functions (p-adic inner forms, including Kottwitz sign and vanishing on nonmatching classes)
- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Matching orbital integrals (rigid-inner-form endoscopic matching with the chosen Delta-prime factor)
- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Endoscopic smooth transfer (unitary Lie-algebra and relative endoscopic smooth transfer)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Endoscopic transfer (ordinary endoscopic matching for unitary groups); Base-change transfer (quadratic base change as twisted endoscopic transfer)

### Monodromy representation of a local system

Also: Geometric monodromy representation.  
The monodromy representation of a local system on a connected pointed space or scheme is the action of its fundamental group on the fiber of the local system. For an étale local system R^i f_*Λ of a smooth proper family, the fiber is identified with H^i of the geometric fiber and restriction to the geometric fundamental group gives geometric monodromy.

Built on: Lisse ℓ-adic sheaf; Derived direct image; Étale cohomology of an adic space.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [EtaleCohomologyFoundations §F.0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [EtaleCohomologyFoundations §F.4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [ComplexComparisonPartII §C6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower).  
Needed by 4 papers (checked):

- [Anna Cadoret, Chun-Yin Hui, Akio Tamagawa, *Geometric monodromy — semisimplicity and maximality*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p05): as Geometric monodromy representation (geometric and arithmetic π₁-actions on smooth proper fiber cohomology)
- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as Monodromy representation (horizontal sections of an analytified flat bundle)
- [Christian Klevdal, Stefan Patrikis, *Compatibility of canonical ℓ-adic local systems on adjoint Shimura varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/242-1): as Specialization of a local system (pullback along an F-point to a Galois representation)
- [Brian Lawrence, Akshay Venkatesh, *Diophantine problems and p-adic period mappings*, Inventiones mathematicae 221 (2020)](https://arxiv.org/abs/1807.02721): as Cohomological monodromy representation (Betti primitive middle cohomology of a smooth proper complex family)

### Newton partial order

Also: Newton order.  
For classes b,b′ in B(G), write b≼b′ if their Kottwitz invariants agree and ν_b′−ν_b is a nonnegative rational linear combination of positive coroots. The choice of dominant chamber fixes the displayed representatives, while the resulting order is on classes.

Built on: Newton point; Kottwitz invariant.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [VStackSheavesAndLisseCategories §VS4.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (same); [IgusaVarietiesAndTorsionConcentration §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IgusaVarietiesAndTorsionConcentration) (narrower); [BunGAndNewtonStrata §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata) (narrower).  
Needed by 4 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Newton order (order on σ-conjugacy classes)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Dominance order (dominance on rational cocharacter classes using positive coroots)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Dominance order on cocharacters (integral coroot order for Schubert bounds; rational order for Newton points)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Dominance order (rational coroot dominance and its equal-Kottwitz-invariant order on B(G))
