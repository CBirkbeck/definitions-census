# Algebraic geometry: definitions 901 to 1000 of 1332

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Mori fan

Also: Mori chamber decomposition; Bogus cone.  
For a (relative) Mori dream space X→S, the Mori chamber decomposition is the fan in Pic(X/S)_R supported on the effective cone whose maximal cones are g*Nef(X'/S)+⟨Ex(g)⟩, one for each birational contraction g:X⇢X' over S with X' Q-factorial; here ⟨Ex(g)⟩ is spanned by the g-exceptional prime divisors. The chambers inside the movable cone are the nef cones of the small Q-factorial modifications.

Built on: Mori dream space; Pseudo-effective divisor; Nef divisor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MinimalModelProgramDictionary ([pull request #6482](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6482), open).  
Needed by 1 paper (not checked):

- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Mori fan (relative over X^can; complete fan for birational f; bogus cones)

### Morphism locally of finite type

A scheme morphism is locally of finite type if locally on affine source and target its coordinate algebra is finitely generated over the target algebra. For algebraic spaces and stacks the property is tested on smooth presentations, and finite type means locally of finite type and quasi-compact.

Built on: Algebraic stack; Quasi-compact morphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Locally finite type morphism (possibly nonrepresentable morphisms of algebraic stacks)

### Morphism of algebraic spaces

A morphism of algebraic spaces is a morphism between their underlying fppf sheaves. Properties such as flatness, smoothness and finite presentation are tested on étale scheme charts, while proper means separated, of finite type and universally closed.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Morphism of algebraic spaces (families whose total space is an algebraic space)

### Morphism of stable graphs

Also: edge contraction of stable graphs; Γ′-structure; category of stable graphs G_{g,n}; stable graph.  
A stable graph of type (g,n) is a connected graph with vertex genera g(v)≥0 and n labelled legs such that h^1(Γ)+Σ_vg(v)=g and 2g(v)−2+n(v)>0 at each vertex, n(v) counting half-edges and legs at v. A morphism Γ→Γ′ is a contraction of a set of edges: a surjection on vertices and an injection E(Γ′)→E(Γ) onto the uncontracted edges, compatible with incidences and legs, with g(w) equal to the genus of the preimage subgraph of w. Stable graphs of type (g,n) and these morphisms form the category G_{g,n} indexing boundary strata of M̄_{g,n}.

Built on: Dual graph of a nodal curve; First Betti number of a graph.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MotivicStructuresInModuliOfCurves §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves); [StableReductionPartII §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII); [MotivicStructuresInModuliOfCurves §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves).  
Status of the work: planned for StableReductionPartII, after §3.5.  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Morphism of stable graphs (category G_{g,n} of stable graphs with edge contractions)

### Motivic Hall algebra

Also: Ringel–Hall algebra of stack functions; Hall algebra of stack functions.  
For an abelian category A (e.g. Coh(X)) with algebraic moduli stack of objects M, the motivic Hall algebra is the relative Grothendieck group of finite-type algebraic stacks with affine stabilizers over M, modulo scissor relations and often with Q-coefficients. The product of [U→M] and [V→M] is [W→M], where W is the fibre product of U×V with the stack of short exact sequences 0→E_1→E→E_2→0 over (E_1,E_2), mapped to M by E; it is associative with unit the zero object.

Built on: Algebraic stack; Moduli stack of coherent sheaves.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [S. Feyzbakhsh, R. P. Thomas, *Rank r DT theory from rank 0*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0050): as Motivic Hall algebra (Joyce's stack functions with representable morphisms on Coh(X), subobject E_1 first)

### Motivic integral

Also: motivic integration; integral of L^{f} over a cylinder; constructible function on a cylinder.  
For a cylinder (or measurable set) C in an arc space and a function f:C→(1/m)Z∪{∞} whose fibres f^{−1}(n) are cylinders (measurable), the motivic integral ∫_C L^{f}dμ is Σ_n μ(f^{−1}(n))L^{n} in M̂_k[L^{1/m}], when the sum converges (a finite sum when f takes finitely many values).

Built on: Motivic measure; Cylinder in an arc space; Grothendieck ring of varieties.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Matthew Satriano, Jeremy Usatine, *Crepant resolutions of log-terminal singularities via Artin stacks*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0021): as Motivic integral ((1/m)Z-valued functions with cylinder fibres, schemes and smooth Artin stacks)

### Motivic measure

Also: motivic volume; μ_Y; Denef–Loeser measure.  
For a finite-type k-scheme Y of pure dimension d, the motivic measure of a cylinder C⊂L(Y) is μ_Y(C)=lim_{n→∞}[θ_n(C)]L^{−(n+1)d}∈M̂_k (the limit exists by Denef–Loeser); for Y smooth and C=θ_n^{−1}(C_n) it is [C_n]L^{−(n+1)d}. It extends to measurable sets by approximation with cylinders; analogous measures on arc stacks of smooth Artin stacks are defined through atlases.

Built on: Arc space; Cylinder in an arc space; Grothendieck ring of varieties.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Matthew Satriano, Jeremy Usatine, *Crepant resolutions of log-terminal singularities via Artin stacks*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0021): as Motivic measure on the arc scheme (cylinders and measurable subsets of L(Y), Y of pure dimension d)

### Motivic Thom space

Also: Thom space of a vector bundle; Th(V).  
For a vector bundle V→X over a smooth S-scheme with zero section, its Thom space is the pointed motivic space Th(V)=V/(V∖0), the quotient (homotopy cofibre) of the representable presheaves V∖0→V, pointed at the image of V∖0. For the trivial rank-n bundle, Th(O^n_X)≃T^{∧n}∧X_+.

Built on: Motivic space; Vector bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Thom space (tautological bundles on Grassmannians)

### Motivic weight filtration

In the rational Nori category over a field embedded in C, the motivic weight filtration is the functorial finite increasing filtration W by submotives whose Betti Hodge realizations are Deligne’s weight filtration. Its graded pieces are pure of the indexed weights, and the l-adic realization has the corresponding geometric weight filtration. This is a structure in this specified motivic category, not an asserted filtration in an arbitrary conjectural category of mixed motives.

Built on: Mixed Hodge structure on algebraic cohomology.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [KloostermanMomentsAndPotentialAutomorphy §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy); [KloostermanMomentsAndPotentialAutomorphy §From TauCetiRoadmap.MotivesAndAlgebraicCycles](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §5.9.  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Motivic weight filtration (canonical weights in the rational Nori category, compatible with realizations)

### Motivic Ω-spectrum

Also: Motivic Omega spectrum.  
A motivic P¹-spectrum (Z_n) is an Ω-spectrum if each Z_n is fibrant in the Nisnevich–A¹-local model structure on pointed motivic spaces and each adjoint structure map Z_n→Ω_T Z_{n+1}=Map_•(T,Z_{n+1}) is a motivic weak equivalence; these are the fibrant objects of the stable motivic model structure.

Built on: Motivic P¹-spectrum; Motivic space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Omega spectrum (T=(P¹,∞))

### Movable cone

Also: Cone of movable divisors; Mov(X).  
For a normal projective variety X (or X projective over a base S), the movable cone Mov(X/S) is the (closed) convex cone in N¹(X/S)_R, or Pic(X/S)_R, generated by classes of line bundles whose complete linear systems have base locus of codimension at least two. It contains the nef cone and is contained in the pseudo-effective cone.

Built on: Base locus; Invertible sheaf; Pseudo-effective divisor; Nef divisor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §1.7.  
Needed by 1 paper (not checked):

- [Ryo Yamagishi, *Moduli of G-constellations and crepant resolutions II: The Craw–Ishii conjecture*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0028): as Movable cone (relative movable cone of a crepant resolution X→V/G in Pic(X)_R, polyhedral here)

### Mukai bundle

Also: Exceptional Mukai bundle; Mukai vector bundle.  
On a prime Fano threefold X of genus g (for the genera where it exists), a Mukai bundle is a stable exceptional vector bundle U of a rank r prescribed by g, with det U≅O_X(−H)=ω_X, U^∨ globally generated and H^•(X,U)=0, whose dual sections realize Mukai's embedding of X as a linear section of a Grassmannian Gr(r,N) (or of a quadric for g=4); for even genus g=4,…,12 the rank is two.

Built on: Prime Fano threefold; Vector bundle; Gieseker stability; Exceptional object; Dualizing sheaf.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MinimalModelProgramDictionary ([pull request #6482](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6482), open).  
Needed by 1 paper (not checked):

- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Mukai bundle (rank two, det U=ω_X, (−K_X)-stable, H^•(U)=0, Ext^•(U,U)=k, on nodal Fano threefolds of even genus)

### Multiplicative preprojective algebra

Also: Λ^q(Q).  
For a quiver Q with double quiver Q̄ and q∈(k^×)^{Q_0}, fix an ordering of the arrows of Q̄; Λ^q(Q) is the quotient of the localization of the path algebra kQ̄ at all elements 1+aa* (a∈Q̄, a* the reverse arrow) by the relation ∏_{a∈Q̄}(1+aa*)^{ε(a)}=∑_iq_ie_i, with ε(a)=1 on arrows of Q and −1 on reversed arrows. Up to isomorphism it does not depend on the ordering or orientation.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ZigzagPreprojective, after §4.1.  
Needed by 1 paper (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Multiplicative preprojective algebra (over C)

### Multiplicity of a correspondence

Also: Degree of a correspondence; Correspondence of degree prime to p.  
For an integral variety X of dimension d and a proper variety Y over a field, the multiplicity of α∈CH_d(X×Y) is the integer mult(α) with (pr_X)_*α=mult(α)·[X] in CH_d(X)=Z·[X]; equivalently the degree of the zero-cycle on the generic fibre Y_{k(X)} obtained by restricting α. A correspondence of degree prime to p is one with p∤mult(α).

Built on: Algebraic correspondence; Chow functoriality; Chow group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §0.2.  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Correspondence of prime-to-p degree (smooth projective integral Q,P; multiplicity prime to p)

### Multiplier ideal

Also: Multiplier ideal sheaf; J(X,λD); J(X,Δ).  
For a smooth complex variety X, an effective Q-divisor D and a log resolution μ:Y→X of D, J(X,D)=μ_*O_Y(K_{Y/X}−⌊μ*D⌋)⊂O_X; it does not depend on the log resolution. Ideals a^λ are treated through a log resolution of a. For a pair (X,Δ) with K_X+Δ Q-Cartier one uses μ_*O_Y(⌈K_Y−μ*(K_X+Δ)⌉) instead.

Built on: Log resolution; Relative canonical divisor; Pullback of a Cartier divisor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MultiplierIdealsOfPairsAndPointSeparation §9.10b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/MultiplierIdealsOfPairsAndPointSeparation) (wider); [AlgebraicModuliForArithmeticGeometry §9.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (same).  
Needed by 1 paper (not checked):

- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Multiplier ideal (smooth X, effective integral D scaled by rational λ>0)

### Multivalued piecewise linear function

Also: MPL function; MPA-function; strictly convex multivalued piecewise linear function; polarization φ.  
On an integral tropical manifold (B,P), a multivalued piecewise linear function is a global section of the quotient sheaf MPL_P=PL_P/Aff of piecewise integral affine functions by integral affine functions. It is (strictly) convex if at each vertex v it has a local representative φ_v such that for each maximal cone σ of Σ_v, with l_σ the affine function agreeing with φ_v on σ, φ_v≥l_σ (resp. >) outside σ.

Built on: Piecewise linear function; Integral tropical manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Multi-valued piecewise affine function (sections of PL_P/Aff; convex and strictly convex ones)

### Mumford–Tate-valued ℓ-adic representation

For an abelian variety A over a subfield E⊂C, use Betti–étale comparison to identify H¹_et(A_Ē,Q_ℓ) with H¹_B(A(C),Q)⊗Q_ℓ. If the Galois action preserves the Hodge tensors defining G=MT(A), its factorization ρ_ℓ^G:Gal(Ē/E)→G(Q_ℓ) is the Mumford–Tate-valued representation.

Built on: Hodge structure of an abelian variety; Hodge tensor; Mumford–Tate group; ℓ-adic cohomological realization of an abelian variety.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [ShimuraVarieties §7.0i.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Status of the work: defined in ShimuraVarieties §7.0i.1.  
Needed by 1 paper (not checked):

- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as Betti–etale comparison and Mumford–Tate-valued Galois representation (number-field abelian varieties after fixing absolute Hodge tensors)

### Nakajima operator

Also: Nakajima–Grojnowski operator; Creation operator q_{−r}(α); Heisenberg operator on Hilbert schemes.  
For a smooth quasi-projective surface S, r>0 and α∈H^*(S), the creation operator q_{−r}(α) on ⊕_n H^*(S^[n],Q) is the correspondence given by the nested Hilbert scheme of pairs Z⊂Z' in S^[n]×S^[n+r] with I_Z/I_{Z'} supported at a single point x, with α inserted at x through the support map to S, acting by pullback and proper pushforward; the annihilation operators are adjoint up to sign. These generate a Heisenberg algebra action on ⊕_n H^*(S^[n]) with vacuum 1∈H^0(S^[0]).

Built on: Hilbert scheme of points; Algebraic correspondence; Singular cohomology.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: brane diagrams, bow varieties and attractive line bundles for elliptic stable envelopes.  
Needed by 1 paper (not checked):

- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Nakajima operator (creation operators q_{−1}, q_{−2})

### Nash blowup

Also: Nash modification; Semple–Nash modification; Nash transformation.  
For a reduced pure d-dimensional variety X with dense smooth locus, its Nash blowup is the reduced closure of the rank-d identity cotangent quotient over X_sm inside Grass_d(Ω¹_X), projected to X. Under an affine embedding it is the closure of the graph of the Gauss map, and this intrinsic construction can be iterated.

Built on: Gauss map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NashBlowups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups) (wider); [NashBlowups §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups) (wider); [NashBlowups §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups) (same).  
Needed by 1 paper (not checked):

- [Federico Castillo, Daniel Duarte, Maximiliano Leyton-Álvarez, Alvaro Liendo, *Nash blowup fails to resolve singularities in dimensions four and higher*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.7): as Nash blowup (integral affine varieties and iterated Nash modifications)

### Nisnevich cohomology

Also: H^*_Nis; Nisnevich sheaf cohomology.  
For a scheme X and an abelian sheaf F on its small Nisnevich site (e.g. the restriction of a Nisnevich sheaf on Sm_k), H^n_Nis(X,F) is the n-th right derived functor of global sections on the Nisnevich site, i.e. H^n of RΓ(X_Nis,F). For noetherian X of Krull dimension d it vanishes above degree d.

Built on: Nisnevich topology; Derived global sections.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §2.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 1 paper (not checked):

- [Jean Fasel, *Suslin’s cancellation conjecture in the smooth case*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0076): as Nisnevich cohomology (coefficients π_d^{A¹}(A^d−0) restricted to X)

### Noether normalization of a complete local ring

Also: Cohen normalization; Noether–Cohen normalization.  
For a complete noetherian local domain (R,m,k) of dimension d, a Noether–Cohen normalization is an injective local homomorphism A→R from a complete regular local ring, A=k[[x_1,…,x_d]] in equal characteristic or A=C[[x_2,…,x_d]] with C a Cohen ring of k (W(k) for perfect k) in mixed characteristic (0,p), making R a finite A-module, so that the images of the variables (and p) form a system of parameters of R. Existence follows from Cohen's structure theorem, with A and R having the same residue field.

Built on: System of parameters; Regular system of parameters.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [EtaleDualityAndPerverseSheavesPartII §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheavesPartII); [DirectSummandsAndBigCohenMacaulay §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DirectSummandsAndBigCohenMacaulay).  
Status of the work: planned for DeformationAndDerivedPatchingAlgebra, after §1.16.  
Needed by 1 paper (not checked):

- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as Noether–Cohen normalization (A=W(k)[[x_2,…,x_d]]→R with system of parameters (p,x_2,…,x_d) in mixed characteristic, k[[x_1,…,x_d]] in equal characteristic; generically separable choice)

### Noetherian algebraic stack

An algebraic stack is locally noetherian if it has a smooth atlas by locally noetherian schemes. It is noetherian if it is also quasi-compact and quasi-separated.

Built on: Algebraic stack; Quasi-compact morphism; Quasi-separated algebraic stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SchemeAndStackFoundations §1.20 Inertia, the setoid criterion, properties of morphisms and presentations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §1.20.  
Needed by 1 paper (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Noetherian algebraic stack (stack-theoretic noetherianity)

### Non-split multiplicative fiber

A multiplicative genus-one fiber is non-split over its residue field when the rank-one torus of the smooth identity component of its Jacobian fiber is non-split. For type I₁ this means the two branches of the node are exchanged over a quadratic extension; for the I₂ form with rational components it means their two intersection points are conjugate.

Built on: Jacobian elliptic fibration; Kodaira fiber type.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [NeronModelsAndSemistableAbelianVarietiesPartII §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (narrower); [NeronModelsAndSemistableAbelianVarietiesPartII §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (narrower); [EllipticCurves §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurves) (narrower).  
Status of the work: defined in NeronModelsAndSemistableAbelianVarietiesPartII §2.7.  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Non-split multiplicative fiber (non-split I₁ and I₂ fibers over F₂)

### Nonarchimedean analytic manifold

Also: p-adic analytic manifold (characteristic-zero case).  
For a complete nonarchimedean field F, an F-analytic manifold is a Hausdorff space with an atlas to open subsets of F^n whose transition maps and inverses are locally given by convergent power series. Dimensions may be specified componentwise, and analytic maps are defined in these charts. When F is a local field, chartwise Haar measure and top-degree differential forms give analytic integration.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AdicSpacesPartV §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartV); [PadicLocalLanglandsForGL2Qp §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp); [LocallyAnalyticDistributions §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticDistributions).  
Status of the work: planned for AdicSpacesPartV, after Layer 6.  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as p-adic analytic manifold (analytic manifolds over local fields, including equal characteristic)

### Noncommutative Hilbert scheme

Also: NHilb; Framed noncommutative Hilbert scheme.  
For the m-loop quiver and d≥0, the noncommutative Hilbert scheme parametrizes tuples (v,X_1,…,X_m) with v∈k^d and X_i∈End(k^d) such that v generates k^d under the X_i (cyclic), modulo GL_d; GL_d acts freely on the cyclic locus and the quotient is a smooth quasi-projective variety, parametrizing left ideals of codimension d in the free algebra k⟨x_1,…,x_m⟩. Equivalently it is the cyclic open substack of the framed representation stack.

Built on: Geometric quotient by a group scheme; Quotient stack.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Tudor Pădurariu, Yukinobu Toda, *Categorical and K-theoretic Donaldson–Thomas theory of C3 (part I)*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0048): as Noncommutative Hilbert scheme (three matrices X,Y,Z)

### Nondegenerate projective variety

Also: Linearly nondegenerate variety.  
A closed subvariety X⊂P^N is (linearly) nondegenerate if it is contained in no hyperplane, i.e. its linear span is P^N; equivalently the restriction map H^0(P^N,O(1))→H^0(X,O_X(1)) is injective. This is unrelated to nondegeneracy of the Gauss map.

Built on: Projective variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CanonicalModelsAndGonality §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §0.3.  
Needed by 1 paper (not checked):

- [Alex Massarenti, Massimiliano Mella, *Bronowski’s conjecture and the identifiability of projective varieties*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2023-0072): as Nondegenerate projective variety (general)

### Nondegenerate stability condition for compactified Jacobians

Also: nondegenerate stability condition; generic stability condition; general polarization.  
A stability condition θ of type (g,n) is nondegenerate if on every quasi-stable graph every θ-semistable divisor (equivalently admissible line bundle) is θ-stable, i.e. θ lies off all walls where a semistability inequality can become an equality. Then the moduli of θ-stable objects is a fine, proper, smooth compactified universal Jacobian.

Built on: Stability condition for compactified Jacobians; θ-stable line bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic curves and their moduli: quasi-smooth derived stacks, compactified Jacobians and double ramification, stable quasimaps, Severi varieties and tropical plane curves, the prime form and real algebraic curves.  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Nondegenerate stability condition (small perturbations of θ_tr and θ_K for n≥1)

### Nondegenerate subvariety of an abelian variety

Also: Nondegenerate subvariety; Geometrically nondegenerate subvariety.  
An integral closed subvariety X of an abelian variety A is nondegenerate if for every surjective homomorphism of abelian varieties q:A→B one has dim q(X)=min(dim X, dim B); geometrically nondegenerate if this holds after base change to an algebraic closure. For curves this is equivalent to generating A.

Built on: Abelian subvariety generated by a subvariety.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SheafConvolutionOnAbelianVarieties, after §1.3.  
Needed by 1 paper (not checked):

- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Nondegenerate subvariety (integral subvarieties over algebraically closed fields of characteristic zero)

### Nonunital algebraic K-theory

For a nonunital ring I, its nonconnective algebraic K-theory is fib(K(Z⊕I)→K(Z)), using the canonical unitization and augmentation. This definition makes sense without Tor-unitality; Tor-unitality is the additional condition under which it agrees with fib(K(A)→K(A/I)) for any unital ambient ring containing I as an ideal.

Built on: Algebraic K-theory; Tor-unital ring; Cofiber.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralAlgebraicKTheory §13.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (same); [GeneralAlgebraicKTheory §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (narrower); [GeneralAlgebraicKTheory §8.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (narrower); [MotivesAndAlgebraicCyclesPartII §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Nonunital algebraic K-theory (Tor-unital rings, for which relative excision applies)

### Norbury Theta class

Also: Theta class; Θ_{g,n}; Brezin–Gross–Witten class.  
For 2g−2+n>0, Θ_{g,n}=2^{g−1+n}π_*c_{2g−2+n}(E_{g,n})∈H^{2(2g−2+n)}(M̄_{g,n};Q), where π forgets the spin structure on the moduli of spin curves with L^{⊗2}≅ω_C(Σp_i) and E_{g,n}=−Rπ_*(L^∨) is a vector bundle of rank 2g−2+n (fibre H^1(C,L^∨)). The classes form a cohomological field theory without flat unit.

Built on: Moduli space of r-spin curves; Euler class; Gysin pushforward in cohomology; Moduli stack of stable curves; Cohomological field theory.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MotivicStructuresInModuliOfCurves, after §0.2.  
Needed by 1 paper (not checked):

- [Bertrand Eynard, Elba Garcia-Failde, Alessandro Giacchetto, Paolo Gregori, Danilo Lewanski, *Resurgent large genus asymptotics of intersection numbers*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10037): as Theta class (as in the instance, with E_{g,n} described by fibres H^1(C,L^∨)^∨)

### Normal fan of a polytope

Also: normal fan; inner normal fan; N_τ.  
For a polytope P in a real vector space V, its (inner) normal fan in V^* has, for each nonempty face F of P, the cone σ_F of linear functionals u whose minimum on P is attained on a set containing F; it is a complete fan, rational when P is rational, with σ_F of dimension dim V−dim F. The outer normal fan uses maxima and is its negative.

Built on: Fan; Face of a convex polyhedron; Rational convex polyhedron.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [ConeComplexesAndSubdivisions §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConeComplexesAndSubdivisions); [ConeComplexesAndSubdivisions §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConeComplexesAndSubdivisions) (same); [AnalyticToricGeometryPartII §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticToricGeometryPartII).  
Status of the work: defined in ConeComplexesAndSubdivisions §7.1.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Normal fan of a polytope (normal fans of lattice polytopes τ in Λ_{τ,R}, minimum or maximum convention)

### Normal ordering

Also: Wick ordering; :·:.  
For products of modes of free fields (bosonic Heisenberg modes or fermions), the normally ordered product :a_1⋯a_m: places creation operators (negative modes) to the left of annihilation operators (nonnegative modes, which kill the vacuum) without commutator corrections, with the sign of the permutation for fermions; for fields, :A(z)B(z):=A(z)_+B(z)+B(z)A(z)_−. Normal ordering makes infinite sums of products of modes well defined on Fock spaces; conventions for zero modes and vacuum subtraction vary.

Built on: Heisenberg vertex algebra; Vertex algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AffineLieAlgebras §A5.4 The smooth/completed module equivalence, completed centers and fields](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AffineLieAlgebras) (narrower).  
Status of the work: planned for AffineLieAlgebras, after §A7.1.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Normal ordering (bosonic differential modes with J_0=0, and fermionic bilinears with sign and vacuum subtraction)

### Normal representation at a stack point

Also: Normal space.  
At a closed rational point x of a locally noetherian algebraic stack, let I define its residual gerbe BG_x. The conormal sheaf I/I² is a G_x-module, and its linear dual is the normal representation N_x, also regarded as its associated affine space.

Built on: Classifying stack; Noetherian algebraic stack; Quasi-coherent sheaf; Residual gerbe.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StackPointsAndResidualGerbes §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (same).  
Needed by 1 paper (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Normal representation (finite-dimensional normal representation at a closed rational point)

### Normalized length

Also: Faltings normalized length; λ_∞.  
Let A_∞ be the union (or completion) of a tower of finite extensions A_n of a d-dimensional complete regular local ring A obtained by adjoining p^n-th roots of a regular system of parameters, so that A_n/m_AA_n has length p^{nd}. For a finitely presented A_∞-module M killed by a power of m_A and descended from a finite-length A_n-module M_n, its normalized length is length(M_n)/p^{nd}, independent of n; it is extended to finitely generated modules by the infimum over finitely presented modules surjecting onto them and to arbitrary modules by the supremum over finitely generated submodules, with values in [0,∞].

Built on: Regular system of parameters; Integral perfectoid ring.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AInfCohomology §Normalized length over a rank-one valuation ring](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower).  
Status of the work: planned for DirectSummandsAndBigCohenMacaulay, after §3.2.  
Needed by 1 paper (not checked):

- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as Faltings normalized length (modules over the paper's perfectoid parameter tower A_∞^nc, extended to A_∞-modules by restriction)

### Normalized Nash blowup

Also: normalized Nash transformation.  
The normalized Nash blowup of X is the normalization of its Nash blowup followed by the Nash projection to X. Its iterates apply this whole operation at every step, starting with X, rather than normalizing only once at the end.

Built on: Nash blowup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NashBlowups §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups) (same); [NashBlowups §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups) (same).  
Needed by 1 paper (not checked):

- [Federico Castillo, Daniel Duarte, Maximiliano Leyton-Álvarez, Alvaro Liendo, *Nash blowup fails to resolve singularities in dimensions four and higher*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.7): as Normalized Nash blowup (iteration with normalization at every step)

### Normalized volume of a valuation

Also: Normalized volume; Local volume; vôl.  
For a klt singularity x∈(X,Δ) of dimension n and a valuation v centered at x, the normalized volume is vôl(v)=A_{X,Δ}(v)^n·vol(v) if A_{X,Δ}(v)<∞ and +∞ otherwise; it is invariant under v↦cv. The local volume of the singularity is the infimum of vôl over Val_{X,x}; it is positive, and minimizers exist and are unique up to scaling (theorems).

Built on: Volume of a valuation; Log discrepancy; Kawamata log terminal pair.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Normalized volume (klt log pairs; local volume as infimum, minimizers up to scaling)

### Null locus of a nef line bundle

Also: Exceptional locus of a nef line bundle.  
For a nef line bundle L on a proper scheme X over S, its relative null locus is the union of closed integral subschemes V⊂X for which L|_V is not big on the generic fiber over its image in S. Whenever this union is closed, equip it with its reduced induced structure; over a field in the projective case the condition is equivalently vanishing of the top self-intersection of L on V.

Built on: Nef divisor; Big divisor; Intersection number.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §1.7.  
Needed by 1 paper (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Exceptional locus of a nef line bundle (relative null locus on proper schemes)

### Numerical curve subspace of a subvariety

Also: N₁(Z,X); Image of N₁(Z) in N₁(X).  
For a projective variety (or proper scheme) X over a field and a closed subvariety i:Z↪X, N₁(Z,X)⊆N₁(X) is the image of the proper pushforward i_*:N₁(Z)→N₁(X) of real one-cycles modulo numerical equivalence, i.e. the ℝ-linear span in N₁(X) of the classes of the integral curves contained in Z.

Built on: Numerical equivalence; Chow functoriality; Cone of curves.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §1.4.  
Needed by 1 paper (not checked):

- [C. Casagrande, *Fano 4-folds with \(b_{2}>12\) are products of surfaces*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01236-6): as Numerical curve subspace (closed reduced subvarieties, chiefly prime divisors, of a smooth Fano 4-fold)

### Numerical equivalence of curves

Also: N_1(X); N_1(X/S); Numerical class of a curve; Space of 1-cycles modulo numerical equivalence.  
For a proper scheme X over a field (or proper X→S), two real 1-cycles (finite R-combinations of integral proper curves, contracted over S in the relative case) are numerically equivalent if they have the same intersection number with every Cartier divisor. N_1(X)_R is the quotient: it is dual to N^1(X)_R under the intersection pairing and finite-dimensional by the theorem of the base. The class of a curve is its image.

Built on: Intersection number; Real Cartier divisor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (wider); [MotivesAndAlgebraicCycles §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Needed by 1 paper (not checked):

- [Eric Jovinelly, Brian Lehmann, Eric Riedl, *Optimal bounds in Bend-and-Break*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10033): as Numerical equivalence of curves (absolute N_1(X)_R of a proper variety)

### Numerically trivial line bundle

A line bundle L on a proper scheme is numerically trivial if its restriction to every integral proper curve has degree zero. For geometric numerical triviality the condition is applied after extension to an algebraic closure.

Built on: Degree of a line bundle; Invertible sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (wider).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Numerically trivial invertible sheaf (canonical bundles and Picard groups of surfaces)

### Numerically trivial Picard subgroup

Also: Picard tau subgroup.  
For a proper scheme with representable Picard functor, Pic^τ is the subgroup parametrizing line bundles with numerically trivial geometric class. In the usual smooth proper setting it is the union of components whose image in the Néron–Severi group is torsion, and is an open subgroup of the Picard scheme.

Built on: Numerically trivial line bundle; Picard scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (same); [AlgebraicModuliForArithmeticGeometryPartII §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (wider); [TopologicalMirrorSymmetryForHitchinSystems §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (wider).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Numerically trivial Picard subgroup (length-two Pic^τ of Enriques surfaces)

### Open gluing data

Also: PM(τ); piecewise multiplicative map; s=(s_{ωτ}); lifting condition.  
For an integral tropical manifold (B,P), PM(τ) is the group of C^×-valued functions on the integral points of the localized fan τ^{-1}Σ_v that restrict to monoid homomorphisms on each maximal cone, compatibly on overlaps (equivalently toric automorphisms of V(τ)=Spec C[τ^{-1}Σ_v]). Open gluing data are families s=(s_{ωτ}), s_{ωτ}∈PM(τ) for ω⊆τ, with s_{ττ}=1 and s_{ωρ}=s_{τρ}·s_{ωτ}|_ρ; two are cohomologous if they differ by a coboundary t_τ(t_ω|_τ)^{-1}, and the lifting condition imposes compatibility with the monodromy.

Built on: Integral tropical manifold; Monoid ring of a fan; Monodromy of an integral affine structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Piecewise multiplicative map and open gluing data (open gluing data with the lifting condition and trivial obstruction class)

### Open positroid variety

Also: Positroid stratum; Open positroid cell.  
For f∈B_{k,n}, the open positroid variety Π°_f⊂Gr(k,n) consists of the row spaces of full-rank k×n matrices whose n-periodically extended columns A_i satisfy f(i)=min{j≥i: A_i∈span(A_{i+1},…,A_j)}, with its reduced locally closed structure. It is the projection of an open Richardson variety of the flag variety, and equals an intersection of n cyclically rotated Schubert cells; the top stratum Π°_{k,n} is where all cyclically consecutive maximal minors are nonzero.

Built on: Bounded affine permutation; Schubert cell; Open Richardson variety; Flag variety of a reductive group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: positroid combinatorics: plabic graphs, decorated and bounded affine permutations, pipe dreams.  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Open positroid variety (general, over C, with the top stratum Π°_{k,n})

### Operational Chow class of a piecewise polynomial

Also: Φ: sPP(Σ)→CH^*_op; piecewise polynomial to Chow map.  
For a log smooth stack X with tropicalization Σ_X (e.g. a toroidal embedding or a toric variety), there is a ring homomorphism Φ from strict piecewise polynomials on Σ_X to the operational Chow ring CH^*_op(X)_Q sending a strict piecewise linear function α to c_1(O_X(α)) (for simplicial Σ, the Courant function of a ray to its boundary divisor class) and extended multiplicatively; for toric varieties it is Payne’s isomorphism with equivariant Chow cohomology followed by forgetting equivariance. Compatibility with pullback along subdivisions gives Φ:PP(Σ_X)→logCH^*(X).

Built on: Piecewise polynomial function on a cone stack; Bivariant Chow group; Logarithmic Chow ring; Logarithmic modification; Chern class; Piecewise linear function.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ToroidalEmbeddings, after §8.1.  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Piecewise polynomial to Chow map (sPP(Σ̃)→CH^*_op(M̃) for log modifications of M̄_{g,n}, and PP(Σ_{M̄_{g,n}})→logCH^*(M̄_{g,n}))

### Opposite Borel subgroup

For a connected reductive group G with maximal torus T and Borel subgroup B⊃T, the opposite Borel subgroup B^- is the unique Borel subgroup containing T with B∩B^-=T. Its roots are the negatives of those of B, and B^-=ẇ_0Bẇ_0^{-1} for the longest Weyl group element w_0.

Built on: Relative Weyl group.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [GroupSchemesOverABase §Flags and line bundles.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroupSchemesOverABase) (narrower); [ChevalleyGroups §3.2 The unipotent radical and Borel subgroup](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ChevalleyGroups) (narrower).  
Status of the work: defined in ChevalleyGroups §3.2.  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Opposite Borel subgroup (complex semisimple groups)

### Orbifold Euler characteristic

Also: Virtual Euler characteristic; Stacky Euler characteristic; Harer–Zagier Euler characteristic.  
For a finite-type Deligne–Mumford stack or orbifold X admitting a finite étale cover Y→X by a space (or a group Γ with a torsion-free finite-index subgroup Γ′ of finite type), the orbifold Euler characteristic is the rational number χ^orb(X)=χ(Y)/deg(Y→X) (resp. χ(Γ′)/[Γ:Γ′]), independent of the cover. It weights points by reciprocal stabilizer orders (χ^orb([M/G])=χ(M)/|G| for a finite group G), unlike the Euler characteristic of the coarse space; for M_g it equals the virtual Euler characteristic of the mapping class group.

Built on: Deligne–Mumford stack; Topological Euler characteristic; Moduli stack of smooth pointed curves.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [FinitenessAndDualityOfGroups §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FinitenessAndDualityOfGroups) (narrower); [FuchsianOrbifolds §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifolds) (narrower).  
Status of the work: defined in FinitenessAndDualityOfGroups §8.4.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Orbifold Euler characteristic (χ_orb(M_g), g≥2, via a torsion-free finite-index level cover)

### Orbifold Hodge number

Also: Stringy Hodge number.  
The compact-support orbifold cohomology with a finite gerbe twist is, as a graded Hodge object, the direct sum over inertia sectors Z of H_c^i(Z,L_α), assigning total degree i+2age(Z) and shifting each Hodge bidegree by (age(Z),age(Z)). Its Hodge numbers are the dimensions of the corresponding Hodge and weight graded pieces, keeping cohomological degree when the cohomology is mixed. Rationally indexed bidegrees are bookkeeping for fractional ages, not an assertion that fractional Tate twists exist as ordinary Hodge structures.

Built on: Inertia stack; Age of a finite-order automorphism; Hodge number; Transgression of a gerbe to inertia.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [TopologicalMirrorSymmetryForHitchinSystems §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower); [TopologicalMirrorSymmetryForHitchinSystems §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower); [TopologicalMirrorSymmetryForHitchinSystems §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower).  
Status of the work: defined in TopologicalMirrorSymmetryForHitchinSystems §5.2.  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Stringy Hodge number (gerbe-twisted sector Hodge numbers with compact supports)

### Orbifold Hodge–Deligne polynomial

Also: Twisted stringy E-polynomial; Orbifold E-polynomial.  
For a smooth complex Deligne–Mumford quotient stack X with finite stabilizers and a finite banded gerbe α, let L_α be its transgressed character local system on inertia. Define E_orb,c(X,α;u,v)=Σ_Z E_c(Z,L_α;u,v)(uv)^{age(Z)}, over connected inertia sectors Z. Rational exponents are allowed; trivial α gives the untwisted invariant, and the term stringy E-polynomial here uses this quotient-orbifold convention.

Built on: Inertia stack; Transgression of a gerbe to inertia; Age of a finite-order automorphism; Hodge–Deligne polynomial.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TopologicalMirrorSymmetryForHitchinSystems §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (same); [TopologicalMirrorSymmetryForHitchinSystems §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Twisted stringy E-polynomial (μ_r-gerbe-twisted compact-support orbifold E-polynomial of a smooth tame quotient)

### Orbit of a point under a rational self-map

Also: Forward orbit; O_f(x); Zariski dense orbit.  
For a variety X over a field k, a rational self-map f:X⇢X and x∈X(k), the forward orbit is O_f(x)={f^n(x):n≥0}; it is well defined if f is defined at f^n(x) for every n≥0, which is automatic for endomorphisms. The orbit is Zariski dense if its Zariski closure is X.

Built on: Algebraic variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ArithmeticDynamics §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Status of the work: planned for ArithmeticDynamics, after §0.1.  
Needed by 1 paper (not checked):

- [Junyi Xie, *The existence of Zariski dense orbits for endomorphisms of projective surfaces*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1004): as Orbit of a point under a self-map of a variety (k-points of varieties under rational self-maps and endomorphisms; Zariski density)

### Order of an ideal along a divisor

Also: ord_E(a); Valuation of an ideal.  
For a valuation v of the function field of X with center on X (e.g. v=ord_E for a prime divisor E over X) and a nonzero coherent ideal a, v(a)=min{v(h): h∈a_ξ} at the center ξ, equivalently computed on any generating set; for E on a model f:Y→X, ord_E(a) is the coefficient of E in the divisor of aO_Y. It extends to ℝ-ideals by ord_E(∏a_i^{r_i})=Σr_i ord_E(a_i).

Built on: Prime divisor over a variety; R-ideal.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [JetSchemesAndArcSpaces §7.4 Discrepancies of pairs; Mather and Mather–Jacobian discrepancies](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces) (narrower).  
Status of the work: defined in JetSchemesAndArcSpaces §7.4.  
Needed by 1 paper (not checked):

- [Yusuke Nakamura, Kohsuke Shibata, *A counterexample to the PIA conjecture for minimal log discrepancies*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0057): as Order of an ideal (divisorial valuations ord_E and ℝ-ideals)

### Order of an ideal along an arc

Also: ord_I; contact order; order function of a Cartier divisor ord_D.  
For a quasi-coherent ideal sheaf I on a scheme or algebraic stack Y and an arc φ:Spec K[[t]]→Y, ord_I(φ)∈N∪{∞} is the t-adic order of the ideal φ^*I·K[[t]], i.e. the n with φ^*I·K[[t]]=(t^n), and ∞ if it is zero. For an effective Cartier divisor D, ord_D=ord_{O(−D)}, and for D=D_+−D_− one sets ord_D=ord_{D_+}−ord_{D_−} where both are finite.

Built on: Arc space; Quasi-coherent sheaf; Cartier divisor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [JetSchemesAndArcSpaces §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces) (narrower).  
Status of the work: planned for JetSchemesAndArcSpaces, after §4.4.  
Needed by 1 paper (not checked):

- [Matthew Satriano, Jeremy Usatine, *Crepant resolutions of log-terminal singularities via Artin stacks*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0021): as Order function of an ideal sheaf along arcs (ideal sheaves and Cartier divisors on schemes and Artin stacks)

### Order of contact of an arc

Also: Contact order of an arc; Order of an arc along a divisor; ord_γ(D).  
For an arc γ:Spec K[[t]]→X and an effective Cartier divisor D with local equation f near γ(0), ord_γ(D)=ord_t(γ*f)∈N∪{∞}, the t-adic order of the pulled-back power series (∞ when γ*f=0). It is independent of the local equation, since units pull back to units; for an ideal sheaf take the minimum over local generators.

Built on: Arc space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [JetSchemesAndArcSpaces §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces).  
Status of the work: defined in JetSchemesAndArcSpaces §7.2.  
Needed by 1 paper (not checked):

- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Order of contact (effective Cartier divisors; for plane curves ord_t f(x(t),y(t)))

### Orientation of a graph

Also: orientation in a graph complex; edge ordering up to sign; det of the edge set.  
In Kontsevich-type graph complexes an orientation of a graph is a generator of a one-dimensional orientation line: in the even-edge convention a total ordering of (a specified set of) the edges up to even permutations, i.e. a generator of det(R^E); in the odd convention an ordering of the vertices together with directions of the edges (or an ordering of half-edges), up to sign. The complex is spanned by oriented graphs modulo isomorphism and (Γ,−o)=−(Γ,o), so graphs with an orientation-reversing automorphism vanish.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [MotivicStructuresInModuliOfCurves §10.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves) (narrower).  
Status of the work: defined in MotivicStructuresInModuliOfCurves §10.7.  
Needed by 1 paper (not checked):

- [Sam Payne, Thomas Willwacher, *Weight 2 compactly supported cohomology of moduli spaces of curves*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0003): as Orientation of a graph in a graph complex (total ordering of the structural edges up to sign)

### Outer automorphism sheaf

For a reductive group scheme G over S, Aut(G) is the sheaf of group-scheme automorphisms on the base-change site, and Inn(G) is the image of conjugation, identified with G/Z(G). The outer automorphism sheaf is the quotient Out(G)=Aut(G)/Inn(G). For a split pinned form, pinning-preserving automorphisms give a section and identify Out(G) with automorphisms of its based root datum.

Built on: Reductive group scheme; Adjoint group; Based root datum.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ReductiveGroups §9D.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups); [ReductiveGroupsPartIII §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartIII).  
Status of the work: planned for ReductiveGroups, after §9D.8.  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Outer automorphism sheaf (outer-automorphism quotient sheaf split by a pinning)

### Outer form of a reductive group

Also: Pinned outer form.  
For a split pinned reductive group G_0, the pinning gives a section Out(G_0)→Aut(G_0). An outer form associated to an Out(G_0)-torsor P is the descended group P×^{Out(G_0)}G_0, using that section. It inherits the descended Borel, torus and pinning data; a general form may require an additional inner twist.

Built on: Pinning; Outer automorphism sheaf; Contracted product.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [ReductiveGroups §9D.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups).  
Status of the work: planned for ReductiveGroups, after §9D.8.  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Outer form (outer twist of a split pinned group by an Out-torsor on a curve)

### p-complete arc topology

A ring map A→B is a p-complete arc cover if every map A→V to a p-adically complete valuation ring of rank at most one lifts to B after a faithfully flat extension V→V′ of valuation rings of rank at most one. These covers generate the p-complete arc topology, with families interpreted by the corresponding lifting condition.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArcTopologyAndDescent §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArcTopologyAndDescent) (wider).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as p-complete arc topology (general)

### p-core of a partition

Also: p-core; core_p(λ).  
For a partition λ and an integer p≥2, a rim p-hook of λ is a connected set of p boxes on the rim (boxes (i,j) of λ with (i+1,j+1)∉λ) whose removal leaves a partition. The p-core of λ is the partition obtained by successively removing rim p-hooks until none can be removed; it does not depend on the choices made.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [SymmetricGroupBlocks §Layer 0: abaci, cores and ordered quotients](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricGroupBlocks) (narrower).  
Status of the work: defined in SymmetricGroupBlocks (Layer 0).  
Needed by 1 paper (not checked):

- [Claudiu Raicu, Keller VandeBogert, *Stable sheaf cohomology on flag varieties*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1071): as p-core of a partition (p a prime)

### p-incompressible cover

Also: p-incompressibility.  
A finite cover Y→X of an integral variety is p-incompressible if its essential p-dimension equals dim X. Thus allowing prime-to-p auxiliary extensions does not permit descent to a base of smaller dimension.

Built on: Essential p-dimension.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fields and their Galois cohomology: primary, purely transcendental and locally finite extensions, differential fields, essential dimension, and Kato's ramification of Galois cohomology classes.  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as p-incompressibility (finite covers of varieties with maximal essential p-dimension)

### P-number

Also: π-number.  
For a set P of prime numbers, a P-number is a positive integer all of whose prime divisors belong to P. The integer 1 is a P-number for every P, including the empty set.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocalFieldsRamificationPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalFieldsRamificationPartII) (same); [AdicCoefficientsAndComparisonsPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisonsPartII) (same).  
Needed by 1 paper (not checked):

- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as P-number (general)

### p-power torsion subsheaf

Also: p-primary torsion sheaf; J[p^∞]; p-primary torsion subgroup; μ_{p^∞}.  
For a sheaf of abelian groups J on a site (e.g. a commutative group scheme or rigid group) and a prime p, J[p^n]=ker([p^n]:J→J) and the p-power torsion subsheaf is J[p^∞]=colim_n J[p^n]=∪_n J[p^n]. For J=G_m it is μ_{p^∞}, the sheaf of p-power roots of unity.

Built on: Multiplicative group sheaf.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ModularIwasawaMainConjectures §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularIwasawaMainConjectures); [HodgeTateAndCanonicalSubgroups §0.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups); [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.2.25](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory).  
Status of the work: planned for EtaleCohomologyFoundations, after §F.0.3.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as p-primary torsion sheaf (J[p^∞] of the regular centralizer and μ_{p^∞}; P[p^∞]=ν*R¹f_ét,*J[p^∞])

### p-typical formal group law

Also: p-typical law.  
A one-dimensional commutative formal group law F over a Z_(p)-algebra R is p-typical if, when R is torsion-free, its logarithm has the form log_F(x)=Σ_{i≥0} l_i x^{p^i} with l_0=1; in general, if it is a base change of the universal p-typical law, whose coefficient ring (generated by the coefficients of log^{-1}(log x+log y) with log x=x+Σ l_i x^{p^i}) is the polynomial ring Z_(p)[v_1,v_2,…]. Every formal group law over a Z_(p)-algebra is strictly isomorphic to a p-typical one (Cartier).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BordismFormalGroups §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (same); [BordismFormalGroups §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BordismFormalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as p-typical formal group law (over Z_(p)-algebras, via the universal p-typical law)

### Parabolic degree

Also: pardeg.  
For a parabolic vector bundle E with flags E_{ij} and weights α_{ij} at the points x_j, pardeg(E)=deg(E)+Σ_jΣ_iα_{ij}dim(E_{ij}/E_{i+1,j}). It reduces to the ordinary degree when all weights vanish.

Built on: Parabolic vector bundle; Degree of a line bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MappingClassGroupsAndCanonicalRepresentations §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (same).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Parabolic degree (general)

### Parabolic Higgs bundle

Also: Quasi-parabolic Higgs bundle; Higgs bundle with flags.  
For a curve C with marked points (fixed or varying) and a line bundle D, a parabolic D-twisted Higgs bundle is a Higgs bundle (E,θ) with a flag (quasi-parabolic structure) F_• in each marked fibre E_x preserved by θ_x (weakly parabolic; strongly parabolic if θ_x(F_i)⊂F_{i+1}); for principal G-bundles it is a reduction to a parabolic subgroup at x compatible with θ. Optional parabolic weights define parabolic slope stability.

Built on: Higgs bundle; Slope stability; Torsor.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MappingClassGroupsAndCanonicalRepresentations §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations).  
Status of the work: planned for EndoscopicTransferAndUnitaryTraceComparison, after §3.6.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Parabolic Higgs bundle (complete flag at a varying point x preserved by θ_x, no weights, stability of the underlying Higgs bundle)

### Parabolic induction of sheaves

Also: Parabolic induction of character sheaves; Geometric Harish-Chandra induction; Ind_L^G.  
For a parabolic subgroup P⊂G with Levi quotient L, the correspondence L/L ← P/P → G/G of adjoint quotient stacks defines parabolic induction Ind=p_!q^* (pullback along q, proper pushforward along p) from sheaves on L/L to sheaves on G/G; it preserves nilpotent singular support. Conventions differ in shifts and in using p_* (equal to p_! since p is proper on these quotients).

Built on: Levi subgroup; Quotient stack; Direct image with proper support.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Parabolic induction of character sheaves (between Levi quotients L_J of parahorics)

### Parabolic slope stability

Also: Parabolic semistability; Parabolic slope; Mehta–Seshadri stability.  
The parabolic slope of a parabolic bundle of positive rank is parμ(E)=pardeg(E)/rank(E). E is parabolic semistable (resp. stable) if parμ(F)≤parμ(E) (resp. <) for every proper nonzero subbundle F with its induced parabolic structure. By Mehta–Seshadri, stable parabolic bundles of parabolic degree zero correspond to irreducible unitary representations of π_1(C∖D) with prescribed local monodromy.

Built on: Parabolic degree; Parabolic vector bundle; Slope stability.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [MappingClassGroupsAndCanonicalRepresentations §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (narrower).  
Status of the work: defined in MappingClassGroupsAndCanonicalRepresentations §5.2.  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Parabolic semistability (parabolic semistability of nonzero parabolic bundles); Parabolic slope (the parabolic slope pardeg/rank)

### Parabolic vector bundle

Also: Parabolic bundle; Vector bundle with parabolic structure.  
On a smooth projective curve C with distinct points x_1,…,x_m, a parabolic vector bundle is a vector bundle E with, at each x_j, a strictly decreasing flag E_{x_j}=E_{1j}⊋E_{2j}⊋⋯⊋E_{n_j+1,j}=0 of the fibre and real weights 0≤α_{1j}<⋯<α_{n_jj}<1. Subbundles and quotients inherit the induced flags and weights (a step of the induced flag receives the largest weight among the original steps inducing it); equivalent formulations use real-indexed filtered sheaves (Simpson) or orbifold bundles for rational weights.

Built on: Vector bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MappingClassGroupsAndCanonicalRepresentations §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (same).  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Parabolic vector bundle (general, with the stated inheritance convention for sub- and quotient bundles)

### Parametrized tropical curve

Also: tropical map; balanced piecewise integral affine map; multiplicity of an edge; tropical stable map.  
A parametrized tropical curve in N_R=N⊗R (N a lattice) is a pair (Γ,h) of an abstract tropical curve Γ and a continuous map h:Γ→N_R that is integral affine on each edge and leg (its slope along a unit-speed parametrisation is a constant vector of N) and balanced: at every vertex the outgoing slopes sum to zero. The multiplicity (weight) of an edge is the integral length of its slope, edges of slope zero are contracted, and the curve is stable if Γ is.

Built on: Tropical curve; Balancing condition.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §4.4.  
Needed by 1 paper (not checked):

- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as Parametrized tropical curve (general)

### Partially proper morphism of v-stacks

A separated morphism f:Y→X of v-stacks is partially proper if every compatible square with Spa(R,R°)→Y and Spa(R,R+)→X admits a unique extension Spa(R,R+)→Y. Here R is a perfectoid Tate ring and R+⊂R° is any open integrally closed subring; quasicompactness is not part of this condition.

Built on: Separated morphism of v-stacks; Perfectoid space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondEtaleCohomology §C4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondEtaleCohomology) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Partially proper morphism of v-stacks (general)

### Perfect algebraic space

An algebraic space X in characteristic p is perfect if its absolute Frobenius F_X is an isomorphism. Equivalently it admits an étale cover by perfect schemes; over a perfect base field the absolute Frobenius condition is understood on the underlying characteristic-p space, with twists used for relative morphisms.

Built on: Perfection of a scheme.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricSatakeAndFusion §0.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion); [GeometricSatakeAndFusion §0.31](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion).  
Status of the work: planned for SchemeAndStackFoundations, after §1.8.  
Needed by 1 paper (not checked):

- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Perfect algebraic space (general)

### Perfect derived pairing

An R-complex is perfect if it is locally quasi-isomorphic to a bounded complex of finite projective modules, and over an affine ring it can be represented by such a complex. A pairing A⊗ᴸ_R B→R[m] of perfect complexes is perfect if its adjoint A→RHom_R(B,R[m]) is an isomorphism, equivalently if the other adjoint is an isomorphism.

Built on: Derived category; Derived tensor product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalAdicEtaleCohomologyPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomologyPartII) (same); [ClassicalAdicEtaleCohomologyPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomologyPartII) (narrower); [VirtualFundamentalClass §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower).  
Needed by 1 paper (not checked):

- [Bogdan Zavyalov, *Mod-p Poincaré Duality in p-adic analytic geometry*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.2): as Perfect complex and perfect derived pairing (duality over Z_p and Q_p with shift −2d)

### Perfectoid Tate algebra

Also: Completed root polynomial algebra.  
For a complete nonarchimedean field K of residue characteristic p, K⟨T₁^{1/p^∞},…,T_d^{1/p^∞}⟩ is the separated Gauss-norm completion of the union of the polynomial algebras with compatible p-power roots of the variables. Its integral version is the analogous completion over K°; when K is perfectoid this is a perfectoid K-algebra.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [PerfectoidSpaces §P1.30 perfected Tate algebras](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower).  
Status of the work: planned for PerfectoidSpaces, after §P1.30.  
Needed by 1 paper (not checked):

- [Yves André, *Le lemme d’Abhyankar perfectoïde*, Publications Mathématiques de l'IHÉS (2018)](https://pmihes.centre-mersenne.org/volume/PMIHES_2018__127_/): as Completed root polynomial algebra (one variable with all compatible p-power roots; also its integral uncompleted subalgebra)

### Perfectoidization

Also: Perfectoid hull; S_perfd.  
For a p-complete algebra S over a perfectoid ring, its perfectoidization S→S_perfd is the initial map from S to a perfectoid ring when such exists; Bhatt–Scholze construct it from the perfection of relative prismatic cohomology and show that for semiperfectoid S, and for S integral over a perfectoid ring, S_perfd is a discrete perfectoid ring independent of the chosen perfectoid base. In characteristic p it is the colimit perfection of S.

Built on: Integral perfectoid ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PrismaticCohomology §2.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomology) (wider); [PerfectoidTowers §P8.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidTowers) (narrower); [PrismaticCohomology §2.31](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomology) (narrower); [PrismaticCohomology §2.27](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomology) (same); [PerfectoidSpaces §P4.15.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower).  
Needed by 1 paper (not checked):

- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as Perfectoidization (p-complete finite algebras over perfectoid rings, ordinary (non-derived) output)

### Period dimension

Also: Period dimension of a subvariety; Positive period dimension.  
For a polarizable variation of Hodge structure on a complex algebraic variety S with period map Φ:S^an→Γ\D and an irreducible subvariety Z⊂S, the period dimension of Z is the complex dimension of Φ(Z^an), equivalently the generic rank of the differential of Φ restricted to the smooth locus of Z^an. Z has positive period dimension if it is >0 and zero period dimension if Φ is constant on Z.

Built on: Period map; Complex dimension.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ShimuraData, after §3.8.  
Needed by 1 paper (not checked):

- [Gregorio Baldi, Bruno Klingler, Emmanuel Ullmo, *On the distribution of the Hodge locus*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01226-0): as Period dimension (dim_C Φ(Z^an) with Φ arranged proper; HL_pos as union of strict special subvarieties of positive period dimension)

### Perverse microsheaf

Also: Microlocal perverse sheaf; Perv_Y.  
On a complex contact manifold Y (via its symplectization), perverse microsheaves form the abelian subsheaf of categories of microsheaves consisting of objects that, in local contact charts identifying an open of Y with an open of P^*X and after allowed contact transformations, are represented by perverse sheaves on X (with the appropriate shift and twist). The resulting stack Perv_Y corresponds to regular holonomic modules over the microdifferential algebroid under the microlocal Riemann–Hilbert correspondence.

Built on: Microsheaf; Perverse sheaf; Holomorphic contact manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Perverse microsheaf (objects of γ_*μsh_{Ỹ} locally represented by perverse sheaves; contravariant RH identification)

### Perverse sheaf with monodromy

Also: Perverse sheaf with automorphism; Perv_aut; Monodromic perverse sheaf.  
A pair (F,T) of a perverse sheaf F on X and an automorphism T of F, morphisms being morphisms of perverse sheaves commuting with T. Equivalently (by restriction to X×{1} with a shift by one, monodromy along the positive generator of π_1(C^×)) perverse sheaves on X×C^× whose cohomology is locally constant along the C^× fibres. Vanishing-cycle sheaves with their monodromy are the basic examples.

Built on: Perverse sheaf.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MixedHodgeModulesAndIrregularHodgeTheory §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory).  
Status of the work: planned for MixedHodgeModulesAndIrregularHodgeTheory, after §1.4.  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Perverse sheaf with monodromy (C-coefficients, monodromy along the positive generator around zero)

### Phantom subcategory

Also: Phantom category; Universal phantom category; Geometric phantom.  
For a smooth projective variety X, a phantom in D^b Coh(X) is a nonzero admissible subcategory A with K_0(A)=0; some authors additionally require HH_•(A)=0 (and call A a quasi-phantom when K_0(A) is finite with HH_•(A)=0). A is a universal phantom if moreover A⊠D^b Coh(Y)⊂D^b Coh(X×Y) is a phantom for every smooth projective Y.

Built on: Admissible subcategory; Bounded derived category of coherent sheaves; Tensor product of dg categories; Algebraic K-theory.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap TriangulatedGenerationAndDecompositionsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Johannes Krah, *A phantom on a rational surface*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01234-0): as Phantom category (K_0(A)=0 only, no Hochschild-homology condition); Universal phantom category (universal phantom)

### Piecewise linear space

Also: PL space; polyhedral space.  
A piecewise linear space is a Hausdorff space with a sheaf of continuous real-valued functions, locally isomorphic (as a space with a sheaf of functions) to an open subset of a polyhedral set with its sheaf of piecewise linear functions; PL maps are continuous maps pulling PL functions back to PL functions. It may additionally carry a subsheaf L of linear (affine) functions, used for smooth forms and weights.

Built on: Polyhedral complex; Piecewise linear function.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricTopology §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [ConeComplexesAndSubdivisions §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConeComplexesAndSubdivisions) (narrower).  
Status of the work: planned for GeometricTopology, after §1.6.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Piecewise linear space (singular and non-pure-dimensional spaces allowed before weights are imposed)

### Piecewise polynomial function on a cone stack

Also: piecewise polynomial; PP(Σ); strict piecewise polynomial; sPP(Σ).  
For a fan, cone complex or cone stack Σ, a strict piecewise polynomial function is a continuous function on |Σ| whose restriction to each cone is a polynomial with rational coefficients in the integral linear coordinates of that cone, compatibly with face maps; a piecewise polynomial is an element of the colimit over subdivisions, i.e. a function strict on some subdivision. They form a graded Q-algebra; on a log stack X, strict piecewise polynomials on Σ_X are the global sections of Sym^•_Q M̄^gp_X.

Built on: Fan; Cone stack; Subdivision of a cone stack; Piecewise linear function.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ConeComplexesAndSubdivisions, after §6.2.  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Piecewise polynomial function (fans with full-dimensional maximal cones and subdivisions of Σ_{M̄_{g,n}}, as compatible families (f_Γ))

### Piecewise smooth form on a Berkovich analytic space

Also: piecewise smooth analytic form; PS_X^{p,q}.  
On a k-analytic space X a piecewise smooth (p,q)-form is locally a pullback t_f^*α of a piecewise smooth superform α on the tropicalization t_f(U), for toric coordinates f on an open U, two presentations being identified when their restrictions agree after passing to a common refinement of toric coordinates. These glue to a sheaf PS_X^{p,q} containing the Chambert-Loir–Ducros smooth forms.

Built on: Tropicalization map; Piecewise smooth superform; Tropicalization of a Berkovich analytic space; Smooth form on a Berkovich analytic space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §4.1.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Piecewise smooth analytic form (general)

### Piecewise smooth superform

Also: pws form; PS^{p,q}.  
On a polyhedral set or PL space, a piecewise smooth (p,q)-superform is given, on some locally finite polyhedral subdivision, by smooth superforms on the cells whose restrictions to common faces agree, two such data being identified after common refinement. They form a sheaf PS^{p,q} containing the smooth superforms, with cellwise pullback along PL maps; compact support means compact closed support.

Built on: Superform; Polyhedral complex; Piecewise linear space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §4.4.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Piecewise smooth superform (general)

### Pipe dream

Also: RC-graph; Grassmannian pipe dream.  
A pipe dream is a filling of the cells of a staircase or Young diagram by crosses and elbows; following the strands that enter along one boundary through the crosses and turns gives a permutation, and reduced pipe dreams for w index the monomials of the Schubert polynomial. The shape, boundary labelling and direction of travel are conventions; for Grassmannian shapes one fills a Young diagram λ, and the all-crosses filling realizes the Grassmannian permutation of λ.

Built on: Grassmannian permutation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: positroid combinatorics: plabic graphs, decorated and bounded affine permutations, pipe dreams.  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Pipe dream (fillings of a Young diagram, strands from the southeast to the northwest boundary, the paper's Grassmannian-shape convention)

### Plane curve singularity

Also: Plane curve germ; Formal plane curve germ; Plane branch; Unibranch plane curve germ.  
A formal (or analytic) plane curve germ is the germ at the origin of the curve defined by a nonzero non-unit f∈K[[x,y]] (or C{x,y}), taken up to units and formal (or analytic) changes of coordinates. It is singular if its multiplicity, the order of f, is at least two, and it is a branch (irreducible, unibranch) if f is irreducible. The embedded germ, and not only its abstract curve, is the datum.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CanonicalModelsAndGonality §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality).  
Status of the work: planned for CanonicalModelsAndGonality, after §4.5.  
Needed by 1 paper (not checked):

- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Formal plane curve germ (irreducible singular formal germs over C)

### Plane partition

Also: 3D partition; Solid Young diagram.  
A plane partition is an array (π_{i,j})_{i,j≥1} of nonnegative integers with finitely many nonzero entries, weakly decreasing along rows and columns; its size is Σπ_{i,j}. Equivalently it is a finite order ideal (downward-closed subset) of N^3; p_3(d) counts those of size d, with p_3(0)=1.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [SymmetricFunctions §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions) (narrower).  
Status of the work: planned for SymmetricFunctions, after §3.5.  
Needed by 1 paper (not checked):

- [Tudor Pădurariu, Yukinobu Toda, *Categorical and K-theoretic Donaldson–Thomas theory of C3 (part I)*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0048): as Plane partition (counting function p_3(d))

### Plethystic exponential

In a complete filtered Q-algebra with continuous Adams operations ψ^m that make the following sums converge, define Exp(f)=exp(Σ_{m≥1}ψ^m(f)/m) for f in the augmentation ideal. It maps addition to multiplication and takes the augmentation ideal into 1 plus that ideal. Convergence holds, for example, when ψ^m raises positive formal-variable degree by a factor of m.

Built on: Adams operation.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [HabiroNahmSeries §5.8 The plethystic exponential over complete Adams-filtered algebras.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HabiroNahmSeries) (narrower); [HabiroCyclotomicCompletions §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HabiroCyclotomicCompletions) (narrower); [SymmetricFunctions §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions) (narrower).  
Status of the work: defined in HabiroNahmSeries §5.8.  
Needed by 1 paper (not checked):

- [Olivier Schiffmann, *Indecomposable vector bundles and stable Higgs bundles over smooth projective curves*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p06): as Plethystic exponential (formal Q-lambda-ring series with Adams substitutions on z and T)

### Plethystic logarithm

In the same complete filtered Q-algebra with Adams operations, define Log(g)=Σ_{m≥1}μ(m)ψ^m(log g)/m for g in 1 plus the augmentation ideal, where μ is the number-theoretic Mobius function. Under the formal-degree convergence hypotheses it is inverse to the plethystic exponential. The inner log is the ordinary power-series logarithm, while Log is the plethystic operation.

Built on: Adams operation; Plethystic exponential.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivicStructuresInModuliOfCurves §From HabiroNahmSeries](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves) (same); [SymmetricFunctions §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions) (narrower); [HabiroNahmSeries §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HabiroNahmSeries) (narrower).  
Needed by 1 paper (not checked):

- [Olivier Schiffmann, *Indecomposable vector bundles and stable Higgs bundles over smooth projective curves*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p06): as Plethystic logarithm (Möbius inverse of the plethystic exponential on formal series)

### Plt type pair

Also: Potentially plt pair.  
An effective pair (X,Δ) on a normal variety, with K_X+Δ not assumed Q-Cartier, is of plt type if every point has a neighbourhood U and an effective Q-divisor D on U such that K_U+Δ|_U+D is Q-Cartier and (U,Δ|_U+D) is plt.

Built on: Purely log terminal pair; Log pair; Rational Cartier divisor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MultiplierIdealsOfPairsAndPointSeparation, after §9.10a.  
Needed by 1 paper (not checked):

- [Ziquan Zhuang, *Direct summands of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01281-1): as Plt type pair (effective rational pairs, local boundary)

### Point count of an algebraic stack

For an algebraic stack X over F_q with a finite groupoid of rational points, its stack point count is #X(F_q)=Σ_[x∈X(F_q)]1/|Aut_Fq(x)|. It counts rational objects up to rational isomorphism and need not equal the number of rational points of a coarse moduli space.

Built on: Algebraic stack; Groupoid cardinality.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [WeilConjectures §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures) (same); [WeilConjectures §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures) (wider); [WeilConjectures §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures) (same).  
Needed by 1 paper (not checked):

- [Jonas Bergström, Carel Faber, Sam Payne, *Polynomial point counts and odd cohomology vanishing on moduli spaces of stable curves*, Annals of Mathematics 199 (2024), no. 3](https://annals.math.princeton.edu/2024/199-3/p07): as Point count of an algebraic stack (finite-field rational objects of pointed-curve moduli stacks)

### Pointed connected stack

Also: Pointed connected higher stack; Pointed stack; Connected stack; Pointed connected object of an ∞-topos.  
For a sheaf of spaces X on a site (e.g. a higher stack on affine A-schemes with the fpqc topology), a pointing is a map *→X from the final sheaf, so pointed stacks form the coslice ∞-category under *. X is connected if its sheaf π_0(X), the sheafification of U↦π_0(X(U)), is the final sheaf; for pointed X this is equivalent to the point *→X being an effective epimorphism.

Built on: Infinity-categorical sheaf; Homotopy sheaf of a pointed stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Pointed connected higher stack (fpqc higher stacks over a ring A pointed by Spec A; k-schemes with a rational point)

### Pointed representable presheaf

Also: U_+; representable motivic space with a disjoint base point.  
For U∈Sm_k, U_+ is the simplicial presheaf T↦Hom_k(T,U)⊔{∗}, simplicially constant and pointed by the added point; pointed maps U_+→Y correspond to Y(U) by Yoneda. A pointed scheme (U,u) instead gives the representable presheaf pointed by u.

Built on: Category of smooth schemes.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchemeKTheoryOperations §6.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperations).  
Status of the work: planned for SchemeKTheoryOperations, after §6.9.  
Needed by 1 paper (not checked):

- [Jean Fasel, *Suslin’s cancellation conjecture in the smooth case*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0076): as Pointed representable presheaf (general; A^d−0 pointed at (0,…,0,1))

### Polyhedral current

Also: polyhedral supercurrent; δ-preform.  
A polyhedral current on a polyhedral set (or PL space) is a linear functional on compactly supported piecewise smooth superforms that is locally a locally finite sum Σ_σ α_σ∧[σ,μ_σ], with α_σ smooth superforms and [σ,μ_σ] integration over the cell σ with weight μ_σ, identified after subdivision. On a pure n-dimensional space a (p,q)-coefficient on a codimension-c cell gives tridegree (p,q,c) and bidegree (p+c,q+c).

Built on: Polyhedral complex; Superform; Polyhedral weight; Piecewise smooth superform.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §4.4.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Polyhedral current (sheafified local expressions; no purity or linear structure required to define it)

### Polyhedral weight

Also: weight on a polyhedron; weighted PL space.  
A weight on a d-dimensional polyhedron σ with direction space N_σ is a positive Haar measure on N_σ or, dually, on M_σ=Hom(N_σ,R), equivalently a nonzero element of det N_σ up to sign; it defines integration of (d,d)-superforms over σ. A pure weighted polyhedral complex or PL space carries weights on its top-dimensional cells, compatible under subdivision.

Built on: Polyhedral complex; Piecewise linear space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TropicalAndBerkovichArithmetic §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §4.4.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Polyhedral weight (real weights, no integral lattice; Haar measure on the dual M_σ)

### Polynomial functor

Also: Strict polynomial functor (Friedlander–Suslin); Homogeneous polynomial functor of degree d; Category P_d; Pol_d.  
A strict polynomial functor of degree d over a field k is a functor P on finite-dimensional k-vector spaces together with, for all V,W, polynomial maps Hom(V,W)→Hom(P(V),P(W)) of degree ≤d (elements of S^*(Hom(V,W)^∨)⊗Hom(P(V),P(W))) compatible with composition and identities; it is homogeneous of degree d if these maps are homogeneous of degree d. Homogeneous ones form an abelian category P_d (morphisms natural transformations) with tensor products and composition, and evaluation V=k^n gives a polynomial GL_n-representation, an equivalence P_d≃S(n,d)-mod for n≥d.

Built on: Polynomial representation of GL_n.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ModularSchurWeyl, after Layer 2.  
Needed by 1 paper (not checked):

- [Claudiu Raicu, Keller VandeBogert, *Stable sheaf cohomology on flag varieties*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1071): as Polynomial functor (naive definition over an algebraically closed field (Hom maps are polynomial maps), with P_d, composition, tensor products and evaluation on k^n)

### Polynomial functor applied to a vector bundle

Also: P(E); Schur functor of a vector bundle; Schur functor of a locally free sheaf.  
For a strict polynomial functor P and a locally free sheaf E of finite rank r on a scheme X, P(E) is the locally free sheaf obtained by applying P on local trivializations, with transition functions acting through the polynomial GL_r-representation P(k^r); equivalently the bundle associated to the frame GL_r-torsor of E and that representation. It is functorial in E, compatible with tensor products and composition of functors, and inherits equivariant structures.

Built on: Polynomial functor; Vector bundle; Torsor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [SchemeKTheoryOperations §6.3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperations) (narrower); [SchemeKTheoryOperations §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperations) (narrower); [AutomorphicBundles §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicBundles).  
Status of the work: defined in AutomorphicBundles §0.4.  
Needed by 1 paper (not checked):

- [Claudiu Raicu, Keller VandeBogert, *Stable sheaf cohomology on flag varieties*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1071): as Polynomial functor applied to a locally free sheaf (cotangent sheaf of projective space and flag varieties, GL_n-equivariant)

### Polynomial point count

A scheme or algebraic stack over Z has polynomial point count if a polynomial P(t)∈Q[t] gives its point count over every finite field as P(q). Variants over a smaller base or excluding finitely many characteristics must state that restriction explicitly; for stacks use groupoid-weighted counts.

Built on: Point count of an algebraic stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [WeilConjectures §5.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures) (same).  
Needed by 1 paper (not checked):

- [Jonas Bergström, Carel Faber, Sam Payne, *Polynomial point counts and odd cohomology vanishing on moduli spaces of stable curves*, Annals of Mathematics 199 (2024), no. 3](https://annals.math.princeton.edu/2024/199-3/p07): as Polynomial point count (one Q-polynomial for all finite fields and all characteristics)

### Polynomial representation of GL_n

Also: Polynomial GL_n-module; Module over the Schur algebra S(n,d).  
A rational representation of GL_n over a field k is polynomial if its matrix coefficients lie in k[x_ij] (no inverse of the determinant), i.e. it is a comodule over the bialgebra k[M_n] of the matrix monoid; it is homogeneous of degree d if the coefficients are homogeneous of degree d (scalars c act by c^d). Homogeneous polynomial representations of degree d are the modules over the Schur algebra S(n,d).

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [ModularSchurWeyl §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularSchurWeyl) (narrower).  
Status of the work: defined in ModularSchurWeyl (Conventions).  
Needed by 1 paper (not checked):

- [Claudiu Raicu, Keller VandeBogert, *Stable sheaf cohomology on flag varieties*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1071): as Polynomial representation of GL_n (over a field, homogeneous of degree d)

### Positive braid lift

Also: Positive lift; Permutation braid.  
For a Coxeter system (W,S) with Artin braid group generated by σ_s (s∈S), the positive lift of w∈W is β(w)=σ_{s_1}⋯σ_{s_ℓ} for any reduced expression w=s_1⋯s_ℓ. It does not depend on the reduced expression (Matsumoto's theorem), and β(ww')=β(w)β(w') when ℓ(ww')=ℓ(w)+ℓ(w').

Built on: Coxeter length.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GeometricTopology §4.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for ReductiveGroups, after §11B.  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Positive braid lift (finite Weyl groups)

### Positive integral tropical manifold

Also: positivity of an integral tropical manifold.  
An integral tropical manifold (B,P) is positive if κ_{ωρ}≥0 for every edge ω and every codimension-one cell ρ containing ω.

Built on: Monodromy of an integral affine structure; Integral tropical manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Positive integral tropical manifold (κ_{ωρ}≥0 for all ω⊆ρ)

### Positive S¹-equivariant symplectic homology

Also: SH^{+,S¹}_*(W); S¹-equivariant symplectic homology; equivariant positive symplectic homology.  
S¹-equivariant symplectic homology of a Liouville domain W is the Borel-type equivariant version of SH: the direct limit over Hamiltonians of growing slope of parametrised Floer homology for S¹-invariant data on Ŵ×ES¹ (ES¹=S^∞) modulo S¹. Its positive part is the quotient by the subcomplex of orbits of action below a small ε>0 (the constant orbits), so it is built from Reeb orbits of ∂W; with rational coefficients and c_1^Q(W)=0 it is Q-graded by Conley–Zehnder indices and, under suitable hypotheses, isomorphic to linearised contact homology of ∂W.

Built on: Symplectic homology; Borel construction.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DGFloer, after §7.5.  
Needed by 1 paper (not checked):

- [Chi Li, Zhengyi Zhou, *Kähler compactification of \(\mathbb{C}^{n}\) and Reeb dynamics*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01377-2): as S^1-equivariant positive symplectic homology (rational coefficients, Q-grading by rational Conley–Zehnder indices)

### Presheaf with transfers

Also: Sheaf with transfers; Nisnevich sheaf with transfers.  
For a ring R, an R-module presheaf with transfers on smooth separated k-schemes is an additive contravariant functor F:Cor_k→R-Mod from Voevodsky's category of finite correspondences; it is a Nisnevich (resp. étale) sheaf with transfers if its restriction along the graph functor Sm_k→Cor_k is a Nisnevich (resp. étale) sheaf. Each smooth X gives the representable sheaf R_tr(X)=Cor_k(−,X)⊗R.

Built on: Finite correspondence; Nisnevich topology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCycles §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (same); [MotivesAndAlgebraicCycles §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Sheaf with transfers (R-module Nisnevich sheaves with transfers)

### Prime Fano threefold

Also: Fano threefold of index one and Picard rank one.  
A prime Fano threefold is a Fano threefold X with Pic(X)=Z·(−K_X), i.e. of index one and Picard rank one; its genus g is defined by (−K_X)³=2g−2. Smooth ones have g∈{2,…,10,12}; singular (e.g. nodal) versions are fixed by convention.

Built on: Fano variety; Fano index; Intersection number.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MinimalModelProgramDictionary ([pull request #6482](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6482), open).  
Needed by 1 paper (not checked):

- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Prime Fano threefold (smooth or nodal, genera 4, 6, 8, 10, 12)
