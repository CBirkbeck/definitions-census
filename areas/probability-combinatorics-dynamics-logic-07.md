# Probability, combinatorics, dynamics & logic: definitions 601 to 700 of 1232

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Haar-distributed random matrix

Also: Haar unitary random matrix; CUE matrix; Haar orthogonal random matrix.  
A Haar-distributed random matrix from a compact matrix group G, such as the unitary group U_n or the orthogonal group O_n, is a G-valued random variable whose law is the Haar probability measure of G, the unique Borel probability measure invariant under left (equivalently right) multiplication. For U_n its law is the circular unitary ensemble.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [FreeProbability §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeProbability) (narrower).  
Needed by 1 paper (not checked):

- [Charles Bordenave, Benoît Collins, *Strong asymptotic freeness for independent uniform variables on compact groups associated to nontrivial representations*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01259-z): as Haar-distributed random unitary matrix (U_n and O_n; d independent copies for each n)

### Hadamard power

Also: Coefficientwise power; Entrywise power.  
For a polynomial with nonnegative coefficients c_S and a real exponent α ≥ 0, the Hadamard power replaces each positive coefficient c_S by c_S^α and keeps zero coefficients zero, so the support is preserved and α = 0 gives the indicator polynomial of the support. The same entrywise operation on matrices is the Hadamard (Schur) power.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HadamardProductsAndDFiniteSeries, after §1.1.  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Coefficientwise power (polynomial coefficients, 0≤α≤1)

### Half-plane capacity

Also: hcap; half-plane capacity of a hull.  
For a compact ℍ-hull A there is a unique conformal map g_A:ℍ∖A→ℍ with g_A(z)−z→0 as z→∞ (hydrodynamic normalisation). Its expansion g_A(z)=z+hcap(A)/z+O(|z|^{−2}) at ∞ defines the half-plane capacity hcap(A)≥0. Equivalently, hcap(A)=lim_{y→∞}y·E^{iy}[Im B_τ] for complex Brownian motion B stopped on leaving ℍ∖A.

Built on: Compact H-hull.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ConformalMapping, after §3.1.  
Needed by 1 paper (not checked):

- [Konstantinos Kavvadias, Jason Miller, Lukas Schoug, *Conformal removability of non-simple Schramm-Loewner evolutions*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01427-3): as Half-plane capacity (general)

### Hall inner product

Also: Hall scalar product; Standard scalar product on Λ.  
The Hall inner product is the symmetric bilinear form on Λ with ⟨h_λ, m_μ⟩ = δ_{λμ}; equivalently the Schur functions form an orthonormal basis, or ⟨p_λ, p_μ⟩ = z_λ δ_{λμ} with z_λ = ∏_i i^{m_i} m_i! when λ has m_i parts equal to i.

Built on: Ring of symmetric functions; Schur function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchurWeyl §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SchurWeyl) (wider); [SchurWeyl §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SchurWeyl) (narrower).  
Needed by 1 paper (not checked):

- [J. Blasiak, M. Haiman, J. Morse, A. Pun, G. Seelinger, *Dens, nests and the Loehr-Warrington conjecture*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1057): as Hall inner product (over ℚ(q, t), Schur functions orthonormal)

### Hall–Paige condition

Also: ΣG = 0 in G^ab; Product of all elements in the commutator subgroup.  
A finite group G satisfies the Hall–Paige condition if the product of all its elements, in some (equivalently any) order, lies in the commutator subgroup G′, i.e. Σ_{g∈G} g = 0 in the abelianization. Classically this is equivalent to the Sylow 2-subgroups being trivial or non-cyclic, and by the Hall–Paige conjecture (now a theorem) to G having a complete mapping.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FiniteGroupInvariants, after §4.2.  
Needed by 1 paper (not checked):

- [Alp Müyesser, Alexey Pokrovskiy, *A random Hall-Paige conjecture*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01328-x): as Hall–Paige condition (general; for abelian G it says Σ_{x∈G} x = 0)

### Hamming ball

Also: Hamming ball indicator; Symmetric threshold function; α-Hamming ball.  
In {0,1}ⁿ (or Σⁿ) with the Hamming distance d_H, the Hamming ball of radius r about x is {y : d_H(x, y) ≤ r}. The ball of radius n − t about the all-ones vector is {y : Σ y_i ≥ t}, whose indicator is a symmetric threshold function; on the p-biased cube the α-Hamming ball is the ball of this form whose μ_p-measure is closest to α.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [BoundsOnCodes §1.1 Hamming balls](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BoundsOnCodes); [HopfieldNetworks §4.2 Retrieval in a Hamming ball](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HopfieldNetworks).  
Status of the work: planned for BooleanFunctionAnalysis, after §5.3.  
Needed by 1 paper (not checked):

- [Peter Keevash, Noam Lifshitz, Eoin Long, Dor Minzer, *Hypercontractivity for global functions and sharp thresholds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1027): as Hamming ball (balls about the all-ones vector with p-biased measure closest to α)

### Hard-core model

Also: Hard-core lattice gas; Hardcore distribution; Independent-set model.  
For a finite graph G and fugacity λ > 0, the hard-core model is the probability measure on independent sets I of G with μ(I) = λ^{|I|}/Z_G(λ), where Z_G(λ) = Σ_J λ^{|J|} over independent sets J is the independence polynomial. Vertex-dependent fugacities and infinite-volume Gibbs measures on infinite graphs are the standard extensions; via occupation variables it is a spin system on {0,1}^V or {−1,+1}^V.

Built on: Partition function; Gibbs measure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MarkovChainsAndRenewal §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovChainsAndRenewal) (same).  
Needed by 1 paper (not checked):

- [Yuansi Chen, Ronen Eldan, *Localization schemes: A framework for proving mixing bounds for Markov chains*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0063): as Hard-core model (finite graphs, uniform fugacity, also in the ±1 occupied-spin encoding)

### Harmonic measure

Also: harmonic measure of a domain; ω(z,·,U); harmonic measure seen from z.  
For a domain U in the Riemann sphere with non-polar complement and z∈U, the harmonic measure ω(z,·,U) is the unique Borel probability measure on ∂U such that, for every continuous φ on ∂U, the Perron solution of the Dirichlet problem with boundary values φ takes the value ∫φ dω(z,·,U) at z; equivalently it is the exit distribution of Brownian motion started at z. Its null sets do not depend on z (Harnack's inequality).

Built on: Logarithmic capacity.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [StochasticCalculus §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StochasticCalculus) (narrower).  
Needed by 1 paper (not checked):

- [David Martí-Pete, Lasse Rempe, James Waterman, *Eremenko’s conjecture, wandering Lakes of Wada, and maverick points*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1049): as Harmonic measure (domains in ℂ or Ĉ; boundary sets of harmonic measure zero)

### Harmonic quadruple

Also: Harmonic conjugates; Harmonic division; Cross-ratio −1.  
Four distinct points a, b, c, d of a projective line (or four concurrent lines of a pencil) form a harmonic quadruple if their cross-ratio (a, b; c, d) is −1; equivalently the projective involution fixing c and d interchanges a and b.

Built on: Projective involution.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [K3BlochGroups §3.2 The projective cross-ratio](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3BlochGroups).  
Status of the work: planned for ProjectiveConfigurationTheorems, after §1.3.  
Needed by 1 paper (not checked):

- [Alexey Glutsyuk, *On rationally integrable planar dual and projective billiards*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01422-8): as Harmonic quadruple (lines through a point Q, ordered (T_QC, N(Q), a, b))

### Harmonious group

Also: Harmonious ordering.  
A harmonious ordering of a finite group G of order n is an ordering a₁, …, a_n of its elements such that the n products a₁a₂, a₂a₃, …, a_{n−1}a_n, a_na₁ are pairwise distinct (hence again run through G); G is harmonious if it has one.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SteinerTripleSystemsAndQuasigroups, after §2.3.  
Needed by 1 paper (not checked):

- [Alp Müyesser, Alexey Pokrovskiy, *A random Hall-Paige conjecture*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01328-x): as Harmonious group (general)

### Heat semigroup

Also: heat flow; e^{tΔ}; heat kernel semigroup.  
On ℝ^d or on the torus T^d the heat semigroup is P_t=e^{tΔ}, t≥0, acting by convolution with the Gaussian heat kernel (periodised on T^d), equivalently by the Fourier multiplier e^{−4π²t|k|²} for Fourier series in e^{2πik·x}. For t>0 it maps distributions to smooth functions, and u(t)=P_tX solves ∂_tu=Δu with u(0)=X.

Built on: Distribution on a torus.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [PDE §6.3 The heat semigroup and its generator (F26)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (narrower).  
Status of the work: defined in PDE §6.3.  
Needed by 1 paper (not checked):

- [Ajay Chandra, Ilya Chevyrev, Martin Hairer, Hao Shen, *Stochastic quantisation of Yang–Mills–Higgs in 3D*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01264-2): as Heat semigroup on the torus (T³, acting on (vector-valued) distributions)

### Height of a tuple of algebraic numbers

Also: coordinatewise height; maximum coordinate height; H(x)=max H(x_i).  
For x=(x₁,…,x_n) with algebraic coordinates, the coordinatewise (multiplicative) height is H(x)=max_i H(x_i), where H is the absolute multiplicative Weil height of an algebraic number; the empty tuple has height 1. It differs from the height of the projective point [1:x₁:…:x_n], which lies between H(x) and H(x)ⁿ.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LogicAndDefinabilityInNumberTheory §6.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (same).  
Needed by 1 paper (not checked):

- [Gal Binyamini, Dmitry Novikov, Benny Zak, *Wilkie’s conjecture for Pfaffian structures*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.5): as Coordinatewise height (real algebraic tuples, maximum of coordinate heights)

### Heilbronn triangle function

Also: Heilbronn's triangle problem; Δ(n).  
For n ≥ 3, Δ(n) is the supremum, over all configurations of n points in the unit square [0,1]², of the minimum area of a triangle formed by three of the points; equivalently the least Δ such that every such configuration contains three points spanning a triangle of area at most Δ.

Built on: Area of a triangle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for IncidenceGeometryAndTheCrossingLemma, after §2.4.  
Needed by 1 paper (not checked):

- [Alex Cohen, Cosmin Pohoata, Dmitrii Zakharov, *Lower bounds for incidences*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01331-2): as Heilbronn triangle function (unit square)

### Herman curve

Also: Herman quasicircle.  
For a rational map f, a Herman curve is a forward-invariant Jordan curve H⊆ℂP¹ on which f is topologically conjugate to an irrational rigid rotation of the circle, and which is not contained in the closure of any rotation domain; its rotation number is that of f|_H. A Herman quasicircle is a Herman curve that is a quasicircle.

Built on: Rational map; Rotation domain; Rotation number; Quasicircle; Interior of a Jordan curve.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ArithmeticDynamics, after §2.18.  
Needed by 1 paper (not checked):

- [Willie Rush Lim, *A priori bounds and degeneration of Herman rings with bounded type rotation number*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01369-2): as Herman curve (general; also the quasicircle case)

### Heteroclinic orbit

Also: connecting orbit; heteroclinic connection; heteroclinic point.  
For hyperbolic invariant sets Λ₁≠Λ₂ (e.g. hyperbolic periodic orbits) of a diffeomorphism or flow, a heteroclinic orbit from Λ₁ to Λ₂ is a full orbit contained in W^u(Λ₁)∩W^s(Λ₂), i.e. accumulating on Λ₁ in backward time and on Λ₂ in forward time. It is transverse if W^u(Λ₁) and W^s(Λ₂) meet transversely along it; for Λ₁=Λ₂ one speaks of a homoclinic orbit.

Built on: Stable manifold; Hyperbolic periodic orbit; Transverse intersection.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MorseNovikov §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseNovikov).  
Status of the work: planned for HyperbolicDynamicsAndThermodynamicFormalism, after §8.3.  
Needed by 1 paper (not checked):

- [Dongchen Li, Dmitry Turaev, *Persistence of heterodimensional cycles*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01255-3): as Heteroclinic orbit (orbits in W^u(L_i)∩W^s(L_j) between hyperbolic periodic orbits of flows and diffeomorphisms)

### Higgs field

Also: section of the associated vector bundle; matter field; Yang–Mills–Higgs configuration.  
Given a principal G-bundle P→M and an orthogonal representation ρ:G→O(V), a Higgs field is a section Φ of the associated vector bundle P×_ρV; on a trivial bundle it is a map Φ:M→V. A (Yang–Mills–)Higgs configuration is a pair (A,Φ) of a connection and a Higgs field.

Built on: Connection on a principal bundle; Orthogonal representation of a Lie group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SmoothBundlesConnections §B2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (wider); [TaubesGromov §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TaubesGromov) (narrower).  
Needed by 1 paper (not checked):

- [Ajay Chandra, Ilya Chevyrev, Martin Hairer, Hao Shen, *Stochastic quantisation of Yang–Mills–Higgs in 3D*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01264-2): as Higgs field (trivial bundle over T³: Φ:T³→V, smooth or distributional; configurations X=(A,Φ) with values in E=𝔤³⊕V)

### Highest weight crystal

Also: B(Λ); crystal of the highest weight module.  
For a dominant integral weight Λ, the highest weight crystal B(Λ) is the seminormal crystal of the crystal basis of V(Λ), with distinguished element u_Λ of weight Λ, the unique element killed by all e_i; every element has the form f_{i₁}⋯f_{i_m}u_Λ. A U_q(𝔤)-crystal is a crystal isomorphic to a disjoint union of such B(Λ).

Built on: Crystal basis.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [KacMoodyPartII §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoodyPartII) (same).  
Needed by 1 paper (not checked):

- [Jonah Blasiak, Jennifer Morse, Anna Pun, *Demazure crystals and the Schur positivity of Catalan functions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01237-5): as Highest weight crystal (affine type A; U_q(𝔤)-crystals as disjoint unions of B(Λ))

### Hilbert polynomial

Also: Affine Hilbert polynomial; Hilbert–Samuel-type polynomial.  
For a finitely generated graded module M over k[x₀,…,x_n], e.g. the homogeneous coordinate ring of a projective scheme, the Hilbert polynomial is the unique P ∈ ℚ[t] with P(m) = dim_k M_m for all m ≫ 0. For an affine variety Q ⊆ 𝔸^s the affine Hilbert polynomial is the unique P with P(m) = dim_k F_m k[Q] for m ≫ 0, F_m being the image of polynomials of degree ≤ m. It equals the Hilbert polynomial of the projective closure, has degree dim Q, and leading coefficient deg Q/(dim Q)!.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AlgebraicModuliForArithmeticGeometry §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower); [GroebnerGeometry §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroebnerGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Hilbert polynomial (affine cumulative convention over ℂ)

### Holomorphic branched covering

Also: proper holomorphic map; branched covering of Riemann surfaces; ramified covering.  
A holomorphic branched covering between Riemann surfaces, e.g. planar domains, is a proper nonconstant holomorphic map f:U→V; for connected V it is surjective. Near each point it has the local form z↦z^m in suitable charts (m the local degree), its fibres are finite, and the degree ∑_{z∈f⁻¹(w)}m_z is the same for all w∈V. It is branched only at the ramification points (local degree above one) and is an unbranched covering off their images.

Built on: Ramification point.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FuchsianOrbifolds §5.2 Degree theory of finite holomorphic maps](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifolds); [BelyiMaps §8.3 Finiteness and the degree](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps).  
Status of the work: planned for FuchsianOrbifolds, after §5.2.  
Needed by 1 paper (not checked):

- [Willie Rush Lim, *A priori bounds and degeneration of Herman rings with bounded type rotation number*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01369-2): as Holomorphic branched covering (pointed planar disks, typically branched only at 0)

### Holomorphic fibration

Also: Fibration with connected fibres.  
A holomorphic fibration is a surjective holomorphic map between complex manifolds (or spaces) with connected fibres. Many authors also require it to be proper, or a submersion; a proper surjective holomorphic submersion is a smooth fibre bundle by Ehresmann's theorem.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexComparisonPartII, after §C5.2.  
Needed by 1 paper (not checked):

- [Aurélien Alvarez, Bertrand Deroin, *Stabilité structurelle du feuilletage de Jouanolou de degré 2*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00153-x): as Holomorphic fibration (no properness; its fibres are the leaves in the Fatou set)

### Holomorphic half-order differential

Also: holomorphic spinor; half-differential; h_δ.  
A holomorphic half-order differential on a Riemann surface is a holomorphic section of a square root L of the canonical bundle (L⊗L≅K), written locally h(z)√dz, whose square is a holomorphic differential. For a nonsingular odd half-integer characteristic δ, h_δ is a square root of Σ_k ∂_(z_k)θ[δ](0)ω_k, a holomorphic differential with only double zeros.

Built on: Meromorphic differential; Theta function with half-integer characteristic; Normalized basis of holomorphic differentials.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexCurveModuli, after §0.2.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Holomorphic spinor (h_δ for a nonsingular odd characteristic)

### Homeomorphism group

Also: Homeo(X); group of self-homeomorphisms.  
The homeomorphism group Homeo(X) of a topological space X is the group of all self-homeomorphisms under composition. For compact Hausdorff X it is a topological group with the compact-open topology, generated by the sets {h: h(K)⊆U} with K compact and U open; for compact metric X this is the topology of uniform convergence and Homeo(X) is Polish.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SurfaceGroupCharacterVarieties §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (wider).  
Needed by 1 paper (not checked):

- [Gianluca Basso, Alessandro Codenotti, Andrea Vaccaro, *Surfaces and other Peano continua with no generic chains*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0010): as Homeomorphism group (Peano continua and compact surfaces, compact-open topology)

### Homoclinic class

Also: Topological homoclinic class.  
The homoclinic class H(O) of a hyperbolic saddle periodic orbit O of a diffeomorphism is the closure of the union of hyperbolic periodic orbits homoclinically related to O. Equivalently it is the closure of transverse homoclinic intersections of the stable and unstable manifolds of O, with the orbit itself included.

Built on: Diffeomorphism; Homoclinic relation; Hyperbolic periodic orbit.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HyperbolicDynamicsAndThermodynamicFormalism, after §8.5.  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Homoclinic class (compact invariant classes of surface saddle orbits)

### Homogeneous anisotropic Sobolev space

Also: anisotropic homogeneous Sobolev norm; parabolic homogeneous Sobolev space; Cameron–Martin-type norm.  
For an anisotropic scaling of ℝ^n and a positive symbol |k|_s homogeneous of degree one for it (e.g. |k|_s=(k₁⁴+k₂²)^{1/4} for the parabolic scaling on ℝ²), the homogeneous anisotropic Sobolev space Ḣ^σ is the completion of test functions under ‖h‖_{Ḣ^σ}=‖|k|_s^σĥ‖_{L²}. No inhomogeneous term 1+|k|_s is added, so low frequencies are weighted homogeneously; Ḣ^{−σ} is its dual through the L² pairing.

Built on: Tempered distribution.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [YangMillsConnectionsAndCaloricGauge §8.1 Homogeneous spaces and frequency envelopes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge) (narrower).  
Status of the work: planned for PDE, after §1.3.  
Needed by 1 paper (not checked):

- [Pablo Linares, Felix Otto, Markus Tempelmayr, Pavlos Tsatsoulis, *A diagram-free approach to the stochastic estimates in regularity structures*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01275-z): as Anisotropic homogeneous Sobolev norm (ℝ² with L=∂₁⁴−∂₂², ‖h‖_H=‖L^{(α−1/2)/4}h‖_{L²} (σ=α−1/2) and dual norm ‖L^{(1/2−α)/4}f‖_{L²})

### Homogeneous probability measure

Also: algebraic measure; homogeneous measure; μ_{Lx}.  
On G/Γ, Γ a lattice in a Lie group G, a homogeneous probability measure is the unique L-invariant probability μ_(Lx) supported on a periodic orbit Lx of a closed subgroup L. By Ratner’s theorems the ergodic invariant measures of unipotent flows, and the limit distributions of unipotent orbits, are of this form.

Built on: Periodic orbit in a homogeneous space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower); [AdelicAlgebraicGroups §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower).  
Needed by 1 paper (not checked):

- [Michael Bersudsky, Nimish A. Shah, Hao Xing, *Equidistribution of polynomially bounded o-minimal curves in homogeneous spaces*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0033): as Homogeneous probability measure (measures on closures of hull orbits)

### Homogeneous vector bundle

Also: associated vector bundle; G×^B N; L(N); induced bundle.  
For an algebraic group G, a closed subgroup H (e.g. a Borel subgroup B) and a finite-dimensional algebraic H-module N, the homogeneous vector bundle G×^H N→G/H is the quotient of G×N by (g,n)∼(gh,h⁻¹n). It is a G-equivariant vector bundle whose sheaf of sections ℒ(N) is a G-linearised locally free sheaf, and it may be restricted to H-stable subvarieties such as Schubert varieties.

Built on: Flag variety; Equivariant vector bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicBundles §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicBundles) (wider); [AutomorphicBundles §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicBundles) (narrower); [SchubertGeometry §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchubertGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Jonah Blasiak, Jennifer Morse, Anna Pun, *Demazure crystals and the Schur positivity of Catalan functions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01237-5): as Homogeneous vector bundle (G=GL_ℓ, H=B, restricted to Schubert varieties X_w)

### Homomorphism density

Also: Homomorphism count; t(H,W); Weighted homomorphism count.  
For an r-uniform hypergraph H and a symmetric array W: [n]^r → ℝ (e.g. an adjacency tensor or weighted hypergraph), hom(H,W) = Σ_{φ: V(H)→[n]} ∏_{e∈E(H)} W(φ(e)) and t(H,W) = hom(H,W)/n^{v(H)}. For a hypergraph G, t(H,G) is the probability that a uniformly random map V(H) → V(G) is a homomorphism. The definition extends to graphons and hypergraphons by integration.

Built on: Hypergraph homomorphism; Adjacency tensor of a hypergraph.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [Regularity §0.3 Homomorphism and injective densities of uniform hypergraphs](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Regularity) (narrower).  
Status of the work: planned for Regularity, after §0.3.  
Needed by 1 paper (not checked):

- [Nicholas A. Cook, Amir Dembo, Huy Tuan Pham, *Regularity method and large deviation principles for the Erdős–Rényi hypergraph*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0029): as Homomorphism density (r-graphs into symmetric diagonal-vanishing arrays; also the normalised t_p = t/p^{e(H)})

### Honeycomb lattice

Also: hexagonal lattice; hexagonal graph.  
The honeycomb lattice is the 3-regular bipartite plane graph whose faces are regular hexagons; it is the planar dual of the triangular lattice. Its perfect matchings correspond to lozenge tilings.

Built on: Triangular lattice; Planar dual graph; Plane graph.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same).  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Honeycomb lattice (with three families of oriented train tracks, up to linear change of coordinates)

### Horocycle flow on a stratum

Also: U-action; unipotent flow u_s; horocycle flow.  
The horocycle flow on a stratum is the action of the unipotent subgroup u_s=[[1,s],[0,1]] (s∈ℝ) of SL(2,ℝ). In period coordinates it sends hol^(x) to hol^(x)+s·hol^(y) and fixes hol^(y). The horocycle orbit of q is {u_s q: s∈ℝ}.

Built on: SL(2,ℝ)-action on a stratum.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: translation surfaces, strata and Teichmüller dynamics.  
Needed by 1 paper (not checked):

- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Horocycle flow on a stratum (orbits and orbit closures in strata)

### Horospherical subgroup

Also: unstable horospherical subgroup; expanding horospherical subgroup; H⁺(a); stable horospherical subgroup H⁻(a).  
For an element a of a topological group G, the unstable (expanding) horospherical subgroup is H⁺(a)={g∈G: a⁻ᵏgaᵏ→e as k→+∞}, and the stable one H⁻(a) is defined with k→−∞. For a=diag(eⁿI_m,e^{−m}I_n) in SL_{m+n}(ℝ), H⁺(a) is the group of block unipotent matrices [[I_m,A],[0,I_n]], A∈M_{m×n}(ℝ).

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Needed by 1 paper (not checked):

- [Wooyeon Kim, *Effective equidistribution of expanding translates in the space of affine lattices*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2024-0001): as Unstable horospherical subgroup (a=diag(eⁿI_m,e^{−m}I_n); embedded in ASL_d with zero translation)

### Host–Kra factor

Also: Z_s(T); s-step nilfactor; characteristic nilfactor.  
For s≥0, the Host–Kra factor Z_s(T) of a measure-preserving system is the factor such that E(f|Z_s)=0 iff |||f|||_{s+1}=0 for f∈L^∞; it exists and is unique mod null sets. Z₀ is the invariant factor, Z₁ is the Kronecker factor for ergodic T, and for ergodic T, Z_s is an inverse limit of s-step nilsystems (Host–Kra structure theorem).

Built on: Host–Kra seminorm; Factor of a measure-preserving system.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ClassicalErgodicTheory, after §2.5.  
Needed by 1 paper (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Host–Kra factor (non-ergodic version; Z_s uses the seminorm of index s+1)

### Host–Kra seminorm

Also: Gowers–Host–Kra seminorm; ergodic uniformity seminorm; |||·|||_s.  
For a measure-preserving transformation T and f∈L^∞, |||f|||₁=‖E(f|ℐ(T))‖_{L²} with ℐ(T) the invariant σ-algebra, and recursively |||f|||_{s+1}^{2^{s+1}}=lim_{H→∞}(1/H)∑_{h=1}^H|||f·(f̄∘T^h)|||_s^{2^s}; the limits exist and define seminorms, without ergodicity assumptions. Equivalent formulations use the cube measures μ^{[s]}.

Built on: Factor of a measure-preserving system.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GowersUniformityNorms §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GowersUniformityNorms) (narrower).  
Status of the work: planned for ClassicalErgodicTheory, after §2.5.  
Needed by 1 paper (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Gowers–Host–Kra seminorm (non-ergodic version; positive real roots)

### Hubbard tree

For a postcritically finite polynomial P with connected filled Julia set K, the Hubbard tree is the smallest subset of K that is a finite topological tree containing the postcritical set, where arcs through bounded Fatou components are regulated, i.e. run along internal rays. It is mapped into itself by P and is marked by the postcritical points.

Built on: Filled Julia set; Postcritical set; Internal ray.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ArithmeticDynamics, after §6.5.  
Needed by 1 paper (not checked):

- [Dzmitry Dudko, Mikhail Lyubich, *MLC at Feigenbaum points*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.2): as Hubbard tree (quadratic polynomials with periodic critical point (superattracting centres), marked by the critical orbit)

### Hybrid equivalence

Also: Hybrid conjugacy; Hybrid class.  
Two polynomial-like maps f and g are hybrid equivalent if there is a quasiconformal homeomorphism h between neighbourhoods of their filled Julia sets with h ∘ f = g ∘ h near K(f) and ∂̄h = 0 almost everywhere on K(f); h is then a hybrid conjugacy. The equivalence classes are hybrid classes.

Built on: Quasiconformal map; Polynomial-like map; Filled Julia set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: renormalization of interval maps, quadratic-like maps and dissipative disc maps.  
Needed by 1 paper (not checked):

- [Dzmitry Dudko, Mikhail Lyubich, *MLC at Feigenbaum points*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.2): as Hybrid conjugacy (quadratic-like maps and germs)

### Hyperbolic basic set

Also: basic set; basic hyperbolic set; transitive locally maximal hyperbolic set.  
A hyperbolic basic set is a nonempty compact invariant set that is hyperbolic, locally maximal and topologically transitive (for maps, it contains a dense orbit). It is trivial if it is a single periodic orbit and nontrivial otherwise; by Smale's spectral decomposition the nonwandering set of an Axiom A diffeomorphism is a finite union of basic sets.

Built on: Hyperbolic set; Locally maximal invariant set.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HyperbolicDynamicsAndThermodynamicFormalism §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (same).  
Needed by 1 paper (not checked):

- [Dongchen Li, Dmitry Turaev, *Persistence of heterodimensional cycles*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01255-3): as Hyperbolic basic set (diffeomorphisms and flows; nontrivial = not a single periodic orbit)

### Hyperbolic holonomy

Also: Hyperbolic holonomy germ.  
A holonomy germ h of a transversely holomorphic foliation of complex codimension one, along a leafwise loop and fixing the base point 0 of a transverse disc, is hyperbolic if |h′(0)| ≠ 1. A leaf with infinite cyclic fundamental group (e.g. an annulus) has hyperbolic holonomy if the holonomy germ of a generator is hyperbolic; the inverse loop exchanges contraction and expansion.

Built on: Holonomy pseudogroup; Leaf of a foliation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FoliationCStarAlgebras, after §1.3.  
Needed by 1 paper (not checked):

- [Aurélien Alvarez, Bertrand Deroin, *Stabilité structurelle du feuilletage de Jouanolou de degré 2*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00153-x): as Hyperbolic holonomy (annular leaves of foliations of P²)

### Hyperbolic invariant measure

Also: Hyperbolic measure; Hyperbolic measure of saddle type.  
An invariant probability measure of a differentiable invertible system is hyperbolic if its Lyapunov exponents exist and are all nonzero almost everywhere. It is of saddle type if both positive and negative exponents occur almost everywhere, and ergodicity is an additional condition when required.

Built on: Diffeomorphism; Lyapunov exponent.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SubadditiveAndMultiplicativeErgodicTheorems, after §5.3.  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Hyperbolic measure (ergodic surface measures with one exponent of each sign)

### Hyperbolic motion

Also: hyperbolic motion of the N-body problem; completely hyperbolic motion.  
A motion x of the N-body problem defined on [t₀,∞) is hyperbolic if x(t)=at+o(t) as t→∞ with asymptotic velocity a∈Ω, i.e. a_i≠a_j for i≠j, so that all mutual distances grow linearly. Its energy is then h=½‖a‖²_M>0.

Built on: Expansive motion; Collision set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NBodyProblemAndCentralConfigurations, after §3.1.  
Needed by 1 paper (not checked):

- [Davide Polimeni, Susanna Terracini, *On the existence of minimal expansive solutions to the \(N\)-body problem*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01289-7): as Hyperbolic motion (x(t)=at+O(t^{2/3}) with a∈Ω)

### Hyperbolic rational map

Also: hyperbolic rational function; expanding rational map.  
A rational map f of degree at least two is hyperbolic if it is uniformly expanding on its Julia set: some conformal metric on a neighbourhood of J(f) and some λ>1 give ‖Df_z v‖≥λ‖v‖ for z∈J(f). Equivalently, some iterate of f expands the spherical metric on J(f). Equivalently again, every critical point converges under iteration to an attracting cycle, i.e. the postcritical set is disjoint from J(f).

Built on: Rational map; Julia set; Attracting periodic orbit; Postcritical set.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ArithmeticDynamics §3.35](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics).  
Status of the work: planned for ArithmeticDynamics, after §2.18.  
Needed by 1 paper (not checked):

- [Nicolás Matte Bon, Volodymyr Nekrashevych, Tianyi Zheng, *Liouville property for groups and conformal dimension*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01360-x): as Hyperbolic rational map (general)

### Hyperbolic singularity of a holomorphic foliation

Also: Hyperbolic singular point (complex).  
An isolated singularity of a holomorphic foliation by curves on a complex surface, defined locally by a holomorphic vector field whose linear part has eigenvalues λ₁, λ₂, is hyperbolic if λ₁λ₂ ≠ 0 and λ₁/λ₂ ∉ ℝ. Such a singularity is holomorphically linearizable (Poincaré) and has exactly two local invariant curves (separatrices).

Built on: Singular holomorphic foliation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicFoliations, after §9.6.  
Needed by 1 paper (not checked):

- [Aurélien Alvarez, Bertrand Deroin, *Stabilité structurelle du feuilletage de Jouanolou de degré 2*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00153-x): as Hyperbolic singularity (singularities of foliations of P²)

### Hyperbolic toral automorphism

Also: Anosov automorphism; Hyperbolic matrix; Cat map (d = 2).  
A toral automorphism L ∈ GL(d, ℤ) of 𝕋^d is hyperbolic if L has no eigenvalue of modulus 1. Then ℝ^d = E^s ⊕ E^u with E^s (E^u) the sum of generalized eigenspaces for eigenvalues of modulus < 1 (> 1), and L is an Anosov diffeomorphism of 𝕋^d.

Built on: Affine map of the torus.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HyperbolicDynamicsAndThermodynamicFormalism §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (same); [PeriodicPointsOfHyperbolicToralAutomorphisms §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PeriodicPointsOfHyperbolicToralAutomorphisms) (wider).  
Needed by 1 paper (not checked):

- [Boris Kalinin, Victoria Sadovskaya, Zhenqi Jenny Wang, *Global smooth rigidity for toral automorphisms*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01424-6): as Hyperbolic toral automorphism (general)

### Hyperbolic–parabolic motion

Also: mixed hyperbolic–parabolic motion; partially hyperbolic motion (N-body).  
An expansive motion is hyperbolic–parabolic if its asymptotic velocity a=lim x(t)/t is nonzero and lies in the collision set (a_i=a_j for some i≠j): the bodies split into clusters of equal a_i that separate linearly from each other, while distances within a cluster grow sublinearly (like t^{2/3} in the instance).

Built on: Expansive motion; Collision set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NBodyProblemAndCentralConfigurations, after §3.1.  
Needed by 1 paper (not checked):

- [Davide Polimeni, Susanna Terracini, *On the existence of minimal expansive solutions to the \(N\)-body problem*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01289-7): as Hyperbolic-parabolic motion (x(t)=at+O(t^{2/3}) with a∈Δ∖{0})

### Hypergraph homomorphism

For hypergraphs H and G, a homomorphism is a map φ: V(H) → V(G) such that φ(e) is an edge of G for every edge e of H. It need not be injective, and distinct edges may have the same image; for r-uniform hypergraphs φ is injective on each edge.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [Regularity §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Regularity) (narrower).  
Needed by 1 paper (not checked):

- [Nicholas A. Cook, Amir Dembo, Huy Tuan Pham, *Regularity method and large deviation principles for the Erdős–Rényi hypergraph*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0029): as Hypergraph homomorphism (r-uniform hypergraphs)

### Hyperplane arrangement

Also: Arrangement of hyperplanes; Central hyperplane arrangement.  
A hyperplane arrangement in a vector space V of dimension m over a field is a finite set of affine hyperplanes of V; it is central if all of them are linear hyperplanes. The flats form the intersection poset, and for a central arrangement this is a geometric lattice, that of the matroid of the normal vectors.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [TuttePolynomialAndArrangements §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TuttePolynomialAndArrangements) (narrower).  
Needed by 1 paper (not checked):

- [Spencer Backman, Gaku Liu, *A regular unimodular triangulation of the matroid base polytope*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0015): as Hyperplane arrangement (central arrangements in ℝ^m)

### Hyperplane of a matroid

Also: Matroid hyperplane.  
A hyperplane of a matroid M is a maximal proper flat, equivalently a flat of rank rk(M) − 1 when rk(M) > 0. Hyperplanes are exactly the complements of cocircuits.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MatroidKazhdanLusztigPolynomials, after §0.1.  
Needed by 1 paper (not checked):

- [Ben Elias, Dane Miyata, Nicholas Proudfoot, Lorenzo Vecchi, *CATEGORICAL VALUATIVE INVARIANTS OF POLYHEDRA AND MATROIDS*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0065): as Hyperplane (finite matroids of positive rank)

### Hyperspace of subcontinua

Also: C(X); space of subcontinua.  
For a compact metric space X, C(X) is the set of nonempty compact connected subsets of X with the topology induced from the hyperspace of nonempty compact subsets, i.e. the Vietoris topology, equal to the Hausdorff-metric topology for any compatible metric. For a continuum X, C(X) is itself a continuum.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: topology of continua and surfaces: continuum theory, surfaces of infinite type, and asymmetric metrics with Thurston's Lipschitz metric.  
Needed by 1 paper (not checked):

- [Gianluca Basso, Alessandro Codenotti, Andrea Vaccaro, *Surfaces and other Peano continua with no generic chains*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0010): as Hyperspace of subcontinua (Peano continua)

### Hypocycloid

Also: Deltoid (n = 3); Astroid (n = 4); Hypocycloid with n cusps.  
For n ≥ 3, the hypocycloid with n cusps is the plane curve traced by a point on a circle of radius r rolling without slipping inside a circle of radius nr; up to similarity it is the image of the unit circle under z ↦ z + z^{1−n}/(n − 1), whose critical points on the circle give the cusps.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Curtis T. McMullen, *The question mark function, welding, and complex dynamics*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01405-9): as Hypocycloid (closed region P_n bounded by it, P_n = ℂ̂ ∖ Φ_n(ℂ̂ ∖ cl 𝔻) with Φ_n(z) = z(1 + z^{−n}/(n−1)))

### Hénon map

Also: Hénon family; Real Hénon diffeomorphism.  
The real Hénon family consists of the polynomial diffeomorphisms of ℝ² of the form (x, y) ↦ (1 − ax² + y, bx) with b ≠ 0, whose Jacobian determinant is the constant −b. Other quadratic normalizations are in use, for instance f_{b,c}(x, y) = (x² + c + y, −bx) with Jacobian b.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DynamicalDegreesOfRationalMaps §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (narrower).  
Status of the work: planned for DynamicalDegreesOfRationalMaps, after §6.4.  
Needed by 1 paper (not checked):

- [Sylvain Crovisier, Enrique Pujals, Charles Tresser, *Mildly dissipative diffeomorphisms of the disk with zero entropy*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a1): as Hénon map (normalization f_{b,c}(x,y)=(x²+c+y,−bx), b≠0; theorems use 0<|b|<1/4)

### Hölder continuous measure

Also: (α,C)-Hölder measure; Frostman measure; measure satisfying a Frostman condition; upper α-regular measure; uniformly α-Hölder measure.  
For α>0 and C>0, a Borel measure ν on a metric space M is (α,C)-Hölder (satisfies an α-Frostman condition) if ν(B(x,r))≤Cr^α for all x∈M and r>0. It is Hölder continuous if it is (α,C)-Hölder for some α and C. Such a measure has no atoms, and by the mass distribution principle every set of positive ν-measure has Hausdorff dimension at least α.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FractalGeometry §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FractalGeometry); [FractalGeometry §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FractalGeometry); [ProjectionsSlicesAndKakeya §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProjectionsSlicesAndKakeya).  
Status of the work: planned for FractalGeometry, after §3.2.  
Needed by 1 paper (not checked):

- [Anton Gorodetski, Victor Kleptsyn, Grigorii Monakov, *Hölder regularity of stationary measures*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01389-y): as Hölder continuous measure (probability measures on a closed Riemannian manifold, strict inequality)

### Hölder–Besov space

Also: Besov space B^α_{∞,∞}; negative-regularity Hölder space C^α; Hölder–Zygmund space; little Hölder space C^{0,α}.  
For α∈ℝ the Hölder–Besov space C^α=B^α_{∞,∞} on ℝ^d or T^d consists of the distributions ξ with sup_j 2^{jα}‖Δ_jξ‖_∞<∞ for a Littlewood–Paley decomposition (Δ_j). For α<0 an equivalent norm is the supremum over λ∈(0,1], points x and test functions ψ with ‖ψ‖_{C^r}≤1 supported in a fixed small ball (r>−α fixed) of λ^{−α}|⟨ξ,ψ^λ_x⟩|, where ψ^λ_x(y)=λ^{−d}ψ((y−x)/λ); for non-integer α>0 it is the classical Hölder space. The closure of smooth functions in C^α is denoted C^{0,α}.

Built on: Distribution on a torus.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PDE §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (same); [YoungIntegrationAndRoughPaths §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YoungIntegrationAndRoughPaths) (narrower); [PseudodifferentialOperators §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudodifferentialOperators) (wider).  
Needed by 1 paper (not checked):

- [Ajay Chandra, Ilya Chevyrev, Martin Hairer, Hao Shen, *Stochastic quantisation of Yang–Mills–Higgs in 3D*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01264-2): as Hölder–Besov space of negative regularity (α<0 on T³ with values in E, test-function (scaling) norm with r=−⌈α−1⌉ and support radius 1/4; and the closure C^{0,α})

### Ideal hyperbolic tetrahedron

Also: ideal tetrahedron.  
An ideal tetrahedron is the convex hull in hyperbolic 3-space of four distinct points of the sphere at infinity ℂP¹ not on a common circle; it has finite volume. With vertices 0,1,∞,z (Im z>0) in the upper half-space model it is determined up to isometry by the shape z, its dihedral angles are arg z, arg(1/(1−z)) and arg(1−1/z), and its volume is D(z); ordering the vertices gives a signed volume, zero for degenerate tetrahedra.

Built on: Bloch–Wigner dilogarithm.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Polylogarithms §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Polylogarithms) (same).  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Ideal hyperbolic tetrahedron (ordered vertices (z,α,β,∞), signed volume)

### Ideal secret sharing scheme

Also: Ideal scheme; Ideal access structure.  
A perfect secret sharing scheme is ideal if every share domain has the same cardinality as the secret domain, equivalently H(X_p) = H(S) for every participant when the secret is uniform; an access structure is ideal if it admits an ideal scheme. By Brickell–Davenport, a connected ideal access structure is determined by a matroid on P ∪ {secret} (it is a matroid port).

Built on: Secret sharing scheme; Access structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for InformationTheoreticCryptography, after §2.2.  
Needed by 1 paper (not checked):

- [Lukas Kühne, Geva Yashfe, *On entropic and almost multilinear representability of matroids*, Duke Mathematical Journal 175 (2026), no. 8](https://doi.org/10.1215/00127094-2025-0047): as Ideal secret sharing scheme (general)

### Immediate extension

Also: immediate extension of valued fields.  
An extension (L,w)/(K,v) of valued fields is immediate if the induced embeddings of value groups vK→wL and of residue fields Kv→Lw are surjective, hence isomorphisms; for a finite extension this means e=f=1.

Built on: Ramification index of an extension of valued fields; Residue degree of an extension of valued fields.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [DefectOfValuedFields §Immediate.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DefectOfValuedFields) (same).  
Status of the work: defined in DefectOfValuedFields.  
Needed by 1 paper (not checked):

- [Franziska Jahnke, Konstantinos Kartas, *Beyond the Fontaine-Wintenberger theorem*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1056): as Immediate extension (general)

### Immersed submanifold

Also: injectively immersed submanifold; immersed complex submanifold.  
An immersed submanifold of a smooth (or complex) manifold M is a subset S with a topology and a smooth (holomorphic) manifold structure for which the inclusion S↪M is an injective immersion; equivalently the image of an injective immersion with the structure transported from the source. Its manifold topology may be strictly finer than the subspace topology; it is embedded when they agree.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DifferentialGeometry §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry); [LieGroupoidsPoisson §G2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieGroupoidsPoisson); [LieGroups §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups).  
Status of the work: planned for ComplexKahlerGeometry, after §1.2.  
Needed by 1 paper (not checked):

- [Sayani Bera, Kaushal Verma, *Uniform non-autonomous basins of attraction*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01295-9): as Immersed submanifold (injectively immersed complex submanifolds (holomorphic immersions))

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

### Indecomposable polynomial

Also: Variable-indecomposable polynomial.  
A homogeneous polynomial p is indecomposable if it cannot be written as p = g + h with g and h nonzero homogeneous polynomials of the same degree in disjoint sets of variables. For homogeneous p of degree at least two with nonnegative coefficients this is equivalent to connectivity of the graph on the variables occurring in p in which i and j are adjacent when ∂_i∂_j p ≠ 0.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: matroids and arrangements: tracts, Grassmannians over tracts and Lorentzian polynomials, matroid base polytopes and valuative invariants, and wonderful models of subspace arrangements.  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Indecomposable polynomial (homogeneous nonnegative-coefficient polynomials and their derivatives, zero derivatives as degenerate cases)

### Independence oracle

Also: Matroid independence oracle.  
An independence oracle for a matroid M on a ground set E is a subroutine that, given S ⊆ E, answers whether S is independent in M. Algorithms using it are measured by their number of oracle calls together with other operations, each call counting as one step; rank and basis oracles are variants.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: computational complexity: probabilistic, oracle and quantum computation, counting complexity and approximate counting, and locally testable codes.  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Independence oracle (general)

### Index of a hyperbolic set

Also: unstable index; u-index; index of a hyperbolic periodic orbit; ind(Λ).  
The (unstable) index of a hyperbolic periodic point p of a diffeomorphism is dim E^u_p, the dimension of its unstable manifold; on a transitive hyperbolic set Λ this dimension is constant and is called the index of Λ. For a hyperbolic periodic orbit of a flow one counts the multipliers of modulus >1 of the transverse return map; the unstable manifold of the orbit then has one more dimension, the flow direction.

Built on: Hyperbolic set; Hyperbolic periodic orbit; Multiplier of a periodic orbit.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HyperbolicDynamicsAndThermodynamicFormalism §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism); [HyperbolicDynamicsAndThermodynamicFormalism §11.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism).  
Status of the work: planned for HyperbolicDynamicsAndThermodynamicFormalism, after §7.5.  
Needed by 1 paper (not checked):

- [Dongchen Li, Dmitry Turaev, *Persistence of heterodimensional cycles*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01255-3): as Unstable index (transitive hyperbolic sets of diffeomorphisms and nonstationary flows; d_j = number of transverse unstable multipliers)

### Indiscernible sequence

Also: Order-indiscernible sequence.  
Given a linear order I and a parameter set A, a sequence (a_i)_{i∈I} of tuples of a fixed length in a structure is indiscernible over A if for all n and all i₁ < … < iₙ and j₁ < … < jₙ in I the tuples (a_{i₁},…,a_{iₙ}) and (a_{j₁},…,a_{jₙ}) have the same complete type over A.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [HanfNumbers §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HanfNumbers) (narrower).  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Indiscernible sequence (general)

### Induced homomorphism density

Also: Induced homomorphism count; ind(H,Q); t_ind.  
For an r-uniform hypergraph H on vertex set V and a weighted r-graph Q on [n], extended by 0 to tuples with repeated coordinates, ind(H,Q) = Σ_φ ∏_{e∈E(H)} Q(φ(e)) ∏_{e∈(V choose r)∖E(H)} (1 − Q(φ(e))). The sum runs over maps φ: V → [n], all maps or only injective ones depending on the convention. For {0,1}-valued Q and injective maps it counts labelled induced copies of H, and densities divide by n^{|V|} or the falling factorial.

Built on: Homomorphism density; Weighted hypergraph.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [Regularity §0.2 Colorings of triples and colored patterns](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Regularity) (narrower).  
Status of the work: planned for Regularity, after §0.3.  
Needed by 1 paper (not checked):

- [Nicholas A. Cook, Amir Dembo, Huy Tuan Pham, *Regularity method and large deviation principles for the Erdős–Rényi hypergraph*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0029): as Induced homomorphism count (sum over all maps, unnormalised; a collapsed non-edge contributes the factor 1)

### Induced valuation on the residue field of a coarsening

Also: v/w; residue valuation; v̄; decomposition of a composite valuation.  
If w is a coarsening of a valuation v on a field K (O_v⊆O_w, equivalently w is v modulo a convex subgroup Δ of the value group), then v induces a valuation v̄=v/w on the residue field Kw, with valuation ring O_v/m_w and value group Δ, by v̄(res_w x)=v(x) for w-units x; v is the composite of w and v̄.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocalFieldsRamificationPartII §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalFieldsRamificationPartII) (same); [LocalFieldsRamificationPartII §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalFieldsRamificationPartII) (narrower).  
Needed by 1 paper (not checked):

- [Franziska Jahnke, Konstantinos Kartas, *Beyond the Fontaine-Wintenberger theorem*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1056): as Induced residue valuation (general)

### Inductive fixed point of a monotone operator

Also: Least fixed point by transfinite iteration; Φ^∞; Monotone inductive definition; Stage comparison prewellordering.  
For a monotone operator Φ on P(ℕ) (A ⊆ B implies Φ(A) ⊆ Φ(B)), the stages Φ^α = Φ(⋃_{η<α} Φ^η) increase and stabilize at a countable ordinal, and Φ^∞ = ⋃_α Φ^α is the least fixed point of Φ. Stage comparison (a enters no later than b) is a prewellordering of Φ^∞; in second-order arithmetic the existence of Φ^∞ is expressed by such a prewellordering.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: descriptive set theory and second-order arithmetic: countable Borel equivalence relations and Borel graphs, Polish group actions and turbulence, the analytical hierarchy, recursive ordinals and subsystems of arithmetic.  
Needed by 1 paper (not checked):

- [J. P. Aguilera, *The metamathematics of separated determinacy*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01322-3): as Inductive fixpoint of a monotone operator (operators on P(ℕ); represented over RCA₀ by a prewellordering (W, ≤_Φ))

### Infinitesimal action of a Lie algebra

Also: Derived action; Lie algebra differential operator; Infinitesimal generator of a one-parameter subgroup action.  
For a Lie group G acting smoothly on a manifold X and Y in the Lie algebra of G, the derived action on smooth functions is (D_Y f)(x) = d/ds|_{s=0} f(exp(sY)·x). Each D_Y is a first-order differential operator, a vector field, and compositions of the D_Y give higher derivatives; depending on conventions Y ↦ D_Y is a Lie algebra homomorphism or anti-homomorphism.

Built on: Homogeneous space.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [HamiltonianReduction §R1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction) (narrower); [SmoothBanachRepresentations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SmoothBanachRepresentations) (narrower); [SmoothBanachRepresentations §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SmoothBanachRepresentations) (narrower); [LieGroups §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups) (narrower).  
Needed by 1 paper (not checked):

- [Lei Yang, *Effective version of Ratner’s equidistribution theorem for ${\mathrm {SL}}(3,{\mathbb {R}})$*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.3): as Infinitesimal action (sl(3,ℝ) acting on SL(3,ℝ)/SL(3,ℤ) by left multiplication)

### Infinitesimal action on functions

Also: Lie algebra differentiation action; derivative along a fundamental vector field.  
For a Lie group G acting smoothly on a manifold Y and Z∈𝔤, (Zf)(y)=d/dt|_{t=0}f(exp(tZ)·y) for smooth f, the derivative along the fundamental vector field of Z. Monomials D=Z₁⋯Z_j act by composition, the empty monomial being the identity. Depending on left/right conventions, Z↦(f↦Zf) is a Lie algebra homomorphism or anti-homomorphism.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [HamiltonianReduction §R1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction) (narrower); [SmoothBanachRepresentations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SmoothBanachRepresentations) (narrower); [SmoothBanachRepresentations §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/SmoothBanachRepresentations) (narrower); [LieGroups §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups) (narrower).  
Needed by 1 paper (not checked):

- [Wooyeon Kim, *Effective equidistribution of expanding translates in the space of affine lattices*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2024-0001): as Infinitesimal action on functions (action of ASL_d(ℝ) on the space of affine lattices)

### Infinitesimal neighbourhood

Also: Infinitesimal neighborhood; Monad; μ_A(a).  
In a structure with a definable topology, such as an o-minimal structure with the order and product topology, and for a tuple a and parameter set A, μ_A(a) is the partial type of all A-definable open sets containing a. Its realization set in a sufficiently saturated elementary extension is the intersection of those sets, the points infinitely close to a over A. When A is a model containing a this is the usual monad of a.

Built on: Type-definable set; O-minimal structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: stable theories, forking, Morley rank, strongly minimal sets and stable groups.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Infinitesimal neighborhood (o-minimal setting with A = dcl of finitely many points; a may lie in the base structure)

### Influence matrix

Also: Pairwise influence matrix; Signed influence matrix; Ψ(ν).  
For a probability measure ν on {−1,+1}ⁿ and i ≠ j with σ_j not a.s. constant, the influence of j on i is ν(σ_i = +1 | σ_j = +1) − ν(σ_i = +1 | σ_j = −1) = Cov(σ_i,σ_j)/Var(σ_j), and the influence matrix collects these entries. In matrix form one takes Cov(ν)·diag(Cov(ν))^{−1} with unit diagonal, or the zero-diagonal version of Anari–Liu–Oveis Gharan, which shifts the spectrum by one; transposed orientations have the same spectrum.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MarkovChainMixing, after §6.1.  
Needed by 1 paper (not checked):

- [Yuansi Chen, Ronen Eldan, *Localization schemes: A framework for proving mixing bounds for Markov chains*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0063): as Influence matrix (Cov·diag(Cov)^{−1}, unit diagonal, deterministic columns zero)

### Influence of a coordinate

Also: Influence; Inf_i(f); Coordinate influence; Pivotality probability.  
For f: {0,1}ⁿ → ℝ under the p-biased product measure μ_p, the influence of coordinate i is I_i(f) = E_{μ_p}[(f(x^{i→1}) − f(x^{i→0}))²] in the unnormalized convention, x^{i→a} setting x_i = a; for Boolean f it is the probability that i is pivotal, i.e. that flipping x_i changes f. The normalized convention, valid on any product probability space, is E[Var_{x_i} f], which on the p-biased cube equals p(1 − p) times the unnormalized one.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BooleanFunctionAnalysis §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BooleanFunctionAnalysis) (narrower).  
Status of the work: planned for BooleanFunctionAnalysis, after §6.3.  
Needed by 1 paper (not checked):

- [Peter Keevash, Noam Lifshitz, Eoin Long, Dor Minzer, *Hypercontractivity for global functions and sharp thresholds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1027): as Influence (p-biased cube, unnormalized E[(f_{i→1} − f_{i→0})²])

### Inner model

Also: inner model of ZF; transitive proper-class model.  
An inner model (of ZF) is a transitive class M, definable in the universe (possibly from parameters), that contains all ordinals and satisfies every axiom of ZF with membership interpreted as ∈. Examples are V, L and HOD; variants require M to contain all reals or to satisfy another theory such as ZF+AD_ℝ.

Built on: Transitive class; Zermelo–Fraenkel set theory.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for Forcing, after Layer 4.  
Needed by 1 paper (not checked):

- [Dominik Adolf, Grigor Sargsyan, Nam Trang, Trevor M. Wilson, Martin Zeman, *Ideals and strong axioms of determinacy*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1041): as Inner model (containing all ambient reals; models of ZF+AD_ℝ)

### Integer factorisation problem

Also: factoring problem; integer factoring; finding a nontrivial divisor.  
Given a composite integer N in binary, of bit length n, the integer factorisation problem asks for a nontrivial divisor m of N, 1<m<N. Complete factorisation into primes reduces to it by recursion together with primality testing, and algorithms are measured as functions of n.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ComputationalNumberTheory §1.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComputationalNumberTheory); [ECM §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ECM).  
Status of the work: planned for ComputationalNumberTheory, after §1.21.  
Needed by 1 paper (not checked):

- [Cédric Pilatte, *Unconditional correctness of recent quantum algorithms for factoring and computing discrete logarithms*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10023): as Integer factoring problem (N≤2ⁿ, output one nontrivial divisor)

### Integrable highest weight module

Also: irreducible highest weight module; V(Λ).  
For a dominant integral weight Λ, V(Λ) is the irreducible U_q(𝔤)-module generated by a highest weight vector u_Λ of weight Λ with E_iu_Λ=0 for all i. It is a weight module on which every E_i and F_i acts locally nilpotently (integrable), and it is the quotient of U_q(𝔤) by the left ideal generated by the E_i, the K_h−q^{⟨h,Λ⟩} and the F_i^{⟨α_i^∨,Λ⟩+1}.

Built on: Quantized enveloping algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [KacMoodyPartII §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoodyPartII) (same).  
Needed by 1 paper (not checked):

- [Jonah Blasiak, Jennifer Morse, Anna Pun, *Demazure crystals and the Schur positivity of Catalan functions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01237-5): as Integrable highest weight module (affine type A)

### Integrable rational caustic

Also: rational caustic; rationally integrable caustic.  
A caustic Γ of a billiard table is an integrable rational caustic if its rotational invariant curve of the billiard map (for one orientation of the tangent trajectories) consists entirely of periodic points. Its rotation number is then a rational p/q in lowest terms, and all these points have least period q. A rational rotation number, or a single periodic orbit tangent to Γ, does not suffice.

Built on: Caustic of a billiard; Billiard map; Rotational invariant curve; Rotation number.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MathematicalBilliards §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards).  
Status of the work: planned for a new roadmap: dynamical systems: symbolic dynamics and Markov partitions, ample groupoids, rotation theory of surface homeomorphisms, caustics and billiards, secular theory of the N-body problem, and escaping sets of entire functions.  
Needed by 1 paper (not checked):

- [Illya Koval, *Local strong Birkhoff conjecture and local spectral uniqueness of almost every ellipse*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01397-y): as Integrable rational caustic (general)

### Integral lattice in real cohomology

Also: integral cohomology lattice; lattice of integral periods; H¹(S,Σ;ℤ²) in H¹(S,Σ;ℝ²).  
For a finite CW pair (X,A), the integral lattice of H^k(X,A;ℝ) is the image of H^k(X,A;ℤ) under change of coefficients, i.e. H^k(X,A;ℤ) modulo torsion; it is a full-rank lattice because H^k(X,A;ℝ)≅H^k(X,A;ℤ)⊗ℝ, and with coefficients ℤ²⊆ℝ² one takes the image of H^k(X,A;ℤ²) in H^k(X,A;ℝ²). Lebesgue measure on the real cohomology is normalised by giving this lattice covolume one; for a surface with marked points this is the standard normalisation of Masur–Veech measure in period coordinates.

Built on: Lattice in a locally compact group.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HamiltonianReduction §R5.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction); [HodgeStructures §Prior art](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/HodgeStructures).  
Status of the work: planned for AlgebraicTopology, after §6.1.  
Needed by 1 paper (not checked):

- [Jon Chaika, Barak Weiss, *On the ergodic theory of the real Rel foliation*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.6): as Integral cohomology lattice (H¹(S,Σ;ℤ²) inside H¹(S,Σ;ℝ²) for a surface with marked points)

### Integrated density of states

Also: IDS; density of states; DOS; N(E); n(E).  
For an ergodic family of random self-adjoint operators H on ℝ^d (or ℤ^d) with restrictions H_L to boxes Λ_L, the integrated density of states is the almost surely deterministic limit N(E)=lim_{L→∞}|Λ_L|^{−1}#{eigenvalues of H_L that are ≤E}, a nondecreasing function. The density of states is its derivative n(E)=dN/dE (or the measure dN) when it exists. For the one-dimensional white-noise operator N has an explicit formula (Halperin, Fukushima–Nakao) and n is smooth and positive.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete ergodic and quasi-periodic Schrödinger operators.  
Needed by 1 paper (not checked):

- [Laure Dumaz, Cyril Labbé, *Localization crossover for the continuous Anderson Hamiltonian in 1-d*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01225-1): as Integrated density of states (one-dimensional continuous Anderson Hamiltonian, N(E)=1/m_E); Density of states (its derivative n(E), smooth and positive)

### Intensity measure of a random measure

Also: random measure; intensity measure; mean measure; first moment measure; conditional intensity.  
A random measure on a measurable space X (typically Polish or locally compact) is a random element ξ of a space of (locally finite) measures on X, with the σ-algebra generated by the evaluations m↦m(A). Its intensity (mean) measure is Eξ(A)=E[ξ(A)], which may be infinite. Given a sub-σ-algebra 𝒢, the conditional intensity E[ξ|𝒢] is a random measure with E[ξ|𝒢](A)=E[ξ(A)|𝒢] almost surely for each A; such a version exists under mild conditions, e.g. X Polish and Eξ locally finite.

Built on: Point process.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SpatialPointProcessFoundations §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpatialPointProcessFoundations) (narrower); [SpatialPointProcessFoundations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpatialPointProcessFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Konstantinos Kavvadias, Jason Miller, Lukas Schoug, *Conformal removability of non-simple Schramm-Loewner evolutions*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01427-3): as Intensity of a random measure (random measures on planar domains; conditional intensity given an SLE curve)

### Interalgebraicity

Also: acl-equivalence; Interalgebraic tuples.  
Tuples a and b are interalgebraic over A if a ∈ acl(Ab) and b ∈ acl(Aa), equivalently acl(Aa) = acl(Ab). Tuples of tuples are interalgebraic over A when corresponding entries are.

Built on: Model-theoretic algebraic closure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SaturationAndQuantifierElimination, after §0.2.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Interalgebraicity (tuples; ordered polygons compared vertexwise)

### Interior of a Jordan curve

Also: Jordan curve; simple closed contour; int(γ); counterclockwise contour.  
A Jordan curve γ⊆ℂ is a subset homeomorphic to a circle; by the Jordan curve theorem ℂ∖γ has exactly two components, a bounded one int(γ) and an unbounded one, each with boundary γ. For a positively (counterclockwise) oriented piecewise smooth γ, int(γ) is the set of points of winding number 1.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [GlobalHolomorphicFunctions §6.4 Full-boundary Cauchy–Pompeiu formula](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalHolomorphicFunctions).  
Status of the work: defined in GlobalHolomorphicFunctions §6.4.  
Needed by 1 paper (not checked):

- [Manuela Girotti, Tamara Grava, Kenneth D. T.-R. McLaughlin, Joseph Najnudel, *Law of Large Numbers and Central Limit Theorem for random sets of solitons of the focusing nonlinear Schrödinger equation*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0050): as Simple closed contour and its interior (smooth γ₊ in the upper half-plane around the closure of D₊ and its conjugate γ₋, oriented counterclockwise)

### Internal ray

Also: Internal ray of a Fatou component.  
Let U be the immediate basin of a superattracting periodic point of period p of a postcritically finite polynomial f, and φ: U → 𝔻 its Böttcher coordinate conjugating fᵖ|U to z ↦ z^d. The internal ray of angle θ in U is φ⁻¹({re^{2πiθ} : 0 ≤ r < 1}); internal rays in the preperiodic bounded Fatou components are defined by pulling back under iterates of f.

Built on: Böttcher coordinate; Basin of attraction.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ArithmeticDynamics, after §6.5.  
Needed by 1 paper (not checked):

- [Dzmitry Dudko, Mikhail Lyubich, *MLC at Feigenbaum points*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.2): as Internal ray (superattracting basins and their pullbacks, used for regulated arcs of Hubbard trees)

### Intersection local time

Also: Mutual intersection local time; α(X,Y′).  
For two independent random finite measures X and Y′ on a measure space (R,μ), e.g. occupation measures of independent Brownian motions, their mutual intersection local time is formally ∫ (dX/dμ)(dY′/dμ) dμ. It is defined as a limit of ∫ (X∗φ_ε)(Y′∗φ_ε) dμ for approximate identities φ_ε, or abstractly as the unique α ∈ L¹ with E[F G′ α] = ⟨ρ_{FX}, ρ_{GY′}⟩_{L²(μ)} for bounded measurable F, G ≥ 0, ρ_{FX} the density of E[F X]. For planar Brownian motions W, W′ it is ∫∫ δ(W_s − W′_t) ds dt.

Built on: Brownian motion.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for StochasticCalculus, after §6.6.  
Needed by 1 paper (not checked):

- [Jeremy Quastel, Alejandro Ramírez, Bálint Virág, *KPZ fluctuations in the planar stochastic heat equation*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0058): as Mutual intersection local time (abstract L¹ characterization, for occupation measures of independent planar Brownian motions or bridges)

### Invariant measure of an iterated function system

Also: self-similar measure; self-affine measure; projection of a shift-invariant measure; Π_*μ; Bernoulli measure of an IFS.  
For a finite contracting iterated function system with coding map Π: I^ℕ→ℝ^d and a shift-invariant Borel probability μ on I^ℕ, the projected measure Π_*μ is a Borel probability measure supported on the attractor. When μ is a Bernoulli measure p^ℕ for a probability vector p, Π_*μ is the unique Borel probability ν with ν=Σ_i p_i (T_i)_*ν, called self-similar (for similitudes) or self-affine (for affine maps).

Built on: Coding map of an iterated function system; Bernoulli shift; Subshift.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FractalGeometry §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FractalGeometry) (narrower).  
Status of the work: planned for FractalGeometry, after §1.5.  
Needed by 1 paper (not checked):

- [Ian D. Morris, Cagri Sert, *Projections of self-affine fractals*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01439-z): as Invariant measure of an iterated function system (projections Π_*μ of arbitrary shift-invariant measures under an affine IFS)

### Irreducible lattice

Also: Irreducible lattice in a semisimple Lie group.  
A lattice Γ in a connected semisimple Lie group G with finite centre and no compact factors is irreducible if ΓN is dense in G for every noncentral closed normal subgroup N of G. Equivalently, Γ has no finite-index subgroup of the form Γ₁Γ₂ with Γ_i a lattice in G_i for an almost direct decomposition G = G₁G₂ into nontrivial normal subgroups; every lattice in a simple G is irreducible.

Built on: Lattice in a locally compact group; Semisimple Lie group without compact factors.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ShimuraVarieties §7.0d](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties).  
Status of the work: planned for AdelicAlgebraicGroups, after §3.4.  
Needed by 1 paper (checked):

- [Zhenqi Wang, *Local rigidity of weak or no hyperbolicity algebraic actions*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1058): as Irreducible lattice (semisimple G with finite centre and no compact factors)

### Irreducible Markov shift

Also: Transitive Markov shift.  
A countable-state Markov shift is irreducible if its presenting graph is strongly connected: for every ordered pair of vertices there is a directed path from the first to the second. With the usual presentation on vertices that occur in bi-infinite paths this is the transitive Markov shift condition.

Built on: Countable-state Markov shift.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ClassicalErgodicTheory §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (narrower).  
Status of the work: planned for a new roadmap: dynamical systems: symbolic dynamics and Markov partitions, ample groupoids, rotation theory of surface homeomorphisms, caustics and billiards, secular theory of the N-body problem, and escaping sets of entire functions.  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Irreducible Markov shift (countable two-sided symbolic models)

### Isomorphism of directed multigraphs

Also: Digraph isomorphism; Quiver isomorphism.  
An isomorphism between directed multigraphs (V, E, s, t) and (V′, E′, s′, t′) is a pair of bijections V → V′ and E → E′ commuting with the source and target maps.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GraphConnectivityAndFlows §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphConnectivityAndFlows) (wider).  
Needed by 1 paper (not checked):

- [Duncan Dauvergne, *The 27 geodesic networks in the directed landscape*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01355-8): as Isomorphism of directed graphs (finite directed multigraphs; used up to transposition (reversal of all edges))

### Isoradial graph

Also: isoradial embedding; critical graph; rhombic embedding.  
A plane graph is isoradial if every bounded face is inscribed in a circle of one common radius with the centre in the closed face; equivalently its diamond graph can be drawn with all faces rhombi of equal side. Kenyon’s critical dimer and Laplacian weights on such graphs depend only on the rhombus angles; the strict version excludes degenerate rhombi.

Built on: Plane graph; Diamond graph.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: dimer models and lozenge tilings, part II — surface tension, variational limit shapes and phases.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Isoradial graph (nondegenerate rhombi; critical weights α−β from train-track directions)

### Isotropic constant

Also: slicing constant; L_K; L_μ.  
For a convex body K⊆ℝⁿ of volume 1, barycentre 0 and covariance of its uniform measure equal to L_K²I_n, the scalar L_K is its isotropic constant. For an isotropic log-concave density p one sets L_p=p(0)^{1/n}; for a body in this position the two agree.

Built on: Isotropic probability measure.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for IsotropicConvexBodies, after §2.2.  
Needed by 1 paper (not checked):

- [Yin Tat Lee, Santosh S. Vempala, *Eldan’s stochastic localization and the KLS conjecture: Isoperimetry, concentration and mixing*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.2): as Isotropic constant (L_p=p(0)^{1/n} for isotropic log-concave densities and L_K for bodies)

### Isotropic probability measure

Also: isotropic distribution; isotropic position.  
A Borel probability measure μ on ℝⁿ with finite second moments is isotropic if it has barycentre 0 and identity covariance: ∫x dμ=0 and ∫x xᵀ dμ=I_n. A convex body is isotropic when its uniform probability is.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Yin Tat Lee, Santosh S. Vempala, *Eldan’s stochastic localization and the KLS conjecture: Isoperimetry, concentration and mixing*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.2): as Isotropic probability measure (log-concave densities and uniform measures on convex bodies)

### Iterated monodromy group

Also: IMG(f); biset of a virtual endomorphism; iterated monodromy group of a partial self-covering.  
Let (f,φ) be a virtual endomorphism of a path-connected, locally path-connected space J with base point t, f:J₁→J a finite covering, and G=π₁(J,t). Let B be the set of pairs (z,[δ]), z∈f⁻¹(t) and δ a path from t to φ(z) up to homotopy; [γ] acts on the right by prefixing the loop γ to δ, and on the left by (z,[δ])↦(y,[δ followed by φ(γ_z)]), γ_z the f-lift of γ starting at z and y its endpoint. Then (G,B) is a self-similar group, and IMG(f,φ) is its faithful quotient; for a partial self-covering this is the image of π₁(J,t) in the automorphism group of the tree of iterated preimages of t. The IMG of a subhyperbolic rational map is that of its partial self-covering ℂP¹∖f⁻¹(P_f)→ℂP¹∖P_f.

Built on: Virtual endomorphism of a topological space; Biset; Self-similar group; Faithful quotient of a group action; Subhyperbolic rational map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ArithmeticDynamics, after §5.16.  
Needed by 1 paper (not checked):

- [Nicolás Matte Bon, Volodymyr Nekrashevych, Tianyi Zheng, *Liouville property for groups and conformal dimension*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01360-x): as Iterated monodromy group (general virtual endomorphisms; subhyperbolic rational maps)

### Itô integral

Also: stochastic integral; Itô stochastic integral; ∫H dW.  
For a Brownian motion W adapted to a filtration and a predictable process H with E∫₀ᵀH_s²ds<∞, the Itô integral ∫₀ᵀH dW is the L²(P)-limit of the left-endpoint sums ∑_iH_{t_i}(W_{t_{i+1}}−W_{t_i}) along simple predictable approximations. It is linear and centred, satisfies the Itô isometry E(∫H dW)²=E∫H²ds, and t↦∫₀ᵗH dW has a continuous martingale version. Localisation extends it to H with ∫₀ᵀH²ds<∞ almost surely.

Built on: Brownian motion.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StochasticCalculus §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StochasticCalculus) (wider).  
Needed by 1 paper (not checked):

- [Laure Dumaz, Cyril Labbé, *Localization crossover for the continuous Anderson Hamiltonian in 1-d*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01225-1): as Itô integral (square-integrable predictable integrands on finite time intervals)

### Itô stochastic differential equation

Also: SDE; stochastic differential equation; strong solution; diffusion.  
Given a filtered probability space carrying an m-dimensional Brownian motion W and measurable coefficients b:ℝ^d→ℝ^d, σ:ℝ^d→ℝ^{d×m} (possibly time-dependent), a strong solution of dX=b(X)dt+σ(X)dW with X₀=x is a continuous adapted process with ∫₀ᵗ(|b(X_s)|+|σ(X_s)|²)ds<∞ almost surely and X_t=x+∫₀ᵗb(X_s)ds+∫₀ᵗσ(X_s)dW_s for all t≥0, almost surely. The last term is an Itô integral. Weak solutions allow the probability space and W to be constructed together with X.

Built on: Itô integral; Brownian motion.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StochasticCalculus §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StochasticCalculus) (wider); [StochasticCalculus §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StochasticCalculus) (narrower); [StochasticCalculus §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StochasticCalculus) (narrower); [MonteCarloMultilevelAndSDESchemes §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MonteCarloMultilevelAndSDESchemes) (narrower).  
Needed by 1 paper (not checked):

- [Laure Dumaz, Cyril Labbé, *Localization crossover for the continuous Anderson Hamiltonian in 1-d*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01225-1): as Itô stochastic differential equation (two-dimensional system driven by one real Brownian motion (m=1))

### Jacobi coordinates

Also: Jacobi variables; Jacobi coordinate.  
For bodies x₀,…,x_N with masses m_j and partial masses M_j = m₀ + ⋯ + m_j, the Jacobi coordinates are q_j = x_j − (m₀x₀ + ⋯ + m_{j−1}x_{j−1})/M_{j−1} for j ≥ 1, the position of body j relative to the centre of mass of the preceding bodies, together with one coordinate q₀ for the translational degree of freedom. The momenta p_j are the conjugate ones making (x,y) ↦ (q,p) a linear canonical change, with p₀ the total momentum; setting p₀ = 0 and discarding q₀ reduces by translations.

Built on: Newtonian N-body problem; Symplectomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NBodyProblemAndCentralConfigurations, after §D.2.  
Needed by 1 paper (not checked):

- [Andrew Clarke, Jacques Fejoz, Marcel Guardia, *Why are inner planets not inclined?*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00151-z): as Jacobi coordinate (four bodies (indices 0–3), q₀ = x₀, p₀ = total momentum; p₁ = y₁ + (m₁/M₁)(y₂+y₃), p₂ = y₂ + (m₂/M₂)y₃, p₃ = y₃)

### Jacobi theta function

Also: θ₁; Odd Jacobi theta function; Θ_τ(u).  
For τ in the upper half-plane, q = e^{iπτ} and z ∈ ℂ, the Jacobi theta functions are θ₁(z|τ) = 2Σ_{n≥0}(−1)ⁿ q^{(n+1/2)²} sin((2n+1)z), θ₂, θ₃(z|τ) = 1 + 2Σ_{n≥1} q^{n²} cos(2nz) and θ₄. θ₁ is odd in z with simple zeros at πℤ + πτℤ, and θ₁(z|τ) = 2q^{1/4} sin z ∏_{n≥1}(1 − q^{2n})(1 − 2q^{2n} cos 2z + q^{4n}).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpecialFunctionsTheta §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsTheta) (same); [SpecialFunctionsTheta §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsTheta) (same).  
Needed by 1 paper (not checked):

- [Promit Ghosal, Guillaume Remy, Xin Sun, Yi Sun, *Probabilistic conformal blocks for Liouville CFT on the torus*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0031): as Jacobi theta function (Θ_τ(u) = −θ₁(πu|τ), product form)

### Joint ergodicity

Also: jointly ergodic sequences; ergodic sequence of transformations; jointly ergodic family.  
Sequences of measure-preserving transformations (T_{1,n}),…,(T_{l,n}) of a probability space (e.g. T_{j,n}=T_j^{a_j(n)}) are jointly ergodic if (1/N)∑_{n=1}^N∏_jf_j∘T_{j,n}→∏_j∫f_jdμ in L² for all bounded f₁,…,f_l. For l=1 a sequence (S_n) with (1/N)∑_nf∘S_n→∫f dμ in L² for all f∈L² is called ergodic.

Built on: Multiple ergodic average.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ClassicalErgodicTheory, after §2.5.  
Needed by 1 paper (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Ergodic sequence of transformations (single sequence (l=1): ergodic sequence of transformations); Joint ergodicity (families of sequences, each individual transformation ergodic)

### Jordan projection

Also: Lyapunov projection; Jordan-Chevalley projection; λ: G → 𝔞⁺.  
For a connected real semisimple Lie group G with maximal split abelian 𝔞 and closed positive Weyl chamber 𝔞⁺, the Jordan projection of g is the unique λ(g)∈𝔞⁺ such that exp λ(g) is conjugate to the hyperbolic part of g in its multiplicative Jordan decomposition. Equivalently it is the restricted-Weyl-group orbit of log a′ for any a′∈A conjugate to that part. For SL_d(ℝ) it lists the logarithms of the moduli of the eigenvalues in nonincreasing order.

Built on: Multiplicative Jordan decomposition; Maximal split abelian subalgebra; Restricted Weyl group; Weyl chamber.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RealSemisimpleLieGroups, after §2.4.  
Needed by 1 paper (not checked):

- [Danijela Damianović, Ralf Spatzier, Kurt Vinhage, Disheng Xu, *The Zimmer program for partially hyperbolic actions*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n1): as Jordan projection (valued in A modulo the restricted Weyl group, i.e. in a closed Weyl chamber)

### Jouanolou foliation

Also: J_d.  
For d ≥ 2 the Jouanolou foliation J_d of P² is the degree-d foliation induced by the homogeneous vector field V_d(x,y,z) = (y^d, z^d, x^d) on ℂ³; its singular set consists of the points [p] at which V_d(p) is collinear with p. Jouanolou showed that it has no invariant algebraic curve.

Built on: Foliation induced by a homogeneous polynomial vector field; Degree of a foliation of the projective plane.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicFoliations, after §9.6.  
Needed by 1 paper (not checked):

- [Aurélien Alvarez, Bertrand Deroin, *Stabilité structurelle du feuilletage de Jouanolou de degré 2*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00153-x): as Jouanolou foliation (d = 2 in the main theorem)

### k-Schur function

Also: graded k-Schur function; s_μ^{(k)}(x;q).  
For k≥1 and a k-bounded partition μ (μ₁≤k) of length ℓ, the graded k-Schur function is s^{(k)}_μ(x;q)=H(Δ^k(μ);μ), the symmetric Catalan function of the root ideal Δ^k(μ)={(i,j): 1≤i<j≤ℓ, j>k−μ_i+i}. This is Chen–Haiman's formula, shown by Blasiak–Morse–Pun–Summers to agree with the earlier definitions of Lapointe–Lascoux–Morse. For k large, Δ^k(μ)=∅ and s^{(k)}_μ=s_μ.

Built on: Catalan function; Root ideal.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MacdonaldParkingFunctions §1.2 Dyck-attack characteristic functions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MacdonaldParkingFunctions).  
Status of the work: planned for SchubertGeometry, after §3.4.  
Needed by 1 paper (not checked):

- [Jonah Blasiak, Jennifer Morse, Anna Pun, *Demazure crystals and the Schur positivity of Catalan functions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01237-5): as k-Schur function (Catalan-function convention)

### Kakutani equivalence

Also: monotone equivalence; isomorphism up to time change; Kakutani equivalence of flows.  
Ergodic measure-preserving transformations T on (X,μ) and S on (Y,ν) are Kakutani equivalent if there are sets A⊆X, B⊆Y of positive measure whose induced transformations T_A and S_B, with normalised measures, are isomorphic. Measure-preserving flows are Kakutani equivalent if one is isomorphic to a time change of the other; ergodic flows are Kakutani equivalent iff they have Kakutani equivalent cross-section maps, and transformations are Kakutani equivalent iff they are cross-section maps of a common ergodic flow.

Built on: First return map; Isomorphism of measure-preserving systems; Time change of a flow; Cross-section of a flow.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ClassicalErgodicTheory, after §3.3.  
Needed by 1 paper (not checked):

- [Marlies Gerber, Philipp Kunde, *Non-classifiability of ergodic flows up to time change*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01312-x): as Kakutani equivalence (transformations via isomorphic induced maps); Kakutani equivalence of flows (flows: isomorphic up to a time change)

### Kasteleyn matrix

Also: Kasteleyn operator; Kasteleyn condition; Kasteleyn signs.  
For a finite planar bipartite graph with edge weights ν, a Kasteleyn matrix is the white-by-black weighted adjacency matrix K(w,b)=σ(wb)ν(wb), zero at non-edges, with unit complex signs σ satisfying the Kasteleyn condition: around each bounded face of degree 2k the alternating product of the signs equals (−1)^(k+1). Then |det K| is the dimer partition function (Kasteleyn), and local statistics are minors of K⁻¹.

Built on: Plane graph; Dimer model; Gauge equivalence of edge weights.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DimerModelsAndLozengeTilings §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower); [DimerModelsAndLozengeTilings §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower).  
Status of the work: planned for a new roadmap: dimer models and lozenge tilings, part II — surface tension, variational limit shapes and phases.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Kasteleyn matrix (complex entries with real alternating face ratios of the Kasteleyn sign)

### Katabolism

Also: katabolism of tableaux.  
Katabolism is an operation on semistandard tableaux (Shimozono–Weyman) with a tabloid analogue. In the tabloid version for ℓ rows, one removes all entries 1, closes the row gaps, moves the top row cyclically to the bottom and decrements every remaining entry. Iterating it defines the katabolizability conditions used for generalised Kostka polynomials and for k-Schur and Catalan expansions.

Built on: Tabloid.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SchurWeyl, after §7.2.  
Needed by 1 paper (not checked):

- [Jonah Blasiak, Jennifer Morse, Anna Pun, *Demazure crystals and the Schur positivity of Catalan functions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01237-5): as Katabolism (ℓ-row tabloid version)

### Kazhdan–Lusztig polynomial of a matroid

Also: Matroid Kazhdan–Lusztig polynomial; Equivariant Kazhdan–Lusztig polynomial.  
For a loopless matroid M, P_M(t) ∈ ℤ[t] is uniquely determined by P_M = 1 if rk M = 0, deg P_M < rk M/2 if rk M > 0, and t^{rk M} P_M(t⁻¹) = Σ_F χ_{M|F}(t) P_{M/F}(t) over flats F, χ the characteristic polynomial; P_M = 0 for matroids with loops. For a finite group Γ acting on M, the equivariant version (Gedeon–Proudfoot–Young) has coefficients in the representation ring of Γ and recovers P_M by taking dimensions.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for MatroidKazhdanLusztigPolynomials, after §1.2.  
Needed by 1 paper (not checked):

- [Ben Elias, Dane Miyata, Nicholas Proudfoot, Lorenzo Vecchi, *CATEGORICAL VALUATIVE INVARIANTS OF POLYHEDRA AND MATROIDS*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0065): as Kazhdan–Lusztig polynomial of a matroid (non-equivariant, computed as graded dimensions of a bigraded Kazhdan–Lusztig functor); Equivariant Kazhdan–Lusztig polynomial (equivariant, in the rational representation Grothendieck ring)

### Keplerian orbital elements

Also: Kepler elements; Semimajor axis; Eccentricity; Pericentre; Periapsis; Eccentric anomaly; Mean anomaly; Circular orbit.  
For the Kepler problem H = |p|²/(2μ) − μM/|q| on (ℝ³∖{0}) × ℝ³ (gravitational constant 1), a state of negative energy h and nonzero angular momentum C = q × p moves on an ellipse with a focus at 0, with semimajor axis a = −μM/(2h) and eccentricity e = |A|/(μ²M) = √(1 − |C|²/(μ²Ma)), where A = p × C − μ²M q/|q| is the Runge–Lenz vector; the orbit is circular when e = 0. For 0 < e < 1 the pericentre is the point of the ellipse nearest the focus, at distance a(1 − e) in the direction of A, and with orthonormal u (towards the pericentre) and v (direction of motion) in the orbital plane the eccentric anomaly E is defined modulo 2π by q = a(cos E − e)u + a√(1−e²) sin E v, and the mean anomaly ℓ = E − e sin E increases at the constant rate √(M/a³).

Built on: Reduced mass; Angular momentum; Newtonian N-body problem.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [IntegrableSystems §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/IntegrableSystems) (narrower).  
Needed by 1 paper (not checked):

- [Andrew Clarke, Jacques Fejoz, Marcel Guardia, *Why are inner planets not inclined?*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00151-z): as Semimajor axis (semimajor axis a = −μM/(2h), with Deprit action L = μ√(Ma)); Orbital eccentricity (eccentricity e = |A|/(μ²M) = √(1 − |C|²/L²), 0 < e < 1 on the Deprit chart); Pericenter (pericentre (perihelion) vector Π_j, direction of the Runge–Lenz vector, radius a(1−e)); Eccentric anomaly (eccentric anomaly of the osculating ellipse); Mean anomaly (mean anomaly ℓ = E − e sin E, frequency √(M/a³)); Circular orbit (circular orbits: e = 0, equivalently |C| = L)
