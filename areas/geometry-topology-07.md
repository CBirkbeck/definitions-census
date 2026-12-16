# Geometry & topology: definitions 601 to 700 of 1633

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Branched immersion

Also: Branched conformal immersion; Branched minimal immersion; Branch point.  
A branched immersion of a surface Σ is a smooth map that is an immersion away from a discrete set of branch points, near each of which, in a conformal coordinate z centred at the point, the pulled-back metric is |z|^{2m}e^{2v}|dz|² with m≥1 an integer (the branch order) and v smooth. A branched minimal immersion is a conformal branched immersion that is minimal (equivalently harmonic) away from its branch points.

Built on: Induced metric; Conformal class; Minimal surface.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Poincare3D §9.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Poincare3D); [Poincare3D §9.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Poincare3D); [Poincare3D §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Poincare3D).  
Status of the work: planned for the new roadmap HarmonicMapsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Branched immersion (conformal maps from surfaces (spheres), with branched minimal immersions)

### Brownian motion on a Riemannian manifold

Also: Riemannian Brownian motion; Brownian motion.  
Brownian motion on a Riemannian manifold M is the diffusion process with continuous sample paths whose generator is (1/2)Δ_g, Δ_g the Laplace–Beltrami operator, started at a given point. On incomplete or stochastically incomplete manifolds it is the minimal process, which may explode.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for StochasticCalculus, after §10.2.  
Needed by 1 paper (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Brownian motion (complete hyperbolic surfaces)

### Bundle of unit-length measured laminations

Also: P¹T_g; P¹M_g; Unit measured-lamination bundle.  
P¹T_g={(X,λ)∈T_g×ML_g : ℓ_X(λ)=1}, fibred over Teichmüller space by forgetting λ; its quotient by the diagonal mapping class group action is P¹M_g over M_g. Via Thurston’s and Hubbard–Masur’s identifications it is identified with the unit cotangent bundle (unit-area quadratic differentials) of moduli space.

Built on: Hyperbolic length of a measured lamination; Teichmüller space; Moduli space of Riemann surfaces; Mapping class group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Unit measured-lamination bundle (closed genus g)

### Bundle-valued (0,1)-form

Also: Antilinear differential form; Ω^{0,1}(Σ,E).  
For a complex vector bundle (E,J_E) over a Riemann surface (Σ,j), Ω^{0,1}(Σ,E) is the space of smooth sections α of Hom_R(TΣ,E) that are complex antilinear, α∘j=−J_E∘α.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PseudoholomorphicCurveAnalysis §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudoholomorphicCurveAnalysis); [PseudoholomorphicCurveAnalysis §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudoholomorphicCurveAnalysis); [ComplexKahlerGeometry §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry).  
Status of the work: planned for PseudoholomorphicCurveAnalysis, after §5.2.  
Needed by 1 paper (not checked):

- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Antilinear differential form (general)

### C^(∞,0) map

Also: Fibrewise smooth continuously varying map; Longitudinally smooth map.  
For topological spaces X,Y and an open set U⊂R^n×X, a continuous map g:U→R^m is C^(∞,0) if each g(·,x) is smooth and all partial derivatives in the R^n variables are jointly continuous on U. A map (t,x)↦(g(t,x),h(x)) into R^m×Y is C^(∞,0) if g is.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SingularRicciFlows §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SingularRicciFlows) (narrower).  
Status of the work: planned for SingularRicciFlows, after §6.1.  
Needed by 1 paper (not checked):

- [Omar Mohsen, *Tangent groupoid and tangent cones in sub-Riemannian geometry*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0013): as C^{infty,0} map (general)

### Cable knot

Also: (p,q)-cable; K_{p,q}; Cabling.  
For a knot K⊂S³ and coprime integers p≥1, q, the (p,q)-cable K_{p,q} is the satellite of K whose pattern is the (p,q)-torus knot drawn on a concentric torus in the solid torus V, winding p times longitudinally and q times meridionally, with V embedded as a neighbourhood of K by the Seifert framing. The order of (p,q) varies between sources.

Built on: Satellite knot.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Irving Dai, Sungkyung Kang, Abhishek Mallick, JungHwan Park, Matthew Stoffregen, *The \((2,1)\)-cable of the figure-eight knot is not smoothly slice*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01286-w): as Cable knot ((2,k)-cables, whose branched double covers are S³_k(K#K^r))

### Calabi invariant

Also: Calabi homomorphism.  
For a symplectic manifold (M,ω) of dimension 2n with exact ω (e.g. the disc), the Calabi invariant of a compactly supported Hamiltonian diffeomorphism is Cal(φ_H^1)=∫_0^1∫_M H_t ω^n dt for a compactly supported generating H. It is independent of the choice of H and defines a homomorphism to R.

Built on: Hamiltonian diffeomorphism; Volume form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HamiltonianReduction, after §R1a.4.  
Needed by 1 paper (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Calabi invariant (compactly supported area-preserving diffeomorphisms of the disc)

### Calabi–Yau class

In a symplectic (or almost complex) manifold X, a Calabi–Yau class is a nonzero class A∈H₂(X;Z) with ⟨c₁(TX),A⟩=0. It is a condition on an individual homology class, not the condition c₁(X)=0.

Built on: First Chern class; First Chern number.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GromovWittenTheory, after §0.1.  
Needed by 1 paper (not checked):

- [Aleksander Doan, Eleny--Nicoleta Ionel, Thomas Walpuski, *The Gopakumar–Vafa finiteness conjecture*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.1): as Calabi–Yau class (closed symplectic six-manifolds, integral classes not reduced modulo torsion)

### Calabi–Yau cone

Also: Ricci-flat Kähler cone.  
A Calabi–Yau cone is a Ricci-flat Kähler cone of complex dimension n with a parallel holomorphic volume form Ω₀, homogeneous under r∂_r and normalized against ω₀. Flat quotients C^n/Γ with Γ⊂SU(n) finite acting freely on C^n∖{0} are examples.

Built on: Kähler cone; Calabi–Yau manifold; Holomorphic volume form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Calabi–Yau cone (general, normalization ω₀^n=i^(n²)Ω₀∧Ω̄₀); Flat quotient cone (flat quotient C⁴/{±Id})

### Calabi–Yau metric

Also: Ricci-flat Kähler metric; Complete Calabi–Yau metric.  
A Calabi–Yau metric is a Kähler metric with vanishing Ricci curvature. On a complex n-manifold with a nowhere-vanishing holomorphic n-form Ω, a Kähler form with ω^n=c·i^(n²)Ω∧Ω̄ for a constant c>0 is Ricci-flat, and on compact connected manifolds the converse holds; 'complete' refers to the Riemannian distance.

Built on: Kähler manifold; Ricci tensor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [CalibratedGeometry §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry) (narrower); [K3Surfaces §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3Surfaces) (narrower).  
Status of the work: planned for ComplexKahlerGeometry, after §6.3.  
Needed by 1 paper (not checked):

- [Tristan C. Collins, Yang Li, *Complete Calabi–Yau metrics in the complement of two divisors*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0020): as Calabi-Yau metric (complete metrics on complements of anticanonical divisors, with holomorphic volume form)

### Calibrated current

Also: Current calibrated by a form.  
An integer rectifiable (typically integral) k-current T with orienting k-vector ξ is calibrated by a calibration φ if φ(ξ(x))=1 for ‖T‖-almost every x, i.e. φ restricts to the volume form of the approximate tangent plane. Then T(φ)=M(T), and T minimizes mass among currents homologous to it.

Built on: Calibration; Integer rectifiable current; Approximate tangent plane; Integral current; Mass of a current.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [GeometricCurrents §G7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents); [CalibratedGeometry §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry).  
Status of the work: planned for GeometricCurrents, after §G7.  
Needed by 1 paper (not checked):

- [Zhenhua Liu, *On a conjecture of Almgren: area-minimizing submanifolds with fractal singular sets*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.3): as Calibrated current (integral currents on a Riemannian manifold)

### Calibration

Also: Calibration form; Calibrating form.  
A calibration on a Riemannian manifold is a closed k-form φ of comass at most one, i.e. φ(ξ)≤1 for every unit simple k-vector ξ. An oriented k-plane or submanifold is calibrated by φ if φ restricts to its volume form; Harvey–Lawson require comass exactly one.

Built on: Comass.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CalibratedGeometry §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry) (same); [CalibratedGeometry §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry) (same).  
Needed by 1 paper (not checked):

- [Zhenhua Liu, *On a conjecture of Almgren: area-minimizing submanifolds with fractal singular sets*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.3): as Calibration (closed smooth d-forms of comass ≤1)

### Candelas–de la Ossa metric

The Candelas–de la Ossa metric on the resolved conifold is the complete SU(2)×SU(2)-invariant Ricci-flat Kähler metric, parametrized by the size a>0 of the exceptional sphere, which is asymptotic to the Calabi–Yau cone metric on the conifold.

Built on: Resolved conifold; Calabi–Yau manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Candelas–de la Ossa metric (resolved conifold, explicit expression in r)

### Canonical double cover of a quadratic differential

Also: Orientation double cover; Holonomy double cover; Canonical double cover.  
For a nonzero quadratic differential q on a Riemann surface X, the canonical double cover π:X̂→X is the double cover, branched exactly over the odd-order zeros (and simple poles), on which π*q=ω² for an abelian differential ω; locally it is the Riemann surface of √q. Its deck involution ι satisfies ι*ω=−ω, and X̂ is disconnected exactly when q is globally a square.

Built on: Holomorphic quadratic differential; Abelian differential; Branched covering of surfaces.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Orientation double cover (holomorphic quadratic differentials, possibly disconnected)

### Canonical Spinᶜ structure

Also: Spinᶜ structure of an almost complex structure; Spinᶜ structure of an oriented plane field; s_ξ; s_ω.  
An almost complex structure J on a 2m-manifold M (with a compatible metric) determines a canonical Spinᶜ structure s_J with spinor bundle Λ^{0,*}T*M, Clifford multiplication a multiple of v^{0,1}∧(·)−ι_v, positive spinors Λ^{0,even} and determinant line K^{−1}=Λ^mT^{1,0}M, so c₁(s_J)=c₁(TM,J); on a symplectic manifold one uses an ω-compatible J. On an oriented 3-manifold, an oriented 2-plane field ξ with TY=R⊕ξ and a complex structure on ξ gives s_ξ, with spinor bundle C⊕ξ (ξ viewed as a complex line). The isomorphism class does not depend on the auxiliary metric and complex structure (a lemma).

Built on: Spinᶜ structure; Determinant line of a Spinᶜ structure; Contact structure; First Chern class.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [SeibergWittenTheory §11.1 The canonical lift](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (narrower); [TaubesGromov §10.1 Product geometry and the canonical lift](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TaubesGromov) (narrower).  
Status of the work: defined in SeibergWittenTheory §11.1.  
Needed by 1 paper (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Canonical spin-c structure (s_ξ of a cooriented plane field (contact or Seifert horizontal plane field) on a 3-manifold, and s_ω of a symplectic 4-manifold)

### Canonical volume form of a cluster variety

Also: Cluster volume form; d log volume form; Ω_S.  
On a cluster Poisson variety of rank k, the form d log X₁∧⋯∧d log X_k in a cluster coordinate system is independent of the seed up to sign; fixing the sign through an orientation torsor gives a canonical logarithmic volume form. It induces a canonical positive measure on the positive real points.

Built on: Cluster Poisson variety; Logarithmic differential form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ClusterAlgebras, after §3.3.  
Needed by 1 paper (not checked):

- [Alexander B. Goncharov, Zhe Sun, *Exponential volumes of moduli spaces of hyperbolic surfaces*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01434-4): as Cluster volume form (Ω_S on P_S, with normalising factor 2^{π₀(S)}, valued in an orientation torsor)

### Cantor tree surface

Also: Sphere minus a Cantor set; Cantor tree.  
The Cantor tree surface is the surface homeomorphic to the two-sphere minus a Cantor set. It has genus zero, its end space is a Cantor set, and no end is accumulated by genus.

Built on: Riemann surface of infinite type.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: topology of continua and surfaces: continuum theory, surfaces of infinite type, and asymmetric metrics with Thurston's Lipschitz metric.  
Needed by 1 paper (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Cantor-tree surface (with a specified complete hyperbolic conformal structure)

### Cap product

Also: ⌢.  
For a space X and coefficient ring R, the cap product H^p(X;R)⊗H_n(X;R)→H_{n−p}(X;R) is induced by the chain-level map φ⌢σ=φ(σ|[v_0,…,v_p])·σ|[v_p,…,v_n] on singular simplices; it makes H_*(X;R) a module over H^*(X;R) and has relative versions such as H^p(X;R)⊗H_n(X,A;R)→H_{n−p}(X,A;R).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [AlgebraicTopology §6.2 Products and category](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology).  
Status of the work: defined in AlgebraicTopology §6.2.  
Needed by 1 paper (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Cap product (integral singular (co)homology)

### Capacity density condition

Also: CDC; Uniformly fat complement; s-CDC; Uniform capacity density.  
An open set Ω⊂R^N satisfies the capacity density condition for a capacity Cap homogeneous of degree d if there is c>0 with Cap(B(x,r)∖Ω)≥c r^d (equivalently ≥c'·Cap(B(x,r))) for all x∈∂Ω and 0<r<diam Ω. The s-CDC uses Riesz s-capacity (d=s), the 0-CDC uses logarithmic capacity (d=1), and the plain CDC uses Newtonian capacity in R^N, N≥3, or logarithmic capacity in the plane.

Built on: Riesz capacity; Logarithmic capacity.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CapacityAndFinePotentialTheory, after §7.1.  
Needed by 1 paper (not checked):

- [Ian Fleschler, Xavier Tolsa, Michele Villa, *Carleson’s \(\varepsilon ^{2}\) conjecture in higher dimensions*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01337-w): as Capacity density condition (open sets in R^(n+1); 'CDC' means s=n−1, logarithmic capacity when n=1)

### Carnot group

Also: Stratified group; Stratified Lie group.  
A Carnot group is a connected, simply connected nilpotent real Lie group G whose Lie algebra carries a stratification g=V_1⊕…⊕V_s (s the step), usually with a norm or inner product on V_1; the left-invariant distribution generated by V_1 makes G a sub-Riemannian manifold whose Carnot–Carathéodory distance is left-invariant and homogeneous under the dilations δ_r. The three-dimensional Heisenberg group is the basic step-two example.

Built on: Stratified Lie algebra; Baker–Campbell–Hausdorff group of a nilpotent Lie algebra; Sub-Riemannian structure; Dilation of a graded Lie algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LieGroups, after §5.3.  
Needed by 1 paper (not checked):

- [Stefan Wenger, Robert Young, *Constructing Hölder maps to Carnot groups*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1007): as Carnot group (stratification part of the data; Heisenberg group as main example)

### CAT(0) group

A group is CAT(0) if it admits a geometric (proper, cocompact, isometric) action on a CAT(0) space, i.e. on a complete geodesic metric space whose geodesic triangles are no fatter than their Euclidean comparison triangles.

Built on: Geometric group action.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Inhyeok Choi, *Counting pseudo-Anosovs as weakly contracting isometries*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01358-5): as CAT(0) group (general)

### CAT(κ) space

Also: CAT(0) space; CAT(−1) space; CAT(1) space; Hadamard space.  
A metric space X is CAT(κ) if any two points at distance less than D_κ, the diameter of M_κ², are joined by a geodesic, and every geodesic triangle of perimeter less than 2D_κ satisfies the CAT(κ) inequality: the distance between any two of its points is at most that between the corresponding points of a comparison triangle in M_κ². Complete CAT(0) spaces are called Hadamard spaces.

Built on: Model space of constant curvature.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CATZeroSpaces §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CATZeroSpaces) (narrower); [OptimalTransport §12.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport) (narrower); [CATZeroSpaces §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CATZeroSpaces) (narrower).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as CAT(κ) space (κ=−1, and κ=1 in the link condition)

### Categorical entropy

Also: Entropy of an exact endofunctor; Dimitrov–Haiden–Katzarkov–Kontsevich entropy; h_t(F).  
For a triangulated category D with a split generator G and an exact endofunctor F, the complexity δ_t(G,E) is the infimum of Σ_{i=1}^k e^{n_i t} over all ways of exhibiting E⊕E′ (some E′) as an iterated cone on G[n_1],…,G[n_k] (and 0 if E≅0); the categorical entropy is h_t(F)=lim_{N→∞}(1/N)log δ_t(G,F^N G)∈[−∞,∞), which exists and does not depend on G. For smooth proper D it equals lim_N (1/N)log Σ_n dim Hom(G,F^N G[n])e^{−nt}.

Built on: Split-closed derived category; Split generation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap TriangulatedGenerationAndDecompositionsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Categorical entropy (h₀ of the autoequivalence of D^πF(M,Λ) induced by a symplectomorphism)

### Cauchy horizon

For an achronal initial set S, its future Cauchy horizon is H⁺(S)=closure(D⁺(S))∖I⁻(D⁺(S)). The past horizon reverses time, and the Cauchy horizon is their union, with closure and chronological past taken in the chosen ambient extension.

Built on: Achronal set; Causal future; Domain of dependence.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LorentzianGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same); [LorentzianGeometry §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same); [LorentzianGeometry §7.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same).  
Needed by 1 paper (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Cauchy horizon (future null boundary v=∞ of a vacuum development)

### Cayley graph

Also: Cayley graph of a group with respect to a generating set; Word metric.  
For a group Γ and a generating set S, the Cayley graph Cay(Γ,S) has vertex set Γ and an edge of length one between γ and γs for each γ∈Γ and s∈S (conventions differ on symmetry of S and on orientation and labelling of edges). With its path metric it is a geodesic space whose restriction to Γ is the word metric d_S(γ,γ′)=|γ⁻¹γ′|_S; for finite S different choices give quasi-isometric graphs.

Built on: Quasi-isometric embedding.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GraphSymmetryAndCayleyGraphs §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphSymmetryAndCayleyGraphs); [TeichmullerGeometry §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry); [ExpanderGraphs §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExpanderGraphs).  
Status of the work: planned for GraphSymmetryAndCayleyGraphs, after §3.1.  
Needed by 1 paper (not checked):

- [Konstantinos Tsouvalas, *ROBUST QUASI-ISOMETRIC EMBEDDINGS INAPPROXIMABLE BY ANOSOV REPRESENTATIONS*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0064): as Cayley graph (finite generating set, path metric extending the word metric)

### Cellular chain complex of the universal covering

Also: Cellular ZG-chain complex of the universal cover; Finite based free ZG-chain complex; C_*(X̃).  
For a connected CW complex X with fundamental group G, the cellular chain complex C_*(X̃) of its universal cover, with the deck-transformation action, is a complex of free ZG-modules. Choosing a lift of each cell gives a basis, well defined up to permutation and multiplication by elements ±g; for finite X it is a finite based free ZG-chain complex.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ClassifyingSpaces §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassifyingSpaces); [FinitenessAndDualityOfGroups §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FinitenessAndDualityOfGroups).  
Status of the work: planned for AlgebraicTopology, after §4.3.  
Needed by 1 paper (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Cellular chain complex of the universal cover as a ZG-complex (finite CW complexes, in particular finite models of BG)

### Cellular L²-chain complex

Also: Hilbert chain complex; L²-chain complex; Hilbert N(Γ)-chain complex.  
For a finite free Γ-CW complex Y, e.g. the universal cover of a finite CW complex with Γ=π₁, C^{(2)}_*(Y)=ℓ²(Γ)⊗_{ZΓ}C_*(Y): each C^{(2)}_i is ℓ²(Γ)^{n_i}, n_i the number of i-cells of Y/Γ, with bounded Γ-equivariant differentials. Its reduced homology ker d_i/cl(im d_{i+1}) is a Hilbert N(Γ)-module.

Built on: Group von Neumann algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VonNeumannAlgebras, after Layer 8.  
Needed by 1 paper (not checked):

- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Hilbert chain complex (universal covers of finite CW complexes)

### Census manifold

Also: SnapPea census manifold; SnapPy census manifold; Cusped census manifold; Closed census manifold.  
A cusped census manifold is an orientable cusped hyperbolic 3-manifold of the Callahan–Hildebrand–Weeks census (extended by Thistlethwaite and Burton), given by a named ideal triangulation (face-pairing data of few ideal tetrahedra; prefixes m, s, v, … by number of tetrahedra) together with a chosen peripheral basis on each cusp. Closed census manifolds (Hodgson–Weeks) are recorded as Dehn fillings M(p,q) of cusped census manifolds in these peripheral coordinates.

Built on: Ideal triangulation; Dehn surgery; Cusp of a hyperbolic manifold.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for GeometricTopology, after §7.4.  
Needed by 1 paper (not checked):

- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Cusped census manifold (named orientable cusped census manifolds with census peripheral bases); Figure-eight sister manifold (m003, the figure-eight sister); L9n14 link complement (m295, the L9n14 link complement); Meyerhoff manifold (Meyerhoff manifold m004(5,1)); Vol3 manifold (Vol3 = m007(3,1))

### Centered rarefaction wave

Also: Centered rarefaction fan.  
For a one-dimensional strictly hyperbolic conservation law U_t+F(U)_x=0, a centered i-rarefaction is a self-similar solution U=R(x/t) joining constant states by an integral curve of the ith characteristic field. Within its nonconstant fan, (DF(R)-ξI)R′=0 and λ_i(R)=ξ, with characteristic speed increasing from left to right.

Built on: Rarefaction wave.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [FiniteVolumeSchemesAndHyperbolicSystems §8.2 Hyperbolicity and elementary waves](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteVolumeSchemesAndHyperbolicSystems) (same).  
Status of the work: defined in FiniteVolumeSchemesAndHyperbolicSystems §8.2.  
Needed by 1 paper (not checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Centered rarefaction wave (two acoustic families of polytropic Euler)

### Central Garside element of a spherical parabolic subgroup

Also: z_P; c_P; Central element of a parabolic subgroup.  
For a spherical standard parabolic A_{S′}, z_{S′} is the smallest positive power of Δ_{S′} that is central in A_{S′} (Δ_{S′} or Δ_{S′}²); for a parabolic subgroup P=gA_{S′}g^{−1}, z_P=gz_{S′}g^{−1}, which does not depend on the choice of (g,S′). For irreducible P it generates the centre of P.

Built on: Garside element; Parabolic subgroup of an Artin group.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §4.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology).  
Status of the work: planned for a new roadmap: Artin groups and Hecke categories: parabolic subgroups, Garside structures and the K(π,1) property, Soergel bimodules, Rouquier complexes and triply graded link homology.  
Needed by 1 paper (not checked):

- [Jingyin Huang, *Labeled four cycles and the \(K(\pi ,1)\)-conjecture for Artin groups*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01294-w): as Central Garside element c_P of a spherical parabolic subgroup (spherical parabolics, and proper parabolics of Artin groups whose proper standard parabolics are spherical)

### Chain of lozenges

Also: Adjacent lozenges; Line of lozenges.  
A chain of lozenges is a union of closed lozenges any two of which are joined by a finite sequence of lozenges in the union, consecutive ones sharing a corner (and possibly a side). Two lozenges are adjacent if they share a side. A line of lozenges is a chain of successively adjacent lozenges whose shared sides lie on a common leaf.

Built on: Lozenge.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: pseudo-Anosov flows, bifoliated planes and lozenges.  
Needed by 1 paper (not checked):

- [Thomas Barthelmé, Steven Frankel, Kathryn Mann, *Orbit equivalences of pseudo-Anosov flows*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01332-1): as Chain of lozenges (general)

### Character height function

Also: Equivariant height function; χ-equivariant height function.  
For a group G acting freely and cocompactly by deck transformations on the universal cover X̃ of a K(G,1) CW complex (or of its n-skeleton) and a character χ:G→R, a height function is a continuous h:X̃→R with h(gx)=h(x)+χ(g); it can be built cellwise. For a closed manifold one may take a primitive of the lift of a closed 1-form representing χ.

Built on: Classifying space; Aspherical space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MorseNovikov §2.2 Periods and connected abelian covers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseNovikov) (narrower).  
Status of the work: planned for MorseNovikov, after §2.2.  
Needed by 1 paper (not checked):

- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Equivariant height function (universal covers of K(G,1)s, smooth closed-manifold version via closed 1-forms)

### Character sphere

Also: Sphere of characters; S(G).  
For a finitely generated group G, S(G)=(Hom(G,R)∖{0})/R_{>0}, the nonzero real characters modulo positive scaling, with the quotient topology from the finite-dimensional vector space Hom(G,R); it is a sphere of dimension rk H₁(G;Z)−1.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FinitenessAndDualityOfGroups, after §1.8.  
Needed by 1 paper (not checked):

- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Character sphere (general finitely generated groups)

### Characteristic constant of a spherical domain

Also: Characteristic constant; α_V; Friedland–Hayman characteristic constant.  
For an open subset V of the round unit sphere S^n with first Dirichlet eigenvalue λ(V), the characteristic constant α_V∈[0,∞] is the nonnegative root of α(α+n−1)=λ(V), with α_∅=+∞. It is the homogeneity degree of the positive harmonic function r^α φ(θ) on the cone over V in R^(n+1) vanishing on the boundary of the cone.

Built on: Dirichlet eigenvalue of the Laplacian.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EllipticProblemsOnNonsmoothDomains §6.3 The Laplacian: exponents from the cross-section](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticProblemsOnNonsmoothDomains) (narrower).  
Status of the work: planned for EllipticProblemsOnNonsmoothDomains, after §6.3.  
Needed by 1 paper (not checked):

- [Ian Fleschler, Xavier Tolsa, Michele Villa, *Carleson’s \(\varepsilon ^{2}\) conjecture in higher dimensions*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01337-w): as Characteristic constant (open subsets of S^n⊂R^(n+1))

### Characteristic development

Also: Regular characteristic development.  
A characteristic development is a solution of a specified hyperbolic field equation whose restriction to the initial characteristic hypersurfaces realizes the prescribed compatible data. Gauge-equivalent geometric developments are identified by diffeomorphisms fixing the data, whereas a gauge-fixed development carries the chosen coordinates and normalization.

Built on: Characteristic initial datum; Einstein–scalar field equation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CompressibleEulerEquationsPartII §3.3 Developments of characteristic data](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquationsPartII) (narrower); [CompressibleEulerEquationsPartII §3.5 The Goursat problem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquationsPartII) (narrower).  
Status of the work: planned for the new roadmap EinsteinEvolutionAndBlackHolesDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Characteristic development (Einstein–scalar double-null region regular away from a singular vertex)

### Characteristic foliation

Also: Characteristic line field; Characteristic distribution.  
For a hypersurface S in a symplectic manifold (M,ω), the characteristic line field is ker(ω|_(TS)), and its integral curves form the characteristic foliation. If S is a regular level set of H it is spanned by the Hamiltonian vector field of H; if ω|_S=dα for a contact form α on S, by the Reeb vector field of α.

Built on: Reeb vector field.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings). Places: [CotangentLagrangian §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/CotangentLagrangian) (wider).  
Status of the work: defined in CotangentLagrangian §4.8.  
Needed by 1 paper (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Characteristic foliation (boundaries of star-shaped domains in C^n)

### Cheeger constant

Also: Cheeger isoperimetric constant; Isoperimetric constant.  
For a closed Riemannian n-manifold M, h(M)=inf vol_{n−1}(∂A)/vol_n(A) over compact smooth codimension-zero submanifolds A⊂M with 0<vol(A)≤vol(M)/2, disconnected A allowed; equivalently the infimum of vol_{n−1}(Σ)/min(vol A, vol B) over smooth hypersurfaces Σ splitting M into A and B. For noncompact M of infinite volume one takes all compact A.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for RiemannianGeometry, after §R7.0.  
Needed by 1 paper (not checked):

- [Thomas Budzinski, Nicolas Curien, Bram Petri, *On Cheeger constants of hyperbolic surfaces*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01361-w): as Cheeger constant (closed hyperbolic surfaces)

### Chern connection

Also: Hermitian–holomorphic connection; Canonical connection of a Hermitian holomorphic bundle.  
For a holomorphic vector bundle E with a Hermitian metric over a complex manifold, the Chern connection is the unique connection compatible with the metric whose (0,1)-part is the Dolbeault operator ∂̄_E; in a holomorphic frame with metric matrix H its connection matrix is H⁻¹∂H, under a fixed matrix convention. For a holomorphic principal K_C-bundle with a reduction to the compact group K there is likewise a unique K-connection compatible with the holomorphic structure.

Built on: Hermitian metric on a complex vector bundle; Connection on a principal bundle; Reduction of structure group; Principal bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ComplexKahlerGeometry §4.2 Chern connections and Koszul–Malgrange](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Status of the work: planned for ComplexKahlerGeometry, after §4.2.  
Needed by 1 paper (not checked):

- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Chern connection (Hermitian holomorphic vector bundles and holomorphic K_C-bundles with a K-reduction)

### Chern–Weil Euler form

Also: Euler form; Pfaffian of the curvature.  
For an oriented Euclidean vector bundle of rank 2m with metric connection ∇ and skew curvature matrix Ω in a local oriented orthonormal frame, e(∇)=Pf(Ω/2π) (some authors use Pf(−Ω/2π)) is a well-defined closed 2m-form whose de Rham class is the real Euler class; for the tangent bundle of a closed oriented 2m-manifold its integral is the Euler characteristic (Chern–Gauss–Bonnet).

Built on: Pfaffian; Connection on a principal bundle; Euler class of an orbifold vector bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CharacteristicClasses §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (same); [CharacteristicClasses §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (same); [CharacteristicClasses §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (same).  
Needed by 1 paper (not checked):

- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Chern–Weil Euler form (rank-8 spinor bundles S_M and S^+W)

### Chord-arc curve

Also: Lavrentiev curve.  
A rectifiable Jordan curve is chord-arc if the length of the shorter subarc between any x and y is at most C|x-y| for some finite C independent of x,y. For an embedded arc one uses its unique connecting subarc.

Built on: Intrinsic length distance.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [KernelsAndSpectralMethods §5.3 Graph approximation of geodesic distances](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KernelsAndSpectralMethods); [RiemannianGeometry §R4.9.6b. Shared parabolic and conditional blowup theory; arbitrary-metric applications](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry).  
Status of the work: planned for GeometricMeasureTheory, after §6.4.  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Chord-arc curve (planar and Euclidean-space curves)

### Classical development of Euler initial data

Also: Classical development; Smooth development; Solution development.  
A classical development of positive-density Euler data is a solution on a spacetime region containing the initial set, agreeing with the data, with all points in the future domain of dependence of that set relative to the solution region. Initial sets may contain spacelike and characteristic pieces, and any maximality or continuation property is an additional condition.

Built on: Acoustic metric; Domain of dependence; Isentropic Euler equation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CompressibleEulerEquations §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquations) (narrower); [CompressibleEulerEquationsPartII §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquationsPartII) (same); [CompressibleEulerEquationsPartII §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquationsPartII) (same); [CompressibleEulerEquationsPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquationsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves I: the energy estimates*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.2): as Classical development (right-hand initial data and mixed characteristic fan data)

### Classifying space of the stable orthogonal group

Also: BO; Z×BO; Stable real Grassmannian.  
BO is the classifying space of the stable orthogonal group, equivalently the colimit of the real Grassmannians Gr_n(R^∞). Z×BO, recording a virtual rank, represents real K-theory KO⁰ on compact spaces, and Whitney sum makes it a group-like H-space.

Built on: Stable orthogonal group; Classifying space of a topological monoid; Grassmannian.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TopologicalKTheory §T1.6a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalKTheory) (same); [TopologicalKTheory §T1.6b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalKTheory) (same); [TopologicalKTheory §T2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalKTheory) (same); [TopologicalKTheory §T7.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalKTheory) (same).  
Needed by 1 paper (not checked):

- [Mohammed Abouzaid, Sylvain Courte, Stéphane Guillermou, Thomas Kragh, *Twisted generating functions and the nearby Lagrangian conjecture*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0052): as Stable vector bundle classifying space (BO and Z×BO with Whitney-sum H-structure)

### Clifford multiplication

Also: Clifford module structure; Spinor representation action.  
For an oriented Riemannian manifold with a Spinᶜ (or spin) structure, Clifford multiplication is the bundle map ρ:TM⊗S→S induced by the action of the Clifford algebra of the negative definite form on the complex spinor representation, so ρ(v)²=−|v|² and each ρ(v) is skew-Hermitian. In dimension three ρ identifies TY with the traceless skew-Hermitian endomorphisms of S (up to an orientation convention); in dimension four it maps S⁺ to S⁻.

Built on: Spinᶜ structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SeibergWittenTheory §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (narrower); [SpectralManifolds §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpectralManifolds) (same); [SpinGeometry §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpinGeometry) (narrower); [SpinGeometry §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpinGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Clifford multiplication (complex spinor bundles of Spinᶜ structures in dimensions 3 and 4)

### Clifford torus

Also: Clifford torus in S³; Clifford torus in a lens space.  
The Clifford torus in S³⊂C² is C={(z,w):|z|²=|w|²=1/2}, an embedded flat minimal torus of area 2π²; Clifford tori are its images under isometries of the round S³. In a round lens space L(p,q) a Clifford torus is the image under the covering projection of a Z/p-invariant Clifford torus of S³ (such as C), an embedded minimal torus of area 2π²/p.

Built on: Lens space; Minimal surface.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MinimalSurfaces §6.5 Examples in `S³` and `ℝP³`: equatorial sphere, projective plane, Clifford torus](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (narrower).  
Status of the work: planned for MinimalSurfaces, after §6.5.  
Needed by 1 paper (not checked):

- [Daniel Ketover, Yevgeny Liokumovich, *The Smale conjecture and min-max theory*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01334-z): as Clifford torus (S³ and round lens spaces)

### Clifford-linear Dirac index

Also: Real analytic index; Cl_n-linear index; Mishchenko–Fomenko index of the Dirac operator.  
For a closed spin n-manifold and a bundle of finitely generated projective Hilbert A-modules over a unital real C*-algebra A with connection, the Cl_n-linear spin Dirac operator twisted by the bundle, realized on L² sections as a regular self-adjoint odd Cl_n-linear operator, defines through its bounded transform a graded Clifford–Fredholm cycle; its class in KO_n(A) is the Clifford-linear index. For A=R the Clifford grading retains the Z/2-valued indices in dimensions 1 and 2 mod 8.

Built on: Spin Dirac operator; Clifford-linear spinor bundle; Hilbert module bundle; Bounded transform; Kasparov module; K-theory of a real C*-algebra; Sobolev space of sections.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SpinGeometry §6.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpinGeometry) (narrower).  
Status of the work: planned for SpinGeometry, after §6.0.  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Clifford-linear Dirac index (finite-projective real Hilbert A-module coefficient bundles)

### Clifford-linear spinor bundle

Also: Cl_n-linear spinor bundle; Clifford spinor bundle; Real spinor bundle.  
For a spin structure P on an oriented Riemannian n-manifold, the Cl_n-linear spinor bundle is S=P×_ℓCl_n, where Spin(n)⊂Cl_n acts on the real Clifford algebra Cl_n (v²=−|v|²) by left multiplication. It is Z/2-graded by the Clifford grading, carries left Clifford multiplication by tangent vectors and a commuting right Cl_n-action, and inherits a metric and the spin lift of the Levi-Civita connection; irreducible or complex spinor bundles are obtained from other Spin(n)-modules.

Built on: Spin structure; Associated bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpinGeometry §5.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpinGeometry) (same).  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Clifford spinor bundle (regular left Cl_n-module model, retaining real indices in all dimensions)

### Close maps

Also: Maps at bounded distance; Maps at finite distance.  
Two maps f,g:X→Y into a metric space are close (at bounded distance) if sup_(x∈X) d(f(x),g(x))<∞.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CATZeroSpaces §5.2 The flat strip theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CATZeroSpaces).  
Status of the work: in the new roadmap CoarseGeometryOfGroupsDictionary ([pull request #6372](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6372), open).  
Needed by 1 paper (not checked):

- [Anthony Genevois, Romain Tessera, *Asymptotic geometry of lamplighters over one-ended groups*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01278-w): as Maps at bounded distance (general)

### Closed topological disc

Also: Topological disc; Embedded closed two-disc.  
A closed topological disc in a topological surface is a subset homeomorphic to the closed unit disc; its interior and boundary circle are the images of the open disc and of S¹. No smoothness of the boundary is assumed.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MordellLawrenceVenkatesh §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh).  
Status of the work: planned for PlanarTopology, after Layer 2.  
Needed by 1 paper (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Topological disc (in the disc or sphere, with area measured by the area form)

### Closed transversal

Also: Transverse circle; Closed transverse curve.  
A closed transversal of a codimension-one foliation is a closed curve in M transverse to it: in each foliation chart its transverse coordinate is strictly monotone along the curve; for C¹ foliations, its velocity is nowhere tangent to the leaves.

Built on: Foliation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FoliationCStarAlgebras §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FoliationCStarAlgebras) (narrower).  
Status of the work: planned for GeometricTopology, after §10.1.  
Needed by 1 paper (not checked):

- [Tao Li, *Taut foliations of 3-manifolds with Heegaard genus 2*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0038): as Closed transversal (topological foliations of 3-manifolds; representable by embedded circles)

### Cluster algebra

Also: Cluster algebra of geometric type; Cluster structure.  
The cluster algebra of an initial seed is the subring of its ambient field generated by the cluster variables of all seeds reachable by finite sequences of mutations, together with the frozen variables and the inverses of those frozen variables declared invertible. A cluster structure on a ring is an identification of the ring with such an algebra; it singles out a mutation class of seeds.

Built on: Cluster seed; Cluster mutation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClusterAlgebras §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (wider); [ClusterAlgebras §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (same).  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Cluster algebra (the specified cluster structure on C[X(Λ_β,T)] with partially invertible frozen variables)

### Cluster Poisson variety

Also: Cluster X-variety; Fock–Goncharov coordinates; Cluster Poisson coordinates; Cross-ratio coordinates.  
For a seed with skew-symmetrisable exchange matrix ε, the cluster Poisson torus has coordinates X_i and bracket {X_i,X_j}=ε_ij X_i X_j; mutation at k sets X_k'=X_k^{−1} and X_i'=X_i(1+X_k^{−sgn ε_ik})^{−ε_ik} for i≠k. The cluster Poisson variety glues the tori of all mutation-equivalent seeds by these maps. For PGL₂-local systems on a triangulated surface, the coordinate X_E of an edge is the cross-ratio of the flags or decorations at the vertices of the quadrilateral with diagonal E.

Built on: Cluster seed; Cluster mutation; Quiver mutation; Ideal triangulation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ClusterAlgebras §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (narrower).  
Status of the work: planned for ClusterAlgebras, after §3.3.  
Needed by 1 paper (not checked):

- [Alexander B. Goncharov, Zhe Sun, *Exponential volumes of moduli spaces of hyperbolic surfaces*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01434-4): as Cluster Poisson coordinates (Fock–Goncharov cross-ratio coordinates on P_S, including boundary coordinates B_F)

### Cluster seed

Also: Seed; Seed of geometric type; A-seed.  
A seed of geometric type in a field F of rational functions in N variables (over C or Q) is a pair (x̃,Q). Here x̃=(x_1,…,x_N) is an extended cluster, a free generating set of F split into mutable cluster variables and frozen variables, and Q is an ice quiver whose vertices are labelled by these variables.

Built on: Ice quiver.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClusterAlgebras §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (wider); [ClusterAlgebras §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (same); [ClusterAlgebras §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (same).  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Cluster seed (geometric type; regular functions on X(Λ_β,T), mutable variables indexed by compressing curves, frozen by marked points)

### Clutching construction

Also: Clutching function; Clutched bundle.  
For a map α:S^(n−1)→GL(r,R) (or O(r), SO(r), GL(r,C)), the clutched bundle E_α→S^n is obtained from the trivial bundles D^n_+×R^r and D^n_−×R^r by identifying (x,v) with (x,α(x)v) over the equator S^(n−1). Homotopic clutching maps give isomorphic bundles.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CharacteristicClasses §1.1d](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (same); [TopologicalKTheory §T1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalKTheory) (wider); [HomotopySpheres §4A.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres) (same).  
Needed by 1 paper (not checked):

- [Matthias Kreck, Yang Su, *Mapping class group of manifolds which look like 3-dimensional complete intersections*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0036): as Clutching construction (α:S³→SO(4) giving oriented R⁴-bundles over S⁴)

### Coarse embedding

Also: Uniform embedding; Parameters of a coarse embedding.  
A map f:X→Y of metric spaces is a coarse embedding if there are nondecreasing functions ρ_−,ρ_+:[0,∞)→[0,∞) with ρ_−(t)→∞ as t→∞ such that ρ_−(d(x,x′))≤d(f(x),f(x′))≤ρ_+(d(x,x′)) for all x,x′.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Anthony Genevois, Romain Tessera, *Asymptotic geometry of lamplighters over one-ended groups*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01278-w): as Coarse embedding (general)

### Coarsely simply connected space

Also: Coarsely simply connected graph; Coarsely 1-connected graph; R-coarsely simply connected.  
A connected graph Z is coarsely simply connected if, for some R≥0, the 2-complex obtained from Z by attaching a 2-cell along every cycle of length at most R is simply connected. For a geodesic metric space one asks that a Rips complex at some scale be simply connected. The property is invariant under quasi-isometry, and a finitely generated group is finitely presented iff its Cayley graphs are coarsely simply connected (theorems).

Built on: Quasi-isometry.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Anthony Genevois, Romain Tessera, *Asymptotic geometry of lamplighters over one-ended groups*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01278-w): as Coarsely simply connected graph (connected graphs)

### Cocore disk

Also: Cocore; Cocore of a handle; Unstable disk of a Weinstein handle.  
For an n-dimensional k-handle D^k×D^{n−k}, the core is D^k×{0} and the cocore is {0}×D^{n−k}, meeting the core transversely in one point. For a Weinstein handle of index k in dimension 2n the cocore is the unstable disk of the critical point under the Liouville flow; for k=n it is an exact Lagrangian disk which, extended by the flow through the completion, is a properly embedded cylindrical exact Lagrangian with the belt Legendrian sphere at infinity.

Built on: Handle attachment; Weinstein handle; Cylindrical Lagrangian submanifold.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CerfTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CerfTheory) (narrower); [RicciFlow §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (narrower).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Cocore disk (index-n Weinstein handles in dimension 2n, extended through the completion)

### Codifferential

Also: Formal adjoint of d; δ; d^*.  
On a Riemannian manifold the codifferential δ:Ω^q→Ω^{q−1} is the formal L²-adjoint of the exterior derivative, ∫⟨dα,β⟩=∫⟨α,δβ⟩ for compactly supported smooth forms; on an oriented n-manifold δ=(−1)^{n(q+1)+1}⋆d⋆ on q-forms. It is applied weakly to L² forms, and dδ+δd is the Hodge Laplacian.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SobolevDifferentialForms §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevDifferentialForms) (narrower); [SobolevDifferentialForms §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevDifferentialForms) (narrower).  
Status of the work: planned for a new roadmap: global analysis on noncompact and singular manifolds: L² cohomology and L²-invariants, manifolds with fibred corners, and Atiyah–Patodi–Singer index theory.  
Needed by 1 paper (not checked):

- [Chris Kottke, Frédéric Rochon, *\(L^{2}\)-Cohomology of quasi-fibered boundary metrics*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01253-5): as Codifferential (general Riemannian manifolds, applied weakly to L² forms)

### Cofibrant chain complex

Also: Cofibrant complex; DG-projective complex; Homotopically projective complex; K-projective complex.  
A (co)chain complex P of modules over a commutative ring R is cofibrant (DG-projective) if it is a retract of a semifree complex, one admitting an exhaustive filtration with free graded successive quotients on which the differential lowers filtration; equivalently it is degreewise projective and K-projective, i.e. Hom_R(P,−) carries acyclic complexes to acyclic complexes. These are the cofibrant objects of the projective model structure; over a field every complex is cofibrant.

Tau Ceti roadmaps: roadmaps use it without defining it (three readings).  
Status of the work: planned for DerivedModuleAlgebra, after §0.I.1.  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Cofibrant complex (hom-complexes of A∞ categories over R, for derived tensor and quotient constructions)

### Coherent orientation system

Also: Coherent orientations; System of coherent orientations; System of orientations.  
For a Floer-theoretic moduli problem, a coherent orientation system is a choice of orientation of the determinant line bundle of each family of linearized Cauchy–Riemann operators, indexed by homotopy classes of disks, strips or cylinders, compatible with the gluing isomorphisms det D_1⊗det D_2≅det(D_1#D_2) under concatenation. It orients all regular moduli spaces so that signed boundary counts of one-dimensional moduli spaces cancel; existence and uniqueness up to equivalence are theorems.

Built on: Determinant line of a Fredholm operator; Real Cauchy–Riemann operator.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeegaardFloer §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [HeegaardFloer §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [HeegaardFloer §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer).  
Status of the work: planned for HeegaardFloer, after §6.8.  
Needed by 1 paper (not checked):

- [Nathan Dowlin, *A Spectral Sequence from Khovanov Homology to Knot Floer Homology*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1039): as Coherent orientation system (Whitney-disk operators in Heegaard Floer theory; α boundary degenerations positive, β negative)

### Cohomological dimension of a group

Also: cd(G).  
The cohomological dimension cd(G) of a group G is the supremum of the n with H^n(G;M)≠0 for some ZG-module M, equivalently the minimal length of a projective resolution of the trivial module Z over ZG (∞ if there is no finite one). Over another ring R one defines cd_R(G) likewise.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FinitenessAndDualityOfGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FinitenessAndDualityOfGroups) (same).  
Needed by 1 paper (not checked):

- [Zachary Munro, *Random groups are not n-cubulated*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0031): as Cohomological dimension of a group (integral cohomological dimension)

### Cohomology ring

Also: Cohomology algebra; Real cohomology algebra; Real cohomology ring.  
For a space X and a commutative ring R, H*(X;R)=⊕_{k≥0}H^k(X;R) with the cup product is a graded-commutative unital R-algebra, its unit the class of the constant cochain 1 in degree 0; it is contravariantly functorial in X. For a smooth manifold and R=ℝ the de Rham isomorphism identifies it with closed forms modulo exact forms under the wedge product.

Built on: De Rham homomorphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (wider); [AlgebraicTopology §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (wider).  
Needed by 1 paper (not checked):

- [Aleksandr Berdnikov, Larry Guth, Fedor Manin, *Degrees of maps and multiscale geometry*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2023.33): as Real cohomology algebra (real coefficients on compact manifolds and finite complexes; de Rham model)

### Coisotropic reduction

Also: Symplectic reduction of a coisotropic submanifold; Characteristic reduction; Reduced space of a coisotropic submanifold.  
For a coisotropic submanifold C of a symplectic manifold (X,ω), the kernel (TC)^ω of ω|_C is an integrable distribution whose leaves form the characteristic foliation; when the leaf space is a smooth Hausdorff manifold it carries a unique symplectic form pulling back to ω|_C, the reduced space. Marsden–Weinstein reduction at a regular value of a moment map for a free action is the case C=μ^{−1}(0).

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HamiltonianReduction §R3.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction) (narrower); [CotangentLagrangian §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/CotangentLagrangian) (narrower).  
Status of the work: planned for CotangentLagrangian, after §4.8.  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Symplectic reduction (coisotropic corner strata of sectors, locally F×T*R^k with reduced space F; exact version)

### Collapsing sequence of Riemannian manifolds

Also: Volume collapse; Collapsed limit; Collapsing sequence.  
A sequence of complete Riemannian n-manifolds with a uniform lower Ricci bound collapses if the volumes of unit balls about basepoints tend to zero; under a uniform diameter bound this is independent of basepoints and, for unit diameter, means total volume tends to zero. A collapsed limit is a (pointed) Gromov–Hausdorff limit of a collapsing sequence; it has Hausdorff dimension less than n.

Built on: Pointed Gromov–Hausdorff convergence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: length spaces, metric cones and pointed Gromov–Hausdorff limits.  
Needed by 1 paper (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Volume collapse (unit-diameter hyperkähler metrics on the K3 manifold with total volume tending to zero)

### Comass

Also: Comass norm.  
The comass of a k-covector φ on an inner product space is sup φ(ξ) over unit simple k-vectors ξ, i.e. the maximum of φ on oriented unit k-planes; it is the norm dual to the mass norm on k-vectors. The comass of a k-form on a Riemannian manifold is the supremum over points of its pointwise comass.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [CalibratedGeometry §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry) (narrower).  
Status of the work: defined in CalibratedGeometry §1.1.  
Needed by 1 paper (not checked):

- [Zhenhua Liu, *On a conjecture of Almgren: area-minimizing submanifolds with fractal singular sets*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.3): as Comass (smooth d-forms on a Riemannian manifold)

### Combinatorial 2-complex

Also: Combinatorial complex of dimension two.  
A combinatorial 2-complex is a 2-dimensional CW complex given by a graph Γ and a combinatorial map λ from a disjoint union of subdivided circles to Γ, with one 2-cell attached along each circle. Presentation complexes of group presentations are the one-vertex examples.

Built on: Immersion of graphs.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [FreeGroupsAndLimitGroups §6.0a Compact polygonal surfaces and their boundary incidence](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups) (same).  
Status of the work: defined in FreeGroupsAndLimitGroups §6.0a.  
Needed by 1 paper (not checked):

- [Marco Linton, *One-relator hierarchies*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0040): as Combinatorial 2-complex (attaching maps are graph immersions)

### Combinatorial map of cell complexes

Also: Combinatorial map; Cubical map; Cellular map that is an isomorphism on each cell.  
A combinatorial map between polyhedral (simplicial, cubical) complexes is a continuous map f:X→Y such that for each cell C of X the restriction f|C is a homeomorphism onto a cell of Y respecting the face structure (an isometry onto a cube for cube complexes, affine for simplicial complexes). Combinatorial automorphisms of a cube complex are isometries of its piecewise Euclidean metric.

Built on: Polyhedral complex; Cubical complex.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [QuasiregularMaps §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuasiregularMaps) (narrower).  
Status of the work: planned for a new roadmap: polyhedral, simplicial and cubical complexes and their links.  
Needed by 1 paper (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Combinatorial map (maps of cell complexes; actions by cubical isometries are actions by combinatorial automorphisms)

### Combinatorial Teichmüller space

Also: Teichmüller space of metric ribbon graphs; Marked ribbon-graph space; T_RG.  
For a surface Σ with boundary, the combinatorial Teichmüller space consists of metric ribbon graphs G with vertices of valence at least three, marked by a homotopy class of homotopy equivalences Σ→G (spine embeddings) carrying boundary components to boundary cycles, modulo isomorphisms of marked metric graphs. It is a cell complex whose open cells are positive orthants of edge lengths; boundary-length conditions cut out subcomplexes by linear equations.

Built on: Metric ribbon graph.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §3.3.  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Marked ribbon-graph space (surfaces S∖γ, paired boundary cycles of equal length)

### Commensurable elements of a group

Also: Commensurable curves; Globally parallel curves.  
Elements g,h of a group are commensurable if g^m is conjugate to h^n for some nonzero integers m,n. For closed curves in a surface (conjugacy classes of π₁), this means their free homotopy classes have conjugate nonzero powers; in surface groups this holds iff both are nonzero powers of a common primitive class up to conjugacy.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorial group theory: Garside elements, automatic structures, Hopf properties and Boone–Higman embeddings.  
Needed by 1 paper (not checked):

- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Commensurable curve (essential immersed loops in the marked torus; for unobstructed loops this is global parallelism)

### Commensurable groups

Also: Abstractly commensurable groups; Commensurability.  
Two groups are (abstractly) commensurable if they have isomorphic finite-index subgroups. Two subgroups H,K of a group G are commensurable in G if H∩K has finite index in both H and K.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ArithmeticFuchsianGroups §2.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticFuchsianGroups); [BallQuotientsAndComplexHyperbolicLattices §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices); [HilbertModularForms §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularForms).  
Status of the work: planned for FinitenessAndDualityOfGroups, after §1.6.  
Needed by 1 paper (not checked):

- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Commensurable group (abstract commensurability)

### Commutator length

Also: cl(g).  
For g in the commutator subgroup [G,G] of a group G, its commutator length cl(g) is the least number of commutators whose product is g, often set to ∞ outside [G,G]. Stable commutator length is scl(g)=lim_n cl(gⁿ)/n.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FiniteGroupInvariants §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteGroupInvariants) (narrower).  
Status of the work: planned for FreeGroupsAndLimitGroups, after §6.5.  
Needed by 1 paper (not checked):

- [Dustin Connery-Grigg, *Hamiltonian Floer theory on surfaces: linking, positively transverse foliations and spectral invariants*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01274-0): as Commutator length (universal cover of Ham(S²,ω), a perfect group)

### Compact Lie group G₂

Also: Compact real form of G₂; Compact G₂ group; G₂.  
G₂ is the subgroup of GL(7,R) fixing the 3-form φ₀=e^{123}+e^{145}+e^{167}+e^{246}−e^{257}−e^{347}−e^{356} on R⁷ (one of several equivalent sign conventions). It is a compact, connected, simply connected simple Lie group of dimension 14 contained in SO(7), and is the automorphism group of the octonions.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LieHighestWeight §Layer 8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieHighestWeight); [LocalLanglandsCorrespondenceForG2 §From TauCetiRoadmap.ExceptionalThetaCorrespondencesForG2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalLanglandsCorrespondenceForG2).  
Status of the work: planned for LieGroups, after §7.4.  
Needed by 1 paper (not checked):

- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Compact G₂ group (compact real form, not the split form)

### Compactly supported Lagrangian submanifold

Also: Lagrangian standard at infinity; Lagrangian equal to the zero section near the boundary.  
A Lagrangian submanifold (or immersion) L of a cotangent bundle T*N is compactly supported if it coincides with the zero section outside a compact subset of T*N whose projection lies in the interior of N. For N=D^n this means L agrees with the zero section over a neighbourhood of ∂D^n, so ∂L=S^{n-1}.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CotangentLagrangian, after §2.2.  
Needed by 1 paper (not checked):

- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Compactly supported Lagrangian (N=D^n; fillings of the Legendrian unknot)

### Complete intersection

Also: Smooth complete intersection; Smooth projective complete intersection.  
A smooth complete intersection of multidegree (d₁,…,d_r) in CPⁿ is a smooth subvariety X of dimension n−r cut out by r homogeneous polynomials of degrees d_i whose differentials are linearly independent at every point of X. Its diffeomorphism type depends only on n and the multidegree; complete-intersection surfaces have r=n−2.

Built on: Algebraic surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PurityForFlatCohomology §7.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology) (wider).  
Needed by 1 paper (not checked):

- [David Baraglia, Hokuto Konno, *Irreducible 4-manifolds can admit exotic diffeomorphisms*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0040): as Complete intersection (complex surfaces in CPⁿ, all degrees d_i≥2, no singular complete intersections)

### Complete Riemannian manifold

Also: Complete Riemannian metric; Metrically complete Riemannian manifold.  
A connected Riemannian manifold is complete if its Riemannian distance is a complete metric; by Hopf–Rinow this is equivalent to geodesic completeness and to compactness of closed bounded sets. For nonsmooth or singular metrics completeness refers to the induced length metric, and the treatment of singular points must be specified.

Built on: Uniformly Euclidean metric.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [RiemannianGeometry §R4.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (same).  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Complete Riemannian metric (uniformly Euclidean metric with isolated singular points retained and completed across)

### Completed path algebra

Also: Complete path algebra; Arrow-adic completion of the path algebra.  
For a finite quiver Q and a field k, the complete path algebra k⟨⟨Q⟩⟩ is the completion of the path algebra kQ at the two-sided ideal m generated by the arrows. Its elements are possibly infinite k-linear combinations of paths, including the trivial paths e_v, multiplied by concatenation. It carries the m-adic topology, with basic neighbourhoods of 0 the ideals m^N of series with no paths of length <N. It contains the vertex subalgebra R=⊕_v k e_v.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FreeProbability §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeProbability) (narrower); [LocalAnabelianGeometryPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalAnabelianGeometryPartII) (narrower); [AnabelianGeometryAndNonabelianChabauty §Word algebra and shuffle coordinates](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower).  
Status of the work: planned for QuiverRepresentations, after §0.1.  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Completed path algebra (complex coefficients, finite quivers)

### Completion of a Liouville domain

Also: Liouville completion; Completed Liouville manifold; Completed complement of a divisor.  
A Liouville domain (W,λ) is a compact manifold with boundary and a 1-form λ such that dλ is symplectic and the Liouville vector field Z (ι_Zdλ=λ) points outward along ∂W; its completion is Ŵ=W∪_{∂W}([0,∞)×∂W) with λ extended by e^r·λ|_{∂W} on the end, a Liouville manifold well defined up to Liouville isomorphism. If D⊂M is a symplectic divisor with [ω] Poincaré dual to a positive multiple of [D], ω is exact on M∖D and the complement of a suitable tubular neighbourhood of D is a Liouville domain whose completion is the completed complement of D, well defined up to Liouville deformation.

Built on: Symplectic manifold; Symplectic submanifold; Anticanonical divisor; Tubular neighborhood.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DGFloer §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer).  
Status of the work: planned for DGFloer, after §6.2.  
Needed by 1 paper (not checked):

- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Liouville completion of a divisor complement (complement of a smooth anticanonical divisor D with PD[D]=[ω])

### Complex Laplacian

Also: Laplacian on a Kähler manifold; Δ_ω.  
On a Kähler manifold (X,ω), the complex Laplacian of a real C² function is Δ_ωh=tr_ω(i∂∂̄h)=g^{ab̄}∂_a∂_{b̄}h. With ω=g(J·,·) and g_{ab̄} the complex-bilinear extension of g evaluated on ∂_a,∂_{b̄}, it equals one half of the Riemannian Laplacian div_g grad_g h; other normalizations of g_{ab̄} give the Riemannian Laplacian itself.

Built on: Trace of a (1,1)-form; Kähler manifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [ComplexHessianEquations §3.1 Eigenvalue functions, `i∂∂̄` and the complex Laplacian](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (wider).  
Status of the work: defined in ComplexHessianEquations §3.1.  
Needed by 1 paper (not checked):

- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Laplacian on a Kähler manifold (real functions, the paper’s complex normalization)

### Complex of simplices

Also: Simplex complex; Δ-complex; Generalized simplicial complex.  
A complex of simplices is the quotient of a disjoint union of simplices by identifications of faces through combinatorial isomorphisms (affine maps sending vertices to vertices), such that the quotient map is injective on the interior of each simplex. It is a simplicial complex exactly when every simplex has distinct vertices and is determined by its vertex set.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap PolyhedralAndCubicalComplexesDictionary ([pull request #6414](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6414), open).  
Needed by 1 paper (not checked):

- [Zachary Munro, *Random groups are not n-cubulated*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0031): as Simplex complex (links of vertices in cube complexes)

### Complex subtorus

Also: Subtorus of a complex torus.  
A complex subtorus of a complex torus A=V/Λ is a connected closed complex Lie subgroup B⊂A; equivalently B=W/(W∩Λ) for a complex subspace W⊂V in which W∩Λ is a lattice. It is itself a complex torus.

Built on: Complex torus.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AbelianSchemesAndArithmeticModuli §A6.3 Images of homomorphisms over the original field](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower).  
Status of the work: planned for ComplexTori, after §1.3.  
Needed by 1 paper (not checked):

- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Complex subtorus (nontrivial subtori on which a holomorphic 1-form does not vanish identically)

### Complexification of a Lie group

Also: Complexification; Complexified Lie algebra; Universal complexification.  
The complexification of a real Lie algebra g is g_C=g⊗_R C with the C-bilinear extension of the bracket. For a compact Lie group K its complexification K_C is the complex reductive group containing K as a maximal compact subgroup with Lie algebra k_C, characterized by the universal property that every Lie group homomorphism from K to a complex Lie group extends uniquely to a holomorphic homomorphism on K_C. Real representations of K, such as the isotropy representation on p, extend to holomorphic representations of K_C on their complexifications.

Built on: Semisimple Lie group; Cartan involution.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LieGroups §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups) (wider); [LieGroups §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups) (same); [LieGroups §7.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups) (same).  
Needed by 1 paper (not checked):

- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Complexification (g_C, k_C, p_C and K_C acting on p_C by the complexified isotropy representation)

### Concordance of submanifolds

Also: Topological concordance; Smooth concordance; Locally flat concordance; Concordant surfaces.  
Submanifolds Σ₀,Σ₁⊂X homeomorphic to Σ are concordant if there is a submanifold C⊂X×[0,1] homeomorphic to Σ×[0,1], properly (neatly) embedded, with C∩(X×{0,1})=(Σ₀×{0})∪(Σ₁×{1}). It is a topological concordance if C is locally flat, and a smooth concordance if C and the Σ_i are smooth submanifolds; knot concordance is the case X=S³, Σ=S¹.

Built on: Neat embedding; Embedded submanifold of class C^k.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricTopology §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [GeometricTopology §Layer 6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Michelle Daher, Mark Powell, *Smoothing 3-manifolds in 5-manifolds*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01413-9): as Topological concordance (topological (locally flat) concordance of surfaces in 4-manifolds); Smooth concordance (smooth concordance of surfaces in 4-manifolds)

### Configuration category

Also: con(M).  
For a manifold M, the configuration category con(M) is an ∞-category (modelled by a complete Segal space or a topological category) over finite sets, whose objects are finite configurations in M (injective maps S→M of finite sets) and whose morphisms are ‘sticky’ paths of configurations in which points may collide and afterwards stay together, inducing maps of label sets; composition is concatenation. It refines the configuration spaces of M by recording how points merge, and embeddings induce maps of configuration categories.

Built on: Configuration space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 1 paper (not checked):

- [Manuel Krannich, Alexander Kupers, *The Disc-structure space*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.25): as Configuration category (used to define the Top(d)-action; complete Segal space model)

### Conformal annulus

Also: Annular domain; Ring domain; Doubly connected domain.  
A conformal annulus is a Riemann surface, or an open subset of one, conformally equivalent to a round annulus {r<|z|<R} with 0≤r<R≤∞; the degenerate cases are punctured disks and C^*. In extremal-length problems on a surface one requires its core curve to be freely homotopic to a given curve.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ComplexCurveModuli §6.1 Annuli, collars and Deligne–Mumford convergence](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexCurveModuli) (narrower).  
Status of the work: planned for ComplexCurveModuli, after §6.1.  
Needed by 1 paper (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Annular domain (embedded annuli with core in a given free homotopy class)

### Conformal Killing vector field

Also: Conformal vector field.  
A vector field X on a pseudo-Riemannian manifold is conformal Killing when L_Xg=2ψg for a scalar function ψ. It is homothetic when ψ is constant, and along a null hypersurface the same equation may instead be imposed only on its degenerate induced tensor.

Built on: Induced metric; Lie derivative; Null hypersurface.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EinsteinConstraintEquations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EinsteinConstraintEquations) (narrower); [EinsteinConstraintEquations §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EinsteinConstraintEquations) (narrower).  
Status of the work: planned for LorentzianGeometry, after §4.2.  
Needed by 1 paper (not checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Conformal Killing vector field (homothety ψ=1 along an incoming null cone)

### Conformal map

Also: Conformal diffeomorphism; Conformal local diffeomorphism.  
A conformal map between Riemannian manifolds (M,g) and (N,h) of the same dimension is a smooth map Φ with Φ*h=λ²g for a smooth positive function λ; equivalently each dΦ_x is a nonzero multiple of a linear isometry, so Φ is a local diffeomorphism. Orientation reversal is allowed unless stated; in dimension two the orientation-preserving conformal maps are the holomorphic maps with nonvanishing derivative.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [Surfaces §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/Surfaces) (narrower); [ConformalMapping §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/ConformalMapping) (narrower).  
Status of the work: planned for RiemannianGeometry, after §1.3.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Chao Li, *Generalized soap bubbles and the topology of manifolds with positive scalar curvature*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.3): as Conformal map (equal-dimensional Riemannian manifolds, either orientation, constant and branched maps excluded)

### Congruence of immersions

Also: Congruent immersions; Rigid-motion equivalence; Direct congruence.  
Two maps or immersions f₁,f₂:S→R^n are congruent if f₂=A∘f₁ for a Euclidean isometry A(x)=Qx+b with Q∈O(n), and directly congruent if moreover det Q=+1. For different source surfaces one compares f₂∘φ with f₁ for a specified diffeomorphism φ; in a Riemannian manifold the isometry group replaces the Euclidean group.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RiemannianGeometry, after §R5a.2.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Tim Hoffmann, Andrew O. Sageman-Furnas, *Compact Bonnet pairs: isometric tori with the same curvatures*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00159-z): as Congruence (parametrized immersions into R³, det Q=+1; also exclusion of all isometries including reflections)

### Conical limit point

Also: Radial limit point.  
For a convergence action of Γ on Y, a point p∈Y is conical if there are distinct γ_n∈Γ and distinct a,b∈Y with γ_n p→a and γ_n y→b for all y≠p (locally uniformly on Y∖{p}). For Kleinian groups this is the classical condition that an orbit accumulates at p within bounded distance of a geodesic ray ending at p.

Built on: Convergence group action.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap CoarseGeometryOfGroupsDictionary ([pull request #6372](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6372), open).  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Conical limit point (convergence actions on compact metrizable spaces)

### Conjugate special coordinates

Also: Special holomorphic coordinates; Local period map.  
On a special Kähler manifold of complex dimension n, conjugate special coordinates are holomorphic functions z¹,…,zⁿ,w₁,…,wₙ whose real parts Re dz^i, Re dw_j are ∇-parallel and form a Darboux frame; then τ_ij=∂w_j/∂z^i is symmetric with Im τ>0 and ω is a fixed multiple of Im τ_ij dz^i∧dz̄^j. Two such systems differ by a real affine symplectic transformation.

Built on: Special Kähler manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HyperkahlerAndQuaternionKahlerGeometryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Special holomorphic coordinate (complex dimension one, τ=dw/dz, ω=(i/2)Im τ dz∧dz̄)

### Conjugate Spinᶜ structure

Also: Charge-conjugate Spinᶜ structure; Self-conjugate Spinᶜ structure.  
For a Spinᶜ structure s with principal Spinᶜ(n)-bundle P, the conjugate s̄ is the Spinᶜ structure obtained by changing P through the automorphism [q,z]↦[q,z̄] of Spinᶜ(n)=(Spin(n)×U(1))/{±1}; equivalently its spinor bundle is the complex conjugate of that of s with the induced Clifford multiplication. Its determinant line is the dual line, so c₁(s̄)=−c₁(s); s is self-conjugate if s̄≅s as Spinᶜ structures, which is stronger than the vanishing of the real first Chern class.

Built on: Spinᶜ structure; Determinant line of a Spinᶜ structure.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SeibergWittenTheory §Layer 2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory).  
Status of the work: planned for FourManifolds, after §4.1.  
Needed by 1 paper (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Conjugate spin-c structure (Spinᶜ structures on 3- and 4-manifolds; self-conjugacy as isomorphism)

### Conjugate surface of a plabic graph

Also: Conjugate surface; Ribbon surface of a bicoloured graph.  
For a plabic graph G, its conjugate surface is the oriented surface with boundary obtained by thickening G to a ribbon graph. The cyclic order of half-edges is the planar one at white vertices and reversed at black vertices; equivalently, bands acquire half-twists at black vertices. It deformation retracts onto G, and its boundary components follow the zig-zag (alternating-strand) paths of G.

Built on: Plabic graph.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SurfaceTopology, after Layer 2.  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Conjugate surface (conjugate surfaces of plabic fences, with univalent white vertices capped)

### Conley index

Also: Index pair; Equivariant Conley index; Homotopy Conley index.  
For a flow on a locally compact metric space and an isolated invariant set S (the maximal invariant set of some compact isolating neighbourhood), an index pair is a compact pair (N,L), L⊂N, such that the closure of N∖L isolates S, L is positively invariant relative to N, and orbits leaving N pass through L first. The Conley index of S is the pointed homotopy type of N/L, independent of the index pair; for a flow equivariant under a compact Lie group G, G-invariant index pairs give a G-equivariant pointed homotopy type.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for IntegrableSystems, after §5.4.  
Needed by 1 paper (not checked):

- [Sungkyung Kang, JungHwan Park, Masaki Taniguchi, *Exotic Dehn twists and homotopy coherent group actions*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01378-1): as Conley index (finite-dimensional flows, (S¹×Z_p)-equivariant)

### Connected sum

Also: Connected sum of manifolds; M#N.  
For connected n-manifolds M and N with embedded closed balls in their interiors (via orientation-preserving charts when oriented), M#N is obtained by deleting the open balls and gluing the boundary spheres by an orientation-reversing standard identification, smoothing along collars. For connected oriented manifolds it is well defined up to orientation-preserving diffeomorphism, and the boundaries of M and N persist.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same).  
Needed by 1 paper (not checked):

- [David Gabai, David Gay, Daniel Hartman, Vyacheslav Krushkal, Mark Powell, *Pseudo-isotopies of simply connected 4-manifolds*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10026): as Connected sum (iterated with S²×S²)

### Connection of unramified exponential type

Also: Singularity of unramified exponential type; Good formal decomposition without ramification.  
A formal meromorphic connection at q=0 has a singularity of unramified exponential type (pole order two) if it is formally gauge equivalent to a finite direct sum ⊕_λ(∇^reg_λ+λq^{−2}·id) over distinct λ∈C with each ∇^reg_λ regular singular, i.e. its formal decomposition needs no ramification and only exponential factors e^{λ/q}. At q=∞ the same is asked in Q=1/q; regular singular connections are the case of the single summand λ=0.

Built on: Formal meromorphic connection; Formal gauge equivalence; Regular singular connection.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PainleveEquations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PainleveEquations); [IrregularSingularitiesOfLinearSystems §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IrregularSingularitiesOfLinearSystems).  
Status of the work: planned for FormalConnectionsOpers, after §3.4.  
Needed by 1 paper (not checked):

- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Singularity of unramified exponential type (at q=0 and at q=∞, pole order two)

### Conormal bundle

Also: Lagrangian conormal; Positive conormal cone; Half-conormal.  
For a submanifold N of a manifold Q, its conormal bundle is N*N={(q,p)∈T*Q: q∈N, p vanishes on T_qN}, a closed Lagrangian submanifold of T*Q with its canonical symplectic form. For a cooriented hypersurface N, the closed positive half-conormal (nonnegative multiples of covectors positive on the coorientation, zero covectors included) is a Lagrangian with boundary N on the zero section.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CotangentLagrangian §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/CotangentLagrangian) (same).  
Status of the work: planned for CotangentLagrangian, after §2.2.  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Lagrangian conormal cone (closed positive half-conormal of a cooriented curve on a surface L, transported into a Weinstein neighbourhood of L)

### Conormal cycle

Also: Normal cycle; Conormal current.  
For a compact set A in an n-manifold M of a suitable class (convex bodies, submanifolds with corners, sets of positive reach, subanalytic sets), the conormal cycle nc(A) is the (n−1)-dimensional Lipschitz Legendrian integral cycle in the cosphere bundle P₊(T*M) carried by the pairs (x,[ξ]) with x∈A and ξ≤0 on the tangent cone Tan(A,x), with its canonical orientation and multiplicities. For a convex body in Euclidean space it is the outward unit normal bundle.

Built on: Tangent cone of a subset; Oriented projectivization; Submanifold with corners; Lipschitz submanifold; Integration of differential forms.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integral geometry and geometric tomography: star bodies and intersection bodies, Brascamp–Lieb data, smooth valuations and Crofton measures, and simple manifolds for geodesic X-ray transforms.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Conormal cycle (compact submanifolds with corners and convex bodies)

### Constant scalar curvature Kähler metric

Also: cscK metric.  
A Kähler metric is a constant scalar curvature Kähler (cscK) metric if its scalar curvature is constant; on a compact manifold the constant is determined by c₁(X) and the Kähler class. Kähler–Einstein metrics are cscK, and a cscK metric whose class is proportional to c₁(X) is Kähler–Einstein.

Built on: Kähler metric; Scalar curvature.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexKahlerGeometry, after §6.1.  
Needed by 1 paper (not checked):

- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Constant scalar curvature Kähler metric (approximating metrics with constants depending on ε)

### Contact cobordism

Also: Cobordism of contact manifolds with convex boundary.  
A contact cobordism is a cooriented contact manifold (W,ξ) whose boundary is a compact convex hypersurface split into incoming and outgoing unions of components, cooriented inward and outward respectively by the transverse contact vector fields. W itself need not be compact; this is distinct from a symplectic or Liouville cobordism between contact manifolds.

Built on: Convex hypersurface in a contact manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §4.3.  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Contact cobordism (general, W possibly noncompact)

### Contact form

Also: Contact 1-form; F(M,ξ).  
A contact form on a (2n+1)-manifold is a 1-form α with α∧(dα)^n nowhere zero. For a co-oriented contact structure ξ, the contact forms defining it are those with ker α=ξ that are positive on positively transverse vectors; they form the set F(M,ξ)={e^fα₀: f smooth}.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ContactGeometry §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (same); [ContactGeometry §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (same); [ContactGeometry §Contact forms](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (same).  
Needed by 1 paper (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Contact forms defining a co-oriented contact structure (the set F(M,ξ) of positive contact forms defining a fixed co-oriented ξ)

### Contact Hofer length

Also: Length of a contact isotopy.  
For a contact form α and a contact isotopy φ_t, t∈[0,1], with contact Hamiltonian H_t=α((dφ_t/dt)∘φ_t^{−1}), its α-length is ∫_0^1 max_{x∈M}|H_t(x)|dt. This uses the absolute supremum norm, not the oscillation max H_t−min H_t of Hamiltonian Hofer length.

Built on: Contact isotopy.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §2.3.  
Needed by 1 paper (not checked):

- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Contact Hofer length (compactly supported isotopies on [0,1])

### Contact Hofer norm

Also: Shelukhin norm; Shelukhin–Hofer norm.  
For φ∈Cont_0(M,ξ) and a contact form α, ‖φ‖_α is the infimum of the α-lengths of compactly supported contact isotopies from id to φ; on the universal cover one takes the infimum over isotopies in the given fixed-endpoint homotopy class, giving a pseudo-norm. Shelukhin proved that ‖·‖_α is nondegenerate on Cont_0.

Built on: Contact Hofer length; Contactomorphism group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §2.3.  
Needed by 1 paper (not checked):

- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Contact Hofer norm (on Cont_0, on its universal cover and boundedness on subgroups such as G_α)
