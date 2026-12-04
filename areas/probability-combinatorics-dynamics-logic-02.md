# Probability, combinatorics, dynamics & logic: definitions 101 to 126 of 126

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Shannon entropy

For a discrete probability vector (p_i), Shannon entropy is H(p)=−∑_i p_i log p_i in [0,∞], with 0 log 0=0. The entropy of a finite or countable measurable partition is the entropy of its atom probabilities; natural logarithms give units of nats.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (same); [ProbabilisticAndMetricNumberTheory §5.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProbabilisticAndMetricNumberTheory) (narrower); [MeansMajorizationAndDiscreteInequalities §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MeansMajorizationAndDiscreteInequalities) (narrower).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Shannon entropy (finite partitions of an invariant probability space)

### Signed curvature

Also: Curvature; Plane-curve curvature.  
For a regular C² curve q:I→ℝ² in an oriented Euclidean plane, its signed curvature is κ=det(q′,q″)/||q′||³. Equivalently κ=dθ/ds for the tangent angle θ and positively directed arclength s; reversing the orientation changes its sign.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Needed by 1 paper (not checked):

- [Misha Bialy, Andrey E. Mironov, *The Birkhoff-Poritsky conjecture for centrally-symmetric billiard tables*, Annals of Mathematics 196 (2022), no. 1](https://doi.org/10.4007/annals.2022.196.1.2): as Curvature (positive everywhere for a counterclockwise planar billiard boundary)

### Spin correlation function

Also: n-point function; two-point function; spin moment.  
For a probability law on spin configurations, its n-point spin correlation function is S(x₁,…,x_n)=E[∏_(j=1)^n σ_(x_j)], whenever the product is integrable. These are full moments, allowing repeated sites; centered or connected correlations require subtraction of lower moments.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ConstructiveFieldTheoryPhi4 §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower); [ConstructiveFieldTheoryPhi4 §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower); [ConstructiveFieldTheoryPhi4 §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Spin correlation function (zero-field Ising or scalar-spin Gibbs laws, including two-point functions)

### Spontaneous magnetization

Also: spontaneous magnetisation.  
For a ferromagnetic spin system, the spontaneous magnetization is m*(β)=lim_(h↓0)E_(β,h)[σ_0], with the infinite-volume state taken before the positive external field is removed. When the plus-phase characterization is available it equals the magnetization of that phase; existence of these limits and equivalence of boundary prescriptions are model-dependent results.

Built on: Gibbs measure.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [CurieWeissModel §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CurieWeissModel) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Spontaneous magnetization (translation-invariant Ising and scalar ferromagnets)

### Stable dimension of a hyperbolic measure

Also: Stable dimension; Unstable dimension.  
For a hyperbolic invariant measure with exact-dimensional conditional measures on local stable manifolds, its stable dimension is their almost-sure pointwise dimension, defined as lim_(r↓0)log μ_xˢ(Bˢ(x,r))/log r, with the analogous definition on unstable manifolds. For an ergodic saddle-type measure of a C^(1+α) diffeomorphism of a compact surface, the conventional values are δˢ=h_μ(f)/|χˢ| and δᵘ=h_μ(f)/χᵘ, where χˢ<0<χᵘ.

Built on: Hyperbolic invariant measure; Kolmogorov–Sinai entropy; Lyapunov exponent; Stable manifold.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Stable dimension (ergodic surface saddle measure; entropy-to-exponent ratios)

### Stable manifold

Also: Unstable manifold.  
At a hyperbolic regular point x of a diffeomorphism f, its global stable manifold is the set of y with limsup_(n→∞)n⁻¹log d(fⁿy,fⁿx)<0, equipped with its immersed manifold structure when the stable-manifold theorem applies. The unstable manifold is obtained by replacing f by f⁻¹, and the manifold of a periodic orbit is the union over its orbit points.

Built on: Diffeomorphism.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [HyperbolicDynamicsAndThermodynamicFormalism §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower); [HyperbolicDynamicsAndThermodynamicFormalism §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower); [HyperbolicDynamicsAndThermodynamicFormalism §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Stable manifold (Pesin manifolds of regular surface points and manifolds of hyperbolic periodic saddle orbits)

### Surjection moment

Also: H-moment; Surjective-homomorphism moment.  
For a probability law μ on groups and a fixed finite target group H, its H-surjection moment is the extended nonnegative expectation ∫ #Sur(G,H) dμ(G), assuming the counting function is measurable and taking an infinite count to be +∞. For topological groups count continuous surjective homomorphisms, and for groups with operators count only homomorphisms commuting with the given operator action. Maps are counted individually, without quotienting by automorphisms of H; for a uniform law on a finite indexed family this integral is the arithmetic mean of the counts.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ArithmeticStatisticsPartIV §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartIV) (narrower); [ArithmeticStatisticsPartVIII §5.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartVIII) (narrower).  
Needed by 1 paper (not checked):

- [Yuan Liu, Melanie Matchett Wood, David Zureick-Brown, *A predicted distribution for Galois groups of maximal unramified extensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/237-1): as Surjection moment (Γ-equivariant continuous surjection counts to finite Γ-groups, for random-group laws and normalized arithmetic averages)

### Tiling height function

Also: Height function; Boundary height function.  
A height function of a planar dimer tiling is an integral of its prescribed lattice-edge increments, determined up to an additive constant whenever these increments have zero periods. For lozenges on the sheared triangular lattice, set H(u+e₁)−H(u)=1_[{u,u+e₁}∈M], H(u+e₂)−H(u)=1_[{u,u+e₂}∈M], and H(u+e₁+e₂)−H(u)=1−1_[{u,u+e₁+e₂}∈M], where M is the set of shared edges of paired faces; on simply connected domains these specify the usual height.

Built on: Lozenge tiling; Triangular lattice.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower); [DimerModelsAndLozengeTilings §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower); [DimerModelsAndLozengeTilings §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower); [DimerModelsAndLozengeTilings §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Height function (integer heights on ordinary or free lozenge tilings, with boundary restriction)

### Tiling slope

Also: Slope; Slope triangle.  
For a translation-invariant law of lattice height functions with integrable increments, its slope is the vector of expected height increments in a chosen lattice basis. With the lozenge 0/1 height convention it is (s,t)=(E[H(e₁)−H(0)],E[H(e₂)−H(0)]), and the three tile densities are s,t,1−s−t, so allowed slopes form the closed triangle s,t≥0, s+t≤1.

Built on: Tiling height function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower); [DimerModelsAndLozengeTilings §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Slope (liquid slopes in the open triangle and subsets at positive Euclidean distance from its boundary)

### Translation atlas

A translation atlas on an oriented surface away from specified singularities is an atlas of charts into ℂ whose transition maps are z↦z+c on each connected overlap. It determines the globally consistent differential dz there, and an equivalent atlas has the same translation transition property with the original charts.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (same); [MathematicalBilliards §10.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Needed by 1 paper (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Translation atlas (local primitives of a holomorphic one-form away from its zeros)

### Translation flow

Also: Directional flow; Straight-line flow.  
For a translation surface and direction θ, the unit-speed translation flow has local expression z(Fᵗx)=z(x)+te^(iθ) in translation coordinates for as long as the trajectory avoids singularities. For a compact translation surface it defines a measure-preserving flow on the full-area invariant set of trajectories that never hit a singularity in either time direction.

Built on: Flat area measure of a translation surface; Translation atlas; Translation surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §10.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (same).  
Needed by 1 paper (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Translation flow (vertical direction θ=π/2, normalized flat area)

### Translation surface

Also: Flat surface with translational holonomy.  
A translation surface is an oriented surface with a translation atlas off a discrete singular set, completed at the usual cone singularities of angles 2π(k+1), k≥0. In the compact boundaryless setting this is equivalently a connected compact Riemann surface X with a nonzero holomorphic one-form ω, whose local primitives give the charts and whose zeros of order k give those cone angles.

Built on: Translation atlas.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MathematicalBilliards §10.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Needed by 1 paper (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Translation surface (compact finite-area surface (X,ω) with finitely many zeros)

### Translation-invariant ergodic Gibbs measure of prescribed slope

Also: Ergodic Gibbs measure of prescribed slope; Translation-invariant extremal Gibbs measure.  
For a periodic planar tiling model with a height function, a translation-invariant ergodic Gibbs measure of slope s is a Gibbs law invariant and ergodic under lattice translations whose expected height increments equal s. For unweighted lozenge tilings the slope is (s,t) with tile densities s,t,1−s−t; notation μ_(s,t) for a unique such measure is used only in the open triangle s>0,t>0,s+t<1, where uniqueness holds.

Built on: Gibbs measure; Lozenge tiling; Tiling slope.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §9.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower); [DimerModelsAndLozengeTilings §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Ergodic Gibbs measure of prescribed slope (unweighted full-plane lozenge tilings with liquid slope)

### Transverse intersection

Two immersed submanifolds meet transversely at an intersection point when the images of their tangent spaces span the tangent space of the ambient manifold. For immersions with multiple branches the condition is applied to each relevant pair of preimages; transverse intersection as a global property requires it at every such pair.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothBundlesConnections §B1.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (same); [DeRhamCohomologyAndDuality §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeRhamCohomologyAndDuality) (narrower).  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Transverse intersection (nonempty transverse intersections of stable and unstable manifolds)

### Tree diagram of a correlation function

Also: Tree diagram; four-point tree diagram; tree sum.  
For a nonnegative two-point function G on a countable lattice and a finite tree with specified external vertices, its tree diagram is the sum over positions of the internal vertices of the product of G along the tree edges. The four-legged star case is ∑_u G(u,x₁)G(u,x₂)G(u,x₃)G(u,x₄), interpreted as a nonnegative extended-real sum.

Built on: Spin correlation function.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Tree diagram (four-point star diagram on ℤ⁴)

### Triangular lattice

The triangular lattice is the planar graph with vertices indexed by ℤ² and edges of differences ±e₁, ±e₂, ±(e₁+e₂), with the natural triangular faces. It may be drawn equilateral by choosing basis vectors at angle 120°, or sheared with e₁=(1,0), e₂=(0,1), in which the faces are {u,u+e₁,u+e₁+e₂} and {u,u+e₂,u+e₁+e₂}.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same); [DimerModelsAndLozengeTilings §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Triangular lattice (sheared embedding on ℤ² used to specify lozenge types)

### Two-point clustering

Also: Decay of the two-point function; two-point clustering; cluster property.  
A random field with a covariance kernel C(x,y) has two-point clustering if C(x,y) tends to zero as the separation |x−y| tends to infinity, in the specified spatial limit. For a translation-invariant field this means C(0,z)→0 as |z|→∞; for a centered field C is its second Schwinger function when that function exists.

Built on: Schwinger function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ConstructiveFieldTheoryPhi4 §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Decay of the two-point function (centered continuum scaling limit with a locally integrable second Schwinger function)

### Uniformly definable family

Also: Uniform family of definable sets.  
In a fixed first-order language, a formula φ(x;y) with fixed finite tuples of object variables x and parameter variables y defines in each structure M the family of fibers φ(M;b) = {a ∈ M^|x| : M ⊨ φ(a;b)}. A prescribed family is uniformly definable over a class of structures when the same formula, with a specified parameter domain in each structure, gives exactly that family in every structure of the class. Allowing an empty fiber or restricting the parameters is part of the stated convention.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LogicAndDefinabilityInNumberTheoryPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheoryPartII) (narrower); [LogicAndDefinabilityInNumberTheoryPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheoryPartII) (narrower).  
Needed by 1 paper (not checked):

- [Philip Dittmann, Florian Pop, *Characterizing finitely generated fields by a single field axiom*, Annals of Mathematics 198 (2023), no. 3](https://annals.math.princeton.edu/2023/198-3/p04): as Uniformly definable family (Valuation-ring families across the specified class of fields of each fixed Kronecker dimension d; an empty fiber is permitted)

### Universal-existential theory

Also: Forall-exists theory; Π₂ theory.  
For a first-order structure M, its universal-existential theory is the set of sentences of the form ∀x ∃y ψ(x,y) true in M, where ψ is quantifier-free and both variable tuples are finite, possibly empty. For a class of structures take the sentences true in every member. A decision problem for this theory uses finite syntactic codes in a specified effectively presented language, rather than arbitrary semantic propositions.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [LogicAndDefinabilityInNumberTheory §4.25](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory).  
Needed by 1 paper (not checked):

- [Jochen Koenigsmann, *Defining Z in Q*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p02): as Universal-existential theory (Closed universal-existential sentences in the language of rings true in Q)

### Unramified extension

Also: Everywhere unramified extension.  
For a finite separable extension L/K of global fields, unramifiedness at a nonarchimedean place v means that every place w above v has ramification index e(w/v) = 1 and separable residue field extension. At a real place it means that every extending place is real, while a complex place imposes no further condition; everywhere unramified means unramified at all places under this convention. An algebraic separable extension, possibly infinite, is unramified at specified places if every finite intermediate extension is unramified there.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ArithmeticGaloisDuality §R02.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisDuality) (narrower).  
Needed by 1 paper (not checked):

- [Yuan Liu, Melanie Matchett Wood, David Zureick-Brown, *A predicted distribution for Galois groups of maximal unramified extensions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/237-1): as Unramified extension (Finite and infinite global extensions, with no complexification of real places)

### Ursell function

Also: four-point connected correlation; fourth joint cumulant; four-point truncated correlation.  
For random variables X₁,…,X_n with finite joint moments, their Ursell function or connected correlation is the joint cumulant κ(X₁,…,X_n)=∑_π (|π|−1)! (−1)^(|π|−1)∏_(B∈π)E[∏_(i∈B)X_i], with π ranging over set partitions. For centered variables at n=4 this is their fourth joint moment minus the three products of paired second moments, with no extra factorial.

Built on: Spin correlation function.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [MathematicalStatisticsHigherOrderAndResampling §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalStatisticsHigherOrderAndResampling) (narrower).  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Ursell function (four spin variables in a symmetric zero-field Gibbs state)

### Variational limit shape

Also: Limit shape; Entropy maximizer.  
For a height-function tiling model on a continuum domain R with boundary data h, a variational limit shape is an admissible height profile H with trace h maximizing the entropy integral ∫_R σ(∇H(x))dx. For lozenges admissibility means that H is Lipschitz with ∇H in the closed slope triangle almost everywhere; “the” limit shape presumes uniqueness of the maximizer, while convergence of random heights to it is a separate theorem.

Built on: Lozenge entropy density; Tiling height function; Tiling slope.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [DimerModelsAndLozengeTilings §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings); [DimerModelsAndLozengeTilings §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Limit shape (lozenge entropy maximizer on a bounded simply connected domain)

### Vertex topology on polygonal domains

Also: Topology on polygonal domains; Vertex perturbation topology.  
For polygons with a fixed number n of labeled cyclic vertices, the vertex topology is the subspace topology on their admissible coordinate tuples in (ℝ²)^n. For unmarked oriented polygons take the quotient by cyclic relabeling, so nearby polygons have corresponding vertices arbitrarily close; if orientation is forgotten, also identify reversed cyclic order.

Built on: Polygonal domain.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Topology on polygonal domains (fixed n, simple billiard polygons, vertex-preserving perturbations)

### Very ample line bundle

Also: Very ample invertible sheaf.  
A line bundle L on a variety X over a field k is very ample if there is an immersion i:X → P^N_k for some finite N with L ≅ i*O(1). Equivalently a finite-dimensional space of global sections generates L and its associated map is an immersion; for proper X the immersion is closed.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (wider); [CanonicalModelsAndGonality §Normalizations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Very ample line bundle (A fixed projective immersion of a quasiprojective variety, with its pullback of O(1))

### Weak mixing

A probability-preserving action is weakly mixing if its diagonal action on the product of the probability space with itself is ergodic for the product measure. For a map this means T×T is ergodic, and for a real flow it means ergodicity under the full family gᵗ×gᵗ, not a separately imposed condition on every individual time map.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalErgodicTheory §1.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (same); [ClassicalErgodicTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower); [MathematicalBilliards §12.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower); [FactorRigidity §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FactorRigidity) (narrower).  
Needed by 1 paper (not checked):

- [Jon Chaika, Giovanni Forni, *Weakly mixing polygonal billiards*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.1): as Weak mixing (real billiard flow on the full position-direction phase space)

### Well-founded tree

A well-founded tree, in the finite-level tree convention, is an order-theoretic tree with no infinite branch, equivalently no sequence x₀<x₁<x₂<⋯. Equivalently its reverse tree order is a well-founded relation; this concerns increasing chains, since the predecessor order is already well-founded by the tree axioms.

Built on: Order-theoretic tree.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [CountableStructureSpaces §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountableStructureSpaces) (narrower).  
Needed by 1 paper (not checked):

- [Gianluca Paolini, Saharon Shelah, *Torsion-free abelian groups are Borel complete*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.4): as Well-founded tree (countable finite-level trees on ω)
