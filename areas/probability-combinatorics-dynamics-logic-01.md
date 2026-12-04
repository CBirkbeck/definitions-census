# Probability, combinatorics, dynamics & logic: definitions 1 to 100 of 126

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Ample numerical divisor class

Also: Ample class; Ample divisor class.  
A real numerical Cartier divisor class on a projective variety is ample if it lies in the cone of positive real linear combinations of classes of ample line bundles. Here a line bundle is ample when some positive tensor power is very ample.

Built on: Numerical cycle space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (wider); [AbelianSchemesAndArithmeticModuli §A6.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower).  
Needed by 2 papers (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Ample class (real polarization of a normal projective variety)
- [Brian Lawrence, Will Sawin, *The Shafarevich conjecture for hypersurfaces in abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.1): as Ample divisor class (geometric Néron–Severi group of an abelian variety)

### Equilibrium measure

Also: Equilibrium state.  
For a dynamical system and a potential φ, an equilibrium measure is an invariant probability μ attaining the variational pressure: h_μ(T)+∫φ dμ=P(φ). For a real flow use h_μ(g¹) and require invariance under the entire flow, and for extended-valued potentials interpret the integral in the extended-real sense whenever the entropy-plus-integral expression is defined.

Built on: Dynamical potential; Kolmogorov–Sinai entropy; Variational pressure.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need. Places: [ClassicalErgodicTheory §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower); [ClassicalErgodicTheory §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Needed by 2 papers (checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Equilibrium measure (surface diffeomorphism; Hölder or extended-valued geometric potential)
- [Masato Tsujii, Zhiyuan Zhang, *Smooth mixing Anosov flows in dimension three are exponentially mixing*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.2): as Equilibrium measure (transitive smooth Anosov flow; real Hölder potential)

### Gibbs measure

Also: Infinite-volume dimer Gibbs measure; Infinite-volume Gibbs state; thermodynamic limit; Gibbs equilibrium state; DLR state.  
For a lattice or locally finite spin system with a specification γ_Λ of finite-region conditional probability kernels, a Gibbs measure is a probability μ whose conditional law in every finite Λ given the exterior is γ_Λ, μ-almost surely. The kernels may be Boltzmann laws with a Hamiltonian and a priori measure, or uniform laws on compatible tiling fillings; boundary conditions and a choice of phase are additional data when selecting a particular infinite-volume state.

Tau Ceti roadmaps: two readers disagree on whether a roadmap covers it. Places: [DimerModelsAndLozengeTilings §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower); [DimerModelsAndLozengeTilings §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower); [DimerModelsAndLozengeTilings §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower); [GibbsMeasuresAndTheIsingModel §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GibbsMeasuresAndTheIsingModel) (narrower); [GibbsMeasuresAndTheIsingModel §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GibbsMeasuresAndTheIsingModel) (narrower).  
Needed by 2 papers (checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Infinite-volume Gibbs state (zero-field Ising or scalar-spin DLR state selected by free-boundary thermodynamic limits)
- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Gibbs measure (unweighted full-plane dimer specification: uniform compatible fillings)

### Kolmogorov–Sinai entropy

Also: Measure-theoretic entropy; Metric entropy.  
For a probability-preserving transformation T, its metric entropy is h_μ(T)=sup_P lim_(n→∞)n⁻¹H_μ(∨_(j=0)^(n−1)T^(−j)P), with the supremum over finite measurable partitions. Partition entropy uses natural logarithms and 0 log 0=0, and for a probability-preserving real flow entropy per unit time means h_μ(g¹).

Built on: Shannon entropy.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [GeometryOfNumbersAndQuadraticArithmetic §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (same).  
Needed by 2 papers (checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Measure-theoretic entropy (surface diffeomorphism and its invariant measures)
- [Masato Tsujii, Zhiyuan Zhang, *Smooth mixing Anosov flows in dimension three are exponentially mixing*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.2): as Metric entropy (time-one entropy of a flow-invariant probability)

### Numerical equivalence

Also: Numerical equivalence of line bundles.  
A k-cycle on a projective variety is numerically trivial if every degree-k polynomial in Chern-class operators of vector bundles has degree zero when applied to it, and two cycles are numerically equivalent if their difference is trivial. On a smooth projective d-fold this agrees with vanishing of all complementary intersection numbers; dually, expressions in Chern classes are identified when they act with the same degree on every k-cycle.

Built on: Algebraic Chern class; Intersection product.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MotivesAndAlgebraicCycles §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower); [AlgebraicModuliForArithmeticGeometryPartII §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [SchemeAndStackFoundations §5.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 2 papers (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Numerical equivalence (smooth cycle pairing and dual Chern-class quotient on normal varieties)
- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Numerical equivalence (K3 surfaces, where the convention agrees with the relevant Néron–Severi quotient)

### Topological mixing

A map or flow T on a topological space is topologically mixing if for every pair of nonempty open sets U,V there is a threshold t₀ such that Tᵗ(U)∩V≠∅ for every allowed t≥t₀. Allowed forward times are the nonnegative integers for iterates of a map and the nonnegative reals for a flow, with the relative topology used on an invariant subspace.

Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [ClassicalErgodicTheory §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower); [HyperbolicDynamicsAndThermodynamicFormalism §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower).  
Needed by 2 papers (checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Topological mixing (surface diffeomorphism and an iterate on a cyclic component)
- [Masato Tsujii, Zhiyuan Zhang, *Smooth mixing Anosov flows in dimension three are exponentially mixing*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.2): as Topological mixing (smooth real Anosov flow)

### Variational pressure

Also: Topological pressure.  
For a system T and potential φ, variational pressure is P_T(φ)=sup_μ(h_μ(T)+∫φ dμ) over invariant Borel probability measures, with sup ∅=−∞ and only well-defined extended-real sums permitted. For a flow g use h_μ(g¹) and measures invariant under every gᵗ; for a bounded-above Borel potential on a finite-topological-entropy system the sum is unambiguous even if ∫φ dμ=−∞, and the supremum can equivalently be taken over ergodic measures in the usual ergodic-decomposition setting.

Built on: Dynamical potential; Kolmogorov–Sinai entropy.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need. Places: [ClassicalErgodicTheory §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower); [ClassicalErgodicTheory §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Needed by 2 papers (checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Topological pressure (bounded-above surface potentials, including discontinuous geometric potentials; supremum over ergodic measures)
- [Masato Tsujii, Zhiyuan Zhang, *Smooth mixing Anosov flows in dimension three are exponentially mixing*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.2): as Topological pressure (real Hölder flow potential; supremum over flow-invariant probabilities)

### Algebraic Chern class

Also: Chern class.  
For an algebraic vector bundle E of rank r, its ith Chern class is the natural operation cᵢ(E):CH_m(X)→CH_(m−i)(X), with c₀=identity and cᵢ=0 for i>r, characterized by the projective-bundle relation and normalized by c₁(L)∩[X] being the divisor class of a line bundle L. The total class obeys the Whitney product formula for short exact sequences, and on a smooth variety the operators are represented by classes in its Chow ring.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Chern class (operators on normal projective varieties and Chow classes on smooth models)

### Algebraic family of subvarieties

An algebraic family of subvarieties of an ambient variety Y consists of a parameter variety T and a locally closed subvariety X ⊆ T × Y, with the projection X → T and its fibers viewed as subvarieties of Y. In this incidence-family convention the fibers are considered with their reduced structures when speaking of subvarieties; fixed dimension, geometric irreducibility, flatness, and properness are additional hypotheses. A scheme-theoretic flat family instead retains fiber scheme structures and explicitly requires flatness.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [HeightsRationalPointsAndObstructionsPartII §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructionsPartII); [HeightsRationalPointsAndObstructions §5.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Algebraic family of subvarieties (An r-dimensional family in M_d over an irreducible quasiprojective base, with geometrically irreducible generic fiber)

### Anosov flow

A C¹ flow on a compact smooth manifold is Anosov if its generator X is nowhere zero and its tangent bundle admits a continuous invariant splitting Eˢ ⊕ ℝX ⊕ Eᵘ. With respect to a Riemannian norm there are C,κ>0 such that ||Dgᵗv||≤Ce^(−κt)||v|| for v∈Eˢ and ||Dg^(−t)w||≤Ce^(−κt)||w|| for w∈Eᵘ, uniformly for t≥0.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HyperbolicDynamicsAndThermodynamicFormalism §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (same).  
Needed by 1 paper (not checked):

- [Masato Tsujii, Zhiyuan Zhang, *Smooth mixing Anosov flows in dimension three are exponentially mixing*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.2): as Anosov flow (smooth flow on a compact three-manifold with one-dimensional stable and unstable bundles)

### Basepoint-free numerical cycle class

Also: Basepoint-free class; BPF class; Strongly basepoint-free class (generator).  
On a smooth projective d-fold X, the basepoint-free cone BPFᵏ(X) is the closed convex cone generated by classes s_*[U_w], where q:U→W is a proper equidimensional family of relative dimension d−k over an integral base, U is equidimensional with every component dominating W, s:U→X is flat, and w is general. A basepoint-free numerical class is an element of this cone. In the characteristic-zero smooth projective setting one may equivalently use generators p_*(A₁⋯A_(k+e)), with p:Y→X flat and projective of relative dimension e, Y smooth projective, and the Aᵢ ample divisor classes.

Built on: Ample numerical divisor class; Intersection product; Numerical cycle space; Pullback and pushforward of numerical class.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Basepoint-free class (closed cone generated by flat pushforwards of ample complete intersections)

### Bernoulli shift

Also: Bernoulli scheme.  
Given a probability space (A,p) and an index group ℤ, the two-sided Bernoulli shift is σ:A^ℤ→A^ℤ, σ(x)ᵢ=x_(i+1), with product measure p^ℤ. A probability-preserving system is Bernoulli if it is isomorphic modulo null sets to such a shift.

Built on: Isomorphism of measure-preserving systems.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalErgodicTheory §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Bernoulli shift (finite or countable probability alphabet; finite entropy)

### Bi-interpretability

Also: Bi-interpretation.  
Two structures A and B are bi-interpretable if there are interpretations of each in the other for which the two composite interpretations are definably isomorphic to the original structures. The isomorphism for the composite in A must be definable in A, and the one for the composite in B must be definable in B, using the permitted parameter tuples and their interpreted representatives. We allow finite parameters; a parameter-free bi-interpretation requires all these data to be parameter-free.

Built on: Interpretation.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [LogicAndDefinabilityInNumberTheoryPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheoryPartII); [LogicAndDefinabilityInNumberTheoryPartII §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheoryPartII); [LogicAndDefinabilityInNumberTheoryPartII §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheoryPartII).  
Needed by 1 paper (not checked):

- [Philip Dittmann, Florian Pop, *Characterizing finitely generated fields by a single field axiom*, Annals of Mathematics 198 (2023), no. 3](https://annals.math.princeton.edu/2023/198-3/p04): as Bi-interpretability (Bi-interpretability with parameters of finitely generated fields with arithmetic)

### Big numerical divisor class

Also: Big class.  
A real numerical Cartier divisor class on a projective variety is big if it lies in the interior of the pseudo-effective divisor cone. The interior is taken in the finite-dimensional real numerical divisor space.

Built on: Numerical cycle space; Pseudo-effective numerical cycle class.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [DynamicalDegreesOfRationalMaps §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (narrower); [AlgebraicModuliForArithmeticGeometry §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Big class (big and nef divisor polarization)

### Billiard collision space

Also: Billiard phase cylinder; Billiard phase space; Space of oriented chords.  
The collision space of a piecewise smooth table consists of pairs (q,v) with q a regular boundary point and v an inward-pointing unit vector transverse to the boundary. For a smooth strictly convex planar table of perimeter L it is (ℝ/Lℤ)×(0,π), where the angle is measured counterclockwise from the positively oriented tangent, equivalently the space of oriented lines crossing the interior.

Built on: Billiard table.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [MathematicalBilliards §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [CotangentLagrangian §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/CotangentLagrangian) (narrower).  
Needed by 1 paper (not checked):

- [Misha Bialy, Andrey E. Mironov, *The Birkhoff-Poritsky conjecture for centrally-symmetric billiard tables*, Annals of Mathematics 196 (2022), no. 1](https://doi.org/10.4007/annals.2022.196.1.2): as Billiard phase cylinder (phase cylinder of a positively curved planar table)

### Billiard flow

For a piecewise smooth Euclidean table, the unit-speed billiard flow moves a point in a straight line between boundary collisions and replaces v by v−2⟨v,n⟩n at a regular collision with unit normal n. It is defined on the part of the continuous-time billiard phase space whose trajectories admit nonsingular continuation for all real times; for polygonal tables the usual measure-theoretic system restricts to the full-measure set avoiding corner collisions and grazing singularities.

Built on: Billiard flow phase space; Billiard table.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Needed by 1 paper (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Billiard flow (simple planar polygon, all directions, real time)

### Billiard flow phase space

Also: Billiard phase space; Unit tangent bundle of a billiard; T¹(P).  
The unit-speed phase space of a piecewise smooth Euclidean table Q is (Q×S^(d−1))/∼, where incoming and specularly reflected outgoing vectors over each regular boundary point are identified. To obtain an everywhere-time dynamical system one restricts to the invariant subset admitting complete nonsingular trajectories; singular boundary points have no prescribed reflection.

Built on: Billiard table.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [MathematicalBilliards §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Needed by 1 paper (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Billiard phase space (polygon P and circle of directions, with vertex-hitting trajectories removed)

### Billiard table

Also: Convex billiard table; Birkhoff billiard table.  
A Euclidean billiard table is a domain, usually taken together with its boundary, with nonempty interior and piecewise smooth boundary at whose regular points specular reflection is defined. A smooth convex planar billiard table has a simple closed smooth boundary enclosing a convex body; positive signed curvature in counterclockwise orientation is a stronger regularity and convexity hypothesis often imposed.

Built on: Signed curvature.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [MathematicalBilliards §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [CotangentLagrangian §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/CotangentLagrangian) (narrower).  
Needed by 1 paper (not checked):

- [Misha Bialy, Andrey E. Mironov, *The Birkhoff-Poritsky conjecture for centrally-symmetric billiard tables*, Annals of Mathematics 196 (2022), no. 1](https://doi.org/10.4007/annals.2022.196.1.2): as Billiard table (bounded C² planar table with positive curvature and central symmetry)

### Borel class of countable structures

For a countable finitary language L, a Borel class of countable structures is a Borel subset K of the space of L-structures with universe ℕ, equipped with its induced Borel structure. In the isomorphism-invariant convention, additionally require K to be closed under transport of structure by permutations of ℕ.

Built on: Logic topology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CountableStructureSpacesPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableStructureSpacesPartII) (narrower); [CountableStructureSpacesPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableStructureSpacesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Gianluca Paolini, Saharon Shelah, *Torsion-free abelian groups are Borel complete*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.4): as Borel class of countable structures (isomorphism-invariant classes on ω)

### Borel complete class of countable structures

Also: Borel completeness; S∞-completeness.  
An isomorphism-invariant Borel class K of countable structures is Borel complete if every such class K′ in any countable finitary language admits a Borel map f:K′→K with A≅B if and only if f(A)≅f(B). Thus its isomorphism relation is universal under Borel reductions among isomorphism relations of countable structures.

Built on: Borel class of countable structures.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CountableStructureSpacesPartII §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableStructureSpacesPartII) (same); [CountableStructureSpacesPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableStructureSpacesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Gianluca Paolini, Saharon Shelah, *Torsion-free abelian groups are Borel complete*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.4): as Borel completeness (countable torsion-free abelian groups and comparison classes)

### Borel conjugacy modulo zero entropy

Also: Borel conjugacy modulo zero-entropy measures.  
Two Borel automorphisms of standard Borel spaces are Borel conjugate modulo zero entropy if there are invariant Borel subsets of each, conull for every ergodic invariant probability measure of positive metric entropy, and a Borel isomorphism between those subsets intertwining the automorphisms. The discarded subsets are null for that entire family of measures, rather than for one chosen reference measure.

Built on: Kolmogorov–Sinai entropy.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Borel conjugacy modulo zero entropy (positive-entropy parts of a surface diffeomorphism and a Markov model)

### Borel reduction of subsets

For subsets A⊆X and B⊆Y of standard Borel spaces, a Borel reduction of A to B is a Borel map f:X→Y satisfying A=f⁻¹(B). Write A≤_B B when such a map exists; the map acts on points testing membership, not on equivalence classes.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CountableStructureSpacesPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableStructureSpacesPartII) (wider).  
Needed by 1 paper (not checked):

- [Gianluca Paolini, Saharon Shelah, *Torsion-free abelian groups are Borel complete*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.4): as Borel reduction of subsets (coanalytic sets and sets of countable structures)

### Bubble diagram

Also: truncated bubble diagram.  
For a translation-invariant real nonnegative two-point function G on a countable lattice, the bubble diagram is B=∑_x G(0,x)², interpreted in [0,∞]. Given finite windows Λ_L, its truncated version is B_L=∑_(x∈Λ_L)G(0,x)².

Built on: Spin correlation function.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Bubble diagram (zero-field spin two-point function on ℤ⁴, box Λ_L=[−L,L]⁴∩ℤ⁴)

### Chow variety

Also: Chow parameter space.  
For a projective variety X ⊆ P^N over a field and integers r, δ ≥ 0, the Chow variety Chow_{r,δ}(X) is the projective parameter space whose geometric points represent effective r-dimensional algebraic cycles of degree δ supported on X, using their Chow coordinates. A bounded-degree Chow space is the finite disjoint union over 0 ≤ δ ≤ D. For an open subset U of X one can further take the open locus of cycles whose support meets U, which is a different condition from requiring every component to meet U.

Built on: Degree of a projective variety; Chow form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Chow variety (Bounded-degree cycles in a projective closure, then the open locus whose support intersects the original quasiprojective variety)

### Complete coanalytic set

Also: Π¹₁-complete set.  
A subset A of a standard Borel space X is complete coanalytic (for Borel reductions) if A is coanalytic and every coanalytic subset B of any standard Borel space Y admits a Borel f:Y→X with B=f⁻¹(A). Requiring both coanalytic membership and this hardness property distinguishes completeness from coanalytic-hardness alone.

Built on: Borel reduction of subsets.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Gianluca Paolini, Saharon Shelah, *Torsion-free abelian groups are Borel complete*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.4): as Complete coanalytic set (endomorphism-rigidity sets of countable structures)

### Completely split place

Also: Place splitting completely.  
A place v of a global field K splits completely in a finite separable extension L/K if the K_v-algebra L ⊗_K K_v is isomorphic to a product of [L:K] copies of K_v. For a finite Galois extension this is equivalent to triviality of a decomposition group above v; for an infinite algebraic separable extension require complete splitting in every finite intermediate extension. This convention includes archimedean places and any designated infinite place of a function field.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [AutomorphicGaloisRepresentationsPartII §Completely split generic prime](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicGaloisRepresentationsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Yuan Liu, Melanie Matchett Wood, David Zureick-Brown, *A predicted distribution for Galois groups of maximal unramified extensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/237-1): as Completely split place (Places in finite and infinite Galois extensions, including splitting at the designated infinity)

### Countable-state Markov shift

Also: Countable state Markov shift; Topological Markov shift.  
For a countable directed graph G, the two-sided Markov shift is the space Σ(G) of sequences (xᵢ)_(i∈ℤ) with an edge xᵢ→x_(i+1) for every i, together with the left shift σ(x)ᵢ=x_(i+1). Give the vertex alphabet the discrete topology and Σ(G) the induced product topology, metrized for unequal sequences by exp(−min{|i|:xᵢ≠yᵢ}) and by zero on the diagonal.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ClassicalErgodicTheory §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Countable state Markov shift (countable or finite graph with no vertex lacking an incoming or outgoing edge)

### Critical height

For a rational self-map f of P¹ over the algebraic closure of a global field, of degree d ≥ 2 and with a finite ramification locus, its critical height in the ramification-index convention is ĥ_crit(f) = Σ_c (e_c(f)−1)ĥ_f(c). The canonical heights use a fixed global logarithmic height normalization; in characteristic zero this weights the full critical divisor and is invariant under projective conjugacy, hence defines a function on M_d.

Built on: Canonical height; Ramification point; Moduli space of rational maps.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticDynamics §6.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower); [ArithmeticDynamics §4.49](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Critical height (Nonnegative critical height on M_d(Qbar), using the absolute logarithmic normalization)

### Critical inverse temperature

Also: critical point; critical temperature (reciprocal convention); β_c.  
For a specified ferromagnetic spin system with fixed interaction and single-site law, define β_c=inf{β≥0:m*(β)>0}, where m* is spontaneous magnetization and inf ∅=∞. Alternative thresholds based on susceptibility or correlation length require separate equivalence results and are not assumed as definitions here.

Built on: Spontaneous magnetization.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GibbsMeasuresAndTheIsingModel §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GibbsMeasuresAndTheIsingModel) (narrower); [ConstructiveFieldTheoryPhi4 §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Critical inverse temperature (zero-field nearest-neighbor ferromagnet on ℤ⁴)

### Degree of a projective variety

Also: Projective degree.  
For a nonempty projective scheme Z ⊆ P^N of dimension r, its degree in this embedding is r! times the leading coefficient of the Hilbert polynomial of its homogeneous coordinate ring. For a pure r-dimensional effective cycle, degree is the sum of the degrees of its integral components weighted by their coefficients, and the zero cycle has degree zero; a quasiprojective subvariety is assigned the degree of its projective closure. If total component degree is specified for a mixed-dimensional reduced subvariety, sum the degrees of all irreducible components, which differs from the ordinary top-dimensional degree.

Built on: Hilbert polynomial.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower); [AlgebraicModuliForArithmeticGeometry §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower); [HeightsRationalPointsAndObstructionsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructionsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Degree of a projective variety (Fixed projective embedding; pure-dimensional cycle degree, with total component degree if mixed-dimensional inputs are permitted)

### Determinantal point process

Also: Determinantal random subset.  
A simple point process on a measured space (E,μ) is determinantal with kernel K if its nth factorial moment measure has density det[K(xᵢ,xⱼ)]_(i,j=1)^n with respect to μ^n for every n≥1. For a countable E with counting measure this says P({x₁,…,x_n}⊆X)=det[K(xᵢ,xⱼ)] for distinct sites.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DeterminantalPointProcesses §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeterminantalPointProcesses) (same); [RandomMatrices §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices) (narrower).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Determinantal point process (random subset of ℤ² recording type-1 lozenges)

### Diffeomorphism

A Cʳ diffeomorphism between smooth manifolds is a bijection whose forward and inverse maps are Cʳ in charts. Here integer r≥1 has the usual differentiability meaning, r=∞ means smooth, and noninteger r=k+α with 0<α<1 means Cᵏ with kth derivatives locally α-Hölder in charts.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [HolderMapsBetweenManifolds §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HolderMapsBetweenManifolds) (narrower).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Diffeomorphism (C∞ and Cʳ self-diffeomorphisms of a closed surface)

### Dynamical degree

For a dominant rational self-map f of a projective d-dimensional variety, the kth dynamical degree is λ_k(f)=lim_(n→∞)deg_(k,H)(fⁿ)^(1/n), with H an ample polarization and 0≤k≤d. In the standard projective setting where the degree-growth theorem applies the limit is independent of H, and a big and nef polarization may be used; polynomial self-maps are treated through their rational extensions to projective compactifications.

Built on: Ample numerical divisor class; Big numerical divisor class; Multidegree of a rational map; Nef numerical class.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DynamicalDegreesOfRationalMaps §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (wider); [DynamicalDegreesOfRationalMaps §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (narrower).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Dynamical degree (normal projective varieties in characteristic zero and polynomial maps of affine space)

### Dynamical potential

Also: Potential; Thermodynamic potential.  
A potential for thermodynamic formalism is a measurable function φ on the phase space whose orbit sums, or time integrals for a flow, weight trajectories. In the extended-valued convention used here φ takes values in ℝ∪{−∞} and is bounded above, so ∫φ dμ is defined in [−∞,∞) for probability measures; continuous real and Hölder potentials are important subclasses.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ClassicalErgodicTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Potential (Borel bounded-above surface potentials, possibly −∞)

### Eigenvaluation

For an endomorphism F* of a ring or function field, an eigenvaluation is a nontrivial real valuation v and a positive scalar λ such that v(F*a)=λv(a) for every a, using v(0)=∞. When positive rescaling of v preserves the conditions, a normalization is imposed separately to select a representative.

Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Eigenvaluation (polynomial pullback P↦P∘f, λ=λ₁(f), v trivial on K*, v(P)≤0 for nonzero polynomials, minᵢv(xᵢ)=−1)

### Endorigid abelian group

Also: Endorigid group; Endo-rigid group.  
An abelian group G is endorigid if every endomorphism of G is multiplication by an integer. Equivalently the canonical ring homomorphism ℤ→End(G) is surjective; it need not be injective for a bounded-torsion group.

Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Gianluca Paolini, Saharon Shelah, *Torsion-free abelian groups are Borel complete*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.4): as Endorigid group (countable torsion-free abelian groups)

### Essential minimum

Also: Essential minimum of a height.  
For an irreducible variety X over an algebraically closed field and a real-valued height function h on its points, the essential minimum is sup_{Z ⊊ X closed} inf_{x ∈ X\Z} h(x). Equivalently it is the infimum of real t for which {x : h(x) ≤ t} is Zariski dense, using extended real values and inf ∅ = +∞. Thus the definition measures the threshold for dense small points and does not assert density at the threshold itself.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArakelovGeometryAndAbelianHeightsPartII §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (narrower); [HeightsRationalPointsAndObstructions §5.17f](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower); [HeightsRationalPointsAndObstructions §5.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower); [HeightsRationalPointsAndObstructionsPartII §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructionsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Essential minimum (Critical height on irreducible Qbar-defined subvarieties of M_d)

### Exponential correlation length

Also: Correlation length; exponential correlation length; ξ(β).  
For a positive connected two-point function C in a fixed lattice direction e, define its decay rate m(e)=lim_(n→∞)−n⁻¹log C(0,ne), when this limit exists, and the correlation length ξ(e)=1/m(e). Use 1/0=∞ and 1/∞=0, with log 0=−∞; no existence of the directional limit is asserted by the definition.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ConstructiveFieldTheoryPhi4 §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Correlation length (coordinate-axis direction in a translation-invariant ferromagnet on ℤ⁴)

### Exponential mixing

Also: Exponential decay of correlations.  
A measure-preserving map or flow is exponentially mixing for a specified class of observables if there is κ>0 such that |∫A(B∘Tᵗ)dμ−∫A dμ∫B dμ|≤C_(A,B)e^(−κt) for all nonnegative times and all A,B in that class. Time is integral for a map and real for a flow, and the rate may depend on the system, measure and regularity class but is independent of A,B.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalErgodicTheory §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Needed by 1 paper (not checked):

- [Masato Tsujii, Zhiyuan Zhang, *Smooth mixing Anosov flows in dimension three are exponentially mixing*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.2): as Exponential mixing (equilibrium measures of transitive Anosov flows, for each positive Hölder regularity)

### First integral

Also: Integral of motion; Invariant function.  
A first integral of a discrete-time system T is a function F constant along its orbits, equivalently F∘T=F; for a flow require F∘gᵗ=F for every t. In differentiable dynamics its regularity is specified, and a C¹ first integral is regular on a region if dF is nowhere zero there.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [SubadditiveAndMultiplicativeErgodicTheorems §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SubadditiveAndMultiplicativeErgodicTheorems) (narrower).  
Needed by 1 paper (not checked):

- [Misha Bialy, Andrey E. Mironov, *The Birkhoff-Poritsky conjecture for centrally-symmetric billiard tables*, Annals of Mathematics 196 (2022), no. 1](https://doi.org/10.4007/annals.2022.196.1.2): as First integral (C¹ real integral of a billiard map, regular on the specified invariant annulus)

### Flat area measure of a translation surface

Also: Flat area measure; Area measure of a translation surface; Normalized Lebesgue measure λ₂.  
On a translation surface the flat area measure is the measure locally equal to dx dy in translation coordinates, with conical singularities assigned mass zero. For a representation (X,ω) it is (i/2)ω∧conj(ω), and if its total area is finite and positive one obtains the area probability measure by dividing by that total.

Built on: Translation atlas; Translation surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §10.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Needed by 1 paper (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Flat area measure (normalized area on a compact translation surface)

### Foliation

Also: Continuous foliation; C⁰ foliation; C¹ foliation.  
A p-dimensional Cʳ foliation of an n-manifold is a partition into connected leaves admitting local product charts in ℝᵖ×ℝ^(n−p) whose plaques are the slices ℝᵖ×{y} and whose changes of charts preserve plaques. For r=0 the charts are homeomorphisms, whereas for r≥1 they and their inverses have the stated differentiability; smoothness of individual leaves alone does not impose that transverse regularity.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [GeometricTopology §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [FoliationCStarAlgebras §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FoliationCStarAlgebras); [DifferentialGeometry §Layer 4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry).  
Needed by 1 paper (not checked):

- [Misha Bialy, Andrey E. Mironov, *The Birkhoff-Poritsky conjecture for centrally-symmetric billiard tables*, Annals of Mathematics 196 (2022), no. 1](https://doi.org/10.4007/annals.2022.196.1.2): as Foliation (one-dimensional C⁰ invariant-circle foliation and C¹ caustic foliation)

### Free lozenge tiling

A free lozenge tiling of a triangular-face domain R is a disjoint collection of lozenges covering every face of R exactly once, with each lozenge containing at least one face of R. A boundary lozenge may have its other face outside R; equivalently the collection is an ordinary tiling of its union R′⊇R with no tile disjoint from R.

Built on: Lozenge tiling.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (wider); [DimerModelsAndLozengeTilings §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Free lozenge tiling (finite lattice domains with permitted boundary-crossing tiles)

### Generalized random field

Also: random distribution; Euclidean random field.  
A generalized random field on a domain is a linear map Φ from a specified topological vector space of test functions into random variables modulo almost-sure equality, continuous in probability for the chosen test topology. It is considered through the joint laws of (Φ(f₁),…,Φ(f_n)); the common distribution-valued version uses smooth compactly supported tests, while a field may extend to continuous compactly supported tests under stronger local bounds.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ConstructiveFieldTheoryPhi4 §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Generalized random field (real C_c(ℝ⁴) tests with the local continuity and integrability used in the scaling limit)

### Geometric potential

For a differentiable invertible system with an invariant unstable bundle Eᵘ, its unstable geometric potential at parameter β is −β log Jᵘf(x), where Jᵘf is the absolute Jacobian of Df restricted to Eᵘ in the induced volume norms. The stable version uses −β log Jˢf⁻¹(x); for one-dimensional bundles Jacobians equal operator norms, and in the extended-valued convention set the potential to −∞ where the required Oseledets space is undefined.

Built on: Diffeomorphism; Dynamical potential; Oseledets splitting.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [HyperbolicDynamicsAndThermodynamicFormalism §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Geometric potential (one-dimensional Oseledets directions of a surface diffeomorphism)

### Geometric quotient

For an action of an algebraic group G on a scheme X over a base S, a geometric quotient is a G-invariant surjective morphism q:X → Y whose geometric fibers are precisely G-orbits, whose topology is the quotient topology, and for which O_Y = (q_*O_X)^G. We use the universal quotient-topology convention: every base change of q is submersive, meaning a subset of the target is open exactly when its inverse image is open.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Geometric quotient (Conjugation quotient Rat_d/PGL₂)

### Homoclinic class

Also: Topological homoclinic class.  
The homoclinic class H(O) of a hyperbolic saddle periodic orbit O of a diffeomorphism is the closure of the union of hyperbolic periodic orbits homoclinically related to O. Equivalently it is the closure of transverse homoclinic intersections of the stable and unstable manifolds of O, with the orbit itself included.

Built on: Diffeomorphism; Homoclinic relation; Hyperbolic periodic orbit.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Homoclinic class (compact invariant classes of surface saddle orbits)

### Homoclinic relation

Also: Homoclinic equivalence.  
Two hyperbolic saddle periodic orbits O₁,O₂ of a diffeomorphism are homoclinically related if Wᵘ(O₁) meets Wˢ(O₂) transversely and Wᵘ(O₂) meets Wˢ(O₁) transversely. Here each manifold of an orbit is the union of the corresponding manifolds of its points; both directions of intersection are required.

Built on: Hyperbolic periodic orbit; Stable manifold; Transverse intersection.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Homoclinic relation (surface saddle periodic orbits)

### Hyperbolic invariant measure

Also: Hyperbolic measure; Hyperbolic measure of saddle type.  
An invariant probability measure of a differentiable invertible system is hyperbolic if its Lyapunov exponents exist and are all nonzero almost everywhere. It is of saddle type if both positive and negative exponents occur almost everywhere, and ergodicity is an additional condition when required.

Built on: Diffeomorphism; Lyapunov exponent.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Hyperbolic measure (ergodic surface measures with one exponent of each sign)

### Hyperbolic periodic orbit

Also: Hyperbolic periodic orbit of saddle type.  
A periodic orbit of least period p for a C¹ diffeomorphism is hyperbolic if Dfᵖ at an orbit point has no complex eigenvalue of modulus one. It is of saddle type if eigenvalues of modulus below and above one both occur; for a flow the analogous condition is imposed on the transverse Poincaré map, omitting the neutral flow direction.

Built on: Diffeomorphism.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [HyperbolicDynamicsAndThermodynamicFormalism §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower); [HyperbolicDynamicsAndThermodynamicFormalism §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Hyperbolic periodic orbit (saddle periodic orbits of surface diffeomorphisms)

### Incomplete beta kernel

Also: Extended discrete sine kernel.  
For ξ in the upper half-plane and sites (x₁,y₁),(x₂,y₂)∈ℤ², the incomplete beta kernel is K_ξ=(2πi)⁻¹∫_(conj ξ)^ξ (1−z)^(y₁−y₂)z^(x₂−x₁−1)dz. Choose a simple arc in the homotopy class crossing the real axis in (0,1) if y₁≥y₂ and in (−∞,0) otherwise, avoiding 0 and 1; all exponents are integers.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §9.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same); [DimerModelsAndLozengeTilings §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Extended discrete sine kernel (extended discrete sine kernel for lozenge bulk statistics)

### Incomplete beta process

Also: Extended discrete sine process.  
The incomplete beta process is the determinantal random subset of ℤ² with kernel K_ξ for a parameter ξ in the upper half-plane. In the lozenge interpretation the subset records horizontal shared edges of type-1 tiles, and a liquid slope (s,t) is parametrized by ξ=e^(πis)sin(πt)/sin(π(1−s−t)).

Built on: Determinantal point process; Incomplete beta kernel; Tiling slope.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §9.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Extended discrete sine process (lozenge Gibbs law μ_(s,t), represented through type-1 occupancy)

### Interpretation

Also: Model-theoretic interpretation; First-order interpretation.  
An interpretation of a structure A in a structure B specifies a definable domain D ⊆ B^n, a definable equivalence relation E on D, and definable interpretations of the symbols of A whose relations and operation graphs descend to D/E, together with an isomorphism of the resulting quotient structure with A. Definable operation graphs must induce total single-valued operations on the quotient; for many-sorted structures one supplies a domain and equivalence relation for each sort. Interpretations over a fixed finite parameter tuple are allowed here, while parameter-free interpretation is the case with no parameters.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LogicAndDefinabilityInNumberTheory §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (narrower).  
Needed by 1 paper (not checked):

- [Philip Dittmann, Florian Pop, *Characterizing finitely generated fields by a single field axiom*, Annals of Mathematics 198 (2023), no. 3](https://annals.math.princeton.edu/2023/198-3/p04): as Interpretation (Interpretations of structures using finite parameter tuples)

### Intersection product

On a smooth variety X the intersection product CHᵖ(X)×CHᑫ(X)→CH^(p+q)(X) is the pullback of the external product along the diagonal using the refined Gysin map. On a projective d-fold the degree of a codimension-d product is its intersection number; on singular varieties products of operational classes, including Chern-class operators, act on cycles rather than giving an unrestricted product of arbitrary cycles.

Built on: Algebraic Chern class.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [DynamicalDegreesOfRationalMaps §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (narrower).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Intersection product (smooth projective models, numerical quotients, and Chern-operator intersections on normal varieties)

### Irreducible Markov shift

Also: Transitive Markov shift.  
A countable-state Markov shift is irreducible if its presenting graph is strongly connected: for every ordered pair of vertices there is a directed path from the first to the second. With the usual presentation on vertices that occur in bi-infinite paths this is the transitive Markov shift condition.

Built on: Countable-state Markov shift.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ClassicalErgodicTheory §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Irreducible Markov shift (countable two-sided symbolic models)

### Ising model

Also: ferromagnetic Ising model.  
An Ising model assigns spins σ_x∈{−1,+1} to the vertices of a graph and in finite volume has Gibbs weight exp(−βH), with H=−∑_{unordered {x,y}}J_xyσ_xσ_y−∑_x h_xσ_x, including any prescribed boundary terms. Every unoriented interaction edge is counted once; J_xy≥0 defines the ferromagnetic case, and infinite-volume versions are Gibbs measures for the corresponding conditional laws.

Built on: Gibbs measure; Partition function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GibbsMeasuresAndTheIsingModel §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GibbsMeasuresAndTheIsingModel) (narrower); [ConstructiveFieldTheoryPhi4 §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower); [QuantumOptimization §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumOptimization) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Ising model (zero-field nearest-neighbor ferromagnet on ℤ⁴)

### Isomorphism of measure-preserving systems

An isomorphism of measure-preserving systems is a measure-preserving bimeasurable bijection between invariant conull subsets of their probability spaces that intertwines their transformations. For flows or group actions it must intertwine every acting element on the chosen invariant subsets, under the stated mod-zero realization convention.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalErgodicTheory §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (same).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Isomorphism of measure-preserving systems (invertible discrete-time systems, including Bernoulli factors)

### Kronecker dimension

Also: Absolute dimension of a field.  
For a field K of finite transcendence degree over its prime field, its Kronecker dimension is trdeg_Q K + 1 in characteristic zero and trdeg_Fp K in characteristic p > 0. For a finitely generated field this is the Krull dimension of an integral finite-type arithmetic model with function field K.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [QuadraticFormInvariantsPartII §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuadraticFormInvariantsPartII) (wider); [LogicAndDefinabilityInNumberTheoryPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheoryPartII) (wider).  
Needed by 1 paper (not checked):

- [Philip Dittmann, Florian Pop, *Characterizing finitely generated fields by a single field axiom*, Annals of Mathematics 198 (2023), no. 3](https://annals.math.princeton.edu/2023/198-3/p04): as Kronecker dimension (Fields of finite absolute transcendence degree, in particular finitely generated fields)

### Lattice regularization

Also: Lattice cutoff; ultraviolet cutoff; finite-volume cutoff; infrared cutoff.  
A lattice regularization replaces a continuum domain by sites of a lattice of spacing a>0, and a finite-volume regularization restricts those sites to a bounded region of physical size R_phys. For a box this is aℤᵈ∩[−R_phys,R_phys]ᵈ; removing the ultraviolet cutoff means a↓0 and removing the infrared cutoff means R_phys→∞, with the order of limits part of the specified regularization.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ConstructiveFieldTheoryPhi4 §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower); [ConstructiveFieldTheoryPhi4 §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Lattice cutoff (finite boxes, infinite-volume limit followed by a=1/L→0)

### Lattice φ⁴ model

Also: λφ₄⁴ model; lattice phi-four field; φ⁴ spin system.  
A scalar lattice φ⁴ model has real spins and finite-volume density proportional to exp(∑_{unordered {x,y}}J_xyφ_xφ_y+∑_x h_xφ_x)∏_x exp(−λ_xφ_x⁴+b_xφ_x²)dφ_x, with λ_x>0. Couplings, single-site parameters and boundary terms specify the model, with inverse temperature either explicit in the Hamiltonian or absorbed into these coefficients; infinite-volume laws satisfy its Gibbs specification.

Built on: Gibbs measure; Lattice regularization; Partition function; Quartic single-site measure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ConstructiveFieldTheoryPhi4 §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower); [ConstructiveFieldTheoryPhi4 §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Lattice φ⁴ model (dimension four, λ>0, uniform b, nearest-neighbor ferromagnetic J, h=0, varying cutoffs)

### Liouville measure

The Liouville volume of a 2n-dimensional symplectic manifold is ωⁿ/n!, and its standard energy-shell version on a Riemannian unit tangent bundle is base volume times unit-sphere measure. For a Euclidean billiard this latter measure is pushed through the boundary reflection quotient; in a planar table P its probability normalization is (2π area(P))⁻¹ times the pushforward of dx dy dθ.

Built on: Billiard flow phase space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [ConvexityToric §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ConvexityToric) (narrower); [SmoothBundlesConnections §B2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (narrower).  
Needed by 1 paper (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Liouville measure (all positions and all directions in a polygonal billiard)

### Liquid region of a tiling

Also: Liquid region; Bulk region.  
Given a variational height profile H, its liquid region is the set of interior points where H is differentiable and its gradient lies in the interior of the allowed slope polygon. For lozenge tilings this is the region where all three local tile densities s,t,1−s−t are strictly positive.

Built on: Tiling slope; Variational limit shape.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Liquid region (lozenge bulk points and neighborhoods with slopes bounded away from the boundary triangle)

### Lobachevsky function

The Lobachevsky function in the hyperbolic-volume convention is Λ(x)=−∫₀ˣ log|2 sin u|du for real x, with Λ(0)=0. Its logarithmic singularities are integrable, so the integral is read as an improper or Lebesgue integral.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Polylogarithms §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Polylogarithms) (same).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Lobachevsky function (arguments in [0,π] for lozenge entropy density)

### Local convergence of tiling measures

Also: Local convergence of tilings; Convergence of local statistics.  
A sequence of probability laws on tilings converges locally if the probabilities of all cylinder events specifying finitely many tile occupancies converge to those of the limiting law. In a discrete locally finite tiling model this is weak convergence for the product topology on occupancy indicators; for expanding finite domains, only windows eventually contained in the domains are tested, after any chosen recentering.

Built on: Lozenge tiling.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Local convergence of tilings (lozenge laws translated by −v_N and tested on fixed finite windows)

### Logic topology

For a countable finitary language L on a fixed countable universe A, identify a structure with its relation truth values in {0,1} and its function values in A, and give the resulting coordinate product its product topology with discrete factors. Basic open sets fix finitely many relation values or function values; constants are treated as zero-arity functions.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [CountableStructureSpaces §Layer 0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableStructureSpaces) (narrower).  
Needed by 1 paper (not checked):

- [Gianluca Paolini, Saharon Shelah, *Torsion-free abelian groups are Borel complete*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.4): as Logic topology (A=ω, including groups, graphs and order-theoretic trees)

### Lozenge entropy density

Also: Surface tension.  
For lozenge slope (s,t) in the closed triangle s,t≥0, s+t≤1, the local entropy density is σ(s,t)=[Λ(πs)+Λ(πt)+Λ(π(1−s−t))]/π, with Λ the Lobachevsky function. It is the concave density integrated in the entropy-maximization variational principle; the convex surface-tension convention instead uses −σ.

Built on: Lobachevsky function; Tiling slope.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Surface tension (concave “surface tension” maximized in the lozenge variational problem)

### Lozenge tiling

Also: Lozenge covering.  
A lozenge tiling of a domain made of triangular-lattice faces is a partition of those faces into pairs sharing a full edge, equivalently a perfect matching of the graph of face adjacency. Each pair is a lozenge, and its type is determined by one of the three possible directions of its shared edge; the same definition applies to the whole plane.

Built on: Planar dual graph; Triangular lattice.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same); [DimerModelsAndLozengeTilings §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Lozenge tiling (finite simply connected domains and full-plane tilings in the sheared triangular lattice)

### Lyapunov exponent

For a linear cocycle A over a dynamical system, the forward Lyapunov exponent of a nonzero vector v at x, when it exists, is lim_(n→∞)n⁻¹log||Aⁿ(x)v||; continuous-time cocycles use t⁻¹log||Aᵗ(x)v||. For the derivative cocycle of a diffeomorphism these quantify tangent expansion rates, and the distinct rates at regular points are its Lyapunov exponents.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [SubadditiveAndMultiplicativeErgodicTheorems §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SubadditiveAndMultiplicativeErgodicTheorems) (narrower).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Lyapunov exponent (derivative cocycle of a compact C¹ surface diffeomorphism, almost-sure exponents of ergodic measures)

### Marked Galois extension

Also: Γ-extension; G-extension.  
For a field K and a fixed finite group Γ, a marked Galois extension is a finite Galois extension L/K together with a chosen isomorphism ι:Gal(L/K) → Γ. An isomorphism of two marked extensions is a K-field isomorphism α:L → L′ satisfying ι′(ασα⁻¹) = ι(σ) for every σ ∈ Gal(L/K). Thus the marking is part of the object, rather than only the assertion that its Galois group is abstractly isomorphic to Γ.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [InverseGaloisAndArithmeticFundamentalGroups §IG.4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Yuan Liu, Melanie Matchett Wood, David Zureick-Brown, *A predicted distribution for Galois groups of maximal unramified extensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/237-1): as Γ-extension (Marked Γ-extensions of Q or F_q(t) used in arithmetic counting)

### Measurable eigenfrequency of a flow

Also: Eigenvalue of a flow; Eigenfrequency; Measurable eigenvalue.  
A real number α is an L² eigenfrequency of a probability-preserving flow F if a nonzero complex f∈L² satisfies f∘Fᵗ=e^(2πiαt)f as an L² identity for every t∈ℝ. One common eigenfunction must work for all t; α=0 means an invariant function and is excluded when referring to a nonzero frequency.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §12.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (same); [ClassicalErgodicTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (same).  
Needed by 1 paper (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Eigenvalue of a flow (real billiard and translation flows)

### Measure of maximal entropy

Also: Maximal-entropy measure; m.m.e..  
For a continuous map T of a compact metric space, a measure of maximal entropy is a T-invariant Borel probability μ with h_μ(T)=h_top(T). For a real flow use the entropy of its time-one map and require μ to be invariant under all flow times; existence, ergodicity and uniqueness are additional properties.

Built on: Kolmogorov–Sinai entropy.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalErgodicTheory §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (same).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Measure of maximal entropy (C∞ self-diffeomorphism of a closed surface, with finite topological entropy)

### Moduli space of rational maps

Also: Rational-map moduli space.  
For an integer d ≥ 2, let Rat_d be the open subscheme of projective (2d+1)-space consisting of pairs of degree-d binary forms with nonzero resultant, modulo common scaling. The moduli space M_d is the geometric quotient of Rat_d by PGL₂ acting by conjugation; its geometric points represent degree-d self-maps of the projective line up to change of projective coordinate. One may form this quotient over the integers and then use its base changes.

Built on: Rational map; Möbius transformation; Geometric quotient.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticDynamics §0.28](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (same); [ArithmeticDynamics §0.29](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Moduli space of rational maps (Degree d ≥ 2; complex moduli and its arithmetic model over Qbar)

### Multidegree of a rational map

Also: Degree of rational map.  
For a dominant rational map f:X⇢Y of projective d-folds with divisor polarizations H_X,H_Y, its kth multidegree is deg_k(f;H_X,H_Y)=∫_[Γ_f] π₁^*H_X^(d−k)·π₂^*H_Y^k, for 0≤k≤d. The intersection is taken on the graph closure, or on a proper birational model of it; for a self-map write deg_(k,H)(f) using the same polarization on both factors.

Built on: Ample numerical divisor class; Big numerical divisor class; Intersection product; Nef numerical class; Pullback and pushforward of numerical class.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DynamicalDegreesOfRationalMaps §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (same).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Degree of rational map (self-map of a normal projective variety, with a big and nef real polarization and a smooth graph resolution)

### Möbius transformation

Also: Fractional linear transformation; Linear fractional transformation.  
Over a field k, a Möbius transformation is the automorphism of P¹_k induced by an invertible matrix [[a,b],[c,d]], acting on homogeneous coordinates by [x:y] ↦ [ax+by:cx+dy]. Matrices differing by a nonzero scalar determine the same transformation, so the group is PGL₂(k); on the affine chart the formula is z ↦ (az+b)/(cz+d), with poles and infinity interpreted projectively.

Built on: Rational map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticDynamics §0.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (same).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Möbius transformation (PGL₂ conjugation of degree-d rational maps)

### Nearest-neighbor ferromagnetic interaction

Also: n.n.f. interaction; ferromagnetic coupling.  
A nearest-neighbor ferromagnetic pair interaction on a graph has symmetric couplings J_xy≥0 on edges, zero couplings on nonedges and no self-interaction, contributing −J_xyσ_xσ_y once per unoriented edge to the Hamiltonian. On ℤᵈ the nearest-neighbor graph has edges ||x−y||₁=1, and the translation-invariant isotropic convention sets all edge couplings equal to one constant J.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ConstructiveFieldTheoryPhi4 §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower); [GibbsMeasuresAndTheIsingModel §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GibbsMeasuresAndTheIsingModel) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Nearest-neighbor ferromagnetic interaction (ℤ⁴, uniform J>0, no other couplings)

### Nef numerical class

Also: Nef class.  
A numerical codimension-k class is nef if its pairing with every effective k-dimensional cycle is nonnegative, equivalently with every class in the closed effective cone of such cycles. For divisor b-classes over a projective variety, a Cartier b-class is nef when represented by a nef divisor class on a determining model, and a Weil b-class is nef in the input convention when it lies in the closure of Cartier nef b-classes for modelwise convergence.

Built on: Intersection product; Numerical cycle space; Pseudo-effective numerical cycle class.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [DynamicalDegreesOfRationalMaps §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (narrower).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Nef class (higher numerical classes on smooth models and Cartier/Weil b-divisors)

### Numerical cycle space

Also: Néron–Severi space (codimension one).  
For a projective variety X, N_k(X) is the real vector space of k-dimensional algebraic cycles modulo numerical equivalence, and its dual numerical-class space is denoted Nᵏ(X). On a smooth d-fold the intersection pairing identifies Nᵏ(X) with numerical codimension-k cycles; on singular varieties use degree-k products of Chern-class operators modulo their annihilator on k-cycles for the dual description.

Built on: Algebraic Chern class; Intersection product; Numerical equivalence.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MotivesAndAlgebraicCycles §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower); [AlgebraicModuliForArithmeticGeometryPartII §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [AlgebraicModuliForArithmeticGeometryPartII §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [SchemeAndStackFoundations §5.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Numerical cycle space (finite-dimensional real Nᵏ on normal projective varieties and smooth models)

### Order-theoretic tree

Also: Tree.  
An order-theoretic tree is a set with a strict partial order such that the predecessors of each element are linearly well-ordered by that order. Its height levels are given by the order types of predecessor sets; the finite-level version requires every predecessor set to be finite, and a rooted tree has exactly one minimal element.

Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Gianluca Paolini, Saharon Shelah, *Torsion-free abelian groups are Borel complete*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.4): as Tree (countable finite-level trees on ω, possibly with multiple roots)

### Oseledets splitting

Also: Lyapunov splitting.  
For an invertible linear cocycle over an invertible base map f, an Oseledets splitting at regular points is an invariant measurable direct sum E_x=⊕_λE_λ(x) such that every nonzero v∈E_λ(x) has lim_(n→±∞)n⁻¹log||Aⁿ(x)v||=λ. Two-sided regularity includes tempered projections P_λ onto the summands, meaning log⁺||P_λ(fⁿx)||/|n|→0 as |n|→∞; logarithmic integrability hypotheses give such splittings almost everywhere for invariant probability measures.

Built on: Lyapunov exponent.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [SubadditiveAndMultiplicativeErgodicTheorems §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SubadditiveAndMultiplicativeErgodicTheorems) (narrower).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Oseledets splitting (one-dimensional negative and positive derivative spaces on saddle surface points)

### Partition function

Also: normalizing constant.  
For a configuration space with reference measure ρ and Hamiltonian H, the partition function at inverse temperature β is Z(β)=∫exp(−βH)dρ. When 0<Z<∞ the Gibbs probability has density Z⁻¹exp(−βH); on a finite discrete space the integral is a sum, with any a priori weights retained in ρ.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ConstructiveFieldTheoryPhi4 §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower); [GibbsSpecificationsGeneralSpinAndPseudolikelihood §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GibbsSpecificationsGeneralSpinAndPseudolikelihood) (narrower); [FiniteGibbsPointProcesses §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteGibbsPointProcesses) (narrower); [GibbsMeasuresAndTheIsingModel §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GibbsMeasuresAndTheIsingModel) (narrower); [CurieWeissModel §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CurieWeissModel) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Partition function (finite Ising and quartic scalar-spin volumes)

### PCF-special subvariety

Also: Postcritically finite special subvariety.  
An irreducible algebraic subvariety of a moduli space of rational maps is PCF-special if the points representing postcritically finite maps are Zariski dense in it. The same terminology for a parameterized algebraic family refers to Zariski density of its postcritically finite parameters; zero-dimensional subvarieties are allowed.

Built on: Moduli space of rational maps; Postcritically finite map.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ArithmeticDynamics §0.29](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics); [ArithmeticDynamics §6.50](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as PCF-special subvariety (Irreducible subvarieties of M_d over C; the finiteness theorem restricts to positive dimension)

### Period of a homoclinic class

Also: Period of homoclinic class.  
For a hyperbolic saddle periodic orbit O, the homoclinic-class period ℓ(O) is the greatest common divisor of the least periods of all hyperbolic periodic orbits homoclinically related to O. The reference orbit belongs to this family, so the gcd is a positive integer.

Built on: Homoclinic relation; Hyperbolic periodic orbit.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Period of homoclinic class (surface saddle homoclinic class)

### Period of an irreducible Markov shift

Also: Period of Markov shift.  
For an irreducible Markov shift with a nonempty family of directed cycles, its period is the greatest common divisor of the positive lengths of all directed closed paths in its presenting graph. Equivalently it is the gcd of positive return lengths to any fixed vertex; period one is the aperiodic case.

Built on: Irreducible Markov shift.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [PeriodicNonnegativeMatrices §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PeriodicNonnegativeMatrices) (narrower).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Period of Markov shift (irreducible countable-state two-sided shift)

### Planar dual graph

Also: Face-adjacency graph.  
The planar dual of an embedded planar graph has one vertex for each face and an edge across every primal edge joining its incident faces, allowing loops and multiple edges when necessary. For a triangular-face domain, the interior face-adjacency graph is the dual with the exterior-face vertex and its incident edges removed, so its vertices are exactly the allowed triangles.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower); [DimerModelsAndLozengeTilings §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower); [BernoulliPercolation §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BernoulliPercolation) (narrower).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Planar dual graph (bounded triangular-face adjacency graph with exterior face omitted)

### Polygonal domain

Also: Polygonal table; Billiard table.  
A planar polygonal domain is a bounded region with nonempty interior whose boundary is a finite collection of disjoint simple closed polygonal curves, with its closure included when using the closed-domain convention. A simple polygonal domain has one boundary component and can be represented by cyclically ordered vertices whose nonadjacent sides do not intersect.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (same).  
Needed by 1 paper (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Polygonal domain (closed simple n-vertex table, n≥3, not assumed convex)

### Postcritically finite map

Also: PCF map.  
A nonconstant self-map of a smooth projective curve over an algebraically closed field is postcritically finite if the union of the forward orbits of its ramification points is finite. For a degree-at-least-two rational map in characteristic zero, this says that every critical point is preperiodic, including critical points at poles and at infinity.

Built on: Rational map; Ramification point.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticDynamics §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Postcritically finite map (Rational self-maps of P¹_C of degree d ≥ 2; their conjugacy classes form PCF_d)

### Prime orbit counting function

Also: Periodic orbit counting function; π(T).  
For a flow with isolated periodic orbits, its prime orbit counting function π(T) is the cardinality of distinct periodic trajectories whose least positive period is at most T. Each geometric orbit is counted once, with repeated traversals excluded; the value may be infinite unless a finiteness hypothesis is supplied.

Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Masato Tsujii, Zhiyuan Zhang, *Smooth mixing Anosov flows in dimension three are exponentially mixing*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.2): as Prime orbit counting function (unweighted periodic-orbit count of a compact Anosov flow)

### Pro-C completion of a group with operators

Also: Equivariant pro-C completion.  
Let Γ act by continuous automorphisms on a topological group G and let C be a class of finite discrete Γ-groups, with C̄ its closure under isomorphisms, finite direct products, Γ-stable subgroups, and equivariant quotients. The equivariant pro-C completion is the inverse limit G^C = lim_N G/N over open normal Γ-stable subgroups N for which G/N lies in C̄, with its inverse-limit topology and induced Γ-action. A group is of level C if its canonical map G → G^C is an isomorphism of topological Γ-groups; for trivial Γ this reduces to ordinary pro-C completion with this closure convention.

Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Yuan Liu, Melanie Matchett Wood, David Zureick-Brown, *A predicted distribution for Galois groups of maximal unramified extensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/237-1): as Pro-C completion of a group with operators (Profinite Γ-groups and classes of finite Γ-groups closed under equivariant subquotients and finite products)

### Pseudo-effective numerical cycle class

Also: Pseudo-effective class.  
A numerical cycle class on a projective variety is pseudo-effective if it belongs to the closure of the convex cone generated by classes of effective cycles in the relevant real numerical cycle space. The associated order is α≤β exactly when β−α is pseudo-effective; for a Weil b-class in the modelwise convention, require every incarnation on a smooth projective model to be pseudo-effective.

Built on: Numerical cycle space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Pseudo-effective class (numerical cycles, divisors and Weil b-classes over projective models)

### Pullback and pushforward of numerical class

A proper morphism f:X→Y induces pushforward on numerical cycle classes by pushing an integral cycle to its degree times its image when dimensions agree and to zero otherwise; pullback on dual numerical classes is characterized by ⟨f^*α,z⟩=⟨α,f_*z⟩. On smooth projective varieties this is the usual intersection adjunction, while on singular varieties dual pullback is realized by pulling back vector bundles and their Chern classes; a flat morphism also has cycle pullback by inverse-image cycles with their multiplicities.

Built on: Algebraic Chern class; Intersection product; Numerical cycle space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [AlgebraicModuliForArithmeticGeometryPartII §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [DynamicalDegreesOfRationalMaps §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (narrower); [MotivesAndAlgebraicCycles §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Needed by 1 paper (not checked):

- [Nguyen-Bac Dang, Charles Favre, *Spectral interpretations of dynamical degrees and applications*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.5): as Pullback and pushforward of numerical class (projective morphisms between smooth models and Chern-class pullbacks on normal varieties)

### Quartic single-site measure

Also: φ⁴ a priori measure; quartic a priori distribution.  
A quartic single-site measure is the probability law on ℝ with density Z⁻¹exp(−λt⁴+bt²+ht) relative to Lebesgue measure, where λ>0 and b,h are real. Its unnormalized weight may instead be used as an a priori measure in a Gibbs specification, since the finite positive scalar Z is absorbed by the full partition function.

Built on: Partition function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ConstructiveFieldTheoryPhi4 §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Quartic single-site measure (even law h=0, λ>0 and b∈ℝ)

### Radical discriminant

Also: Discriminant radical norm.  
Let L/K be a finite separable extension of global fields and choose the ring of integers O_K, or a ring of functions regular away from specified infinite places in the function-field case. Its radical discriminant is N(rad(𝔡_(L/K))), where 𝔡_(L/K) is the relative discriminant ideal in this ring, so it equals the product of the absolute norms of the distinct finite primes ramified in L/K. In a function field with chosen constant field F_q this is q raised to the sum of the degrees of the finite ramified places, and ramification multiplicities are discarded.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [InverseGaloisAndArithmeticFundamentalGroups §IG.4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (narrower); [ArithmeticStatisticsPartVIII §5.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartVIII) (narrower).  
Needed by 1 paper (not checked):

- [Yuan Liu, Melanie Matchett Wood, David Zureick-Brown, *A predicted distribution for Galois groups of maximal unramified extensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/237-1): as Radical discriminant (Products of distinct ramified rational primes over Q, or q to the sum of finite ramified-place degrees over F_q(t))

### Ramification point

Also: Critical point of a map of curves.  
For a nonconstant morphism f:C → D of smooth curves over an algebraically closed field, the ramification index at c is e_c(f) = ord_c(u ∘ f), where u is a local parameter at f(c). A ramification point is a point with e_c(f) > 1; in characteristic zero this is equivalently a zero of the differential in local coordinates, and its critical multiplicity is e_c(f)−1. For a rational map of P¹ the same local definition applies at poles and at infinity.

Built on: Rational map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticDynamics §0.31](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower); [AlgebraicCurves §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicCurves) (same).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Critical point (Critical points of rational self-maps of P¹ in characteristic zero, with multiplicity e_c−1)

### Rational map

For integral varieties X and Y over a field, a rational map X ⇢ Y is an equivalence class of morphisms U → Y on nonempty open subsets of X, with two representatives equivalent when they agree on a common dense open subset. It need not be dominant or everywhere defined; a nonconstant rational self-map of the projective line extends to a morphism and is represented by coprime homogeneous forms of the same degree d, modulo a common nonzero scalar. In an affine coordinate it is P/Q in reduced form, with degree max(deg P, deg Q), and homogeneous evaluation includes poles and infinity.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticDynamics §0.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Rational map (Nonconstant degree-d morphisms P¹ → P¹ over C or Qbar)

### Rational polygon

A simple Euclidean polygon is rational if every interior angle is a rational multiple of π. Equivalently, the group generated by the linear reflections in its side directions is finite; this is a condition on angles and directions, not on rational coordinates of vertices.

Built on: Polygonal domain.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (same).  
Needed by 1 paper (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Rational polygon (planar billiard polygons, distinguished from non-rational tables)

### Regular system of parameters

In a Noetherian regular local ring (A,m) of Krull dimension d, a regular system of parameters is a sequence x₁,…,x_d generating m. Equivalently, their residue classes form a basis of the vector space m/m² over A/m; the empty sequence is used when d = 0.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [CrystallineCohomology §CR.5:log-algebra.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology); [AdicSpacesPartIV §F1.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIV); [DirectSummandsAndBigCohenMacaulay §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DirectSummandsAndBigCohenMacaulay).  
Needed by 1 paper (not checked):

- [Philip Dittmann, Florian Pop, *Characterizing finitely generated fields by a single field axiom*, Annals of Mathematics 198 (2023), no. 3](https://annals.math.princeton.edu/2023/198-3/p04): as Regular system of parameters (Local parameters defining simple normal crossings on regular local rings)

### Rotation number

Also: Poincaré rotation number.  
For an orientation-preserving circle homeomorphism f and a lift F:ℝ→ℝ satisfying F(x+1)=F(x)+1, its translation number is τ(F)=lim_(n→∞)(Fⁿ(x)−x)/n and its rotation number is τ(F) modulo ℤ. Choosing a particular lift selects a real representative; the forward billiard lift advances boundary arclength by between zero and one perimeter, yielding the representative used for its invariant circles.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MathematicalBilliards §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [MathematicalBilliards §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Needed by 1 paper (not checked):

- [Misha Bialy, Andrey E. Mironov, *The Birkhoff-Poritsky conjecture for centrally-symmetric billiard tables*, Annals of Mathematics 196 (2022), no. 1](https://doi.org/10.4007/annals.2022.196.1.2): as Rotation number (forward real representative for a billiard invariant circle or oriented caustic tangent family)

### Rotational invariant curve

Also: Essential invariant circle; Invariant rotational curve.  
A rotational invariant curve for a homeomorphism T of an annulus is an embedded essential circle C with T(C)=C, where essential means not null-homotopic in the annulus. If T restricted to C preserves orientation it has a circle rotation number; an orientation of C selects its positive winding convention.

Built on: Rotation number.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (wider).  
Needed by 1 paper (not checked):

- [Misha Bialy, Andrey E. Mironov, *The Birkhoff-Poritsky conjecture for centrally-symmetric billiard tables*, Annals of Mathematics 196 (2022), no. 1](https://doi.org/10.4007/annals.2022.196.1.2): as Rotational invariant curve (billiard invariant circle winding once around the phase cylinder)

### Scaling limit of a lattice random field

Also: Scaling limit; continuum limit of spin fluctuations.  
A scaling limit is a generalized random field Φ for which the joint laws of all finitely many normalized smeared lattice variables Φ_a(f)=c_a∑_x f(ax)σ_x converge weakly to the corresponding joint laws of Φ(f) as a↓0 along a specified sequence. Finite-volume removal, normalization and any dependence of model parameters on a are part of the limiting prescription, and no pointwise spin convergence is implied.

Built on: Generalized random field; Lattice regularization.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ConstructiveFieldTheoryPhi4 §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower); [ConstructiveFieldTheoryPhi4 §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Scaling limit (four-dimensional φ⁴ or Ising fields; remove volume first, then L=1/a→∞, with parameters varying)

### Schwinger function

Also: Euclidean n-point function; moment distribution.  
The nth Schwinger function of a generalized Euclidean random field is its nth moment distribution, characterized by S_n(f₁⊗⋯⊗f_n)=E[Φ(f₁)⋯Φ(f_n)] whenever the moments and the indicated distributional continuity exist. If represented by a locally integrable kernel, this pairing is the integral of S_n(x₁,…,x_n)∏_j f_j(x_j); S₂ is the covariance only for a centered field.

Built on: Generalized random field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ConstructiveFieldTheoryPhi4 §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower); [RelativisticQuantumFieldTheory §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativisticQuantumFieldTheory) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Schwinger function (continuum scaling limits, particularly a locally integrable second moment kernel)
