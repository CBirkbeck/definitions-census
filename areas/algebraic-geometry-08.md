# Algebraic geometry: definitions 701 to 800 of 1332

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Group of integral affine transformations

Also: Aff(M); integral affine group; M⋊GL(M).  
For a lattice M, Aff(M)=M⋊GL(M) is the group of affine automorphisms x↦Ax+b of M_R with A∈GL(M) and b∈M. Allowing b∈M_R gives the group of affine maps with integral linear part.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ScatteringDiagrams §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ScatteringDiagrams) (narrower).  
Status of the work: planned for ScatteringDiagrams, after §1.1.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Group of integral affine transformations (x↦Ax+b with A∈GL(M), b∈M)

### Group scheme action

Also: group action on a scheme; algebraic group action; torus action; G-variety.  
An action of a group scheme G over S on an S-scheme (or algebraic space) X is a morphism a:G×_SX→X with a∘(m×id)=a∘(id×a) and a∘(e×id)=id, equivalently functorial actions of the groups G(T) on X(T) for all S-schemes T. Equivariant morphisms are those commuting with the actions, and the fixed locus is the fixed-point functor, a closed subscheme under separatedness hypotheses.

Built on: Fixed-point subscheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 1 paper (not checked):

- [Tommaso Maria Botta, Richárd Rimányi, *Bow varieties: Stable envelopes and their 3d mirror symmetry*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0002): as Group action on a scheme (algebraic groups (tori) acting on complex varieties, with fixed loci)

### h-transverse lattice polygon

Also: h-transverse polygon; horizontally transverse polygon.  
A lattice polygon Δ⊂R² is h-transverse if every edge is horizontal or has a direction vector (k,1) with k∈Z, i.e. its primitive outer normals are (0,±1) or ±(1,−k); equivalently every horizontal line y=r with r∈Z misses Δ, contains an edge, or meets ∂Δ only in lattice points. These are the polygons for which floor decompositions of tropical curves of the dual degree are available.

Built on: Rational convex polyhedron.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic curves and their moduli: quasi-smooth derived stacks, compactified Jacobians and double ramification, stable quasimaps, Severi varieties and tropical plane curves, the prime form and real algebraic curves.  
Needed by 1 paper (not checked):

- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as h-transverse polygon (general)

### Half of a real Enriques surface

Let S be a real Enriques surface and let its canonical complex K3 double cover carry the two lifts of real conjugation. A half of S(R) is the image of the fixed locus of one lift; the two images form an unordered disjoint open-and-closed decomposition of S(R), allowing empty halves.

Built on: Enriques surface; Canonical cover of an Enriques surface; Real algebraic locus; K3 surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealSurfacePeriodIndex §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSurfacePeriodIndex) (same).  
Needed by 1 paper (not checked):

- [Olivier Benoist, *The period-index problem for real surfaces*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Half of a real Enriques surface (the unordered halves of a real Enriques surface)

### Half-spin representation

Also: Semispin representation; S⁺ and S⁻.  
For Spin_{2n} (n≥2), the half-spin representations S⁺ and S⁻ are the two irreducible 2^{n−1}-dimensional summands of the spin representation (even and odd parts of ∧^•W). They are dual to each other when n is odd and self-dual when n is even; for n odd they are faithful, while for n even their images are the half-spin groups, quotients of Spin_{2n} by a central μ₂ other than the kernel of Spin_{2n}→SO_{2n}.

Built on: Spin representation; Spin group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SpinRepresentations §Summary](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SpinRepresentations) (narrower); [SpinRepresentations §Layer 4: the spin and half-spin representations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SpinRepresentations) (narrower); [SpinGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpinGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Half-spin representation (Spin_{4m} with self-dual half-spin modules; images Spin^±_{4m})

### Harmonic metric

Also: Hitchin–Simpson metric; Hermitian–Yang–Mills metric for Higgs bundles; Solution of the Hitchin equations.  
For a Higgs bundle (E,θ) on a compact Kähler manifold, a Hermitian metric H is harmonic if D_H+θ+θ*_H is projectively flat; on a curve with area form ω, ∫ω=1, this is the Hitchin equation F_{D_H}+[θ,θ*_H]=−2πi(deg E/rank E)ω·Id, with the convention deg E=(i/2π)∫tr F (flat when deg E=0). Polystable Higgs bundles admit such metrics, unique up to scaling on stable summands (Hitchin, Simpson).

Built on: Higgs bundle; Hermitian metric on a vector bundle; Chern connection; Kähler form; Slope stability.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MappingClassGroupsAndCanonicalRepresentations §5.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations).  
Status of the work: planned for a new roadmap: Anosov representations, convex cocompact actions and properly convex projective domains.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Harmonic metric (stable degree-d Higgs bundles on a curve; trace-free equation with fixed determinant connection)

### Hermitian symmetric domain of tube type

Also: Tube-type domain.  
A Hermitian symmetric domain is of tube type if it is biholomorphic to V+iC⊂V⊗_R C for a finite-dimensional real vector space V and an open proper convex cone C in V. Here proper means containing no affine line; arbitrary tube domains need not themselves be symmetric.

Built on: Hermitian symmetric domain.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Tube domain (tube-type irreducible Hermitian symmetric domains)

### Higher Brézin–Gross–Witten tau function

Also: r-BGW tau function; r-Brézin–Gross–Witten tau function; Generalized BGW tau function.  
For r≥2, the r-BGW tau function is the r-KdV tau function, normalized by τ(0)=1, whose Sato Grassmannian point is spanned by the normalized formal asymptotic solution of the r-Bessel quantum curve ((−1)^r r(ℏ^{1/2}d/dx)^{r−1}xℏ^{1/2}d/dx−1)Ψ=0, x=z^r/r, and its successive normalized formal antiderivatives (with the exponential prefactor removed). For r=2 it is the Brézin–Gross–Witten unitary-matrix-model tau function of KdV; matrix-model (generalized Kontsevich) presentations agree up to rescaling of ℏ and times, and its identification with Theta-class descendant potentials is a theorem, not part of the definition.

Built on: r-KdV tau function; Sato Grassmannian; Boson–fermion correspondence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integrable hierarchies and cohomological field theories: the KP hierarchy and the Sato Grassmannian, Frobenius manifolds, Givental–Teleman actions and topological recursion.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as r-Brézin–Gross–Witten tau function (boson–fermion image of the r-Bessel Sato point, Z(0)=1, with the paper's ℏ and time scaling)

### Higher Du Bois singularity

Also: k-Du Bois singularity; Du Bois singularity (k=0).  
A complex variety X has k-Du Bois singularities (k≥0) if the natural maps Ω^p_X→Ω̲^p_X from Kähler p-forms to the graded pieces of the Du Bois complex are quasi-isomorphisms for all 0≤p≤k; k=0 is the Du Bois condition O_X≅Ω̲^0_X.

Built on: Du Bois complex; Sheaf of Kähler differentials.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MixedHodgeModulesAndIrregularHodgeTheory, after §5.1.  
Needed by 1 paper (not checked):

- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Higher Du Bois singularity (general k≥0, applied to local complete intersections)

### Hilbert–Kunz multiplicity

Also: e_HK; Hilbert–Kunz function.  
For a d-dimensional noetherian local ring (R,m) of characteristic p>0 and an m-primary ideal I, e_HK(I;R)=lim_{e→∞} length_R(R/I^{[p^e]})/p^{ed}, where I^{[p^e]} is generated by the p^e-th powers of elements of I; Monsky proved the limit exists, and e_HK(R)=e_HK(m;R). One has 1≤e_HK(R)≤e(R), the Hilbert–Samuel multiplicity.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: singularities in positive and mixed characteristic: tight closure and F-singularities, big Cohen–Macaulay test ideals, BCM- and plus-rationality, and perfectoid purity.  
Needed by 1 paper (not checked):

- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as Hilbert–Kunz multiplicity (m-primary ideals of characteristic-p local rings; ring invariant for I=m)

### Hitchin Picard stack

Also: Abstract Prym; Picard stack of regular centralizer torsors.  
Over the Hitchin base, the Hitchin Picard stack assigns to a section a the groupoid of J_a-torsors on the curve, with tensor product from the commutative regular centralizer. It acts on the Hitchin fiber by twisting a Higgs bundle through the map J_a→Aut(P,θ). Rigidification by the specified constant central automorphisms gives a different Picard stack or group space and is recorded as extra data.

Built on: Regular centralizer; Torsor; Strictly commutative Picard stack; Hitchin fibration; Rigidification.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [TopologicalMirrorSymmetryForHitchinSystems §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Abstract Prym (relative Picard stack of J_a-torsors and its Z(X,G)-rigidification)

### Hitchin spectral curve

Also: Spectral curve; Spectral cover; BNR spectral curve; Spectral curve of a Higgs bundle.  
For a smooth projective curve X, a line bundle D with total space Tot(D) and tautological section t, and a point a=(a₁,…,a_n) of the GL_n Hitchin base ⊕_iH⁰(X,D^{⊗i}), the spectral curve X_a⊂Tot(D) is the zero locus of t^n+a₁t^{n−1}+⋯+a_n, a finite flat degree-n cover of X; over the Hitchin base this gives the universal spectral curve. For a Higgs bundle (E,θ) one takes a to be the coefficients of the characteristic polynomial of θ, with sign conventions (e.g. a_i=(−1)^i tr∧^iθ) varying between sources.

Built on: Hitchin base; Higgs bundle; Invertible sheaf.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Status of the work: planned for EndoscopicTransferAndUnitaryTraceComparison, after §3.8.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Spectral curve (GL_n with D=Ω¹_X(−1) over a p-adic field, universal family over X×A)

### Hochschild chain complex

Also: Hochschild complex; Hochschild homology of a dg category; Cyclic bar complex; CC_*(A).  
For a dg category A over k, the Hochschild chain complex is the cyclic bar complex ⊕_{n≥0}⊕_{a_0,…,a_n}Hom(a_1,a_0)⊗Hom(a_2,a_1)⊗⋯⊗Hom(a_0,a_n)[n], with differential combining the internal differentials and the Hochschild boundary b (Koszul signs). It computes A⊗^L_{A^e}A, and Connes' operator B (b²=B²=bB+Bb=0) makes it a mixed complex whose homology is Hochschild homology HH_*(A).

Built on: Differential graded module; Tensor product of dg categories; Derived tensor product of modules.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [RefinedTraceMethods §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower); [DGAInfinity §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (narrower); [HochschildHomologyAndHKR §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HochschildHomologyAndHKR) (narrower).  
Needed by 1 paper (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Hochschild chain complex (dg categories over C with Connes' operator)

### Hochschild homology of a monoidal category

Also: Categorical trace; Cocenter; hh(A,M).  
For an algebra object A in a symmetric monoidal ∞-category such as St^L_k (a k-linear presentable monoidal category) and an A-bimodule M, hh(A,M)=A⊗_{A⊗A^{rev}}M, computed by the cyclic bar construction; hh(A)=hh(A,A) is the cocenter (categorical trace), with trace functor tr:M→hh(A,M) induced by the unit. Monoidal functors A→A′ induce functors hh(A)→hh(A′).

Built on: Presentable infinity-category; Tensor product of presentable categories.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for EnhancedDerivedSheaves, after §E5:presentability.2.  
Needed by 1 paper (not checked):

- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Hochschild homology of a monoidal category (algebra objects in St^L_k)

### Hodge datum

Also: Connected Hodge datum; Generic Hodge datum; Hodge subdatum; Adjoint Hodge datum.  
A (connected) Hodge datum is a pair (G,D) of a reductive Q-algebraic group G and a connected component D of a G(R)-conjugacy class of homomorphisms h:S→G_R which, through a faithful representation, define polarizable rational Hodge structures whose generic Mumford–Tate group is G. A Hodge subdatum (G′,D′) consists of a Q-subgroup G′⊂G and an orbit D′⊂D of G′(R) with the same property; the adjoint datum replaces G by G^ad with the induced domain, and the generic Hodge datum of a polarizable VHS is its generic MT group with the Mumford–Tate domain of its Hodge structures.

Built on: Deligne torus; Mumford–Tate group; Generic Mumford–Tate group; Mumford–Tate domain.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ShimuraData, after §3.4.  
Needed by 1 paper (not checked):

- [Gregorio Baldi, Bruno Klingler, Emmanuel Ullmo, *On the distribution of the Hodge locus*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01226-0): as Hodge datum (generic connected datum of a polarizable ZVHS, with subdata, adjoint datum and product decompositions)

### Hodge morphism

A morphism of Hodge data is a rational algebraic group homomorphism carrying the specified conjugacy class of Hodge homomorphisms into that of the target. When it also carries the chosen arithmetic subgroup into the target subgroup, its induced holomorphic map of connected Hodge quotients is a Hodge morphism.

Built on: Hodge homomorphism; Connected Hodge variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ShimuraVarieties §P.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Status of the work: planned for ShimuraData, after §3.19.  
Needed by 1 paper (not checked):

- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Hodge morphism (holomorphic quotient maps induced by morphisms of Hodge data)

### Hodge-to-de Rham degeneration

Also: E_1-degeneration of the Hodge-to-de Rham spectral sequence; log Hodge-to-de Rham degeneration.  
For a morphism f:X→S with relative (possibly logarithmic) de Rham complex Ω^•_{X/S}, the Hodge-to-de Rham spectral sequence E_1^{p,q}=R^qf_*Ω^p_{X/S}⇒R^{p+q}f_*Ω^•_{X/S} is the spectral sequence of the stupid filtration σ^{≥p}; Hodge-to-de Rham degeneration means that it degenerates at E_1. Over a field with finite-dimensional terms this is equivalent to Σ_{p+q=n}dim H^q(X,Ω^p)=dim H^n_dR(X) for all n.

Built on: Logarithmic de Rham complex; Sheaf of Kähler differentials; Derived global sections.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for GaussManinAndKatzPCurvature, after §3.1.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Hodge-to-de Rham degeneracy condition (hypercohomology of j_*Ω^•_{0X†/0S†} on the maximally degenerate log Calabi–Yau space)

### Hodge–Deligne polynomial

Also: E-polynomial.  
For a complex algebraic variety with finite-dimensional mixed Hodge cohomology, its compact-support Hodge–Deligne polynomial is E_c(X;u,v)=Σ_{i,p,q}(−1)^i dim_C Gr_F^p Gr_{p+q}^W H_c^i(X,C) u^p v^q. The same definition applies to finite-monodromy coefficients with their geometric mixed Hodge structure, and equivariant versions take a character-isotypic piece or keep a representation-ring value. For a finite quotient stack with characteristic-zero coefficients use invariant cohomology of the cover.

Built on: Mixed Hodge structure on algebraic cohomology; Derived global sections.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TopologicalMirrorSymmetryForHitchinSystems §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (same); [TopologicalMirrorSymmetryForHitchinSystems §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (wider).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Hodge–Deligne polynomial (compact-support E-polynomials with finite-character coefficients and invariants)

### Hodge–Du Bois number

Also: Hodge–Du Bois Hodge number.  
For a proper complex variety Y, the Hodge–Du Bois numbers are h^{p,q}(Y)=dim_C Gr_F^pH^{p+q}(Y,C) for the Hodge filtration of Deligne's mixed Hodge structure, equivalently dim H^q(Y,Ω̲^p_Y) by degeneration of the Du Bois Hodge-to-de Rham spectral sequence. For smooth projective Y they are the usual Hodge numbers, but in general they differ from Hodge–Deligne numbers dim Gr_F^pGr^W_{p+q}H^k.

Built on: Mixed Hodge structure on algebraic cohomology; Du Bois complex; Hodge number.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ComplexKahlerGeometry §Summary.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Status of the work: planned for MixedHodgeModulesAndIrregularHodgeTheory, after §5.1.  
Needed by 1 paper (not checked):

- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Hodge–Du Bois number (proper n-dimensional complex varieties, 0≤p,q≤n)

### Hodge–Newton irreducibility

For a connected reductive group over a nonarchimedean local field, an acceptable pair ([b],{μ}) is Hodge–Newton irreducible if μ^diamond−ν_b is a linear combination of all simple coroots with strictly positive rational coefficients. Acceptability also requires κ_G(b)=μ^natural and nonnegative dominance. For a torus the positivity condition is vacuous; Hodge–Newton indecomposability is a different, weaker condition.

Built on: Acceptable σ-conjugacy class; Newton cocharacter.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [PadicHodgeTheoryPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheoryPartII) (narrower).  
Needed by 1 paper (not checked):

- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Hodge–Newton irreducibility (arbitrary reductive G/Q_p and not necessarily minuscule μ)

### Hodge–Tate differential sheaf

Also: Ω̃_Y; R¹ν_*O; Hodge–Tate sheaf.  
For a smoothoid (e.g. smooth rigid-analytic) space Y over a perfectoid extension of Q_p, with ν:Y_v→Y_ét the morphism of sites and O the completed structure sheaf of the v-site, Ω̃_Y:=R¹ν_*O. It is locally free, ∧^iΩ̃_Y≅R^iν_*O by cup product, and for Y smooth over K it is canonically Ω¹_{Y/K}(−1); for Y=X×T with T perfectoid it is pr_X*Ω¹_X(−1).

Built on: Derived direct image; Structure sheaf on the perfectoid v-site; Small étale site of a rigid-analytic space; Sheaf of Kähler differentials; Tate twist.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AInfCohomology §The first higher direct image of the completed structure sheaf](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology).  
Status of the work: planned for PerfectoidTowers, after §P9.11.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Hodge–Tate differential sheaf (smoothoid spaces, notably X×T with T perfectoid)

### Hodge–Tate logarithm

Also: HTlog; Hodge–Tate morphism.  
For a commutative rigid-analytic group G over a perfectoid extension K of Q_p and a smoothoid space X with ν:X_v→X_ét, the Hodge–Tate logarithm is the composite R¹ν_*Ĝ→R¹ν_*(Lie G⊗O)=Lie G⊗Ω̃_X of the map induced by the p-adic logarithm log_G and the identification of R¹ν_*O with the Hodge–Tate differential sheaf. On global sections it sends the class of a v-Ĝ-torsor to a section of Lie G⊗Ω̃_X, and in families X×T it gives a morphism from the Picard v-stack of Ĝ-torsors to T↦H⁰(X×T,Lie G⊗Ω̃).

Built on: p-adic logarithm; Topologically p-torsion subgroup; Hodge–Tate differential sheaf; Derived direct image; Strictly commutative Picard stack.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PerfectoidTowers, after §P9.11.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Hodge–Tate logarithm (regular centralizer J over X×A, giving P_v→A_{J,Ω})

### Hodge–Tate weight

For a Hodge–Tate representation V of G_K, use the convention that a weight a has multiplicity dim_K(C_p(a)⊗V)^{G_K}. For de Rham V this equals dim_K Gr^a D_dR(V), so Q_p(1) has weight −1. With coefficient fields weights may be labeled by embeddings of K; regularity means every labeled multiplicity is at most one.

Built on: De Rham representation; Tate twist.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.P7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (same); [AutomorphicGaloisRepresentationsPartII §Finite-coefficient periods, descent and geometric comparison](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicGaloisRepresentationsPartII) (same); [PadicHodgeTheory §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheory) (narrower); [PotentialModularityAndCompatibleSystems §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialModularityAndCompatibleSystems) (narrower).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Hodge–Tate weight (de Rham graded-piece convention, with regularity meaning distinct weights)

### Holomorphic contact manifold

Also: Complex contact manifold; Holomorphic contact structure.  
A complex manifold Y of dimension 2n+1 with a holomorphic hyperplane subbundle ξ⊂TY that is maximally non-integrable; equivalently a holomorphic line bundle L and an L-valued holomorphic 1-form α:TY→L, surjective with kernel ξ, such that α∧(dα)^n is nowhere zero in local trivializations of L (a condition independent of the trivialization). L=TY/ξ need not be trivial.

Built on: Holomorphic differential form; Exterior derivative; Invertible sheaf.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §4.4.  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Holomorphic contact manifold (line bundle O_Y(1) and O_Y(1)-valued contact form α)

### Holomorphic symplectic form

Also: Holomorphic symplectic structure.  
A holomorphic symplectic form on a complex manifold X is a closed holomorphic 2-form σ∈H^0(X,Ω^2_X) that is nondegenerate at every point, i.e. v↦σ(v,·) is an isomorphism T_X→Ω^1_X; then dim X=2n is even and σ^n trivializes K_X. On compact Kähler manifolds holomorphic forms are automatically closed; a holomorphic symplectic manifold is a manifold equipped with such a form.

Built on: Holomorphic differential form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [PainleveEquations §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PainleveEquations) (wider).  
Status of the work: defined in PainleveEquations §0.6.  
Needed by 1 paper (not checked):

- [Olivier Debarre, Daniel Huybrechts, Emanuele Macrì, Claire Voisin, *Computing Riemann–Roch polynomials and classifying hyper-Kähler fourfolds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1016): as Holomorphic symplectic form (compact Kähler manifolds (closedness automatic))

### Holomorphic symplectic manifold

Also: Complex symplectic manifold.  
A complex manifold S with a closed holomorphic 2-form ω that is nondegenerate on every holomorphic tangent space; dim_C S is then even. Exactness of ω is not required; T^*X with ω=dλ, λ the tautological 1-form, is the basic exact example (sign conventions ω=±dλ vary).

Built on: Holomorphic differential form; Exterior derivative.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TopologicalMirrorSymmetryForHitchinSystems §Summary](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems); [K3Surfaces §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3Surfaces); [PainleveEquations §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PainleveEquations).  
Status of the work: planned for ComplexKahlerGeometry, after §3.4.  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Holomorphic symplectic manifold (not necessarily exact; ω=dλ on cotangent bundles)

### Homogeneous cohomological field theory

Also: Conformal CohFT; Homogeneous CohFT.  
A CohFT Ω on V is homogeneous for an Euler vector field E=Σ(α_it_i+β_i)∂_i of conformal dimension δ if, with deg multiplying H^{2d} by d and p:M̄_{g,n+1}→M̄_{g,n} forgetting the last marking, (deg+Σ_jα_{a_j})Ω_{g,n}(v_{a_1},…,v_{a_n})+p_*Ω_{g,n+1}(v_{a_1},…,v_{a_n},Σ_iβ_iv_i)=((g−1)δ+n)Ω_{g,n}(v_{a_1},…,v_{a_n}) for all stable (g,n) and inputs. Sign and normalization conventions vary between sources; homogeneous semisimple CohFTs are determined by their genus-zero part (Teleman).

Built on: Cohomological field theory; Euler vector field of a Frobenius manifold; Stabilization morphism; Cohomological Gysin map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GromovWittenTheory, after §7.1.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Homogeneous cohomological field theory (the paper's convention, for all stable pairs and inputs)

### Homogeneous coordinate ring

Also: S(X).  
For a closed subscheme (e.g. projective variety) X⊂P^N_k, S(X)=k[x_0,…,x_N]/I(X), graded by total degree, where I(X) is the saturated homogeneous ideal of X (for a variety, all homogeneous polynomials vanishing on X). It depends on the embedding and in general differs from the section ring of O_X(1).

Built on: Projective variety; Section ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [GroebnerGeometry §4.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroebnerGeometry) (wider).  
Status of the work: defined in GroebnerGeometry §4.10.  
Needed by 1 paper (not checked):

- [Alex Massarenti, Massimiliano Mella, *Bronowski’s conjecture and the identifiability of projective varieties*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2023-0072): as Homogeneous coordinate ring (projective varieties)

### Homological equivalence

Also: Homological equivalence of cycles; ℓ-adic homological equivalence.  
Given a cycle class map cl to a Weil cohomology theory (for instance rational ℓ-adic cohomology), two algebraic cycles of the same codimension on a smooth projective variety are homologically equivalent if their difference has cycle class zero. With rational coefficients the classes modulo homological equivalence form the image of cl; a priori the relation depends on the chosen cohomology (e.g. on ℓ), and it implies numerical equivalence (a theorem).

Built on: Cycle class map; Chow group; Numerical equivalence.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCycles §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (wider).  
Needed by 1 paper (not checked):

- [Junyi Xie, *Numerical spectrums control cohomological spectrums*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0080): as Homological equivalence (ℓ-adic homological equivalence with rational coefficients)

### Homological realization of relative Chow motives

Also: Realization functor of relative Chow motives; Corti–Hanamura realization.  
For a complex quasi-projective base B, the realization functor CHM(B)→D^b_c(B,Q) sends (f:X→B,p,m) to the direct summand of Rf_*Q_X[2m] (with the matching Tate twist) cut out by the action of p, where a relative correspondence acts through its cycle class in Borel–Moore homology of X×_B Y, identified with a morphism group between the pushforwards. It is compatible with composition, and idempotents split in D^b_c(B).

Built on: Relative Chow motive; Cycle class map; Bounded constructible derived category; Derived direct image.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §2.6.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Homological realization (relative Chow motives over a smooth complex base to D^b_c(B,Q))

### Homotopy sheaf of a pointed stack

Also: Homotopy group sheaf; π_n(X,*); Homotopy sheaf; Homotopy group scheme (representable case).  
For a pointed sheaf of spaces (X,x) on a site and n≥0, π_n(X,x) is the sheafification of U↦π_n(X(U),x|_U); it is a sheaf of pointed sets for n=0, of groups for n≥1 and of abelian groups for n≥2. On the fpqc site of affine schemes over a base, when π_n(X,x) is representable by a group scheme it is called the n-th homotopy group scheme of X.

Built on: Infinity-categorical sheaf; ∞-category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Homotopy sheaf of a pointed higher stack (fpqc sheaves on affine A-schemes; representable case = homotopy group scheme)

### Hook partition

Also: Hook; Hook shape (a,1^b).  
A hook partition is a partition of the form (a,1^b) with a≥1 and b≥0, i.e. one whose Young diagram consists of a single row and a single column sharing their first box.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SymmetricFunctions §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions) (same).  
Needed by 1 paper (not checked):

- [Claudiu Raicu, Keller VandeBogert, *Stable sheaf cohomology on flag varieties*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1071): as Hook partition (hooks (a,1^b); the paper also uses two-column partitions (all parts ≤2) alongside)

### Hyper-Kähler manifold of K3^[n]-type

Also: K3^[n]-type; K3 Hilbert scheme deformation type.  
An irreducible holomorphic symplectic manifold is of K3^[n]-type (n≥1) if it is deformation equivalent to the Hilbert scheme S^[n] of n points on a K3 surface S; for n=1 these are the K3 surfaces. Deformations through non-projective Kähler manifolds are allowed.

Built on: Irreducible holomorphic symplectic manifold; Deformation equivalence; Hilbert scheme of points; K3 surface.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MotivesAndAlgebraicCycles §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, Ruxuan Zhang, *The \(D\)-equivalence conjecture for hyper-Kähler varieties via hyperholomorphic bundles*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01339-8): as K3^[n]-type (projective hyper-Kähler varieties of K3^[n]-type)

### Hyperresolution

Also: Cubical hyperresolution; Simplicial resolution; Smooth proper hypercovering.  
A smooth proper hyperresolution of a complex variety X is an augmented simplicial (or cubical) scheme ε:X_•→X with every X_m smooth that is of cohomological descent, e.g. a proper hypercovering: X_0→X and each X_m→(cosk_{m−1}X_{≤m−1}/X)_m proper surjective. Guillén–Navarro Aznar cubical hyperresolutions are finite, giving bounded models; they exist by resolution of singularities and any two are dominated by a third.

Built on: Smooth morphism; Proper morphism of algebraic stacks; Resolution of singularities.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CrystallineCohomologyPartII §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomologyPartII) (narrower).  
Status of the work: planned for MotivicEtaleKTheory, after §3.2.  
Needed by 1 paper (not checked):

- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Hyperresolution (smooth proper simplicial or cubical hyperresolutions of complex varieties)

### Ideal of topologically nilpotent elements

Also: Small-element ideal.  
For a nonarchimedean Banach ring A, let A° be its subring of power-bounded elements and A°° the ideal in A° of elements a with a^n→0. For a uniform algebra equipped with its power-multiplicative spectral norm, these are respectively {a:|a|≤1} and {a:|a|<1}; the latter may be regarded as a nonunital ring.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [AdicSpacesPartII §R0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (narrower); [AdicSpacesPartII §R0.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (narrower); [TropicalAndBerkovichArithmetic §0.27](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Small-element ideal (uniform nonarchimedean Banach algebras with their spectral norm)

### Ideal sheaf

Also: quasi-coherent ideal; sheaf of ideals; coherent ideal.  
On a scheme or algebraic stack X, an ideal sheaf is a quasi-coherent O_X-submodule I⊂O_X; it is coherent when X is locally noetherian and corresponds to the closed subscheme V(I). For f:Y→X the pulled-back ideal is the image f^{−1}I·O_Y of f^*I→O_Y, not f^*I itself; on DM stacks ideals are compatible ideals on an étale atlas.

Built on: Quasi-coherent sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StackPointsAndResidualGerbes §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (wider).  
Needed by 1 paper (not checked):

- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Ideal sheaf (noetherian schemes and DM stacks; vanishing locus and image pullback)

### Identifiability

Also: h-identifiability; Generic identifiability; Identifiability at generic rank.  
An embedded variety X⊂P^N is h-identifiable if a general point of Sec_h(X) lies in exactly one (h−1)-plane spanned by h points of X; when the abstract secant map is generically finite this says it has degree one. Generic identifiability is h-identifiability for h the generic rank, in the perfect case N+1=h(dim X+1).

Built on: Secant variety; Generic rank.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GenericDoublePointInterpolation, after §3.2.  
Needed by 1 paper (not checked):

- [Alex Massarenti, Massimiliano Mella, *Bronowski’s conjecture and the identifiability of projective varieties*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2023-0072): as Identifiability (subgeneric h, uniqueness of the spanned plane); Generic identifiability (at the generic rank, perfect format)

### Iitaka dimension

For a Cartier divisor D on a proper integral variety X, κ(X,D)=−∞ if no positive multiple has a nonzero section, and otherwise is the maximum dimension of the images of the rational maps defined by complete linear systems |mD|. For Q-Cartier D use positive sufficiently divisible Cartier multiples, giving the same invariant. For a dominant family over an integral base, the relative Iitaka dimension in the generic-fiber convention is κ(X_η,D_η).

Built on: Section ring; Rational Cartier divisor.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HilbertModularSurfaces §Kodaira dimension.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularSurfaces).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §3.3.  
Needed by 1 paper (not checked):

- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Iitaka dimension (rational divisors and relative dimension on the generic fiber)

### Ind-constructible sheaf

Also: Shv(Y); ind-constructible sheaf category.  
For a scheme S of finite type over a field, Shv(S) is the ind-completion of the small stable category of constructible complexes; in the characteristic-zero D-module model it is the ind-completion of the compact regular holonomic objects of D(S), and in the ℓ-adic model Ind of constructible complexes. For an algebraic stack or prestack Y, Shv(Y) is the limit of Shv(S) over affine S→Y along !-pullbacks.

Built on: Constructible sheaf; Regular holonomic D-module; Compact object; D-module.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SheafTheoreticSmithTheory §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafTheoreticSmithTheory) (narrower).  
Status of the work: planned for EnhancedDerivedSheaves, after §E5:presentability.1.  
Needed by 1 paper (not checked):

- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Ind-constructible sheaf (regular-holonomic D-module model in characteristic zero, extended to algebraic stacks)

### Ind-syntomic algebra

An A-algebra B is ind-syntomic if it is a filtered colimit of syntomic A-algebras. The transition homomorphisms in the presentation are not required to be syntomic.

Built on: Syntomic morphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidQuotientsPartII §Q7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidQuotientsPartII) (same).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Ind-syntomic algebra (general)

### Ind-variety

Also: ind-group; ind-topology; ind-variety structure on Aut(A^n).  
An ind-variety over k is a set V with a countable increasing filtration V_1⊂V_2⊂⋯ with V=⋃V_k, each V_k a variety and V_k closed in V_{k+1}, two filtrations being equivalent if each piece of one is a closed subvariety of a piece of the other; it carries the ind-topology (a subset is closed iff its intersection with every V_k is closed), and an ind-group is a group object. Aut(A^n) is an ind-group for the filtration by Aut(A^n)_{≤d} (map and inverse of degree ≤d), each closed in an affine space of polynomial maps.

Built on: Algebraic variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SheafTheoreticSmithTheory §3.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafTheoreticSmithTheory) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §1.3.  
Needed by 1 paper (not checked):

- [Andriy Regeta, Christian Urech, Immanuel van Santen, *Group theoretical characterizations of rationality*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01348-7): as Ind-variety structure on the automorphism group of affine space (the ind-group Aut(A^n) filtered by degree, with continuous inclusion into Bir(A^n))

### Indecomposable hyperplane arrangement

Also: Irreducible arrangement; Decomposable arrangement.  
A central arrangement A in V is decomposable if after a linear change of coordinates V=V_1⊕V_2 it is the product of nonempty arrangements in V_1 and V_2, i.e. its defining polynomial factors as g(x_1,…,x_a)h(x_{a+1},…,x_n) with g,h nonconstant; otherwise it is indecomposable (irreducible). Coordinates on which f does not depend lie in the centre and do not count as a factor.

Built on: Central hyperplane arrangement.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TuttePolynomialAndArrangements, after §3.1.  
Needed by 1 paper (not checked):

- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Indecomposable hyperplane arrangement (central arrangements)

### Index of a Brauer class

Also: Brauer index.  
For a field K and α∈Br(K), its index is the degree of the central division K-algebra in its Brauer class, namely the square root of that algebra’s K-dimension. Equivalently it is the gcd of degrees of finite splitting fields, also the least such degree; for a class on an integral scheme its generic index means the index after restriction to the function field.

Built on: Brauer group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealSurfacePeriodIndex §0.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSurfacePeriodIndex) (same); [SemisimpleAlgebras §Layer 6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SemisimpleAlgebras) (narrower).  
Needed by 1 paper (not checked):

- [Olivier Benoist, *The period-index problem for real surfaces*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Index (generic-field index of Brauer classes on a smooth real surface)

### Infinitesimal neighborhood

For a closed immersion Z↪X with quasi-coherent ideal I, the n-th infinitesimal neighborhood of Z is the closed subspace or substack defined by I^{n+1}, for n≥0. For a stack point this uses its closed residual gerbe rather than replacing that gerbe by a chosen field-valued point.

Built on: Closed immersion of algebraic stacks; Quasi-coherent sheaf; Residual gerbe.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StackPointsAndResidualGerbes §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (same); [StackPointsAndResidualGerbes §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (narrower); [SchemeAndStackFoundations §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Infinitesimal neighborhood (power-ideal neighborhoods of closed residual gerbes)

### Int-amplified endomorphism

Also: Integrally amplified endomorphism.  
A surjective endomorphism f of a projective variety X is int-amplified if there is an ample Cartier divisor (or line bundle) L such that f^*L−L (resp. f^*L⊗L^{−1}) is ample. It is amplified in the sense of Krieger–Reschke if f^*L−L is ample for some Cartier divisor L, not necessarily ample; every polarized endomorphism is int-amplified.

Built on: Relatively ample divisor; Invertible sheaf; Polarized endomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DynamicalDegreesOfRationalMaps, after §3.1.  
Needed by 1 paper (not checked):

- [Junyi Xie, *Numerical spectrums control cohomological spectrums*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0080): as Int-amplified endomorphism (general)

### Integral closure of an ideal

Also: integrally closed ideal; Ī.  
For an ideal J of a commutative ring R, its integral closure J̄ is the set of u∈R satisfying an equation u^n+c_1u^{n−1}+⋯+c_n=0 with c_i∈J^i; it is an ideal containing J. For a coherent ideal sheaf on a noetherian scheme it is formed stalkwise (or on affine opens).

Built on: Ideal sheaf.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IntegralClosureOfIdealsAndReductions §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralClosureOfIdealsAndReductions) (narrower).  
Status of the work: planned for IntegralClosureOfIdealsAndReductionsPartII, after §6.7.  
Needed by 1 paper (not checked):

- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Integral closure of an ideal (coherent ideal sheaves and Kummer ideals via Kummer charts; J^(a) is the closure of J^a)

### Integral local Shimura variety

Also: Integral local shtuka space.  
For a parahoric model Gcal and a local datum (G,b,{μ}), the integral local shtuka v-sheaf over Spd O_breveE classifies a Gcal-torsor on the relative Witt-vector space with a leg given by an untilt, a Frobenius isomorphism away from that leg bounded by μ, and a quasi-isogeny to the b-framing shtuka. Isomorphisms preserve both Frobenius and framing, and the definition uses v-descent over test perfectoid spaces. The name integral local Shimura variety is standard in the minuscule case; arbitrary bounds give integral local shtuka spaces, and formal-scheme representability is an additional assertion.

Built on: Local shtuka datum; Parahoric group scheme; Diamondification; Torsor; Moduli space of local p-adic shtukas.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HeckeStacksAndLocalShtukas §HS2.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (narrower).  
Status of the work: planned for HeckeStacksAndLocalShtukas, after §HS2.19.  
Needed by 1 paper (not checked):

- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Integral local Shimura variety (integral parahoric one-leg local shtuka v-sheaves, not necessarily minuscule)

### Integral morphism of monoids

Also: integral homomorphism of monoids; integral log morphism.  
A homomorphism θ:P→Q of integral commutative monoids is integral if for every integral monoid P′ and homomorphism P→P′ the pushout Q⊕_PP′ in monoids is integral. A morphism of fine log schemes is integral if its maps on geometric stalks of characteristic monoids are integral; integral log smooth morphisms are flat.

Built on: Fine saturated monoid; Log structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CrystallineCohomology §CR.5:log-algebra.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (same).  
Needed by 1 paper (not checked):

- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Integral morphism of monoids (integral monoid maps and integral log morphisms)

### Integral of a δ-form

Also: integration of δ-forms; ∫_X ω.  
On a pure n-dimensional good k-analytic space X without boundary, a compactly supported δ-form ω of bidegree (n,n) is integrated by choosing a skeleton Σ containing its support and setting ∫_Xω=∫_Σω|_Σ, the weighted-cell integral of the resulting top-degree polyhedral current; equivalently one sums over finitely many tropical charts with a partition of unity. The value is independent of the choices and extends the Chambert-Loir–Ducros integral of smooth forms.

Built on: δ-form; Skeleton of a Berkovich analytic space; Polyhedral current; Boundary of a Berkovich analytic space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Integral of a δ-form (boundaryless spaces, or X∖∂X, or closed analytic subspaces)

### Integral perfectoid ring

Also: Perfectoid ring (BMS sense).  
A ring S is integral perfectoid if it is π-adically complete for some π∈S with π^p dividing p (p=uπ^p for a unit u), the Frobenius of S/p is surjective, and the kernel of Fontaine's map θ:A_inf(S)=W(S^♭)→S is principal, where S^♭ is the tilt. In characteristic p these are exactly the perfect rings; for p-torsion-free S with a compatible p^{1/p}, the condition is that Frobenius induces an isomorphism S/p^{1/p}→S/p.

Built on: Tilt of a ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P1.24](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same); [PerfectoidSpacesPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpacesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as Integral perfectoid ring (p-adically complete rings, not necessarily noetherian or domains; perfectoid R⁺-algebras)

### Integral point of a linear algebraic group

For a linear algebraic group G over a number field K, choose a faithful K-representation on V and a full O_K-lattice L⊂V. Its integral subgroup consists of g∈G(K) satisfying gL=L; different such choices give commensurable subgroups, though not literally the same subset.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdelicAlgebraicGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (wider); [AdelicAlgebraicGroups §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (wider).  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Integral points of a linear algebraic group (Q- and number-field groups used in arithmeticity and period quotients)

### Integral tropical manifold

Also: tropical manifold; (B,P); polarized tropical manifold.  
An integral tropical manifold is an integral polyhedral complex (B,P) whose support B is a topological manifold, with a fan structure S_τ along every cell τ such that for τ⊆σ the fan structure along σ induced by S_τ is equivalent to S_σ. It carries an integral affine structure with singularities, with charts given by the maximal cells and by the fan structures at vertices; with a strictly convex multivalued piecewise linear function it is polarized.

Built on: Polyhedral complex; Fan structure along a cell; Integral affine manifold with singularities.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Integral tropical manifold (compact integral tropical manifolds of Gross–Siebert)

### Interior cohomology

Also: Middle cohomology; Inner cohomology.  
For a cohomology theory with a natural proper-support map H_c^i(X,E)→H^i(X,E), its interior cohomology is the image of this map in the coefficient abelian category. It inherits any functorial Hodge, Galois or other realization structure; identification with cohomology of an intermediate extension requires additional hypotheses and is not the definition.

Built on: Derived global sections.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [KloostermanMomentsAndPotentialAutomorphy §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy) (narrower); [KloostermanMomentsAndPotentialAutomorphy §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy) (narrower); [ArithmeticLocallySymmetricSpaces §ALS.5b.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower); [HilbertModularVarietiesAndShimuraCurves §R18.4.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (narrower).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Middle cohomology (de Rham, etale and Hodge realizations for a curve)

### Intermediate Jacobian

Also: Griffiths intermediate Jacobian; J(X).  
For a smooth proper complex variety X and k≥1, the k-th Griffiths intermediate Jacobian is the complex torus J^k(X)=H^{2k−1}(X,C)/(F^kH^{2k−1}(X,C)+H^{2k−1}(X,Z)), the integral cohomology taken modulo torsion; for a threefold J(X)=H^3(X,C)/(F^2H^3+H^3(X,Z)). It is in general not algebraic; when the Hodge structure has level one (e.g. h^{3,0}=0 for a threefold) it is an abelian variety, principally polarized by the cup-product pairing.

Built on: Mixed Hodge structure on algebraic cohomology; Complex torus; Principally polarized abelian variety; Singular cohomology.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MotivesAndAlgebraicCycles §7.13 Quartic threefold calculations and their hypotheses.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles).  
Status of the work: planned for ComplexComparisonPartII, after §C5.3.  
Needed by 1 paper (not checked):

- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Intermediate Jacobian (smooth proper complex threefolds (Fano threefolds and node blowups), k=2, with the principal polarization from the intersection pairing)

### Intersection multiplicity

Also: Serre intersection multiplicity; Tor formula.  
For subvarieties V,W meeting properly in a regular (e.g. smooth) variety X and an irreducible component Z of V∩W with local ring R=O_{X,Z}, the intersection multiplicity is i(Z;V·W)=Σ_i(−1)^i length_R Tor_i^R(O_V,O_W) (Serre's formula). The intersection product is V·W=Σ_Z i(Z;V·W)[Z].

Built on: Proper intersection.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [EtaleDualityAndPerverseSheaves §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [SchemeAndStackFoundations §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [SchemeKTheoryOperationsPartII §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperationsPartII) (narrower).  
Needed by 1 paper (not checked):

- [János Kollár, Claire Voisin, *Flat pushforwards of Chern classes and the smoothability of cycles below the middle dimension*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.7): as Intersection multiplicity (properly intersecting integral subvarieties of a smooth variety)

### Invariant direct image

Also: Invariant pushforward; π_*^G; Equivariant pushforward to the quotient.  
For a group G acting on X, a G-invariant morphism π:X→Y (G acting trivially on Y) and a G-equivariant O_X-module F, the equivariant structure makes G act on π_*F, and π_*^GF=(π_*F)^G is the subsheaf of invariant sections, i.e. sections over π^{−1}(V) fixed by G. For a finite group with quotient π:X→X/G it is right adjoint to pullback with trivial equivariant structure, and exact (given by the averaging projector) when |G| is invertible.

Built on: Equivariant coherent sheaf; Categorical quotient; Invariant ring.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GL2ModularityLiftingPartII §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GL2ModularityLiftingPartII) (narrower); [SchemeAndStackFoundations §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §2.23a.  
Needed by 1 paper (not checked):

- [Jenia Tevelev, Sebastián Torres, *The BGMN conjecture via stable pairs*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0016): as Invariant direct image (finite quotient C^i×M→Sym^iC×M, S_i-equivariant bundles, characteristic zero)

### Invariant rational function

Also: f-invariant rational function; Rational first integral; k(X)^f.  
For an irreducible variety X over a field k and a dominant rational self-map f:X⇢X, a rational function H∈k(X) is f-invariant if H∘f=H, i.e. f^*H=H for the induced k-embedding f^*:k(X)→k(X). The invariant functions form a subfield k(X)^f with k⊆k(X)^f⊆k(X), and a non-constant one is a rational first integral: f preserves the fibres of H:X⇢P^1.

Built on: Algebraic variety.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ProjectiveModelsAndPeriodBoundsOnShimuraVarieties §9.1 Descent of a linearised line bundle to a quotient by a finite group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/ProjectiveModelsAndPeriodBoundsOnShimuraVarieties).  
Status of the work: planned for DynamicalDegreesOfRationalMaps, after §1.1.  
Needed by 1 paper (not checked):

- [Junyi Xie, *The existence of Zariski dense orbits for endomorphisms of projective surfaces*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1004): as Invariant rational function (dominant rational self-maps of irreducible varieties; 'no non-constant invariant function' means k(X)^f=k)

### Invariant subvariety of a foliation

Also: F-invariant subvariety; F-invariant divisor; ε(D); Invariant ideal sheaf.  
An ideal sheaf J⊆O_X is invariant under a derivation ∂ if ∂(J)⊆J. For a foliation F on a normal variety X, a closed subvariety S is F-invariant if, on an open set U meeting S on which F is locally free, ∂(I_S|_U)⊆I_S|_U for every local section ∂ of F. For a prime divisor D on X, or over X using the pulled back foliation on a model carrying D, ε(D)=0 if D is invariant and ε(D)=1 otherwise.

Built on: Foliation; Pulled back foliation; Prime divisor over a variety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Invariant subvariety of a foliation (general, with ε(D) for divisors on or over X)

### Inverse limit of topoi

For an inverse diagram of Grothendieck topoi and geometric morphisms, its inverse limit is the 2-categorical, or pseudolimit, topos equipped with a compatible cone of geometric morphisms. Its universal property identifies geometric morphisms from any test topos with compatible cones to the diagram, including the coherence isomorphisms. In a presentation by sites this may be constructed by a suitable limit site; it is not the inverse limit of spaces or of their point sets.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [PerfectoidSpaces §P7.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower); [DiamondsAndVStacks §D0.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower); [AnalyticToricGeometryPartII §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticToricGeometryPartII) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Perfectoid spaces*, Publications mathématiques de l'IHÉS 116 (2012), 245–313](https://arxiv.org/abs/1111.4914): as Inverse limit of étale topoi (2-limit of etale topoi along coordinate p-power maps)

### Irreducible G-local system

Also: irreducible local system; irreducible flat G-bundle.  
A local system σ (de Rham, Betti or ℓ-adic) with structure group a reductive group H is irreducible if it admits no reduction, compatible with the flat structure, to a proper parabolic subgroup of H. For H=GL_n this is irreducibility of the flat vector bundle; for general H it is not equivalent to irreducibility of every associated flat vector bundle.

Built on: De Rham local system.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [LanglandsParameterStacks §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (narrower).  
Status of the work: planned for LanglandsParameterStacks, after §2.3.  
Needed by 1 paper (not checked):

- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Irreducible local system (de Rham G^∨-local systems on a curve)

### Irrelevant ideal

Also: B(Σ); Irrelevant ideal of a toric variety.  
For a toric variety X_Σ with Cox ring S=k[x_ρ : ρ∈Σ(1)], the irrelevant ideal is the monomial ideal B(Σ)=⟨x^{σ̂} : σ∈Σ⟩ with x^{σ̂}=∏_{ρ∉σ(1)}x_ρ (maximal cones suffice); its zero locus Z(Σ) is removed in the quotient construction X_Σ=(A^{Σ(1)}∖Z(Σ))//G.

Built on: Cox ring; Toric variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for WeightedBlowUps, after §0.5.  
Needed by 1 paper (not checked):

- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Irrelevant ideal (smooth projective toric varieties)

### Isogeny category of an abelian category

Also: Serre quotient by bounded torsion; A_Q; Category modulo bounded torsion.  
For an abelian category A, the objects M killed by some integer n≥1 (n·id_M=0) form a Serre subcategory T, and the isogeny category A_Q is the Serre quotient A/T, with exact quotient functor M↦M_Q. Thus M_Q=0 iff M is killed by one integer, which is stronger than M⊗Q=0 for objects that are not finitely generated. Variants quotient only by objects killed by a power of a fixed prime p.

Built on: Bounded power torsion.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [CrystallineCohomologyPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomologyPartII) (narrower).  
Needed by 1 paper (not checked):

- [Jefferson Baudin, *A Grauert–Riemenschneider vanishing theorem for Witt canonical sheaves*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01441-5): as Serre quotient by bounded torsion (sheaves of WO-modules and étale sheaves modulo objects killed by an integer; R^iπ_*Wω_{Y,Q}=0 and H^i(Y,WI_D)_Q=0)

### Isogeny of formal O-modules

Also: isogeny of formal modules; quasi-isogeny; height of a formal O-module; O_F-height.  
An isogeny of formal O_F-modules is an O_F-linear homomorphism that is finite and locally free as a morphism of formal schemes; its kernel has rank q^a (q the residue cardinality), and a is its height. X has height h if [π]_X is an isogeny of height h. A quasi-isogeny is an element ρ of Hom(X,Y)⊗_{O_F}F with π^mρ an isogeny for some m; its height ht(π^mρ)−mh is independent of m.

Built on: Formal O-module; Formal scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [HilbertModularVarietiesAndShimuraCurves §R18.5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (narrower); [LubinTateFormalModulesAndQuasiCanonicalLifts §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (narrower).  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Isogeny of formal modules (general, with heights and quasi-isogenies)

### Isogeny of modules

Also: Witt vector isogeny.  
For a ring A with distinguished element p, a p-isogeny of A-modules is an A-linear map that becomes an isomorphism after inverting p. For finite projective modules over a p-torsion-free ring this is injective with cokernel killed by a power of p, and the sheaf version is imposed locally.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [CrystallineCohomologyPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomologyPartII) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Peter Scholze, *Projectivity of the Witt vector affine Grassmannian*, Inventiones Mathematicae (2017)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Witt vector isogeny (finite projective W(R)-modules and W(O_X)-module inclusions)

### Isolated characteristic point

For a closed conical C⊂T*X and a morphism f:X→Y between smooth schemes, a point x is C-characteristic if f is not C-transversal at x. It is an isolated C-characteristic point if f is C-transversal on a punctured neighborhood of x; étale localization of X is allowed when forming test maps.

Built on: Cotangent transversality; Conical subset.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for EtaleDualityAndPerverseSheaves, after §1.3.  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Isolated characteristic point (C=SS(F) and test maps to smooth curves)

### Isomonodromic deformation

Also: Isomonodromic flow; Isomonodromic deformation of a logarithmic flat bundle.  
Given a family of pointed curves (C_t,D_t) over a simply connected base T and a logarithmic flat bundle (E_0,∇_0) on one fibre, its isomonodromic deformation is the extension to a logarithmic connection (E,∇) on the total space, integrable on the total space (not only fibrewise) and logarithmic along the marked sections, restricting to (E_0,∇_0); the restrictions (E_t,∇_t) have constant monodromy under the identifications of fundamental groups. Universally one uses the universal pointed curve over Teichmüller space; for Fuchsian systems on P^1 it is governed by the Schlesinger equations.

Built on: Logarithmic connection; Connection on a vector bundle; Teichmüller space; Monodromy representation of a local system.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [MappingClassGroupsAndCanonicalRepresentations §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (narrower).  
Status of the work: defined in MappingClassGroupsAndCanonicalRepresentations §5.3.  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Isomonodromic deformation (over Teichmüller space or a contractible base, with the chosen logarithmic extension)

### Isotropic algebraic group

A connected reductive group over F is F-isotropic if it contains a positive-dimensional F-split torus, and anisotropic if it contains none. For a semisimple group, requiring each F-simple factor to be isotropic is stronger than isotropy of the whole group. When a convention discards the center, isotropy is instead tested on the derived or adjoint group and must be specified.

Built on: Reductive group scheme; Algebraic torus.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [ElementarySubgroupsOfChevalleyGroups §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ElementarySubgroupsOfChevalleyGroups) (narrower).  
Status of the work: defined in ElementarySubgroupsOfChevalleyGroups §0.6.  
Needed by 1 paper (not checked):

- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Isotropic group (every F-simple factor of an adjoint group required isotropic)

### Iwahori–Hecke algebra

Also: Hecke algebra of a Coxeter group.  
For a Coxeter system (W,S), the Iwahori–Hecke algebra is the Z[q^{±1}]-algebra (or Z[v^{±1}]-algebra, v^2=q) with basis T_w (w∈W) such that T_wT_{w'}=T_{ww'} when ℓ(ww')=ℓ(w)+ℓ(w'), and (T_s−q)(T_s+1)=0 for s∈S. It specializes to Z[W] at q=1; other normalizations, e.g. (T_s+q)(T_s−1)=0 or v-normalized generators, rescale and change signs in formulas.

Built on: Coxeter length.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [SpringerResolutionAndCharacteristicCycles §11.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (narrower); [TypeAHeckeAlgebras §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TypeAHeckeAlgebras) (narrower); [SmoothRepresentationsOfLocalGroups §SR.1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Iwahori–Hecke algebra (finite Weyl group over C[q^{±1}], normalization (T_s+q)(T_s−1)=0)

### Jacobian elliptic fibration

Also: Elliptic fibration with section.  
A Jacobian elliptic fibration is an elliptic genus-one fibration together with a chosen section. The section gives the smooth generic fiber its origin and hence its elliptic-curve group structure; the term can also refer to the fibration obtained from the Jacobian of a genus-one generic fiber.

Built on: Genus-one fibration.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NeronModelsAndSemistableAbelianVarietiesPartII §4.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (same); [NeronModelsAndSemistableAbelianVarietiesPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Jacobian fibration (elliptic surface with section, up to allowed base and coordinate changes)

### Jacobian ideal

Also: Milnor algebra; Jacobian algebra.  
For f in a power series ring k[[z_1,…,z_n]], a convergent power series ring C{z_1,…,z_n} or a polynomial ring, the Jacobian ideal J_f is the ideal generated by the partial derivatives ∂f/∂z_1,…,∂f/∂z_n; the quotient by J_f is the Jacobian (Milnor) algebra. The Tjurina ideal additionally contains f.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [AlgebraicTopologyPartII §4.2 Tame fibre bouquet theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopologyPartII) (narrower).  
Status of the work: defined in AlgebraicTopologyPartII §4.2.  
Needed by 1 paper (not checked):

- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Jacobian ideal (formal power series over C)

### Jacobian locus

Also: Torelli locus; Schottky locus; J_g.  
The closed substack (or subvariety) J_g⊂A_g that is the image of the proper Torelli morphism M_g^ct→A_g, i.e. the closure of the locus of Jacobians of smooth curves. Its cycle [J_g] in CH*(A_g)_Q needs a fixed normalization, either the reduced fundamental cycle or Tor_*1.

Built on: Torelli morphism; Chow group; Chow functoriality.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SiegelModularForms §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SiegelModularForms) (narrower).  
Status of the work: planned for StableReductionPartII, after §6.17.  
Needed by 1 paper (not checked):

- [Aitor Iribar López, *Noether-Lefschetz cycles on the moduli space of abelian varieties*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10018): as Jacobian locus (image of M_g^ct, with its rational Chow fundamental cycle)

### Jacobian ring

Also: Jacobi ring; Milnor algebra; Relative Jacobian ring.  
For a regular function (potential) f on a smooth affine variety X over a base S, the relative Jacobian ring is O(X)/J with J generated by v(f) for all vector fields v tangent to the fibres of X→S (in fibre coordinates, ∂f/∂x_j); it is the coordinate ring of the relative critical scheme and retains nilpotents. For a weighted potential with a torus-valued map γ and weight h one adds the terms ⟨h,γ^{−1}v(γ)⟩.

Built on: Sheaf of Kähler differentials.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ComplexComparisonPartII §C5.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower).  
Status of the work: planned for ComplexComparisonPartII, after §C5.8.  
Needed by 1 paper (not checked):

- [Thomas Lam, Nicolas Templier, *The mirror conjecture for minuscule flag varieties*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0007): as Relative Jacobian ring (relative weighted Jacobian ring of the geometric-crystal potential over S[Z(L_P)])

### Jeffrey–Kirwan residue

Also: JK residue; iterated residue.  
Let α_1,…,α_N be nonzero linear forms on a real vector space t, all lying in an open half-space, and Λ a chamber (connected component of the complement of the cones spanned by subsets of the α_j of codimension ≥1). The Jeffrey–Kirwan residue JK^Λ is the linear functional on meromorphic forms P(X)e^{⟨ξ,X⟩}/∏α_j(X)dX characterised on basic fractions by: for a basis {α_j}_{j∈J}, JK^Λ(∏_{j∈J}α_j^{-1}dX)=1/|det(α_J)| if Λ lies in the cone spanned by α_J and 0 otherwise (with fractions not spanning t sent to 0); with exponential factors it is computed by iterated one-variable residues at infinity in a coordinate system adapted to Λ, normalised by the volume (Gram) determinant.

Built on: Residue of a meromorphic differential; Equivariant differential form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ConvexityToric, after §4.2.  
Needed by 1 paper (not checked):

- [Gergely Bérczi, Frances Kirwan, *Moment maps and cohomology of non-reductive quotients*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01218-0): as Jeffrey–Kirwan residue (successive positive residues in coordinates adapted to a chamber, residue at infinity taken when the exponential coefficient is nonnegative, with inverse Gram determinant)

### Jet scheme

Also: Jet space; m-jet scheme; L_m(X).  
For a scheme X of finite type over a field k and m≥0, the m-th jet scheme L_m(X) represents A↦Hom_k(Spec A[t]/(t^{m+1}),X) on k-algebras; it is of finite type over k with L_0(X)=X. For X smooth of dimension n, L_m(X)→X is a Zariski-locally trivial bundle with fibre A^{mn}.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [JetSchemesAndArcSpaces §4.1 The jet scheme](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces).  
Status of the work: defined in JetSchemesAndArcSpaces §4.1.  
Needed by 1 paper (not checked):

- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Jet scheme (complex varieties, all l≥0)

### Joyce epsilon stack function

Also: Hall logarithm; Joyce ε-invariant.  
For a stability condition τ (e.g. Gieseker stability) and a class α, let δ_ss(α) be the characteristic stack function of the τ-semistable objects of class α. Then ε(α)=Σ_{m≥1}Σ_{α_1+⋯+α_m=α, τ(α_i)=τ(α)}((−1)^{m−1}/m)δ_ss(α_1)*⋯*δ_ss(α_m) in the Hall algebra, which is the α-part of log(1+Σ_βδ_ss(β)) over classes β of the same reduced Hilbert polynomial. Joyce's no-pole theorem shows that it is supported on virtual indecomposables.

Built on: Motivic Hall algebra; Reduced Hilbert polynomial; Gieseker stability.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [S. Feyzbakhsh, R. P. Thomas, *Rank r DT theory from rank 0*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0050): as Hall logarithm (Gieseker stability on a Calabi–Yau threefold, fixed reduced Hilbert polynomial)

### Joyce vertex algebra

Also: Joyce’s vertex algebra; vertex algebra on the homology of a moduli stack; pair vertex algebra.  
For a C-linear abelian or dg category A (e.g. Perf(X) or coherent sheaves on a smooth projective X) with moduli stack of objects M=⊔_αM_α, direct-sum map Σ, BG_m-action ρ, Ext-complex Ext=Rπ_*(G^∨⊗G) and Euler form χ, Joyce’s vertex algebra is V_•=⊕_αH_{•−2χ(α,α)}(M_α) (homology of the topological realization) with vacuum the class of the zero object, T(u)=ρ_*(t⊠u) for t∈H_2(BG_m) dual to c_1, and Y(u,z)v=ε_{α,β}z^{χ_sym(α,β)}Σ_*[(e^{zT}⊠id)(c_{z^{−1}}(Θ)∩(u⊠v))], Θ=Ext^∨⊕σ^*Ext, with a sign system ε. Joyce proved the vertex algebra axioms; variants exist for pairs and framed objects.

Built on: Vertex algebra; Moduli stack of perfect complexes; Topological realization of an algebraic stack; Euler pairing; Chern class.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Arkadij Bojko, Woonam Lim, Miguel Moreira, *Virasoro constraints for moduli of sheaves and vertex algebras*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01245-5): as Joyce's vertex algebra (V_•=⊕_αĤ_•(M_α) for perfect complexes on a smooth projective variety, and the pair version V^pa on P_X with Ext^pa, containing V_• via F↦(0,F))

### Jumping number

Also: Jumping coefficient; Multiplier-ideal jumping number.  
For X smooth and D effective (or an ideal), a positive real λ is a jumping number if J(X,λD)≠J(X,(λ−ε)D) for every ε>0; multiplier ideals decrease in λ and are right-continuous. The smallest jumping number is the log canonical threshold, and the local version at a point uses stalks.

Built on: Multiplier ideal.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MultiplierIdealsOfPairsAndPointSeparation, after §9.10b.  
Needed by 1 paper (not checked):

- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Jumping number (rational λ for an effective integral divisor)

### Junior element

Also: Junior conjugacy class; Age-one element.  
For a finite group G⊂SL(V) (or GL(V)), an element g∈G is junior if its age equals 1; the property is invariant under conjugation, so one speaks of junior conjugacy classes. For G⊂SL₃(C) these correspond to the crepant exceptional divisors (Ito–Reid).

Built on: Age of a finite-order automorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for McKaySkewGroup, after §7.6.  
Needed by 1 paper (not checked):

- [Ryo Yamagishi, *Moduli of G-constellations and crepant resolutions II: The Craw–Ishii conjecture*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0028): as Junior element (finite G⊂SL₃(C), age on the dual representation)

### K-stability

Also: K-semistability; K-polystability; K-stable.  
A polarized variety, log Fano pair or log Fano cone is K-semistable if the (Donaldson– or log) Futaki invariant of every (equivariant special, equivalently normal) test configuration is nonnegative, K-polystable if moreover it vanishes only for product test configurations, and K-stable if it is positive for all non-product ones (uniform and reduced variants exist). For log Fano pairs and cones these conditions have valuative characterizations, and K-polystability is equivalent to the existence of Kähler–Einstein, resp. Ricci-flat Kähler cone, metrics (theorems).

Built on: Futaki invariant; Test configuration; Log Fano cone singularity.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as K-semistability (K-semistability of log Fano cones tested on equivariant special test configurations); K-polystability (K-polystability of log Fano cones (vanishing only for product configurations))

### K-theoretic polarization

Also: polarization T^{1/2}X; half of the tangent bundle; Okounkov polarization.  
For a torus T acting on a holomorphic symplectic variety X whose symplectic form has weight ħ, a polarization is a class T^{1/2}X∈K_T(X) with TX=T^{1/2}X+ħ^{±1}(T^{1/2}X)^∨ in K_T(X), the sign of the exponent depending on the weight convention. On the subtorus A preserving the form this reads TX=T^{1/2}X+(T^{1/2}X)^∨ in K_A(X).

Built on: Equivariant K-theory.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: brane diagrams, bow varieties and attractive line bundles for elliptic stable envelopes.  
Needed by 1 paper (not checked):

- [Tommaso Maria Botta, Richárd Rimányi, *Bow varieties: Stable envelopes and their 3d mirror symmetry*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0002): as Polarization (bow varieties, TX=α+β+ħ(α+β)^∨)

### Kato–Nakayama space

Also: X^log; Real blowup of a log space.  
For an fs log complex analytic space (X,M), e.g. the divisorial log structure M=O_X∩j_*O^×_{X∖D} of a normal crossing divisor D, X^log is the set of pairs (x,h) with x∈X and h:M_x^gp→S^1 a homomorphism with h(u)=u(x)/|u(x)| for u∈O^×_{X,x}, with the topology making τ:X^log→X continuous and proper; for an SNC divisor it is locally the real oriented blowup along the divisor components.

Built on: Divisorial log structure; Fine saturated log structure; Simple normal crossing divisor.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ComplexComparisonPartII §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII).  
Status of the work: planned for ComplexComparisonPartII, after §C5.5.  
Needed by 1 paper (not checked):

- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Kato–Nakayama space (analytic SNC pair)

### Kazhdan–Lusztig R-polynomial

Also: R-polynomial.  
For a Coxeter system, the R-polynomials R_{v,w}∈Z[q] are given by R_{v,w}=0 unless v≤w, R_{w,w}=1, and, for a simple reflection s with sw<w, R_{v,w}=R_{sv,sw} if sv<v and R_{v,w}=(q−1)R_{v,sw}+qR_{sv,sw} if sv>v; equivalently by expanding T_{w^{-1}}^{-1} in the standard basis of the Hecke algebra. For a split reductive group over F_q, R_{v,w}(q) is the number of F_q-points of the open Richardson variety R°_{v,w}.

Built on: Coxeter length; Iwahori–Hecke algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [KazhdanLusztigCombinatorics §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KazhdanLusztigCombinatorics) (same).  
Status of the work: defined in KazhdanLusztigCombinatorics §1.2.  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Kazhdan–Lusztig R-polynomial (finite Weyl groups)

### Kirwan map

Also: Kirwan surjection; κ.  
For a Hamiltonian action of a compact Lie group K on a symplectic manifold X (e.g. the maximal compact of a reductive G acting linearly on a smooth projective variety) with moment map μ such that K acts locally freely on μ^{-1}(0), the Kirwan map is κ:H^*_K(X;Q)→H^*_K(μ^{-1}(0);Q)≅H^*(μ^{-1}(0)/K;Q)=H^*(X//G;Q), restriction followed by the identification of equivariant cohomology of a locally free action with cohomology of the orbifold quotient. Kirwan proved it surjective; non-reductive versions use H=U⋊R and its maximal compact subgroup.

Built on: Equivariant cohomology; Symplectic reduction; Orbifold; GIT quotient with respect to a character.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HamiltonianReduction, after §R3.0e.  
Needed by 1 paper (not checked):

- [Gergely Bérczi, Frances Kirwan, *Moment maps and cohomology of non-reductive quotients*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01218-0): as Kirwan map (non-reductive H=U⋊R: κ_H:H_R^*(X;Q)=H_{T^H}^*(X;Q)^W→H^*(X//H;Q), and the torus version for T^H)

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

### Knudsen–Mumford coefficient

Also: Mumford–Knudsen coefficient; Knudsen–Mumford expansion; Knudsen–Mumford line bundle.  
For a proper flat finitely presented morphism π:Y→T of relative dimension n and a line bundle L on Y, the determinant line bundles λ_r=det Rπ_*(L^{⊗r}) satisfy λ_r≅⊗_{i=0}^{n+1}M_i^{⊗binom(r,i)} for line bundles M_i on T that are unique up to canonical isomorphism and compatible with base change (Knudsen–Mumford). Writing Pic additively, b_i=[M_i] are the Knudsen–Mumford coefficients, so λ_r=Σ_i binom(r,i)b_i and b_i=Σ_{j=0}^{i}(−1)^{i−j}binom(i,j)λ_j.

Built on: Determinant of a perfect complex; Derived direct image; Invertible sheaf.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for JacobianChallengePartII, after §1.3a.  
Needed by 1 paper (not checked):

- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Mumford–Knudsen coefficient (universal family over the branchvariety stack with L pulled back from O_X(1); classes b_0,…,b_{n+1} in Pic)

### Kodaira fiber type

For a relatively minimal genus-one fibration, the Kodaira type records the geometric fiber after removing its overall multiplicity: I₀ is smooth, I₁ nodal rational, I_n for n≥2 a cycle of rational curves, II cuspidal rational, III two rational curves tangent with intersection number two, and IV three concurrent rational curves. The types I_n*, IV*, III*, II* have affine D_{n+4}, E₆, E₇, E₈ configurations, respectively, with multiplicities the primitive positive null vector of the intersection matrix.

Built on: Genus-one fibration; Relatively minimal surface fibration; Weighted dual graph.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NeronModelsAndSemistableAbelianVarietiesPartII §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (same); [NeronModelsAndSemistableAbelianVarietiesPartII §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (same).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Kodaira fiber type (geometric types in characteristic two)

### Kostant section

Also: Kostant slice; Kostant section of the Chevalley morphism.  
Let G be a reductive group over a field of characteristic zero (or of good characteristic), g its Lie algebra and χ:g→c=g//G the Chevalley morphism. For an sl₂-triple (e,h,f) with e regular nilpotent, χ restricts to an isomorphism from the affine slice e+g^f (g^f the centralizer of f, containing the centre) onto c; its inverse kos:c→e+g^f⊂g^reg is the Kostant section. It is a section of χ with values in the regular locus, equivariant for suitable G_m-actions, and different triples give G-conjugate sections; for a torus it is the identity.

Built on: Chevalley morphism; Regular nilpotent element; Reductive group; Lie algebra of an algebraic group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (same); [FormalConnectionsOpers §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers) (narrower).  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Kostant section (connected reductive groups over a characteristic-zero p-adic field)

### Koszul algebra

Also: Koszul ring; Koszul graded algebra.  
A positively graded algebra R=⊕_{i≥0}R_i over a field k with R_0=k (finitely generated in degree one) is Koszul if the residue field k=R/R_+ has a linear minimal graded free resolution: the i-th term is generated in degree i, i.e. Tor_i^R(k,k)_j=0 for j≠i. Koszul algebras are quadratic.

Built on: Minimal graded free resolution.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DGAInfinity §11.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (wider); [ZigzagPreprojective §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZigzagPreprojective) (narrower).  
Needed by 1 paper (not checked):

- [Purnaprajna Bangere, Justin Lacini, *Syzygies of adjoint linear series on projective varieties*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0035): as Koszul algebra (commutative graded C-algebras, e.g. section rings R(X,L))

### Koszul module

Also: W(V,K).  
For a finite-dimensional vector space V over a field, S=Sym(V) and a subspace K⊆Λ^2V, the Koszul module W(V,K) is the graded S-module given by the middle homology of K⊗S→V⊗S(1)→S(2), where the first map is the restriction of the Koszul differential (v∧w)⊗f↦v⊗wf−w⊗vf and the second is multiplication; it is graded so as to be generated in degree 0, with W_q its degree-q part.

Built on: Symmetric power.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DerivedModuleAlgebra, after §0.K.1.  
Needed by 1 paper (not checked):

- [Claudiu Raicu, Keller VandeBogert, *Stable sheaf cohomology on flag varieties*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1071): as Koszul module (general)

### KP tau function

Also: Kadomtsev–Petviashvili tau function; Tau function of the KP hierarchy.  
A KP tau function is a formal (or analytic) function τ(t_1,t_2,…) that is the boson–fermion image of a decomposable charge-zero semi-infinite wedge, i.e. of a point of the Sato Grassmannian; equivalently it satisfies the Hirota bilinear identity Res_z e^{ξ(t−t′,z)}τ(t−[z^{−1}])τ(t′+[z^{−1}])dz=0 with ξ(t,z)=Σt_kz^k and [z^{−1}]=(z^{−1},z^{−2}/2,…). Then u=2∂_{t_1}^2log τ solves the KP equation, and the normalization τ(0)=1 corresponds to the big cell.

Built on: Boson–fermion correspondence; Sato Grassmannian.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integrable hierarchies and cohomological field theories: the KP hierarchy and the Sato Grassmannian, Frobenius manifolds, Givental–Teleman actions and topological recursion.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as KP tau function (formal big-cell convention, τ(0)=1, ℏ-scaled times)

### Kuhn dual of a polynomial functor

Also: Duality of polynomial functors; P^#; Contravariant duality.  
For a strict polynomial functor P over a field, its dual is P^#(V)=P(V^∨)^∨. The functor P↦P^# is an exact contravariant involution (anti-equivalence) of P_d; it exchanges Sym^d and the divided powers Γ^d and fixes Λ^d.

Built on: Polynomial functor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ReductiveGroups §10B](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower).  
Status of the work: planned for ModularSchurWeyl, after Layer 2.  
Needed by 1 paper (not checked):

- [Claudiu Raicu, Keller VandeBogert, *Stable sheaf cohomology on flag varieties*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1071): as Duality of polynomial functors (general)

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

### Kummer tower of a toric chart

Also: Kummer tower; Toric perfectoid cover; Perfectoid toric tower.  
For a toric chart f:Y→T^d×S of a smoothoid space (T^d=Spa K⟨T₁^{±1},…,T_d^{±1}⟩ the affinoid torus, S perfectoid or a point), the Kummer tower Y_∞→Y is the pullback of T^d_∞=Spa K⟨T_i^{±1/p^∞}⟩, obtained by adjoining compatible p-power roots of the coordinates; it is a pro-étale perfectoid Galois cover with group Δ=Z_p(1)^d. The associated Hodge–Tate map identifies Hom_cts(Δ,O(Y)) with H⁰(Y,Ω̃_Y), and Ω̃⁺_{Y,f} is the O⁺-lattice generated by the image of Hom_cts(Δ,O⁺(Y)).

Built on: Perfectoid Tate algebra; Pro-étale morphism of perfectoid spaces; Hodge–Tate differential sheaf; Smooth morphism of rigid-analytic spaces; Tate twist.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AInfCohomology §AI.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower); [PadicHodgeTheory §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheory) (narrower).  
Status of the work: planned for PerfectoidTowers, after §P9.11.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Kummer tower (smoothoid Y with toric chart over a perfectoid base T)

### Kuranishi structure

Also: Kuranishi chart; Kuranishi neighbourhood; good coordinate system.  
A Kuranishi structure of virtual dimension d on a compact metrizable space M assigns to each point p a chart (V_p,E_p,Γ_p,s_p,ψ_p): a finite group Γ_p acting on a smooth manifold V_p and a finite-rank vector bundle E_p→V_p, an equivariant section s_p, and a homeomorphism ψ_p from s_p^{-1}(0)/Γ_p onto a neighbourhood of p, with dim V_p−rank E_p=d; charts are related by coordinate changes (equivariant bundle embeddings compatible with sections, identifying normal and obstruction directions) satisfying cocycle conditions. An orientation is a compatible orientation of det(TV_p)⊗det(E_p)^*, and transverse multisections then produce a rational virtual fundamental class.

Built on: Vector bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FukayaTheory §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower); [FukayaTheory §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower).  
Status of the work: planned for ImplicitAtlases, after §1.1.  
Needed by 1 paper (not checked):

- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Kuranishi structure (Kuranishi structures on stable-map moduli of compact Kähler targets, with transverse multisections)

### Kuznetsov component

Also: Residual category; Nontrivial component; Ku(X).  
For a projective variety X with an exceptional collection (E_1,…,E_n) in D^b(X), the Kuznetsov (residual) component is the right orthogonal Ku(X)={F : Hom(E_i,F[m])=0 for all i,m}, an admissible subcategory with D^b(X)=⟨Ku(X),E_1,…,E_n⟩. For a prime Fano threefold one uses (O_X,U^∨) with U a Mukai bundle, for a del Pezzo threefold (O_Y,O_Y(H)); it depends on the chosen collection.

Built on: Bounded derived category of coherent sheaves; Semiorthogonal decomposition; Exceptional collection; Admissible subcategory; Mukai bundle; Prime Fano threefold; Del Pezzo threefold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap TriangulatedGenerationAndDecompositionsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Kuznetsov component (A_X=⟨O_X,U_X^∨⟩^⊥ for Fano–Mukai pairs and B_Y=⟨O_Y,O_Y(H)⟩^⊥ for del Pezzo threefolds, including the nodal degree-one case)

### L-equivalence

Also: Lefschetz equivalence.  
Two varieties X,Y over k (usually smooth projective and connected) are L-equivalent if L^d([X]−[Y])=0 in K_0(Var/k) for some integer d≥0, where L=[A^1_k] is the Lefschetz class.

Built on: Grothendieck ring of varieties; Lefschetz motive.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §4.20.  
Needed by 1 paper (not checked):

- [Hsueh-Yung Lin, Evgeny Shinder, *Motivic invariants of birational maps*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.6): as L-equivalence (smooth projective connected varieties)

### Lagrangian fibration

Also: Lagrangian fibration of a hyper-Kähler manifold.  
For a holomorphic symplectic (typically irreducible holomorphic symplectic) manifold (X,σ) of dimension 2n, a Lagrangian fibration is a proper surjective holomorphic map f:X→B with connected fibres onto a normal complex space of dimension n (often P^n) whose smooth fibres are Lagrangian, i.e. σ restricts to zero on them. Smooth fibres are then complex tori; by Matsushita's theorem any fibration of a projective irreducible holomorphic symplectic manifold onto a normal base of intermediate dimension is Lagrangian and equidimensional.

Built on: Irreducible holomorphic symplectic manifold; Holomorphic symplectic form.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IntegrableSystems §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/IntegrableSystems) (narrower).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Olivier Debarre, Daniel Huybrechts, Emanuele Macrì, Claire Voisin, *Computing Riemann–Roch polynomials and classifying hyper-Kähler fourfolds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1016): as Lagrangian fibration (base P^n with equidimensional fibres; n=2 in Theorem 1.8)
