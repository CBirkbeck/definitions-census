# Geometry & topology: definitions 201 to 300 of 1633

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Nondegenerate periodic orbit

Also: Nondegenerate periodic point; d-nondegenerate map; Elliptic or hyperbolic periodic orbit.  
A periodic point p of period q of a diffeomorphism φ is nondegenerate if dφ^q(p) has no eigenvalue 1; a closed orbit of a flow is nondegenerate if its linearized return map has no eigenvalue 1. For area-preserving surface maps a nondegenerate orbit is hyperbolic (real eigenvalues) or elliptic (non-real eigenvalues on the unit circle), and φ is d-nondegenerate if all periodic points of period at most d are nondegenerate.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [SymplecticFieldTheory §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory) (narrower); [TaubesGromov §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TaubesGromov) (narrower).  
Status of the work: planned for HyperbolicDynamicsAndThermodynamicFormalism, after §7.2.  
Needed by 3 papers (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Nondegenerate periodic orbit (area-preserving surface maps, including iterates up to period d)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Nondegenerate contact form (nondegenerate contact form: every closed Reeb orbit and every iterate nondegenerate); Hyperbolic Reeb orbit (hyperbolic closed Reeb orbits, positive and negative)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Nondegenerate periodic orbit (periodic orbits of area-preserving surface maps and Reeb flows, iterates up to the relevant degree; elliptic or hyperbolic)

### Null frame

Also: Normalized null frame.  
A null frame in a time-oriented Lorentzian (n+1)-manifold consists of future null vectors L,L̄ with g(L,L̄)=-2 and an orthonormal basis of their spacelike orthogonal complement. Reciprocal rescaling L↦aL, L̄↦a⁻¹L̄ with a>0 preserves the normalization; angular coordinate frames may replace the orthonormal screen basis if their metric components are retained.

Built on: Causal character of a tangent vector; Time orientation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LorentzianGeometry, after §4.4.  
Needed by 3 papers (checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Null frame (double-null and geodesic frames, shift in u direction)
- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Null frame (e₃=Ω⁻¹∂u, e₄=Ω⁻¹(∂v+d) with an orthonormal angular pair)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Null frame (e₃,e₄ with g(e₃,e₄)=−2 and an oriented orthonormal pair of a horizontal plane not necessarily tangent to a foliation)

### Orbifold vector bundle

Also: Orbibundle.  
An orbifold vector bundle is given on each orbifold chart by a vector bundle with a compatible action of the chart’s finite group that is linear on fibres. Equivariant transition maps identify these bundles under chart changes, and an orientation requires all these actions and maps to preserve fibre orientations.

Built on: Oriented orbifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Orbifolds §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (same).  
Needed by 3 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Orbibundle (real oriented cokernel bundles over stable-cover moduli)
- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Orbifold line bundle (Hermitian complex orbifold line bundle over a 2-orbifold with local fibre weights β_i/α_i and desingularization |N|)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Orbibundle (obstruction orbibundles over stable-map moduli; stabilizers may act nontrivially on fibres)

### Oriented orthonormal frame bundle

Also: Oriented frame bundle; SO(n)-frame bundle; Orthonormal frame bundle; FM.  
For an oriented rank-n real vector bundle with a fibre metric, the oriented orthonormal frame bundle SO(E) is the principal SO(n)-bundle whose fibre over b consists of positively oriented orthonormal bases of E_b, with SO(n) acting on the right. Different metrics give isomorphic bundles.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CharacteristicClasses §1.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (same); [SpinGeometry §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpinGeometry) (same); [SmoothBundlesConnections §B2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (narrower).  
Needed by 3 papers (not checked):

- [Matthias Kreck, Yang Su, *Mapping class group of manifolds which look like 3-dimensional complete intersections*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0036): as Oriented orthonormal frame bundle (oriented Euclidean bundles, for spin lifts)
- [David Baraglia, Hokuto Konno, *Irreducible 4-manifolds can admit exotic diffeomorphisms*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0040): as Oriented orthonormal frame bundle (tangent bundle of an oriented Riemannian four-manifold, SO(4))
- [Mihajlo Cekić, Thibault Lefeuvre, Andrei Moroianu, Uwe Semmelmann, *On the ergodicity of the frame flow on even-dimensional manifolds*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01297-7): as Oriented orthonormal frame bundle (positively oriented frames, as a principal SO(n−1)-bundle over SM)

### Outer flow

Also: Inner flow; Outermost flow; Innermost flow; Outer and inner flows; Outermost mean curvature flows.  
Let F⊂R^N be a closed region equal to the closure of its interior, whose boundary also bounds the closure F′ of its complement. Take the level set flow of F, form the relative boundary of its space-time track, and take time slices: these form the outer flow of ∂F. Doing the same with F′ gives the inner flow. Boundaries are taken in space-time, not slice by slice.

Built on: Level set flow.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 3 papers (not checked):

- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Outermost flow (admissible closed regions F; outer and inner flows of ∂F)
- [Tang-Kai Lee, Jingze Zhu, *Arnold–Thom conjecture for the arrival time of surfaces*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0039): as Outer flow (closed embedded hypersurfaces in Euclidean space)
- [Otis Chodosh, J. M. Daniels-Holgate, Felix Schulze, *Mean curvature flow from conical singularities*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01296-8): as Outer and inner flow (admissible closed sets with M=∂F; hypersurfaces with conical singularities and cones)

### Perimeter in a weighted Riemannian manifold

Also: Weighted perimeter; Perimeter with density.  
Let (M,g) be a smooth Riemannian n-manifold, n>=1, let W be C¹, and put dmu=e^{-W}dvol_g; for an open U, define P_mu(E;U) as the supremum of integral_E div_mu X dmu over C¹ vector fields compactly supported in U with |X|_g<=1, where div_mu X=div_g X-dW(X). For a measurable set E of locally finite perimeter this equals integral_(partial*E intersect U) e^{-W} dH_g^{n-1}, equivalently the weighted variation measure of its indicator; W=0 gives ordinary Riemannian perimeter.

Built on: Weighted divergence.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [GeometricMeasureTheory §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricMeasureTheory) (same).  
Needed by 3 papers (checked and corrected):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Perimeter (unweighted closed Riemannian manifold)
- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Weighted perimeter (Gaussian density e^(-|x|²/2)/(2π)^(n/2))
- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Perimeter (constant density (Lebesgue on R^n, normalized round measure on S^n) written c·H^(n-1)(∂*E); cluster perimeter as the sum of interface areas)

### Periodic Floer homology

Also: PFH; Twisted periodic Floer homology.  
For a closed surface with area form and a d-nondegenerate area-preserving diffeomorphism φ, PFH_d(φ) is the homology of the complex over F₂ (or Z) generated by admissible orbit sets of degree d in the mapping torus Y_φ, whose differential counts ECH-index-one J-holomorphic currents in R×Y_φ modulo R-translation, for generic admissible J. The twisted version has generators (α,Z) with Z∈H_2(Y_φ,α,γ₀) relative to a reference cycle γ₀.

Built on: Orbit set; ECH index; Pseudoholomorphic current; Relative homology class between orbit sets; Admissible almost complex structure on a symplectization.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap EmbeddedContactHomologyDictionary ([pull request #6433](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6433), open).  
Needed by 3 papers (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Periodic Floer homology (S², F₂ coefficients, twisted and untwisted versions)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Periodic Floer chain complex (chain complex PFC_j for a bordered-surface map with zero flux and negative Morse–Bott boundary torus, j=2g); Periodic Floer homology (PFH_j for a bordered-surface map, j=2g)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Periodic Floer homology (page mapping torus with zero-flux monodromy, boundary orbits e,h)

### Poincaré duality isomorphism

Also: Poincaré duality; PD; Poincaré–Lefschetz duality.  
For a closed R-oriented n-manifold M with fundamental class [M], the Poincaré duality map PD:H^k(M;R)→H_{n−k}(M;R), a↦a⌢[M], is an isomorphism; for compact M with boundary, capping with [M,∂M] gives the Lefschetz isomorphisms H^k(M,∂M;R)≅H_{n−k}(M;R) and H^k(M;R)≅H_{n−k}(M,∂M;R).

Built on: Fundamental class of a manifold; Relative homology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicTopology §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (wider).  
Needed by 3 papers (not checked):

- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Poincare duality (H²(M;R)→H₂(M;R) for closed oriented 4-manifolds, applied to [ω])
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Poincaré duality map (PD:H₁(M;Z)→H²(M;Z) on closed oriented 3-manifolds)
- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Poincaré dual of a submanifold (PD[D]∈H^k(M;Z) of the pushed-forward fundamental class of a closed oriented codimension-k submanifold D)

### Polyhedral chain

A polyhedral k-chain is a finite linear combination of oriented k-dimensional polyhedra or simplices with coefficients in a specified abelian group, modulo subdivision and orientation relations. Its boundary is the signed sum of oriented faces, and locally finite chains are defined by requiring finite contributions on compact subsets.

Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [GeometricCurrents §G4d](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (same).  
Needed by 3 papers (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Polyhedral chain (integer or mod-two chains completed in a flat norm)
- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Polyhedral chain (Z/2 coefficients, affine simplices in Euclidean space, locally finite)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Polyhedral chain (Z/2 coefficients, Euclidean simplices, mass after mod-two cancellation, local versions)

### Pontryagin class

Also: Pontrjagin class; p_i.  
For a real vector bundle E→B, the i-th Pontryagin class is p_i(E)=(−1)^i c_(2i)(E⊗_R C)∈H^(4i)(B;Z). The Pontryagin classes of a manifold are those of its tangent bundle.

Built on: First Chern class.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [CharacteristicClasses §3.3 Pontryagin classes and integral Bockstein classes (C3.3)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (same).  
Status of the work: planned for CharacteristicClasses, after §3.3.  
Needed by 3 papers (not checked):

- [Matthias Kreck, Yang Su, *Mapping class group of manifolds which look like 3-dimensional complete intersections*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0036): as Pontryagin class (p₁(TM) and p₁ of a stabilised mapping-torus bundle)
- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Pontryagin class (p₁(TM)∈H⁴(M;Z) of closed 7-manifolds)
- [Alexander Kupers, Oscar Randal-Williams, *On diffeomorphisms of even-dimensional discs*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1040): as Pontryagin class (rational stable classes p_i∈H^{4i}(BO;Q), characterized by naturality, stability and p(⊕L_j)=∏(1+e_j²) on sums of oriented plane bundles); Topological Pontryagin class (rational Pontryagin classes of topological R^d-bundles: the classes in H^{4i}(BTOP;Q) restricting to p_i on BO, pulled back to BTOP(d))

### Positive index of the intersection form

Also: Positive second Betti number.  
The positive second Betti number b₂⁺ of an oriented compact four-manifold is the maximal dimension of a subspace on which its real intersection form is positive definite. The definition uses the nondegenerate quotient when a boundary produces a radical, and is not the total second Betti number.

Built on: Intersection form.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SeibergWittenTheory §Summary.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (narrower).  
Status of the work: planned for FourManifolds, after §1.5.  
Needed by 3 papers (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Positive second Betti number (b₂⁺(X)>1 for a mixed invariant; b₂⁺>0 on both sides of a cut)
- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Positive Betti number (b⁺ of compact oriented 4-manifolds, together with b⁻ and σ=b⁺−b⁻)
- [David Baraglia, Hokuto Konno, *Irreducible 4-manifolds can admit exotic diffeomorphisms*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0040): as Positive Betti number (closed four-manifolds; b⁺>1 and congruences of b⁺ modulo 4)

### Pseudoholomorphic current

Also: J-holomorphic current; Holomorphic current; ECH current.  
A pseudoholomorphic current is a finite formal sum Σd_kC_k of distinct irreducible somewhere-injective J-holomorphic curves C_k, maps from punctured closed Riemann surfaces modulo reparametrization, with positive integer multiplicities d_k, identified with its integration current. In a symplectization with admissible J its ends converge, with multiplicities, to orbit sets α and β, and it defines a class in H_2(Y,α,β).

Built on: Simple pseudoholomorphic curve; Orbit set; Admissible almost complex structure on a symplectization.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TaubesGromov §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TaubesGromov) (narrower).  
Status of the work: planned for SymplecticFieldTheory, after §1.2.  
Needed by 3 papers (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Pseudoholomorphic current (currents in R×Y_φ between orbit sets)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Holomorphic current (currents in symplectizations of contact three-manifolds, including trivial cylinders with multiplicity)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Holomorphic current (symplectizations, page mapping tori and the HF/ECH comparison cobordism)

### Punctured surface

A punctured surface Σ_(g,n) is obtained from a closed connected oriented genus-g surface by deleting n distinct marked points. The resulting ends are punctures rather than boundary circles; a marked basepoint for a pointed mapping class is retained as a point of the n-punctured surface.

Built on: Genus of a surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MappingClassGroupsAndCanonicalRepresentations §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (same); [MappingClassGroupsAndCanonicalRepresentations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (same); [MordellLawrenceVenkatesh §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (wider).  
Needed by 3 papers (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Punctured surface (oriented finite-type surfaces with no boundary)
- [Inhyeok Choi, *Counting pseudo-Anosovs as weakly contracting isometries*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01358-5): as Surface of finite type (finite-type surfaces S_{g,n} without boundary)
- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Punctured torus (genus one with one puncture; canonical model (H_1(∂M;R)/H_1(∂M;Z))∖{0} of a torus boundary)

### Regular homotopy

Also: Regular homotopy of immersions; Lagrangian regular homotopy.  
A regular homotopy between immersions f₀,f₁:M→N is a homotopy f_t through immersions such that (x,t)↦f_t(x) is smooth (so df_t varies continuously); regular homotopy classes are its equivalence classes. When immersions carry extra structure (e.g. Lagrangian immersions) one requires every f_t to have it.

Built on: Stable unitary group; Stable Lagrangian Gauss map.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourManifolds §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds); [FourManifolds §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for GeometricTopology, after §1.5.  
Needed by 3 papers (not checked):

- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Regular homotopy (immersed closed curves in a surface)
- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Lagrangian immersion class (regular homotopy through Lagrangian immersions of homotopy n-spheres into T*S^n; classes identified with π_n(U) by the Gromov–Lees h-principle)
- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Regular homotopy (immersed surfaces with fixed boundary; finger moves)

### Relative Euler number of a normal bundle

Also: Relative Euler number; Relative normal Euler number; Relative framing number.  
For a compact oriented surface Σ with boundary, immersed in an oriented 4-manifold, and a nonvanishing section (framing) s of its oriented rank-two normal bundle along ∂Σ, the relative Euler number is the obstruction to extending s to a nonvanishing normal section over Σ: the signed number of zeros of a generic extension. For a closed embedded surface it is the self-intersection number [Σ]·[Σ].

Built on: Normal bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SurfacesInFourManifolds §3.2 Relative normal Euler numbers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfacesInFourManifolds) (narrower).  
Status of the work: planned for CharacteristicClasses, after §2.3.  
Needed by 3 papers (not checked):

- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Relative normal Euler number (neat disks with boundary framing from a reference disk U; e_U(U)=0)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Relative first Chern number (relative first Chern number c₁(E,τ) of a complex bundle over a compact oriented surface with boundary trivialization τ, via det E)
- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Signed zero count (signed zero count of a transverse section of an oriented rank-n bundle over a compact oriented n-manifold, nonzero on the boundary (rank 8))

### Relative first Chern number

Also: Relative first Chern class; c_τ.  
For a complex line bundle E over a compact oriented surface S with boundary and a trivialization τ of E over ∂S, c_1(E,τ) is the signed count of zeros of a generic section that is nonvanishing and constant with respect to τ on ∂S (higher rank via the determinant line). In embedded contact homology c_τ(Z)=c_1(ξ|_S,τ) for a surface S representing Z∈H_2(Y,α,β), and depends only on Z and τ.

Built on: First Chern number; Relative homology class between orbit sets.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeegaardFloer §3.5 Cauchy–Riemann Riemann–Roch and weighted ends (F1.5)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer).  
Status of the work: planned for a new roadmap: symplectic and contact topology and Floer theory: symplectic capacities and ellipsoid embeddings, Legendrian links and exact Lagrangian fillings, monopole Floer homology.  
Needed by 3 papers (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Relative first Chern number (ξ=ker α over surfaces representing classes between orbit sets in mapping tori)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Relative first Chern number (ξ over surfaces representing ECH relative classes)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Relative first Chern number (vertical tangent line or target tangent bundle in HF/ECH cobordisms, end trivializations)

### Ricci coefficients of a double null foliation

Also: Ricci coefficients; Connection coefficients of a null frame; Ricci coefficients of a double null frame; χ, χ̄, η, η̄, ω, ω̄.  
For a double null foliation with lapse Ω, normalized null pair (L̂,L̂bar) with g(L̂,L̂bar)=−2 and sphere cuts S_(u,v), the Ricci coefficients are the S-tangent tensors χ(X,Y)=g(D_X L̂,Y), χ̄(X,Y)=g(D_X L̂bar,Y), ζ(X)=½g(D_X L̂,L̂bar), η=ζ+d̸logΩ, η̄=−ζ+d̸logΩ, together with ω=D logΩ and ω̄=D̄ logΩ (derivatives along the null generators). χ and χ̄ are split into trace and trace-free parts.

Built on: Double-null foliation; Null lapse; Null second fundamental form; Null frame; Null expansion; Null shear.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LorentzianGeometry, after §4.4.  
Needed by 3 papers (not checked):

- [Stefanos Aretakis, Stefan Czimek, Igor Rodnianski, *The characteristic gluing problem for the Einstein equations and applications*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0030): as Ricci coefficients (vacuum double null foliations)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Ricci rotation coefficient (general null frame with non-integrable horizontal structure; χ,χ̄,η,η̄,ζ,ω,ω̄,ξ,ξ̄ from frame derivatives)
- [Jan Sbierski, *Lipschitz inextendibility of weak null singularities from curvature blow-up*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01387-0): as Ricci coefficients (frame e₃=∂_u, e₄=Ω⁻²(∂_ū+b^A∂_A), with ω=0 since ∇_{e₄}e₄=0)

### Ricci flow

Also: Hamilton's Ricci flow; Kähler–Ricci flow.  
A Ricci flow is a smooth family of Riemannian metrics g(t) on a fixed manifold, for t in an interval, satisfying ∂_tg=-2Ric(g(t)). A Kähler–Ricci flow is one in which a fixed complex structure J stays compatible and every g(t) is Kähler; normalized variants add a multiple of g to the right-hand side.

Built on: Smooth family of Riemannian metrics; Ricci tensor; Kähler manifold.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [RicciFlow §3.1 Maximal flow (R3.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (narrower).  
Status of the work: planned for RicciFlow, after §3.1.  
Needed by 3 papers (not checked):

- [Yu Li, Bing Wang, *On Kähler Ricci shrinker surfaces*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a1): as Ricci flow (general, with the Kähler variant)
- [Alix Deruelle, Felix Schulze, Miles Simon, *Initial stability estimates for Ricci flow and 3-dimensional Ricci-pinched manifolds*, Duke Mathematical Journal 174 (2025), no. 17](https://doi.org/10.1215/00127094-2025-0018): as Ricci flow (smooth flows on (0,T) whose time slices need not be complete)
- [Tobias Holck Colding, William P. Minicozzi II, *Singularities of Ricci flow and diffeomorphisms*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00157-1): as Ricci flow (smooth flows with a finite singular time)

### Ricci tensor

Also: Ricci curvature.  
For a connection curvature convention R(X,Y)Z=∇_X∇_YZ-∇_Y∇_XZ-∇_[X,Y]Z, the Ricci tensor is Ric(U,V)=tr(W↦R(W,U)V). For a Levi-Civita connection this is the usual symmetric two-tensor; at low regularity a distributional interpretation requires well-defined derivatives and products of connection coefficients.

Built on: Levi-Civita connection; Riemann curvature tensor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [SemiRiemannianFoundations §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (narrower).  
Status of the work: left out: specific to one paper.  
Needed by 3 papers (not checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Ricci tensor (classical vacuum interior and weak characteristic boundary)
- [Yannis Angelopoulos, Christoph Kehle, Ryan Unger, *Nonlinear stability of extremal Reissner–Nordström black holes in spherical symmetry*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10017): as Ricci tensor (smooth spherically symmetric spacetime metrics, with scalar curvature and Einstein tensor)
- [Yangyang Li, Zhihan Wang, *Minimal hypersurfaces for generic metrics in dimension 8*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01333-0): as Ricci curvature (Ric(u,v)=tr(w↦R(w,u)v), Levi-Civita connection)

### Rough Laplacian

Also: Connection Laplacian; Bochner Laplacian; Trace Laplacian.  
For a vector bundle E with connection ∇ over a Riemannian manifold, the rough Laplacian is Δu=tr_g∇²u=Σ_i(∇_{e_i}∇_{e_i}u−∇_{∇_{e_i}e_i}u) for a local orthonormal frame (e_i), using the Levi-Civita connection on T*M⊗E. With this sign Δ=−∇*∇ is nonpositive; on forms it differs from the Hodge Laplacian by curvature terms (Weitzenböck formula).

Built on: Levi-Civita connection; Covariant derivative of a tensor field; Tensor field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PseudodifferentialOperators §P1.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudodifferentialOperators) (same); [RiemannianGeometry §R7.1–R7.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (same); [RicciFlow §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (narrower).  
Needed by 3 papers (not checked):

- [Tobias Holck Colding, William P. Minicozzi II, *Singularities of Ricci flow and diffeomorphisms*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00157-1): as Rough Laplacian (tensor bundles with the Levi-Civita connection)
- [Ian Fleschler, Xavier Tolsa, Michele Villa, *Carleson’s \(\varepsilon ^{2}\) conjecture in higher dimensions*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01337-w): as Laplace-Beltrami operator (functions (trivial line bundle) on the round sphere S^n: the Laplace–Beltrami operator div grad)
- [Tristan Humbert, *Katok’s entropy conjecture near real and complex hyperbolic metrics*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0023): as Rough Laplacian (symmetric tensor fields, Levi-Civita connection)

### Satellite knot

Also: Satellite construction; Pattern and companion; P(C,t).  
Given a companion knot C⊂S³, a pattern knot P in the solid torus V=S¹×D² and an integer t, the satellite P(C,t) is the image of P under an orientation-preserving embedding of V onto a tubular neighbourhood of C sending the core to C and the longitude S¹×{pt} to the longitude of C with framing t relative to the Seifert framing. A satellite knot in the strict sense has C nontrivial and P neither contained in a ball nor isotopic to the core.

Built on: Tubular neighbourhood; Link framing; Seifert surface.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings).  
Status of the work: planned for TanglesLongKnotsAndSatellites, after §5.1.  
Needed by 3 papers (not checked):

- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Satellite knot (companions in S³, integer framing relative to the Seifert framing)
- [Irving Dai, Sungkyung Kang, Abhishek Mallick, JungHwan Park, Matthew Stoffregen, *The \((2,1)\)-cable of the figure-eight knot is not smoothly slice*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01286-w): as Satellite knot (Seifert-framed satellites P(K) (t=0) in S³)
- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Satellite knot (nontrivial companion in S³, pattern neither in a ball nor the core; essential companion torus); Pattern knot (the pattern knot: P⊂D²×S¹ viewed in S³ via the standard unknotted solid torus)

### Shrinking sphere under mean curvature flow

Also: Shrinking sphere; Contracting round sphere.  
The shrinking n-sphere in Euclidean space is the family M_t={x:|x-a|=√(2n(T-t))} for t<T. The factor 2n uses the unaveraged mean curvature H=n/r and fixes the extinction time at T.

Built on: Mean curvature; Mean curvature flow.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 3 papers (not checked):

- [Sigurd Angenent, Panagiota Daskalopoulos, Natasa Sesum, *Uniqueness of two-convex closed ancient solutions to the mean curvature flow*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.2): as Shrinking sphere (round compact ancient flow in R^(n+1), n≥2)
- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Generalized cylinder (generalized cylinders S^j(√(2j))×R^(n−j), 1≤j≤n, up to rotation, multiplicity one; the sphere is j=n)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Generalized cylinder (generalized cylinders R^(n−k)×S^k(√(2k)), 1≤k≤n, up to rotation (k=n the sphere; k=0 the hyperplane as a separate convention))

### Simple pseudoholomorphic curve

Also: Simply covered curve; Somewhere-injective curve.  
A nonconstant pseudoholomorphic curve is simple if it does not factor through a holomorphic map of degree at least two onto another curve’s domain. For closed connected domains this is equivalently somewhere injective, meaning there is a regular point with no other preimage of its image.

Built on: Multiple cover of a pseudoholomorphic curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [HeegaardFloer §4.6b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower).  
Needed by 3 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Simple pseudoholomorphic curve (closed connected curves in an almost complex manifold)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Somewhere-injective curve (punctured curves; irreducible components of holomorphic currents)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Simple pseudoholomorphic curve (closed connected smooth domains, counted modulo reparametrization)

### Skeleton of a Liouville manifold

Also: Liouville core; Skeleton; Core.  
The skeleton (core) of a Liouville manifold X is the set of points that do not escape to infinity under the forward Liouville flow, equivalently ⋂_{t≥0} φ_Z^{−t}(X₀) for a Liouville domain X₀ whose completion is X. It is compact for finite-type X.

Built on: Liouville manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §4.3.  
Needed by 3 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Liouville core (general)
- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Liouville skeleton (finite-type Liouville and Weinstein manifolds)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Liouville skeleton (general)

### Smooth oriented cobordism

Also: Smooth cobordism.  
A smooth oriented cobordism from closed oriented (n-1)-manifolds Y₀ to Y₁ is a compact oriented n-manifold W with an identified boundary ∂W=(-Y₀)⊔Y₁. Composition glues along the identified common boundary with compatible collars, and any additional structures must restrict consistently.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TangentialBordism §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TangentialBordism) (wider); [TangentialBordism §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TangentialBordism) (same).  
Needed by 3 papers (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Smooth cobordism (four-dimensional Spinᶜ cobordisms)
- [Sungkyung Kang, JungHwan Park, Masaki Taniguchi, *Exotic Dehn twists and homotopy coherent group actions*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01378-1): as Filling of a 3-manifold (fillings: cobordisms from the empty set to a closed oriented 3-manifold Y); Negative-definite spin^c cobordism (spinᶜ 4-dimensional cobordisms from Y to the empty set with b⁺=0 (and b₁=0))
- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Spin null-bordism (spin null-bordism: compact spin 8-manifold bounding a closed spin 7-manifold, product metric on a collar)

### Space of Q-points

Also: A_Q(R^n); Unordered Q-tuples; Almgren's space of Q-valued points; Unordered Q-tuple; Almgren Q-point; Q-valued point.  
For Q≥1, A_Q(R^n) is the set of sums T=Σ_{i=1}^Q[[P_i]] of Q Dirac masses at points P_i∈R^n, i.e. (R^n)^Q modulo permutations, with the metric G(T,S)=min_σ(Σ_i|P_i−S_{σ(i)}|²)^{1/2} over permutations σ of {1,…,Q}. It is a complete metric space, bi-Lipschitz embeddable in a Euclidean space (Almgren).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 3 papers (not checked):

- [Jonas Hirsch, Luca Spolaor, *Dimension of the singular set for 2-valued stationary Lipschitz graphs*, Duke Mathematical Journal 175 (2026), no. 8](https://doi.org/10.1215/00127094-2025-0060): as Space of Q-points A_Q(R^n) (Q=2)
- [Camillo De Lellis, Jonas Hirsch, Andrea Marchese, Luca Spolaor, Salvatore Stuvard, *Fine structure of the singular set of area-minimizing hypersurfaces modulo $p$*, Acta Mathematica 237 (2026), no. 1](https://doi.org/10.4310/acta.2026.v237.n1.a1): as Unordered Q-tuple (target R (n=1), with the special Q-point identification of the mod-p theory)
- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Q-valued function (maps into A_Q(R) with sheets ordered increasingly and |a|=G(a,Q[[0]]); also A_Q(R^{1×n}) for derivative tuples)

### Spinor bundle

Also: Spinᶜ spinor bundle; Half-spinor bundles; W⁺, W⁻.  
For a Spin or Spinᶜ structure P on an oriented Riemannian manifold of even dimension, the spinor bundle is the Hermitian vector bundle associated to the complex spin representation; it splits as W⁺⊕W⁻ (half-spinor bundles), and Clifford multiplication by (co)tangent vectors exchanges W⁺ and W⁻. In dimension four W^± have rank two and det W^± is the determinant line of the Spinᶜ structure.

Built on: Spinᶜ structure; Spin structure; Associated bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SeibergWittenTheory §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (narrower); [SpinGeometry §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpinGeometry) (narrower).  
Status of the work: planned for SpinGeometry, after §5.1.  
Needed by 3 papers (not checked):

- [David Baraglia, Hokuto Konno, *Irreducible 4-manifolds can admit exotic diffeomorphisms*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0040): as Spinor bundle (Spinᶜ structures on oriented Riemannian four-manifolds, Clifford multiplication T*X⊗W⁺→W⁻)
- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Spinor bundle (S⁺ and S⁻ of a Spinᶜ structure on a 4-manifold)
- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Spinor bundle (real rank-8 spinor bundle in dimension 7 and real half-spinor bundle S^+ in dimension 8)

### Stable J-homomorphism

Also: J-homomorphism; J-map; Delooped J-homomorphism; J:BU→BGL_1(S); Whitehead J-homomorphism.  
Restricting orthogonal matrices to the unit sphere gives monoid maps O(n)→G(n), compatible with stabilization and with direct sum versus join, hence J:O→G and BJ:BO→BG (and Z×BO→Z×BG). On homotopy groups it induces Whitehead’s stable J-homomorphism π_i(O)→π_i^s; specified further deloopings, e.g. U/O≃B(Z×BO)→B(Z×BG), use the infinite loop structures.

Built on: Stable orthogonal group; Monoid of stable self-homotopy equivalences of spheres; Classifying space of the stable orthogonal group; Delooping; Stable Lagrangian Grassmannian.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EllipticCohomology §Layer 5: E5. Coherent String orientation and the Witten comparison](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCohomology) (narrower); [HomotopySpheres §4C.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres) (narrower); [HomotopySpheres §4C.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres) (narrower).  
Status of the work: planned for GeneralizedCohomology, after §2.9.  
Needed by 3 papers (not checked):

- [Mohammed Abouzaid, Sylvain Courte, Stéphane Guillermou, Thomas Kragh, *Twisted generating functions and the nearby Lagrangian conjecture*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0052): as Stable J-homomorphism (delooped map B(Z×BO)≃U/O→B(Z×BG))
- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as J-homomorphism (unstable J_k:O(k)→F(k) by one-point compactification and the stable monoid map J:O→F)
- [Hood Chatham, Jeremy Hahn, Allen Yuan, *Wilson spaces, snaith constructions, and elliptic orientations*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01239-3): as J-homomorphism (complex stable J-homomorphism BU→BGL_1(S))

### Stable orthogonal group

Also: O; Infinite orthogonal group.  
The stable orthogonal group O is the direct limit of the orthogonal groups O(n) under A↦diag(1,A) with the direct-limit topology. It is a topological group whose homotopy groups are periodic of period eight by Bott periodicity.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TopologicalKTheory §T7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalKTheory) (same); [HomotopySpheres §4A.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres) (same).  
Needed by 3 papers (not checked):

- [Mohammed Abouzaid, Sylvain Courte, Stéphane Guillermou, Thomas Kragh, *Twisted generating functions and the nearby Lagrangian conjecture*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0052): as Stable orthogonal group (general)
- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Infinite orthogonal group (general: colim O(n) under A↦A⊕1)
- [Alexander Kupers, Oscar Randal-Williams, *On diffeomorphisms of even-dimensional discs*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1040): as Stable orthogonal group (O=colim O(d), BO with stable Pontryagin classes)

### Tangential divergence

Also: Surface divergence.  
For a k-plane P⊂T_xM and ambient C¹ vector field X, div_P X=Σ_(i=1)^k g(∇_(e_i)X,e_i) for any orthonormal basis of P. It is the trace of the derivative restricted and projected to P; along a submanifold use P=T_xS.

Built on: Levi-Civita connection.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [Varifolds §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (same).  
Status of the work: defined in Varifolds §4.1.  
Needed by 3 papers (checked):

- [Leon Simon, *Stable minimal hypersurfaces in ℝ^{N+1+ℓ} with singular set an arbitrary closed K⊂{0}×ℝ^ℓ*, Annals of Mathematics 197 (2023), no. 3](https://doi.org/10.4007/annals.2023.197.3.4): as Tangential divergence (stationarity in Euclidean and constructed ambient metrics)
- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Tangential divergence (Euclidean varifold first variation)
- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Surface divergence (along hypersurface interfaces, applied to the tangential projection X^t)

### Totally geodesic submanifold

Also: Great sphere; Totally geodesic subsphere.  
A submanifold S of a Riemannian manifold M is totally geodesic if its second fundamental form vanishes, equivalently M-geodesics tangent to S stay in S for small times. In the round sphere S^k⊂R^{k+1} the complete connected totally geodesic k₀-dimensional submanifolds are the great spheres S^k∩V, V a (k₀+1)-dimensional linear subspace.

Built on: Second fundamental form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealSemisimpleLieGroups §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same); [RiemannianGeometry §R5a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (same).  
Needed by 3 papers (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Totally geodesic subsphere (great k₀-spheres S^k∩V in the round sphere)
- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Totally geodesic submanifold (submanifolds of hyperbolic manifolds; projective-model description; hypersurfaces)
- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Totally geodesic submanifold (general Riemannian manifolds, especially hypersurfaces)

### Transverse intersection of submanifolds

Also: Transversal intersection; Transversality of submanifolds.  
Submanifolds D₁,D₂ of a manifold X intersect transversally if T_pD₁+T_pD₂=T_pX at every p∈D₁∩D₂; then D₁∩D₂ is a submanifold whose codimension is the sum of the codimensions, possibly empty or disconnected. For complex submanifolds the intersection is a complex submanifold.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [DeRhamCohomologyAndDuality §5.3 Relative perturbations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeRhamCohomologyAndDuality) (narrower); [SmoothBundlesConnections §B1.0 Regular fibres, fibre products and kernel distributions of submersions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections).  
Status of the work: defined in SmoothBundlesConnections §B1.0.  
Needed by 3 papers (not checked):

- [Tristan C. Collins, Yang Li, *Complete Calabi–Yau metrics in the complement of two divisors*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0020): as Transversal intersection (two smooth divisors, intersection a compact complex (n-2)-manifold)
- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Transverse intersection (stratumwise transversality of compact submanifolds with corners to affine flats and half-flats in Crofton integrands)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Transversality (transversality of smooth maps; α/β curves on a surface and surfaces in four-manifolds)

### Transverse measure

Also: Transverse invariant measure; Holonomy-invariant transverse measure; Transverse measure of a foliation; transverse invariant measure; signed transverse measure; measured foliation.  
A transverse measure on a lamination or singular foliation assigns to every arc transverse to it a locally finite Borel measure, compatibly with restriction to subarcs and invariantly under isotopies of arcs through transverse arcs that move endpoints along leaves. For a measured lamination one also requires the support on each transverse arc to be exactly its intersection with the lamination.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [FoliationCStarAlgebras §7.1 Invariant transverse measures (Fo7.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FoliationCStarAlgebras) (narrower).  
Status of the work: planned for FoliationCStarAlgebras, after §7.1.  
Needed by 3 papers (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Transverse measure (laminations and measured foliations, full support on laminations)
- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Transverse invariant measure (geodesic laminations and measured foliations of surfaces)
- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Transverse measure of a foliation (directional foliations of translation surfaces, piecewise smooth transverse arcs in M∖Σ)

### Two-sided double cover of a hypersurface

Also: Two-sided double cover.  
The two-sided double cover of a Riemannian hypersurface is its unit normal bundle projected onto the hypersurface, with its tautological unit normal along the lifted immersion. Its deck involution reverses that normal, so descending normal sections correspond to odd scalar functions; for a connected one-sided hypersurface the cover is connected.

Built on: Normal bundle; Unit normal field.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [RiemannianGeometry §R5a.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (same).  
Needed by 3 papers (checked):

- [Otis Chodosh, Christos Mantoulidis, *Minimal surfaces and the Allen–Cahn equation on 3-manifolds: index, multiplicity, and curvature estimates*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.4): as Two-sided double cover (lifted minimal hypersurfaces, Jacobi fields and cover stability)
- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Two-sided double cover (lifted minimal hypersurfaces, Jacobi fields and cover stability)
- [Yangyang Li, Zhihan Wang, *Minimal hypersurfaces for generic metrics in dimension 8*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01333-0): as Normal double cover (connected double cover of a one-sided hypersurface, used for index and strong nondegeneracy)

### Unit-regular Brakke flow

Also: Unit regular flow.  
An integral Brakke flow is unit-regular if every spacetime point of Gaussian density one has a spacetime neighbourhood in which the flow is a smooth multiplicity-one mean curvature flow, so that such points are regular and cannot vanish suddenly.

Built on: Brakke flow; Gaussian density of a Brakke flow; Regular point of a Brakke flow.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 3 papers (not checked):

- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Unit-regular Brakke flow (integral Brakke flows in R^(n+1))
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Unit-regular Brakke flow (general)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0034): as Unit-regular Brakke flow (general)

### Vacuum Einstein constraint datum

Also: Vacuum initial data set.  
A vacuum initial datum with zero cosmological constant is a Riemannian manifold (Σ,h) and a symmetric two-tensor k satisfying R_h+(tr_hk)²-|k|_h²=0 and div_hk-d(tr_hk)=0. Its spacetime convention uses a future unit timelike normal N and k(X,Y)=g(∇_XN,Y).

Built on: Divergence of a tensor; Scalar curvature; Second fundamental form.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [EinsteinConstraintEquations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EinsteinConstraintEquations) (narrower); [EinsteinConstraintEquations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EinsteinConstraintEquations) (narrower).  
Status of the work: defined in EinsteinConstraintEquations (Conventions).  
Needed by 3 papers (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Vacuum constraint datum (smooth three-dimensional initial hypersurface)
- [Stefanos Aretakis, Stefan Czimek, Igor Rodnianski, *The characteristic gluing problem for the Einstein equations and applications*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0030): as Spacelike initial data set (three-dimensional vacuum data (Σ,g,k))
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Vacuum initial data (three-dimensional, k realized as second fundamental form of a Cauchy embedding)

### Virtual fundamental cycle

Also: Virtual fundamental class.  
For a compact oriented moduli problem equipped with compatible Fredholm finite-dimensional reductions or an equivalent virtual structure, the virtual fundamental cycle is the rational homology class represented by coherent transverse perturbations with finite-isotropy weights. Its degree is the virtual index, and the class is defined only after specifying a framework that provides compatibility, compactness and invariance under the allowed choices.

Built on: Oriented orbifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ImplicitAtlases §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ImplicitAtlases) (same); [AnalyticStableMaps §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower).  
Needed by 3 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Virtual fundamental cycle (stable pseudoholomorphic maps and stable covers of a curve)
- [Aleksander Doan, Eleny--Nicoleta Ionel, Thomas Walpuski, *The Gopakumar–Vafa finiteness conjecture*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.1): as Virtual fundamental class (unmarked connected genus-g stable maps in a closed symplectic six-manifold via implicit atlases, class in the dual of Čech cohomology)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Virtual fundamental class (rational degree-2r class of stable maps to a fixed curve, via Pardon's construction)

### Weak set flow

Also: Set-theoretic subsolution of mean curvature flow; Avoidance flow.  
Given a closed initial set Γ₀⊂R^N, a closed set K⊂R^N×[0,∞) is a weak set flow of Γ₀ if its time-0 slice is Γ₀ and it satisfies avoidance: whenever a classical mean curvature flow of a compact manifold with boundary, on [a,b], has heat boundary disjoint from K, the whole flow stays disjoint from K. In the space-time-generator version Γ⊂R^N×R is closed, K agrees with Γ at the initial time, and comparison flows must also avoid Γ; on the time domain R the initial condition is dropped.

Built on: Mean curvature flow; Parabolic boundary.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RiemannianGeometry §R4.9.6a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 3 papers (not checked):

- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Weak set flow (closed space-time generators Γ, including the time domain R)
- [Otis Chodosh, J. M. Daniels-Holgate, Felix Schulze, *Mean curvature flow from conical singularities*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01296-8): as Weak set flow (spacetime sets in R^{n+1}×[0,∞) generated by closed Γ)
- [Tang-Kai Lee, Jingze Zhu, *Arnold–Thom conjecture for the arrival time of surfaces*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0039): as Weak set flow (closed sets in Euclidean space)

### Acoustic metric

Also: Acoustical metric.  
For a spatial Riemannian metric h, velocity field v and positive sound speed c, the acoustic metric on time times space is g=-c²dt²+h_ij(dx^i-v^i dt)(dx^j-v^j dt). It has signature (-,+,…,+) and is time-oriented by ∂t+v; this convention includes no additional conformal factor.

Built on: Lorentzian metric; Sound speed.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [LorentzianGeometry §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same).  
Status of the work: defined in LorentzianGeometry §2.3.  
Needed by 2 papers (checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves I: the energy estimates*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.2): as Acoustic metric (Euclidean spatial metric in two dimensions)
- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Acoustical metric (Euclidean spatial metric in two dimensions)

### Acyclic space

Also: Rationally acyclic complex; Q-acyclic complex; R-acyclic space.  
A space or complex X is acyclic over a coefficient ring R if its reduced homology H̃_*(X;R) vanishes in all degrees. Q-acyclic means acyclic with rational coefficients.

Built on: Betti number.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [StableHomotopyKTheory §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (narrower).  
Status of the work: planned for AlgebraicTopology, after §2.4.  
Needed by 2 papers (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Rationally acyclic complex (rational coefficients)
- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Rational homology ball (rational homology ball: compact connected oriented smooth 4-manifold that is Q-acyclic, with prescribed boundary)

### ADM invariant

Also: ADM energy; ADM linear momentum; ADM angular momentum; ADM centre of mass.  
For asymptotically flat initial data with sufficient decay, E=(1/16π)lim_(r→∞)∮_(|x|=r)(∂_jg_ij−∂_ig_jj)ν^i dA and P_i=(1/8π)lim∮(k_ij−(tr k)g_ij)ν^j dA. The angular momentum and centre of mass are the analogous flux limits with rotation and position weights, which converge under Regge–Teitelboim parity conditions.

Built on: Asymptotically flat initial data set; Vacuum Einstein constraint datum.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [PositiveMass §0.2 The ADM mass](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveMass) (narrower).  
Status of the work: planned for EinsteinConstraintEquations, after §5.1.  
Needed by 2 papers (not checked):

- [Stefanos Aretakis, Stefan Czimek, Igor Rodnianski, *The characteristic gluing problem for the Einstein equations and applications*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0030): as ADM invariants (E, P, L, C under parity conditions)
- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as ADM mass (ADM mass of an n-dimensional Riemannian asymptotically flat end, normalization (2(n−1)ω_{n−1})⁻¹, each end separately)

### Ahlfors regular metric space

Also: Ahlfors regularity; Ahlfors n-regular; Ahlfors–David regular; Ahlfors-regular metric space; Ahlfors β-regular space; Ahlfors-regular metric; Ahlfors–David regular space.  
A metric measure space (X,μ) is Ahlfors Q-regular if there is C≥1 with C⁻¹r^Q≤μ(B(x,r))≤Cr^Q for all x∈X and 0<r<diam X; for a metric space one takes μ=H^Q, the Q-dimensional Hausdorff measure.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RealVariableHarmonicAnalysis §1.1 Doubling measures](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealVariableHarmonicAnalysis) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 2 papers (not checked):

- [Giuliano Basso, Denis Marti, Stefan Wenger, *Geometric and analytic structures on metric spaces homeomorphic to a manifold*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0064): as Ahlfors regularity (integer dimension n with Hausdorff measure)
- [Nicolás Matte Bon, Volodymyr Nekrashevych, Tianyi Zheng, *Liouville property for groups and conformal dimension*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01360-x): as Ahlfors-regular metric (metrics on the limit space J_G)

### ALG manifold

Also: ALG gravitational instanton; ALG coordinate system; ALG gravitational instanton of order n.  
A hyperkähler four-manifold is ALG if it is polynomially asymptotic to a flat ALG model: the quotient of T*C_β, with its flat hyperkähler metric (C² modulo (z,u)↦(e^(2πiβ)z,e^(-2πiβ)u)), by a rank-two lattice subbundle of the fibres invariant under the cotangent monodromy, with β∈{1/2,1/3,2/3,1/4,3/4,1/6,5/6,1}. It is a flat T²-fibration over a two-dimensional flat cone, with quadratic volume growth.

Built on: Euclidean cone over a metric space; Flat torus; Gravitational instanton.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HyperkahlerAndQuaternionKahlerGeometryDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as ALG manifold (polynomial asymptotics to the flat torus-bundle models)
- [Gao Chen, Jeff Viaclovsky, Ruobing Zhang, *Torelli-type theorems for gravitational instantons with quadratic volume growth*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0020): as ALG gravitational instanton (order n=2, with respect to a fixed ALG coordinate system)

### ALG* manifold

Also: ALG* gravitational instanton; ALG* coordinate system; ALG* gravitational instanton of order n.  
A hyperkähler four-manifold is ALG* if it is polynomially asymptotic to an ALG* model: type I_k (k≥1) is the Gibbons–Hawking metric over (S¹×R²) minus a compact set with V=k log r, r the Euclidean radius in R², and type I*_k is a Z₂ quotient of I_(2k) covering inversion of R² combined with rotation by π on S¹. It has quadratic volume growth with logarithmically degenerating fibres.

Built on: Gibbons–Hawking ansatz; Gravitational instanton; Metric quotient by an isometric group action.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HyperkahlerAndQuaternionKahlerGeometryDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as ALG* manifold (types I_k and I*_k with polynomial asymptotics)
- [Gao Chen, Jeff Viaclovsky, Ruobing Zhang, *Torelli-type theorems for gravitational instantons with quadratic volume growth*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0020): as ALG* gravitational instanton (model parameters κ₀, L)

### Algorithmic computability

A map between classes of finitely encoded objects is computable if a Turing machine halts on every valid input encoding and returns an encoding of the required output. For objects considered up to isomorphism the output may be any valid presentation of the required isomorphism class; an infinite object requires a specified finite representation.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ComputabilityTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComputabilityTheory); [SaturationAndQuantifierElimination §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SaturationAndQuantifierElimination).  
Status of the work: planned for ComputabilityTheory, after §0.1.  
Needed by 2 papers (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Algorithmic computability (exact presentations of Floer modules, invariants and spectral-sequence pages)
- [Marco Linton, *One-relator hierarchies*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0040): as Isomorphism problem within a class (decision algorithm for isomorphism of finite one-relator presentations under the promise that the first group is parafree)

### Allen–Cahn energy

For ε>0 and a potential W on R, the Allen–Cahn energy on a Riemannian domain U is E_ε(u;U)=∫_U(ε|∇u|²/2+W(u)/ε)dvol. Critical points have vanishing first variation against compactly supported scalar variations, with any boundary conditions specified separately.

Built on: Double-well potential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VariationalMethods, after §2.1.  
Needed by 2 papers (not checked):

- [Otis Chodosh, Christos Mantoulidis, *Minimal surfaces and the Allen–Cahn equation on 3-manifolds: index, multiplicity, and curvature estimates*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.4): as Allen–Cahn energy (normalized even double well; energy uniformly bounded as ε→0)
- [Yangyang Li, Zhihan Wang, *Minimal hypersurfaces for generic metrics in dimension 8*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01333-0): as Allen–Cahn energy (smooth even double well with nondegenerate minima ±1, closed manifold, σ-normalized)

### Anticanonical divisor

Also: Divisor in |-K_X|.  
An anticanonical divisor on a complex manifold X is an effective divisor D with O(D)≅K_X⁻¹, i.e. the zero divisor of a nonzero holomorphic section of the anticanonical bundle; its class is -K_X.

Built on: Divisor on a complex manifold; Anticanonical bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [LogCalabiYauPairs §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower).  
Status of the work: planned for ComplexManifolds, after §7.5.  
Needed by 2 papers (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Anticanonical divisor (on a compact complex surface, removed to give the open manifold)
- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Smooth anticanonical divisor (symplectic version, integrally Poincaré dual to c₁(M), in a monotone M with [ω]=c₁)

### Area ratio

Also: Density ratio; Mass ratio; Volume ratio.  
For a Radon measure μ on R^N (the area of an immersed n-submanifold or the weight of an n-varifold), x∈R^N and r>0, the n-dimensional area ratio is μ(B_r(x))/(ω_nr^n), ω_n the volume of the unit n-ball; μ has bounded area ratios if this is bounded uniformly in x and r, and its limit as r↓0 is the density Θ^n(μ,x).

Built on: Weight measure of a varifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Varifolds §Balls and densities](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (wider).  
Needed by 2 papers (not checked):

- [Jason D. Lotay, Felix Schulze, Gábor Székelyhidi, *Ancient solutions and translators of Lagrangian mean curvature flow*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-023-00143-5): as Area ratio (normalization μ(B(x,r))/r^n, uniform in time and in approximating flows)
- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Varifold density (the density Θ_V(x)=lim_{r↓0}‖V‖(B_r(x))/(ω_n r^n), the limit of the area ratio of the weight (existing by monotonicity for stationary V))

### Area-minimizing hypersurface

Also: Mass-minimizing hypersurface.  
An oriented hypersurface is area minimizing when its multiplicity-one integration current is locally area minimizing in the prescribed coefficient class. For singular hypersurfaces this is a property of the associated locally integral current, rather than just vanishing mean curvature of the smooth locus.

Built on: Area-minimizing current; Integral current.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricCurrents §G5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (wider); [GeometricCurrents §G7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (narrower).  
Needed by 2 papers (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Area-minimizing hypersurface (oriented Euclidean hypercones and their smoothing leaves)
- [Gábor Székelyhidi, *Uniqueness of certain cylindrical tangent cones*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01445-1): as Area-minimizing hypersurface (boundaries of locally perimeter-minimizing sets in open subsets of R^{n+1})

### A∞-category

Also: A-infinity category; Uncurved A∞-category; Curved A∞-category; A∞ category; Strictly unital A∞ category; Cohomologically unital A∞ category.  
An A∞-category over a field (or commutative ring) K has a set of objects, graded K-modules hom(X,Y) and multilinear maps μ^d:hom(X_{d−1},X_d)⊗…⊗hom(X_0,X_1)→hom(X_0,X_d)[2−d] for d≥1 satisfying the A∞-associativity equations; μ¹ is then a differential and μ² induces an associative composition on the cohomology category H(A). It is cohomologically unital if H(A) has identity morphisms; curved versions also allow μ⁰, and Z/2-graded versions take gradings modulo 2.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [FukayaTheory §0.2 Curvature, bounding data and potential components (FK0.2)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower); [DGAInfinity §2.3 `A∞` categories and functors](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity).  
Status of the work: planned for DGAInfinity, after §2.3.  
Needed by 2 papers (not checked):

- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as A∞-category (uncurved, cohomologically unital, Z- and Z/2-graded, with base change along field extensions)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as A∞ category (small, graded by G with Z→G→Z/2, cofibrant hom-complexes, cohomologically unital (strictly unital models))

### Beltrami coefficient

Also: Complex dilatation.  
For a weakly differentiable planar map f, its Beltrami coefficient is μ_f=∂̄f/∂f wherever ∂f≠0, with Wirtinger derivatives ∂=(∂x-i∂y)/2 and ∂̄=(∂x+i∂y)/2. Set μ_f=0 where the derivative is undefined or ∂f=0; for quasiconformal maps this specifies an almost-everywhere representative.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [TeichmullerGeometry §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Status of the work: defined in TeichmullerGeometry §7.4.  
Needed by 2 papers (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Beltrami coefficient (orientation-preserving planar quasiconformal maps)
- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Beltrami differential (abstract L^∞ Beltrami differential μ dz̄/dz on D* with ‖μ‖∞<1, extended to the sphere by reflection or by zero)

### Blow-down limit of a current

Also: Blow-down limit.  
A blow-down limit of a k-current T in Euclidean space is a local flat limit of (x↦x/R_j)_#T for some sequence R_j→∞. The current pushforward includes its k-dimensional Jacobian; a limit is called a tangent cone at infinity when it is dilation invariant.

Built on: Flat norm; Integral current.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [Varifolds §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (same).  
Needed by 2 papers (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Blow-down limit (multiplicity-one area-minimizing cone as subsequential limit)
- [Costante Bellettini, *Extensions of Schoen–Simon–Yau and Schoen–Simon theorems via iteration à la De Giorgi*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01317-0): as Tangent cone at infinity (varifold blow-downs M/R_j, R_j→∞, of stationary immersed hypersurfaces with Euclidean volume growth)

### Blow-up of a complex manifold at a point

Also: Blowup; Blow-up; Monoidal transformation.  
The blow-up of a complex n-manifold M at a point p replaces p by the projective space P(T_pM) of complex lines through p: in a chart U⊂C^n it is {(z,ℓ)∈U×CP^(n-1):z∈ℓ}, glued to M∖{p}. The projection to M is a proper holomorphic map that is biholomorphic off the exceptional divisor E≅CP^(n-1); blow-ups of smooth varieties along smooth centres are defined similarly.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [FourManifolds §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower); [ComplexKahlerGeometry §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Status of the work: planned for FourManifolds, after §6.1.  
Needed by 2 papers (not checked):

- [Yu Li, Bing Wang, *On Kähler Ricci shrinker surfaces*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a1): as Blowup (one point of a complex surface (C² or CP¹×C))
- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Blow-up of a complex surface at a point (complex surfaces, CP² blown up at k points, and the symplectic blow-up with exceptional classes of area 1)

### Brieskorn manifold

Also: Brieskorn sphere; Brieskorn homology sphere; Σ(a,b,c).  
For integers a_1,…,a_n≥2, the Brieskorn manifold Σ(a_1,…,a_n) is the link {z_1^{a_1}+⋯+z_n^{a_n}=0}∩S^{2n−1}_ε of the isolated singularity at 0∈C^n, with its complex link orientation. For n=3 and pairwise coprime a,b,c, Σ(a,b,c) is an integral homology 3-sphere, Seifert fibred by t·z=(t^{bc}z_1,t^{ac}z_2,t^{ab}z_3) with three exceptional fibres of orders a,b,c.

Built on: Link of an isolated singularity; Isolated hypersurface singularity; Seifert fibered space; Homology sphere.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [GraphManifolds §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphManifolds).  
Status of the work: planned for AlgebraicTopologyPartII, after §4.1.  
Needed by 2 papers (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Brieskorn sphere (n=3, pairwise coprime exponents, with the weighted circle action)
- [Sungkyung Kang, JungHwan Park, Masaki Taniguchi, *Exotic Dehn twists and homotopy coherent group actions*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01378-1): as Brieskorn homology sphere (Seifert fibred integral homology 3-spheres Σ(a₁,…,a_n), n≥3 pairwise coprime, oriented as singularity links)

### Capped periodic orbit

Also: Capped orbit; Capped periodic trajectory.  
For a Hamiltonian flow on (M,ω), a capped q-periodic orbit is a pair (z,u) of a contractible q-periodic orbit z of the flow and a capping disc u with boundary z, two cappings being identified when they are homotopic relative to the boundary. Coarser identifications (equal area and Chern number) are used in some settings.

Built on: Hamiltonian flow.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (four readings). Places: [DGFloer §7.C.1 Capped loop cover, periods and the time-dependent variational equation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower).  
Status of the work: planned for DGFloer, after §7.C.1.  
Needed by 2 papers (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Capped periodic orbit (Hamiltonian flows on S²; all loops contractible)
- [Dustin Connery-Grigg, *Hamiltonian Floer theory on surfaces: linking, positively transverse foliations and spectral invariants*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01274-0): as Capped loop (general; on surfaces the finer relation [w#(−w′)]=0 in π₂, which agrees there)

### Carnot–Carathéodory distance

Also: Sub-Riemannian distance; CC distance; Control distance.  
For a sub-Riemannian structure on M, d_CC(x,y) is the infimum of the lengths of horizontal curves from x to y, and +∞ if there is none. Under Hörmander’s condition on a connected manifold it is finite, continuous and induces the manifold topology (Chow–Rashevskii).

Built on: Horizontal curve; Sub-Riemannian structure; Hörmander condition.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [YoungIntegrationAndRoughPaths §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YoungIntegrationAndRoughPaths).  
Status of the work: planned for DifferentialGeometry, after Layer 4.  
Needed by 2 papers (not checked):

- [Omar Mohsen, *Tangent groupoid and tangent cones in sub-Riemannian geometry*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0013): as Carnot-Caratheodory metric (depends on chosen generators and Euclidean norm; rescaled d_t=d_1/t)
- [Stefan Wenger, Robert Young, *Constructing Hölder maps to Carnot groups*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1007): as Carnot–Carathéodory distance (Carnot groups with a left-invariant Riemannian metric d_R restricted to the first stratum; left-invariant and homogeneous under dilations)

### Cartan subspace

Also: Maximal abelian subspace of p; Maximal split abelian subspace; Maximal split abelian subalgebra; R-split Cartan subgroup; R-split Cartan subalgebra; maximal abelian subspace of 𝔭; maximal ℝ-split torus; A = exp 𝔞.  
For a Cartan decomposition g=k⊕p of a real semisimple Lie algebra, a Cartan subspace is a maximal abelian subspace a⊂p; any two are conjugate under K, and dim a is the real rank of g. Its elements act on g by commuting diagonalizable operators with real eigenvalues; it is not in general a (complex) Cartan subalgebra.

Built on: Cartan decomposition.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealSemisimpleLieGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same); [LieGroupsPartII §Iwasawa triples](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieGroupsPartII) (wider); [LieGroupsPartII §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieGroupsPartII) (wider); [LieGroups §9.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups) (same).  
Needed by 2 papers (not checked):

- [Olivier Guichard, François Labourie, Anna Wienhard, *Positivity and representations of surface groups*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10022): as Cartan subspace (general)
- [Danijela Damianović, Ralf Spatzier, Kurt Vinhage, Disheng Xu, *The Zimmer program for partially hyperbolic actions*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n1): as R-split Cartan subgroup (subalgebra 𝔞 and subgroup A=exp 𝔞, all choices conjugate)

### CAT(0) cube complex

Also: CAT(0) cubical complex.  
A CAT(0) cube complex is a simply connected nonpositively curved cube complex. When it is finite-dimensional, its ℓ²-path metric with unit Euclidean cubes is a complete CAT(0) metric space (Gromov's link condition with the Cartan–Hadamard theorem).

Built on: Nonpositively curved cube complex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap PolyhedralAndCubicalComplexesDictionary ([pull request #6414](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6414), open).  
Needed by 2 papers (not checked):

- [Zachary Munro, *Random groups are not n-cubulated*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0031): as CAT(0) cube complex (general, mainly finite-dimensional)
- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as CAT(0) cube complex (finite-dimensional, not necessarily locally finite; metric or combinatorial (simply connected, flag links) definition)

### Cauchy hypersurface

A Cauchy hypersurface in a spacetime is a hypersurface met exactly once by every inextendible causal curve. It is achronal; when one works only with a future development, the initial hypersurface is understood as its initial boundary.

Built on: Causal curve; Spacetime.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LorentzianGeometry §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same); [LorentzianGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same).  
Needed by 2 papers (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Cauchy hypersurface (initial hypersurface of a vacuum spacetime)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Cauchy hypersurface (initial hypersurface relative to which future regularity is asserted)

### Cellular action

Also: G-CW-complex; Cellular group action; Admissible cellular action; Rigid cellular action; Action without inversions.  
An action of a discrete group G on a CW complex Z is cellular if each g∈G permutes the open cells, mapping each cell homeomorphically onto a cell. It is rigid (admissible), making Z a G-CW-complex, if moreover every element mapping a cell to itself fixes that cell pointwise; for simplicial actions this can be achieved by barycentric subdivision.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FreeGroupsAndLimitGroups §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups) (narrower).  
Status of the work: planned for AlgebraicTopology, after §4.5.  
Needed by 2 papers (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Cellular action (general cellular actions); Rigid cellular action (rigid case: cell stabilizers fix their cells pointwise)
- [Sungkyung Kang, JungHwan Park, Masaki Taniguchi, *Exotic Dehn twists and homotopy coherent group actions*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01378-1): as Equivariant CW complex (finite G-CW complexes for the compact Lie group G=S¹×Z_p, cells G/H×D^n)

### Cheeger–Gromov convergence

Also: Smooth convergence up to diffeomorphisms; Smooth Cheeger–Gromov convergence.  
Pointed Riemannian manifolds (M_i,g_i,p_i) converge in the Cheeger–Gromov sense to (M,g,p) if there are an exhaustion of M by open sets U_k ∋ p and smooth embeddings φ_k:U_k→M_k with φ_k(p)=p_k such that φ_k*g_k→g smoothly on compact subsets. On a fixed compact manifold, tuples of tensors T_i converge in this sense if there are diffeomorphisms f_i with f_i*T_i→T smoothly, the same f_i for all components.

Built on: Smooth convergence of tensor fields.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Poincare3D §2.4. Complete pointed limits](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Poincare3D).  
Status of the work: planned for Poincare3D, after §2.4.  
Needed by 2 papers (not checked):

- [Hongyi Liu, *A compactness theorem for hyperkähler 4-manifolds with boundary*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0037): as Cheeger-Gromov convergence (tuples of tensors on a fixed compact manifold, possibly with boundary)
- [Tobias Holck Colding, William P. Minicozzi II, *Singularities of Ricci flow and diffeomorphisms*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00157-1): as Pointed smooth convergence (pointed limits of Ricci flows and of their potential functions, smooth on compact space-time sets)

### Chern number

Also: Characteristic number; c₁²; Chern number square.  
For a complex vector bundle E over a closed oriented 2n-manifold X and a monomial c_I=c_{i_1}⋯c_{i_r} with Σi_j=n, the Chern number is c_I(E)[X]=⟨c_{i_1}(E)∪⋯∪c_{i_r}(E),[X]⟩∈Z. For a Spinᶜ structure s on a closed oriented 4-manifold, c₁(s)² denotes c₁(L)²[X] for its determinant line L, the intersection-form square of c₁(s).

Built on: First Chern class; Determinant line of a Spinᶜ structure; Intersection form.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [SeibergWittenTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (narrower); [CyclotomicClassGroupsAndStickelberger §4.3 Shared abelian arithmetic and the modular Tate factor](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CyclotomicClassGroupsAndStickelberger) (narrower).  
Status of the work: defined in SeibergWittenTheory (Conventions).  
Needed by 2 papers (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Chern number square (c₁(s)² for a Spinᶜ structure on a closed oriented 4-manifold)
- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Intersection number (top intersection numbers (L^n)=∫c₁(L)^n of line bundles on projective varieties, and (L^(n+1)·M))

### Chern–Simons–Dirac functional

Also: CSD functional.  
For a closed oriented Riemannian 3-manifold with Spinᶜ structure and a reference Spinᶜ connection B₀, L(B,Ψ)=−(1/8)∫_Y(B^t−B₀^t)∧(F_{B^t}+F_{B₀^t})+(1/2)∫_Y⟨D_BΨ,Ψ⟩dvol, where B^t is the induced connection on the determinant line with imaginary-valued curvature. Its formal L² gradient gives the three-dimensional Seiberg–Witten equations; L is invariant under gauge transformations homotopic to 1 and changes by a constant depending on the homotopy class of u and c₁(s) otherwise.

Built on: Seiberg–Witten configuration space; Dirac operator; Gauge group; Determinant line of a Spinᶜ structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: symplectic and contact topology and Floer theory: symplectic capacities and ellipsoid embeddings, Legendrian links and exact Lagrangian fillings, monopole Floer homology.  
Needed by 2 papers (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Chern–Simons–Dirac functional (Kronheimer–Mrowka normalization, lifted to the blown-up configuration space with perturbations)
- [Sungkyung Kang, JungHwan Park, Masaki Taniguchi, *Exotic Dehn twists and homotopy coherent group actions*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01378-1): as Chern–Simons–Dirac functional (restricted to the global Coulomb slice of a rational homology 3-sphere, Manolescu's normalisation)

### Classifying map of a bundle

Also: Classifying map; Classifying map of a vector bundle; Classifying map of a manifold bundle.  
For a topological group G, every numerable principal G-bundle P→B (e.g. over a paracompact base) is isomorphic to f*EG for a map f:B→BG, unique up to homotopy; f is its classifying map. Fibre bundles with structure group G correspond to principal bundles via P×_G F, so real rank-n vector bundles are classified by maps to BO(n) (and stably to BO), and smooth X-bundles with structure group G⊆Diff(X) by maps to BG.

Built on: Universal bundle; Principal bundle; Associated bundle; Diffeomorphism group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CharacteristicClasses §1.1b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (same); [TopologicalKTheory §T1.6a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalKTheory) (narrower).  
Needed by 2 papers (not checked):

- [Manuel Krannich, Alexander Kupers, *The Disc-structure space*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.25): as Classifying map of a vector bundle (real vector bundles over manifolds, rank n and stabilized)
- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Classifying map of a manifold bundle (smooth X-bundles with structure group G⊆Diff(X); image e_*[B] of the fundamental class in homology)

### Closed braid

Also: Braid closure; Closed n-braid.  
A closed braid is a smooth link in a solid torus S¹×D² (or around an axis in R³) on each component of which the projection to S¹ is an orientation-preserving covering; equivalently it is the closure of a geometric braid, with the number of strands equal to the total degree. Closed braids up to isotopy through closed braids correspond to conjugacy classes in the braid groups.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [KhovanovHomology §8.7 Geometric braid closures](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KhovanovHomology) (narrower).  
Status of the work: planned for GeometricTopology, after §4.2.3.  
Needed by 2 papers (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Closed braid (links in S¹×int(D), n points moving once around)
- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Braid closure (closures of braids in S³; Alexander and Markov theorems for invariance)

### Closed characteristic

Also: Closed leaf of the characteristic foliation.  
A closed characteristic of a hypersurface S in a symplectic manifold is an embedded circle in S tangent to its characteristic line field; equivalently a nonconstant periodic orbit, up to reparametrisation, of the Hamiltonian flow of any defining function of S. Its action is ∫_γλ for a primitive λ of ω near S.

Built on: Characteristic foliation.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DGFloer §6.4 Hypersurfaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer).  
Status of the work: planned for DGFloer, after §6.4.  
Needed by 2 papers (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Closed characteristic (boundaries of star-shaped domains in C^n, Reeb orbits of λ₀)
- [Pazit Haim-Kislev, Yaron Ostrover, *A counterexample to Viterbo’s conjecture*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.5): as Closed characteristic (smooth convex boundaries); Generalized closed characteristic (non-smooth convex boundaries, e.g. polytopes and products of polygons)

### Cluster

Also: q-cluster.  
For a Riemannian manifold with positive density dμ=e^(-W)dvol, a q-cluster is a labelled partition, up to μ-null sets, into q measurable cells of finite weighted perimeter. Its volume vector is (μ(Ω_i)) and its total perimeter is ½Σ_iP_μ(Ω_i), counting each shared interface once.

Built on: Perimeter in a weighted Riemannian manifold.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (four readings). Places: [GaussianIsoperimetryAndClusters §3.1 Clusters](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaussianIsoperimetryAndClusters) (narrower).  
Status of the work: planned for GaussianIsoperimetryAndClusters, after §3.4.  
Needed by 2 papers (not checked):

- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Cluster (Gaussian probability measure on R^n)
- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Cluster (unweighted R^n (Lebesgue) and probability-normalized round S^n; ordered q-tuple of locally finite perimeter cells, last cell the infinite-volume exterior in R^n); Volume vector (the volume vector (V(Ω_i)) of a cluster, with exterior coordinate ∞ in R^n and the simplex constraint on the probability-normalized S^n)

### Cohomological sweepout

Also: k-sweepout; p-sweepout.  
Fix a cycle space with a specified class λ∈H¹(Z;Z₂); a continuous map Φ:X→Z from a finite parameter complex is a k-sweepout if Φ*(λ^k)≠0. In hypersurface min-max theory Z is the flat-topology component of null-homologous mod-two cycles and λ is its distinguished nonzero degree-one class.

Built on: Cubical complex; Integral cycle space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 2 papers (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Cohomological sweepout (finite cubical parameter domains, k≥1)
- [Yangyang Li, Zhihan Wang, *Minimal hypersurfaces for generic metrics in dimension 8*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01333-0): as p-sweepout (flat-continuous maps from finite cubical complexes, no mass concentration)

### Compactly supported homeomorphism

Also: Homeomorphism with compact support.  
A homeomorphism φ of a manifold M, possibly with boundary, is compactly supported if the closure of {x:φ(x)≠x} is a compact subset of the interior of M; for compact M this means φ is the identity near ∂M. Such homeomorphisms form a group Homeo_c(M).

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [InverseGaloisAndArithmeticFundamentalGroupsPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroupsPartII) (narrower).  
Status of the work: planned for GeometricTopology, after §3.4.  
Needed by 2 papers (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Compactly supported homeomorphism (closed two-disc)
- [David Baraglia, Hokuto Konno, *Irreducible 4-manifolds can admit exotic diffeomorphisms*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0040): as Boundary-fixed diffeomorphism (smooth analogue: diffeomorphisms of a compact four-manifold equal to the identity near the whole boundary)

### Completed Heegaard Floer homology

Completed minus Heegaard Floer homology is the homology of CF^-⊗_{F[U]}F[[U]], and completed infinity homology uses CF^∞⊗_{F[U,U^(-1)]}F((U)). Completion is performed at chain level with the indicated coefficient rings; the ordinary plus version is retained for U-locally nilpotent complexes.

Built on: Heegaard Floer chain complex; Heegaard Floer homology.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeegaardFloer §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [CombinatorialHeegaardFloer §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer).  
Status of the work: planned for HeegaardFloer, after §6.9.  
Needed by 2 papers (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Completed Heegaard Floer homology (F=F₂, closed oriented three-manifolds with Spinᶜ structure)
- [Ian Zemke, *The equivalence of lattice and Heegaard Floer homology*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0044): as Completed Heegaard Floer homology (completed minus version over F[[U]])

### Conformal class

Also: Conformal structure; Conformal automorphism; Conformal class of a Riemannian metric; [g].  
The conformal class of a Riemannian metric g on M is [g]={e^{2ω}g: ω∈C^∞(M)}; a diffeomorphism f is conformal from (M,[g]) to (M′,[g′]) if f^*g′∈[g], and the conformal automorphisms of (M,[g]) form a group. In dimension two an oriented conformal class is the same as a complex structure.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Yamabe §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Yamabe); [Surfaces §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/Surfaces); [EinsteinConstraintEquations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EinsteinConstraintEquations).  
Status of the work: planned for DifferentialGeometry, after §12.1.  
Needed by 2 papers (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Conformal class (smooth conformal factors on closed manifolds; conformal automorphisms)
- [Yangyang Li, Zhihan Wang, *Minimal hypersurfaces for generic metrics in dimension 8*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01333-0): as Conformal class (C^{k,α} conformal factors (k≥4) or smooth ones, topology from G^{k,α}(M))

### Connected sum of knots

Also: Knot sum; K₁#K₂.  
The connected sum K₁#K₂ of oriented knots in S³ is obtained by placing them in disjoint balls, removing a small unknotted arc from each and joining the four endpoints by two arcs so that the orientations match. It is well defined on oriented isotopy classes, commutative and associative, with the unknot as unit; the same construction applies to knots in oriented 3-manifolds M₁,M₂, giving a knot in M₁#M₂.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [GeometricTopology §4.1 Knot types, mirrors and connected sums](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: defined in GeometricTopology §4.1.  
Needed by 2 papers (not checked):

- [Irving Dai, Sungkyung Kang, Abhishek Mallick, JungHwan Park, Matthew Stoffregen, *The \((2,1)\)-cable of the figure-eight knot is not smoothly slice*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01286-w): as Connected sum of knots (oriented knots in S³)
- [Mark Brittenham, Susan Hermiller, *Unknotting number is not additive under connected sum*, Annals of Mathematics 204 (2026), no. 2](https://doi.org/10.4007/annals.2026.204.2.7): as Connected sum (oriented knots in S³)

### Connection form on a principal circle bundle

Also: Circle connection; U(1)-connection.  
A connection on a principal S¹-bundle is an S¹-invariant real one-form θ equal to 1 on the infinitesimal generator of the action (equivalently an iR-valued form). Its curvature dθ is basic and descends to a closed two-form whose class is a fixed multiple of the first Chern class, the factor depending on the fibre-period normalization.

Built on: Principal circle bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothBundlesConnections §B3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (wider); [SmoothBundlesConnections §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (same); [SmoothBundlesConnections §B4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (wider).  
Needed by 2 papers (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Circle connection (fibre period 2π)
- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as Connection on a principal bundle and its curvature (structure group SU(2): Lie-algebra-valued connection, curvature F_A in Ω²(g_P), covariant derivative d_A and its L²-adjoint d_A^*)

### Contact structure

Also: Co-oriented contact structure; Contact distribution.  
A contact structure on a (2n+1)-manifold M is a hyperplane field ξ that is maximally non-integrable: locally ξ=ker α with α∧(dα)^n nowhere zero. It is co-oriented if TM/ξ is oriented, equivalently ξ=ker α for a global contact form α positive on the co-orientation, determined up to multiplication by a positive function.

Built on: Contact form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ContactGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (wider); [ContactGeometry §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (same); [ContactGeometry §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (same).  
Needed by 2 papers (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Co-oriented contact structure (co-oriented contact structures on closed manifolds)
- [Dan Cristofaro-Gardiner, Umberto Hryniewicz, Michael Hutchings, Hui Liu, *Proof of Hofer-Wysocki-Zehnder’s two or infinity conjecture*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1072): as Contact structure (cooriented contact structures ξ=ker λ on 3-manifolds, oriented by dλ)

### Contactomorphism

Also: Contactomorphism group; Cont₀(M,ξ); Contact isotopy.  
A contactomorphism of a contact manifold (M,ξ) is a diffeomorphism φ with dφ(ξ)=ξ, equivalently φ*α=e^fα for a defining form α (co-orientation preserving). A contact isotopy is a smooth path of contactomorphisms starting at the identity, and Cont₀(M,ξ) is the group of contactomorphisms reachable by contact isotopies.

Built on: Contact structure; Contact form.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ContactGeometry §2.3 Contactomorphisms](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (narrower).  
Status of the work: planned for ContactGeometry, after §2.3.  
Needed by 2 papers (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Identity component of the contactomorphism group (identity component Cont₀(M,ξ) and paths ψ_t, t∈[0,1])
- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Contactomorphism (coorientation-preserving self-maps)

### Convex cocompact group action

Also: Convex cocompact action; Convex-cocompact action; Convex cocompact subgroup; Convex cocompact discrete group; convex cocompact group; convex cocompact subgroup.  
A discrete subgroup Γ of Isom(H^n), or of Aut(Ω) for a properly convex domain Ω⊂RP^d, acts convex cocompactly if its convex core is nonempty and compact. In hyperbolic space this is equivalent to Γ acting cocompactly on some nonempty Γ-invariant closed convex set; in the projective setting (Danciger–Guéritaud–Kassel) the full orbital limit set must be used, and that weaker condition is not equivalent.

Built on: Convex core; Cocompact group action; Full orbital limit set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap HigherTeichmullerTheoryDictionary ([pull request #6376](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6376), open).  
Needed by 2 papers (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Convex-cocompact action (discrete projective groups preserving properly convex Ω, full orbital limit set convention)
- [Osama Khalil, *Exponential mixing via additive combinatorics*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1076): as Convex cocompact group (rank one symmetric spaces)

### Convex polygon

Also: Polygon in R²; Rational convex polygon.  
A convex polygon is the convex hull of finitely many points of R² with nonempty interior; its edges are its one-dimensional faces and its vertices its zero-dimensional faces, traversed cyclically in a fixed orientation. It is rational if each edge has rational slope, hence a primitive integral direction vector.

Built on: Facet.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for CombinatorialConvexPolytopes, after §2.4.  
Needed by 2 papers (not checked):

- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Convex polygon (rational polygons with primitive integral edge directions)
- [David Kalaj, Petar Melentijević, *Gaussian Curvature Conjecture For Minimal Graphs*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0034): as Convex quadrilateral (four vertices, sides labelled cyclically)

### Curvature-dimension condition

Also: CD(K,N); Lott–Sturm–Villani condition; Reduced curvature-dimension condition CD*(K,N).  
For K∈R and N∈[1,∞), a metric measure space (X,d,m) satisfies CD(K,N) if any μ₀=ρ₀m, μ₁=ρ₁m in P₂(X) with bounded support are joined by a W₂-geodesic (μ_t) and an optimal coupling π with S_{N′}(μ_t|m)≤−∫[τ^{(1−t)}_{K,N′}(d(x,y))ρ₀(x)^{−1/N′}+τ^{(t)}_{K,N′}(d(x,y))ρ₁(y)^{−1/N′}]dπ(x,y) for all t∈[0,1] and N′≥N, where S_{N′}(ρm|m)=−∫ρ^{1−1/N′}dm is the Rényi entropy and τ are the distortion coefficients. CD*(K,N) uses σ^{(t)}_{K,N′} in place of τ; a Riemannian manifold with its volume satisfies CD(K,N) iff Ric≥K and dim≤N.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OptimalTransport §14.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport) (same).  
Needed by 2 papers (not checked):

- [Elia Bruè, Alessandro Pigati, Daniele Semola, *Topological regularity and stability of noncollapsed spaces with Ricci curvature bounded below*, Duke Mathematical Journal 175 (2026), no. 15](https://doi.org/10.1215/00127094-2025-0078): as Curvature-dimension condition CD(K, N) (N∈[1,∞), with the CD* variant)
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Curvature-dimension condition (N>1, extended-value conventions)

### Cyclic Brakke flow

Also: Cyclic mod 2 Brakke flow.  
An integral Brakke flow is cyclic (mod 2) if for almost every time t the mod-2 flat chain associated with the integral varifold slice V_t, obtained by reducing its multiplicity modulo two, has zero boundary.

Built on: Brakke flow; Flat chain; Integral current modulo two.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 2 papers (not checked):

- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Cyclic Brakke flow (integral Brakke flows in a Euclidean domain)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Cyclic Brakke flow (general)

### Cylindrical Lagrangian submanifold

Also: Conical Lagrangian; Exact Lagrangian cylindrical at infinity.  
In a Liouville manifold or sector, a cylindrical (conical) Lagrangian is a properly embedded exact Lagrangian submanifold L that is invariant under the Liouville flow outside a compact set (λ|_L=0 there); it is asymptotic to a Legendrian ∂∞L⊂∂∞X. In a stopped Liouville manifold ∂∞L is required to avoid the stop.

Built on: Liouville manifold; Ideal contact boundary of a Liouville manifold; Legendrian submanifold; Stopped Liouville manifold.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeegaardFloer §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer).  
Status of the work: planned for CotangentLagrangian, after §2.3.  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Conical Lagrangian (conical at infinity or in prescribed sector ends, asymptotic Legendrian avoiding the stop)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Cylindrical submanifold (arbitrary properly embedded submanifolds, neighbourhoods and hypersurfaces invariant under the Liouville flow outside a compact set)

### Deformation retraction

Also: Strong deformation retract; Weak deformation retraction; Deformation retract; Deformation retraction in the strong sense.  
A subspace A⊆X is a (strong) deformation retract if there is a homotopy H:X×[0,1]→X from id_X to a retraction X→A with H(a,t)=a for all a∈A and t; in the weak version H only maps A into A at all times. Either implies that the inclusion A↪X is a homotopy equivalence; conversely, if (X,A) has the homotopy extension property (e.g. a CW pair) and the inclusion is a homotopy equivalence, A is a strong deformation retract.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AlgebraicTopology §8.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology); [GeometricTopology §11.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [FourManifolds §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for AlgebraicTopology, after §4.5.  
Needed by 2 papers (not checked):

- [Daniel Ketover, Yevgeny Liokumovich, *The Smale conjecture and min-max theory*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01334-z): as Deformation retraction (made precise as the inclusion of Clifford tori into Heegaard tori being a homotopy equivalence)
- [Gregory Berkolaiko, Igor Zelenko, *Morse inequalities for ordered eigenvalues of generic self-adjoint families*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01284-y): as Strong deformation retract (general)

### Determinant line of a Fredholm operator

Also: Orientation line; Fredholm determinant line; Determinant line bundle of a Fredholm family; Orientation module.  
For a real Fredholm operator D, det(D)=Λ^max ker D⊗(Λ^max coker D)^* is a real line; for a continuous family of Fredholm operators these lines form a locally trivial line bundle (Quillen's construction). An orientation of D is an orientation of det(D), and the orientation module is the free abelian group of rank one generated by the two orientations modulo the relation that they sum to zero.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeegaardFloer §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (same); [InstantonFloerTheory §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InstantonFloerTheory) (same); [SymplecticFieldTheory §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory) (narrower).  
Needed by 2 papers (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Orientation line (linearized gauge-fixed Seiberg–Witten operators along Floer trajectories, glued coherently to sign the integral differential)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Determinant line (real Cauchy–Riemann operators and their families)

### Dilation of a graded Lie algebra

Also: Graded dilation; Anisotropic dilation; Homogeneous dilation.  
For a graded Lie algebra g=⊕_(i≥1)g_i with [g_i,g_j]⊂g_(i+j) and t>0, the dilation α_t (or δ_t) acts on g_i as multiplication by t^i. It is a Lie algebra automorphism with α_sα_t=α_(st), hence an automorphism of the Baker–Campbell–Hausdorff group, and it acts on Grassmannians of g.

Built on: Baker–Campbell–Hausdorff group of a nilpotent Lie algebra; Grassmannian.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LieGroups, after §5.3.  
Needed by 2 papers (not checked):

- [Omar Mohsen, *Tangent groupoid and tangent cones in sub-Riemannian geometry*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0013): as Dilation of a graded Lie algebra (graded nilpotent Lie algebras, action on subspaces)
- [Stefan Wenger, Robert Young, *Constructing Hölder maps to Carnot groups*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1007): as Carnot dilation (group automorphisms δ_r=exp∘α_r∘exp⁻¹ of a Carnot group; (x,y,z)↦(rx,ry,r²z) on the Heisenberg group)

### Divergence of a tensor

Also: Tensor divergence.  
The divergence of a covariant tensor with respect to a metric connection is the contraction of its covariant derivative against the inverse metric in the chosen tensor slot. For a symmetric covariant two-tensor k, (div k)_j=g^(iℓ)∇_ℓ k_ij, fixing the sign and slot convention.

Built on: Covariant derivative of a tensor field; Induced metric.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [EinsteinConstraintEquations §Initial data.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EinsteinConstraintEquations) (narrower); [DifferentialGeometry §12.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry) (narrower).  
Status of the work: defined in EinsteinConstraintEquations.  
Needed by 2 papers (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Tensor divergence (Riemannian second fundamental form in the vacuum momentum constraint)
- [Tobias Holck Colding, William P. Minicozzi II, *Singularities of Ricci flow and diffeomorphisms*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00157-1): as Divergence (vector fields and symmetric two-tensors, Levi-Civita connection)

### Domain of dependence

Also: Future domain of dependence.  
In a spacetime, D⁺(S) consists of points p such that every past-inextendible causal curve through p meets S. Define D⁻ by reversing time and D(S)=D⁺(S)∪D⁻(S), always relative to the chosen ambient solution region.

Built on: Causal curve; Spacetime.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [LorentzianGeometry §Domains of dependence.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same); [LorentzianGeometry §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same); [LorentzianGeometry §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (wider).  
Status of the work: defined in LorentzianGeometry.  
Needed by 2 papers (checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Domain of dependence (vacuum Cauchy development)
- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Domain of dependence (acoustic metric of a smooth Euler state)

### Earthquake

Also: Earthquake deformation; Earthquake flow; Earthquake map; Thurston earthquake flow; Right earthquake flow.  
For a measured lamination λ on a hyperbolic surface X, the earthquake E_λ(X) is defined for a weighted simple closed geodesic tα by cutting along α and regluing after a left twist by distance t, and extends uniquely and continuously to all measured laminations, shearing complementary pieces along the leaves by the transverse measure. The earthquake flow is s↦E_(sλ)(X), s∈R, with negative s giving right earthquakes.

Built on: Measured lamination; Teichmüller space; Hyperbolic length function.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [TeichmullerGeometry §8.1 Measured laminations and earthquakes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 2 papers (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Earthquake (signed time-s earthquakes E^s_λ on closed surfaces)
- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Earthquake flow (right earthquakes on P¹M_g)

### ECH contact invariant

Also: ECH contact class; [∅]; Contact class in embedded contact homology.  
For a closed contact three-manifold (M,ξ), the ECH contact invariant is the class in ECH(M,ξ) of the empty orbit set, a cycle because a holomorphic current with empty positive end is empty. It lies in the summand of the zero class of H₁(M) and is preserved by the invariance isomorphisms.

Built on: Embedded contact homology; Orbit set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap EmbeddedContactHomologyDictionary ([pull request #6433](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6433), open).  
Needed by 2 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Embedded contact homology contact invariant (F₂, zero orbit homology class)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Embedded contact homology contact invariant (ECH and hat ECH; the degree-2g mapping-torus model e^{2g})

### Elliptic surface E(n)

Also: E(n); Simply connected minimal elliptic surface of degree n.  
For n≥1, E(n) is the simply connected relatively minimal elliptic surface over CP¹ without multiple fibres and with holomorphic Euler characteristic χ(O_X)=n, so that its topological Euler characteristic is 12n; all such surfaces are deformation equivalent (Kodaira), so its oriented diffeomorphism type is well defined. E(1)≅CP²#9(−CP²), E(2) is the K3 surface, and E(n) is the fibre sum of n copies of E(1).

Built on: Elliptic surface; K3 surface; Euler characteristic.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [FourManifolds §7.2 Elliptic surfaces and the quartic comparison](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower); [TangentialBordism §2.7 Quartic and elliptic filling examples (B1.7)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TangentialBordism) (narrower).  
Status of the work: defined in FourManifolds §7.2.  
Needed by 2 papers (not checked):

- [David Baraglia, Hokuto Konno, *Irreducible 4-manifolds can admit exotic diffeomorphisms*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0040): as Elliptic surface of degree n (degree n (n=4m in the theorems), as an oriented diffeomorphism type)
- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Elliptic surface of degree n (n≥2)

### Embedded submanifold of class C^k

Also: Submanifold of class k; C^k submanifold; C^k embedded submanifold of R^n.  
A subset B⊂R^n (or of a C^k manifold) is an m-dimensional C^k submanifold if every b∈B has an open neighbourhood U and a C^k diffeomorphism φ of U onto an open subset of R^n with φ(B∩U)=φ(U)∩(R^m×{0}). Equivalently B is the image of a C^k embedding (an injective immersion that is a homeomorphism onto its image) of an m-dimensional C^k manifold; compactness or closedness are additional conditions.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ContactGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (narrower).  
Status of the work: planned for ManifoldOptimization, after §O0.1.  
Needed by 2 papers (not checked):

- [Ulrich Menne, Christian Scharrer, *A priori bounds for geodesic diameter. Part III. A Sobolev–Poincaré inequality and applications to a variety of geometric variational problems*, Duke Mathematical Journal 175 (2026), no. 9](https://doi.org/10.1215/00127094-2025-0051): as Submanifold of class k (k=2, compact nonempty (m−1)-dimensional submanifolds of R^n)
- [Michelle Daher, Mark Powell, *Smoothing 3-manifolds in 5-manifolds*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01413-9): as Smooth submanifold (k=∞: closed smooth surfaces in a smooth 4-manifold)

### Essential surface

Also: Incompressible surface; Essential disk; Essential annulus; Essential Möbius band; Properly embedded surface; Essential surface in a 3-manifold; Essential sphere; Inessential sphere.  
A compact surface F in a compact 3-manifold M is properly embedded if F∩∂M=∂F. A properly embedded surface other than a disk or sphere is incompressible if every disk D⊂M with D∩F=∂D has ∂D bounding a disk in F, and essential if it is incompressible, boundary-incompressible and not boundary-parallel (not isotopic rel ∂ into ∂M); a properly embedded disk is essential if its boundary is essential in ∂M.

Built on: Simple closed curve on a surface; Möbius band.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GeometricTopology §9.1.2 Meridian discs, disc systems and the fundamental group of a handlebody](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [GeometricTopology §8.2 Prime decomposition](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for GeometricTopology, after §8.3.  
Needed by 2 papers (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Essential properly embedded surface (essential disks, and incompressible non-boundary-parallel annuli and Möbius bands)
- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as Surface bounding an embedded ball (spheres bounding an embedded ball (inessential spheres))

### Euclidean building

Also: Affine building; Metric Euclidean building; Non-discrete Euclidean building.  
A Euclidean building modelled on a Euclidean Coxeter complex (E,W_aff) is a metric space X with an atlas of isometric embeddings E→X (charts), closed under precomposition with W_aff, such that: any two points lie in a common apartment (chart image); chart overlaps are convex and transition maps are restrictions of elements of W_aff; any two Weyl sectors contain subsectors lying in a common apartment; and for each apartment A and point p∈A there is a 1-Lipschitz retraction X→A fixing A pointwise with preimage of p equal to {p}. The translation part of W_aff need not be discrete.

Built on: Euclidean Coxeter complex.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ReductiveGroupsPartII §RG2.2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Status of the work: planned for ReductiveGroupsPartII, after §RG2.2.1.  
Needed by 2 papers (not checked):

- [Stephan Stadler, *CAT(0) spaces of higher rank II*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01230-4): as Euclidean building (metric, possibly non-discrete Euclidean buildings)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Affine building (only buildings of valued reductive groups are used)

### Euclidean cone over a metric space

Also: Metric cone; Flat metric cone.  
For a metric space (Z,d_Z), the Euclidean cone C(Z) is [0,∞)×Z with {0}×Z collapsed to the vertex and d((r,z),(s,w))²=r²+s²-2rs cos(min(π,d_Z(z,w))). It is called flat when it is locally isometric to Euclidean space away from its singular set, e.g. R^n/Γ for finite Γ⊂O(n), two-dimensional cones of angle 2πβ, or the half-line.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap LengthSpacesAndPointedLimitsDictionary ([pull request #6314](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6314), open).  
Needed by 2 papers (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Flat metric cone (flat cones: Euclidean finite quotients in dimensions 3 and 4, two-dimensional flat cones, and the half-line)
- [Elia Bruè, Alessandro Pigati, Daniele Semola, *Topological regularity and stability of noncollapsed spaces with Ricci curvature bounded below*, Duke Mathematical Journal 175 (2026), no. 15](https://doi.org/10.1215/00127094-2025-0078): as Metric cone (diam Z≤π, measure r^(n−1)dr⊗H^(n−1)); Cross-section of a cone (cross-section Z of a tangent cone C(Z), and iterated cross-section of R^k×C(Z))

### Exotic diffeomorphism

Also: Topologically trivial diffeomorphism; Exotic mapping class.  
A diffeomorphism f of a compact smooth manifold X equal to the identity on ∂X (or near ∂X) is exotic if it is topologically isotopic to the identity rel ∂X but not smoothly isotopic to the identity rel ∂X; equivalently its class is a nontrivial element of the kernel of π₀Diff(X,∂X)→π₀Homeo(X,∂X).

Built on: Diffeomorphism group; Homeomorphism group; Mapping class group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricTopology, after §3.4.  
Needed by 2 papers (not checked):

- [Sungkyung Kang, JungHwan Park, Masaki Taniguchi, *Exotic Dehn twists and homotopy coherent group actions*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01378-1): as Exotic diffeomorphism (orientation-preserving, rel boundary; the entry imposes only the topological isotopy, smooth nontriviality being shown separately)
- [David Baraglia, Hokuto Konno, *Irreducible 4-manifolds can admit exotic diffeomorphisms*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0040): as Exotic diffeomorphism (closed smooth simply connected four-manifolds (E(n)_{i,j}, complete-intersection surfaces))

### Exponentially weighted Sobolev space

Also: Exponentially weighted Sobolev space of sections.  
On a manifold with cylindrical ends and a vector bundle E, W^(k,p,δ)(E) consists of sections η such that e^(δ_j s)η belongs to W^(k,p) on the jth end and η is Sobolev on compact subsets. End coordinates, bundle trivializations and the weight vector δ are fixed; the resulting norm combines an interior Sobolev norm with these weighted end norms.

Built on: Sobolev space of sections.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SymplecticFieldTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory); [HeegaardFloer §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [HamiltonianFloerOperations §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HamiltonianFloerOperations).  
Status of the work: planned for HeegaardFloer, after §3.1.  
Needed by 2 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Exponentially weighted Sobolev space of sections (punctured Riemann surfaces, small negative weights, z=e^(-2π(s+it)))
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Sobolev space (W^{1,p} sections over punctured surfaces with Lagrangian boundary traces, weight e^{δ|s|} on ends)

### Fattening of a level set flow

Also: Fattening; Non-fattening; Instant fattening; Nonfattening level-set flow; Nonfattening.  
The level set flow F_t(Γ) of a closed set Γ fattens at time T if F_T(Γ) has nonempty interior, and is non-fattening if F_t(Γ) has empty interior for all t≥0. It fattens instantly if F_t(Γ) has nonempty interior for all small t>0; for a dilation-invariant cone this is equivalent, by parabolic scaling, to fattening at t=1.

Built on: Level set flow.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RiemannianGeometry §R4.9.6a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 2 papers (not checked):

- [Otis Chodosh, J. M. Daniels-Holgate, Felix Schulze, *Mean curvature flow from conical singularities*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01296-8): as Fattening of the level set flow (instant fattening for cones and hypersurfaces with conical singularities)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0034): as Nonfattening (hypersurface level-set flows)

### Fenchel–Nielsen coordinates

Also: Length–twist coordinates.  
For a pants decomposition of a finite-type hyperbolic surface by simple closed geodesics γ₁,…,γ_N, the Fenchel–Nielsen coordinates of a marked hyperbolic structure are the lengths ℓ_i>0 of the γ_i and twist parameters θ_i∈R measuring the relative rotation of the gluing along γ_i against fixed seams; they identify Teichmüller space with (R_{>0}×R)^N.

Built on: Pants decomposition; Closed geodesic; Teichmüller space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [TeichmullerGeometry §7.2 The twist coordinate](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower); [TeichmullerGeometry §7.3 The Fenchel–Nielsen homeomorphism](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Status of the work: planned for TeichmullerGeometry, after §7.3.  
Needed by 2 papers (not checked):

- [Alexander B. Goncharov, Zhe Sun, *Exponential volumes of moduli spaces of hyperbolic surfaces*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01434-4): as Fenchel–Nielsen coordinates (simple closed geodesics in decorated surfaces)
- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Fenchel–Nielsen coordinate (closed and bordered surfaces, twist measured in length units)

### Flat singular point

Also: Flat singular point of a current.  
A flat singular point of an area-minimizing current (integral or modulo p) is an interior singular point at which at least one tangent cone is flat, i.e. equal to Q[[π]] for an oriented k-plane π and integer Q (up to mod-p equivalence). Their set is denoted Sing_f(T); uniqueness of the tangent cone is not required.

Built on: Tangent cone of a current; Regular set of a current.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [Varifolds §9.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (same).  
Needed by 2 papers (not checked):

- [Camillo De Lellis, Jonas Hirsch, Andrea Marchese, Luca Spolaor, Salvatore Stuvard, *Fine structure of the singular set of area-minimizing hypersurfaces modulo $p$*, Acta Mathematica 237 (2026), no. 1](https://doi.org/10.4310/acta.2026.v237.n1.a1): as Flat singular point (mod-p area minimizers, even p=2Q)
- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Branch point (stationary integral varifolds: singular points with at least one tangent cone a hyperplane with multiplicity (branch set B_V))

### Flat torus

Also: Euclidean torus.  
A flat n-torus is R^n/Λ for a lattice Λ⊂R^n of full rank, with the flat metric descended from R^n; two are isometric exactly when their lattices are congruent under O(n). Flat 2-tori arise as cross-sections of rank-two cusps.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HardSphereDynamicsAndKineticLimits §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HardSphereDynamicsAndKineticLimits) (same); [GeometricTopology §7.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Needed by 2 papers (not checked):

- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Flat torus (flat 2-tori R²/Λ, horosphere quotients)
- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Flat torus (dimensions two and three, arbitrary lattices)

### Floer datum

Also: Perturbation datum; Floer data.  
For Lagrangian Floer theory on a disk with boundary punctures and strip-like ends, a Floer datum is a domain-dependent compatible almost complex structure J and a Hamiltonian-valued 1-form K, agreeing on the ends with prescribed data for each pair of boundary Lagrangians; its maps satisfy (du−X_K)^{0,1}=0 with Lagrangian boundary conditions and finite energy. Consistent (gluing-compatible) and regular choices over moduli of disks define the differential and A∞ operations.

Built on: Pseudoholomorphic polygon.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HamiltonianFloerOperations §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HamiltonianFloerOperations) (narrower); [FukayaTheory §2.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower).  
Status of the work: planned for FukayaTheory, after §2.1a.  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Floer datum (punctured strips and disks with exact conical Lagrangian boundary)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Floer datum (strip-like ends and domain-dependent cylindrical J over universal families of stable disks, with sectorial escape conditions (no Hamiltonian term))

### Free boundary harmonic map

Also: Free-boundary harmonic map into a ball; Harmonic map with free boundary.  
For a compact Riemannian manifold M with boundary and a submanifold Γ of a Riemannian target, a harmonic map u with u(∂M)⊂Γ has free boundary if ∂_νu is normal to Γ along ∂M (criticality of energy among maps sending ∂M into Γ). For the closed unit ball B^{k+1}⊂R^{k+1} with Γ=S^k: u is componentwise harmonic, u^{−1}(S^k)=∂M and ∂_νu=|∂_νu|u on ∂M.

Built on: Harmonic map; Normal derivative.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HarmonicMapsDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Free-boundary harmonic map (smooth maps into the closed unit ball with boundary on S^k, outward normal)
- [Mikhail Karpukhin, Daniel Stern, *From Steklov to Laplace: free boundary minimal surfaces with many boundary components*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0041): as Free boundary harmonic map (target the closed unit ball B^(n+1) with boundary S^n)
