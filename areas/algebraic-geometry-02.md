# Algebraic geometry: definitions 101 to 200 of 536

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Logarithmic moment of a density

Also: p-th Nash entropy.  
For a measurable g≥0 and p>0, the logarithmic p-moment is the extended nonnegative integral ∫g|log g|^p dμ, with the integrand set to zero at g=0. Adding ∫g dμ gives an equivalent finiteness condition when g already has finite mass (in particular for a probability density), or when μ is finite, but not on an arbitrary measure space without such a hypothesis. If g=exp(qF) for real q, its moment is |q|^p∫exp(qF)|F|^p dμ, with q^p valid when q>0.

Built on: Hermitian volume form.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need. Places: [ComplexHessianEquations §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower).  
Needed by 2 papers (checked and corrected):

- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as Logarithmic integrability and generalized entropy (normalized Kähler entropy with q=n)
- [Bin Guo, Duong H. Phong, *On L^infinity estimates for fully non-linear partial differential equations*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.6): as Nash entropy (Hermitian Nash entropy with q=n or 2n, including the mass term)

### Measure from a pluricanonical form

Also: Orbifold measure (quotient log-canonical convention).  
On a smooth n-dimensional analytic manifold over a nonarchimedean local field F, a pluricanonical form ω=f(dx_1∧⋯∧dx_n)^{⊗r} defines the measure |f|^{1/r}dμ_Haar, with μ_Haar(O_F^n)=1; the Jacobian rule makes it coordinate independent. For a normal integral model and Q-Cartier log canonical divisor K+D, use local integral generators of O(r(K+D)) on the smooth generic locus to define its model measure, omitting singular loci of measure zero. For a finite quotient Y→M take D determined by pullback of K_M+D to K_Y and restrict to the designated free generic integral-point locus, extending by zero as required.

Built on: Canonical divisor; Rational Cartier divisor; Nonarchimedean analytic manifold; Dualizing sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [LogicAndDefinabilityInNumberTheory §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (narrower); [OrbitMeasuresOnAdelicGroups §The measure of a top form on a smooth variety.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/OrbitMeasuresOnAdelicGroups) (narrower); [AdelicAlgebraicGroups §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower).  
Needed by 2 papers (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Orbifold measure (orbifold measure from the quotient log-canonical Q-line bundle on integral points)
- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Measure from a pluricanonical form (pluricanonical densities on nonarchimedean analytic charts)

### Minimal model program

Also: MMP.  
A minimal model program for a log pair (X,Δ) over S is a sequence of birational steps consisting of divisorial contractions or flips of (K_X+Δ)-negative extremal rays, transporting the boundary by strict transform. A terminating program ends with a model on which K+Δ is nef over S or with a Mori fiber space.

Built on: Log pair; Cone of curves; Flip; Nef divisor; Mori fiber space.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Minimal model program (relative log MMP with divisorial contractions and flips)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Minimal model program (relative divisorial contractions and flips)

### Minimal parabolic coset representative

Also: Parabolic coset representative; Kostant representative.  
For a Coxeter group (W,S) and J⊂S, the standard parabolic subgroup W_J is generated by J. Each left coset W_Jw has a unique element of minimum Coxeter length, characterized by ℓ(sw)>ℓ(w) for every s∈J; these form ^J W. The same definition applies componentwise to an extended Coxeter group, while right-coset representatives use right multiplication.

Built on: Coxeter length.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ShimuraData §3.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (narrower); [KacMoody §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody) (narrower).  
Needed by 2 papers (not checked):

- [Xuhua He, *Cordial elements and dimensions of affine Deligne–Lusztig varieties*, Forum of Mathematics, Pi (2021)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A0F34FDF4105CBC68BD961812700E85E): as Parabolic coset representative (minimal left parabolic-coset representatives in an extended affine Weyl group)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Kostant representative (Left cosets for the Siegel parabolic of GSp4, lengths 0 through 3)

### Mixed-characteristic local ring

Also: Mixed characteristic.  
A local ring (R,m) has mixed characteristic (0,p) if char(R)=0 and char(R/m)=p>0. For a local domain this is equivalently characteristic zero of its fraction field and positive characteristic p of its residue field.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [DirectSummandsAndBigCohenMacaulay §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DirectSummandsAndBigCohenMacaulay) (same).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Mixed characteristic (local domains of characteristic zero and residue characteristic p)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Mixed characteristic (connected schemes with nonempty characteristic-zero and positive-characteristic fibers)

### Moduli stack of Higgs bundles

For a smooth proper curve X, a reductive group scheme G on X and a line bundle D, the Higgs moduli stack assigns to T the groupoid of G-torsors P on X×T with θ∈H^0(X×T,ad(P)⊗D), and isomorphisms preserving θ. Numerical or topological invariants and geometric stability may be fixed, producing the corresponding substacks. The PGL_n version retains projective-bundle stabilizers; under the usual invertibility hypotheses its fixed topological component is the quotient of fixed-determinant trace-free coarse Higgs moduli by the Jacobian n-torsion action.

Built on: Higgs bundle; Algebraic stack; Quotient stack; Jacobian variety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [TopologicalMirrorSymmetryForHitchinSystems §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower); [CountingBundlesAndHallAlgebrasOfCurves §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Needed by 2 papers (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Moduli stack of Higgs bundles (vector bundles of fixed rank and degree, with optional stable locus); Projective Higgs moduli stack (stable PGL_n Higgs bundles of degree class e modulo n)
- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Moduli stack of Higgs bundles (D-twisted principal G-Higgs bundles on a curve)

### Mori fiber space

Also: Mori fibre space.  
A Mori fiber space for a log pair over S is a Q-factorial dlt log birational model (Y,Δ_Y) with a projective contraction Y→Z over S, ρ(Y/Z)=1, dim Z<dim Y, and -(K_Y+Δ_Y) relatively ample. In the birational-contraction convention the inverse map Y⇢X contracts no divisors, and every divisor of X contracted on Y has strictly larger log discrepancy on Y.

Built on: Log pair; Q-factorial scheme; Divisorially log terminal pair; Contraction morphism; Relative Picard number; Log discrepancy.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Mori fiber space (Q-factorial dlt log models with relative Picard number one)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Mori fibre space (relative Picard rank one with anti-ample log canonical divisor)

### Multiplicative group sheaf

Also: G_m.  
On the étale or fppf site of a scheme X, G_m is the abelian sheaf U↦Γ(U,O_U)×, represented by the multiplicative group scheme. Its n-torsion subgroup sheaf μ_n is the kernel of the n-th power homomorphism.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [SchemeAndStackFoundations §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 2 papers (not checked):

- [Olivier Benoist, *The period-index problem for real surfaces*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Multiplicative group sheaf (étale G_m and its μ_n subsheaves)
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Multiplicative group sheaf (étale site)

### Mumford–Tate domain

For a polarized Hodge structure h with Mumford–Tate group M, its Mumford–Tate domain is the M(R)-orbit of h in the space of Hodge structures, or a chosen connected component. A weak Mumford–Tate subdomain through x is an orbit N(R)⁺·x for a normal Q-subgroup N of MT(x), including a fixed complementary Hodge factor.

Built on: Hodge homomorphism; Mumford–Tate group; Period domain.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [SheafConvolutionOnAbelianVarieties §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties) (narrower); [K3Surfaces §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3Surfaces) (narrower).  
Needed by 2 papers (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Mumford–Tate domain and weak Mumford–Tate subdomain (connected domains and normal-subgroup subdomains)
- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Period domain (connected Mumford–Tate domains; full period domains occur when only polarization tensors are prescribed)

### Perfectly finitely presented morphism

A morphism Spec A→Spec B of perfect affine F_p-schemes is perfectly finitely presented if A is the perfection of a finitely presented B-algebra. A morphism of perfect schemes has this property when it is quasi-compact and quasi-separated and has such presentations locally on affine source and target charts.

Built on: Perfection of a scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SchemeAndStackFoundations §0.25](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Peter Scholze, *Projectivity of the Witt vector affine Grassmannian*, Inventiones Mathematicae (2017)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Perfectly finitely presented morphism (qcqs perfect schemes and finite-presentation deperfections)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Perfectly finitely presented algebraic space (structure morphism of a qcqs perfect algebraic space over perfect k)

### Perfectly proper morphism

Also: Proper morphism of perfect schemes.  
A morphism of perfect schemes is perfectly proper if it is perfectly finitely presented, separated, and universally closed. Equivalently in the usual deperfection setting it is the perfection of a proper finitely presented morphism, even though its underlying ordinary scheme morphism need not be of finite type.

Built on: Perfectly finitely presented morphism; Perfection of a scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SchemeAndStackFoundations §0.25](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Peter Scholze, *Projectivity of the Witt vector affine Grassmannian*, Inventiones Mathematicae (2017)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Proper morphism of perfect schemes (separated universally closed perfectly finitely presented maps)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Perfectly proper morphism (pfp perfect algebraic spaces)

### Period map

A polarized variation of Hodge structure gives a holomorphic map to an arithmetic or monodromy quotient Γ\D by expressing its Hodge filtration in local flat trivializations. Its local lifts to D satisfy Griffiths transversality, and one may use the generic Mumford–Tate domain and an integral isometry group containing the monodromy as the target.

Built on: Griffiths transversality; Integral point of a linear algebraic group; Mumford–Tate domain; Period domain; Polarized variation of Hodge structure.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [SheafConvolutionOnAbelianVarieties §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties) (narrower); [K3Surfaces §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3Surfaces) (narrower); [MordellLawrenceVenkatesh §3.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (narrower).  
Needed by 2 papers (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Period map and integral period quotient (map to the integral generic Mumford–Tate quotient)
- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Period map (quasiprojective base, connected Hodge target)

### Pseudo-effective divisor

For a proper morphism X→S with finite-dimensional N¹(X/S), an R-Cartier divisor is pseudo-effective over S if its numerical class lies in the closure of the cone generated by effective R-Cartier divisor classes. The closure is taken in the usual real vector-space topology.

Built on: Real Cartier divisor; Numerical equivalence.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [SingularHermitianMetricsAndL2Methods §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods) (narrower).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Pseudo-effective divisor (relative closure of effective numerical divisor classes)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Pseudo-effective divisor (relative real numerical divisor classes, including DVR bases)

### Q-factorial scheme

A normal locally noetherian scheme is Q-factorial if every integral Weil divisor is Q-Cartier. Thus local positive multiples are Cartier, without requiring the scheme to be locally factorial.

Built on: Rational Cartier divisor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [HilbertModularVarietiesAndShimuraCurves §R18.2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (narrower).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Q-factorial scheme (normal excellent schemes in the MMP)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Q-factorial variety (normal varieties, without geometric Q-factoriality)

### Real algebraic locus

Also: Real locus.  
For a finite-type scheme X over a real closed field R, its real locus is X(R) with the semialgebraic structure obtained from polynomial equations and gluing affine charts. Its topology is induced by the order topology of R, and the complexification X(R(i)) is likewise a semialgebraic R-space with conjugation.

Built on: Semialgebraic space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCycles §7.6a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower); [AlgebraicTopologyPartII §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopologyPartII) (narrower).  
Needed by 2 papers (not checked):

- [Olivier Benoist, *The period-index problem for real surfaces*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Real locus (real points of smooth projective real surfaces)
- [Olivier Benoist, Olivier Wittenberg, *On the integral Hodge conjecture for real varieties, I*, Inventiones Mathematicae (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Real algebraic locus (point spaces over arbitrary real closed fields, including X(R(i)) viewed over R)

### Reflexive sheaf

A coherent O_X-module F is reflexive if the natural map F→Hom(Hom(F,O_X),O_X) is an isomorphism. Its reflexive tensor power F^[m] is (F^{⊗m})** for m≥0, using the dual for negative m when defining reflexive powers of rank-one sheaves.

Built on: Coherent sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SchemeAndStackFoundations §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Reflexive sheaf (rank-one canonical sheaves and reflexive powers)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Rank-one reflexive sheaf (generic rank one)

### Relative Hermitian endomorphism

Also: Relative Hessian endomorphism.  
For a positive Hermitian form g and another Hermitian form a on the same complex vector bundle, the relative endomorphism h=g^{-1}a is defined by a(u,v)=g(hu,v). It is self-adjoint and has real eigenvalues counted with multiplicity; applying a symmetric function to those eigenvalues is independent of the frame and eigenvalue order.

Built on: Real (1,1)-form; Vector bundle.  
Tau Ceti roadmaps: two readers disagree on whether a roadmap covers it. Places: [ComplexHessianEquations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower); [ComplexHessianEquations §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower).  
Needed by 2 papers (checked):

- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as Relative Hermitian endomorphism (ω_X^{-1}(χ+tω_X+i∂∂̄φ))
- [Bin Guo, Duong H. Phong, *On L^infinity estimates for fully non-linear partial differential equations*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.6): as Relative Hermitian endomorphism (real (1,1)-forms on Hermitian or almost-Hermitian manifolds)

### Relative monodromy filtration

Also: Monodromy filtration (single-weight case).  
Let V carry a finite increasing filtration W preserved by a nilpotent operator N; a relative monodromy filtration M=M(N,W) is an increasing exhaustive separated filtration such that N(M_j)⊂M_{j−2} and N^r:Gr^M_{w+r}Gr^W_w V→Gr^M_{w−r}Gr^W_w V is an isomorphism for all w and r≥0. It is unique if it exists, but relative existence is an extra condition. When W is concentrated in degree c this is the ordinary monodromy filtration centered at c, which always exists; the Scholze instance takes c=0, retaining Tate twists on powers of N.

Built on: Tate twist.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LefschetzPencilsAndVanishingCycles §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles) (wider); [LefschetzPencilsAndVanishingCycles §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles) (narrower); [ArithmeticGaloisRepresentations §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower).  
Needed by 2 papers (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Relative monodromy filtration (relative weight-monodromy filtration in mixed Hodge module admissibility)
- [Peter Scholze, *Perfectoid spaces*, Publications mathématiques de l'IHÉS 116 (2012), 245–313](https://arxiv.org/abs/1111.4914): as Monodromy filtration (nilpotent monodromy filtration centered at zero)

### Relative Picard functor

For X→S, the relative Picard functor Pic_{X/S} is the fppf sheafification of T↦Pic(X×_S T)/Pic(T). When representable, its identity component parametrizes line bundles algebraically equivalent to zero in the standard proper setting.

Built on: Invertible sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §7.6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (wider); [JacobianChallenge §D.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallenge) (narrower); [ComplexComparisonPartII §C3.2f.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (same); [K3SurfacesAndSymplecticBoundedness §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3SurfacesAndSymplecticBoundedness) (narrower).  
Needed by 2 papers (not checked):

- [David Masser, Umberto Zannier, *Abelian varieties isogenous to no Jacobian*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.7): as Picard functor (Picard functors of curves and abelian varieties)
- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Relative Picard space (representable relative Picard sheaf; identity and torsion components)

### Rigidification

Given an algebraic stack X and a flat finitely presented subgroup H of its inertia, normal and compatible with pullback, rigidification X⧸H is the stack obtained locally by quotienting automorphism groups by H and then stackifying. It has the same objects locally but identifies morphisms modulo H, and X→X⧸H is a gerbe. If H is a fixed central commutative band this is an H-banded gerbe; the subgroup to remove must be specified.

Built on: Algebraic stack; Inertia stack; Gerbe.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (same).  
Needed by 2 papers (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Rigidification (removing G_m or μ_r scalar automorphisms)
- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Rigidification (central rigidification by Z(X,G), even for coendoscopic groups)

### Section ring

For a line bundle L on X, its section ring is the graded ring R(X,L)=⊕_{n≥0}H⁰(X,L^{⊗n}) with multiplication of sections. For a Weil divisor D on a normal scheme use the divisorial sheaves O_X(nD); the relative construction uses f_*O_X(nD), and for rational divisors a rounding convention such as floor(nD) must be specified.

Built on: Invertible sheaf; Reflexive sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Section ring (line-bundle section rings and reflexive Weil-divisor section algebras)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Section ring (normal varieties, integral Weil divisors and divisible Cartier multiples)

### Semialgebraic cohomology

For a semialgebraic space over a real closed field, semialgebraic cohomology with coefficients in a sheaf is the derived global-section cohomology on the site of open semialgebraic subsets with finite covering families. On a closed bounded triangulable space with constant coefficients it agrees with the simplicial cohomology of a finite semialgebraic triangulation.

Built on: Semialgebraic space; Derived global sections; Semialgebraic triangulation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCycles §7.6a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (same); [AlgebraicTopologyPartII §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopologyPartII) (same).  
Needed by 2 papers (not checked):

- [Olivier Benoist, *The period-index problem for real surfaces*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Semialgebraic cohomology (finite semialgebraic triangulations of projective point sets, F₂ coefficients)
- [Olivier Benoist, Olivier Wittenberg, *On the integral Hodge conjecture for real varieties, I*, Inventiones Mathematicae (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Semialgebraic cohomology (sheaf cohomology on the finite-cover semialgebraic site)

### Semiample divisor

A Q-Cartier divisor D on X is semiample over S if some positive Cartier multiple mD has O_X(mD) generated relative to S. Relative generation means that the evaluation f^*f_*O_X(mD)→O_X(mD) is surjective.

Built on: Rational Cartier divisor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (same).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Semiample divisor (relative Q-Cartier divisors and line bundles)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Semiample line bundle (relative line bundles)

### Separated algebraic stack

An algebraic stack X over S is separated if its relative diagonal X→X×_S X is proper. This specializes for algebraic spaces to a closed-immersion diagonal; finite diagonal is a stronger condition for stacks.

Built on: Algebraic stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Separated algebraic stack (stable-surface moduli stacks over their base)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Separated morphism of algebraic spaces (relative algebraic-space morphisms; closed-immersion diagonal)

### Sheaf of Kähler differentials

Also: Relative differential sheaf; Kähler differential sheaf; Module of Kähler differentials.  
For a morphism f:X→S, the sheaf Ω¹_X/S represents O_S-linear derivations from O_X to O_X-modules. Locally it is obtained from the module generated by symbols da with additivity, the Leibniz relation and d(f^*b)=0; for a smooth morphism of pure relative dimension d it is locally free of rank d.

Built on: Smooth morphism.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [JacobianChallenge §B.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallenge); [AbelianSchemesAndArithmeticModuli §A1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli); [FunctorOfPoints §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctorOfPoints).  
Needed by 2 papers (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Relative differential sheaf (general)
- [Srikanth B. Iyengar, Chandrashekhar B. Khare, Jeffrey Manning, *Congruence modules and the Wiles-Lenstra-Diamond numerical criterion in higher codimensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/238-3): as Kähler differential sheaf (relative differentials of abelian schemes)

### Shimura variety

Also: Sh_K(G,X).  
For a Shimura datum (G,X) and compact open K⊂G(A_f), its Shimura variety has complex analytification G(Q)\(X×G(A_f)/K) with its canonical algebraic structure. Its canonical model is the model over the reflex field characterized by reciprocity on special points, and at neat level the quotient has no finite stabilizer obstruction to smoothness.

Built on: Complex analytification; Neat subgroup; Reflex field; Reflex norm; Shimura datum; Special point of a Shimura variety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraVarieties §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same); [ShimuraVarieties §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same); [ShimuraVarieties §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same).  
Needed by 2 papers (not checked):

- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as Shimura variety and canonical model (canonical varieties at neat level)
- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Shimura variety (canonical models and towers in prime-to-p level)

### Slope decomposition of an isocrystal

Over an algebraically closed perfect field k of characteristic p, a standard isocrystal of slope r/s in lowest terms, s>0, has basis e₁,…,e_s with semilinear F(e_i)=e_{i+1} and F(e_s)=p^r e₁. An isocrystal is isoclinic of that slope if it is a direct sum of these, and its slope decomposition is the direct sum of its maximal isoclinic subobjects; for other perfect fields slopes can be read after algebraic closure.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CrystallineCohomology §CR.4.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (same); [PadicDifferentialEquationsAndRigidCohomology §RD.1.32](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (wider).  
Needed by 2 papers (not checked):

- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as Slope decomposition of an isocrystal (rational slopes for Newton cocharacters)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Newton slope (Newton slopes; uniformizer-normalized ramified version)

### Stabilization morphism

For a family of prestable n-pointed genus-g curves with 2g−2+n>0, stabilization contracts the rational components that violate the stable-curve condition and produces a stable pointed curve. Forgetting a map, auxiliary fields, or some markings followed by this contraction gives the corresponding stabilization morphism to M̄_{g,n}.

Built on: Moduli stack of stable curves; Stable pointed curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableReduction §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (same); [StableReduction §9.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (same); [StableReduction §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (narrower); [StableReduction §11.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (narrower); [ComplexCurveModuli §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexCurveModuli) (narrower).  
Needed by 2 papers (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Stabilization map (forgetting stable maps or NMSP fields and then stabilizing)
- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Forgetful morphism (forget one marking and stabilize, with stable target)

### Torsor

For a sheaf of groups G on a site, a G-torsor is a sheaf P with a G-action that locally on the site is equivariantly isomorphic to G acting on itself by translation. Equivalently P is locally nonempty and G×P→P×P, (g,p)↦(gp,p), is an isomorphism; for group schemes the topology, here fppf, is part of the specification.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [DiamondsAndVStacks §D3.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower).  
Needed by 2 papers (not checked):

- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Torsor (fppf torsors under group schemes, especially GL_r)
- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Principal bundle (algebraic G-bundles and pro-etale G(Q_p)-torsors)

### Verdier dual

In a sheaf-theoretic six-operation setting with f:X→S and coefficients Λ, the relative Verdier dual of A is D_{X/S}(A)=RHom_X(A,f^!Λ_S). The evaluation pairing induces A→D_{X/S}D_{X/S}A; this is a biduality equivalence only on the appropriate dualizable or constructible subcategory.

Built on: Derived Hom; Exceptional inverse image.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondSixOperations §S6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondSixOperations) (narrower); [VStackSheavesAndLisseCategories §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (same); [EtaleCohomologyFoundations §F.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower).  
Needed by 2 papers (not checked):

- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Verdier dual (relative dual on small v-stacks over Spa(C,O_C))
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Verdier dual (relative étale duality for schemes)

### Witt vector lattice

For a perfect F_p-algebra R and a finite projective W(R)[1/p]-module V, a Witt vector lattice is a finite projective W(R)-submodule M⊂V for which M[1/p]≅V. Relative to the standard lattice in V=W(R)[1/p]^n, a bound [a,b] means p^bW(R)^n⊂M⊂p^aW(R)^n with a≤b.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricSatakeAndFusion §0.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (same).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Peter Scholze, *Projectivity of the Witt vector affine Grassmannian*, Inventiones Mathematicae (2017)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Witt vector lattice (finite projective lattices in W(R)[1/p]^n with p-power bounds)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Witt lattice (rank n lattices over W(R) and ramified W_O(R))

### Witt vector Schubert variety

For a split reductive group over Z_p and a dominant cocharacter λ, the Witt vector Schubert variety Gr_≤λ is the reduced perfect closure of the positive Witt loop orbit of p^λ in its Witt vector affine Grassmannian. For GL_n it parametrizes lattices whose geometric elementary-divisor tuple μ satisfies μ≤λ in dominance order, namely equal total sum and Σ_{i≤j}μ_i≤Σ_{i≤j}λ_i for each j; Gr_λ is the exact-type locus.

Built on: Witt vector affine Grassmannian; Elementary divisor type.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GeometricSatakeAndFusion §0.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower); [GeometricSatakeAndFusion §0.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower); [GeometricSatakeAndFusion §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Peter Scholze, *Projectivity of the Witt vector affine Grassmannian*, Inventiones Mathematicae (2017)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Witt vector Schubert variety (GL_n and decreasing nonnegative elementary-divisor bounds)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Affine Schubert variety (ramified Witt loops and general reductive G)

### Étale simply connected scheme

Also: Algebraically simply connected scheme; Geometrically simply connected surface (after base change).  
A connected scheme is étale simply connected if its étale fundamental group at a geometric base point is trivial. Equivalently every connected finite étale cover is an isomorphism; geometric simple connectedness means this after extension to an algebraic closure of the ground field.

Built on: Étale fundamental group.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [HeightsRationalPointsAndObstructions §3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions); [EnriquesSurfacesAndIntegralNonexistence §3.10a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfacesAndIntegralNonexistence); [InverseGaloisAndArithmeticFundamentalGroups §IG.1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups).  
Needed by 2 papers (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Étale simply connected scheme (geometrically simply connected Enriques surfaces)
- [Olivier Benoist, Olivier Wittenberg, *On the integral Hodge conjecture for real varieties, I*, Inventiones Mathematicae (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Geometric simple connectedness (geometric algebraic simple connectedness; the bundled complex topological hypothesis must also be retained separately)

### ℓ-adic cohomological realization of an abelian variety

Also: l-adic realization.  
For an abelian variety A over E and a prime ℓ invertible in E, its first ℓ-adic cohomological realization is H¹_et(A_Ē,Q_ℓ)=(lim_n H¹_et(A_Ē,Z/ℓ^n))⊗Q_ℓ with its natural continuous G_E-action. It identifies with Hom_{Z_ℓ}(T_ℓA,Z_ℓ)⊗Q_ℓ, the dual of the rational Tate module without a Tate twist.

Built on: Étale cohomology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCycles §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (wider); [ArithmeticGaloisRepresentations §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower); [AbelianSchemesAndArithmeticModuli §A5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower); [ReductiveGroupsPartIII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartIII) (same); [WeightsInEtaleCohomology §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeightsInEtaleCohomology) (narrower).  
Needed by 2 papers (not checked):

- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as l-adic first etale cohomology and its Galois action (first cohomology used in Mumford–Tate-valued representations)
- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Etale realization (pure Nori motives cut out of compact-support cohomology by weight quotients and projectors)

### Absolute integral closure

For a domain R with fraction field K and a chosen algebraic closure K̄, its absolute integral closure R⁺ is the integral closure of R in K̄. For an integral scheme use its normalization in K̄, obtained as the inverse limit of finite integral models inside this fixed field; choices of K̄ yield noncanonically isomorphic objects.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §0.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [DirectSummandsAndBigCohenMacaulay §4.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DirectSummandsAndBigCohenMacaulay) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Absolute integral closure (domains and normalizations of integral schemes in an algebraic closure)

### Adjoint Lie algebra bundle

For a smooth group scheme G→X, its Lie algebra is the pullback of the relative tangent bundle to the identity, with bracket induced by invariant vector fields and the conjugation action of G. For a G-torsor P, the adjoint Lie algebra bundle is ad(P)=P×^G Lie(G/X). The bracket descends through the contracted product.

Built on: Reductive group scheme; Tangent space; Contracted product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Adjoint Lie algebra bundle (adjoint bundle of a G-torsor for a reductive curve-group scheme)

### Adjoint quotient of a reductive group

Also: adjoint quotient; variety of semisimple conjugacy classes.  
For a reductive group G over a characteristic-zero field F, its adjoint quotient is Conj(G)=Spec O(G)^G for the conjugation action, with quotient morphism χ_G:G→Conj(G). Over an algebraic closure its points classify semisimple conjugacy classes, and χ_G sends an element to the class of its semisimple part.

Built on: Invariant ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroupsPartIII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartIII) (wider); [ReductiveGroupsPartIII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartIII) (wider); [ReductiveGroupsPartIII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartIII) (wider).  
Needed by 1 paper (not checked):

- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as Semisimple conjugacy-class quotient (rational and ℓ-adic semisimple Frobenius classes)

### Adjoint trace field

For a subgroup Γ of a linear algebraic group over a characteristic-zero field, its adjoint trace field is Q(tr(Ad γ):γ∈Γ) inside that field. This uses the adjoint representation on the Lie algebra, and does not by itself assert that the field is a number field.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ArithmeticFuchsianGroups §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticFuchsianGroups) (narrower).  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Adjoint trace field (lattices in PU(1,n))

### Affine morphism

A morphism of algebraic stacks is affine if it is representable by schemes and its base change along every affine scheme mapping to the target is an affine scheme. An affine diagonal means that the diagonal morphism has this property.

Built on: Algebraic stack; Fiber product of stacks; Representable morphism of stacks.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.22a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §1.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 1 paper (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Affine morphism (stack morphisms and affine diagonals)

### Affine-line invariance

Also: A¹-homotopy invariance.  
A presheaf F on smooth schemes over S is A¹-invariant if pullback along X×_S A¹_S→X gives an equivalence F(X)→F(X×_S A¹_S) for every X. For ordinary set- or group-valued functors equivalence means isomorphism; for derived or space-valued functors it means equivalence in the target category.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MotivesAndAlgebraicCycles §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Affine-line invariance (general)

### Age of a finite-order automorphism

Also: Fermionic shift.  
Let g have finite order r invertible in the ground field and act on a finite-dimensional vector space; after fixing a primitive r-th root ζ write its eigenvalues as ζ^{a_j} with 0≤a_j<r. Its age is Σ_j a_j/r, applied on a smooth stack sector to the stabilizer action on the tangent bundle. It is locally constant on a connected sector; choosing representatives 0<a_j≤r instead adds the dimension of the fixed subspace.

Built on: Tangent space; Inertia stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TopologicalMirrorSymmetryForHitchinSystems §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (same); [TopologicalMirrorSymmetryForHitchinSystems §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Fermionic shift (age using eigenvalue exponents in [0,1); alternate w adds sector dimension)

### Albanese morphism

Also: Albanese map.  
For a pointed smooth proper geometrically connected variety (X,x₀), the Albanese morphism a:X→Alb(X) sends x₀ to zero and is universal for pointed maps to abelian varieties. Every such map factors uniquely through a homomorphism from Alb(X); without a rational base point one uses the corresponding Albanese torsor.

Built on: Abelian scheme; Torsor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LogicAndDefinabilityInNumberTheoryPartII §0.8a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheoryPartII) (wider); [ColemanIntegrationPartII §4.0b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ColemanIntegrationPartII) (narrower); [JacobianChallenge §F.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallenge) (narrower).  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Albanese morphism (pointed smooth proper complex varieties)

### Algebraic cohomology subgroup

Given a specified cycle class map from a Chow group to a cohomology group, the algebraic cohomology subgroup is its image. For a real smooth variety in degree k with F₂ coefficients it means im(CH^k(X)→H^k(X(R),F₂)) for the Borel–Haefliger map, while complex cycle classes have degree 2k.

Built on: Borel–Haefliger cycle class map; Cycle class map.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [MotivesAndAlgebraicCycles §7.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles); [MotivesAndAlgebraicCycles §7.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles); [RealSurfacePeriodIndex §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSurfacePeriodIndex).  
Needed by 1 paper (not checked):

- [Olivier Benoist, Olivier Wittenberg, *On the integral Hodge conjecture for real varieties, I*, Inventiones Mathematicae (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Algebraic cohomology subgroup (image of the real Borel–Haefliger map with F₂ coefficients)

### Algebraic hypersurface

Also: Codimension-one algebraic subvariety.  
A hypersurface in a variety X is a closed subvariety of pure codimension one. In a smooth ambient variety this has the associated effective Cartier divisor structure locally; in singular ambient spaces pure codimension one alone need not imply local principality.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [MotivesAndAlgebraicCycles §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles); [NashBlowups §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups); [KloostermanMomentsAndPotentialAutomorphy §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy).  
Needed by 1 paper (not checked):

- [David Masser, Umberto Zannier, *Abelian varieties isogenous to no Jacobian*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.7): as Algebraic hypersurface (possibly reducible codimension-one closed subset of A_g)

### Algebraic K-theory

For a unital ring A, connective algebraic K-theory is the spectrum obtained by group completion of the E-infinity space of finite projective A-modules and their isomorphisms under direct sum. Nonconnective K-theory is the standard delooping extension with Bass negative groups, where K_{−r}(A) is the cokernel of K_{1−r}(A[t])⊕K_{1−r}(A[t^{-1}])→K_{1−r}(A[t,t^{-1}]) for r≥1; equivalently use nonconnective K-theory of perfect A-complexes.

Built on: E-infinity monoid; Spectrum; Perfect complex.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralAlgebraicKTheory §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (same); [GeneralAlgebraicKTheory §10.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (same); [GeneralAlgebraicKTheory §10.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (same); [GeneralAlgebraicKTheory §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (wider); [SchemeKTheoryOperations §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperations) (wider); [RefinedTraceMethods §Layer 3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (wider).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Algebraic K-theory (connective and nonconnective algebraic K-theory of abstract unital rings)

### Algebraic stratification

An algebraic stratification of a variety is a locally finite partition into smooth locally closed algebraic subvarieties satisfying the frontier condition that the closure of each stratum is a union of strata. For finite-type varieties in the present convention the partition is finite; Whitney conditions are additional when required. Constructibility with respect to the stratification means local constancy with finite-type stalks on every stratum.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MixedHodgeModulesAndIrregularHodgeTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (same); [MixedHodgeModulesAndIrregularHodgeTheory §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (same); [AlgebraicTopologyPartII §16.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopologyPartII) (wider).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Algebraic stratification (finite algebraic stratifications for rational constructible complexes)

### Algebraic subset of a complex domain

Let D be an open complex domain in an algebraic variety V; an irreducible algebraic subset of D means an irreducible analytic component of D∩Z for a closed algebraic subvariety Z⊂V. The ambient algebraic realization is part of the data, and the same definition applies to a product of D with an algebraic variety.

Built on: Complex analytic subset; Complex analytification.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [BallQuotientsAndComplexHyperbolicLattices §12.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (narrower).  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Algebraic subvariety in the ball realization (ball realization and its product with the ball quotient)

### Algebraic surface

An algebraic surface over a field k is a finite-type k-scheme of pure dimension two. Reducedness, integrality, smoothness and properness are stated separately in this scheme-theoretic convention.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [EnriquesSurfaces §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfaces) (narrower); [EnriquesSurfacesAndIntegralNonexistence §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfacesAndIntegralNonexistence) (narrower).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Surface (smooth proper surfaces and their singular covers)

### Almost Cartier divisor

Also: Generalized Cartier divisor.  
On an S₂ scheme that is Gorenstein in codimension one, an almost Cartier divisor is a rank-one reflexive fractional O_X-module that is invertible off a closed subset of codimension at least two. The group operation is tensor product followed by reflexive hull, and it is Q-Cartier when a positive reflexive tensor power is invertible.

Built on: Serre condition; Reflexive sheaf.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Almost Cartier divisor (canonical fractional sheaves on S₂, G₁ schemes and their Q-Cartier powers)

### Almost finite projective module

Also: Almost finitely generated projective module.  
Over an almost algebra A in a fixed almost setup (V,m), a module P is almost finite projective if for every η∈m there are a finite n and maps P→Aⁿ→P whose composite is η times the identity. Thus finite free factorizations are required only up to arbitrarily small scalar multiples in the distinguished ideal.

Built on: Almost algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P0.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same).  
Needed by 1 paper (not checked):

- [Yves André, *Le lemme d’Abhyankar perfectoïde*, Publications Mathématiques de l'IHÉS (2018)](https://pmihes.centre-mersenne.org/volume/PMIHES_2018__127_/): as Almost finite projective module (almost modules over the algebras in almost purity)

### Almost finitely presented module

Fix an almost setup (V,m) and an almost algebra A represented by an ordinary algebra R. In the approximation convention, an almost A-module M represented by N is almost finitely presented if for every ε∈m there is a finitely presented R-module P_ε and a map P_ε→N whose kernel and cokernel are annihilated by ε. This condition is interpreted modulo almost-zero modules and is independent of the representative in the usual almost setup.

Built on: Almost algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P0.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Perfectoid spaces*, Publications mathématiques de l'IHÉS 116 (2012), 245–313](https://arxiv.org/abs/1111.4914): as Almost finitely presented module (almost finite presentation via arbitrarily small kernel and cokernel errors)

### Almost flat module

For an almost algebra A, an almost A-module M is almost flat if the functor M⊗_A− on almost modules is exact. Equivalently its higher Tor objects vanish in the almost category. For ordinary representatives this means the corresponding Tor groups are annihilated by the defining almost ideal.

Built on: Almost algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P0.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Perfectoid spaces*, Publications mathématiques de l'IHÉS 116 (2012), 245–313](https://arxiv.org/abs/1111.4914): as Almost flat module (flatness internal to the almost module category)

### Almost unramified algebra

An almost A-algebra B is almost unramified, in the separable-algebra convention, if multiplication B⊗_A B→B identifies B with a direct algebra factor: B⊗_A B≅B×C with multiplication the projection. All tensor products and decompositions are in the fixed almost category.

Built on: Almost algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P0.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same); [PerfectoidSpaces §P0.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same).  
Needed by 1 paper (not checked):

- [Yves André, *Le lemme d’Abhyankar perfectoïde*, Publications Mathématiques de l'IHÉS (2018)](https://pmihes.centre-mersenne.org/volume/PMIHES_2018__127_/): as Almost unramified algebra (separable-algebra convention in the almost category)

### Analytic Banach ring

Also: Banach ring free of trivial spectrum.  
A commutative Banach ring A is analytic in the spectrum convention if every completed residue field H(x), for x∈M(A), is nondiscrete. This is a pointwise condition on the spectrum and does not require the existence of one globally chosen topologically nilpotent unit.

Built on: Berkovich spectrum; Completed residue field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCyclesPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII) (same); [TropicalAndBerkovichArithmetic §0.27](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Analytic Banach ring (general)

### Ancestor class

For a moduli space of pointed maps or curves with additional data admitting stabilization st to M̄_{g,n}, the i-th ancestor class is ψ̄_i=st*ψ_i. It uses the cotangent line after stabilization and can differ from the cotangent class on the original universal curve.

Built on: Cotangent line class; Moduli stack of stable curves; Stabilization morphism.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GromovWittenTheory §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (narrower).  
Needed by 1 paper (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Ancestor class (stable-map and NMSP ancestors)

### Arithmetic locally symmetric variety

An arithmetic locally symmetric variety is an arithmetic quotient Γ\D of a Hermitian symmetric domain D, equipped with its canonical algebraic structure from the arithmetic quotient theorem. For neat Γ it is smooth, and choosing a connected domain and its stabilizing arithmetic subgroup gives the connected version.

Built on: Hermitian symmetric domain; Arithmetic subgroup; Neat subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraVarieties §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower); [ShimuraVarieties §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same); [ShimuraVarieties §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Arithmetic locally symmetric variety (neat arithmetic quotients of a connected Hermitian symmetric domain)

### Arithmetic quotient

For a connected semisimple real group G arising from a rational algebraic group, an arithmetic subgroup Γ and a compact subgroup M, an arithmetic quotient is Γ\G/M. It has its natural real analytic orbifold structure; when the action is free, for example for suitable torsion-free Γ, it is a real analytic manifold.

Built on: Arithmetic subgroup; Homogeneous space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ArithmeticLocallySymmetricSpaces §ALS.0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower); [ArithmeticLocallySymmetricSpaces §ALS.0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower); [PELModuli §M3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower).  
Needed by 1 paper (not checked):

- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Arithmetic quotient (torsion-free arithmetic quotients with arbitrary compact isotropy M)

### Artin conductor of a constructible complex

Also: Artin conductor.  
For a constructible complex F on a smooth curve and a closed point y, its Artin conductor is a_y(F)=rank(F_generic)−rank(F_y)+Sw_y(F_generic), using the geometric generic point of the strict local curve and its inertia action. Ranks and Swan conductors are alternating for complexes; for the extension j_*V of a local system this recovers codim(V^I)+Sw(V).

Built on: Swan conductor; Rank of a perfect complex.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ArithmeticGaloisRepresentations §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower).  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Artin conductor (general)

### Artin–Schreier sheaf

For a finite field k of characteristic p and nontrivial additive character ψ:k→Q_lbar×, l≠p, the Artin–Schreier sheaf L_ψ is the rank-one lisse summand of the pushforward of the constant sheaf under u↦u^{|k|}−u selected by ψ. Choose the character/eigensummand convention so that geometric Frobenius at x∈k_m has trace ψ(Tr_{k_m/k}x). Pullback along a function f gives the additive-character sheaf L_{ψ(f)}.

Built on: Finite locally constant étale sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FourierDeligneTransform §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierDeligneTransform) (same); [FourierDeligneTransform §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierDeligneTransform) (wider).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Artin–Schreier sheaf (rank-one additive-character sheaf on A^1 over F_p)

### Azumaya algebra

An Azumaya algebra on a scheme X is an O_X-algebra which étale-locally is a matrix algebra of positive finite rank. Equivalently, it is faithful and finite locally free as a module, and the map A⊗Aᵒᵖ→End_OX(A) induced by left and right multiplication is an isomorphism.

Built on: Vector bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §2.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Azumaya algebra (general)

### Base change of a relative dualizing object

In a cartesian square with f:X→S and f′:X′→S′, the exceptional base-change transformation gives b_X^*f^!1_S→f′^!1_S′, hence b_X^*ω_f→ω_f′. Pulling back cohomology classes and composing with this map defines base change in relative dualizing cohomology, with supports pulled back as well; compatible specified triangles carry the induced map on their cofibers.

Built on: Relative dualizing object; Derived inverse image; Exceptional inverse image; Cofiber; Local cohomology of a quasi-coherent sheaf.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [VStackSheavesAndLisseCategoriesPartII §9.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategoriesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Base change in dualizing cohomology (étale dualizing cohomology and compatible defect triangles)

### Base change of a rigid-analytic space

For a complete valued extension L/K and a rigid-analytic K-space X, base change X_L is the fiber product X×_{Spa(K,O_K)}Spa(L,O_L). It is constructed locally using completed tensor products of affinoid algebras and glued over affinoid charts.

Built on: Completed algebraic closure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GaloisActionOnEtaleCohomology §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaloisActionOnEtaleCohomology) (same); [AdicSpacesPartII §R0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (wider); [AdicEtaleGeometry §A1.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry) (same); [AdicSpacesPartIII §R2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower).  
Needed by 1 paper (not checked):

- [Bogdan Zavyalov, *Mod-p Poincaré Duality in p-adic analytic geometry*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.2): as Geometric base change of a rigid-analytic space (L=C, the completed algebraic closure)

### Big Cohen–Macaulay test ideal

Also: BCM test ideal; Plus test ideal.  
Let (R,m) be a complete normal local domain of dimension d with canonical module ω_R and effective Q-divisor Δ such that n(K_R+Δ)=div(f), choosing an effective canonical representative and an R⁺-algebra B containing f^{1/n}. Define the test submodule as the annihilator in ω_R of ker(H_m^d(R)→H_m^d(B)), where the map is inclusion followed by multiplication by f^{1/n}; its identification via ω_R=O_R(K_R) gives the pair test ideal τ_B(R,Δ).

Built on: Absolute integral closure; Canonical divisor; Matlis dual; Local cohomology of a quasi-coherent sheaf.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as BCM test ideal (B=R⁺ for complete normal local Q-Gorenstein rings and pairs)

### Big cohomology class

A real (1,1)-cohomology class on a compact Kähler manifold is big if it contains a closed current T with T≥εω for some Kähler form ω and ε>0. For a class with a smooth closed semipositive representative χ, bigness is equivalently ∫_Xχ^n>0.

Built on: Kähler form; Positive (1,1)-current; Semipositive (1,1)-form.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as Big semipositive class (class of a smooth semipositive form)

### Borel construction

Also: Homotopy quotient.  
For a topological group G acting on X, its homotopy quotient is EG×_G X, the diagonal quotient of EG×X for a contractible free universal G-space EG. Its homotopy type is independent of the chosen universal space.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [InverseGaloisAndArithmeticFundamentalGroupsPartII §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroupsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Olivier Benoist, *The period-index problem for real surfaces*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Borel construction (C₂ conjugation action on complex points)

### Borel–Haefliger cycle class map

For a smooth variety X over a real closed field, the Borel–Haefliger class sends a codimension-k subvariety to the mod-two fundamental class of its real locus in H^k(X(R),F₂). Extend additively and pass to rational equivalence to obtain CH^k(X)→H^k(X(R),F₂), using semialgebraic cohomology over general real closed fields.

Built on: Chow group; Real algebraic locus; Semialgebraic cohomology; Fundamental class.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCycles §7.6b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (same).  
Needed by 1 paper (not checked):

- [Olivier Benoist, Olivier Wittenberg, *On the integral Hodge conjecture for real varieties, I*, Inventiones Mathematicae (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Borel–Haefliger cycle class (real loci over arbitrary real closed fields)

### Borel–Serre compactification

For a neat arithmetic quotient of a symmetric space, the Borel–Serre compactification adjoins a boundary face for each proper rational parabolic, retaining its unipotent and Levi directions and replacing positive split-torus coordinates by their limits in [0,∞). Glue the horospherical charts according to parabolic inclusions and take the arithmetic quotient; the same construction for G/M with compact M retains the extra compact directions and gives a manifold with corners.

Built on: Arithmetic quotient; Langlands decomposition; Relative simple root; Neat subgroup.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ArithmeticLocallySymmetricSpaces §ALS.2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower); [ArithmeticLocallySymmetricSpaces §ALS.2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower).  
Needed by 1 paper (not checked):

- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Borel–Serre compactification (neat quotients Γ\G/M with compact M, including the compact directions)

### Bounded power torsion

For an element a of a ring A and an A-module M, the a-power torsion is M[a^∞]=⋃_{n≥1}ker(a^n:M→M). It is bounded if a^N M[a^∞]=0 for some integer N, equivalently this union stabilizes.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DerivedModuleAlgebra §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (narrower).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Bounded element-power torsion (a=ϖ, not necessarily p); Bounded p-power torsion (a=p)

### Brauer group

The Brauer group Br(X) of a scheme is the group of Morita equivalence classes of Azumaya O_X-algebras. Tensor product is the group operation, the class of O_X is the identity, and the opposite algebra gives the inverse.

Built on: Azumaya algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §2.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Brauer group (general)

### Cameral cover

For a reductive group with Cartan Lie algebra t and Weyl group W, a cameral cover associated to a section a of the twisted Chevalley base c_D is X_a=X×_{c_D}t_D. It has the induced Weyl action and is finite over X under the usual Chevalley-quotient hypotheses. For outer forms t, W and the twists are descended from the pinned split data.

Built on: Chevalley morphism; Hitchin base; Outer form of a reductive group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (same).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Cameral cover (family of Weyl covers over X pulled back from a Hitchin section)

### Canonical cover of an Enriques surface

Also: K3-like covering; Canonical double cover.  
For an Enriques surface Y over an algebraically closed field, the canonical cover is the torsor under the Cartier dual of Pic^τ_{Y/k} determined by the inclusion Pic^τ_{Y/k}→Pic_{Y/k}. Its degree is two; in characteristic two it may be inseparable and is often called the K3-like cover, without requiring the covering surface to be smooth.

Built on: Enriques surface; Numerically trivial Picard subgroup; Picard scheme; Weil pairing.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnriquesSurfacesAndIntegralNonexistence §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfacesAndIntegralNonexistence) (narrower); [EnriquesSurfacesAndIntegralNonexistence §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfacesAndIntegralNonexistence) (wider); [EnriquesSurfaces §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfaces) (narrower).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Canonical cover (purely inseparable cover of a simply connected Enriques surface)

### Canonical model

Also: Log canonical model.  
For a proper normal variety with Q-Cartier K_X, big canonical divisor and finitely generated canonical ring, its canonical model is Proj of that ring, computed using any sufficiently divisible Cartier Veronese. For a log pair use the log canonical ring of K_X+Δ, and relatively use relative Proj over the base. Finite generation and bigness are hypotheses here; the model is independent of the chosen Veronese.

Built on: Section ring; Log pair; Big divisor; Canonical divisor.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Canonical model (Proj of a finitely generated big canonical ring)

### Cap product

In a sheaf-theoretic cohomology theory, a class α:1→L[n] acts on u:1→K[m] by their tensor product, producing α∩u:1→(L⊗K)[n+m]. When K is a dualizing object this is the cohomology action on Borel–Moore or dualizing cohomology; specified purity identifications may express the result as a class for a different relative base.

Built on: Derived tensor product; Relative dualizing object.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MotivesAndAlgebraicCycles §0.5a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower); [AlgebraicTopology §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (narrower); [CohomologyOfGroups §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CohomologyOfGroups) (narrower).  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Cap product (cohomology acting on relative dualizing cohomology via smooth purity)

### Center of a valuation

Given a valuation ring V⊂K and a morphism Spec K→X, a center on X is an extension Spec V→X of that morphism, or its image point together with the induced local map. At that point x the map O_{X,x}→V is local (and domination is meant when these rings are embedded in K); a nonseparated X can have more than one center.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicCoefficientsAndComparisonsPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisonsPartII) (same); [AdicSpacesPartII §R0.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as Center of a valuation (general)

### Characteristic Chow class of an étale complex

Also: Zero-dimensional characteristic class; Saito characteristic class.  
For a constructible finite-Tor étale complex F on a smooth pure-dimensional scheme X, its zero-dimensional characteristic Chow class is cc_X,0(F)=0_X^!CC(F)∈CH₀(X), using the zero section of T*X. For a smooth scheme with components of different dimensions perform the construction componentwise; the notation here specifies the zero-dimensional class rather than a total Chern-type class.

Built on: Characteristic cycle of an étale complex; Refined Gysin map; Cotangent bundle; Chow group.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Characteristic class of a constructible sheaf (zero-dimensional class on smooth schemes)

### Characteristic class map of a principal bundle

Also: Characteristic class map.  
A principal G-bundle P→X has a classifying map X→BG, and its characteristic class map with coefficients A is the induced pullback H*(BG,A)→H*(X,A). The map is independent of the classifying map up to homotopy; for a discrete finite G this identifies the source with group cohomology.

Built on: Torsor; Borel construction; Singular cohomology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CharacteristicClasses §1.1b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (narrower).  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Characteristic class map (G-covers and F_p cohomology of their complex realizations)

### Characteristic cycle of an étale complex

Also: Saito characteristic cycle; CC(F).  
For a constructible finite-Tor étale complex F on a smooth pure d-dimensional scheme over a perfect field with coefficients prime to the characteristic, CC(F) is the integral d-cycle on T*X supported on SS(F) characterized by the Milnor formula (CC(F),df)_x=−dimtot RΦ_x(F,f) at isolated characteristic test points, étale locally. The unshifted vanishing-cycle convention is used, so for a lisse sheaf of rank r one has CC(F)=(−1)^d r[T*_X X].

Built on: Singular support of an étale complex; Isolated characteristic point; Intersection number; Total dimension of a ramification representation; Nearby cycle.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Characteristic cycle (general)

### Characteristic variety

For a coherent D_X-module M on a smooth characteristic-zero variety, choose a good filtration and identify Gr D_X with Sym T_X. Its characteristic variety is Supp(Gr M)⊂T^*X, independent of the chosen good filtration, with the reduced closed support convention. The zero module has empty characteristic variety; multiplicities belong to the separate characteristic-cycle construction.

Built on: D-module; Good filtration; Cotangent bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpringerResolutionAndCharacteristicCycles §8.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (same).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Characteristic variety (characteristic support for coherent algebraic D-modules)

### Chevalley morphism

Also: Adjoint quotient of a Lie algebra.  
For a reductive group G with Lie algebra g, the Chevalley morphism is the invariant quotient χ:g→c=Spec O(g)^G. In characteristic zero or a characteristic where Chevalley restriction holds, a maximal torus gives c≅t/W. The scalar action on g induces the weighted action on c, so outer forms and line-bundle twists of the quotient map descend compatibly.

Built on: Reductive group scheme; Invariant ring; Adjoint Lie algebra bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [ReductiveGroups §11C](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Chevalley morphism (Lie-algebra invariant quotient and its outer and line-bundle twists)

### Chow exterior product

Also: External product of Chow classes.  
The exterior product of cycles induces CH_i(X)⊗CH_j(Y)→CH_{i+j}(X×Y), using the fundamental cycle of each product with its generic multiplicities. It descends modulo rational equivalence and extends to algebraic stacks in their equivariant or intersection-theoretic Chow theory.

Built on: Chow group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [VirtualFundamentalClassPartII §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (narrower); [SchemeAndStackFoundations §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [VirtualFundamentalClass §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower).  
Needed by 1 paper (not checked):

- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Chow exterior product (rational exterior products for schemes and quotient-stratified stacks)

### Chow group supported in a given dimension

For a proper variety X, the group CH_i(X) is supported in dimension at most r if there is a closed subvariety Z⊂X of dimension at most r such that CH_i(Z)→CH_i(X) is surjective. A universal support condition requires the indicated surjectivity after every extension of the base field; the quantifier over Z and extensions must be specified.

Built on: Chow group; Chow functoriality.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCycles §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Needed by 1 paper (not checked):

- [Olivier Benoist, Olivier Wittenberg, *On the integral Hodge conjecture for real varieties, I*, Inventiones Mathematicae (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Chow group supported in dimension two (CH₀ supported in dimension at most two, sometimes after every algebraically closed extension)

### Chow ring

For a smooth pure d-dimensional scheme or algebraic stack admitting intersection theory, its Chow ring has A^i(X)=A_{d-i}(X), with multiplication given by refined intersection along the diagonal. Stack versions use the corresponding intersection-theoretic Chow groups, with rational coefficients when stipulated.

Built on: Chow group; Refined Gysin map; Chow exterior product.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [VirtualFundamentalClassPartII §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (narrower); [SchemeAndStackFoundations §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [EquivariantIntersectionTheory §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantIntersectionTheory) (narrower).  
Needed by 1 paper (not checked):

- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Chow ring (rational Chow rings of smooth algebraic stacks)

### Codimension

For an irreducible closed subset Z of a locally noetherian scheme X, its codimension is the dimension of O_{X,η_Z}, equivalently the supremum of lengths of chains of irreducible closed subsets from Z to an irreducible component of X. For a closed subset with several components take the minimum of their codimensions when writing a lower bound. On a locally noetherian algebraic stack compute codimension on a smooth atlas; smooth base change preserves this relative codimension.

Built on: Algebraic stack.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [SchemeKTheoryOperationsPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperationsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Codimension (minimum component codimension of a closed substack in a smooth quotient stack)

### Cohen–Macaulay locus

For a coherent module M on a locally noetherian scheme X, its Cohen–Macaulay locus is the set of points x for which depth_{O_X,x}(M_x)=dim Supp(M_x). The zero stalk is included by convention; the locus of X means that of O_X, and an open subscheme is obtained only when openness is known.

Built on: Coherent sheaf.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [DeformationAndDerivedPatchingAlgebraPartII §K0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebraPartII); [DeformationAndDerivedPatchingAlgebra §3.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra); [SpringerResolutionAndCharacteristicCycles §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, *Macaulayfication of Noetherian schemes*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Cohen–Macaulay locus (coherent modules, with openness under CM-quasi-excellence)

### Cohomological characteristic class

Also: Abbes–Saito characteristic class.  
For a separated finite-type morphism f:X→S and a constructible finite-Tor complex F that is ULA over S, the relative cohomological characteristic class is C_X/S(F)=Tr(id_F)∈H⁰(X,K_X/S), using the diagonal as a cohomological correspondence. Over a field this is the absolute Abbes–Saito characteristic class; it is a class on X, not the scalar trace on its global cohomology.

Built on: Lefschetz–Verdier trace; Relative dualizing object; Universal local acyclicity.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [VStackSheavesAndLisseCategoriesPartII §8.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategoriesPartII) (narrower); [EtaleDualityAndPerverseSheaves §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower).  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Cohomological characteristic class (general)

### Cohomological field theory

Also: CohFT.  
A cohomological field theory consists of a graded state space H with an even nondegenerate graded-symmetric pairing and classes Ω_{g,n}:H^{⊗n}→H*(M̄_{g,n}) for stable (g,n), equivariant with Koszul signs and satisfying the separating and nonseparating gluing identities by contraction with the inverse pairing. In the flat-unit version an element 1∈H satisfies Ω_{0,3}(1,a,b)=η(a,b) and insertion of 1 is pullback along the forgetting map; versions without a flat unit retain the gluing axioms.

Built on: Gluing morphism of stable curves; Moduli stack of stable curves; Singular cohomology.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [GromovWittenTheory §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (narrower).  
Needed by 1 paper (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Cohomological field theory (generalized unit version of the NMSP theory)

### Compact dual of a period domain

For a vector space with prescribed Hodge numbers and a polarizing bilinear form, the compact dual is the closed flag variety of filtrations of those dimensions satisfying the bilinear orthogonality relations. Opposedness to the conjugate filtration and Hodge positivity are omitted; imposing them selects the period domain as an open subset.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ShimuraData §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (narrower).  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Flag variety and compact dual (polarized Hodge filtrations and the ball compact dual)

### Compact-support Poincaré polynomial

For a cohomology theory over a field with finite-dimensional compact-support groups vanishing outside finitely many degrees, the unsigned compact-support Poincare polynomial is P_c(X,t)=Σ_i dim H_c^i(X)t^i. The signed convention is P_c^sgn(X,t)=Σ_i(−1)^i dim H_c^i(X)t^i=P_c(X,−t). The coefficient field and the signed or unsigned convention must be fixed; the input uses the signed one.

Built on: Derived global sections.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [CountingBundlesAndHallAlgebrasOfCurves §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Needed by 1 paper (not checked):

- [Olivier Schiffmann, *Indecomposable vector bundles and stable Higgs bundles over smooth projective curves*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p06): as Compact-support Poincaré polynomial (signed compact-support Poincare polynomial in Betti or l-adic cohomology)

### Compactifiable morphism of v-stacks

A morphism of v-stacks is compactifiable in the partial compactification convention if it factors as an open immersion followed by a partially proper morphism. The second morphism is not required to be quasicompact, so the definition allows a partial rather than a proper compactification.

Built on: Open immersion of v-stacks; Partially proper morphism of v-stacks.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondSixOperations §S0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondSixOperations) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Compactifiable morphism of v-stacks (general)

### Compatible system of roots

For a unit a in a field or ring and a multiplicatively closed set S of positive integers, a compatible system of S-indexed roots consists of a_n with a_1=a and a_{mn}^m=a_n for m,n∈S. Equivalently it is a point above a in the inverse limit of the multiplicative group under the S-power maps.

Built on: Multiplicative group sheaf; Limit in an infinity category.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [PerfectoidSpaces §P1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower); [PerfectoidSpaces §P0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower); [DirectSummandsAndBigCohenMacaulay §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DirectSummandsAndBigCohenMacaulay) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Compatible root system (prime-to-p roots of a pseudouniformizer)

### Completed ℓ-adic coefficient sheaf

On a pro-étale site, the completed integral coefficient sheaf is Ẑ_ℓ=lim_n Z/ℓ^n and its rational counterpart is Q̂_ℓ=Ẑ_ℓ[1/ℓ]. Completed ℓ-adic cohomology means derived global sections of these sheaves, not cohomology of discrete constant Z_ℓ or Q_ℓ sheaves.

Built on: Derived global sections; Pro-étale site of a rigid-analytic space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalAdicEtaleCohomology §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology) (narrower); [ClassicalAdicEtaleCohomologyPartII §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomologyPartII) (narrower); [HodgeTateAndCanonicalSubgroups §6.34](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (wider); [EnhancedDerivedSheaves §E4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Needed by 1 paper (not checked):

- [Bogdan Zavyalov, *Mod-p Poincaré Duality in p-adic analytic geometry*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.2): as Completed p-adic coefficient sheaves and cohomology (ℓ=p on rigid spaces)

### Complex ball quotient

Also: S_Γ; locally complex hyperbolic variety.  
For a lattice Γ⊂PU(1,n), a complex ball quotient is the analytic quotient Γ\B^n, equipped with its compatible normal quasi-projective algebraic structure. A torsion-free lattice gives a smooth quotient with universal covering B^n; finite stabilizers are permitted in the general quotient.

Built on: Complex analytification; Lattice in a Lie group; Projective unitary group; Quasi-projective variety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BallQuotientsAndComplexHyperbolicLattices §9.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (same); [BallQuotientsAndComplexHyperbolicLattices §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (narrower); [BallQuotientsAndComplexHyperbolicLattices §9.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (narrower).  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Algebraic complex ball quotient and uniformization (torsion-free lattices, n>1)

### Complex dimension

The local complex dimension of a complex analytic space is the Krull dimension of its local analytic ring, and the dimension of the space is the supremum of its local dimensions. For a pure n-dimensional ambient space and a pure d-dimensional analytic subspace, codimension is n−d; algebraic varieties use their local algebraic rings and agree with analytification.

Built on: Complex analytic subset; Complex analytification.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ComplexComparisonPartII §C0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [ComplexKahlerGeometry §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Complex dimension and codimension (algebraic and analytic dimensions in ball-quotient intersections)

### Complex Hessian equation

On a complex n-manifold with positive (1,1)-form ω and real (1,1)-form χ, the complex k-Hessian equation is (χ+i∂∂̄u)^k∧ω^{n−k}=fω^n, with eigenvalues of ω^{-1}(χ+i∂∂̄u) in Γ_k. With σ_k the unnormalized elementary symmetric polynomial, the left-hand ratio is σ_k(λ)/binomial(n,k), which fixes the normalization of f.

Built on: Dolbeault operator; Gårding cone; Hermitian volume form; Real (1,1)-form; Relative Hermitian endomorphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexHessianEquations §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower); [ComplexHessianEquations §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower).  
Needed by 1 paper (not checked):

- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as Complex k-Hessian equation (Kähler backgrounds χ+tω and right-hand side c_t^k exp(kF_t))

### Complex hyperbolic metric

On B^n⊂C^n the complex hyperbolic metric is the Hermitian metric with coefficients g_{i j̄}=c(δ_ij/(1−|z|²)+z̄_i z_j/(1−|z|²)²), for a fixed c>0. Its real part is a Riemannian metric invariant under PU(1,n), so it descends to torsion-free ball quotients.

Built on: Complex ball quotient; Projective unitary group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BallQuotientsAndComplexHyperbolicLattices §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (same); [RealSemisimpleLieGroups §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same); [BallQuotientsAndComplexHyperbolicLattices §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (narrower).  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Canonical complex hyperbolic metric (metric on ball quotients; curvature scale unrestricted)

### Complex Laplacian

Also: Hermitian Laplacian; Canonical Laplacian.  
For a Hermitian form ω=i g_{j k̄}dz^j∧dz̄^k, the complex Laplacian is Δ_ωu=tr_ω(i∂∂̄u)=g^{j k̄}∂_j∂_{k̄}u. It equals n(i∂∂̄u∧ω^{n−1})/ω^n; on an almost complex manifold the analogous canonical operator uses the (1,1) part of d acting on ∂̄u.

Built on: Dolbeault operator; Hermitian volume form; Relative Hermitian endomorphism.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ComplexHessianEquations §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower).  
Needed by 1 paper (not checked):

- [Bin Guo, Duong H. Phong, *On L^infinity estimates for fully non-linear partial differential equations*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.6): as Complex Laplacian (Hermitian and canonical almost-Hermitian versions)

### Complex Monge–Ampère equation

For a real (1,1)-form χ on a complex n-manifold, the classical complex Monge–Ampère equation prescribes (χ+i∂∂̄u)^n=fΩ for a positive volume form Ω and a real C² function u. The elliptic branch requires χ+i∂∂̄u>0; relative to Ω=ω^n the equation is det(ω^{-1}(χ+i∂∂̄u))=f.

Built on: Dolbeault operator; Hermitian volume form; Real (1,1)-form; Relative Hermitian endomorphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexHessianEquations §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower); [ComplexHessianEquations §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower).  
Needed by 1 paper (not checked):

- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as Complex Monge–Ampère equation (f=c_t^n exp(nF_t), Kähler elliptic branch)

### Complex multiplication of an abelian variety

Also: CM.  
A g-dimensional abelian variety in characteristic zero has complex multiplication if its geometric rational endomorphism algebra contains a commutative semisimple Q-algebra of dimension 2g. For an elliptic curve over C this is equivalent to its endomorphism ring being larger than Z, with rational endomorphism algebra an imaginary quadratic field.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EllipticCurves §Layer 1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurves) (narrower); [ShimuraVarieties §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Needed by 1 paper (not checked):

- [David Masser, Umberto Zannier, *Abelian varieties isogenous to no Jacobian*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.7): as Complex multiplication (complex elliptic curves)

### Conductrix

For a simply connected Enriques surface Y in characteristic two, let X̃ be the normalization of its canonical cover and let D be the conductor divisor on X̃. The conductrix is the unique effective divisor C on Y whose pullback to X̃ is D; 2C is the biconductrix.

Built on: Canonical cover of an Enriques surface; Conductor divisor; Enriques surface; Étale simply connected scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnriquesSurfacesAndIntegralNonexistence §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfacesAndIntegralNonexistence) (same).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Conductrix (characteristic-two simply connected Enriques surface)

### Conical subset

Also: Closed conical subset.  
A subset C of a vector bundle E→X is conical if it is invariant under the fiberwise action of G_m by scalar multiplication. A closed conical subset is additionally Zariski closed, so its closure includes the relevant zero vectors; this is a property of the subset, without multiplicities.

Built on: Vector bundle.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [SheafConvolutionOnAbelianVarieties §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties); [SpringerResolutionAndCharacteristicCycles §8.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles); [LanglandsParameterStacks §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks).  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Conical subset (closed conical subsets of an algebraic cotangent bundle)
