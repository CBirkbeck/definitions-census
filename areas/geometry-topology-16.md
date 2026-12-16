# Geometry & topology: definitions 1501 to 1600 of 1633

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Symplectic Dehn twist

Also: Dehn–Seidel twist; Generalized symplectic Dehn twist; Squared Dehn twist; Picard–Lefschetz transformation.  
On T*S^n with the round metric, let σ_t be the normalized geodesic flow on the complement of the zero section and r a smooth function on [0,∞) with r(t)=π near 0 (up to the standard model), r(t)=0 for t≥ε; the model twist τ(ξ)=σ_{r(|ξ|)}(ξ), extended by the antipodal map on the zero section, is a compactly supported symplectomorphism. For a Lagrangian sphere L⊂(M,ω) with a parametrization S^n≅L, transplanting τ by a Weinstein neighbourhood gives the Dehn–Seidel twist τ_L, whose compactly supported symplectic isotopy class is independent of the cutoff and neighbourhood (a lemma).

Built on: Symplectomorphism; Tubular neighbourhood.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CotangentLagrangian, after §4.7.  
Needed by 1 paper (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Dehn–Seidel twist (Lagrangian 2-spheres in symplectic 4-manifolds, and the squared twist τ_L²)

### Symplectic embedding

Also: Symplectic embedding of subsets of R^{2n}.  
A symplectic embedding of a symplectic manifold (U,ω) into (V,ω′) is a smooth embedding φ:U→V with φ*ω′=ω. For arbitrary subsets U,V⊂(R^{2n},ω_std), U embeds symplectically into V if some symplectic embedding of an open neighbourhood of U (in some conventions, a symplectomorphism of R^{2n}) maps U into V; symplectic embeddings preserve volume.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for HamiltonianSystems, after Layer 2.  
Needed by 1 paper (not checked):

- [Pazit Haim-Kislev, Yaron Ostrover, *A counterexample to Viterbo’s conjecture*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.5): as Symplectic embedding (subsets of (R^{2n},ω_std); the extension convention for non-open subsets is unspecified in the paper)

### Symplectic filling

Also: Weak symplectic filling; Strong symplectic filling; Weak filling; Strong filling.  
Let (Y,ξ) be a closed cooriented contact 3-manifold, ξ oriented by dα for a positive contact form α. A weak symplectic filling is a compact symplectic 4-manifold (W,ω) with ∂W=Y as oriented manifolds (boundary orientation) and ω|_ξ>0. A strong filling is one with a Liouville vector field V (L_Vω=ω) defined near ∂W, pointing outward, with ι_Vω|_Y a positive contact form for ξ; equivalently a collar of ∂W is symplectomorphic to ((−ε,0]×Y,d(e^tα)).

Built on: Contact structure; Contact form; Collar.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SymplecticFieldTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory) (narrower).  
Status of the work: planned for ContactGeometry, after §4.3.  
Needed by 1 paper (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Weak symplectic filling (weak, dimension four); Strong symplectic filling (strong, dimension four)

### Symplectic isotopy

Also: Symp₀(M,ω); Identity component of the symplectomorphism group; Symplectomorphism isotopic to the identity.  
A symplectic isotopy of (M,ω) is a smooth family (φ_t)_{t∈[0,1]} of symplectomorphisms with φ₀=id; equivalently (for closed M, or with compact supports) φ_t is the flow of a time-dependent vector field X_t with ι_{X_t}ω closed for every t. Symp₀(M,ω) is the set of time-one maps of symplectic isotopies, the path component of the identity in Symp(M,ω).

Built on: Symplectomorphism; Smooth isotopy.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HamiltonianReduction §R1a.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction) (same); [HamiltonianReduction §R1a.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction) (narrower).  
Needed by 1 paper (not checked):

- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Symplectic isotopy (closed symplectic manifolds; Symp₀ as time-one maps)

### Symplectic systolic ratio

Also: Systolic ratio; Sys(A).  
For a convex domain A⊂R^{2n}, Sys(A)=c_EHZ(A)^n/(n!·Vol(A)), with Vol the Lebesgue measure; it is invariant under symplectic linear maps and scaling and equals 1 for the ball. Viterbo's conjecture asserted Sys(A)≤1 for all convex A.

Built on: Ekeland–Hofer–Zehnder capacity.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DGFloer, after §6.5.  
Needed by 1 paper (not checked):

- [Pazit Haim-Kislev, Yaron Ostrover, *A counterexample to Viterbo’s conjecture*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.5): as Symplectic systolic ratio (convex domains in R^{2n})

### Symplectic vector bundle

A symplectic vector bundle is a real vector bundle with a continuous (smooth, in the smooth category) family of nondegenerate skew-symmetric bilinear forms on its fibres. Its structure group reduces to Sp(2n,R), and further to U(n) by a compatible complex structure; pullbacks of tangent bundles of symplectic manifolds are standard examples.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothBundlesConnections §B2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (same); [CotangentLagrangian §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/CotangentLagrangian) (narrower).  
Needed by 1 paper (not checked):

- [Mohammed Abouzaid, Sylvain Courte, Stéphane Guillermou, Thomas Kragh, *Twisted generating functions and the nearby Lagrangian conjecture*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0052): as Symplectic vector bundle (smooth, pullbacks φ*T(T*M))

### Symplectomorphism action on the Fukaya category

Also: Induced autoequivalence of the Fukaya category; ϕ(L) as a brane.  
A symplectomorphism φ preserving the admissibility and grading data acts on Lagrangian branes by pushing forward the submanifold with its orientation, Spin structure and grading, and, by pushing forward all Floer data, induces an A∞-autoequivalence of the Fukaya category, well defined up to quasi-isomorphism, with HF(φL,φL′)≅HF(L,L′), hence an exact autoequivalence of the split-closed derived Fukaya category. Hamiltonian-isotopic symplectomorphisms induce isomorphic functors; on a category presented by generators L_i the action is the bimodule (X,Y)↦hom(X,φ(Y)).

Built on: Fukaya category; Symplectomorphism; Lagrangian brane; A∞-module; Split-closed derived category.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [FukayaTheory §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower).  
Status of the work: planned for FukayaTheory, after §9.2.  
Needed by 1 paper (not checked):

- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Action of a symplectomorphism on the Fukaya category (bimodule model on finitely many generators; exact autoequivalence of D^πF(M,Λ))

### Systole of a contact form

Also: Minimal period of closed Reeb orbits; sys(α); Systole of a star-shaped domain.  
The systole of a contact form α on a closed manifold is the minimum of the periods of its closed Reeb orbits, +∞ if there are none; the minimum is attained because the set of periods is closed and bounded away from 0. For a strictly star-shaped domain A⊂C^n, sys(A) is the systole of λ₀ restricted to ∂A, the minimal action of closed characteristics on ∂A.

Built on: Contact form; Reeb vector field; Closed characteristic; Strictly star-shaped domain.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SymplecticFieldTheory, after §0.1.  
Needed by 1 paper (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Systole of a contact form (contact forms on closed manifolds); Systole of a domain (boundaries of star-shaped domains in C^n with λ₀)

### Tangent cone of a subset

Also: Bouligand tangent cone; Contingent cone; Tangent cone of a corner domain.  
For a subset A of R^n (or of a manifold, in charts) and a∈A, the tangent cone Tan(A,a) is the closed cone of vectors v=lim t_k⁻¹(x_k−a) for sequences x_k∈A, x_k→a, t_k↓0. For a submanifold with corners it is the cone of velocities of C¹ curves entering A, given in local model coordinates by nonnegativity in the active boundary directions and vanishing in the normal directions.

Built on: Geometric cone; Submanifold with corners.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [NonlinearProgrammingOptimality §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonlinearProgrammingOptimality); [VariationalAnalysisAndMetricRegularity §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VariationalAnalysisAndMetricRegularity).  
Status of the work: planned for DeRhamCohomologyAndDuality, after §2.1.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Tangent cone (inward tangent cone of a compact submanifold with corners)

### Tangent flow of a Ricci flow

Also: Ricci flow tangent flow; Parabolic blow-up limit of a Ricci flow.  
For a Ricci flow g(t) with singular time 0 and a point x, a tangent flow at (x,0) is a pointed smooth Cheeger–Gromov limit, along a subsequence λ_j→∞, of the parabolic rescalings g_j(s)=λ_jg(s/λ_j), s<0, based at x, together with the correspondingly rescaled potential functions when these are used. For Type-I flows such limits exist and are self-similar flows of gradient shrinking solitons (a theorem).

Built on: Ricci flow; Cheeger–Gromov convergence; Gradient Ricci soliton; Type I Ricci flow singularity.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Poincare3D §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Poincare3D); [Poincare3D §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Poincare3D).  
Status of the work: planned for RicciFlow, after §3.3.  
Needed by 1 paper (not checked):

- [Tobias Holck Colding, William P. Minicozzi II, *Singularities of Ricci flow and diffeomorphisms*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00157-1): as Tangent flow (future singular points of admissible (e.g. Type-I) flows, with potential normalization)

### Tangent point of a pair of disjoint open sets

Also: Tangent point; True tangent; Two-sided tangent point.  
For disjoint open sets Ω⁺,Ω⁻⊂R^N, a point x∈∂Ω⁺∩∂Ω⁻ is a tangent point if there is a unit vector u such that for every aperture a∈(0,1) some r>0 makes ∂Ω⁺∪∂Ω⁻ disjoint from X_a(x,u)∩B(x,r), with one component of X_a(x,u)∩B(x,r) contained in Ω⁺ and the other in Ω⁻; the hyperplane x+u^⊥ is then the tangent at x. For a single domain Ω one takes Ω⁺=Ω and Ω⁻ the interior of its complement.

Built on: Two-sided cone.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: harmonic measure on rough domains: corkscrews, Harnack chains, NTA, chord-arc and John domains.  
Needed by 1 paper (not checked):

- [Ian Fleschler, Xavier Tolsa, Michele Villa, *Carleson’s \(\varepsilon ^{2}\) conjecture in higher dimensions*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01337-w): as Tangent point of a pair of open sets (pairs of disjoint open sets in R^(n+1))

### Tangential boundary coordinates on the unit tangent bundle

Also: Boundary tangential parametrization; Tangential identification of lens data.  
For an inward or outward unit vector v at a boundary point with outward normal ν, its tangential boundary coordinate is w=v-g(v,ν)ν. The inverse on |w|<1 is w-√(1-|w|²)ν for inward vectors and w+√(1-|w|²)ν for outward vectors, with |w|=1 the glancing boundary.

Built on: Unit normal field; Unit tangent bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RiemannianManifoldsWithConvexBoundary §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (same).  
Needed by 1 paper (not checked):

- [Plamen Stefanov, Gunther Uhlmann, and András Vasy, *Local and global boundary rigidity and the geodesic X-ray transform in the normal gauge*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.1): as Boundary tangential parametrization (metric comparison of lens data)

### Tangential k-type

Also: Tangential 2-type; θ-structure.  
Two manifolds M,N of the same dimension have the same tangential k-type if there are a map θ:B→BO and lifts M→B, N→B of their stable tangent classifying maps that are k-connected; a θ-structure on M is a lift of its stable tangent classifier along θ, equivalently a stable bundle map from τ_M to θ*γ. The minimal such B is the k-th Moore–Postnikov stage of M→BO, so the tangential k-type of M is well defined up to equivalence over BO.

Built on: Stable tangent bundle; Classifying map of a bundle; k-connected map; Universal bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [StringOrientation §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StringOrientation) (narrower); [TangentialBordism §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TangentialBordism) (narrower).  
Status of the work: planned for TangentialBordism, after §2.2.  
Needed by 1 paper (not checked):

- [Manuel Krannich, Alexander Kupers, *The Disc-structure space*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.25): as Tangential type (k=2, with no connectivity assumption on M,N)

### Taub–NUT space

Also: Taub–NUT metric; Taub–NUT gravitational instanton.  
The Taub–NUT space is R⁴≅C² with the complete hyperkähler metric given by the Gibbons–Hawking ansatz over R³ with V=1+1/(2r), r the distance to the origin, g=V g_{R³}+V^{−1}Θ²; it has cubic volume growth (ALF).

Built on: Gibbons–Hawking ansatz.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HyperkahlerAndQuaternionKahlerGeometryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Gao Chen, Jeff Viaclovsky, Ruobing Zhang, *Torelli-type theorems for gravitational instantons with quadratic volume growth*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0020): as Taub-NUT space (V₀=1+1/(2r))

### Taut foliation

A codimension-one foliation of a closed manifold is taut if every leaf meets some closed transversal. Other characterizations (a single closed transversal meeting all leaves; a transverse volume-preserving flow; absence of generalized Reeb components) are used for smooth foliations of closed 3-manifolds and must be stated in low regularity.

Built on: Foliation; Closed transversal; Leaf of a foliation.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [GeometricTopology §10.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology).  
Status of the work: planned for GeometricTopology, after §10.2.  
Needed by 1 paper (not checked):

- [Tao Li, *Taut foliations of 3-manifolds with Heegaard genus 2*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0038): as Taut foliation (closed 3-manifolds, transverse-circle definition, topological foliations)

### Teichmüller disk

Also: Complex Teichmüller geodesic; Teichmüller disc.  
For a Riemann surface X and a nonzero holomorphic quadratic differential Φ, the Teichmüller disk is the image in Teichmüller space of the SL₂(R)-orbit of the flat structure of Φ (affine maps of its natural coordinates) modulo SO(2); it is the union of the Teichmüller rays from X in the directions e^(iθ)Φ and is a holomorphic isometric embedding of the hyperbolic plane of curvature −4.

Built on: Teichmüller geodesic ray; Holomorphic quadratic differential; Teichmüller space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TeichmullerGeometry §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry).  
Status of the work: planned for TeichmullerGeometry, after §7.5.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Teichmüller disk (closed surfaces, all phases e^(2iθ)Φ of a fixed Φ)

### Teichmüller geodesic ray

Also: Teichmüller ray; Teichmüller geodesic line.  
For a Riemann surface X and a nonzero holomorphic quadratic differential Φ, the Teichmüller ray is the family of marked surfaces obtained by replacing the natural coordinates z=x+iy of Φ by K^(1/2)x+iK^(−1/2)y with K≥1, so that the identity is the Teichmüller map of dilatation K. With K=e^(2t) it is a unit-speed geodesic ray for the Teichmüller metric; allowing 0<K<1 gives the Teichmüller line.

Built on: Holomorphic quadratic differential; Natural coordinate of a quadratic differential; Teichmüller space; Teichmüller metric.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TeichmullerGeometry §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry); [TeichmullerGeometry §Examples](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry).  
Status of the work: planned for TeichmullerGeometry, after §7.5.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Teichmüller ray (affine parameter K=t≥1 (coordinates √t dx+i dy/√t); t>0 for the line)

### Tensor field

Also: (r,s)-tensor field; Symmetric two-tensor field.  
A tensor field of type (r,s) on a smooth manifold M is a smooth section of TM^{⊗r}⊗T*M^{⊗s}; symmetric covariant two-tensors are sections of Sym²T*M. A Riemannian metric g identifies vectors with covectors (raising and lowering indices), defines contractions and a pointwise inner product and norm on tensors.

Built on: Pointwise norm of a tensor.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [RicciFlow §1.1 Section and metric API (R1.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (narrower).  
Status of the work: defined in RicciFlow §1.1.  
Needed by 1 paper (not checked):

- [Tobias Holck Colding, William P. Minicozzi II, *Singularities of Ricci flow and diffeomorphisms*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00157-1): as Tensor field (Riemannian manifolds; symmetric two-tensors)

### Tensor power of a line bundle

Also: L^{⊗p}; Pluricanonical power.  
For a (holomorphic, smooth complex or algebraic) line bundle L and an integer p≥0, L^p=L^{⊗p} is the p-fold tensor product, with transition functions g_{ab}^p when L has transition functions g_{ab}; L⁰ is the trivial bundle and L^{−p}=(L^*)^{⊗p}. Products of p local sections of L are local sections of L^p, and c₁(L^p)=p·c₁(L).

Built on: First Chern class.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [AInfCohomology §AI.1.2 Décalage along an invertible ideal and its derived functor](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Tensor power of a holomorphic line bundle (holomorphic line bundles, especially pluricanonical powers K_X^p)

### Tensor product of vector bundles

Also: Tensor product bundle; Tensor power of a line bundle; Endomorphism bundle.  
For vector bundles E,F (real, complex or holomorphic) over the same base, E⊗F is the bundle with fibres E_x⊗F_x and transition functions g_E⊗g_F. Tensor powers of a line bundle L use L^0 the trivial line and L^(−m)=(L*)^(⊗m); Hom(E,F)≅E*⊗F and End E=Hom(E,E).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothBundlesConnections §B2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (narrower); [ComplexManifolds §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexManifolds) (same).  
Needed by 1 paper (not checked):

- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Tensor product bundle (holomorphic bundles; powers of K and End(E))

### Thin part

Also: ε-thin part; Thick–thin decomposition; M_{<ε}; Thick part.  
For a Riemannian manifold or orbifold M and ε>0, the ε-thin part is {x∈M: inj(x)<ε} and the thick part is its complement. Variants use ≤ instead of <, or the minimal displacement of the deck group instead of the injectivity radius, which changes ε by a factor two.

Built on: Injectivity radius; Locally symmetric space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [BallQuotientsAndComplexHyperbolicLattices §Layer 4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices); [SingularRicciFlows §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SingularRicciFlows).  
Status of the work: planned for RealSemisimpleLieGroups, after §5.6.  
Needed by 1 paper (not checked):

- [Mikołaj Frączyk, Sebastian Hurtado, Jean Raimbault, *Topological complexity of arithmetic locally symmetric spaces*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01394-1): as Thin part (locally symmetric orbifolds Γ\X, strict inequality inj<R (written M_{≤R}))

### Thom–Mather stratified space

Also: Smoothly stratified space; Stratified pseudomanifold; Regular part; Singular stratum.  
A smoothly (Thom–Mather) stratified space is a Hausdorff, locally compact, second-countable space X with a locally finite partition into smooth manifolds (strata) satisfying the frontier condition, together with control data: for each stratum S a neighbourhood T_S, a retraction π_S:T_S→S and a radial function ρ_S:T_S→[0,∞) with ρ_S^{−1}(0)=S, compatible on overlaps (π_S∘π_R=π_S and ρ_S∘π_R=ρ_S for S<R), so that X is locally a bundle of cones over each stratum. The regular part is the union of the open dense top strata, the other strata are singular, and the depth is the maximal length of a chain of strata.

Built on: Stratification.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [AlgebraicTopologyPartII §16.1b Tubes, control data and normalisation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopologyPartII) (same); [AlgebraicTopologyPartII §16.1a Smooth stratified spaces, the incidence order and Whitney's condition (b)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopologyPartII) (same).  
Status of the work: defined in AlgebraicTopologyPartII §16.1b.  
Needed by 1 paper (not checked):

- [Chris Kottke, Frédéric Rochon, *\(L^{2}\)-Cohomology of quasi-fibered boundary metrics*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01253-5): as Smoothly stratified space (compact smoothly stratified spaces with regular part and depth)

### Thurston compactification

Also: Thurston boundary; Thurston's compactification of Teichmüller space.  
Let C be the set of isotopy classes of essential simple closed curves on S. The map T(S)→P(R_{≥0}^C), X↦[ℓ_X(α)]_α, is an embedding, and the closure of its image is a closed ball whose boundary is the image of PML(S) under [λ]↦[i(λ,α)]_α. Thus X_n→[λ] iff there are c_n>0 with c_nℓ_(X_n)(α)→i(λ,α) for every α.

Built on: Teichmüller space; Hyperbolic length function; Geometric intersection number; Space of projective measured laminations; Simple closed curve on a surface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Thurston compactification (closed surfaces of genus ≥2)

### Thurston metric

Also: Thurston's asymmetric metric; Lipschitz metric; Asymmetric Lipschitz metric.  
For marked hyperbolic surfaces X,Y of the same finite type, d_Th(X,Y)=log inf Lip(f), the infimum over Lipschitz maps (or homeomorphisms) f:X→Y homotopic to the change of marking. For complete finite-area surfaces Thurston proved that the infimum is attained, that d_Th(X,Y)=log sup_α ℓ_Y(α)/ℓ_X(α) over essential simple closed curves, and that d_Th is an asymmetric metric on Teichmüller space; for surfaces with geodesic boundary the class of admissible maps (homeomorphisms, maps sending boundary to boundary) must be specified.

Built on: Teichmüller space; Marked surface; Hyperbolic length function.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Thurston metric (closed surfaces of genus ≥2; directed distance); Lipschitz distance for surfaces with boundary (surfaces with geodesic boundary: homeomorphisms in the marking class, and the boundary-to-boundary Lipschitz-map variant)

### Thurston stretch ray

Also: Stretch ray; Stretch line; Thurston stretch map.  
Given a hyperbolic surface Y and a maximal geodesic lamination λ, the stretch ray is the family of hyperbolic surfaces obtained by applying to each complementary ideal triangle the canonical map that preserves its horocyclic foliation and multiplies arclength along the leaves of λ by a factor k≥1, and gluing these consistently. Thurston uses k=e^t, giving a directed geodesic for the Thurston metric; allowing 0<k<1 gives the stretch line.

Built on: Maximal geodesic lamination; Horocyclic foliation of an ideal triangle; Thurston metric; Directed geodesic; Teichmüller space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 1 paper (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Thurston stretch ray (closed surfaces; factor √t, t≥1 for the ray and t>0 for the oriented line)

### Tilt excess

Also: L² tilt excess; Scale-invariant tilt excess; Tilt-excess.  
For a k-varifold V in R^N (e.g. that of an immersed submanifold), a k-plane P and a ball B_r(a) or a cylinder C_r over P, the tilt excess is r^{−k}∫|P_x−P|²d‖V‖(x) over that region, with P_x the approximate tangent plane and |·| the Hilbert–Schmidt norm of the difference of orthogonal projections. Normalizations vary: division by the mass instead of r^k, the factor ½ (for hypersurfaces giving 1−⟨ν,e⟩²), or taking the square root.

Built on: Varifold; Weight measure of a varifold; Approximate tangent plane; Tilt function of a hypersurface.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricCurrents §G6.3.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (narrower).  
Status of the work: planned for Varifolds, after §7.5.  
Needed by 1 paper (not checked):

- [Costante Bellettini, *Extensions of Schoen–Simon–Yau and Schoen–Simon theorems via iteration à la De Giorgi*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01317-0): as Tilt excess (immersed hypersurfaces in cylinders C_R over the horizontal plane; square root of R^{−n}∫(1−⟨ν,e_{n+1}⟩²)dμ, no division by mass)

### Tilt function of a hypersurface

Also: Tilt function; Sine of the tangent-plane angle.  
For a hypersurface in R^{n+1} with unit normal ν and a fixed unit vector e, the tilt relative to the hyperplane e^⊥ is √(1−⟨ν,e⟩²)∈[0,1], the sine of the angle between the tangent plane and e^⊥. It does not depend on the sign of ν, and 1−⟨ν,e⟩²=½|P_T−P_{e^⊥}|² for the orthogonal projections onto the planes.

Built on: Unit normal field.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricCurrents §G6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents).  
Status of the work: planned for RiemannianGeometry, after §R5a.2.  
Needed by 1 paper (not checked):

- [Costante Bellettini, *Extensions of Schoen–Simon–Yau and Schoen–Simon theorems via iteration à la De Giorgi*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01317-0): as Tilt function (relative to the horizontal hyperplane e_{n+1}^⊥)

### Tits alternative

Also: Strong Tits alternative; Relative Tits alternative; Tits alternative relative to a class of groups.  
A group G satisfies the Tits alternative if every subgroup is virtually solvable or contains a free subgroup of rank two; the weak version asks this only for finitely generated subgroups. More generally G satisfies the Tits alternative relative to a class C of groups if every (finitely generated) subgroup lies in C or contains a free subgroup of rank two.

Built on: Virtually solvable group.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AbelianSchemesAndArithmeticModuliPartII §B2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuliPartII).  
Status of the work: planned for a new roadmap: group theory: virtual and residual properties, polycyclic groups and the Tits alternative, separability and profinite rigidity, orderable groups and Hughes-free division rings.  
Needed by 1 paper (not checked):

- [Camille Horbez, *The Tits alternative for the automorphism group of a free product*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01329-w): as Tits alternative (all subgroups, C = virtually solvable groups); Relative Tits alternative (relative to a specified class C, all subgroups)

### Tits cone

Also: Tits cone of a Coxeter group.  
For a Coxeter system (W,S) with canonical representation on V and simple roots α_s, the fundamental chamber in the dual is C={f∈V*: f(α_s)≥0 for all s∈S} and the Tits cone is U=∪_{w∈W}wC. It is a convex cone, W acts properly discontinuously on its interior I, and U=V* iff W is finite.

Built on: Coxeter diagram.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [KacMoody §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody) (narrower).  
Status of the work: planned for RootSystems, after §3.5.  
Needed by 1 paper (not checked):

- [Jingyin Huang, *Labeled four cycles and the \(K(\pi ,1)\)-conjecture for Artin groups*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01294-w): as Tits cone (interior I of the Tits cone)

### Topological entropy

Also: Topological entropy of a flow; Topological entropy of a metric.  
For a continuous map T of a compact metric space, h_top(T)=lim_(ε→0)limsup_n (1/n)log N(n,ε), with N(n,ε) the maximal cardinality of an (n,ε)-separated set; equivalently the open-cover definition of Adler–Konheim–McAndrew. For a flow one uses its time-one map, and for a Riemannian metric its geodesic flow on SM.

Built on: Geodesic flow.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalErgodicTheory §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (wider); [ClassicalErgodicTheory §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (same).  
Needed by 1 paper (not checked):

- [Tristan Humbert, *Katok’s entropy conjecture near real and complex hyperbolic metrics*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0023): as Topological entropy of a metric (time-one map of the geodesic flow of a metric)

### Topological groupoid

Also: Locally compact groupoid.  
A topological groupoid is a groupoid G⇉G⁰ whose arrow and unit spaces carry topologies for which source, range, unit inclusion, inversion and multiplication on the fibre product G^(2)=G×_(s,r)G (subspace topology) are continuous. In operator-algebraic settings G and G⁰ are required to be locally compact Hausdorff.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LieGroupoidsPoisson §G0.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieGroupoidsPoisson) (wider).  
Needed by 1 paper (not checked):

- [Omar Mohsen, *Tangent groupoid and tangent cones in sub-Riemannian geometry*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0013): as Topological groupoid (locally compact Hausdorff)

### Topologically contracting homeomorphism

Also: Topologically expanding homeomorphism; Topologically attracting fixed point; Topologically hyperbolic fixed point.  
A homeomorphism g of a Hausdorff space X is topologically contracting if there is x∈X with g^n(y)→x as n→∞ for every y∈X; x is then the unique fixed point of g. It is topologically expanding if g⁻¹ is topologically contracting.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PoincareBendixson, after §1.1.  
Needed by 1 paper (not checked):

- [Thomas Barthelmé, Steven Frankel, Kathryn Mann, *Orbit equivalences of pseudo-Anosov flows*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01332-1): as Topologically contracting homeomorphism (homeomorphisms of leaves and of the plane)

### Torsion-free G₂-structure

Also: Closed and coclosed G₂-structure; Parallel G₂-structure.  
A G₂-structure φ is torsion-free if ∇^{g_φ}φ=0; by Fernández–Gray this is equivalent to dφ=0 and d(*_φφ)=0, and it implies Hol(g_φ)⊂G₂ and that g_φ is Ricci-flat.

Built on: G₂-structure; Holonomy group; Levi-Civita connection.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Torsion-free G₂-structure (general)

### Torsion-free hypersymplectic structure

A hypersymplectic triple ω on a 4-manifold X is torsion-free if d(Q^(ij)ω_j)=0 for each i, where Q is the matrix q of the definite triple normalized to determinant one and (Q^(ij)) is its inverse. Equivalently, the 3-form dt₁∧dt₂∧dt₃-Σω_i∧dt_i on X×T³ is a torsion-free G₂-structure. Hyperkähler triples are torsion-free.

Built on: Hypersymplectic structure; Definite triple of 2-forms.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Hongyi Liu, *A compactness theorem for hyperkähler 4-manifolds with boundary*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0037): as Torsion-free hypersymplectic triple (general)

### Total mean curvature

Also: Integral of mean curvature.  
The total mean curvature of an oriented immersed surface (or hypersurface) is ∫H dA, for a fixed mean curvature normalization and orientation, when integrable. For frontal surfaces where H dA extends smoothly across non-immersed points, the extended density is integrated over the parameter domain.

Built on: Mean curvature.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RandomClosedSetsAndBooleanModels §Constants and intrinsic volumes.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomClosedSetsAndBooleanModels).  
Status of the work: planned for RiemannianGeometry, after §R5a.2.  
Needed by 1 paper (not checked):

- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Total mean curvature (Epstein–Poincaré surfaces, H averaged, H da=|S(f⁻¹)|²/ρ_Ω d²z≥0)

### Totally ideal quadrilateral

Also: (4,0)-ideal quadrilateral.  
In a bifoliated plane, a totally ideal quadrilateral is an open set Q bounded by four leaves l_1,l_3∈F^+ and l_2,l_4∈F^−, with l_i making a perfect fit with l_(i+1) (indices mod 4). In addition, an F^−-leaf meets l_1 iff it meets l_3, and an F^+-leaf meets l_2 iff it meets l_4.

Built on: Perfect fit; Bifoliated plane.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: pseudo-Anosov flows, bifoliated planes and lozenges.  
Needed by 1 paper (not checked):

- [Thomas Barthelmé, Steven Frankel, Kathryn Mann, *Orbit equivalences of pseudo-Anosov flows*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01332-1): as Totally ideal quadrilateral (general)

### Trace of a (1,1)-form

Also: tr_ω α; Trace with respect to a Hermitian metric.  
For a positive (1,1)-form ω=i g_{ab̄}dz^a∧dz̄^b on a complex m-manifold and a real (1,1)-form α=i a_{ab̄}dz^a∧dz̄^b, the trace is tr_ωα=g^{ab̄}a_{ab̄}, the trace of the endomorphism g^{−1}a; equivalently mα∧ω^{m−1}=(tr_ωα)ω^m. In particular tr_ωω=m.

Built on: Hermitian vector bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexKahlerGeometry §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (wider).  
Needed by 1 paper (not checked):

- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Trace of a (1,1)-form (general)

### Trace on symmetric tensors

Also: Metric trace; Multiplication by the metric; Trace-free decomposition.  
With a metric, tr:S^mV*→S^(m−2)V* contracts two slots, tr f=Σ_i f(e_i,e_i,·,…) for an orthonormal basis, and its adjoint is L(h)=Sym(h⊗g) for the instance’s normalization of the inner product. S^mV* decomposes orthogonally as ⊕_k L^k(S_0^(m−2k)V*), with S_0 the trace-free tensors.

Built on: Symmetric tensor field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HodgeClassesForJacquetLanglands §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeClassesForJacquetLanglands) (same); [SchurWeyl §9.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SchurWeyl) (narrower).  
Needed by 1 paper (not checked):

- [Tristan Humbert, *Katok’s entropy conjecture near real and complex hyperbolic metrics*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0023): as Trace and metric multiplication on symmetric tensors (tr, L and the trace-free decomposition)

### Trace space of an algebra

Also: Cyclic quotient; Zeroth Hochschild homology; Cyclic equivalence; A/[A,A].  
For an associative algebra A over a commutative ring, its trace space is A/[A,A], the quotient by the span of the commutators ab−ba; it equals the zeroth Hochschild homology HH₀(A). For a topological algebra such as a complete path algebra one divides by the closure of [A,A]. Two elements (e.g. potentials) with the same image are cyclically equivalent; for paths this identifies a cycle with its cyclic rotations.

Built on: Completed path algebra.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [HochschildHomologyAndHKR §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HochschildHomologyAndHKR) (narrower); [HochschildHomologyAndHKR §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HochschildHomologyAndHKR) (narrower).  
Status of the work: planned for HochschildHomologyAndHKR, after §3.1.  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Trace space (general algebras and completed path algebras, closure of the commutator span); Cyclic equivalence (cyclic equivalence of potentials in a completed path algebra, i.e. equality in its completed trace space)

### Trace-free second fundamental form

Also: Traceless second fundamental form; Umbilicity tensor; Å; h°.  
For an oriented hypersurface Σ^n with scalar second fundamental form h and unaveraged mean curvature H=tr h, the trace-free second fundamental form is h°=h−(H/n)g_Σ; it vanishes exactly at umbilic points and |h°|²=|h|²−H²/n. For surfaces h°=h−(H/2)g_Σ.

Built on: Second fundamental form; Mean curvature; Induced metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RiemannianGeometry, after §R5a.2.  
Needed by 1 paper (not checked):

- [Michael Eichmair, Thomas Koerber, Jan Metzger, Felix Schulze, *Huisken–Yau-type uniqueness for area-constrained Willmore spheres*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0045): as Trace-free second fundamental form (surfaces in Riemannian 3-manifolds)

### Transgression

Also: Cohomology transgression; Transgressive class.  
For a fibration F→E→B with fibre F over b₀, a class x∈H^{q−1}(F) is transgressive if its coboundary δx∈H^q(E,F) lies in the image of p*:H^q(B,b₀)→H^q(E,F); the transgression sends x to the classes y∈H^q(B) with p*y=δx, well defined modulo an indeterminacy, and agrees with the differential d_q:E_q^{0,q−1}→E_q^{q,0} of the Serre spectral sequence. Conversely a class on B pulling back to zero on E has transgressive preimages in H^{q−1}(F), defined after choosing a nullhomotopy or cochain primitive.

Built on: Homotopy fibre.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TangentialBordism §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TangentialBordism) (narrower).  
Status of the work: planned for AlgebraicTopology, after §5.5.  
Needed by 1 paper (not checked):

- [Alexander Kupers, Oscar Randal-Williams, *On diffeomorphisms of even-dimensional discs*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1040): as Cohomology transgression (fibre sequence TOP(2n)/O(2n)→BO(2n)→BTOP(2n), spherical evaluation of the transgressed class)

### Translated point

Also: Translated point of a contactomorphism; α-translated point.  
For a contact form α on M and a contactomorphism φ with φ*α=e^gα, a point x is an α-translated point of φ if g(x)=0, i.e. (φ*α)_x=α_x, and φ(x) lies on the Reeb orbit of x, φ(x)=Fl^{R_α}_t(x) for some t∈R. The notion depends on α.

Built on: Contactomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §2.3.  
Needed by 1 paper (not checked):

- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Translated point (elements of Cont_0)

### Translating soliton

Also: Translator; Translating solution of mean curvature flow.  
A translating soliton with velocity v∈R^N∖{0} is an immersed submanifold Σ such that M_t=Σ+tv is a mean curvature flow, equivalently H=v^⊥, the normal projection of v, at every point.

Built on: Mean curvature flow; Mean curvature.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RiemannianGeometry §R4.9.6b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry); [RiemannianGeometry §R4.9.6a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry).  
Status of the work: planned for a new roadmap: mean curvature flow: smooth, Brakke and level set flows, self-similar solutions and singularities.  
Needed by 1 paper (not checked):

- [Jason D. Lotay, Felix Schulze, Gábor Székelyhidi, *Ancient solutions and translators of Lagrangian mean curvature flow*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-023-00143-5): as Translating soliton (Lagrangian translators in C^n with v=κe_z, nontrivial (H not identically zero))

### Translation length function

Also: Length function of a group action; Translation length; Projective length function; Abelian length function.  
For an action of a group Γ by isometries on a metric space X, ℓ(γ)=inf_{x∈X}d(x,γx). It is conjugation invariant, so a point of [0,∞)^C for the set C of conjugacy classes; its projective class lies in P(C)=(R^C∖0)/R_{>0}. For R-trees the infimum is attained and ℓ≡0 iff (for finitely generated Γ) there is a global fixed point; ℓ is abelian if ℓ=|μ| for a homomorphism μ:Γ→R.

Built on: Minimal group action on an R-tree; Hyperbolic space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FreeGroupsAndLimitGroups §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups) (narrower); [BallQuotientsAndComplexHyperbolicLattices §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (narrower).  
Status of the work: planned for FreeGroupsAndLimitGroups, after §9.3.  
Needed by 1 paper (not checked):

- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as Length function of a group action on an R-tree (Γ-trees and actions on H³ through ρ:Γ→SL(2,C))

### Translation-invariant valuation

Also: Val(V); Continuous translation-invariant valuation.  
A valuation φ on convex bodies of V is translation invariant if φ(K+x)=φ(K) for all x∈V. Val(V) denotes the continuous (Hausdorff metric) translation-invariant valuations; it is a Banach space under the norm sup{|φ(K)|:K⊂B} for a fixed ball B, and GL(V) acts on it by (g·φ)(K)=φ(g⁻¹K).

Built on: Valuation on convex bodies.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [IntegralGeometryOfConvexBodies §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralGeometryOfConvexBodies); [IntegralGeometryOfConvexBodies §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralGeometryOfConvexBodies).  
Status of the work: planned for IntegralGeometryOfConvexBodies, after §2.1.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Translation-invariant valuation (continuous, the space Val(V))

### Transverse contact structure on a Seifert fibered space

Also: Canonical contact structure of a Seifert manifold; Seifert invariant contact structure; S¹-invariant transverse contact structure.  
On a Seifert fibered 3-manifold Y=S(N) with its circle action, an S¹-invariant positive cooriented contact structure transverse to the oriented fibres; equivalently ξ=ker η for an S¹-invariant connection 1-form η on the orbifold circle bundle whose curvature has the sign making η∧dη>0. Such structures exist when the orbifold degree of N is negative (in the paper's orientation convention), and they are unique up to isotopy among invariant transverse contact structures (theorems).

Built on: Seifert fibered space; Contact structure; Euler class of an orbifold vector bundle; Connection on a vector bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §1.4.  
Needed by 1 paper (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Canonical contact structure (Seifert manifolds S(N) with deg N<0)

### Transverse pair of flags

Also: Transverse flags; Transversality of flags.  
Let P⁺,P⁻ be opposite parabolic subgroups of a real semisimple Lie group G. Points x∈G/P⁺ and y∈G/P⁻ are transverse if their stabilizers are opposite parabolics, equivalently their parabolic subalgebras satisfy p_x+p_y=g, equivalently (x,y) lies in the unique open G-orbit of G/P⁺×G/P⁻ (the orbit of (P⁺,P⁻)). When P⁻ is conjugate to P⁺ both flags lie in one flag manifold.

Built on: Flag manifold; Parabolic subgroup.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RealSemisimpleLieGroups, after §4.4.  
Needed by 1 paper (not checked):

- [Jeremy Kahn, François Labourie, Shahar Mozes, *Surface groups in uniform lattices of some semi-simple groups*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a2): as Transverse flag (pairs of flags for the sl₂-parabolic and its opposite)

### Transversely orientable foliation

Also: Coorientable foliation; Co-orientable foliation; Transversely oriented foliation.  
A codimension-one foliation is transversely orientable if its foliation atlas can be chosen with all coordinate changes increasing in the transverse coordinate, i.e. with a consistent positive transverse direction. For C¹ foliations this is orientability of the normal line bundle TM/TF, equivalently existence of a vector field transverse to F.

Built on: Foliation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GeometricTopology §10.1 Codimension-one foliations, Reeb components and Reeb stability](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for GeometricTopology, after §10.1.  
Needed by 1 paper (not checked):

- [Tao Li, *Taut foliations of 3-manifolds with Heegaard genus 2*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0038): as Coorientable foliation (topological and differentiable codimension-one foliations)

### Triangular Möbius band

Also: Sadowsky's triangular Möbius band.  
The triangular Möbius band is the piecewise-linear, non-smooth and non-injective isometric map I₀:M_√3→R³ obtained by folding a 1×√3 strip: the two end flaps are folded in to form a rhombus, which is then folded in half. Equivalently M_√3 is cut into a symmetric trapezoid divided into three triangles, each mapped by a linear isometry.

Built on: Flat Möbius band; Isometric embedding.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: left out: specific to one paper.  
Needed by 1 paper (not checked):

- [Richard Evan Schwartz, *The optimal paper Moebius band*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.5): as Triangular Möbius band (the limiting example of aspect ratio √3)

### Trivial bifoliated plane

Also: Product bifoliated plane; Trivially bifoliated plane.  
A bifoliated plane (P,F^+,F^−) is trivial if some homeomorphism P→R² carries F^+ and F^− to the foliations by horizontal and vertical lines; otherwise it is nontrivial. The orbit space of an Anosov flow is trivial exactly when the flow is orbit equivalent to the suspension of an Anosov diffeomorphism of the torus (a theorem of Barbot and Fenley).

Built on: Bifoliated plane.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: pseudo-Anosov flows, bifoliated planes and lozenges.  
Needed by 1 paper (not checked):

- [Thomas Barthelmé, Steven Frankel, Kathryn Mann, *Orbit equivalences of pseudo-Anosov flows*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01332-1): as Trivial bifoliated plane (general)

### Trivial quiver with potential

Also: Trivial QP.  
A quiver with potential (Q,W) is trivial if W is cyclically equivalent to a linear combination of 2-cycles and the cyclic derivatives ∂_aW span the space of arrows. Up to right-equivalence (a lemma), the arrows then come in pairs a_i,b_i with opposite endpoints and W=Σa_ib_i. The vertex set is kept even for vertices without arrows; the Jacobian algebra is R.

Built on: Quiver with potential; Cyclic derivative; Right-equivalence of quivers with potential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Trivial quiver with potential (general)

### Tubing of surfaces

Also: Ambient connected sum; Interior connected sum; Tubing.  
Given two oriented (immersed or embedded) surfaces in a 4-manifold and an embedded arc joining them with interior disjoint from both, tubing removes small disks around the arc endpoints and joins the boundary circles by the circle-bundle tube over the arc, oriented compatibly. The result is the ambient connected sum along the arc, whose based class depends on the group element of the arc with whiskers.

Built on: Tubular neighborhood.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourManifolds §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds); [GeometricTopology §4.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology).  
Status of the work: planned for FourManifolds, after §3.2.  
Needed by 1 paper (not checked):

- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Tubing (embedded or immersed surfaces; interior connected sums K#rG)

### Twist torus

Also: Hyperbolic twist torus; Twist torus of a multicurve.  
Given a multicurve γ=(γ₁,…,γ_k) on S and a hyperbolic structure Y on S∖γ with geodesic boundary whose paired boundary components have equal lengths ℓ_i, the twist torus is the set of points of M_g obtained by regluing Y along γ with arbitrary twists τ∈R^k. It is the image of an immersion of a finite quotient of ∏R/ℓ_iZ; for a pants decomposition Y is determined by the lengths.

Built on: Multicurve; Fenchel–Nielsen coordinates; Moduli space of Riemann surfaces.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §7.3.  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Twist torus (arbitrary multicurves, pants decompositions in particular)

### Twisted complex

Also: Tw(A); Split-closure Tw^π(A); Perfect module; Idempotent completion of twisted complexes.  
A twisted complex over an A∞-category A is a finite formal direct sum ⊕_i X_i[k_i] of shifted objects with a strictly lower-triangular matrix δ of degree-one morphisms satisfying the Maurer–Cartan equation Σ_d μ^d(δ,…,δ)=0; they form the pretriangulated A∞-category Tw(A), the triangulated envelope of A. Its idempotent (split) closure Tw^π(A) adjoins direct summands; a module or bimodule is perfect if it is quasi-isomorphic to a direct summand of a twisted complex of Yoneda (bi)modules.

Built on: A∞-category; A∞-module.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [DGAInfinity §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (same); [DGAInfinity §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (same).  
Status of the work: defined in DGAInfinity §5.2.  
Needed by 1 paper (not checked):

- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Twisted complex (tw(F) and tw^π(F) of the Fukaya category; perfect modules and bimodules)

### Twisted connected sum

Also: TCS G₂-manifold; Kovalev twisted connected sum; Extra-twisted connected sum; Rectangular twisted connected sum.  
Given ACyl Calabi–Yau threefolds V_± with K3 cross-sections Σ_± and a hyper-Kähler rotation r:Σ_+→Σ_−, the twisted connected sum glues truncations of S¹×V_± along their boundaries T²×Σ_± by a map exchanging the extra circle with the circle of the cylindrical end and acting by r on Σ; for long necks the resulting closed G₂-structure is perturbed (Kovalev) to a torsion-free one, giving a closed G₂-manifold. In Nordström's extra-twisted version one also divides by finite cyclic groups and glues with a general angle θ; θ=π/2 with trivial groups is the rectangular (ordinary) case.

Built on: Asymptotically cylindrical Calabi–Yau manifold; Hyper-Kähler rotation; Torsion-free G₂-structure; G₂-holonomy metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Rectangular twisted connected sum (rectangular case: trivial cyclic groups, angle π/2)

### Twistor sphere of a hyperkähler manifold

Also: Hyperkähler sphere; Sphere of induced complex structures; Twistor line.  
For a hyperkähler manifold with parallel complex structures I,J,K satisfying the quaternion relations, each aI+bJ+cK with a²+b²+c²=1 is an integrable, g-orthogonal complex structure that is Kähler with Kähler form aω_I+bω_J+cω_K. The resulting two-sphere of complex structures is the twistor sphere.

Built on: Hyperkähler manifold; Hyperkähler triple; Kähler manifold.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [K3Surfaces §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3Surfaces) (narrower).  
Status of the work: planned for the new roadmap HyperkahlerAndQuaternionKahlerGeometryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Twistor sphere (four-dimensional, I_i defined from the triple by g(I_i v,w)=ω_i(v,w))

### Two-sided cone

Also: Double cone; X_a(x,u); Cone with axis u and aperture a.  
For x∈R^N, a unit vector u and an aperture a∈(0,1), the open two-sided cone with vertex x and axis x+Ru is X_a(x,u)={y: |⟨y−x,u⟩|>a|y−x|}. It has two components, {⟨y−x,u⟩>a|y−x|} and {⟨y−x,u⟩<−a|y−x|}, the one-sided cones, which lie on opposite sides of the hyperplane x+u^⊥.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricMeasureTheory, after §2.2.  
Needed by 1 paper (not checked):

- [Ian Fleschler, Xavier Tolsa, Michele Villa, *Carleson’s \(\varepsilon ^{2}\) conjecture in higher dimensions*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01337-w): as Two-sided cone (open double cones in R^(n+1))

### Two-valued section of a vector bundle

Also: Two-valued section; Section of E/{±1}; Z/2-valued 1-form.  
For a real vector bundle E with a fibre metric, a two-valued section is a section of the fibrewise quotient E/{±1}; on the complement of its zero set it is locally ±s for a nowhere-zero single-valued section s, and the sign ambiguity defines a Z/2 local system there. The fibres carry the distance d(±v,±w)=min{|v−w|,|v+w|}.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as Two-valued section of the cotangent bundle (E=T*M over a closed Riemannian 3-manifold)

### Type D structure

Also: Type D module; Type D structure over a dg algebra.  
For a differential graded F₂-algebra A with subring of idempotents I, a type D structure is a left I-module V with an I-linear map δ¹:V→A⊗_I V such that (μ⊗id)(id⊗δ¹)δ¹+(d⊗id)δ¹=0, equivalently A⊗_I V with ∂(a⊗v)=da⊗v+aδ¹(v) is a differential A-module. Morphisms and homotopies are those of these differential A-modules.

Built on: Bordered algebra of a pointed matched circle.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [HeegaardFloer §7.4 The bordered algebra and finite tensor interface (F5.4)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (same).  
Status of the work: defined in HeegaardFloer §7.4.  
Needed by 1 paper (not checked):

- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Type D structure (finite-dimensional, over the torus algebra (zero differential), no boundedness condition)

### Type F_n

Also: Finiteness property F_n; Geometric finiteness property F_n.  
A group G is of type F_n (n≥0, or n=∞) if it admits a K(G,1) CW complex with finitely many cells in each dimension ≤n. Type F₁ is finite generation, F₂ finite presentability, and F_n implies FP_n over every ring.

Built on: Aspherical space; Classifying space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FinitenessAndDualityOfGroups §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FinitenessAndDualityOfGroups); [FinitenessAndDualityOfGroups §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FinitenessAndDualityOfGroups).  
Status of the work: planned for FinitenessAndDualityOfGroups, after §5.1.  
Needed by 1 paper (not checked):

- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Type F_n (fundamental groups of closed aspherical Kähler manifolds)

### Type FP_n

Also: Homological finiteness property FP_n; FP_n(R).  
For a commutative ring R, a group G is of type FP_n over R if the trivial R[G]-module R has a projective resolution P_*→R with P_k finitely generated for k≤n; equivalently a free resolution finitely generated in degrees ≤n exists.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FinitenessAndDualityOfGroups §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FinitenessAndDualityOfGroups) (same).  
Needed by 1 paper (not checked):

- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Type FP_n (R=Q)

### Type I Ricci flow singularity

Also: Type-I singularity; Type-I Ricci flow; Type I curvature blow-up.  
A Ricci flow g(t), t∈[T₀,T), with finite singular time T is of Type I if there is a constant C with sup_M|Rm(g(t))|_{g(t)}≤C/(T−t) for all t∈[T₀,T) (with singular time 0, ≤C/(−t)). Singular points are points near which the curvature is unbounded as t→T; flows violating the Type-I bound are of Type II.

Built on: Ricci flow; Riemann curvature tensor; Pointwise norm of a tensor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RicciFlow, after §3.3.  
Needed by 1 paper (not checked):

- [Tobias Holck Colding, William P. Minicozzi II, *Singularities of Ricci flow and diffeomorphisms*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00157-1): as Type-I singularity (closed manifolds, singular time 0)

### Type II blow-up

Also: Type II singularity; Type II blow-up limit.  
A mean curvature flow on [0,T), T<∞ singular, has a Type I singularity if sup(T−t)|A|²<∞ and a Type II singularity if (T−t)sup_{M_t}|A|² is unbounded as t→T. A Type II blow-up is a smooth limit of rescalings Q_i(M_{t_i+Q_i^{−2}s}−x_i), Q_i=|A|(x_i,t_i)→∞, at points chosen by Hamilton's point-picking so that Q_i²(T−t_i)→∞ and curvature is locally bounded; it is an eternal nonflat flow with |A|≤1 and |A|=1 at the origin at s=0.

Built on: Mean curvature flow; Parabolic rescaling; Singular point of a mean curvature flow; Smooth convergence on compact subsets; Second fundamental form.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RiemannianGeometry §R4.9.6b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower).  
Status of the work: planned for a new roadmap: mean curvature flow: smooth, Brakke and level set flows, self-similar solutions and singularities.  
Needed by 1 paper (not checked):

- [Jason D. Lotay, Felix Schulze, Gábor Székelyhidi, *Ancient solutions and translators of Lagrangian mean curvature flow*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-023-00143-5): as Type II blow-up (Lagrangian mean curvature flow in C^n)

### Unbounded products

Also: Unbounded products property.  
An HHS (X,𝔖) has unbounded products if for every U∈𝔖 other than the ⊑-maximal element, whenever the factor F_U of the product region P_U≈F_U×E_U has infinite diameter, the factor E_U also has infinite diameter.

Built on: Hierarchically hyperbolic space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Inhyeok Choi, *Counting pseudo-Anosovs as weakly contracting isometries*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01358-5): as Unbounded products (general)

### Unicuspidal curve

Also: Rational unicuspidal curve; (p,q)-unicuspidal curve; Cuspidal curve with one cusp.  
A reduced irreducible curve on a complex surface is unicuspidal if it has exactly one singular point and that point is unibranch (a cusp); it is (p,q)-unicuspidal if that cusp is of type (p,q) with gcd(p,q)=1. Symplectic analogues are defined using the local topological type.

Built on: Cusp singularity of type (p,q); Irreducible curve on a complex surface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CanonicalModelsAndGonality, after §4.5.  
Needed by 1 paper (not checked):

- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Unicuspidal curve ((p,q)-cusps; the paper's curves are rational)

### Uniform nonconcentration of mass

Also: No concentration of mass.  
A family of locally finite measures μ_x indexed by X has no concentration of mass if lim_(r↓0) sup_(x∈X,p∈M) μ_x(B_r(p))=0. For a family of currents one applies this to their mass measures; the uniform supremum over both centres and parameters is essential.

Built on: Mass of a current.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as No concentration of mass (flat-continuous mod-two sweepout families)

### Uniformly convex body

Also: Smooth uniformly convex domain; Convex body of class C²₊.  
A convex body K⊂R^{n+1} (compact, convex, with nonempty interior) is smoothly uniformly convex if ∂K is smooth and its second fundamental form, with the sign making spheres positive, is positive definite at every point, hence bounded below by a positive constant. For 0∈int K this is equivalent to positive definiteness of the Hessian of the gauge function of K on tangent directions of the unit sphere; strict convexity alone is weaker.

Built on: Second fundamental form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RiemannianManifoldsWithConvexBoundary §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (wider).  
Needed by 1 paper (not checked):

- [Connor Mooney, Yang Yang, *The anisotropic Bernstein problem*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01222-4): as Uniformly convex body (unit sublevel bodies {Φ≤1} of elliptic integrands)

### Uniformly convex domain

Also: Uniformly convex set; Strongly convex domain.  
A bounded open set Ω⊂ℝⁿ with C² boundary is uniformly convex if all principal curvatures of ∂Ω with respect to the inner normal are bounded below by a positive constant (for compact C² boundary, equivalently positive everywhere); equivalently, near each boundary point Ω lies above a graph whose Hessian is at least κ·Id in suitable coordinates. Higher boundary regularity, e.g. C^{3,α}, is specified separately.

Built on: Principal curvature; Second fundamental form; Hölder space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RiemannianManifoldsWithConvexBoundary §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (narrower).  
Status of the work: planned for RiemannianManifoldsWithConvexBoundary, after §2.3.  
Needed by 1 paper (not checked):

- [Camillo De Lellis, Stefano Nardulli, Simone Steinbrüchel, *An Allard-type boundary regularity theorem for \(2d\) minimizing currents at smooth curves with arbitrary multiplicity*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00144-y): as Uniformly convex domain (bounded domains in ℝⁿ with C^{3,α₀} boundary, used as barriers)

### Uniformly Euclidean metric

Also: L∞ Riemannian metric; Bounded measurable metric.  
A uniformly Euclidean (L∞) metric on a smooth manifold is a measurable field g of symmetric covariant 2-tensors for which there are a smooth Riemannian metric g₀ and Λ≥1 with Λ⁻¹g₀(v,v)≤g(v,v)≤Λg₀(v,v) for almost every basepoint and every tangent vector there, null sets referring to the smooth measure class. No continuity is required; on a compact manifold the condition does not depend on g₀ (only Λ changes).

Built on: Symmetric tensor field.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DifferentialGeometry, after §12.1.  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Uniformly Euclidean metric (no continuity at a singular set; background Euclidean in one theorem)

### Unipotent radical

Also: Nilradical of a parabolic subgroup; U_Θ.  
The unipotent radical of a parabolic subgroup P of a real semisimple Lie group (or reductive algebraic group) is its largest connected normal unipotent subgroup; for P_Θ it is U_Θ=exp(u_Θ), the connected nilpotent subgroup integrating the nilpotent ideal u_Θ, and conjugate parabolics have conjugate unipotent radicals.

Built on: Parabolic subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [RealSemisimpleLieGroups §4.3 Levi subgroups and the Langlands decomposition](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups); [ReductiveGroups §Native unipotent radical](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups).  
Status of the work: defined in RealSemisimpleLieGroups §4.3.  
Needed by 1 paper (not checked):

- [Olivier Guichard, François Labourie, Anna Wienhard, *Positivity and representations of surface groups*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10022): as Unipotent radical (U_Θ of standard parabolics and their conjugates)

### Unit tangent of a rectifiable curve

Also: Unit tangent.  
For a regular parametrized curve γ, its oriented unit tangent is γ′/|γ′|. A rectifiable curve has the corresponding almost-everywhere unit tangent under arclength parametrization, with arbitrary exceptional-point values immaterial to arclength integrals.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MathematicalBilliards §Tables.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Status of the work: planned for GeometricMeasureTheory, after §1.1.  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Unit tangent (positively oriented Jordan curve of length L, speed L/(2π))

### Unitary connection

Also: Hermitian connection; U(n)-connection.  
A unitary connection on a complex vector bundle with Hermitian metric h is a connection ∇ (complex linear, Leibniz rule) with d h(s,t)=h(∇s,t)+h(s,∇t). Its curvature is a two-form with values in skew-Hermitian endomorphisms; on a line bundle F_A is an imaginary two-form and (i/2π)F_A represents c₁ in de Rham cohomology.

Built on: Connection form on a principal circle bundle; First Chern class.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SeibergWittenTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (narrower); [SmoothBundlesConnections §B3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (wider).  
Needed by 1 paper (not checked):

- [David Baraglia, Hokuto Konno, *Irreducible 4-manifolds can admit exotic diffeomorphisms*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0040): as Unitary connection (determinant line of a Spinᶜ structure)

### Unitary local system

Also: Unitarizable local system.  
A finite-rank complex local system is unitary if its monodromy preserves some positive-definite Hermitian form. Equivalently its monodromy is conjugate into a unitary group, or has relatively compact image in GL_r(C); a particular preserved form need not be part of the data.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MappingClassGroupsAndCanonicalRepresentations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (same).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Unitary local system (complex local systems on punctured curve families)

### Universal Liouville action

Also: Loewner energy (up to the factor π); S̃.  
For a bounded Jordan curve γ⊂C with interior Ω and exterior Ω*, choose conformal f:D→Ω and g:D*→Ω* with g(∞)=∞; then S(γ)=∫_D|f″/f′|²d²z+∫_(D*)|g″/g′|²d²z+4π log|f′(0)/g′(∞)|∈[0,∞]. It is independent of the choices and Möbius invariant (curves through ∞ are first moved off it), finite exactly for Weil–Petersson quasicircles, and equals π times the Loewner energy.

Built on: Weil–Petersson quasicircle; Universal Teichmüller space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: the universal Teichmüller space, the Weil–Petersson class and the universal Liouville action.  
Needed by 1 paper (not checked):

- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Universal Liouville action (curves on the sphere and its pullback S([μ]) to T(1))

### Universal L²-torsion

Also: τ_u^(2).  
For an L²-acyclic finite based free ZG-chain complex C_*, its universal L²-torsion is its class in Wh^w(G) (or K₁^w(ZG)). For a free cocompact L²-acyclic G-CW-complex X it is the class of its cellular chain complex, and for an L²-acyclic group with a finite model of BG it is τ_u^(2)(EG;G).

Built on: Weak Whitehead group; L²-acyclic; Cellular chain complex of the universal covering; Whitehead group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: global analysis on noncompact and singular manifolds: L² cohomology and L²-invariants, manifolds with fibred corners, and Atiyah–Patodi–Singer index theory.  
Needed by 1 paper (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Universal L2-torsion (L²-acyclic groups with finite BG, independence of model when Wh(G)=0)

### Universal Teichmüller space

Also: T(1).  
The universal Teichmüller space is T(1)=Möb(S¹)\QS(S¹), quasisymmetric circle homeomorphisms modulo Möbius automorphisms of the disc, or equivalently those fixing three given points. Equivalently it is the set of Beltrami coefficients on D* (or D) with ‖μ‖∞<1, modulo equality of the boundary values of their normalized solutions; it has a unique complex Banach manifold structure for which the projection from the unit ball of L^∞ is a holomorphic submersion.

Built on: Quasisymmetric homeomorphism of the circle; Normalized solution of the Beltrami equation; Beltrami coefficient.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: the universal Teichmüller space, the Weil–Petersson class and the universal Liouville action.  
Needed by 1 paper (not checked):

- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Universal Teichmüller space (quasisymmetric maps fixing -1,-i,1 and Beltrami coefficients on D*)

### Unknotting number

Also: Gordian number; u(K).  
The unknotting number u(K) of a knot K is the minimal number of crossing changes, interspersed with ambient isotopies, needed to turn K into the unknot; equivalently the minimum over all diagrams of K of the least number of crossings whose change yields a diagram of the unknot.

Built on: Crossing change; Knot diagram.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [GeometricTopology §4.10.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [GeometricTopology §4.8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (wider).  
Needed by 1 paper (not checked):

- [Mark Brittenham, Susan Hermiller, *Unknotting number is not additive under connected sum*, Annals of Mathematics 204 (2026), no. 2](https://doi.org/10.4007/annals.2026.204.2.7): as Unknotting number (knots in S³; also via grid diagrams)

### Unlink

Also: Trivial link; Unknot; Unknotted sphere; Trivial knot.  
A link of k-spheres in S^n is the unlink if its components bound pairwise disjoint embedded (k+1)-balls, equivalently it is isotopic to standard k-spheres in disjoint balls; a one-component unlink is the unknot, a k-sphere bounding an embedded (k+1)-ball, equivalently isotopic to the standard S^k⊂S^n. The unlink is unique up to isotopy for each number of components; the category (smooth or locally flat) must be specified.

Built on: Link; Smooth isotopy.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricTopology §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for GeometricTopology, after §4.1.  
Needed by 1 paper (not checked):

- [Alison Tatsuoka, *Splitting 3-spheres for unknotted 2-spheres in \(S^{4}\)*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01420-w): as Unknotted 2-sphere (one component, smooth 2-sphere in S⁴ bounding a smooth 3-ball); Unlink (two components, smooth 2-spheres in S⁴ bounding disjoint 3-balls; complement the interior of S¹×B³♮S¹×B³)

### Unobstructed immersed curve

Also: Unobstructed curve; Curve without immersed monogons.  
An immersed closed curve in a surface is unobstructed if it bounds no immersed monogon (teardrop): no orientation-preserving immersion of a disc with one convex corner at a self-intersection point and boundary on the curve. For an essential curve in a surface with contractible universal cover, an immersed curve whose lift to the universal cover is embedded is unobstructed.

Built on: Immersed polygon in a surface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FukayaTheory, after §8.1.  
Needed by 1 paper (not checked):

- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Unobstructed curve (stronger convention: essential loops whose lift to the universal cover is embedded (no fishtails), in the marked torus)

### Unobstructed Lagrangian submanifold

Also: Tautologically unobstructed Lagrangian; Lagrangian with vanishing m₀; Bounding cochain.  
A Lagrangian submanifold is unobstructed if its curved A∞-algebra (CF(L,L),m₀,m₁,…) admits a bounding cochain b solving the Maurer–Cartan equation Σ_k m_k(b,…,b)=0 (weakly unobstructed if this equals a multiple of the unit), so that Floer cohomology is defined. It is tautologically unobstructed if m₀ vanishes for the chosen data so that b=0 works, e.g. if L bounds no nonconstant J-holomorphic discs or no disc class of Maslov index ≤2 can contribute.

Built on: Pseudoholomorphic polygon; Lagrangian brane; Minimal Maslov number; A∞-category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FukayaTheory §FK7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (same); [FukayaTheory §FK0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (wider); [FukayaTheory §FK6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower).  
Needed by 1 paper (not checked):

- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Tautologically unobstructed Lagrangian (tautological case; minimal Maslov number ≥3 so no discs of Maslov index ≤2 contribute)

### Upper density of a set of real numbers

Also: Zero upper density; Upper asymptotic density; Zero-density exceptional set.  
For a measurable Z⊂[0,∞), its upper density is limsup_{T→∞}Leb(Z∩[0,T])/T (for sets of integers, limsup_N #(Z∩[1,N])/N); Z has zero upper density if this vanishes. Convergence outside Z means convergence along every sequence tending to +∞ that eventually avoids Z.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ArithmeticStatisticsPartI §Relative density.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartI) (narrower).  
Status of the work: planned for ClassicalErgodicTheory, after §1.1.  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Zero upper density (exceptional time sets in R)

### Upper gradient

Also: Strong upper gradient; p-weak upper gradient.  
A Borel function g:X→[0,∞] is an upper gradient of u:X→R on a metric space if |u(γ(1))−u(γ(0))|≤∫_γg ds for every rectifiable path γ. A p-weak upper gradient need satisfy this only outside a family of paths of p-modulus zero.

Built on: Line integral with respect to arc length.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [OptimalTransport §10.1 Slopes and upper gradients](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport); [OptimalTransport §14.3 Cheeger energy and `RCD`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Giuliano Basso, Denis Marti, Stefan Wenger, *Geometric and analytic structures on metric spaces homeomorphic to a manifold*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0064): as Upper gradient (all rectifiable paths (strong version))

### Valuation on convex bodies

Also: Convex valuation; Valuation.  
Let K(V) be the convex bodies (nonempty compact convex sets) of a finite-dimensional real vector space V. A valuation is a map φ:K(V)→A into an abelian group, usually R or C, with φ(K∪L)+φ(K∩L)=φ(K)+φ(L) whenever K, L and K∪L are convex bodies, with φ(∅)=0 when the empty set is admitted. Continuity, when required, is with respect to the Hausdorff metric.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [IntegralGeometryOfConvexBodies §2.1 Continuous motion-invariant valuations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralGeometryOfConvexBodies) (narrower).  
Status of the work: defined in IntegralGeometryOfConvexBodies §2.1.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Convex valuation (real-valued, extended by φ(∅)=0)

### Variational eigenvalue of a measure

Also: λ_k(N,C,μ); Eigenvalue of a Radon measure; Admissible measure; λ̄_k(N,C,μ).  
For a compact surface N with conformal class C and a Radon measure μ on N, λ_k(N,C,μ) is the infimum over (k+1)-dimensional subspaces E⊂C^∞(N) that inject into L²(μ) of sup_{0≠f∈E} ∫_N|∇f|_g²dv_g/∫_Nf²dμ, for any g∈C (the Dirichlet energy is conformally invariant in dimension two), and λ̄_k=λ_k·μ(N). μ is admissible if the identity on smooth functions extends to a compact map W^{1,2}(N)→L²(μ); μ=dv_g recovers Laplace eigenvalues and μ=ds_g on ∂N Steklov eigenvalues.

Built on: Laplace eigenvalue; Steklov eigenvalue; Sobolev space of sections.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [RiemannianGeometry §R5c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower); [VariationalMethods §4.4 (with 3.1 and Conventions)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VariationalMethods) (narrower); [PDE §4.6 Mixed and Neumann spectra (D21)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (narrower).  
Status of the work: planned for RiemannianGeometry, after §R5c.  
Needed by 1 paper (not checked):

- [Mikhail Karpukhin, Daniel Stern, *From Steklov to Laplace: free boundary minimal surfaces with many boundary components*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0041): as Variational eigenvalue of a measure (compact surfaces with or without boundary; Laplace, Steklov and mixed measures)

### Variational eigenvalue of a Schrödinger operator

Also: Schrödinger eigenvalue; ν_m(ξ).  
For a closed Riemannian manifold (M,g) and a potential given by a signed measure ξ (e.g. ξ=Vdv_g), ν_m(ξ)=inf_Fsup_{f∈F∖0}(∫_M|df|²dv_g−∫_Mf²dξ)/∫_Mf²dv_g over m-dimensional subspaces F⊂W^{1,2}(M), indexed from m=1. For smooth V these are the eigenvalues, with multiplicity, of the Schrödinger operator Δ_g−V with Δ_g≥0, so ν₂≥0 means at most one negative eigenvalue.

Built on: Sobolev space of sections.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RiemannianGeometry §R5c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower).  
Status of the work: planned for RiemannianGeometry, after §R5c.  
Needed by 1 paper (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Schrödinger eigenvalue (admissible measures ξ, indexed from 1)

### Varifold associated with a rectifiable current

Also: Associated varifold; |T|; Varifold associated with a current modulo p; |T|_(p).  
For an integer rectifiable k-current T given by a rectifiable carrier R, integer multiplicity θ and orientation ξ, its associated varifold |T| is the integral varifold v(R,|θ|): the orientation is forgotten and the multiplicity is |θ|, so its weight is the mass measure ‖T‖. For a rectifiable current modulo p one uses the reduced multiplicity min_{k∈Z}|θ−kp|, i.e. a representative modulo p, giving |T|_(p), independent of the representative.

Built on: Integer rectifiable current; Integral varifold; Representative modulo p; Flat chain.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [Varifolds §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (narrower); [GeometricCurrents §G6.1.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (narrower).  
Status of the work: planned for Varifolds, after §9.3.  
Needed by 1 paper (not checked):

- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Varifold associated with a current modulo p (mod-p version |T|_(p) with multiplicity min_k|θ−kp|)

### Vector spherical harmonic

Also: Electric–magnetic decomposition; Hodge decomposition of one-forms on S²; Electric and magnetic parts.  
Every smooth one-form (or vector field) X on the round two-sphere decomposes uniquely as X=d̸f+∗d̸g with f,g of zero mean, ∗ the Hodge star; f and g are its electric and magnetic potentials. The vector spherical harmonic modes X_E^(lm), X_H^(lm), l≥1, are the spherical-harmonic modes of f and g.

Built on: Spherical harmonic.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [TimeHarmonicScattering §9.3 Vector spherical waves, Rellich's lemma and uniqueness](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TimeHarmonicScattering).  
Status of the work: defined in TimeHarmonicScattering §9.3.  
Needed by 1 paper (not checked):

- [Stefanos Aretakis, Stefan Czimek, Igor Rodnianski, *The characteristic gluing problem for the Einstein equations and applications*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0030): as Vector spherical harmonics (l=1 modes on the round sphere)

### Velocity potential

Also: Potential flow potential.  
A velocity potential for a vector field v is a scalar φ such that v=-grad φ in the chosen sign convention. A closed velocity one-form has such potentials locally, while a global single-valued potential requires that one-form to be exact; φ is determined only up to locally constant additions.

Built on: Irrotational vector field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [DeRhamCohomologyAndDuality §1.1 Local primitives](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeRhamCohomologyAndDuality).  
Status of the work: defined in DeRhamCohomologyAndDuality §1.1.  
Needed by 1 paper (not checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves I: the energy estimates*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.2): as Velocity potential (planar Euler velocity, local potentials or a potential on the cylinder’s universal cover)

### Virtually compact special group

Also: Virtually special group; Cocompactly cubulated virtually special group.  
A group is virtually compact special if it has a finite-index subgroup isomorphic to the fundamental group of a compact special cube complex. Such a finite-index subgroup embeds in a right-angled Artin group.

Built on: Special cube complex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Virtually compact special group (general)

### Virtually polycyclic group

Also: Polycyclic-by-finite group.  
A group is virtually polycyclic if it has a polycyclic subgroup of finite index, equivalently a polycyclic normal subgroup of finite index, equivalently a subnormal series whose successive quotients are cyclic or finite.

Built on: Polycyclic group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: group theory: virtual and residual properties, polycyclic groups and the Tits alternative, separability and profinite rigidity, orderable groups and Hughes-free division rings.  
Needed by 1 paper (not checked):

- [Camille Horbez, *The Tits alternative for the automorphism group of a free product*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01329-w): as Virtually polycyclic group (general)

### Virtually solvable group

Also: Virtually soluble group; Solvable-by-finite group.  
A group is virtually solvable if it has a solvable subgroup of finite index, equivalently (taking the normal core) a solvable normal subgroup of finite index.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AbelianSchemesAndArithmeticModuliPartII §B2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuliPartII); [GeometricTopology §8.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [ArithmeticFuchsianGroups §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticFuchsianGroups).  
Status of the work: planned for a new roadmap: group theory: virtual and residual properties, polycyclic groups and the Tits alternative, separability and profinite rigidity, orderable groups and Hughes-free division rings.  
Needed by 1 paper (not checked):

- [Camille Horbez, *The Tits alternative for the automorphism group of a free product*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01329-w): as Virtually solvable group (general)

### Virtually special group

Also: Virtually compact special group.  
A group is virtually special if it has a finite-index subgroup isomorphic to the fundamental group of a special cube complex, and virtually compact special if the complex can be chosen compact. Such groups virtually embed in right-angled Artin groups and are therefore linear over Z.

Built on: Special cube complex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: polyhedral, simplicial and cubical complexes and their links.  
Needed by 1 paper (not checked):

- [Marco Linton, *One-relator hierarchies*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0040): as Virtually special group (hyperbolic case, virtually compact special)

### Virtually torsion-free group

Also: Virtually torsionfree group.  
A group is virtually torsion-free if it has a torsion-free subgroup of finite index. It may itself contain torsion.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FinitenessAndDualityOfGroups §8.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FinitenessAndDualityOfGroups) (same).  
Needed by 1 paper (not checked):

- [Matthias Kreck, Yang Su, *Mapping class group of manifolds which look like 3-dimensional complete intersections*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0036): as Virtually torsion-free group (mapping class groups of 6-manifolds)

### Viscosity solution

Also: Viscosity subsolution; Viscosity supersolution.  
For a degenerate elliptic or parabolic second-order equation F(x,u,Du,D²u)=0, with F nonincreasing in D²u and possibly discontinuous where Du=0, an upper semicontinuous u is a viscosity subsolution if F_*(x₀,u(x₀),Dφ(x₀),D²φ(x₀))≤0 whenever φ is smooth and u−φ has a local maximum at x₀; a lower semicontinuous u is a supersolution if F^*(…)≥0 at local minima of u−φ, and a continuous u that is both is a viscosity solution. F_* and F^* are the lower and upper semicontinuous envelopes, needed for the level-set mean curvature operator |Du|div(Du/|Du|)=tr((I−Du⊗Du/|Du|²)D²u) at Du=0.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FiniteDifferenceStabilityAndMethodOfLines §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteDifferenceStabilityAndMethodOfLines) (same); [HamiltonJacobiAndConservationLaws §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HamiltonJacobiAndConservationLaws) (narrower); [OptimalControlAndHamiltonJacobi §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalControlAndHamiltonJacobi) (narrower).  
Needed by 1 paper (not checked):

- [Tang-Kai Lee, Jingze Zhu, *Arnold–Thom conjecture for the arrival time of surfaces*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0039): as Viscosity solution (level-set mean curvature equations, including the arrival-time problem with boundary data)

### Visibility manifold

Also: Visibility space; Visibility axiom; Eberlein–O'Neill visibility.  
A Hadamard manifold (more generally a complete CAT(0) space) X satisfies the visibility axiom if any two distinct points ξ≠η of its visual boundary are joined by a geodesic line γ with γ(−∞)=ξ and γ(∞)=η. A complete Riemannian manifold of nonpositive curvature is a visibility manifold if its Riemannian universal cover satisfies the visibility axiom.

Built on: Visual boundary of a CAT(0) space; Hadamard manifold; Riemannian covering map; Geodesic ray in a metric space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CATZeroSpaces, after §2.2.  
Needed by 1 paper (not checked):

- [Ran Ji, Yunhui Wu, *On ends of finite-volume noncompact manifolds of nonpositive curvature*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01266-0): as Visibility manifold (universal cover of a finite-volume manifold with −1≤K≤0)

### Visual boundary of a CAT(0) space

Also: Geometric boundary; Boundary at infinity; Sphere at infinity; X(∞); ∂_∞X.  
The visual boundary ∂_∞X of a complete CAT(0) space X is the set of asymptote classes of geodesic rays; γ(∞) denotes the class of γ and, for a geodesic line γ, γ(−∞) the class of the reversed ray. It carries the cone topology, making X∪∂_∞X a compactification when X is proper; for a Hadamard manifold ∂_∞X is homeomorphic to the unit sphere of any tangent space.

Built on: Asymptotic geodesic rays; Geodesic ray in a metric space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [CATZeroSpaces §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CATZeroSpaces).  
Status of the work: planned for CATZeroSpaces, after §2.2.  
Needed by 1 paper (not checked):

- [Ran Ji, Yunhui Wu, *On ends of finite-volume noncompact manifolds of nonpositive curvature*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01266-0): as Geometric boundary of a CAT(0) space (set-level boundary of a Hadamard manifold; cone topology not needed)

### Waldhausen tube space

Also: T_∞; Space of tubes; Rigid tube map.  
Waldhausen's space T_∞ of tubes is a stabilized space of compact codimension-zero submanifolds of Euclidean space modelled on closed tubular neighbourhoods of spheres, in the sense fixed by Waldhausen. It carries a map c:T_∞→BG classifying the spherical fibration formed by the one-point compactified complements, a rigid tube map rt:BO→T_∞ with c∘rt≃BJ, and the homotopy fibre of c is the stable h-cobordism space of a point.

Built on: Classifying space of a topological monoid; Stable J-homomorphism; Stable h-cobordism space; Homotopy fibration sequence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic topology: Goodwillie and orthogonal functor calculus, equivariant stable and global homotopy theory, GKM graphs and equivariant elliptic cohomology, and smoothing theory and pseudo-isotopy.  
Needed by 1 paper (not checked):

- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Waldhausen tube space (as the source of the Hatcher–Waldhausen map)

### Wall self-intersection invariant

Also: Self-intersection number μ; Reduced Wall invariant; μ₂; μ₃.  
For a generic immersion f of a k-sphere or of a k-disk with fixed boundary into an oriented 2k-manifold M with π=π₁M, μ(f)=Σ_p ε_p g_p over double points, in Z[π]/⟨g−(−1)^k g⁻¹⟩. It is invariant under regular homotopy; cusps change only the coefficient of 1, so the reduced invariant, which deletes that coefficient, is a homotopy invariant with values in Z[π∖1]/⟨g−(−1)^k g⁻¹⟩.

Built on: Signed group element of a double point; Generic immersion; Regular homotopy.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourManifolds §3.2 Smooth-ambient immersion data and the disk engine](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for FourManifolds, after §3.2.  
Needed by 1 paper (not checked):

- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Wall self-intersection invariant (k=2: neat disks extending k and spheres in 4-manifolds, reduced μ₂); Wall three-dimensional self-intersection invariant (k=3: 3-balls and spheres in 6-manifolds N×R², reduced μ₃ with image in F₂[T_N])

### Wang sequence

Also: Wang exact sequence; Wang connecting homomorphism.  
For the mapping torus M_f=M×[0,1]/(x,1)~(f(x),0) of a self-map f (more generally a fibration over S¹ with fibre M) there is a long exact sequence ⋯→H^(k−1)(M)→H^(k−1)(M)→H^k(M_f)→H^k(M)→H^k(M)→⋯, the maps H^j(M)→H^j(M) being f*−1. The map H^(k−1)(M)→H^k(M_f) is the Wang connecting homomorphism; its sign depends on the orientation convention for the circle.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AlgebraicTopology §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (narrower); [LefschetzPencilsAndVanishingCycles §7b.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles) (narrower).  
Status of the work: planned for AlgebraicTopology, after §5.2.  
Needed by 1 paper (not checked):

- [Matthias Kreck, Yang Su, *Mapping class group of manifolds which look like 3-dimensional complete intersections*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0036): as Wang connecting homomorphism (Torelli diffeomorphisms of 6-manifolds, 0→H³(M)→H⁴(M_f)→H⁴(M)→0)

### Weak convergence of currents

Also: Convergence in the sense of currents; Weak-* convergence of currents.  
Currents T_j on a manifold converge weakly to T if T_j(ω)→T(ω) for every compactly supported smooth test form ω of the complementary degree (equivalently, of the current’s dimension), i.e. in the weak-* topology on the dual of compactly supported forms. For integral currents with locally uniformly bounded mass and boundary mass, weak convergence is equivalent to local flat convergence.

Built on: Current; Flat norm.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexComparisonPartII §C5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (same); [GeometricCurrents §G4a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (same).  
Needed by 1 paper (not checked):

- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Weak convergence of currents (Kähler forms converging to a closed positive (1,1)-current)
