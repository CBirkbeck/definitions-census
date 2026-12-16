# Geometry & topology: definitions 701 to 800 of 1633

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Contact isotopy

Also: Path of contactomorphisms; Contact Hamiltonian isotopy.  
A contact isotopy is a smooth family (φ_t)_{t∈[0,1]} of contactomorphisms, usually with φ_0=id and compactly supported uniformly in t. Its generating field X_t=(dφ_t/dt)∘φ_t^{−1} is a contact vector field, and for a contact form α the contact Hamiltonian H_t=α(X_t) determines the isotopy.

Built on: Contactomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §2.3.  
Needed by 1 paper (not checked):

- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Contact isotopy (coorientation-preserving, starting at id, compactly supported)

### Contactomorphism group

Also: Cont(M,ξ); Cont_0(M,ξ); Identity component of the contactomorphism group.  
Cont(M,ξ) is the group under composition of compactly supported coorientation-preserving contactomorphisms with the C^∞ topology; Cont_0(M,ξ) is its identity component, the time-one maps of compactly supported contact isotopies from the identity. Its universal cover consists of such isotopies up to homotopy with fixed endpoints.

Built on: Contact isotopy.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §2.3.  
Needed by 1 paper (not checked):

- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Contactomorphism group (Cont_0 with compact supports, and its universal cover)

### Continuation element

Also: Continuation morphism; Continuation map; Continuation class.  
For an exact Lagrangian isotopy L⇝L′ positive at infinity (a positive wrapping), the continuation element is a canonical degree-zero class c∈HF*(L′,L), defined by counting solutions of a moving-boundary Floer equation or equivalently by subdividing the isotopy and composing unit classes of nearby Floer groups identified by isotopy invariance. Multiplication by continuation elements gives the transition maps HF*(L,K)→HF*(L′,K) of wrapped Floer cohomology, and these elements become invertible in the wrapped Fukaya category.

Built on: Lagrangian Floer cochain complex; Positive Lagrangian isotopy.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeegaardFloer §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [FukayaTheory §9.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Continuation morphism (positive wrappings, unit-composition convention)

### Continuous family groupoid

Also: C^(∞,0) groupoid; Paterson groupoid; Longitudinally smooth groupoid.  
A continuous family groupoid is a locally compact Hausdorff topological groupoid G with a maximal atlas of charts Ω→R^n×G⁰ (Ω open in G), each an open embedding compatible with the source (or range) projection to G⁰, covering G, whose chart transitions and whose inversion and multiplication are C^(∞,0). Its s-fibres are then smooth n-manifolds varying continuously.

Built on: Topological groupoid; C^(∞,0) map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LieGroupoidsPoisson, after §G0.2.  
Needed by 1 paper (not checked):

- [Omar Mohsen, *Tangent groupoid and tangent cones in sub-Riemannian geometry*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0013): as Continuous family groupoid (charts commuting with s; C^(∞,0)(G) functions)

### Continuous metric on a non-archimedean line bundle

Also: Continuous non-archimedean metric; Continuous metric on L^an; Potential of a non-archimedean metric.  
A continuous metric ‖·‖ on the analytification L^an of a line bundle L assigns to each local section s on an open U⊂X_K^an a continuous function ‖s‖:U→[0,∞). It must be compatible with restriction, satisfy ‖fs‖=|f|‖s‖ for analytic functions f, and be positive where s does not vanish. Fixing a reference (e.g. model) metric, continuous metrics correspond to continuous functions φ via ‖·‖=‖·‖_ref e^(−φ).

Built on: Berkovich analytification; Model of a variety over a discrete valuation ring.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [TropicalAndBerkovichArithmetic §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower); [ArakelovGeometryAndAbelianHeightsPartII §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (narrower).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §6.1.  
Needed by 1 paper (not checked):

- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Continuous metric on a line bundle over a Berkovich space (line bundles on X_K^an, potentials relative to a model metric)

### Contraction to a round point

Also: Round-point extinction; Disappearance in a round point; Extinction in a round point.  
A mean curvature flow (or unit-regular Brakke flow) of compact hypersurfaces in R^(n+1) contracts to a round point at (x₀,T) if it is smooth for t<T and empty for t>T, its only singular point is (x₀,T), and every tangent flow there is the multiplicity-one shrinking round sphere. In the smooth setting this amounts to smooth convergence of the rescalings (T−t)^(−1/2)(M_t−x₀) to the sphere of radius √(2n) as t↑T.

Built on: Mean curvature flow; Tangent flow; Shrinking sphere under mean curvature flow; Regular point of a Brakke flow; Extinction time.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RiemannianGeometry §R4.9.6a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry).  
Status of the work: planned for a new roadmap: mean curvature flow: smooth, Brakke and level set flows, self-similar solutions and singularities.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Round-point extinction (compact hypersurfaces in R^4, one extinction event, every tangent flow a multiplicity-one round sphere)

### Convergence group action

Also: Convergence action; Convergence group.  
An action of a group Γ by homeomorphisms on a compact metrizable space Y with at least three points is a convergence action if the induced action on the space of triples of pairwise distinct points of Y is properly discontinuous. Equivalently, every sequence of distinct elements has a subsequence γ_n and points a,b∈Y with γ_n→a locally uniformly on Y∖{b} (Gehring–Martin, Tukia, Bowditch).

Built on: Cocompact group action.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap CoarseGeometryOfGroupsDictionary ([pull request #6372](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6372), open).  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Convergence action (discrete groups acting on compact metrizable spaces)

### Convex completion of a Liouville sector

Also: Convexification of a Liouville sector; Convex completion.  
For a Liouville sector X with boundary collar F×C_{Re≥0}, the convex completion is the Liouville manifold obtained, after an exact deformation making the Liouville form split near ∂X, by gluing the complementary half-plane piece F×C_{Re≤0} along the boundary and smoothing; for sectors with corners one uses compatible product collars. It is well defined up to Liouville deformation.

Built on: Liouville sector; Liouville manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Convex completion (sectors with corners via product collars and smoothing)

### Convex hull in projective space

Also: Projective convex hull; Convex hull in a properly convex domain.  
For a subset X of the closure of a properly convex domain Ω (or of any properly convex set), its convex hull is the convex hull of X computed in an affine chart containing closure(Ω); it does not depend on that chart, but does depend on the ambient properly convex set (equivalently on a lift to the sphere of rays). The closed hull is its closure, and the convex hull of X in Ω is its intersection with Ω.

Built on: Properly convex domain.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anosov representations, convex cocompact actions and properly convex projective domains.  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Projective convex hull (closed convex hull in a chart containing the closure of a properly convex ambient set, intersected with Ω)

### Convex hyperbolic manifold

Also: Hyperbolic manifold with convex boundary.  
A convex hyperbolic manifold is a quotient C/Γ of a convex subset C⊂H^d with nonempty interior by a discrete torsion-free subgroup Γ of Isom(H^d) preserving C; equivalently a hyperbolic manifold, possibly with boundary and corners, whose developing map is an isometric embedding onto a convex subset of H^d. It is a convex subset of the complete hyperbolic manifold H^d/Γ.

Built on: Hyperbolic space; Hyperbolic metric; (G,X)-structure; Developing map.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FuchsianOrbifoldsPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII) (narrower).  
Status of the work: planned for GeometricTopologyPartII, after §1.1.  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Convex hyperbolic manifold (Γ<SO_0(d,1); boundary faces and codimension-two corners totally geodesic)

### Convex hypersurface in a contact manifold

Also: Contact-convex hypersurface; Giroux convex hypersurface; Dividing set.  
A cooriented hypersurface H in a contact manifold (M,ξ) is convex if some contact vector field V is positively transverse to H. For a contact form α the dividing set is Γ={α(V)=0}⊂H, and H∖Γ splits into R_±={±α(V)>0}, which after normalizing α(V)=±1 carry Liouville forms α|_{R_±}.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §4.3.  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Convex hypersurface (compact hypersurfaces; positive and negative pieces as Liouville domains)

### Convex polyhedral cell

Also: Convex M_κ-polyhedral cell; Convex polytope in a model space; Face of a cell.  
A convex M_κ-polyhedral cell is the convex hull of a finite set of points of M_κ^n, contained in an open ball of radius D_κ/2 when κ>0. Its dimension is that of the smallest totally geodesic subspace containing it, and its faces are its intersections with totally geodesic hyperplanes having the cell on one side, together with the cell itself; vertices and edges are faces of dimension 0 and 1.

Built on: Model space of constant curvature; Totally geodesic submanifold; Face of a convex set.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: in the new roadmap PolyhedralAndCubicalComplexesDictionary ([pull request #6414](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6414), open).  
Needed by 1 paper (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Convex polyhedral cell (cells in M_k^n with faces, vertices and edges)

### Convex projective manifold

Also: Properly convex projective manifold; Convex real projective manifold.  
A real projective manifold, possibly with totally geodesic boundary and corners, is convex if its developing map is an embedding onto a convex subset of RP^d (or of the sphere of rays), and properly convex if that image is properly convex. A closed properly convex projective manifold is a quotient Γ\Ω of a properly convex domain by a discrete torsion-free group dividing it.

Built on: (G,X)-structure; Developing map; Properly convex domain; Divisible convex domain.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anosov representations, convex cocompact actions and properly convex projective domains.  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Convex projective manifold (possibly with totally geodesic boundary and corners; convex and properly convex)

### Conway sphere

Also: Essential Conway sphere; Four-punctured sphere.  
A Conway sphere for a link L⊂S³ is an embedded 2-sphere meeting L transversely in four points. It is essential if the associated four-punctured sphere in the link exterior is essential (incompressible and not boundary-parallel, with the chosen boundary-essential convention).

Built on: Essential surface in a 3-manifold; Boundary-parallel surface.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricTopology §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for GeometricTopology, after §8.3.  
Needed by 1 paper (not checked):

- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Essential Conway sphere (essential Conway spheres)

### Corepresenting object

Also: Corepresentative; Corepresentable functor.  
An object c of a (dg or A∞-enhanced) category C corepresents a functor F:C→Mod k (or to sets) if there is a natural isomorphism, in the enhanced setting a natural quasi-isomorphism, Hom_C(c,−)≃F; by the Yoneda lemma c is unique up to (quasi-)isomorphism.

Built on: Module category of an A-infinity category.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for DGAInfinity, after §2.4.  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Corepresenting object (stalk and microstalk functors on microsupport categories, with compact corepresentatives)

### Cosine transform

Also: Cosine transform on Grassmannians.  
For a Euclidean space V and 1≤k<dim V, the cosine transform of a function (or measure) f on Gr_k(V) is (C_kf)(E)=∫_{Gr_k(V)}|cos(E,F)|f(F)dF, where |cos(E,F)| is the absolute determinant of the orthogonal projection from F to E and dF is the O(V)-invariant probability measure. Normalizing constants vary and do not affect the image.

Built on: Grassmannian; Invariant probability measure on a homogeneous space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IntegralGeometryOfConvexBodies §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralGeometryOfConvexBodies) (narrower).  
Status of the work: planned for IntegralGeometryOfConvexBodies, after §4.2.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Cosine transform (continuous or smooth functions on Gr_k(V))

### Coxeter diagram

Also: Dynkin diagram; Coxeter graph; Coxeter–Dynkin diagram.  
For a Coxeter matrix (m_st)_{s,t∈S} (m_ss=1, m_st=m_ts∈{2,3,…,∞}), its Coxeter diagram is the labelled simple graph on S with an edge between s≠t iff m_st≥3, labelled m_st (label 3 usually omitted); it determines the Coxeter group W_S and the Artin group A_S. A subdiagram is the induced labelled subgraph on a subset of S.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RootSystems §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/RootSystems); [RootSystems §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/RootSystems); [LineSystemsAndSwitching §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LineSystemsAndSwitching).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Jingyin Huang, *Labeled four cycles and the \(K(\pi ,1)\)-conjecture for Artin groups*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01294-w): as Dynkin diagram (no label ∞ under the instance's standing convention)

### Crepant resolution

A resolution π:M→V of a normal Gorenstein (or Q-Gorenstein) variety is crepant if π*K_V≅K_M, extending the identification away from the exceptional locus. Equivalently, a local nonvanishing section of K_V pulls back to a holomorphic volume form without zeros or poles.

Built on: Resolution of singularities; Canonical bundle; Gorenstein variety.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [McKaySkewGroup §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/McKaySkewGroup); [PeriodsAndSpecialValues §PS.8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PeriodsAndSpecialValues); [StableReductionPartII §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII).  
Status of the work: planned for LogCalabiYauPairs, after §2.4.  
Needed by 1 paper (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Crepant resolution (normal Gorenstein varieties)

### Crofton measure

Also: Crofton formula.  
A Crofton formula represents a valuation φ on a manifold as φ(A)=∫_𝒢χ(A∩S)dm(S), integrating the Euler characteristic of intersections with the members S of a smooth family 𝒢 of submanifolds (affine flats, half-flats, spheres, balls) against a signed measure m, usually smooth, on its parameter space; m is a Crofton measure for φ. The integrand is used only off the parameters where A and S are not transverse.

Built on: Euler characteristic; Density on a manifold; Grassmannian of affine subspaces; Transverse intersection of submanifolds; Smooth valuation on a manifold.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [IntegralGeometryOfConvexBodies §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralGeometryOfConvexBodies); [IntegralGeometryOfConvexBodies §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralGeometryOfConvexBodies); [MeanWidthAndCauchyFormulas §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MeanWidthAndCauchyFormulas).  
Status of the work: planned for a new roadmap: integral geometry and geometric tomography: star bodies and intersection bodies, Brascamp–Lieb data, smooth valuations and Crofton measures, and simple manifolds for geodesic X-ray transforms.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Crofton formula (Euclidean balls, affine flats and affine half-flats with smooth signed measures plus a multiple of χ)

### Cross-cut trajectory

Also: Cross-cut; Divergent trajectory.  
A cross-cut trajectory of a quadratic differential on a Riemann surface X is a regular horizontal trajectory both of whose rays leave every compact subset of X.

Built on: Horizontal trajectory of a quadratic differential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §7.5.  
Needed by 1 paper (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Cross-cut trajectory (holomorphic differentials on infinite-type surfaces)

### Crossing change

Also: Crossing switch.  
A crossing change on a link diagram exchanges the over- and under-strand at one crossing; equivalently, in 3-space, it is a ±1 twist along a crossing disc meeting the link in two points, passing one strand through another inside a ball that meets the link in two unknotted arcs.

Built on: Knot diagram.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [GeometricTopology §4.10.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [GeometricTopology §4.2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same).  
Needed by 1 paper (not checked):

- [Mark Brittenham, Susan Hermiller, *Unknotting number is not additive under connected sum*, Annals of Mathematics 204 (2026), no. 2](https://doi.org/10.4007/annals.2026.204.2.7): as Crossing change (knots)

### Crowned hyperbolic surface

A crowned hyperbolic surface is obtained from a compact hyperbolic surface with geodesic boundary by attaching hyperbolic crowns isometrically along some of its boundary geodesics. Conventions differ on whether every end must be a crown and whether the remaining geodesic boundary components are kept; the result has finite area and is incomplete along any remaining geodesic boundary.

Built on: Hyperbolic crown; Surface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FuchsianOrbifoldsPartII, after §0.4.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Crowned hyperbolic surface (non-crowned boundary components removed; ends need not all be crowns)

### Cubical action

Also: Action on a cube complex; Action by cubical automorphisms; Action without hyperplane inversions.  
An action of a group G on a cube complex X is cubical if each element acts by an automorphism of the cube complex, a cellular homeomorphism mapping each cube isometrically onto a cube; these are isometries of the ℓ¹- and ℓ²-path metrics. It is without inversions if no element stabilizes a hyperplane while exchanging its two halfspaces; passing to the cubical subdivision removes inversions.

Built on: Cubical complex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: polyhedral, simplicial and cubical complexes and their links.  
Needed by 1 paper (not checked):

- [Zachary Munro, *Random groups are not n-cubulated*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0031): as Action on a cube complex (general cube complexes, inversions allowed)

### Curvature energy

Also: L² curvature energy; Finite energy.  
For a Riemannian manifold (X,g), its curvature energy is ∫_X|Rm_g|²dvol_g∈[0,∞], with the tensor norm induced by g; finite energy means this integral is finite. No pointwise decay is implied by the definition.

Built on: Riemann curvature tensor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RiemannianGeometry, after §R4.9.  
Needed by 1 paper (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Curvature energy (complete hyperkähler four-manifolds)

### Curvature operator on symmetric two-tensors

Also: R̊; Curvature action on symmetric 2-tensors.  
For a Riemannian manifold with curvature R and orthonormal frame (e_i), R̊ acts on symmetric two-tensors by (R̊S)(X,Y)=Σ_i S(R(e_i,X)Y,e_i), up to the sign convention for R, and S∘Ric denotes composition with the Ricci endomorphism. With these, the Lichnerowicz Laplacian is ∇*∇S+Ric∘S+S∘Ric−2R̊S.

Built on: Riemann curvature tensor; Symmetric tensor field; Ricci tensor; Rough Laplacian.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RicciFlow §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow).  
Status of the work: planned for RiemannianGeometry, after §R7.1–R7.8.  
Needed by 1 paper (not checked):

- [Tristan Humbert, *Katok’s entropy conjecture near real and complex hyperbolic metrics*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0023): as Curvature action on symmetric 2-tensors (R°(S)(X,Y)=−Σ_iS(R(e_i,X)Y,e_i), (S∘Ric)(X,Y)=Σ_iS(R(e_i,X)e_i,Y))

### Cusp of a hyperbolic manifold

Also: Cusp; Rank-two cusp; Torus cusp.  
A cusp of a complete hyperbolic manifold H^n/Γ is an end with a neighbourhood isometric to int(H)/Γ_ξ, for a horoball H centred at a parabolic fixed point ξ with stabiliser Γ_ξ, embedded in the manifold; cusps correspond to Γ-conjugacy classes of maximal parabolic subgroups. In dimension three a rank-two cusp has neighbourhoods homeomorphic to T²×(0,∞).

Built on: Horoball; Parabolic subgroup of a Kleinian group; Kleinian group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GeometricTopology §7.3 Finite-volume hyperbolic 3-manifolds](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [GeometricTopology §7.3.1 Cusp lattices, shapes and horoball patterns](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for GeometricTopology, after §7.3.1.  
Needed by 1 paper (not checked):

- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Cusp (rank-two cusps of hyperbolic 3-manifolds; rank-one cusps excluded)

### Cusp shape

Also: Euclidean similarity type of a cusp; Cusp modulus.  
The shape of a rank-two cusp of an orientable hyperbolic 3-manifold is the similarity class of its flat cross-section torus, independent of the horosphere chosen. With an oriented basis (v,w) of the translation lattice in C it is represented by τ=w/v in the upper half-plane modulo SL(2,Z); ignoring orientation also allows τ↦−τ̄.

Built on: Flat torus; Cusp of a hyperbolic manifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §7.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same).  
Needed by 1 paper (not checked):

- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Cusp shape (unmarked shapes modulo SL(2,Z))

### Cusp singularity of type (p,q)

Also: (p,q)-cusp; Ordinary cusp; x^p=y^q singularity.  
For coprime integers p,q≥1, a plane curve germ (C,0)⊂(C²,0) is a (p,q)-cusp if it is topologically equivalent (by a homeomorphism of pairs of neighbourhoods) to {x^p=y^q}; equivalently it is unibranch with the single Puiseux pair (p,q), and its link is the (p,q)-torus knot. For p>q it has a parametrisation t↦(t^q, t^p+higher-order terms); the ordinary cusp is (3,2), and p or q=1 gives a smooth germ.

Built on: Puiseux characteristic; Irreducible curve on a complex surface.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LogCalabiYauPairs §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs).  
Status of the work: planned for FormalLaurentPuiseux, after §5.3.  
Needed by 1 paper (not checked):

- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Cusp of type (p,q) (germs on complex surfaces up to topological equivalence)

### Cusp truncation

Also: Horocusp truncation; Compact core of a cusped manifold.  
Removing disjoint open horocusp neighbourhoods of some cusps of a finite-volume hyperbolic manifold leaves a manifold whose new boundary components are the horosphere quotients (tori in dimension three); removing all cusps gives a compact manifold. Its interior is diffeomorphic to the original manifold, and the result does not depend on the depth of the horocusps.

Built on: Horocusp.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings).  
Status of the work: planned for GeometricTopology, after §7.3.1.  
Needed by 1 paper (not checked):

- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Cusp truncation (finite-volume cusped hyperbolic 3-manifolds, partial truncation for Dehn filling)

### Cusp volume

Also: Maximal cusp volume; Volume of a horocusp.  
The volume of a horocusp is its Riemannian volume; for a rank-two horocusp in dimension three it equals half the Euclidean area of its boundary torus. The cusp volume of a cusp usually means the volume of its maximal horocusp.

Built on: Maximal horocusp; Flat torus.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §7.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same).  
Needed by 1 paper (not checked):

- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Cusp volume (per-cusp volume of the maximal horocusp)

### Cutting a surface along a multicurve

Also: Complementary subsurface; Surface cut along a multicurve; S∖γ.  
For a surface S and a multicurve γ=(γ_1,…,γ_k), the cut surface S∖γ is the compact surface obtained by removing an open regular neighbourhood of the γ_i, each γ_i contributing two boundary components. On a hyperbolic surface X one cuts along the geodesic representatives and takes the metric completion, obtaining a possibly disconnected compact hyperbolic surface with totally geodesic boundary whose boundary lengths are the ℓ_{γ_i}(X); this defines a map from T(S)/Stab(γ) to the product of the moduli spaces of the components with these boundary lengths.

Built on: Multicurve; Surface; Moduli space of hyperbolic surfaces; Hyperbolic length function.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ComplexCurveModuli §6.2 Hyperbolic collars and thick-core compactness](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexCurveModuli) (narrower); [GeometricTopology §1.7.2 Mapping class groups of compact surfaces and Dehn twists](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [MordellLawrenceVenkatesh §5.7 Annular neighbourhoods and cutting](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (narrower).  
Status of the work: planned for ComplexCurveModuli, after §6.2.  
Needed by 1 paper (not checked):

- [Francisco Arana–Herrera, Aaron Calderon, *The shapes of complementary subsurfaces to simple closed hyperbolic multi-geodesics*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01364-7): as Cutting a hyperbolic surface along a multi-geodesic (hyperbolic metric completion; the cut-and-glue map C_γ:T_g/Stab₀(γ)→M(S_g∖γ))

### Cyclic derivative

Also: Cyclic partial derivative.  
For an arrow a of a quiver Q, the cyclic derivative ∂_a is the continuous linear map on the closed span of cycles in k⟨⟨Q⟩⟩ sending a cycle a_1⋯a_d to Σ_(k: a_k=a) a_(k+1)⋯a_d a_1⋯a_(k−1): the path left after deleting one occurrence of a and reading cyclically from just after it. Non-cyclic paths go to 0. It is invariant under cyclic equivalence.

Built on: Completed path algebra; Trace space of an algebra.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ZigzagPreprojective §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZigzagPreprojective); [ZigzagPreprojective §From Tau Ceti](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZigzagPreprojective).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Cyclic derivative (general)

### Cyclic varifold

Also: Cyclic mod 2 varifold.  
An integral varifold V is cyclic (mod 2) if the rectifiable mod-2 flat chain [V] obtained by reducing its multiplicity mod 2 has ∂[V]=0; a Brakke flow is cyclic if almost every time slice is cyclic.

Built on: Integral varifold; Integral current modulo two; Flat chain.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for Varifolds, after §9.3.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0034): as Cyclic varifold (integral varifolds and Brakke flow time slices)

### Cylindrical capacity

Also: Upper capacity; Cylinder capacity.  
The cylindrical capacity of A is inf{πr²: A embeds symplectically into the cylinder Z(r)}, with the relative version on C^n using symplectomorphisms of C^n. It is a normalized capacity and the largest one.

Built on: Symplectic capacity; Symplectic cylinder; Symplectomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: symplectic and contact topology and Floer theory: symplectic capacities and ellipsoid embeddings, Legendrian links and exact Lagrangian fillings, monopole Floer homology.  
Needed by 1 paper (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Cylindrical capacity (relative version on open subsets of C^n)

### Cylindrical Heegaard Floer curve

Also: Heegaard Floer curve; HF curve; Lipshitz curve.  
For a pointed genus-g Heegaard diagram (Σ,α,β,z) and an admissible almost complex structure on Σ×[0,1]×R, a curve from generator x to y is a finite-energy holomorphic map u from a compact Riemann surface with boundary punctures, with boundary on (α×{1}×R)∪(β×{0}×R), whose projection to [0,1]×R is a g-fold branched cover, each α_i- and β_j-cylinder containing exactly one boundary arc near each end, and asymptotic to x×[0,1] and y×[0,1] at the two ends. By the tautological correspondence such curves correspond to Whitney disks in Sym^g(Σ); the hat differential uses curves whose projection to Σ avoids z.

Built on: Heegaard diagram; Finite-energy pseudoholomorphic curve; Whitney disk in Lagrangian Floer theory.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeegaardFloer §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (same).  
Needed by 1 paper (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Heegaard Floer curve (degree-k multisections of R×[0,1]×Σ, hat theory avoiding z)

### Cylindrical shrinking soliton

Also: Shrinking cylinder; Cylindrical shrinker; Generalized cylinder soliton.  
For 2≤ℓ≤n, the shrinking cylinder is S^ℓ×R^{n−ℓ} with the product of the round metric of radius √(2(ℓ−1)) (so Ric=g/2 on the sphere factor) and the flat metric, and potential f(θ,x)=|x|²/4+ℓ/2; it is a gradient shrinking Ricci soliton normalized by Ric+Hess f=g/2 and R+|∇f|²=f. More generally N×R^{n−ℓ} with N closed Einstein, Ric_N=g_N/2, and the same potential |x|²/4+ℓ/2; the associated self-similar Ricci flow is (−t)φ_t^*g for t<0.

Built on: Gradient Ricci soliton; Einstein manifold; Gaussian soliton.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Poincare3D §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Poincare3D); [SingularRicciFlows §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SingularRicciFlows); [Poincare3D §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Poincare3D).  
Status of the work: planned for RicciFlow, after §1.4.  
Needed by 1 paper (not checked):

- [Tobias Holck Colding, William P. Minicozzi II, *Singularities of Ricci flow and diffeomorphisms*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00157-1): as Shrinking cylinder (round S^ℓ×R^{n−ℓ}, 2≤ℓ≤n, and closed Einstein factors with Ric=g/2)

### Davis realization of a building

Also: Davis realisation; Davis complex; CAT(0) realisation of a building.  
For a building Δ of type (W,S), the Davis realisation is the geometric realisation of the poset of spherical residues of Δ ordered by inclusion; equivalently Δ×K/∼, where the Davis chamber K is the realisation of the poset of spherical subsets of S and (C,x)∼(D,x) when δ(C,D)∈W_{S(x)}, S(x) the set of mirrors containing x. For the thin building Δ=W it is the Davis complex Σ(W,S).

Built on: Building; Residue of a building.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Damian Osajda, Piotr Przytycki, *Coxeter groups are biautomatic*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01365-6): as Davis realisation of a building (buildings and the Davis complex of W)

### Dax homomorphism

Also: Absolute Dax invariant; dax.  
For a 4-manifold M and a neat arc u, dax_u:π₃M→Z[π₁M∖1] sends a∈π₃M to the Dax count of a two-parameter family of arcs with boundary fixed at u whose adjoint, capped by the constant family, represents a. It is a homomorphism, and when u is homotopic rel endpoints into ∂M it depends only on the boundary component and takes values in the involution-fixed subgroup.

Built on: Signed group element of a double point; Generic immersion.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SurfacesInFourManifolds, after §5.3.  
Needed by 1 paper (not checked):

- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Dax homomorphism (general; dax when u is boundary-parallel)

### Dax invariant

Also: Relative Dax invariant; Dax count; Dax difference invariant.  
For two homotopic neat embeddings K₀,K₁ of a disk (or arc) into a 4-manifold M with the same boundary, choose a homotopy H rel boundary and view it, by foliating the disk by arcs, as a generic two-parameter family of arcs whose track I²×D¹→I²×M has isolated double points. Dax(H)=Σ ε_y g_y over these double points (sheets ordered by the arc parameter), with the coefficient of 1 deleted, lies in Z[π₁M∖1]. Its class modulo dax(π₃M) depends only on (K₀,K₁) and is the relative Dax invariant.

Built on: Signed group element of a double point; Generic immersion; Neat embedding; Dax homomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SurfacesInFourManifolds, after §5.3.  
Needed by 1 paper (not checked):

- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Dax count (count of a chosen relative homotopy; half-disks and neat disks); Relative Dax invariant (relative invariant in Z[π∖1]^σ/dax(π₃M), half-disk variant)

### Day convolution

Also: Day convolution product; Day tensor product.  
For a small symmetric monoidal ∞-category (or ordinary symmetric monoidal category) C, the Day convolution of presheaves F,G:C^op→S is the left Kan extension of (a,b)↦F(a)×G(b) along ⊗:C^op×C^op→C^op, so that (F⊗G)(c)=colim_{c→a⊗b}F(a)×G(b). It makes PSh(C) a symmetric monoidal ∞-category with unit the presheaf represented by the monoidal unit, and the Yoneda embedding is symmetric monoidal.

Built on: Presheaf of spaces; Symmetric monoidal ∞-category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [DerivedDeRhamCohomology §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Manuel Krannich, Alexander Kupers, *The Disc-structure space*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.25): as Day convolution (presheaves of spaces on Disc_d, product induced by disjoint union)

### Decorated Teichmüller space

Also: Penner decorated Teichmüller space; Teichmüller space of ideal hyperbolic structures; T_S.  
For a surface with punctures or crowns, the decorated Teichmüller space is the space of hyperbolic structures of the prescribed type (finite area, geodesic boundary, crown ends) together with a choice of horocycle at each cusp, modulo pullback by homeomorphisms isotopic to the identity (fixing boundary and marked points). Forgetting the horocycles is a trivial R_{>0}^{#cusps}-bundle over the classical Teichmüller space.

Built on: Teichmüller space; Horosphere; Bordered surface with marked points; Hyperbolic crown.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §1.2.  
Needed by 1 paper (not checked):

- [Alexander B. Goncharov, Zhe Sun, *Exponential volumes of moduli spaces of hyperbolic surfaces*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01434-4): as Teichmüller space of a decorated surface (decorated surfaces with geodesic boundary and crowns; horocycle factor parametrised by areas)

### Definite triple of 2-forms

Also: Definite triple; Positive definite triple.  
On an oriented 4-dimensional real vector space V, a triple (ω₁,ω₂,ω₃) in Λ²V* is definite if it spans a maximal positive-definite subspace for the wedge pairing. Equivalently, for a positive volume form μ₀ the symmetric matrix q with ω_i∧ω_j=2q_ijμ₀ is positive definite. On an oriented 4-manifold a triple of 2-forms is definite if it is definite at every point.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Hongyi Liu, *A compactness theorem for hyperkähler 4-manifolds with boundary*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0037): as Definite triple (general)

### Degenerately stable minimal hypersurface

A closed minimal hypersurface is degenerately stable if its normal second-variation form is nonnegative and its Jacobi operator has nonzero kernel. If the definition is applied to the full two-sided double cover of a one-sided hypersurface, all normal variations on that cover are tested.

Built on: Jacobi operator of a minimal hypersurface; Minimal hypersurface; Stable minimal hypersurface; Two-sided double cover of a hypersurface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MinimalSurfaces, after §6.3.  
Needed by 1 paper (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Degenerately stable minimal hypersurface (two-sided closed hypersurfaces; full double-cover test for one-sided ones)

### Degeneration of Calabi–Yau manifolds

Also: Polarised degeneration of Calabi–Yau manifolds; Maximal degeneration; Large complex structure limit.  
A degeneration of n-dimensional Calabi–Yau manifolds is a holomorphic family X→D* of projective Calabi–Yau manifolds X_t over the punctured disc, meromorphic at 0 (base change of a smooth projective variety X_K over K=C((t))). It comes with a relatively ample line bundle L and a relative holomorphic volume form Ω restricting to volume forms Ω_t. If m is the dimension of the essential skeleton, ∫_(X_t)|Ω_t|²∼C|t|^(2κ)|log|t||^m as t→0 (Boucksom–Jonsson). The case m=n is a maximal (large complex structure) degeneration.

Built on: Calabi–Yau manifold; Holomorphic volume form; Essential skeleton.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §0.23.  
Needed by 1 paper (not checked):

- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Polarised degeneration of Calabi–Yau manifolds (polarised degenerations with Ω=Ω_t∧dt, intermediate case 1≤m≤n−1)

### Degree of a parabolic reduction

Also: Weighted degree; Degree of a reduction to a parabolic subgroup.  
Let P be a holomorphic principal H_C-bundle over a compact Riemann surface, H compact, s∈ih, P_s the parabolic subgroup {g: exp(ts)g exp(−ts) bounded as t→+∞}, and σ a holomorphic reduction of P to P_s. Choosing a compatible reduction to H with connection A and the induced section s_σ of the adjoint bundle, deg(σ,s)=(i/2π)∫_X B(s_σ,F_A) for an invariant bilinear form B. When s is dual to an integral character χ of P_s this is the degree of the line bundle associated to σ by χ, up to the normalization of B.

Built on: Parabolic subgroup; Reduction of structure group; Connection on a principal bundle; First Chern number; Principal bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.18a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Status of the work: in the new roadmap HigherTeichmullerTheoryDictionary ([pull request #6376](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6376), open).  
Needed by 1 paper (not checked):

- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Degree of a parabolic reduction (reductions of K_C-bundles to P_s, s∈ik, Killing-form pairing)

### Dehn twist

For a simple closed curve α in an oriented surface with an orientation-preserving parametrized annular neighbourhood N≅S¹×[0,1], the Dehn twist T_α is (θ,t)↦(θ+2πt,t) on N and the identity elsewhere. Its mapping class depends only on the isotopy class of α; the left/right convention is fixed by the orientation.

Built on: Simple closed curve; Mapping class group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MordellLawrenceVenkatesh §5.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (same); [GeometricTopology §1.7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (wider).  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Dehn twist (right twists)

### Delooping

Also: Delooping of a map.  
A delooping of a group-like H-space (or loop space) X is a pointed space BX with a weak equivalence X≃ΩBX compatible with the multiplications. A delooping of a map f:X→Y between delooped spaces is a pointed map BX→BY whose loop map corresponds to f under the chosen equivalences; such a delooping is extra data, not determined by f alone.

Built on: Classifying space of a topological monoid.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [StableHomotopyKTheory §5.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory).  
Status of the work: planned for StableHomotopyKTheory, after §4.10.  
Needed by 1 paper (not checked):

- [Mohammed Abouzaid, Sylvain Courte, Stéphane Guillermou, Thomas Kragh, *Twisted generating functions and the nearby Lagrangian conjecture*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0052): as Delooping (spaces and maps, with specified compatibility)

### Delta grading

Also: δ-grading; Diagonal grading; Collapsed grading.  
For a bigraded link homology the δ-grading is a fixed linear combination of the two gradings, constant along diagonals: on Khovanov homology δ=q−2h (or q/2−h), on knot Floer homology δ=A−M (or multiples such as 2M−2A), depending on sign and scaling conventions and up to a global shift. A link is homologically thin if its homology is supported in one δ-grading.

Built on: Khovanov homology; Knot Floer homology; Alexander grading; Heegaard Floer grading.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CombinatorialHeegaardFloer §3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer).  
Status of the work: planned for KhovanovHomology, after §3.4.  
Needed by 1 paper (not checked):

- [Nathan Dowlin, *A Spectral Sequence from Khovanov Homology to Knot Floer Homology*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1039): as Delta grading (δ=gr_q−2gr_h on Khovanov homology and δ=2M−2A on knot Floer homology)

### Density of a set at a point

Also: Lower density; Upper density; Lebesgue density.  
For a measurable set E in an n-dimensional Riemannian manifold (or R^n) and a point p, the lower and upper densities are Θ_*(E,p)=liminf_(r→0) vol(E∩B(p,r))/vol(B(p,r)) and Θ^*(E,p), the corresponding limsup; the density exists when they agree. Analogous densities of measures relative to s-dimensional Hausdorff normalization are used in geometric measure theory.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Varifolds §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (wider); [RealFunctionsDerivativesAndVariation §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealFunctionsDerivativesAndVariation) (narrower).  
Needed by 1 paper (not checked):

- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Lower density (lower volume density on R^n and S^n, applied to connected components of cells)

### Density on a manifold

Also: Density; Volume density; Smooth signed measure; Smooth measure.  
On a d-dimensional real vector space V a density is a function μ on bases with μ(v·A)=|det A|μ(v); they form a one-dimensional space Dens(V), equivalently the translation-invariant signed Lebesgue measures. A smooth density on a manifold is a smooth section of the density line bundle; it defines a signed Radon measure, locally a smooth function times Lebesgue measure, and the smooth signed measures are exactly these.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ComplexKahlerGeometry §5.1 Pointwise algebra, densities, bundle tests and distributions (K5a)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (same); [DifferentialGeometry §5.5a Densities, for every finite-dimensional real model.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry).  
Status of the work: planned for DifferentialGeometry, after §5.5a.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Density (linear densities and smooth sections of the density bundle); Smooth signed measure (smooth densities viewed as signed measures, possibly compactly supported)

### Derived automorphism space

Also: Homotopy automorphism space; hAut; Aut^h.  
For an object X of an ∞-category (or of a model category, via derived mapping spaces), its derived automorphism space Aut^h(X) is the union of the path components of the derived endomorphism space Map^h(X,X) consisting of equivalences; composition makes it a grouplike A∞-space, and its classifying space is the path component of X in the core (maximal ∞-groupoid) of the ∞-category. It generally differs from the group of strict automorphisms.

Built on: Derived mapping space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RefinedTraceMethodsPartII §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethodsPartII).  
Status of the work: planned for InfinityCategoryFoundations, after §10.1.  
Needed by 1 paper (not checked):

- [Manuel Krannich, Alexander Kupers, *The Disc-structure space*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.25): as Derived automorphism space (derived automorphisms of the little discs operad E_d among operads)

### Derived category of sheaves

Also: Derived sheaf category; Sh(M).  
For a topological space M and a ring k, Sh(M;k) is the (dg-enhanced or stable ∞-) unbounded derived category of sheaves of k-modules on M: complexes of sheaves with quasi-isomorphisms inverted, equivalently presheaves of complexes satisfying homotopy descent. No boundedness or constructibility is imposed.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnhancedDerivedSheaves §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (wider); [EnhancedDerivedSheaves §E1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (wider).  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Derived sheaf category (k=Z, manifolds, unbounded)

### Derived mapping space

Also: Homotopy function complex; Map^h; Mapping space in an ∞-category.  
For objects X,Y of a category with weak equivalences (e.g. a model category), the derived mapping space Map^h(X,Y) is the mapping space between their images in the ∞-category (or Dwyer–Kan simplicial localization) obtained by inverting the weak equivalences; in a simplicial model category it is Map(QX,RY) for a cofibrant replacement QX and a fibrant replacement RY, well defined up to weak equivalence. Its π₀ is the set of morphisms X→Y in the homotopy category.

Built on: ∞-category of spaces.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same).  
Needed by 1 paper (not checked):

- [Manuel Krannich, Alexander Kupers, *The Disc-structure space*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.25): as Derived mapping space (presheaves/modules with objectwise and operads with aritywise weak equivalences)

### Determinant line of a Spinᶜ structure

Also: Determinant line bundle.  
For a Spinᶜ structure with principal bundle P, its determinant line is the associated complex line for the character Spinᶜ(n)→U(1), [a,z]↦z². The characteristic class c₁(s) is the first Chern class of this line.

Built on: First Chern class; Spinᶜ structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SeibergWittenTheory §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (narrower); [FourManifolds §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (same).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Determinant line bundle (three-manifolds and four-dimensional cobordisms)

### Developing map

Also: dev; Developing map of a (G,X)-structure.  
For a (G,X)-manifold M with universal cover M̃, the developing map dev:M̃→X is the local diffeomorphism obtained by analytic continuation of a chart along paths. It is unique up to post-composition by an element of G and is equivariant for the holonomy representation.

Built on: (G,X)-structure.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [Yamabe §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Yamabe) (narrower).  
Status of the work: defined in Yamabe §0.6.  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Developing map (general; existence and path-independence on the universal cover)

### Diffeological smoothness

Also: Diffeologically smooth map; Smooth dependence on parameters.  
A map between spaces of smooth objects (such as contact forms, diffeomorphisms, functions) is diffeologically smooth if it sends every smooth finite-dimensional family {x_t}, t∈U⊂R^k open, to a smooth family. This is smoothness for the diffeologies whose plots are such smooth families.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StringOrientation §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StringOrientation) (same).  
Needed by 1 paper (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Diffeological smoothness (maps from contact forms to triples (φ,T,h))

### Differentiable Q-valued map

Also: Almgren-differentiable Q-valued map; C^{1,α} Q-valued function; Differential of a multiple-valued function.  
A Q-valued map u:Ω→A_Q(R^m), Ω⊂R^n, with u(x)=Σ_j[[u_j(x)]], is differentiable at x if there are linear maps L_1,…,L_Q:R^n→R^m with G(u(x+h),Σ_j[[u_j(x)+L_jh]])=o(|h|); the differential is the unordered collection of the L_j, matched with the values. It is C¹ (resp. C^{1,α}) if it is differentiable everywhere and the first jet x↦Σ_j[[(u_j(x),L_j(x))]] is continuous (resp. locally α-Hölder for the metric G).

Built on: Unordered Q-tuple; Hölder space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Differentiable Q-valued function (scalar values, classical unordered sense allowing different linear parts at coinciding values; C^{1,α} version)

### Dir-minimizing Q-valued map

Also: Dirichlet minimizer; Dir-minimizing map; Dir-minimizer.  
A map u∈W^(1,2)(Ω,A_Q(R^n)) is Dir-minimizing if Dir(u,Ω′)≤Dir(v,Ω′) for every Lipschitz Ω′⋐Ω and every v∈W^(1,2)(Ω′,A_Q(R^n)) with the same trace on ∂Ω′, equivalently v=u outside a compact subset of Ω. The same definition applies to other spaces of Q-points, e.g. the special Q-points of the mod-p theory, where competitors may pass through the identified collapsed values.

Built on: Q-valued Sobolev map; Unordered Q-tuple.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Camillo De Lellis, Jonas Hirsch, Andrea Marchese, Luca Spolaor, Salvatore Stuvard, *Fine structure of the singular set of area-minimizing hypersurfaces modulo $p$*, Acta Mathematica 237 (2026), no. 1](https://doi.org/10.4310/acta.2026.v237.n1.a1): as Dirichlet minimizer (special Q-valued maps of the mod-p theory, real target)

### Directed geodesic

Also: Geodesic of an asymmetric metric; Directed Thurston geodesic.  
In a space with an asymmetric metric d (triangle inequality and d(x,y)=0 iff x=y, not necessarily symmetric), a directed geodesic is a path γ:I→X with d(γ(s),γ(t))=t−s for all s≤t in I. It is a ray when I=[a,∞) and a line when I=R; other parametrizations, such as the multiplicative stretch parameter, must be stated.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HopfRinow §Layer 4: corollaries and downstream theory](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/HopfRinow) (narrower).  
Status of the work: planned for a new roadmap: topology of continua and surfaces: continuum theory, surfaces of infinite type, and asymmetric metrics with Thurston's Lipschitz metric.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Directed geodesic (Thurston metric, arclength and multiplicative parametrizations)

### Dirichlet eigenvalue of the Laplacian

Also: First Dirichlet eigenvalue; Principal Dirichlet eigenvalue; Principal frequency; λ(V).  
For a nonempty open subset V of a Riemannian manifold, the k-th Dirichlet eigenvalue is λ_k(V)=inf_F sup_{u∈F∖0} ∫_V|∇u|²/∫_V u² over k-dimensional subspaces F of H¹₀(V), the closure of C_c^∞(V) in W^{1,2}; the first one λ(V)=λ_1(V) is the infimum of the Rayleigh quotient and the bottom of the spectrum of the Friedrichs extension of −Δ with Dirichlet boundary conditions. Conventions: −Δ≥0, indexing from 1, and λ(∅)=+∞.

Built on: Rough Laplacian; Sobolev space of sections.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RiemannianGeometry §R5c. Schrödinger operators on compact manifolds: spectrum, principal eigenfunction and Dirichlet problem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower).  
Status of the work: planned for SchrodingerOperatorsAndSpectralTypes, after §3.4.  
Needed by 1 paper (not checked):

- [Ian Fleschler, Xavier Tolsa, Michele Villa, *Carleson’s \(\varepsilon ^{2}\) conjecture in higher dimensions*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01337-w): as First Dirichlet eigenvalue (first eigenvalue on open subsets of the round sphere S^n, λ(∅)=+∞)

### Dirichlet space

Also: Dirichlet class.  
The holomorphic Dirichlet space on the unit disk consists of holomorphic functions f for which |f(0)|²+∫_D|f′|²dxdy is finite. The integral alone is a seminorm with constants in its kernel; specifying the basepoint value gives the full norm.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: the universal Teichmüller space, the Weil–Petersson class and the universal Liouville action.  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Dirichlet space (holomorphic logarithm of a Riemann-map derivative)

### Dirichlet-to-Neumann operator

Also: Dirichlet-to-Neumann map; Steklov operator; Voltage-to-current map.  
For a compact Riemannian manifold (N,g) with smooth nonempty boundary, the Dirichlet-to-Neumann operator sends φ∈C^∞(∂N) to ∂_νû|_{∂N}, where û is the harmonic extension of φ (Δ_gû=0 in N, û=φ on ∂N) and ν is the outward unit normal. It is a nonnegative self-adjoint first-order elliptic pseudodifferential operator on L²(∂N) whose kernel consists of the boundary values of locally constant functions.

Built on: Harmonic extension.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: spectral geometry of the Laplacian: the Steklov problem, isospectrality, extremal eigenvalues and nodal sets.  
Needed by 1 paper (not checked):

- [Mikhail Karpukhin, Daniel Stern, *From Steklov to Laplace: free boundary minimal surfaces with many boundary components*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0041): as Dirichlet-to-Neumann operator (compact Riemannian surfaces with boundary)

### Disk bundle of a vector bundle

Also: Disk bundle; D²-bundle over S² with Euler number e; Oriented plane bundle over a surface.  
For a real vector bundle E→B with a fibre metric, its disk bundle is the subspace of vectors of norm at most one; its isomorphism type does not depend on the metric. An oriented plane bundle over a closed oriented surface is determined by its Euler number e, and its disk bundle is a compact oriented 4-manifold in which the zero section has self-intersection e; over S² the boundary is a lens space L(|e|,1) up to orientation (S³ for e=±1, S¹×S² for e=0).

Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings).  
Needed by 1 paper (not checked):

- [Ian Zemke, *The equivalence of lattice and Heegaard Floer homology*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0044): as Disk bundle over the 2-sphere (oriented D²-bundles over S² with Euler number e)

### Distributional inequality

A real distribution T is nonpositive if T(φ)≤0 for every nonnegative compactly supported smooth test function φ. Inequalities between distributions are defined by applying this criterion to their difference.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [FiniteVolumeSchemesAndHyperbolicSystems §Layer 2: the Lax–Wendroff theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteVolumeSchemesAndHyperbolicSystems) (narrower); [HamiltonJacobiAndConservationLaws §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HamiltonJacobiAndConservationLaws) (narrower); [HyperbolicSystemsOfConservationLaws §1.3 Entropy solutions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicSystemsOfConservationLaws) (narrower).  
Status of the work: defined in FiniteVolumeSchemesAndHyperbolicSystems (Layer 2).  
Needed by 1 paper (not checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Distributional inequality (mechanical entropy production ∂tη+div q≤0)

### Divisibility of a lattice element

Also: Divisibility; Divisibility of an integral class; Content of an integral vector.  
For a nonzero element x of a finitely generated free abelian group Λ (e.g. H²(M;ℤ) of a simply connected closed 4-manifold), its divisibility div(x) is the largest positive integer m with x=my for some y∈Λ; equivalently the gcd of its coordinates in any basis. Conventionally div(0)=0, and x is primitive exactly when div(x)=1.

Built on: Primitive homology class.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [IntegralLattices §Layer 6: unimodular lattices in low rank](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralLattices).  
Status of the work: planned for IntegralLattices, after Layer 0.  
Needed by 1 paper (not checked):

- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Divisibility (H²(M;ℤ) of simply connected closed 4-manifolds, div(0)=0)

### Divisible convex domain

Also: Divisible convex set; Divisible properly convex domain; Γ divides Ω.  
A properly convex domain Ω⊂RP^d is divisible if some discrete subgroup Γ of Aut(Ω) acts on Ω properly discontinuously and cocompactly (Γ divides Ω). By Selberg's lemma Γ may be taken torsion-free, so that Γ acts freely and Γ\Ω is a closed convex projective manifold.

Built on: Properly convex domain; Projective automorphism group of a convex domain; Cocompact group action.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anosov representations, convex cocompact actions and properly convex projective domains.  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Divisible convex domain (divisions by discrete groups acting freely, properly discontinuously and cocompactly)

### Divisorially log terminal pair

Also: dlt pair; dlt model; Log canonical pair; lc centre.  
A pair (X,Δ) consists of a normal variety (or excellent scheme) X and an effective Q-divisor Δ with coefficients ≤1 such that K_X+Δ is Q-Cartier. It is log canonical if every log discrepancy over X is ≥0; its lc centres are the centres of divisors of log discrepancy 0. It is divisorially log terminal (dlt) if it is lc and the generic point of every lc centre lies in the open locus where X is regular and Δ has SNC support. A dlt model of X_K is a model 𝒳 over a DVR such that (𝒳,𝒳_(0,red)) is dlt.

Built on: Log discrepancy; Simple normal crossing divisor; Model of a variety over a discrete valuation ring.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [LogCalabiYauPairs §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower); [MultiplierIdealsOfPairsAndPointSeparation §9.10a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/MultiplierIdealsOfPairsAndPointSeparation) (narrower).  
Status of the work: planned for LogCalabiYauPairs, after §2.3.  
Needed by 1 paper (not checked):

- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Divisorially log terminal model (dlt model {F_0⋯F_m+tF=0} over C[[t]], dlt but not Q-factorial)

### Double of a manifold

Also: Doubled manifold; DM.  
The double DM of a manifold M with boundary is the quotient of M×{0,1} by (x,0)∼(x,1) for x∈∂M. It is a manifold without boundary containing two copies of M meeting along ∂M, exchanged by an involution, and for smooth M it carries a smooth structure built from a collar, unique up to diffeomorphism.

Built on: Collar.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [TangentialBordism §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TangentialBordism) (narrower); [FuchsianOrbifoldsPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Double of a manifold (compact manifolds doubled along their entire boundary by the identity)

### Double-null coordinate metric

Also: Double-null metric coefficients.  
In a double-null coordinate gauge with angular coordinates θ, the metric can be written g=-2Ω²(du⊗dv+dv⊗du)+γ_AB(dθ^A-b^A dv)(dθ^B-b^B dv), where Ω>0 and γ is positive definite. The null generators L=∂v+b^A∂A and L̄=∂u then satisfy g(L,L̄)=-2Ω²; putting the shift on du instead is the exchanged gauge.

Built on: Double-null foliation; Double-null shift vector; Induced metric; Null lapse.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SemiRiemannianFoundations §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations).  
Status of the work: planned for LorentzianGeometry, after §4.2.  
Needed by 1 paper (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Double-null metric coefficients (vacuum gauge with e₃=L̄ and e₄=Ω⁻²L)

### Double-null shift vector

Also: Double-null shift; Angular shift.  
In a double-null coordinate gauge, the angular shift b is the vector tangent to the cuts that corrects one coordinate vector to be orthogonal to the cuts, such as L̄=∂u+b when the metric contains dθ^A-b^Adu. Its covector is b_A=h_AB b^B, and the coordinate side carrying the shift is a gauge choice.

Built on: Double-null foliation; Induced metric.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SemiRiemannianFoundations §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations).  
Status of the work: planned for LorentzianGeometry, after §4.3.  
Needed by 1 paper (not checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Shift vector (shift in u direction, b_A=u b̃_A and h=u²h̃)

### Double-well potential

A double-well potential is a real function W with two distinguished equal-depth minima, usually shifted so their value is zero and W≥0. In the nondegenerate smooth variant W is smooth, vanishes only at the two wells and has positive second derivative there; symmetry, well locations and curvature normalization are additional choices.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MorseTheory §2.3 Handles and change of chart](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseTheory); [ConstructiveFieldTheoryPhi4 §0.2 The φ⁴, Gaussian and Ising single-site measures](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4).  
Status of the work: planned for VariationalMethods, after §2.1.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Christos Mantoulidis, *Minimal surfaces and the Allen–Cahn equation on 3-manifolds: index, multiplicity, and curvature estimates*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.4): as Double-well potential (even wells ±1; W″(±1)=2; unique interior maximum at zero)

### Doubly incompressible multicurve

Also: Doubly incompressible curve system.  
A multicurve α on the boundary of a compact orientable irreducible 3-manifold M is doubly incompressible if i(α,∂A)>0 for every essential annulus or Möbius band A properly embedded in M, and i(α,∂D)>2 for every essential disk D, intersection numbers taken on ∂M.

Built on: Multicurve; Geometric intersection number; Essential surface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricTopology, after §8.3.  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Doubly incompressible multicurve (essential multicurves on ∂M; strict disk threshold >2)

### Drift Laplacian

Also: Weighted Laplacian; Bakry–Émery Laplacian; f-Laplacian; Weighted drift Laplacian; Ornstein–Uhlenbeck operator.  
For a Riemannian manifold with weighted measure e^{−f}dvol, the drift Laplacian is Δ_fu=Δu−⟨∇f,∇u⟩ on functions and Δ_fu=Δu−∇_{∇f}u on tensors, Δ the rough Laplacian. It is formally self-adjoint and nonpositive on compactly supported smooth sections in L²(e^{−f}dvol); for f=|x|²/4 on Euclidean space it is the Ornstein–Uhlenbeck operator.

Built on: Rough Laplacian; Weighted divergence.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MarkovDiffusionOperators §Gibbs measures on `ℝᵈ`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovDiffusionOperators) (narrower); [OrnsteinUhlenbeckSemigroup §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OrnsteinUhlenbeckSemigroup) (narrower).  
Status of the work: planned for RiemannianGeometry, after §R7.1–R7.8.  
Needed by 1 paper (not checked):

- [Tobias Holck Colding, William P. Minicozzi II, *Singularities of Ricci flow and diffeomorphisms*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00157-1): as Weighted drift Laplacian (tensors and functions on a gradient shrinker; drift eigentensors Lu=−λu)

### Dual complex

Also: Dual intersection complex; Clemens complex; Δ(𝒳_0).  
For an SNC divisor D=Σ_(i∈I)D_i, the dual complex Δ(D) is the regular Δ-complex with one vertex per component and one (|J|−1)-cell for each connected component of each nonempty intersection D_J=∩_(i∈J)D_i, glued by inclusion. Typically D is the central fibre 𝒳_0=Σb_iE_i of an SNC model, or of a dlt model using its SNC locus. For a model, the cell of E_J is realised as {x∈R^J_(≥0): Σb_ix_i=1}.

Built on: Simple normal crossing divisor; Model of a variety over a discrete valuation ring.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [LogCalabiYauPairs §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs).  
Status of the work: planned for NormalizedLinksAndModelFunctions, after §5.4.  
Needed by 1 paper (not checked):

- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Dual complex (central fibres of SNC and dlt models over C[[t]])

### Dual tree of a measured foliation

Also: Dual tree; Tree dual to a measured foliation; Leaf-space tree.  
For a measured foliation F on a surface S, lift F to the universal cover S̃, take the pseudometric d(x,y)=infimum of the transverse measure of paths from x to y, and identify points at distance zero (collapsing leaves, singular leaves included). The quotient metric space is a real tree on which π₁(S) acts by isometries, and Whitehead-equivalent foliations give equivariantly isometric trees.

Built on: Measured foliation; Real tree; Transverse measure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Dual tree (closed and crowned surfaces)

### Effective divisor

Also: Effective analytic divisor; Effective Cartier divisor; Fibre divisor.  
On a complex manifold (or variety) X, an effective divisor is given by an open cover U_i and holomorphic functions f_i, not identically zero on any component, with f_i/f_j holomorphic and nowhere zero on U_i∩U_j; on a manifold this is the same as a locally finite formal sum Σm_iD_i of irreducible hypersurfaces with integers m_i≥0. The fibre divisor f*(p) of a holomorphic map f:X→C to a curve is locally given by t∘f for a local coordinate t centred at p.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ComplexComparisonPartII §C5.4 Integration over analytic cycles and the Chern normalisation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII); [ModularCurves §0.1 Relative effective Cartier divisors](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurves).  
Status of the work: planned for ComplexManifolds, after §7.4.  
Needed by 1 paper (not checked):

- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Effective analytic divisor (analytic divisors on complex surfaces; fibre divisors of maps to ℂP¹)

### Einstein manifold

Also: Einstein metric.  
A Riemannian (or pseudo-Riemannian) manifold (M,g) is Einstein if Ric(g)=λg for a constant λ; for connected M of dimension at least three, Ric=λg with λ a function forces λ to be constant (a theorem). The constant is normalized by scaling, e.g. λ=1/2 for shrinker factors.

Built on: Ricci tensor.  
Tau Ceti roadmaps: two readers disagree on whether the roadmaps cover it (three readings). Places: [SemiRiemannianFoundations §2.5 Curvature identities and finite-dimensional contractions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Tobias Holck Colding, William P. Minicozzi II, *Singularities of Ricci flow and diffeomorphisms*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00157-1): as Einstein manifold (closed Riemannian, λ=1/2)

### Einstein–Maxwell–scalar field system

Also: Einstein–Maxwell-neutral scalar field system; EMSF; Einstein–Maxwell–uncharged scalar field equations; Spherically symmetric Einstein–Maxwell–scalar field equations in double null gauge.  
For a four-dimensional spacetime (M,g), a 2-form F and a real function φ, the Einstein–Maxwell–(neutral) scalar field system is Ric(g)−½R(g)g=2(T^{EM}+T^{SF}), dF=0, d⋆F=0, □_gφ=0, with T^{EM} the Maxwell stress-energy tensor and T^{SF}=dφ⊗dφ−½g|dφ|_g². In spherical symmetry with g=−Ω²dudv+r²g_{S²} and F=−(Ω²e/2r²)du∧dv it reduces to second-order wave equations for r, log Ω² and φ with a constant charge e, together with the Raychaudhuri constraints ∂_u(∂_ur/Ω²)=−(r/Ω²)(∂_uφ)² and ∂_v(∂_vr/Ω²)=−(r/Ω²)(∂_vφ)².

Built on: Ricci tensor; Scalar curvature; Maxwell equations; Wave operator of a Lorentzian metric; Scalar-field stress-energy tensor; Double-null foliation; Spherical symmetry of a spacetime.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap EinsteinEvolutionAndBlackHolesDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Yannis Angelopoulos, Christoph Kehle, Ryan Unger, *Nonlinear stability of extremal Reissner–Nordström black holes in spherical symmetry*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10017): as Einstein–Maxwell-neutral scalar field system (general four-dimensional system, normalization with the factor 2); Spherically symmetric Einstein–Maxwell-scalar field equations in double null gauge (spherically symmetric reduction (2.13)–(2.17) in double null gauge)

### Einstein–scalar field equation

Also: Einstein–scalar field system; Einstein–massless-scalar system.  
For a Lorentzian metric and a real massless scalar φ, the zero-cosmological-constant system with coupling κ is Ric-(R/2)g=κ(dφ⊗dφ-(1/2)|dφ|_g²g) and □_gφ=0. In dimension greater than two its metric equation is equivalently Ric=κ dφ⊗dφ.

Built on: Lorentzian metric; Ricci tensor; Scalar curvature; Scalar-field stress-energy tensor; Wave operator of a Lorentzian metric.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EinsteinConstraintEquations §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EinsteinConstraintEquations); [EinsteinConstraintEquations §11.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EinsteinConstraintEquations).  
Status of the work: planned for the new roadmap EinsteinEvolutionAndBlackHolesDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Einstein–scalar field system (four-dimensional massless field, κ=1)

### Ekeland–Hofer capacity

Also: k-th Ekeland–Hofer capacity; Gutt–Hutchings capacity on ellipsoids.  
The Ekeland–Hofer capacities c_k, k≥1, are symplectic capacities on subsets of R^(2n) defined by S¹-equivariant minimax of the Hamiltonian action functional. On ellipsoids c_k(E(a₁,…,a_n)) is the k-th term of the nondecreasing rearrangement, with repetitions, of {m a_j: m≥1, 1≤j≤n}; the Gutt–Hutchings capacities from positive S¹-equivariant symplectic homology take the same values on ellipsoids.

Built on: Symplectic capacity; Symplectic ellipsoid.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: symplectic and contact topology and Floer theory: symplectic capacities and ellipsoid embeddings, Legendrian links and exact Lagrangian fillings, monopole Floer homology.  
Needed by 1 paper (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Ekeland-Hofer capacity (values on ellipsoids only)

### Ekeland–Hofer–Zehnder capacity

Also: c_EHZ; EHZ capacity.  
For a convex body Σ⊂R^{2n} with nonempty interior, c_EHZ(Σ) is the minimal positive action of a (generalized) closed characteristic on ∂Σ; the minimum is attained. On convex domains it coincides with the Hofer–Zehnder capacity, the first Ekeland–Hofer capacity and the symplectic homology capacity, and it is continuous in the Hausdorff metric.

Built on: Closed characteristic; Symplectic action of a closed curve; Hofer–Zehnder capacity.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: symplectic and contact topology and Floer theory: symplectic capacities and ellipsoid embeddings, Legendrian links and exact Lagrangian fillings, monopole Floer homology.  
Needed by 1 paper (not checked):

- [Pazit Haim-Kislev, Yaron Ostrover, *A counterexample to Viterbo’s conjecture*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.5): as Ekeland–Hofer–Zehnder capacity (convex domains, smooth or not)

### Ellipsoid embedding function

Also: Embedding capacity function; c_X(x); Ellipsoid embedding capacity.  
For a symplectic 4-manifold (X,ω) and x≥1, c_X(x)=inf{λ>0: E(1,x) embeds symplectically into (X,λω)}, equivalently inf{λ>0: E(1/λ,x/λ) embeds into X}. With vol(E(a,b))=ab/2 and vol(X)=∫ω²/2, the volume constraint gives c_X(x)≥√(x/(2vol(X))).

Built on: Symplectic ellipsoid; Symplectomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: symplectic and contact topology and Floer theory: symplectic capacities and ellipsoid embeddings, Legendrian links and exact Lagrangian fillings, monopole Floer homology.  
Needed by 1 paper (not checked):

- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Ellipsoid embedding function (symplectic 4-manifolds, especially rigid del Pezzo surfaces)

### Elliptic differential operator

Also: Elliptic operator; Principal symbol.  
A linear differential operator P:Γ(E)→Γ(F) of order m between vector bundles is locally Σ_{|α|≤m}a_α(x)∂^α with smooth matrix coefficients; its principal symbol σ_P(x,ξ)=Σ_{|α|=m}a_α(x)(iξ)^α:E_x→F_x is defined for covectors ξ∈T*_xM, and P is elliptic if σ_P(x,ξ) is invertible for every ξ≠0. On a closed manifold an elliptic operator is Fredholm between Sobolev spaces W^{s+m,2}→W^{s,2}, and a formally self-adjoint elliptic operator has a self-adjoint L² closure with discrete spectrum.

Built on: Sobolev space of sections.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PseudodifferentialOperators §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudodifferentialOperators) (wider); [PseudodifferentialOperators §P1.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudodifferentialOperators) (same).  
Needed by 1 paper (not checked):

- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Elliptic differential operator (first-order operators on bundles over compact Riemannian manifolds, L² realizations)

### Elliptic integrand

Also: Uniformly elliptic integrand; Elliptic parametric integrand; Anisotropic surface tension; Wulff integrand.  
A parametric integrand on R^{n+1} is a function Φ:R^{n+1}→[0,∞) that is positively 1-homogeneous (Φ(tz)=tΦ(z), t>0) and positive and continuous on the unit sphere. It is (smooth) uniformly elliptic if Φ is smooth on R^{n+1}∖{0} and {Φ<1} is a uniformly convex body with smooth boundary, equivalently D²Φ(z) restricted to z^⊥ is positive definite for |z|=1 (with uniform bounds by compactness). Evenness Φ(−z)=Φ(z) is not assumed.

Built on: Uniformly convex body.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Varifolds §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds).  
Status of the work: planned for GeometricMeasureTheory, after §5.4.  
Needed by 1 paper (not checked):

- [Connor Mooney, Yang Yang, *The anisotropic Bernstein problem*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01222-4): as Uniformly elliptic integrand (smooth away from 0, not necessarily even)

### Embedded hypersurface

Also: Smooth embedded hypersurface; Embedded submanifold of codimension one; Closed hypersurface.  
A smooth embedded hypersurface of an (n+1)-manifold N (e.g. R^{n+1}, an open subset of it, or the unit sphere) is a subset Σ that is an embedded n-dimensional submanifold: each point has a chart of N in which Σ is a coordinate hyperplane, equivalently Σ is locally a regular level set or a graph over a hyperplane. 'Closed' means compact without boundary and 'properly embedded' means closed as a subset; lower regularity C^k is specified separately.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [RiemannianGeometry §R7.9. Separating and two-sided hypersurfaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower).  
Status of the work: defined in RiemannianGeometry §R7.9.  
Needed by 1 paper (not checked):

- [Otis Chodosh, J. M. Daniels-Holgate, Felix Schulze, *Mean curvature flow from conical singularities*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01296-8): as Smooth embedded hypersurface of Euclidean space (hypersurfaces of R^{n+1}, of open subsets and of S^n)

### Embedded pseudoholomorphic curve

Also: Embedded J-curve.  
An embedded pseudoholomorphic curve in an almost complex manifold (X,J) is the image C of a J-holomorphic map from a closed connected Riemann surface that is a smooth embedding; equivalently a compact connected smooth surface C⊂X with J(TC)=TC. It is regarded without a parametrization and is automatically simple.

Built on: Simple pseudoholomorphic curve.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TaubesGromov §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TaubesGromov) (narrower).  
Status of the work: planned for AnalyticStableMaps, after §0.5.  
Needed by 1 paper (not checked):

- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Embedded pseudoholomorphic curve (closed connected curves in a symplectic six-manifold)

### Embedding calculus Taylor tower

Also: Goodwillie–Weiss embedding calculus; T_∞Emb(M,N); Embedding calculus approximation.  
For manifolds M,N, embedding calculus approximates Emb(M,N) by a tower of spaces T_kEmb(M,N), where T_k is the homotopy limit of Emb(U,N) over open U⊂M diffeomorphic to at most k open discs (relative versions add a collar of the fixed part of ∂M), and T_∞Emb(M,N) is the homotopy limit of the tower; there is a natural map Emb(M,N)→T_∞Emb(M,N). Equivalently, T_∞Emb(M,N) is the derived mapping space between the presheaves on discs represented by M and N (with module structures encoding boundary conditions).

Built on: Space of smooth embeddings; Presheaf of spaces; Derived mapping space; Module over an associative algebra object.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricTopology, after §3.3.  
Needed by 1 paper (not checked):

- [Manuel Krannich, Alexander Kupers, *The Disc-structure space*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.25): as Embedding calculus approximation (boundary-relative, equal-dimensional case; module model in presheaves on discs)

### Embedding space

Also: Space of embeddings; Relative embedding space; Emb(X,Y;k).  
For manifolds X,Y with boundary and a fixed embedding k of ∂X into ∂Y, Emb(X,Y;k) is the space of neat smooth embeddings X→Y restricting to k, possibly also required to agree with a fixed model on a collar. It carries the subspace topology of the C^∞ (Whitney) topology on smooth maps, and its path components are isotopy classes rel boundary.

Built on: Neat embedding; Smooth isotopy.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [GeometricTopology §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: defined in GeometricTopology §3.3.  
Needed by 1 paper (not checked):

- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Embedding space with fixed boundary (neat disks, arcs and half-disks with fixed boundary data; collar-fixed variant)

### End of a graph

Also: Ends of a graph; Number of ends; One-ended graph; Freudenthal end.  
An end of a connected locally finite graph X assigns to every finite vertex set K an infinite connected component U(K) of X∖K, with U(K′)⊆U(K) whenever K⊆K′. The number of ends e(X)∈{0,1,2,…,∞} is the cardinality of this set. X is one-ended if it is infinite and the complement of every finite set has exactly one infinite component. These are the Freudenthal ends of X as a 1-complex.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [UniformInfinitePlanarTriangulation §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/UniformInfinitePlanarTriangulation).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Anthony Genevois, Romain Tessera, *Asymptotic geometry of lamplighters over one-ended groups*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01278-w): as End of a graph (locally finite connected graphs; one-ended graphs)

### End of a real tree

Also: Tree end; Ideal boundary point of a real tree.  
An end of a real tree T is an equivalence class of geodesic rays [0,∞)→T, two rays being equivalent if their images share a common subray. The set of ends is the ideal (Gromov) boundary ∂T.

Built on: Real tree.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as End of a real tree (ends selected by boundary half-planes, cylinders and strips)

### End of a topological space

Also: Freudenthal end; End of a manifold; Space of ends.  
For a connected, locally connected, locally compact Hausdorff space M, an end is a choice, for each compact K⊆M, of a connected component E(K) of M∖K such that K⊆K′ implies E(K′)⊆E(K); equivalently an element of the inverse limit of the sets of components of complements of compact sets. A proper ray σ:[0,∞)→M converges to the end if it eventually lies in each E(K); adding the ends gives the Freudenthal compactification.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricTopology, after §1.2.  
Needed by 1 paper (not checked):

- [Ran Ji, Yunhui Wu, *On ends of finite-volume noncompact manifolds of nonpositive curvature*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01266-0): as End of a topological space (complete finite-volume nonpositively curved manifolds with finitely many collared ends)

### End of an R-tree

Also: Fixed end; Action without fixed ends; Ray in an R-tree.  
A ray in an R-tree is the image of an isometric embedding of [0,∞); two rays are equivalent if their intersection is a ray, and an end is an equivalence class. An isometric action fixes an end if some end is fixed by every element, equivalently some ray R satisfies that γR∩R is a ray for every γ.

Built on: R-tree; Minimal group action on an R-tree.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FreeGroupsAndLimitGroups, after §9.3.  
Needed by 1 paper (not checked):

- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as Fixed end of a group action on an R-tree (minimal Γ-trees; without fixed ends iff the length function is non-abelian (Culler–Morgan))

### Enhanced Teichmüller space

Also: T^en_S; Positive real points of a cluster Poisson variety.  
For a surface with punctures (and possibly crowns), the enhanced Teichmüller space consists of hyperbolic structures of the prescribed type together with an orientation (a sign of the length) of the geodesic boundary at each puncture that is not a cusp, modulo isotopy; it is a finite cover of Teichmüller space ramified over cusped structures. It is identified with the positive real points of the moduli space of framed PGL₂-local systems, cluster coordinates giving R_{>0}^N.

Built on: Decorated Teichmüller space; Teichmüller space; Moduli space of decorated G-local systems; Cluster Poisson variety.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §1.2.  
Needed by 1 paper (not checked):

- [Alexander B. Goncharov, Zhe Sun, *Exponential volumes of moduli spaces of hyperbolic surfaces*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01434-4): as Enhanced Teichmüller space (decorated surfaces, T^en_S≅P_S(R_{>0}))

### Enlargeable manifold

Also: Enlargeability.  
A closed oriented Riemannian n-manifold M is enlargeable if for every ε>0 there are an oriented covering M̂→M (possibly infinite) and a smooth map M̂→S^n to the unit sphere, constant outside a compact set, of nonzero degree and with |df|≤ε for the lifted metric. On a closed manifold the condition does not depend on the metric; some sources require the coverings to be spin, and enlargeable spin manifolds admit no metric of positive scalar curvature.

Built on: Degree of a map; Spin structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PositiveScalarCurvature, after §5.1.  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Enlargeable manifold (closed oriented, covers possibly infinite; spin in the application)

### Entropy solution of a conservation law

Also: Entropy solution; Admissible bounded weak solution.  
For a conservation law and a specified collection of entropy–flux pairs (η,q), an entropy solution is a weak solution satisfying ∂tη(U)+div q(U)≤0 in distributions for every pair in that collection. Initial data are imposed through a trace or the corresponding initial term in the integrated inequality.

Built on: Distributional inequality; Mechanical entropy pair for isentropic Euler; Weak solution of a conservation law.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [HyperbolicSystemsOfConservationLaws §1.3 Entropy solutions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicSystemsOfConservationLaws) (narrower).  
Status of the work: defined in HyperbolicSystemsOfConservationLaws §1.3.  
Needed by 1 paper (not checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Entropy solution (bounded isentropic Euler weak solution with only mechanical entropy required)

### Epstein map

Also: Epstein surface; Envelope of horospheres.  
For a smooth conformal metric ρ on a domain Ω in the ideal sphere of H³, the Epstein map Ep_ρ:Ω→H³ is the envelope of the horospheres H(z,ρ)={x:ν_x(z)=ρ(z)}, z∈Ω. Its unit normal lift (Ep_ρ,n), with n pointing out of the horoball, is a smooth map to the unit tangent bundle satisfying ⟨dEp(v),n⟩=0, defined even where Ep_ρ is not an immersion.

Built on: Horosphere; Visual metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricTopology, after §7.1.  
Needed by 1 paper (not checked):

- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Epstein map (general smooth conformal metrics, explicit upper half-space formula for ρ=e^φ|dz|²)

### Epstein–Poincaré surface

Also: Epstein surface of the Poincaré metric.  
For a hyperbolic domain Ω in the ideal sphere of H³, its Epstein–Poincaré surface is the Epstein map of the Poincaré metric ρ_Ω together with its canonical normal. It may fail to be immersed or embedded and may have infinite area; for a round disc it is the totally geodesic plane bounded by the circle.

Built on: Epstein map; Poincaré metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricTopology, after §7.1.  
Needed by 1 paper (not checked):

- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Epstein–Poincaré surface (the two complementary domains of a Jordan curve)

### Equivariant homotopy

Also: G-homotopy; Equivariant homotopy of G-maps.  
For a group G acting on spaces X and Y, a G-equivariant homotopy between G-maps f,g:X→Y is a continuous H:[0,1]×X→Y with H(0,·)=f, H(1,·)=g and H(t,γx)=γH(t,x) for all t, γ∈G and x∈X, G acting trivially on [0,1].

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ReductiveGroups §Layer 11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups); [HomotopySpheres §3B.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres); [IndexTheory §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IndexTheory).  
Status of the work: planned for AlgebraicTopology, after §8.15.  
Needed by 1 paper (not checked):

- [Stefan Wenger, Robert Young, *Constructing Hölder maps to Carnot groups*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1007): as Equivariant homotopy (H_Z-equivariant homotopy of self-maps of the Heisenberg group to the identity)

### Equivariant intersection form

Also: Wall intersection form; Hermitian intersection form λ; Reduced intersection form.  
For an oriented 4-manifold M with π=π₁M and based immersed 2-spheres a,b in general position, λ(a,b)=Σ_p ε_p g_p∈Z[π], summing over intersection points with sign and group element of the loop along a’s whisker to p and back along b’s. It is well defined on π₂M, sesquilinear for the π-action and Hermitian, λ(b,a)=conj(λ(a,b)) for the involution g↦g⁻¹, and equals Σ_g(ã·gb̃)g in the universal cover up to the g↔g⁻¹ convention. The reduced form λ̄ deletes the coefficient of 1.

Built on: Signed group element of a double point; Intersection form; Transversality of smooth maps.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourManifolds §3.2 Smooth-ambient immersion data and the disk engine](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: defined in FourManifolds §3.2.  
Needed by 1 paper (not checked):

- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Equivariant intersection form (based classes in π₂ of an oriented 4-manifold); Reduced intersection form (reduced: coefficient of the identity deleted)

### Essential arc

Also: Essential simple arc.  
An essential arc on a compact surface with boundary is a properly embedded arc (interior in the interior, endpoints on ∂S) that cannot be homotoped into ∂S through arcs whose endpoints stay on ∂S; arcs are considered up to such homotopy or isotopy, endpoints sliding along boundary components. On a hyperbolic surface with geodesic boundary each class contains a unique geodesic orthogonal to the boundary at both ends.

Built on: Surface.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §5.4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology).  
Status of the work: planned for SurfaceTopology, after Layer 9.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Essential arc (compact hyperbolic surfaces with geodesic boundary)
