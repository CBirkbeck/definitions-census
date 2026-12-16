# Geometry & topology: definitions 801 to 900 of 1633

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Essential connectivity

Also: Essentially n-connected filtration; Essential (n−1)-connectivity.  
A decreasing filtration (X_d)_{d∈R} of a space (e.g. superlevel sets {h≥d} of a height function) is essentially n-connected if there is a≥0 such that for every d the inclusion X_d→X_{d−a} induces the trivial map on π_i for 1≤i≤n and has image in a single path component on π₀.

Built on: Character height function.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FinitenessAndDualityOfGroups, after §5.2.  
Needed by 1 paper (not checked):

- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Essential connectivity (superlevel sets of a character height function on a universal cover)

### Essential skeleton

Also: Kontsevich–Soibelman skeleton; Sk(X).  
For a smooth projective variety X_K over K=C((t)) with trivial canonical bundle and volume form Ω, the essential skeleton Sk(X) is the locus in X_K^an where the weight function wt_Ω attains its minimum (Kontsevich–Soibelman, Mustaţă–Nicaise). It is independent of Ω, and in general it is the union of the skeleta of nonzero pluricanonical forms. For a dlt model it is the subcomplex of the dual complex spanned by the components of minimal weight a_i/b_i (Nicaise–Xu).

Built on: Log discrepancy; Dual complex; Berkovich analytification; Divisorially log terminal pair.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Essential skeleton (Calabi–Yau degenerations, normalised minimum weight 0; Sk(X) a single m-simplex)

### Eta invariant

Also: Atiyah–Patodi–Singer eta invariant; Spectral asymmetry.  
For a self-adjoint elliptic operator A (on a closed manifold, or with self-adjoint elliptic boundary conditions) with discrete real spectrum, η_A(s)=Σ_{λ≠0}sign(λ)|λ|^{−s}, counted with multiplicity, converges for Re s large and extends meromorphically to C, regular at s=0; the eta invariant is η(A)=η_A(0). The reduced invariant (η(A)+dim ker A)/2 is also common.

Built on: Elliptic differential operator.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: global analysis on noncompact and singular manifolds: L² cohomology and L²-invariants, manifolds with fibred corners, and Atiyah–Patodi–Singer index theory.  
Needed by 1 paper (not checked):

- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Eta invariant (Dirac and odd signature operators and their APS realizations)

### Euclidean Coxeter complex

Also: Euclidean Coxeter model; Affine Coxeter model; Model apartment.  
A Euclidean Coxeter complex is a pair (E,W_aff) of a finite-dimensional Euclidean space E and a group W_aff=T⋊W of affine isometries whose rotational part W is a finite reflection group and whose translation part T is a W-invariant group of translations (a lattice in the discrete case, possibly all of E). The linear reflection hyperplanes of W define the model Weyl chambers, and the affine reflection hyperplanes of W_aff are the walls.

Built on: Finite reflection group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ReductiveGroupsPartII §The affine Weyl group.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Stephan Stadler, *CAT(0) spaces of higher rank II*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01230-4): as Euclidean Coxeter model (translation group possibly all of E)

### Euler class

Also: Euler class of an oriented bundle; e(E).  
For an oriented rank-d real vector bundle or topological R^d-bundle E→B, the Euler class e(E)∈H^d(B;Z) is the pullback of the Thom class along the zero section B→(E,E∖B); for unoriented bundles it lives in cohomology twisted by the orientation local system (its square has untwisted coefficients). It is natural, multiplicative under Whitney sum, changes sign with the orientation, and for a complex vector bundle of rank r with its complex orientation equals the top Chern class c_r.

Built on: Thom class; Orientation of a Euclidean bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeneralizedCohomology §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Status of the work: planned for CharacteristicClasses, after §2.2.  
Needed by 1 paper (not checked):

- [Alexander Kupers, Oscar Randal-Williams, *On diffeomorphisms of even-dimensional discs*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1040): as Euler class (topological Euclidean bundles; integral e on BSTOP(2n), e² on BTOP(2n), represented by a map to K(Z,2n))

### Evaluation of a group cohomology class on a manifold

Also: Integration of group cohomology; ∫_M ρ^*α; Dijkgraaf–Witten pairing.  
For a closed oriented n-manifold M, a homomorphism ρ:π₁(M)→G and α∈H^n(G;A) with trivial coefficients A, set ∫_Mρ^*α=⟨f^*α,[M]⟩∈A, where f:M→BG classifies ρ (unique up to homotopy) and H^n(G;A)=H^n(BG;A). For n=3 and A=Q/Z or R/Z this is the classical Dijkgraaf–Witten invariant of the flat G-bundle.

Built on: Universal bundle; Classifying map of a bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ClassifyingSpaces, after §2.2.  
Needed by 1 paper (not checked):

- [Will Sawin, Melanie Matchett Wood, *Finite quotients of 3-manifold groups*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01262-4): as Integration of group cohomology (closed oriented 3-manifolds; coefficients after contracting cup products or via a lift to ASp)

### Even sl₂-triple

Also: Even sl2-triple; Even nilpotent orbit.  
An sl₂-triple in a real or complex Lie algebra g is a triple (h,e,f) with [h,e]=2e, [h,f]=−2f, [e,f]=h, i.e. the image of the standard basis under a Lie algebra homomorphism sl₂→g; ad(h) is then diagonalizable with integer eigenvalues. The triple is even if every eigenvalue of ad(h) on g is even, equivalently every irreducible summand of g under the induced sl₂-action is odd-dimensional.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LieHighestWeightPartII, after §1.1.  
Needed by 1 paper (not checked):

- [Jeremy Kahn, François Labourie, Shahar Mozes, *Surface groups in uniform lattices of some semi-simple groups*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a2): as Even sl₂-triple (real semisimple Lie algebra; neutral element written a)

### Exact Lagrangian filling

Also: Lagrangian filling; Exact filling of a Legendrian link.  
Let Λ be a Legendrian link in the contact boundary (Y,α) of an exact symplectic filling, e.g. (R³,ξ_st) or S³ at the boundary of (R⁴,ω_st). An exact Lagrangian filling of Λ is an embedded exact Lagrangian surface L in the completion that agrees with the cylinder [s₀,∞)×Λ in the positive end and has no negative end. A primitive of the Liouville form restricted to L must be constant on the cylindrical end. Equivalently, one may take a compact exact Lagrangian in the filling with Legendrian boundary Λ. Fillings are compared up to compactly supported Hamiltonian isotopy.

Built on: Legendrian link; Symplectic filling; Hamiltonian isotopy.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §5.3.  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Lagrangian filling (oriented embedded exact Lagrangian surfaces filling Legendrian links in (R³,ξ_st))

### Exact triangle

Also: Distinguished triangle; Cone triangle; Exact triangle in an A∞ category.  
In a triangulated category the exact (distinguished) triangles are those in the class given by the triangulated structure. For an A∞ or dg category C, a triangle X→Y→Z→X[1] in H⁰Tw C is exact if it is isomorphic to X→Y→Cone(a)→X[1] for a closed degree-zero morphism a:X→Y, where Cone(a) is the two-term twisted complex X[1]⊕Y with off-diagonal entry a.

Built on: Pretriangulated hull; A∞ category.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for DGAInfinity, after §5.5.  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Exact triangle (cone triangles in H⁰Tw C)

### Exceptional slope

Also: Exceptional Dehn filling; Exceptional surgery; Non-hyperbolic filling.  
For an orientable hyperbolic 3-manifold M with a torus cusp, a slope s on that cusp is exceptional if the Dehn filling M(s) admits no complete finite-volume hyperbolic metric. By Thurston's hyperbolic Dehn surgery theorem (a theorem) each cusp has finitely many exceptional slopes.

Built on: Dehn surgery; Cusp of a hyperbolic manifold.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology).  
Status of the work: planned for GeometricTopologyPartII, after §4.4.  
Needed by 1 paper (not checked):

- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Exceptional Dehn filling (closed fillings of one-cusped manifolds)

### Excess length of an arc

Also: Excess length.  
For a rectifiable arc γ from x to y in a metric space, its excess length is length(γ)-d(x,y). The normalized excess divides this by length(γ) when that length is positive.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricMeasureTheory, after §1.1.  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Excess length (Euclidean chord distance; sums over subarcs of a chord-arc curve)

### Exotic smooth structure

Also: Exotic R⁴; Exotic Euclidean space; Exotic manifold.  
A smooth manifold M′ is an exotic copy of a smooth manifold M if M′ is homeomorphic but not diffeomorphic to M. An exotic R⁴ is a smooth 4-manifold homeomorphic but not diffeomorphic to standard Euclidean R⁴.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [FourManifolds §8.3 Exotic four-space](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower); [FourManifolds §8.4 Exotic four-spheres and the smooth Poincaré conjecture](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower).  
Status of the work: defined in FourManifolds §8.3.  
Needed by 1 paper (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Exotic Euclidean space (exotic R⁴, with compactly supported mapping classes)

### Exotic sphere

Also: Homotopy sphere; Fake sphere.  
An exotic n-sphere is a smooth manifold homeomorphic but not diffeomorphic to the standard S^n. For n≥5, oriented diffeomorphism classes of homotopy n-spheres form the Kervaire–Milnor group Θ_n under connected sum, all homeomorphic to S^n, and the exotic ones are the nontrivial classes.

Built on: Connected sum.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings). Places: [HomotopySpheres §2.1 Finite codes and homotopy spheres](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres) (same); [HomotopySpheres §2.4 The quotient group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres) (same).  
Status of the work: defined in HomotopySpheres §2.1.  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Exotic sphere (nontrivial smooth structures on S^n, n≥7)

### Exponential period

Also: Period of an exponential motive; Exponential motive.  
An exponential period is a complex number ∫_γ e^{−f}ω where X is a smooth variety over Q (or Q̄), f a regular function, ω an algebraic top-degree form (possibly with logarithmic poles along a normal crossings boundary), and γ a possibly non-compact real semi-algebraic chain of dimension dim X on which f is proper with Re f→+∞, ensuring convergence. When the data vary over a base variety the resulting functions are periods of variations of exponential motives.

Built on: Logarithmic differential form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MixedHodgeModulesAndIrregularHodgeTheory, after §8.2.  
Needed by 1 paper (not checked):

- [Alexander B. Goncharov, Zhe Sun, *Exponential volumes of moduli spaces of hyperbolic surfaces*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01434-4): as Exponential period (varieties over Q with families over a parameter variety)

### Extinction time

Also: Extinction; Vanishing time.  
For a mean curvature flow, level set flow or Brakke flow (μ_t) starting from a compact set, the extinction time is T=inf{t: the time-s slice is empty (μ_s=0) for every s≥t}. The flow becomes extinct at T if T<∞.

Built on: Brakke flow; Mean curvature flow; Level set flow.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RiemannianGeometry §R4.9.6a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry).  
Status of the work: planned for a new roadmap: mean curvature flow: smooth, Brakke and level set flows, self-similar solutions and singularities.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Extinction time (flows of compact initial hypersurfaces (Brakke and level set flows))

### Extremal length

Also: Extremal length of a curve family.  
For a family Γ of curves on a Riemann surface, the extremal length is sup_ρ L_ρ(Γ)²/A(ρ) over Borel conformal metrics ρ, where L_ρ is the infimum of ρ-lengths of curves of Γ and A(ρ) the ρ-area. For the free homotopy class of an essential simple closed curve γ it equals inf over embedded annuli C with core homotopic to γ of 1/mod C (with 1/∞=0).

Built on: Modulus of an annulus; Conformal annulus.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §7.5.  
Needed by 1 paper (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Extremal length (essential simple closed curves, via the annulus formula)

### Extreme point

Also: Extremal point; Exposed point.  
A point x of a convex set K is extreme if it does not lie in the open segment between two distinct points of K, equivalently {x} is a face of K; it is exposed if {x}=K∩H for some supporting hyperplane H. Compact convex sets in R^n are convex hulls of their extreme points (Minkowski).

Built on: Face of a convex set; Supporting hyperplane.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConvexAnalysisAndDuality §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConvexAnalysisAndDuality).  
Status of the work: planned for ConvexAnalysisAndDuality, after §1.2.  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Extreme point (boundary points of properly convex domains whose support-intersection face is a singleton)

### F-metric in geometric min-max theory

Also: F-metric; Flat-plus-varifold metric.  
On finite varifolds over a compact Riemannian manifold, the bounded-Lipschitz distance is sup{|∫f dV-∫f dW|:||f||∞≤1, Lip(f)≤1}, for a chosen Grassmann-bundle metric. The F-distance on rectifiable currents is their flat distance plus this distance between associated varifolds; on finite-perimeter sets it is the volume of the symmetric difference plus this distance between their boundary varifolds.

Built on: Flat norm; Set of finite perimeter; Varifold.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MathematicalStatisticsHigherOrderAndResampling §1.2 The bounded Lipschitz distance](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalStatisticsHigherOrderAndResampling) (narrower).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as F-metric (compact ambient manifold, integral mod-two cycles and sets)

### Face of a convex set

Also: Exposed face; Closed face; Open face.  
A face of a closed convex set K is a convex subset F⊂K such that any closed segment in K whose relative interior meets F lies in F; an exposed face is the intersection of K with a supporting hyperplane. The dimension of a face is that of its affine (projective) span and its open face is its relative interior; the face of a boundary point is the smallest face containing it.

Built on: Supporting hyperplane; Relative boundary of a convex set.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RandomTessellations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomTessellations) (narrower).  
Status of the work: planned for ConvexAnalysisAndDuality, after §1.1.  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Face (paper's closed face of ξ: closure(K) intersected with all supporting hyperplanes at ξ (the smallest exposed face containing ξ); open face its relative interior)

### Facet

A facet of a convex polyhedron is a face of codimension one in its affine hull. It is the intersection with a supporting hyperplane that gives a maximal proper face.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for ConvexAnalysisAndDuality, after §1.3.  
Needed by 1 paper (not checked):

- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Facet (full-dimensional cells in R^n with at most q-1 facets)

### Fellow traveller property

Also: Synchronous fellow travelling; Two-sided fellow traveller property.  
Let G be generated by a finite symmetric set S, d_S the word metric, and L a language of words over S; for a word v let v(i) be the element represented by its prefix of length i (the whole word for i beyond its length). L has the right fellow traveller property if there is C with d_S(v(i),v'(i))≤C for all i whenever v,v'∈L represent g and gs (s∈S); it has the left fellow traveller property if there is C' with d_S(s·v(i),v'(i))≤C' for all i whenever v,v'∈L represent g and sg.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Damian Osajda, Piotr Przytycki, *Coxeter groups are biautomatic*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01365-6): as Fellow traveller property (left and right versions over a finite symmetric generating set)

### Fermi coordinate

Also: Normal coordinate about a hypersurface.  
Fermi coordinates near an embedded submanifold are obtained by applying the ambient exponential map to its normal bundle on a domain where this map is injective. For a cooriented hypersurface they take the form (y,z)↦exp_y(zν_y), with z signed distance and metric g_z+dz².

Built on: Normal bundle; Signed distance function.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [RiemannianManifoldsWithConvexBoundary §4.3 The normal exponential and signed distance of a hypersurface](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (narrower).  
Status of the work: defined in RiemannianManifoldsWithConvexBoundary §4.3.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Christos Mantoulidis, *Minimal surfaces and the Allen–Cahn equation on 3-manifolds: index, multiplicity, and curvature estimates*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.4): as Fermi coordinate (normal tubes of hypersurfaces in Allen–Cahn sheet estimates)

### Figure-eight knot complement

Also: Figure-eight knot exterior; m004.  
The figure-eight knot complement is S³ minus the figure-eight knot 4₁ (the alternating four-crossing knot, the closure of the 3-braid (σ₁σ₂⁻¹)²); its compact exterior is the complement of an open tubular neighbourhood. It is a one-cusped hyperbolic 3-manifold made of two regular ideal tetrahedra, census manifold m004.

Built on: Census manifold; Ideal triangulation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [GeometricTopology §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (wider).  
Needed by 1 paper (not checked):

- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Figure-eight knot complement (knot exterior used for Dehn fillings, census m004)

### Filling pair of measured foliations

Also: Filling pair; Binding pair.  
Two measured foliations (or laminations, or multicurves) η,λ fill a surface if every nonzero measured foliation γ has i(γ,η)+i(γ,λ)>0; for curves this means every essential curve meets η∪λ. Filling pairs are exactly the pairs of horizontal and vertical foliations of nonzero holomorphic quadratic differentials, uniquely (Gardiner–Masur).

Built on: Measured foliation; Geometric intersection number; Holomorphic quadratic differential.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TeichmullerGeometry §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Filling pair (measured foliations from quadratic differentials)

### Filtration of smooth valuations

Also: Alesker filtration; W_i(M).  
The smooth valuations on an n-manifold carry a decreasing filtration V^∞(M)=W₀⊃W₁⊃⋯⊃W_n, compatible with the degree decomposition of translation-invariant valuations on tangent spaces. W₁ consists of the smooth valuations vanishing on points, φ({x})=0 for all x∈M, and W_i/W_{i+1} is identified with smooth sections of the bundle with fibre Val_i^∞(T_xM).

Built on: Smooth valuation on a manifold; Homogeneous valuation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integral geometry and geometric tomography: star bodies and intersection bodies, Brascamp–Lieb data, smooth valuations and Crofton measures, and simple manifolds for geodesic X-ray transforms.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Valuation filtration (only the first piece W₁)

### Fine graph

Also: Fine simplicial graph.  
A graph is fine if for every edge e and every n∈N only finitely many simple circuits (embedded cycles) of length n contain e. Bowditch characterised relative hyperbolicity by actions on connected fine hyperbolic graphs with finite edge stabilizers and finitely many edge orbits.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Camille Horbez, *The Tits alternative for the automorphism group of a free product*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01329-w): as Fine graph (simplicial graphs)

### Finger move

A finger move is a regular homotopy of an immersed surface in a 4-manifold supported near an embedded guiding arc between two of its points: a small disk of one sheet is pushed along the arc and through the other sheet. It creates a cancelling pair of transverse double points of opposite signs whose group element is determined by the arc.

Built on: Regular homotopy; Signed group element of a double point; Generic immersion.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourManifolds §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds); [CerfTheory §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CerfTheory).  
Status of the work: planned for FourManifolds, after §3.2.  
Needed by 1 paper (not checked):

- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Finger move (arc representing a prescribed g∈π₁M)

### Finite reflection group

Also: Finite real reflection group; Finite Coxeter group in its reflection representation.  
A finite reflection group is a finite subgroup W of the orthogonal group O(E) of a finite-dimensional Euclidean space E generated by orthogonal reflections in linear hyperplanes. Every such group is a finite Coxeter group in its geometric representation; no crystallographic condition is imposed.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReflectionInvariantTheory §Real reflection groups](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReflectionInvariantTheory) (same); [MathematicalBilliards §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Needed by 1 paper (not checked):

- [Stephan Stadler, *CAT(0) spaces of higher rank II*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01230-4): as Finite reflection group (rotational part of a Euclidean Coxeter model)

### Finite-energy pseudoholomorphic curve

Also: Finite-energy punctured holomorphic curve; Punctured holomorphic curve in a symplectization.  
For an adapted almost complex structure J on the symplectization R×Y of a contact (or stable Hamiltonian) manifold, a finite-energy curve is a J-holomorphic map from a closed Riemann surface minus finitely many punctures whose Hofer energy sup_φ∫u*d(φ(s)α), over smooth nondecreasing φ:R→[0,1] (plus ∫u*ω in the stable Hamiltonian case), is finite. At each puncture such a curve is asymptotic to a cover of a closed Reeb orbit at s=±∞ when the orbits are nondegenerate; curves related by biholomorphisms of the domain are identified.

Built on: Adapted almost complex structure on a symplectization; Closed orbit; Integral of a differential form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [HeegaardFloer §7.2 Varying-domain compactness with ends and boundary (F5.2)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (wider); [SymplecticFieldTheory §1.2 Stable punctured maps](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory); [SymplecticFieldTheory §1.3 Energy, Stokes and asymptotic convergence](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory).  
Status of the work: defined in HeegaardFloer §7.2.  
Needed by 1 paper (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Finite-energy punctured holomorphic curve (symplectizations, page mapping tori and the HF/ECH cobordism, with boundary punctures at Lagrangian strips allowed)

### Finsler metric

Also: Finsler structure; Irreversible Finsler metric; Reversible Finsler metric.  
A Finsler metric on a smooth manifold M is a continuous function F:TM→[0,∞), smooth off the zero section, positively homogeneous of degree one (F(cv)=cF(v) for c>0) and strongly convex (the fibrewise Hessian of F² is positive definite at every nonzero vector). It is reversible if F(−v)=F(v); curves have length ∫F(ċ)dt, geodesics are the locally length-minimizing constant-speed curves, and the geodesic flow on the unit sphere bundle is the Reeb flow of the Hilbert contact form.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §5.6.  
Needed by 1 paper (not checked):

- [Dan Cristofaro-Gardiner, Umberto Hryniewicz, Michael Hutchings, Hui Liu, *Proof of Hofer-Wysocki-Zehnder’s two or infinity conjecture*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1072): as Finsler metric (possibly irreversible metrics on surfaces (S² and others))

### First spin Pontryagin class

Also: Half Pontryagin class; p₁/2; Spin Pontryagin class.  
For a spin vector bundle ξ (in the stable range), p₁/2(ξ)∈H⁴(B;Z) is the pullback along the classifying map B→BSpin of the generator of H⁴(BSpin;Z)≅Z whose double is the universal first Pontryagin class. Thus 2·(p₁/2)(ξ)=p₁(ξ), and the class is defined even when H⁴(B;Z) has 2-torsion.

Built on: Pontryagin class; Spin structure; Classifying space of a topological group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StringOrientation §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StringOrientation) (same); [StringOrientation §The class λ](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StringOrientation) (same).  
Needed by 1 paper (not checked):

- [Matthias Kreck, Yang Su, *Mapping class group of manifolds which look like 3-dimensional complete intersections*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0036): as Half Pontryagin class (spin 6-manifolds and their mapping tori)

### First variation of perimeter

Also: First variation of volume; First variation of a cluster.  
For a set E of locally finite perimeter in a Riemannian manifold with smooth positive density μ, and a compactly supported smooth vector field X with flow F_t, δ_XP(E)=d/dt|₀P_μ(F_t(E)) and δ_XV(E)=d/dt|₀μ(F_t(E)); explicitly δ_XV=∫_(∂*E)⟨X,ν_E⟩ and δ_XP=∫_(∂*E)div_(∂*E,μ)X, integrated against weighted H^(n-1). For a cluster the variations are taken cellwise, and an infinite-volume exterior cell is assigned -Σ_(i<q)δ_XV_i.

Built on: Set of finite perimeter; Perimeter in a weighted Riemannian manifold; Reduced boundary; Weighted tangential divergence; Cluster.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [Varifolds §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (narrower).  
Status of the work: planned for GaussianIsoperimetryAndClusters, after §3.2.  
Needed by 1 paper (not checked):

- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as First variation (unweighted clusters in R^n and S^n; exterior-cell convention)

### Flat defining function of a closed set

Also: Flat smooth defining function for a closed set.  
A flat defining function for a closed subset K of a smooth manifold is a nonnegative smooth function h with zero set exactly K and every derivative vanishing on K. Quantitative versions prescribe bounds for derivatives by arbitrary powers of distance to K and may impose an overall smallness parameter.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DeRhamCohomologyAndDuality, after §5.3.  
Needed by 1 paper (not checked):

- [Leon Simon, *Stable minimal hypersurfaces in ℝ^{N+1+ℓ} with singular set an arbitrary closed K⊂{0}×ℝ^ℓ*, Annals of Mathematics 197 (2023), no. 3](https://doi.org/10.4007/annals.2023.197.3.4): as Flat smooth defining function for a closed set (h on R^ℓ, positive on its complement, all-order distance estimates and C³ smallness)

### Flat half-plane

Also: Half-flat.  
A flat half-plane in a metric space X is an isometric embedding of the closed Euclidean half-plane {(x,y)∈R²: y≥0} into X; a geodesic line bounds a flat half-plane if it is the image of the boundary line under such an embedding.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Inhyeok Choi, *Counting pseudo-Anosovs as weakly contracting isometries*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01358-5): as Flat half-plane (CAT(0) spaces)

### Flat half-space

Also: Half-flat; Euclidean half-flat; Flat half-plane.  
An (n+1)-dimensional flat half-space in a metric space X is a subset H isometric to the Euclidean half-space R^n×[0,∞); its boundary flat is the image of R^n×{0}, an n-flat said to bound H. For n=1 this is a flat half-plane bounded by a geodesic line.

Built on: Flat in a metric space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CATZeroSpaces, after §5.2.  
Needed by 1 paper (not checked):

- [Stephan Stadler, *CAT(0) spaces of higher rank II*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01230-4): as Flat half-space (closed convex half-flats in CAT(0) spaces bounding a given n-flat)

### Flat in a metric space

Also: n-flat; k-flat; Euclidean flat; Isometrically embedded Euclidean space.  
An n-flat in a metric space X is a subset F that, with the restricted metric, is isometric to Euclidean R^n, i.e. the image of an isometric embedding R^n→X. In a complete CAT(0) space flats are closed and convex; a 1-flat is the image of a geodesic line.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RealSemisimpleLieGroups §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Status of the work: planned for CATZeroSpaces, after §5.2.  
Needed by 1 paper (not checked):

- [Stephan Stadler, *CAT(0) spaces of higher rank II*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01230-4): as Flat (n-flats in complete CAT(0) spaces)

### Flat Möbius band

Also: M_λ; Flat Möbius strip; Aspect ratio of a Möbius band.  
For λ>0, the flat Möbius band M_λ is the quotient of the rectangle [0,λ]×[0,1] by (0,y)∼(λ,1−y), equivalently of the strip R×[0,1] by the group generated by the glide reflection (x,y)↦(x+λ,1−y). It is a compact smooth surface with boundary carrying the flat metric induced from R², and λ (length over width) is its aspect ratio.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RiemannianGeometry, after §R5a.2.  
Needed by 1 paper (not checked):

- [Richard Evan Schwartz, *The optimal paper Moebius band*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.5): as Flat Möbius band (general); Aspect ratio of a paper Möbius band (the parameter λ of the domain M_λ)

### Floer homology with twisted coefficients

Also: Twisted coefficients; Twisted Floer coefficient system; Fully twisted Floer homology.  
Given a Floer chain complex whose differential counts curves u from x to y, each carrying a relative homology class, choose reference chains C_x so that every counted u gets an absolute class [C_y+u−C_x]∈H (e.g. H=H₂(Y;Z)). The twisted complex is the free R[H]-module on the generators with differential ∂x=Σ_u e^{[C_y+u−C_x]}y, and for an R[H]-module Λ the homology of its tensor product with Λ is the Floer homology with coefficients twisted by Λ; changing reference chains changes the basis by units, so the result is well defined up to isomorphism.

Built on: Heegaard Floer chain complex; Embedded contact chain complex; Relative second homology of orbit sets.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [CombinatorialHeegaardFloer §5.4 Integer coefficients and the twisted refinement (H.4)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer) (narrower).  
Status of the work: planned for HeegaardFloer, after §6.8.  
Needed by 1 paper (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Twisted Floer coefficient system (F₂[H₂(M;Z)]-twisted hat Heegaard Floer homology, ECH and hat ECH)

### Floer trajectory

Also: Floer cylinder; Floer's equation; Moduli space of Floer trajectories; Energy of a Floer cylinder.  
For a Hamiltonian H and a loop J_t of ω-compatible almost complex structures, a Floer trajectory is a smooth u:R×S¹→M with ∂_su+J_t(u)(∂_tu−X_{H_t}(u))=0 and finite energy ∫|∂_su|²_{J_t}dsdt. For non-degenerate H it converges to 1-periodic orbits as s→±∞; the moduli space between capped orbits consists of trajectories compatible with the cappings, modulo R-translation in s, and continuation versions use s-dependent data constant for |s| large.

Built on: Non-degenerate Hamiltonian; Capped periodic orbit.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DGFloer §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (same); [DGFloer §7.C.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower); [DGFloer §7.C.2b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower).  
Needed by 1 paper (not checked):

- [Dustin Connery-Grigg, *Hamiltonian Floer theory on surfaces: linking, positively transverse foliations and spectral invariants*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01274-0): as Floer cylinder (cylinders between capped orbits, with s-dependent version for adapted homotopies)

### Floer-regular pair

Also: Regular Floer data; J_reg(H); Floer regular pair.  
A pair (H,J) of a non-degenerate Hamiltonian and a loop of ω-compatible almost complex structures is Floer-regular if the linearized Floer operator is surjective at every Floer trajectory between capped 1-periodic orbits and, on semipositive manifolds, periodic orbits and low-index trajectories avoid the images of non-constant J_t-holomorphic spheres of small first Chern number. For each non-degenerate H the regular J form a residual set; on aspherical manifolds the sphere conditions are vacuous.

Built on: Floer trajectory; Non-degenerate Hamiltonian; Fredholm regular pseudoholomorphic curve.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DGFloer §7.C.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer); [DGFloer §7.C.2b(vi)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer).  
Status of the work: planned for DGFloer, after §7.C.2.  
Needed by 1 paper (not checked):

- [Dustin Connery-Grigg, *Hamiltonian Floer theory on surfaces: linking, positively transverse foliations and spectral invariants*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01274-0): as Floer regular pair (spheres with c₁≤1 avoid orbits, spheres with c₁≤0 avoid index ≤2 trajectories; surfaces of positive genus)

### Floer-thin knot

Also: Floer homologically thin knot; Thin knot; σ-thin knot; δ-thin knot.  
A knot K⊂S³ is Floer-thin if its knot Floer homology ĤFK(K), with specified coefficients (usually F₂), is supported in a single δ-grading δ=A−M; it is σ-thin if that diagonal is the one determined by the signature, M=A+σ(K)/2 in the corresponding sign convention. Alternating and quasi-alternating knots are σ-thin (a theorem).

Built on: Knot Floer homology; Alexander grading; Heegaard Floer grading.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings). Places: [CombinatorialHeegaardFloer §3.9 The skein exact sequence, thin knots and links (G.9)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer) (same).  
Status of the work: defined in CombinatorialHeegaardFloer §3.9.  
Needed by 1 paper (not checked):

- [Irving Dai, Sungkyung Kang, Abhishek Mallick, JungHwan Park, Matthew Stoffregen, *The \((2,1)\)-cable of the figure-eight knot is not smoothly slice*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01286-w): as Floer-thin knot (ĤFK over F₂ supported in one δ-grading)

### Flop

Also: Atiyah flop.  
Let f:X→Y be a small contraction with K_X numerically trivial over Y. A flop of f, with respect to a divisor D on X with -D f-ample, is a small contraction f⁺:X⁺→Y with K_(X⁺) trivial over Y and the strict transform of D f⁺-ample. The birational map X⇢X⁺ is an isomorphism in codimension one. The basic example replaces a (-1,-1)-curve by another, as for the two small resolutions of the conifold.

Built on: Crepant resolution; Resolved conifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MinimalModelProgramDictionary ([pull request #6482](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6482), open).  
Needed by 1 paper (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Flop (the (-1,-1)-curve in the zero section of K over Bl_p P²)

### Focus-focus singularity

Also: Nodal singularity; Base-node.  
A critical point of a Lagrangian fibration (integrable system) π:(M⁴,ω)→B² is of focus-focus type if in Darboux coordinates (x₁,y₁,x₂,y₂) near it and suitable base coordinates π=(x₁y₁+x₂y₂, x₁y₂−x₂y₁); its image is a base-node. The nondegenerate elliptic models are (x₁, x₂²+y₂²) (corank one) and (x₁²+y₁², x₂²+y₂²) (corank two).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [IntegrableSystems §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/IntegrableSystems) (same).  
Needed by 1 paper (not checked):

- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Focus-focus singularity (Lagrangian fibrations of symplectic 4-manifolds)

### Foldable complex

Also: Folding; Foldable cubical complex; Foldable simplicial complex.  
An n-dimensional simplicial (resp. cubical) complex X is foldable if it admits a folding, a combinatorial map f:X→Δ^n (resp. X→[0,1]^n) injective on each cell; for simplicial complexes this is a colouring of vertices by n+1 colours, distinct on each simplex. Barycentric subdivisions are foldable, a barycentre being coloured by the dimension of its face.

Built on: Combinatorial map of cell complexes; Cubical complex; Complex of simplices.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: polyhedral, simplicial and cubical complexes and their links.  
Needed by 1 paper (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Foldable complex (simplicial and cubical complexes)

### Formal adjoint of the divergence

Also: Divergence adjoint; δ*; Killing operator; Symmetrized covariant derivative; Weighted divergence adjoint; Negative symmetric gradient.  
On a Riemannian manifold, the symmetrized covariant derivative of a vector field (1-form) Y is ½(∇_iY_j+∇_jY_i)=½(L_Yg)_{ij}; up to sign it is the formal L² adjoint of the divergence of symmetric two-tensors. With div h=∇^ih_{ij} and the weighted divergence div_fh=div h−h(∇f,·), the formal L²(e^{−f}dvol) adjoint is div_f^*Y=−½L_Yg, the same differential expression for every f.

Built on: Lie derivative; Divergence of a tensor; Weighted divergence.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [StokesReciprocity §Layer 1: Stress and contraction](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StokesReciprocity) (narrower).  
Status of the work: planned for RicciFlow, after §1.2.  
Needed by 1 paper (not checked):

- [Tobias Holck Colding, William P. Minicozzi II, *Singularities of Ricci flow and diffeomorphisms*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00157-1): as Weighted divergence adjoint (weight e^{−f}, sign −½(∇_iY_j+∇_jY_i))

### Formal gauge equivalence

Also: Formal gauge transformation; GL_r(C((q))) gauge action.  
Formal meromorphic connections d/dq+A_q and d/dq+B_q of rank r are formally gauge equivalent if B_q=G_q^{−1}A_qG_q+G_q^{−1}dG_q/dq for some G_q∈GL_r(C((q))), i.e. the corresponding differential modules over C((q)) are isomorphic; this is the action of the formal gauge group GL_r(C((q))).

Built on: Formal meromorphic connection.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FormalConnectionsOpers §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers) (wider); [FormalConnectionsOpers §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers) (wider); [PainleveEquations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PainleveEquations) (same).  
Needed by 1 paper (not checked):

- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Formal gauge transformation (general)

### Formal meromorphic connection

Also: Differential module over C((q)); Connection over C((q)); Rational connection on the affine line.  
A formal meromorphic connection of rank r is a finite-dimensional C((q))-vector space V with a C-linear map ∇_{d/dq}:V→V satisfying ∇(fv)=f′v+f∇v; in a basis it is d/dq+A_q with A_q∈Mat_r(C((q))). Expanding a rational or holomorphic connection on a punctured neighbourhood of a point σ (in q−σ) or of ∞ (in Q=1/q) gives its formal germ there.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (wider); [FormalConnectionsOpers §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers) (wider); [FormalConnectionsOpers §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers) (wider).  
Needed by 1 paper (not checked):

- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Formal meromorphic connection (rank r over C((q)); rational connections on the affine line studied at σ and at ∞)

### Formal monodromy

Also: Monodromy of a regular singular connection; exp(−2πiA); Regularized formal monodromy.  
A formal meromorphic connection with a regular singular point is formally gauge equivalent to d/dq+q^{−1}A with A∈Mat_r(C) constant; its formal monodromy is the conjugacy class of exp(−2πiA) in GL_r(C), which depends only on the formal gauge class. For a convergent connection it is the local monodromy around the singular point; for connections of unramified exponential type one takes the monodromies of the regular singular summands.

Built on: Formal meromorphic connection; Formal gauge equivalence; Regular singular connection; Residue of a logarithmic connection.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ComplexComparisonPartII §C5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower).  
Status of the work: planned for FormalConnectionsOpers, after §3.4.  
Needed by 1 paper (not checked):

- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Monodromy of a regular singular connection (formal regular singular connections over C((q)); regularized monodromies of the summands ∇^reg_λ)

### Formal space

Also: Formal manifold; Sullivan-formal space; Real-formal space.  
A connected space Y (usually simply connected and of finite type) is formal over a field 𝕜 of characteristic zero if its commutative differential graded algebra of piecewise polynomial forms A_PL(Y;𝕜), or for a smooth manifold and 𝕜=ℝ its de Rham algebra, is connected by a zigzag of CDGA quasi-isomorphisms to the cohomology algebra H*(Y;𝕜) with zero differential. Equivalently its minimal Sullivan model is determined by the cohomology algebra.

Built on: Cohomology ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RationalHomotopyModels §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RationalHomotopyModels) (same); [RationalHomotopyModels §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RationalHomotopyModels) (narrower).  
Needed by 1 paper (not checked):

- [Aleksandr Berdnikov, Larry Guth, Fedor Manin, *Degrees of maps and multiscale geometry*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2023.33): as Formal space (simply connected finite complexes and compact manifolds, real coefficients)

### Formation of finite groups

Also: Formation; Level-C groups.  
A formation is a class of finite groups closed under isomorphism, quotients and finite subdirect products, equivalently with G/N₁ and G/N₂ in it implying G/(N₁∩N₂) in it; the formation generated by a class C is the smallest formation containing C. No closure under subgroups is required.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FiniteGroupInvariants, after §1.8.  
Needed by 1 paper (not checked):

- [Will Sawin, Melanie Matchett Wood, *Finite quotients of 3-manifold groups*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01262-4): as Formation (formations generated by finite sets C; members called level-C groups)

### Fragile symplectomorphism

Also: Fragile symplectic mapping class; Robust symplectomorphism.  
Let (M,ω) be a compact symplectic manifold with boundary and f a symplectomorphism equal to the identity near ∂M whose class in the symplectic mapping class group rel boundary is nontrivial. f is fragile if there are smooth families ω_s (s∈[0,1)) of symplectic forms with ω_0=ω and ω_s=ω near ∂M, and f_s of diffeomorphisms equal to the identity near ∂M with f_0=f and f_s^*ω_s=ω_s, such that f_s is symplectically isotopic to the identity rel boundary for ω_s for every s>0. f is robust if its class is nontrivial and it is not fragile.

Built on: Symplectomorphism; Torelli group; Mapping class group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HamiltonianReduction, after §R1a.4.  
Needed by 1 paper (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Fragile symplectomorphism (classes in the symplectic Torelli group of a 4-manifold with boundary); Robust symplectomorphism (nontrivial symplectic Torelli classes that are not fragile)

### Fredholm index of a pseudoholomorphic curve

Also: Index of a pseudoholomorphic curve; Expected dimension of the curve moduli space.  
The index of an unparametrized closed pseudoholomorphic curve is the real Fredholm index of its full deformation problem, including variation of the domain complex structure. In real target dimension 2n it is (n-3)χ(Σ)+2⟨c₁(TM,J),u_*[Σ]⟩, and m marked points add 2m.

Built on: Euler characteristic; First Chern number; Linearized Cauchy–Riemann operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower); [AnalyticStableMaps §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Index of a pseudoholomorphic curve (unmarked closed curves)

### Fredholm operator on a Hilbert C*-module

Also: A-Fredholm operator; Mishchenko–Fomenko Fredholm operator.  
An adjointable operator T between Hilbert A-modules is A-Fredholm if it is invertible modulo compact operators: there is an adjointable S with ST−1 and TS−1 in K_A. In the graded Clifford-linear version T is odd and graded-commutes with a Clifford action; such operators define index classes in the K-theory of A.

Built on: Adjointable operator; Compact operator on a Hilbert C*-module.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [OperatorKTheory §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (narrower).  
Status of the work: planned for OperatorKTheory, after §4.2.  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Fredholm Hilbert module operator (parametrix form; graded Clifford-linear version for real K-theory)

### Free boundary minimal surface

Also: Free boundary minimal immersion; Branched free boundary minimal immersion.  
For a Riemannian manifold P with boundary, classically the closed Euclidean unit ball B^{n+1}, a free boundary minimal surface is a (possibly branched) minimal immersion u of a compact surface N with boundary into P with u(∂N)⊂∂P that meets ∂P orthogonally along ∂N; equivalently it is critical for area among surfaces whose boundary is constrained to ∂P. In the ball this is equivalent to u being a weakly conformal free boundary harmonic map.

Built on: Minimal surface; Free boundary harmonic map; Weakly conformal map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MinimalSurfaces, after §3.3.  
Needed by 1 paper (not checked):

- [Mikhail Karpukhin, Daniel Stern, *From Steklov to Laplace: free boundary minimal surfaces with many boundary components*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0041): as Free boundary minimal surface (branched immersions into the unit ball B^(n+1))

### Free factor system

Also: System of free factors.  
For a group G, a free factor system is a finite set {[G_1],…,[G_k]} of conjugacy classes of nontrivial subgroups such that G=G_1∗⋯∗G_k∗F_N for some free group F_N of finite rank; the G_i need not be freely indecomposable. For G=F_n these are the free factor systems used by Bestvina–Feighn–Handel and Handel–Mosher in the study of Out(F_n).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FreeGroupsAndLimitGroups, after §4.11.  
Needed by 1 paper (not checked):

- [Camille Horbez, *The Tits alternative for the automorphism group of a free product*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01329-w): as Free factor system (general groups, free product with a finite-rank free group)

### Free homotopy of loops

Also: Free homotopy class of a closed curve; Unbased homotopy class; Conjugacy class represented by a loop.  
Two closed curves S¹→M are freely homotopic if they are homotopic through closed curves, i.e. by a homotopy S¹×[0,1]→M with no basepoint condition. For path-connected M, free homotopy classes of oriented loops correspond bijectively to conjugacy classes of π_1(M,x_0) (a theorem). A periodic orbit of a flow thus determines a conjugacy class, up to inversion when orientation is ignored.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RiemannianGeometry §R4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry); [FuchsianOrbifoldsPartII §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII).  
Status of the work: planned for AlgebraicTopology, after §1.6.  
Needed by 1 paper (not checked):

- [Thomas Barthelmé, Steven Frankel, Kathryn Mann, *Orbit equivalences of pseudo-Anosov flows*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01332-1): as Free homotopy class of a closed curve (closed curves and periodic orbits in a connected manifold)

### Free nilpotent Lie algebra

Also: Free N-step nilpotent Lie algebra; Free nilpotent Lie group.  
The free N-step nilpotent Lie algebra on d generators is the free real Lie algebra on X₁,…,X_d modulo the (N+1)-st term of its lower central series, i.e. the span of brackets of length greater than N. It is graded by bracket length with the generators in degree one, and its simply connected Lie group is the free nilpotent Lie group. Weighted variants give generators prescribed degrees and truncate at weighted degree greater than N.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NilpotentLieHeightsAndFiltrations §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentLieHeightsAndFiltrations) (wider).  
Needed by 1 paper (not checked):

- [Omar Mohsen, *Tangent groupoid and tangent cones in sub-Riemannian geometry*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0013): as Free nilpotent Lie algebra (real, d generators, step N; weighted variant; linear map to vector fields)

### Freedman–Quinn invariant

Also: FQ invariant; Relative Freedman–Quinn invariant; fq.  
For two homotopic embedded 2-spheres (or neat disks) in a 4-manifold N with a common framed geometric dual, choose a homotopy between them, regard its track as a generic immersed 3-manifold in a 6-manifold such as N×I×R, and take its reduced three-dimensional Wall self-intersection count. The class lies in F₂[T_N], T_N the elements of order two in π₁N, modulo μ₃(π₃N), is independent of the homotopy, and obstructs isotopy.

Built on: Wall self-intersection invariant; Geometric dual sphere; Generic immersion.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SurfacesInFourManifolds, after §5.3.  
Needed by 1 paper (not checked):

- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Freedman–Quinn invariant (spheres with a common framed dual; disk analogue in the paper)

### Freely indecomposable group

Also: Freely indecomposable.  
A group G is freely indecomposable if it is not isomorphic to a free product A∗B with A and B both nontrivial. Some authors also require G nontrivial; Z is freely indecomposable but is counted with the free factor in Grushko decompositions.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FreeGroupsAndLimitGroups §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups); [FreeGroupsAndLimitGroups §10.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups).  
Status of the work: defined in FreeGroupsAndLimitGroups §4.11.  
Needed by 1 paper (not checked):

- [Camille Horbez, *The Tits alternative for the automorphism group of a free product*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01329-w): as Freely indecomposable group (general, trivial group not excluded)

### Fuchsian group of the first kind

Also: First-kind Fuchsian group.  
A Fuchsian group, that is a discrete subgroup of PSL(2,R) acting on H, is of the first kind if its limit set is the whole circle ∂H, and of the second kind otherwise. No finite generation or finite covolume is assumed.

Built on: Limit set of a Kleinian group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FuchsianOrbifoldsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII) (same).  
Needed by 1 paper (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Fuchsian group of the first kind (general, possibly infinitely generated)

### Fuchsian representation

Also: Discrete faithful representation into PSL(2,R); Fuchsian holonomy.  
A representation ρ of the fundamental group of a closed connected orientable surface S of genus at least two into PSL(2,R) is Fuchsian if it is injective with discrete image; then ρ(π₁S) is a torsion-free cocompact lattice and ρ is the holonomy of a hyperbolic structure on S. A representation into SL(2,R) is called Fuchsian when its projection to PSL(2,R) is. The Fuchsian classes have Euler number ±(2g−2), one sign for each orientation of the marking.

Built on: Surface group; Uniform lattice.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [SurfaceGroupCharacterVarieties §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (narrower); [TeichmullerGeometry §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Status of the work: planned for SurfaceGroupCharacterVarieties, after §7.4.  
Needed by 1 paper (not checked):

- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Fuchsian representation (closed genus≥2 surface group into PSL(2,R) or SL(2,R), both orientations)

### Fuglede–Kadison determinant

Also: det_N(G).  
For a G-equivariant bounded operator A with spectral density function F, its Fuglede–Kadison determinant is det A=exp(∫_(0+)^∞ log λ dF(λ)) when the Lebesgue–Stieltjes integral is finite, and 0 when it is -∞. The atom of F at λ=0 is excluded.

Built on: Spectral density function.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TracesOnCStarAlgebras §References](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TracesOnCStarAlgebras).  
Status of the work: planned for VonNeumannAlgebras, after Layer 6.  
Needed by 1 paper (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Fuglede-Kadison determinant (general)

### Fukaya category

Also: Monotone Fukaya category; Fukaya A∞-category; F(M;Λ).  
The Fukaya category of a symplectic manifold (closed monotone, exact, or with suitable unobstructedness) is the A∞-category over a Novikov field whose objects are admissible Lagrangian branes, whose morphism spaces are Floer cochain complexes (with perturbation data, or Morse/pearl models on the diagonal), and whose operations μ^d count rigid pseudoholomorphic (d+1)-gons with boundary on the branes, weighted by T^{area} and orientation signs. It is well defined up to quasi-equivalence; the monotone version is Z/2-graded and cohomologically unital, with objects restricted so that μ⁰ vanishes.

Built on: A∞-category; Lagrangian Floer cohomology; Lagrangian brane; Pseudoholomorphic polygon; Novikov field.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [FukayaTheory §7.1 Filtered operations and strict weakly unobstructed objects (FK7.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (wider); [FukayaTheory §6.2 Strict old units, the scalar weight lemma and the direct category (FK6.2)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower).  
Status of the work: defined in FukayaTheory §7.1.  
Needed by 1 paper (not checked):

- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Fukaya category (monotone or negatively monotone M, a finite collection of transverse split generators plus added branes, pearly-tree model on the diagonal)

### Fukaya–Seidel category

Also: Directed Fukaya category of a Lefschetz fibration; Fukaya category of a Lefschetz fibration.  
For an exact Lefschetz fibration π:X→C with fibre F, the Fukaya–Seidel category is an A∞ category whose objects include the Lefschetz thimbles (more generally Lagrangians admissible for π) and whose morphisms are Floer complexes after a small positive rotation at infinity of the base; for a distinguished basis of vanishing paths the thimbles generate it, and the directed A∞ category of the vanishing cycles in F is a model. In the stopped formulation it is the partially wrapped Fukaya category W(X,F×{−∞}) stopped at a fibre (or its core) over a point at infinity of the base.

Built on: Lefschetz fibration; Lefschetz thimble; Partially wrapped Fukaya category; Stopped Liouville manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Fukaya–Seidel category (W(X̄,𝔣×{−∞}) stopped at the core of the fibre over the negative real direction)

### Full filling

Also: Full packing; Volume-filling embedding.  
A domain E (an ellipsoid, or a disjoint union of balls for a full packing) fully fills a finite-volume symplectic manifold M if there are symplectic embeddings into M of rescalings of E whose volumes are arbitrarily close to vol(M); for E(1,x) and a 4-manifold X this means c_X(x) equals the volume bound √(x/(2vol X)).

Built on: Ellipsoid embedding function; Symplectomorphism; Symplectic ellipsoid.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: symplectic and contact topology and Floer theory: symplectic capacities and ellipsoid embeddings, Legendrian links and exact Lagrangian fillings, monopole Floer homology.  
Needed by 1 paper (not checked):

- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Full filling (ellipsoids in symplectic 4-manifolds)

### Full orbital limit set

Also: Orbital limit set; Λ^orb_Ω(Γ).  
For a subgroup Γ of Aut(Ω), Ω⊂RP^d properly convex, the full orbital limit set is the union over all o∈Ω of closure(Γo)∩∂Ω, the boundary accumulation points of all orbits. For strictly convex Ω it is the accumulation set of any single orbit; in general different orbits may accumulate at different boundary points (Danciger–Guéritaud–Kassel).

Built on: Projective automorphism group of a convex domain; Properly convex domain.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anosov representations, convex cocompact actions and properly convex projective domains.  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Full orbital limit set (subgroups of Aut(Ω) for non-strictly convex Ω)

### Full twist

Also: Full-twist braid; Square of the Garside element; Δ².  
In the braid group B_n the Garside half twist is Δ=(σ₁⋯σ_(n−1))(σ₁⋯σ_(n−2))⋯(σ₁), and the full twist is Δ²=(σ₁⋯σ_(n−1))^n, the positive braid rotating all strands by 2π. For n≥3 it generates the centre of B_n.

Built on: Positive braid word.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same).  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Full twist (full twist on n strands, concatenated as the word βΔ²)

### Functional calculus of a regular self-adjoint operator

Also: Continuous functional calculus; Continuous spectral calculus.  
For a regular self-adjoint operator D on a Hilbert C*-module E (in particular a self-adjoint operator on a Hilbert space), there is a unique nondegenerate *-homomorphism C₀(R)→L_A(E), f↦f(D), sending (1+t²)⁻¹ to (1+D²)⁻¹ and t(1+t²)⁻¹ to D(1+D²)⁻¹. It extends to bounded continuous functions by strict continuity, giving for instance the bounded transform; over real C*-algebras one uses real-valued functions.

Built on: Regular operator on a Hilbert C*-module; Adjointable operator.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HilbertModules §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModules) (narrower); [GeneralizedCohomology §G5.5-Regularity: real/complex regular operators.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Status of the work: planned for HilbertModules, after §6.4.  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Continuous functional calculus (real Hilbert A-modules, extension to t(1+t²)^(−1/2))

### Fundamental group of an end

Also: π₁ of an end; Peripheral subgroup; Cusp subgroup.  
For an end E of a manifold M that is π₁-stable (it has a cofinal sequence of connected neighbourhoods whose inclusions induce isomorphisms on fundamental groups, basepoints moved along a ray converging to E), π₁(E) is the fundamental group of such a neighbourhood, well defined up to isomorphism, with a homomorphism to π₁(M) defined up to conjugacy. For a collared end with neighbourhood C×(0,∞) it is π₁(C).

Built on: End of a topological space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicTopology §8.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (wider).  
Needed by 1 paper (not checked):

- [Ran Ji, Yunhui Wu, *On ends of finite-volume noncompact manifolds of nonpositive curvature*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01266-0): as Fundamental group of an end (collared ends of finite-volume manifolds with −1≤K≤0, realized as subgroups of π₁(M) via a lifted ray)

### Future-complete null hypersurface

Also: Affinely complete null hypersurface; Future-complete event horizon.  
A null hypersurface N in a time-oriented Lorentzian manifold is future complete if each of its future-directed null generators, affinely parametrized, is future complete, i.e. its maximal affine parameter interval is unbounded above. Since affine parameters along one generator differ by positive affine maps, this does not depend on their normalization; it is stronger than the generators having no future endpoint in M.

Built on: Null hypersurface; Null geodesic; Maximal geodesic.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LorentzianGeometry, after §4.3.  
Needed by 1 paper (not checked):

- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Future-complete null hypersurface (event horizon with future-complete generators)

### G-local system

Also: Local system with structure group G; Flat G-bundle; PGL₂-local system.  
For a group G and a connected, locally path-connected, semilocally simply connected space S, a G-local system is a locally constant sheaf of G-torsors on S, equivalently a principal G-bundle with locally constant transition functions; isomorphism classes correspond to homomorphisms π₁(S,x)→G up to conjugation. For a G-space F the associated local system L×_G F is formed fibrewise.

Built on: Principal bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SmoothBundlesConnections §B5.2 Holonomy and flat connections](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (narrower); [AdmissiblePairsAndPadicHodgeStructures §4.2 Coefficient and group local systems](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdmissiblePairsAndPadicHodgeStructures) (narrower).  
Status of the work: planned for AlgebraicTopology, after §2.6.  
Needed by 1 paper (not checked):

- [Alexander B. Goncharov, Zhe Sun, *Exponential volumes of moduli spaces of hyperbolic surfaces*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01434-4): as PGL2-local system (G=PGL₂ on decorated surfaces, with associated P¹- and G/U-local systems)

### G/O

Also: F/O; Homotopy fibre of BJ; Space of homotopy-trivialized stable vector bundles.  
G/O is the homotopy fibre of the delooped stable J-homomorphism BJ:BO→BG (G the monoid of stable self-homotopy equivalences of spheres, also written F), equivalently the homotopy quotient of J:O→G. It classifies stable vector bundles together with a fibre homotopy trivialization of their sphere bundles.

Built on: Stable J-homomorphism; Classifying space of the stable orthogonal group; Monoid of stable self-homotopy equivalences of spheres; Homotopy fibration sequence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HomotopySpheres, after §4C.2.  
Needed by 1 paper (not checked):

- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as F/O (pointed version F/O, modelled by colim_{k,l} of pairs (V,θ), V∈Gr_k(R^{k+l}), θ:V^+→S^k a based homotopy equivalence)

### Gagliardo seminorm

Also: Homogeneous fractional Sobolev seminorm; Slobodeckij seminorm.  
For 0<s<1 and 1≤p<∞ on a domain Ω⊂R^n, the homogeneous fractional Sobolev seminorm is [f]_(s,p)^p=∫_Ω∫_Ω |f(x)-f(y)|^p/|x-y|^(n+sp) dxdy. Manifold versions use distance and volume locally, with equivalent chart constructions and a fixed multiplicative normalization.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OperatorsOnBochnerSpaces §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorsOnBochnerSpaces) (wider); [BoundaryIntegralEquationsAndBoundaryElements §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BoundaryIntegralEquationsAndBoundaryElements) (narrower); [ClassicalApproximationSpaces §CA-D07](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalApproximationSpaces) (narrower).  
Needed by 1 paper (not checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Homogeneous fractional Sobolev seminorm (s=1/2, p=2, null-direction and angular mixed seminorms)

### Galois closure of a branched covering

Also: Normal closure of a covering.  
For a finite branched covering φ:Σ′→Σ of connected compact Riemann surfaces, its Galois closure is a regular branched covering ψ:Σ̃→Σ that factors through φ and is minimal with this property; it corresponds to the normal closure of the function-field extension C(Σ)⊂C(Σ′). Its deck group G=Aut(Σ̃/Σ) is the monodromy group of φ, and H=Aut(Σ̃/Σ′) is determined up to conjugacy.

Built on: Branched covering of surfaces; Regular covering; Monodromy group of a covering.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [BelyiMaps §12.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps); [TeichmullerGeometry §10.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry).  
Status of the work: planned for BelyiMaps, after §8.3.  
Needed by 1 paper (not checked):

- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Galois closure of a branched covering (holomorphic branched covers of a curve)

### Galois outer action on a geometric fundamental group

Also: Galois outer action.  
For a geometrically connected variety X over K, the geometric-to-arithmetic étale fundamental-group exact sequence induces Gal(K̄/K)→Out(π₁^ét(X_K̄)). An element acts by conjugation by any lift to π₁^ét(X), and changing the lift changes this automorphism by an inner one.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EtaleCohomologyFoundations §F.0.A2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (wider); [BelyiMaps §12.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (wider); [BelyiMaps §12.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (narrower); [InverseGaloisAndArithmeticFundamentalGroups §IG.1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Galois outer action (geometric groups of punctured curves)

### Garside element

Also: Fundamental element Δ; Garside fundamental element.  
For an Artin group A_S of spherical type (W_S finite), the Garside element Δ_S is the image of the longest element w₀∈W_S under the section W_S→A_S sending w to the product of generators along any reduced word (well defined by Matsumoto–Tits). Conjugation by Δ_S permutes S, and for connected diagrams the centre of A_S is generated by Δ_S if w₀ is central in W_S and by Δ_S² otherwise.

Built on: Coxeter diagram.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricTopology §4.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for a new roadmap: Artin groups and Hecke categories: parabolic subgroups, Garside structures and the K(π,1) property, Soergel bimodules, Rouquier complexes and triply graded link homology.  
Needed by 1 paper (not checked):

- [Jingyin Huang, *Labeled four cycles and the \(K(\pi ,1)\)-conjecture for Artin groups*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01294-w): as Garside element (spherical standard parabolic subgroups)

### Gaussian curvature

Also: Gauss curvature; Total curvature of a surface.  
For a C² surface in R³, the Gaussian curvature K is the product of the principal curvatures, det II/det I; by Gauss’s Theorema Egregium it equals the sectional curvature of the induced metric (half its scalar curvature), so it is intrinsic. For the graph of f, K=(f_uuf_vv−f_uv²)/(1+f_u²+f_v²)²; minimal surfaces have K≤0.

Built on: Principal curvature; Second fundamental form.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [Surfaces §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/Surfaces) (narrower); [DispersiveHarmonicAnalysis §Conventions, Graph pieces; §10.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DispersiveHarmonicAnalysis) (narrower).  
Status of the work: defined in Surfaces (Conventions).  
Needed by 1 paper (not checked):

- [David Kalaj, Petar Melentijević, *Gaussian Curvature Conjecture For Minimal Graphs*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0034): as Gaussian curvature (minimal graphs in R³, via the graph formula and Weierstrass data)

### Gaussian soliton

Also: Gaussian shrinking soliton; Gaussian shrinker.  
The Gaussian soliton is Euclidean space R^n with its flat metric and potential f(x)=|x-x₀|²/4, which satisfies Ric+Hess f=g/2 and R+|∇f|²=f. On C^m=R^(2m) with its standard complex structure it is a gradient Kähler–Ricci shrinker.

Built on: Gradient Ricci soliton.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [RicciFlow §1.4 Examples and solitons (R1.4)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (wider).  
Status of the work: defined in RicciFlow §1.4.  
Needed by 1 paper (not checked):

- [Yu Li, Bing Wang, *On Kähler Ricci shrinker surfaces*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a1): as Gaussian soliton (C² with origin chosen, f=|z|²/4)

### Generalized normal bundle of a pseudoholomorphic curve

Also: Generalized normal bundle; Generalized complex normal bundle.  
For a nonconstant pseudoholomorphic map u from a Riemann surface, extend im du across its isolated critical points to the complex tangent line subbundle T_u⊂u*TM. Its generalized normal bundle is the quotient u*TM/T_u, or a chosen complex complement N_u representing that quotient.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Generalized normal bundle (branched covers of immersed curves, N_(v∘φ)=φ*N_v)

### Generalized sphere

Also: Generalized geodesic sphere; Sphere or hyperplane.  
In R^n a generalized sphere is a round sphere or an affine hyperplane; in S^n it is the intersection of S^n with an affine hyperplane of R^(n+1) meeting it in more than one point, i.e. a geodesic sphere, possibly a great sphere. These are the complete totally umbilic hypersurfaces of constant principal curvature k; a co-orientation fixes the sign of k (outward round sphere of radius r: k=1/r; hyperplanes and great spheres: k=0), and Möbius transformations permute them.

Built on: Principal curvature.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RiemannianGeometry, after §R5a.2.  
Needed by 1 paper (not checked):

- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Generalized sphere (R^n and S^n with co-orientation and signed curvature k; in S^n the normalized equation ⟨c,p⟩+k=0 with ‖c‖²=1+k²)

### Generating family quadratic at infinity

Also: GFQI; Generating function quadratic at infinity; Quadratic at infinity.  
A generating family F:N×R^K→R is quadratic at infinity if F−Q has compact support for a nondegenerate quadratic form Q on R^K pulled back to N×R^K (for N compact, possibly with Q depending on the point of N). Variants require the support to project into the interior of N when ∂N≠∅ ('quadratic at both infinities').

Built on: Generating family; Stabilization of a generating family.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CotangentLagrangian, after §3.0a.  
Needed by 1 paper (not checked):

- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Quadratic at infinity (K=2k, Q_k(x,y)=−|x|²+|y|², support over boundary fibres allowed; interior variant)

### Generation of an A∞ category

Also: Generation; Pretriangulated generation; Split-generation; Generating collection of objects.  
A collection G of objects of an A∞ or dg category C generates C if every object of C is isomorphic in H⁰Tw C to a twisted complex built from shifts of objects of G (iterated cones), and split-generates C if every object is a direct summand in H⁰(Tw C)^π of such a twisted complex. Generation implies split-generation but not conversely.

Built on: Pretriangulated hull; Perfect module; A∞ category.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for the new roadmap TriangulatedGenerationAndDecompositionsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Generation (generation without direct summands)

### Generic immersion

Also: Self-transverse immersion; Immersion in general position.  
A smooth immersion f:X→Y is generic if its multiple points are transverse and of the expected dimension; when dim Y=2 dim X with X compact this means finitely many transverse double points in the interior, no triple points and no double points on the boundary. Generic immersions are dense, relative to fixed boundary values.

Built on: Transversality of smooth maps.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [FourManifolds §3.2 Smooth-ambient immersion data and the disk engine](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower).  
Status of the work: planned for FourManifolds, after §3.2.  
Needed by 1 paper (not checked):

- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Generic immersion (immersed surfaces in 4-manifolds and the 3-to-6-dimensional Dax track, boundary values fixed)

### Generic pointed curve

A smooth proper pointed curve over a field K is generic in moduli when its classifying map Spec K→M_(g,n) factors through the generic point of the specified irreducible moduli stack over the base field. This is a generic-point condition, stronger than informal general-position or very-general terminology.

Built on: Moduli stack of pointed curves.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MappingClassGroupsAndCanonicalRepresentations §Layer 10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (same).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Generic pointed curve (generic point of M_(g,n,Q))

### Generic subset of a finitely generated group

Also: Generic property; Asymptotic density one; Genericity with respect to a word metric.  
For a group G with finite generating set S and word-metric balls B_S(R), a subset A⊂G is generic if #(A∩B_S(R))/#B_S(R)→1 as R→∞; a property is generic if the set of elements having it is. Quantitative versions require the complementary proportion to decay at a given rate (polynomially, superpolynomially, exponentially).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorial group theory: Garside elements, automatic structures, Hopf properties and Boone–Higman embeddings.  
Needed by 1 paper (not checked):

- [Inhyeok Choi, *Counting pseudo-Anosovs as weakly contracting isometries*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01358-5): as Generic subset with respect to a word metric (ball counting with quantitative rates K/√R and K/R^{k/2})

### Generically semisimple Higgs field

Also: Generically diagonalizable Higgs field.  
A Higgs field φ on a connected compact Riemann surface X is generically semisimple if, after locally trivializing K and the associated bundle, φ(x) is a semisimple element of p_C⊂g_C (diagonalizable, for ordinary Higgs bundles) for every x outside a discrete, hence finite, subset of X. Repeated eigenvalues are allowed, so this is weaker than generic regular semisimplicity.

Built on: Higgs bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anosov representations, convex cocompact actions and properly convex projective domains.  
Needed by 1 paper (not checked):

- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Generically semisimple Higgs field (ordinary and G-Higgs fields)

### Geodesic exit time

Also: Travel time; Lens length.  
For inward unit boundary data (p,v), the exit time is the first positive time at which the launched geodesic reaches the boundary again and leaves the interior. Set it to +∞ if it remains trapped, and specify tangential or glancing behavior separately if strict convexity is unavailable.

Built on: Unit tangent bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RiemannianManifoldsWithConvexBoundary §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (wider).  
Needed by 1 paper (not checked):

- [Plamen Stefanov, Gunther Uhlmann, and András Vasy, *Local and global boundary rigidity and the geodesic X-ray transform in the normal gauge*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.1): as Geodesic exit time (strictly convex Riemannian boundary)

### Geodesic of a connection

Also: Affinely parametrized geodesic; Geodesic; Timelike geodesic.  
For an affine connection ∇ on a manifold, e.g. the Levi-Civita connection of a pseudo-Riemannian metric of class at least C¹, a geodesic is a C² curve γ with ∇_{γ′}γ′=0, in coordinates γ̈^λ+Γ^λ_{μν}γ̇^μγ̇^ν=0; it is affinely parametrized, and for a Lorentzian metric its causal character is constant, future-directed meaning γ′ future-directed.

Built on: Levi-Civita connection; Causal character of a tangent vector; Time orientation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SemiRiemannianFoundations §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (wider).  
Needed by 1 paper (not checked):

- [Jan Sbierski, *Lipschitz inextendibility of weak null singularities from curvature blow-up*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01387-0): as Geodesic (timelike future-directed geodesics of C² Lorentzian metrics)

### Geodesic ray in a metric space

Also: Geodesic ray; Geodesic line; Unit-speed geodesic ray.  
In a metric space X, a geodesic ray is an isometric embedding γ:[0,∞)→X, i.e. d(γ(s),γ(t))=|s−t|, and a geodesic line is an isometric embedding of R. In a Hadamard manifold these are exactly the unit-speed Riemannian geodesics defined on [0,∞), respectively R.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CATZeroSpaces §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CATZeroSpaces) (narrower).  
Status of the work: planned for CATZeroSpaces, after §2.2.  
Needed by 1 paper (not checked):

- [Ran Ji, Yunhui Wu, *On ends of finite-volume noncompact manifolds of nonpositive curvature*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01266-0): as Geodesic ray (CAT(0) spaces and Hadamard manifolds)

### Geodesic scattering relation

Also: Scattering relation.  
For a Riemannian manifold with boundary, the geodesic scattering relation sends an inward unit boundary vector to the first exit point and outward unit tangent of its launched geodesic. It is a partial map defined on data with a returning geodesic; the travel time is separate information.

Built on: Geodesic exit time; Unit tangent bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (four readings). Places: [RiemannianManifoldsWithConvexBoundary §5.6 The scattering relation and boundary lens data](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (narrower).  
Status of the work: planned for RiemannianManifoldsWithConvexBoundary, after §5.6.  
Needed by 1 paper (not checked):

- [Plamen Stefanov, Gunther Uhlmann, and András Vasy, *Local and global boundary rigidity and the geodesic X-ray transform in the normal gauge*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.1): as Scattering relation (strictly convex boundary, possibly trapped data)

### Geometric braid in a surface

Also: Braid; Loop of configurations; k-braid; Strand; Braid cobordism.  
An ordered k-braid in a surface Σ is a loop X=(x₁,…,x_k):S¹→Conf_k(Σ) in the ordered configuration space, x_i being its strands; unordered braids are loops in the unordered configuration space, equivalently sets of k loops whose graphs in S¹×Σ are pairwise disjoint. Free homotopy classes of unordered braids correspond to conjugacy classes in the surface braid group π₁ of the unordered configuration space.

Built on: Configuration space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricTopology §4.2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for GeometricTopology, after §4.2.8.  
Needed by 1 paper (not checked):

- [Dustin Connery-Grigg, *Hamiltonian Floer theory on surfaces: linking, positively transverse foliations and spectral invariants*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01274-0): as Braid in a surface (loop of configurations) (smooth free loops of configurations; contractible and trivial braids, braid homotopies and cobordisms)

### Geometric dimension of a group

Also: gd(G).  
The geometric dimension gd(G) of a group G is the least dimension of a CW complex that is a K(G,1), i.e. aspherical with fundamental group G (∞ if there is no finite-dimensional one). Always cd(G)≤gd(G), with equality except possibly when cd(G)=2 (Eilenberg–Ganea).

Built on: Cohomological dimension of a group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FinitenessAndDualityOfGroups §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FinitenessAndDualityOfGroups) (same).  
Needed by 1 paper (not checked):

- [Zachary Munro, *Random groups are not n-cubulated*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0031): as Geometric dimension of a group (groups with aspherical 2-complexes, gd=2)

### Geometric dual sphere

Also: Dual sphere; Transverse sphere.  
For a submanifold Σ^k of an n-manifold, a geometric dual is an embedded (n−k)-sphere G, usually framed, meeting Σ transversely in exactly one point. Examples are a 2-sphere dual to a surface in a 4-manifold or to a circle in a 3-manifold.

Built on: Transversality of smooth maps.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [FourManifolds §3.2 Smooth-ambient immersion data and the disk engine](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower).  
Status of the work: planned for FourManifolds, after §3.2.  
Needed by 1 paper (not checked):

- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Dual sphere (sphere in ∂M dual to a circle or surface; framed dual in int(N))

### Geometric genus of a normal surface singularity

Also: Geometric genus; p_g.  
For a normal complex surface singularity (V,0) and a resolution π:Ṽ→V of a sufficiently small (Stein) representative, the geometric genus is p_g=dim_C H¹(Ṽ,O_Ṽ)=dim_C(R¹π_*O_Ṽ)_0, which is finite and independent of the representative and the resolution. Singularities with p_g=0 are the rational ones.

Built on: Resolution of singularities; Complex analytic space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: several complex variables: microdifferential operators, Oka manifolds, bounded domains and singularities.  
Needed by 1 paper (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Geometric genus (isolated normal surface singularities; the case p_g=1)

### Geometric monodromy

Also: Monodromy diffeomorphism; Monodromy relative to the boundary; Milnor monodromy.  
For a smooth fibre bundle E→S¹ (or over a punctured disk, restricted to a loop around the puncture) with compact fibre F, the geometric monodromy is the diffeomorphism of a reference fibre obtained by transporting once around the loop (counterclockwise) along the horizontal lifts of a connection; it is well defined up to isotopy and conjugation by identifications of the fibre. If the bundle is trivialized near ∂F and the connection respects the trivialization, the monodromy is the identity near ∂F and defines a class in π₀Diff(F,∂F) up to conjugacy.

Built on: Diffeomorphism group; Mapping class group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [SurfaceBundlesAndMappingClassGroupsOfSpheres §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceBundlesAndMappingClassGroupsOfSpheres) (wider).  
Status of the work: defined in SurfaceBundlesAndMappingClassGroupsOfSpheres §5.2.  
Needed by 1 paper (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Monodromy relative to the boundary (Milnor fibration of an isolated surface singularity, rel the boundary trivialization; order of the class)

### Geometric realization of a simplicial space

Also: Geometric realization; Fat realization.  
For a simplicial space X, |X| is the quotient of ⊔_n X_n×Δ^n by (α*x,t)∼(x,α_*t) for all order-preserving α:[m]→[n], with the quotient topology. The fat realization imposes these relations only for injective α (faces).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableHomotopyKTheory §2.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (same).  
Needed by 1 paper (not checked):

- [Mohammed Abouzaid, Sylvain Courte, Stéphane Guillermou, Thomas Kragh, *Twisted generating functions and the nearby Lagrangian conjecture*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0052): as Geometric realization (simplicial spaces, both faces and degeneracies identified)

### Geometrically finite convergence group action

Also: Geometrically finite convergence action.  
A convergence action of a group on a compact metrizable space Y is geometrically finite if every point of Y is either a conical limit point or a bounded parabolic point. In the relative-hyperbolicity convention the maximal parabolic subgroups are moreover required to be finitely generated.

Built on: Convergence group action; Conical limit point; Bounded parabolic point.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FuchsianOrbifoldsPartII §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII); [FuchsianOrbifoldsPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII).  
Status of the work: in the new roadmap CoarseGeometryOfGroupsDictionary ([pull request #6372](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6372), open).  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Geometrically finite convergence action (relative-hyperbolicity convention, finitely generated parabolic stabilizers)

### GL(2,R)-action on strata of differentials

Also: SL(2,R) action on strata; PSL₂(R) action on quadratic differentials; Linear action on quadratic differentials.  
A matrix M∈GL⁺(2,R) acts on a translation or half-translation surface by postcomposing its flat charts with M acting R-linearly on C≅R²; for quadratic differentials −I acts trivially, so SL(2,R) acts through PSL(2,R). The action preserves each stratum and its components, and SL(2,R) preserves area.

Built on: Half-translation surface; Stratum of quadratic differentials.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MathematicalBilliards §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards); [MathematicalBilliards §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Linear action on quadratic differentials (SL₂(R) on strata of quadratic differentials)

### Globally generated line bundle

Also: Base-point-free line bundle; Line bundle generated by global sections.  
A holomorphic (or algebraic) line bundle L on X is globally generated (base-point-free) if for every x∈X some global section s∈H⁰(X,L) has s(x)≠0, i.e. the evaluation map H⁰(X,L)⊗O_X→L is surjective; the base locus is the common zero set of all global sections. A globally generated L with finite-dimensional H⁰ defines a holomorphic map X→ℙ(H⁰(X,L)^*).

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CanonicalModelsAndGonality §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality) (narrower).  
Status of the work: planned for ComplexManifolds, after §7.3.  
Needed by 1 paper (not checked):

- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Base-point-free line bundle (holomorphic line bundles on compact complex manifolds)

### Gorenstein variety

Also: Gorenstein scheme.  
A locally Noetherian scheme or variety is Gorenstein if all its local rings are Gorenstein, that is of finite injective dimension over themselves. For normal varieties this means Cohen–Macaulay with invertible canonical sheaf.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DeformationAndDerivedPatchingAlgebra §3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §0.18.  
Needed by 1 paper (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Gorenstein variety (normal finite-type complex varieties)
