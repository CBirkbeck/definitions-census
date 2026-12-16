# Geometry & topology: definitions 301 to 400 of 1633

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Fundamental class of a complex analytic subvariety

Also: Intersection pairing with a complex subvariety; Degree of a cohomology class on a subvariety.  
A compact irreducible complex analytic subvariety Z of complex dimension d in a complex manifold M has a fundamental class [Z]∈H_(2d)(M;Z), oriented by its complex structure on the regular part. For k∈H²(M;R) one has ⟨k^d,[Z]⟩=∫_(Z_reg)κ^d for any closed form κ representing k.

Built on: Complex analytic space; De Rham integration map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexKahlerGeometry §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower); [ComplexComparisonPartII §C5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (wider).  
Needed by 2 papers (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Intersection pairing with a complex subvariety (evaluation ⟨k^d,[Z]⟩ for subvarieties of an exceptional locus)
- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Homology class of a curve (homology classes of possibly singular or immersed curves in 4-manifolds via the normalisation, paired with [ω])

### Future null infinity

Also: Scri plus; ℐ⁺; Conformal boundary at null infinity.  
For an asymptotically flat spacetime (M,g) with a conformal compactification (M̃,Ω²g), where Ω>0 on M and Ω=0, dΩ≠0 on the boundary, future null infinity ℐ⁺ is the part of the boundary reached by future-directed outgoing null geodesics; in Bondi-type coordinates it is {r=∞}, parametrized by retarded time u and the sphere, and a curve tends to a point of ℐ⁺ when r→∞ while u and the angles converge. For asymptotically (anti-)de Sitter spacetimes the conformal boundary plays the analogous role.

Built on: Lorentzian metric; Null geodesic; Causal curve.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LorentzianGeometry §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry); [SemilinearWaveEquations §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemilinearWaveEquations).  
Status of the work: planned for the new roadmap EinsteinEvolutionAndBlackHolesDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Peter Hintz, *Horizons of some asymptotically stationary space-times*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0058): as Future null infinity (asymptotically flat (Kerr–Newman) spacetimes, future affine complete; (A)dS conformal boundaries)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Future null infinity (completion left open; J⁻(ℐ⁺) replaced operationally by J⁻(M_ext))

### Generalized cylinder

Also: Round shrinking cylinder; Cylindrical self-shrinker.  
The generalized cylinders in R^{n+1} are S^j(√(2j))×R^{n−j}, 1≤j≤n, and their images under orthogonal transformations; they are self-shrinkers with H⃗+x^⊥/2=0 (j=n gives the round sphere of radius √(2n)), and their shrinking flows √(−t)Σ, t<0, model neck and spherical singularities.

Built on: Self-shrinker for mean curvature flow; Shrinking sphere under mean curvature flow.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 2 papers (not checked):

- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0034): as Generalized cylinder (the family S^{gen}_n, 1≤j≤n)
- [Tang-Kai Lee, Jingze Zhu, *Arnold–Thom conjecture for the arrival time of surfaces*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0039): as Generalized shrinking cylinder (shrinking flows S^(n−k)(√(−2(n−k)t))×R^k, k the Euclidean-factor dimension, 0≤k<n (k=0 sphere))

### Generating family

Also: Generating function; Morse family; Nondegenerate phase function.  
A generating family over a manifold M is a smooth f:U→R on an open U⊂M×R^N such that the fibre derivative ∂_vf is transverse to zero. Its fibre-critical set Σ_f={∂_vf=0} is then a manifold and (x,v)↦(x,∂_xf,f) is a Legendrian immersion Σ_f→J¹M; f generates an immersion i:L→J¹M if a diffeomorphism L≅Σ_f identifies these maps. Conditions at infinity, e.g. quadratic outside a compact set, are often imposed but are extra.

Built on: Legendrian immersion.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [CotangentLagrangian §3.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/CotangentLagrangian) (narrower).  
Status of the work: planned for ContactGeometry, after §5.3.  
Needed by 2 papers (not checked):

- [Mohammed Abouzaid, Sylvain Courte, Stéphane Guillermou, Thomas Kragh, *Twisted generating functions and the nearby Lagrangian conjecture*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0052): as Generating family (open U⊂M×R^n, no condition at infinity)
- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Generating function (functions F:N×R^{2k}→R generating (exact) Lagrangian immersions into T*N, i.e. the T*N-projection of the generated Legendrian)

### Gibbons–Hawking ansatz

Also: Gibbons–Hawking construction; Multi-centre Taub–NUT construction.  
On an open subset B of flat R³ (or a flat three-manifold) with a positive harmonic function V whose class [*dV/2π] is integral, take a principal circle bundle P→B with connection θ of curvature dθ=*dV. Then g=Vg_B+V⁻¹θ² is hyperkähler, with Kähler forms dx_i∧θ+V dx_j∧dx_k for cyclic (i,j,k).

Built on: Principal circle bundle; Connection form on a principal circle bundle; Hyperkähler triple.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HyperkahlerAndQuaternionKahlerGeometryDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Gibbons–Hawking ansatz (flat three-dimensional bases, 2π-periodic circle fibres)
- [Gao Chen, Jeff Viaclovsky, Ruobing Zhang, *Torelli-type theorems for gravitational instantons with quadratic volume growth*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0020): as Gibbons-Hawking ansatz (general)

### Global hyperbolicity

A smooth spacetime is globally hyperbolic if it is strongly causal and every causal diamond J⁺(p)∩J⁻(q) is compact. Strong causality requires arbitrarily small neighborhoods that no causal curve can leave and subsequently reenter.

Built on: Causal curve; Causal future; Spacetime.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LorentzianGeometry §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same); [LorentzianGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same).  
Needed by 2 papers (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Global hyperbolicity (smooth vacuum interior)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Global hyperbolicity (smooth spacetime, standing assumption; Cauchy-hypersurface characterization)

### Gluing along a boundary

Also: Union along boundary; M₀∪_h M₁; Gluing of manifolds along boundary; Union along a common boundary; M∪_φW.  
For manifolds M₀,M₁ and a homeomorphism (diffeomorphism) h from a union of boundary components of M₁ to one of M₀, the glued manifold is M₀∪_h M₁=(M₀⊔M₁)/(x∼h(x)). It is a topological manifold; collars give a smooth structure unique up to diffeomorphism, and if h reverses the induced boundary orientations the result is oriented compatibly.

Built on: Collar of the boundary.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [GeometricTopology §1.3 Gluing along the boundary and handle attachment](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [GraphManifolds §1.3 Gluing along boundary tori](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphManifolds) (narrower).  
Status of the work: defined in GeometricTopology §1.3.  
Needed by 2 papers (not checked):

- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Gluing along a boundary (two 3-manifolds with torus boundary glued by an orientation-reversing h to a closed oriented 3-manifold)
- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Gluing along a boundary (compact oriented 4-manifolds with boundaries Y and −Y glued to a closed X, with compatible Spinᶜ structures)

### Gopakumar–Vafa invariant

Also: BPS invariant; BPS number; GV invariant.  
For a closed symplectic six-manifold (or Calabi–Yau threefold) X, the Gopakumar–Vafa invariants n_(A,g) are the rational numbers defined by Σ_(A,g)GW_(A,g)t^(2g-2)q^A=Σ_(A,g)n_(A,g)Σ_(k≥1)k⁻¹(2sin(kt/2))^(2g-2)q^(kA). Both sums run over nonzero Calabi–Yau classes A and genera g≥0, the sine powers are expanded as formal Laurent series in t, and integrality and finiteness are theorems, not part of the definition.

Built on: Gromov–Witten invariant; Calabi–Yau class.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GromovWittenTheory, after §7.1.  
Needed by 2 papers (not checked):

- [Aleksander Doan, Eleny--Nicoleta Ionel, Thomas Walpuski, *The Gopakumar–Vafa finiteness conjecture*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.1): as Gopakumar–Vafa invariant (closed symplectic six-manifolds, integral classes)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Gopakumar–Vafa invariant (genus zero for A and 2A with A primitive: GW_{2A,0}=n_{2A,0}+n_{A,0}/8)

### Gradient Ricci soliton

Also: Ricci soliton; Gradient shrinking Ricci soliton; Ricci shrinker; Gradient steady Ricci soliton; Gradient Kähler–Ricci soliton; Kähler–Ricci shrinker.  
A gradient Ricci soliton is a Riemannian manifold (M,g), usually connected and complete, with a smooth potential f such that Ric_g+Hess_g f=λg for a constant λ; it is shrinking, steady or expanding as λ>0, λ=0 or λ<0. Shrinkers are usually scaled to λ=1/2 and f normalized by adding a constant so that R+|∇f|²=f. A gradient Kähler–Ricci soliton is one whose metric is Kähler and whose gradient ∇f is real holomorphic; orbifold versions impose the equation on uniformizing charts.

Built on: Ricci tensor; Kähler manifold; Real holomorphic vector field; Riemannian orbifold.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [RicciFlow §1.4 Examples and solitons (R1.4)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (narrower).  
Status of the work: planned for RicciFlow, after §1.4.  
Needed by 2 papers (not checked):

- [Yu Li, Bing Wang, *On Kähler Ricci shrinker surfaces*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a1): as Gradient shrinking Ricci soliton (shrinking, λ=1/2, normalized R+|∇f|²=f); Kähler Ricci shrinker (Kähler shrinker on a complex surface with ∇f real holomorphic); Gradient steady Ricci soliton (steady, Ric+Hess h=0, on complete Kähler orbifolds with ∇h real holomorphic)
- [Tobias Holck Colding, William P. Minicozzi II, *Singularities of Ricci flow and diffeomorphisms*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00157-1): as Gradient shrinking Ricci soliton (complete shrinkers, λ=1/2, normalized S+|∇f|²=f)

### Gradient-like vector field

Also: Gradient-like vector field for a Morse function; Pseudo-gradient vector field; Weak pseudo-gradient.  
For a Morse function f, a vector field V is gradient-like if df(V)>0 away from the critical points and near each critical point p of index k there are Morse coordinates with f=f(p)−Σ_{i≤k}x_i²+Σ_{i>k}x_i² in which V=(−x_1,…,−x_k,x_{k+1},…,x_n) up to a positive factor. Weaker variants replace the local normal form by a quantitative condition such as df(V)≥c(|V|²+|df|²), as in Weinstein structures.

Built on: Morse–Smale pair.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [CerfTheory §Conventions (item 8, Gradient-like vector fields)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CerfTheory).  
Status of the work: planned for CerfTheory, after Conventions.  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Gradient-like vector field (Liouville vector field gradient-like for a Morse exhaustion (Weinstein convention))
- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Pseudo-gradient vector field (ascending sign; additionally ‖X−∇Q_k^l‖_{L∞}<∞ and X=∇f near critical points)

### Grading of a Lagrangian submanifold

Also: Maslov grading; Graded Lagrangian.  
Given a symplectic manifold with a chosen quadratic phase map on Lagrangian planes (from a trivialization of (Λ^top_C TX)^{⊗2} or a stable polarization), a grading of a Lagrangian L is a continuous real lift θ:L→R of the squared phase of its tangent planes. It exists iff the Maslov class of L vanishes, and gradings form a torsor over the locally constant integer shifts.

Built on: Lagrangian Grassmannian; Stable polarization.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FukayaTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory); [FukayaTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory); [GaugeQuiltFieldTheory §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaugeQuiltFieldTheory).  
Status of the work: planned for CotangentLagrangian, after §2.3.  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Maslov grading (relative to the ambient Maslov map from a stable polarization)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Lagrangian grading (lift to a Maslov covering of the Lagrangian Grassmannian bundle; general grading group G with Z→G→Z/2)

### Gravitational instanton

Also: Hyperkähler gravitational instanton.  
A gravitational instanton is a connected complete noncompact hyperkähler four-manifold with finite curvature energy ∫|Rm|²dvol<∞. Flat examples are allowed by the definition.

Built on: Hyperkähler manifold; Curvature energy.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HyperkahlerAndQuaternionKahlerGeometryDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Gravitational instanton (general; flat examples excluded only in specific theorems)
- [Gao Chen, Jeff Viaclovsky, Ruobing Zhang, *Torelli-type theorems for gravitational instantons with quadratic volume growth*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0020): as Gravitational instanton (general)

### Group von Neumann algebra

Also: N(G).  
For a discrete group G, its group von Neumann algebra N(G) is the algebra of bounded operators on ℓ²(G) commuting with the left regular representation, that is, the G-equivariant bounded operators. Equivalently it is the weak closure of CG acting on ℓ²(G) by right multiplication.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §Layer 8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower); [VonNeumannAlgebras §V8.RegularL2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same).  
Needed by 2 papers (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Group von Neumann algebra (general discrete groups)
- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Group von Neumann algebra (left regular representation of a countable group)

### Harmonic differential form

Also: Harmonic form; Harmonic 1-form; Closed and co-closed form.  
On a Riemannian manifold a smooth k-form ω is harmonic if Δω=(dd^*+d^*d)ω=0, d^* the codifferential. On a closed manifold this is equivalent to dω=0 and d^*ω=0, and each de Rham class has a unique harmonic representative (Hodge); on open manifolds 'harmonic' often means closed and co-closed.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [ComplexKahlerGeometry §5.7 Laplace-type estimates, spectral theory and the real Hodge theorem (K5a)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Status of the work: defined in ComplexKahlerGeometry §5.7.  
Needed by 2 papers (not checked):

- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as Harmonic 1-form (1-forms on a closed 3-manifold, harmonic representatives of H¹(M;R))
- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Harmonic differential form (closed boundary manifolds of a split G₂-manifold)

### Heegaard Floer contact invariant

Also: Ozsváth–Szabó contact class; Contact class c(ξ); c⁺(ξ).  
For a cooriented contact structure ξ on a closed oriented three-manifold M supported by an open book (S,h), c(ξ)∈ĤF(−M), and its image c⁺(ξ)∈HF⁺(−M), is the class of the distinguished intersection generator determined by an arc basis of S and its push-off in the Heegaard diagram of the open book (Honda–Kazez–Matić description). It is a cycle and independent of the open book and arc basis.

Built on: Heegaard Floer homology; Heegaard Floer chain complex; Open book decomposition; Arc basis; Contact structure supported by an open book.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HeegaardFloer, after §6.9.  
Needed by 2 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Heegaard Floer contact invariant (plus version c⁺(ξ)=[x,0] in CF⁺(−M), F₂)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Heegaard Floer contact invariant (arc-basis description in an adapted open-book diagram, F₂ coefficients)

### Height excess

Also: L² height excess.  
For a k-varifold V and a comparison set S in a metric ambient space, the squared height excess in B_r(a) is r^(-k-2)∫_{B_r(a)}dist(x,S)²d||V||(x). The unnormalized integral is also used, so the scale and normalization must be stated.

Built on: Weight measure of a varifold.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [Varifolds §9.1b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (same).  
Needed by 2 papers (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Height excess (unit-ball excess relative to a Hardt–Simon leaf)
- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Height excess (squared one-sided L² excess relative to a plane or to the support of a cone, unnormalized on unit balls/cylinders and ρ^{−n−2}-normalized at scale ρ)

### Hofer energy

Also: Energy of a punctured pseudoholomorphic curve; Finite-energy condition; E(u).  
For a J-holomorphic map u into the symplectization R×Y of a contact form λ, E(u)=sup_φ∫u*d(φ(s)λ) over smooth nondecreasing φ:R→[0,1]; for a stable Hamiltonian structure (λ,ω) one uses E(u)=∫u*ω+sup_φ∫u*(φ′(s)ds∧λ). Finite-energy curves (E(u)<∞) are those with Reeb-orbit asymptotics at their punctures; in cobordisms the supremum terms are taken on the ends.

Built on: Stable Hamiltonian structure; Admissible almost complex structure on a symplectization.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeegaardFloer §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (same); [SymplecticFieldTheory §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory) (narrower).  
Needed by 2 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Hofer energy (contact symplectizations and the HF product ℝ×[0,1]×Σ with finite vertical area)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Hofer energy (strip and cobordism maps for (dt,ω), and contact symplectizations)

### Holomorphic cascade

Also: Morse–Bott holomorphic building; Morse–Bott building; Cascade.  
When closed orbits come in Morse–Bott families and a Morse function is chosen on each family's orbit space, a holomorphic cascade is a finite sequence of punctured pseudoholomorphic curves whose successive ends on orbit families are joined by gradient trajectories of that Morse function (of finite, possibly zero, length) with matching multiplicities, its outermost ends lying at critical points. Counts of rigid cascades replace counts for a small nondegenerate perturbation.

Built on: Morse–Bott torus; Moduli space of pseudoholomorphic curves; Asymptotic end of a punctured pseudoholomorphic curve.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SymplecticFieldTheory, after §1.4.  
Needed by 2 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Morse–Bott holomorphic building (Morse–Bott boundary torus, outer ends at e or h_b)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Morse–Bott holomorphic building (boundary Morse–Bott torus in the page mapping torus and cobordism W+, extra negative levels flowing to e)

### Holomorphic multisection

Also: Pseudoholomorphic multisection; Lipshitz curve.  
For a symplectic fibration X→B over a Riemann surface (e.g. ℝ×[0,1]×Σ→ℝ×[0,1], or a cobordism fibred over a punctured surface) with Lagrangian boundary conditions over ∂B, a holomorphic multisection of degree k is a proper finite-energy pseudoholomorphic map u from a punctured Riemann surface with boundary such that the projection of u to B is a degree-k branched covering, with boundary on the Lagrangians and prescribed asymptotics. In Lipshitz's cylindrical reformulation, degree-g multisections of ℝ×[0,1]×Σ with boundary on ℝ×{1}×α and ℝ×{0}×β, each circle used once, correspond to Whitney disks in Sym^g(Σ).

Built on: Branched covering of surfaces; Hofer energy; Asymptotic end of a punctured pseudoholomorphic curve; Admissible almost complex structure on a symplectization.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [HeegaardFloer §7.1 Cylindrical curves and corrected indices (F5.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower).  
Status of the work: planned for HeegaardFloer, after §7.1.  
Needed by 2 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Holomorphic multisection (ℝ×[0,1]×Σ, degree h=2g, ends at Heegaard Floer generators)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Holomorphic multisection (cobordisms W_± between the HF strip end and the PFH mapping-torus end, transported arc boundary conditions)

### Holomorphic section

Also: Global holomorphic section; H^0(X,L).  
A holomorphic section of a holomorphic vector bundle E→X is a holomorphic map s:X→E with s(x)∈E_x for every x. The holomorphic sections over X form a complex vector space H^0(X,E), finite-dimensional when X is compact.

Built on: Holomorphic line bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexKahlerGeometry §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (same).  
Needed by 2 papers (not checked):

- [Tristan C. Collins, Yang Li, *Complete Calabi–Yau metrics in the complement of two divisors*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0020): as Holomorphic section (line bundles on compact complex manifolds)
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Holomorphic section (H⁰(X,L^k))

### Homotopy colimit

Also: hocolim.  
The homotopy colimit of a diagram of spaces (or in a model category or ∞-category) is its colimit in the ∞-category obtained by inverting weak equivalences; it is invariant under objectwise weak equivalences of diagrams. For a diagram X:I→Top on an ordinary small category, a model is the Bousfield–Kan construction: the geometric realization of the simplicial space with n-simplices ⊔_{i₀→⋯→i_n}X(i₀).

Built on: ∞-category of spaces.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ModelCategories §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModelCategoryTheory/ModelCategories) (same); [StableHomotopyKTheory §2.26](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (narrower).  
Status of the work: defined in ModelCategories §3.1.  
Needed by 2 papers (checked):

- [Manuel Krannich, Alexander Kupers, *The Disc-structure space*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.25): as Homotopy colimit (colimits in the ∞-category of spaces; ordinary and enriched bar-construction models)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Homotopy colimit of A∞ categories (strict poset-indexed diagrams of A∞ categories, modelled by the Grothendieck construction localized at the transition morphisms)

### Homotopy sphere

Also: Exotic sphere; Group of homotopy spheres Θ_n.  
A homotopy n-sphere is a closed oriented smooth n-manifold homotopy equivalent to S^n. Oriented homotopy n-spheres up to orientation-preserving diffeomorphism (equivalently h-cobordism for n≥5) form an abelian group Θ_n under connected sum.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HomotopySpheres §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres) (same); [HomotopySpheres §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres) (same).  
Needed by 2 papers (not checked):

- [Matthias Kreck, Yang Su, *Mapping class group of manifolds which look like 3-dimensional complete intersections*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0036): as Homotopy sphere (Θ₇, identified with MCG(D⁶,∂) by gluing two 7-disks)
- [Mohammed Abouzaid, Sylvain Courte, Stéphane Guillermou, Thomas Kragh, *Twisted generating functions and the nearby Lagrangian conjecture*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0052): as Homotopy sphere (closed smooth manifolds)

### Hopf differential

For a C² map f from a Riemann surface X to a Riemannian manifold (N,h), the Hopf differential is the (2,0)-part of f*h, i.e. h(f_z,f_z)dz², which for a conformal target metric ρ|dw|² is ρ(f(z))f_z·conj(f_z̄)dz². It is a holomorphic quadratic differential when f is harmonic. For marked hyperbolic surfaces, Hopf(X,Y) denotes the Hopf differential of the unique harmonic diffeomorphism X→Y in the marking class.

Built on: Harmonic map; Holomorphic quadratic differential; Teichmüller space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HarmonicMapsDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Hopf differential (harmonic maps between closed hyperbolic surfaces, Hopf(X,Y))
- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Hopf differential (maps from a Riemann surface to a Riemannian manifold (symmetric space), equivariant)

### Horizontal curve

Also: Admissible curve; Admissible path; Controlled path.  
For a sub-Riemannian structure F on M, a horizontal curve is an absolutely continuous curve c with c′(t)∈ev_(c(t))(F) for almost every t, equivalently driven by an integrable control. Its length is ∫‖c′(t)‖_(c(t))dt for the sub-Riemannian (quotient) norm.

Built on: Sub-Riemannian structure; Absolutely continuous curve in a manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DifferentialGeometry, after Layer 4.  
Needed by 2 papers (not checked):

- [Omar Mohsen, *Tangent groupoid and tangent cones in sub-Riemannian geometry*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0013): as Horizontal curve (rank-varying structure with quotient norm)
- [Stefan Wenger, Robert Young, *Constructing Hölder maps to Carnot groups*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1007): as Horizontal curve (Carnot groups (Heisenberg group), horizontal distribution from the first stratum)

### Hurwitz space

Also: Hurwitz stratum; Fixed-branching moduli space; Hurwitz stack.  
A Hurwitz space parametrizes isomorphism classes of finite branched holomorphic coverings of Riemann surfaces with fixed degree and specified ramification data. The target, branch values and markings may be fixed or allowed to vary, and the convention about labeling branch values and their preimages is part of the moduli problem.

Built on: Branched covering of surfaces; Ramification profile.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [InverseGaloisAndArithmeticFundamentalGroups §IG.5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (narrower); [InverseGaloisAndArithmeticFundamentalGroups §IG.5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (narrower); [MotivicStructuresInModuliOfCurves §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves) (narrower).  
Status of the work: planned for InverseGaloisAndArithmeticFundamentalGroups, after §IG.5.4.  
Needed by 2 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Hurwitz space (fixed closed target, varying distinct critical values, prescribed local multiplicities)
- [William Y. Chen, *Nonabelian level structures, Nielsen equivalence, and Markoff triples*, Annals of Mathematics 199 (2024), no. 1](https://annals.math.princeton.edu/2024/199-1/p05): as Hurwitz stack (connected admissible G-covers of stable one-pointed genus-one curves, including fixed Higman type)

### Hyperbolic crown

Also: Crown end; Crown; Crown with cusps.  
A hyperbolic crown with n≥1 cusps is a complete hyperbolic surface with boundary, homeomorphic to an annulus with n points removed from one boundary circle, whose boundary is one closed geodesic (the neck) and n bi-infinite geodesics, consecutive ones asymptotic and bounding a cusp (spike) between them. A crown end of a hyperbolic surface is an end isometric to the spiky side of a crown.

Built on: Closed geodesic; Hyperbolic Riemann surface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FuchsianOrbifoldsPartII, after §0.4.  
Needed by 2 papers (not checked):

- [Alexander B. Goncharov, Zhe Sun, *Exponential volumes of moduli spaces of hyperbolic surfaces*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01434-4): as Crown end (crown ends of decorated hyperbolic surfaces)
- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Crown end (m≥1 sides, attached along the inner closed geodesic)

### Hyperbolic metric

Also: Hyperbolic structure; Metric of constant curvature −1.  
A hyperbolic metric on a smooth n-manifold is a complete Riemannian metric of constant sectional curvature −1; equivalently the manifold is isometric to ℍⁿ/Γ for a torsion-free discrete group Γ of isometries of hyperbolic space. A closed orientable surface admits one iff its genus is at least two, and then each conformal class contains exactly one.

Built on: Genus of a compact surface.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [GeometricTopology §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology); [TeichmullerGeometry §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 2 papers (not checked):

- [Olivier Guichard, François Labourie, Anna Wienhard, *Positivity and representations of surface groups*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10022): as Hyperbolic metric (closed surfaces of genus ≥2, an auxiliary choice)
- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Hyperbolic manifold (closed hyperbolic n-manifolds H^n/Γ, Γ a torsion-free cocompact lattice; also hyperbolic manifolds with right-angled corners)

### Hyperplane of a cube complex

Also: Cubical hyperplane; Immersed hyperplane.  
In a cube complex, midcubes (subsets of cubes with one coordinate equal to 1/2) are glued along their faces; a hyperplane is a connected component of the resulting complex, which maps to the cube complex, together with the parallelism class of edges dual to it. It is two-sided if its carrier is a product with an interval; it self-crosses if two of its midcubes cross in one cube, self-osculates if two dual edges share a vertex without spanning a square, and two hyperplanes inter-osculate if they both cross and osculate.

Built on: Cubical complex; Nonpositively curved cube complex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap PolyhedralAndCubicalComplexesDictionary ([pull request #6414](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6414), open).  
Needed by 2 papers (not checked):

- [Marco Linton, *One-relator hierarchies*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0040): as Cubical hyperplane (immersed hyperplanes with crossing and osculation pathologies)
- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Hyperplane of a cube complex (used for the Haglund–Wise hyperplane pathologies)

### Hölder submanifold

Also: C^(k,α) submanifold; C^(k,α) embedded submanifold.  
For k≥1 and 0<α≤1, a d-dimensional embedded C^(k,α) submanifold of R^N (or of a smooth manifold) is a subset that near each of its points is, after a rigid motion or in a chart, the graph of a C^(k,α) function over an open subset of R^d. With boundary, the graphs are over relatively open subsets of a half-space, with C^(k,α) regularity up to the boundary.

Built on: Hölder space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HolderMapsBetweenManifolds, after §2.1.  
Needed by 2 papers (not checked):

- [Camillo De Lellis, Jonas Hirsch, Andrea Marchese, Luca Spolaor, Salvatore Stuvard, *Fine structure of the singular set of area-minimizing hypersurfaces modulo $p$*, Acta Mathematica 237 (2026), no. 1](https://doi.org/10.4310/acta.2026.v237.n1.a1): as Hölder submanifold (k=1 for sheets and free boundaries, k=3 for the ambient Σ, possibly with boundary)
- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Embedded hypersurface (embedded hypersurfaces of R^{n+1}, smooth or C^{1,α}, possibly with boundary via half-space charts)

### Hörmander condition

Also: Bracket-generating condition; Chow condition; Lie bracket generating family; Bracket-generating distribution; Completely nonholonomic distribution.  
Smooth vector fields X₁,…,X_d on a manifold M satisfy Hörmander’s condition of step N if at every x∈M the values at x of the X_i and of their iterated brackets of length at most N span T_xM. For a distribution or a module of vector fields one asks this of a generating family.

Built on: Lie algebra of vector fields.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DifferentialGeometry, after Layer 4.  
Needed by 2 papers (not checked):

- [Omar Mohsen, *Tangent groupoid and tangent cones in sub-Riemannian geometry*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0013): as Hormander condition (finite family, step N)
- [Nikhil Savale, Ming Xiao, *Kähler–Einstein Bergman metrics on pseudoconvex domains of dimension two*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0071): as Bracket-generating distribution (Levi distribution of a three-dimensional boundary)

### Ideal triangulation

Also: Ideal tetrahedral decomposition.  
An ideal triangulation of a 3-manifold M is a finite collection of tetrahedra with faces glued in pairs by affine homeomorphisms such that the quotient with the vertices removed is homeomorphic to M; the vertex links are the boundary surfaces of a compact core. Self-gluings and multiple identifications are allowed, so it is not a simplicial complex.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricTopology, after §11.2.  
Needed by 2 papers (not checked):

- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Ideal triangulation (finite face-pairings for cusped census manifolds)
- [Alexander B. Goncharov, Zhe Sun, *Exponential volumes of moduli spaces of hyperbolic surfaces*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01434-4): as Ideal triangulation (ideal triangulations of decorated surfaces by arcs between marked points and punctures, related by flips)

### Incomplete future null infinity

Also: Failure of completeness of future null infinity.  
In an affine null-geodesic formulation, future null infinity is incomplete if along an asymptotically round outgoing null end with affine cuts S_v, there are v_j→∞ and p_j∈S_(v_j) whose future ingoing null geodesics have uniformly bounded maximal affine length. Their initial tangents are the future ingoing normals orthogonal to the cuts, normalized by g(L,L̄)=-2 against the fixed outgoing affine generator L.

Built on: Asymptotically round null end; Maximal geodesic; Null frame; Null geodesic.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap EinsteinEvolutionAndBlackHolesDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Incomplete future null infinity (operational criterion in a vacuum exterior without conformal compactification)
- [Yannis Angelopoulos, Christoph Kehle, Ryan Unger, *Nonlinear stability of extremal Reissner–Nordström black holes in spherical symmetry*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10017): as Completeness of future null infinity (the complementary property: Christodoulou completeness of I⁺, in spherical symmetry with a double null gauge)

### Induced metric

Also: First fundamental form.  
For an immersion i:S→M into a pseudo-Riemannian manifold, the induced metric tensor is i*g(X,Y)=g(diX,diY). It is positive definite on spacelike submanifolds and may be degenerate on null submanifolds, so in the latter case the word metric denotes the pullback tensor rather than a nondegenerate metric.

Built on: Lorentzian metric.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [DifferentialGeometry §12.1 Metrics.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry) (narrower); [LorentzianGeometry §4.1 Spacelike hypersurfaces and constraint equations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 2 papers (checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Induced metric (spacelike two-sphere cuts and null hypersurfaces)
- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Induced metric (spacelike two-sphere cuts and null hypersurfaces)

### Infinitesimal Hilbertianity

Also: Infinitesimally Hilbertian metric measure space.  
A metric measure space (X,d,m) is infinitesimally Hilbertian if its Cheeger energy Ch(f)=½∫|∇f|_w²dm (|∇f|_w the minimal weak upper gradient, equivalently the L²-relaxation of ½∫lip(f)²dm) is a quadratic form, Ch(f+g)+Ch(f−g)=2Ch(f)+2Ch(g); equivalently the Sobolev space W^{1,2}(X,d,m) is a Hilbert space.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OptimalTransport §14.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport) (same); [OptimalTransport §14.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport) (same).  
Needed by 2 papers (not checked):

- [Elia Bruè, Alessandro Pigati, Daniele Semola, *Topological regularity and stability of noncollapsed spaces with Ricci curvature bounded below*, Duke Mathematical Journal 175 (2026), no. 15](https://doi.org/10.1215/00127094-2025-0078): as Infinitesimal Hilbertianity (W^(1,2) Hilbert form)
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Infinitesimal Hilbertianity (parallelogram identity on the finite-energy domain)

### Integral current modulo two

An integral current modulo two is a flat chain with Z₂ coefficients that is rectifiable and whose boundary is rectifiable, with the required local or global finiteness of mass and boundary mass. Its reduced multiplicity is zero or one and orientation signs disappear; mass and its associated varifold use this reduced representative.

Built on: Approximate tangent plane; Flat chain; Mass of a current.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [GeometricCurrents §G4f](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (same).  
Needed by 2 papers (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Integral current modulo two (finite mass and boundary mass in a compact manifold)
- [Yangyang Li, Zhihan Wang, *Minimal hypersurfaces for generic metrics in dimension 8*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01333-0): as Integral flat chain modulo two (integral flat chains mod 2 obtained from integer flat chains modulo even chains)

### Integral cycle space

Also: Cycle space.  
For a manifold M and specified coefficients G, the integral cycle space consists of integral flat chains T with ∂T=0, equipped with the flat topology or an explicitly stronger topology. Its null-homologous subspace consists of those T that bound an integral flat chain in M; this component must be specified in cohomological min-max constructions.

Built on: Flat norm; Integral current; Integral current modulo two.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [GeometricCurrents §G4h](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (same).  
Needed by 2 papers (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Cycle space (null-homologous Z₂ hypersurface cycles in a closed connected manifold)
- [Yangyang Li, Zhihan Wang, *Minimal hypersurfaces for generic metrics in dimension 8*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01333-0): as Cycle space (Z₇(M;Z₂) with flat topology, zero component)

### Inverse foliation density

Also: Inverse density function.  
For an optical function u and time function t with −g⁻¹(dt,du)>0, set μ=(−g⁻¹(dt,du))⁻¹, and on a spacelike slice with induced metric h set κ=|grad_h(u|Σ)|⁻¹ where that gradient is nonzero. For the acoustic normalization g=−c²dt²+|dx−v dt|², c>0, and the branch (∂t+v·∇)u=c|∇u|, the slices have Euclidean metric and μ=cκ.

Built on: Acoustic metric; Optical function; Sound speed.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [CompressibleEulerEquationsPartII §Conventions (Acoustical functions)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquationsPartII).  
Status of the work: defined in CompressibleEulerEquationsPartII (Conventions).  
Needed by 2 papers (checked and corrected):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves I: the energy estimates*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.2): as Inverse foliation density (μ and κ in two-dimensional smooth rarefaction estimates)
- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Inverse foliation density (κ normalized by κ/t→1 in a centered family)

### Irrotational vector field

Also: Irrotational flow; Curl-free vector field.  
A vector field v on a Riemannian manifold is irrotational when its metric-dual one-form v♭ is closed, either classically or distributionally at the stated regularity. In the Euclidean plane this means ∂₁v²-∂₂v¹=0; global existence of a single-valued potential additionally requires exactness.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RealVariableHarmonicAnalysis §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealVariableHarmonicAnalysis) (narrower).  
Status of the work: planned for DifferentialGeometry, after Layer 12.  
Needed by 2 papers (checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves I: the energy estimates*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.2): as Irrotational flow (smooth spatial Euler velocity on a cylinder)
- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Irrotational vector field (distributional initial velocity including tangential matching across a jump)

### Isoperimetric cluster

Also: Perimeter-minimizing cluster.  
An isoperimetric cluster minimizes total perimeter among all labelled clusters with the same prescribed cell-volume vector in the same weighted ambient manifold. Equality of cells and volumes is understood modulo the ambient measure’s null sets.

Built on: Cluster; Perimeter in a weighted Riemannian manifold.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [GaussianIsoperimetryAndClusters §3.4 Isoperimetric profiles and minimizing clusters](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaussianIsoperimetryAndClusters) (narrower).  
Status of the work: planned for GaussianIsoperimetryAndClusters, after §3.4.  
Needed by 2 papers (not checked):

- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Isoperimetric cluster (Gaussian q-clusters)
- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Isoperimetric cluster (unweighted R^n and S^n; uniqueness up to null sets and ambient isometries)

### Jordan domain

Also: Jordan region; Complementary component of a Jordan curve.  
A Jordan domain is a domain in the plane, sphere or a surface bounded by a Jordan curve. Its closure is then a closed topological disk (Schoenflies), and closed or open conventions must be specified.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConformalMapping §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/ConformalMapping); [ConformalMapping §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/ConformalMapping).  
Status of the work: planned for ConformalMapping, after §5.1.  
Needed by 2 papers (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Jordan domain (closed disks in a surface with piecewise smooth boundary split into four arcs)
- [Dimitrios Ntalampekos, *Quasiconformal characterization of Schottky sets*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01447-z): as Jordan region in the Riemann sphere (regions in the Riemann sphere, possibly containing ∞)

### Junction cone

Also: Cluster junction cone.  
A junction cone is a dilation-invariant union of interfaces modeling a singular meeting of cells in a perimeter cluster. The standard Y cone consists of three rays at 120 degrees in R², and the T cone consists of the six sectors over the edges of a regular tetrahedron in S²; Euclidean products give higher-dimensional models.

Built on: Cluster; Geometric cone.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [GaussianIsoperimetryAndClusters §4.1 The canonical model cluster](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaussianIsoperimetryAndClusters) (narrower); [GaussianIsoperimetryAndClusters §4.2 Simplicial clusters in a Euclidean space](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaussianIsoperimetryAndClusters) (narrower).  
Status of the work: defined in GaussianIsoperimetryAndClusters §4.1.  
Needed by 2 papers (not checked):

- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Junction cone (Y and T models and their Euclidean products)
- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Y-cone (the Y cone (three half-lines at 120° in a plane) and its products Y×R^(n-2)); T-cone (the tetrahedral T cone in R^3 and its products T×R^(n-3))

### Kashiwara–Schapira stack

Also: Microlocal sheaf category; μsh; Sheaf of microlocal sheaves; Microsheaf; Microlocal sheaf; Sheaf of microsheaves.  
The Kashiwara–Schapira stack μsh on T*M is the sheafification of the presheaf of categories Ω↦Sh(M)/Sh_{T*M∖Ω}(M); μsh_Λ is its subsheaf of objects microsupported in Λ, descended to S*M for conic Λ. For a polarized isotropic subset of a contact manifold one embeds it in a cosphere bundle and thickens along the polarization; μsh_Λ(Λ) denotes global sections.

Built on: Sheaf of categories; Microsupport; Localization of an A-infinity category; Derived category of sheaves; Stable polarization.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Microlocal sheaf category (conic Λ in T*M/S*M and polarized isotropic subsets of contact manifolds)
- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Microsheaf (C-coefficients on the symplectization of a complex contact manifold, glued via quantized contact transformations, conventions of Côté et al.)

### Kazhdan's property (T)

Also: Property (T); Kazhdan property (T).  
A locally compact group G has property (T) if every continuous unitary representation with almost invariant vectors (for each compact Q⊂G and ε>0 a unit vector moved by less than ε by all of Q) has a nonzero invariant vector. For σ-compact G this is equivalent (Delorme–Guichardet) to every continuous affine isometric action on a real Hilbert space having a fixed point.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [FactorRigidity §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FactorRigidity) (narrower).  
Status of the work: planned for SmoothRepresentationsOfLocalGroupsPartII, after §1.7.  
Needed by 2 papers (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Kazhdan's property (T) (discrete groups)
- [Mikolaj Fraczyk, Tsachik Gelander, *Infinite volume and infinite injectivity radius*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.6): as Kazhdan property (T) (general)

### Kerr-star coordinates

Also: Ingoing Kerr coordinates; (t_*,r,θ,φ_*); Ingoing Eddington–Finkelstein coordinate system; Advanced Kerr coordinates; Ingoing Eddington–Finkelstein coordinates.  
For the Kerr, or Kerr–Newman–de Sitter, metric in Boyer–Lindquist coordinates (t,r,θ,φ), Kerr-star coordinates (t_*,r,θ,φ_*) are given by t_*=t+T(r), φ_*=φ+Φ(r) with T′(r)=b(r²+a²)/μ(r) and Φ′(r)=ba/μ(r) (b=1 and μ=Δ for Kerr), possibly modified by smooth functions of r so that level sets of t_* are spacelike. In them the metric extends smoothly and stationarily across the horizon r=r₊.

Built on: Kerr metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap EinsteinEvolutionAndBlackHolesDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Peter Hintz, *Horizons of some asymptotically stationary space-times*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0058): as Kerr-star coordinates (Kerr–Newman–de Sitter near the event horizon)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Ingoing Eddington–Finkelstein coordinate (subextremal Kerr, regular polar charts x¹=sinθcosφ, x²=sinθsinφ, ingoing principal field e₃=−∂_r)

### Khovanov homology

Also: Kh; Unreduced Khovanov homology; Khovanov cohomology.  
For an oriented link diagram D with n₊ positive and n₋ negative crossings and a commutative ring R, Kh^{h,q}(D;R) is the cohomology of the cube-of-resolutions complex: a complete resolution with k circles contributes A^{⊗k}, A=R[x]/(x²) with q-degrees deg 1=1, deg x=−1, the edge maps are the multiplication and comultiplication of the Frobenius algebra A, and the gradings are shifted by −n₋ (homological) and n₊−2n₋ (quantum). Its bigraded isomorphism type is a link invariant whose graded Euler characteristic is the unnormalized Jones polynomial.

Built on: Link diagram.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [KhovanovHomology §3.3 The total complex and the enhanced-state model](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KhovanovHomology) (same); [KhovanovHomology §5.8 The reduced complex](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KhovanovHomology).  
Status of the work: planned for KhovanovHomology, after §5.8.  
Needed by 2 papers (not checked):

- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Khovanov homology (knots, rational coefficients)
- [Nathan Dowlin, *A Spectral Sequence from Khovanov Homology to Knot Floer Homology*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1039): as Khovanov homology (unreduced, X_e²=0, rational coefficients); Reduced Khovanov homology (reduced at one marked edge, over Q); Pointed Khovanov homology (pointed/multipointed reduction with Koszul factors, Dowlin's degree convention)

### Khovanov–Rozansky homology

Also: Triply graded link homology; HOMFLY-PT homology; HHH.  
For an oriented link L presented as the closure of a braid β, the unreduced triply graded Khovanov–Rozansky homology is the homology of the complex obtained by applying Hochschild cohomology termwise to the Rouquier complex of β. Its Hochschild, quantum and homological gradings are shifted by amounts depending on the writhe, the number of strands and the number of components, making it a link invariant whose graded Euler characteristic is the HOMFLY-PT polynomial.

Built on: Rouquier complex; Hochschild cohomology; Closed braid.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Artin groups and Hecke categories: parabolic subgroups, Garside structures and the K(π,1) property, Soergel bimodules, Rouquier complexes and triply graded link homology.  
Needed by 2 papers (not checked):

- [Eugene Gorsky, Matthew Hogancamp, Anton Mellit, *Tautological classes and symmetry in Khovanov–Rozansky homology*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0063): as Khovanov–Rozansky homology (unreduced, over C, with the paper's grading normalization)
- [Nathan Dowlin, *A Spectral Sequence from Khovanov Homology to Knot Floer Homology*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1039): as Khovanov–Rozansky homology (unreduced, over C); Reduced HOMFLY-PT homology (reduced version over Q, marked component or Koszul-reduced pointed variant)

### Korevaar–Schoen energy

Also: Energy of a map into a metric space; Energy density |∇u|²; W^{1,2}(Ω,X); Directional energy.  
For a locally L² map u from a Riemannian n-manifold Ω to a complete metric space X, set e_ε(x)=∫_{∂B_ε(x)}d(u(x),u(y))²/ε² dσ(y)/(ω_{n−1}ε^{n−1}). If sup_f limsup_{ε→0}∫fe_ε<∞ over 0≤f≤1 in C_c(Ω), u has finite energy and e_ε dμ converges weakly to an absolutely continuous measure |∇u|²dμ; the energy is ∫|∇u|², and directional energies |u_*(Z)|² along Lipschitz vector fields are defined likewise.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HarmonicMapsDictionary (in preparation).  
Needed by 2 papers (not checked):

- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as Korevaar–Schoen energy (maps from closed 3-manifolds or their universal covers into R-trees and H³; energy of equivariant maps on a fundamental domain)
- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Korevaar–Schoen energy (maps from surfaces into real trees)

### Lagrangian Floer cochain complex

Also: Floer cochain complex; CF*(L,K); Wrapped Floer complex.  
For transversely intersecting exact graded Lagrangians L,K with brane data (disjoint at infinity in the non-compact case), CF*(L,K) is the graded Z-module generated by orientation lines of the points of L∩K (or of Hamiltonian chords), with differential counting rigid finite-energy Floer strips with the given ends; its cohomology is HF*(L,K). Continuation maps between such complexes count solutions of continuation equations.

Built on: Floer datum; Lagrangian brane; Whitney disk in Lagrangian Floer theory.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [HeegaardFloer §5.2 Action, energy, the strip complex and invariance (F3)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower); [FukayaTheory §1.2b Labelled integral classes, caps and coefficient transport (FK1.2b)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower); [FukayaTheory §4.1 Classical chains and Stokes (FK4.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower).  
Status of the work: planned for a new roadmap: symplectic and contact topology and Floer theory: symplectic capacities and ellipsoid embeddings, Legendrian links and exact Lagrangian fillings, monopole Floer homology.  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Floer cochain complex (exact conical branes in Liouville manifolds, integral coefficients)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Lagrangian Floer complex (transverse admissible branes in Liouville sectors; orientation-line generators, strips and higher polygons)

### Lagrangian intersection Floer homology

Also: Lagrangian Floer homology; HF(L₀,L₁); Immersed-curve Floer homology; Lagrangian Floer cohomology; HF(L,L′); Floer cochain complex CF(L,L′).  
For transverse (unobstructed, e.g. exact or monotone) Lagrangians L₀,L₁ with local systems E₀,E₁, CF(L₀,L₁)=⊕_{x∈L₀∩L₁}Hom(E₀|_x,E₁|_x) over a coefficient ring (a Novikov ring in general), with differential counting index-one pseudoholomorphic strips from x to y, weighted by parallel transport along their boundaries and by area; HF is its homology. For curves in a surface the strips are immersed bigons and the count is combinatorial.

Built on: Whitney disk in Lagrangian Floer theory; Immersed polygon in a surface; Unobstructed immersed curve; Pseudoholomorphic curve count.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [FukayaTheory §8.1 Combinatorial Floer computations on surfaces (FK8.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower); [FukayaTheory §7.1 Filtered operations and strict weakly unobstructed objects (FK7.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower).  
Status of the work: planned for FukayaTheory, after §8.1.  
Needed by 2 papers (not checked):

- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Lagrangian intersection Floer homology (unobstructed decorated immersed curves in the marked torus, F₂ coefficients, no Novikov or area weights)
- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Lagrangian Floer cohomology (tautologically unobstructed branes in monotone or negatively monotone M, over the Novikov field, Z/2- or Z-graded)

### Legendrian link

Also: Legendrian knot; Marked Legendrian link; Legendrian submanifold.  
A Legendrian link in a contact 3-manifold (M,ξ) is a smooth embedding of a finite disjoint union of circles that is everywhere tangent to ξ. Higher-dimensional analogues are n-dimensional submanifolds tangent to a contact structure on a (2n+1)-manifold. In (R³,ker(dz−y dx)) a Legendrian link is recovered from its front projection to the (x,z)-plane by y=dz/dx. Marked versions carry a finite set of base points.

Built on: Contact structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [ContactGeometry §5.3 Legendrian submanifolds and one-jet spaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (wider).  
Status of the work: defined in ContactGeometry §5.3.  
Needed by 2 papers (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Legendrian link (links in (R³,ξ_st) with one marked point per component)
- [Nguyen Viet Dang, Gabriel Rivière, *Poincaré series and linking of Legendrian knots*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2023-0008): as Legendrian knot (conormal lifts in S*X with α the Liouville form)

### Linearized return map

Also: Linearized Poincaré return map; Linearized first-return map.  
For a closed orbit γ of period T of a flow φ_t preserving a complementary plane field (the contact planes for a Reeb flow, the vertical tangent spaces for a mapping torus), the linearized return map is dφ_T restricted to that plane at γ(0), a linear automorphism (symplectic for Reeb flows); in a trivialization along γ the linearized flow gives a path Ψ:[0,T]→Sp(2n) starting at the identity. For a period-k point p of a map h it is D(h^k)_p.

Built on: Closed orbit of a flow; Symplectic vector bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DGFloer §Linearized flows.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower).  
Status of the work: planned for PeriodicOrbitsAndThePoincareMap, after §2.2.  
Needed by 2 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Linearized Poincaré return map (closed Reeb orbits, contact planes, path in Sp(2))
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Linearized return map (periodic points of area-preserving surface maps and Reeb orbits, Sp(2))

### Link framing

Also: Integral framing.  
A framing of a link component in an oriented three-manifold is a homotopy class of trivializations of its oriented normal two-plane bundle. Relative to a chosen reference longitude it is measured by an integer; for links in S³ the surgery matrix has these integers on the diagonal and pairwise linking numbers off-diagonal.

Built on: Linking number.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [GeometricTopology §4.1 Knot types, mirrors and connected sums](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: defined in GeometricTopology §4.1.  
Needed by 2 papers (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Link framing (integer framings relative to zero-linking longitudes in S³)
- [Tobias Ekholm, Vivek Shende, *Skeins on branes*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.30): as Framed link (normal vector field up to homotopy for links in a 3-manifold (a Lagrangian L), framings induced by an ambient vector field)

### Link of a vertex in a cube complex

Also: Vertex link; Link(x).  
For a vertex x of a cube complex X, Link(x) is the complex of simplices with one (m−1)-simplex for each corner at x of an m-cube of X (a cube contributes one simplex for each of its corners identified with x), whose vertices correspond to the edges at that corner, glued along faces exactly as the corresponding corners of faces of cubes are identified in X. Metrically it is the space of directions at x, an all-right spherical complex.

Built on: Cubical complex; Complex of simplices.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FreeGroupsAndLimitGroups §6.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups) (narrower).  
Status of the work: in the new roadmap PolyhedralAndCubicalComplexesDictionary ([pull request #6414](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6414), open).  
Needed by 2 papers (not checked):

- [Zachary Munro, *Random groups are not n-cubulated*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0031): as Link of a vertex in a cube complex (general cube complexes)
- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Link of a cell (links of cells of any dimension in M_κ-polyhedral (simplicial, cubical) complexes)

### Linking disk

At a smooth Legendrian point p of a stop 𝔣⊂∂∞X, the linking disk is the cylindrical exact Lagrangian disk obtained by conically extending a small Legendrian disk in ∂∞X∖𝔣 that links 𝔣 once near p (the boundary of a cotangent fibre to the Legendrian in a contact Darboux chart). Its brane structure is fixed by the ambient data, and as an object of W(X,𝔣) it is well defined up to isomorphism.

Built on: Stopped Liouville manifold; Legendrian submanifold; Cylindrical Lagrangian submanifold; Partially wrapped Fukaya category.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Linking disk (smooth Legendrian points of singular stops)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Lagrangian linking disk (smooth Legendrian points of stops; exact filling of the Legendrian meridian sphere)

### Liouville sector

A Liouville sector is an exact symplectic manifold-with-boundary (X,λ), cylindrical at infinity, for which there is a function I:∂X→R, linear at infinity (Z I=αI near infinity for some α>0), whose Hamiltonian vector field X_I is outward pointing along ∂X (in the sign convention of Ganatra–Pardon–Shende). Equivalently ∂X has a neighbourhood of the form F×T*R_{≥0}; an open sector is exhausted by sectors.

Built on: Liouville manifold; Ideal contact boundary of a Liouville manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Liouville sector (including cotangent bundles of manifolds with boundary and the stopped half-plane; open sectors)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Liouville sector (GPS definition with I homogeneous of degree one (ZI=I) and outward X_I; product-neighbourhood characterisation F×C_{Re≥0}); Liouville sector with corners (Liouville sectors with corners: boundary branches forming a sectorial hypersurface collection)

### Local smooth convergence of submanifolds

Also: Smooth local convergence; C^∞_loc convergence; Graphical convergence; Smooth local convergence of hypersurfaces; Locally smooth convergence; Multiplicity-one smooth convergence.  
Smooth embedded submanifolds M_i converge locally smoothly to a smooth embedded submanifold M in an open set U if for every compact K⊂U and all large i, M_i∩K is contained in the normal graph over M of sections u_i with u_i→0 in C^k for every k on compact subsets. For flows the same is required on compact space-time sets; symmetries such as rigid motions or rescalings are allowed only when stated.

Built on: Normal graph.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MinimalSurfaces §5.2 Compactness with bounded area and curvature](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (narrower).  
Status of the work: planned for MinimalSurfaces, after §5.2.  
Needed by 2 papers (not checked):

- [Tang-Kai Lee, Jingze Zhu, *Arnold–Thom conjecture for the arrival time of surfaces*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0039): as Smooth local convergence (hypersurfaces and mean curvature flows)
- [Otis Chodosh, J. M. Daniels-Holgate, Felix Schulze, *Mean curvature flow from conical singularities*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01296-8): as Smooth local convergence of hypersurfaces (convergence in R^{n+1}∖{0}, multiplicity one)

### Localization of an A-infinity category

Also: A-infinity localization; DG quotient; Drinfeld quotient.  
Given a set S of closed degree-zero morphisms in an A∞ or dg category C, the localization C→C[S⁻¹] is a functor making each element of S invertible in H⁰ that is initial among such functors up to quasi-equivalence. It can be realized as the dg quotient of C by the full subcategory of cones of elements of S.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [DGAInfinity §7.1 DG quotients](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (narrower).  
Status of the work: planned for DGAInfinity, after §7.3.  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as A-infinity localization (continuation elements, and quotients of sheaf categories)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as A∞ quotient (quotient C/A by a set A of objects of Tw C (model with formal contracting homotopies)); A∞ localization (localization at a set W⊂H⁰C via the quotient by cones of closed representatives)

### Logarithmic differential form

Also: Logarithmic differential.  
For a smooth complex variety or manifold with a simple normal-crossings divisor D locally given by z₁⋯z_r=0, Ω¹(log D) is generated over regular or holomorphic functions by dz₁/z₁,…,dz_r/z_r,dz_(r+1),…,dz_n. Its exterior powers define logarithmic forms of higher degree; on a smooth curve Ω¹(log D)=Ω¹(D).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexComparisonPartII §C5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (wider); [CrystallineCohomology §CR.5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (wider); [LogPluricanonicalForms §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogPluricanonicalForms) (narrower).  
Needed by 2 papers (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Logarithmic differential (curves and total families with disjoint marked divisors)
- [Alexander B. Goncharov, Zhe Sun, *Exponential volumes of moduli spaces of hyperbolic surfaces*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01434-4): as Logarithmic differential form (top-degree algebraic volume forms with logarithmic poles along a normal crossings divisor)

### Lorentzian extension

A C^k Lorentzian extension of (M,g) is a connected manifold of the same dimension with a nondegenerate C^k Lorentzian metric g̃ and a smooth isometric embedding i:M→M̃ whose image is a proper open subset. Here k=0 is allowed and imposes no connection or curvature equation on the added region.

Built on: Isometric embedding; Lorentzian metric.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SemiRiemannianFoundations §Extensions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (wider); [SemiRiemannianFoundations §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (wider); [LorentzianGeometry §Extensions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same).  
Needed by 2 papers (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Continuous Lorentzian extension (continuous extension across a future Cauchy horizon)
- [Jan Sbierski, *Lipschitz inextendibility of weak null singularities from curvature blow-up*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01387-0): as Gamma-extension of a Lorentzian manifold (Γ-extensions, including C^{0,1}_loc-extensions, with nonempty boundary of the image)

### L²-Betti number

Also: L²-Betti number of a group; b_i^(2).  
For a free proper cocompact G-CW-complex X, b_i^(2)(X;N(G)) is the von Neumann dimension of the reduced L²-homology, ker/closure(im) of the differentials of ℓ²(G)⊗_(ZG)C_*(X). For a group G with a finite model of BG, b_i^(2)(G) is this number for X=EG; Lück's extended dimension defines it for all groups.

Built on: Von Neumann dimension; Cellular chain complex of the universal covering.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicTopology, after §4.3.  
Needed by 2 papers (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as L2-Betti number of a group (groups with a finite classifying space)
- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as L^2-Betti number (finite CW models, aspherical case giving group L²-Betti numbers)

### Maslov index of a Whitney disk

Also: Maslov index; μ(φ); Expected dimension of holomorphic disks.  
For a relative homotopy class φ∈π₂(x,y) of Whitney disks between intersection points of two totally real (or Lagrangian) submanifolds, μ(φ) is the Fredholm index of the linearised Cauchy–Riemann operator at any representative with these boundary conditions, the expected dimension of the moduli space of holomorphic representatives. In Heegaard Floer theory it is computed from the domain D(φ) by Lipshitz's formula μ(φ)=e(D)+n_x(D)+n_y(D) (a theorem).

Built on: Whitney disk in Lagrangian Floer theory; Linearized Cauchy–Riemann operator; Real Cauchy–Riemann operator.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (four readings). Places: [HeegaardFloer §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [HeegaardFloer §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (same); [PseudoholomorphicCurveAnalysis §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudoholomorphicCurveAnalysis) (wider).  
Status of the work: defined in HeegaardFloer §6.2.  
Needed by 2 papers (not checked):

- [Ian Zemke, *The equivalence of lattice and Heegaard Floer homology*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0044): as Maslov index (Whitney disks in Sym^g(Σ) between Heegaard tori)
- [Nathan Dowlin, *A Spectral Sequence from Khovanov Homology to Knot Floer Homology*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1039): as Maslov index (Whitney disks in Sym^r(Σ) for multipointed Heegaard diagrams)

### Maximal group C*-algebra

Also: Full group C*-algebra; C*_max(Γ); Maximal real group C*-algebra; C*(G); universal group C*-algebra; maximal C*-norm.  
For a discrete group Γ and K=R or C, C*_max(Γ;K) is the completion of the group algebra K[Γ] in the norm ‖x‖=sup_π‖π(x)‖ over all unitary (orthogonal, for K=R) representations π of Γ on K-Hilbert spaces; the supremum is bounded by the ℓ¹ norm and is a norm because the regular representation is faithful. Every unitary (orthogonal) representation of Γ extends uniquely to it; the reduced algebra uses only the regular representation.

Built on: Real C*-algebra.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [CStarAlgebras §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarAlgebras) (narrower).  
Status of the work: planned for OperatorAlgebraDynamics, after §D1.  
Needed by 2 papers (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Maximal real group C-star algebra (real, discrete Γ, unital inclusion of R)
- [Chi-Fang Chen, Jorge Garza-Vargas, Joel A. Tropp, Ramon van Handel, *A new approach to strong convergence*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.4): as Full group C*-algebra (free group; norm defined as sup over d-tuples of unitary matrices)

### Mean curvature flow with surgery

Also: Surgery flow; MCF with surgery.  
A mean curvature flow with surgery of (two-convex, noncollapsed) mean-convex hypersurfaces is a piecewise smooth mean curvature flow in which, at discrete surgery times, finitely many disjoint strong necks of high curvature are cut and the cut ends are replaced by rescaled standard caps, and connected components of high curvature that are known to be diffeomorphic to spheres or S^1×S^(n−1) are discarded. The neck quality δ, the curvature thresholds and the scale separation are part of the data.

Built on: Mean curvature flow; Neck in a mean curvature flow; Standard cap; Noncollapsed mean-convex hypersurface; Uniformly two-convex hypersurface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 2 papers (not checked):

- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Mean curvature flow with surgery (the surgery flow of its cited source [DH22], used to identify a handlebody boundary up to isotopy)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0034): as Mean curvature flow with surgery (Daniels-Holgate's surgery class for flows with spherical and neckpinch singularities)

### Mean-convex hypersurface

An oriented hypersurface bounding a region is mean-convex if its scalar mean curvature with the outward-positive sphere convention is nonnegative. Strict mean convexity requires H>0, and a flow is mean-convex when each time slice is.

Built on: Mean curvature.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RiemannianManifoldsWithConvexBoundary §Layer 2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary); [FunctionSpacesOnDomainsAndBoundaries §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionSpacesOnDomainsAndBoundaries).  
Status of the work: planned for RiemannianManifoldsWithConvexBoundary, after §2.1.  
Needed by 2 papers (not checked):

- [Sigurd Angenent, Panagiota Daskalopoulos, Natasa Sesum, *Uniqueness of two-convex closed ancient solutions to the mean curvature flow*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.2): as Mean-convex hypersurface (noncollapsed ancient hypersurface flows; positive H except the halfspace limit)
- [Tang-Kai Lee, Jingze Zhu, *Arnold–Thom conjecture for the arrival time of surfaces*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0039): as Mean-convex domain (boundary of a bounded smooth domain in R^(n+1) with H≥0 (not necessarily strict); the closed domain is used)

### Min-max minimal hypersurface

A min-max minimal hypersurface is the smooth minimal support, with positive integer multiplicities, of a stationary integral varifold arising as a critical varifold limit of slices of a minimizing sequence of sweepout families. The slice masses approach the corresponding min-max width; merely having that numerical area is not sufficient.

Built on: Cohomological sweepout; Integral varifold; Minimal hypersurface; Stationary varifold; Volume spectrum.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [Varifolds §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds); [Varifolds §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 2 papers (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Min-max minimal hypersurface (volume-spectrum realization in a closed manifold)
- [Yangyang Li, Zhihan Wang, *Minimal hypersurfaces for generic metrics in dimension 8*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01333-0): as Almgren–Pitts min-max minimal hypersurface (Almgren–Pitts construction in closed eight-manifolds, almost minimizing in annuli, possibly singular); Allen–Cahn min-max minimal hypersurface (Allen–Cahn (phase-transition) min-max route, ε→0 limits with bounded energy and index)

### Minimal cone

Also: Stationary cone; Stationary integral cone; Minimal hypercone.  
A minimal (stationary) cone of dimension n in R^N is a stationary integral n-varifold invariant under all dilations x↦λx, λ>0. When its link in the unit sphere is a smooth closed minimal submanifold Σ, it is the cone over Σ with multiplicity one, smooth away from the vertex.

Built on: Stationary varifold; Integral varifold; Geometric cone.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Varifolds §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (same); [MinimalSurfaces §7.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (narrower).  
Needed by 2 papers (not checked):

- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Stationary cone (integral hypersurface cones; in the regular stable case smooth off the origin with multiplicity one)
- [Gábor Székelyhidi, *Uniqueness of certain cylindrical tangent cones*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01445-1): as Minimal cone (regular minimal hypercones in R^n, smooth away from 0)

### Mirzakhani function

Also: Thurston unit-ball volume; B(X); Mirzakhani’s function B(X); Coned-off Thurston measure; Mirzakhani's function B; μ^X_Thu; Thurston volume of the length unit ball.  
For X∈T_g, B(X)=μ_Th{λ∈ML_g : ℓ_X(λ)≤1}, the Thurston volume of the unit ball of the length function; it is mapping-class invariant and descends to M_g. The associated cone measure on the unit-length sphere, E↦μ_Th{tλ:λ∈E, 0≤t≤1}, has total mass B(X).

Built on: Thurston measure; Hyperbolic length of a measured lamination; Teichmüller space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 2 papers (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Thurston unit-ball volume (closed genus g, with its cone measure on the unit sphere)
- [Francisco Arana–Herrera, Aaron Calderon, *The shapes of complementary subsurfaces to simple closed hyperbolic multi-geodesics*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01364-7): as Coned-off Thurston measure (closed S_g; probability measure μ^X_Thu/B(X))

### Monoid of stable self-homotopy equivalences of spheres

Also: G; BG; Z×BG; Stable spherical fibration monoid.  
G is the direct limit over n of the topological monoids of self-homotopy equivalences of S^(n−1) (compact-open topology, composition), stabilized by unreduced suspension. Its classifying space BG classifies stable spherical fibrations, Z×BG records a virtual dimension, and joining sphere maps gives the product used for its deloopings.

Built on: Classifying space of a topological monoid.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourManifolds §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds); [FourManifolds §What GeometricTopology must provide](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds).  
Status of the work: planned for GeneralizedCohomology, after §2.8.  
Needed by 2 papers (not checked):

- [Mohammed Abouzaid, Sylvain Courte, Stéphane Guillermou, Thomas Kragh, *Twisted generating functions and the nearby Lagrangian conjecture*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0052): as Stable spherical homotopy equivalence monoid (unpointed self-equivalences stabilized by suspension, with join product)
- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Stable monoid of self-homotopy equivalences of spheres (pointed version F(n)=Map_*(S^n,S^n)_{±1}, S^n=(R^n)^+, stabilized by reduced suspension)

### Multiplicity-one varifold

Also: Unit-density integral varifold.  
A multiplicity-one varifold is an integral varifold whose reduced carrier multiplicity equals one almost everywhere. For a locally finite-area smooth submanifold it is obtained by integrating the tangent-plane map against its area measure, with no additional mass placed on singular points of its closure.

Built on: Integral varifold; Riemannian area measure of a rectifiable set.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [Varifolds §2.3 The varifold of a C¹ submanifold](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (narrower); [Varifolds §2.2 Rectifiable and integral varifolds](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (same).  
Status of the work: defined in Varifolds §2.2.  
Needed by 2 papers (checked):

- [Leon Simon, *Stable minimal hypersurfaces in ℝ^{N+1+ℓ} with singular set an arbitrary closed K⊂{0}×ℝ^ℓ*, Annals of Mathematics 197 (2023), no. 3](https://doi.org/10.4007/annals.2023.197.3.4): as Multiplicity-one hypersurface varifold (hypersurface regular locus in Euclidean or perturbed ambient metric)
- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Multiplicity-one varifold (Euclidean cones and smooth hypersurfaces)

### Natural coordinate of a quadratic differential

Also: Natural coordinate; Distinguished coordinate; Flat coordinate; Natural parameter of a quadratic differential; Distinguished parameter.  
Near a point that is not a zero or pole of a quadratic differential Φ, a natural coordinate is z=∫√Φ for a local branch of the square root, so that Φ=dz²; any two natural coordinates differ by z↦±z+c. Near a zero of order m one has instead Φ=ζ^m dζ² in a suitable local coordinate ζ.

Built on: Holomorphic quadratic differential.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MathematicalBilliards §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards).  
Status of the work: planned for TeichmullerGeometry, after §7.5.  
Needed by 2 papers (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Natural coordinate (holomorphic quadratic differentials away from zeros)
- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Natural parameter (simply connected zero-free charts)

### Noncollapsed RCD space

Also: Noncollapsed RCD(K,n) space; ncRCD(K,N) space.  
An RCD(K,N) space (X,d,m) is noncollapsed if m equals H^N, the N-dimensional Hausdorff measure of d with the Euclidean normalization (not merely a measure equivalent to it); De Philippis–Gigli show that N is then an integer. Noncollapsed n-dimensional Ricci limit spaces and n-manifolds with Ric≥K and their volume are examples.

Built on: RCD(K,N) space; Noncollapsed Ricci limit space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for OptimalTransport, after §14.3.  
Needed by 2 papers (not checked):

- [Elia Bruè, Alessandro Pigati, Daniele Semola, *Topological regularity and stability of noncollapsed spaces with Ricci curvature bounded below*, Duke Mathematical Journal 175 (2026), no. 15](https://doi.org/10.1215/00127094-2025-0078): as Noncollapsed RCD space (N=n∈N by definition)
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Noncollapsed RCD space (reference measure exactly H^N)

### Nonpositively curved cube complex

Also: NPC cube complex; Locally CAT(0) cube complex.  
A cube complex is nonpositively curved if the link of each vertex is a flag simplicial complex: every finite set of pairwise adjacent vertices spans a simplex. For finite-dimensional complexes this is equivalent (Gromov’s link condition) to its piecewise Euclidean length metric being locally CAT(0); it is a local condition, the universal cover then being a CAT(0) cube complex.

Built on: Cubical complex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap PolyhedralAndCubicalComplexesDictionary ([pull request #6414](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6414), open).  
Needed by 2 papers (not checked):

- [Marco Linton, *One-relator hierarchies*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0040): as Nonpositively curved cube complex (general)
- [Zachary Munro, *Random groups are not n-cubulated*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0031): as Nonpositively curved cube complex (general cube complexes)

### Normal Cauchy–Riemann operator

For a nonconstant J-holomorphic curve u, its normal Cauchy–Riemann operator is the operator induced by D_u on the quotient u*TM/T_u. Using a chosen generalized normal complement N_u it is π_N∘D_u restricted to Γ(N_u), with real kernel and cokernel and the same normalization as D_u.

Built on: Generalized normal bundle of a pseudoholomorphic curve; Linearized Cauchy–Riemann operator; Real Cauchy–Riemann operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [TaubesGromov §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TaubesGromov) (narrower).  
Needed by 2 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Normal Cauchy–Riemann operator (closed curves and all positive-degree covers)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Normal deformation operator (embedded curves in a symplectic Calabi–Yau threefold, D_{N_C,J} on N_C=TX|_C/TC, index zero)

### Null curvature components

Also: Null decomposition of the curvature tensor; α, β, ρ, σ, β̄, ᾱ.  
Relative to a normalized null pair (L̂,L̂bar) adapted to spacelike two-spheres with area form ε̸, and X,Y tangent to the spheres: α(X,Y)=R(X,L̂,Y,L̂), β(X)=½R(X,L̂,L̂bar,L̂), ρ=¼R(L̂bar,L̂,L̂bar,L̂), σε̸(X,Y)=½R(X,Y,L̂bar,L̂), β̄(X)=½R(X,L̂bar,L̂bar,L̂), ᾱ(X,Y)=R(X,L̂bar,Y,L̂bar). In vacuum these are the components of the Weyl tensor.

Built on: Riemann curvature tensor; Null frame; Double-null foliation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LorentzianGeometry, after §4.4.  
Needed by 2 papers (not checked):

- [Stefanos Aretakis, Stefan Czimek, Igor Rodnianski, *The characteristic gluing problem for the Einstein equations and applications*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0030): as Null curvature components (vacuum, double null foliation)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Null curvature component (general null frame with horizontal structure; ρ*=¼(*R)₃₄₃₄ in place of σ)

### Null expansion

Also: Expansion scalar.  
For a spacelike codimension-two submanifold with induced metric h and null normal L, the expansion is θ_L=tr_h χ_L, where χ_L(X,Y)=g(∇_X L,Y). It is the logarithmic first variation of its area density along L, and rescales by a when L is replaced by a positive multiple aL.

Built on: Induced metric; Null second fundamental form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [LorentzianGeometry §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same).  
Status of the work: defined in LorentzianGeometry §4.4.  
Needed by 2 papers (checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Null expansion (outgoing and incoming future expansions of two-sphere cuts)
- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Null expansion (outgoing and incoming future expansions of two-sphere cuts)

### Null lapse

Also: Double-null lapse.  
For transverse optical functions u,v with g⁻¹(du,dv)<0, the positive double-null lapse is Ω=(-2g⁻¹(du,dv))^(-1/2). Thus in the convention g=-2Ω²(du⊗dv+dv⊗du)+angular terms, the coordinate null generators have inner product -2Ω².

Built on: Optical function.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SemiRiemannianFoundations §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations).  
Status of the work: planned for LorentzianGeometry, after §4.2.  
Needed by 2 papers (checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Null lapse (vacuum exterior, shift in u direction)
- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Null lapse (Einstein–scalar gauge, shift in v direction)

### Null shear

Also: Null shear tensor.  
On a spacelike cut of dimension m>0 with induced metric h and null normal L, the shear is sigma_L=chi_L-(tr_h chi_L)h/m. It scales by a when L is replaced by aL; on a zero-dimensional cut the shear is the zero tensor, and the sphere cuts in four-dimensional spacetime have m=2.

Built on: Null expansion; Null second fundamental form.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [LorentzianGeometry §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (narrower).  
Status of the work: defined in LorentzianGeometry §4.4.  
Needed by 2 papers (checked and corrected):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Null shear (incoming shear in a vacuum exterior)
- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Shear tensor (outgoing and incoming shear for Einstein–scalar data)

### Number of ends of a finitely generated group

Also: One-ended group; Ends of a group; Number of ends of a group; e(G)=1.  
The number of ends e(G) of a finitely generated group G is the number of ends of its Cayley graph for a finite generating set. It is independent of the generating set by quasi-isometry invariance of ends, and lies in {0,1,2,∞} (Freudenthal–Hopf). G is one-ended if e(G)=1.

Built on: End of a graph; Quasi-isometry.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap CoarseGeometryOfGroupsDictionary ([pull request #6372](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6372), open).  
Needed by 2 papers (not checked):

- [Anthony Genevois, Romain Tessera, *Asymptotic geometry of lamplighters over one-ended groups*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01278-w): as One-ended group (one-ended finitely generated groups)
- [Larsen Louder, Henry Wilton, *Uniform negative immersions and the coherence of one-relator groups*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01246-4): as One-ended group (general)

### Orientation-preserving homeomorphism

A homeomorphism between oriented topological manifolds preserves orientation if its induced maps on local top-dimensional homology carry the chosen orientation generators to the chosen generators. Conditions of preserving a marked set or fixing individual markings are imposed separately.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [GeometricTopology §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for AlgebraicTopology, after §6.3.  
Needed by 2 papers (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Orientation-preserving homeomorphism (oriented punctured surfaces with the puncture set preserved)
- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Orientation-preserving automorphism group (the subgroups Diff⁺(X)⊂Diff(X) and Homeo⁺(X)⊂Homeo(X) of a closed oriented 4-manifold, with subspace topologies)

### Pair of pants

Also: Hyperbolic pair of pants; Geodesic pair of pants; Y-piece.  
A pair of pants is a surface homeomorphic to the sphere minus three disjoint open disks or points. A hyperbolic pair of pants carries a complete finite-area hyperbolic metric in which each removed disk gives a geodesic boundary circle (a cuff) and each removed point a cusp; it is determined up to isometry by its three cuff lengths, 0 for cusps.

Built on: Hyperbolic Riemann surface.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [GeometricTopology §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [TeichmullerGeometry §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 2 papers (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Hyperbolic pair of pants (hyperbolic, at least one geodesic cuff)
- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Pair of pants (hyperbolic, totally geodesic boundary)

### Pants decomposition

A pants decomposition of a hyperbolic surface is a locally finite family of pairwise disjoint simple closed geodesics whose complementary components, completed by their boundary geodesics, are hyperbolic pairs of pants (possibly with cusps). Topologically it is a maximal collection of disjoint, pairwise non-homotopic essential simple closed curves.

Built on: Pair of pants.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [GeometricTopology §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for FuchsianOrbifoldsPartII, after §0.2.  
Needed by 2 papers (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Pants decomposition (possibly infinite-type surfaces, no funnels or half-planes)
- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Pants decomposition (closed genus-g surfaces)

### Parabolic cylinder

Also: Backward parabolic cylinder; Q_r(x,t); Parabolic cube; Parabolic box; Parabolic cylinder (two-sided).  
In space-time M×ℝ over a Riemannian manifold M, the backward parabolic cylinder of radius r>0 at (x,t) is Q_r(x,t)=B_r(x)×[t−r²,t] (sometimes with (t−r²,t]); it is the natural neighbourhood for the parabolic scaling (x,t)↦(λx,λ²t). Variants use forward or centred time intervals or replace the ball by a product region, e.g. a base ball times a whole fibre in a collapsing product chart.

Built on: Parabolic rescaling.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for PDE, after §6.4.  
Needed by 2 papers (not checked):

- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Parabolic cylinder (base ball times the whole fibre Y, or a scaled fibre ball, with time interval [t−r²,t])
- [Simon Bortz, Steve Hofmann, José María Martell, Kaj Nyström, *Solvability of the \(\mathrm{L}^{p}\) Dirichlet problem for the heat equation is equivalent to parabolic uniform rectifiability in the case of a parabolic Lipschitz graph*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01300-1): as Parabolic cube (two-sided cubes in R^{n−1}×R and ambient cubes in R^n×R)

### Partially wrapped Fukaya category

Also: Wrapped Fukaya category; Stopped Fukaya category; W(X,𝔣).  
For a stopped Liouville manifold or sector (X,𝔣), W(X,𝔣) is the A∞ category whose objects are exact cylindrical Lagrangian branes avoiding 𝔣 at infinity and whose morphism cohomology is the colimit of HF*(L^w,K) over positive wrappings of L in ∂∞X∖𝔣. At chain level it is the localization, at continuation elements, of a directed A∞ category of sufficiently transverse push-offs whose operations count Floer disks; 𝔣=∅ gives the wrapped Fukaya category.

Built on: Stopped Liouville manifold; Lagrangian brane; Positive Lagrangian isotopy; Lagrangian Floer cochain complex; Localization of an A-infinity category; Floer datum.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Partially wrapped Fukaya category (Liouville manifolds and sectors with stops, especially cotangent bundles; Z-linear, graded via a stable polarization)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Wrapped Floer cohomology (its morphism cohomology HW*(L,K)=colim HF*(L^w,K) over stop-avoiding positive wrappings); Wrapped Fukaya category (GPS construction: localization at continuation morphisms of a directed category of cofinal wrappings; sectors with corners via smoothing)

### Piecewise Riemannian metric

Also: Piecewise Euclidean metric; Piecewise smooth metric on a simplicial complex.  
A piecewise Riemannian metric on the realization of a simplicial complex (or complex of simplices) assigns to each simplex a Riemannian metric smooth up to its boundary, such that the metric of a simplex restricts on each face to the metric assigned to that face; the realization then carries the induced length metric, the distance being the infimum of lengths of piecewise smooth paths. It is piecewise Euclidean when each simplex is isometric to a Euclidean simplex. On a finite complex any two such metrics are bi-Lipschitz equivalent.

Built on: Complex of simplices.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap LengthSpacesAndPointedLimitsDictionary ([pull request #6314](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6314), open).  
Needed by 2 papers (not checked):

- [Aleksandr Berdnikov, Larry Guth, Fedor Manin, *Degrees of maps and multiscale geometry*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2023.33): as Piecewise Riemannian metric (finite complexes; a piecewise Euclidean metric suffices for the domain)
- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Piecewise constant curvature metric (intrinsic length (pseudo)metric of an M_κ-polyhedral complex: piecewise spherical, Euclidean, hyperbolic)

### Polytropic equation of state

Also: Polytropic gas law; Gamma-law pressure.  
A polytropic equation of state is the pressure law p(ρ)=Kρ^γ for positive density, with K>0 and a specified exponent γ. In the usual isentropic gas regime γ>1, and additional restrictions on γ belong to the particular model or estimates.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [CompressibleEulerEquations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquations); [HyperbolicSystemsOfConservationLaws §Conventions (The p-system)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicSystemsOfConservationLaws) (narrower).  
Status of the work: defined in CompressibleEulerEquations §1.1.  
Needed by 2 papers (checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves I: the energy estimates*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.2): as Polytropic equation of state (K=k₀>0 and 1<γ<3)
- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Polytropic equation of state (K=k₀>0 and 1<γ<3)

### Positive Lagrangian isotopy

Also: Positive wrapping; Positive isotopy at infinity.  
An isotopy L_t of cylindrical exact Lagrangians is positive at infinity if its Legendrian boundary moves positively with respect to the co-oriented contact structure, α(∂_t ∂∞L_t)>0 for a contact form α (equivalently it is generated near infinity by a positive Hamiltonian). In a stopped Liouville manifold it must stay in ∂∞X∖𝔣 at infinity; cofinal sequences of such isotopies are wrappings.

Built on: Cylindrical Lagrangian submanifold; Stopped Liouville manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §5.3.  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Positive wrapping (exact isotopies conical at infinity avoiding the stop)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Positive Legendrian isotopy (positive Legendrian isotopies α(∂_tΛ_t)>0 and the induced stop-avoiding positive wrappings)

### Pretriangulated hull

Also: Pretriangulated envelope; Twisted complexes; Tw C.  
For an A∞ or dg category C, its pretriangulated hull Tw C is the full subcategory of Mod C generated by the representable modules under shifts and finite iterated mapping cones, equivalently one-sided twisted complexes over C; its homotopy category is triangulated.

Built on: Module category of an A-infinity category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DGAInfinity §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (same); [DGAInfinity §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (same).  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Pretriangulated envelope (general)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Twisted complex (one-sided twisted complexes Tw C with Maurer–Cartan twisting δ)

### Principal curvature

For an oriented Riemannian hypersurface with unit normal ν, principal curvatures are the real eigenvalues of the self-adjoint shape operator S(X)=∇_Xν, counted with multiplicity. With this convention outward spheres have positive eigenvalues, their sum is the unaveraged scalar mean curvature, and reversing ν reverses all signs.

Built on: Mean curvature; Second fundamental form; Unit normal field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [RiemannianGeometry §R5a.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (same); [RiemannianManifoldsWithConvexBoundary §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianManifoldsWithConvexBoundary) (narrower).  
Status of the work: defined in RiemannianGeometry §R5a.2.  
Needed by 2 papers (checked):

- [Sigurd Angenent, Panagiota Daskalopoulos, Natasa Sesum, *Uniqueness of two-convex closed ancient solutions to the mean curvature flow*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.2): as Principal curvature (ordered eigenvalues in mean curvature flow)
- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Principal curvature (opposite curvatures of a minimal surface in H³)

### Product of stopped Liouville manifolds

Also: Stopped product.  
For stopped Liouville manifolds (X,𝔣) and (Y,𝔤), the product X×Y carries the product Liouville form, and its stop is the ideal boundary of the product of the relative skeleta, ∂∞(𝔠_{X,𝔣}×𝔠_{Y,𝔤}).

Built on: Stopped Liouville manifold; Relative skeleton of a stopped Liouville manifold; Liouville sector.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Stopped product ((X,Λ)×(C_{Re≥0},∞), with stop (𝔠_X×∞)∪(Λ×R_{>0}))
- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Liouville stabilization (Liouville stabilization: empty stops and second factor C^k (k=1,2) with its standard radial Liouville form)

### Q-valued function

Also: Almgren Q-valued function; Multiple-valued function; Lipschitz Q-valued map.  
A Q-valued function on Ω⊂R^m is a map f:Ω→A_Q(R^n); it is measurable, continuous or Lipschitz with respect to the metric G, and one writes f=Σ_i[[f_i]] for a measurable selection of branches. Lipschitz Q-valued maps are differentiable almost everywhere, and Ω decomposes up to a null set into countably many measurable pieces on which f splits into Q single-valued Lipschitz functions.

Built on: Space of Q-points.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 2 papers (not checked):

- [Jonas Hirsch, Luca Spolaor, *Dimension of the singular set for 2-valued stationary Lipschitz graphs*, Duke Mathematical Journal 175 (2026), no. 8](https://doi.org/10.1215/00127094-2025-0060): as Lipschitz Q-valued function (Lipschitz, Q=2)
- [Costante Bellettini, *Extensions of Schoen–Simon–Yau and Schoen–Simon theorems via iteration à la De Giorgi*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01317-0): as Multivalued graph (scalar (real-valued) q-valued functions and their graphs; smooth and Lipschitz branches, ordered selection)

### Quantum product

Also: Small quantum product; Quantum cup product; Small quantum cohomology ring; Small quantum cohomology; Quantum cohomology ring; Equivariant quantum cohomology.  
The small quantum product on H^*(M) of a closed (semipositive) symplectic manifold, with coefficients extended by a Novikov or quantum variable, is the deformation of the cup product defined by ∫_M (a∗b)∪c=Σ_A ⟨a,b,c⟩_A q^A over classes A, with ⟨a,b,c⟩_A the three-point genus-zero Gromov–Witten invariants; for monotone M one may weight by q^{c₁(A)}. It is associative, graded-commutative and unital, giving the small quantum cohomology ring.

Built on: Gromov–Witten invariant; First Chern class.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [GromovWittenTheory §7.2 The quantum product](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (same).  
Status of the work: planned for AlgebraicGromovWittenTheory, after §8.1.  
Needed by 2 papers (not checked):

- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Small quantum product (monotone M with [ω]=c₁, coefficients C, x∗_q y=Σ_k q^k x∗_(k)y with c₁(A)=k; specialization at q=1)
- [Thomas Lam, Nicolas Templier, *The mirror conjecture for minuscule flag varieties*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0007): as Small quantum cohomology (Picard-rank-one minuscule G∨/P∨ with q inverted); Equivariant quantum cohomology (T∨-equivariant small quantum ring over S=Sym(t))

### Quasiconvex subgroup

Also: Quasi-convex subgroup.  
A subgroup H of a hyperbolic group G is quasiconvex if, for a (equivalently any) finite generating set of G, there is K≥0 such that every geodesic in the Cayley graph between points of H lies in the K-neighbourhood of H. Equivalently H is finitely generated and its inclusion is a quasi-isometric embedding for word metrics.

Built on: Hyperbolic group; Quasi-isometric embedding.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap CoarseGeometryOfGroupsDictionary ([pull request #6372](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6372), open).  
Needed by 2 papers (not checked):

- [Marco Linton, *One-relator hierarchies*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0040): as Quasiconvex subgroup (general)
- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Quasiconvex subgroup (subgroups of hyperbolic groups)

### R-tree

Also: Real tree; Metric tree; 0-hyperbolic geodesic space; ℝ-tree.  
An R-tree is a metric space in which any two points are joined by a unique arc (topological embedding of an interval), and this arc is a geodesic segment. Equivalently it is a connected metric space satisfying the four-point condition d(x,z)+d(y,t)≤max{d(x,y)+d(z,t), d(x,t)+d(y,z)}.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FreeGroupsAndLimitGroups §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups) (wider).  
Needed by 2 papers (not checked):

- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as R-tree (general; completeness specified separately)
- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Real tree (possibly non-locally-compact trees dual to foliations)

### Rank-one symmetric space of noncompact type

Also: Hyperbolic space over R, C, H or O; Complex hyperbolic space; Quaternionic hyperbolic space; Cayley hyperbolic plane; Rank one symmetric space of noncompact type; hyperbolic space H^n_K; real, complex, quaternionic and octonionic hyperbolic space; K-hyperbolic space.  
The Riemannian symmetric spaces of noncompact type and real rank one are, up to scaling, RH^n=SO(n,1)/SO(n), CH^m=SU(m,1)/S(U(m)×U(1)), HH^m=Sp(m,1)/(Sp(m)×Sp(1)) and the octonionic plane OH²=F₄^(−20)/Spin(9) of real dimension 16. In the normalization with curvature in [−4,−1] (non-real cases), CH^m is the complete simply connected Kähler manifold of constant holomorphic sectional curvature −4, e.g. the unit ball in C^m with a scaled Bergman metric, and HH^m is quaternion-Kähler.

Built on: Riemannian symmetric space; Real rank of a semisimple Lie group; Kähler metric; Holomorphic sectional curvature; Quaternion-Kähler structure.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [RealSemisimpleLieGroups §5.7 Complex hyperbolic space](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Status of the work: planned for RealSemisimpleLieGroups, after §5.7.  
Needed by 2 papers (not checked):

- [Tristan Humbert, *Katok’s entropy conjecture near real and complex hyperbolic metrics*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0023): as Complex hyperbolic space (complex hyperbolic space CH^m, holomorphic sectional curvature −4); Quaternionic and octonionic hyperbolic spaces (quaternionic hyperbolic spaces and the Cayley plane)
- [Osama Khalil, *Exponential mixing via additive combinatorics*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1076): as Rank one symmetric space of noncompact type (H^d_K for all four K, curvature in [−4,−1])

### RCD(K,N) space

Also: RCD*(K,N) space; Riemannian curvature-dimension condition; RCD condition.  
A metric measure space (X,d,m), with (X,d) complete and separable and m a Borel measure finite on bounded sets with full support (and m(B_r(x))≤Ce^{Cr²}), is an RCD(K,N) space (K∈R, N∈[1,∞)) if it satisfies CD(K,N) (equivalently CD*(K,N)) and is infinitesimally Hilbertian. Weighted Riemannian manifolds with Bakry–Émery N-Ricci tensor ≥K and Ricci limit spaces with their limit measures are examples.

Built on: Curvature-dimension condition; Infinitesimal Hilbertianity.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OptimalTransport §14.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport) (same); [OptimalTransport §14.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport) (same).  
Needed by 2 papers (not checked):

- [Elia Bruè, Alessandro Pigati, Daniele Semola, *Topological regularity and stability of noncollapsed spaces with Ricci curvature bounded below*, Duke Mathematical Journal 175 (2026), no. 15](https://doi.org/10.1215/00127094-2025-0078): as RCD(K, N) space (finite N, standard growth bound)
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Riemannian curvature-dimension condition (N=2n, complete separable length space, full-support locally finite measure)

### Real Cauchy–Riemann operator

Also: Real-linear Cauchy–Riemann operator; Cauchy–Riemann type operator.  
On a complex vector bundle E over a Riemann surface (Σ,j), a real Cauchy–Riemann operator is a first-order real-linear operator D:Γ(E)→Ω^(0,1)(E) satisfying D(fη)=fDη+df⊗η+(df∘j)⊗J_Eη for real smooth f. This fixes the unhalved Cauchy–Riemann symbol; the remaining freedom is a real-linear zeroth-order term.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [PseudoholomorphicCurveAnalysis §6.2 Real Cauchy–Riemann operators](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudoholomorphicCurveAnalysis) (narrower).  
Status of the work: planned for PseudoholomorphicCurveAnalysis, after §6.2.  
Needed by 2 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Real-linear Cauchy–Riemann operator (normal and twisted deformation operators on closed or punctured surfaces)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Real Cauchy–Riemann operator (general, but with the halved symbol convention ∂̄f=(df+i df∘j)/2 (factor 2 from the canonical normalization))

### Rectifiable set

Also: Countably rectifiable set; Countably (H^m,m) rectifiable set; (H^m,m) rectifiable set; m-rectifiable set; Countably m-rectifiable set; H^m-rectifiable set.  
A set E⊂R^n is countably (H^m,m) rectifiable if H^m-almost all of E is contained in a countable union of Lipschitz images of subsets of R^m (equivalently, of m-dimensional C¹ submanifolds); it is (H^m,m) rectifiable if moreover H^m(E)<∞. Federer's (φ,m) variants replace H^m by another measure φ.

Built on: Embedded submanifold of class C^k.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricMeasureTheory §Rectifiable sets](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricMeasureTheory) (same).  
Needed by 2 papers (not checked):

- [Ulrich Menne, Christian Scharrer, *A priori bounds for geodesic diameter. Part III. A Sobolev–Poincaré inequality and applications to a variety of geometric variational problems*, Duke Mathematical Journal 175 (2026), no. 9](https://doi.org/10.1215/00127094-2025-0051): as Rectifiable set (Euclidean, Hausdorff measure H^m)
- [Gábor Székelyhidi, *Uniqueness of certain cylindrical tangent cones*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01445-1): as Countably rectifiable set (general)

### Reduced boundary

For a set E of locally finite perimeter, the reduced boundary consists of points in the support of |Dχ_E| where Dχ_E(B_r)/|Dχ_E|(B_r) tends to a unit vector as r↓0, using local frames on a manifold. With ∫⟨X,dDχ_E⟩=-∫_E div X, the measure-theoretic outward normal is the negative of that limit.

Built on: Set of finite perimeter.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [GeometricMeasureTheory §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricMeasureTheory) (same).  
Needed by 2 papers (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Reduced boundary (boundaries of finite-perimeter sets in a closed Riemannian manifold)
- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Reduced boundary (Euclidean charts on R^n and S^n; invariance under diffeomorphisms and null modifications used); Measure-theoretic normal (the measure-theoretic outer unit normal at reduced-boundary points (defined in that entry); interface normals n_ij=-n_ji)

### Reduced Khovanov homology

Also: Kh-bar; Kh-tilde; Reduced Khovanov cohomology.  
For a link diagram with a marked point, reduced Khovanov homology is the homology of the subcomplex of the Khovanov complex in which the circle through the marked point is labelled x (equivalently, up to a quantum shift, of the corresponding quotient complex). It has rank one for the unknot, its graded Euler characteristic is the Jones polynomial normalized to 1 on the unknot, and for knots it does not depend on the marked point.

Built on: Khovanov homology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [KhovanovHomology §5.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KhovanovHomology) (wider).  
Needed by 2 papers (not checked):

- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Reduced Khovanov homology (knots, rational coefficients)
- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Reduced Khovanov homology (F₂ coefficients, total dimension over both gradings)

### Reduced Khovanov–Rozansky homology

Also: Reduced HOMFLY-PT homology; Reduced triply graded homology.  
For a knot with a marked point, the reduced triply graded homology is obtained from the Khovanov–Rozansky construction by eliminating the polynomial variable of the marked strand at chain level, e.g. by setting it to zero after passing to difference coordinates. In the fully reduced convention the corresponding free exterior generator θ is also removed, so that the unknot has one-dimensional homology.

Built on: Khovanov–Rozansky homology.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EquivariantGlNLinkHomology §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantGlNLinkHomology) (narrower); [KhovanovHomology §5.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KhovanovHomology) (narrower).  
Status of the work: planned for a new roadmap: Artin groups and Hecke categories: parabolic subgroups, Garside structures and the K(π,1) property, Soergel bimodules, Rouquier complexes and triply graded link homology.  
Needed by 2 papers (not checked):

- [Eugene Gorsky, Matthew Hogancamp, Anton Mellit, *Tautological classes and symmetry in Khovanov–Rozansky homology*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0063): as Reduced Khovanov–Rozansky homology (knots over C; the paper does not fix which reduction convention it uses)
- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Reduced HOMFLY homology (knots over Q, fully reduced (unknot of rank one), matrix-factorization or Soergel-bimodule model)
