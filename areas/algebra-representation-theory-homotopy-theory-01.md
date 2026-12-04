# Algebra, representation theory & homotopy theory: definitions 1 to 100 of 400

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Parabolic subgroup of a reductive algebraic group

Also: Parabolic and Levi subgroup; Parabolic and Levi subgroups; Parabolic subgroup.  
For a connected reductive group over a field k, a k-parabolic is a smooth closed k-subgroup whose geometric base change contains a Borel; equivalently its homogeneous quotient is proper. A Levi factor is a reductive k-subgroup complementary to the unipotent radical, and parabolics are opposite relative to a common Levi when their intersection is that Levi. Over the reals, specify the Lie-group components and take the corresponding intersection with the real points.

Tau Ceti roadmaps: two readers disagree on whether a roadmap covers it. Places: [ReductiveGroups §7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (same).  
Needed by 7 papers (checked and corrected):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Parabolic subgroup (geometric parabolics and P(λ) via the t→0 conjugation limit)
- [Steven Bradlow, Brian Collier, Oscar García-Prada, Peter B. Gothen, André Oliveira, *A general Cayley correspondence and higher rank Teichmüller spaces*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.1): as Parabolic and Levi subgroups (real and complex parabolics, opposites and Levis in Higgs stability)
- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Parabolic and Levi subgroup (finite-field rational parabolics and 1-split Levis)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Parabolic subgroup (standard block parabolics of GL_(d+1)(K), with P_J indexed by simple roots)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Parabolic subgroup (reductive group over F)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Parabolic subgroup (flag stabilizers in GL_N)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Parabolic subgroup (Klingen line and Siegel plane stabilizers in GSp_4)

### Connective algebraic K-theory

Also: Connective algebraic K-theory spectrum; Algebraic K-theory spectrum.  
The connective algebraic K-theory of an exact or Waldhausen category C is the connective spectrum obtained by iterating the S-construction, taking equivalences, realizing, and looping. For a ring or scheme use its exact category of finite projective modules or its stable category of perfect complexes, respectively, and write K_i=π_iK for i≥0.

Built on: Waldhausen S-construction; Perfect complex.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [StableHomotopyKTheory §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (same); [StableHomotopyKTheory §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (same); [RefinedTraceMethods §4.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower).  
Needed by 5 papers (checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Algebraic K-theory (rings and perfect complexes on schemes)
- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Algebraic K-theory spectrum (finite projective left modules, with duality inducing a C₂-action)
- [Dustin Clausen, Akhil Mathew, Matthew Morrow, *K-theory and topological cyclic homology of henselian pairs*, Journal of the American Mathematical Society (2021)](https://math.uchicago.edu/~amathew/): as Connective algebraic K-theory (connective ring K-theory before finite coefficients)
- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Algebraic K-theory spectrum (rings, mod-p cofibers and p-completion)
- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Algebraic K-theory (rings, finite projective modules, and finite or p-adic coefficients; split group-completion model for Z)

### Smash product of spectra

Also: Tensor product of spectra.  
The smash product is the colimit-preserving symmetric monoidal product on spectra whose unit is the sphere spectrum and for which suspension spectra carry smash products of pointed spaces to tensor products. It is closed: the function spectrum F(X,Y) represents Z↦Map(Z∧X,Y).

Built on: Spectrum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [GeneralizedCohomology §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same).  
Needed by 5 papers (checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Smash product (smash over the sphere, including HZ and HF_p)
- [Dustin Clausen, Akhil Mathew, Matthew Morrow, *K-theory and topological cyclic homology of henselian pairs*, Journal of the American Mathematical Society (2021)](https://math.uchicago.edu/~amathew/): as Smash product of spectra (derived smash and its internal function spectrum)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Smash product of spectra (derived smash over the sphere, with permutation actions on tensor powers)
- [Ruochuan Liu, Guozhen Wang, *Topological cyclic homology of local fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Smash product (derived smash and relative tensor products over ring spectra)
- [Thomas Nikolaus, Peter Scholze, *On topological cyclic homology*, Acta Mathematica 221 (2018)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Smash product (derived smash over the sphere, with permutation actions on tensor powers)

### Spectrum with group action

Also: Naive equivariant spectrum; Homotopy-coherent group action.  
A homotopy-coherent action of a topological group G on a spectrum is a functor BG→Sp, where BG is its classifying infinity-groupoid. Morphisms are natural transformations, including all coherences; this is the naive equivariant theory rather than a choice of genuine representation-sphere stabilization.

Built on: Spectrum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [RefinedTraceMethods §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (wider); [BordismFormalGroups §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (narrower); [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Needed by 5 papers (checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Spectrum with group action (S¹ and C_p)
- [Dustin Clausen, Akhil Mathew, Matthew Morrow, *K-theory and topological cyclic homology of henselian pairs*, Journal of the American Mathematical Society (2021)](https://math.uchicago.edu/~amathew/): as Homotopy-coherent group action (S¹ and finite cyclic subgroups)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Homotopy-coherent group action (naive coherent topological-group actions, especially the circle and finite cyclic groups)
- [Ruochuan Liu, Guozhen Wang, *Topological cyclic homology of local fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Equivariant spectrum (naive coherent topological-group actions, especially the circle and finite cyclic groups)
- [Thomas Nikolaus, Peter Scholze, *On topological cyclic homology*, Acta Mathematica 221 (2018)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Spectrum with a group action (naive coherent topological-group actions, especially the circle and finite cyclic groups)

### Compactly supported étale cohomology

Also: Compactly supported etale cohomology; Compactly supported ℓ-adic cohomology; Compactly supported l-adic cohomology; H_c^i; H_c^i(X,Q_ℓ).  
For a separated finite-type scheme X over an algebraically closed field and ℓ invertible on X, compactly supported étale cohomology is H_c^i(X,F)=H^i(RΓ( X̄,j_!F)) for a compactification j:X↪X̄ with X̄ proper. With ℓ-adic coefficients one forms the compatible derived inverse system of torsion coefficients, passes to the derived ℓ-adic limit and inverts ℓ, extending the coefficient field if needed.

Built on: Constructible l-adic sheaf; Derived direct image; Extension by zero.  
Tau Ceti roadmaps: two readers disagree on whether a roadmap covers it. Places: [EtaleCohomologyFoundations §F.2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (wider); [EtaleCohomologyFoundations §F.4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (same); [EtaleCohomologyFoundations §F.4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (same).  
Needed by 4 papers (checked):

- [Tim Browning, Will Sawin, *A geometric version of the circle method*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.4): as Compactly supported ℓ-adic cohomology (geometric Q_ℓ-cohomology with arithmetic action)
- [Meinolf Geck, *Green functions and Glauberman degree-divisibility*, Annals of Mathematics 192 (2020), no. 1](https://doi.org/10.4007/annals.2020.192.1.4): as Compactly supported l-adic cohomology (Q̄_ℓ-cohomology for Deligne–Lusztig characters)
- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Compactly supported etale cohomology (geometric Q̄_ℓ-cohomology with group actions)
- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Compactly supported étale cohomology (Q̄_ℓ-cohomology for finite reductive groups)

### Cyclotomic trace

The cyclotomic trace is the canonical natural transformation K→TC whose composite with TC→THH is the topological Dennis trace. Its connective unit normalization is obtained through the coherent finite TC stages, or through the cyclotomic THH construction; this does not assert that TC itself is a filtered-colimit-preserving additive invariant. A nonconnective trace is used on domains where the cyclotomic THH factorization supplies the corresponding map from nonconnective K-theory.

Built on: Connective algebraic K-theory; Nonconnective algebraic K-theory; Topological cyclic homology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [RefinedTraceMethods §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (wider).  
Needed by 4 papers (checked and corrected):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Cyclotomic trace (unit-normalized connective trace)
- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Cyclotomic trace (nonconnective trace and its KU-localization)
- [Dustin Clausen, Akhil Mathew, Matthew Morrow, *K-theory and topological cyclic homology of henselian pairs*, Journal of the American Mathematical Society (2021)](https://math.uchicago.edu/~amathew/): as Cyclotomic trace (Bökstedt–Hsiang–Madsen connective trace)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Cyclotomic trace (connective ring spectra, from K to TC)

### Derived p-completion

Also: p-completion of a spectrum or complex.  
For a prime p and an object E in spectra or a derived module category, its derived p-completion is lim_r cofib(p^r:E→E), with the usual reduction transition maps. The object is derived p-complete if the canonical map to this limit is an equivalence; completion is taken before rationalization when p-adic rational coefficients are specified.

Built on: Homotopy limit; Homotopy cofiber.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [GeneralizedCohomology §3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower); [DerivedModuleAlgebra §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (narrower); [DerivedModuleAlgebra §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (narrower); [DerivedModuleAlgebra §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (narrower).  
Needed by 4 papers (checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Derived p-completion (arbitrary prime p, including subsequent rationalization)
- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Derived 2-adic completion (p=2)
- [Ruochuan Liu, Guozhen Wang, *Topological cyclic homology of local fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as p-completion (spectral p-completion, equivalently Moore-spectrum Bousfield localization)
- [Thomas Nikolaus, Peter Scholze, *On topological cyclic homology*, Acta Mathematica 221 (2018)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as p-completion (spectral p-completion, equivalently Moore-spectrum Bousfield localization)

### Higgs bundle moduli space

Also: moduli space of polystable Higgs bundles; Moduli space of Higgs bundles; Higgs moduli space.  
For a compact Riemann surface X, a real reductive group G and a holomorphic line bundle L, the L-twisted Higgs bundle moduli space parametrizes isomorphism classes of polystable L-twisted G-Higgs bundles, equivalently S-equivalence classes of semistable ones. It carries the analytic moduli topology, realizable as the Hausdorff quotient of the appropriate space of solutions to the gauge equations, and may include all or a fixed set of topological types.

Built on: Polystable Higgs pair; Reduction of structure group; Twisted Higgs bundle for a real reductive group.  
Tau Ceti roadmaps: a roadmap defines a related notion; one reader finds it narrower than these papers need, and this is not settled. Places: [TopologicalMirrorSymmetryForHitchinSystems §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower); [CountingBundlesAndHallAlgebrasOfCurves §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Needed by 4 papers (checked):

- [Steven Bradlow, Brian Collier, Oscar García-Prada, Peter B. Gothen, André Oliveira, *A general Cayley correspondence and higher rank Teichmüller spaces*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.1): as Higgs bundle moduli space (all topological types and arbitrary holomorphic twist L)
- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Higgs bundle moduli space (coarse space of stable rank-n degree-d D-Higgs bundles); Fixed-determinant Higgs moduli space (fixed determinant isomorphism and trace zero, central μ_n before rigidification)
- [Olivier Schiffmann, *Indecomposable vector bundles and stable Higgs bundles over smooth projective curves*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p06): as Moduli space of stable Higgs bundles (ordinary stable Higgs bundles of fixed rank and degree without determinant constraint)
- [Hongjie Yu, *Comptage des systèmes locaux ℓ-adiques sur une courbe*, Annals of Mathematics 197 (2023), no. 2](https://annals.math.princeton.edu/2023/197-2/p01): as Coarse moduli scheme of stable Higgs bundles (coarse scheme of geometrically stable rank-n degree-e bundles on a curve over F_q)

### Homotopy colimit

Also: Derived colimit.  
For a diagram D:J→C in an infinity-category, a homotopy colimit is a cocone D→L such that Map_C(L,T)≃lim_{j∈J^op}Map_C(D(j),T) naturally in T. Geometric realization is the special case indexed by the opposite simplex category, and coproducts and homotopy pushouts are other cases.

Built on: Homotopy limit.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [GeneralizedCohomology §2.11 (G2.11)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (wider); [StableHomotopyKTheory §2.26](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (narrower).  
Needed by 4 papers (checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Homotopy colimit (realizations and direct sums of spectra)
- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Homotopy colimit (realizations, filtered colimits and coherent orbit objects)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Colimit in an infinity category (general; including simplicial realizations and sequential telescopes); Finite wedge of spectra (finite discrete diagrams of spectra: finite wedges, also finite products)
- [Thomas Nikolaus, Peter Scholze, *On topological cyclic homology*, Acta Mathematica 221 (2018)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Geometric realization (geometric realizations of simplicial objects, including cyclic objects)

### Homotopy orbit

Also: Borel homotopy orbit.  
For an object E with a coherent G-action in an infinity-category admitting colimits, its homotopy-orbit object is colim_BG E. For spectra this construction is the Borel orbit spectrum and is denoted E_hG.

Built on: Spectrum with group action; Homotopy colimit.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [RefinedTraceMethods §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower); [BordismFormalGroups §6.5 (F6.5)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (narrower); [AInfCohomology §AI.7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower).  
Needed by 4 papers (checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Homotopy orbit (spectra with S¹ or finite cyclic action)
- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Homotopy orbit (C₂-action on spectra)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Homotopy orbit spectrum (spectra; residual quotient-group action for normal subgroups)
- [Thomas Nikolaus, Peter Scholze, *On topological cyclic homology*, Acta Mathematica 221 (2018)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Homotopy orbit (spectra; residual quotient-group action for normal subgroups)

### Real rank

Also: Rank of a symmetric space; R-rank.  
The real rank of a real semisimple Lie algebra is dim_R a for a maximal abelian subspace a of the noncompact Cartan summand p, and the real rank of a Lie group with this Lie algebra is that number. Equivalently it is the maximal-flat dimension of its noncompact symmetric space, or the dimension of a maximal R-split torus in the algebraic realization.

Built on: Cartan involution; Flat in a Riemannian manifold; Maximal split Cartan subspace; Riemannian symmetric space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [RealSemisimpleLieGroups §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same); [RealSemisimpleLieGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same); [RealSemisimpleLieGroups §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Needed by 4 papers (checked):

- [Enrico Leuzinger and Robert Young, *Filling functions of arithmetic groups*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.2): as Real rank (maximal-flat definition for noncompact symmetric spaces)
- [Aaron Brown, David Fisher, Sebastian Hurtado, *Zimmer's conjecture: Subexponential growth, measure rigidity, and strong property (T)*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.1): as Real rank (real Lie-algebra rank in a lattice rank hypothesis)
- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Real rank (higher rank means at least two)
- [Mikolaj Fraczyk, Tsachik Gelander, *Infinite volume and infinite injectivity radius*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.6): as Real rank (factorwise higher-rank hypotheses)

### Restricted root system

Also: Restricted root; Restricted root system and restricted root space; Restricted root system and Θ-parabolic.  
For a real semisimple Lie algebra and a maximal split Cartan subspace a, put g_α={X:[H,X]=α(H)X for all H∈a}. The restricted roots are the nonzero α∈a* with g_α≠0, with multiplicity dim_R g_α; they form a possibly nonreduced root system.

Built on: Cartan involution; Maximal split Cartan subspace.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [RealSemisimpleLieGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same); [RealSemisimpleLieGroups §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same); [LieGroups §9.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups) (narrower).  
Needed by 4 papers (checked):

- [Aaron Brown, David Fisher, Sebastian Hurtado, *Zimmer's conjecture: Subexponential growth, measure rigidity, and strong property (T)*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.1): as Restricted root system and restricted root space (possibly nonreduced restricted root system and spaces)
- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Restricted root (restricted roots with multiplicities)
- [Steven Bradlow, Brian Collier, Oscar García-Prada, Peter B. Gothen, André Oliveira, *A general Cayley correspondence and higher rank Teichmüller spaces*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.1): as Restricted root system and Θ-parabolic (restricted roots and Θ-indexed Levi-module grouping in the nilradical)
- [Xuhua He, *Cocenters of p-adic groups, I: Newton decomposition*, Forum of Mathematics, Pi (2018)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/01F1E9B6DCF4D2EE542DC17AC8197077): as Relative root system (relative roots of a reductive group with respect to a maximal F-split torus)

### Associative ring spectrum

Also: E₁-ring spectrum; E₁-ring.  
An associative ring spectrum is a unital algebra object in spectra under smash product, with all associative and unit coherences. Equivalently it is an E_1-algebra in spectra; it is connective when its underlying spectrum has vanishing negative homotopy groups.

Built on: Smash product of spectra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableHomotopyKTheory §5.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (same); [EnhancedDerivedSheaves §E5:abstract.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (wider); [HermitianKTheoryOfPoincareCategories §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HermitianKTheoryOfPoincareCategories) (narrower).  
Needed by 3 papers (not checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Associative ring spectrum (general)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Ring spectrum (unital E₁-algebras in spectra; connectivity imposed only when stated)
- [Thomas Nikolaus, Peter Scholze, *On topological cyclic homology*, Acta Mathematica 221 (2018)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Associative ring spectrum (unital E₁-algebras in spectra; connectivity imposed only when stated)

### Block of a finite group

Also: Block; ell-block; Brauer p-block; p-block; Brauer block; block of a finite group; p-block and its ordinary characters; ℓ-block; block algebra; Irr(G,b).  
For a finite group G over a splitting field k of characteristic p, a p-block is a primitive central idempotent b of kG, or equivalently the indecomposable algebra summand kGb. In a splitting p-modular system (K,O,k), its unique lift to Z(OG) acts as identity on precisely the ordinary irreducible representations belonging to b.

Built on: Central idempotent; Splitting modular system.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [ModularCharactersAndBlocks §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularCharactersAndBlocks) (wider); [ModularCharactersAndBlocks §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularCharactersAndBlocks) (same).  
Needed by 3 papers (checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Block (nondefining-characteristic blocks of finite reductive groups)
- [Gunter Malle, Gabriel Navarro, A. A. Schaeffer Fry, Pham Huu Tiep, *Brauer’s Height Zero Conjecture*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.4): as Brauer p-block (arbitrary finite groups, odd p in the main theorem)
- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as p-block and its ordinary characters (2-blocks and their ordinary characters)

### Cuspidal representation of a finite reductive group

An irreducible characteristic-zero representation of a finite reductive group G^F is cuspidal if it has no invariants under U^F for the unipotent radical U of any proper F-stable parabolic. Equivalently every proper Harish–Chandra restriction vanishes.

Built on: Finite reductive group; Parabolic subgroup of a reductive algebraic group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [FiniteReductiveGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/FiniteReductiveGroups) (same); [SmoothRepresentationsOfLocalGroups §SR.5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 3 papers (not checked):

- [Jessica Fintzen, *Types for tame p-adic groups*, Annals of Mathematics 193 (2021), no. 1](https://annals.math.princeton.edu/2021/193-1/p04): as Cuspidal representation of a finite reductive group (complex representations of parahoric reductive quotients)
- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Finite reductive cuspidal representation (cross-characteristic coefficients; disconnected quotients tested on the identity component)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Finite reductive cuspidal representation (complex coefficients; disconnected quotients tested on the identity component)

### Deligne–Lusztig induction

Also: Deligne–Lusztig character; Deligne–Lusztig virtual representation; R_w; Lusztig induction; R_T^G.  
For an F-stable Levi L of a parabolic with unipotent radical U in a connected reductive group G, Lusztig induction R_L^G is the map on characteristic-zero representation Grothendieck groups given by the alternating compactly supported cohomology bimodule of {gU:g⁻¹F(g)∈UF(U)}. For a maximal torus L=T and a character θ of T^F, this gives the Deligne–Lusztig virtual character R_T^G(θ), with the right-action convention chosen so that an F-stable Borel gives ordinary induction of θ inflated from T^F.

Built on: Compactly supported étale cohomology; Deligne–Lusztig variety; Finite reductive group; Levi subgroup.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need. Places: [FiniteReductiveGroups §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/FiniteReductiveGroups) (narrower).  
Needed by 3 papers (checked):

- [Meinolf Geck, *Green functions and Glauberman degree-divisibility*, Annals of Mathematics 192 (2020), no. 1](https://doi.org/10.4007/annals.2020.192.1.4): as Deligne–Lusztig character (trivial torus character; R_w has no extra rank sign)
- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Deligne–Lusztig character (torus induction, chiefly θ=1)
- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Deligne–Lusztig induction (torus induction for Lusztig series; general Levi formulation)

### Derived category of an A-infinity algebra

Also: D(A).  
For a strictly unital uncurved A-infinity algebra A over a field, D(A) is the localization of the category of strictly unital right A-infinity modules at quasi-isomorphisms. Equivalently one may use the homotopy category of the differential graded category of modules with normalized higher module morphisms; modules are unbounded unless a bounded or perfect subcategory is specified.

Built on: A-n category; Cohomology category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DGAInfinity §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (same); [EnhancedDerivedSheaves §E1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Needed by 3 papers (not checked):

- [Alice Rizzardo, Michel Van den Bergh, *A k-linear triangulated category without a model*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.3): as Derived category of an A-infinity algebra (unbounded modules and the graded cohomology version of the derived category)
- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Derived category (unbounded derived infinity-category of modules over an ordinary ring)
- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Perfect derived infinity-category (perfect stable infinity-category of left modules over an associative ring)

### E-n ring spectrum

Also: E_n-algebra in spectra; E₂-ring spectrum.  
For 1≤n≤∞, an E_n-ring spectrum is a unital algebra over the little n-disks operad in the symmetric monoidal infinity-category of spectra. At n=1 this is coherent associativity, while n=∞ gives a commutative ring spectrum; connectivity refers to the underlying stable homotopy groups.

Built on: Little disks operad; Smash product of spectra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableHomotopyKTheory §5.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (same); [EnhancedDerivedSheaves §E5:abstract.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower); [GeneralizedCohomology §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Needed by 3 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as E₂-ring spectrum (connective E₂-ring spectra)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Commutative ring spectrum (n=∞; commutative ring spectra and relative commutative algebras)
- [Ruochuan Liu, Guozhen Wang, *Topological cyclic homology of local fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as E-infinity ring spectrum (n=∞; commutative ring spectra and relative commutative algebras)

### Finite-coefficient spectrum

Also: Mod-n spectrum.  
For a spectrum E and integer n≥1, the finite-coefficient spectrum E/n is cofib(n:E→E), equivalently E smashed with the mod-n Moore spectrum S/n. Its homotopy groups are the homotopy groups with Z/n coefficients and in general are not just π_*E⊗Z Z/n.

Built on: Homotopy cofiber; Smash product of spectra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableHomotopyKTheory §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (same); [StableHomotopyKTheory §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (narrower); [KTheoryFiniteLocalFields §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KTheoryFiniteLocalFields) (narrower).  
Needed by 3 papers (not checked):

- [Dustin Clausen, Akhil Mathew, Matthew Morrow, *K-theory and topological cyclic homology of henselian pairs*, Journal of the American Mathematical Society (2021)](https://math.uchicago.edu/~amathew/): as Finite-coefficient spectrum (finite coefficients in algebraic K-theory and TC)
- [Ruochuan Liu, Guozhen Wang, *Topological cyclic homology of local fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Moore spectrum (sphere as input: mod-p and mod-p^r Moore spectra); Homotopy group with finite coefficients (π_n(X/p) for TC, THH, TC− and TP; at p=2 groups may have order-four elements)
- [Thomas Nikolaus, Peter Scholze, *On topological cyclic homology*, Acta Mathematica 221 (2018)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Moore spectrum (sphere as input: mod-p and mod-p^r Moore spectra)

### Heisenberg representation

For a finite symplectic space V over a field of odd cardinality and a nontrivial additive character ψ, the Heisenberg representation is the irreducible complex representation of H(V) whose center acts by ψ. The finite Stone–von Neumann theorem specifies its unique isomorphism class; a Lagrangian polarization realizes it on functions on a complementary Lagrangian.

Built on: Heisenberg group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MetaplecticAutomorphicFormsPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicFormsPartII) (same); [MetaplecticAutomorphicFormsPartII §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicFormsPartII) (same); [MetaplecticAutomorphicFormsPartII §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicFormsPartII) (wider).  
Needed by 3 papers (not checked):

- [Jessica Fintzen, *Types for tame p-adic groups*, Annals of Mathematics 193 (2021), no. 1](https://annals.math.princeton.edu/2021/193-1/p04): as Heisenberg representation (symplectic F_p-spaces in Yu’s construction)
- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Heisenberg representation (η of J^1 containing a self-dual semisimple character of H^1; coefficients of characteristic different from p)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Heisenberg representation (complex η of J^1 containing a skew semisimple character of H^1)

### Homotopy cartesian square

Also: Homotopy pullback square; Fiber square; Cartesian square in an infinity category.  
A homotopy-coherently commutative square with vertices A,B,C,D is homotopy cartesian when the induced map A→B×_D C is an equivalence. The pullback is computed in the relevant infinity-category, so a specified coherent commutativity datum is part of the square.

Built on: Homotopy limit.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableHomotopyKTheory §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (narrower); [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (wider); [SchemeAndStackFoundations §1.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 3 papers (not checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Homotopy cartesian square (squares of spectra)
- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as Cartesian square in an ∞-category (homotopy pullbacks in derived and other infinity categories)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as 2-Cartesian square of groupoids (groupoids with specified isomorphisms in the homotopy fiber product)

### Minimal element of a local field extension

Also: F-minimal element; Minimal element; Minimal element over a local field.  
A nonzero element β generating a finite extension E/F of nonarchimedean local fields is minimal over F if gcd(v_E(β),e(E/F))=1 and the residue of β^{e(E/F)}π_F^{−v_E(β)} generates the residue extension k_E/k_F. Here v_E(π_E)=1; the residue condition is independent of the chosen uniformizer π_F.

Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 3 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Minimal element (nonzero generators of finite local field extensions)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Minimal element (minimal elements for the base of the simple-character recursion)
- [Colin J. Bushnell and Guy Henniart, *Higher ramification and the local Langlands correspondence*, Annals of Mathematics 185 (2017), no. 3](https://annals.math.princeton.edu/2017/185-3/p05): as Minimal element (negative-valuation generators of parameter fields)

### Monoidal infinity-category

Also: Symmetric monoidal infinity-category.  
A monoidal infinity-category is an infinity-category with a tensor product and unit equipped with coherent associativity and unit data, equivalently an associative algebra object in infinity-categories with their Cartesian product. A symmetric monoidal infinity-category carries the compatible coherent permutation symmetries as well.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §E5:abstract.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (wider); [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Needed by 3 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Monoidal infinity-category (monoidal and symmetric monoidal categories of spectra, modules and stable categories)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Symmetric monoidal infinity category (symmetric monoidal infinity-categories, including spectra under smash product)
- [Thomas Nikolaus, Peter Scholze, *On topological cyclic homology*, Acta Mathematica 221 (2018)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Symmetric monoidal ∞-category (symmetric monoidal infinity-categories, including spectra under smash product)

### Symmetric form

Also: Hermitian form; Unimodular symmetric form.  
Let R have a coefficient duality D(P)=Hom_R(P,M) on finite projective modules, with transpose involution T on M-valued bilinear forms. A symmetric form is b with Tb=b, and it is unimodular if its adjoint P→DP is an isomorphism; an isometry is an invertible linear map pulling back one form to the other.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Needed by 3 papers (not checked):

- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Symmetric form (unimodular M-valued forms on finite projective left R-modules)
- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Hermitian form (nondegenerate ε-hermitian forms over fields with involution; either sign, arbitrary Witt index)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Hermitian form (nondegenerate ε-hermitian forms over fields with involution; either sign, arbitrary Witt index)

### Twisted Jacquet module

Also: Twisted coinvariant module.  
For a representation V of a group containing U and a character θ:U→C×, the twisted Jacquet module is V_{U,θ}=V/span{uv−θ(u)v}. The normalizer of U preserving θ acts on this quotient; normalized variants additionally twist this action by a specified square root of the modulus character.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (same); [SmoothRepresentationsOfLocalGroups §SR.2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (same); [SmoothRepresentationsOfLocalGroups §SR.2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 3 papers (not checked):

- [Hiraku Atobe, Satoshi Kondo, Seidai Yasuda, *Local newforms for the general linear groups over a non-archimedean local field*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Twisted Jacquet module (mirabolic derivatives with |det|^{-1/2} action, trivial or generic θ)
- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Jacquet module (trivial unipotent character; unnormalized quotient or δ_P^(-1/2)-normalized Levi action)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Jacquet module (trivial unipotent character; unnormalized quotient or δ_P^(-1/2)-normalized Levi action)

### Verdier quotient

Also: Verdier localization; Stable categorical quotient.  
For a full stable subcategory A of a stable infinity-category C, the Verdier quotient C/A is universal for exact functors out of C sending A to zero. It is the localization at maps whose cofibers lie in A; idempotent completion is a separate operation, and compatible duality or Poincaré structures can be carried through this quotient when the subcategory is stable under duality.

Built on: Stable infinity-category; Infinity-categorical localization.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [EnhancedDerivedSheaves §E5:abstract.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (same).  
Needed by 3 papers (not checked):

- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Verdier localization (Verdier localization and compatible Poincaré localization sequences)
- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Verdier quotient (stable categorical quotient, then idempotent completion)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Verdier quotient of a stable infinity category (stable infinity-categories, followed by idempotent completion when required)

### Adjoint L-function

For an automorphic representation π with local Langlands parameters, its adjoint L-function is the Euler product of local L-factors obtained by applying the adjoint representation of the dual group on the relevant Lie algebra, with the central trivial part removed when that is the convention. For GL₂ the representation is on sl₂ and the unramified factor is ∏_{u∈{α/β,1,β/α}}(1−u q⁻ˢ)⁻¹; a partial L-function omits a specified set of places.

Built on: Asai L-function; Automorphic L-function; Standard automorphic L-function.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need. Places: [AutomorphicLFunctionsAndLocalFactors §AL.3.16.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower).  
Needed by 2 papers (in doubt):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Adjoint L-function (unitary groups, Asai sign (−1)^m)
- [Paul D. Nelson, *Quantum variance on quaternion algebras, III*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.3): as Adjoint L-function (partial GL₂ adjoint L-value at 1, omitting ramified and infinite factors)

### Admissible smooth representation

Also: Admissible representation.  
A smooth representation V of a locally profinite group G over a field is admissible if V^K is finite-dimensional for every compact open subgroup K. Smoothness means that each vector has open stabilizer, and is part of this definition.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (wider).  
Needed by 2 papers (not checked):

- [Hiraku Atobe, Satoshi Kondo, Seidai Yasuda, *Local newforms for the general linear groups over a non-archimedean local field*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Admissible representation (complex GL_n(F) representations)
- [Wee Teck Gan, Gordan Savin, *Howe duality and dichotomy for exceptional theta correspondences*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/232-1): as Admissible representation (complex representations of reductive p-adic groups)

### Almost simple Lie group

Also: Simple Lie group; Almost-simple Lie group.  
An almost simple Lie group is a connected nonabelian real Lie group with simple Lie algebra. This permits discrete central normal subgroups, so abstract group simplicity or a trivial center must be imposed separately.

Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [RealSemisimpleLieGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same).  
Needed by 2 papers (checked):

- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Simple Lie group (simple factors of semisimple real groups)
- [Mikolaj Fraczyk, Tsachik Gelander, *Infinite volume and infinite injectivity radius*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.6): as Simple Lie group (simple factors of semisimple real groups)

### Artinian local coefficient algebra

Also: Artinian coefficient algebra.  
For a complete local ring O with residue field k, an Artinian local coefficient algebra is a local Artinian O-algebra A with a specified identification A/m_A≃k compatible with that of O. Morphisms are local O-algebra maps inducing the identity on k; the complete Noetherian local coefficient category replaces Artinian by complete Noetherian local and uses continuous maps.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [GlobalGaloisDeformations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalGaloisDeformations) (same); [LocalGaloisDeformationRings §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (wider); [DeformationAndDerivedPatchingAlgebra §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra) (same).  
Needed by 2 papers (not checked):

- [Srikanth B. Iyengar, Chandrashekhar B. Khare, Jeffrey Manning, *Congruence modules and the Wiles-Lenstra-Diamond numerical criterion in higher codimensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/238-3): as Artinian local coefficient algebra (coefficient categories A_O and CNL_O in Galois deformation theory)
- [Gebhard Böckle, Michael Harris, Chandrashekhar Khare, Jack A. Thorne, *Ĝ-local systems on smooth projective curves are potentially automorphic*, Acta Mathematica (2019)](https://www.maths.cam.ac.uk/person/jat58?page=2): as Artinian coefficient algebra (Artinian local O-algebras with fixed residue field k)

### Automorphism action on characters and blocks

Also: Action on characters and blocks; Automorphism action on a block.  
An automorphism a of a finite group G acts on characters by (a·χ)(g)=χ(a⁻¹(g)) and on its group algebra by Σ c_g g ↦ Σ c_g a(g). Its action on primitive central idempotents transports blocks, and the block stabilizer is the subgroup of automorphisms fixing the chosen block.

Built on: Block of a finite group; Central idempotent.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need. Places: [ModularCharactersAndBlocksPartII §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCharactersAndBlocksPartII) (narrower).  
Needed by 2 papers (checked):

- [Gunter Malle, Gabriel Navarro, A. A. Schaeffer Fry, Pham Huu Tiep, *Brauer’s Height Zero Conjecture*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.4): as Automorphism action on a block (block stabilizer restricted to a defect-group centralizer)
- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Action on characters and blocks (simultaneous stabilizers of characters, blocks and local subgroups)

### Beta-extension

Also: β-extension.  
A beta-extension is an extension κ to the type group J of the Heisenberg representation η associated to a simple or semisimple character, selected by compatibility with its centralizer and with transfer to maximal centralizer orders. In the maximal self-dual case κ must extend further to J^+, and its restriction to a pro-p Sylow subgroup of J is intertwined by the full intertwining set of the character; equivalently the maximal construction extends the intermediate representation on P^1(Λ_m,E)J^1(Λ_M) which restricts to η_M and induces to the same representation of P^1(Λ_m) as η_m. For nonmaximal orders the term is relative to a chosen maximal extension via the canonical transfer compatibility, and twists by permitted quotient characters give other beta-extensions.

Built on: Heisenberg representation; Self-dual semisimple character; Transfer of semisimple characters; Intertwining of subgroup representations; Endomorphism filtration of a lattice sequence; Parahoric subgroup.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups).  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Beta-extension (maximal cuspidal self-dual strata; pro-p Sylow intertwining characterization)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Beta-extension (maximal skew semisimple construction using the intermediate Heisenberg representation)

### Bousfield localization

For a spectrum E, Bousfield localization L_E is the reflective localization of spectra at maps f for which E∧f is an equivalence. An E-local spectrum receives a contractible mapping space from every E-acyclic spectrum and all its shifts, where E-acyclic means E∧X≃0.

Built on: Smash product of spectra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BordismFormalGroups §F6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (same).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Bousfield localization (integral KU-localization L₁)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Bousfield localization (homological localization of spectra, including induced E₁-ring structures); Acyclic spectrum (the explicitly included E-acyclicity condition E∧X≃0); Homological equivalence of spectra (E-equivalences: maps f with E∧f a stable equivalence); Local spectrum (E-local spectra, defined by mapping-space orthogonality to E-acyclics)

### Brauer pair

Also: B-subpair; block subpair.  
For a block b of kG in characteristic p, a b-Brauer pair is a pair (Q,c) with Q a p-subgroup, c a block of kC_G(Q), and Br_Q(b)c=c. The containment (Q,c)≤(P,d) means Q≤P and every primitive idempotent i of (kG)^P with Br_P(i)d≠0 also satisfies Br_Q(i)c≠0.

Built on: Block of a finite group; Brauer homomorphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [ModularCharactersAndBlocks §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularCharactersAndBlocks) (same).  
Needed by 2 papers (checked):

- [Gunter Malle, Gabriel Navarro, A. A. Schaeffer Fry, Pham Huu Tiep, *Brauer’s Height Zero Conjecture*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.4): as Brauer pair (maximal pairs at a defect group)
- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Brauer pair (general pairs and their containment order)

### Brown–Peterson spectrum

Also: BP.  
At a prime p, the Brown–Peterson spectrum BP is the summand of p-local complex cobordism selected by the p-typical idempotent. With a standard choice of generators its coefficient ring is Z_(p)[v₁,v₂,…], |v_i|=2(p^i−1), and its orientation classifies the universal p-typical formal group law.

Built on: Complex cobordism spectrum; p-typical formal group law.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BordismFormalGroups §F3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (same).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Brown–Peterson spectrum (general)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Brown–Peterson spectrum (p-typical retract of MU_(p) with chosen polynomial generators)

### Canonical bundle

Also: Canonical bundle and holomorphic differentials; canonical line bundle; holomorphic cotangent bundle; pluricanonical differentials.  
For a complex manifold X of complex dimension d, the canonical bundle is K_X=∧ᵈT^{*1,0}X; its global holomorphic sections are holomorphic top-degree forms. Its mth tensor power gives pluricanonical forms, and a square root is a line bundle S together with an isomorphism S⊗²≃K_X.

Built on: Invertible sheaf; Smooth morphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [ComplexManifolds §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexManifolds) (same); [K3Surfaces §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3Surfaces) (narrower); [StableReduction §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (narrower); [ExoticMonoidalStructuresAndAbstractAutomorphicity §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExoticMonoidalStructuresAndAbstractAutomorphicity) (narrower).  
Needed by 2 papers (checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Canonical sheaf (smooth surfaces over a field)
- [Steven Bradlow, Brian Collier, Oscar García-Prada, Peter B. Gothen, André Oliveira, *A general Cayley correspondence and higher rank Teichmüller spaces*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.1): as Canonical bundle and holomorphic differentials (Riemann surface, pluricanonical sections and a chosen theta characteristic)

### Coarse restricted root

Also: Coarse root.  
Two restricted roots are coarsely equivalent if one is a positive real multiple of the other. A coarse restricted root is an equivalence class ξ, and its root space is g_ξ=⊕_{α∈ξ}g_α.

Built on: Restricted root system.  
Tau Ceti roadmaps: no roadmap defines it.  
Needed by 2 papers (checked):

- [Aaron Brown, David Fisher, Sebastian Hurtado, *Zimmer's conjecture: Subexponential growth, measure rigidity, and strong property (T)*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.1): as Coarse restricted root (general)
- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Coarse restricted root (general)

### Complex cobordism spectrum

Also: MU.  
The complex cobordism spectrum MU is the Thom spectrum of the universal stable complex vector bundle. A model has its 2n-indexed space the Thom space of the tautological rank-n complex bundle over BU(n), with stabilization by a trivial complex line; its homology represents stable complex bordism.

Built on: Universal vector bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §G5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [GeneralizedCohomology §G5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (wider).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Complex cobordism spectrum (general)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Complex bordism spectrum (MU built from universal complex vector bundles)

### Connective cover

For a t-structure in homological indexing, the n-connective cover τ_≥n X→X is terminal among maps Y→X with Y∈C_≥n. For spectra it retains π_iX for i≥n and kills the groups below n, so τ_≥n is right adjoint to the inclusion of n-connective objects.

Built on: t-structure; Spectrum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §G3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower); [GeneralAlgebraicKTheoryPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheoryPartII) (same).  
Needed by 2 papers (not checked):

- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Connective cover (connective and shifted connective covers of spectra and derived modules)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Connective cover (τ_≥0 of spectra, with induced associative ring structure)

### Convergence of a spectral sequence

Also: Spectral sequence convergence; Abutment.  
For a cohomological spectral sequence with d_r of bidegree (r,1−r), convergence to H* means specified isomorphisms E_∞^{p,q}≃F^pH^{p+q}/F^{p+1}H^{p+q} for exhaustive separated decreasing filtrations, with completeness additionally required for strong convergence. In the finite-filtration case used here these requirements coincide; convergence in a stated degree range imposes the identifications only in that range.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpectralSequencesAndConvergence §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpectralSequencesAndConvergence) (wider); [SpectralSequencesAndConvergence §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpectralSequencesAndConvergence) (wider).  
Needed by 2 papers (not checked):

- [Tim Browning, Will Sawin, *A geometric version of the circle method*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.4): as Spectral sequence convergence (finite filtration; cohomology identification only for i>−B)
- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Conditionally convergent descent spectral sequence (conditionally convergent descent spectral sequence of a Postnikov tower)

### Defect group of a block

Also: Defect group; block defect group.  
For a block b of a finite group in characteristic p, a defect group is a p-subgroup D maximal under inclusion among Q with Br_Q(b)≠0. Its order pᵈ defines the defect d of b, and choices of D are conjugate.

Built on: Block of a finite group; Brauer homomorphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [ModularCharactersAndBlocks §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularCharactersAndBlocks) (wider).  
Needed by 2 papers (checked):

- [Gunter Malle, Gabriel Navarro, A. A. Schaeffer Fry, Pham Huu Tiep, *Brauer’s Height Zero Conjecture*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.4): as Defect group (general)
- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Defect group of a block (general)

### Dual finite reductive group

A dual pair of connected reductive groups over finite fields has exchanged character and cocharacter lattices and exchanged roots and coroots, with compatible Frobenius actions. A choice of roots-of-unity identifications realizes the duality between rational torus characters on one side and rational semisimple torus elements on the other.

Built on: Finite reductive group; Root datum.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ReductiveGroupsPartII §RG2.5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [ExceptionalThetaCorrespondencesForG2 §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExceptionalThetaCorrespondencesForG2) (narrower).  
Needed by 2 papers (not checked):

- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Dual finite reductive group (dual groups and rational torus-character parameters)
- [Wee Teck Gan, Gordan Savin, *Howe duality and dichotomy for exceptional theta correspondences*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/232-1): as Langlands dual group (complex Langlands duals of split PGL_3, G_2 and PGSp_6)

### Endomorphism filtration of a lattice sequence

Also: Lattice filtration; Hereditary-order filtration.  
For a lattice sequence Λ on V, its endomorphism filtration is a_m(Λ)={x∈End_F(V):xΛ(k)⊂Λ(k+m) for all k}, and ν_Λ(x)=sup{m:x∈a_m}, with ν_Λ(0)=∞. The hereditary order is a₀, its radical is a₁, its unit group is P(Λ)=a₀^× and its positive congruence groups are P^m(Λ)=1+a_m for m≥1. For a semisimple algebra E acting on V, the centralizer filtration is b_m=a_m∩End_E(V), and intersections with isometry groups give the corresponding classical filtrations.

Built on: Lattice sequence.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups).  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Lattice filtration (endomorphism orders, congruence groups and centralizer intersections)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Lattice filtration (endomorphism orders and their classical-group intersections)

### Fiber sequence

Also: Fibre sequence; Homotopy fiber sequence.  
A fiber sequence in a pointed infinity-category is a pair of composable maps A→B→C together with a nullhomotopy identifying A with the homotopy fiber of B→C. In a stable infinity-category this is equivalent to being a cofiber sequence, with the same specified maps and coherence.

Built on: Homotopy fiber; Stable infinity-category.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [EnhancedDerivedSheaves §E0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves); [GeneralAlgebraicKTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory); [StableHomotopyKTheory §2.36](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory).  
Needed by 2 papers (not checked):

- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Fibre sequence (general)
- [Thomas Nikolaus, Peter Scholze, *On topological cyclic homology*, Acta Mathematica 221 (2018)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Fiber sequence (stable infinity-categories, with cofiber and equalizer descriptions)

### Finite spectrum

A finite spectrum is an object of the thick subcategory generated by the sphere, equivalently a retract of a spectrum with finitely many cells. At a fixed prime, a nonzero finite p-local spectrum has chromatic type n if K(i)_* vanishes for i<n and K(n)_* does not vanish.

Built on: Spectrum; Morava K-theory.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §G5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [BordismFormalGroups §F6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (narrower); [ChromaticHomotopyTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ChromaticHomotopyTheory) (narrower).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Finite spectrum (finite spectra and finite p-local spectra of specified chromatic type)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Type-n complex (p-localized suspension spectra of finite pointed CW complexes of chromatic type n≥1)

### Finite Weil representation

Also: Weil extension; Weil representation.  
For a finite symplectic space V over F_q with q odd and a nontrivial additive character ψ, let ρ_ψ be the irreducible representation of its Heisenberg group with central character ψ. Intertwining ρ_ψ with its symplectic transforms gives a projective Sp(V)-action; a chosen standard linearization gives the Weil representation and the extension of ρ_ψ to Sp(V)⋉H(V).

Built on: Heisenberg group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MetaplecticAutomorphicFormsPartII §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicFormsPartII) (same); [MetaplecticAutomorphicFormsPartII §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicFormsPartII) (same); [MetaplecticAutomorphicFormsPartII §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicFormsPartII) (wider).  
Needed by 2 papers (not checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Weil extension (distinguished extension, transported to a unipotent quotient and restricted to a finite component-group centralizer)
- [Jessica Fintzen, *Types for tame p-adic groups*, Annals of Mathematics 193 (2021), no. 1](https://annals.math.princeton.edu/2021/193-1/p04): as Finite Weil representation (standard normalized extension to Sp(V)⋉H(V) over F_p, p odd)

### Hecke operator

For a locally compact group with compact open subgroup K and a double coset KgK that is a finite union of right K-cosets, the Hecke operator on right K-invariant functions is T_{KgK}f(x)=Σ_{αK⊂KgK}f(xα). Equivalently it is convolution with the double-coset characteristic function when Haar measure is normalized by vol(K)=1.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdelicUnitaryGroupsAndAlgebraicModularForms §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/AdelicUnitaryGroupsAndAlgebraicModularForms) (wider); [SmoothRepresentationsOfLocalGroups §SR.1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (wider); [ArithmeticLocallySymmetricSpaces §ALS.3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower); [QuaternionicModularForms §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuaternionicModularForms) (narrower).  
Needed by 2 papers (not checked):

- [Paul D. Nelson, *Quantum variance on quaternion algebras, III*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.3): as Hecke operator (norm-valuation-one quaternionic double coset: q+1 split cosets or one ramified coset)
- [Srikanth B. Iyengar, Chandrashekhar B. Khare, Jeffrey Manning, *Congruence modules and the Wiles-Lenstra-Diamond numerical criterion in higher codimensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/238-3): as Hecke operator (double-coset correspondences on integral cohomology and homology, including changes of level)

### Homotopy fiber

Also: Derived fiber.  
For a morphism f:X→Y in a pointed infinity-category with pullbacks, its homotopy fiber is the pullback of X→Y←0, with its induced map to X and nullhomotopy. In a stable infinity-category its suspension is the homotopy cofiber of f.

Built on: Homotopy limit.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §E0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Needed by 2 papers (not checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Homotopy fiber (stable infinity-categories)
- [Dustin Clausen, Akhil Mathew, Matthew Morrow, *K-theory and topological cyclic homology of henselian pairs*, Journal of the American Mathematical Society (2021)](https://math.uchicago.edu/~amathew/): as Homotopy fiber (spectra; cofibers recovered by suspension)

### Idempotent completion

Also: Karoubi envelope; Karoubian completion.  
The idempotent completion of an infinity-category C is its universal fully faithful enlargement in which every coherent idempotent admits a splitting. For a small stable C it is the closure of its Yoneda image under retracts, equivalently the subcategory of compact objects of Ind(C).

Built on: Ind-completion.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §E5:abstract.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (same).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Idempotent completion (small stable categories)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Idempotent-complete infinity category (idempotent-complete infinity-categories and closure under coherent retracts)

### Ind-completion

For a small infinity-category C, Ind(C) is the full subcategory of space-valued presheaves generated by representables under filtered colimits. More generally Ind_κ uses κ-filtered colimits, and an object is κ-compact when maps out of it preserve such colimits.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §G2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [EnhancedDerivedSheaves §E0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Ind-completion (stable Ind-categories and κ-compact objects)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Ind-completion (filtered-colimit completion and its κ-compact subcategories)

### Integral perfectoid ring

Also: Perfectoid ring; Integral perfectoid algebra.  
An integral perfectoid ring is a commutative ring R complete for a principal ideal (ϖ), with ϖ^p dividing p, surjective Frobenius on R/p, and principal kernel of the Fontaine map θ:W(R^♭)→R, where R^♭=lim_{x↦x^p}R/p. Over a perfectoid field K one may impose the stricter integral K°-algebra convention of K°-flatness, almost saturation and the Frobenius isomorphism R/t^{1/p}≃R/t.

Built on: Almost element module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P1.24](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same); [PerfectoidSpacesPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpacesPartII) (narrower).  
Needed by 2 papers (not checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Integral perfectoid ring (general integral perfectoid rings allowing p-torsion)
- [Bhargav Bhatt, *On the direct summand conjecture and its derived variant*, Inventiones Mathematicae 212 (2018)](https://link.springer.com/article/10.1007/s00222-017-0768-7): as Integral perfectoid algebra (flat almost-saturated integral algebras over K° with chosen roots of t)

### Integrated representation

For a strongly continuous unitary representation π of a locally compact group with fixed left Haar measure, its integrated representation sends f∈L¹(G) to π(f)v=∫_G f(g)π(g)v dg. This is a bounded operator defined by vector integration, equivalently by integrating all matrix coefficients.

Built on: Convolution; Strongly continuous unitary representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [SmoothBanachRepresentations §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SmoothBanachRepresentations) (narrower); [AutomorphicFormsOnReductiveGroups §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower).  
Needed by 2 papers (checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Integrated representation (Schwartz test functions and right regular action)
- [Paul D. Nelson, *Quantum variance on quaternion algebras, III*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.3): as Integrated representation (smooth compactly supported functions in admissible real-group representations)

### Intersection cohomology complex

Also: IC complex; Middle extension; Intersection complex.  
For a dense smooth stratum U of a pure d-dimensional variety Z and a local system L on U, the perverse-normalized intersection cohomology complex is IC_Z(L)=j_{!*}(L[d]). Here j_{!*} is the image of {}^pH⁰(j_!L[d])→{}^pH⁰(Rj_*L[d]) in the perverse heart; extension to a larger ambient variety is by the closed inclusion.

Built on: Constructible adic derived category; Derived direct image; Extension by zero; Lisse l-adic sheaf; Perverse sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EtaleDualityAndPerverseSheaves §2.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (same); [EtaleDualityAndPerverseSheaves §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (wider); [GlobalShtukasAndFunctionFieldLanglands §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [GlobalShtukasAndFunctionFieldLanglands §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (wider).  
Needed by 2 papers (not checked):

- [Meinolf Geck, *Green functions and Glauberman degree-divisibility*, Annals of Mathematics 192 (2020), no. 1](https://doi.org/10.4007/annals.2020.192.1.4): as Intersection cohomology complex (irreducible equivariant local systems on unipotent classes)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Intersection complex (bounded shtuka stacks and relative Satake normalization)

### Intertwining of subgroup representations

Also: Intertwining; Intertwining set.  
For subgroups H₁,H₂ of a group G and representations λ₁,λ₂ over a common field, g∈G intertwines them if Hom_{gH₁g⁻¹∩H₂}(λ₁^g,λ₂)≠0, where λ₁^g(ghg⁻¹)=λ₁(h). The set of such g is their intertwining set; conjugacy of the pairs additionally requires gH₁g⁻¹=H₂ and an isomorphism λ₁^g≅λ₂.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.3a.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower); [InductionRestriction §Layer 4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/InductionRestriction) (narrower).  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Intertwining (smooth representations and characters of compact open subgroups)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Intertwining (smooth complex representations and characters of compact open subgroups)

### Irreducible lattice

For a connected center-free semisimple Lie group G with no compact factors, a lattice Γ is irreducible if its projection to every nontrivial proper normal factor is dense. For groups with finite center one uses the corresponding adjoint or finite central cover formulation.

Built on: Lattice in a Lie group; Lattice in a locally compact group; Semisimple Lie group; Semisimple Lie group without compact factors; Semisimple factor.  
Tau Ceti roadmaps: roadmaps use it without defining it. Places: [ShimuraVarieties §7.0d](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties).  
Needed by 2 papers (checked):

- [Enrico Leuzinger and Robert Young, *Filling functions of arithmetic groups*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.2): as Irreducible lattice (noncompact symmetric spaces and their lattices)
- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Irreducible lattice and Γ-factor (semisimple lattices plus the stated Γ-factor convention)

### Lattice sequence

Also: Periodic lattice sequence.  
A lattice sequence on a finite-dimensional vector space over a discretely valued field F is a decreasing map Λ:Z→{full O_F-lattices} equipped with a positive period e such that Λ(k+e)=π_FΛ(k); repeated terms are permitted. An O_E-lattice sequence for a finite field extension is stable under O_E and periodic under π_E, and for E=∏E_i one requires splitting by the central idempotents and imposes these conditions on each summand. In the product convention set e(Λ_E)=gcd_i e(Λ_i|O_{E_i}); for a common O_F-period this is e(Λ|O_F)/lcm_i e(E_i/F).

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ReductiveGroupsPartII §RG2.2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Lattice sequence (possibly non-strict O_F- and O_E-sequences, including products of field extensions)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Lattice sequence (possibly non-strict self-dual sequences with the stated indexing normalization)

### Levi subgroup

A Levi subgroup of a parabolic subgroup P of a reductive algebraic group is a reductive complement L to its unipotent radical, so multiplication gives P=L⋉R_u(P). For a cocharacter parabolic P(λ), its standard Levi is C_G(λ); rational split Levis are centralizers of split tori.

Built on: Algebraic centralizer; Cocharacter; Parabolic subgroup of a reductive algebraic group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroups §Layer 7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (same); [LanglandsParameterStacks §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (wider); [RealSemisimpleLieGroups §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Needed by 2 papers (not checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Levi subgroup (cocharacter centralizer in a connected reductive group)
- [Jessica Fintzen, *Types for tame p-adic groups*, Annals of Mathematics 193 (2021), no. 1](https://annals.math.princeton.edu/2021/193-1/p04): as Levi subgroup (rational Levi subgroup of a reductive group over a nonarchimedean local field)

### Locally symmetric orbifold

Also: X-orbifold; Locally symmetric space.  
A locally symmetric orbifold of noncompact type is a quotient Λ\X of a simply connected Riemannian symmetric space of noncompact type by a discrete effective group of isometries. Local charts are finite-stabilizer quotients, and its volume is the quotient Riemannian measure weighted locally by reciprocal stabilizer orders.

Built on: Riemannian symmetric space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ArithmeticLocallySymmetricSpaces §ALS.0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower); [RealSemisimpleLieGroups §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower); [ArithmeticLocallySymmetricSpaces §ALS.0.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower).  
Needed by 2 papers (not checked):

- [Mikolaj Fraczyk, Tsachik Gelander, *Infinite volume and infinite injectivity radius*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.6): as Locally symmetric orbifold (discrete subgroups, with torsion allowed)
- [Srikanth B. Iyengar, Chandrashekhar B. Khare, Jeffrey Manning, *Congruence modules and the Wiles-Lenstra-Diamond numerical criterion in higher codimensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/238-3): as Arithmetic locally symmetric space (adelic arithmetic PGL_2 quotient, a manifold at sufficiently small level)

### Mapping spectrum

Also: Function spectrum.  
For X,Y in a stable infinity-category, the mapping spectrum Map^Sp(X,Y) has nth space Map(X,Σ^nY), with the loop equivalences supplied by stability. Its π_k is Hom_{hC}(Σ^kX,Y), and for derived module categories it is the spectrum associated to derived Hom.

Built on: Stable infinity-category; Spectrum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §6.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (same).  
Needed by 2 papers (not checked):

- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as Mapping spectrum (general)
- [Thomas Nikolaus, Peter Scholze, *On topological cyclic homology*, Acta Mathematica 221 (2018)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Mapping spectrum (spectral enrichment of a stable infinity-category)

### Maximal split Cartan subspace

Also: Maximal abelian subspace of the noncompact part.  
For a real semisimple Lie algebra with Cartan decomposition g=k⊕p, a maximal split Cartan subspace is an inclusion-maximal abelian linear subspace a⊂p. Its exponential is the connected split abelian subgroup A in the associated real group.

Built on: Cartan involution.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [RealSemisimpleLieGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same); [LieGroups §9.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups) (narrower).  
Needed by 2 papers (checked):

- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Maximal split Cartan subspace (general)
- [Mikolaj Fraczyk, Tsachik Gelander, *Infinite volume and infinite injectivity radius*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.6): as Maximal split Cartan subspace (general)

### Module spectrum

For an associative algebra A in a monoidal infinity-category, a left A-module is an object M with an action A⊗M→M satisfying associative and unit identities with all higher coherences. For A a ring spectrum this is a module spectrum, and for sheaves the tensor product is sheafified so the same definition gives modules over a sheaf of ring spectra.

Built on: Associative ring spectrum; Monoidal infinity-category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §E5:abstract.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (same); [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [EnhancedDerivedSheaves §E5:spectra-comparison](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Module spectrum (modules over ring spectra and spectral ring sheaves)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Module spectrum (right modules over an E₁-ring, with derived relative tensor products)

### Monoid ring spectrum

Also: Spectral monoid ring; Spectral group ring; Spherical polynomial algebra.  
For an associative ring spectrum A and a topological monoid M, the monoid ring spectrum is A[M]=A∧Σ∞_+M, with multiplication induced by those of A and M. If A is commutative and M is a commutative monoid, this is a commutative A-algebra; polynomial notation A[z₁,…,z_r] denotes the case M=N^r. This monoid polynomial algebra is not in general the free E∞-algebra on r degree-zero classes.

Built on: Associative ring spectrum; Suspension spectrum; Smash product of spectra; E-n ring spectrum.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GeneralAlgebraicKTheoryPartII §5.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheoryPartII) (narrower); [RefinedTraceMethodsPartII §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethodsPartII) (narrower).  
Needed by 2 papers (not checked):

- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Spectral group ring (A[G] for an E₁-ring A and a discrete group G)
- [Ruochuan Liu, Guozhen Wang, *Topological cyclic homology of local fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Spherical polynomial algebra (commutative spherical Witt base and the monoid N^{n+1})

### Morava K-theory

For a prime p and height n≥1, Morava K-theory K(n) is the p-typical periodic homology theory with coefficients F_p[v_n,v_n^{-1}], |v_n|=2(p^n−1), realized by the standard BP-module quotient killing p and all v_i for i≠n and then inverting v_n. Set K(0)=HQ; chromatic detection uses the resulting homology theories rather than a choice of multiplicative structure on this quotient.

Built on: Brown–Peterson spectrum; Eilenberg–Mac Lane spectrum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BordismFormalGroups §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (same); [ChromaticHomotopyTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ChromaticHomotopyTheory) (narrower).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Morava K-theory (chromatic type and finite localization)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Morava K-theory (K(n) at a fixed prime; K(0)=HQ)

### Moy–Prasad filtration

For a point x in the Bruhat–Tits building, Moy–Prasad filtrations consist of subgroups G_{x,r} for r≥0 and Lie lattices g_{x,r} for real r, assembled from torus filtrations and root terms at thresholds r−α(x). Set G_{x,r+}=⋃_{s>r}G_{x,s}, similarly for Lie lattices, take G_{x,0} to be the connected parahoric, and define the dual filtration by g*_{x,r}={λ:λ(g_{x,(-r)+})⊂m_F}.

Built on: Bruhat–Tits building; Root subgroup filtration; Parahoric group scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroupsPartII §RG2.3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same).  
Needed by 2 papers (not checked):

- [Jessica Fintzen, *Types for tame p-adic groups*, Annals of Mathematics 193 (2021), no. 1](https://annals.math.princeton.edu/2021/193-1/p04): as Moy–Prasad filtration (group, Lie and dual filtrations with tame descent)
- [Xuhua He, *Cocenters of p-adic groups, I: Newton decomposition*, Forum of Mathematics, Pi (2018)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/01F1E9B6DCF4D2EE542DC17AC8197077): as Moy–Prasad filtration (integral-depth filtration at an alcove barycenter)

### Nonconnective algebraic K-theory

Also: Non-connective K-theory.  
Nonconnective algebraic K-theory of a small idempotent-complete stable category C is the localizing extension of connective K-theory obtained by stabilizing the iterated suspension deloopings: K(C)=colim_m Ω^m K^cn(Σ^m C). Its nonnegative groups agree with connective K-theory and its negative groups are retained; for a ring or space one applies it to the category of perfect modules.

Built on: Connective algebraic K-theory; Categorical suspension; Perfect complex.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RefinedTraceMethods §4.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (same); [GeneralAlgebraicKTheory §10.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (narrower); [GeneralAlgebraicKTheoryPartII §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheoryPartII) (narrower).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Nonconnective algebraic K-theory (small stable categories and Perf(X))
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Nonconnective algebraic K-theory (K of perfect right modules; stabilization by categorical suspension)

### p-localization of a spectrum

For a prime p, the p-localization of a spectrum E is E_(p)=E∧S_(p), where multiplication by every integer prime to p has been inverted on the sphere. Its homotopy groups are π_i(E)⊗Z Z_(p), and it is distinct from derived p-completion.

Built on: Spectrum; Smash product of spectra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as p-localization of a spectrum (general)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as p-local spectrum (p-local objects: multiplication by every integer prime to p is invertible)

### p-typical formal group law

Also: p-typicality.  
Over a torsion-free Z_(p)-algebra, a one-dimensional commutative formal group law is p-typical if its normalized logarithm over the rationalization is Σ_{i≥0}l_i x^{p^i}, with l₀=1. Over a general Z_(p)-algebra the same convention is given by base change of the universal p-typical law over the polynomial ring Z_(p)[v₁,v₂,…] in a chosen standard coordinate.

Built on: Complex orientation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BordismFormalGroups §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (same); [BordismFormalGroups §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (narrower).  
Needed by 2 papers (not checked):

- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as p-typical formal group law (torsion-free BP coefficients and Quillen p-typicalization)
- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as p-typical formal group law (torsion-free Z_(p)-algebras; logarithms and the Quillen idempotent)

### Positive root system

Also: System of positive roots; Simple restricted roots and positive roots.  
For a finite crystallographic real root system, possibly nonreduced, a positive system is the set of roots on which a fixed functional, nonzero on every root, is positive. Its simple roots are the positive roots not expressible as a sum of two positive roots; every root is an integral combination of these with coefficients all nonnegative or all nonpositive.

Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [RealSemisimpleLieGroups §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower); [LieGroups §9.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups) (narrower).  
Needed by 2 papers (checked and corrected):

- [Aaron Brown, David Fisher, Sebastian Hurtado, *Zimmer's conjecture: Subexponential growth, measure rigidity, and strong property (T)*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.1): as Simple restricted roots and positive roots (possibly nonreduced restricted roots)
- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Positive root system (possibly nonreduced restricted roots)

### Projective general linear group

Also: Projective multiplicative group; PGL₁ of a central simple algebra.  
For a central simple algebra A of degree n over a field F, PGL_1(A) is the algebraic quotient GL_1(A)/G_m by scalar units, an inner form of PGL_n. When A=M_n(F) this gives the usual PGL_n, and on local-field points the quotient A×/F× carries the quotient topology.

Built on: Central quotient of an algebraic group.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ExceptionalThetaCorrespondencesForG2 §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExceptionalThetaCorrespondencesForG2); [ArithmeticLocallySymmetricSpaces §ALS.0.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces); [ArithmeticDynamics §0.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics).  
Needed by 2 papers (not checked):

- [Wee Teck Gan, Gordan Savin, *Howe duality and dichotomy for exceptional theta correspondences*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/232-1): as Projective multiplicative group (PGL_1(D) for a degree-three division algebra)
- [Srikanth B. Iyengar, Chandrashekhar B. Khare, Jeffrey Manning, *Congruence modules and the Wiles-Lenstra-Diamond numerical criterion in higher codimensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/238-3): as Projective general linear group (split PGL₂ over fields and adèles)

### Relative algebraic K-theory

Also: Relative K-theory; K-theory of a pair.  
For a map of rings, schemes or stable categories inducing K(X)→K(Y), relative algebraic K-theory is the fiber K(X,Y)=fib(K(X)→K(Y)). For an ideal I⊂R this means K(R,I)=fib(K(R)→K(R/I)), with the connective or nonconnective convention specified before taking the fiber.

Built on: Connective algebraic K-theory; Homotopy fiber.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralAlgebraicKTheory §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (same); [RefinedTraceMethods §4.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (same).  
Needed by 2 papers (not checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Relative K-theory (connective K-theory of (R,(p)), completed or rationalized)
- [Dustin Clausen, Akhil Mathew, Matthew Morrow, *K-theory and topological cyclic homology of henselian pairs*, Journal of the American Mathematical Society (2021)](https://math.uchicago.edu/~amathew/): as Relative algebraic K-theory (connective K-theory of ring–ideal pairs before finite coefficients)

### Riemannian symmetric space

Also: Symmetric space of noncompact type.  
A Riemannian symmetric space is a connected complete Riemannian manifold for which every point admits a global isometry fixing it and acting by −Id on its tangent space. In the noncompact semisimple case it is G/K with K maximal compact, carrying the invariant metric induced by the Killing form on p, or specified positive rescalings on its simple factors.

Built on: Cartan involution; Homogeneous space; Maximal compact subgroup; Semisimple Lie group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [RealSemisimpleLieGroups §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (wider).  
Needed by 2 papers (checked):

- [Enrico Leuzinger and Robert Young, *Filling functions of arithmetic groups*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.2): as Riemannian symmetric space (noncompact type with an allowed G-invariant metric)
- [Mikolaj Fraczyk, Tsachik Gelander, *Infinite volume and infinite injectivity radius*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.6): as Riemannian symmetric space (noncompact type with Killing-form metric, up to factor rescaling)

### Root datum

Also: Based root datum.  
A reduced root datum consists of finite-rank free abelian groups in perfect duality, finite root and coroot subsets in compatible bijection, pairing two on corresponding elements, and preservation of both subsets by the corresponding dual reflections, with the only roots proportional to a root being it and its negative. A based datum also specifies a simple-root base. A reductive group supplies character and cocharacter lattices of a maximal torus and a compatible Galois descent action, expressed by Frobenius over a finite field and by a specified based/star action when a chosen base is to be preserved.

Built on: Cocharacter.  
Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [RootSystems §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/RootSystems) (same); [ReductiveGroups §7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (same); [ReductiveGroupsPartII §RG2.5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Needed by 2 papers (checked and corrected):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Root datum (based root datum of a reductive algebraic group with Frobenius)
- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as Root datum and dominance order (root data with local Galois action and Newton dominance)

### Root subgroup

For a split connected reductive algebraic group with split maximal torus T, the root subgroup U_α is the one-dimensional connected unipotent subgroup normalized by T on which T acts through the root α. A parametrization x_α:G_a→U_α satisfies t x_α(c)t⁻¹=x_α(α(t)c); over an algebraic closure this supplies the geometric root subgroup for any reductive group.

Built on: Root datum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroups §Layer 7C](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (same); [ReductiveGroupsPartII §RG2.1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (wider); [ChevalleyGroups §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ChevalleyGroups) (narrower); [ReductiveGroups §9B](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower).  
Needed by 2 papers (not checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Root subgroup (geometric root subgroups used in cocharacter filtrations)
- [Jessica Fintzen, *Types for tame p-adic groups*, Annals of Mathematics 193 (2021), no. 1](https://annals.math.princeton.edu/2021/193-1/p04): as Root subgroup (split reductive group over a local splitting field)

### Self-dual semisimple character

Also: Self-dual simple character.  
Over a nonarchimedean local field of odd residual characteristic, let a self-dual semisimple stratum define σ(g)=(g*)⁻¹ on GL(V). A self-dual semisimple character is the restriction to H^{r+1}∩U(h) of a σ-invariant semisimple character of H^{r+1}; the invariant lift is unique by the coprime-action correspondence. A skew semisimple character has a skew supporting stratum, and the simple case has one field block.

Built on: Self-dual stratum; Semisimple character; Glauberman correspondence; Classical group.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Self-dual semisimple character (general self-dual characters, including the simple and skew cases)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Self-dual semisimple character (complex self-dual characters, particularly skew semisimple characters)

### Self-dual stratum

A stratum [Λ,n,r,β] in a nondegenerate ε-hermitian space is self-dual when Λ is a self-dual lattice sequence and the adjoint anti-involution satisfies β*=−β. For a semisimple stratum this involution permutes the field blocks; the stratum is called skew semisimple when every block is fixed, equivalently its splitting is orthogonal.

Built on: Stratum; Semisimple stratum; Dual lattice; Symmetric form.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Self-dual stratum (self-dual semisimple strata with both fixed and exchanged field blocks)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Self-dual stratum (self-dual strata, especially skew semisimple strata)

### Semisimple character

For a semisimple stratum and a fixed additive character ψ_F of conductor p_F, a semisimple character is a character θ of H^{r+1}(β,Λ) whose diagonal-block restrictions are simple characters, whose restrictions to the two off-diagonal unipotent factors are trivial, and which satisfies the approximation recursion. The order defining H^m=H(β,Λ)^×∩P^m is H(β,Λ)=b₀+(H(γ,Λ)∩a_{⌊q/2⌋+1}) at q=−k₀, with minimal base b₀+a_{⌊n/2⌋+1}; at level zero the recursive condition is θ=θ₀ψ_{β−γ} on H^{⌊q/2⌋+1}, for θ₀∈C(Λ,0,γ) and ψ_b(1+x)=ψ_F(Tr_F(bx)), where Tr_F is the ordinary matrix trace on End_F(V). Higher-level families are restrictions of level-zero families, and the null family contains only the trivial character.

Built on: Semisimple stratum; Simple character; Stratum approximation; Endomorphism filtration of a lattice sequence.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups).  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Semisimple character (general semisimple lattice-sequence characters)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Semisimple character (complex semisimple characters for classical-group constructions)

### Semisimple factor

A semisimple factor of a connected semisimple Lie group is a connected closed normal subgroup associated to a sum of simple ideals in its Lie algebra. In a center-free group it is the product of a subset of the simple direct factors; with finite center the corresponding decomposition is a finite central product.

Built on: Almost simple Lie group; Semisimple Lie group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need. Places: [RealSemisimpleLieGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Needed by 2 papers (checked):

- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Semisimple factor (general)
- [Mikolaj Fraczyk, Tsachik Gelander, *Infinite volume and infinite injectivity radius*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.6): as Semisimple factor (general)

### Semisimple Lie group

A semisimple Lie group in the connected convention is a connected real Lie group whose Lie algebra has zero solvable radical. Finite center, trivial center and absence of compact factors are additional hypotheses.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [RealSemisimpleLieGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups); [LieGroups §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups).  
Needed by 2 papers (checked):

- [Aaron Brown, Federico Rodriguez Hertz, Zhiren Wang, *Invariant measures and measurable projective factors for actions of higher-rank lattices on manifolds*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.2): as Semisimple Lie group (general)
- [Mikolaj Fraczyk, Tsachik Gelander, *Infinite volume and infinite injectivity radius*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.6): as Semisimple Lie group (general)

### Semisimple stratum

A non-null stratum [Λ,n,r,β] is semisimple if ν_Λ(β)=−n and there is a decomposition V=⊕_iV_i splitting Λ and β such that each [Λ_i,n_i,r,β_i] is simple, where n_i=max(−ν_{Λ_i}(β_i),r). For distinct i,j, the combined stratum [Λ_i⊕Λ_j,max(n_i,n_j),r,β_i⊕β_j] must not be equivalent to a simple stratum; include the null stratum as well. The resulting coefficient algebra F[β] is a product of the fields F[β_i].

Built on: Stratum; Simple stratum.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups).  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Semisimple stratum (general direct-sum field blocks, possibly inseparable)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Semisimple stratum (semisimple strata supporting classical-group types)

### Sheaf of spectra

Also: Spectrum-valued sheaf; Spectral sheaf.  
A sheaf of spectra on a site is a functor from its opposite category to spectra satisfying descent for every covering sieve, equivalently covering Čech descent with products for covering families. The sheafification functor is the left adjoint imposing this condition; hyperdescent is a separate stronger requirement.

Built on: Presheaf of spectra; Homotopy limit.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [SolidAnalyticRings §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SolidAnalyticRings) (narrower); [StableHomotopyKTheory §7.31](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (narrower).  
Needed by 2 papers (not checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Sheaf of spectra (spectra or derived modules on the quasisyntomic site)
- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Sheaf of spectra (Čech sheaves on algebraic sites)

### Smooth contragredient

Also: Smooth dual.  
For a smooth representation V of a locally profinite group G, its smooth contragredient V∨ is the subspace of Hom(V,C) consisting of functionals with open stabilizer under (gℓ)(v)=ℓ(g^{-1}v). Evaluation gives the canonical G-invariant pairing V∨×V→C.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (wider).  
Needed by 2 papers (not checked):

- [Hiraku Atobe, Satoshi Kondo, Seidai Yasuda, *Local newforms for the general linear groups over a non-archimedean local field*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Smooth contragredient (smooth GL_n(F) representations)
- [Wee Teck Gan, Gordan Savin, *Howe duality and dichotomy for exceptional theta correspondences*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/232-1): as Smooth contragredient (smooth representations of reductive p-adic groups)

### Splitting modular system

Also: ell-modular system; ℓ-modular system.  
A p-modular system is a triple (K,O,k) with O a complete discrete valuation ring, fraction field K of characteristic zero and residue field k of characteristic p. It is splitting for the finite groups under consideration if both K and k are splitting fields for all those groups, meaning their simple modules are absolutely irreducible.

Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [ModularCharactersAndBlocks §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularCharactersAndBlocks) (narrower); [ModularCharactersAndBlocksPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCharactersAndBlocksPartII) (narrower).  
Needed by 2 papers (checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Splitting modular system (sufficiently large ℓ-adic system for nondefining-characteristic theory)
- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Splitting modular system (splitting ℓ-modular system for all groups and subgroups involved)

### Springer correspondence

Let G be connected reductive over an algebraically closed field of characteristic different from l, and use representations and local systems over an algebraic closure of Q_l. The ordinary Springer correspondence injects irreducible representations of its Weyl group into pairs consisting of a geometric unipotent orbit and an irreducible G-equivariant l-adic local system, using the commuting Weyl and centralizer-component-group actions on top Springer-fiber cohomology. Normalize the Weyl action so that the trivial representation corresponds to the regular unipotent orbit with trivial local system.

Built on: Centralizer component group; Lisse l-adic sheaf; Springer fiber; Unipotent conjugacy class; Weyl group.  
Tau Ceti roadmaps: roadmaps use it without defining it. Places: [SmoothRepresentationsOfLocalGroupsPartII §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroupsPartII).  
Needed by 2 papers (checked and corrected):

- [Meinolf Geck, *Green functions and Glauberman degree-divisibility*, Annals of Mathematics 192 (2020), no. 1](https://doi.org/10.4007/annals.2020.192.1.4): as Springer correspondence (geometric decomposition and Grothendieck-cover normalization)
- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Springer correspondence (pairs (O,ψ) via component-group representations)

### Stratum

Also: Lattice stratum.  
Over a nonarchimedean local field, a lattice stratum is a quadruple [Λ,n,r,β] with Λ a lattice sequence, integers n≥r≥0 and β∈a_{−n}(Λ). Strata with the same Λ,n,r are equivalent when their final entries differ by a_{−r}(Λ); a null stratum is [Λ,r,r,0].

Built on: Endomorphism filtration of a lattice sequence.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups).  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Stratum (lattice sequences in End_F(V), including null strata)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Stratum (lattice sequences in End_F(V), including null strata)

### Stratum approximation

Also: Simple approximation; Semisimple approximation.  
For a nonminimal simple or semisimple stratum with q=−k₀(β,Λ), an approximation at critical depth is a simple or semisimple stratum [Λ,n,q,γ] equivalent to [Λ,n,q,β], so β−γ∈a_{−q}(Λ). In the semisimple case γ is chosen block diagonal for the original splitting, although its own splitting may be coarser; the approximation has smaller critical exponent, allowing recursive descent. At the minimal base q=n use the null approximation γ=0.

Built on: Simple stratum; Semisimple stratum; Critical exponent of a stratum; Minimal element of a local field extension.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Stratum approximation (simple and semisimple block-compatible approximations)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Stratum approximation (simple and semisimple approximations for character recursion)

### Suspension spectrum

Also: Infinite suspension.  
The suspension spectrum Σ∞X of a pointed space X is the image of X under the left adjoint to the infinite-loop-space functor Ω∞:Sp→Spaces_*. It is represented by the prespectrum with nth space S^n∧X and the canonical structure maps; for an unpointed space write Σ∞_+X=Σ∞(X⊔{*}).

Built on: Spectrum; Smash product of pointed spaces.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §E5:presentability.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (same); [GeneralizedCohomology §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same).  
Needed by 2 papers (not checked):

- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as Suspension spectrum (pointed suspension spectra and Σ∞_+ of unpointed spaces)
- [Ruochuan Liu, Guozhen Wang, *Topological cyclic homology of local fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Suspension spectrum (Σ∞_+ of discrete monoids for spherical polynomial algebras)

### t-structure

A t-structure on a stable infinity-category C consists of full subcategories C_≥0 and C_≤0 closed under suspension and desuspension respectively, with Map(X,Y) contractible for X∈C_≥0 and Y∈C_≤−1, and a fiber sequence τ_≥0 Z→Z→τ_≤−1 Z for every Z. Shifts define all other truncations, and C_≥0∩C_≤0 is its abelian heart; these are homological indexing conventions.

Built on: Stable infinity-category.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GeneralAlgebraicKTheoryPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheoryPartII) (narrower); [SolidAnalyticRings §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SolidAnalyticRings) (narrower).  
Needed by 2 papers (not checked):

- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as t-structure (left-complete spectral and cyclotomic t-structures)
- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as t-structure (homotopy-sheaf t-structure on spectral sheaves)

### Transfer of semisimple characters

Also: Canonical transfer of characters.  
For realizations of the same semisimple coefficient element β with floor(r/e(Λ_E))=floor(r′/e(Λ′_E)), transfer is the canonical bijection C(Λ,r,β)→C(Λ′,r′,β). On a common underlying space it pairs a character with the unique target character intertwined by the identity, equivalently by the β-centralizer; across spaces it is defined by compatible transfers of the corresponding simple blocks. Transfer commutes with the adjoint involution and therefore restricts to self-dual character families.

Built on: Semisimple character; Self-dual semisimple character; Intertwining of subgroup representations; Lattice sequence.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 2 papers (not checked):

- [Robert Kurinczuk, Daniel Skodlerack and Shaun Stevens, *Endo-parameters for p-adic classical groups*, Inventiones mathematicae 223 (2021), 597–723](https://arxiv.org/abs/1611.02667): as Transfer of semisimple characters (ordinary and self-dual transfer with E-period-normalized levels)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Transfer of semisimple characters (complex ordinary and self-dual transfer; corrected E-period denominator)

### Unipotent block

Also: Unipotent ell-block; Unipotent Brauer character; Unipotent character and block.  
A unipotent ℓ-block of a connected finite reductive group is a block containing at least one ordinary unipotent character. For a specified finite group of rational points with normal connected-component subgroup, the disconnected convention uses blocks covering a unipotent block of that subgroup; unipotent characters there mean characters lying over unipotent characters of the connected component.

Built on: Block of a finite group; Unipotent character.  
Tau Ceti roadmaps: no roadmap defines it.  
Needed by 2 papers (checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Unipotent block (connected finite reductive group, all modular simples in a unipotent block)
- [Lucas Ruhstorfer, *The Alperin–McKay and Brauer’s height zero conjecture for the prime 2*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.2): as Unipotent character and block (connected and companion disconnected groups; bundled unipotent-character convention)

### Unipotent conjugacy class

Also: Geometric unipotent class; Unipotent orbit.  
A unipotent conjugacy class of an algebraic group over an algebraically closed field is an orbit of a unipotent element under the group’s conjugation action. Its closure order is O₁≤O₂ when O₁⊂closure(O₂) in the Zariski topology.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [NilpotentOrbits §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentOrbits) (narrower); [NilpotentOrbits §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentOrbits) (narrower).  
Needed by 2 papers (not checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Unipotent conjugacy class (geometric unipotent classes and strict closure comparisons)
- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Unipotent orbit (classical partition labels and generalized doubling characters)

### Unramified character

A smooth character of a reductive p-adic group G is unramified if it is trivial on the subgroup G⁰ generated by compact open subgroups. This is the Bernstein-theory convention used for twisting supercuspidal support, and differs from stronger conventions defined using the full kernel of a Kottwitz map.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (same).  
Needed by 2 papers (not checked):

- [Jessica Fintzen, *Types for tame p-adic groups*, Annals of Mathematics 193 (2021), no. 1](https://annals.math.princeton.edu/2021/193-1/p04): as Unramified character (complex unramified characters of rational Levi groups)
- [Shaun Stevens, *The supercuspidal representations of p-adic classical groups*, Inventiones mathematicae 172 (2008), 289–352](https://arxiv.org/abs/math/0607622): as Unramified character (smooth complex characters of reductive p-adic groups; determinant valuation for GL_n)

### v_n-self-map

Also: Periodic self-map; Adams periodicity self-map.  
At a prime p and height n≥1, a v_n-self-map of a finite p-local spectrum V of chromatic type n is a map v:Σ^dV→V with d>0 inducing an isomorphism on K(n)-homology and a nilpotent graded endomorphism on K(i)-homology for i≠n. Positive iterates are allowed, and a v₀-self-map conventionally means a degree-zero multiplication map by a positive power of p on a finite type-zero spectrum. An Adams periodicity map is the height-one case, normalized when desired by its action on complex K-theory.

Built on: Finite spectrum; Morava K-theory; Suspension of a spectrum; Generalized homology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BordismFormalGroups §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (narrower).  
Needed by 2 papers (not checked):

- [Markus Land, Akhil Mathew, Lennart Meier, Georg Tamme, *Purity in chromatically localized algebraic K-theory*, Journal of the American Mathematical Society (2024)](https://math.uchicago.edu/~amathew/): as v_n self-map (positive-degree self-maps of finite type-n suspension spectra, n≥1)
- [Ruochuan Liu, Guozhen Wang, *Topological cyclic homology of local fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Adams periodicity self-map (Adams v₁⁴ map Σ⁸(S/2)→S/2, acting by u⁴ on KU-homology)

### A-infinity enhancement

Also: A∞-enhancement.  
An A-infinity enhancement of a k-linear triangulated category T is a pretriangulated k-linear A-infinity category A together with an exact equivalence H⁰(A) ≃ T. We use strict units; a differential graded enhancement is the special case with all operations of arity greater than two zero.

Built on: Cohomology category; Pretriangulated A-infinity category.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ZigzagPreprojective §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZigzagPreprojective); [SmoothRepresentationsOfLocalGroups §SR.0d.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups); [DGAInfinity §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity).  
Needed by 1 paper (not checked):

- [Alice Rizzardo, Michel Van den Bergh, *A k-linear triangulated category without a model*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.3): as A-infinity enhancement (strictly unital k-linear enhancement; graded and degree-zero formulations)

### A-n bimodule

Also: A_n b–a bimodule.  
For A-n categories A and B over a commutative ring, an A-n B–A bimodule is a graded family M(B,A) with higher left and right actions having one module input and at most n total inputs. After suspension these actions and the category operations define a degree-one bicomodule coderivation whose square vanishes in every permitted arity; in the strictly unital variant binary unit actions are identities and higher unit insertions vanish.

Built on: A-n category.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [DGAInfinity §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (narrower); [DGAInfinity §Suspended modules and bimodules](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (narrower).  
Needed by 1 paper (not checked):

- [Alice Rizzardo, Michel Van den Bergh, *A k-linear triangulated category without a model*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.3): as A-n bimodule (strictly unital bimodule over a field; total-input truncation)

### A-n category

Also: A_n-category; Truncated A-infinity category.  
For 0 ≤ n ≤ ∞, an A-n category over a commutative ring has graded morphism modules and operations m_r of degree 2−r for 1 ≤ r ≤ n, satisfying the Stasheff identities in input lengths at most n. We fix cohomological suspension s of degree −1, so b_r=s m_r(s⁻¹)^{⊗r} has degree one and the identities say b²=0 on the truncated tensor coalgebra, with Koszul tensor signs. Strict units, when required, are degree-zero two-sided units for m₂ and annihilate the other operations.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [DGAInfinity §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (narrower); [DGAInfinity §The `A∞` convention](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (narrower); [DGAInfinity §Units](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (narrower).  
Needed by 1 paper (not checked):

- [Alice Rizzardo, Michel Van den Bergh, *A k-linear triangulated category without a model*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.3): as A-n category (strictly unital Z-graded category over a field)

### a-truncated induction

Also: Truncated induction.  
For a standard parabolic subgroup W_I of a finite Weyl group W and an irreducible representation E of W_I, a-truncated induction is the sum of those constituents E′ of Ind_{W_I}^W E for which a(E′)=a(E), retaining their multiplicities. It is extended additively when needed.

Built on: Lusztig a-invariant of a character; Weyl group.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Truncated induction (general)

### Additive enlargement of an A-infinity category

Also: Additive enlargement; Free(a); Finite additive shift closure; Additive shift completion.  
The additive enlargement of a graded A-n or A-infinity category has objects finite formal direct sums of integer shifts of its objects, including the zero sum. Morphisms are matrices of shifted morphisms, and each higher composition is the matrix extension of the original operation, with the Koszul signs induced by suspension.

Built on: A-n category.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [DGAInfinity §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (narrower).  
Needed by 1 paper (not checked):

- [Alice Rizzardo, Michel Van den Bergh, *A k-linear triangulated category without a model*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.3): as Additive enlargement (finite additive shift closure Free(A))

### Algebraic L-theory spectrum

Also: L-theory spectrum.  
For a stable category C with Poincaré structure Q, its algebraic L-theory spectrum is the bordism-invariant additive theory of nondegenerate Q-objects, with degree shifts of Q giving the successive bordism groups. Equivalently it is the universal bordism-invariant additive approximation to the Poincaré-object space; the chosen quadratic, symmetric or genuine structure is essential input.

Built on: Poincaré object; Bordism of Poincaré objects.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §6.8a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (same); [HermitianKTheoryOfPoincareCategories §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HermitianKTheoryOfPoincareCategories) (narrower).  
Needed by 1 paper (not checked):

- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable ∞-categories III: Grothendieck–Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://annals.math.princeton.edu/2026/204-1/p02): as L-theory spectrum (L(C,Q) for stable Poincaré categories)

### Almost character

For a finite reductive group with Frobenius F and Weyl group W, choose an F-stable irreducible W-representation E and an intertwiner σ satisfying σρ(w)σ⁻¹=ρ(F(w)). Its uniform almost character is R_E=|W|⁻¹Σ_{w∈W}Tr(σρ(w))R_{T_w}^G(1), with the chosen extension of E to W⋊⟨F⟩ determining the normalization.

Built on: Deligne–Lusztig induction; Rational maximal torus of Weyl-group type; Weyl group.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [FiniteReductiveGroups §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/FiniteReductiveGroups); [FiniteReductiveGroups §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/FiniteReductiveGroups).  
Needed by 1 paper (not checked):

- [Meinolf Geck, *Green functions and Glauberman degree-divisibility*, Annals of Mathematics 192 (2020), no. 1](https://doi.org/10.4007/annals.2020.192.1.4): as Almost character (principal-series uniform almost characters with fixed Frobenius intertwiner)

### Almost element module

Also: Almost elements; Almost saturation.  
For an almost setup (V,m) with m²=m and m⊗_V m flat, let (−)^a denote localization of V-modules at maps with kernel and cokernel annihilated by m. The module of almost elements of an almost module N is N_*=Hom_{V^a}(V^a,N); for N=M^a this is Hom_V(m⊗_V m,M), and when m⊗m≃m it is Hom_V(m,M).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same); [PerfectoidSpacesPartII §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpacesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, *On the direct summand conjecture and its derived variant*, Inventiones Mathematicae 212 (2018)](https://link.springer.com/article/10.1007/s00222-017-0768-7): as Almost element module (V=K°, m generated by all p-power roots of t; m⊗m≃m)
