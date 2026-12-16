# Geometry & topology: definitions 901 to 1000 of 1633

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Graph current of a Q-valued function

Also: G_f; Graph of a multivalued function.  
For a Lipschitz Q-valued function f on Ω⊂R^m, its graph current G_f is the integer rectifiable m-current in Ω×R^n obtained by pushing forward [[Ω]]⌞Ω_j by the maps x↦(x,f_i^j(x)) and summing over i and over a countable measurable decomposition Ω=⋃Ω_j on which f=Σ_i[[f_i^j]] splits into Lipschitz branches. It is independent of the decomposition; its support is the set-theoretic graph and its multiplicity at (x,y) is the number of i with f_i(x)=y.

Built on: Q-valued function; Integral current; Current.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Jonas Hirsch, Luca Spolaor, *Dimension of the singular set for 2-valued stationary Lipschitz graphs*, Duke Mathematical Journal 175 (2026), no. 8](https://doi.org/10.1215/00127094-2025-0060): as Graph current of a Q-valued function (Q=2, Ω⊂R^m)

### Graph of a Q-valued map

Also: Q-valued graph; Graph varifold of a Q-valued function; Graph current of a multiple-valued function.  
For a Q-valued map u=Σ_j[[u_j]]:Ω→A_Q(R^m), Ω⊂R^n, its graph is the set {(x,u_j(x)) : x∈Ω, 1≤j≤Q}⊂R^n×R^m, with integer multiplicity #{j : u_j(x)=y} at (x,y). When u is Lipschitz (more generally, when the graph is countably n-rectifiable with locally finite H^n measure) this defines an integral varifold and, with the orientation induced from Ω, an integer rectifiable current.

Built on: Unordered Q-tuple; Integral varifold; Integer rectifiable current.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Graph varifold of a Q-valued function (scalar values (m=1), written as {(u_j(x),x)} with the value coordinate first; varifold only)

### Graph of bounded degree

Also: Bounded valency graph; Uniformly locally finite graph.  
A graph has bounded degree if there is N such that every vertex has at most N neighbours. Connected graphs of bounded degree with their path metric are the basic discrete metric spaces of bounded geometry in coarse geometry.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ExpanderConstructions §Summary.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExpanderConstructions).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Anthony Genevois, Romain Tessera, *Asymptotic geometry of lamplighters over one-ended groups*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01278-w): as Graph of bounded degree (general)

### Grassmannian of affine subspaces

Also: Affine Grassmannian; AGr_k(V); Space of affine k-flats.  
AGr_k(V) is the set of k-dimensional affine subspaces of a finite-dimensional real vector space V, a smooth manifold fibred over Gr_k(V) by taking directions, with fibre V/E. With a Euclidean structure it is the bundle of pairs (E,y), E∈Gr_k(V), y∈E^⊥, representing y+E; it is not the affine Grassmannian of loop groups.

Built on: Grassmannian.  
Tau Ceti roadmaps: two readers disagree on whether the roadmaps cover it (three readings). Places: [IntegralGeometryOfConvexBodies §Flats and motions.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralGeometryOfConvexBodies).  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Affine Grassmannian (affine k-flats in a Euclidean space)

### Green function of a Riemann surface

Also: Green's function; Positive Green function; Minimal positive Green function.  
For a Riemann surface X and pole ζ, the Green function g(·,ζ) is the smallest positive harmonic function on X∖{ζ} which, in a chart at ζ, equals -log|z-ζ| plus a harmonic function. Equivalently it is the increasing limit of the Dirichlet Green functions of an exhaustion by relatively compact regular domains, and it exists exactly when that limit is finite.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ConformalMappingPartII §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConformalMappingPartII) (narrower); [CapacityAndFinePotentialTheory §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CapacityAndFinePotentialTheory) (narrower); [ComplexComparisonPartII §C7.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower).  
Status of the work: planned for ConformalMappingPartII, after §1.1.  
Needed by 1 paper (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Green function (general Riemann surfaces)

### Green operator of the Laplacian

Also: Green operator; Fibrewise Green operator; Δ^{−1}.  
On a closed connected Riemannian (or Kähler) manifold, the Laplacian is an isomorphism between smooth functions of zero mean, and the Green operator G=Δ^{−1} sends a mean-zero h to the unique mean-zero v with Δv=h; it is integration against the Green function and is extended by G(1)=0. For a smooth family of such manifolds, e.g. fibres of a submersion with fibrewise Ricci-flat metrics, it depends smoothly on the parameter.

Built on: Complex Laplacian.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [ComplexKahlerGeometry §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Status of the work: planned for ComplexKahlerGeometry, after §6.3.  
Needed by 1 paper (not checked):

- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Green operator (fibrewise on Calabi–Yau fibres, complex Laplacian normalization)

### Gromov boundary

Also: Ideal boundary of a hyperbolic group; Boundary at infinity of a hyperbolic space; ∂Γ.  
For a proper geodesic Gromov-hyperbolic metric space X, its Gromov boundary ∂X is the set of geodesic rays modulo finite Hausdorff distance (equivalently, sequences converging at infinity modulo the Gromov-product relation), topologized so that X∪∂X is compact. For a hyperbolic group Γ, ∂Γ is the boundary of a Cayley graph, well defined up to Γ-equivariant homeomorphism because quasi-isometries extend to boundary homeomorphisms; for a closed hyperbolic surface group it is a circle with a Γ-invariant cyclic order.

Built on: Quasi-isometric embedding.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TeichmullerGeometry §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry); [GeometricTopology §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology).  
Status of the work: in the new roadmap CoarseGeometryOfGroupsDictionary ([pull request #6372](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6372), open).  
Needed by 1 paper (not checked):

- [Olivier Guichard, François Labourie, Anna Wienhard, *Positivity and representations of surface groups*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10022): as Gromov boundary (surface groups, identified with ∂ℍ² with cyclic order)

### Gromov density model of random groups

Also: Random group at density d; Density model; G_{S,d,L}.  
Fix a finite set S with k≥2 elements and a density d∈(0,1). For each length L a random group at density d is ⟨S|R_L⟩, where R_L consists of about (2k−1)^{dL} relators drawn independently and uniformly from the freely reduced words of length L over S^±; variants use cyclically reduced words, or |S^±|^{dL} samples from all |S^±|^L words. Properties are studied as L→∞; in the reduced model random groups are w.o.p. infinite hyperbolic for d<1/2 and trivial or Z/2 for d>1/2 (Gromov).

Built on: With overwhelming probability.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorial group theory: Garside elements, automatic structures, Hopf properties and Boone–Higman embeddings.  
Needed by 1 paper (not checked):

- [Zachary Munro, *Random groups are not n-cubulated*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0031): as Gromov density model of random groups (plain words) (plain words: |S^±|^{dL} uniform samples among all words of length L); Gromov density model of random groups (reduced words) (reduced words: about (2k−1)^{dL} freely reduced words)

### Gromov width

Also: Ball capacity; Lower capacity.  
The Gromov width of a symplectic manifold or subset A is sup{πr²: the ball B(r) of radius r embeds symplectically into A}; in the relative version on C^n, embeddings are restrictions of symplectomorphisms of C^n. By Gromov's non-squeezing theorem it is a normalized capacity, and it is the smallest one.

Built on: Symplectic capacity; Symplectomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: symplectic and contact topology and Floer theory: symplectic capacities and ellipsoid embeddings, Legendrian links and exact Lagrangian fillings, monopole Floer homology.  
Needed by 1 paper (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Gromov width (relative version on open subsets of C^n)

### Gromov's cylinder construction

Also: Gromov hyperbolization; Cylinder construction; G(K).  
Gromov's hyperbolization of simplicial complexes is defined inductively: G(Δ¹)=Δ¹, and G(Δ^n) is obtained from G(∂Δ^n)×[−1,1] by identifying (u,1)∼(u,−1) for u in one closed half-space U determined by a reflection of G(∂Δ^n), with a map to Δ^n extending the boundary map by coning over a collar. For a foldable n-dimensional simplicial complex K, G(K) is the fibred product of its folding K→Δ^n with G(Δ^n)→Δ^n.

Built on: Hyperbolization procedure; Foldable complex; Complex of simplices.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: polyhedral, simplicial and cubical complexes and their links.  
Needed by 1 paper (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Gromov's cylinder construction (foldable simplicial complexes)

### Grothendieck construction

Also: Category of elements of a diagram; Semiorthogonal gluing of a diagram; Groth C.  
For a functor F:I→Cat, its Grothendieck construction has objects (i,a) with a∈F(i) and morphisms (i,a)→(j,b) the pairs of u:i→j and F(u)(a)→b. For a strict poset-indexed diagram of A∞ (or dg) categories C_σ with transition functors F_{στ}, the linear version has objects (σ,A), morphism complexes hom_{C_τ}(F_{στ}A,B) from (σ,A) to (τ,B) when σ≤τ and 0 otherwise, and higher operations applying transition functors along increasing chains; it is a semiorthogonal gluing of the C_σ.

Built on: A∞ category; A∞ functor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [VStackSheavesAndLisseCategoriesPartII §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategoriesPartII) (narrower).  
Status of the work: planned for DGAInfinity, after §2.3.  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Grothendieck construction of A∞ categories (strict poset-indexed diagrams of A∞ categories (linear version))

### Group of type F

Also: Group with a finite classifying space; Group with a finite K(G,1).  
A group G is of type F if it admits a classifying space BG=K(G,1) that is a finite CW complex.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FinitenessAndDualityOfGroups §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FinitenessAndDualityOfGroups).  
Status of the work: planned for FinitenessAndDualityOfGroups, after §5.2.  
Needed by 1 paper (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Group of type F (standing assumption on all groups, subgroups and quotients)

### Group satisfying the determinant conjecture

Also: Group of determinant class; Group of det ≥ 1-class.  
A group G satisfies the determinant conjecture (is of det≥1-class) if det_N(G)(r_A)≥1 for every square matrix A over ZG, with r_A right multiplication on ℓ²(G)^n. Sofic groups, in particular residually finite groups, have this property (Elek–Szabó).

Built on: Fuglede–Kadison determinant.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VonNeumannAlgebras, after Layer 8.  
Needed by 1 paper (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Group of determinant class (general)

### Grushko decomposition

Also: Grushko–Neumann decomposition; Free product decomposition into indecomposables.  
For a finitely generated group G, a Grushko decomposition is an expression G=G_1∗⋯∗G_k∗F_N with each G_i nontrivial, freely indecomposable and not infinite cyclic, and F_N free of finite rank N. By the Grushko–Neumann and Kurosh theorems it exists, and k, N and the conjugacy classes of the G_i up to permutation are uniquely determined.

Built on: Freely indecomposable group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FreeGroupsAndLimitGroups §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups) (same).  
Needed by 1 paper (not checked):

- [Camille Horbez, *The Tits alternative for the automorphism group of a free product*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01329-w): as Grushko decomposition (finitely generated groups; factors up to conjugacy and permutation)

### G₂-holonomy metric

Also: G₂-metric; G₂-manifold; Metric with holonomy G₂.  
A Riemannian metric on a 7-manifold has holonomy G₂ if its holonomy group is conjugate to the compact G₂⊂SO(7). More generally Hol⊂G₂ iff the metric is induced by a torsion-free G₂-structure, iff (on a spin manifold) it has a nonzero parallel spinor; on a compact manifold with Hol⊂G₂, Hol=G₂ iff π₁ is finite.

Built on: Holonomy group; Compact Lie group G₂; Torsion-free G₂-structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as G₂-holonomy metric (exact holonomy G₂, and holonomy contained in G₂ with a parallel spinor)

### G₂-structure

Also: Positive 3-form; Definite 3-form.  
A G₂-structure on a 7-manifold M is a 3-form φ that is pointwise positive, i.e. at each point linearly isomorphic to φ₀; positive forms form an open GL(7)-orbit, and φ is equivalent to a reduction of the frame bundle to G₂. It determines a metric g_φ and an orientation by (ι_uφ)∧(ι_vφ)∧φ=6g_φ(u,v)vol_φ, and on a spin 7-manifold corresponds to a unit spinor field up to sign.

Built on: Compact Lie group G₂; Reduction of structure group; Spinor bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as G₂-structure (oriented spin 7-manifolds)

### h-cobordism

Also: h-cobordism between manifolds; Relative h-cobordism.  
An h-cobordism between closed manifolds M₀ and M₁ is a compact cobordism W with ∂W=M₀⊔M₁ such that both inclusions M_i→W are homotopy equivalences; in the relative version ∂W=M₀∪(∂M₀×[0,1])∪M₁ for manifolds with boundary. An h-cobordism on M is one with M₀=M, and it is trivial if diffeomorphic rel M to M×[0,1].

Built on: Smooth oriented cobordism.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HomotopySpheres §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres) (narrower).  
Status of the work: planned for HomotopySpheres, after §1.7.  
Needed by 1 paper (not checked):

- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as h-cobordism (compact smooth, relative to a fixed boundary part; Waldhausen's model as regions in M×(0,1))

### h-cobordism space

Also: Space of h-cobordisms; H(M).  
For a compact smooth manifold M, the h-cobordism space H(M) is the space (or simplicial set of smooth Δ^p-families) of h-cobordisms on M, e.g. modelled by codimension-one submanifolds P⊂M×(0,1), standard near ∂M×(0,1), such that the region between M×{0} and P is an h-cobordism, with the C^∞ topology. Stabilization M↦M×I gives maps H(M)→H(M×I); for dim M≥5, π₀H(M)≅Wh(π₁M) by the s-cobordism theorem.

Built on: h-cobordism; Space of smooth embeddings.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HomotopySpheres, after §1.7.  
Needed by 1 paper (not checked):

- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as h-cobordism space (smooth h-cobordisms, Waldhausen's model P⊂M×(0,1))

### Haagerup property

Also: a-T-menability.  
A locally compact second-countable (e.g. countable discrete) group has the Haagerup property if it admits a continuous affine isometric action on a real Hilbert space that is metrically proper, equivalently a proper continuous conditionally negative definite function.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [FactorRigidity §4.1 Positive-definite functions and the Haagerup property of groups](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FactorRigidity) (narrower).  
Status of the work: defined in FactorRigidity §4.1.  
Needed by 1 paper (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Haagerup property (countable discrete groups)

### Hadamard manifold

Also: Cartan–Hadamard manifold; Complete simply connected manifold of nonpositive curvature.  
A Hadamard manifold is a complete, simply connected, finite-dimensional Riemannian manifold with everywhere nonpositive sectional curvature. By the Cartan–Hadamard theorem the exponential map at each point is a diffeomorphism, and with its Riemannian distance it is a CAT(0) space.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealSemisimpleLieGroups §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same).  
Needed by 1 paper (not checked):

- [Stephan Stadler, *CAT(0) spaces of higher rank II*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01230-4): as Hadamard manifold (general)

### Half-translation surface

Also: Flat surface; Singular flat surface; Quadratic flat surface; Translation surface (when q=ω²).  
A half-translation surface is a closed surface with a flat metric with finitely many cone points and an atlas away from them whose transition maps are z↦±z+c; equivalently a Riemann surface with a nonzero quadratic differential q, the charts being local primitives of √q and the metric |q|. A zero of order k is a cone point of angle (k+2)π, the area is ∫|q|, and if q=ω² the transitions can be taken to be translations.

Built on: Holomorphic quadratic differential; Abelian differential.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MathematicalBilliards §10.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Status of the work: being added to MathematicalBilliards (§10.6, §10.12) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Half-translation surface (holomorphic quadratic differentials on closed surfaces)

### Hamiltonian action functional

Also: Action functional A_H; Symplectic action functional; Action spectrum Spec(H).  
For a Hamiltonian H:S¹×M→R on a symplectic manifold, the action of a capped contractible loop is A_H([x,w])=∫₀¹H_t(x(t))dt−∫_{D²}w^*ω, in one sign convention (others reverse both signs). Its critical points are the capped 1-periodic orbits, its critical values form the action spectrum Spec(H), and gluing a sphere A to the capping changes the action by −ω(A).

Built on: Capped periodic orbit; Symplectic area.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [DGFloer §7.C.0 Suppliers and literal convention transport](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower).  
Status of the work: planned for DGFloer, after §7.C.1.  
Needed by 1 paper (not checked):

- [Dustin Connery-Grigg, *Hamiltonian Floer theory on surfaces: linking, positively transverse foliations and spectral invariants*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01274-0): as Hamiltonian action functional (paper's sign convention, on capped contractible loops)

### Hamiltonian Floer complex

Also: CF_*(H,J); Hamiltonian Floer homology; HF_*(H); Floer chain complex.  
For a Floer-regular pair (H,J) on a closed (semipositive) symplectic manifold, CF_*(H,J) consists of formal sums Σa_x̂x̂ over capped 1-periodic orbits with a_x̂∈Z/2 and, for each c, only finitely many nonzero terms of action at least c, graded by the Conley–Zehnder index and a module over the Novikov ring by gluing spheres. The differential counts mod 2 the rigid Floer trajectories between orbits of index difference one, squares to zero by compactness and gluing, and its homology HF_*(H) does not depend on (H,J) up to canonical isomorphism.

Built on: Floer-regular pair; Floer trajectory; Conley–Zehnder index; Hamiltonian action functional; Capped periodic orbit.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DGFloer §7.C.6 Geometric support, finite Laurent and completed matrices](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower); [DGFloer §7.C.6d Complete filtered cyclic grading after monotone completion](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower).  
Status of the work: planned for DGFloer, after §7.C.8.  
Needed by 1 paper (not checked):

- [Dustin Connery-Grigg, *Hamiltonian Floer theory on surfaces: linking, positively transverse foliations and spectral invariants*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01274-0): as Floer chain complex (Z/2 coefficients, Novikov completion)

### Hamiltonian flow

Also: Hamiltonian isotopy generated by H; Flow of a Hamiltonian vector field.  
For a smooth time-dependent function H on a symplectic manifold (M,ω), the Hamiltonian vector field X_(H_t) is defined by ω(X_(H_t),·)=dH_t (some authors use the opposite sign), and the Hamiltonian flow φ_H^t solves ∂_tφ_H^t=X_(H_t)∘φ_H^t with φ_H^0=id. It is defined for all times when H has compact support or M is closed.

Built on: Volume form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DGFloer §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (same); [FukayaTheory §1.2b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (same).  
Needed by 1 paper (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Hamiltonian flow (disc and sphere, one-periodic H compactly supported in the open disc; convention ω(X_H,·)=dH)

### Hamiltonian linear at infinity

Also: Homogeneous Hamiltonian; Function linear at infinity; Function homogeneous of degree one at infinity.  
On a Liouville manifold or sector, or near a subset cylindrical at infinity, with Liouville field Z, a function I is linear at infinity if ZI=I outside a compact set, i.e. I(φ_Z^t(x))=e^tI(x) on the cylindrical end; in symplectization coordinates (r,y) with Z=r∂_r this means I=r·h(y) for a function h on the contact boundary. Its Hamiltonian flow lifts the contact flow of h, so the slope may vary along ∂∞X.

Built on: Liouville manifold; Ideal contact boundary of a Liouville manifold.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DGFloer §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer); [FukayaTheory §2.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory); [DGFloer §From Tau Ceti](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Homogeneous Hamiltonian (near a cylindrical locus, ZI=I outside a compact set)

### Handlebody

Also: Standard handlebody; Genus-g handlebody.  
An (n+1)-dimensional handlebody of genus g is a compact manifold obtained from the ball B^(n+1) by attaching g one-handles, equivalently the boundary connected sum of g copies of S¹×B^n (the ball when g=0). It is orientable when every handle is attached orientably; a standard embedded handlebody in R^(n+1) has unknotted, pairwise unlinked handles.

Built on: Handle attachment; Boundary connected sum.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricTopology §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for GeometricTopology, after §1.3.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Handlebody (smoothly embedded standard handlebodies in R^(n+1))

### Hard Lefschetz property

Also: Lefschetz operator; Hard Lefschetz condition.  
For a graded vector space V=⊕V^k with grading centred at 0, an endomorphism L raising degree by 2 satisfies hard Lefschetz if L^j:V^(-j)→V^j is an isomorphism for all j≥0; equivalently V carries an sl₂-action with L as raising operator and the grading as weight. Multigraded variants fix which grading is centred and the full multidegree of L.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EtaleDualityAndPerverseSheaves §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (wider); [DeligneWeightsAndPurity §9.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (narrower).  
Needed by 1 paper (not checked):

- [Eugene Gorsky, Matthew Hogancamp, Anton Mellit, *Tautological classes and symmetry in Khovanov–Rozansky homology*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0063): as Lefschetz operator (triply graded spaces, F of degree (0,4,2), quantum grading centred at 0)

### Hardt–Simon foliation

For an oriented area-minimizing hypercone with isolated vertex, a Hardt–Simon foliation on either complementary component consists of the positive dilations of a smooth area-minimizing hypersurface asymptotic to the cone, each radial ray meeting a leaf once. The initial leaf is determined up to dilation in the standard setting, and a leading asymptotic coefficient may be used to fix its scale.

Built on: Area-minimizing hypersurface; Blow-down limit of a current; Geometric cone.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricCurrents, after §G6.5.  
Needed by 1 paper (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Hardt–Simon foliation (two sides of a strictly minimizing cone, first Jacobi mode normalized)

### Harmonic Beltrami differential

Also: Harmonic Beltrami coefficient; H^(-1,1).  
On a hyperbolic domain Ω with Poincaré density ρ_Ω, a harmonic Beltrami differential is μ=ρ_Ω⁻¹·conj(φ) for a holomorphic quadratic differential φ, with φ∈A^∞(Ω) for bounded μ. Those with φ∈A²(Ω), equivalently ∫|μ|²ρ_Ω d²z<∞, form the Hilbert space H^(-1,1)(Ω), a model of the tangent space of the Weil–Petersson Teichmüller space at the origin.

Built on: Beltrami coefficient; Bers space; Poincaré metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: the universal Teichmüller space, the Weil–Petersson class and the universal Liouville action.  
Needed by 1 paper (not checked):

- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Harmonic Beltrami differential (on D*, bounded and L² versions)

### Harmonic extension

Also: Solution of the Dirichlet problem; Poisson extension.  
For a compact Riemannian manifold Ω with smooth boundary, every component of which meets ∂Ω, the harmonic extension of boundary data φ is the unique u on Ω with Δ_gu=0 in the interior and u=φ on ∂Ω (componentwise for vector-valued φ); for φ∈H^{1/2}(∂Ω) it is the minimiser of the Dirichlet energy in W^{1,2}(Ω) with trace φ. Extending a function from a subdomain of a manifold by the harmonic extension on each complementary piece is a common use.

Built on: Sobolev space of sections.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [RiemannianGeometry §Scalar Dirichlet problem.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower); [PDE §4.5 Mixed and Neumann problems (D20)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (narrower).  
Status of the work: planned for RiemannianGeometry, after §R5c.  
Needed by 1 paper (not checked):

- [Mikhail Karpukhin, Daniel Stern, *From Steklov to Laplace: free boundary minimal surfaces with many boundary components*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0041): as Harmonic extension (extension of a function or R^(n+1)-valued map from a smooth domain of a closed surface across the complementary disks)

### Harmonic map heat flow along a Ricci flow

Also: Ricci–harmonic map heat flow; Ricci harmonic map flow; Harmonic map heat flow with evolving domain metric.  
Given a Ricci flow g(t) on M and a fixed Riemannian target (N,h), a family of maps F_t:M→N solves the harmonic map heat flow along g(t) if ∂_tF=τ_(g(t),h)(F), the tension field of F for the time-dependent domain metric. For Euclidean target this is ∂_tF^i=Δ_(g(t))F^i componentwise; diffeomorphic solutions push Ricci flow forward to Ricci–DeTurck flow.

Built on: Ricci flow.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [SingularRicciFlows §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SingularRicciFlows) (wider).  
Status of the work: defined in SingularRicciFlows §5.1.  
Needed by 1 paper (not checked):

- [Alix Deruelle, Felix Schulze, Miles Simon, *Initial stability estimates for Ricci flow and 3-dimensional Ricci-pinched manifolds*, Duke Mathematical Journal 174 (2025), no. 17](https://doi.org/10.1215/00127094-2025-0018): as Ricci–harmonic map heat flow (Euclidean target R^n, maps on a domain in M)

### Harmonic map into an NPC space

Also: Harmonic map to an R-tree; Equivariant harmonic map; Energy-minimizing map.  
Let X be a complete metric space of nonpositive curvature (CAT(0)), e.g. an R-tree or H^n. A finite-energy map u:Ω→X is harmonic if it locally minimizes the Korevaar–Schoen energy among maps agreeing with it outside a compact set; for an isometric action of π₁M on X, a π₁M-equivariant map u:M̃→X is harmonic if it minimizes the energy over a fundamental domain among equivariant maps, equivalently is locally energy-minimizing.

Built on: Korevaar–Schoen energy; R-tree; Hyperbolic space; End of an R-tree.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as Harmonic map into an NPC space (R-tree targets (actions without fixed ends) and H³, equivariant maps from M̃)

### Harmonic map ray

Also: Hopf differential ray.  
Fix a closed Riemann surface X of genus ≥2. By Wolf's parametrization, Y↦Hopf(X,Y) is a homeomorphism from Teichmüller space onto the holomorphic quadratic differentials on X; for nonzero Φ the harmonic map ray is s↦Y_s, s≥0, with Y_s the unique marked hyperbolic surface satisfying Hopf(X,Y_s)=sΦ. The ray through a given Y uses Φ=Hopf(X,Y).

Built on: Hopf differential; Teichmüller space; Holomorphic quadratic differential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §7.5.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Harmonic map ray (fixed source X; restriction to s≥1 starts at Y)

### Hat embedded contact homology

Also: ECH-hat; \widehat{ECH}.  
\widehat{ECH}(Y,ξ,Γ) is the homology of the mapping cone of the U-map U:ECC(Y,α,J;Γ)→ECC(Y,α,J;Γ) (with the appropriate degree shift); it is the ECH counterpart of \widehat{HF} and of \widehat{HM}, and its isomorphism class does not depend on the auxiliary choices.

Built on: ECH U-map; Embedded contact homology.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap EmbeddedContactHomologyDictionary ([pull request #6433](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6433), open).  
Needed by 1 paper (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Hat embedded contact homology (F₂ coefficients, class A)

### Hatcher–Waldhausen map

Also: hw; Hatcher's map; G/O→H^∞(*).  
The Hatcher–Waldhausen map hw:G/O→H^∞(*) is the map induced on homotopy fibres over BG by Waldhausen's rigid tube map rt:BO→T_∞, using that BJ factors as c∘rt and that the homotopy fibre of c is the stable h-cobordism space of a point. Geometrically (Hatcher) a homotopy-trivialized stable vector bundle gives an h-cobordism by attaching a disc bundle along the trivialization and smoothing.

Built on: G/O; Stable h-cobordism space; Waldhausen tube space; Homotopy fibration sequence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HomotopySpheres, after §1.7.  
Needed by 1 paper (not checked):

- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Hatcher–Waldhausen map (F/O→H_∞, with a geometric model by disks D_V in {−1≤Q_k^l≤1})

### Heegaard Floer cobordism map

A Spinᶜ cobordism (W,t) induces maps on the corresponding Heegaard Floer theories by composing the handle maps: canonical one- and three-handle operations and holomorphic-triangle maps for two-handles. Source and target structures are the boundary restrictions of t, with coefficient, orientation and grading conventions fixed.

Built on: Handle attachment; Heegaard Floer homology; Pseudoholomorphic polygon; Smooth oriented cobordism; Spinᶜ structure.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeegaardFloer §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [HeegaardFloer §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Heegaard Floer cobordism map (completed minus/infinity and ordinary plus maps over F₂)

### Heegaard Floer generator

Also: Heegaard generator; Intersection generator; T_α∩T_β.  
For a Heegaard diagram (Σ,α,β) of genus g, a generator is an unordered g-tuple of points x_i∈α_i∩β_{σ(i)}, σ a permutation, using every α- and every β-circle exactly once; equivalently a point of T_α∩T_β⊂Sym^g(Σ). In a bordered diagram with 2k α-arcs a generator uses every circle once and exactly k arcs, which determines its idempotent.

Built on: Heegaard diagram; Bordered Heegaard diagram.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [HeegaardFloer §7.1 Cylindrical curves and corrected indices (F5.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower).  
Status of the work: planned for HeegaardFloer, after §7.5.  
Needed by 1 paper (not checked):

- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Heegaard generator (closed and torus-bordered diagrams (one of the two α-arcs))

### Heisenberg nilmanifold

Also: Nil³_b; Circle bundle of degree b over the 2-torus.  
A Heisenberg nilmanifold is a compact quotient of the real three-dimensional Heisenberg group by a lattice; it is a circle bundle over T² of nonzero degree b. Concretely Nil³_{2ν} is R³/⟨σ₁:θ₁↦θ₁+2π, σ₂:(θ₂,θ₃)↦(θ₂+2π,θ₃+2πθ₁), σ₃:θ₃↦θ₃+2π²/ν⟩, and its quotient by ι(θ₁,θ₂,θ₃)=(θ₁+π,−θ₂,−θ₃) is the infranilmanifold I³_ν, a circle bundle over the Klein bottle.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for NilmanifoldsAndNilsequences, after §2.1.  
Needed by 1 paper (not checked):

- [Gao Chen, Jeff Viaclovsky, Ruobing Zhang, *Torelli-type theorems for gravitational instantons with quadratic volume growth*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0020): as Heisenberg nilmanifold (degree 2ν with explicit lattice and its Z/2 infranil quotient)

### Hierarchically hyperbolic group

Also: HHG; G-HHS.  
A finitely generated group G is hierarchically hyperbolic if a Cayley graph of G carries an HHS structure (G,𝔖) such that G acts cofinitely on 𝔖 preserving ⊑, ⊥ and ⋔, with isometries g:CU→C(gU) for all g∈G and U∈𝔖 compatible with the projections π_U and ρ^U_V. Dropping cofiniteness of the action on 𝔖 gives a G-HHS structure.

Built on: Hierarchically hyperbolic space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Inhyeok Choi, *Counting pseudo-Anosovs as weakly contracting isometries*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01358-5): as Hierarchically hyperbolic group (HHGs and G-HHS structures (cofiniteness dropped))

### Hierarchically hyperbolic space

Also: HHS; Hierarchically hyperbolic structure.  
A hierarchically hyperbolic space is a quasi-geodesic metric space X with an index set 𝔖 and, for each U∈𝔖, a δ-hyperbolic space CU and a coarsely Lipschitz projection π_U:X→2^{CU} with uniformly bounded images; 𝔖 carries a nesting partial order ⊑ with a unique maximal element, a symmetric orthogonality relation ⊥ and transversality ⋔ (neither nested nor orthogonal) with relative projections ρ^U_V. These satisfy, with one constant, the axioms of finite complexity, containers, consistency, bounded geodesic image, large links, partial realization and uniqueness.

Built on: Gromov hyperbolic space; Quasi-isometry.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Inhyeok Choi, *Counting pseudo-Anosovs as weakly contracting isometries*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01358-5): as Hierarchically hyperbolic space (general)

### Higher direct image local system

Also: Cohomology local system.  
For a locally topologically trivial family π:X→B and a local system V whose fibre cohomology forms a local system, R^iπ_*V is the ith derived sheaf direct image. Under the fibre-identification hypotheses its stalk is H^i(X_b;V|_(X_b)) and path transport moves both the fibre and coefficients.

Built on: Cohomology with local coefficients.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexComparisonPartII §C5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [MappingClassGroupsAndCanonicalRepresentations §From TauCetiRoadmap.ComplexComparisonPartII](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (same); [SchemeAndStackFoundations §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Higher direct image local system (i=1 for punctured curve families)

### Higher Prym representation

For a finite regular cover of a punctured surface, the subgroup of the pointed mapping class group preserving the covering subgroup acts by uniquely lifting representatives to fix a chosen point over the basepoint. After filling punctures, the induced action on first cohomology of the compactified cover, using inverse pullback for a left action, is a higher Prym representation.

Built on: Branched covering of surfaces; Cohomology with local coefficients; Mapping class group; Punctured surface; Pure mapping class group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MappingClassGroupsAndCanonicalRepresentations §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (same).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Higher Prym representation (stabilizer of a surjection π₁(Σ_(g,n))→H up to H-conjugacy)

### Hilbert C*-module

Also: Hilbert A-module; Hilbert C-star module; Graded Hilbert module.  
For a real or complex C*-algebra A, a right Hilbert A-module is a right A-module E with an A-valued inner product ⟨·,·⟩, A-linear in the second variable, with ⟨x,y⟩*=⟨y,x⟩ and ⟨x,x⟩≥0 vanishing only for x=0, complete in ‖x‖=‖⟨x,x⟩‖^{1/2}. It is countably generated if a countable subset has dense A-linear span, and a Z/2-grading is an orthogonal decomposition E=E₀⊕E₁ (equivalently a self-adjoint unitary involution).

Built on: Real C*-algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeneralizedCohomology §G5.5-Transfer: finite-Clifford modules.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Status of the work: planned for HilbertModules, after §1.1.  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Hilbert C-star module (real C*-algebras, countably generated and Z/2-graded modules)

### Hilbert module bundle

Also: Bundle of finitely generated projective Hilbert A-modules; Hilbert A-module bundle; A-vector bundle.  
For a unital real or complex C*-algebra A, a Hilbert A-module bundle over a manifold is a locally trivial smooth bundle whose fibres are finitely generated projective Hilbert A-modules and whose transition maps are fibrewise A-linear isometric isomorphisms, smooth in the operator norm. It is flat when the transition maps can be chosen locally constant, which gives a canonical flat connection.

Built on: Hilbert C*-module; Flat connection.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HilbertModules, after §5.3.  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Hilbert module bundle (real A, tensored with spinor bundles)

### Hilbert scheme of points

Also: Hilb^n(X); Hilb^n(C²); Douady space; Hilbert–Chow morphism; Reduced Hilbert scheme Hilb^n_0(C²).  
For a quasi-projective variety X, typically a smooth surface, Hilb^n(X) parametrizes zero-dimensional closed subschemes of X of length n; for X=C² its points are the ideals I⊂C[x,y] with dim C[x,y]/I=n, and the Hilbert–Chow morphism Hilb^n(X)→Sym^n(X) sends a subscheme to its support with multiplicities. For a smooth surface it is smooth of dimension 2n (Fogarty) and the Hilbert–Chow morphism is a crepant resolution; the centred version Hilb^n_0(C²) is the preimage of the centre-of-mass-zero locus, of dimension 2n−2.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AlgebraicModuliForArithmeticGeometry §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower); [AlgebraicModuliForArithmeticGeometry §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (wider); [SchemeAndStackFoundations §4.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [JacobianChallenge §C.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallenge) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometry, after §2.1.  
Needed by 1 paper (not checked):

- [Chris Kottke, Frédéric Rochon, *\(L^{2}\)-Cohomology of quasi-fibered boundary metrics*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01253-5): as Hilbert scheme of points (X=C² and the centred Hilb^n_0(C²))

### Hirzebruch surface

Also: F_n; Σ_n; First Hirzebruch surface.  
For n≥0 the Hirzebruch surface F_n is the projectivisation P(O⊕O(n)) of a rank-two bundle over CP¹, a CP¹-bundle over CP¹ and a toric surface whose moment polygon is a trapezoid. F₀=CP¹×CP¹, and F₁ is CP² blown up at one point, diffeomorphic to CP²#(−CP²).

Built on: Blow-up of a complex manifold at a point.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [LogCalabiYauPairs §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (same); [GroebnerGeometry §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroebnerGeometry) (narrower); [FourManifolds §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower).  
Status of the work: defined in LogCalabiYauPairs §5.2.  
Needed by 1 paper (not checked):

- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as First Hirzebruch surface (n=1, with H₂=Z⟨l,e⟩ and its symplectic forms)

### Hitchin base

Also: Base of the Hitchin fibration; Hitchin base space.  
For a complex semisimple Lie algebra with homogeneous basic invariant polynomials p₁,…,p_r of degrees d₁,…,d_r, the Hitchin base over a compact Riemann surface X is ⊕_i H⁰(X,K^(d_i)), and the Hitchin map sends a Higgs bundle (E,φ) to (p₁(φ),…,p_r(φ)). For sl(n,C), or PSL(n,R), the degrees are 2,…,n.

Built on: Holomorphic quadratic differential; Higgs bundle.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [TopologicalMirrorSymmetryForHitchinSystems §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Status of the work: defined in TopologicalMirrorSymmetryForHitchinSystems §3.1.  
Needed by 1 paper (not checked):

- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Hitchin base (PSL(4,R): H⁰(K²)⊕H⁰(K³)⊕H⁰(K⁴))

### Hitchin equations

Also: Hitchin self-duality equations; Self-duality equations on a Riemann surface.  
For a Higgs bundle (E,φ) of degree zero on a compact Riemann surface, Hitchin’s equation for a Hermitian metric H is F_H+[φ,φ*_H]=0, with F_H the curvature of the Chern connection; for nonzero degree F_H is replaced by its trace-free part (projective flatness). For a G-Higgs bundle (P,φ) one seeks a reduction of P to the maximal compact K with F_A+[φ,φ*]=0, φ* defined by the compact conjugation. A solution makes D=∇+φ+φ* a flat connection.

Built on: Higgs bundle; Chern connection; Hermitian metric on a complex vector bundle; Reduction of structure group; Connection on a principal bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anosov representations, convex cocompact actions and properly convex projective domains.  
Needed by 1 paper (not checked):

- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Hitchin equations (G-Higgs bundles via a K-reduction; ordinary traceless Higgs bundles of any degree, projectively flat)

### Hitchin ray

Also: Ray of Higgs bundles; Higgs-field scaling ray.  
For a stable (G-)Higgs bundle (P,φ) and R>0, the Hitchin ray is the family of equivariant harmonic maps and representations h_R obtained by applying the nonabelian Hodge correspondence to (P,Rφ) with the holomorphic structure fixed. It is the R_(>0) part of the C*-orbit, and not a geodesic ray in the symmetric space or in Teichmüller space.

Built on: Nonabelian Hodge correspondence; Higgs bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anosov representations, convex cocompact actions and properly convex projective domains.  
Needed by 1 paper (not checked):

- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Hitchin ray (G-Higgs and ordinary Higgs bundles, R→∞ asymptotics)

### Hitchin representation

Also: Representation in a Hitchin component; Hitchin component.  
Let G be a split real simple Lie group of adjoint type and S a closed orientable surface of genus at least two. A Hitchin component is a connected component of Hom(π₁S,G)/G containing a class ι∘ρ₀ with ρ₀ Fuchsian into PSL(2,R) and ι a principal embedding, and a Hitchin representation is one whose conjugacy class lies in a Hitchin component. For products of simple adjoint groups one requires this in every factor.

Built on: Fuchsian representation; Principal embedding; Adjoint group; Surface group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anosov representations, convex cocompact actions and properly convex projective domains.  
Needed by 1 paper (not checked):

- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Hitchin representation (split adjoint simple groups and their products; PSL(4,R) in particular)

### Hitchin section

Also: Hitchin parametrization; Hitchin slice.  
For a split real adjoint group G and a theta characteristic K^(1/2), the Hitchin section maps the Hitchin base to stable Higgs bundles built from a principal sl₂-triple. For PSL(n,R), E=K^((n−1)/2)⊕…⊕K^(−(n−1)/2) and the Higgs field is a fixed principal nilpotent part (constant subdiagonal entries) plus entries depending on the differentials. Through the nonabelian Hodge correspondence its image parametrizes the Hitchin component.

Built on: Hitchin base; Theta characteristic; Higgs bundle; Principal embedding; Nonabelian Hodge correspondence; Hitchin representation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Status of the work: planned for a new roadmap: Anosov representations, convex cocompact actions and properly convex projective domains.  
Needed by 1 paper (not checked):

- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Hitchin section (PSL(4,R) with the explicit matrix and normalization of the instance)

### Hofer length

Also: Hofer norm of a Hamiltonian; Hamiltonian energy; L^(1,∞) norm.  
For a compactly supported (or, on closed M, normalized) Hamiltonian H on [0,1]×M, its Hofer length is ‖H‖_(1,∞)=∫_0^1(max_x H_t-min_x H_t)dt, the length of the path φ_H^t. The Hofer norm of a Hamiltonian diffeomorphism is the infimum over generating H, and Hofer's distance is d(φ,ψ)=‖φ⁻¹ψ‖.

Built on: Hamiltonian flow; Hamiltonian diffeomorphism.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DGFloer §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer).  
Status of the work: planned for HamiltonianReduction, after §R1a.4.  
Needed by 1 paper (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Hofer length (Hamiltonians on S¹×D and on S², and differences of Hamiltonians)

### Hofer metric

Also: Hofer norm; Hofer distance; Hofer topology.  
The Hofer norm of φ∈Ham(M,ω) is the infimum of ∫₀¹(max_M H_t−min_M H_t)dt over Hamiltonians H with φ^H_1=φ, and d(φ,ψ)=‖φ^{−1}ψ‖ is a bi-invariant metric on Ham(M,ω), non-degenerate by theorems of Hofer, Polterovich and Lalonde–McDuff. Hofer continuity is continuity for this metric.

Built on: Hamiltonian diffeomorphism group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HamiltonianReduction, after §R1a.4.  
Needed by 1 paper (not checked):

- [Dustin Connery-Grigg, *Hamiltonian Floer theory on surfaces: linking, positively transverse foliations and spectral invariants*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01274-0): as Hofer metric (closed symplectic manifolds)

### Hofer–Zehnder capacity

Also: c_HZ.  
c_HZ(U) is the supremum of max H over admissible Hamiltonians on U: smooth H≥0 with compact support in the interior of U, vanishing on a nonempty open set and equal to max H on a nonempty open set, whose Hamiltonian flow has no nonconstant periodic orbit of period at most 1. It is a normalized symplectic capacity.

Built on: Symplectic capacity.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DGFloer §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer); [DGFloerPartII §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloerPartII).  
Status of the work: planned for a new roadmap: symplectic and contact topology and Floer theory: symplectic capacities and ellipsoid embeddings, Legendrian links and exact Lagrangian fillings, monopole Floer homology.  
Needed by 1 paper (not checked):

- [Pazit Haim-Kislev, Yaron Ostrover, *A counterexample to Viterbo’s conjecture*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.5): as Hofer–Zehnder capacity (subsets of R^{2n})

### Holomorphic isometry

Also: Biholomorphic isometry; Isomorphism of Kähler manifolds.  
A holomorphic isometry between Hermitian (for example Kähler) manifolds (M₁,g₁,J₁) and (M₂,g₂,J₂) is a diffeomorphism F with F*g₂=g₁ and dF∘J₁=J₂∘dF. When the structures carry extra data, such as a soliton potential, an isomorphism is additionally required to preserve them.

Built on: Kähler manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexKahlerGeometry, after §6.1.  
Needed by 1 paper (not checked):

- [Yu Li, Bing Wang, *On Kähler Ricci shrinker surfaces*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a1): as Biholomorphic isometry (between Kähler shrinkers, optionally carrying the normalized potential to the model potential)

### Holomorphic sectional curvature

Also: K(v,Jv).  
For a Kähler metric, the holomorphic sectional curvature of a unit vector v is the sectional curvature K(v,Jv) of the J-invariant plane spanned by v and Jv. Constant holomorphic sectional curvature determines the curvature tensor, and with value −4 the sectional curvatures lie in [−4,−1].

Built on: Kähler metric; Riemann curvature tensor.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [BallQuotientsAndComplexHyperbolicLattices §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices); [PositiveScalarCurvature §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveScalarCurvature); [PositiveScalarCurvature §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveScalarCurvature).  
Status of the work: planned for ComplexKahlerGeometry, after §6.3.  
Needed by 1 paper (not checked):

- [Tristan Humbert, *Katok’s entropy conjecture near real and complex hyperbolic metrics*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0023): as Holomorphic sectional curvature (normalization H≡−4 for complex hyperbolic space)

### Holomorphic vector bundle

Also: Holomorphic line bundle; Invertible sheaf; Locally free O_X-module.  
A holomorphic vector bundle of rank r over a complex manifold or complex space X is a complex vector bundle with local trivializations whose transition functions U_α∩U_β→GL_r(C) are holomorphic, equivalently a locally free O_X-module of rank r. A holomorphic line bundle is the case r=1 (an invertible sheaf), with tensor powers L^k and dual L^{−1}=L*.

Built on: Complex analytic space; Tensor product of vector bundles.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [ComplexManifolds §Milestone 7: holomorphic vector and line bundles](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexManifolds) (narrower); [ComplexKahlerGeometry §4.1 Holomorphic bundles and their section sheaves](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Status of the work: planned for ComplexComparisonPartII, after §C0.3.  
Needed by 1 paper (not checked):

- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Holomorphic line bundle (line bundles over a complex space, powers L^k)

### Holomorphic volume form

Also: Holomorphic n-form; Calabi–Yau form.  
A holomorphic volume form on a complex n-manifold is a nowhere-vanishing holomorphic (n,0)-form Ω, equivalently a trivialization of the canonical bundle. In a Calabi–Yau structure it is parallel and normalized against the Kähler form, for example by ω^n=i^(n²)Ω∧Ω̄ or ω^n/n!=(-1)^(n(n-1)/2)(i/2)^nΩ∧Ω̄.

Built on: Canonical bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [CalibratedGeometry §5.3 Special Lagrangian submanifolds, phase and mean curvature](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry).  
Status of the work: defined in CalibratedGeometry §5.3.  
Needed by 1 paper (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Holomorphic volume form (parallel and normalized by ω^n=i^(n²)Ω∧Ω̄)

### Holonomy group

Also: Riemannian holonomy group; Restricted holonomy group.  
For a connection ∇ on a vector bundle over a connected manifold and x∈M, Hol_x(∇)⊂GL(E_x) is the group of parallel transports around piecewise smooth loops based at x, and the restricted holonomy group uses null-homotopic loops; changing x conjugates it. The holonomy group Hol(g) of a Riemannian metric is that of its Levi-Civita connection, a subgroup of O(n) (SO(n) if M is oriented) defined up to conjugacy.

Built on: Parallel transport; Levi-Civita connection.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothBundlesConnections §B5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (wider).  
Needed by 1 paper (not checked):

- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Holonomy group (full Riemannian holonomy)

### Holonomy representation of a (G,X)-structure

Also: Holonomy; Holonomy representation.  
For a (G,X)-manifold M with developing map dev, the holonomy is the homomorphism hol:π₁(M)→G characterized by dev∘γ=hol(γ)∘dev for deck transformations γ. Changing the developing map by g∈G conjugates hol by g, so the holonomy is defined up to conjugacy.

Built on: (G,X)-structure; Developing map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Holonomy representation (general, up to conjugacy)

### HOMFLYPT polynomial

Also: HOMFLY polynomial; HOMFLY-PT polynomial; Framed HOMFLYPT invariant; P_K(a,z).  
The HOMFLYPT polynomial of an oriented link K⊂S³ is the Laurent polynomial P_K(a,z) determined by isotopy invariance, a normalization on the unknot and a skein relation, in one common convention a·P(K₊)−a⁻¹·P(K₋)=z·P(K₀) with P(unknot)=1. In the framed version it is the unique ⟨K⟩∈Z[a^{±1},z^{±1}] (after localization) with K=⟨K⟩·∅ in the framed skein module Sk(S³), which is free of rank one on the empty link; framed and unframed values differ by a power of a given by the framing.

Built on: HOMFLYPT skein module; Link framing.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricTopology §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [GeometricTopology §4.6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for GeometricTopology, after §4.6.5.  
Needed by 1 paper (not checked):

- [Tobias Ekholm, Vivek Shende, *Skeins on branes*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.30): as HOMFLYPT polynomial (framed oriented links in S³, unknot normalized to (a−a⁻¹)/z)

### HOMFLYPT skein module

Also: Framed HOMFLYPT skein module; HOMFLY skein module; Skein module of a 3-manifold; Sk(M).  
For an oriented 3-manifold M, the framed HOMFLYPT skein module Sk(M) is the quotient of the free module over Z[a^{±1},z^{±1}] (or a localization or completion of it) on isotopy classes of framed oriented links in M, including the empty link, by the local relations: positive crossing minus negative crossing equals z times the oriented smoothing; a positive (negative) framing twist multiplies by a (a⁻¹); and a split unknot equals (a−a⁻¹)/z times the diagram without it. Variants use the variables (v,z) or (a,q) with z=q−q⁻¹, unframed links, or one framing variable per component.

Built on: Link framing.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricTopology §4.6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [GeometricTopology §4.6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for GeometricTopology, after §4.6.5.  
Needed by 1 paper (not checked):

- [Tobias Ekholm, Vivek Shende, *Skeins on branes*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.30): as HOMFLYPT skein module (framed skein over Z[a^{±1},z^{±1}] of Lagrangian 3-manifolds, one framing variable per component, z⁻¹-completion; solid torus)

### Homogeneous map of degree zero

Also: Zero-homogeneous map; 0-homogeneous map; Radially constant map.  
A map v:R^m∖{0}→N (or a W^{1,2}_loc map on R^m) is homogeneous of degree zero if v(tx)=v(x) for every t>0 (for almost every x), so v(x)=ω(x/|x|) for a map ω on S^{m−1}; it is nonconstant when ω is. Tangent maps of stationary harmonic maps are of this form (a theorem).

Built on: Sobolev space of maps into a manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SobolevMapsBetweenManifolds, after §10.4.  
Needed by 1 paper (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Zero-homogeneous map (locally Sobolev maps R^m→N)

### Homogeneous Q-valued map

Also: α-homogeneous multiple-valued map; Homogeneous multiple-valued function.  
A Q-valued map u on a domain star-shaped about x is α-homogeneous about x if u(x+t(y−x))=t^α·u(y) whenever t>0 and both points lie in the domain, where t^α·Σ[[a_i]]=Σ[[t^αa_i]] acts on every sheet; at a general centre one first translates coordinates.

Built on: Unordered Q-tuple.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Camillo De Lellis, Jonas Hirsch, Andrea Marchese, Luca Spolaor, Salvatore Stuvard, *Fine structure of the singular set of area-minimizing hypersurfaces modulo $p$*, Acta Mathematica 237 (2026), no. 1](https://doi.org/10.4310/acta.2026.v237.n1.a1): as Homogeneous multiple-valued map (special Q-valued maps, sign retained under dilation)

### Homogeneous valuation

Also: Valuation of degree j.  
A translation-invariant valuation φ is homogeneous of degree α if φ(tK)=t^αφ(K) for all t>0 and all convex bodies K. For continuous valuations on an n-dimensional space only integer degrees 0≤j≤n occur, and Val(V) is the direct sum of its homogeneous components Val_j(V) (McMullen).

Built on: Translation-invariant valuation.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [IntegralGeometryOfConvexBodies §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralGeometryOfConvexBodies); [IntegralGeometryOfConvexBodies §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralGeometryOfConvexBodies).  
Status of the work: planned for IntegralGeometryOfConvexBodies, after §3.3.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Homogeneous valuation (integer degrees 0≤j≤dim V, zero valuations allowed)

### Homological spanning set

Also: Spanning set; Reifenberg spanning set; Čech spanning set; Reifenberg class Č(B,L,G).  
Let B⊂R^n be compact, G an abelian group and L a subgroup of Ȟ_{m−1}(B;G). A compact set E⊂R^n spans L if L is contained in the kernel of the homomorphism Ȟ_{m−1}(B;G)→Ȟ_{m−1}(B∪E;G) induced by inclusion; Reifenberg's original class requires moreover E⊇B. Reifenberg's Plateau problem minimizes H^m over the class of compact sets spanning L.

Built on: Čech homology.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricCurrents, after §G5.  
Needed by 1 paper (not checked):

- [Ulrich Menne, Christian Scharrer, *A priori bounds for geodesic diameter. Part III. A Sobolev–Poincaré inequality and applications to a variety of geometric variational problems*, Duke Mathematical Journal 175 (2026), no. 9](https://doi.org/10.1215/00127094-2025-0051): as Spanning set (general, with the class Č(B,L,G) of H^m-competitors)

### Homologically smooth A∞-category

Also: Smooth A∞-category; Homological smoothness.  
An A∞-category over a field is homologically smooth if its diagonal bimodule is perfect, i.e. quasi-isomorphic to a direct summand of a twisted complex of Yoneda bimodules.

Built on: A∞-module; Twisted complex.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DGAInfinity §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (wider).  
Needed by 1 paper (not checked):

- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Homologically smooth A∞-category (general)

### Homology solid torus

Also: Rational homology solid torus; Integral homology solid torus.  
A homology solid torus is a compact connected oriented 3-manifold M with torus boundary and H_*(M;R)≅H_*(S¹×D²;R) for the coefficient ring R (Z: integral; Q: rational). Knot exteriors in integral homology spheres are integral homology solid tori.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricTopology, after §5.1.  
Needed by 1 paper (not checked):

- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Homology solid torus (integral)

### Homology torsion growth

Also: Torsion growth; Normalized torsion growth.  
For a residually finite group G of type F and a residual chain (Γ_k), the torsion growth in degree i is limsup_k log|tors H_i(Γ_k;Z)|/[G:Γ_k].

Built on: Residual chain; Group of type F.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FinitenessAndDualityOfGroups, after §8.4.  
Needed by 1 paper (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Homology torsion growth (limsup along a residual chain)

### Homotopy coherent nerve

Also: Simplicial nerve; Coherent nerve.  
For a simplicially enriched category C, its homotopy coherent nerve N(C) is the simplicial set whose n-simplices are simplicial functors 𝔖[Δⁿ]→C, where 𝔖[Δⁿ] has objects 0,…,n and mapping simplicial set from i to j (i≤j) the nerve of the poset of subsets of {i,…,j} containing i and j, composition being union (empty for i>j). If all mapping spaces of C are Kan complexes, N(C) is a quasi-category (∞-category).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Manuel Krannich, Alexander Kupers, *The Disc-structure space*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.25): as Homotopy coherent nerve (Kan-enriched categories)

### Homotopy group

Also: Relative homotopy group; Fundamental group; π_n(X,x₀); π_n(X,A,x₀).  
For a pointed space (X,x₀) and n≥1, π_n(X,x₀) is the set of homotopy classes rel boundary of maps (I^n,∂I^n)→(X,x₀), a group (the fundamental group for n=1), abelian for n≥2. For a subspace A∋x₀ the relative homotopy set π_n(X,A,x₀) consists of homotopy classes of maps (I^n,∂I^n,J^{n−1})→(X,A,x₀), J^{n−1} the closure of ∂I^n∖(I^{n−1}×{0}); it is a group for n≥2 (abelian for n≥3) and fits into the long exact sequence of the pair. For a Lagrangian L⊂M, π₂(M,L) is represented by discs with boundary on L.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AlgebraicTopology §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology); [AlgebraicTopology §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology); [FukayaTheory §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Homotopy group (π₁, π₂ of manifolds and Lagrangians, and the relative group π₂(M,L) of discs with boundary on L)

### Homotopy move of immersed curves

Also: Reidemeister move for curve diagrams; Triple-point move; Bigon move; Triangle move; Reidemeister III move; Reidemeister II move.  
Consider a finite family of generic immersed curves or arcs on a surface, i.e. transverse with only double points. A homotopy move is a local change supported in a disk. The monogon move (I) creates or removes an empty monogon. The bigon move (II) creates or removes an empty bigon between two strands through a tangency. The triangle move (III) passes one strand across the crossing of two others through a triple point. Endpoints and the configuration outside the disk are fixed, and orientations are carried along.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for KnottedSurfaceMovies, after §3.1.  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Triple-point move (triangle (triple-point, III) move for oriented curve configurations); Local bigon move (oriented bigon move (II) only through non-dangerous tangencies, i.e. bigons giving opposite arrows and a quadratic potential term)

### Homotopy of G₂-structures

Also: Deformation of G₂-structures; Homotopy class of G₂-structures.  
Two G₂-structures on a 7-manifold are homotopic if they are joined by a continuous path of G₂-structures (positive 3-forms), with no torsion-freeness required along the path; on a spin manifold this is equivalent to homotopy of the corresponding nowhere-vanishing spinor fields up to sign. They are homotopic up to diffeomorphism if one is homotopic to the pullback of the other by a diffeomorphism.

Built on: G₂-structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Homotopy of G₂-structures (closed spin 7-manifolds, up to diffeomorphism)

### Hopf map

Also: Hopf fibration; Hopf bundle.  
The Hopf map η:S³→S² sends (z₁,z₂) in the unit sphere of C² to [z₁:z₂]∈CP¹≅S², equivalently a unit quaternion q to qiq⁻¹ in the unit imaginary quaternions. It is a principal S¹-bundle whose class generates π₃(S²)≅Z.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CharacteristicClasses §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (same); [FourManifolds §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower).  
Needed by 1 paper (not checked):

- [Matthias Kreck, Yang Su, *Mapping class group of manifolds which look like 3-dimensional complete intersections*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0036): as Hopf map (quaternionic formula; composed with embedded 2-spheres)

### Horizontal covariant derivative of a null pair

Also: Projected covariant derivative; ∇₃ and ∇₄ derivatives.  
For a null pair (e₃,e₄) with horizontal structure H, the horizontal covariant derivative of a horizontal vector field Y along any vector X is ∇_XY=π(D_XY), the H-projection of the Levi-Civita derivative D, extended to horizontal covariant tensors by the Leibniz rule (∇_XU)(Y₁,…,Y_k)=X(U(Y₁,…,Y_k))−Σ_jU(…,∇_XY_j,…). One writes ∇₃=∇_{e₃}, ∇₄=∇_{e₄}, and ∇U for the horizontal tensor of one higher rank obtained by differentiating along horizontal directions; it is compatible with g restricted to H.

Built on: Horizontal tensor of a null pair; Levi-Civita connection; Covariant derivative of a tensor field.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LorentzianGeometry, after §4.4.  
Needed by 1 paper (not checked):

- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Horizontal covariant derivative (Levi-Civita projected derivatives, iterated words in ∇₃,∇₄,∇)

### Horizontal foliation of a quadratic differential

Also: Horizontal foliation; Vertical foliation; Horizontal measured foliation.  
For a nonzero holomorphic quadratic differential Φ, the horizontal foliation has as leaves the curves on which Φ is real and positive, i.e. Im z=const in natural coordinates z=x+iy, with transverse measure |dy|; the vertical foliation uses Re z=const with |dx|. A zero of order m is an (m+2)-prong singularity, and multiplying Φ by c>0 multiplies both transverse measures by √c.

Built on: Holomorphic quadratic differential; Natural coordinate of a quadratic differential; Measured foliation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Horizontal foliation (horizontal and vertical measured foliations of holomorphic quadratic differentials)

### Horizontal Hodge dual

Also: Horizontal dual; Horizontal trace and anti-trace.  
Given an oriented orthonormal pair (e₁,e₂) of the horizontal structure of a null pair, with horizontal area form ∈ (∈₁₂=1), the horizontal Hodge dual is (*ψ)_a=∈_{ab}ψ_b on horizontal 1-forms and (*U)_{ab}=∈_{ac}U_{cb} on horizontal 2-tensors; with it tr U=δ^{ab}U_{ab}, the antitrace ∈^{ab}U_{ab}, the symmetric trace-free part, div ψ, curl ψ=∈^{ab}∇_aψ_b and (∇̂⊗ψ)_{ab}=∇_aψ_b+∇_bψ_a−δ_{ab}div ψ are defined. The analogous dual of a curvature-type 4-tensor uses the spacetime volume form, (*R)_{αβμν}=½ε^{ρσ}{}_{μν}R_{αβρσ}.

Built on: Horizontal tensor of a null pair; Horizontal covariant derivative of a null pair.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LorentzianGeometry, after §4.4.  
Needed by 1 paper (not checked):

- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Horizontal Hodge dual (four-dimensional, ∈₁₂=1, dual on the last index pair for curvature)

### Horizontal tensor of a null pair

Also: Horizontal structure; Non-integrable horizontal structure; S-tangent tensor.  
For a null pair (e₃,e₄) on a time-oriented Lorentzian manifold with g(e₃,e₄)=−2, the horizontal structure H is the g-orthogonal complement of span(e₃,e₄), spacelike of codimension two and not necessarily integrable. A horizontal covariant tensor is one satisfying U(X₁,…,X_k)=U(πX₁,…,πX_k) with π(X)=X+½g(X,e₃)e₄+½g(X,e₄)e₃ the orthogonal projection onto H; norms use the positive-definite restriction of g to H. When H is tangent to the spheres of a double null foliation these are the S-tangent tensors.

Built on: Null frame; Lorentzian metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LorentzianGeometry, after §4.4.  
Needed by 1 paper (not checked):

- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Horizontal tensor (four-dimensional, oriented orthonormal horizontal pair (e₁,e₂))

### Horizontal trajectory of a quadratic differential

Also: Horizontal leaf; Trajectory.  
A horizontal trajectory of a quadratic differential φ is a maximal curve along which φ(γ(t))γ′(t)²>0, that is, Im w is constant in natural parameters. Critical (singular) trajectories end at a zero or pole; at a zero of order k exactly k+2 horizontal directions emanate.

Built on: Natural parameter of a quadratic differential.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MathematicalBilliards §10.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Status of the work: planned for TeichmullerGeometry, after §7.5.  
Needed by 1 paper (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Horizontal trajectory (holomorphic differentials on possibly infinite-type surfaces)

### Horoball

Also: Horoball in hyperbolic space.  
A horoball in hyperbolic space H^n is a sublevel set {x: β_ξ(x)≤c} of a Busemann function centred at an ideal point ξ, a closed region isometric to {t≥1} in the upper half-space model. In that model a horoball centred at ∞ is {t≥c}, and one centred at a finite point is a closed Euclidean ball tangent to the boundary there, intersected with H^n.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BallQuotientsAndComplexHyperbolicLattices §1.5 The boundary, boundary stabilisers and the Heisenberg group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (narrower).  
Status of the work: planned for GeometricTopology, after §7.1.  
Needed by 1 paper (not checked):

- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Horoball (closed horoballs in H³)

### Horocusp

Also: Horoball cusp neighbourhood; Cusp neighbourhood.  
A horocusp of a complete hyperbolic manifold H^n/Γ is the image int(H)/Γ_H of the interior of a horoball H centred at a parabolic fixed point, where Γ_H is its stabiliser and the interiors of the translates γH with γ∉Γ_H are disjoint from int(H). Its boundary is the quotient of a horosphere by Γ_H, a flat torus in the rank-two case in dimension three.

Built on: Horoball; Horosphere; Cusp of a hyperbolic manifold; Parabolic subgroup of a Kleinian group; Flat torus.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GeometricTopology §7.3.1 Cusp lattices, shapes and horoball patterns](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for GeometricTopology, after §7.3.1.  
Needed by 1 paper (not checked):

- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Horocusp (rank-two horocusps in hyperbolic 3-manifolds)

### Horocycle

A horocycle in the hyperbolic plane is a curve orthogonal to every geodesic ending at a fixed ideal point ξ, i.e. a level set of a Busemann function at ξ; it has geodesic curvature 1. In the upper half-plane horocycles centred at ∞ are horizontal lines and the others are Euclidean circles tangent to R at their centre.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [BallQuotientsAndComplexHyperbolicLattices §1.5 The boundary, boundary stabilisers and the Heisenberg group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (wider).  
Status of the work: defined in BallQuotientsAndComplexHyperbolicLattices §1.5.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Horocycle (horocyclic arcs in ideal triangles centred at their ideal vertices)

### Horocyclic foliation of an ideal triangle

Also: Horocyclic foliation; Partial horocyclic foliation.  
In an ideal hyperbolic triangle, the three pairwise tangent horocyclic arcs centred at the ideal vertices bound a central region; the partial horocyclic foliation consists of the arcs of horocycles centred at each ideal vertex lying between that vertex and the central region, which is left unfoliated. Its transverse measure is hyperbolic arclength along the sides, and it is the structure preserved by Thurston's stretch maps.

Built on: Horocycle; Ideal polygon.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Horocyclic foliation (ideal triangles complementary to a maximal lamination)

### Hybrid norm

Also: Hybrid ring; Hybrid Banach ring A_r; Hybrid circle.  
The hybrid norm on C is ‖c‖_hyb=max(|c|_0,|c|_∞), with |·|_0 the trivial absolute value. For 0<r<1, the hybrid ring A_r is the Banach ring of Laurent series f=Σ_α c_αt^α with ‖f‖=Σ_α‖c_α‖_hyb r^α<∞, hence with finitely many negative terms. Its Berkovich spectrum is homeomorphic to the closed disc of radius r. The centre corresponds to the t-adic seminorm r^(ord_0), and z≠0 to f↦|f(z)|^(log r/log|z|).

Built on: Berkovich spectrum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TropicalAndBerkovichArithmetic §0.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (same).  
Needed by 1 paper (not checked):

- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Hybrid ring and hybrid norm (hybrid norm on C and hybrid ring A_(e^(−1)))

### Hybrid space

Also: Hybrid analytification; X^hyb; Hybrid topology.  
For a degeneration X→D* defined over the hybrid ring A_r, the hybrid space X^hyb is the Berkovich analytification of X over A_r, with its structure map to M(A_r), the closed disc of radius r. Its fibre over 0 is the non-archimedean analytification X_K^an over K=C((t)), and its fibre over t≠0 is the complex manifold X_t (Gelfand–Mazur). It thus topologises X_K^an⊔⨆_(t≠0)X_t, so that measures on the X_t can converge to measures on X_K^an.

Built on: Berkovich analytification; Hybrid norm.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TropicalAndBerkovichArithmetic §0.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (same).  
Needed by 1 paper (not checked):

- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Hybrid space (hybrid analytification of a polarised Calabi–Yau degeneration)

### Hyper-Kähler rotation

Also: Matching of K3 surfaces; Donaldson matching.  
For hyper-Kähler K3 surfaces (Σ_±,ω_I^±,ω_J^±,ω_K^±), a hyper-Kähler rotation is an isometry r:Σ_+→Σ_− with r*ω_K^−=−ω_K^+ and r*(ω_I^−+iω_J^−)=e^{iθ}(ω_I^+−iω_J^+) for a gluing angle θ; for θ=π/2, the case used in ordinary twisted connected sums, this means r*ω_I^−=ω_J^+ and r*ω_J^−=ω_I^+.

Built on: Hyper-Kähler structure; K3 surface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for K3Surfaces, after §2.1.  
Needed by 1 paper (not checked):

- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Hyper-Kähler rotation (general gluing angle θ (extra-twisted))

### Hyperbolic convex hull

The hyperbolic convex hull of a set of ideal boundary points is the intersection of closed hyperbolic half-spaces whose ideal closures contain the set. Equivalently it is the closed geodesically convex hull of geodesics joining pairs of distinct prescribed ideal points.

Built on: Asymptotic boundary.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Polylogarithms §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Polylogarithms).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Hyperbolic convex hull (ideal Jordan curves in hyperbolic space)

### Hyperbolic dome

Also: Convex hull boundary component.  
The dome of a domain Ω on the ideal sphere of H³ is the component of the boundary of its hyperbolic convex hull construction facing Ω, equivalently the boundary of the convex hull of the complement of Ω. For a planar Jordan domain in the upper-half-space model it is the envelope of hemispheres based on disks contained in Ω.

Built on: Hyperbolic convex hull.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricTopology, after §7.1.  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Hyperbolic dome (two domes bounding the convex hull of a Jordan curve)

### Hyperbolic length of a measured lamination

Also: Length function; ℓ_X(λ).  
For a hyperbolic surface X and a measured lamination λ, ℓ_X(λ) is obtained by integrating hyperbolic arc length along the leaves against the transverse measure. It is the unique continuous, positively homogeneous extension of Σh_iℓ_X(γ_i) from weighted multicurves, and is jointly continuous on Teichmüller space times ML(S).

Built on: Measured geodesic lamination; Hyperbolic surface.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TeichmullerGeometry §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Length of a measured lamination (closed hyperbolic surfaces)

### Hyperbolic rank

Also: Higher hyperbolic rank.  
For a Riemannian manifold with sectional curvature at most −1, it has (higher) hyperbolic rank if along every geodesic γ there is a nonvanishing Jacobi field J such that J(t) and γ̇(t) span a plane of sectional curvature −1 for all t; the hyperbolic rank is the minimal dimension, over geodesics, of the space of such fields.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RiemannianGeometry, after §2.1.  
Needed by 1 paper (not checked):

- [Tristan Humbert, *Katok’s entropy conjecture near real and complex hyperbolic metrics*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0023): as Higher hyperbolic rank (existence of one such field along every geodesic)

### Hyperbolic surface

Also: Complete hyperbolic surface; Hyperbolic structure on a surface.  
A hyperbolic surface is a connected, usually oriented, surface with a Riemannian metric of constant curvature −1 that is complete as a metric space, its boundary (if any) consisting of closed geodesics, i.e. totally geodesic. Hyperbolic surfaces are compared by (orientation-preserving) isometries; on closed oriented surfaces of genus at least two they correspond, by uniformization, to complex structures.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexCurveModuli §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexCurveModuli) (same).  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Hyperbolic surface (closed surfaces and compact surfaces with totally geodesic boundary)

### Hyperbolization procedure

Also: Hyperbolization; Fibred product construction; Williams functor; Hyperbolizing cell; Asphericalization procedure.  
A hyperbolization procedure assigns to each (foldable) n-dimensional cell complex X a non-positively curved space H(X) with a map H(X)→X, compatible with inclusions of subcomplexes, such that subcomplexes go to locally convex subspaces, links of H(X) are PL homeomorphic to links of X (so manifolds go to manifolds), and H(X)→X is surjective on integral homology. The standard template is the fibred product H_S(X)={(x,s)∈X×S: f(x)=g(s)} of a folding f:X→σ^n with a fixed hyperbolizing cell g:S→σ^n, σ^n a simplex or cube.

Built on: Foldable complex; Locally CAT(κ) space; Polyhedral complex; Link of a vertex in a cube complex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: polyhedral, simplicial and cubical complexes and their links.  
Needed by 1 paper (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Hyperbolization procedure (fibred-product template with hyperbolizing cell over a simplex or cube)

### Hypercube of chain complexes

An ℓ-dimensional hypercube of complexes consists of graded modules C^ε at ε∈{0,1}^ℓ and face maps D^η:C^ε→C^(ε+η) of homological degree |η|-1 satisfying the cubical differential relations. Over characteristic two these are Σ_(θ≤η)D^(η-θ)D^θ=0, and shifting vertex degrees by -|ε| makes the sum of all face maps a degree -1 total differential.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeegaardFloer §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [CombinatorialHeegaardFloer §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer).  
Status of the work: planned for SpectralSequencesAndConvergence, after §5.1.  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Hypercube of chain complexes (Floer surgery hypercubes over F₂, depth filtration -|ε|)

### Hyperelliptic locus

Also: Hyperelliptic component; Hyperelliptic stratum component.  
In a stratum of abelian or quadratic differentials, the hyperelliptic locus consists of (X,q) such that X has a holomorphic involution with genus-zero quotient preserving q (for an abelian differential, with ι*ω=−ω). Hyperelliptic connected components of strata are those consisting of such differentials.

Built on: Stratum of quadratic differentials; Abelian differential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Hyperelliptic locus (strata of quadratic differentials, with involution fixing each γ_i setwise and reversing it)

### Hyperkähler quotient

Also: Hyperkähler reduction; HKLR quotient; Hyperkähler moment map.  
Let a compact Lie group G act on a hyperkähler manifold (X,g,I,J,K) preserving g,I,J,K, with an equivariant hyperkähler moment map μ=(μ_I,μ_J,μ_K):X→g^*⊗R³, each component a moment map for the corresponding Kähler form. For a central value ζ such that G acts freely on μ^{−1}(ζ), the quotient μ^{−1}(ζ)/G with the metric induced by Riemannian submersion is a hyperkähler manifold of dimension dim X−4dim G (Hitchin–Karlhede–Lindström–Roček).

Built on: Hyperkähler manifold; Kähler manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HyperkahlerAndQuaternionKahlerGeometryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Chris Kottke, Frédéric Rochon, *\(L^{2}\)-Cohomology of quasi-fibered boundary metrics*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01253-5): as HyperKähler quotient (compact G, free action on the level set)

### Hyperkähler rotation

For a hyperkähler manifold (g,I,J,K), every aI+bJ+cK with a²+b²+c²=1 is again a parallel Kähler complex structure for g. A hyperkähler rotation replaces the distinguished complex structure, and correspondingly the triple of Kähler forms, by its image under an element of SO(3), keeping the metric fixed.

Built on: Hyperkähler manifold.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [K3Surfaces §5.2 Twistor families and continuation (K5.B)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3Surfaces) (narrower).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Hyperkähler rotation (complex dimension two)

### Hyperkähler triple

Also: Definite triple; Hyperkähler 2-form triple.  
On an oriented Riemannian four-manifold (M,g), a hyperkähler triple is a triple (ω₁,ω₂,ω₃) of closed self-dual two-forms with ω_α∧ω_β=2δ_αβ dvol_g. Conversely, on an oriented four-manifold a triple of closed two-forms with ω_α∧ω_β=2δ_αβ μ for a positive volume form μ determines a unique metric g with dvol_g=μ for which the forms are self-dual, so the triple can serve as the metric datum.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HyperkahlerAndQuaternionKahlerGeometryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Hyperkähler triple (general four-dimensional case, used as the metric datum)

### Hyperplane arrangement in general position

Also: Generic hyperplane arrangement.  
A finite set of distinct linear hyperplanes in an n-dimensional vector space is in general position if any m of them intersect in a subspace of codimension min(m,n), equivalently any at most n of their defining covectors are linearly independent. For affine arrangements one requires any m≤n of them to meet in codimension m and any n+1 to have empty intersection.

Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings). Places: [SubspaceTheorem §6.5 General position](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SubspaceTheorem) (same).  
Status of the work: defined in SubspaceTheorem §6.5.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Hyperplane arrangement in general position (linear hyperplanes in R^n)

### Hypersymplectic structure

Also: Hypersymplectic triple.  
A hypersymplectic structure on an oriented 4-manifold is a definite triple of closed 2-forms; each ω_i is then symplectic.

Built on: Definite triple of 2-forms.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Hongyi Liu, *A compactness theorem for hyperkähler 4-manifolds with boundary*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0037): as Hypersymplectic triple (general)

### Hölder extension property

Also: α-Hölder extension property; Lipschitz extension property (α=1).  
For metric spaces X,Y and α∈(0,1], the pair (X,Y) has the α-Hölder extension property if there is L≥1 such that for every subset Z⊂X and every λ>0, every map f:Z→Y with d(f(z),f(z′))≤λd(z,z′)^α extends to F:X→Y with d(F(x),F(x′))≤Lλd(x,x′)^α. For α=1 this is the Lipschitz extension property.

Built on: Hölder space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for InjectiveMetricSpacesAndTightSpans, after §2.3.  
Needed by 1 paper (not checked):

- [Stefan Wenger, Robert Young, *Constructing Hölder maps to Carnot groups*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1007): as Hölder extension property (pairs of Carnot groups / Heisenberg group with CC distances)
