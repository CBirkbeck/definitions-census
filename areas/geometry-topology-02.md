# Geometry & topology: definitions 101 to 200 of 278

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Domain of a Whitney polygon

Also: Domain.  
In a Heegaard multi-diagram, a domain is an integral two-chain in the complementary regions whose boundary along the attaching curves connects the prescribed corner generators. For a represented disk or polygon its coefficients are intersections with point divisors in the symmetric product; a periodic domain has no corner boundary, with basepoint multiplicities normalized as specified.

Built on: Heegaard diagram; Pseudoholomorphic polygon; Whitney disk in Lagrangian Floer theory.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [HeegaardFloer §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [CombinatorialHeegaardFloer §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer); [HeegaardFloer §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Domain (disks, polygons and periodic domains)

### Double-null coordinate metric

Also: Double-null metric coefficients.  
In a double-null coordinate gauge with angular coordinates θ, the metric can be written g=-2Ω²(du⊗dv+dv⊗du)+γ_AB(dθ^A-b^A dv)(dθ^B-b^B dv), where Ω>0 and γ is positive definite. The null generators L=∂v+b^A∂A and L̄=∂u then satisfy g(L,L̄)=-2Ω²; putting the shift on du instead is the exchanged gauge.

Built on: Double-null foliation; Double-null shift vector; Induced metric; Null lapse.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [SemiRiemannianFoundations §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations); [LorentzianGeometry §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry).  
Needed by 1 paper (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Double-null metric coefficients (vacuum gauge with e₃=L̄ and e₄=Ω⁻²L)

### Double-null shift vector

Also: Double-null shift; Angular shift.  
In a double-null coordinate gauge, the angular shift b is the vector tangent to the cuts that corrects one coordinate vector to be orthogonal to the cuts, such as L̄=∂u+b when the metric contains dθ^A-b^Adu. Its covector is b_A=h_AB b^B, and the coordinate side carrying the shift is a gauge choice.

Built on: Double-null foliation; Induced metric.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [SemiRiemannianFoundations §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations).  
Needed by 1 paper (not checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Shift vector (shift in u direction, b_A=u b̃_A and h=u²h̃)

### Double-well potential

A double-well potential is a real function W with two distinguished equal-depth minima, usually shifted so their value is zero and W≥0. In the nondegenerate smooth variant W is smooth, vanishes only at the two wells and has positive second derivative there; symmetry, well locations and curvature normalization are additional choices.

Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Otis Chodosh, Christos Mantoulidis, *Minimal surfaces and the Allen–Cahn equation on 3-manifolds: index, multiplicity, and curvature estimates*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.4): as Double-well potential (even wells ±1; W″(±1)=2; unique interior maximum at zero)

### Einstein–scalar field equation

Also: Einstein–scalar field system; Einstein–massless-scalar system.  
For a Lorentzian metric and a real massless scalar φ, the zero-cosmological-constant system with coupling κ is Ric-(R/2)g=κ(dφ⊗dφ-(1/2)|dφ|_g²g) and □_gφ=0. In dimension greater than two its metric equation is equivalently Ric=κ dφ⊗dφ.

Built on: Lorentzian metric; Ricci tensor; Scalar curvature; Scalar-field stress-energy tensor; Wave operator of a Lorentzian metric.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Einstein–scalar field system (four-dimensional massless field, κ=1)

### Entropy solution of a conservation law

Also: Entropy solution; Admissible bounded weak solution.  
For a conservation law and a specified collection of entropy–flux pairs (η,q), an entropy solution is a weak solution satisfying ∂tη(U)+div q(U)≤0 in distributions for every pair in that collection. Initial data are imposed through a trace or the corresponding initial term in the integrated inequality.

Built on: Distributional inequality; Mechanical entropy pair for isentropic Euler; Weak solution of a conservation law.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [HamiltonJacobiAndConservationLaws §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HamiltonJacobiAndConservationLaws) (narrower); [HamiltonJacobiAndConservationLaws §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HamiltonJacobiAndConservationLaws) (narrower).  
Needed by 1 paper (not checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Entropy solution (bounded isentropic Euler weak solution with only mechanical entropy required)

### Euler characteristic

For a finite CW complex, the Euler characteristic is the alternating sum of its numbers of cells in each dimension. Equivalently it is the alternating sum of the dimensions of rational homology when these are finite and vanish outside finitely many degrees.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [AlgebraicTopology §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology); [AlgebraicTopology §8.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology); [HeegaardFloer §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Euler characteristic (compact smooth four-manifolds)

### Euler class of an orbifold vector bundle

Also: Orbifold Euler class.  
For an oriented rank-r real orbifold vector bundle, its Euler class is the pullback of its Thom class by the zero section in orbifold cohomology. Rational coefficients permit the usual pairing with orbifold or virtual fundamental cycles, incorporating inverse stabilizer orders in integration.

Built on: Orbifold vector bundle; Virtual fundamental cycle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Orbifolds §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (same).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Orbifold Euler class (oriented obstruction orbibundle paired with a virtual cycle)

### Excess length of an arc

Also: Excess length.  
For a rectifiable arc γ from x to y in a metric space, its excess length is length(γ)-d(x,y). The normalized excess divides this by length(γ) when that length is positive.

Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Excess length (Euclidean chord distance; sums over subarcs of a chord-arc curve)

### Exponentially weighted Sobolev space

Also: Exponentially weighted Sobolev space of sections.  
On a manifold with cylindrical ends and a vector bundle E, W^(k,p,δ)(E) consists of sections η such that e^(δ_j s)η belongs to W^(k,p) on the jth end and η is Sobolev on compact subsets. End coordinates, bundle trivializations and the weight vector δ are fixed; the resulting norm combines an interior Sobolev norm with these weighted end norms.

Built on: Sobolev space of sections.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [HeegaardFloer §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [AnalyticStableMaps §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps); [SymplecticFieldTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Exponentially weighted Sobolev space of sections (punctured Riemann surfaces, small negative weights, z=e^(-2π(s+it)))

### F-metric in geometric min-max theory

Also: F-metric; Flat-plus-varifold metric.  
On finite varifolds over a compact Riemannian manifold, the bounded-Lipschitz distance is sup{|∫f dV-∫f dW|:||f||∞≤1, Lip(f)≤1}, for a chosen Grassmann-bundle metric. The F-distance on rectifiable currents is their flat distance plus this distance between associated varifolds; on finite-perimeter sets it is the volume of the symmetric difference plus this distance between their boundary varifolds.

Built on: Flat norm; Set of finite perimeter; Varifold.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as F-metric (compact ambient manifold, integral mod-two cycles and sets)

### Facet

A facet of a convex polyhedron is a face of codimension one in its affine hull. It is the intersection with a supporting hyperplane that gives a maximal proper face.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [MixedAndNonconformingFiniteElements §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedAndNonconformingFiniteElements) (narrower); [TensorProductCombinatorics §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TensorProductCombinatorics) (narrower).  
Needed by 1 paper (not checked):

- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Facet (full-dimensional cells in R^n with at most q-1 facets)

### Fermi coordinate

Also: Normal coordinate about a hypersurface.  
Fermi coordinates near an embedded submanifold are obtained by applying the ambient exponential map to its normal bundle on a domain where this map is injective. For a cooriented hypersurface they take the form (y,z)↦exp_y(zν_y), with z signed distance and metric g_z+dz².

Built on: Normal bundle; Signed distance function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RiemannianManifoldsWithConvexBoundary §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (narrower).  
Needed by 1 paper (not checked):

- [Otis Chodosh, Christos Mantoulidis, *Minimal surfaces and the Allen–Cahn equation on 3-manifolds: index, multiplicity, and curvature estimates*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.4): as Fermi coordinate (normal tubes of hypersurfaces in Allen–Cahn sheet estimates)

### Finite total extrinsic curvature

Also: Finite total curvature.  
A smooth immersed surface has finite total extrinsic curvature if ∫|II|²dA is finite. For a minimal surface in hyperbolic three-space this equals twice ∫|K+1|dA, so finiteness is equivalent to finiteness of the squared principal-curvature integral.

Built on: Mean curvature; Minimal surface; Second fundamental form.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MinimalSurfaces §Layer 9 (MS9)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (narrower); [MinimalSurfaces §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (narrower).  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Finite total curvature (minimal surfaces in hyperbolic space, including higher codimension)

### First Chern number

For a complex vector bundle E on X and an integral two-dimensional homology class A, its first Chern number on A is ⟨c₁(E),A⟩. For a map from a closed oriented surface this is the evaluation on its pushed-forward fundamental class.

Built on: First Chern class.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GromovWittenTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (narrower); [DGFloer §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower); [HeegaardFloer §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as First Chern number (E=(TM,J), symplectic homology classes)

### First variation of a varifold

The first variation of a k-varifold V is the functional δV(X)=∫_{G_k(M)}div_P X(x)dV(x,P) on compactly supported C¹ ambient vector fields. This is the infinitesimal change of mass under the local flow of X, with compact support used when total mass is infinite.

Built on: Tangential divergence; Varifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Varifolds §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (wider).  
Needed by 1 paper (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as First variation of a varifold (Euclidean integral hypersurface varifolds)

### Flat associated vector bundle

Also: Associated flat vector bundle.  
For a principal covering P→X with discrete structure group G and a representation ρ:G→GL(V), the flat associated bundle is (P×V)/G with its locally constant transition functions. Equivalently a representation of π₁(X) gives (X̃×V)/π₁(X), with the quotient action fixed to realize the chosen monodromy convention.

Built on: Regular covering.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothBundlesConnections §B5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (same); [SmoothBundlesConnections §B2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (wider).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Flat associated vector bundle (real finite-group representations twisted with a complex normal bundle)

### Flat chain

For a specified normed coefficient group, a flat k-chain is an element of the completion of polyhedral or appropriately rectifiable k-chains in the flat norm. Local flat chains use the corresponding local completion, with boundary extended continuously.

Built on: Flat norm; Polyhedral chain.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricCurrents §G4a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (narrower).  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Flat chain (two-chains in hyperbolic space via local Euclidean models)

### Flat defining function of a closed set

Also: Flat smooth defining function for a closed set.  
A flat defining function for a closed subset K of a smooth manifold is a nonnegative smooth function h with zero set exactly K and every derivative vanishing on K. Quantitative versions prescribe bounds for derivatives by arbitrary powers of distance to K and may impose an overall smallness parameter.

Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Leon Simon, *Stable minimal hypersurfaces in ℝ^{N+1+ℓ} with singular set an arbitrary closed K⊂{0}×ℝ^ℓ*, Annals of Mathematics 197 (2023), no. 3](https://doi.org/10.4007/annals.2023.197.3.4): as Flat smooth defining function for a closed set (h on R^ℓ, positive on its complement, all-order distance estimates and C³ smallness)

### Fredholm index of a pseudoholomorphic curve

Also: Index of a pseudoholomorphic curve; Expected dimension of the curve moduli space.  
The index of an unparametrized closed pseudoholomorphic curve is the real Fredholm index of its full deformation problem, including variation of the domain complex structure. In real target dimension 2n it is (n-3)χ(Σ)+2⟨c₁(TM,J),u_*[Σ]⟩, and m marked points add 2m.

Built on: Euler characteristic; First Chern number; Linearized Cauchy–Riemann operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower); [AnalyticStableMaps §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Index of a pseudoholomorphic curve (unmarked closed curves)

### Fredholm regular pseudoholomorphic curve

Also: Fredholm regular curve; Regular pseudoholomorphic curve.  
A pseudoholomorphic curve is Fredholm regular for an unparametrized moduli problem if the full linearized equation, including permitted variations of the domain complex structure and modulo reparametrizations, is surjective. For closed nonconstant curves this is expressed by surjectivity of the normal Cauchy–Riemann operator on the corresponding Sobolev completions.

Built on: Moduli space of pseudoholomorphic curves; Normal Cauchy–Riemann operator; Sobolev space of sections.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §2.24](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Fredholm regular curve (closed curves with varying domain complex structure)

### Gagliardo seminorm

Also: Homogeneous fractional Sobolev seminorm; Slobodeckij seminorm.  
For 0<s<1 and 1≤p<∞ on a domain Ω⊂R^n, the homogeneous fractional Sobolev seminorm is [f]_(s,p)^p=∫_Ω∫_Ω |f(x)-f(y)|^p/|x-y|^(n+sp) dxdy. Manifold versions use distance and volume locally, with equivalent chart constructions and a fixed multiplicative normalization.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OperatorsOnBochnerSpaces §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorsOnBochnerSpaces) (wider); [BoundaryIntegralEquationsAndBoundaryElements §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BoundaryIntegralEquationsAndBoundaryElements) (narrower); [ClassicalApproximationSpaces §CA-D07](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalApproximationSpaces) (narrower).  
Needed by 1 paper (not checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Homogeneous fractional Sobolev seminorm (s=1/2, p=2, null-direction and angular mixed seminorms)

### Galois outer action on a geometric fundamental group

Also: Galois outer action.  
For a geometrically connected variety X over K, the geometric-to-arithmetic étale fundamental-group exact sequence induces Gal(K̄/K)→Out(π₁^ét(X_K̄)). An element acts by conjugation by any lift to π₁^ét(X), and changing the lift changes this automorphism by an inner one.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EtaleCohomologyFoundations §F.0.A2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (wider); [BelyiMaps §12.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (wider); [BelyiMaps §12.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (narrower); [InverseGaloisAndArithmeticFundamentalGroups §IG.1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Galois outer action (geometric groups of punctured curves)

### Generalized mean curvature of a varifold

Also: Generalized mean curvature; Weak mean curvature.  
A varifold with locally bounded first variation has generalized mean curvature H if the absolutely continuous part of δV relative to its weight is -H times that weight. In the no-generalized-boundary variant, δV(X)=-∫g(H,X)d||V|| for all compactly supported C¹ X, with H locally integrable and no singular remainder.

Built on: First variation of a varifold; Weight measure of a varifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Varifolds §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (same).  
Needed by 1 paper (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Generalized mean curvature (integral varifolds with no singular first-variation part, H in L^p)

### Generalized normal bundle of a pseudoholomorphic curve

Also: Generalized normal bundle; Generalized complex normal bundle.  
For a nonconstant pseudoholomorphic map u from a Riemann surface, extend im du across its isolated critical points to the complex tangent line subbundle T_u⊂u*TM. Its generalized normal bundle is the quotient u*TM/T_u, or a chosen complex complement N_u representing that quotient.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Generalized normal bundle (branched covers of immersed curves, N_(v∘φ)=φ*N_v)

### Generic pointed curve

A smooth proper pointed curve over a field K is generic in moduli when its classifying map Spec K→M_(g,n) factors through the generic point of the specified irreducible moduli stack over the base field. This is a generic-point condition, stronger than informal general-position or very-general terminology.

Built on: Moduli stack of pointed curves.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MappingClassGroupsAndCanonicalRepresentations §Layer 10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (same).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Generic pointed curve (generic point of M_(g,n,Q))

### Geodesic exit time

Also: Travel time; Lens length.  
For inward unit boundary data (p,v), the exit time is the first positive time at which the launched geodesic reaches the boundary again and leaves the interior. Set it to +∞ if it remains trapped, and specify tangential or glancing behavior separately if strict convexity is unavailable.

Built on: Unit tangent bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RiemannianManifoldsWithConvexBoundary §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (wider).  
Needed by 1 paper (not checked):

- [Plamen Stefanov, Gunther Uhlmann, and András Vasy, *Local and global boundary rigidity and the geodesic X-ray transform in the normal gauge*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.1): as Geodesic exit time (strictly convex Riemannian boundary)

### Geodesic scattering relation

Also: Scattering relation.  
For a Riemannian manifold with boundary, the geodesic scattering relation sends an inward unit boundary vector to the first exit point and outward unit tangent of its launched geodesic. It is a partial map defined on data with a returning geodesic; the travel time is separate information.

Built on: Geodesic exit time; Unit tangent bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RiemannianManifoldsWithConvexBoundary §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (narrower).  
Needed by 1 paper (not checked):

- [Plamen Stefanov, Gunther Uhlmann, and András Vasy, *Local and global boundary rigidity and the geodesic X-ray transform in the normal gauge*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.1): as Scattering relation (strictly convex boundary, possibly trapped data)

### Geometric cone

Also: Dilation-invariant cone.  
A subset C of a vector space is a cone with vertex zero if λC=C for every λ>0. Its link is C∩S^(N-1) after choosing a Euclidean norm; specifying a smooth link, orientation, multiplicity or minimizing property is additional data.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MinimalSurfaces §7.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (narrower); [Varifolds §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (narrower).  
Needed by 1 paper (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Cone (multiplicity-one oriented hypercone with smooth closed link)

### Global hyperbolicity

A smooth spacetime is globally hyperbolic if it is strongly causal and every causal diamond J⁺(p)∩J⁻(q) is compact. Strong causality requires arbitrarily small neighborhoods that no causal curve can leave and subsequently reenter.

Built on: Causal curve; Causal future; Spacetime.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LorentzianGeometry §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same); [LorentzianGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same).  
Needed by 1 paper (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Global hyperbolicity (smooth vacuum interior)

### Grid diagram

Also: Toroidal grid diagram.  
A toroidal grid diagram specifies an oriented link by O and X markings, horizontal O-to-X segments, and vertical X-to-O segments crossing above horizontal ones. In the free-marking variant there is one O in each row and column, at most one X in each, no doubly marked square, and each X-less row and X-less column meet at a free O whose segments are omitted.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [CombinatorialHeegaardFloer §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer); [CombinatorialHeegaardFloer §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer); [CombinatorialHeegaardFloer §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Grid diagram (grid diagrams with at least one free O)

### Gromov compactification

Also: Stable-map compactification.  
For fixed genus, markings and homology class, the Gromov compactification of a pseudoholomorphic-curve moduli problem includes stable nodal maps and uses convergence after reparametrization, smooth off bubbling and nodal points, with neck collapse and preservation of total energy. Where the ambient compactness hypotheses hold, this yields the stable-map compactification; the topology is part of the construction.

Built on: Moduli space of pseudoholomorphic curves; Stable nodal pseudoholomorphic map; Symplectic area.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Gromov compactification (closed symplectic target and stable covers of a fixed curve)

### Handle attachment

An n-dimensional k-handle is D^k×D^(n-k), attached to the boundary of an n-manifold along a framed embedding S^(k-1)×D^(n-k). The resulting manifold is smoothed along the corners, and the attaching framing is part of the data.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [MorseTheory §Layer 2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseTheory) (narrower).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Handle attachment (one-, two- and three-handles in four-dimensional cobordisms)

### Hardt–Simon foliation

For an oriented area-minimizing hypercone with isolated vertex, a Hardt–Simon foliation on either complementary component consists of the positive dilations of a smooth area-minimizing hypersurface asymptotic to the cone, each radial ray meeting a leaf once. The initial leaf is determined up to dilation in the standard setting, and a leading asymptotic coefficient may be used to fix its scale.

Built on: Area-minimizing hypersurface; Blow-down limit of a current; Geometric cone.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Hardt–Simon foliation (two sides of a strictly minimizing cone, first Jacobi mode normalized)

### Heegaard diagram

A Heegaard diagram for an oriented three-manifold is a closed oriented surface with two systems of disjoint attaching curves bounding compressing disks in the two handlebodies of a Heegaard splitting. Pointed and multi-pointed variants add basepoints away from the curves and the corresponding extra curves for compression-body or punctured-handlebody presentations.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [HeegaardFloer §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower); [HeegaardFloer §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (same); [CombinatorialHeegaardFloer §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer) (narrower); [HeegaardFloer §6.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Heegaard diagram (pointed, multi-pointed and polygon multi-diagrams)

### Heegaard Floer chain complex

For an admissible pointed Heegaard diagram and Spinᶜ structure s, CF^- is the free F[U]-complex on intersection generators representing s, with differential summing rigid pseudoholomorphic Whitney disks weighted by U^(n_z). The infinity complex inverts U, the plus complex is the quotient by CF^-, and the hat complex sets U to zero in the minus model, with the appropriate grading normalization.

Built on: Admissible Heegaard diagram; Heegaard diagram; Pseudoholomorphic curve count; Spinᶜ structure; Whitney disk in Lagrangian Floer theory.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [HeegaardFloer §6.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower); [HeegaardFloer §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower); [CombinatorialHeegaardFloer §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer) (narrower).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Heegaard Floer chain complex (minus, infinity and plus theories over F₂)

### Heegaard Floer cobordism map

A Spinᶜ cobordism (W,t) induces maps on the corresponding Heegaard Floer theories by composing the handle maps: canonical one- and three-handle operations and holomorphic-triangle maps for two-handles. Source and target structures are the boundary restrictions of t, with coefficient, orientation and grading conventions fixed.

Built on: Handle attachment; Heegaard Floer homology; Pseudoholomorphic polygon; Smooth oriented cobordism; Spinᶜ structure.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [HeegaardFloer §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [HeegaardFloer §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Heegaard Floer cobordism map (completed minus/infinity and ordinary plus maps over F₂)

### Heegaard Floer grading

Also: Floer grading.  
The relative grading of generators in a Spinᶜ summand is determined by gr(x)-gr(y)=μ(φ)-2n_z(φ), interpreted modulo the divisibility of c₁(s) when needed. For torsion Spinᶜ structures the absolute rational lift is normalized so the bottom of HF⁺(S³) has degree zero and the highest generator of HF⁻(S³) has degree -2, with U of degree -2.

Built on: First Chern class; Heegaard Floer homology; Maslov index; Spinᶜ structure; Whitney disk in Lagrangian Floer theory.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeegaardFloer §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (same); [HeegaardFloer §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (same).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Floer grading (completed minus/infinity and ordinary plus theories over F₂)

### Heegaard Floer homology

Heegaard Floer homology is the homology of the Heegaard Floer chain complex of a closed oriented three-manifold with Spinᶜ structure. Its minus, infinity, plus and hat versions retain their U action and relative or absolute grading, with completion specified separately.

Built on: Heegaard Floer chain complex; Spinᶜ structure.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [HeegaardFloer §6.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower); [HeegaardFloer §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower); [CombinatorialHeegaardFloer §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer) (narrower).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Heegaard Floer homology (minus, infinity and plus theories used in surgery formulas)

### Height excess

Also: L² height excess.  
For a k-varifold V and a comparison set S in a metric ambient space, the squared height excess in B_r(a) is r^(-k-2)∫_{B_r(a)}dist(x,S)²d||V||(x). The unnormalized integral is also used, so the scale and normalization must be stated.

Built on: Weight measure of a varifold.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Height excess (unit-ball excess relative to a Hardt–Simon leaf)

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

### Hurwitz space

Also: Hurwitz stratum; Fixed-branching moduli space.  
A Hurwitz space parametrizes isomorphism classes of finite branched holomorphic coverings of Riemann surfaces with fixed degree and specified ramification data. The target, branch values and markings may be fixed or allowed to vary, and the convention about labeling branch values and their preimages is part of the moduli problem.

Built on: Branched covering of surfaces; Ramification profile.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [InverseGaloisAndArithmeticFundamentalGroups §IG.5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (narrower); [InverseGaloisAndArithmeticFundamentalGroups §IG.5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (narrower); [MordellLawrenceVenkatesh §8.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (narrower); [MotivicStructuresInModuliOfCurves §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves) (narrower).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Hurwitz space (fixed closed target, varying distinct critical values, prescribed local multiplicities)

### Hyperbolic convex hull

The hyperbolic convex hull of a set of ideal boundary points is the intersection of closed hyperbolic half-spaces whose ideal closures contain the set. Equivalently it is the closed geodesically convex hull of geodesics joining pairs of distinct prescribed ideal points.

Built on: Asymptotic boundary.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [FuchsianOrbifoldsPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Hyperbolic convex hull (ideal Jordan curves in hyperbolic space)

### Hyperbolic dome

Also: Convex hull boundary component.  
The dome of a domain Ω on the ideal sphere of H³ is the component of the boundary of its hyperbolic convex hull construction facing Ω, equivalently the boundary of the convex hull of the complement of Ω. For a planar Jordan domain in the upper-half-space model it is the envelope of hemispheres based on disks contained in Ω.

Built on: Hyperbolic convex hull.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Hyperbolic dome (two domes bounding the convex hull of a Jordan curve)

### Hypercube of chain complexes

An ℓ-dimensional hypercube of complexes consists of graded modules C^ε at ε∈{0,1}^ℓ and face maps D^η:C^ε→C^(ε+η) of homological degree |η|-1 satisfying the cubical differential relations. Over characteristic two these are Σ_(θ≤η)D^(η-θ)D^θ=0, and shifting vertex degrees by -|ε| makes the sum of all face maps a degree -1 total differential.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [HeegaardFloer §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Hypercube of chain complexes (Floer surgery hypercubes over F₂, depth filtration -|ε|)

### Incomplete future null infinity

Also: Failure of completeness of future null infinity.  
In an affine null-geodesic formulation, future null infinity is incomplete if along an asymptotically round outgoing null end with affine cuts S_v, there are v_j→∞ and p_j∈S_(v_j) whose future ingoing null geodesics have uniformly bounded maximal affine length. Their initial tangents are the future ingoing normals orthogonal to the cuts, normalized by g(L,L̄)=-2 against the fixed outgoing affine generator L.

Built on: Asymptotically round null end; Maximal geodesic; Null frame; Null geodesic.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Incomplete future null infinity (operational criterion in a vacuum exterior without conformal compactification)

### Integral current modulo two

An integral current modulo two is a flat chain with Z₂ coefficients that is rectifiable and whose boundary is rectifiable, with the required local or global finiteness of mass and boundary mass. Its reduced multiplicity is zero or one and orientation signs disappear; mass and its associated varifold use this reduced representative.

Built on: Approximate tangent plane; Flat chain; Mass of a current.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Integral current modulo two (finite mass and boundary mass in a compact manifold)

### Integral cycle space

Also: Cycle space.  
For a manifold M and specified coefficients G, the integral cycle space consists of integral flat chains T with ∂T=0, equipped with the flat topology or an explicitly stronger topology. Its null-homologous subspace consists of those T that bound an integral flat chain in M; this component must be specified in cohomological min-max constructions.

Built on: Flat norm; Integral current; Integral current modulo two.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Cycle space (null-homologous Z₂ hypersurface cycles in a closed connected manifold)

### Intersection form

For an oriented compact 4k-manifold W, its intersection form is the symmetric pairing on middle homology defined by oriented intersections, equivalently by the relative cup product under Poincaré–Lefschetz duality. Over R one quotients by the radical to obtain the nondegenerate form used for the signature and positive index; for a closed manifold this is the usual cup-product pairing on H^(2k).

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [FourManifolds §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower); [FourManifolds §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower); [FourManifolds §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Intersection form (four-manifolds with or without boundary, rational squares of characteristic classes when defined)

### Isometric embedding

An isometric embedding of manifolds with metric tensors is a smooth embedding i satisfying i*g_target=g_source. The definition applies to Riemannian or pseudo-Riemannian metrics and also to continuous metric tensors, provided the pullback is defined.

Built on: Induced metric.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SemiRiemannianFoundations §Extensions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (narrower); [SemiRiemannianFoundations §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Isometric embedding (smooth Lorentzian interior embedded into a continuous Lorentzian extension)

### Isoperimetric cluster

Also: Perimeter-minimizing cluster.  
An isoperimetric cluster minimizes total perimeter among all labelled clusters with the same prescribed cell-volume vector in the same weighted ambient manifold. Equality of cells and volumes is understood modulo the ambient measure’s null sets.

Built on: Cluster; Perimeter in a weighted Riemannian manifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GaussianIsoperimetryAndClusters §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaussianIsoperimetryAndClusters) (narrower).  
Needed by 1 paper (not checked):

- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Isoperimetric cluster (Gaussian q-clusters)

### Jacobi indicial root of a minimal cone

Also: Jacobi indicial root; Characteristic exponent.  
For an n-dimensional Euclidean minimal cone with smooth link Σ, let μ_i be an eigenvalue of -(Δ_Σ+|A_Σ|²). Its Jacobi indicial roots solve γ(γ+n-2)=μ_i, so γ_i^±=-(n-2)/2±√((n-2)²/4+μ_i), and r^γφ_i is the corresponding homogeneous mode.

Built on: Geometric cone; Jacobi operator of a minimal hypersurface; Second fundamental form.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Jacobi indicial root (strictly stable quadratic hypercones; first positive link eigenfunction)

### Jones beta number

Also: Jones β-number; Jones flatness number.  
For E⊂R^N and a ball or cube Q of scale r, a Jones β-number measures the best normalized distance of E near Q from an affine approximating plane; in the curve sup-norm variant it is c₀r⁻¹ inf_L sup_(x∈E∩aQ)dist(x,L). Dimension of the approximating planes, dilation a, scale r and normalization c₀ are part of the convention, and the empty intersection has β=0.

Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Jones β-number (affine lines meeting 3Q, r=diam(Q), c₀=2√2/3)

### Junction cone

Also: Cluster junction cone.  
A junction cone is a dilation-invariant union of interfaces modeling a singular meeting of cells in a perimeter cluster. The standard Y cone consists of three rays at 120 degrees in R², and the T cone consists of the six sectors over the edges of a regular tetrahedron in S²; Euclidean products give higher-dimensional models.

Built on: Cluster; Geometric cone.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GaussianIsoperimetryAndClusters §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaussianIsoperimetryAndClusters) (narrower); [GaussianIsoperimetryAndClusters §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaussianIsoperimetryAndClusters) (narrower).  
Needed by 1 paper (not checked):

- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Junction cone (Y and T models and their Euclidean products)

### Kerr metric

Also: Kerr solution.  
The Kerr metric with parameters M,a in Boyer–Lindquist coordinates is g=-(1-2Mr/Σ)dt²+(Σ/Δ)dr²+Σdθ²+(r²+a²+2Ma²r sin²θ/Σ)sin²θ dφ²-(2Mar sin²θ/Σ)(dt⊗dφ+dφ⊗dt), where Σ=r²+a²cos²θ and Δ=r²-2Mr+a². Regular charts are used at coordinate singularities; for M>0 and |a|<M the horizon radii are r_±=M±√(M²-a²).

Built on: Lorentzian metric.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Kerr metric (strictly subextremal rotating interior, 0<|a|<M, r_-<r<r_+, decreasing-r future)

### Lens relation

Also: Lens data.  
The lens data of a Riemannian manifold with boundary consist of its scattering relation together with the geodesic exit time for inward unit boundary vectors. Exit times may be infinite for trapped vectors, while the scattering component is defined only for returning geodesics; comparisons require a specified identification of boundary data.

Built on: Geodesic exit time; Geodesic scattering relation; Tangential boundary coordinates on the unit tangent bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RiemannianManifoldsWithConvexBoundary §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (narrower).  
Needed by 1 paper (not checked):

- [Plamen Stefanov, Gunther Uhlmann, and András Vasy, *Local and global boundary rigidity and the geodesic X-ray transform in the normal gauge*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.1): as Lens relation (tangentially parametrized partial boundary data)

### Lens rigidity

A Riemannian metric is lens rigid in a specified class if equality of lens data with another metric implies a boundary-fixing isometry. Partial or semiglobal versions specify which inward data are observed and which interior region must be recovered.

Built on: Isometric embedding; Lens relation.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [RiemannianManifoldsWithConvexBoundary §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary); [RiemannianManifoldsWithConvexBoundary §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary).  
Needed by 1 paper (not checked):

- [Plamen Stefanov, Gunther Uhlmann, and András Vasy, *Local and global boundary rigidity and the geodesic X-ray transform in the normal gauge*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.1): as Lens rigidity (semiglobal recovery on a convexly foliated region)

### Levi-Civita connection

For a nondegenerate C¹ pseudo-Riemannian metric, the Levi-Civita connection is the unique torsion-free metric-compatible connection, with coefficients Γ^λ_(μν)=½g^(λρ)(∂μg_(νρ)+∂νg_(μρ)-∂ρg_(μν)). It has one fewer derivative than the metric, so continuous metrics alone do not generally determine it.

Built on: Lorentzian metric.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SemiRiemannianFoundations §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (wider).  
Needed by 1 paper (not checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Levi-Civita connection (Lorentzian C^N interior and C^(1,α) characteristic boundary)

### Lie derivative

Also: Tensor Lie derivative.  
The Lie derivative L_XT of a tensor field is the derivative at zero of its pullback by the local flow of X. For a covariant two-tensor it is (L_XT)(Y,Z)=X(T(Y,Z))-T([X,Y],Z)-T(Y,[X,Z]), with the usual analogous rules for other tensor types.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RicciFlow §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (narrower).  
Needed by 1 paper (not checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Lie derivative (metric and angular tensors along null-coordinate flows)

### Lie-transported frame

Also: Lie-propagated frame.  
A frame is Lie-transported along a vector field X if each of its vector fields E satisfies [X,E]=0. Equivalently it is transported by the differential of X’s flow; covectors and tensors use the corresponding vanishing Lie derivative.

Built on: Lie derivative.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Lie-propagated frame (angular coordinate frames along a specified coordinate flow)

### Linearized Cauchy–Riemann operator

At a J-holomorphic map u from (Σ,j), the linearized Cauchy–Riemann operator is the derivative of u↦du+J(u)du j with j fixed. For a torsion-free connection it is D_uη=∇η+J∇η j+(∇_ηJ)du j, taking values in complex-antilinear one-forms with values in u*TM.

Built on: Real Cauchy–Riemann operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Linearized Cauchy–Riemann operator (closed curves with the unhalved convention)

### Link framing

Also: Integral framing.  
A framing of a link component in an oriented three-manifold is a homotopy class of trivializations of its oriented normal two-plane bundle. Relative to a chosen reference longitude it is measured by an integer; for links in S³ the surgery matrix has these integers on the diagonal and pairwise linking numbers off-diagonal.

Built on: Linking number.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [GeometricTopology §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [FourManifolds §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Link framing (integer framings relative to zero-linking longitudes in S³)

### Link-surgery spectral sequence

Also: Link surgeries spectral sequence; Link surgery spectral sequence.  
The link-surgery spectral sequence is the spectral sequence of the depth-filtered Floer surgery hypercube associated to a framed link. Its first homology page is the direct sum of Floer homologies of the vertex surgeries, its first differential is induced by the two-handle maps, and higher differentials come from the full higher-face operations.

Built on: Completed Heegaard Floer homology; Dehn surgery; Heegaard Floer cobordism map; Hypercube of chain complexes.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Link surgeries spectral sequence (completed minus Floer theory over F₂)

### Linking number

For disjoint oriented null-homologous cycles of complementary linking dimensions in an oriented manifold, the linking number is the signed intersection of one cycle with a bounding chain for the other, when this is independent of the bounding choice. For oriented links K,J in S³ it is the intersection of J with a Seifert surface for K, equivalently half the signed crossing sum between components.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [GeometricTopology §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [GeometricTopology §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Linking number (oriented link components in S³)

### Local Gromov–Witten invariant

Also: Multiple-cover contribution.  
A local Gromov–Witten invariant is the contribution of an isolated compact curve component to the virtual count of maps in a fixed genus and degree. For an embedded super-rigid curve u, it is the pairing of the Euler class of the normal obstruction bundle with the virtual fundamental cycle of stable covers of u’s domain, using rational isotropy weights.

Built on: Euler class of an orbifold vector bundle; Gromov compactification; Gromov–Witten invariant; Obstruction bundle; Super-rigid pseudoholomorphic curve; Virtual fundamental cycle.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Local Gromov–Witten invariant (degree-d covers of an embedded curve in a symplectic six-manifold)

### Logarithmic differential form

Also: Logarithmic differential.  
For a smooth complex variety or manifold with a simple normal-crossings divisor D locally given by z₁⋯z_r=0, Ω¹(log D) is generated over regular or holomorphic functions by dz₁/z₁,…,dz_r/z_r,dz_(r+1),…,dz_n. Its exterior powers define logarithmic forms of higher degree; on a smooth curve Ω¹(log D)=Ω¹(D).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexComparisonPartII §C5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (wider); [CrystallineCohomology §CR.5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (wider); [LogPluricanonicalForms §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogPluricanonicalForms) (narrower).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Logarithmic differential (curves and total families with disjoint marked divisors)

### Lorentzian extension

A C^k Lorentzian extension of (M,g) is a connected manifold of the same dimension with a nondegenerate C^k Lorentzian metric g̃ and a smooth isometric embedding i:M→M̃ whose image is a proper open subset. Here k=0 is allowed and imposes no connection or curvature equation on the added region.

Built on: Isometric embedding; Lorentzian metric.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SemiRiemannianFoundations §Extensions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (wider); [SemiRiemannianFoundations §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (wider); [LorentzianGeometry §Extensions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same).  
Needed by 1 paper (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Continuous Lorentzian extension (continuous extension across a future Cauchy horizon)

### Mapping class group

The mapping class group of an oriented surface with marked points or punctures is the group of orientation-preserving homeomorphisms preserving the marked set, modulo isotopies preserving it. Composition gives the group operation; punctures may be permuted, and any boundary-fixing convention is specified separately.

Built on: Orientation-preserving homeomorphism; Punctured surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MordellLawrenceVenkatesh §5.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (same); [GeometricTopology §1.7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [TeichmullerGeometry §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Mapping class group (closed genus-g surface with n punctures, no boundary)

### Marginally outer trapped surface

Also: MOTS.  
A marginally outer trapped surface is a closed spacelike codimension-two surface with a chosen outgoing future null normal whose expansion vanishes everywhere. Negativity of the incoming expansion is an additional condition, often included when describing a future marginally trapped surface.

Built on: Null expansion; Spacelike submanifold.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [LorentzianGeometry §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry).  
Needed by 1 paper (not checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Marginally outer trapped surface (two-sphere graphs on incoming null hypersurfaces, negative incoming expansion)

### Marginally outer trapped tube

Also: MOTT.  
A marginally outer trapped tube is a hypersurface foliated by closed spacelike codimension-two surfaces whose outgoing future null expansion vanishes. When required, the incoming expansion is negative; the tube need not be spacelike or achronal by definition.

Built on: Marginally outer trapped surface; Null expansion; Spacelike submanifold.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Apparent horizon (two-sphere leaves on an incoming null foliation approaching a singular vertex)

### Maximal geodesic

Also: Maximal affine development of a geodesic.  
An affinely parametrized geodesic is maximal if it has no extension as a geodesic to a strictly larger parameter interval in the same manifold; future maximality refers only to the upper endpoint. With initial parameter zero its future affine lifetime is the supremum of its future interval, and its numerical value depends on the initial tangent’s normalization.

Built on: Levi-Civita connection.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SemiRiemannianFoundations §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Maximal geodesic (future null geodesics used in an incompleteness criterion)

### Maximal globally hyperbolic development

Also: Maximal Cauchy development; MGHD.  
A globally hyperbolic development of gravitational initial data is a solution spacetime containing the initial manifold as a Cauchy hypersurface with the prescribed induced metric, second fundamental form and matter data. It is maximal when every globally hyperbolic development of those data admits a data-preserving isometric embedding into it, with future development defined by restricting to the future side.

Built on: Cauchy hypersurface; Global hyperbolicity; Induced metric; Isometric embedding; Second fundamental form; Vacuum Einstein constraint datum.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [LorentzianGeometry §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry).  
Needed by 1 paper (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Maximal globally hyperbolic development (vacuum data, smooth four-dimensional spacetime)

### Mean curvature flow

A mean curvature flow is a one-parameter family of immersions whose normal velocity equals the unaveraged mean curvature vector. In normal parametrization a Euclidean hypersurface satisfies ∂tF=-Hν with the outward-normal convention; time-dependent tangential reparametrizations do not change the geometric flow.

Built on: Mean curvature.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [RiemannianGeometry §R4.9.6b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry); [HamiltonJacobiAndConservationLaws §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HamiltonJacobiAndConservationLaws).  
Needed by 1 paper (not checked):

- [Sigurd Angenent, Panagiota Daskalopoulos, Natasa Sesum, *Uniqueness of two-convex closed ancient solutions to the mean curvature flow*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.2): as Mean curvature flow (compact embedded hypersurfaces in R^(n+1), n≥2)

### Mean curvature operator on normal graphs

For an oriented reference hypersurface N, the normal-graph mean curvature operator sends a small section uν to the scalar mean curvature of graph_N(u), pulled back to N. Its sign is chosen explicitly; using the negative outward scalar mean curvature gives derivative Δ_N+|A_N|²+Ric(ν,ν) at a minimal reference hypersurface.

Built on: Jacobi operator of a minimal hypersurface; Mean curvature; Normal graph.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [MinimalSurfaces §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (narrower).  
Needed by 1 paper (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Mean curvature operator on normal graphs (Euclidean minimal reference hypersurfaces)

### Mean-convex hypersurface

An oriented hypersurface bounding a region is mean-convex if its scalar mean curvature with the outward-positive sphere convention is nonnegative. Strict mean convexity requires H>0, and a flow is mean-convex when each time slice is.

Built on: Mean curvature.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [RiemannianManifoldsWithConvexBoundary §Examples](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary); [RiemannianManifoldsWithConvexBoundary §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary); [RiemannianManifoldsWithConvexBoundary §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary).  
Needed by 1 paper (not checked):

- [Sigurd Angenent, Panagiota Daskalopoulos, Natasa Sesum, *Uniqueness of two-convex closed ancient solutions to the mean curvature flow*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.2): as Mean-convex hypersurface (noncollapsed ancient hypersurface flows; positive H except the halfspace limit)

### Mechanical entropy pair for isentropic Euler

Also: Mechanical entropy pair; Mechanical energy-energy flux pair.  
For a barotropic pressure p(ρ), choose specific internal energy e with e′(ρ)=p(ρ)/ρ² and define η=ρ|v|²/2+ρe(ρ) and q=(η+p)v. This energy and flux form the mechanical entropy pair; adding a constant to e adds a conserved multiple of mass.

Built on: Isentropic Euler equation; Specific enthalpy.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Mechanical entropy pair (p=k₀ρ^γ, e=k₀ρ^(γ-1)/(γ-1))

### Menger curvature

For three distinct noncollinear points x,y,z in Euclidean space, Menger curvature is the reciprocal of their circumradius, equivalently 4 times their triangle area divided by |x-y||y-z||z-x|. It is set to zero for collinear or repeated points.

Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Menger curvature (curvature integrals of rectifiable curves)

### Min-max minimal hypersurface

A min-max minimal hypersurface is the smooth minimal support, with positive integer multiplicities, of a stationary integral varifold arising as a critical varifold limit of slices of a minimizing sequence of sweepout families. The slice masses approach the corresponding min-max width; merely having that numerical area is not sufficient.

Built on: Cohomological sweepout; Integral varifold; Minimal hypersurface; Stationary varifold; Volume spectrum.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Min-max minimal hypersurface (volume-spectrum realization in a closed manifold)

### Minimal disk

A minimal disk is a minimal immersed surface with disk topology; embeddedness, properness, and whether a boundary circle is included must be specified. In the asymptotic Plateau setting it is usually a properly embedded surface homeomorphic to the open disk with prescribed ideal boundary.

Built on: Asymptotic boundary; Minimal surface.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [MinimalSurfaces §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces).  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Minimal disk (embedded hyperbolic disk with quasicircle boundary and finite extrinsic curvature)

### Minimal surface

A minimal surface is a two-dimensional immersion into a Riemannian manifold with zero mean curvature vector. The definition allows arbitrary codimension; embedding, properness and area minimization are additional requirements.

Built on: Mean curvature.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RiemannianGeometry §R5a.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (wider); [MinimalSurfaces §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (wider).  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Minimal surface (properly embedded surfaces in hyperbolic space)

### Mixed Heegaard Floer cobordism map

Also: Mixed cobordism map.  
For a Spinᶜ cobordism with b₂⁺>1 and an admissible cut, the mixed map from HF^- of the incoming boundary to HF⁺ of the outgoing boundary is formed from the first minus map, the inverse connecting isomorphism between reduced groups, and the second plus map. The factorization through reduced homology and the grading shift of the connecting morphism are part of this construction.

Built on: Admissible cut in Heegaard Floer theory; Heegaard Floer cobordism map; Reduced Heegaard Floer homology.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Mixed cobordism map (twice-punctured closed four-manifold, S³ at both ends)

### Moduli space of pseudoholomorphic curves

For an almost complex target (M,J), the genus-g, m-marked moduli space in class A consists of J-holomorphic maps from closed connected Riemann surfaces with m ordered distinct marked points, modulo biholomorphisms preserving the markings and map. Its smooth-curve topology is C∞ convergence after appropriate reparametrization, with stability imposed when a finite-automorphism moduli problem is required.

Built on: Genus of a surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower); [AnalyticStableMaps §2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower); [AnalyticStableMaps §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower); [AnalyticStableMaps §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Moduli space of pseudoholomorphic curves (closed curves with variable domain complex structure)

### Monodromy group of a covering

Also: Covering monodromy group.  
For a connected degree-d covering X→Y, its monodromy group is the image of π₁(Y) in the permutation group of a fibre. Equivalently it is π₁(Y) modulo the normal core of the subgroup defining the covering; a branched covering uses the complement of the branch values.

Built on: Branched covering of surfaces.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [BelyiMaps §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (narrower); [BelyiMaps §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (narrower); [NoncongruenceModularForms §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncongruenceModularForms) (narrower); [GroupActionsOnRiemannSurfaces §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroupActionsOnRiemannSurfaces) (narrower).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Monodromy group (finite holomorphic covers after deleting precisely the critical values)

### Multiple cover of a pseudoholomorphic curve

Also: Multiple cover.  
A pseudoholomorphic map ũ is a d-fold cover of u if ũ=u∘φ for a degree-d holomorphic map of their connected closed Riemann-surface domains. A multiple cover has d≥2, although statements about all covers may include degree one and branched maps.

Built on: Branched covering of surfaces.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §2.24](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [HeegaardFloer §4.6b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Multiple cover (all positive-degree closed covers in super-rigidity)

### Multiresolution family

Also: Multiresolution covering.  
A multiresolution family on a metric space X is a collection of subsets with constants N<∞ and M>1 such that, at each relevant scale r>0, the members with diameter between r and Mr cover X, and every bounded positive-diameter set meets at most N members with diameters comparable to its own within the factor M. Every positive finite-diameter subset of X must also be contained in a member of diameter at most M times its own; on bounded X the scales are restricted to r≤diam(X).

Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Multiresolution family (subarc families on chord-arc curves; scales up to total diameter)

### Möbius energy of a curve

Also: Möbius energy; O’Hara energy E^(2).  
For a rectifiable simple closed curve γ, its Möbius energy is the extended integral ∫_(γ×γ)(|x-y|⁻²-d_int(x,y)⁻²)ds_x ds_y. The intrinsic distance is the shorter arclength distance, and the diagonal may be assigned value zero since it has product arclength measure zero.

Built on: Intrinsic length distance.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Möbius energy (rectifiable Jordan curves, finiteness without an extra chord-arc hypothesis)

### Naked singularity

A singular boundary endpoint is locally naked if a future-directed causal curve from it enters a regular spacetime region, understood through a specified boundary or limiting description. Global nakedness strengthens visibility to a designated distant observer or future null infinity, and therefore requires the corresponding global spacetime structure.

Built on: Causal curve; Spacetime.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Naked singularity (local visibility of the central r=0 background vertex)

### Noncollapsed mean-convex hypersurface

Also: Noncollapsed hypersurface; α-noncollapsed hypersurface; Andrews noncollapsing condition.  
For α>0, a smooth mean-convex boundary with H>0 is α-noncollapsed if at each point there are interior and exterior tangent balls of radii at least α/H contained on the respective sides. A flow is noncollapsed if one positive α works at every point and time; the flat halfspace is admitted as the zero-curvature limiting model.

Built on: Mean curvature; Mean-convex hypersurface.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Sigurd Angenent, Panagiota Daskalopoulos, Natasa Sesum, *Uniqueness of two-convex closed ancient solutions to the mean curvature flow*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.2): as Noncollapsed hypersurface (compact ancient Euclidean flows, uniform α for all past times)

### Normal Cauchy–Riemann operator

For a nonconstant J-holomorphic curve u, its normal Cauchy–Riemann operator is the operator induced by D_u on the quotient u*TM/T_u. Using a chosen generalized normal complement N_u it is π_N∘D_u restricted to Γ(N_u), with real kernel and cokernel and the same normalization as D_u.

Built on: Generalized normal bundle of a pseudoholomorphic curve; Linearized Cauchy–Riemann operator; Real Cauchy–Riemann operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [TaubesGromov §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TaubesGromov) (narrower).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Normal Cauchy–Riemann operator (closed curves and all positive-degree covers)

### Null second fundamental form

Also: Null extrinsic curvature; Null deformation form.  
For a spacelike submanifold S and a chosen null normal L, its null second fundamental form is χ_L(X,Y)=g(∇_X L,Y) for tangent X,Y. It is symmetric and equals -g(II(X,Y),L); for a deformation of cuts along L it is half the Lie derivative of their induced metric.

Built on: Induced metric; Levi-Civita connection; Lie derivative; Second fundamental form; Spacelike submanifold.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [LorentzianGeometry §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (narrower); [LorentzianGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Null second fundamental form (outgoing and incoming forms on spacelike two-spheres)

### Obstruction bundle

Also: Normal obstruction bundle.  
For a family of Fredholm deformation operators whose cokernels have constant dimension and glue compatibly, the obstruction bundle has fibre coker D at each parameter. In an orbifold moduli problem it is an orbibundle, and its extension across nodal strata requires the specified matching and gluing structure.

Built on: Normal Cauchy–Riemann operator; Orbifold vector bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [GromovWittenTheory §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (narrower); [GromovWittenTheory §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (narrower).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Obstruction bundle (normal operators over stable covers of a super-rigid curve in dimension six)

### Orbifold vector bundle

Also: Orbibundle.  
An orbifold vector bundle is given on each orbifold chart by a vector bundle with a compatible action of the chart’s finite group that is linear on fibres. Equivariant transition maps identify these bundles under chart changes, and an orientation requires all these actions and maps to preserve fibre orientations.

Built on: Oriented orbifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Orbifolds §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (same).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Orbibundle (real oriented cokernel bundles over stable-cover moduli)

### Orientation-preserving homeomorphism

A homeomorphism between oriented topological manifolds preserves orientation if its induced maps on local top-dimensional homology carry the chosen orientation generators to the chosen generators. Conditions of preserving a marked set or fixing individual markings are imposed separately.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [GeometricTopology §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Orientation-preserving homeomorphism (oriented punctured surfaces with the puncture set preserved)

### Oriented orbifold

An oriented smooth orbifold is a space presented by compatible charts U/G with finite smooth group actions, together with chart orientations preserved by the groups and changes of charts. Ineffective finite actions may be allowed and retained as isotropy data, affecting integration weights even when the underlying quotient space is unchanged.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Orbifolds §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (same); [Orbifolds §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (narrower); [Orbifolds §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (narrower); [Orbifolds §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (same).  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Oriented orbifold (stable-map moduli with possibly ineffective finite isotropy)

### Outer action on representation classes

An outer automorphism class [α] of a group G acts on conjugacy classes of representations by [ρ]↦[ρ∘α⁻¹] for a left action. Inner changes of α alter ρ only by conjugacy, so a group acting on G through Out(G) acts on its representation classes.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SurfaceGroupCharacterVarieties §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (same); [SurfaceGroupCharacterVarieties §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (narrower); [SurfaceGroupCharacterVarieties §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (narrower).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Outer action on representation classes (mapping class and arithmetic Galois actions on surface-group representations)

### Ozsváth–Szabó four-manifold invariant

Also: Ozsváth–Szabó mixed invariant; Heegaard Floer four-manifold invariant.  
For a closed oriented smooth four-manifold X with b₂⁺>1 and Spinᶜ structure s, the Ozsváth–Szabó invariant is obtained by evaluating its mixed Heegaard Floer cobordism map with the prescribed U and exterior-homology insertions. In the scalar F₂ convention set d(s)=(c₁(s)²-2χ(X)-3σ(X))/4 and take the coefficient of the degree-zero generator in U^(d(s)/2)F_mix(Θ⁻) when d(s) is nonnegative and even, and zero otherwise.

Built on: Euler characteristic; First Chern class; Heegaard Floer grading; Intersection form; Mixed Heegaard Floer cobordism map; Positive index of the intersection form; Spinᶜ structure.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Ozsváth–Szabó mixed invariant (scalar mod-two invariant without H₁ insertions)

### Parabolic rescaling

Also: Parabolic dilation.  
A parabolic rescaling transforms space by x↦a+λRx and time by t↦b+λ²t, where λ>0 and R is orthogonal. For a geometric flow this gives M̃_t=a+λR M_((t-b)/λ²), on the transformed time interval.

Built on: Mean curvature flow.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [RicciFlow §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (narrower).  
Needed by 1 paper (not checked):

- [Sigurd Angenent, Panagiota Daskalopoulos, Natasa Sesum, *Uniqueness of two-convex closed ancient solutions to the mean curvature flow*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.2): as Parabolic rescaling (mean curvature flow modulo scale, rigid motion and time shift)

### Piecewise smooth solution

Also: Piecewise C^N solution.  
A piecewise C^k solution of a PDE is a field satisfying the equation classically in each region of a specified decomposition and extending with C^k regularity from each side to the indicated interfaces. Matching conditions, continuity across interfaces and the distributional equation are additional requirements determined by the PDE and chosen solution class.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [HamiltonJacobiAndConservationLaws §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HamiltonJacobiAndConservationLaws); [HamiltonJacobiAndConservationLaws §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HamiltonJacobiAndConservationLaws); [HamiltonJacobiAndConservationLaws §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HamiltonJacobiAndConservationLaws).  
Needed by 1 paper (not checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Piecewise smooth solution (continuous Euler solution, finitely many characteristic fronts, jumps in first derivatives)

### Polyhedral chain

A polyhedral k-chain is a finite linear combination of oriented k-dimensional polyhedra or simplices with coefficients in a specified abelian group, modulo subdivision and orientation relations. Its boundary is the signed sum of oriented faces, and locally finite chains are defined by requiring finite contributions on compact subsets.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [GeometricCurrents §G4a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents).  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Polyhedral chain (integer or mod-two chains completed in a flat norm)
