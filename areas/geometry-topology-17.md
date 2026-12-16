# Geometry & topology: definitions 1601 to 1633 of 1633

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Weak exterior derivative

Also: Distributional exterior derivative; Maximal closed extension of d; d_max.  
A locally integrable (q−1)-form η on a Riemannian manifold has weak exterior derivative θ, a locally integrable q-form, if ∫⟨η,δφ⟩=∫⟨θ,φ⟩ for all compactly supported smooth q-forms φ (on oriented manifolds: ∫η∧dψ=(−1)^q∫θ∧ψ for compactly supported smooth (n−q)-forms ψ). On L² forms the maximal extension d_max has domain {η∈L²Ω^{q−1}: dη∈L²Ω^q} and is a closed densely defined operator.

Built on: L² differential form; Codifferential.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SobolevMapsBetweenManifolds §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevMapsBetweenManifolds) (wider); [SobolevDifferentialForms §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevDifferentialForms) (narrower).  
Needed by 1 paper (not checked):

- [Chris Kottke, Frédéric Rochon, *\(L^{2}\)-Cohomology of quasi-fibered boundary metrics*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01253-5): as Weak exterior derivative (L² and locally integrable forms)

### Weak isomorphism

Also: Weak isomorphism of Hilbert modules.  
A morphism of Hilbert N(G)-modules, that is a bounded G-equivariant operator, is a weak isomorphism if it is injective and has dense image.

Built on: Group von Neumann algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VonNeumannAlgebras, after §V8.GroupApplications.  
Needed by 1 paper (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Weak isomorphism (operators ℓ²(G)^n→ℓ²(G)^n)

### Weak null singularity

A spacetime has a weak null singularity along a null hypersurface N if its metric extends continuously (as a C⁰ Lorentzian metric) up to N while being singular there in a weak sense: in Luk's formulation the Christoffel symbols in a regular double-null gauge fail to be locally square integrable up to N; in inextendibility formulations no extension of higher regularity (e.g. C^{0,1}_loc or C^{1,1}_loc) exists across N in which timelike geodesics reaching N have limit points.

Built on: Lorentzian extension; Null hypersurface; Spacetime; Geodesic of a connection.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap EinsteinEvolutionAndBlackHolesDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Jan Sbierski, *Lipschitz inextendibility of weak null singularities from curvature blow-up*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01387-0): as Weak null singularity (informal: C⁰-extendible across a null boundary but C^{1,1}_loc-inextendible there)

### Weak solution of a conservation law

Also: Weak solution; Distributional solution.  
For U_t+Σ_j∂_(x_j)F_j(U)=0, a weak solution has locally integrable conserved variables and fluxes and satisfies ∫[U·∂tφ+Σ_jF_j(U)·∂_(x_j)φ]=0 for every compactly supported smooth test field. Initial data are included by the boundary term ∫U₀·φ(0,x)dx, or an equivalent specified initial trace.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [HyperbolicSystemsOfConservationLaws §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicSystemsOfConservationLaws) (narrower); [FiniteVolumeSchemesAndHyperbolicSystems §8.1 Weak solutions and jumps](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteVolumeSchemesAndHyperbolicSystems) (narrower).  
Status of the work: defined in HyperbolicSystemsOfConservationLaws (Conventions).  
Needed by 1 paper (not checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Weak solution (isentropic Euler U=(ρ,ρv), periodic transverse coordinate)

### Weak stable foliation of a pseudo-Anosov flow

Also: Weak unstable foliation; Stable and unstable foliations of a pseudo-Anosov flow; Λ^s, Λ^u.  
The weak stable (resp. unstable) foliation Λ^s (Λ^u) of a pseudo-Anosov or Anosov flow on M is the singular 2-dimensional foliation whose leaf through x consists of the points whose forward (resp. backward) orbits are asymptotic to that of x up to a time shift. Leaves are unions of orbits, the two foliations are transverse and meet along orbits, and they are singular (p-prong, p≥3) exactly along the singular periodic orbits. Their lifts to the universal cover descend to the foliations F^± of the orbit space.

Built on: Pseudo-Anosov flow; Singular foliation with prong singularities.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: pseudo-Anosov flows, bifoliated planes and lozenges.  
Needed by 1 paper (not checked):

- [Thomas Barthelmé, Steven Frankel, Kathryn Mann, *Orbit equivalences of pseudo-Anosov flows*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01332-1): as Stable and unstable foliations of a pseudo-Anosov flow (general)

### Weak Whitehead group

Also: Weak K₁-group; K₁^w(ZG); Wh^w(G).  
K₁^w(ZG) is the abelian group generated by square matrices A over ZG for which right multiplication r_A on ℓ²(G)^n is a weak isomorphism. The relations are [AB]=[A][B] and [(A,*;0,B)]=[A][B] for block upper triangular matrices; equivalently it is generated by L²-acyclic finite based free ZG-chain complexes with additivity in short exact sequences. The weak Whitehead group Wh^w(G) is its quotient by the classes of the 1×1 matrices (±g), g∈G.

Built on: Weak isomorphism; L²-acyclic.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicKTheory, after §2.3.  
Needed by 1 paper (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Weak K1-group of a group ring (general)

### Weierstrass–Enneper representation

Also: Enneper–Weierstrass representation; Weierstrass representation of minimal surfaces; Minimal surface lift of a harmonic map.  
A conformal minimal immersion X of a simply connected planar domain into R³ has the form X=X₀+Re∫φdz with φ=(φ₁,φ₂,φ₃) holomorphic, φ₁²+φ₂²+φ₃²=0 and Σ|φ_j|²>0, commonly written through Weierstrass data, e.g. φ=(p(1+q²),−ip(1−q²),−2ipq). Conversely, a sense-preserving harmonic map f=h+ḡ whose dilatation is a square q² lifts to the minimal surface (Re f, Im f, 2 Im∫h′q dz), a minimal graph over f(D) when f is univalent.

Built on: Minimal surface; Second complex dilatation; Minimal surface equation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MinimalSurfaces, after §2.1.  
Needed by 1 paper (not checked):

- [David Kalaj, Petar Melentijević, *Gaussian Curvature Conjecture For Minimal Graphs*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0034): as Enneper–Weierstrass representation (lifts of univalent harmonic maps of the disc to minimal graphs (Scherk-type surfaces))

### Weighted mean curvature

For an oriented hypersurface and density e^(-W), its weighted scalar mean curvature is H_μ=H-⟨∇W,ν⟩ with H=tr(X↦∇_Xν). It is the coefficient of outward normal speed in the weighted-area first variation; in Gaussian space H_γ=H-⟨x,ν⟩.

Built on: Mean curvature; Unit normal field.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GaussianIsoperimetryAndClusters, after §3.2.  
Needed by 1 paper (not checked):

- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Weighted mean curvature (interfaces of Gaussian clusters)

### Weighted strict stability inequality

Also: Weighted strict stability; Coercive stability inequality.  
For a smooth hypersurface regular locus M in Euclidean space and a positive weight r̃ on M, weighted strict stability means that some κ>0 satisfies ∫_M|A|²ζ²+κ∫_M(|∇_Mζ|²+r̃⁻²ζ²)≤∫_M|∇_Mζ|² for every compactly supported ambient smooth ζ. All terms use Euclidean geometry and are interpreted as nonnegative integrals with finite right-hand side, so tests may meet the singular closure.

Built on: Regular locus of a hypersurface closure; Second fundamental form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MinimalSurfaces §7.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (wider).  
Needed by 1 paper (not checked):

- [Leon Simon, *Stable minimal hypersurfaces in ℝ^{N+1+ℓ} with singular set an arbitrary closed K⊂{0}×ℝ^ℓ*, Annals of Mathematics 197 (2023), no. 3](https://doi.org/10.4007/annals.2023.197.3.4): as Strict weighted stability (r̃=|x|+|ξ| near a cylindrical singular axis)

### Weighted tangential divergence

Also: Weighted surface divergence.  
For an ambient vector field X along a submanifold S and density e^(-W), the weighted tangential divergence is div_(S,μ)X=div_SX-⟨∇W,X⟩. This convention is defined for non-tangential X as well; for tangential X it is the intrinsic divergence relative to the induced weighted area density.

Built on: Tangential divergence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GaussianIsoperimetryAndClusters, after §3.2.  
Needed by 1 paper (not checked):

- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Weighted surface divergence (weighted cluster-interface variations and tangential components)

### Weil–Petersson form of a family of Calabi–Yau manifolds

Also: Weil–Petersson metric; Generalized Weil–Petersson metric.  
For a holomorphic submersion f:X°→B° whose fibres X_z are compact Calabi–Yau manifolds of dimension n, the Weil–Petersson form ω_WP is the semipositive (1,1)-form on B° measuring the variation of complex structure of the fibres: locally, for a nowhere-vanishing holomorphic section Ω of the relative pluricanonical bundle K_{X/B}^q, ω_WP=−i∂∂̄log∫_{X_z}(i^{n²q}Ω∧Ω̄)^{1/q}, which does not depend on the choice of Ω. For q=1 it is the curvature of the L² metric on f_*K_{X/B} and agrees with the classical Weil–Petersson metric via the Kodaira–Spencer map.

Built on: Calabi–Yau manifold; Canonical bundle; Tensor power of a line bundle; Integration along the fibre.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexComparisonPartII, after §C5.2.  
Needed by 1 paper (not checked):

- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Weil–Petersson form (smooth part of an Iitaka fibration with pluricanonical generator of power q)

### Weil–Petersson metric

Also: Weil–Petersson metric on the universal Teichmüller space.  
On T_0(1), the Weil–Petersson metric is the right-invariant Hermitian metric whose value at the origin on L² harmonic Beltrami differentials is ⟨μ,ν⟩=∫_(D*)μν̄ρ d²z, transported by right translation. Its real part is a Riemannian metric; on finite-dimensional Teichmüller spaces the analogous Petersson pairing gives the classical Weil–Petersson metric.

Built on: Weil–Petersson universal Teichmüller space; Harmonic Beltrami differential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: the universal Teichmüller space, the Weil–Petersson class and the universal Liouville action.  
Needed by 1 paper (not checked):

- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Weil–Petersson metric (universal Teichmüller space; real part used for gradients and path length)

### Weil–Petersson universal Teichmüller space

Also: T_0(1); Weil–Petersson Teichmüller space; Weil–Petersson class.  
T_0(1) is the connected component of the origin of T(1) for the Hilbert manifold structure whose tangent spaces are right translates of the L² harmonic Beltrami differentials. Equivalently it consists of the classes [μ] with a representative satisfying ∫_(D*)|μ|²ρ d²z<∞, or whose normalized conformal map f on D has S(f)∈A²(D); its points are the welding classes of Weil–Petersson quasicircles.

Built on: Universal Teichmüller space; Harmonic Beltrami differential; Bers space; Schwarzian derivative.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: the universal Teichmüller space, the Weil–Petersson class and the universal Liouville action.  
Needed by 1 paper (not checked):

- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Weil–Petersson universal Teichmüller space (with the equivalent models used for its topology)

### Weil–Petersson volume form

Also: Weil–Petersson measure; Weil–Petersson volume; vol_WP.  
The Weil–Petersson Kähler form ω_WP on Teichmüller space T_g is mapping-class invariant, and its top power ω_WP^(3g−3)/(3g−3)! is a volume form whose measure descends to M_g, the Weil–Petersson measure. By Wolpert’s formula ω_WP=Σ_idℓ_i∧dτ_i in Fenchel–Nielsen coordinates, so the measure is Lebesgue measure dℓ dτ.

Built on: Weil–Petersson metric; Teichmüller space; Moduli space of Riemann surfaces; Fenchel–Nielsen coordinates.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §7.3.  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Weil–Petersson measure (moduli space M_g of closed surfaces)

### Weinstein handle

Also: Symplectic handle; Critical Weinstein handle; Weinstein handle attachment.  
A Weinstein k-handle in dimension 2n (k≤n) is a model neighbourhood of 0 in (R^{2n},Σdp_i∧dq_i) with a Liouville field gradient-like for a Morse function with one critical point of index k (for k=n e.g. λ=Σ(2p_idq_i+q_idp_i), Z=−q∂_q+2p∂_p, f=|p|²−|q|²), whose isotropic core is the stable disk and whose negative boundary is a contact neighbourhood of the attaching isotropic (k−1)-sphere. Attaching it to a Weinstein cobordism along an isotropic (for k=n Legendrian) sphere with trivialised conformal symplectic normal bundle gives a Weinstein cobordism, unique up to Weinstein homotopy.

Built on: Handle attachment; Weinstein manifold; Legendrian submanifold; Isotropic submanifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Liouville sectors, stops and partially wrapped Fukaya categories.  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Weinstein handle (critical index n, local model with core p=0 and cocore q=0, attached along a Legendrian sphere)

### Weinstein neighbourhood

Also: Weinstein neighborhood; Lagrangian neighbourhood; Cotangent neighbourhood.  
For a compact Lagrangian submanifold L of a symplectic manifold (M,ω), a Weinstein neighbourhood is a symplectomorphism from a neighbourhood of the zero section in (T*L,dλ_can) onto a neighbourhood of L in M, restricting to the identity on the zero section; existence is Weinstein's theorem. Taking the source to be a fibrewise convex neighbourhood, e.g. a unit codisk bundle, identifies its contact-type boundary with the cosphere bundle of L.

Built on: Tubular neighbourhood; Symplectomorphism.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CotangentLagrangian §4.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/CotangentLagrangian) (narrower).  
Status of the work: planned for CotangentLagrangian, after §4.7.  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Weinstein neighborhood (embedded exact Lagrangian filling with a fixed fibrewise convex cotangent neighbourhood Op(L))

### Weinstein open book

Also: Open book with Weinstein pages.  
A Weinstein open book is a supporting open book decomposition of a contact manifold whose pages, with the Liouville structures induced by an ideal Giroux form, are finite-type Weinstein manifolds.

Built on: Supporting open book decomposition; Ideal Giroux form; Weinstein manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Liouville sectors, stops and partially wrapped Fukaya categories.  
Needed by 1 paper (not checked):

- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Weinstein open book (general)

### Weyl sector

Also: Sector; Weyl chamber of a building; Subsector.  
In a Euclidean building, a Weyl sector with tip x is the image under a chart of a translate x+Δ of a closed model Weyl chamber Δ of the Euclidean Coxeter complex (the closure of a component of E minus the linear reflection hyperplanes of W). A subsector is a sector of the same direction contained in it, the image of some x′+Δ⊆x+Δ.

Built on: Euclidean Coxeter complex; Apartment of a Euclidean building.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ReductiveGroupsPartII §Apartments and the building axioms.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Stephan Stadler, *CAT(0) spaces of higher rank II*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01230-4): as Weyl sector (sectors in apartments of metric Euclidean buildings)

### Whitehead double

Also: t-twisted Whitehead double; Wh^±(K,t); D_±(K,t).  
The t-twisted positive (negative) Whitehead double of a knot K is the satellite of K with framing t whose pattern is the Whitehead curve in the solid torus, a curve of winding number zero that goes once around and back with a single positive (negative) clasp.

Built on: Satellite knot.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [GeometricTopology §4.11.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same).  
Needed by 1 paper (not checked):

- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Whitehead double (companion the right-handed trefoil T_{2,3}, t=2, both clasp signs)

### Whitehead group

Also: Wh(G).  
The Whitehead group of a group G is Wh(G)=K₁(ZG)/{[±g]:g∈G}, the quotient of the first algebraic K-group of the integral group ring by the classes of the trivial units.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourManifolds §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds); [FourManifolds §What GeometricTopology must provide](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for AlgebraicKTheory, after §2.3.  
Needed by 1 paper (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Whitehead group (the hypothesis Wh=1 for a group and its stabilizers)

### Whitehead move

Also: Whitehead equivalence.  
A Whitehead move on a singular foliation of a surface collapses a compact leaf segment joining two singularities to a single singularity, merging their prongs, or performs the inverse splitting; transverse measures are preserved. Whitehead moves and isotopies generate the equivalence relation defining MF(S).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: pseudo-Anosov flows, bifoliated planes and lozenges.  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Whitehead move (measured foliations)

### Whitney decomposition

A Whitney decomposition of a proper open subset of R^n is a covering by closed dyadic cubes with disjoint interiors whose diameters are uniformly comparable to their distance from the complement. Adjacent cubes have comparable sizes in the usual construction, and their dilations may be chosen with bounded overlap.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [FunctionSpacesOnDomainsAndBoundaries §6.1 Whitney decomposition and the regularized distance](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionSpacesOnDomainsAndBoundaries); [RealVariableHarmonicAnalysis §3.1 Maximal characterizations (bold item 'Whitney decomposition.')](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealVariableHarmonicAnalysis).  
Status of the work: defined in FunctionSpacesOnDomainsAndBoundaries §6.1.  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Whitney decomposition (R^n minus a Jordan curve)

### Willmore energy

Also: Willmore functional; W(Σ).  
For a closed immersed surface Σ in a Riemannian 3-manifold, the Willmore energy is the integral of the squared mean curvature over Σ against the induced area measure. Normalizations differ: with unaveraged H=κ₁+κ₂ one has W=∫H²dμ (round spheres in R³ give 16π) or W=¼∫H²dμ (round spheres give 4π).

Built on: Mean curvature; Induced metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RiemannianGeometry, after §R5a.2.  
Needed by 1 paper (not checked):

- [Michael Eichmair, Thomas Koerber, Jan Metzger, Felix Schulze, *Huisken–Yau-type uniqueness for area-constrained Willmore spheres*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0045): as Willmore energy (W=∫H²dμ without the factor 1/4, surfaces in Riemannian 3-manifolds)

### Wirtinger derivatives

Also: ∂/∂z and ∂/∂z̄; Complex partial derivatives.  
For a real-differentiable function f on an open subset of C, z=x+iy, f_z=(f_x−if_y)/2 and f_z̄=(f_x+if_y)/2, so that df=f_zdz+f_z̄dz̄. Then f is holomorphic iff f_z̄=0, and conj(f_z̄)=(f̄)_z; weak versions apply to Sobolev functions.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TeichmullerGeometry §7.4 Wirtinger derivatives, quasiconformal maps and the Beltrami equation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [David Kalaj, Petar Melentijević, *Gaussian Curvature Conjecture For Minimal Graphs*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0034): as Wirtinger derivatives (real-differentiable functions on planar domains)

### Z/2 harmonic 1-form

Also: Z₂ harmonic 1-form; Two-valued harmonic 1-form; Non-trivial Z/2 harmonic 1-form; Singular Z/2 harmonic 1-form.  
On a Riemannian n-manifold M, a Z/2 harmonic 1-form is a pair (Z,v) with Z⊂M a proper closed subset and v a two-valued section of T*M over M∖Z that is locally ±(a nowhere-vanishing closed and co-closed 1-form), with |v|,|∇v| locally square-integrable and decaying at Z (e.g. ∫_{B_r(x)}|v|²≤Cr^{n+ε} for x∈Z). It is non-trivial if its Z/2 local system on M∖Z has nontrivial holonomy, and singular if near some point it does not lift to a single-valued form.

Built on: Two-valued section of a vector bundle; Harmonic differential form; Injectivity radius.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HarmonicMapsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as Z/2 harmonic 1-form (closed Riemannian 3-manifolds, decay ∫_{B_r}|v|²≤Cr^{n+ε}); Non-trivial Z/2 harmonic 1-form (non-trivial: nontrivial Z/2 holonomy); Singular Z/2 harmonic 1-form (singular: not locally liftable at some point)

### Zero-Maslov Lagrangian

Also: Maslov-zero Lagrangian; Graded Lagrangian.  
An oriented Lagrangian immersion in C^n (or a Calabi–Yau manifold) is zero-Maslov if its Lagrangian phase e^{iθ}:L→S¹ has a global continuous, hence smooth, real lift θ:L→R; equivalently its Maslov class vanishes in H¹(L;Z).

Built on: Lagrangian angle; Maslov index.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CalibratedGeometry §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry) (same).  
Needed by 1 paper (not checked):

- [Jason D. Lotay, Felix Schulze, Gábor Székelyhidi, *Ancient solutions and translators of Lagrangian mean curvature flow*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-023-00143-5): as Zero-Maslov Lagrangian (immersed Lagrangians and immersed flows, lift on sheets)

### Zoll contact form

Also: Zoll; Besse contact form with constant period.  
A contact form is Zoll if all its Reeb orbits are closed with the same minimal period T, so that the Reeb flow induces a free action of R/TZ (T equals the systole). A function is then S¹-invariant if it is constant along Reeb orbits.

Built on: Contact form; Reeb vector field; Systole of a contact form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SymplecticFieldTheory, after §0.1.  
Needed by 1 paper (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Zoll contact form (contact forms on closed manifolds)

### Étale cohomology local system of a smooth proper family

Also: Étale cohomology local system.  
For a smooth proper morphism π:Y→S and a prime ℓ invertible on S, the higher direct image R^iπ_*Q̄_ℓ is the lisse ℓ-adic sheaf whose geometric stalk is H^i_ét(Y_s̄,Q̄_ℓ). Its coefficients are obtained by compatible finite ℓ-power systems, inverse limit and inversion of ℓ followed by coefficient extension, with transport given by étale monodromy.

Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [SchemeAndStackFoundations §2.1 Pullback and higher direct images on sites](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [GaloisSectionsPadicPeriodMaps §1.3 The relative symplectic pair `R^{≤1}π_*ℚₚ`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaloisSectionsPadicPeriodMaps) (narrower).  
Status of the work: defined in SchemeAndStackFoundations §2.1.  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Étale cohomology local system (characteristic-zero curve-related families, ℓ denoted p)

### Čech homology

Also: Čech homology group; Ȟ_k(X;G).  
For a compact Hausdorff space X and an abelian group G, Ȟ_k(X;G) is the inverse limit, over finite open covers U directed by refinement, of the simplicial homology groups H_k(N(U);G) of their nerves, with bonding maps induced by refinement projections (well defined since any two projections are contiguous). It is functorial for continuous maps, and the relative groups of compact pairs use relative nerves; long exact sequences may fail for general G.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicTopology, after §6.1.  
Needed by 1 paper (not checked):

- [Ulrich Menne, Christian Scharrer, *A priori bounds for geodesic diameter. Part III. A Sobolev–Poincaré inequality and applications to a variety of geometric variational problems*, Duke Mathematical Journal 175 (2026), no. 9](https://doi.org/10.1215/00127094-2025-0051): as Čech homology (compact subsets of R^n, coefficients in an abelian group G)

### δ-stable minimal hypersurface

Also: Delta-stable minimal hypersurface; Almost stable minimal hypersurface.  
For 0≤δ<1, a two-sided minimal immersion M→R^(n+1) is δ-stable if (1-δ)∫_M|A|²f²dμ≤∫_M|∇f|²dμ for every f∈C_c^∞ of the interior of M. For δ=0 this is stability; in a Riemannian ambient manifold |A|² is replaced by |A|²+Ric(ν,ν).

Built on: Two-sided hypersurface; Minimal hypersurface; Second fundamental form; Stable minimal hypersurface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MinimalSurfaces, after Layer 7.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Chao Li, *Stable minimal hypersurfaces in $\mathbf{R}^4$*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a1): as Delta-stable minimal hypersurface (Euclidean ambient R⁴, δ∈[0,1/3])

### ε-homotopy

Also: Small homotopy; Arbitrarily small homotopy; Controlled homotopy.  
For a metric d on Y and ε>0, a homotopy H:X×[0,1]→Y starting at f is an ε-homotopy if d(H(x,t),f(x))<ε for all x and t; for an open cover 𝒰 of Y, a 𝒰-homotopy has every track t↦H(x,t) in some member of 𝒰. Two maps are homotopic by arbitrarily small homotopies if an ε-homotopy between them exists for every ε>0.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourManifolds §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds); [FourManifolds §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for AlgebraicTopology, after §1.6.  
Needed by 1 paper (not checked):

- [Michelle Daher, Mark Powell, *Smoothing 3-manifolds in 5-manifolds*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01413-9): as Small homotopy (homotopies of embeddings into compact 4-manifolds)

### Θ-loxodromic element

Also: Θ-proximal element; F_Θ-proximal element; P_Θ-proximal element.  
An element g of a real semisimple Lie group is Θ-loxodromic (Θ-proximal) if it has an attracting fixed point x_g⁺∈F_Θ, at which the derivative of its action has all eigenvalues of modulus <1, and g⁻¹ has an attracting fixed point x_g⁻ in F_Θ^opp transverse to x_g⁺. Equivalently α(λ(g))>0 for every α∈Θ, where λ is the Jordan projection to the closed positive Weyl chamber.

Built on: Flag variety; Opposite parabolic subgroups.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RealSemisimpleLieGroups, after §4.4.  
Needed by 1 paper (not checked):

- [Olivier Guichard, François Labourie, Anna Wienhard, *Positivity and representations of surface groups*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10022): as Θ-loxodromic element (P_Θ conjugate to its opposite: attracting and repelling transverse flags in F_Θ)

### π₂-systole

Also: Spherical systole; sys_{π₂}(M,g); Area of the smallest essential sphere.  
For a Riemannian 3-manifold (M,g) with π₂(M)≠0, sys_{π₂}(M,g) is the infimum of the areas ∫_{S²}J_f of smooth maps, or of immersions, f:S²→M that are not null-homotopic, area being measured by the pullback f*g. By Meeks–Yau the infimum is attained by an embedded sphere or a double cover of an embedded RP², but the definition does not use this.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [Poincare3D §9.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Poincare3D) (narrower); [SingularRicciFlows §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SingularRicciFlows) (narrower).  
Status of the work: planned for Poincare3D, after §9.5.  
Needed by 1 paper (not checked):

- [Kai Xu, *A topological gap theorem for the π2-systole of positive scalar curvature 3-manifolds*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0061): as π2-systole (infimum over immersions f:S²→M that are not null-homotopic)
