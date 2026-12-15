# Geometry & topology: definitions 101 to 200 of 1633

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Hermitian metric on a holomorphic line bundle

Also: Hermitian line bundle; Chern curvature form; First Chern form.  
A Hermitian metric h on a holomorphic line bundle L is a smooth family of Hermitian inner products on its fibres. Its Chern curvature form is the closed real (1,1)-form given locally by -(i/2π)∂∂̄log|s|_h² for a nonvanishing local holomorphic section s, and it represents c₁(L) in de Rham cohomology.

Built on: Holomorphic line bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SingularHermitianMetricsAndL2Methods §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods) (wider); [ComplexComparisonPartII §C1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (wider); [ComplexKahlerGeometry §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (wider); [ArakelovGeometryAndAbelianHeightsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (wider).  
Needed by 4 papers (not checked):

- [Tristan C. Collins, Yang Li, *Complete Calabi–Yau metrics in the complement of two divisors*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0020): as Hermitian metric on a line bundle (curvature -dd^c log h^(1/2) with the paper's d^c normalization)
- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as First Chern form and semipositive metric (semipositive smooth and continuous hermitian metrics)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Chern form (c1=-(i/2pi) partial bar-partial log norm-squared)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as First Chern form (c_1 of a Hermitian line bundle on a complex orbifold as −dd^c log‖s‖^2)

### Holomorphic differential form

Also: Holomorphic p-form; Holomorphic k-form.  
A holomorphic p-form on a complex manifold X is a holomorphic section of Ω^p_X=Λ^pT*^{1,0}X: in holomorphic coordinates Σ_{|I|=p}f_Idz_I with holomorphic coefficients, transforming by the exterior power of the Jacobian. Holomorphic n-forms (n=dim_C X) are the holomorphic sections of the canonical bundle, which a nowhere-vanishing one trivializes.

Built on: Holomorphic vector bundle; Canonical bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexKahlerGeometry §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (same); [ComplexManifolds §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexManifolds) (narrower).  
Needed by 4 papers (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Holomorphic differential form (general; nowhere-vanishing top forms)
- [Jason D. Lotay, Felix Schulze, Gábor Székelyhidi, *Ancient solutions and translators of Lagrangian mean curvature flow*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-023-00143-5): as Holomorphic volume form (the standard nowhere-vanishing n-form dz₁∧…∧dz_n on C^n (fixed normalization))
- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Holomorphic one-form (p=1 on compact Kähler manifolds)
- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Holomorphic differential form (holomorphic 2-forms on K3 surfaces and 3-forms on Calabi–Yau threefolds)

### Homology sphere

Also: Rational homology sphere; Integral homology sphere; Q-homology sphere; R-homology sphere.  
For a coefficient ring R, an R-homology n-sphere is a closed connected oriented n-manifold M with H_*(M;R)≅H_*(S^n;R), i.e. R in degrees 0 and n and zero otherwise. Integral homology spheres take R=Z and rational ones R=Q; a closed oriented 3-manifold is a rational homology sphere exactly when b₁(M)=0.

Built on: Betti number.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [InstantonFloerTheory §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InstantonFloerTheory); [HeegaardFloer §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [AlgebraicTopology §8.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology).  
Status of the work: planned for AlgebraicTopology, after §6.4.  
Needed by 4 papers (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Rational homology sphere (rational coefficients, n=3; for Seifert manifolds equivalently genus-zero base and nonzero orbifold degree)
- [Sungkyung Kang, JungHwan Park, Masaki Taniguchi, *Exotic Dehn twists and homotopy coherent group actions*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01378-1): as Integral homology 3-sphere (integral homology 3-spheres); Rational homology 3-sphere (rational homology 3-spheres)
- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as Rational homology sphere (rational, dimension three)
- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Homology sphere (rational and integral, dimension three)

### Integer rectifiable current

Also: Integer-multiplicity rectifiable current.  
A finite-mass k-current is integer rectifiable if it is integration over a countably k-rectifiable set with integer multiplicity and measurable orientation; for metric currents, equivalently T=Σ_iρ_{i#}[[θ_i]] with ρ_i:K_i→X bi-Lipschitz on compact K_i⊂R^k, θ_i∈L¹(R^k;Z), and M(T)=Σ_iM(ρ_{i#}[[θ_i]]). No boundary condition is imposed; integral currents are integer rectifiable currents whose boundary has finite mass.

Built on: Integration current; Pushforward of a current; Mass of a current.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GeometricCurrents §G2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (narrower).  
Needed by 4 papers (not checked):

- [Giuliano Basso, Denis Marti, Stefan Wenger, *Geometric and analytic structures on metric spaces homeomorphic to a manifold*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0064): as Integer rectifiable current (metric currents, bi-Lipschitz parametrizations)
- [Camillo De Lellis, Jonas Hirsch, Andrea Marchese, Luca Spolaor, Salvatore Stuvard, *Fine structure of the singular set of area-minimizing hypersurfaces modulo $p$*, Acta Mathematica 237 (2026), no. 1](https://doi.org/10.4310/acta.2026.v237.n1.a1): as Integer rectifiable current (finite-mass class R_m(Σ) in a C^(3,α) submanifold, representatives of mod-p classes)
- [Zhenhua Liu, *On a conjecture of Almgren: area-minimizing submanifolds with fractal singular sets*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.3): as Integer rectifiable current (d-currents on a Riemannian manifold)
- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Rectifiable current (integer multiplicity, locally finite mass, Euclidean)

### Intrinsic length distance

Also: Intrinsic arclength distance.  
For a subset S of a metric space, define its intrinsic extended distance by the infimum of the lengths of continuous rectifiable curves in S joining the two points, with infimum of the empty set equal to infinity; it is finite on each rectifiably path-connected component. On a rectifiable Jordan curve of length L, a once-around arclength parametrization identifies this distance with min(|s−t|, L−|s−t|) for s,t in [0,L], with the endpoints identified.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HopfRinow §Layer 0: the reconciled Riemannian distance](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/HopfRinow); [HopfRinow §Layer 4: corollaries and downstream theory](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/HopfRinow).  
Status of the work: planned for HopfRinow, after Layer 4.  
Needed by 4 papers (checked and corrected):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Intrinsic distance (planar domains and their rescalings)
- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Intrinsic arclength distance (shorter-subarc distance on a Jordan curve)
- [Ulrich Menne, Christian Scharrer, *A priori bounds for geodesic diameter. Part III. A Sobolev–Poincaré inequality and applications to a variety of geometric variational problems*, Duke Mathematical Journal 175 (2026), no. 9](https://doi.org/10.1215/00127094-2025-0051): as Geodesic distance (boundedly compact metric spaces such as closed subsets of R^n, values in [0,∞]; geodesic diameter as its supremum)
- [Conghan Dong, Antoine Song, *Stability of Euclidean 3-space for the positive mass theorem*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01302-z): as Induced length metric (induced length metric on a closed subset with smooth boundary (complement of a smooth domain) of a Riemannian 3-manifold)

### Jacobi field on a minimal hypersurface

Also: Jacobi field.  
A normal Jacobi field on a minimal hypersurface is a smooth section of its normal bundle annihilated by the Jacobi operator. With a chosen global unit normal it is fν with Lf=0; positivity refers to f relative to that chosen normal or to a specified two-sided cover.

Built on: Jacobi operator of a minimal hypersurface; Minimal hypersurface; Normal bundle; Two-sided double cover of a hypersurface.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MinimalSurfaces §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces); [MinimalSurfaces §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces); [MinimalSurfaces §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces).  
Status of the work: being added to RiemannianGeometry (§R5d) in [pull request #6212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6212) (open).  
Needed by 4 papers (checked):

- [Otis Chodosh, Christos Mantoulidis, *Minimal surfaces and the Allen–Cahn equation on 3-manifolds: index, multiplicity, and curvature estimates*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.4): as Jacobi field (closed minimal hypersurfaces and their covers)
- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Jacobi field (closed minimal hypersurfaces and their covers)
- [Yangyang Li, Zhihan Wang, *Minimal hypersurfaces for generic metrics in dimension 8*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01333-0): as Jacobi field (C² normal sections killed by the Jacobi operator)
- [Gábor Székelyhidi, *Uniqueness of certain cylindrical tangent cones*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01445-1): as Jacobi field on a minimal hypersurface (Euclidean minimal hypersurfaces and cones, with growth bounds near the singular set); Jacobi field generated by rotations and translations (Jacobi fields (Az+b)·ν from rotations and translations (normal parts of Euclidean Killing fields))

### Kerr metric

Also: Kerr solution.  
The Kerr metric with parameters M,a in Boyer–Lindquist coordinates is g=-(1-2Mr/Σ)dt²+(Σ/Δ)dr²+Σdθ²+(r²+a²+2Ma²r sin²θ/Σ)sin²θ dφ²-(2Mar sin²θ/Σ)(dt⊗dφ+dφ⊗dt), where Σ=r²+a²cos²θ and Δ=r²-2Mr+a². Regular charts are used at coordinate singularities; for M>0 and |a|<M the horizon radii are r_±=M±√(M²-a²).

Built on: Lorentzian metric.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [LorentzianGeometry §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (narrower); [EinsteinConstraintEquations §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EinsteinConstraintEquations) (narrower).  
Status of the work: planned for the new roadmap EinsteinEvolutionAndBlackHolesDictionary (in preparation).  
Needed by 4 papers (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Kerr metric (strictly subextremal rotating interior, 0<|a|<M, r_-<r<r_+, decreasing-r future)
- [Peter Hintz, *Horizons of some asymptotically stationary space-times*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0058): as Kerr-Newman-de Sitter metric (Kerr–Newman–(anti-)de Sitter family with charge Q and cosmological constant Λ, in Boyer–Lindquist coordinates); Subextremal Kerr-Newman black hole (subextremal Kerr–Newman parameters, Λ=0 and a²+Q²<m² (and subextremal Kerr–Newman–de Sitter))
- [Stefanos Aretakis, Stefan Czimek, Igor Rodnianski, *The characteristic gluing problem for the Einstein equations and applications*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0030): as Schwarzschild spacetime (a=0 (Schwarzschild, M≥0); its sphere data in a double-null gauge); Kerr spacetime (full family with boosts and translations, parametrized by ADM invariants E>|P|; induced spacelike and sphere data)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Kerr spacetime (subextremal |a|<m, continued regularly across the future outer horizon)

### Level set flow

Also: Biggest flow; Viscosity level-set flow; Level-set flow; Viscosity level-set mean curvature flow.  
The level set flow of a closed set Γ₀⊂R^N (or of a closed space-time generator) is the largest weak set flow it generates. That a largest one exists is a theorem. For compact Γ₀ it coincides with the zero set of the viscosity solution u of u_t=|∇u|div(∇u/|∇u|) with Γ₀={u(·,0)=0} (Evans–Spruck, Chen–Giga–Goto; Ilmanen).

Built on: Weak set flow.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 4 papers (not checked):

- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Level set flow (largest weak set flow, built by iterated removal of regions swept by comparison flows)
- [Otis Chodosh, J. M. Daniels-Holgate, Felix Schulze, *Mean curvature flow from conical singularities*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01296-8): as Level set flow (closed initial sets in R^{n+1}, biggest flow and barrier construction)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0034): as Level-set flow (closed sets in R^(n+1))
- [Tang-Kai Lee, Jingze Zhu, *Arnold–Thom conjecture for the arrival time of surfaces*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0039): as Level set flow (closed initial sets in R^(n+1), mainly mean-convex; viscosity characterization included)

### Linearized Cauchy–Riemann operator

At a J-holomorphic map u from (Σ,j), the linearized Cauchy–Riemann operator is the derivative of u↦du+J(u)du j with j fixed. For a torsion-free connection it is D_uη=∇η+J∇η j+(∇_ηJ)du j, taking values in complex-antilinear one-forms with values in u*TM.

Built on: Real Cauchy–Riemann operator.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [AnalyticStableMaps §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower).  
Needed by 4 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Linearized Cauchy–Riemann operator (closed curves with the unhalved convention)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Linearized Cauchy–Riemann operator (punctured domains with Lagrangian boundary, asymptotic constraints and domain variations; halved convention; weighted Sobolev realization)
- [Tobias Ekholm, Vivek Shende, *Skeins on branes*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.30): as Linearized Cauchy–Riemann operator (Lagrangian boundary condition, with domain and parameter variations; transversality as surjectivity)
- [Nathan Dowlin, *A Spectral Sequence from Khovanov Homology to Knot Floer Homology*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1039): as Cauchy–Riemann operator (linearization at Whitney disks with attaching-torus boundary conditions and strip ends)

### Lorentzian metric

Also: Metric of index one.  
A Lorentzian metric on a smooth manifold of dimension n+1≥2 is a symmetric covariant two-tensor that is nondegenerate with signature (-,+,…,+) at every point. Its regularity is specified separately, allowing continuous metrics; classical connection and curvature constructions require additional differentiability.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [LorentzianGeometry §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same); [SemiRiemannianFoundations §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (wider); [SemiRiemannianFoundations §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (narrower); [LorentzianGeometry §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (narrower).  
Status of the work: defined in LorentzianGeometry §2.1.  
Needed by 4 papers (checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Lorentzian metric (C^N interior, C^(1,α) up to a characteristic cone)
- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Continuous Lorentzian metric (continuous nondegenerate extension metric in dimension four)
- [Jan Sbierski, *Lipschitz inextendibility of weak null singularities from curvature blow-up*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01387-0): as Lorentzian manifold (metrics of limited regularity: C⁰, C², locally Lipschitz, on smooth manifolds); Regularity class of a metric (regularity class Γ (C⁰, C², C^k, C^{0,1}_loc) of the metric components in smooth charts)
- [Peter Hintz, *Horizons of some asymptotically stationary space-times*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0058): as Lorentzian metric (smooth, signature (−,+,+,+) in dimension four, with inverse metric on covectors)

### Measured lamination

Also: Measured geodesic lamination; ML(S).  
A measured (geodesic) lamination on a hyperbolic surface is a geodesic lamination together with a transverse measure of full support; the space ML(S) also contains the zero measure. ML(S) is topologized by λ↦(i(λ,α))_α over essential simple closed curve classes α, and straightening identifies it with the space MF(S) of measured foliations up to Whitehead equivalence.

Built on: Geodesic lamination; Transverse measure; Geometric intersection number; Measured foliation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [TeichmullerGeometry §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Needed by 4 papers (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Measured geodesic lamination (closed surfaces; zero measure included in ML)
- [Francisco Arana–Herrera, Aaron Calderon, *The shapes of complementary subsurfaces to simple closed hyperbolic multi-geodesics*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01364-7): as Measured geodesic lamination (closed surfaces; ML_g with the R_{>0} scaling and Mod_g actions, weighted integral multicurves as points)
- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Measured geodesic lamination (possibly infinite-type hyperbolic surfaces)
- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Measured geodesic lamination (closed genus-g surfaces, weighted multicurves included)

### Metric tangent cone

Also: Tangent cone of a metric space; Gromov tangent cone; Blow-up limit of a metric space; Gromov–Hausdorff tangent cone; Tangent cone at a point.  
For a metric space (X,d) and x∈X, a tangent cone at x is a pointed Gromov–Hausdorff limit of (X,d/t_n,x) for some sequence t_n→0⁺; the tangent cone is unique if the limit as t→0⁺ exists. Variants allow base points x_n→x.

Built on: Pointed Gromov–Hausdorff convergence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap LengthSpacesAndPointedLimitsDictionary ([pull request #6314](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6314), open).  
Needed by 4 papers (not checked):

- [Omar Mohsen, *Tangent groupoid and tangent cones in sub-Riemannian geometry*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0013): as Tangent cone of a metric space (sub-Riemannian manifolds; all tangent cones along sequences with moving base points)
- [Elia Bruè, Alessandro Pigati, Daniele Semola, *Topological regularity and stability of noncollapsed spaces with Ricci curvature bounded below*, Duke Mathematical Journal 175 (2026), no. 15](https://doi.org/10.1215/00127094-2025-0078): as Tangent cone (measured tangent cones of noncollapsed Ricci limits and noncollapsed RCD spaces, base point at the tip)
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Metric tangent cone (metric completion of a singular Kähler–Einstein space with rescaled volume r_i^(−2n)m (measured tangent cone))
- [Alix Deruelle, Felix Schulze, Miles Simon, *Initial stability estimates for Ricci flow and 3-dimensional Ricci-pinched manifolds*, Duke Mathematical Journal 174 (2025), no. 17](https://doi.org/10.1215/00127094-2025-0018): as Metric tangent cone (every tangent at every point, for limits of Ricci flows)

### Moduli space of hyperbolic surfaces

Also: Riemann moduli space; M_g; M_{g,n}; Moduli space of ideal hyperbolic structures; Moduli space of Riemann surfaces; Moduli space of curves.  
For a surface S of fixed topological type, the moduli space is the set of hyperbolic structures on S of a prescribed boundary type up to isometry, equivalently the quotient of the (possibly decorated) Teichmüller space by the mapping class group or a specified subgroup, with the quotient topology. For a closed surface of genus g≥2 this is M_g, which by uniformisation is also the moduli space of compact Riemann surfaces of genus g.

Built on: Teichmüller space; Decorated Teichmüller space; Mapping class group; Pure mapping class group; Hyperbolic Riemann surface.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [TeichmullerGeometry §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Needed by 4 papers (not checked):

- [Thomas Budzinski, Nicolas Curien, Bram Petri, *On Cheeger constants of hyperbolic surfaces*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01361-w): as Moduli space of hyperbolic surfaces (closed genus g≥2, as a set of isometry classes)
- [Alexander B. Goncharov, Zhe Sun, *Exponential volumes of moduli spaces of hyperbolic surfaces*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01434-4): as Moduli space of ideal hyperbolic structures (decorated surfaces: decorated Teichmüller space modulo the pure mapping class group)
- [Francisco Arana–Herrera, Aaron Calderon, *The shapes of complementary subsurfaces to simple closed hyperbolic multi-geodesics*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01364-7): as Moduli space of hyperbolic surfaces (closed M_g and M_{g,b}(L) with labelled geodesic boundary of fixed lengths)
- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Moduli space of Riemann surfaces (closed genus g≥2, quotient topology and Borel sets)

### Normal bundle

For an immersion i:S→M, the normal bundle is the quotient i*TM/di(TS). For a nondegenerate induced metric it is canonically represented by the orthogonal complement of di(TS); for a Riemannian hypersurface it is a real line bundle whose sections describe normal variations.

Built on: Induced metric.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [RiemannianGeometry §R5a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower); [AnalyticStableMaps §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower); [TaubesGromov §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TaubesGromov) (narrower).  
Status of the work: defined in RiemannianGeometry §R5a.  
Needed by 4 papers (checked):

- [Otis Chodosh, Christos Mantoulidis, *Minimal surfaces and the Allen–Cahn equation on 3-manifolds: index, multiplicity, and curvature estimates*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.4): as Normal bundle (immersed Riemannian hypersurfaces, possibly one-sided)
- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Normal bundle (immersed Riemannian hypersurfaces, possibly one-sided)
- [Otis Chodosh, Chao Li, Paul Minter, Douglas Stryker, *Stable minimal hypersurfaces in $\mathbf {R}^5$*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.5): as Normal bundle (orthogonal complement for immersed Riemannian hypersurfaces)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Normal bundle (embedded J-curve C: N_C=TX|_C/TC, a complex rank-two bundle with complex structure induced by J)

### Null geodesic

Also: Affinely parametrized lightlike geodesic.  
An affinely parametrized null geodesic is a C² curve with nonzero null tangent satisfying ∇_(γ′)γ′=0. An unparametrized null geodesic allows ∇_(γ′)γ′=fγ′ after reparametrization; affine lifetime is measured with a specified initial tangent, not by the identically zero Lorentzian arclength.

Built on: Causal character of a tangent vector; Levi-Civita connection.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SemiRiemannianFoundations §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (wider); [LorentzianGeometry §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same).  
Status of the work: defined in SemiRiemannianFoundations §3.2.  
Needed by 4 papers (checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Null geodesic (future affine null geodesics with normalized tangent)
- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Null geodesic (acoustic generators normalized by L(t)=1, generally nonaffine)
- [Peter Hintz, *Horizons of some asymptotically stationary space-times*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0058): as Null geodesic (Levi-Civita null geodesics, equivalently projected null bicharacteristics of g⁻¹)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Null geodesic (affinely parametrized, future-directed)

### Open book decomposition

Also: Abstract open book; Open book; (S,h).  
An abstract open book is a pair (S,h) of a compact oriented surface S with nonempty boundary and a diffeomorphism h of S equal to the identity near ∂S (the monodromy). It determines the closed oriented three-manifold obtained from the mapping torus S×[0,1]/(x,1)∼(h(x),0) by collapsing each circle {x}×S¹, x∈∂S (equivalently gluing solid tori whose meridians are these circles); an open book decomposition of M is an identification of M with this manifold, with binding the image of ∂S and pages the images of S×{t}.

Built on: Genus of a surface; Compactly supported homeomorphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricTopology, after §1.3.  
Needed by 4 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Open book decomposition (connected boundary, page genus g≥2)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Open book decomposition (one boundary circle, page genus g≥1)
- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Open book decomposition (closed oriented manifolds of any odd dimension)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Open book decomposition (abstract open book with connected binding, orientation-preserving boundary-fixing monodromy)

### Optical function

Also: Null eikonal function; Eikonal function; Null coordinate function.  
An optical function on a Lorentzian manifold is a real C¹ function u with nowhere-zero differential satisfying g⁻¹(du,du)=0. Its level sets form null hypersurfaces, with any future-increasing or incoming/outgoing labeling convention specified separately.

Built on: Lorentzian metric; Null hypersurface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [LorentzianGeometry §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same); [CompressibleEulerEquationsPartII §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquationsPartII) (narrower).  
Status of the work: defined in LorentzianGeometry §4.2.  
Needed by 4 papers (checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Optical function (finite-regularity vacuum exterior optical coordinates)
- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Optical function (future-increasing Einstein–scalar double-null coordinates)
- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Optical function (future-increasing vacuum double-null coordinates)
- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Eikonal function (right-going acoustic foliation with u=0 on C₀)

### Orbit set

Also: Reeb orbit set; ECH orbit set; PFH generator; Admissible orbit set; ECH generator.  
An orbit set is a finite set {(γ_i,m_i)} of distinct embedded closed Reeb orbits γ_i with positive integer multiplicities m_i. It is admissible, i.e. an ECH/PFH generator, if m_i=1 whenever γ_i is hyperbolic. In a mapping torus its degree is Σm_i·(period of γ_i), the intersection number with a fibre.

Built on: Reeb vector field; Nondegenerate periodic orbit.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SymplecticFieldTheory, after §0.1.  
Needed by 4 papers (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Reeb orbit set (mapping tori of nondegenerate surface maps, PFH-admissible sets and their degree)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Admissible orbit set (admissible orbit sets of Reeb orbits of a contact form, empty set allowed)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Admissible orbit set (admissible orbit sets of suspension and Reeb orbits, formal product notation); Page degree (degree of an orbit set in a mapping torus: intersection number with the page S×{0})
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Admissible orbit set (Reeb and stable Hamiltonian (mapping torus) orbits)

### Oriented orbifold

An oriented smooth orbifold is a space presented by compatible charts U/G with finite smooth group actions, together with chart orientations preserved by the groups and changes of charts. Ineffective finite actions may be allowed and retained as isotropy data, affecting integration weights even when the underlying quotient space is unchanged.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Orbifolds §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (same); [Orbifolds §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (narrower); [Orbifolds §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (narrower); [Orbifolds §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (same).  
Needed by 4 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Oriented orbifold (stable-map moduli with possibly ineffective finite isotropy)
- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Orbifold surface (closed effective oriented 2-orbifold with finitely many cone points of orders α_i≥2; genus of the underlying surface)
- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Orbifold (complex-orbifold structure of the moduli space M_g and of strata of quadratic differentials)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Orbifold (complex (hence oriented) orbifolds with possibly ineffective finite isotropy, e.g. smooth-domain stable-map moduli)

### Positive current

Also: Closed positive (1,1)-current; Positive (p,p)-current; Positive (1,1)-current; positive current; Closed positive current; Positive closed current.  
On a complex n-manifold, a current of bidegree (p,p), i.e. a continuous linear functional on compactly supported smooth (n−p,n−p)-forms, is positive if T(φ)≥0 for every compactly supported strongly positive test form φ, and closed if dT=0. Positive currents are real with measure coefficients; examples are integration currents over analytic subsets and i∂∂̄u for plurisubharmonic u. On singular complex spaces one uses local embeddings, or currents on X_reg with the required local extension.

Built on: Current; Strongly positive form; Plurisubharmonic function; Dolbeault operator.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ComplexComparisonPartII §C5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (same).  
Needed by 4 papers (not checked):

- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Positive current (closed positive (1,1)-currents on complex spaces)
- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as Positive (1,1)-current (distributional positivity for plurisubharmonic potentials)
- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Closed positive current (closed positive (1,1)-currents on compact Kähler manifolds (extension of the canonical form))
- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Positive closed current (real (p,p)-currents tested against strongly positive forms)

### Pseudoholomorphic curve count

Also: Holomorphic curve count.  
A rigid pseudoholomorphic curve count is the signed count of points of a compact regular zero-dimensional moduli space, or its parity when working over F₂. Automorphisms and domain symmetries must be quotiented as specified, with rational isotropy weights when the moduli problem has finite stabilizers.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [FukayaTheory §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower); [FukayaTheory §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower); [SymplecticFieldTheory §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory) (narrower); [HeegaardFloer §6.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower).  
Needed by 4 papers (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Holomorphic curve count (mod-two disk and polygon counts, disk translation quotiented)
- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Rigid holomorphic disk count (rigid punctured holomorphic disks with boundary on an exact filling or Legendrian cylinder, asymptotic to Reeb chords, signed over Z and weighted by local-system transports)
- [Irving Dai, Sungkyung Kang, Abhishek Mallick, JungHwan Park, Matthew Stoffregen, *The \((2,1)\)-cable of the figure-eight knot is not smoothly slice*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01286-w): as Holomorphic disc count in the symmetric product (mod-two count of Maslov-index-one Whitney discs in Sym^g(Σ) modulo translation, n_w=n_z=0)
- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Pseudoholomorphic curve count (mod-two counts of index-one discs with n_z=0 and of bordered curves with prescribed Reeb-chord asymptotics)

### Pseudoholomorphic polygon

Also: Holomorphic polygon.  
For cyclically ordered Lagrangian or totally real submanifolds in an almost complex manifold, a pseudoholomorphic polygon is a map from a disk with ordered boundary punctures whose intervening arcs lie on those submanifolds and whose corners limit to prescribed intersections. Domain-dependent almost complex structures and variation of conformal structure may be included in the moduli problem.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [FukayaTheory §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower); [FukayaTheory §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower).  
Needed by 4 papers (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Holomorphic polygon (Whitney (k+2)-gons in symmetric products, rigid index 1-k)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Floer polygon moduli space (moduli spaces of Floer polygons with varying stable-disk conformal structure, for wrapped A∞ operations)
- [Nathan Dowlin, *A Spectral Sequence from Khovanov Homology to Knot Floer Homology*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1039): as Whitney-disk moduli space (moduli spaces of holomorphic bigons (strips) in Sym^r(Σ) in a class φ, modulo translation; signed counts)
- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Pseudo-holomorphic disc with Lagrangian boundary (finite-energy discs, strips and polygons with boundary on Lagrangians, possibly Hamiltonian-perturbed; combined with Morse flow lines in pearly trees)

### Pushforward of a varifold

Also: Varifold pushforward.  
For a C¹ map F proper on the support of a k-varifold V, its pushforward is defined by ∫φd(F_#V)=∫φ(F(x),DF_xP)J_PF(x)dV(x,P), with zero contribution where the k-Jacobian vanishes. For η_(a,r)(x)=(x-a)/r the Jacobian factor is r⁻k, so this is not ordinary measure pushforward on the Grassmann bundle.

Built on: Grassmann bundle; Varifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Varifolds §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (same); [Varifolds §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (narrower).  
Needed by 4 papers (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Varifold pushforward (proper C¹ diffeomorphisms, especially dilations)
- [Mikhail Karpukhin, Daniel Stern, *From Steklov to Laplace: free boundary minimal surfaces with many boundary components*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0041): as Varifold associated to a map (pushforward of the varifold of a compact Riemannian surface N by a smooth map v:N→R^(n+1), counting multiplicity of branched covers)
- [Zhenhua Liu, *On a conjecture of Almgren: area-minimizing submanifolds with fractal singular sets*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.3): as Push-forward of a varifold (pushforward by diffeomorphisms of M (the entry also mentions the current pushforward Φ_#T(ω)=T(Φ*ω)))
- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Varifold pushforward (C¹ diffeomorphisms (dilations η_{x,r}), Jacobian-weighted; restriction V⌞U)

### Reeb vector field

Also: Reeb field; Characteristic vector field of a contact form.  
For a contact form α on a manifold, the Reeb vector field is the unique vector field R with α(R)=1 and ι_Rdα=0. On a Kähler cone it is ξ=J(r∂_r), which is tangent to the link and is the Reeb field of the induced contact form; it generates holomorphic isometries.

Built on: Kähler cone.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ContactGeometry §Layer 2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (same); [ContactGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (same); [HeegaardFloer §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (wider); [ContactGeometry §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (narrower).  
Needed by 4 papers (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Reeb vector field (Kähler cones, ξ=J₀(r∂_r))
- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Reeb flow (its flow, complete on a closed contact manifold)
- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Reeb vector field (stable Hamiltonian structures on three-manifolds, mapping tori)
- [Tobias Ekholm, Vivek Shende, *Skeins on branes*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.30): as Contact manifold with Reeb vector field (contact form on a (2n−1)-manifold, with symplectization d(e^tα) and Legendrians)

### Regular point of a Brakke flow

Also: Brakke singular set; Singular point of a Brakke flow; Singular set of a Brakke flow.  
A point X=(x,t) of the spacetime support of a Brakke flow is regular if for some r>0 the flow restricted to the parabolic cylinder B_r(x)×(t−r²,t+r²) is a smooth multiplicity-one mean curvature flow of embedded hypersurfaces. The singular set consists of the non-regular support points, usually excluding the initial time slice.

Built on: Spacetime support of a Brakke flow; Brakke flow; Mean curvature flow.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 4 papers (not checked):

- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Regular point of a Brakke flow (two-sided parabolic cylinders; initial data excluded from the singular set)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Regular point of a Brakke flow (space-time neighbourhoods; empty regions away from the support are not singular)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0034): as Singular point of a Brakke flow (integral Brakke flows)
- [Tang-Kai Lee, Jingze Zhu, *Arnold–Thom conjecture for the arrival time of surfaces*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0039): as Singular point of a mean curvature flow (singular points of smooth or level-set mean curvature flows (no smooth embedded MCF neighbourhood); for mean-convex flows critical points of the arrival time)

### Regular set of a current

Also: Regular point of a current; Singular set of a current; Interior singular set; Reg T; Sing T; Regular point of an integral current; Regular set of an integral current; Singular set of an integral current.  
A point x of the support of a current T (integer, or a flat chain modulo p) not in the support of ∂T is an interior regular point if on some neighbourhood U of x, T⌞U equals (modulo p in the mod-p setting) Q[[Σ]] for a nonzero integer Q and a connected oriented embedded submanifold Σ of a specified regularity (C¹, C^(k,α) or smooth) without boundary in U. Reg T is the relatively open set of such points, and the interior singular set is Sing T=spt T∖(Reg T∪spt ∂T).

Built on: Support of a current; Current of integration; Boundary of a current; Restriction of a current; Hölder submanifold.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [Varifolds §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (narrower); [GeometricCurrents §G6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (narrower).  
Needed by 4 papers (not checked):

- [Camillo De Lellis, Jonas Hirsch, Andrea Marchese, Luca Spolaor, Salvatore Stuvard, *Fine structure of the singular set of area-minimizing hypersurfaces modulo $p$*, Acta Mathematica 237 (2026), no. 1](https://doi.org/10.4310/acta.2026.v237.n1.a1): as Regular point of a current modulo p (mod-p classes, regular oriented embedded hypersurfaces with constant nonzero multiplicity); Singular set of a current modulo p (interior singular set relative to the mod-p support and mod-p boundary)
- [Zhenhua Liu, *On a conjecture of Almgren: area-minimizing submanifolds with fractal singular sets*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.3): as Regular and singular set of a current (integral cycles, smooth embedded submanifolds with integer multiplicity)
- [Zhenhua Liu, *AREA-MINIMIZING SUBMANIFOLDS ARE NOT GENERICALLY SMOOTH*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0037): as Singular set of an integral current (area-minimizing integral cycles in a closed Riemannian manifold)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0034): as Regular point of an integral current (integral currents with prescribed boundary, interior and boundary regularity)

### Relative homology class between orbit sets

Also: H_2(Y,α,β); Relative second homology of orbit sets; H₂(Y,α,β); Relative homology class of curves.  
For orbit sets α={(α_i,m_i)} and β={(β_j,n_j)} in a three-manifold Y with Σm_i[α_i]=Σn_j[β_j] in H_1(Y), H_2(Y,α,β) is the set of integral two-chains Z with ∂Z=Σm_iα_i-Σn_jβ_j modulo boundaries of integral three-chains. It is an affine space over H_2(Y;Z).

Built on: Orbit set.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SymplecticFieldTheory §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory); [SymplecticFieldTheory §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory).  
Status of the work: planned for SymplecticFieldTheory, after §9.1.  
Needed by 4 papers (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Relative homology class between orbit sets (mapping tori; twisted PFH uses classes relative to a reference cycle)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Relative homology class between orbit sets (orbit sets of a contact form on a closed three-manifold)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Relative homology class (classes in cobordisms with orbit-set and chord ends and Lagrangian boundary; H₂(N,γ,γ′) in ECH)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Relative homology class of curves (ECH orbit sets, with analogous relative classes for curves with Lagrangian boundary in the HF/ECH cobordism)

### Relative intersection pairing

Also: Relative self-intersection number; Q_τ; Relative intersection number.  
For Z∈H_2(Y,α,β) and a trivialization τ, Q_τ(Z)=c_1(N_S,τ)-w_τ(S) for an admissible surface S⊂[-1,1]×Y representing Z (embedded in the interior, with braided ends), where N_S is its normal bundle; equivalently it is a relative self-intersection number with a boundary correction. It is independent of S.

Built on: Relative first Chern number; Asymptotic writhe; Relative homology class between orbit sets.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap EmbeddedContactHomologyDictionary (in preparation).  
Needed by 4 papers (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Relative intersection pairing (mapping tori; surfaces in [-1,1]×Y_φ)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Relative intersection pairing (ECH relative classes via τ-framed boundary strands)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Relative intersection pairing (classes in cobordisms with chord ends (pushoff along Jτ) and orbit ends)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Relative intersection pairing (ECH orbit sets and the HF/ECH cobordism W+ (HF boundary pushed in the Jτ direction))

### Riemannian area measure of a rectifiable set

Also: Riemannian Hausdorff area.  
The k-dimensional area measure of a rectifiable set in a Riemannian manifold is normalized Hausdorff measure for the metric, agreeing with Euclidean k-volume on tangent planes. Relative to Euclidean Hausdorff measure in a chart its density is √det(g(e_i,e_j)) for a Euclidean orthonormal basis of the approximate tangent plane.

Built on: Approximate tangent plane; Induced metric.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Varifolds §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (same).  
Needed by 4 papers (not checked):

- [Leon Simon, *Stable minimal hypersurfaces in ℝ^{N+1+ℓ} with singular set an arbitrary closed K⊂{0}×ℝ^ℓ*, Annals of Mathematics 197 (2023), no. 3](https://doi.org/10.4007/annals.2023.197.3.4): as Hausdorff area and metric area density (singular hypersurface regular locus, Euclidean and perturbed metrics)
- [Mikhail Karpukhin, Daniel Stern, *From Steklov to Laplace: free boundary minimal surfaces with many boundary components*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0041): as Boundary length measure (k=1: length measure of the boundary curve of a compact Riemannian surface, viewed as a measure on the surface)
- [Conghan Dong, Antoine Song, *Stability of Euclidean 3-space for the positive mass theorem*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01302-z): as Area of a hypersurface (total area of a smooth compact surface in a Riemannian 3-manifold (2-dimensional Hausdorff measure of the metric))
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Volume measure (top-dimensional case: volume form ω^n of a Kähler metric on X_reg, extended by zero to the metric completion and normalized to agree with H^(2n))

### Self-shrinker for mean curvature flow

Also: Self-similar shrinking solution.  
A self-shrinker is a hypersurface Σ whose mean curvature flow evolves only by homotheties about a fixed centre a, M_t=a+√(T-t)Σ after translating Σ’s centre to zero. With this scale choice its profile satisfies H⃗+X^⊥/2=0, using unaveraged mean curvature.

Built on: Mean curvature; Mean curvature flow.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 4 papers (not checked):

- [Sigurd Angenent, Panagiota Daskalopoulos, Natasa Sesum, *Uniqueness of two-convex closed ancient solutions to the mean curvature flow*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.2): as Self-similar shrinking solution (compact noncollapsed ancient flow; self-similarity excluded for ancient ovals)
- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Self-shrinker (complete smooth hypersurfaces in R^(n+1) of finite entropy (classes S_n, and S_n* without hyperplanes), backward flow √(−t)Σ)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Self-shrinker (smooth boundaryless hypersurfaces in R^(n+1), compact or properly embedded and asymptotically conical)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0034): as Self-shrinker (smooth properly embedded hypersurfaces in R^(n+1) with finite entropy, centred at the origin at time −1)

### Signature of a manifold

Also: Signature; Signature of the intersection form; σ(X).  
The signature σ(X) of a compact oriented 4k-manifold X is the signature b⁺−b⁻ of its real intersection form on H_{2k}(X;R) (on the nondegenerate quotient when ∂X≠∅), where b^± are the maximal dimensions of positive and negative definite subspaces. For closed X it is the signature of the cup-product pairing on H^{2k}(X;R).

Built on: Intersection form; Positive index of the intersection form.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [FourManifolds §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower); [IndexTheory §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IndexTheory) (narrower).  
Needed by 4 papers (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Signature (closed oriented 4-manifolds)
- [Sungkyung Kang, JungHwan Park, Masaki Taniguchi, *Exotic Dehn twists and homotopy coherent group actions*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01378-1): as Signature of a 4-manifold (compact oriented 4-manifolds with boundary, σ=b⁺−b⁻)
- [David Baraglia, Hokuto Konno, *Irreducible 4-manifolds can admit exotic diffeomorphisms*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0040): as Signature (closed simply connected four-manifolds)
- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Manifold signature (compact oriented 8-manifolds with boundary)

### Simple closed curve on a surface

Also: Essential simple closed curve; Separating curve; Simple closed curve.  
A simple closed curve on a surface S is an embedding S¹→S, or its image, usually considered up to isotopy. It is essential if it is not null-homotopic and not homotopic into a puncture or boundary component, and separating if its complement is disconnected.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MordellLawrenceVenkatesh §5.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (narrower).  
Needed by 4 papers (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Simple closed curve (curves on the boundary surface of a 3-manifold, up to isotopy; essential and separating)
- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Simple closed curve (essential classes; boundary curves included in the arc-metric setting)
- [Francisco Arana–Herrera, Aaron Calderon, *The shapes of complementary subsurfaces to simple closed hyperbolic multi-geodesics*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01364-7): as Simple closed curve (unoriented isotopy classes of essential, non-peripheral simple closed curves on S_g); Non-separating simple closed curve (non-separating classes (connected complement); cutting gives genus g−1 with two boundary components)
- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Simple closed curve (images or isotopy classes, essential ones)

### Stable Hamiltonian structure

Also: SHS.  
On an oriented (2n+1)-manifold Y, a stable Hamiltonian structure is a pair (λ,Ω) of a one-form λ and a closed two-form Ω with λ∧Ω^n>0 everywhere and ker Ω⊂ker dλ. Contact forms (λ,dλ) and mapping tori of symplectomorphisms (dt,ω_φ) are examples.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [HeegaardFloer §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower); [SymplecticGeometry §S0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry) (narrower).  
Needed by 4 papers (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Stable Hamiltonian structure (closed three-manifolds; mapping tori with α=dt and Ω the descended area form)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Stable Hamiltonian structure (three-manifolds; (dt,ω_Σ) on [0,1]×Σ)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Stable Hamiltonian structure (mapping torus of a bordered-surface map, (dt, page area form))
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Stable Hamiltonian structure (page mapping torus with λ=C dt and monodromy-invariant area form)

### Stable nodal pseudoholomorphic map

Also: Stable map.  
A stable nodal pseudoholomorphic map consists of a connected nodal marked Riemann surface and J-holomorphic maps on its normalized components agreeing at the two branches of every node. Its automorphism group preserving the map and markings must be finite, equivalently each constant genus-h component with s special points satisfies 2h-2+s>0.

Built on: Arithmetic genus of a nodal curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [StableReduction §10.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (narrower).  
Needed by 4 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Stable nodal pseudoholomorphic map (closed connected domains with ordered markings and constant components allowed)
- [Aleksander Doan, Eleny--Nicoleta Ionel, Thomas Walpuski, *The Gopakumar–Vafa finiteness conjecture*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.1): as Stable pseudoholomorphic map (unmarked, connected domain, fixed class A and arithmetic genus g)
- [Tobias Ekholm, Vivek Shende, *Skeins on branes*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.30): as Stable map (bordered nodal domains with Lagrangian boundary, boundary and elliptic nodes; disc with one marked point unstable)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Stable pseudoholomorphic map (no marked points; connected nodal domains, multiply covered nonconstant components allowed); Automorphism group of a map (its automorphism group (no markings), whose finiteness is the stability condition; deck groups for smooth branched covers)

### Symplectic area

The symplectic area of a map u from a closed oriented surface to (M,ω) is ∫_Σu*ω. Since ω is closed, this is the pairing ⟨[ω],u_*[Σ]⟩ and therefore depends only on the represented homology class.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GromovWittenTheory §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (same).  
Needed by 4 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Symplectic area (closed pseudoholomorphic curves and stable-map classes)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Symplectic area (pairing of [ω] with classes in H₂(X;Z)/torsion of a closed symplectic six-manifold; ∫_C ω for smooth curves)
- [Gao Chen, Jeff Viaclovsky, Ruobing Zhang, *Torelli-type theorems for gravitational instantons with quadratic volume growth*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0020): as Pairing of de Rham cohomology with singular homology (periods ω[C]=(∫_Cω₁,∫_Cω₂,∫_Cω₃) of the hyperkähler triple on H₂ classes; stated for closed k-forms in general)
- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Symplectic area homomorphism (discs and relative 2-cycles with boundary on a Lagrangian (or a union of Lagrangians): homomorphisms on π₂(M,L) and H₂(M,∪L_i;Z); energy of holomorphic discs)

### Tangent flow

Also: Tangent flow of a Brakke flow.  
A tangent flow of a Brakke flow M at a spacetime point X₀=(x₀,t₀) is a subsequential limit, in the sense of Brakke flow convergence, of the parabolic rescalings of M about X₀ by factors λ_j→∞. By Huisken's monotonicity (a theorem) backward tangent flows are self-similarly shrinking, with Gaussian density equal to that of M at X₀.

Built on: Brakke flow; Parabolic rescaling; Convergence of Brakke flows; Self-shrinker for mean curvature flow.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RiemannianGeometry §R4.9.6b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 4 papers (not checked):

- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Tangent flow (integral Brakke flows in R^(n+1))
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Tangent flow (Brakke-flow tangent flows at space-time points, and tangent flows at minus infinity of ancient flows (blow-down))
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0034): as Tangent flow (integral Brakke flows in R^(n+1))
- [Tang-Kai Lee, Jingze Zhu, *Arnold–Thom conjecture for the arrival time of surfaces*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0039): as Tangent flow (fixed-centre blow-up limits at singular points of level-set/Brakke flows)

### Teichmüller space

Also: Quasiconformal Teichmüller space.  
The Teichmüller space T(X) of a hyperbolic Riemann surface X is the set of quasiconformal markings f:X→Y modulo the relation f~f₁ if f₁∘f⁻¹ is homotopic to a conformal map through a bounded homotopy. Equivalently, suitable lifts f̃,f̃₁ to H satisfy A∘f̃=f̃₁ on ∂H for a real Möbius map A. For surfaces of finite type, bounded homotopy can be replaced by homotopy (rel ideal boundary).

Built on: Quasiconformal map; Hyperbolic Riemann surface; Bounded homotopy.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [TeichmullerGeometry §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower); [TeichmullerGeometry §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Needed by 4 papers (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Teichmüller space (possibly infinite-type surfaces, boundary-value lift convention)
- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Teichmüller space (closed genus-g surfaces and cut surfaces with geodesic boundary, boundary twists not recorded)
- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Teichmüller space (closed surfaces, and surfaces with variable geodesic boundary lengths; real-analytic structure via Hopf-differential coordinates)
- [Francisco Arana–Herrera, Aaron Calderon, *The shapes of complementary subsurfaces to simple closed hyperbolic multi-geodesics*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01364-7): as Teichmueller space (closed S_g (dimension 6g−6) and S_{g,b} with geodesic boundary, including the slices T_{g,b}(L) of fixed boundary lengths)

### Uniform lattice

Also: Cocompact lattice; Cocompact discrete subgroup.  
A lattice in a locally compact group G is a discrete subgroup Γ such that G/Γ carries a finite G-invariant measure; Γ is uniform (cocompact) if G/Γ is compact, which for discrete Γ already gives finite covolume. In G=PSL₂(R) the uniform lattices are the cocompact Fuchsian groups, and the torsion-free ones are the fundamental groups of closed hyperbolic surfaces Γ\H².

Built on: Homogeneous space.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [BallQuotientsAndComplexHyperbolicLattices §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (narrower); [VonNeumannAlgebras §Layer 9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Needed by 4 papers (not checked):

- [Jeremy Kahn, François Labourie, Shahar Mozes, *Surface groups in uniform lattices of some semi-simple groups*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a2): as Uniform lattice (in a connected semisimple Lie group); Cocompact Fuchsian group (G=PSL₂(R); torsion-free in the surface version)
- [Konstantinos Tsouvalas, *ROBUST QUASI-ISOMETRIC EMBEDDINGS INAPPROXIMABLE BY ANOSOV REPRESENTATIONS*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0064): as Uniform lattice (cocompact lattices in the Lie group Sp(n,1))
- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Lattice in a Lie group (lattices in PU(m,1); only cocompact ones are used)
- [Stefan Wenger, Robert Young, *Constructing Hölder maps to Carnot groups*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1007): as Integer Heisenberg lattice (the integer points H_Z of the 3-dimensional Heisenberg group in polynomial coordinates, acting by left multiplication)

### Vacuum Einstein equation

Also: Einstein vacuum equation; Ricci-flat Lorentzian metric.  
The vacuum Einstein equation in dimension d>2 is Ric(g)-(R(g)/2)g+Λg=0, with a specified cosmological constant Λ. For Λ=0 this is Ric(g)=0; the classical equation requires sufficient metric regularity, while a weak formulation specifies distributional curvature and its integrability.

Built on: Lorentzian metric; Ricci tensor; Scalar curvature.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SemiRiemannianFoundations §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (narrower).  
Status of the work: left out: specific to one paper.  
Needed by 4 papers (checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Einstein vacuum equation (Λ=0, classical interior and distributional characteristic trace)
- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Einstein vacuum equation (smooth four-dimensional interior, Λ=0)
- [Stefanos Aretakis, Stefan Czimek, Igor Rodnianski, *The characteristic gluing problem for the Einstein equations and applications*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0030): as Einstein vacuum equations (four-dimensional, Λ=0)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Vacuum Einstein equation (Ric(g)=0, zero cosmological constant, four dimensions)

### Weight measure of a varifold

Also: Mass measure of a varifold; Weight measure.  
The weight measure of a varifold V on G_k(M) is ||V||=π_#V under π(x,P)=x. Its mass in a region A is ||V||(A), and for an integral representation (S,θ) it equals θH^k restricted to S.

Built on: Varifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Varifolds §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (wider); [Varifolds §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (same).  
Needed by 4 papers (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Mass measure of a varifold (locally finite Euclidean n-varifolds)
- [Mikhail Karpukhin, Daniel Stern, *From Steklov to Laplace: free boundary minimal surfaces with many boundary components*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0041): as Area measure of an immersed surface (weight of the varifold of an immersion u (u_* of the induced area measure, with multiplicity), and the analogous pushforward of the induced boundary length measure)
- [Jason D. Lotay, Felix Schulze, Gábor Székelyhidi, *Ancient solutions and translators of Lagrangian mean curvature flow*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-023-00143-5): as Area measure (area measure of an immersed submanifold counted with sheets, and weight of an integral varifold)
- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Weight measure (Euclidean n-varifolds in R^{n+1})

### Weinstein manifold

Also: Weinstein structure.  
A Weinstein manifold is a Liouville manifold (X,λ) together with an exhausting Morse (or generalized Morse) function φ for which the Liouville vector field is gradient-like: dφ(Z)≥c(|Z|²+|dφ|²) for some complete metric and c>0, with nondegenerate local models at critical points.

Built on: Liouville manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §4.3.  
Needed by 4 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Weinstein manifold (Morse exhausting function)
- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Weinstein manifold (finite type: exhausting Morse function with finitely many critical points)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Weinstein manifold (Morse exhaustion; Weinstein deformations changing λ by df)
- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Weinstein manifold (finite type, Morse function)

### Whitney disk in Lagrangian Floer theory

Also: Whitney disk.  
A Whitney disk between intersection points x,y of two Lagrangian or totally real submanifolds is a disk map with two marked boundary points sent to x,y and its two boundary arcs on the prescribed submanifolds, considered up to relative homotopy when a disk class is meant. In a pointed Heegaard diagram the ambient space is a symmetric product and n_z is intersection with the basepoint divisor.

Built on: Heegaard diagram.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeegaardFloer §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [HeegaardFloer §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [HeegaardFloer §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer).  
Status of the work: planned for HeegaardFloer, after §6.5.  
Needed by 4 papers (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Whitney disk (Heegaard attaching tori, π₂(x,y) and basepoint multiplicities)
- [Ian Zemke, *The equivalence of lattice and Heegaard Floer homology*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0044): as Whitney disk (classes π₂(x,y) in Sym^g(Σ) between Heegaard tori, with domains and basepoint multiplicity n_w)
- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Whitney disc (Whitney discs in Sym^g Σ with boundary on T_α,T_β, classes π₂(x,y), n_z)
- [Nathan Dowlin, *A Spectral Sequence from Khovanov Homology to Knot Floer Homology*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1039): as Whitney disk (Heegaard attaching tori in Sym^r(Σ); classes π₂(x,y) and concatenation)

### Achronal set

A subset A of a time-oriented Lorentzian manifold is achronal if no timelike curve joins two of its points. Equivalently A∩I⁺(A) is empty, which also excludes timelike loops through A.

Built on: Causal future; Spacetime.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [LorentzianGeometry §7.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 3 papers (checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Achronal set (marginally outer trapped tube)
- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Achronal set (Cauchy horizon)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Achronal set (general)

### Adapted almost complex structure on a symplectization

Also: Cylindrical almost complex structure; Symplectization-admissible almost complex structure; Adapted almost complex structure; Admissible almost complex structure on a symplectization; Admissible almost complex structure.  
For a contact form α on Y, an almost complex structure J on R×Y is adapted (cylindrical) if it is invariant under R-translation, sends ∂_s to the Reeb vector field R_α, preserves ξ=ker α and is compatible with dα on ξ (dα(v,Jv)>0). For a stable Hamiltonian structure (λ,ω) one requires the same with the associated Reeb field, ker λ in place of ξ and compatibility with ω on ker λ.

Built on: Stable Hamiltonian structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeegaardFloer §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (same); [SymplecticFieldTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory) (narrower); [HeegaardFloer §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower).  
Needed by 3 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Adapted almost complex structure (contact symplectizations and page mapping tori with a stable Hamiltonian structure)
- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Admissible almost complex structure (mapping tori of area-preserving surface maps)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Adapted almost complex structure (contact symplectizations and the Heegaard Floer product ℝ×[0,1]×Σ with holomorphic projection to the strip)

### Alexander grading

Also: Alexander filtration; a-grading.  
For a doubly pointed Heegaard diagram of a knot, the Alexander grading A on intersection generators is the integer function with A(x)−A(y)=n_z(φ)−n_w(φ) for every Whitney disk φ from x to y, normalized so that knot Floer homology is symmetric under A↦−A. On the full knot complex it is a filtration.

Built on: Heegaard diagram; Domain of a Whitney polygon; Alexander polynomial.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeegaardFloer §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (wider); [CombinatorialHeegaardFloer §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer) (narrower); [CombinatorialHeegaardFloer §Gradings](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer) (narrower).  
Needed by 3 papers (not checked):

- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Alexander grading (knots in S³; on grids A=(M_O−M_X−(n−1))/2)
- [Irving Dai, Sungkyung Kang, Abhishek Mallick, JungHwan Park, Matthew Stoffregen, *The \((2,1)\)-cable of the figure-eight knot is not smoothly slice*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01286-w): as Maslov and Alexander gradings (Alexander grading together with the Maslov grading M and δ=A−M on CFK-hat)
- [Nathan Dowlin, *A Spectral Sequence from Khovanov Homology to Knot Floer Homology*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1039): as Alexander grading (single collapsed grading, relative version only)

### Ancient solution

A solution of an evolution equation is ancient if its time interval contains every t<T for some finite T. The definition does not require the terminal time to be maximal; an extinction-time normalization is additional data.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [Poincare3D §4.1. Connected ancient κ-solutions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Poincare3D) (narrower).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 3 papers (not checked):

- [Sigurd Angenent, Panagiota Daskalopoulos, Natasa Sesum, *Uniqueness of two-convex closed ancient solutions to the mean curvature flow*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.2): as Ancient solution (smooth mean curvature flow)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Ancient solution (ancient integral unit-regular Brakke flows and smooth MCF; eternal flows included)
- [Jason D. Lotay, Felix Schulze, Gábor Székelyhidi, *Ancient solutions and translators of Lagrangian mean curvature flow*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-023-00143-5): as Ancient solution (smooth or integral Brakke mean curvature flows on (−∞,0))

### Arc basis

Also: Basis of arcs; Cut system of arcs.  
For a compact oriented surface S of genus g with r≥1 boundary components, an arc basis is a family of 2g+r−1 pairwise disjoint properly embedded arcs such that cutting S along them yields a single disc. Small push-offs of the arcs moved along ∂S in the direction of its orientation, together with images under the monodromy, give the Heegaard diagram of an open book used for the contact class.

Built on: Open book decomposition.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SurfaceTopology, after Layer 9.  
Needed by 3 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Arc basis (one boundary component, 2g arcs with boundary-directed push-offs)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Arc basis (one boundary circle, 2g arcs (cut polygon an 8g-gon); h-images transverse)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Arc basis (genus-g page with one boundary component)

### Area radius

Also: Areal radius.  
For a closed n-dimensional Riemannian manifold with n≥1 and volume A, define its area radius by r=(A/vol(S^n))^(1/n), using the unit round n-sphere. For a spacelike two-sphere with its induced Riemannian metric this is r=√(A/(4π)), without any roundness assumption.

Built on: Induced metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DifferentialGeometry, after §12.4.  
Needed by 3 papers (checked and corrected):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Area radius (arbitrary spacelike two-sphere)
- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Areal radius (spherical symmetry with r(u,0)=-u)
- [Michael Eichmair, Thomas Koerber, Jan Metzger, Felix Schulze, *Huisken–Yau-type uniqueness for area-constrained Willmore spheres*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0045): as Area radius (closed surfaces in Riemannian 3-manifolds, λ(Σ)=√(|Σ|/4π))

### Arithmetic genus of a nodal curve

For a connected complete nodal curve C, its arithmetic genus is p_a(C)=1-χ(O_C). Equivalently it is the sum of the genera of the normalized components plus the first Betti number of the dual graph; this formula also defines it for nodal Riemann surfaces.

Built on: Genus of a surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexCurveModuli §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexCurveModuli) (narrower); [StableReduction §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (same).  
Needed by 3 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Arithmetic genus of a nodal curve (connected domains of stable pseudoholomorphic maps)
- [Aleksander Doan, Eleny--Nicoleta Ionel, Thomas Walpuski, *The Gopakumar–Vafa finiteness conjecture*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.1): as Arithmetic genus (domains of stable maps: sum of normalization genera plus b₁ of the dual graph)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Genus (g=½b₁ for smooth closed oriented surfaces and the dual-graph formula for connected nodal curves)

### Asymptotically flat initial data set

Also: Asymptotically flat initial data; Strongly asymptotically flat initial data; One-ended asymptotically flat data.  
A three-dimensional initial data set (Σ,g,k) is asymptotically flat with one end if outside a compact set Σ is diffeomorphic to R³ minus a ball and in these coordinates g_ij−δ_ij=O(|x|^(−q)) and k_ij=O(|x|^(−q−1)) with corresponding decay of derivatives up to a specified order, for a specified rate q. Strong asymptotic flatness (Christodoulou–Klainerman) requires g_ij=(1+2M/|x|)δ_ij+O(|x|^(−3/2)) and k_ij=O(|x|^(−5/2)) with derivatives.

Built on: Vacuum Einstein constraint datum.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [PositiveMass §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveMass) (narrower); [PositiveMass §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveMass) (narrower).  
Needed by 3 papers (not checked):

- [Stefanos Aretakis, Stefan Czimek, Igor Rodnianski, *The characteristic gluing problem for the Einstein equations and applications*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0030): as Asymptotically flat initial data (q=1 with derivatives to a large order); Strongly asymptotically flat initial data (strong decay with mass M≥0)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Asymptotic flatness (unspecified decay rate q, weighted C^l or Sobolev variants, possibly several ends)
- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Asymptotically flat end (time-symmetric (k=0) Riemannian ends in dimension n≥3, decay q>(n−2)/2 with integrable scalar curvature)

### Betti number

Also: Betti number with field coefficients; Reduced Betti number; Relative Betti number.  
For a space X and field F, the i-th Betti number is b_i(X;F)=dim_F H_i(X;F). Reduced Betti numbers use reduced homology, relative Betti numbers of a pair (X,A) use relative homology, and the Betti numbers of a group G are those of a classifying space BG.

Built on: Relative homology.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MorseTheory §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseTheory) (narrower); [MorseNovikov §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseNovikov) (narrower); [TopologicalDataAnalysis §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalDataAnalysis) (narrower).  
Needed by 3 papers (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Betti number with field coefficients (spaces, groups and pairs, arbitrary field coefficients)
- [Ian Zemke, *The equivalence of lattice and Heegaard Floer homology*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0044): as First Betti number (first Betti number of a closed 3-manifold; rational homology spheres have b₁=0)
- [Sungkyung Kang, JungHwan Park, Masaki Taniguchi, *Exotic Dehn twists and homotopy coherent group actions*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01378-1): as Betti number (rational coefficients, b₁ of 4-manifolds)

### Bumpy metric

A Riemannian metric is bumpy for minimal hypersurfaces if every closed immersed minimal hypersurface has no nonzero normal Jacobi field. This quantifies over immersed multiple covers as well as embeddings, with the Jacobi operator acting on normal sections.

Built on: Jacobi field on a minimal hypersurface; Minimal hypersurface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: being added to MinimalSurfaces (§6.3a) in [pull request #6212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6212) (open).  
Needed by 3 papers (checked):

- [Otis Chodosh, Christos Mantoulidis, *Minimal surfaces and the Allen–Cahn equation on 3-manifolds: index, multiplicity, and curvature estimates*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.4): as Bumpy metric (closed ambient Riemannian manifolds)
- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Bumpy metric (closed ambient Riemannian manifolds)
- [Yangyang Li, Zhihan Wang, *Minimal hypersurfaces for generic metrics in dimension 8*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01333-0): as Bumpy metric (closed immersed minimal hypersurfaces including finite covers)

### Canonical orientation of a Cauchy–Riemann operator

For a real Cauchy–Riemann operator D on a complex bundle over a closed Riemann surface, its real determinant line is Λ^max_R ker D⊗(Λ^max_R coker D)*. Its canonical orientation is transported from the complex orientation of a complex-linear operator through the affine space of operators with the same symbol.

Built on: Real Cauchy–Riemann operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same).  
Needed by 3 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Canonical orientation of a Cauchy–Riemann operator (closed and nodal curve deformation operators)
- [Tobias Ekholm, Vivek Shende, *Skeins on branes*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.30): as Orientation of the moduli space of curves with Lagrangian boundary (determinant-line orientation for Lagrangian boundary from an orientation and spin structure on L; signs w(u) of rigid curves)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Sign of a rigid curve (sign ±1 of an invertible normal operator: canonical orientation of det D compared with det(0)⊗det(0)*=R)

### Causal future

Also: Causal future set.  
For a subset A of a spacetime, J⁺(A) consists of A and the endpoints of future-directed causal curves starting in A; I⁺(A) uses timelike curves. Past sets reverse the time direction, and a causal diamond is J⁺(p)∩J⁻(q).

Built on: Causal curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LorentzianGeometry §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same).  
Needed by 3 papers (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Causal future (smooth vacuum spacetime)
- [Peter Hintz, *Horizons of some asymptotically stationary space-times*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0058): as Causal past (causal past J⁻(S), including sets S in the conformal boundary (future null infinity) reached by curves tending to S)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Causal past (causal past J⁻ of a set, reflexive convention; J⁻(ℐ⁺) replaced operationally by J⁻(M_ext))

### Characteristic initial datum

Also: Characteristic initial data.  
For a hyperbolic system, characteristic initial data prescribe the allowed fields on one or more characteristic hypersurfaces, satisfying all constraints intrinsic to those hypersurfaces. At their intersections the prescribed data must agree and obey the relevant compatibility conditions; gauge choices specify which components are freely prescribed.

Built on: Null hypersurface.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CompressibleEulerEquationsPartII §3.5 The Goursat problem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquationsPartII) (narrower); [CompressibleEulerEquationsPartII §3.2 Characteristic data sets and compatibility](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquationsPartII) (narrower).  
Status of the work: planned for LorentzianGeometry, after §4.4.  
Needed by 3 papers (not checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Characteristic initial data (metric and massless scalar on two transverse null hypersurfaces)
- [Yannis Angelopoulos, Christoph Kehle, Ryan Unger, *Nonlinear stability of extremal Reissner–Nordström black holes in spherical symmetry*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10017): as Bifurcate characteristic initial data set (spherically symmetric Einstein–Maxwell–scalar data (r,Ω²,φ,e) on a bifurcate pair of null segments, with Raychaudhuri constraints)
- [Stefanos Aretakis, Stefan Czimek, Igor Rodnianski, *The characteristic gluing problem for the Einstein equations and applications*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0030): as Characteristic initial data (vacuum Einstein data on a null hypersurface: seed (Ω, conformal class) plus initial-sphere data solving the null constraints)

### Compact factor of a semisimple Lie group

Also: Compact factor; Compact simple factor; Semisimple Lie group without compact factors; Lie group without compact factors; Semisimple Lie group of noncompact type; No compact factors.  
The Lie algebra of a connected semisimple Lie group G is the direct sum of its simple ideals g=g₁⊕…⊕g_r. A compact factor is a simple ideal of compact type (negative-definite Killing form), or the corresponding connected normal subgroup of G, which is compact; G has no compact factors if no g_i is of compact type.

Built on: Semisimple Lie group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealSemisimpleLieGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (same); [RealSemisimpleLieGroups §The symmetric space](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Needed by 3 papers (not checked):

- [Jeremy Kahn, François Labourie, Shahar Mozes, *Surface groups in uniform lattices of some semi-simple groups*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a2): as Compact factor (nontrivial compact simple factor; the theorems assume none occur)
- [Enrico Leuzinger and Robert Young, *Filling functions of arithmetic groups*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.2): as Lie group without compact factors (connected semisimple groups attached to noncompact symmetric spaces)
- [Zhenqi Wang, *Local rigidity of weak or no hyperbolicity algebraic actions*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1058): as Compact factor of a semisimple Lie group (connected semisimple with finite centre)

### Compact operator on a Hilbert C*-module

Also: Generalized compact operator; K_A(E); A-compact operator; Compact Hilbert-module operator; Compact module operator; Hilbert-module compact operator.  
For Hilbert A-modules E and F, K_A(E,F) is the operator-norm closure of the span of the rank-one operators θ_{x,y}:z↦x⟨y,z⟩ (x∈F, y∈E). K_A(E) is a closed two-sided ideal of L_A(E); its elements need not be compact as Banach-space operators when A is infinite-dimensional.

Built on: Adjointable operator; Hilbert C*-module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HilbertModules §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModules) (same); [HilbertModules §Operators](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModules) (same).  
Needed by 3 papers (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Compact Hilbert module operator (general)
- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as Compact module operator (general)
- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Compact-operator algebra (B=C and E=F a separable infinite-dimensional Hilbert space: the C*-algebra K of compact operators); Compact endomorphism of a Hilbert module (E=F: compact endomorphisms K_B(E))

### Contact structure supported by an open book

Also: Supported contact structure; Adapted contact form; Contact form supported by an open book; Giroux compatibility.  
A positive contact form λ on a closed oriented three-manifold is supported by (adapted to) an open book decomposition if λ is positive on the oriented binding and dλ is a positive area form on the interior of every page; a cooriented contact structure is supported if it is the kernel of such a form. Equivalently the Reeb field is positively transverse to the pages and tangent to the binding; supported contact structures exist and are unique up to isotopy.

Built on: Open book decomposition; Reeb vector field.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §3.4.  
Needed by 3 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Contact form supported by an open book (contact forms adapted to (S,h))
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Supported contact structure (contact structures supported by (S,h))
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Supported contact structure (positive cooriented contact structures on closed 3-manifolds, ξ_(S,h))

### Convergence of Brakke flows

Also: Brakke convergence; Weak convergence of Brakke flows; Brakke flow convergence.  
A sequence of integral Brakke flows (μ^i_t) converges to (μ_t) if μ^i_t→μ_t weakly as Radon measures for every t, and for almost every t some subsequence (depending on t) of the associated integral varifolds converges as varifolds to the varifold associated with μ_t. Brakke's compactness theorem provides such subsequential limits under local mass bounds.

Built on: Brakke flow; Varifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 3 papers (not checked):

- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Brakke convergence (integral Brakke flows, with representative and exceptional-time conventions delegated to the paper's source)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Convergence of Brakke flows (weak convergence at every time, varifold convergence along t-dependent subsequences for a.e. t)
- [Jason D. Lotay, Felix Schulze, Gábor Székelyhidi, *Ancient solutions and translators of Lagrangian mean curvature flow*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-023-00143-5): as Brakke flow convergence (blow-downs and approximating sequences of local flows on expanding domains)

### Covariant derivative of a tensor field

A tangent-bundle connection induces connections on all tensor bundles by the Leibniz rule and compatibility with contractions; for a covariant tensor T, (∇_X T)(Y₁,…,Y_r)=X(T(Y₁,…,Y_r))−Σ_j T(Y₁,…,∇_X Y_j,…,Y_r). For a smooth subbundle S with a specified smooth projection π onto S, its projected connection is ∇^S_X s=π(∇_X s), with the corresponding induced connection on tensors of S. In the metric setting orthogonal projection supplies this choice when S is nondegenerate, as for spacelike sphere cuts.

Built on: Levi-Civita connection.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SmoothBundlesConnections §B3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (wider).  
Status of the work: planned for LorentzianGeometry, after §4.4.  
Needed by 3 papers (checked and corrected):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Covariant derivative of a tensor field (angular tensors and projected null derivatives on sphere cuts)
- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Covariant derivative of a tensor field (angular tensors and projected null derivatives on sphere cuts)
- [Gao Chen, Jeff Viaclovsky, Ruobing Zhang, *Torelli-type theorems for gravitational instantons with quadratic volume growth*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0020): as Covariant derivative of a tensor field (Levi-Civita connection on symmetric 2-tensors and 2-forms, iterated ∇^k and metric-induced pointwise norm)

### Dehn surgery

Also: Integral Dehn surgery; Integer surgery.  
Dehn surgery on a link in an oriented three-manifold removes tubular solid-torus neighborhoods and glues solid tori back so that each new meridian maps to a specified primitive slope on the boundary torus. An integral framing relative to a chosen longitude λ gives slope λ+nμ, where μ is the meridian and n is the framing integer.

Built on: Link framing.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same).  
Needed by 3 papers (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Integral Dehn surgery (integrally framed links in S³, preferred zero-linking longitudes)
- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Dehn filling (Dehn filling of selected torus cusps of a hyperbolic 3-manifold after cusp truncation, along unoriented slopes; partial or empty selections)
- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Dehn filling (Dehn filling M(α) of a 3-manifold with torus boundary along a slope α; nontrivial means non-meridional)

### Density of a measure

Also: m-dimensional density; Upper density Θ^{*m}(μ,x); Lower density Θ_*^m(μ,x).  
For a measure μ on R^n (or a metric space), a point x and m≥0, the upper and lower m-dimensional densities are Θ^{*m}(μ,x)=limsup_{r→0+}μ(B(x,r))/(α(m)r^m) and Θ_*^m(μ,x)=liminf_{r→0+}μ(B(x,r))/(α(m)r^m), where α(m) is the Lebesgue measure of the unit ball of R^m; Θ^m(μ,x) is their common value when they agree. For a set A one takes μ=H^m⌞A.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Varifolds §Balls and densities](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (same).  
Needed by 3 papers (not checked):

- [Ulrich Menne, Christian Scharrer, *A priori bounds for geodesic diameter. Part III. A Sobolev–Poincaré inequality and applications to a variety of geometric variational problems*, Duke Mathematical Journal 175 (2026), no. 9](https://doi.org/10.1215/00127094-2025-0051): as Density of a measure (Radon measures on R^n, in particular varifold weights)
- [Jonas Hirsch, Luca Spolaor, *Dimension of the singular set for 2-valued stationary Lipschitz graphs*, Duke Mathematical Journal 175 (2026), no. 8](https://doi.org/10.1215/00127094-2025-0060): as Density of a varifold (varifolds and currents of graphs of 2-valued functions, densities 1 and 2)
- [Camillo De Lellis, Stefano Nardulli, Simone Steinbrüchel, *An Allard-type boundary regularity theorem for \(2d\) minimizing currents at smooth curves with arbitrary multiplicity*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00144-y): as Density of a current (2-dimensional density of the mass measure of an area-minimizing current, at boundary points (e.g. Q/2))

### Dirichlet energy

Also: Energy of a map; Energy density; e(u); Dirichlet energy of a map.  
For a W^{1,2} (or smooth) map u:(M,g)→(N,h) the energy density is |du|²_{g,h}=Σ_ih(du(e_i),du(e_i)) for a g-orthonormal frame (e_i), and the Dirichlet energy is E(u)=½∫_M|du|²dv_g. Many sources (Eells–Sampson) put the factor ½ into the density, e(u)=½|du|².

Built on: Sobolev space of maps into a manifold; Pointwise norm of a tensor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HeegaardFloer §4.6c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower); [Surfaces §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/Surfaces) (narrower).  
Status of the work: planned for SobolevMapsBetweenManifolds, after §5.4.  
Needed by 3 papers (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Dirichlet energy (E(u)=½∫|du|² on Sobolev maps); Energy density (e(u)=|du|² without the factor ½)
- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Dirichlet energy (maps between surfaces, locally finite energy on noncompact domains)
- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Dirichlet energy (ρ-equivariant maps from the universal cover of a closed Riemann surface; invariant density integrated over the quotient)

### ECH U-map

Also: U-map; U map in embedded contact homology; U_ECH.  
For a generic point z of ℝ×M not on a trivial cylinder, U_z:ECC(M,λ,J)→ECC(M,λ,J) counts ECH-index-two J-holomorphic currents from α to β passing through z, with no further quotient by translation. It is a chain map of degree −2 whose action on ECH is independent of z within a component of M and of the other choices.

Built on: Embedded contact homology; ECH index; Pseudoholomorphic current.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap EmbeddedContactHomologyDictionary (in preparation).  
Needed by 3 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Embedded contact homology U-map (mod-two counts)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as U-map (point (0,z) away from closed orbits, degree −2, used for hat ECH)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as ECH U-map (degree −2 chain map on the class-A complex)

### Elliptic surface

Also: Elliptic fibration; Relatively minimal elliptic surface.  
An elliptic surface is a compact complex surface X with a proper surjective holomorphic map π:X→C onto a compact Riemann surface whose general fibre is a smooth connected curve of genus one; singular and multiple fibres are allowed. It is relatively minimal if no fibre contains a smooth rational curve of self-intersection −1.

Built on: Genus of a surface.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [NeronModelsAndSemistableAbelianVarietiesPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (narrower); [NeronModelsAndSemistableAbelianVarietiesPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarietiesPartII) (narrower).  
Needed by 3 papers (not checked):

- [David Baraglia, Hokuto Konno, *Irreducible 4-manifolds can admit exotic diffeomorphisms*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0040): as Elliptic surface (relatively minimal, over a compact complex curve)
- [Gao Chen, Jeff Viaclovsky, Ruobing Zhang, *Torelli-type theorems for gravitational instantons with quadratic volume growth*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0020): as Elliptic surface (elliptic K3 surfaces over P¹)
- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Relatively minimal elliptic fibration (relatively minimal elliptic fibrations over ℂP¹ with connected fibres; singular fibres allowed)

### Embedded contact homology

Also: ECH; Embedded contact chain complex; ECC; Hat embedded contact homology; ECH chain complex.  
For a closed oriented three-manifold with nondegenerate contact form λ and generic admissible J on ℝ×M, ECC(M,λ,J) is the free F₂-module on admissible orbit sets, with ⟨∂α,β⟩ the count of ECH-index-one J-holomorphic currents from α to β modulo ℝ-translation; its homology ECH(M,ξ) depends only on ξ=ker λ and splits over H₁(M). The hat version is the homology of the mapping cone of the U-map on ECC.

Built on: Orbit set; ECH index; Pseudoholomorphic current; Admissible almost complex structure on a symplectization; Nondegenerate periodic orbit; ECH U-map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap EmbeddedContactHomologyDictionary (in preparation).  
Needed by 3 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Embedded contact chain complex (chain complex, summed over all orbit homology classes, F₂); Embedded contact homology (homology ECH(M,ξ), all classes)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Embedded contact chain complex (chain complex, with a negative Morse–Bott boundary-torus variant (e any multiplicity, h_b at most once)); Hat embedded contact homology (hat version: mapping cone of U, summed over homology classes)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Embedded contact homology (F₂ coefficients, positive nondegenerate α, independence via Taubes); Embedded contact chain complex (F₂ coefficients, fixed class A)

### Euler characteristic

Also: Euler characteristic of a finite CW complex; χ(Y).  
For a finite CW complex, the Euler characteristic is the alternating sum of its numbers of cells in each dimension. Equivalently it is the alternating sum of the dimensions of rational homology when these are finite and vanish outside finitely many degrees.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [KhovanovHomology §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KhovanovHomology) (narrower); [AlgebraicTopology §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology).  
Status of the work: defined in AlgebraicTopology §7.1.  
Needed by 3 papers (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Euler characteristic (compact smooth four-manifolds)
- [Tobias Ekholm, Vivek Shende, *Skeins on branes*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.30): as Euler characteristic of a compact surface (compact, possibly disconnected surfaces with boundary)
- [Andrei Jaikin-Zapirain, Marco Linton, *On the coherence of one-relator groups and their group algebras*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.4): as Euler characteristic (finite 2-complexes)

### Euler class of an orbifold vector bundle

Also: Orbifold Euler class.  
For an oriented rank-r real orbifold vector bundle, its Euler class is the pullback of its Thom class by the zero section in orbifold cohomology. Rational coefficients permit the usual pairing with orbifold or virtual fundamental cycles, incorporating inverse stabilizer orders in integration.

Built on: Orbifold vector bundle; Virtual fundamental cycle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Orbifolds §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (same).  
Needed by 3 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Orbifold Euler class (oriented obstruction orbibundle paired with a virtual cycle)
- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Orbifold degree (rational degree of a complex orbifold line bundle over a closed 2-orbifold: the Euler class paired with the orbifold fundamental class, deg N=e(|N|)+Σβ_i/α_i)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Euler class (oriented real bundles over manifolds (Thom class pulled back by the zero section), rational orbifold cohomology for orbibundles)

### Finite total extrinsic curvature

Also: Finite total curvature.  
A smooth immersed surface has finite total extrinsic curvature if ∫|II|²dA is finite. For a minimal surface in hyperbolic three-space this equals twice ∫|K+1|dA, so finiteness is equivalent to finiteness of the squared principal-curvature integral.

Built on: Mean curvature; Minimal surface; Second fundamental form.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MinimalSurfaces §Layer 9 (MS9)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (narrower); [MinimalSurfaces §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (narrower).  
Needed by 3 papers (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Finite total curvature (minimal surfaces in hyperbolic space, including higher codimension)
- [Otis Chodosh, Chao Li, *Stable minimal hypersurfaces in $\mathbf{R}^4$*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a1): as Total curvature (scale-invariant ∫|A|^n for n-dimensional hypersurfaces, n=3)
- [Otis Chodosh, Chao Li, Paul Minter, Douglas Stryker, *Stable minimal hypersurfaces in $\mathbf {R}^5$*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.5): as Finite total curvature (four-dimensional minimal immersions, ∫_M|A|^4dμ<∞)

### Flag complex

Also: Clique complex; Flag simplicial complex; Flag completion of a graph.  
A simplicial complex is a flag complex if every finite set of pairwise adjacent vertices spans a simplex. It is then the clique complex of its 1-skeleton.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConnectedLayerFamilies §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConnectedLayerFamilies).  
Status of the work: planned for GeometricTopology, after §11.1.  
Needed by 3 papers (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Flag complex (general)
- [Thomas Haettel, Jingyin Huang, *New Garside structures and applications to Artin groups*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0062): as Flag complex (flag completions of graphs and flag complexes)
- [Zachary Munro, *Random groups are not n-cubulated*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0031): as Flag simplicial complex (vertex links of cube complexes)

### Flat cylinder

Also: Cylinder in a flat surface; Euclidean cylinder; Cylinder in a half-translation surface; Maximal cylinder; Ring domain of closed trajectories; Cylinder of a quadratic differential; Characteristic ring domain.  
A flat cylinder is the Euclidean surface (R/cZ)×(0,h) of circumference c and height h. In a translation or half-translation surface a cylinder is an isometrically embedded flat cylinder foliated by parallel closed geodesics; a maximal cylinder has boundary made of saddle connections, and its modulus is h/c.

Built on: Half-translation surface; Saddle connection.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ComplexCurveModuli §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexCurveModuli).  
Status of the work: being added to MathematicalBilliards (§10.10) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 3 papers (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Flat cylinder (horizontal core curves)
- [Fabian Haiden, *3-d Calabi–Yau categories for Teichmüller theory*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0016): as Flat cylinder (with class in the charge lattice, counted once per cylinder)
- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Flat cylinder (holomorphic differentials)

### Flux homomorphism

Also: Symplectic flux; Flux; Flux of a symplectomorphism; Zero-flux condition.  
For a symplectic isotopy (ψ_t) from the identity of (M,ω), generated by X_t, Flux(ψ)=[∫_0^1ι_{X_t}ω dt]∈H¹(M;R); it depends only on the homotopy class of the path and defines a homomorphism from the universal cover of Symp_0(M). For a single symplectomorphism h of a surface one also uses the map on ker(h_*−1)⊂H₁(S;Z), [ζ]↦∫_Dω for a 2-chain D with ∂D=ζ−h(ζ).

Built on: Integral of a differential form.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [HamiltonianReduction §R1a.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction) (narrower); [HamiltonianReduction §R1a.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction) (narrower).  
Needed by 3 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Symplectic flux (single-map flux of a page symplectomorphism on ker(h_*−1))
- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Flux of a symplectic isotopy (isotopy flux ∫₀¹[ι_{X_t}ω]dt∈H¹(M;R) with sign ω(·,X_α)=α; reduction of ϕ∈Symp₀ to a time-one map ϕ¹_α up to Hamiltonian isotopy)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Flux (single area-preserving map of a bordered surface, on ker(h_*−id); zero flux required)

### Fredholm regular pseudoholomorphic curve

Also: Fredholm regular curve; Regular pseudoholomorphic curve.  
A pseudoholomorphic curve is Fredholm regular for an unparametrized moduli problem if the full linearized equation, including permitted variations of the domain complex structure and modulo reparametrizations, is surjective. For closed nonconstant curves this is expressed by surjectivity of the normal Cauchy–Riemann operator on the corresponding Sobolev completions.

Built on: Moduli space of pseudoholomorphic curves; Normal Cauchy–Riemann operator; Sobolev space of sections.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §2.24](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same); [AnalyticStableMaps §2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower).  
Needed by 3 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Fredholm regular curve (closed curves with varying domain complex structure)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology III: from hat to plus*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00147-9): as Regular holomorphic curve (punctured curves and multisections with asymptotic and Lagrangian boundary conditions)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Rigid pseudoholomorphic curve (rigid curves: embedded, index zero, normal operator injective (hence bijective))

### Gaussian density of a Brakke flow

Also: Gaussian density; Huisken density.  
For a Brakke flow (μ_t) in R^N and a spacetime point X=(x,t), Θ(X,r)=F_(x,r²)(μ_(t−r²)) is the Gaussian area of the slice at time t−r² with centre x and scale r². By Huisken's monotonicity formula (a theorem) Θ(X,r) is monotone in r, and the Gaussian density is Θ(X)=lim_(r↓0)Θ(X,r).

Built on: Gaussian area; Brakke flow.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RiemannianGeometry §R4.9.6b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 3 papers (not checked):

- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data II*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2024-0080): as Gaussian density (Brakke flows in R^(n+1))
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Gaussian density (Brakke flows in R^(n+1); also the density at minus infinity of ancient flows (r→∞))
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0034): as Gaussian density (integral Brakke flows)

### Geodesic lamination

A geodesic lamination on a complete hyperbolic surface is a closed subset that is a disjoint union of complete simple geodesics, its leaves. Equivalently, its lift to H is a Γ-invariant closed family of pairwise noncrossing complete geodesics, each determined by its two ideal endpoints.

Built on: Hyperbolic Riemann surface.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TeichmullerGeometry §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry).  
Status of the work: planned for TeichmullerGeometry, after §7.1.  
Needed by 3 papers (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Geodesic lamination (possibly infinite-type hyperbolic surfaces)
- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Geodesic lamination (closed hyperbolic surfaces)
- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Geodesic lamination (closed hyperbolic surfaces, Hausdorff topology)

### Grassmannian

Also: Grassmann manifold; Gr_k(V); Real Grassmann manifold; real analytic structure on Gr(l,d)(R); X_l(R).  
For a real vector space V of dimension n and 0≤k≤n, the Grassmannian Gr_k(V) is the set of k-dimensional linear subspaces, a compact smooth manifold of dimension k(n−k) with charts given by graphs of linear maps E→E′ into a complement E′ of E. It carries the tautological rank-k bundle with fibre E over E.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [TopologicalKTheory §T1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalKTheory) (same); [Varifolds §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (narrower).  
Needed by 3 papers (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Grassmannian (real Grassmannians of a finite-dimensional Euclidean space)
- [Omar Mohsen, *Tangent groupoid and tangent cones in sub-Riemannian geometry*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0013): as Grassmannian (subspaces of fixed codimension dim M in a finite-dimensional graded Lie algebra; convergence of subspaces)
- [Nicolas de Saxcé, *Rational approximations to linear subspaces*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.2): as Smooth manifold structure on the real Grassmannian (real analytic structure; also as P\SL_d(R))

### Grid diagram

Also: Toroidal grid diagram.  
A toroidal grid diagram specifies an oriented link by O and X markings, horizontal O-to-X segments, and vertical X-to-O segments crossing above horizontal ones. In the free-marking variant there is one O in each row and column, at most one X in each, no doubly marked square, and each X-less row and X-less column meet at a free O whose segments are omitted.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [CombinatorialHeegaardFloer §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer) (narrower); [CombinatorialHeegaardFloer §Introduction; 3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer) (narrower).  
Status of the work: planned for CombinatorialHeegaardFloer, after §2.1.  
Needed by 3 papers (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Grid diagram (grid diagrams with at least one free O)
- [Irving Dai, Sungkyung Kang, Abhishek Mallick, JungHwan Park, Matthew Stoffregen, *The \((2,1)\)-cable of the figure-eight knot is not smoothly slice*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01286-w): as Grid diagram of a knot (knot grids with one X and one O in each row and column)
- [Mark Brittenham, Susan Hermiller, *Unknotting number is not additive under connected sum*, Annals of Mathematics 204 (2026), no. 2](https://doi.org/10.4007/annals.2026.204.2.7): as Link of a grid diagram (ordinary grid diagrams and the link in S^3 they present; Cromwell's grid-move theorem is a theorem, not part of the definition)

### Gromov–Witten invariant

Also: GW invariant.  
For a smooth projective complex variety X, the rational descendant Gromov–Witten invariant is the degree of the product of the evaluation pullbacks and cotangent-line powers against the standard stable-map virtual fundamental class on M̄_{g,n}(X,β), and is zero unless degrees match its virtual dimension. For a closed symplectic target, use the corresponding compactified moduli of stable pseudoholomorphic maps and its symplectic virtual class. A reduced or otherwise modified obstruction theory defines a different invariant and must be specified.

Built on: Virtual fundamental cycle; Stable nodal pseudoholomorphic map; Gromov compactification.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [GromovWittenTheory §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (same); [GromovWittenTheory §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (wider).  
Status of the work: defined in GromovWittenTheory §2.2.  
Needed by 3 papers (checked and corrected):

- [Aleksander Doan, Eleny--Nicoleta Ionel, Thomas Walpuski, *The Gopakumar–Vafa finiteness conjecture*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.1): as Gromov–Witten invariant (unmarked, no insertions, Calabi–Yau classes in dimension six, rational values)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Gromov–Witten invariant (symplectic Calabi–Yau threefolds, no markings, connected domains, nonzero A)
- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Genus-zero Gromov–Witten invariant (genus zero, k-pointed (mainly three-point), monotone M, pseudocycle definition)

### Handle attachment

An n-dimensional k-handle is D^k×D^(n-k), attached to the boundary of an n-manifold along a framed embedding S^(k-1)×D^(n-k). The resulting manifold is smoothed along the corners, and the attaching framing is part of the data.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [MorseTheory §Layer 2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseTheory) (narrower).  
Needed by 3 papers (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Handle attachment (one-, two- and three-handles in four-dimensional cobordisms)
- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Smooth handle attachment (smooth handles in dimension 4 and handle decompositions)
- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Handle attachment (a 3-handle attached to a 4-manifold along a framed 2-sphere in its boundary)

### Holonomy representation of a flat connection

Also: Holonomy representation; Monodromy representation; Monodromy representation of a flat connection; Monodromy of a local system.  
For a flat connection on a principal H-bundle (or a vector bundle) over a connected manifold X, with a basepoint x₀ and a chosen point of the fibre over it, parallel transport around based loops depends only on their based homotopy classes and defines a homomorphism π₁(X,x₀)→H. Changing the chosen point conjugates it, so its conjugacy class is well defined. This inverts the flat associated bundle construction.

Built on: Connection on a principal bundle; Flat connection; Flat associated vector bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothBundlesConnections §B5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (same); [SmoothBundlesConnections §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (same).  
Needed by 3 papers (not checked):

- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Holonomy representation (flat connections over a closed surface, representation π₁(S)→G)
- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Special Kähler monodromy (linear monodromy in SL(2,R) of the special Kähler flat connection, read off from continuation of special coordinates (z,w))
- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as Riemann–Hilbert correspondence (holonomy map sending (A,φ) to the conjugacy class of the holonomy of the flat SL(2,C) connection A+iφ; that it is a homeomorphism onto the character variety is the Donaldson–Corlette theorem)

### Horosphere

Also: Horosphere in hyperbolic space.  
A horosphere in H^n is the boundary of a horoball, a level set of a Busemann function; with its induced metric it is isometric to Euclidean R^(n−1). In the upper half-space model it is a horizontal hyperplane or a Euclidean sphere tangent to the boundary with the tangency point removed.

Built on: Horoball.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [BallQuotientsAndComplexHyperbolicLattices §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (narrower); [FuchsianOrbifolds §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifolds) (narrower).  
Needed by 3 papers (not checked):

- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Horosphere (horospheres in H³)
- [Alexander B. Goncharov, Zhe Sun, *Exponential volumes of moduli spaces of hyperbolic surfaces*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01434-4): as Horocycle (horocycles in H² and their images (horoarcs) at cusps of hyperbolic surfaces)
- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Horosphere (H³; H(z,ρ)={x:ν_x(z)=ρ(z)} selects the horosphere at z determined by a conformal metric ρ)

### Hyperbolic length function

Also: Hyperbolic length; Geodesic length function.  
For a hyperbolic surface X and a free homotopy class α of essential closed curves, ℓ_X(α) is the length of the unique closed geodesic in α. It extends by homogeneity and continuity to measured laminations (ℓ_X(λ) integrates arclength against the transverse measure), and on surfaces with geodesic boundary an essential arc class has the length of its unique geodesic representative orthogonal to the boundary; for marked surfaces these are functions on Teichmüller space.

Built on: Surface; Simple closed curve on a surface; Measured lamination; Essential arc; Marked surface.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [TeichmullerGeometry §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower); [TeichmullerGeometry §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower); [TeichmullerGeometry §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Needed by 3 papers (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Hyperbolic length (closed curves, boundary arcs and measured laminations)
- [Colin Guillarmou, Thibault Lefeuvre, Gabriel P. Paternain, *Marked length spectrum rigidity for Anosov surfaces*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0022): as Marked length spectrum (marked length spectrum of an Anosov metric on a closed manifold of any dimension, on all free homotopy classes)
- [Francisco Arana–Herrera, Aaron Calderon, *The shapes of complementary subsurfaces to simple closed hyperbolic multi-geodesics*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01364-7): as Hyperbolic length of a closed curve (geodesic length ℓ_α(X) of simple closed curves (and multicurves, additively) as functions on Teichmüller space); Hyperbolic length of a measured lamination (continuous homogeneous extension ℓ_λ(X) to ML_g)

### Hyperbolic Riemann surface

Also: Hyperbolic surface.  
A Riemann surface is hyperbolic if its universal cover is conformally equivalent to the upper half-plane H. Equivalently it is H/Γ for a torsion-free Fuchsian group Γ, and equivalently its conformal class contains a complete metric of constant curvature -1, which is then unique.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GeometricTopology §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (wider); [GeometricTopology §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (wider); [TeichmullerGeometry §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Needed by 3 papers (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Hyperbolic Riemann surface (general, possibly of infinite type)
- [Inhyeok Choi, *Counting pseudo-Anosovs as weakly contracting isometries*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01358-5): as Complete hyperbolic surface (complete finite-area hyperbolic surfaces of finite type, thrice-punctured sphere excluded)
- [Alexander B. Goncharov, Zhe Sun, *Exponential volumes of moduli spaces of hyperbolic surfaces*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01434-4): as Hyperbolic metric (metrics of curvature −1 on decorated surfaces, with geodesic boundary circles and crown ends)

### Ideal contact boundary of a Liouville manifold

Also: Contact boundary at infinity; Boundary at infinity; ∂∞X.  
For a Liouville manifold (or sector) X, its ideal boundary ∂∞X is the space of positive Liouville trajectories in the cylindrical end, i.e. the quotient of the complement of a compact Liouville domain by the Liouville flow, identified with any hypersurface transverse to Z; it carries the co-oriented contact structure ker λ. A subset of X that is conical near infinity determines a subset of ∂∞X; for T*M with its canonical form, ∂∞T*M is the cosphere bundle S*M.

Built on: Liouville manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ContactGeometry, after §6.4.  
Needed by 3 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Contact boundary at infinity (general, cotangent bundles giving S*M)
- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Ideal contact boundary (Liouville manifolds: quotient of the complement of the skeleton by the Liouville R-action)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Contact boundary at infinity (Liouville sectors: quotient of the cylindrical end by the Liouville flow, with convex boundary for sectors)

### Integral current homology

Also: Homology via integral currents; Homology of integral currents; Integral-current homology; Federer–Fleming homology; Homologous integral currents.  
For a complete metric space X (or a manifold, with compact supports where appropriate), H_k^IC(X) is the homology of the chain complex of integral currents (I_k(X),∂). For Lipschitz neighbourhood retracts in Euclidean space it agrees with integral singular homology (Federer–Fleming).

Built on: Integral current; Boundary of a current.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GeometricCurrents §G3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (narrower).  
Needed by 3 papers (not checked):

- [Giuliano Basso, Denis Marti, Stefan Wenger, *Geometric and analytic structures on metric spaces homeomorphic to a manifold*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0064): as Integral current homology (metric spaces of finite H^n; top-dimensional classes are integral cycles)
- [Zhenhua Liu, *AREA-MINIMIZING SUBMANIFOLDS ARE NOT GENERICALLY SMOOTH*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0037): as Homology class of an integral cycle (closed manifolds; class of an integral cycle via the Federer–Fleming isomorphism with integral singular homology)
- [Otis Chodosh, Christos Mantoulidis, Felix Schulze, *Generic regularity for minimizing hypersurfaces in dimensions $9$ and $10$*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.25): as Integral-current homology (integral homology classes on closed smooth N, identified with H_k(N;Z))

### Kasparov module

Also: Kasparov cycle; Kasparov (A,B)-module; Clifford–Fredholm cycle; Real Kasparov cycle with Clifford coefficients.  
For Z/2-graded real or complex C*-algebras A and B, a Kasparov (A,B)-module is a triple (E,φ,F) of a countably generated graded Hilbert B-module E, a graded *-homomorphism φ:A→L_B(E) and an odd adjointable F with φ(a)(F−F*), φ(a)(F²−1) and [F,φ(a)] (graded commutator) compact for all a. KK(A,B) is the set of these modulo unitary equivalence, operator homotopy and addition of degenerate modules; with A a real Clifford algebra Cl_n and B unital real one obtains KO_n(B).

Built on: Hilbert C*-module; Adjointable operator; Compact operator on a Hilbert C*-module.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [OperatorKTheory §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (narrower); [OperatorKTheory §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (narrower).  
Needed by 3 papers (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Clifford–Fredholm cycle (A=Cl_n with n odd self-adjoint anticommuting generators e_j²=1, unital real B)
- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as Kasparov cycle (general)
- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Equivariant Kasparov cycle (G-equivariant even cycle: graded module with compatible G-action, equivariant representation, and compact (U_gFU_g^{-1}−F)φ(a))

### Knot Floer homology

Also: HFK-hat; Hat knot Floer homology; ĤFK(K).  
For a knot K in a closed oriented three-manifold (here S³), ĤFK(K) is the homology of the complex CFK-hat of a doubly pointed Heegaard diagram (Σ,α,β,w,z) of K: generators are intersection points of T_α and T_β in Sym^g(Σ), and the differential counts Maslov-index-one pseudoholomorphic Whitney disks with n_w=n_z=0. Over a field it is a finite-dimensional bigraded vector space ⊕ĤFK_m(K,a) in Maslov grading m and Alexander grading a, whose isomorphism type is a knot invariant with graded Euler characteristic the symmetrized Alexander polynomial.

Built on: Heegaard diagram; Heegaard Floer chain complex; Heegaard Floer grading; Alexander grading; Whitney disk in Lagrangian Floer theory.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeegaardFloer §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (wider); [CombinatorialHeegaardFloer §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer) (narrower); [HeegaardFloer §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower).  
Needed by 3 papers (not checked):

- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Knot Floer homology (knots in S³, rational coefficients)
- [Irving Dai, Sungkyung Kang, Abhishek Mallick, JungHwan Park, Matthew Stoffregen, *The \((2,1)\)-cable of the figure-eight knot is not smoothly slice*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01286-w): as Knot Floer homology (knots in S³ over F=Z/2, bigraded; computable from grid diagrams)
- [Nathan Dowlin, *A Spectral Sequence from Khovanov Homology to Knot Floer Homology*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1039): as Minus knot Floer homology (minus version for links from unpunctured multipointed diagrams, over Q); Knot Floer homology (hat version, collapsed Alexander grading for links, over Q)

### Kähler potential

A Kähler potential for a Kähler form ω on an open set is a real smooth function F with ω=i∂∂̄F, up to a fixed conventional positive factor such as 1/2 or dd^c.

Built on: Kähler manifold.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [SingularHermitianMetricsAndL2Methods §0.4 Quasi-plurisubharmonic functions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods) (narrower).  
Status of the work: planned for ComplexKahlerGeometry, after §6.1.  
Needed by 3 papers (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Kähler potential (general)
- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Kähler potential (time-dependent potential relative to a collapsing reference form, fixed by the paper’s parabolic Monge–Ampère equation)
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Locally bounded Kähler potential (closed positive (1,1)-currents on a Kähler space, potentials bounded on relatively compact neighbourhoods)

### Lagrangian brane

Also: Brane structure.  
A Lagrangian brane is an exact (cylindrical) Lagrangian equipped with the data making it an object of a Z-graded Fukaya category over Z: a grading relative to the ambient background and a relative Pin structure relative to the ambient w₂ background, equivalently a lift of its tangent section L→LGr(TX) to the homotopy fibre bundle LGr(TX)^# of the fibrewise Maslov and twisted w₂ classes.

Built on: Cylindrical Lagrangian submanifold; Grading of a Lagrangian submanifold; Relative Pin structure; Stable polarization; Lagrangian Grassmannian.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [FukayaTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower).  
Needed by 3 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Lagrangian brane (exact conical Lagrangians, ambient data from a stable polarization)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Lagrangian brane (admissible exact cylindrical Lagrangians avoiding the stop, with general grading data)
- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Lagrangian brane (orientation and Spin structure (Z/2-graded, characteristic 0), plus grading in the Z-graded case)

### Lagrangian Grassmannian

Also: Λ(W); Λ₀(C^m); U(m)/O(m).  
For a symplectic vector space (W,ω) of dimension 2m, the Lagrangian Grassmannian is the space of Lagrangian subspaces, a compact submanifold of Gr_m(W) of dimension m(m+1)/2. For W=C^m with its standard form it is diffeomorphic to U(m)/O(m).

Built on: Grassmannian.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [CalibratedGeometry §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CalibratedGeometry) (narrower); [MordellLawrenceVenkatesh §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (narrower).  
Needed by 3 papers (not checked):

- [Mohammed Abouzaid, Sylvain Courte, Stéphane Guillermou, Thomas Kragh, *Twisted generating functions and the nearby Lagrangian conjecture*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0052): as Lagrangian Grassmannian (C^m with standard symplectic form)
- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Lagrangian Grassmannian (C^n with standard form, Λ(n)≅U(n)/O(n))
- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Lagrangian Grassmannian (symplectic vector spaces and the fibre bundle LGr(TX))

### Lawson product cone

Also: Quadratic minimal cone; Generalized Simons cone.  
For integers p,q≥1, the Lawson product cone C^(p,q)⊂R^(p+1)×R^(q+1) is q|x|²=p|y|², with link S^p(√(p/(p+q)))×S^q(√(q/(p+q))). It is a minimal hypercone; stability, area minimization and taking a cylinder C^(p,q)×R^ℓ are additional qualifications.

Built on: Geometric cone; Minimal hypersurface.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MinimalSurfaces §7.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 3 papers (checked):

- [Leon Simon, *Stable minimal hypersurfaces in ℝ^{N+1+ℓ} with singular set an arbitrary closed K⊂{0}×ℝ^ℓ*, Annals of Mathematics 197 (2023), no. 3](https://doi.org/10.4007/annals.2023.197.3.4): as Lawson product cone and its cylindrical extension (p=n-1, q=m-1, |ξ|=√((m-1)/(n-1))|x| and cylindrical extension)
- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Quadratic cone (smooth-link quadratic cones, assumed area minimizing)
- [Gábor Székelyhidi, *Uniqueness of certain cylindrical tangent cones*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01445-1): as Simons cone (Simons cone p=q=3, C(S^3(1/√2)×S^3(1/√2))⊂R^8)

### Levi-Civita connection

For a nondegenerate C¹ pseudo-Riemannian metric, the Levi-Civita connection is the unique torsion-free metric-compatible connection, with coefficients Γ^λ_(μν)=½g^(λρ)(∂μg_(νρ)+∂νg_(μρ)-∂ρg_(μν)). It has one fewer derivative than the metric, so continuous metrics alone do not generally determine it.

Built on: Lorentzian metric.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SemiRiemannianFoundations §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (wider).  
Needed by 3 papers (not checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Levi-Civita connection (Lorentzian C^N interior and C^(1,α) characteristic boundary)
- [Yannis Angelopoulos, Christoph Kehle, Ryan Unger, *Nonlinear stability of extremal Reissner–Nordström black holes in spherical symmetry*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10017): as Levi-Civita connection of a pseudo-Riemannian metric (smooth pseudo-Riemannian (Lorentzian) metrics)
- [Jan Sbierski, *Lipschitz inextendibility of weak null singularities from curvature blow-up*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01387-0): as Levi-Civita connection (C² (and C¹) Lorentzian metrics)

### Linearized return map of a closed orbit

Also: Linearized Poincaré map; Monodromy matrix; Floquet multipliers.  
For a closed orbit γ of period T of a vector field with flow φ^t and x∈γ, the linearized return map is dφ^T(x):T_xM→T_xM; it fixes X(x), and changing x conjugates it, so its eigenvalues (Floquet multipliers) depend only on γ. The induced map on T_xM/RX(x), or the derivative of a Poincaré return map, carries the nontrivial multipliers; for a Hamiltonian flow it is symplectic and has eigenvalue 1 with multiplicity at least two.

Built on: Closed orbit.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeegaardFloer §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (same); [MorseNovikov §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MorseNovikov) (same); [DGFloer §6.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower).  
Needed by 3 papers (not checked):

- [Rohil Prasad, *High-dimensional families of holomorphic curves and three-dimensional energy surfaces*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.5): as Linearized return map of a closed orbit (full linearized flow on T_xR⁴ for a Hamiltonian, spectrum {1,1,μ,1/μ})
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Linearized return map (Reeb flow on a contact 3-manifold: time-T derivative restricted to ξ, a path in Sp(2,R) after trivializing ξ)
- [Dan Cristofaro-Gardiner, Umberto Hryniewicz, Michael Hutchings, Hui Liu, *Proof of Hofer-Wysocki-Zehnder’s two or infinity conjecture*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1072): as Linearized return map (Reeb orbits: time-T derivative of the Reeb flow restricted to ξ, symplectic for dλ; closed geodesics: linearized Poincaré map of the geodesic flow)

### Link diagram

Also: Knot diagram; Knot presented by a diagram; Planar diagram; PD code; Regular projection with crossing information.  
A link diagram is a regular projection of a link in R³⊂S³ to a plane (closed curves meeting only in transverse double points) with over/under data at each crossing; it presents the link obtained by lifting the curves to R³ according to the crossing data. Every link has a diagram, and two diagrams present isotopic links iff they are related by planar isotopy and Reidemeister moves; PD codes, braid words and grid diagrams present links through such diagrams.

Built on: Grid diagram; Closed braid.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [CombinatorialHeegaardFloer §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer) (narrower); [CombinatorialHeegaardFloer §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer) (narrower).  
Needed by 3 papers (not checked):

- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Knot presented by a diagram (PD codes, grid diagrams and braid words presenting smooth knots in S³)
- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Link diagram (generic planar projections with crossing data, oriented when gradings are normalized)
- [Mark Brittenham, Susan Hermiller, *Unknotting number is not additive under connected sum*, Annals of Mathematics 204 (2026), no. 2](https://doi.org/10.4007/annals.2026.204.2.7): as Knot diagram (knots)

### Manifold with balls removed

Also: M minus k open disks; Holed sphere; S^3 with k balls removed; Compact surface N_k with k boundary components.  
For a closed connected smooth n-manifold M and k≥0, M minus the interiors of k pairwise disjoint smoothly embedded closed n-balls; it is a compact n-manifold whose boundary consists of k disjoint (n−1)-spheres and is well defined up to diffeomorphism by the disc theorem. For n=2 every compact connected surface with boundary is diffeomorphic to such an N_k obtained from a closed surface of the same orientability and genus.

Built on: Genus of a compact surface.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [GeometricTopology §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [GeometricTopology §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [FourManifolds §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds) (narrower).  
Needed by 3 papers (not checked):

- [Mikhail Karpukhin, Daniel Stern, *From Steklov to Laplace: free boundary minimal surfaces with many boundary components*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0041): as Compact surface with boundary (n=2: compact connected surfaces N_k with k boundary circles (k=0 closed))
- [Kai Xu, *A topological gap theorem for the π2-systole of positive scalar curvature 3-manifolds*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0061): as Sphere with balls removed (M=S^3, k≥1 (k≥3 called non-cylindrical pieces))
- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Punctured manifold (k=1: closed smooth 4-manifold minus the interior of one smooth 4-ball, keeping its S³ boundary)

### Maximal globally hyperbolic development

Also: Maximal Cauchy development; MGHD.  
A globally hyperbolic development of gravitational initial data is a solution spacetime containing the initial manifold as a Cauchy hypersurface with the prescribed induced metric, second fundamental form and matter data. It is maximal when every globally hyperbolic development of those data admits a data-preserving isometric embedding into it, with future development defined by restricting to the future side.

Built on: Cauchy hypersurface; Global hyperbolicity; Induced metric; Isometric embedding; Second fundamental form; Vacuum Einstein constraint datum.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LorentzianGeometry §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry).  
Status of the work: planned for the new roadmap EinsteinEvolutionAndBlackHolesDictionary (in preparation).  
Needed by 3 papers (not checked):

- [Mihalis Dafermos, Jonathan Luk, *The interior of dynamical vacuum black holes I: The C^0-stability of the Kerr Cauchy horizon*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.1): as Maximal globally hyperbolic development (vacuum data, smooth four-dimensional spacetime)
- [Yannis Angelopoulos, Christoph Kehle, Ryan Unger, *Nonlinear stability of extremal Reissner–Nordström black holes in spherical symmetry*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10017): as Maximal globally hyperbolic development (spherically symmetric characteristic data; reduced development Q_max in the (u,v)-plane)
- [Xuantao Chen, Sergiu Klainerman, *Regularity of the future event horizon in perturbations of Kerr*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0052): as Globally hyperbolic development (vacuum globally hyperbolic (future) development; maximality optional)

### Minimal surface equation

Also: Nonparametric minimal surface equation; Lagrange's equation.  
For a C² function f on a domain Ω⊂R^n, the minimal surface equation is div(∇f/√(1+|∇f|²))=0, i.e. (1+|∇f|²)Δf−Σ_{i,j}f_if_jf_{ij}=0; for n=2 this reads (1+f_v²)f_uu−2f_uf_vf_uv+(1+f_u²)f_vv=0. It says that the graph of f in R^(n+1) has zero mean curvature.

Built on: Mean curvature.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MinimalSurfaces §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (same); [MinimalSurfaces §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (wider).  
Needed by 3 papers (not checked):

- [David Kalaj, Petar Melentijević, *Gaussian Curvature Conjecture For Minimal Graphs*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0034): as Minimal surface equation (n=2)
- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Minimal surface equation (graphs over domains of the hyperbolic plane (curvature −1))
- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Minimal surface equation (scalar graphs over Euclidean domains Ω⊂R^n, including weak solutions)

### Monotone symplectic manifold

Also: Monotone symplectic form; Monotonicity constant.  
A symplectic manifold (M,ω) is monotone if [ω]=λc₁(M) in H²(M;R) for some λ>0, the monotonicity constant.

Built on: First Chern class.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DGFloer §7.C.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower); [FukayaTheory §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower).  
Status of the work: planned for SymplecticGeometry.  
Needed by 3 papers (not checked):

- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Monotone symplectic manifold (normalised to λ=1)
- [Yusuf Barış Kartal, *Iterations of symplectomorphisms and \(p\)-adic analytic actions on the Fukaya category*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01308-7): as Monotone symplectic manifold (cohomological condition, λ≠0 of either sign (both monotone and negatively monotone called monotone))
- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Monotone symplectic manifold (cohomological condition normalized to [ω]=c₁(M), λ=1)

### Multicurve

Also: Curve system; Weighted multicurve.  
A multicurve on a surface is a finite collection of pairwise disjoint, pairwise non-isotopic essential simple closed curves. A weighted multicurve Σh_iγ_i assigns positive real weights h_i and defines a measured lamination with atomic transverse measure.

Built on: Simple closed curve.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [GeometricTopology §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 3 papers (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Multicurve (with positive weight vectors)
- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Multicurve (essential multicurves on ∂M with one separating curve on each boundary component)
- [Francisco Arana–Herrera, Aaron Calderon, *The shapes of complementary subsurfaces to simple closed hyperbolic multi-geodesics*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01364-7): as Simple closed multi-curve (ordered k-tuples on closed S_g, 1≤k≤3g−3, total hyperbolic length)

### Neat embedding

Also: Proper embedding; Properly embedded submanifold; Proper disk embedding; Neat submanifold.  
An embedding f:N→M of manifolds with boundary is neat if f(∂N)=f(N)∩∂M and f(N) is transverse to ∂M along f(∂N), so that near the boundary f is locally modelled on a linear inclusion of half-spaces. For neatly embedded disks D²→W⁴, relative isotopies fix the boundary circle, and the exterior is W minus an open tubular neighbourhood of the disk.

Built on: Tubular neighbourhood.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (wider); [TangentialBordism §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TangentialBordism) (narrower).  
Needed by 3 papers (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Proper disk embedding (smooth neatly embedded 2-disks in a 4-manifold; relative smooth and topological isotopy)
- [Michelle Daher, Mark Powell, *Smoothing 3-manifolds in 5-manifolds*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01413-9): as Proper embedding (topological embeddings with f⁻¹(∂N)=∂Y (locally flat), no transversality condition)
- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Neat embedding (disks and arcs with boundary on ∂Y)
