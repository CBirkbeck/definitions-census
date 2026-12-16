# Geometry & topology: definitions 1401 to 1500 of 1633

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Separable subgroup

Also: Subgroup closed in the profinite topology; LERF; QCERF; Subgroup separability.  
A subgroup H of a group G is separable if it is closed in the profinite topology of G, equivalently H is the intersection of the finite-index subgroups of G containing it. G is LERF if all finitely generated subgroups are separable, and QCERF if all quasiconvex subgroups are.

Built on: Quasiconvex subgroup.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology).  
Status of the work: planned for a new roadmap: group theory: virtual and residual properties, polycyclic groups and the Tits alternative, separability and profinite rigidity, orderable groups and Hughes-free division rings.  
Needed by 1 paper (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Separable subgroup (general; QCERF for hyperbolic groups)

### Sheaf category with prescribed microsupport

Also: Sh_Λ(M).  
For a closed conic Λ⊂T*M (or Λ⊂S*M, replaced by the zero section union its positive cone), Sh_Λ(M) is the full subcategory of the derived category of sheaves on objects F with SS(F)⊂Λ.

Built on: Microsupport; Derived category of sheaves.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Sheaf category with prescribed microsupport (Λ⊂S*M closed, or a subset of T*M imposed literally)

### Sheaf of categories

Also: Stack of categories.  
A sheaf of dg or stable ∞-categories on a topological space is a presheaf of such categories (restriction functors for inclusions of opens) satisfying descent: for every open cover, the value on the union is the homotopy limit of the values on the Čech nerve. Sheafification is the left adjoint to the inclusion of sheaves into presheaves of categories.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Sheaf of categories (enhanced categories on T*M and S*M)

### Shortest path

Also: Minimizing geodesic; Length-minimizing curve; Shortest path in a metric space.  
In a (pseudo-)metric space X, a continuous curve γ:[a,b]→X is a shortest path (minimizing geodesic) if its length, the supremum of sums Σd(γ(t_(i−1)),γ(t_i)) over partitions, equals d(γ(a),γ(b)).

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HopfRinow §Metric geodesic-space API](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/HopfRinow) (narrower); [HopfRinow §Metric length-space API](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/HopfRinow) (narrower).  
Status of the work: planned for HopfRinow, after Layer 4.  
Needed by 1 paper (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Minimizing geodesic (curves for the contact Banach–Mazur pseudo-metric)

### Signed distance function

For a cooriented embedded hypersurface, the signed distance equals the Riemannian distance to it on one side and its negative on the other. On an injective normal tubular neighborhood it is the smooth normal coordinate with |∇d|=1; away from such a neighborhood smoothness need not hold.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [RiemannianManifoldsWithConvexBoundary §4.3 The normal exponential and signed distance of a hypersurface](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (narrower).  
Status of the work: defined in RiemannianManifoldsWithConvexBoundary §4.3.  
Needed by 1 paper (not checked):

- [Plamen Stefanov, Gunther Uhlmann, and András Vasy, *Local and global boundary rigidity and the geodesic X-ray transform in the normal gauge*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.1): as Signed distance function (local boundary and convex-foliation coordinates)

### Signed group element of a double point

Also: Double-point loop; Double-point label; Group element of a double point.  
For a generic immersion f:X^k→M^(2k) of a connected oriented manifold with a whisker, and a double point p=f(a)=f(b) with ordered sheets, its group element g_p∈π₁M is the image of a domain path from the basepoint to a followed by the reverse of one to b. Its sign ε_p=±1 compares the orientation of df(T_a)⊕df(T_b) with that of M. Swapping the sheets replaces (ε_p,g_p) by ((−1)^k ε_p,g_p⁻¹).

Built on: Generic immersion.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourManifolds §3.2 Smooth-ambient immersion data and the disk engine](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for FourManifolds, after §3.2.  
Needed by 1 paper (not checked):

- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Signed double-point loop (k=2 immersions and the k=3 Dax track; sheet order by θ)

### Simple multivector

Also: Simple k-vector; Decomposable k-vector; Unit simple k-vector.  
A k-vector ξ∈Λ_kℝ^N is simple (decomposable) if ξ=v₁∧⋯∧v_k for some vectors v_i. Nonzero simple k-vectors up to positive scaling correspond to oriented k-dimensional linear subspaces, and unit simple k-vectors (|ξ|=1 for the inner product induced by the Euclidean one) correspond bijectively to oriented k-planes; they orient the approximate tangent planes of rectifiable currents.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CalibratedGeometry §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry); [GeometricCurrents §G2.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents); [Varifolds §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds).  
Status of the work: planned for CalibratedGeometry, after §1.3.  
Needed by 1 paper (not checked):

- [Camillo De Lellis, Stefano Nardulli, Simone Steinbrüchel, *An Allard-type boundary regularity theorem for \(2d\) minimizing currents at smooth curves with arbitrary multiplicity*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00144-y): as Simple multivector (unit simple k-vectors orienting rectifiable currents)

### Simple Riemannian manifold

Also: Simple metric.  
In the standard strong convention, a compact Riemannian manifold with boundary is simple if the boundary is strictly convex and any two points are joined by a unique geodesic depending smoothly on its endpoints, with no conjugate points. A weaker unique-minimizer convention asks instead only that every pair have a unique minimizing geodesic, and must be stated when used.

Built on: Strictly convex boundary.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integral geometry and geometric tomography: star bodies and intersection bodies, Brascamp–Lieb data, smooth valuations and Crofton measures, and simple manifolds for geodesic X-ray transforms.  
Needed by 1 paper (not checked):

- [Plamen Stefanov, Gunther Uhlmann, and András Vasy, *Local and global boundary rigidity and the geodesic X-ray transform in the normal gauge*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.1): as Simple Riemannian manifold (strict convexity and unique minimizing geodesics as stated in the paper’s introduction)

### Simplicial complex of bounded degree

Also: Bounded-degree simplicial complex; Simplicial complex of bounded valence.  
A simplicial complex has degree at most B if every vertex is contained in at most B simplices. Counting incident simplices or incident edges gives equivalent notions up to changing B, since the simplices containing a vertex v are spanned by v and subsets of its neighbours.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricTopology, after §11.1.  
Needed by 1 paper (not checked):

- [Mikołaj Frączyk, Sebastian Hurtado, Jean Raimbault, *Topological complexity of arithmetic locally symmetric spaces*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01394-1): as Bounded-degree simplicial complex (counts all simplices containing a vertex)

### Singular foliation

Also: Stefan–Sussmann singular foliation; Smooth singular foliation; Regular leaf; Singular leaf.  
A (Stefan–Sussmann) singular foliation of a smooth n-manifold M is a partition into leaves, connected injectively immersed submanifolds of possibly varying dimension, such that each point x has a chart φ:V×W→M, V⊂R^k open, W⊂R^{n−k} open, k the dimension of the leaf through x, in which every leaf L satisfies L∩φ(V×W)=φ(V×ℓ_L) with ℓ_L={w: φ(0,w)∈L}. Leaves of maximal dimension are regular and the others singular; constant leaf dimension gives a foliation.

Built on: Foliation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [LieGroupoidsPoisson §G2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieGroupoidsPoisson) (narrower).  
Status of the work: planned for LieGroupoidsPoisson, after §G2.4.  
Needed by 1 paper (not checked):

- [Dustin Connery-Grigg, *Hamiltonian Floer theory on surfaces: linking, positively transverse foliations and spectral invariants*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01274-0): as Singular foliation (Stefan-Sussmann) (oriented singular foliations of surfaces with k-leaves, codimension)

### Singular foliation with prong singularities

Also: Singular foliation by n-prongs; Foliation with p-prong singularities; Transverse pair of singular foliations.  
A singular foliation with prong singularities on a surface S is a partition of S into leaves that is locally homeomorphic to the foliation of R² by horizontal lines near regular points. Near each singular point it is locally the standard n-prong foliation (n≥3), the level sets of Im(z^(n/2)) near 0. Two such foliations are transverse if near regular points they are locally the horizontal and vertical foliations, and near singular points they have the same prong singularity in alternating position. In the plane, leaves are properly embedded lines or n-prongs.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: pseudo-Anosov flows, bifoliated planes and lozenges.  
Needed by 1 paper (not checked):

- [Thomas Barthelmé, Steven Frankel, Kathryn Mann, *Orbit equivalences of pseudo-Anosov flows*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01332-1): as Singular foliation with prong singularities (planar version and transverse pairs, half-leaves as closed rays)

### Singular isotropic subset

Also: Singular isotropic.  
A closed subset of a contact (or symplectic) manifold is singular isotropic if it is subanalytic and admits a locally finite stratification by smooth isotropic submanifolds (tangent to the contact distribution, resp. isotropic for the symplectic form). In S*M the positive cone over a singular isotropic subset is stratumwise symplectically isotropic in T*M.

Built on: Subanalytic set; Stratification; Legendrian submanifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §5.3.  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Singular isotropic subset (in S*M and ∂∞X; stratification not required to be Whitney)

### Singular Kähler–Einstein metric

Also: Singular KE metric; Kähler–Einstein current.  
On a normal compact Kähler space X, a singular Kähler–Einstein metric is a closed positive (1,1)-current ω with locally bounded potentials whose restriction to the regular locus X_reg is a smooth Kähler metric satisfying Ric(ω)=λω for a real constant λ. No regularity at the singular set is required; equivalently ω solves a degenerate complex Monge–Ampère equation in the pluripotential sense.

Built on: Normal complex space; Kähler space; Positive current; Kähler potential; Kähler metric; Regular locus of a complex space; Ricci form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexComparisonPartII, after §C5.4.  
Needed by 1 paper (not checked):

- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Singular Kähler-Einstein metric (general λ, normal compact Kähler space)

### Singular point of a mean curvature flow

Also: Singular point of a flow; Spacetime singularity.  
For a smooth mean curvature flow on [0,T) with T its maximal time, a point x₀ is a singular point at time T if no spacetime neighbourhood of (x₀,T) admits a smooth (locally immersed) continuation of the evolving sheets through T, and a regular point otherwise. In the smooth setting singular points are detected by local blow-up of the second fundamental form.

Built on: Maximal smooth mean curvature flow.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mean curvature flow: smooth, Brakke and level set flows, self-similar solutions and singularities.  
Needed by 1 paper (not checked):

- [Jason D. Lotay, Felix Schulze, Gábor Székelyhidi, *Ancient solutions and translators of Lagrangian mean curvature flow*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-023-00143-5): as Singular point of a flow (immersed flows, local sheets)

### Singular set of a Sobolev map

Also: Sing(u); Regular set of a Sobolev map.  
For u∈W^{1,p}_loc(M,N), the regular set is the open set of points having a neighbourhood on which u agrees almost everywhere with a smooth map, and the singular set Sing(u) is its complement, a closed subset of M.

Built on: Sobolev space of maps into a manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SobolevMapsBetweenManifolds, after §10.4.  
Needed by 1 paper (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Singular set (W^{1,2} maps, smooth representatives)

### Slope on a torus

Also: Slope; Slope topology; QP¹ of slopes.  
A slope on a torus T is an isotopy class of unoriented essential simple closed curves, equivalently a primitive class of H₁(T;Z) up to sign. A basis (μ,λ) identifies slopes pμ+qλ with p/q∈QP¹=Q∪{∞}; slopes are given the subspace topology of RP¹ (lines in H₁(T;R)), so intervals of slopes may pass through ∞.

Built on: Simple closed curve.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricTopology §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [GeometricTopology §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same).  
Status of the work: planned for GeometricTopology, after §5.2.  
Needed by 1 paper (not checked):

- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Slope topology (circular topology from RP¹ on rational slopes, used for interiors)

### Small cancellation condition C'(λ)

Also: C'(1/6) condition; Metric small cancellation; Piece; C'(1/p) group; C'(1/6) complex.  
Let ⟨S|R⟩ be a presentation with R symmetrized (cyclically reduced relators, closed under cyclic permutation and inversion). A piece is a word that is a common prefix of two distinct elements of R; for 0<λ<1 the presentation satisfies C'(λ) if every piece w that is a prefix of r∈R has |w|<λ|r|. A C'(λ) group is one with a (finite) C'(λ) presentation, and the analogous condition on pieces between 2-cells defines C'(λ) 2-complexes.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorial group theory: Garside elements, automatic structures, Hopf properties and Boone–Higman embeddings.  
Needed by 1 paper (not checked):

- [Zachary Munro, *Random groups are not n-cubulated*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0031): as Small cancellation condition C'(λ) (λ=1/6 and 1/p; presentations and 2-complexes)

### Small profinite group

A profinite group is small if it has only finitely many open subgroups of index n for each n≥1, equivalently finitely many continuous homomorphisms to each finite group. Topologically finitely generated profinite groups are small, but not conversely.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ProfiniteProPGroups §Layer 3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/ProfiniteProPGroups); [ProfiniteArithmetic §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/ProfiniteArithmetic); [ArithmeticGaloisDuality §R02.4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisDuality).  
Status of the work: planned for ProfiniteProPGroups, after Layer 3.  
Needed by 1 paper (not checked):

- [Will Sawin, Melanie Matchett Wood, *Finite quotients of 3-manifold groups*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01262-4): as Small profinite group (general)

### Smooth ball

Also: Smoothly standard ball; Smooth n-disk.  
A compact smooth manifold with boundary (e.g. a compact smooth domain in R^n) is a smooth n-ball if it is diffeomorphic, as a manifold with boundary, to the closed unit ball B^n. This is stronger than being homeomorphic to B^n. For compact domains in R^4 bounded by a smooth 3-sphere, the difference is the open smooth four-dimensional Schoenflies problem.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [FourManifolds §3.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for GeometricTopology, after §2.2.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Smoothly standard ball (compact region in R^4 with smooth boundary M, diffeomorphic to B^4)

### Smooth boundary point of a convex set

Also: C¹ point; Regular boundary point; Smooth point.  
A boundary point ξ of a convex set with nonempty interior in R^n, or of a properly convex domain in RP^d, is smooth (regular, C¹) if exactly one supporting hyperplane passes through ξ, which is then written T_ξ∂Ω. This is a pointwise condition; the boundary is a C¹ hypersurface exactly when all its points are smooth.

Built on: Supporting hyperplane.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (four readings).  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Smooth boundary point (C¹ points of ∂Ω for properly convex Ω⊂RP^d)

### Smooth complex vector bundle

Also: Complex vector bundle; Complex line bundle.  
A smooth complex vector bundle of rank r over a smooth manifold B is a smooth real vector bundle E→B whose fibres are complex vector spaces and which admits local trivializations E|_U≅U×ℂ^r that are ℂ-linear on fibres, so its transition functions are smooth maps into GL_r(ℂ); equivalently a smooth real vector bundle with a fibrewise complex structure J, J²=−1. A complex line bundle has rank one.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothBundlesConnections §B2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (same).  
Needed by 1 paper (not checked):

- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Smooth complex vector bundle (general)

### Smooth divisor

Also: Smooth hypersurface; Smooth irreducible effective divisor.  
A smooth divisor in a complex manifold X is a closed connected complex submanifold of codimension one, regarded as a reduced effective divisor with multiplicity one; equivalently it is locally the zero set of a holomorphic function with nonvanishing differential.

Built on: Divisor on a complex manifold.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ComplexManifolds §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexManifolds).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Tristan C. Collins, Yang Li, *Complete Calabi–Yau metrics in the complement of two divisors*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0020): as Smooth divisor (general)

### Smooth family of Riemannian metrics

Also: Smooth path of metrics.  
A smooth family of Riemannian metrics on M parametrized by an interval I is a family g_t, t∈I, of Riemannian metrics such that (t,x)↦(g_t)_x is a smooth section of the pullback of the bundle of symmetric bilinear forms to I×M. At endpoints of a closed interval, smoothness is meant in the manifold-with-boundary sense.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RicciFlow §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (same).  
Needed by 1 paper (not checked):

- [Elia Bruè, Aaron Naber, Daniele Semola, *Fundamental groups and the Milnor conjecture*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.4): as Smooth family of Riemannian metrics (t∈[0,1])

### Smooth homotopy

Also: Smoothly homotopic maps; Diffeomorphism smoothly homotopic to the identity.  
Two smooth maps f,g:M→N are smoothly homotopic if there is a smooth map H:M×[0,1]→N with H(·,0)=f and H(·,1)=g; for manifolds without boundary, continuously homotopic smooth maps are smoothly homotopic by Whitney approximation. A diffeomorphism Φ is smoothly homotopic to the identity if such an H joins id to Φ; this is weaker than isotopy, where every H(·,t) is a diffeomorphism.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DifferentialGeometry §Layer 6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry); [StringOrientation §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StringOrientation); [DifferentialGeometry §Layer 10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry).  
Status of the work: planned for DifferentialGeometry, after §3.5.  
Needed by 1 paper (not checked):

- [Zhenhua Liu, *On a conjecture of Almgren: area-minimizing submanifolds with fractal singular sets*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.3): as Diffeomorphism smoothly homotopic to the identity (diffeomorphisms of a closed Riemannian manifold homotopic to id)

### Smooth map into a Fréchet space

Also: Bastiani smooth map; C^∞ map into a locally convex space.  
A map f:U→F from an open subset of a finite-dimensional (or locally convex) space into a Fréchet space is C¹ in the Bastiani sense if the directional derivative Df(x)v exists for all x,v and is jointly continuous in (x,v), and C^∞ if all iterated directional derivatives exist and are jointly continuous. For a normed target and finite-dimensional source this is ordinary infinite differentiability.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [SmoothBanachRepresentations §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SmoothBanachRepresentations) (narrower).  
Status of the work: planned for LocallyConvexDuality, after §2.1.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Smooth map (finite-dimensional source; Banach or Fréchet (smooth valuation) target)

### Smooth mapping space

Also: C^∞(M,N); Weak C^∞ topology; Whitney C^∞ topology.  
For smooth manifolds M,N (possibly with boundary), C^∞(M,N) carries the weak (compact-open) C^∞ topology, in which maps converge when in local charts all derivatives of every finite order converge uniformly on compact subsets; the strong (Whitney) topology controls derivatives on all of a noncompact M, and the two agree for compact M. Relative versions fix the germ of maps near the boundary or near another closed subset.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [CerfTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CerfTheory).  
Status of the work: planned for GeometricTopology, after §3.1.  
Needed by 1 paper (not checked):

- [Manuel Krannich, Alexander Kupers, *The Disc-structure space*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.25): as Smooth mapping space (weak C^∞ topology, with relative versions fixing a boundary germ)

### Smooth structure on a topological manifold

Also: Smoothing; Maximal smooth atlas; Isotopy of smooth structures.  
A smooth structure on a topological manifold M, possibly with boundary, is a maximal C^∞ atlas of charts compatible with its topology. Smooth structures σ and π are diffeomorphic if h^*π=σ for some homeomorphism h, and isotopic (rel V⊂M) if h can moreover be chosen topologically isotopic to the identity (rel V).

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §11.2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [GeometricTopology §11.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [FourManifolds §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for GeometricTopology, after §11.2.  
Needed by 1 paper (not checked):

- [Michelle Daher, Mark Powell, *Smoothing 3-manifolds in 5-manifolds*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01413-9): as Smooth structure on a topological manifold (topological 3-manifolds and smooth structures near boundaries of 4-manifolds)

### Smooth translation-invariant valuation

Also: Val^∞(V); Alesker smooth valuation on a vector space.  
A continuous translation-invariant valuation on V is smooth if it is a smooth vector for the GL(V)-representation on the Banach space Val(V). Equivalently (Alesker) φ(K)=c·vol(K)+∫_{nc(K)}ω for a translation-invariant smooth (n−1)-form ω on V×P₊(V*) and a constant c, nc(K) being the conormal cycle; Val^∞(V) carries the Gårding Fréchet topology.

Built on: Translation-invariant valuation; Smooth vector of a representation; Conormal cycle; Oriented projectivization.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for IntegralGeometryOfConvexBodies, after §3.3.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Smooth translation-invariant valuation (general, with its canonical extension to submanifolds with corners via the form representation)

### Smooth valuation on a manifold

Also: Alesker smooth valuation; V^∞(M).  
On a smooth n-manifold M, a smooth valuation is a functional on compact submanifolds with corners A of the form φ(A)=∫_{nc(A)}ω+∫_Aθ, where nc(A) is the conormal cycle in the cosphere bundle P₊(T*M), ω a smooth (n−1)-form on P₊(T*M) and θ a smooth n-form on M (forms twisted by the orientation bundle if M is not oriented). V^∞(M) carries the quotient Fréchet topology from the pairs (ω,θ).

Built on: Submanifold with corners; Conormal cycle; Oriented projectivization; Orientation bundle; Integration of differential forms.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integral geometry and geometric tomography: star bodies and intersection bodies, Brascamp–Lieb data, smooth valuations and Crofton measures, and simple manifolds for geodesic X-ray transforms.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Smooth valuation (general, on compact submanifolds with corners)

### Smoothing space TOP(n)/O(n)

Also: TOP(n)/O(n); Smoothing space.  
TOP(n)/O(n) denotes the homotopy fibre of BO(n)→BTOP(n) induced by the inclusion O(n)⊂TOP(n), rather than merely the set of cosets. In dimensions n≥5 smoothing theory (Kirby–Siebenmann) identifies concordance classes of smoothings of a topological n-manifold with homotopy classes of lifts of its tangent classifying map along BO(n)→BTOP(n).

Built on: Homeomorphism group TOP(n); Classifying space; Homotopy fibre.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourManifolds §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds); [FourManifolds §What GeometricTopology must provide](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for a new roadmap: algebraic topology: Goodwillie and orthogonal functor calculus, equivariant stable and global homotopy theory, GKM graphs and equivariant elliptic cohomology, and smoothing theory and pseudo-isotopy.  
Needed by 1 paper (not checked):

- [David Gabai, David Gay, Daniel Hartman, Vyacheslav Krushkal, Mark Powell, *Pseudo-isotopies of simply connected 4-manifolds*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10026): as Smoothing space (n=4, based homotopy fibre)

### Sobolev capacity

Also: p-capacity; 2-capacity; W^{1,p}-capacity; Variational capacity; Set of zero capacity.  
For 1≤p<∞ on a Riemannian manifold (M,g), or more generally a space with a measure and a gradient, the variational p-capacity of a compact K relative to an open U⊃K is inf{∫_U|∇φ|^p dμ: φ∈C_c^∞(U), φ≥1 on K}; the Sobolev capacity uses the full W^{1,p} norm instead. A closed set Σ has (locally) zero p-capacity if all its compact subsets have zero capacity, equivalently if on each relatively compact region there are cutoffs η_j vanishing near Σ, tending to 1 off Σ, with ∫|∇η_j|^p→0.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CapacityAndFinePotentialTheory §8.1 Sobolev capacity](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CapacityAndFinePotentialTheory) (narrower).  
Status of the work: planned for CapacityAndFinePotentialTheory, after §8.1.  
Needed by 1 paper (not checked):

- [Costante Bellettini, *Extensions of Schoen–Simon–Yau and Schoen–Simon theorems via iteration à la De Giorgi*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01317-0): as Sobolev capacity (p=2, intrinsic on an immersed hypersurface with its area measure; only the zero-capacity cutoff property of the singular set)

### Solenoidal tensor

Also: Divergence-free symmetric tensor; Solenoidal projection; Solenoidal decomposition.  
A symmetric tensor field h on a closed Riemannian manifold is solenoidal if D*h=0. Every S decomposes as S=Dp+h with h solenoidal, h unique and p unique modulo Ker D, by ellipticity of D*D; the solenoidal projection is the L²-orthogonal projection onto Ker D*.

Built on: Symmetrized covariant derivative; Symmetric tensor field.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IncompressibleFluids §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids) (narrower); [IncompressibleFluids §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids) (narrower).  
Status of the work: planned for a new roadmap: integral geometry and geometric tomography: star bodies and intersection bodies, Brascamp–Lieb data, smooth valuations and Crofton measures, and simple manifolds for geodesic X-ray transforms.  
Needed by 1 paper (not checked):

- [Tristan Humbert, *Katok’s entropy conjecture near real and complex hyperbolic metrics*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0023): as Solenoidal tensors and the solenoidal projection (smooth symmetric m-tensors, projection Π_(Ker D*))

### Space of functions with bounded derivatives

Also: C^k_b space; C^∞_b(M;E); Weighted space ρC^k_b.  
On a manifold of bounded geometry, typically a cylinder M=R_t×X with X compact, C^k_b(M), k∈N₀∪{∞}, consists of C^k functions all of whose derivatives of order at most k along ∂_t and smooth vector fields on X are bounded, normed by the sum of their suprema; bundle-valued versions use local trivializations of a bundle pulled back from X. For a positive weight ρ(t), e.g. e^{−αt} or (1+t)^{−α}, the weighted space is ρC^k_b={u: ρ^{−1}u∈C^k_b} with ‖u‖_{ρC^k_b}=‖ρ^{−1}u‖_{C^k_b}.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SymmetricHyperbolicSystems §Coefficient regularity](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricHyperbolicSystems) (narrower).  
Status of the work: planned for PseudodifferentialOperators, after §5.4.  
Needed by 1 paper (not checked):

- [Peter Hintz, *Horizons of some asymptotically stationary space-times*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0058): as Weighted space of functions with bounded derivatives (M=R×X with X compact and weights ρ(t); bundle-valued, and on R×Γ with values in the normal bundle)

### Space of projective length functions

Also: PL(Γ); Space of projective translation length functions.  
For a group Γ with set C of conjugacy classes, PL(Γ)⊂P(C)=(R^C∖0)/R_{>0} is the set of projective classes of nonzero translation length functions of minimal isometric actions of Γ on R-trees, with the quotient of the product topology. For finitely generated Γ it is compact (Culler–Morgan).

Built on: Translation length function; Minimal group action on an R-tree.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FreeGroupsAndLimitGroups, after §9.3.  
Needed by 1 paper (not checked):

- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as Space of projective length functions of minimal Gamma-trees (minimal actions on complete R-trees)

### Space of test forms

Also: Test-form space; D^k(N); Space of compactly supported smooth forms.  
For a smooth manifold N, D^k(N) is the space of compactly supported smooth k-forms with its locally convex inductive-limit topology over the Fréchet spaces of forms supported in compact sets K, whose seminorms are suprema over K of coordinate derivatives. A sequence converges iff the supports stay in a fixed compact set and all derivatives converge uniformly; continuous linear functionals on D^k(N) are the k-currents.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricCurrents §G1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (same); [ComplexKahlerGeometry §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (wider).  
Needed by 1 paper (not checked):

- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Generic regularity for minimizing hypersurfaces in dimensions $9$ and $10$*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.25): as Test-form space (smooth manifolds, closed or Euclidean)

### Spacelike gluing of initial data

Also: Corvino–Schoen gluing; Gluing of initial data across an annulus.  
Given solutions (g₁,k₁) and (g₂,k₂) of the constraint equations, e.g. data on a large ball and exterior Kerr data, a spacelike gluing is a solution (g̃,k̃) of the constraint equations of specified regularity that equals (g₁,k₁) on a given compact region and (g₂,k₂) outside a larger compact set. Existence, possibly after adjusting the target within a family such as Kerr, is the content of gluing theorems.

Built on: Vacuum Einstein constraint datum; Kerr metric; Asymptotically flat initial data set.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EinsteinConstraintEquations §10.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EinsteinConstraintEquations) (narrower); [EinsteinConstraintEquations §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EinsteinConstraintEquations) (narrower).  
Status of the work: planned for EinsteinConstraintEquations, after §10.3.  
Needed by 1 paper (not checked):

- [Stefanos Aretakis, Stefan Czimek, Igor Rodnianski, *The characteristic gluing problem for the Einstein equations and applications*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0030): as Spacelike gluing of initial data (vacuum, Kerr target, C^(m+2) across the transition region)

### Spacetime support of a Brakke flow

Also: Support of a Brakke flow.  
The spacetime support of a Brakke flow (μ_t)_(t∈I) is the closure in spacetime of the union over t of supp μ_t×{t}. Variants take the support of the spacetime measure μ_t⊗dt instead, and differ on whether the initial time slice is kept.

Built on: Brakke flow.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 1 paper (not checked):

- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Spacetime support (keeps the initial time slice)

### Spatial Schwarzschild metric

Also: Riemannian Schwarzschild metric; Schwarzschild manifold; Schwarzschild metric.  
For mass m>0 the spatial Schwarzschild metric is g_m=(1+m/(2|x|))⁴g_Eucl on R³∖{0}, often restricted to the exterior |x|≥m/2; it is the induced metric on a time-symmetric slice of the Schwarzschild spacetime in isotropic coordinates. It is scalar-flat, the coordinate sphere |x|=m/2 is a minimal horizon, and x↦(m²/4)x/|x|² is an isometry.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PositiveMass §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveMass) (wider); [PositiveMass §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveMass) (wider).  
Needed by 1 paper (not checked):

- [Michael Eichmair, Thomas Koerber, Jan Metzger, Felix Schulze, *Huisken–Yau-type uniqueness for area-constrained Willmore spheres*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0045): as Schwarzschild metric (m>0 on |x|>m/2, also as comparison metric in an exterior chart)

### Special Kähler manifold

Also: Affine special Kähler manifold.  
An (affine) special Kähler manifold is a Kähler manifold (M,ω,J) with a flat torsion-free symplectic connection ∇ such that d^∇J=0, i.e. (∇_XJ)Y=(∇_YJ)X. Projective special Kähler manifolds are a different notion.

Built on: Kähler manifold; Symplectic connection.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexKahlerGeometry, after §6.1.  
Needed by 1 paper (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Special Kähler manifold (complex dimension one)

### Special Lagrangian submanifold

Also: Special Lagrangian.  
In C^n with Ω=dz₁∧…∧dz_n, or in a Calabi–Yau n-fold, an oriented Lagrangian submanifold is special Lagrangian of phase θ₀ if Im(e^{−iθ₀}Ω)|_L=0, equivalently its Lagrangian angle is constantly θ₀; it is then calibrated by Re(e^{−iθ₀}Ω), hence volume minimizing and minimal, and static under mean curvature flow.

Built on: Lagrangian angle; Calibration; Calabi–Yau manifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CalibratedGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry) (same); [CalibratedGeometry §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry) (same); [CalibratedGeometry §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Jason D. Lotay, Felix Schulze, Gábor Székelyhidi, *Ancient solutions and translators of Lagrangian mean curvature flow*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-023-00143-5): as Special Lagrangian submanifold (immersed, componentwise constant phase in C^n)

### Specific enthalpy

For a barotropic fluid, specific enthalpy is a primitive h of p′(ρ)/ρ, defined up to an additive constant on the positive-density range. When p=Kρ^γ with γ>1, the normalization h(0)=0 gives h=Kγρ^(γ-1)/(γ-1)=c²/(γ-1).

Built on: Polytropic equation of state; Sound speed.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [CompressibleEulerEquationsPartII §1.3 Acoustical coordinates](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquationsPartII) (narrower).  
Status of the work: defined in CompressibleEulerEquationsPartII §1.3.  
Needed by 1 paper (not checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Specific enthalpy (positive-density polytropic Euler)

### Spectral density function

For a G-equivariant bounded operator A:ℓ²(G)^n→ℓ²(G)^m, its spectral density function is F_A(λ)=sup{dim_N(G) L : L⊂ℓ²(G)^n a Hilbert N(G)-submodule with ||A|_L||≤λ}, for λ≥0. Equivalently it is the von Neumann dimension of the image of the spectral projection of A*A for [0,λ²].

Built on: Von Neumann dimension.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VonNeumannAlgebras, after §V8.GroupApplications.  
Needed by 1 paper (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Spectral density function (general)

### Spectral index of a harmonic map

Also: Spectral index; ind_S(u).  
For a harmonic map u:(M,g)→S^k from a closed manifold, the spectral index ind_S(u) is the number, with multiplicity, of negative eigenvalues of the Schrödinger operator Δ_g−|du|²_g on functions (Δ_g≥0). For a free boundary harmonic map u:M→B^{k+1} it is the number of Steklov eigenvalues σ_j(|∂_νu|) strictly below 1, indexed from zero. It differs from the energy Morse index, which uses sections of u*TS^k.

Built on: Harmonic map; Variational eigenvalue of a Schrödinger operator; Steklov eigenvalue; Free boundary harmonic map; Dirichlet energy.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [RiemannianGeometry §R5c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry).  
Status of the work: planned for the new roadmap HarmonicMapsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Spectral index (sphere-valued harmonic maps on closed manifolds and free boundary harmonic maps into balls)

### Spherical harmonic

Also: Spherical harmonics; Spherical harmonic mode; l-mode projection.  
A spherical harmonic of degree l on S^(n−1) is the restriction of a harmonic homogeneous polynomial of degree l on R^n, equivalently an eigenfunction of the round Laplace–Beltrami operator with eigenvalue −l(l+n−2). L²(S^(n−1)) is the orthogonal direct sum of the degree-l spaces, and the l-mode of f is its orthogonal projection; on S² each space has dimension 2l+1 with basis Y^(lm), m=−l,…,l.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RiemannianGeometry §R8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (same); [RiemannianGeometry §R8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (same); [SpecialFunctionsHigherSpheres §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsHigherSpheres) (same); [SpecialFunctionsLegendre §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsLegendre) (narrower); [SpecialFunctionsLegendre §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsLegendre) (narrower).  
Needed by 1 paper (not checked):

- [Stefanos Aretakis, Stefan Czimek, Igor Rodnianski, *The characteristic gluing problem for the Einstein equations and applications*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0030): as Spherical harmonics (round S², projections onto l=0 and l=1)

### Spin diffeomorphism

Also: Spin-structure-preserving diffeomorphism.  
For spin manifolds (M,P_M) and (N,P_N), a spin diffeomorphism is an orientation-preserving diffeomorphism f:M→N together with an isomorphism P_M≅f*P_N of spin structures covering the induced map of oriented frame bundles. For connected M each f with f*P_N≅P_M has exactly two such lifts, differing by the deck involution.

Built on: Spin structure.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TangentialBordism §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TangentialBordism); [FourManifolds §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for SpinGeometry, after §4.4.  
Needed by 1 paper (not checked):

- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Spin diffeomorphism (closed spin 7-manifolds, metrics pulled back)

### Spinᶜ structure of a Heegaard generator

Also: s_z(x); Spinᶜ grading of Heegaard generators.  
For a pointed Heegaard diagram (Σ,α,β,z) of Y compatible with a self-indexing Morse function and gradient-like vector field v, and an intersection point x of T_α∩T_β, s_z(x)∈Spinᶜ(Y) is the homology class of the nowhere-zero vector field obtained from v by modifying it near the g flow lines through the points of x and the flow line through z. For two generators s_z(x)−s_z(y)=PD[ε(x,y)], ε(x,y) the 1-cycle of α-arcs from x to y and β-arcs back, and the Floer differential preserves s_z.

Built on: Spinᶜ structure; Heegaard diagram; Poincaré duality isomorphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeegaardFloer §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (same).  
Needed by 1 paper (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Spin-c grading of Heegaard generators (pointed diagrams of closed 3-manifolds)

### Spinᶜ structure of an intersection point

Also: s_w(x); Basepoint Spinᶜ map.  
In a pointed Heegaard diagram (Σ,α,β,w) of Y compatible with a self-indexing Morse function f and gradient-like vector field, an intersection point x∈T_α∩T_β gives g flow lines joining index-1 and index-2 critical points. s_w(x) is the Spinᶜ structure (Turaev's homology class of nonvanishing vector fields) obtained by modifying the gradient-like field in neighbourhoods of these flow lines and of the flow line through w joining the index-0 and index-3 critical points.

Built on: Heegaard diagram; Spinᶜ structure; Symmetric product of a surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeegaardFloer §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (same).  
Needed by 1 paper (not checked):

- [Ian Zemke, *The equivalence of lattice and Heegaard Floer homology*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0044): as Spin^c structure of an intersection point (pointed Heegaard diagrams of closed oriented 3-manifolds)

### Spinᶜ structure of an oriented plane field

Also: Canonical Spinᶜ structure of a contact structure; Contact Spin-c structure; s_ξ.  
On a closed oriented 3-manifold an oriented 2-plane field ξ (e.g. a cooriented contact structure) determines the Spinᶜ structure s_ξ, represented in Turaev's vector-field model by any nowhere-zero vector field positively transverse to ξ, and in the frame-bundle model by the spinor bundle C⊕ξ with ξ a complex line bundle via a compatible complex structure; c₁(s_ξ)=c₁(ξ).

Built on: Spinᶜ structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TaubesGromov §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TaubesGromov) (same).  
Needed by 1 paper (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Contact Spin-c structure (cooriented contact structures; s_ξ+PD(A) via the H² torsor action)

### Split generation

Also: Split generators; Split-generated category.  
A set G of objects of an A∞-category (or triangulated category) split-generates an object X if X is quasi-isomorphic to an object of the split closure Tw^π of the full subcategory on G, i.e. X is a direct summand of an iterated cone on shifts of objects of G; G split-generates the category if it split-generates every object. For a Fukaya category not containing all branes one asks this in the category with the additional brane adjoined.

Built on: Twisted complex; Fukaya category.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings).  
Needed by 1 paper (not checked):

- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Split generation (finite collection of Lagrangian branes split-generating the monotone Fukaya category)

### Split-closed derived category

Also: D^π(A); Derived Fukaya category; Split-closed triangulated envelope.  
For an A∞-category A, its split-closed derived category is D^π(A)=H⁰(Tw^π A), the degree-zero cohomology category of the idempotent completion of the A∞-category of twisted complexes. It is a K-linear triangulated idempotent-complete category, invariant under quasi-equivalence; for the Fukaya category it is the derived Fukaya category D^πF(M).

Built on: Twisted complex; A∞-category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DGAInfinity §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (same); [FukayaTheory §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower).  
Needed by 1 paper (not checked):

- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Derived Fukaya category (A=F(M,Λ))

### Splitting sphere

Also: Split link; Separating sphere of a link.  
For a link K=K_1⊔K_2 in S^n (more generally a link with a partition of its components), a splitting sphere is a smoothly embedded (n−1)-sphere Σ⊂S^n∖K such that K_1 and K_2 lie in different components of S^n∖Σ; K is split if a splitting sphere exists. Splitting spheres are compared up to isotopy in S^n∖K.

Built on: Link; Smooth isotopy.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [GeometricTopology §4.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [GeometricTopology §4.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology).  
Status of the work: planned for GeometricTopology, after §4.1.  
Needed by 1 paper (not checked):

- [Alison Tatsuoka, *Splitting 3-spheres for unknotted 2-spheres in \(S^{4}\)*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01420-w): as Splitting sphere (2-component links of 2-spheres in S⁴, splitting 3-spheres up to isotopy in the complement)

### Stability operator of a self-shrinker

Also: L-operator; Jacobi operator of a self-shrinker; Shrinker stability spectral bottom.  
For a self-shrinker Σ^n⊂R^(n+1) normalised by H⃗+x^⊥/2=0, the stability operator of Gaussian area is L=Δ−(1/2)⟨x^T,∇·⟩+|A|²+1/2, self-adjoint in L²(e^(−|x|²/4)dH^n). Its spectral bottom μ(Σ) is the infimum of ∫(|∇u|²−|A|²u²−u²/2)e^(−|x|²/4) over compactly supported smooth u with ∫u²e^(−|x|²/4)=1; it may be −∞ and need not be attained.

Built on: Self-shrinker for mean curvature flow; Second fundamental form; Gaussian area.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mean curvature flow: smooth, Brakke and level set flows, self-similar solutions and singularities.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Shrinker stability spectral bottom (bottom of the spectrum μ(Σ) of −L on smooth, possibly incomplete shrinkers)

### Stabilization of a generating family

Also: Quadratic stabilization.  
For a generating family f on U⊂M×R^N and a smooth family q(x) of nondegenerate quadratic forms on R^m, the stabilization is (f⊕q)(x,v,u)=f(x,v)+q(x)(u). Its fibre-critical set is Σ_f×{0} and it generates the same Legendrian; generating families are compared up to stabilization and fibrewise diffeomorphism.

Built on: Generating family.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CotangentLagrangian, after §3.0a.  
Needed by 1 paper (not checked):

- [Mohammed Abouzaid, Sylvain Courte, Stéphane Guillermou, Thomas Kragh, *Twisted generating functions and the nearby Lagrangian conjecture*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0052): as Quadratic stabilization (families of normalized quadratic forms Q_m)

### Stabilized ellipsoid embedding function

Also: Stabilised ellipsoid embedding function; Stabilized embedding capacity function; c_{X×C^N}.  
For a symplectic 4-manifold (X,ω) and N≥1, c_{X×C^N}(x)=inf{λ>0: E(1,x)×C^N embeds symplectically into (X×C^N, λω⊕ω₀)}, equivalently inf{λ: E(1/λ,x/λ)×C^N embeds into X×C^N}.

Built on: Ellipsoid embedding function; Symplectomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: symplectic and contact topology and Floer theory: symplectic capacities and ellipsoid embeddings, Legendrian links and exact Lagrangian fillings, monopole Floer homology.  
Needed by 1 paper (not checked):

- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Stabilised ellipsoid embedding function (symplectic 4-manifolds X, N≥1)

### Stable Allen–Cahn solution

Also: Variationally stable Allen–Cahn critical point.  
A critical point of the Allen–Cahn energy is variationally stable on a domain if its second variation is nonnegative on every compactly supported smooth scalar variation. Equivalently its Dirichlet variational Morse index is zero, with boundary conditions specified if a different variation space is used.

Built on: Allen–Cahn energy; Morse index of a quadratic form; Second variation of Allen–Cahn energy; Stationary Allen–Cahn equation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: phase transitions and free boundaries: Allen–Cahn, one-phase Bernoulli and blow-up limits.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Christos Mantoulidis, *Minimal surfaces and the Allen–Cahn equation on 3-manifolds: index, multiplicity, and curvature estimates*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.4): as Stable solution (stationary elliptic solutions on a Riemannian domain)

### Stable framing

Also: Stably framed manifold.  
A stable framing of a manifold M (or of a vector bundle E) is a vector-bundle isomorphism TM⊕ε^r≅ε^(n+r) for some r, considered up to stabilisation and homotopy of bundle isomorphisms.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HomotopySpheres §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres) (same); [HomotopySpheres §6B.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres) (narrower); [HomotopySpheres §4A.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres) (same).  
Needed by 1 paper (not checked):

- [Matthias Kreck, Yang Su, *Mapping class group of manifolds which look like 3-dimensional complete intersections*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0036): as Stable framing (stably framed #^g(S³×S³), determining a quadratic refinement)

### Stable h-cobordism space

Also: H^∞(M); Stable h-cobordism space of a point; H_∞.  
The stable h-cobordism space of a compact smooth manifold M is H^∞(M)=colim_k H(M×I^k) along the stabilization maps; for M a point it is colim_n H(D^n). By the stable parametrized h-cobordism theorem it is a loop space of the smooth Whitehead space, H^∞(M)≃ΩWh^Diff(M), and it deloops the stable pseudo-isotopy space.

Built on: h-cobordism space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic topology: Goodwillie and orthogonal functor calculus, equivariant stable and global homotopy theory, GKM graphs and equivariant elliptic cohomology, and smoothing theory and pseudo-isotopy.  
Needed by 1 paper (not checked):

- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Stable h-cobordism space of a point (M a point; paper's model colim_{k,l}H_k^l by functions C¹-close to quadratic forms with regular value 1)

### Stable harmonic map

Also: Weakly stable harmonic map.  
A (weakly) harmonic map is stable if its second variation of the Dirichlet energy is nonnegative on all admissible variations (compactly supported ones on noncompact domains), i.e. its energy Morse index is zero.

Built on: Harmonic map; Second variation of the Dirichlet energy; Morse index of a quadratic form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HarmonicMapsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Stable harmonic map (closed domains and R^m with compactly supported variations)

### Stable homeomorphism group

Also: TOP; STOP; Stable Euclidean homeomorphism group; Stabilization map TOP(n)→TOP(n+1).  
The stable homeomorphism group TOP is the colimit of the Euclidean homeomorphism groups TOP(n) along the stabilization maps TOP(n)→TOP(n+1), h↦h×id_R, with the colimit topology (for classifying spaces, BTOP=hocolim_n BTOP(n)); STOP is the colimit of the orientation-preserving subgroups STOP(n). The stabilization maps are compatible with O(n)→O(n+1) and induce BTOP(n)→BTOP and BSTOP(n)→BSTOP.

Built on: Homeomorphism group TOP(n); Classifying space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourManifolds §What GeometricTopology must provide](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds); [GeometricTopology §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [FourManifolds §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for a new roadmap: algebraic topology: Goodwillie and orthogonal functor calculus, equivariant stable and global homotopy theory, GKM graphs and equivariant elliptic cohomology, and smoothing theory and pseudo-isotopy.  
Needed by 1 paper (not checked):

- [Alexander Kupers, Oscar Randal-Williams, *On diffeomorphisms of even-dimensional discs*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1040): as Stable Euclidean homeomorphism group (TOP and STOP built from all homeomorphisms of R^d, direct-limit model); Stabilization map (the maps TOP(d)→TOP(d+1), O(d)→O(d+1), their oriented versions and the induced s:BSTOP(2n)→BSTOP)

### Stable isotopy

Also: Stably isotopic; Stable triviality of a pseudo-isotopy; Stabilization by S²×S².  
Diffeomorphisms or smooth pseudo-isotopies of a smooth 4-manifold M, first isotoped to be the identity on (the cylinder over) an interior ball, are stably isotopic if for some k≥0 their extensions by the identity over M#k(S²×S²) (resp. (M#k(S²×S²))×I) are smoothly isotopic, relative to the boundary (for pseudo-isotopies: rel bottom and lateral boundary). The preliminary straightening near the ball is needed for the extension to be defined.

Built on: Pseudo-isotopy; Connected sum; Smooth isotopy.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [FourManifolds §3.5 Smoothing, TOP charts and transversality](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower).  
Status of the work: defined in FourManifolds §3.5.  
Needed by 1 paper (not checked):

- [David Gabai, David Gay, Daniel Hartman, Vyacheslav Krushkal, Mark Powell, *Pseudo-isotopies of simply connected 4-manifolds*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10026): as Stable isotopy (pseudo-isotopies stably isotopic to the identity)

### Stable polarization

A stable polarization of a symplectic manifold X is a Lagrangian subbundle of TX⊕C^k for some k, up to stabilization and homotopy; equivalently, up to homotopy, a real vector bundle B with B⊗_R C≅TX⊕C^k as complex bundles for a compatible almost complex structure. It supplies the background grading and second Stiefel–Whitney data for Lagrangian branes.

Built on: Lagrangian Grassmannian.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SymplecticGeometry.  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Stable polarization (general)

### Stable tangent bundle

Also: Stable tangent class; τ^s_M.  
The stable tangent bundle of a smooth manifold M is the class of TM up to adding trivial bundles (TM⊕εᵏ∼TM⊕εᵏ⁺¹), represented by the composite M→BO(d)→BO=colim_n BO(n) of a classifying map of TM; for manifolds with boundary one uses the tangent bundle of M including its boundary fibres. The stable normal bundle is its stable inverse.

Built on: Classifying map of a bundle; Universal bundle.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HomotopySpheres §5.1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres); [TangentialBordism §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TangentialBordism); [FourManifolds §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for TangentialBordism, after §2.2.  
Needed by 1 paper (not checked):

- [Manuel Krannich, Alexander Kupers, *The Disc-structure space*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.25): as Stable tangent bundle (smooth manifolds, possibly with boundary)

### Stable unitary group

Also: U; Infinite unitary group; U=colim U(n).  
The stable unitary group U is the direct limit of the unitary groups U(n) under A↦A⊕1 (or diag(1,A)), with the direct-limit topology. It is a topological group whose homotopy groups are 2-periodic by complex Bott periodicity, π_k(U)=Z for k odd and 0 for k even.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [BordismFormalGroups §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (same).  
Status of the work: defined in BordismFormalGroups §6.2.  
Needed by 1 paper (not checked):

- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Stable unitary group (general)

### Stable varifold

Also: Stable stationary varifold; Stable minimal varifold.  
A stationary varifold V in an open set U of a Riemannian manifold is stable if its second variation of mass is nonnegative, d²/dt²|_(t=0)‖(φ_t)_#V‖(U)≥0, for the flow φ_t of every compactly supported smooth vector field on U. For a smooth minimal hypersurface this is the usual stability inequality, but the varifold notion also tests variations through the singular set.

Built on: Stationary varifold; Pushforward of a varifold; Stable minimal hypersurface.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricCurrents §G6.6.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents); [Varifolds §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds).  
Status of the work: planned for Varifolds, after §4.3.  
Needed by 1 paper (not checked):

- [Zhenhua Liu, *On a conjecture of Almgren: area-minimizing submanifolds with fractal singular sets*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.3): as Stable stationary varifold (varifolds of area-minimizing currents, stability under ambient flows)

### Stalk of a complex of sheaves

Also: Stalk functor.  
For F in the derived category of sheaves on M and x∈M, the stalk F_x is the derived filtered colimit of F(U) over open neighbourhoods U of x, i.e. x*F for the inclusion of the point; it defines an exact functor Sh(M)→Mod k.

Built on: Derived category of sheaves.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EnhancedDerivedSheaves §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves); [Hyperfunctions §3a.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Hyperfunctions); [TopologicalSheafCohomology §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalSheafCohomology).  
Status of the work: planned for TopologicalSheafCohomology, after §0.2.  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Stalk functor (k=Z)

### Standard bubble

Also: Standard multi-bubble; Standard (q-1)-bubble; Standard double bubble.  
For 2≤q≤n+2, the equal-volume standard bubble on S^n is the cluster of open Voronoi cells, within S^n, of q equidistant points of S^n. Standard bubbles on R^n are its stereographic projections from a pole in the q-th cell, which becomes the unbounded exterior cell, and standard bubbles on S^n are inverse stereographic images of Euclidean ones; for each admissible volume vector one exists and is unique up to isometry.

Built on: Cluster; Voronoi cell; Generalized sphere.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GaussianIsoperimetryAndClusters, after §4.2.  
Needed by 1 paper (not checked):

- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Standard bubble (R^n and S^n, all 2≤q≤n+2)

### Standard cap

Also: Surgery cap.  
A standard cap is a fixed smooth convex hypersurface in R^(n+1) bounding a domain diffeomorphic to a half-infinite solid cylinder, which coincides with the round cylinder S^(n−1)×[0,∞) of radius one outside a compact set. In surgery, rescaled copies replace the two ends of a cut neck.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [Poincare3D §6.1.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Poincare3D) (narrower).  
Status of the work: planned for a new roadmap: mean curvature flow: smooth, Brakke and level set flows, self-similar solutions and singularities.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Standard cap (the cap of the paper's surgery source, with its interpolation and curvature bounds)

### Star-shaped hypersurface

Also: Hypersurface transverse to the radial vector field; Boundary of a star-shaped domain.  
A star-shaped hypersurface in R^{2n} is a compact connected smooth hypersurface Y transverse to the radial vector field; it bounds a compact domain star-shaped about the origin and is the radial graph of a positive smooth function on S^{2n−1}. The standard Liouville form (1/2)Σ(x_idy_i−y_idx_i) restricts to a contact form on Y, the basic example of a hypersurface of restricted contact type.

Built on: Contact structure.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [ContactGeometry §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry).  
Status of the work: planned for ContactGeometry, after §4.3.  
Needed by 1 paper (not checked):

- [Dan Cristofaro-Gardiner, Umberto Hryniewicz, Michael Hutchings, Hui Liu, *Proof of Hofer-Wysocki-Zehnder’s two or infinity conjecture*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1072): as Star-shaped hypersurface (n=2, hypersurfaces in R⁴ with the restricted standard Liouville form)

### Stationary Allen–Cahn equation

Also: Allen–Cahn equation.  
For a potential W and ε>0, the stationary Allen–Cahn equation is ε²Δ_g u=W′(u), where Δ_g=div_g grad_g. A classical solution satisfies this pointwise; weak solutions satisfy the integrated equation against compactly supported test functions.

Built on: Double-well potential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: phase transitions and free boundaries: Allen–Cahn, one-phase Bernoulli and blow-up limits.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Christos Mantoulidis, *Minimal surfaces and the Allen–Cahn equation on 3-manifolds: index, multiplicity, and curvature estimates*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.4): as Allen–Cahn equation (smooth real solutions with |u|≤1 or |u|<1)

### Stationary harmonic map

Also: Stationary weakly harmonic map.  
A weakly harmonic map u∈W^{1,2}(M,N) is stationary if it is also critical for the energy under domain reparametrizations u∘Φ_t, Φ_t the flow of a compactly supported smooth vector field X; equivalently ∫_M(½|du|²div X−Σ_{i,j}⟨du(e_i),du(e_j)⟩⟨∇_{e_i}X,e_j⟩)dv_g=0 for all such X. Smooth harmonic maps are stationary.

Built on: Harmonic map; Dirichlet energy.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HarmonicMapsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Stationary harmonic map (W^{1,2} maps into closed N, domains closed manifolds or open sets of R^m)

### Stenzel metric

The Stenzel metric is the complete SO(n+1)-invariant Ricci-flat Kähler metric on the affine quadric {Σz_i²=1}⊂C^(n+1), which is diffeomorphic to T*S^n. With t=arcosh(Σ|z_i|²) it has a potential F(t) satisfying F′(t)=c(∫₀^t sinh^(n-1)s ds)^(1/n), c>0. Its holomorphic volume form is the residue of dz₀∧…∧dz_n/(Σz_i²-1).

Built on: Calabi–Yau manifold; Kähler potential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CalibratedGeometry, after §5.3.  
Needed by 1 paper (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Stenzel metric (general n, up to scale)

### Straightening of a measured foliation

Also: Geodesic straightening; Straightening map.  
On a complete hyperbolic surface X=H/Γ, straightening sends a measured foliation whose lifted leaves have two well-defined distinct ideal endpoints to a measured geodesic lamination. Each lifted leaf is replaced by the geodesic with the same endpoints, the resulting family is closed up and the transverse measure is transported, adding masses of leaves with equal endpoints. On compact surfaces this is Levitt's identification of measured foliations with measured laminations.

Built on: Measured foliation; Measured geodesic lamination; Horizontal trajectory of a quadratic differential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: pseudo-Anosov flows, bifoliated planes and lozenges.  
Needed by 1 paper (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Geodesic straightening (proper partial measured foliations of quadratic differentials on infinite-type surfaces)

### Stratified Lie algebra

Also: Stratification of a Lie algebra; Carnot algebra.  
A stratification of a finite-dimensional real Lie algebra g is a direct-sum decomposition g=V_1⊕…⊕V_s with [V_1,V_i]=V_{i+1} for 1≤i<s, [V_1,V_s]=0 and V_s≠0; then g is nilpotent of step s and generated by V_1, and the decomposition is a positive grading. A stratified Lie algebra is a Lie algebra with a chosen stratification.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NilpotentLieHeightsAndFiltrations, after §3.3.  
Needed by 1 paper (not checked):

- [Stefan Wenger, Robert Young, *Constructing Hölder maps to Carnot groups*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1007): as Stratification of a Lie algebra (general finite-dimensional real)

### Stratified space of a manifold with fibred corners

Also: Collapsing map c_φ; \hat M_φ; Blow-down of a manifold with fibred corners.  
For a manifold with fibred corners (M,φ), the associated stratified space \hat M_φ is the quotient of M collapsing the fibres of each φ_i:H_i→S_i to points, with quotient map c_φ:M→\hat M_φ. It is a smoothly stratified space with regular part M∖∂M and one singular stratum for each H_i (the image of the interior of S_i), of the same depth as M; conversely every smoothly stratified space arises from its resolution in this way (Albin–Leichtnam–Mazzeo–Piazza).

Built on: Iterated fibration structure; Thom–Mather stratified space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: global analysis on noncompact and singular manifolds: L² cohomology and L²-invariants, manifolds with fibred corners, and Atiyah–Patodi–Singer index theory.  
Needed by 1 paper (not checked):

- [Chris Kottke, Frédéric Rochon, *\(L^{2}\)-Cohomology of quasi-fibered boundary metrics*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01253-5): as Stratified space associated to a manifold with fibered corners (general; the quotient is smoothly stratified)

### Stratum of quadratic differentials

Also: Stratum; Q(κ); Q¹M_g(κ;ε).  
For a partition κ of 4g−4, the stratum QM_g(κ;ε) consists of pairs (X,q), X a closed genus-g Riemann surface up to isomorphism and q a nonzero holomorphic quadratic differential with zero orders κ, with ε=+1 when q is the square of an abelian differential and ε=−1 otherwise. Strata are complex orbifolds, with local period coordinates; Q¹ denotes the area-one locus, and strata may have several connected components.

Built on: Holomorphic quadratic differential; Abelian differential; Moduli space of Riemann surfaces; Oriented orbifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Stratum of quadratic differentials (holomorphic, unmarked, with sign ε; components in the period-coordinate topology)

### Strict contactomorphism

Also: α-strict contactomorphism; G_α.  
For a contact form α, a strict contactomorphism is a contactomorphism φ with φ*α=α; such maps form a subgroup, whose intersection with Cont_0 is often denoted G_α. A contact vector field preserves α exactly when its contact Hamiltonian is invariant under the Reeb flow of α.

Built on: Contactomorphism; Contactomorphism group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ContactGeometry §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (same); [ContactGeometry §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Strict contactomorphism (subgroup G_α of Cont_0 and its full preimage in the universal cover)

### Strict fundamental domain

For an action of G on a space X, a strict fundamental domain is a subset Q meeting every G-orbit in exactly one point. For cellular actions one takes Q a subcomplex, and then Q is isomorphic to Z/G.

Built on: Cellular action.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ReductiveGroups §From Tau Ceti](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups); [McKaySkewGroup §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/McKaySkewGroup); [AdelicAlgebraicGroups §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups).  
Status of the work: planned for a new roadmap: polyhedral, simplicial and cubical complexes and their links.  
Needed by 1 paper (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Strict fundamental domain (subcomplexes for cellular actions)

### Strict hyperbolization

Also: Strict hyperbolization procedure; Charney–Davis hyperbolization.  
A hyperbolization procedure is strict if its outputs are negatively curved, i.e. carry piecewise hyperbolic locally CAT(−1) metrics. Charney and Davis construct one as the fibred product of the folding of a foldable n-dimensional cube complex X with a hyperbolizing cube g:□^n_Γ→[0,1]^n (a compact hyperbolic n-manifold with right-angled corners obtained from an arithmetic lattice Γ), the output X_Γ carrying the piecewise hyperbolic length metric in which each preimage of an n-cube is isometric to □^n_Γ.

Built on: Hyperbolization procedure; Locally CAT(κ) space; Piecewise Riemannian metric; Hyperbolic metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: polyhedral, simplicial and cubical complexes and their links.  
Needed by 1 paper (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Strict hyperbolization (Charney–Davis construction with hyperbolizing cube, locally CAT(−1) output)

### Strictly convex domain

Also: Strictly convex set; Strict convexity.  
A convex set with nonempty interior in a real affine space, or a properly convex domain in RP^d, is strictly convex if its boundary contains no nondegenerate (projective) line segment; equivalently every boundary point is an extreme point of its closure. This is weaker than uniform convexity and says nothing about smoothness of the boundary.

Built on: Projective line segment; Extreme point; Properly convex domain.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MathematicalBilliards §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards).  
Status of the work: planned for ConvexAnalysisAndDuality, after §1.2.  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Strictly convex domain (properly convex domains in RP^d; non-strict means ∂Ω contains a nontrivial projective segment)

### Strictly convex function in the Hessian sense

Also: Strictly convex function.  
A C² function on a Riemannian manifold is strictly convex in the differential sense if Hess_g f(v,v)>0 for every nonzero tangent vector at every point of the specified domain. This pointwise positive-definite Hessian condition is stronger than strict Jensen convexity without a nondegeneracy requirement.

Built on: Levi-Civita connection.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [RiemannianManifoldsWithConvexBoundary §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary).  
Status of the work: planned for DifferentialGeometry, after §12.3.  
Needed by 1 paper (not checked):

- [Plamen Stefanov, Gunther Uhlmann, and András Vasy, *Local and global boundary rigidity and the geodesic X-ray transform in the normal gauge*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.1): as Strictly convex function (functions generating strictly convex foliations)

### Strip-like end

Also: Strip-like coordinates; Positive strip-like end; Negative strip-like end.  
For a Riemann surface S with boundary punctures, a positive (resp. negative) strip-like end at a puncture ζ is a proper holomorphic embedding of [0,∞)×[0,1] (resp. (−∞,0]×[0,1]) into S sending [0,∞)×{0,1} to ∂S and converging to ζ at the infinite end. For families of domains, e.g. over moduli of stable disks, the ends vary smoothly and are compatible with gluing of broken configurations.

Built on: Moduli space of stable disks.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FukayaTheory §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory); [HeegaardFloer §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer).  
Status of the work: planned for FukayaTheory, after §2.1.  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Strip-like end (boundary-punctured disks and their universal families)

### Strong Atiyah conjecture

Also: Atiyah conjecture for a group; Strong Atiyah property.  
A group G whose finite subgroups have bounded orders, with lcm(G) the least common multiple of those orders, satisfies the strong Atiyah conjecture (over Q or C) if for every m×n matrix A over the group ring QG (resp. CG) the von Neumann dimension of the kernel of A acting on ℓ²(G)^n lies in (1/lcm(G))Z. In particular the L²-Betti numbers of finite free G-CW-complexes then lie in (1/lcm(G))Z.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VonNeumannAlgebras, after Layer 8.  
Needed by 1 paper (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Strong Atiyah conjecture (groups with bounded orders of finite subgroups)

### Strongly positive form

Also: Strongly positive (p,p)-form; Strongly positive differential form.  
A real (p,p)-form on a complex n-manifold is strongly positive at a point if it is a nonnegative combination of forms (iα₁∧ᾱ₁)∧…∧(iα_p∧ᾱ_p) with α_j of type (1,0) at that point; it is (weakly) positive if its wedge with every strongly positive (n−p,n−p)-form is a nonnegative multiple of the volume form. For p∈{0,1,n−1,n} the two notions coincide.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexComparisonPartII §C5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (same).  
Needed by 1 paper (not checked):

- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Strongly positive differential form ((n−1,n−1) test forms)

### SU(2) monopole

Also: BPS monopole; Magnetic monopole; Bogomolny equation; Magnetic charge.  
An SU(2) (BPS) monopole on R³ is a pair (A,Φ) of a connection A on the trivial SU(2)-bundle and a Higgs field Φ, a section of the adjoint bundle, satisfying the Bogomolny equation F_A=⋆d_AΦ, with finite energy and |Φ|→1 at infinity. Its magnetic charge k is the degree of Φ/|Φ| from a large sphere to the unit sphere of su(2).

Built on: Connection on a vector bundle; Degree of a map; Gauge group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for YangMillsConnectionsAndCaloricGauge, after §6.4.  
Needed by 1 paper (not checked):

- [Chris Kottke, Frédéric Rochon, *\(L^{2}\)-Cohomology of quasi-fibered boundary metrics*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01253-5): as SU(2)-monopole on R^3 (SU(2) on R³ with charge k)

### Subanalytic set

A subset X of a real analytic manifold M is subanalytic if every point of M has a neighbourhood U such that X∩U is the image of a relatively compact semianalytic set (locally defined by finitely many analytic equalities and inequalities) under a proper real analytic map, equivalently a projection of a relatively compact semianalytic subset of M×R^k. Subanalytic sets form a Boolean algebra closed under closure and proper analytic images.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LogicAndDefinabilityInNumberTheory §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory); [LogicAndDefinabilityInNumberTheory §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory).  
Status of the work: planned for RealAnalyticGeometry, after §1.0a.  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Subanalytic set (subsets of manifolds and of their cotangent and cosphere bundles)

### Subcritical polarization

Also: Polarization with subcritical complement.  
A polarization of degree k of a closed symplectic manifold (Y,ω) with integral class is a Hermitian line bundle L with c₁(L)=k[ω] together with a section transverse to zero whose zero set Σ is a symplectic hypersurface, Poincaré dual to k[ω]. It is subcritical if Y∖Σ with the Weinstein structure induced by the section is a subcritical Weinstein manifold.

Built on: Hermitian vector bundle; First Chern class; Subcritical Weinstein manifold; Integral symplectic form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Liouville sectors, stops and partially wrapped Fukaya categories.  
Needed by 1 paper (not checked):

- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Subcritical polarization (degree one, and degree k with k[ω])

### Subcritical Weinstein manifold

Also: Subcritical Weinstein structure.  
A Weinstein manifold (W^{2n},λ,φ) is subcritical if every critical point of its exhausting Morse function φ has Morse index strictly less than n (indices are always at most n). Its skeleton is then a union of isotropic cells of dimension less than n.

Built on: Weinstein manifold; Morse index of a quadratic form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Liouville sectors, stops and partially wrapped Fukaya categories.  
Needed by 1 paper (not checked):

- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Subcritical Weinstein manifold (finite-type Weinstein manifolds)

### Support of a smooth valuation

Also: Compactly supported valuation; V_c^∞(M).  
The support of a smooth valuation φ on M is the complement of the largest open set U on which its restriction φ|_U vanishes; φ is compactly supported if its support is compact. The compactly supported smooth valuations form V_c^∞(M).

Built on: Smooth valuation on a manifold; Pullback of a smooth valuation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integral geometry and geometric tomography: star bodies and intersection bodies, Brascamp–Lieb data, smooth valuations and Crofton measures, and simple manifolds for geodesic X-ray transforms.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Compactly supported valuation (general)

### Supporting hyperplane

Also: Support hyperplane.  
A supporting hyperplane of a convex set C⊂R^n at x∈closure(C) is an affine hyperplane H through x such that C lies in one of the two closed half-spaces bounded by H (and C⊄H); every boundary point of a closed convex set with nonempty interior admits one. For a properly convex open Ω⊂RP^d, a supporting hyperplane at ξ∈∂Ω is a projective hyperplane through ξ disjoint from Ω, the same notion read in an affine chart containing closure(Ω).

Built on: Properly convex domain.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: in the new roadmap HigherTeichmullerTheoryDictionary ([pull request #6376](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6376), open).  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Supporting hyperplane (projective hyperplanes through ξ∈∂Ω disjoint from Ω)

### Supporting open book decomposition

Also: Open book supporting a contact structure; Compatible open book; Adapted open book.  
An open book (K,θ) of a closed oriented (2n+1)-manifold supports a cooriented contact structure ξ if ξ=ker α for a positive contact form α that restricts to a positive contact form on the binding K and whose differential dα restricts to a positive symplectic form on the interior of every page, orientations being those induced by the open book.

Built on: Open book decomposition.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §3.4.  
Needed by 1 paper (not checked):

- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Supporting open book (general dimension)

### Surface group

Also: Closed surface group.  
A surface group is a group isomorphic to the fundamental group of a closed connected orientable surface of genus g≥2; equivalently it has the presentation ⟨a₁,b₁,…,a_g,b_g | [a₁,b₁]⋯[a_g,b_g]=1⟩. Some authors also include genus one or non-orientable closed surfaces, which must then be stated.

Built on: Surface; Genus of a surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FreeGroupsAndLimitGroups §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups) (wider); [TeichmullerGeometry §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (same).  
Needed by 1 paper (not checked):

- [Jeremy Kahn, François Labourie, Shahar Mozes, *Surface groups in uniform lattices of some semi-simple groups*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a2): as Surface group (closed orientable genus g≥2, presentation form)

### Surface tension of a double-well potential

Also: Surface tension; Heteroclinic energy.  
For a nonnegative double-well potential W with wells a<b, the transition surface tension is σ_W=∫_a^b√(2W(s))ds. This is the normalization for the one-dimensional Allen–Cahn transition energy, assuming the integral is finite.

Built on: Allen–Cahn energy; Double-well potential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: phase transitions and free boundaries: Allen–Cahn, one-phase Bernoulli and blow-up limits.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Christos Mantoulidis, *Minimal surfaces and the Allen–Cahn equation on 3-manifolds: index, multiplicity, and curvature estimates*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.4): as Surface tension (a=-1, b=1, constant denoted h₀)

### Symmetric graph

Also: Rotational graph with spherical fibres.  
For a nonnegative function u on Ω⊂R^b, its spherical graph with fibre dimension m-1 is {(x,ξ)∈Ω×R^m:|ξ|=u(x)}. Where u is positive and smooth it is parametrized by (x,ω)↦(x,u(x)ω) for ω∈S^(m-1); zero-radius points require separate regular-locus analysis.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MinimalSurfaces, after §2.1.  
Needed by 1 paper (not checked):

- [Leon Simon, *Stable minimal hypersurfaces in ℝ^{N+1+ℓ} with singular set an arbitrary closed K⊂{0}×ℝ^ℓ*, Annals of Mathematics 197 (2023), no. 3](https://doi.org/10.4007/annals.2023.197.3.4): as Symmetric graph (base (x,y)∈R^n×R^ℓ, rotational ξ∈R^m)

### Symmetric minimal surface equation

Also: SME.  
For a positive function u on Ω⊂R^b, the symmetric minimal surface equation with fibre dimension m-1 is (δ_ij-u_i u_j/(1+|Du|²))u_ij-(m-1)/u=0. Equivalently div(Du/√(1+|Du|²))=(m-1)/(u√(1+|Du|²)); it is the zero-mean-curvature equation of the spherical graph.

Built on: Mean curvature; Symmetric graph.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MinimalSurfaces, after §2.1.  
Needed by 1 paper (not checked):

- [Leon Simon, *Stable minimal hypersurfaces in ℝ^{N+1+ℓ} with singular set an arbitrary closed K⊂{0}×ℝ^ℓ*, Annals of Mathematics 197 (2023), no. 3](https://doi.org/10.4007/annals.2023.197.3.4): as Symmetric minimal surface equation (b=n+ℓ, all base variables included)

### Symmetric product of a surface

Also: Sym^g(Σ); Symmetric product; Heegaard tori T_α, T_β.  
For a closed Riemann surface Σ and g≥1, Sym^g(Σ)=Σ^g/S_g is a smooth complex g-dimensional manifold, with local coordinates the elementary symmetric functions of local coordinates of the points. For a genus-g Heegaard diagram the products T_α=α₁×⋯×α_g and T_β=β₁×⋯×β_g map to totally real tori in Sym^g(Σ) whose intersection points generate Heegaard Floer complexes.

Built on: Heegaard diagram.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeegaardFloer §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (same).  
Needed by 1 paper (not checked):

- [Ian Zemke, *The equivalence of lattice and Heegaard Floer homology*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0044): as Symmetric product of a surface (with the Heegaard tori T_α, T_β)

### Symmetric tensor field

Also: Symmetric m-tensor; Section of S^mT*M; Symmetrization.  
A symmetric m-tensor field is a smooth section of S^mT*M, an m-linear form on each tangent space invariant under permutations of its arguments; Sym is the projection averaging over permutations. A metric induces a fibre inner product and an L²-product, with or without a factor 1/m!.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RicciFlow §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (narrower).  
Status of the work: planned for SmoothBundlesConnections, after §B2.2.  
Needed by 1 paper (not checked):

- [Tristan Humbert, *Katok’s entropy conjecture near real and complex hyperbolic metrics*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0023): as Symmetric tensor field (L²-product with factor 1/m!)

### Symmetrized covariant derivative

Also: Symmetric differential; D=Sym∘∇; Killing operator.  
For a Riemannian metric, D=Sym∘∇ maps symmetric m-tensor fields to symmetric (m+1)-tensor fields. Its formal L²-adjoint is D*=−tr∘∇, the negative of the divergence, up to factors depending on the inner product. For m=1, D(X^♭) is half the Lie derivative of the metric along X.

Built on: Symmetric tensor field; Trace on symmetric tensors; Levi-Civita connection; Divergence of a tensor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [RicciFlow §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (narrower); [EinsteinConstraintEquations §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EinsteinConstraintEquations) (narrower).  
Status of the work: planned for DifferentialGeometry, after §12.3.  
Needed by 1 paper (not checked):

- [Tristan Humbert, *Katok’s entropy conjecture near real and complex hyperbolic metrics*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0023): as Symmetrized covariant derivative and divergence (D and D* for the reference metric g₀)

### Symplectic action of a closed curve

Also: Action; A(γ).  
For a closed absolutely continuous curve γ in (R^{2n},ω_std), A(γ)=∫_γ λ for a primitive λ of ω_std, e.g. Σp_i dq_i; for closed curves this does not depend on the primitive. For piecewise linear curves the same formula applies.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DGFloer §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower).  
Status of the work: planned for DGFloer, after §6.5.  
Needed by 1 paper (not checked):

- [Pazit Haim-Kislev, Yaron Ostrover, *A counterexample to Viterbo’s conjecture*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.5): as Action of a closed curve (closed, piecewise linear or absolutely continuous curves)

### Symplectic connection

Also: Fedosov connection; Torsion-free symplectic connection.  
On a symplectic manifold (M,ω), a symplectic connection is a torsion-free affine connection ∇ on TM with ∇ω=0; it need not be compatible with any Riemannian metric. It is flat when its curvature R(X,Y)=∇_X∇_Y-∇_Y∇_X-∇_[X,Y] vanishes.

Built on: Riemann curvature tensor; Flat connection.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SmoothBundlesConnections, after §B3.3.  
Needed by 1 paper (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Flat torsion-free symplectic connection (flat case on a Kähler manifold, not preserving the metric)

### Symplectic deformation equivalence

Also: Symplectic deformation invariant; Deformation equivalent symplectic forms.  
Two symplectic forms ω₀,ω₁ on a closed manifold X are deformation equivalent if there is a diffeomorphism ψ such that ψ*ω₁ and ω₀ are joined by a smooth path of symplectic forms. A quantity attached to (X,ω) and to homology classes (transported along the identifications) is a symplectic deformation invariant if it is constant along such paths and natural under diffeomorphisms.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GromovWittenTheory, after §2.3.  
Needed by 1 paper (not checked):

- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Symplectic deformation invariant (invariants of symplectic Calabi–Yau threefolds and homology classes)
