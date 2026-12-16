# Geometry & topology: definitions 401 to 500 of 1633

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Reeb chord

Also: Reeb chord of a Legendrian submanifold.  
For a contact form α and a Legendrian submanifold Λ, a Reeb chord is a trajectory γ:[0,T]→M, T>0, of the Reeb vector field of α with γ(0),γ(T)∈Λ. For α=dz−y dx on R³ the Reeb field is ∂_z, and Reeb chords are vertical segments between points of Λ with the same (x,y), i.e. double points of the Lagrangian projection. Λ is chord-generic if these are isolated (finitely many for compact Λ).

Built on: Reeb vector field; Legendrian link.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeegaardFloer §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer); [HeegaardFloer §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer).  
Status of the work: planned for ContactGeometry, after §5.3.  
Needed by 2 papers (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Reeb chord (standard contact R³, chord-generic links)
- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Reeb chord (bordered torus diagrams; chords ρ₁,ρ₂,ρ₃ and their products)

### Regular almost complex structure

Also: Generic almost complex structure; J_reg.  
An almost complex structure J in a specified admissible class is regular for a moduli problem if every simple J-holomorphic curve in the relevant moduli spaces is Fredholm regular (its linearized Cauchy–Riemann operator with the given asymptotic, boundary and domain-variation conditions is surjective); with point constraints the evaluation map must also be transverse to the constraint. Regular J form a residual subset of the admissible class, and for them the moduli spaces of simple curves are smooth of the expected dimension.

Built on: Fredholm regular pseudoholomorphic curve; Simple pseudoholomorphic curve; Linearized Cauchy–Riemann operator.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [TaubesGromov §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TaubesGromov) (narrower).  
Status of the work: planned for SymplecticFieldTheory, after §2.3.  
Needed by 2 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Regular almost complex structure (admissible J for ECH/PFH and the HF–ECH cobordisms, with incidence point constraints)
- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions I*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00145-x): as Regular almost complex structure (adapted J for ECH/PFH and admissible J for cylindrical Heegaard Floer curves)

### Regular covering

Also: Galois covering; Normal covering.  
A connected covering is regular if its deck transformations act transitively on each fibre. In the usual connected, locally path-connected covering classification this is equivalent to its corresponding subgroup of the fundamental group being normal.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [GeometricTopology §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [BelyiMaps §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 2 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Regular covering (finite covers of punctured Riemann surfaces)
- [Marco Linton, *One-relator hierarchies*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0040): as Infinite cyclic cover (connected covering with deck group ℤ (from an epimorphism π₁X→ℤ), with a chosen generating deck transformation)

### Regular end of a minimal hypersurface

Also: End regular at infinity; Regular end; Schoen regular end; Schoen-regular end.  
An end of a complete properly immersed minimal hypersurface in R^(n+1) is regular at infinity if, outside a compact set, it is the graph over the exterior of a ball in some affine hyperplane of a function w. For n≥3 one requires w(x)=b+a|x|^(2-n)+Σ_j c_j x_j|x|^(-n)+O(|x|^(-n)); for n=2 the radial term is a log|x| and the remainder O(|x|^(-2)).

Built on: Minimal hypersurface.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [MinimalSurfaces §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (same).  
Needed by 2 papers (not checked):

- [Otis Chodosh, Chao Li, *Stable minimal hypersurfaces in $\mathbf{R}^4$*, Acta Mathematica 233 (2024), no. 1](https://doi.org/10.4310/acta.2024.v233.n1.a1): as End regular at infinity (three-dimensional ends in R⁴, height expansion only)
- [Otis Chodosh, Chao Li, Paul Minter, Douglas Stryker, *Stable minimal hypersurfaces in $\mathbf {R}^5$*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.5): as End regular at infinity (n=4 in R^5, remainder O(|x|^(-4)) with no derivative decay imposed)

### Regular locus of a complex space

Also: Smooth locus; X_reg; Singular locus; Complex analytic singular set; Singular locus of a complex analytic space; Sing(X); Regular locus.  
The regular locus X_reg of a complex space X is the set of points having a neighbourhood isomorphic, as a ringed space, to an open subset of C^n (for reduced X: biholomorphic to it). It is open and dense, and its complement, the singular locus X_sing, is a nowhere-dense closed analytic subset.

Built on: Complex analytic space.  
Tau Ceti roadmaps: roadmaps use it without defining it (four readings). Places: [ComplexComparisonPartII §C0.6 Fibre-dimension loci](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII); [ComplexKahlerGeometry §3.4 Local algebra, the Nullstellensatz, coherence and singular loci](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 2 papers (not checked):

- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Regular locus (reduced spaces, complement the analytic singular set)
- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Singular locus (bases of Iitaka fibrations; critical values of maps to B_reg)

### Regular locus of a hypersurface closure

Also: Regular set of a hypersurface closure.  
For a relatively closed subset S of a smooth manifold, its hypersurface regular locus consists of points where S is locally a smooth embedded codimension-one submanifold. Its singular set is the complement in S; for a smooth hypersurface M not closed in the ambient open set one applies this definition to its relative closure.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MinimalSurfaces §7.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (narrower); [Varifolds §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (narrower); [Varifolds §9.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (same).  
Needed by 2 papers (not checked):

- [Leon Simon, *Stable minimal hypersurfaces in ℝ^{N+1+ℓ} with singular set an arbitrary closed K⊂{0}×ℝ^ℓ*, Annals of Mathematics 197 (2023), no. 3](https://doi.org/10.4007/annals.2023.197.3.4): as Regular set and singular set of a hypersurface closure (reg(closure M)=M and sing M=closure M minus M)
- [Yangyang Li, Zhihan Wang, *Minimal hypersurfaces for generic metrics in dimension 8*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01333-0): as Regular and singular locus (C² regular part of the closure of an embedded hypersurface)

### Regular point of an integral varifold

Also: Regular varifold point.  
A support point of an integral varifold is regular of class C^(k,α) if a neighborhood of it is represented by an embedded C^(k,α) submanifold with locally constant positive integer multiplicity. The other support points form its singular set, and an isolated singular point is the only singular point in some neighborhood.

Built on: Hölder space; Integral varifold.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [Varifolds §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (narrower).  
Status of the work: planned for Varifolds, after §9.1.  
Needed by 2 papers (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Regular point of a varifold (smooth stationary hypersurfaces or C^(1,α) hypersurfaces with L^p mean curvature)
- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Regular set of a varifold (support-based regular set: points where spt‖V‖ is locally a smooth embedded hypersurface (multiplicity not a singularity); sing V the rest of the support)

### Regular singular connection

A meromorphic flat connection on a smooth complex curve has regular singularities along a divisor D if it admits a logarithmic lattice across D, equivalently if its horizontal sections have moderate growth there. A normalized logarithmic extension fixes a strip of residue eigenvalues, conventionally 0≤Re λ<1.

Built on: Flat connection; Logarithmic differential form; Residue of a logarithmic connection.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexComparisonPartII §C5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (wider).  
Needed by 2 papers (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Regular singular connection (regular singular flat bundles with the Deligne residue normalization)
- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Regular singular point (formal connection d/dq+A_q over C((q)) formally gauge equivalent to one with a pole of order ≤1, at q=0 or at q=∞ (variable Q=1/q))

### Relative homology

Also: Homology of a pair; Relative singular homology; H_k(X,A;G); Relative homology class of a map of pairs.  
For a pair (X,A) with A⊂X, the relative homology H_*(X,A;R) is the homology of the quotient chain complex C_*(X;R)/C_*(A;R), using singular chains or cellular chains for CW pairs.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicTopology §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (wider).  
Needed by 2 papers (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Relative homology of a pair (pairs (Q,∂Q))
- [Tobias Ekholm, Vivek Shende, *Skeins on branes*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.30): as Relative homology class of a curve (H₂(X,L;Z) class of a bordered curve and its boundary class in H₁(L))

### Relative Pin structure

Also: Relative Pin^± structure.  
For a Lagrangian L⊂X and a background class b∈H²(X;Z/2), a relative Pin structure on L is a Pin lift twisted by b, e.g. a Pin structure on TL⊕V|_L for a vector bundle V on X with w₂(V)=b; it trivializes w₂(TL)+b|_L (with w₁ for the Pin^± variant). Isomorphism classes form a torsor over H¹(L;Z/2), and together with a grading it orients Floer moduli spaces over Z.

Built on: Stiefel–Whitney class; Stable polarization.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FukayaTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FukayaTheory) (narrower).  
Status of the work: planned for SpinGeometry, after §4.4.  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Relative Pin structure (background class from the stable polarization)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Relative Pin structure (background real bundle; Pin sign and background part of the brane convention)

### Relatively hyperbolic group

Also: Relatively hyperbolic pair; Group hyperbolic relative to a peripheral structure.  
A group Γ is hyperbolic relative to a family P of subgroups if Γ admits a geometrically finite convergence action on a compact metrizable space with at least three points whose maximal parabolic subgroups are exactly the conjugates of members of P. For finitely generated Γ this agrees with Gromov's and Bowditch's definitions via proper actions on hyperbolic spaces with invariant horoballs and with Farb's strong relative hyperbolicity.

Built on: Geometrically finite convergence group action; Gromov hyperbolic space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap CoarseGeometryOfGroupsDictionary ([pull request #6372](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6372), open).  
Needed by 2 papers (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Relatively hyperbolic group (discrete groups with peripheral family the cone stabilizers; boundaries with at least three points)
- [Camille Horbez, *The Tits alternative for the automorphism group of a free product*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01329-w): as Relatively hyperbolic group (Bowditch's definition: action on a connected fine hyperbolic graph with finite edge stabilizers and finitely many edge orbits); Peripheral subgroup (peripheral subgroups: chosen representatives of the conjugacy classes of infinite vertex stabilizers; parabolic subgroups)

### Resolved conifold

Also: Small resolution of the conifold.  
The resolved conifold is the total space of O_(P¹)(-1)⊕O_(P¹)(-1). Contracting its zero section gives the three-dimensional quadric cone {xy=zw}⊂C⁴, of which it is either of the two small crepant resolutions, with exceptional curve P¹.

Built on: Crepant resolution.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ToricWeakFactorization §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToricWeakFactorization); [AlgebraicModuliForArithmeticGeometryPartII §Worked examples](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII).  
Status of the work: in the new roadmap MinimalModelProgramDictionary ([pull request #6482](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6482), open).  
Needed by 2 papers (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Resolved conifold (general)
- [Tobias Ekholm, Vivek Shende, *Skeins on branes*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.30): as Resolved conifold (small area of CP¹, asymptotic symplectic filling of ST*S³, conifold transition)

### Ricci form

Also: Ricci curvature form; Ric(ω).  
For a Kähler metric g with Kähler form ω on a complex manifold, the Ricci form is Ric(ω)(X,Y)=Ric(JX,Y), a closed real (1,1)-form; in holomorphic coordinates Ric(ω)=−i∂∂̄log det(g_{ab̄}), the local expression being global because log det changes by pluriharmonic terms under coordinate changes. It represents 2πc₁(X).

Built on: Ricci tensor; Kähler manifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexHessianEquations §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower); [SingularHermitianMetricsAndL2Methods §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods) (same).  
Needed by 2 papers (not checked):

- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Ricci form (Kähler metrics)
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Ricci form (smooth Kähler metrics, same convention as ω)

### Riemann curvature tensor

The curvature of a connection is R(X,Y)Z=∇_X∇_YZ-∇_Y∇_XZ-∇_[X,Y]Z. For a metric connection the covariant four-tensor is obtained by pairing this expression with the metric, with the displayed order fixing the sign convention.

Built on: Levi-Civita connection.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [SemiRiemannianFoundations §2.1 Local bundle connections and curvature](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations).  
Status of the work: planned for SemiRiemannianFoundations, after §2.1.  
Needed by 2 papers (not checked):

- [Igor Rodnianski, Yakov Shlapentokh-Rothman, *Naked singularities for the Einstein vacuum equations: The exterior solution*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.3): as Riemann curvature tensor (finite-regularity Lorentzian metric, weak components at a null boundary)
- [Jan Sbierski, *Lipschitz inextendibility of weak null singularities from curvature blow-up*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01387-0): as Riemann curvature tensor ((0,4) tensor with the paper's sign R(X,Y,Z,W)=−g(R(X,Y)Z,W), C² Lorentzian metric)

### Riemann invariant

For a one-dimensional quasilinear hyperbolic system U_t+A(U)U_x=0, a scalar R(U) transported by characteristic speed λ satisfies dR·A=λ dR and hence (∂t+λ∂x)R(U)=0 on smooth solutions. Such a scalar is a Riemann invariant in the transport convention; some texts instead name invariants constant along a chosen state-space eigenvector curve.

Built on: Isentropic Euler equation; Sound speed.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [HyperbolicSystemsOfConservationLaws §2.1 Riemann invariants](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicSystemsOfConservationLaws) (narrower); [CompressibleEulerEquationsPartII §4.2 The plane-symmetric centered rarefaction wave](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquationsPartII) (narrower).  
Status of the work: defined in HyperbolicSystemsOfConservationLaws §2.1.  
Needed by 2 papers (checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves I: the energy estimates*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.2): as Riemann invariant (w=c/(γ-1)-v¹/2 and w̄=c/(γ-1)+v¹/2 for polytropic Euler)
- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Riemann invariant (w=c/(γ-1)-v¹/2 and w̄=c/(γ-1)+v¹/2 for polytropic Euler)

### Right-angled Artin group

Also: RAAG; Graph group; Partially commutative group.  
For a finite simplicial graph Γ with vertex set S, equivalently the flag complex L it spans, the right-angled Artin group A_Γ is generated by S with relations st=ts for every edge {s,t}.

Built on: Flag complex.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ClassifyingSpaces §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassifyingSpaces).  
Status of the work: in the new roadmap PolyhedralAndCubicalComplexesDictionary ([pull request #6414](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6414), open).  
Needed by 2 papers (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Right-angled Artin group (defined from a flag complex)
- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Right-angled Artin group (general simplicial graphs)

### Rouquier complex

Also: Braid complex; Rouquier complex of a braid.  
For a braid word in the Artin generators, the Rouquier complex is the tensor product over R, in the homotopy category of complexes of Soergel bimodules, of the elementary complexes T_i=[B_i→R] for σ_i and T_i⁻¹=[R→B_i] for σ_i⁻¹, built from the multiplication and unit-type maps with chosen grading shifts and homological placements. Up to homotopy equivalence it depends only on the braid, giving a categorical braid group action.

Built on: Soergel bimodule.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EquivariantGlNLinkHomology §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantGlNLinkHomology); [TwoKacMoodyAlgebras §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TwoKacMoodyAlgebras).  
Status of the work: planned for a new roadmap: Artin groups and Hecke categories: parabolic subgroups, Garside structures and the K(π,1) property, Soergel bimodules, Rouquier complexes and triply graded link homology.  
Needed by 2 papers (not checked):

- [Eugene Gorsky, Matthew Hogancamp, Anton Mellit, *Tautological classes and symmetry in Khovanov–Rozansky homology*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0063): as Rouquier complex (type A, B_i in homological degree 0, explicit shifts)
- [Nathan Dowlin, *A Spectral Sequence from Khovanov Homology to Knot Floer Homology*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1039): as Rouquier complex (type A, B_i in homological degree 0 for both σ_i and σ_i^{−1})

### Schwarzian derivative

For a locally univalent holomorphic map f, its Schwarzian derivative is S(f)=f‴/f′-(3/2)(f″/f′)². It may be viewed as the coefficient of a quadratic differential, with its coordinate transformation law and Möbius normalization fixed by this formula.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ConformalMappingPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConformalMappingPartII) (same).  
Needed by 2 papers (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Schwarzian derivative (weighted L² norm ∫_D|S(f)|²(1-|z|²)²dxdy)
- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Schwarzian derivative (as a holomorphic quadratic differential, Möbius invariance; A² norm with weight ρ⁻¹)

### Seiberg–Witten invariant

Also: SW(X,s); Seiberg–Witten invariant of a Spinᶜ structure.  
For a closed oriented four-manifold X with b⁺>1, a homology orientation and a Spinᶜ structure s, SW(X,s)∈Z is ⟨U^{d/2},[M(s)]⟩ for the generic moduli space when d=d(s)≥0 is even, where U is the first Chern class of the circle bundle given by the based gauge group, and zero otherwise; for d=0 it is the signed count of points. It is independent of the metric and generic perturbation.

Built on: Seiberg–Witten moduli space; First Chern class; Positive index of the intersection form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SeibergWittenTheory §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (wider).  
Needed by 2 papers (not checked):

- [David Baraglia, Hokuto Konno, *Irreducible 4-manifolds can admit exotic diffeomorphisms*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0040): as Seiberg–Witten invariant (b₁=0, b⁺>1; only the parity is used)
- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Mod-two Seiberg–Witten invariant (mod-two count, d(s)=0, simply connected, b₂⁺≥2)

### Seiberg–Witten moduli space

Also: Monopole moduli space; M(s).  
For a Spinᶜ structure s on a closed oriented Riemannian four-manifold and a perturbation η, the moduli space is the set of solutions (A,ψ) of the perturbed Seiberg–Witten equations modulo the gauge group, with Sobolev completions used for the analysis. For b⁺>1 and generic η the irreducible part is a compact smooth manifold of dimension d(s)=(c₁(s)²−2χ(X)−3σ(X))/4, oriented by a homology orientation.

Built on: Seiberg–Witten equations; Gauge group; First Chern class; Euler characteristic; Signature of a manifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SeibergWittenTheory §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (same); [SeibergWittenTheory §Summary](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (same); [SeibergWittenTheory §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (same); [SeibergWittenTheory §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (same).  
Needed by 2 papers (not checked):

- [David Baraglia, Hokuto Konno, *Irreducible 4-manifolds can admit exotic diffeomorphisms*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0040): as Seiberg–Witten moduli space (b⁺>1, generic metric and perturbation)
- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Seiberg–Witten moduli space (perturbed equations on closed oriented 4-manifolds, regular choices without reducibles)

### Seifert fibered space

Also: Seifert fibration; Seifert-fibered manifold; Seifert manifold.  
A Seifert fibration of a closed 3-manifold Y is a decomposition of Y into disjoint circles (fibres) such that each fibre has a fibre-preserving neighbourhood diffeomorphic to a fibred solid torus, the mapping torus of the rotation of D² by 2πβ/α with α≥1 and gcd(α,β)=1 (fibres with α≥2 are exceptional). For oriented Y with oriented base this is the same as a smooth fixed-point-free S¹-action with finite stabilizers, and Y is then the unit circle bundle S(N) of a Hermitian orbifold line bundle N over the closed oriented 2-orbifold Y/S¹, the local invariants (α_i,β_i) recording the cone orders and fibre weights.

Built on: Oriented orbifold; Orbifold vector bundle; Hermitian vector bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [GeometricTopology §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same).  
Status of the work: planned for Orbifolds, after §4.1.  
Needed by 2 papers (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Seifert fibration (closed oriented 3-manifolds presented as unit circle bundles S(N) of Hermitian orbifold line bundles over 2-orbifolds, the circle action being part of the data)
- [Sungkyung Kang, JungHwan Park, Masaki Taniguchi, *Exotic Dehn twists and homotopy coherent group actions*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01378-1): as Seifert circle action (the fixed-point-free circle action of Σ(a₁,…,a_n) whose orbits are the fibres, as a loop in Diff⁺(Y), and its restriction to Z_p⊂S¹)

### Seifert matrix

Also: Seifert form; Linking form of a Seifert surface.  
For a Seifert surface F of an oriented link in S³ and a basis a₁,…,a_n of H₁(F;Z), the Seifert matrix is V_ij=lk(a_i,a_j⁺), where a_j⁺ is the push-off of a_j in the positive normal direction of F. Different surfaces and bases give S-equivalent matrices, and V−Vᵀ is the intersection form of F.

Built on: Seifert surface; Linking number.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [GeometricTopology §Seifert matrices](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same).  
Needed by 2 papers (not checked):

- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Seifert matrix (knots, size 2g)
- [Irving Dai, Sungkyung Kang, Abhishek Mallick, JungHwan Park, Matthew Stoffregen, *The \((2,1)\)-cable of the figure-eight knot is not smoothly slice*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01286-w): as Seifert form (knots in S³; S-equivalence across surfaces)

### Seifert surface

Also: Spanning surface (orientable).  
A Seifert surface of an oriented link L in S³ is a compact, connected, oriented surface F embedded in S³ with oriented boundary ∂F=L. Every link in S³ has one (Seifert's algorithm).

Built on: Genus of a surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [GeometricTopology §4.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Needed by 2 papers (not checked):

- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Seifert surface (knots in S³, smooth embeddings)
- [Irving Dai, Sungkyung Kang, Abhishek Mallick, JungHwan Park, Matthew Stoffregen, *The \((2,1)\)-cable of the figure-eight knot is not smoothly slice*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01286-w): as Seifert surface (knots in S³, smooth)

### Self-expander

Also: Expanding soliton; Self-expanding solution; Self-expander for mean curvature flow; Expander; Self-similarly expanding solution; Expander asymptotic to a cone.  
A smooth hypersurface Σ⊂R^(n+1) is a self-expander if its unaveraged mean curvature vector satisfies H⃗=x^⊥/2, equivalently t↦√t·Σ, t>0, is a mean curvature flow. Expanders are usually required to be properly embedded and asymptotically conical, so that they flow out of their asymptotic cone.

Built on: Mean curvature; Mean curvature flow; Asymptotically conical hypersurface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MeanCurvatureFlowDictionary ([pull request #6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329), open).  
Needed by 2 papers (not checked):

- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Self-expander (expanders smoothly asymptotic to the regular cone of a self-shrinker)
- [Otis Chodosh, J. M. Daniels-Holgate, Felix Schulze, *Mean curvature flow from conical singularities*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01296-8): as Self-expander (expanders smoothly asymptotic to smooth cones)

### Set of finite perimeter

Also: Caccioppoli set.  
A measurable set E in a Riemannian manifold has finite perimeter if its characteristic function has distributional derivative of finite total variation, equivalently P(E;M)<∞. Sets are identified up to volume-null differences; the locally finite variant requires finiteness only on relatively compact regions.

Built on: Perimeter in a weighted Riemannian manifold.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [GeometricMeasureTheory §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricMeasureTheory) (same).  
Needed by 2 papers (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Caccioppoli set (global finite perimeter in a closed manifold)
- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Locally finite perimeter (locally finite perimeter variant, in R^n and the round S^n)

### Smooth isotopy

Also: Isotopy; Isotopy relative to the boundary; Diffeomorphism isotopic to the identity; Diff_0.  
A smooth isotopy between embeddings f,g:X→Y is a smooth map H:X×[0,1]→Y with every H_t an embedding, H₀=f and H₁=g; it is relative to A⊂X (e.g. ∂X) if H_t|_A is independent of t. Diffeomorphisms of M joined to the identity by an isotopy through diffeomorphisms form the normal subgroup Diff₀(M). Isotopy is stronger than smooth homotopy.

Built on: Smooth homotopy; Neat embedding.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [TeichmullerGeometry §0.2 The diffeomorphism group, paths and smooth isotopies](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower); [SurfacesInFourManifolds §5.1 Isotopy and ambient isotopy rel boundary](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfacesInFourManifolds) (narrower).  
Status of the work: planned for GeometricTopology, after §3.3.  
Needed by 2 papers (not checked):

- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Relative smooth isotopy (neat embeddings of disks, relative to a fixed boundary parametrization)
- [Colin Guillarmou, Thibault Lefeuvre, Gabriel P. Paternain, *Marked length spectrum rigidity for Anosov surfaces*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0022): as Diffeomorphism isotopic to the identity (diffeomorphisms of a closed manifold isotopic to the identity, Diff_0(M))

### Sobolev space of maps into a manifold

Also: Sobolev map; W^{1,p}(M,N); W^{1,2}(M,N); Sobolev mapping; Manifold-valued Sobolev map; W^{1,p} mapping.  
For a compact Riemannian manifold M and a closed Riemannian manifold N isometrically embedded in R^L, W^{1,p}(M,N)={u∈W^{1,p}(M,R^L): u(x)∈N for almost every x}, with the topology of W^{1,p}(M,R^L); local versions W^{1,p}_loc are used on open subsets of R^m. The space does not depend on the embedding up to homeomorphism (a lemma).

Built on: Sobolev space of sections; Isometric embedding.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SobolevMapsBetweenManifolds §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevMapsBetweenManifolds) (narrower); [SobolevMapsBetweenManifolds §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevMapsBetweenManifolds) (wider); [SobolevMapsBetweenManifolds §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevMapsBetweenManifolds) (narrower); [PseudoholomorphicCurveAnalysis §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudoholomorphicCurveAnalysis) (narrower).  
Needed by 2 papers (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Sobolev map (p=2, closed N⊂R^L; local versions on R^m)
- [Susanna Heikkilä, Pekka Pankka, *De Rham algebras of closed quasiregularly elliptic manifolds are Euclidean*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.3): as Sobolev mapping (continuous locally W^{1,n} maps between Riemannian manifolds)

### Soergel bimodule

Also: Soergel bimodule of type A.  
For a Coxeter system with a realization, e.g. type A_(n-1) with R=C[x₁,…,xₙ] graded by deg x_i=2, put B_s=R⊗_(R^s)R for each simple reflection s (often with a grading shift (1)). Soergel bimodules form the smallest full subcategory of graded R-bimodules containing R and the B_s and closed under tensor products over R, grading shifts, finite direct sums and direct summands.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EquivariantGlNLinkHomology §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantGlNLinkHomology); [EquivariantGlNLinkHomology §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantGlNLinkHomology).  
Status of the work: planned for a new roadmap: Artin groups and Hecke categories: parabolic subgroups, Garside structures and the K(π,1) property, Soergel bimodules, Rouquier complexes and triply graded link homology.  
Needed by 2 papers (not checked):

- [Eugene Gorsky, Matthew Hogancamp, Anton Mellit, *Tautological classes and symmetry in Khovanov–Rozansky homology*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0063): as Soergel bimodule (type A permutation realization, unshifted B_i)
- [Nathan Dowlin, *A Spectral Sequence from Khovanov Homology to Knot Floer Homology*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1039): as Soergel bimodule (type A over C, unshifted B_i)

### Sound speed

For a barotropic pressure law p(ρ) with p′(ρ)>0, the positive sound speed is c(ρ)=√p′(ρ). For p=Kρ^γ this is √(Kγ)ρ^((γ-1)/2), with positive density and the chosen parameters ensuring hyperbolicity.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [CompressibleEulerEquations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquations); [CompressibleEulerEquations §States](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquations).  
Status of the work: defined in CompressibleEulerEquations §1.1.  
Needed by 2 papers (checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves I: the energy estimates*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.2): as Sound speed (polytropic Euler with K=k₀>0, 1<γ<3, density bounded away from zero)
- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Sound speed (polytropic Euler with K=k₀>0, 1<γ<3, density bounded away from zero)

### Space of projective measured laminations

Also: PML(S); Projective measured lamination; PMF(S); Projective measured foliation.  
PML(S)=(ML(S)∖{0})/R_{>0}, measured laminations up to positive scaling of the transverse measure, with the quotient topology. For a surface of genus g with n punctures it is homeomorphic to a sphere of dimension 6g−7+2n, and straightening identifies it with the space PMF(S) of projective measured foliations.

Built on: Measured lamination.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 2 papers (not checked):

- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Projective measured lamination (closed surfaces)
- [Francisco Arana–Herrera, Aaron Calderon, *The shapes of complementary subsurfaces to simple closed hyperbolic multi-geodesics*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01364-7): as Projective measured lamination space (closed surfaces, PML_g a sphere of dimension 6g−7)

### Space of Riemannian metrics

Also: C^∞ topology on Riemannian metrics; Whitney C^∞ topology; Met(M).  
The set of smooth Riemannian metrics on a manifold M, an open convex cone in the space of smooth symmetric two-tensor fields, with the weak C^∞ topology (uniform convergence of all derivatives on compact subsets of charts) or the strong (Whitney) C^∞ topology. On compact M the two topologies coincide and the space is metrizable and a Baire space, so generic properties of metrics refer to residual subsets.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [PositiveScalarCurvature §1.1 The symmetric-bilinear bundle and the topology of metrics](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveScalarCurvature) (narrower).  
Status of the work: planned for PositiveScalarCurvature, after §1.1.  
Needed by 2 papers (not checked):

- [Zhenhua Liu, *AREA-MINIMIZING SUBMANIFOLDS ARE NOT GENERICALLY SMOOTH*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0037): as Weak C-infinity topology on the space of Riemannian metrics (closed manifolds; weak and Whitney C^∞ topologies coincide)
- [Yangyang Li, Zhihan Wang, *Minimal hypersurfaces for generic metrics in dimension 8*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01333-0): as Space of Riemannian metrics (C^{k,α} metrics (k≥4) with Hölder topology, and C^∞ for k=∞)

### Space of smooth embeddings

Also: Emb(M,N); Embedding space; Space of embeddings with the C^∞ topology.  
For smooth manifolds M (compact) and N, Emb(M,N) is the set of smooth embeddings M→N (immersions that are homeomorphisms onto their images), an open subset of C^∞(M,N) with the C^∞ topology (weak and strong agree for compact M); it is a Fréchet manifold with the homotopy type of a CW complex. Path components, e.g. that of a reference embedding, are taken in this topology.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [GeometricTopology §3.3 Isotopy extension](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same).  
Status of the work: defined in GeometricTopology §3.3.  
Needed by 2 papers (not checked):

- [Daniel Ketover, Yevgeny Liokumovich, *The Smale conjecture and min-max theory*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01334-z): as Space of smooth embeddings (Emb₀(T²,L(p,q)), the component of a Clifford embedding)
- [Manuel Krannich, Alexander Kupers, *The Disc-structure space*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.25): as Smooth embedding space (weak C^∞ topology; boundary-relative version with fixed collar)

### Special cube complex

Also: Haglund–Wise special cube complex.  
A nonpositively curved cube complex is special if its hyperplanes are embedded (do not self-cross), two-sided, do not directly self-osculate, and no two hyperplanes inter-osculate. Equivalently it admits a local isometry to the Salvetti complex of a right-angled Artin group.

Built on: Nonpositively curved cube complex; Hyperplane of a cube complex.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricTopology §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology).  
Status of the work: in the new roadmap PolyhedralAndCubicalComplexesDictionary ([pull request #6414](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6414), open).  
Needed by 2 papers (not checked):

- [Marco Linton, *One-relator hierarchies*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0040): as Special cube complex (hyperplane criterion taken as the definition)
- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Special cube complex (paper's definition via local isometry to a Salvetti complex)

### Spherical space form

Also: Spherical manifold; Elliptic manifold.  
A spherical space form is a connected complete Riemannian n-manifold of constant sectional curvature +1, equivalently a quotient S^n/Γ of the round sphere by a finite subgroup Γ⊂O(n+1) acting freely. Topologically one also calls a manifold diffeomorphic to such a quotient a spherical space form.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Poincare3D §1.2.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Poincare3D) (narrower); [RicciFlow §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (same); [Poincare3D §Summary](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Poincare3D) (narrower); [RiemannianGeometry §R4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (same).  
Needed by 2 papers (not checked):

- [Alix Deruelle, Felix Schulze, Miles Simon, *Initial stability estimates for Ricci flow and 3-dimensional Ricci-pinched manifolds*, Duke Mathematical Journal 174 (2025), no. 17](https://doi.org/10.1215/00127094-2025-0018): as Spherical space form (three-manifolds, up to diffeomorphism)
- [Elia Bruè, Alessandro Pigati, Daniele Semola, *Topological regularity and stability of noncollapsed spaces with Ricci curvature bounded below*, Duke Mathematical Journal 175 (2026), no. 15](https://doi.org/10.1215/00127094-2025-0078): as Spherical space form (S³/Γ)

### Spherical symmetry of a spacetime

Also: Spherical symmetry.  
A spacetime is spherically symmetric when it admits an isometric rotation-group action with spacelike round-sphere principal orbits of codimension two. Matter fields are required to be invariant under this action; in four dimensions the group is SO(3) and the principal orbits are two-spheres, with possible degenerate orbits at a centre.

Built on: Area radius; Spacelike submanifold; Spacetime.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LorentzianGeometry, after §2.2.  
Needed by 2 papers (not checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Spherical symmetry (Einstein–scalar background, not the perturbed solution)
- [Yannis Angelopoulos, Christoph Kehle, Ryan Unger, *Nonlinear stability of extremal Reissner–Nordström black holes in spherical symmetry*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10017): as Spherically symmetric spacetime (warped products int(Q)×S² with g=g_Q+r²g_{S²}, r>0 (no centre), with invariant Maxwell and scalar fields)

### Spin Dirac operator

Also: Atiyah–Singer Dirac operator; Cl_n-linear Dirac operator; Twisted Dirac operator.  
On sections of a spinor bundle of a spin Riemannian manifold, possibly tensored with a coefficient bundle with connection, the Dirac operator is D=Σ_ac(e_a)∇_{e_a} for any local orthonormal frame, with ∇ the spin lift of the Levi-Civita connection (tensored with the coefficient connection) and c Clifford multiplication. It is a first-order elliptic, formally self-adjoint, odd operator, Cl_n-linear on the Cl_n-linear spinor bundle, and satisfies the Lichnerowicz formula D²=∇*∇+scal/4 plus a twisting-curvature term.

Built on: Clifford-linear spinor bundle; Levi-Civita connection; Rough Laplacian; Hilbert module bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SpinGeometry §6.0 Real Clifford-linear analytic index (G6.0)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpinGeometry) (narrower); [SpinGeometry §6.1 Dirac operators and closed domains (G6.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpinGeometry) (narrower).  
Status of the work: planned for SpinGeometry, after §6.1.  
Needed by 2 papers (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Spin Dirac operator (real Cl_n-linear spinor bundle, coefficients in a Hilbert-module bundle)
- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Spin Dirac operator (real spinor bundle of a closed spin 7-manifold, self-adjoint L² realization, untwisted)

### Spine of a hyperbolic surface with boundary

Also: Hyperbolic spine; Spine map; Cut locus of the boundary.  
For a compact hyperbolic surface Y with nonempty geodesic boundary, its spine Sp(Y) is the set of points with at least two shortest geodesics to ∂Y; it is an embedded ribbon graph onto which Y deformation retracts. Giving each edge the length of the boundary arcs that project onto it (the transverse measure of the orthogeodesic foliation, not the arclength of the edge) makes it a metric ribbon graph, and the resulting spine map from Teichmüller space to combinatorial Teichmüller space is a homeomorphism.

Built on: Hyperbolic surface; Metric ribbon graph; Combinatorial Teichmüller space; Orthogeodesic foliation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §7.1.  
Needed by 2 papers (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Hyperbolic spine (surfaces S∖γ with paired boundary lengths)
- [Francisco Arana–Herrera, Aaron Calderon, *The shapes of complementary subsurfaces to simple closed hyperbolic multi-geodesics*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01364-7): as Spine of a hyperbolic surface with geodesic boundary (edge weights from projections to the boundary (orthogeodesic foliation))

### Stable cluster

A stationary weighted cluster is stable if the Hessian of perimeter with the volume constraints is nonnegative on all allowed compactly supported variations preserving every cell volume to first order. If δP=Σλ_iδV_i, this Hessian is the second variation of P-Σλ_iV_i, with the junction and admissibility conditions of the chosen regularity class.

Built on: Cluster; Perimeter in a weighted Riemannian manifold; Stationary cluster.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GaussianIsoperimetryAndClusters, after §3.3.  
Needed by 2 papers (not checked):

- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Stable cluster (Gaussian clusters, admissible fields for volume/perimeter-regular cells)
- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Stability index form (the constrained index form Q(X)=δ_X²A-⟨λ,δ_X²V⟩ whose nonnegativity on first-order volume-preserving fields defines stability); Stable cluster (unweighted clusters in R^n and S^n, compactly supported smooth fields)

### Stable Lagrangian Gauss map

Also: Stable Gauss map.  
For a Lagrangian immersion φ:L→T*M, choose a Lagrangian complement H of the vertical subbundle in φ*T(T*M) and a bundle H′ with H′⊕H trivial; the resulting symplectic trivialization of H′⊕H′*⊕φ*T(T*M) sends x to the Lagrangian subspace H′⊕dφ(T_xL), giving L→Λ(C^m)→U/O. Its homotopy class, independent of the choices, is the stable Lagrangian Gauss map.

Built on: Stable Lagrangian Grassmannian; Symplectic vector bundle; Lagrangian subbundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CotangentLagrangian, after §2.3.  
Needed by 2 papers (not checked):

- [Mohammed Abouzaid, Sylvain Courte, Stéphane Guillermou, Thomas Kragh, *Twisted generating functions and the nearby Lagrangian conjecture*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0052): as Stable Lagrangian Gauss map (Lagrangian immersions into cotangent bundles)
- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Lagrangian Gauss map (relative version: Lagrangians in T*D^n⊂C^n equal to the zero section near ∂L=S^{n-1}, class in [L/S^{n-1},U/O]≅π_n(U/O))

### Stable Lagrangian Grassmannian

Also: U/O; Λ₀(C^∞).  
The stable Lagrangian Grassmannian is the direct limit of the Lagrangian Grassmannians Λ(C^m) under G↦R⊕G⊂C⊕C^m, with the direct-limit topology; it is homotopy equivalent to U/O=colim U(m)/O(m). Real Bott periodicity gives Ω(U/O)≃Z×BO, so U/O is a delooping of Z×BO.

Built on: Lagrangian Grassmannian; Classifying space of the stable orthogonal group; Delooping.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HomotopySpheres §4B.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HomotopySpheres).  
Status of the work: planned for HomotopySpheres, after §4B.1.  
Needed by 2 papers (not checked):

- [Mohammed Abouzaid, Sylvain Courte, Stéphane Guillermou, Thomas Kragh, *Twisted generating functions and the nearby Lagrangian conjecture*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0052): as Stable Lagrangian Grassmannian (direct limit of Λ₀(C^m))
- [Thomas Kragh, *Generating functions in \(\mathbb{R}^{2n}\) and the Hatcher–Waldhausen map*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01428-2): as Stable Lagrangian Grassmannian (U/O=colim U(n)/O(n), stabilized by a fixed Lagrangian line)

### Stationary cluster

A weighted cluster is stationary under fixed cell volumes if there are constants λ_i, normalized by Σλ_i=0, such that δ_XP=Σλ_iδ_XV_i for every allowed compactly supported ambient variation. For smooth interfaces this requires constant weighted interface curvatures H_(ij,μ)=λ_i-λ_j together with the junction force-balance condition.

Built on: Cluster; Weighted mean curvature.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GaussianIsoperimetryAndClusters, after §3.3.  
Needed by 2 papers (not checked):

- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Stationary cluster (interface-regular Gaussian clusters, extended admissible fields when required)
- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Stationary cluster (interface-regular unweighted clusters in R^n and S^n; constant interface curvatures λ_i-λ_j plus the distributional no-boundary condition)

### Steklov eigenvalue

Also: Weighted Steklov eigenvalue; Dirichlet-to-Neumann eigenvalue.  
For a compact connected Riemannian manifold M with smooth boundary and a positive smooth weight ρ on ∂M, the Steklov eigenvalues 0=σ₀(ρ)<σ₁(ρ)≤σ₂(ρ)≤… (with multiplicity) are the σ for which some nonzero f satisfies Δ_gf=0 in M and ∂_νf=σρf on ∂M; equivalently they are the eigenvalues of the weighted Dirichlet-to-Neumann map. Variationally σ_j(ρ) is the infimum, over (j+1)-dimensional spaces of smooth functions with linearly independent boundary restrictions, of the maximal Rayleigh quotient ∫_M|df|²dv_g/∫_{∂M}f²ρds_g.

Built on: Normal derivative.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [RiemannianGeometry §R5e](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (same).  
Needed by 2 papers (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Steklov eigenvalue (positive smooth densities ρ on ∂M, indexed from σ₀=0)
- [Mikhail Karpukhin, Daniel Stern, *From Steklov to Laplace: free boundary minimal surfaces with many boundary components*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0041): as Steklov eigenvalue (compact Riemannian surfaces with boundary, chiefly σ_1)

### Stiefel–Whitney class

Also: Stiefel–Whitney classes; w_i.  
The Stiefel–Whitney classes w_i(E)∈H^i(B;Z/2) of a real vector bundle E→B are characterised by naturality, the Whitney sum formula w(E⊕F)=w(E)w(F), w_0=1 and w_i=0 above the rank, and w₁ of the tautological line bundle over RP^∞ being nonzero; they can be built as w_i=Φ⁻¹Sq^iΦ(1) with Φ the Thom isomorphism. For oriented E, w₂(E) is the obstruction to a spin structure.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CharacteristicClasses §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (same); [CharacteristicClasses §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (narrower); [SpinGeometry §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpinGeometry) (narrower).  
Needed by 2 papers (not checked):

- [Matthias Kreck, Yang Su, *Mapping class group of manifolds which look like 3-dimensional complete intersections*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0036): as Stiefel–Whitney class (w₂ of oriented bundles via the Čech lifting cocycle)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Second Stiefel–Whitney class (w₂ of the tautological bundle over LGr and the background class from a polarization)

### Stopped Liouville manifold

Also: Stop; Stopped Liouville sector.  
A stopped Liouville manifold (X,𝔣) is a Liouville manifold or sector X with a closed subset 𝔣⊂∂∞X, the stop (for sectors contained in the interior of the ideal boundary). Objects and wrapping of the partially wrapped Fukaya category are required to avoid 𝔣 at infinity.

Built on: Liouville manifold; Liouville sector; Ideal contact boundary of a Liouville manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 2 papers (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Stop (arbitrary closed stops, in particular singular Legendrian stops in S*M)
- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Stop (closed stops in the interior of ∂∞X of sectors and Liouville manifolds)

### Strictly minimizing cone

An oriented area-minimizing n-cone is strictly minimizing in the quantitative vertex-avoidance convention if some c>0 gives M(S)≥M(C∩B₁)+cε^n for sufficiently small ε>0 and every admissible same-boundary competitor S in B₁ avoiding B_ε. The coefficient class and boundary orientation are inherited from the cone’s minimizing-current formulation.

Built on: Area-minimizing hypersurface; Geometric cone; Mass of a current.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [GeometricCurrents §G6.5a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (same).  
Needed by 2 papers (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Strictly minimizing cone (isolated area-minimizing hypercones with nonzero leading Hardt–Simon mode)
- [Gábor Székelyhidi, *Uniqueness of certain cylindrical tangent cones*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01445-1): as Strictly minimizing cone (Hardt–Simon quantitative convention with integer-multiplicity competitors)

### Strictly stable minimal cone

Also: Strictly stable cone.  
For an n-dimensional Euclidean minimal cone with smooth compact link Σ, strict stability means the lowest eigenvalue μ₁ of -(Δ_Σ+|A_Σ|²) is greater than -(n-2)²/4. Non-strict stability replaces > by ≥, and the criterion refers to normal compactly supported tests on the regular cone.

Built on: Geometric cone; Jacobi operator of a minimal hypersurface; Second fundamental form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MinimalSurfaces §7.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (same).  
Needed by 2 papers (not checked):

- [Nick Edelen, Luca Spolaor, *Regularity of minimal surfaces near quadratic cones*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.2): as Strictly stable cone (smooth-link quadratic and strongly integrable hypercones)
- [Gábor Székelyhidi, *Uniqueness of certain cylindrical tangent cones*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01445-1): as Strictly stable minimal cone (regular minimal hypercones in R^n (link dimension n-2), Hardt–Simon strict stability)

### Strictly star-shaped domain

Also: Smooth star-shaped domain; Domain with boundary transverse to the radial field.  
A smooth strictly star-shaped domain in R^(2n)=C^n is a bounded open set containing 0 whose smooth boundary is transverse to the radial vector field; equivalently {rz: z∈S^(2n−1), 0≤r<f(z)} for a smooth positive function f on the sphere. Its boundary is of restricted contact type: the Liouville form λ₀=(1/2)Σ(x_jdy_j−y_jdx_j) restricts to a contact form.

Built on: Contact form.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [ContactGeometry §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry).  
Status of the work: planned for ContactGeometry, after §4.3.  
Needed by 2 papers (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Smooth strictly star-shaped domain (the class A of such domains in C^n)
- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic initial data*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01258-0): as Star-shaped hypersurface (smooth, possibly noncompact Euclidean hypersurfaces with x·ν>0 (transverse to the radial field), not necessarily bounding a domain)

### Sub-Riemannian structure

Also: Sub-Riemannian manifold; Carnot–Carathéodory structure; Generalized (rank-varying) sub-Riemannian structure.  
A generalized sub-Riemannian structure on a smooth manifold M is a finitely generated C^∞(M)-submodule F⊂X(M) satisfying Hörmander’s condition, with a norm on each ev_x(F)⊂T_xM. The norm is the quotient of a Euclidean norm on a generating space (equivalently a Euclidean bundle U with a bundle map U→TM). The classical convention takes F to be the sections of a constant-rank bracket-generating distribution with a Riemannian metric on it.

Built on: Hörmander condition; Lie algebra of vector fields.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [YoungIntegrationAndRoughPaths §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YoungIntegrationAndRoughPaths).  
Status of the work: planned for DifferentialGeometry, after Layer 4.  
Needed by 2 papers (not checked):

- [Omar Mohsen, *Tangent groupoid and tangent cones in sub-Riemannian geometry*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0013): as Sub-Riemannian structure (weighted, rank-varying: filtration F^(i+1)=F^i+[F^i,F^1], generators of prescribed degree, quotient norms)
- [Stefan Wenger, Robert Young, *Constructing Hölder maps to Carnot groups*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1007): as Horizontal distribution (classical constant-rank case: the left-invariant distribution H_x=d(L_x)_e(V_1) spanned by the first stratum of a Carnot group)

### Super-rigid pseudoholomorphic curve

Also: Super-rigid curve.  
A simple closed connected pseudoholomorphic curve is super-rigid if it is immersed, has unparametrized Fredholm index zero, and every positive-degree holomorphic cover has normal Cauchy–Riemann operator with zero kernel. The quantifier includes degree one, unbranched covers and branched covers from arbitrary closed connected domains.

Built on: Fredholm index of a pseudoholomorphic curve; Multiple cover of a pseudoholomorphic curve; Normal Cauchy–Riemann operator; Simple pseudoholomorphic curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticStableMaps §2.24](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (same).  
Needed by 2 papers (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Super-rigid curve (symplectic target, local Gromov–Witten applications in dimension six)
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Super-rigidity (embedded curves with covers from possibly nodal stable domains; also super-rigidity of J)

### Support function

Also: Support function of a convex body.  
For a nonempty compact convex set K in a Euclidean space V, h_K(u)=sup_{x∈K}⟨x,u⟩. It is convex and positively homogeneous of degree one, determines K, and satisfies h_{K+L}=h_K+h_L; without a Euclidean structure it is a function on the dual space.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ConvexAnalysisAndDuality §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConvexAnalysisAndDuality) (wider); [MeanWidthAndCauchyFormulas §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MeanWidthAndCauchyFormulas) (same); [MeanWidthAndCauchyFormulas §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MeanWidthAndCauchyFormulas) (same).  
Needed by 2 papers (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Support function (convex bodies, with zero contribution for an empty slice)
- [Pazit Haim-Kislev, Yaron Ostrover, *A counterexample to Viterbo’s conjecture*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.5): as Support function (convex bodies with the origin interior, used as the asymmetric distance h_T(x−y))

### Support of a current

Also: spt T; Supp T; Mod-p support.  
The support of a current T on M is the complement of the largest open set U such that T(ω)=0 for every form ω compactly supported in U. For a flat chain modulo p, the mod-p support spt_p is defined in the same way from vanishing of the mod-p class on open sets; it can be strictly smaller than the support of an integer representative.

Built on: Current; Flat chain.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [GeometricCurrents §G4g](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (same).  
Needed by 2 papers (not checked):

- [Camillo De Lellis, Jonas Hirsch, Andrea Marchese, Luca Spolaor, Salvatore Stuvard, *Fine structure of the singular set of area-minimizing hypersurfaces modulo $p$*, Acta Mathematica 237 (2026), no. 1](https://doi.org/10.4310/acta.2026.v237.n1.a1): as Support of a current (ordinary support and mod-p support spt_p)
- [Zhenhua Liu, *On a conjecture of Almgren: area-minimizing submanifolds with fractal singular sets*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.3): as Support of a current (ordinary support)

### Surface

Also: Hyperbolic surface; Closed surface.  
A surface is a connected two-dimensional topological or smooth manifold, possibly with boundary; it is closed if compact with empty boundary, and of finite type if obtained from a closed surface by removing finitely many points and open disks. A hyperbolic surface carries a Riemannian metric of constant curvature −1, complete or with totally geodesic boundary as specified; closed orientable hyperbolic surfaces are the quotients Γ\H² by torsion-free uniform lattices Γ⊂PSL₂(R).

Built on: Uniform lattice.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TeichmullerGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (same); [MordellLawrenceVenkatesh §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (narrower); [TeichmullerGeometry §0.0f](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower); [GeometricTopology §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [ComplexCurveModuli §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexCurveModuli) (narrower); [TeichmullerGeometry §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Needed by 2 papers (not checked):

- [Jeremy Kahn, François Labourie, Shahar Mozes, *Surface groups in uniform lattices of some semi-simple groups*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a2): as Surface (closed connected oriented surfaces; hyperbolic ones as torsion-free cocompact quotients of H²)
- [Francisco Arana–Herrera, Aaron Calderon, *The shapes of complementary subsurfaces to simple closed hyperbolic multi-geodesics*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01364-7): as Closed orientable surface of genus g (closed connected oriented genus-g surface S_g (g≥2), and compact S_{g,b} with b boundary circles); Hyperbolic surface (hyperbolic surfaces: complete curvature −1 on closed S_g, or curvature −1 with totally geodesic boundary on S_{g,b})

### Symplectic Calabi–Yau manifold

Also: Symplectic Calabi–Yau 3-fold; Symplectic Calabi–Yau threefold; Symplectic manifold with vanishing first Chern class.  
A symplectic Calabi–Yau manifold is a symplectic manifold (X,ω) whose first Chern class c₁(TX,J), for any ω-compatible almost complex structure J, vanishes in H²(X;Z), together with (in Floer-theoretic usage) a chosen homotopy class of trivialization of the complex determinant line bundle det_C(TX,J)=Λ^n_C(TX,J). No integrable complex structure or metric is involved; the trivialization is what makes Maslov classes and Z-gradings well defined.

Built on: First Chern class; Determinant line bundle.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AnalyticStableMaps §2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps); [DGFloer §7.C](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer).  
Status of the work: planned for SymplecticGeometry.  
Needed by 2 papers (not checked):

- [Tobias Ekholm, Vivek Shende, *Skeins on branes*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.30): as Symplectic Calabi–Yau 3-fold (real dimension six with a fixed complex trivialization of det(TX))
- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Symplectic Calabi–Yau threefold (real dimension six, c₁=0 in integral cohomology)

### Symplectic capacity

Also: Normalized symplectic capacity; Relative symplectic capacity; Extrinsic symplectic capacity.  
A symplectic capacity on subsets of a symplectic manifold such as (C^n,ω₀) is a function c with values in [0,∞] that is monotone (c(A)≤c(A′) when A maps into A′ by a symplectomorphism or symplectic embedding), conformal (c(rA)=r²c(A)) and nontrivial (c(B)>0 and c(Z)<∞ for the unit ball B and unit cylinder Z). It is normalized if c(B)=c(Z)=π; intrinsic capacities are defined on all symplectic manifolds of a fixed dimension and monotone under symplectic embeddings, while relative ones use only ambient symplectomorphisms.

Built on: Symplectomorphism; Symplectic cylinder.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DGFloer §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer); [DGFloerPartII §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloerPartII).  
Status of the work: planned for SymplecticGeometry.  
Needed by 2 papers (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Symplectic capacity (relative capacities on open subsets of C^n, monotone under ambient symplectomorphisms); Normalized symplectic capacity (normalized capacities, c(B)=c(Z)=π)
- [Pazit Haim-Kislev, Yaron Ostrover, *A counterexample to Viterbo’s conjecture*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.5): as Symplectic capacity (all subsets of R^{2n})

### Symplectic cobordism

Also: Symplectic cobordism with cylindrical ends; Completed symplectic cobordism; Symplectic fibration cobordism.  
A completed symplectic cobordism from (Y₊,λ₊,ω₊) to (Y₋,λ₋,ω₋), contact or stable Hamiltonian manifolds, is a symplectic manifold (X,Ω) equal to a compact piece with ends [0,∞)×Y₊ and (−∞,0]×Y₋ on which Ω has the standard form built from the end data (e.g. d(e^sλ) or ω+ds∧λ). When X fibres over a surface with surface fibres, horizontal transport is the Ω-orthogonal complement of the vertical tangent spaces.

Built on: Stable Hamiltonian structure; Smooth oriented cobordism.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SymplecticFieldTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory) (narrower); [HeegaardFloer §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer) (narrower).  
Status of the work: planned for ContactGeometry, after §4.3.  
Needed by 2 papers (not checked):

- [Vincent Colin, Paolo Ghiggini, Ko Honda, *The equivalence of Heegaard Floer homology and embedded contact homology via open book decompositions II*, Publications mathématiques de l'IHÉS 139 (2024), no. 1](https://doi.org/10.1007/s10240-024-00146-w): as Symplectic cobordism (four-dimensional surface fibrations over punctured bordered surfaces between the HF strip end [0,1]×S and the PFH mapping-torus end)
- [Tobias Ekholm, Vivek Shende, *Skeins on branes*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.30): as Asymptotically cylindrical symplectic manifold and Lagrangian (completed filling with one convex contact end, possibly only asymptotically exact (d(e^tα)+ω₀), with Lagrangians cylindrical over Legendrians and cylindrical J)

### Symplectic cylinder

Also: Round cylinder Z(r); Z.  
The symplectic cylinder of radius r in C^n is Z(r)={z∈C^n:|z₁|<r}, the product of a disk of area πr² in the first coordinate plane with C^(n−1); Z denotes Z(1).

Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [HeegaardFloer §4.6f](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegaardFloer).  
Status of the work: planned for HeegaardFloer, after §4.6e.  
Needed by 2 papers (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Symplectic cylinder (open cylinders rZ in C^n)
- [Pazit Haim-Kislev, Yaron Ostrover, *A counterexample to Viterbo’s conjecture*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.5): as Symplectic cylinder (open or closed, value πr² for both)

### Symplectic ellipsoid

Also: Ellipsoid in C^n; E(a₁,…,a_n).  
For positive a₁,…,a_n, E(a₁,…,a_n)={z∈C^n: Σ_jπ|z_j|²/a_j<1}. An ellipsoid in C^n is the image of some E(a) under a linear symplectic isomorphism, equivalently the set where a positive definite quadratic form is less than 1 (Williamson's theorem).

Built on: Symplectomorphism.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SymplecticFieldTheory §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticFieldTheory); [ConvexityToric §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ConvexityToric).  
Status of the work: planned for SymplecticGeometry.  
Needed by 2 papers (not checked):

- [Alberto Abbondandolo, Gabriele Benedetti, Oliver Edtmair, *Symplectic capacities of domains close to the ball and Banach–Mazur geodesics in the space of contact forms*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0066): as Symplectic ellipsoid (open ellipsoids in C^n)
- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Symplectic ellipsoid (closed four-dimensional ellipsoids E(a,b) and balls B⁴(a)=E(a,a))

### Symplectic submanifold

Also: Symplectic immersion; Immersed symplectic surface.  
A submanifold S, or an immersion ι:S→M, of a symplectic manifold (M,ω) is symplectic if ω restricted to (pulled back to) each tangent space of S is nondegenerate; in particular S is even-dimensional, and a symplectic surface is canonically oriented by ω|_S.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [CotangentLagrangian §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/CotangentLagrangian) (narrower).  
Status of the work: planned for CotangentLagrangian, after §4.6.  
Needed by 2 papers (not checked):

- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Symplectic submanifold (immersed symplectic surfaces in 4-manifolds)
- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Symplectic hypersurface (closed, codimension two)

### Tangent cone of a current

Also: Tangent cone; Blow-up cone of a current; Flat tangent cone.  
For a current T in an open subset of ℝ^N and a point q, a tangent cone of T at q is any weak limit (under mass bounds, equivalently local flat limit) of the blow-ups (η_{q,r_i})_#T with η_{q,r}(x)=(x−q)/r and r_i↓0; no further rescaling is applied, the pushforward already including the Jacobian. For area-minimizing (or stationary) integral currents, monotonicity yields such limits and shows they are dilation-invariant integral currents; a tangent cone is flat when it is supported in a k-dimensional linear subspace.

Built on: Current; Integral current; Weak convergence of currents; Geometric cone; Area-minimizing current.  
Tau Ceti roadmaps: a roadmap defines it: the section was written for this entry and has been merged. Places: [GeometricCurrents §G4i](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents) (same).  
Needed by 2 papers (not checked):

- [Camillo De Lellis, Stefano Nardulli, Simone Steinbrüchel, *An Allard-type boundary regularity theorem for \(2d\) minimizing currents at smooth curves with arbitrary multiplicity*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00144-y): as Tangent cone of a current (area-minimizing integral 2-currents at boundary points); Flat tangent cone (flat tangent cone: support contained in a 2-plane (classified as a multiplicity-Q half-plane under the paper’s hypotheses))
- [Camillo De Lellis, Jonas Hirsch, Andrea Marchese, Luca Spolaor, Salvatore Stuvard, *Fine structure of the singular set of area-minimizing hypersurfaces modulo $p$*, Acta Mathematica 237 (2026), no. 1](https://doi.org/10.4310/acta.2026.v237.n1.a1): as Tangent cone (flat mod-p limits at interior points of mod-p area minimizers)

### Teichmüller metric

Also: Teichmüller distance.  
The Teichmüller distance between points [f:X→Y] and [g:X→Z] of T(X) is (1/2)inf log K(h), over quasiconformal maps h:Y→Z in the class of g∘f⁻¹ (homotopic through a bounded homotopy).

Built on: Teichmüller space; Maximal dilatation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [TeichmullerGeometry §7.5 Teichmüller's theorem and the Teichmüller metric](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Status of the work: planned for TeichmullerGeometry, after §7.5.  
Needed by 2 papers (checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Teichmüller metric (possibly infinite-type surfaces)
- [Huiping Pan, Michael Wolf, *Ray structures on Teichmüller space*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a2): as Teichmüller metric (closed surfaces; also fixes the topology for locally uniform convergence)

### Thom class

For an oriented real vector bundle E→B of rank r, the Thom class u∈H^r(E,E∖0;Z) is the unique class whose restriction to each fibre pair (E_b,E_b∖0) is the generator given by the orientation; cup product with u gives the Thom isomorphism. Rational and equivariant local versions are used for orbifold vector bundles.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [GeneralizedCohomology §4.3 Orientation data and Thom isomorphism (G4.3)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower); [Orbifolds §5.5 Thom classes, tubular neighbourhoods and Gysin maps (O5-T)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (narrower).  
Status of the work: planned for CharacteristicClasses, after §2.2.  
Needed by 2 papers (checked):

- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Thom class (oriented real bundles and orbibundles)
- [Alexander Kupers, Oscar Randal-Williams, *On diffeomorphisms of even-dimensional discs*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1040): as Thom class (topological Euclidean bundles, oriented or with local coefficients)

### Thurston measure

Also: μ_Th.  
The Thurston measure on ML(S) is the mapping-class-invariant measure in the Lebesgue class which, in the piecewise-linear charts given by weights on maximal train tracks, is Lebesgue measure normalized so that the lattice of integral weighted multicurves has covolume one. It is homogeneous of degree dim ML(S) under scaling.

Built on: Measured geodesic lamination; Train track; Mapping class group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 2 papers (checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Thurston measure (closed genus-g surfaces)
- [Francisco Arana–Herrera, Aaron Calderon, *The shapes of complementary subsurfaces to simple closed hyperbolic multi-geodesics*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01364-7): as Thurston measure (closed S_g, symplectic normalization)

### Torelli group

Also: Torelli subgroup.  
The Torelli group of a closed oriented manifold M is the kernel of the action of its mapping class group on (co)homology. For a surface it is the kernel of MCG(Σ)→Sp(H₁(Σ;Z)); in higher dimensions one specifies whether the action on the integral cohomology ring, on one degree, or on further structure (such as a quadratic form) is used.

Built on: Mapping class group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricTopology, after §3.4.  
Needed by 2 papers (checked):

- [Matthias Kreck, Yang Su, *Mapping class group of manifolds which look like 3-dimensional complete intersections*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0036): as Torelli group (kernel of the action of MCG(M) on H*(M;Z) for #^g(S³×S³)-type 6-manifolds)
- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Symplectic Torelli group (symplectic Torelli group: relative symplectomorphisms acting trivially on H_*(M;Z), with its identity component)

### Train track

A train track on a surface is an embedded finite graph with C¹ branches and a well-defined tangent line at each switch, with branches incident on both sides; its complementary regions must have negative generalized Euler characteristic (Euler characteristic minus half the number of cusps), excluding discs with at most two cusps and annuli without cusps. Nonnegative branch weights satisfying the switch conditions (equal sums on the two sides) determine a carried measured lamination.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §8.1.  
Needed by 2 papers (checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Train track (closed surfaces, with weight systems)
- [Francisco Arana–Herrera, Aaron Calderon, *The shapes of complementary subsurfaces to simple closed hyperbolic multi-geodesics*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01364-7): as Train track (maximal train tracks on closed S_g as PIL charts of ML_g)

### Transversality of smooth maps

Also: Transverse maps.  
Smooth maps f:P→Y and g:Q→Y are transverse if im df_p+im dg_q=T_yY whenever f(p)=g(q)=y; then the fibre product P×_Y Q is a smooth manifold of the expected dimension. The same condition is used for Banach manifolds together with Fredholm hypotheses.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [DeRhamCohomologyAndDuality §5.3 Relative perturbations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeRhamCohomologyAndDuality) (narrower).  
Status of the work: planned for DeRhamCohomologyAndDuality, after §5.3.  
Needed by 2 papers (checked):

- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Transversality (finite-dimensional maps and Banach/Fredholm moduli maps)
- [Danica Kosanović, Peter Teichner, *A new approach to light bulb tricks: Disks in 4-manifolds*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0036): as Transversality (maps of manifolds, including transversality to ∂X)

### Trapped surface

Also: Future trapped surface.  
A future trapped surface is a closed spacelike codimension-two submanifold for which both future null expansions are strictly negative everywhere. Outgoing and incoming choices may be positively rescaled without changing this condition; past trapped surfaces reverse the time orientation.

Built on: Null expansion; Spacelike submanifold; Time orientation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LorentzianGeometry §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same); [LorentzianGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LorentzianGeometry) (same).  
Needed by 2 papers (not checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Trapped surface (smooth spacelike two-spheres in Einstein–scalar spacetime)
- [Yannis Angelopoulos, Christoph Kehle, Ryan Unger, *Nonlinear stability of extremal Reissner–Nordström black holes in spherical symmetry*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10017): as Trapped surface (symmetry spheres in spherical symmetry: trapped, antitrapped and marginally trapped according to the signs of ∂_ur and ∂_vr)

### Twist knot

Also: Twist knot K_n; Knot 5_2 (three half-twists).  
The twist knot with n half-twists is obtained by closing a two-strand twist region with n half-twists by a clasp of two crossings; n=1,2,3,4 give the trefoil, the figure-eight knot, 5_2 and 6_1. Twist knots are two-bridge knots; signs of the twists and of the clasp (chirality) must be specified.

Built on: Link diagram.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [GeometricTopology §4.4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [GeometricTopology §4.2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower); [GeometricTopology §4.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (wider); [GeometricTopology §4.4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (wider).  
Needed by 2 papers (checked):

- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Knot 5_2 (three half-twists: the knot 5_2, chirality fixed by the paper's figure)
- [Irving Dai, Sungkyung Kang, Abhishek Mallick, JungHwan Park, Matthew Stoffregen, *The \((2,1)\)-cable of the figure-eight knot is not smoothly slice*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01286-w): as Figure-eight knot (the figure-eight knot 4_1 (two half-twists), amphicheiral)

### Uniformly two-convex hypersurface

A mean-convex hypersurface is uniformly two-convex if its two smallest principal curvatures satisfy λ₁+λ₂≥βH for one β>0 at all points. For a family or flow the same β must work at all times, whereas the unqualified strict two-convex condition only asks λ₁+λ₂>0.

Built on: Mean curvature; Mean-convex hypersurface; Principal curvature.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RiemannianManifoldsWithConvexBoundary, after §2.1.  
Needed by 2 papers (not checked):

- [Sigurd Angenent, Panagiota Daskalopoulos, Natasa Sesum, *Uniqueness of two-convex closed ancient solutions to the mean curvature flow*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.2): as Uniformly two-convex hypersurface (ancient mean curvature flows, n≥2)
- [Tang-Kai Lee, Jingze Zhu, *Arnold–Thom conjecture for the arrival time of surfaces*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0039): as Two-convex hypersurface (pointwise strict two-convexity λ₁+λ₂>0 of compact smooth hypersurfaces, uniform by compactness)

### Vertex boundary

Also: Outer vertex boundary; Boundary of a finite set of vertices; External neighbourhood of a vertex set; Outer neighbourhood; N_G(X).  
For a set S of vertices of a graph, its (outer) vertex boundary ∂S is the set of vertices not in S that are adjacent to a vertex of S. Variants use the inner vertex boundary or the edge boundary; for graphs of bounded degree these are comparable up to constants.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MarkovRandomFieldsAndAutoModels §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovRandomFieldsAndAutoModels) (narrower); [GraphConnectivityAndFlows §6.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphConnectivityAndFlows) (narrower).  
Status of the work: planned for GraphConnectivityAndFlows, after §1.5.  
Needed by 2 papers (checked):

- [Anthony Genevois, Romain Tessera, *Asymptotic geometry of lamplighters over one-ended groups*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01278-w): as Vertex boundary (finite vertex sets)
- [Nemanja Draganić, Richard Montgomery, David Munhá Correia, Alexey Pokrovskiy, Benjamin Sudakov, *Hamiltonicity of expanders: optimal bounds and applications*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10039): as External neighbourhood of a vertex set (simple graphs)

### Volume form

Also: Area form; Area form on a surface.  
On an oriented smooth n-manifold, a volume form is a nowhere-vanishing smooth n-form positive on oriented bases; it induces the positive measure A↦∫_Aω. In dimension two it is called an area form and is the same thing as a symplectic form.

Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [DifferentialGeometry §12.4 Volume form, density, measure.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry); [DifferentialGeometry §2.2 Preserving maps and top forms.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry).  
Status of the work: planned for DifferentialGeometry, after §2.2.  
Needed by 2 papers (checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Area form (area forms on the disc (dx∧dy/2π, total area 1/2) and on the sphere (dθ∧dz/4π, total area 1))
- [Jan Sbierski, *Lipschitz inextendibility of weak null singularities from curvature blow-up*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01387-0): as Lorentzian volume form (metric volume form √|det g| dx⁰∧…∧dxⁿ of an oriented Lorentzian manifold)

### Volume spectrum

Also: Sequence of p-widths.  
For a closed Riemannian (n+1)-manifold, its kth width is ω_k=inf_Φ sup_(x∈X)M(Φ(x)), where Φ ranges over cohomological k-sweepouts in the null-homologous mod-two n-cycle space with no concentration of mass and allowed finite parameter complexes. The sequence (ω_k)_(k≥1) is the volume spectrum, with the sweepout class and topology part of the definition.

Built on: Cohomological sweepout; Integral cycle space; Mass of a current; Uniform nonconcentration of mass.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 2 papers (not checked):

- [Xin Zhou, *On the Multiplicity One Conjecture in min-max theory*, Annals of Mathematics 192 (2020), no. 3](https://doi.org/10.4007/annals.2020.192.3.3): as Volume spectrum (finite cubical parameter domains, flat-continuous maps)
- [Yangyang Li, Zhihan Wang, *Minimal hypersurfaces for generic metrics in dimension 8*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01333-0): as Volume spectrum (closed eight-manifolds)

### Von Neumann dimension

Also: dim_N(G); Murray–von Neumann dimension; von Neumann trace.  
For a finitely generated Hilbert N(G)-module L⊂ℓ²(G)^n (a closed G-invariant subspace), dim_N(G) L=Σ_i⟨p(e_i),e_i⟩, where p is the orthogonal projection onto L and e_i is the unit vector at the identity in the i-th summand. It takes values in [0,n], is additive and is faithful.

Built on: Group von Neumann algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [VonNeumannAlgebras §V7.Dimension — embedding and index-set independence.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Status of the work: planned for VonNeumannAlgebras, after §V8.GroupApplications.  
Needed by 2 papers (checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Von Neumann dimension (Hilbert submodules of ℓ²(G)^n)
- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Von Neumann dimension (closed invariant subspaces of ℓ²(Γ)^r, harmonic L²-homology)

### Voronoi cell

For a site x_i in a finite set of distinct points of a metric space, its closed Voronoi cell is {x:d(x,x_i)≤d(x,x_j) for all j}. In Euclidean space its interior is described by strict inequalities against all other sites, yielding disjoint open cells with omitted tie boundaries.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [RandomTessellations §1.2 Voronoi tessellations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomTessellations) (narrower); [GaussianIsoperimetryAndClusters §4.2 Simplicial clusters in a Euclidean space](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaussianIsoperimetryAndClusters) (narrower).  
Status of the work: defined in RandomTessellations §1.2.  
Needed by 2 papers (not checked):

- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Voronoi cell (open Euclidean cells, equidistant sites for Gaussian simplicial clusters)
- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Voronoi cell (open Euclidean cells; equidistant sites on the unit sphere)

### Weakly conformal map

Also: Branched conformal immersion; Conformal map with degenerate points.  
A C¹ map u from a Riemannian surface (M,g) to a Riemannian manifold (P,h) is weakly conformal if u*h=½|du|_g²g, i.e. du is conformal wherever it is nonzero and may vanish. Nonconstant weakly conformal harmonic maps have isolated zeros of du (branch points) and are conformal immersions elsewhere.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MinimalSurfaces §10.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces).  
Status of the work: planned for DifferentialGeometry, after §12.1.  
Needed by 2 papers (checked):

- [Mikhail Karpukhin, Daniel Stern, *From Steklov to Laplace: free boundary minimal surfaces with many boundary components*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0041): as Weakly conformal map (smooth maps of Riemannian surfaces into spheres or balls)
- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Weakly conformal map (smooth equivariant maps to symmetric spaces)

### Weighted divergence

For a Riemannian density dμ=e^(-W)dvol, the weighted divergence is div_μX=e^W div_g(e^(-W)X)=div_gX-⟨∇W,X⟩. It is the divergence compatible with integration against μ; for standard Gaussian measure on Euclidean space it is div X-⟨x,X⟩.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [GaussianIsoperimetryAndClusters §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaussianIsoperimetryAndClusters) (narrower).  
Status of the work: planned for RicciFlow, after §1.2.  
Needed by 2 papers (not checked):

- [Emanuel Milman, Joe Neeman, *The Gaussian Double-Bubble and Multi-Bubble Conjectures*, Annals of Mathematics 195 (2022), no. 1](https://doi.org/10.4007/annals.2022.195.1.2): as Weighted divergence (Gaussian cluster variations)
- [Tobias Holck Colding, William P. Minicozzi II, *Singularities of Ricci flow and diffeomorphisms*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00157-1): as Weighted divergence (weight e^{−f}, on vector fields and on symmetric two-tensors)

### Weil–Petersson quasicircle

Also: Weil–Petersson curve; WP curve.  
A Weil–Petersson quasicircle is a planar quasicircle whose interior conformal parametrization f:D→Ω satisfies log f′ in the holomorphic Dirichlet space. Equivalently ∫_D|f″/f′|²dxdy<∞; a logarithm exists since f′ is nonzero and the disk is simply connected.

Built on: Dirichlet space; Quasicircle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TeichmullerGeometry, after §7.4.  
Needed by 2 papers (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Weil–Petersson curve (bounded planar complementary domain)
- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Weil–Petersson quasicircle (curves on the sphere, either side; characterized by welding in T_0(1) or ∫_D|S(f)|²ρ_D⁻¹<∞)

### Zariski-dense subgroup

Also: Zariski dense subgroup; Zariski dense representation; Zariski closure.  
A subgroup Γ of the real points G(R) of a linear algebraic group G (e.g. SL_n) is Zariski dense if its Zariski closure is G, i.e. every polynomial function on G vanishing on Γ vanishes on all of G. For a projective group such as PSL_n(R) one uses the quotient algebraic group, equivalently the preimage of Γ in SL_n(R) (or SL^±_n(R)).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ArithmeticGaloisRepresentations §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (same); [Neuromanifolds §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Neuromanifolds) (narrower).  
Needed by 2 papers (checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Zariski-dense subgroup (subgroups of SL_(d+1)(R) and PSL_(d+1)(R))
- [Konstantinos Tsouvalas, *ROBUST QUASI-ISOMETRIC EMBEDDINGS INAPPROXIMABLE BY ANOSOV REPRESENTATIONS*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0064): as Zariski dense subgroup (subgroups and representations dense in SL_m(K), real polynomials for K=R)

### Θ-positive structure

Also: Positive structure relative to Θ; Θ-positivity; Theta-positive structure.  
For a real semisimple Lie group G and a subset Θ of simple restricted roots, G admits a Θ-positive structure (Guichard–Wienhard) if for each β∈Θ the identity component L_Θ° of the Levi subgroup preserves a sharp open convex cone in the L_Θ°-module u_β⊂u_Θ; this produces an L_Θ°-invariant semigroup U_Θ^{>0}⊂U_Θ such that, for the flags x,y fixed by P_Θ and P_Θ^opp, the orbit U_Θ^{>0}·y is a connected component of the set of flags transverse to both x and y. The groups admitting one are the split real forms (Θ=Δ), Hermitian groups of tube type, groups locally isomorphic to SO(p,q), and certain exceptional real forms.

Built on: Unipotent radical; Levi subgroup; Flag variety; Opposite parabolic subgroups.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RealSemisimpleLieGroups, after §4.4.  
Needed by 2 papers (checked):

- [Olivier Guichard, François Labourie, Anna Wienhard, *Positivity and representations of surface groups*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10022): as Θ-positive structure (operative characterization: a semigroup N⊂U_Θ whose orbit of y is a component of Ω_x∩Ω_y)
- [Steven Bradlow, Brian Collier, Oscar García-Prada, Peter B. Gothen, André Oliveira, *A general Cayley correspondence and higher rank Teichmüller spaces*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.1): as Θ-positive structure (the four families of positive structures in the input)

### (G,X)-structure

Also: Geometric structure; (G,X)-manifold; Locally homogeneous structure.  
For a Lie group G acting transitively and analytically on a manifold X (so an element is determined by its restriction to an open set), a (G,X)-structure on a manifold M is a maximal atlas of charts into X whose transition maps are locally restrictions of elements of G; real projective structures are the case (PGL(d+1,R),RP^d), or (SL^±(d+1,R),S^d) on the sphere of rays. On manifolds with boundary or corners one uses charts into closed half-spaces of X bounded by totally geodesic hypersurfaces (respectively intersections of such half-spaces), giving (G,X)-manifolds with totally geodesic boundary and corners.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for GeometricTopologyPartII, after §1.1.  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Geometric structure (general (G,X) with G acting transitively, analytically, effectively); Projective structure (real projective structures: X=RP^d or its ray-sphere lift, projective linear transition maps); Totally geodesic boundary (projective structures with totally geodesic boundary (charts into projective half-spaces) and codimension-two corners (intersections of two half-spaces))

### Abelian differential

Also: Holomorphic one-form; Holomorphic abelian differential.  
An abelian differential on a Riemann surface is a holomorphic section of its canonical bundle, locally f(z)dz with f holomorphic and f(z(w))z′(w)dw under coordinate change. On a closed surface of genus g they form a g-dimensional space, and a nonzero one has 2g−2 zeros counted with multiplicity.

Built on: Canonical bundle; Holomorphic section.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularForms §10B](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularForms) (narrower); [ComplexManifolds §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexManifolds) (wider); [ComplexKahlerGeometry §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (wider).  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Holomorphic abelian differential (closed Riemann surfaces)

### Absolute continuity on lines

Also: ACL property.  
A map on an open subset of R^n is absolutely continuous on lines if, on every compact coordinate box in the domain, its restriction to almost every line parallel to each coordinate axis is absolutely continuous on the corresponding segment. For vector-valued maps the requirement is componentwise.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [QuasiregularMaps §5.1 `ACL` and `ACL^p` maps](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuasiregularMaps) (narrower).  
Status of the work: defined in QuasiregularMaps §5.1.  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Absolute continuity on lines (planar quasiconformal homeomorphisms)

### Absolutely continuous curve in a manifold

Also: AC curve; Absolutely continuous path.  
A curve c:[a,b]→M in a smooth manifold is absolutely continuous if φ∘c is absolutely continuous on every subinterval mapped into the domain of a chart φ. Then c is differentiable almost everywhere, its derivative is locally integrable in charts, and φ∘c is the integral of its derivative.

Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [OptimalTransport §8.1 Absolutely continuous curves and compactness](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport); [RiemannianGeometry §R3.1. H¹ paths and the speed topology](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry).  
Status of the work: planned for RiemannianGeometry, after §R3.1.  
Needed by 1 paper (not checked):

- [Omar Mohsen, *Tangent groupoid and tangent cones in sub-Riemannian geometry*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0013): as Absolutely continuous curve in a manifold (curves [0,1]→M)

### Action filtration on periodic Floer homology

Also: PFH action filtration; PFH action.  
On twisted PFH generators (α,Z) the action is ∫_Zω_φ, where ω_φ is the closed two-form on the mapping torus induced by the area form. The differential does not increase action, so generators of action at most L span a subcomplex, giving filtered PFH and PFH spectral invariants.

Built on: Periodic Floer homology.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap EmbeddedContactHomologyDictionary ([pull request #6433](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6433), open).  
Needed by 1 paper (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as PFH action filtration (twisted PFH of sphere maps)

### Action level of a Floer chain

Also: Support of a Floer chain; λ_H(σ); Action filtration.  
For σ=Σa_x̂x̂ in the Hamiltonian Floer complex, its support is {x̂:a_x̂≠0} and its action level is λ_H(σ)=max{A_H(x̂): x̂ in the support} (−∞ for σ=0), the maximum existing by Novikov finiteness. The chains of level below a form subcomplexes (the action filtration), used to define spectral invariants.

Built on: Hamiltonian Floer complex; Hamiltonian action functional.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DGFloer §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower).  
Status of the work: planned for DGFloer, after §7.C.6d.  
Needed by 1 paper (not checked):

- [Dustin Connery-Grigg, *Hamiltonian Floer theory on surfaces: linking, positively transverse foliations and spectral invariants*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01274-0): as Support and level of a Floer chain (support and level of chains in CF_*(H,J))

### Action spectrum of a Hamiltonian

Also: Hamiltonian action spectrum; Higher-order action spectrum.  
For a one-periodic Hamiltonian H on (M,ω), the action of a capped one-periodic orbit (z,u) is A_H(z,u)=∫_0^1H(t,z(t))dt±∫_Du*ω, the sign fixed by the convention for X_H, and Spec(H) is the set of these actions. The order-d spectrum Spec_d(H) is the union over compositions d=k₁+…+k_j of the sums Spec(H^(#k₁))+…+Spec(H^(#k_j)), where H#G(t,x)=H(t,x)+G(t,(φ_H^t)⁻¹x) generates φ_H^tφ_G^t.

Built on: Capped periodic orbit; Hamiltonian flow.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DGFloer, after §7.C.1.  
Needed by 1 paper (not checked):

- [Daniel Cristofaro-Gardiner, Vincent Humilière, Sobhan Seyfaddini, *Proof of the simplicity conjecture*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.3): as Hamiltonian action spectrum (S², sign +∫u*ω matching ω(X_H,·)=dH; cappings kept for disc-supported maps)

### Acylindrical action on a tree

Also: k-acylindrical action; Acylindrical splitting.  
An action of a group on a simplicial tree is k-acylindrical if every subset of diameter at least k (equivalently every edge path of length k) has finite pointwise stabilizer, and acylindrical if it is k-acylindrical for some k. It is the tree case of Bowditch’s acylindricity for actions on metric spaces.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FreeGroupsAndLimitGroups §10.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeGroupsAndLimitGroups).  
Status of the work: planned for FreeGroupsAndLimitGroups, after §4.6.  
Needed by 1 paper (not checked):

- [Marco Linton, *One-relator hierarchies*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0040): as Acylindrical tree action (finite (not necessarily trivial) stabilizers)

### Adjoint trace field

Also: Trace field; Field of definition of a lattice; Invariant trace field (for PSL(2)).  
For a subgroup Γ of a semisimple real Lie group G with adjoint representation Ad, the adjoint trace field is the subfield Q(tr Ad(γ): γ∈Γ) of R. For an irreducible arithmetic lattice it is a number field equal to the field of definition k of the arithmetic structure (Vinberg); for G=PSL(2,R) or PSL(2,C) it is the invariant trace field Q(tr²γ).

Built on: Arithmetic lattice; Lattice in a locally compact group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ArithmeticFuchsianGroups §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticFuchsianGroups) (narrower).  
Status of the work: planned for ArithmeticFuchsianGroups, after §1.3.  
Needed by 1 paper (not checked):

- [Mikołaj Frączyk, Sebastian Hurtado, Jean Raimbault, *Topological complexity of arithmetic locally symmetric spaces*, Inventiones mathematicae 244 (2026), no. 1](https://doi.org/10.1007/s00222-025-01394-1): as Adjoint trace field (irreducible arithmetic lattices; defines the arithmetic degree [k:Q])

### Adjointable operator

Also: Adjointable map; L_A(E,F).  
A map T:E→F between Hilbert A-modules is adjointable if there is T*:F→E with ⟨Tx,y⟩=⟨x,T*y⟩ for all x∈E, y∈F; such T is automatically A-linear and bounded, and the adjointable operators on E form a C*-algebra L_A(E). Not every bounded A-linear map is adjointable.

Built on: Hilbert C*-module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HilbertModules §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModules) (same); [HilbertModules §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModules) (same).  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Adjointable operator (real Hilbert modules)

### ADM mass

Also: Arnowitt–Deser–Misner mass; Mass of an asymptotically flat end; m(g).  
For an asymptotically flat end of a Riemannian n-manifold with chart x, m(g)=lim_{r→∞}(2(n−1)ω_{n−1})^{−1}∫_{|x|=r}Σ_{i,j}(∂_ig_ij−∂_jg_ii)ν^j dA, with ν the Euclidean outward unit normal, dA the Euclidean area element of the coordinate sphere and ω_{n−1} the area of the unit (n−1)-sphere (constant 1/(16π) for n=3). The limit exists and is independent of the asymptotically flat chart when σ>(n−2)/2 and the scalar curvature is integrable (Bartnik, Chruściel).

Built on: Asymptotically flat end; Asymptotically flat manifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PositiveMass §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveMass) (same); [PositiveMass §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveMass) (same).  
Needed by 1 paper (not checked):

- [Conghan Dong, Antoine Song, *Stability of Euclidean 3-space for the positive mass theorem*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01302-z): as ADM mass (n=3, σ>1/2, integrable scalar curvature, Euclidean coordinate spheres)

### Admissible cut in Heegaard Floer theory

Also: Admissible cut.  
For an oriented four-dimensional cobordism W with b₂⁺(W)>1, an admissible cut is a separating closed three-manifold N giving W=W₁∪_N W₂ with b₂⁺(W₁),b₂⁺(W₂)>0 and zero connecting map H¹(N;Z)→H²(W;Z). The cut is part of the auxiliary data for defining a mixed cobordism map.

Built on: Positive index of the intersection form; Smooth oriented cobordism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HeegaardFloer, after §6.9.  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Admissible cut (twice-punctured closed four-manifold)

### Affine algebraic structure of a Kähler cone

Also: Affine algebraic completion of a Kähler cone; Affine variety of a Kähler cone.  
For a Kähler cone C with compact link, the ring R of holomorphic functions on C of polynomial growth in r is finitely generated (van Coevering), and C∪{o} is the smooth part plus apex of the normal affine variety Spec R. The Reeb torus acts algebraically on it after complexification, with positive weights on R. This affine variety is uniquely determined by the cone.

Built on: Kähler cone; Reeb torus; Analytification.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Affine algebraic completion of a Kähler cone (general)

### Affine cone over a polarized variety

Also: Anticanonical affine cone; Section-ring cone.  
For a projective variety D with an ample line bundle L, the affine cone is C(D,L)=Spec ⊕_(m≥0)H⁰(D,L^m). Away from its vertex it is the total space of L⁻¹ minus the zero section, and it is obtained by contracting the zero section of L⁻¹. For L=-K_D it is the anticanonical cone, obtained from the total space of K_D.

Built on: Canonical bundle; Blow-up of a complex manifold at a point.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII); [CrystallineCohomologyPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomologyPartII); [PurityForFlatCohomology §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §3.3.  
Needed by 1 paper (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Anticanonical affine cone (D=Bl_p P², L=-K_D)

### Affine Coxeter group

Also: Affine type; Affine Coxeter diagram; Affine Artin group; Euclidean Coxeter group.  
A connected Coxeter diagram, and its Coxeter and Artin groups, is of affine type if its Coxeter group is an irreducible affine reflection group, generated by the reflections in the facets of a Euclidean simplex (an interval for Ã₁); equivalently the bilinear form B(α_s,α_t)=−cos(π/m_st) of the canonical representation is positive semidefinite and degenerate. The connected affine diagrams are Ã_n, B̃_n, C̃_n, D̃_n, Ẽ_6, Ẽ_7, Ẽ_8, F̃_4, G̃_2 and Ã₁ (m=∞).

Built on: Coxeter diagram.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ReflectionInvariantTheory §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReflectionInvariantTheory); [McKaySkewGroup §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/McKaySkewGroup); [LineSystemsAndSwitching §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LineSystemsAndSwitching).  
Status of the work: planned for RootSystems, after §3.5.  
Needed by 1 paper (not checked):

- [Jingyin Huang, *Labeled four cycles and the \(K(\pi ,1)\)-conjecture for Artin groups*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01294-w): as Affine type (families B̃, D̃, Ẽ, F̃ given as explicit Coxeter matrices)

### Affine half-space

Also: Open half-space; Closed half-space; Half-space with a given boundary point.  
For a point x of Euclidean space R^N and a unit vector u, the open affine half-space H(x,u)={y: ⟨y−x,u⟩>0} has boundary hyperplane x+u^⊥ through x; its complement R^N∖H(x,u)={y: ⟨y−x,u⟩≤0} is the complementary closed half-space. More generally a half-space of a real affine space is a set {ℓ>c} or {ℓ≥c} for a nonzero linear functional ℓ and a constant c.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [TopologicalCombinatorics §Half-spaces and bisection.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalCombinatorics) (narrower).  
Status of the work: defined in TopologicalCombinatorics.  
Needed by 1 paper (not checked):

- [Ian Fleschler, Xavier Tolsa, Michele Villa, *Carleson’s \(\varepsilon ^{2}\) conjecture in higher dimensions*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01337-w): as Affine half-space (open half-space in R^(n+1) with x on its boundary hyperplane; spherical caps S(x,r)∩H and S(x,r)∖H)

### Affine symplectic group in characteristic two

Also: ASp_κ(V); Gurevich–Hadani affine symplectic group.  
For a symplectic space (V,b) over a finite field κ of characteristic two, let H be the Gurevich–Hadani central extension of V by Z/4, a Heisenberg-type group whose commutator pairing is the trace form Tr_{κ/F₂}b. ASp_κ(V) is the group of automorphisms of H that are trivial on the centre Z/4 and induce κ-linear maps of H/(Z/4)=V; it is an extension 1→Hom_{F₂}(V,F₂)→ASp_κ(V)→Sp_κ(V)→1, not the semidirect product V⋊Sp_κ(V).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MetaplecticAutomorphicFormsPartII, after §1.1.  
Needed by 1 paper (not checked):

- [Will Sawin, Melanie Matchett Wood, *Finite quotients of 3-manifold groups*, Inventiones mathematicae 237 (2024), no. 1](https://doi.org/10.1007/s00222-024-01262-4): as Affine symplectic group (the paper's explicit Z/4 extension; kernel identified with Hom_κ(V,κ) via trace)

### Albanese map

Also: Abel–Jacobi map.  
For a compact Kähler manifold X with basepoint x₀, alb_{x₀}:X→Alb(X), x↦(α↦∫_{x₀}^xα) modulo periods, is a well-defined holomorphic map; another basepoint composes it with a translation, and every holomorphic map to a complex torus sending x₀ to 0 factors uniquely through it by a homomorphism.

Built on: Albanese torus.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [LogicAndDefinabilityInNumberTheoryPartII §0.8a Albanese varieties over a field](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheoryPartII) (narrower); [JacobianChallenge §F.1 Abel–Jacobi and the Albanese property](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallenge) (narrower).  
Status of the work: planned for ComplexKahlerGeometry, after §7.6.  
Needed by 1 paper (not checked):

- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Albanese map (closed Kähler manifolds)

### Albanese torus

Also: Albanese variety; Alb(X).  
For a compact Kähler manifold X, Alb(X)=H⁰(X,Ω¹_X)^∨/Λ, where Λ is the image of H₁(X;Z) under γ↦(α↦∫_γα); Λ is a lattice (torsion maps to zero), so Alb(X) is a complex torus of dimension h^{1,0}(X)=b₁(X)/2.

Built on: Complex torus; Holomorphic differential form; Kähler metric.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [LogicAndDefinabilityInNumberTheoryPartII §0.8a Albanese varieties over a field](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheoryPartII) (narrower).  
Status of the work: planned for ComplexKahlerGeometry, after §7.6.  
Needed by 1 paper (not checked):

- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Albanese torus (closed Kähler manifolds)

### Alexander polynomial

Also: Δ_K(t); Symmetrized Alexander polynomial; Conway-normalized Alexander polynomial.  
For a knot K⊂S³ with Seifert matrix V, Δ_K(t)=det(t^{1/2}V−t^{−1/2}Vᵀ)∈Z[t,t⁻¹] in the Conway normalization: it is symmetric under t↦t⁻¹, satisfies Δ_K(1)=1 and does not depend on the Seifert surface or basis. Without normalization it is the order of the Alexander module of K, defined up to units ±t^k.

Built on: Seifert matrix.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [GeometricTopology §Polynomial normalizations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [CombinatorialHeegaardFloer §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CombinatorialHeegaardFloer) (narrower).  
Needed by 1 paper (not checked):

- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Alexander polynomial (knots in S³, Conway normalization; degree compared with the Seifert genus)

### ALG model end

Also: Standard ALG model space; C_{β,τ,L}(R).  
For (β,τ) in the finite list β∈{1/2,1/6,5/6,1/4,3/4,1/3,2/3} (τ in the upper half-plane arbitrary for β=1/2, and τ=i or e^{2πi/3} as dictated otherwise) and L>0, the ALG model end C_{β,τ,L}(R) is the quotient of {(U,V): arg U∈[0,2πβ], |U|>R}⊂C×(C/(LZ+LτZ)) by (U,V)∼(e^{2πiβ}U,e^{−2πiβ}V), with the flat metric |dU|²+|dV|² and hyperkähler triple ω₁=(i/2)(dU∧dŪ+dV∧dV̄), ω₂+iω₃=dU∧dV.

Built on: Hyperkähler manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HyperkahlerAndQuaternionKahlerGeometryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Gao Chen, Jeff Viaclovsky, Ruobing Zhang, *Torelli-type theorems for gravitational instantons with quadratic volume growth*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0020): as Standard ALG model space (Table 2.1 parameters)

### ALG* model end

Also: Standard ALG* model space; M_{2ν}(R); I*_ν model end.  
For ν∈Z_{>0}, κ₀∈R, L>0 and R>exp((π/ν)(1−κ₀)), the ALG*_ν model end is the quotient by the involution ι of (R,∞)×Nil³_{2ν} with the Gibbons–Hawking metric g=V(dr²+r²dθ₁²+dθ₂²)+V^{−1}Θ², where V=κ₀+(ν/π)log r and Θ=(ν/π)(dθ₃−θ₂dθ₁), together with its Gibbons–Hawking triple, all scaled by L²; s=rV^{1/2} is its radial function.

Built on: Heisenberg nilmanifold; Gibbons–Hawking ansatz.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HyperkahlerAndQuaternionKahlerGeometryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Gao Chen, Jeff Viaclovsky, Ruobing Zhang, *Torelli-type theorems for gravitational instantons with quadratic volume growth*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0020): as Standard ALG* model space (general)
