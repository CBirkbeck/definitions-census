# Geometry & topology: definitions 1301 to 1400 of 1633

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Pseudoholomorphic map with Lagrangian boundary

Also: J-holomorphic curve with Lagrangian boundary; Open pseudoholomorphic curve; Holomorphic curve with boundary on a Lagrangian.  
For an almost complex manifold (X,J) and a totally real (typically Lagrangian) submanifold L, a pseudoholomorphic map with boundary on L is a smooth map u:(S,∂S)→(X,L) from a bordered Riemann surface (S,j) satisfying du∘j=J∘du. When curves rather than maps are meant, maps differing by a biholomorphism of the domains are identified; embeddedness, connectedness of the domain and relative homology class are further data.

Built on: Bordered Riemann surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PseudoholomorphicCurveAnalysis §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudoholomorphicCurveAnalysis) (wider).  
Needed by 1 paper (not checked):

- [Tobias Ekholm, Vivek Shende, *Skeins on branes*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.30): as J-holomorphic curve with Lagrangian boundary (bordered, possibly disconnected domains in symplectic Calabi–Yau 3-folds with Maslov-zero L)

### Puiseux characteristic

Also: Puiseux pairs; Characteristic exponents; Characteristic Puiseux exponents.  
For an irreducible plane curve germ with Puiseux parametrisation x=t^m, y=Σ a_i t^{m_i} (a_i≠0, m the multiplicity), the characteristic exponents are β₁= the least m_i not divisible by m, e₁=gcd(m,β₁), and recursively β_{k+1}= the least m_i not divisible by e_k, e_{k+1}=gcd(e_k,β_{k+1}), until e_g=1; (m;β₁,…,β_g) is the Puiseux characteristic. The Puiseux pairs (n_i,d_i) satisfy m=d₁⋯d_g and β_i=n_i d_{i+1}⋯d_g.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FormalLaurentPuiseux, after §5.3.  
Needed by 1 paper (not checked):

- [Dusa McDuff, Kyler Siegel, *Singular algebraic curves and infinite symplectic staircases*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01359-4): as Puiseux pairs (irreducible plane curve germs; a (p,q)-cusp has the single pair (p,q))

### Pullback of a Cauchy–Riemann operator

Also: Pullback Cauchy–Riemann operator; φ*D.  
For a real Cauchy–Riemann operator D on E→Σ and a nonconstant holomorphic map φ:Σ′→Σ, φ*D is the real Cauchy–Riemann operator on φ*E determined by φ*D(φ*s)=φ*(Ds); locally, if D=∂̄+A then φ*D=∂̄+φ*A. For nodal Σ′ it acts on sections over the normalization that agree at both preimages of each node, with values in (0,1)-forms on the normalization.

Built on: Real Cauchy–Riemann operator; Nodal Riemann surface; Bundle-valued (0,1)-form.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AnalyticStableMaps §0.8 Normal operators of branched covers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower).  
Status of the work: planned for AnalyticStableMaps, after §1.1.  
Needed by 1 paper (not checked):

- [Shaoyun Bai, Mohan Swaminathan, *Bifurcations of embedded curves and toward an extension of Taubes’s Gromov invariant to Calabi–Yau 3-folds*, Duke Mathematical Journal 173 (2024), no. 15](https://doi.org/10.1215/00127094-2023-0070): as Pullback Cauchy–Riemann operator (normal operators of embedded curves pulled back by stable holomorphic maps, nodal sources allowed)

### Pullback of a differential form by a Lipschitz map

Also: Pullback by a Lipschitz map; Lipschitz pullback of forms.  
For a locally Lipschitz map f:M→N between smooth manifolds and a continuous (e.g. smooth) k-form ω on N, f*ω is the measurable k-form on M defined almost everywhere by (f*ω)_x(v₁,…,v_k)=ω_{f(x)}(Df_x v₁,…,Df_x v_k), using the derivative that exists almost everywhere by Rademacher’s theorem. It is locally bounded, independent of charts up to null sets, agrees with the classical pullback for C¹ maps, and can be integrated over compact sets.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SobolevMapsBetweenManifolds §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevMapsBetweenManifolds) (wider).  
Needed by 1 paper (not checked):

- [Aleksandr Berdnikov, Larry Guth, Fedor Manin, *Degrees of maps and multiscale geometry*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2023.33): as Pullback by a Lipschitz map (smooth forms on closed Riemannian manifolds pulled back by Lipschitz maps)

### Pullback of a smooth valuation

Also: Restriction of a valuation; Pullback of a valuation.  
For a smooth embedding e:M→N and a smooth valuation φ on N, the pullback e*φ(A)=φ(e(A)) on compact submanifolds with corners A⊂M is a smooth valuation on M; for an inclusion it is the restriction φ|_M, and restriction to an open subset U uses only sets contained in U. Translation-invariant smooth valuations on V are first regarded as smooth valuations on the manifold V.

Built on: Smooth valuation on a manifold; Smooth translation-invariant valuation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integral geometry and geometric tomography: star bodies and intersection bodies, Brascamp–Lieb data, smooth valuations and Crofton measures, and simple manifolds for geodesic X-ray transforms.  
Needed by 1 paper (not checked):

- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Restriction of a valuation (smooth embeddings, linear subspaces and open subsets; translation-invariant valuations restricted to curved submanifolds)

### Pushforward functor of wrapped Fukaya categories

Also: Inclusion functor of Liouville sectors; Covariant functoriality.  
For an inclusion of Liouville sectors or stopped Liouville manifolds X↪X′ under which branes and allowed wrappings of X remain allowed in X′, the pushforward functor W(X,𝔣)→W(X′,𝔣′) sends a brane to its image; it is defined on directed categories with compatible Floer data and descends through the localizations at continuation elements.

Built on: Partially wrapped Fukaya category; Liouville sector; Localization of an A-infinity category.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Pushforward functor of wrapped Fukaya categories (open cotangent inclusions with compatible stops)

### Q-valued Sobolev map

Also: W^(1,2) Q-valued function; Almgren Sobolev Q-valued map.  
A map u:Ω→A_Q(R^n), Ω⊂R^m, is in W^(1,2) if there are ψ_j∈L²(Ω) such that for every Lipschitz φ:A_Q(R^n)→R, φ∘u∈W^(1,2) with |∂_j(φ∘u)|≤Lip(φ)ψ_j a.e.; its Dirichlet energy Dir(u) is the integral of the squared a.e. approximate differential, equivalently computed from the minimal ψ_j. For n=1 this holds iff the ordered sheets a_1≤…≤a_Q are scalar W^(1,2) functions, and Dir(u)=Σ_i∫|∇a_i|².

Built on: Unordered Q-tuple.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: calculus of variations and geometric measure theory: Almgren's multiple-valued functions, min-max theory of minimal hypersurfaces, integral functionals with nonstandard growth, and knot energies.  
Needed by 1 paper (not checked):

- [Camillo De Lellis, Jonas Hirsch, Andrea Marchese, Luca Spolaor, Salvatore Stuvard, *Fine structure of the singular set of area-minimizing hypersurfaces modulo $p$*, Acta Mathematica 237 (2026), no. 1](https://doi.org/10.4310/acta.2026.v237.n1.a1): as Q-valued Sobolev map (real target, via ordered sheets)

### Quadratic refinement

Also: Quadratic form refining a bilinear form; Quadratic enhancement.  
For an abelian group H (often an F₂-vector space such as H/2H) with a bilinear form ⟨·,·⟩ valued mod 2, a quadratic refinement is a function q:H→Z/2 with q(u+v)=q(u)+q(v)+⟨u,v⟩. Any two differ by a linear functional, so for a nondegenerate form they form a torsor under H; the Arf invariant classifies them.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [GeometryOfNumbersAndQuadraticArithmetic §Wall quadratic forms.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower); [TangentialBordism §8.1 Spin-surface quadratic refinement (B3.2(b))](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TangentialBordism) (narrower).  
Status of the work: defined in GeometryOfNumbersAndQuadraticArithmetic.  
Needed by 1 paper (not checked):

- [Matthias Kreck, Yang Su, *Mapping class group of manifolds which look like 3-dimensional complete intersections*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0036): as Quadratic refinement (refinements of the mod-2 intersection form on H³(#^g(S³×S³)) from a stable framing)

### Quantum connection

Also: Small quantum connection; Dubrovin connection; Quantum differential equation.  
The quantum (Dubrovin) connection of a closed symplectic manifold is the flat meromorphic connection on the trivial bundle with fibre H^*(M;C) over the space of quantum parameters (possibly with a spectral parameter z), acting in the parameter directions by ordinary derivative plus quantum multiplication by the corresponding class (divided by z). For monotone M with [ω]=c₁ in the single variable q it is ∇_{d/dq}=d/dq+q^{−1}([ω]∗_q), with a regular singular point at q=0.

Built on: Quantum product; Formal meromorphic connection.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for GromovWittenTheory, after §7.2.  
Needed by 1 paper (not checked):

- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Quantum connection (Z/2-graded small connection on H^*(M;C)[q^{±1}] for monotone M, studied at q=∞ in Q=1/q)

### Quantum homology

Also: QH_*(M,ω); Quantum chain complex QC_*(f,g); Fundamental class [M].  
The quantum homology of a closed (semipositive) symplectic manifold is QH_*(M)=H_*(M;Z/2)⊗Λ_ω as a graded module over the Novikov ring Λ_ω, at chain level the Morse complex of a Morse–Smale pair tensored with Λ_ω, with the quantum product deforming the intersection product by genus-zero three-point Gromov–Witten invariants. Its unit is the fundamental class [M], at chain level the sum of the maxima of f.

Built on: Morse–Smale pair; Gromov–Witten invariant.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [GromovWittenTheory §7.2 The quantum product](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (narrower); [GromovWittenTheory §0.2 The Novikov coefficient ring and the completed state module](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (narrower).  
Status of the work: planned for GromovWittenTheory, after §7.2.  
Needed by 1 paper (not checked):

- [Dustin Connery-Grigg, *Hamiltonian Floer theory on surfaces: linking, positively transverse foliations and spectral invariants*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01274-0): as Quantum homology (module structure and the fundamental class only)

### Quasi-equivalence of A∞ categories

Also: Quasi-equivalence; Cohomologically fully faithful A∞ functor; Quasi-fully faithful functor.  
An A∞ functor F:C→D is cohomologically fully faithful if F^1 is a quasi-isomorphism on every morphism complex, and a quasi-equivalence if moreover H⁰(F):H⁰C→H⁰D is essentially surjective. For cohomologically unital categories over a field, or with cofibrant morphism complexes, quasi-equivalences have homotopy inverses.

Built on: A∞ functor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DGAInfinity §Morphisms and equivalences](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (same).  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Sectorial descent for wrapped Fukaya categories*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1035): as Quasi-equivalence (cohomologically fully faithful functors and quasi-equivalences)

### Quasi-fibred boundary metric

Also: QFB metric; QFB compactification; Quasi-asymptotically conical metric; QAC metric.  
A QFB metric on the interior of a manifold with fibred corners (M,φ) is a Riemannian metric g for which the anchor a:^{QFB}TM→TM is an isometry over M∖∂M from a smooth bundle metric h on ^{QFB}TM defined up to the boundary; M is then a QFB compactification of (M∖∂M,g). Such metrics are complete, of infinite volume and of bounded geometry; quasi-asymptotically conical (QAC) metrics are the case φ_i=id for maximal H_i, with QALE metrics a further special case.

Built on: Quasi-fibred boundary tangent bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RiemannianGeometry, after §R1.  
Needed by 1 paper (not checked):

- [Chris Kottke, Frédéric Rochon, *\(L^{2}\)-Cohomology of quasi-fibered boundary metrics*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01253-5): as Quasi-fibered boundary metric (general, including QAC and QALE cases)

### Quasi-fibred boundary tangent bundle

Also: QFB tangent bundle; ^{QFB}TM; Quasi-fibered boundary tangent bundle.  
The QFB tangent bundle of a manifold with fibred corners with compatible total boundary defining function is the smooth vector bundle ^{QFB}TM→M of rank dim M, with an anchor map a:^{QFB}TM→TM identifying its smooth sections with the QFB vector fields. It exists by the Serre–Swan theorem since V_QFB(M) is a locally free C^∞(M)-module of rank dim M, is a Lie algebroid, and a is an isomorphism over the interior.

Built on: Quasi-fibred boundary vector field.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: global analysis on noncompact and singular manifolds: L² cohomology and L²-invariants, manifolds with fibred corners, and Atiyah–Patodi–Singer index theory.  
Needed by 1 paper (not checked):

- [Chris Kottke, Frédéric Rochon, *\(L^{2}\)-Cohomology of quasi-fibered boundary metrics*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01253-5): as Quasi-fibered boundary tangent bundle (general)

### Quasi-fibred boundary vector field

Also: QFB vector field; V_QFB(M); Quasi-fibered boundary vector field.  
For a manifold with fibred corners (M,φ) and a compatible total boundary defining function v, a quasi-fibred boundary (QFB) vector field is a smooth vector field ξ on M tangent to the fibres of φ_i:H_i→S_i on every boundary hypersurface and satisfying ξv∈v²C^∞(M). These form a Lie subalgebra and C^∞(M)-submodule of the b-vector fields, depending on v only up to the natural equivalence of compatible total boundary defining functions.

Built on: Iterated fibration structure; Boundary defining function.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: global analysis on noncompact and singular manifolds: L² cohomology and L²-invariants, manifolds with fibred corners, and Atiyah–Patodi–Singer index theory.  
Needed by 1 paper (not checked):

- [Chris Kottke, Frédéric Rochon, *\(L^{2}\)-Cohomology of quasi-fibered boundary metrics*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01253-5): as Quasi-fibered boundary vector field (general)

### Quasi-isometrically embedded representation

Also: Quasi-isometric embedding of a representation; QI-embedded representation; Undistorted representation.  
Let Γ be a finitely generated group with a word metric and G a real Lie group with finitely many components acting on its Riemannian symmetric space X=G/K. A representation ρ:Γ→G is a quasi-isometric embedding if the orbit map γ↦ρ(γ)x₀ is a quasi-isometric embedding Γ→X, a condition independent of x₀ and of the finite generating set. For G=SL^±_d(K) it is equivalent to log(σ₁/σ_d)(ρ(γ))≥κ|γ|_Γ−R for some κ,R>0, σ_i the singular values.

Built on: Quasi-isometric embedding; Riemannian symmetric space; Cayley graph.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anosov representations, convex cocompact actions and properly convex projective domains.  
Needed by 1 paper (not checked):

- [Konstantinos Tsouvalas, *ROBUST QUASI-ISOMETRIC EMBEDDINGS INAPPROXIMABLE BY ANOSOV REPRESENTATIONS*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0064): as Quasi-isometrically embedded representation (G=GL_d(K) acting on GL_d(K)/K_d; singular-value ratio form)

### Quasi-monomial valuation

Also: Monomial valuation; Divisorial valuation; Divisorial point; Embedding of the dual complex into X_K^an.  
Let 𝒳 be an SNC model over R=C[[t]] with 𝒳_0=Σb_iE_i, let E_J=∩_(i∈J)E_i≠∅ and η the generic point of a component of E_J. For x∈R^J_(≥0) with Σb_ix_i=1, set v_x(f)=min{⟨x,α⟩: f_α≠0} for f=Σf_αz^α expanded in local equations z_i of the E_i, with f_α units or zero. This defines a valuation on the function field and a point of X_K^an normalised by v_x(t)=1. Vertices give the divisorial valuations b_i⁻¹ord_(E_i), and x↦v_x embeds the dual complex homeomorphically into X_K^an. More generally a valuation is quasi-monomial if it is of this form on some log-smooth model.

Built on: Simple normal crossing divisor; Model of a variety over a discrete valuation ring; Berkovich analytification; Dual complex.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [LocalUniformization §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalUniformization) (wider); [LocalUniformization §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalUniformization).  
Status of the work: defined in LocalUniformization §2.5.  
Needed by 1 paper (not checked):

- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Quasi-monomial valuation (monomial points of faces of the dual complex of an SNC or dlt model, divisorial points at vertices)

### Quasi-projective variety

A quasi-projective variety is a variety isomorphic to a locally closed subvariety of some projective space, equivalently an open subvariety of a projective variety. Over C a smooth quasi-projective variety yields a complex manifold by analytification.

Built on: Analytification.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [AdicSpacesPartIII §R2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (wider); [SchemeAndStackFoundations §4.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Status of the work: defined in AdicSpacesPartIII §R2.8.  
Needed by 1 paper (checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Quasi-projective variety (smooth complex varieties)

### Quasi-unipotent endomorphism

Also: Quasi-unipotent monodromy; Quasi-unipotent matrix.  
An invertible endomorphism T of a finite-dimensional vector space is quasi-unipotent if all its eigenvalues are roots of unity; equivalently T^m is unipotent, (T^m−1)^r=0, for some m≥1.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LefschetzPencilsAndVanishingCycles §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles); [PadicDifferentialEquationsAndRigidCohomology §RD.2.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology); [ArithmeticGaloisRepresentations §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations).  
Status of the work: planned for CommutingMatricesAndSchursBound, after §1.1.  
Needed by 1 paper (not checked):

- [D. Pomerleano, P. Seidel, *The quantum connection, Fourier-Laplace transform, and families of \(A_{\infty }\)-categories*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01435-3): as Quasi-unipotent endomorphism (formal monodromies of the quantum connection)

### Quasisymmetric homeomorphism of the circle

Also: Quasisymmetric map; QS(S¹).  
An orientation-preserving homeomorphism h of S¹ is quasisymmetric if there is M≥1 such that |h(I)|≤M|h(J)| for all adjacent arcs I,J of equal length; equivalently a suitable lift to R satisfies M⁻¹≤(h(x+t)-h(x))/(h(x)-h(x-t))≤M. These are exactly the boundary values of quasiconformal self-maps of the disc.

Built on: Quasiconformal map.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TeichmullerGeometry §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry).  
Status of the work: planned for a new roadmap: the universal Teichmüller space, the Weil–Petersson class and the universal Liouville action.  
Needed by 1 paper (not checked):

- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Quasisymmetric homeomorphism (circle homeomorphisms, Möbius-normalized lifts)

### Quaternion-Kähler structure

Also: Quaternionic Kähler manifold; Quaternion-Kähler manifold.  
A quaternion-Kähler structure on a Riemannian 4m-manifold (m≥2) is a rank-three subbundle Q⊂End(TM), locally spanned by g-orthogonal almost complex structures J₁,J₂,J₃=J₁J₂, that is parallel for the Levi-Civita connection; equivalently the holonomy lies in Sp(m)Sp(1). In dimension four a curvature condition (self-dual Einstein) replaces it.

Built on: Levi-Civita connection; Kähler metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HyperkahlerAndQuaternionKahlerGeometryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Tristan Humbert, *Katok’s entropy conjecture near real and complex hyperbolic metrics*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0023): as Quaternion-Kähler structure (quaternionic hyperbolic case)

### Quaternionic unitary group Sp(p,q)

Also: Sp(n,1); Indefinite quaternionic unitary group; Indefinite symplectic group.  
For p,q≥0 with p+q≥1, Sp(p,q) is the group of g∈GL_{p+q}(ℍ) preserving the quaternionic Hermitian form of signature (p,q), g*Jg=J with J=diag(I_p,−I_q) and g* the quaternionic conjugate transpose. It is a connected real simple Lie group of real rank min(p,q), a real form of Sp(2(p+q),C); Sp(n,1) has real rank one and acts transitively and isometrically on quaternionic hyperbolic space Sp(n,1)/(Sp(n)×Sp(1)).

Built on: Semisimple Lie group; Real rank of a semisimple Lie group; Rank-one symmetric space of noncompact type.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RealSemisimpleLieGroups §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups); [RealSemisimpleLieGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups).  
Status of the work: planned for RealSemisimpleLieGroups, after §5.7.  
Needed by 1 paper (not checked):

- [Konstantinos Tsouvalas, *ROBUST QUASI-ISOMETRIC EMBEDDINGS INAPPROXIMABLE BY ANOSOV REPRESENTATIONS*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0064): as Quaternionic hyperbolic isometry group Sp(n,1) (Sp(n,1), as a real algebraic subgroup of GL_{4n+4}(R))

### Quiver mutation

Also: Fomin–Zelevinsky mutation; Matrix mutation.  
For an ice quiver and a mutable vertex k, the mutation μ_k adds an arrow i→j for each path i→k→j, reverses all arrows incident to k, and removes a maximal collection of oriented 2-cycles and arrows between frozen vertices. In matrix form b′_ij=−b_ij if k∈{i,j}, and b′_ij=b_ij+[b_ik]_+[b_kj]_+−[−b_ik]_+[−b_kj]_+ otherwise. It is an involution.

Built on: Ice quiver.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClusterAlgebras §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (wider); [ClusterAlgebras §Ice quivers and amalgamation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (wider).  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Quiver mutation (ice quivers; frozen–frozen arrows discarded)

### Radiation field

Also: Friedlander radiation field; ψ=rφ.  
For a solution φ of a wave equation on an asymptotically flat (e.g. spherically symmetric) spacetime with area radius r, the radiation field is the rescaled field ψ=rφ; the Friedlander radiation field at null infinity is its limit along outgoing null rays as r→∞, a function on I⁺.

Built on: Area radius; Wave operator of a Lorentzian metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap EinsteinEvolutionAndBlackHolesDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Yannis Angelopoulos, Christoph Kehle, Ryan Unger, *Nonlinear stability of extremal Reissner–Nordström black holes in spherical symmetry*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10017): as Radiation field (ψ=rφ for the scalar field in spherical symmetry, before taking the limit)

### Ramification profile

Also: Branching data; Branching profile.  
For a finite degree-d branched cover, the ramification profile over a specified value is the partition of d consisting of all local degrees at its preimages, including those equal to one. A profile for the cover lists these partitions at its branch values, with ordering of values and preimages specified when needed.

Built on: Branched covering of surfaces.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BelyiMaps §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (narrower); [BelyiMaps §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (narrower); [BelyiMaps §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (narrower).  
Status of the work: planned for SurfaceTopology, after Layer 5.  
Needed by 1 paper (not checked):

- [Chris Wendl, *Transversality and super-rigidity for multiply covered holomorphic curves*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.2): as Ramification profile (ordered lists at r critical values; empty list for an unbranched cover)

### Rank of a CAT(0) space

Also: Geometric rank; Higher rank; Rank at least n.  
A geodesic metric space X, typically a locally compact CAT(0) space, has rank at least n if every geodesic in X (segments, rays and complete geodesics, under the stated convention) is contained in an n-flat; X has higher rank if it has rank at least two. This is a lower-bound condition, not the maximal dimension of a flat.

Built on: Flat in a metric space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RealSemisimpleLieGroups §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Status of the work: planned for CATZeroSpaces, after §5.2.  
Needed by 1 paper (not checked):

- [Stephan Stadler, *CAT(0) spaces of higher rank II*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01230-4): as Rank (locally compact CAT(0) spaces with geometric actions, n≥2)

### Rank-one CAT(0) group

Also: Rank-1 CAT(0) group.  
A CAT(0) group G, with a geometric action on a CAT(0) space X, is rank one (with respect to X) if some element of G acts on X as a rank-one isometry.

Built on: CAT(0) group; Rank-one isometry.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CATZeroSpaces, after §5.2.  
Needed by 1 paper (not checked):

- [Inhyeok Choi, *Counting pseudo-Anosovs as weakly contracting isometries*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01358-5): as Rank-one CAT(0) group (general)

### Rank-one isometry

Also: Rank-one element; Rank-1 isometry.  
An isometry g of a CAT(0) space X is rank one if it is hyperbolic, translating a geodesic line γ (an axis: g·γ(t)=γ(t+τ) with τ>0), and some axis of g does not bound a flat half-plane in X.

Built on: Flat half-plane.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CATZeroSpaces, after §5.2.  
Needed by 1 paper (not checked):

- [Inhyeok Choi, *Counting pseudo-Anosovs as weakly contracting isometries*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01358-5): as Rank-one isometry (CAT(0) spaces)

### Rarefaction front

A rarefaction front is a characteristic boundary of a rarefaction region across which the solution is continuous but its transverse derivative may jump. The front belongs to the chosen characteristic family and separates the smooth fan from an adjoining smooth state or solution region.

Built on: Null hypersurface; Rarefaction wave.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [CompressibleEulerEquationsPartII §4.1 Centered null foliations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquationsPartII) (narrower).  
Status of the work: planned for CompressibleEulerEquationsPartII, after §4.2.  
Needed by 1 paper (not checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Rarefaction front (four acoustic fronts bounding two rarefaction regions and a middle region)

### Rarefaction wave

Also: Expansion wave.  
A rarefaction wave is a continuous expanding wave associated to a characteristic family in which the characteristic speeds increase across the wave, spreading an initial transition into a smooth fan. For a genuinely nonlinear one-dimensional conservation law it follows the corresponding characteristic integral curve; centered self-similarity is an additional condition, and multidimensional rarefactions require a specified characteristic foliation.

Built on: Null hypersurface.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [CompressibleEulerEquationsPartII §4.1 Centered null foliations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquationsPartII) (narrower).  
Status of the work: defined in CompressibleEulerEquationsPartII §4.1.  
Needed by 1 paper (not checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves I: the energy estimates*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.2): as Rarefaction wave (positive-time acoustic fans perturbing a plane centered Euler rarefaction)

### Rational Lagrangian

Also: Rational Lagrangian submanifold.  
A Lagrangian immersion ι:L→(M,ω) is rational if the set of symplectic areas of discs with boundary on L is a discrete subgroup of R; for exact (M,dλ), e.g. C^n with its Liouville form, this means the period group {∫_γι*λ : γ a closed loop in L} equals aZ for some a≥0.

Built on: Integral of a differential form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CotangentLagrangian, after §2.2.  
Needed by 1 paper (not checked):

- [Jason D. Lotay, Felix Schulze, Gábor Székelyhidi, *Ancient solutions and translators of Lagrangian mean curvature flow*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-023-00143-5): as Rational Lagrangian (Lagrangian immersions in C^n, periods computed on the immersed domain)

### Rational longitude

Also: Homological longitude; Longitude.  
For a compact oriented 3-manifold M with torus boundary, the rational longitude is the slope in ∂M whose primitive classes ±λ span the kernel of H₁(∂M;Q)→H₁(M;Q); λ maps to a torsion element of H₁(M;Z). For an integral homology solid torus λ generates ker(H₁(∂M;Z)→H₁(M;Z)), e.g. the Seifert longitude of a knot.

Built on: Slope on a torus; Homology solid torus.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [GraphManifolds §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GraphManifolds) (same); [GeometricTopology §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Status of the work: defined in GraphManifolds §1.2.  
Needed by 1 paper (not checked):

- [Jonathan Hanselman, Jacob Rasmussen, Liam Watson, *Bordered Floer homology for manifolds with torus boundary via immersed curves*, Journal of the American Mathematical Society 37 (2024), no. 2](https://doi.org/10.1090/jams/1029): as Longitude (integral homology solid tori, and rational longitudes in general)

### Rationally n-connected map

Also: Rationally connected map; Rational n-equivalence.  
A map f:X→Y of connected nilpotent (e.g. simply connected) spaces is rationally n-connected if π_i(X)⊗Q→π_i(Y)⊗Q is an isomorphism for i<n and surjective for i=n; equivalently its homotopy fibre has vanishing rational homotopy in degrees below n.

Built on: Homotopy group; Homotopy fibre.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RationalHomotopyModels, after §6.1.  
Needed by 1 paper (not checked):

- [Alexander Kupers, Oscar Randal-Williams, *On diffeomorphisms of even-dimensional discs*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1040): as Rationally connected map (maps of classifying spaces such as BO(2n)→BTOP(2n), with the component condition)

### Reach

Also: Federer reach; Set of positive reach.  
For a nonempty closed A⊂R^n, reach(A) is the supremum of r≥0 such that every point at distance less than r from A has a unique nearest point in A (possibly +∞, e.g. for closed convex A); A has positive reach if reach(A)>0. The local reach at a∈A uses only points in a neighbourhood of a.

Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [TopologicalDataAnalysis §5.2 Critical points, weak feature size and reach](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalDataAnalysis) (same).  
Status of the work: defined in TopologicalDataAnalysis §5.2.  
Needed by 1 paper (not checked):

- [Ulrich Menne, Christian Scharrer, *A priori bounds for geodesic diameter. Part III. A Sobolev–Poincaré inequality and applications to a variety of geometric variational problems*, Duke Mathematical Journal 175 (2026), no. 9](https://doi.org/10.1215/00127094-2025-0051): as Reach (compact C² submanifolds, which have positive reach)

### Real C*-algebra

Also: Real C-star algebra.  
A real C*-algebra is a real Banach *-algebra isometrically *-isomorphic to a norm-closed *-subalgebra of the bounded operators on a real Hilbert space; abstractly, ‖a*a‖=‖a‖² and 1+a*a is invertible (in the unitization) for every a. Its complexification is a complex C*-algebra with an antilinear involutive automorphism, and the real operator K-theory of A differs from the K-theory of A⊗C.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeneralizedCohomology §Mixed-signature operator classifiers.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology).  
Status of the work: planned for CStarAlgebras, after §1.1.  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Real C-star algebra (unital coefficient algebras)

### Real holomorphic vector field

Also: Holomorphic vector field; Infinitesimal automorphism of a complex manifold.  
On a complex manifold (M,J) a real vector field V is real holomorphic if L_VJ=0, equivalently its local flow consists of biholomorphisms, equivalently its (1,0)-part V^(1,0)=(V-iJV)/2 is a holomorphic section of T^(1,0)M.

Built on: Lie derivative.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricQuantization §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricQuantization).  
Status of the work: planned for ComplexKahlerGeometry, after §1.3.  
Needed by 1 paper (not checked):

- [Yu Li, Bing Wang, *On Kähler Ricci shrinker surfaces*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a1): as Holomorphic vector field (the gradient ∇f of a soliton potential)

### Rectangular flat torus

Also: Rectangular torus; Rectangular cusp shape.  
A flat 2-torus is rectangular if its translation lattice has an orthogonal basis, equivalently its shape has a representative τ in the positive imaginary axis. The condition concerns the unmarked torus, not a given basis.

Built on: Flat torus.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexTori, after §1.1.  
Needed by 1 paper (not checked):

- [David Gabai, Robert Haraway, Robert Meyerhoff, Nathaniel Thurston, Andrew Yarmola, *Hyperbolic 3-manifolds of low cusp volume*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2025-0084): as Rectangular torus (cusp cross-sections)

### Rectifiable varifold

Also: Rectifiable n-varifold; v(M,θ).  
For a countably n-rectifiable H^n-measurable set M in an open U (of R^N or a Riemannian manifold) and a positive locally H^n-integrable function θ on M, the rectifiable n-varifold v(M,θ) is the Radon measure on the Grassmann bundle G_n(U) with ∫φ dv(M,θ)=∫_M φ(x,T_xM)θ(x)dH^n(x), T_xM the approximate tangent plane, defined H^n-almost everywhere; |M| denotes θ≡1. Integral varifolds are the case of integer-valued θ.

Built on: Varifold; Approximate tangent plane.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Varifolds §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Varifolds) (same).  
Needed by 1 paper (not checked):

- [Paul Minter, Neshan Wickramasekera, *A structure theory for stable codimension 1 integral varifolds with applications to area minimising hypersurfaces mod 𝑝*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1032): as Rectifiable varifold (codimension one in R^{n+1}, real positive multiplicity)

### Recurrence of Brownian motion

Also: Recurrent diffusion; Recurrent Riemannian manifold.  
Brownian motion on a connected Riemannian manifold is recurrent if, for every starting point and every nonempty relatively compact open set U, it visits U at arbitrarily large times with probability one; otherwise it is transient. On a surface the property depends only on the conformal structure.

Built on: Brownian motion on a Riemannian manifold.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [StochasticCalculus §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StochasticCalculus); [RandomWalkFluctuationTheory §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomWalkFluctuationTheory).  
Status of the work: planned for StochasticCalculus, after §10.2.  
Needed by 1 paper (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Recurrent diffusion (hyperbolic surfaces)

### Recurrent trajectory

Also: Recurrent horizontal trajectory.  
A regular horizontal trajectory (or ray) of a quadratic differential is recurrent if it returns arbitrarily close to its initial point at arbitrarily late times, in both directions for an unoriented leaf.

Built on: Horizontal trajectory of a quadratic differential.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PoincareBendixson §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PoincareBendixson); [ClassicalErgodicTheory §Exact supplier contracts](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory).  
Status of the work: planned for MathematicalBilliards, after §10.4.  
Needed by 1 paper (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Recurrent trajectory (closed trajectories counted as recurrent)

### Reduced Euler characteristic

Also: χ̃.  
The reduced Euler characteristic of a space or complex X is χ̃(X)=χ(X)-1, the alternating sum of reduced Betti numbers. For simplicial complexes it counts the empty simplex in degree -1, so χ̃(∅)=-1.

Built on: Euler characteristic; Betti number.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicTopology, after §7.1.  
Needed by 1 paper (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Reduced Euler characteristic (simplicial complexes and links of vertices)

### Reduced Heegaard Floer homology

Reduced plus Heegaard Floer homology is coker(HF^∞→HF⁺), and reduced minus homology is ker(HF^-→HF^∞). The long exact sequence identifies them through its connecting morphism with its grading shift, rather than by a degree-preserving identification.

Built on: Heegaard Floer homology.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HeegaardFloer, after §6.9.  
Needed by 1 paper (not checked):

- [Ciprian Manolescu, Peter S. Ozsváth, Dylan P. Thurston, *Grid diagrams and Heegaard Floer invariants*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.1): as Reduced Heegaard Floer homology (reduced groups in mixed cobordism maps over F₂)

### Reduced part of a quiver with potential

Also: Reduction of a quiver with potential; Splitting theorem.  
By the splitting theorem of Derksen–Weyman–Zelevinsky, every quiver with potential is right-equivalent to a direct sum of a trivial QP and a reduced QP on the same vertex set (direct sum of arrow spaces, sum of potentials). The reduced part is the reduced summand. Its right-equivalence class is uniquely determined (a theorem needed for well-definedness).

Built on: Trivial quiver with potential; Reduced quiver with potential; Right-equivalence of quivers with potential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Reduced part (general)

### Reduced quiver with potential

Also: Reduced QP.  
A quiver with potential (Q,W) is reduced if the degree-two homogeneous part W^(2) of W is zero up to cyclic equivalence, i.e. W lies in the closed span of cycles of length ≥3. Oriented 2-cycles may still be present in Q, so reduced does not mean 2-acyclic.

Built on: Quiver with potential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Reduced quiver with potential (general)

### Reeb torus

Also: Torus generated by the Reeb field.  
For a Kähler (or Sasakian) cone, the Reeb torus is the closure of the one-parameter subgroup generated by the Reeb field ξ in the isometry group of the cone, or of its link. It is a compact torus of holomorphic isometries whose Lie algebra contains ξ; its dimension is the rank of ξ.

Built on: Reeb vector field; Kähler cone.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexKahlerGeometry, after §6.1.  
Needed by 1 paper (not checked):

- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Reeb torus (Kähler cones)

### Regular minimal cone

Also: Minimal cone with smooth link; Minimal hypercone with isolated singularity.  
A regular minimal cone in R^{k+1} is a closed dilation-invariant set C (cone with vertex 0) such that C∖{0} is a smooth properly embedded hypersurface with zero mean curvature; equivalently its link C∩S^k is a smooth closed minimal hypersurface of the sphere. It is nonflat if it is not a hyperplane.

Built on: Geometric cone; Minimal hypersurface.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [MinimalSurfaces §7.8 Stability across a singular set, strict stability and minimal cones](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry/MinimalSurfaces) (narrower); [RiemannianGeometry §R5a.2. First variation and immersion examples](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower).  
Status of the work: defined in MinimalSurfaces §7.8.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Kyeongsu Choi, Christos Mantoulidis, Felix Schulze, *Mean curvature flow with generic low-entropy initial data*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0034): as Regular minimal cone (hypercones in R^(k+1), vertex possibly singular)

### Regular operator on a Hilbert C*-module

Also: Regular unbounded operator.  
A densely defined closed A-linear operator D on a Hilbert A-module is regular if its adjoint D* is densely defined and 1+D*D has dense range. Regular self-adjoint operators admit a functional calculus and a bounded transform; on Hilbert spaces every closed densely defined operator is regular.

Built on: Hilbert C*-module; Adjointable operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HilbertModules §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModules) (same); [GeneralizedCohomology §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Regular operator (self-adjoint Dirac realizations)

### Regular point of a harmonic map to an R-tree

Also: Regular set R(u); Singular set S(u).  
For a harmonic map u from a Riemannian domain into an R-tree T, a point p is regular if u maps some ball around p into a geodesic of T, so that locally u is a real harmonic function composed with an isometric embedding of an interval; otherwise p is singular. On the regular set ∇u is a two-valued harmonic 1-form, and the singular set has Hausdorff codimension at least two.

Built on: Harmonic map into an NPC space; R-tree; Two-valued section of a vector bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap HarmonicMapsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as Regular point of a harmonic map to an R-tree (|∇u| extended continuously by 0 on S(u))

### Regular polygon

Also: Regular n-gon; Vertex set of a regular polygon.  
For n≥2, a regular n-gon in the plane C is the vertex set {c+re^{iφ}ω^j : j=0,…,n−1} with centre c∈C, circumradius r>0, phase φ∈R and ω=e^{2πi/n}, i.e. an orbit of the rotation group of order n about c through a point other than c; for n=2 it is a pair of antipodal points. The polygon itself is the closed polygonal curve through these points in cyclic order, or its convex hull.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Joshua Evan Greene, Andrew Lobb, *Polynomial inscriptions*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0043): as Regular polygon (vertex sets in C, n=d+1≥2)

### Regular Seiberg–Witten perturbation

Also: Regular perturbation; Seiberg–Witten transversality.  
For (M,s,g), a perturbation μ∈iΩ⁺(M) is regular if the perturbed Seiberg–Witten equations have no reducible solutions and at every solution (A,ψ) the linearization (a,φ)↦(d⁺a−Dσ_ψ(φ), D_Aφ+½a·ψ), restricted to a slice for the gauge action, is surjective; then the moduli space is a smooth manifold of the formal dimension. Regular perturbations are generic by the Sard–Smale theorem, and elliptic regularity makes smooth and Sobolev formulations agree.

Built on: Seiberg–Witten moduli space; Seiberg–Witten quadratic map; Spinᶜ Dirac operator; Seiberg–Witten formal dimension.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [SeibergWittenTheory §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory).  
Status of the work: planned for SeibergWittenTheory, after §6.2.  
Needed by 1 paper (not checked):

- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Regular Seiberg–Witten perturbation (zero-dimensional moduli spaces, A on the determinant line (factor 1/2))

### Reissner–Nordström metric

Also: Reissner–Nordström spacetime; Extremal Reissner–Nordström; Subextremal Reissner–Nordström; Superextremal Reissner–Nordström.  
For a mass M>0 and charge e∈R, g_{M,e}=−D dt²+D^{−1}dr²+r²g_{S²} with D(r)=1−2M/r+e²/r², together with the Coulomb field of charge e, solves the Einstein–Maxwell equations where D≠0; extensions across D=0 use double null or Eddington–Finkelstein coordinates. It describes a black hole for |e|≤M, with horizons at r_±=M±√(M²−e²); it is subextremal for |e|<M, extremal for |e|=M (D=(1−M/r)²) and superextremal for |e|>M.

Built on: Lorentzian metric; Maxwell equations; Spherical symmetry of a spacetime.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap EinsteinEvolutionAndBlackHolesDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Yannis Angelopoulos, Christoph Kehle, Ryan Unger, *Nonlinear stability of extremal Reissner–Nordström black holes in spherical symmetry*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10017): as Reissner–Nordström metric (the family g_{M,e} and its exterior r>r_+, with the extremal case)

### Relative boundary of a convex set

Also: Relative interior; Intrinsic frontier; Intrinsic interior.  
For a convex set C in a real affine space, or a convex subset of RP^d contained in an affine chart, its relative interior and relative boundary are its interior and boundary as a subset of its affine (respectively projective) span, the smallest affine (projective) subspace containing it. In finite dimensions every nonempty convex set has nonempty relative interior.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConvexAnalysisAndDuality §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConvexAnalysisAndDuality); [ConvexAnalysisAndDuality §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConvexAnalysisAndDuality); [EuclideanJordanAlgebras §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EuclideanJordanAlgebras).  
Status of the work: planned for ConvexAnalysisAndDuality, after §1.1.  
Needed by 1 paper (not checked):

- [Pierre-Louis Blayac, Gabriele Viaggi, *Divisible convex sets with properly embedded cones*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00152-y): as Relative boundary (convex subsets of RP^d, boundary and interior taken in the projective span)

### Relative isoperimetric inequality

Also: Relative isoperimetric inequality on a metric measure space.  
A metric measure space (X,μ) of dimension n, e.g. Ahlfors n-regular with μ=H^n, supports a relative isoperimetric inequality if there are C,λ≥1 with min{μ(E∩B),μ(B∖E)}≤C·P(E;λB)^(n/(n−1)) for all balls B and Borel sets E, where P(E;λB) is a perimeter of E relative to λB. Common choices of P are the BV perimeter and the lower Minkowski content.

Built on: Minkowski content; Ahlfors regular metric space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricMeasureTheory §Layer 4: approximation, compactness and scalar coarea](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricMeasureTheory).  
Status of the work: planned for a new roadmap: quasiconformal geometry of metric spaces: quasisymmetric invariants, conformal dimension and uniform domains.  
Needed by 1 paper (not checked):

- [Giuliano Basso, Denis Marti, Stefan Wenger, *Geometric and analytic structures on metric spaces homeomorphic to a manifold*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0064): as Relative isoperimetric inequality (lower Minkowski content as perimeter, Ahlfors n-regular spaces)

### Relative singular cohomology

Also: Relative cohomology; H^k(X,A;G).  
For a pair (X,A) and an abelian group G, the relative singular cochains C^k(X,A;G) are the singular cochains on X vanishing on chains in A, with the singular coboundary, and H^k(X,A;G) is the cohomology of this complex. It fits in the long exact sequence of the pair and can be computed cellularly or simplicially for CW or simplicial pairs.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicTopology §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (wider).  
Needed by 1 paper (not checked):

- [Aaron Calderon, James Farre, *ON MIRZAKHANI’S TWIST TORUS CONJECTURE*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0069): as Relative singular cohomology (degree one, (surface, finite zero set), coefficients R, C or Z, with covering-involution eigenspaces)

### Relative skeleton of a stopped Liouville manifold

Also: Relative core; Relative skeleton.  
For a stopped Liouville manifold (X,𝔣), the relative skeleton 𝔠_{X,𝔣} is the set of points that do not escape to ∂∞X∖𝔣 under the forward Liouville flow; equivalently the skeleton 𝔠_X together with the union 𝔣×R of all Liouville trajectories asymptotic to 𝔣.

Built on: Skeleton of a Liouville manifold; Stopped Liouville manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap WrappedFukayaCategoriesDictionary ([pull request #6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552), open).  
Needed by 1 paper (not checked):

- [Sheel Ganatra, John Pardon, Vivek Shende, *Microlocal Morse theory of wrapped Fukaya categories*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.1): as Relative core (general)

### Renormalized area

For a minimal surface in an asymptotically hyperbolic setting with a specified boundary defining function x, its renormalized area is the finite constant term remaining after subtracting the boundary divergence from Area({x>ε}) as ε↓0. In the hyperbolic two-surface convention here it is lim_(ε↓0)[Area_ρ(S∩{x>ε})-Length_ρ(S∩{x=ε})], whenever that limit exists, possibly as -∞ in an extended version.

Built on: Minimal surface; Riemannian area measure of a rectifiable set.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MinimalSurfaces, after Layer 12.  
Needed by 1 paper (not checked):

- [Christopher J. Bishop, *Weil-Petersson curves, β-numbers, and minimal surfaces*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.2): as Renormalized area (hyperbolic minimal surfaces with prescribed ideal curve; fixed interior cap in higher codimension)

### Representation variety

Also: Hom(Γ,G); Space of representations.  
For a finitely generated group Γ and a Lie (or algebraic) group G, Hom(Γ,G) is the set of homomorphisms with the topology of pointwise convergence; choosing generators γ₁,…,γ_k identifies it with the closed subset of G^k cut out by the relations, a real algebraic set when Γ is finitely presented and G is real algebraic. G acts by conjugation, and quotients by this action give character varieties.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SurfaceGroupCharacterVarieties §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (wider); [SurfaceGroupCharacterVarieties §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (wider); [SurfaceGroupCharacterVarieties §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (narrower).  
Needed by 1 paper (not checked):

- [Olivier Guichard, François Labourie, Anna Wienhard, *Positivity and representations of surface groups*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10022): as Representation variety (surface groups in real semisimple Lie groups, before quotienting by conjugation)

### Representative modulo p

Also: Reduced representative modulo p; Representative mod p.  
For an integer p≥2, an integer rectifiable current T is a representative modulo p if its multiplicity satisfies |θ|≤p/2 almost everywhere, so that its mass equals the mass modulo p of its class; every rectifiable mod-p class has such a representative. For even p the multiplicities p/2 and −p/2 represent the same mod-p coefficient, and for p=2 the multiplicity is one on the carrier.

Built on: Integer rectifiable current; Flat chain; Mass of a current.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometricCurrents, after §G2.  
Needed by 1 paper (not checked):

- [Camillo De Lellis, Jonas Hirsch, Andrea Marchese, Luca Spolaor, Salvatore Stuvard, *Fine structure of the singular set of area-minimizing hypersurfaces modulo $p$*, Acta Mathematica 237 (2026), no. 1](https://doi.org/10.4310/acta.2026.v237.n1.a1): as Reduced representative modulo p (general p≥2, multiplicity minimizing |θ| in its residue class)

### Residual chain

Also: Exhausting normal chain; Nested chain of finite-index normal subgroups with trivial intersection.  
A residual chain in a group G is a nested sequence G≥Γ₁≥Γ₂≥… of finite-index normal subgroups of G whose intersection is trivial. A countable group admits one if and only if it is residually finite.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: group theory: virtual and residual properties, polycyclic groups and the Tits alternative, separability and profinite rigidity, orderable groups and Hughes-free division rings.  
Needed by 1 paper (not checked):

- [Boris Okun, Kevin Schreve, *Torsion invariants of complexes of groups*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0024): as Residual chain (residually finite groups of type F)

### Residually nilpotent group

A group G is residually nilpotent if ⋂_nγ_n(G)={1}, where γ₁=G and γ_{n+1}=[G,γ_n] is the lower central series; equivalently every nontrivial element has nontrivial image in some nilpotent quotient.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: group theory: virtual and residual properties, polycyclic groups and the Tits alternative, separability and profinite rigidity, orderable groups and Hughes-free division rings.  
Needed by 1 paper (not checked):

- [Marco Linton, *One-relator hierarchies*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0040): as Residually nilpotent group (general)

### Residue of a building

Also: J-residue; T-residue; Spherical residue; Panel.  
For J⊆S, a J-residue of a building (Δ,δ) of type (W,S) is an equivalence class of chambers for C∼D iff δ(C,D)∈W_J, the standard parabolic subgroup generated by J; it is a building of type (W_J,J). It is spherical if W_J is finite; panels are the residues with |J|=1.

Built on: Building.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Damian Osajda, Piotr Przytycki, *Coxeter groups are biautomatic*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01365-6): as Spherical residue (spherical residues, ordered by inclusion)

### Residue of a logarithmic connection

Also: Residue.  
Along a smooth component z=0 of a polar divisor, write a logarithmic connection as ∇=d+A dz/z plus terms with no dz/z pole. Its residue is the induced endomorphism A|_(z=0) of the restricted bundle, invariantly defined up to conjugacy under a change of frame.

Built on: Flat connection; Logarithmic differential form.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ComplexComparisonPartII §C5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII); [MappingClassGroupsAndCanonicalRepresentations §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations); [PadicDifferentialEquationsAndRigidCohomology §RD.2.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology).  
Status of the work: planned for ComplexComparisonPartII, after §C5.5.  
Needed by 1 paper (not checked):

- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Residue (curve residues with eigenvalues in 0≤Re λ<1)

### Restriction of a current

Also: T⌞A; Current restricted to a set.  
For a current T representable by integration, T=‖T‖∧ξ (in particular of locally finite mass), and a ‖T‖-measurable set A, the restriction is (T⌞A)(ω)=∫_A⟨ω,ξ⟩d‖T‖; for an integer rectifiable current it restricts the multiplicity to A. For an open set it agrees on forms supported there with T itself; mod-p restriction is taken on representatives where the result is independent of the choice.

Built on: Current; Mass of a current; Integer rectifiable current.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricCurrents §G1.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents); [GeometricCurrents §G2.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricCurrents).  
Status of the work: defined in GeometricCurrents §G1.  
Needed by 1 paper (not checked):

- [Camillo De Lellis, Jonas Hirsch, Andrea Marchese, Luca Spolaor, Salvatore Stuvard, *Fine structure of the singular set of area-minimizing hypersurfaces modulo $p$*, Acta Mathematica 237 (2026), no. 1](https://doi.org/10.4310/acta.2026.v237.n1.a1): as Restriction of a current (rectifiable currents, and mod-p classes locally where defined)

### RFRS group

Also: Residually finite rationally solvable group.  
A group G is RFRS if there is a chain G=G₀>G₁>G₂>⋯ of finite-index normal subgroups of G with trivial intersection such that for each i the kernel of G_i→H₁(G_i;Q) is contained in G_{i+1}, i.e. G_i→G_i/G_{i+1} factors through the torsion-free abelianization of G_i.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: group theory: virtual and residual properties, polycyclic groups and the Tits alternative, separability and profinite rigidity, orderable groups and Hughes-free division rings.  
Needed by 1 paper (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as RFRS group (general)

### Ricci-pinched manifold

Also: Uniformly Ricci-pinched manifold; Ricci pinching.  
A Riemannian manifold is (uniformly) Ricci pinched if Ric_g≥0 and there is ε>0 with Ric_g≥εR_g g, that is Ric(v,v)≥εR g(v,v) for all tangent vectors, R the scalar curvature.

Built on: Ricci tensor; Scalar curvature; Lower Ricci curvature bound.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [RicciFlow §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (narrower).  
Status of the work: planned for RiemannianGeometry, after §1.1.  
Needed by 1 paper (not checked):

- [Alix Deruelle, Felix Schulze, Miles Simon, *Initial stability estimates for Ricci flow and 3-dimensional Ricci-pinched manifolds*, Duke Mathematical Journal 174 (2025), no. 17](https://doi.org/10.1215/00127094-2025-0018): as Uniform Ricci pinching (nonnegative Ricci curvature included in the definition)

### Ricci–DeTurck flow

Also: DeTurck flow; h-flow; δ-Ricci–DeTurck flow.  
For a fixed background metric ḡ, the Ricci–DeTurck flow is ∂_tg=−2Ric(g)+L_Wg with W^k=g^(ij)(Γ(g)^k_(ij)−Γ(ḡ)^k_(ij)), a strictly parabolic system. Solutions correspond to Ricci flows via pullback or pushforward by diffeomorphisms solving the harmonic map heat flow (a theorem).

Built on: Ricci flow; Ricci tensor; Lie derivative; Levi-Civita connection; Harmonic map heat flow along a Ricci flow.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RicciFlow §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RicciFlow) (same).  
Needed by 1 paper (not checked):

- [Alix Deruelle, Felix Schulze, Miles Simon, *Initial stability estimates for Ricci flow and 3-dimensional Ricci-pinched manifolds*, Duke Mathematical Journal 174 (2025), no. 17](https://doi.org/10.1215/00127094-2025-0018): as Ricci–DeTurck flow (Euclidean background δ on a Euclidean domain, so Γ(δ)=0)

### Riemann problem

A Riemann problem for a conservation law is an initial-value problem with two constant states separated by a single hyperplane, usually reduced to one spatial variable. A generalized or perturbed Riemann problem allows smooth varying states on the two sides while retaining the initial jump interface.

Built on: Weak solution of a conservation law.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HyperbolicSystemsOfConservationLaws §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicSystemsOfConservationLaws) (narrower).  
Status of the work: planned for CompressibleEulerEquationsPartII, after §4.2.  
Needed by 1 paper (not checked):

- [Tian-Wen Luo, Pin Yu, *On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem*, Annals of Mathematics 202 (2025), no. 2](https://doi.org/10.4007/annals.2025.202.2.3): as Riemann problem (isentropic Euler on two half-cylinders, plane constant background and smooth perturbations)

### Riemann surface of infinite type

Also: Infinite Riemann surface; Surface of infinite topological type; Infinite-type surface.  
A connected surface has infinite (topological) type if its fundamental group is not finitely generated, equivalently it has infinite genus or infinitely many ends. For a hyperbolic Riemann surface X=H/Γ this means Γ is not finitely generated.

Built on: Hyperbolic Riemann surface.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FuchsianOrbifoldsPartII, after §0.3.  
Needed by 1 paper (not checked):

- [Dragomir Šarić, *Quadratic differentials and foliations on infinite Riemann surfaces*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0046): as Infinite Riemann surface (hyperbolic Riemann surfaces H/Γ)

### Riemannian covering map

Also: Riemannian universal cover; Universal Riemannian covering; Local isometric covering.  
A Riemannian covering map is a smooth covering map π:M̃→M of connected Riemannian manifolds that is a local isometry. For connected M the universal covering space carries a unique smooth structure and metric making π a Riemannian covering; π₁(M) acts on it freely and properly discontinuously by deck isometries with quotient M, and M̃ is complete iff M is.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RiemannianGeometry §R4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (same).  
Needed by 1 paper (not checked):

- [Ran Ji, Yunhui Wu, *On ends of finite-volume noncompact manifolds of nonpositive curvature*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01266-0): as Riemannian universal cover (universal cover of a complete manifold with −1≤K≤0, a Hadamard manifold)

### Riemannian gradient

Also: Gradient vector field; Gradient on a Hilbert manifold.  
For a differentiable function S on a (possibly infinite-dimensional, strong) Riemannian manifold (M,g), grad S is the vector field with g(grad S,v)=dS(v) for every tangent vector v; it exists and is unique by the Riesz representation theorem on each tangent space. For weak Riemannian metrics it may fail to exist.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DifferentialGeometry §12.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry).  
Status of the work: planned for DifferentialGeometry, after §12.2.  
Needed by 1 paper (not checked):

- [Martin Bridgeman, Kenneth Bromberg, Franco Vargas Pallete, Yilin Wang, *Universal Liouville action as a renormalized volume and its gradient flow*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0007): as Riemannian gradient (strong Riemannian Hilbert manifolds; negative gradient flow)

### Riemannian manifold without focal points

Also: Absence of focal points; No focal points.  
A Riemannian manifold has no focal points if, along every unit-speed geodesic, each nonzero perpendicular Jacobi field J with J(0)=0 satisfies (d/dt)|J(t)|²>0 for t>0 in its interval of definition. This is the Jacobi-field convention, stronger than absence of conjugate points.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RiemannianGeometry, after §R6.  
Needed by 1 paper (not checked):

- [Plamen Stefanov, Gunther Uhlmann, and András Vasy, *Local and global boundary rigidity and the geodesic X-ray transform in the normal gauge*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.1): as Absence of focal points (geodesic segments in a manifold with boundary)

### Riemannian orbifold

Also: Kähler orbifold; Riemannian orbifold with isolated singularities.  
A Riemannian orbifold is a Hausdorff space with an atlas of charts Ũ/G, where G is a finite group acting effectively by diffeomorphisms on a smooth ball Ũ. Each chart carries a G-invariant Riemannian metric, and the metrics agree under chart embeddings; the underlying space gets the induced length metric. A Kähler orbifold has invariant compatible complex structures and Kähler metrics on charts, and the singularities are isolated when the points of nontrivial isotropy form a discrete set.

Built on: Kähler manifold.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricQuantization §6.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricQuantization); [GeometricQuantization §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricQuantization); [Orbifolds §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds).  
Status of the work: planned for Orbifolds, after §4.1.  
Needed by 1 paper (not checked):

- [Yu Li, Bing Wang, *On Kähler Ricci shrinker surfaces*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a1): as Riemannian orbifold (real dimension four, isolated singularities, Kähler case)

### Riemannian rank

Also: Rank of a geodesic; Geodesic rank; Rank of a Hadamard manifold; Higher Riemannian rank.  
For a complete unit-speed geodesic γ of a Riemannian manifold, rank(γ) is the dimension of the real vector space of parallel Jacobi fields along γ (γ′ included, so rank(γ)≥1). The rank of M is the minimum of rank(γ) over all complete geodesics, and M has higher rank if this minimum is at least two; it is mainly used for complete manifolds of nonpositive curvature.

Built on: Parallel vector field along a curve; Geodesic of a connection; Riemann curvature tensor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RealSemisimpleLieGroups §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Status of the work: planned for RiemannianGeometry, after §R6.  
Needed by 1 paper (not checked):

- [Stephan Stadler, *CAT(0) spaces of higher rank II*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01230-4): as Riemannian rank (Hadamard manifolds with cocompact actions, higher rank)

### Riemannian symmetric space of noncompact type

Also: Symmetric space of noncompact type; G/K.  
For a connected real semisimple Lie group G with finite centre and no compact factors and a maximal compact subgroup K (the fixed group of a Cartan involution), X=G/K with the G-invariant Riemannian metric induced by the Killing form on p≅T_{eK}X is a Riemannian symmetric space of noncompact type: simply connected, complete and nonpositively curved, with a geodesic symmetry at every point. G acts properly by isometries, and orbit maps γ↦ρ(γ)o for different basepoints o are at bounded distance.

Built on: Cartan involution; Cartan decomposition.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RealSemisimpleLieGroups §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (wider); [RealSemisimpleLieGroups §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (wider); [RealSemisimpleLieGroups §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (wider).  
Needed by 1 paper (not checked):

- [Olivier Guichard, François Labourie, Anna Wienhard, *Positivity and representations of surface groups*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10022): as Riemannian symmetric space of noncompact type (G/K, or the corresponding adjoint-group quotient, as target of orbit maps)

### Riesz capacity

Also: s-capacity; Cap_s; Newtonian capacity.  
For compact F⊂R^N and s>0, Cap_s(F)=(inf{I_s(μ): μ a Borel probability measure on F})^{−1}, which is 0 when every such energy is infinite; equivalently Cap_s(F)=sup{μ(F): supp μ⊂F, U_sμ≤1 on F}. It extends to other sets by inner regularity, is monotone and homogeneous of degree s under dilations, and for s=N−2 is the Newtonian capacity up to a constant.

Built on: Riesz energy.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ProjectionsSlicesAndKakeya §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProjectionsSlicesAndKakeya) (wider).  
Needed by 1 paper (not checked):

- [Ian Fleschler, Xavier Tolsa, Michele Villa, *Carleson’s \(\varepsilon ^{2}\) conjecture in higher dimensions*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01337-w): as Riesz capacity (compact subsets of R^(n+1); Newtonian case s=n−1)

### Riesz energy

Also: s-energy; Riesz potential; I_s(μ); U_sμ; Logarithmic energy.  
For a positive Radon measure μ on R^N and s>0, the Riesz s-potential is U_sμ(x)=∫|x−y|^{−s}dμ(y) and the s-energy is I_s(μ)=∫U_sμ dμ=∬|x−y|^{−s}dμ(x)dμ(y)∈[0,∞]. For s=0 the logarithmic kernel log(1/|x−y|), possibly normalised by 1/2π, gives the logarithmic potential and energy.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [FractalGeometry §3.3 Energy and dimension](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FractalGeometry) (narrower); [CoulombAndRieszGases §1.1 The kernel family](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CoulombAndRieszGases) (narrower); [AsymptoticsAndPotentialTheoryOfOrthogonalPolynomials §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AsymptoticsAndPotentialTheoryOfOrthogonalPolynomials) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [Ian Fleschler, Xavier Tolsa, Michele Villa, *Carleson’s \(\varepsilon ^{2}\) conjecture in higher dimensions*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01337-w): as Riesz energy (Radon measures on R^(n+1), s>0, and s=0 with kernel (1/2π)log(1/|x−y|))

### Right-equivalence of quivers with potential

Also: Right equivalence; Right-equivalent QPs.  
Two quivers with potential (Q,W) and (Q′,W′) on the same vertex set are right-equivalent if some continuous k-algebra isomorphism φ:k⟨⟨Q⟩⟩→k⟨⟨Q′⟩⟩ restricts to the identity on the vertex span R=⊕_v k e_v and sends W to a potential cyclically equivalent to W′.

Built on: Quiver with potential; Trace space of an algebra; Completed path algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Right-equivalence (general; vertex idempotents fixed (DWZ convention))

### Rigid quiver with potential

Also: Rigid QP; QP with vanishing deformation space.  
A quiver with potential (Q,W) is rigid if every cycle of positive length is cyclically equivalent to an element of the closed Jacobian ideal J(W). Equivalently its deformation space vanishes: the trace space of the Jacobian algebra modulo the image of the vertex span R=⊕_v k e_v is zero.

Built on: Jacobian algebra of a quiver with potential; Trace space of an algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Roger Casals, Honghao Gao, *A Lagrangian filling for every cluster seed*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01268-y): as Rigid quiver with potential (general)

### Robust quasi-isometric embedding

Also: Robustly quasi-isometrically embedded representation; Stable quasi-isometric embedding; Structurally stable quasi-isometric embedding.  
A representation ρ:Γ→G of a finitely generated group into a real Lie group is a robust quasi-isometric embedding if some neighbourhood of ρ in Hom(Γ,G), with the topology of pointwise convergence on generators, consists of quasi-isometrically embedded representations. Robust versions of other properties (e.g. discrete and faithful) are defined in the same way; Anosov representations are robust quasi-isometric embeddings.

Built on: Quasi-isometrically embedded representation; Anosov representation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anosov representations, convex cocompact actions and properly convex projective domains.  
Needed by 1 paper (not checked):

- [Konstantinos Tsouvalas, *ROBUST QUASI-ISOMETRIC EMBEDDINGS INAPPROXIMABLE BY ANOSOV REPRESENTATIONS*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0064): as Robust quasi-isometric embedding (representations into SL_m(K); also robustly discrete and faithful)

### Rosenberg index

Also: Higher alpha-invariant; α(M;Γ).  
For a closed spin n-manifold M with fundamental group Γ, the Rosenberg index α(M;Γ)∈KO_n(C*(Γ;R)) is the Clifford-linear index of the spin Dirac operator twisted by the Mishchenko bundle, where C*(Γ;R) is the maximal or the reduced real group C*-algebra (which one must be specified; the maximal index maps to the reduced one). In the maximal version it maps to α(M) under the trivial representation; it vanishes if M admits a metric of positive scalar curvature.

Built on: Clifford-linear Dirac index; Mishchenko bundle; Maximal group C*-algebra; Alpha-invariant.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PositiveScalarCurvature, after §5.1.  
Needed by 1 paper (not checked):

- [Simone Cecchini, Georg Frenck, Rudolf Zeidler, *Positive scalar curvature with point singularities*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0077): as Rosenberg index (maximal real group C*-algebra)

### Rotationally symmetric hypersurface

Also: Rotational symmetry; O(n)-invariance.  
A hypersurface of revolution in R^(n+1) is invariant under the orthogonal group acting on the normal n-dimensional space to a fixed affine axis and fixing that axis pointwise. A rotationally symmetric flow uses the same axis for all slices; reflection along the axis is a separate symmetry.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RiemannianGeometry §R5a.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower).  
Status of the work: planned for RiemannianGeometry, after §R5a.2.  
Needed by 1 paper (not checked):

- [Sigurd Angenent, Panagiota Daskalopoulos, Natasa Sesum, *Uniqueness of two-convex closed ancient solutions to the mean curvature flow*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.2): as Rotational symmetry (ancient mean curvature flow with O(n) invariance)

### Salvetti complex

Also: Salvetti complex of a right-angled Artin group; S_Λ.  
For a finite simplicial graph Λ, the Salvetti complex S_Λ is the cube complex with one vertex, one loop edge for each vertex of Λ, and one k-cube with opposite faces identified (a k-torus) for each k-clique of Λ, glued along the subtori given by its faces. It is a compact non-positively curved cube complex (its vertex link is flag) with fundamental group A(Λ), hence a K(A(Λ),1).

Built on: Right-angled Artin group; Cubical complex; Nonpositively curved cube complex.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ReductiveGroups §11B](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower).  
Status of the work: planned for a new roadmap: polyhedral, simplicial and cubical complexes and their links.  
Needed by 1 paper (not checked):

- [Jean-François Lafont, Lorenzo Ruffoni, *Special cubulation of strict hyperbolization*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01241-9): as Salvetti complex (finite graphs Λ)

### Sasaki metric

Also: Sasaki metric on the tangent bundle.  
For a Riemannian manifold (M,g), the Levi-Civita connection splits T(TM)=H⊕V into horizontal and vertical subbundles. The Sasaki metric on TM makes H and V orthogonal, with dπ on H and the connection map K on V isometries onto TM; its restriction to the unit tangent bundle is the standard metric on SM.

Built on: Levi-Civita connection; Unit tangent bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HyperbolicDynamicsAndThermodynamicFormalism §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (same).  
Needed by 1 paper (not checked):

- [Tristan Humbert, *Katok’s entropy conjecture near real and complex hyperbolic metrics*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0023): as Sasaki metric (restricted to SM)

### Scalable space

Also: Scalable manifold.  
A formal simply connected finite complex or compact Riemannian manifold Y (possibly with boundary) is scalable if there is C>0 such that, for infinitely many integers p≥1, there is a C(p+1)-Lipschitz map Y→Y inducing multiplication by p^k on H^k(Y;ℝ) in every degree k. For closed n-manifolds this gives self-maps of degree ≍L^n with Lipschitz constant O(L).

Built on: Formal space; Cohomology ring; Degree of a map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RationalHomotopyModels, after §7.1.  
Needed by 1 paper (not checked):

- [Aleksandr Berdnikov, Larry Guth, Fedor Manin, *Degrees of maps and multiscale geometry*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2023.33): as Scalable space (general, including manifolds with boundary; cohomological self-map criterion taken as definition)

### Scalar curvature

The scalar curvature of a pseudo-Riemannian metric is the contraction R=g^(ij)Ric_ij. The inverse metric, with its signature, is used for this trace rather than an auxiliary positive-definite inner product.

Built on: Lorentzian metric; Ricci tensor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SemiRiemannianFoundations §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (same); [SemiRiemannianFoundations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemiRiemannianFoundations) (same); [PositiveScalarCurvature §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveScalarCurvature) (narrower).  
Needed by 1 paper (not checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Scalar curvature (four-dimensional Lorentzian Einstein–scalar geometry)

### Scalar-field stress-energy tensor

Also: Scalar field stress-energy tensor.  
For a real scalar field φ with potential V, the stress-energy tensor in signature (-,+,…,+) is T=dφ⊗dφ-g((1/2)g⁻¹(dφ,dφ)+V(φ)). The massless free-field variant has V=0, and a gravitational coupling factor is specified in Einstein’s equation rather than built into T.

Built on: Lorentzian metric.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocalVariationalFieldTheory §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalVariationalFieldTheory) (wider).  
Needed by 1 paper (not checked):

- [Xinliang An, *Naked singularity censoring with anisotropic apparent horizon*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.3): as Scalar field stress-energy tensor (massless real scalar, no potential and no 8π factor)

### Scalloped region

Also: Scalloped region bounded by four families of non-separated leaves.  
In a bifoliated plane, a scalloped region is an open unbounded set U on which the bifoliation is trivial (no singular points; any two points' leaves cross). Its boundary is the union of four bi-infinite families l_k^(1,+),l_k^(2,+)∈F^+ and l_k^(1,−),l_k^(2,−)∈F^− (k∈Z), each family pairwise non-separated. They are ordered so that a unique leaf f_k^(1,−) makes perfect fits with l_k^(1,+) and l_(k+1)^(1,+); these leaves accumulate on ∪l_i^(1,−) as k→∞ and on ∪l_i^(2,−) as k→−∞, and likewise for the other families.

Built on: Non-separated leaves; Perfect fit; Bifoliated plane.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: pseudo-Anosov flows, bifoliated planes and lozenges.  
Needed by 1 paper (not checked):

- [Thomas Barthelmé, Steven Frankel, Kathryn Mann, *Orbit equivalences of pseudo-Anosov flows*, Inventiones mathematicae 240 (2025), no. 3](https://doi.org/10.1007/s00222-025-01332-1): as Scalloped region (general)

### Second complex dilatation

Also: Second Beltrami coefficient; Dilatation of a harmonic map; Analytic dilatation.  
For a sense-preserving locally quasiregular or harmonic map f of a planar domain, the second complex dilatation is ω_f=conj(f_z̄)/f_z=(f̄)_z/f_z, so that f satisfies the second Beltrami equation conj(f_z̄)=ω_ff_z; |ω_f| equals the modulus of the Beltrami coefficient. For a sense-preserving harmonic map f=h+ḡ, ω_f=g′/h′ is holomorphic with |ω_f|<1.

Built on: Wirtinger derivatives; Beltrami coefficient.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for QuasiregularMaps, after §2.10.  
Needed by 1 paper (not checked):

- [David Kalaj, Petar Melentijević, *Gaussian Curvature Conjecture For Minimal Graphs*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0034): as Second complex dilatation (sense-preserving harmonic maps of the disc)

### Second variation of Allen–Cahn energy

The Hessian of E_ε at a scalar field u is Q_(ε,u)(ζ,ψ)=∫[ε⟨∇ζ,∇ψ⟩+ε⁻¹W″(u)ζψ]dvol on the specified variations. With compact support or appropriate boundary conditions, its operator is -εΔ_g+ε⁻¹W″(u).

Built on: Allen–Cahn energy; Double-well potential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: phase transitions and free boundaries: Allen–Cahn, one-phase Bernoulli and blow-up limits.  
Needed by 1 paper (not checked):

- [Otis Chodosh, Christos Mantoulidis, *Minimal surfaces and the Allen–Cahn equation on 3-manifolds: index, multiplicity, and curvature estimates*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.4): as Second variation of Allen–Cahn energy (compactly supported tests or all smooth tests on a closed manifold)

### Second variation of perimeter

Also: Second variation of volume; Second variation of a cluster.  
With the same autonomous flow F_t of a compactly supported smooth field X, δ²_XP(E)=d²/dt²|₀P_μ(F_t(E)) and δ²_XV(E)=d²/dt²|₀μ(F_t(E)). The flow need not preserve volume; for clusters the variations are cellwise, with the exterior cell assigned minus the sum of the others.

Built on: First variation of perimeter.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RiemannianGeometry §R5b.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower).  
Status of the work: planned for GaussianIsoperimetryAndClusters, after §4.2.  
Needed by 1 paper (not checked):

- [Emanuel Milman, Joe Neeman, *The structure of isoperimetric bubbles on $\mathbb{R}^n$ and $\mathbb{S}^n$*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a2): as Second variation (unweighted clusters in R^n and S^n)

### Second variation of the Dirichlet energy

Also: Index form of a harmonic map; Jacobi form of a harmonic map; Hessian of the energy.  
For a (weakly) harmonic map u:M→N⊂R^L, the second variation is the quadratic form Q_u(v)=∫_M(|dv|²−⟨tr_gII_N(du,du),II_N(v,v)⟩)dv_g on V(u)={v∈W^{1,2}∩L^∞(M,R^L): v(x)∈T_{u(x)}N a.e.}, with compact support on noncompact domains. For smooth u it equals the intrinsic form ∫_M(|∇v|²−Σ_i⟨R^N(v,du(e_i))du(e_i),v⟩)dv_g on sections of u*TN.

Built on: Harmonic map; Second fundamental form; Sobolev space of maps into a manifold.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RiemannianGeometry §R3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower).  
Status of the work: planned for the new roadmap HarmonicMapsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Mikhail Karpukhin, Daniel Stern, *Existence of harmonic maps and eigenvalue optimization in higher dimensions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01247-3): as Second variation of Dirichlet energy (weakly harmonic maps into N⊂R^L; compactly supported variations on R^m)

### Seiberg–Witten basic class

Also: Basic class; Mod-two basic class.  
For a closed oriented 4-manifold with b₂⁺≥2, a class c∈H²(M;ℤ) is a Seiberg–Witten basic class if c=c₁(s) for a Spinᶜ structure s with SW(M,s)≠0; a mod-two basic class requires d(s)=0 and SW₂(M,s)=1. There are finitely many basic classes, they are characteristic, and the set is invariant under c↦−c.

Built on: Seiberg–Witten invariant; First Chern class; Spinᶜ structure; Seiberg–Witten formal dimension.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SeibergWittenTheory, after §8.3.  
Needed by 1 paper (not checked):

- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Mod-two basic class (mod two, d=0, simply connected 4-manifolds where c determines s)

### Seiberg–Witten configuration space

Also: Spinor configuration; Configuration pair (A,Ψ); Reducible configuration; Irreducible configuration.  
For a Riemannian manifold with Spinᶜ structure and spinor bundle S, a configuration is a pair (A,Ψ) of a unitary Spinᶜ connection A on S (compatible with Clifford multiplication and the Levi-Civita connection) and a section Ψ of S. It is reducible if Ψ≡0 and irreducible otherwise; the configuration space is the affine space of such pairs, Sobolev-completed as needed.

Built on: Spinᶜ structure; Connection on a vector bundle; Clifford multiplication.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SeibergWittenTheory §4.1 Sobolev completions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (narrower); [SeibergWittenTheory §4.5 Properness and the quotient](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (narrower).  
Status of the work: planned for a new roadmap: symplectic and contact topology and Floer theory: symplectic capacities and ellipsoid embeddings, Legendrian links and exact Lagrangian fillings, monopole Floer homology.  
Needed by 1 paper (not checked):

- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Spinor configuration (Spinᶜ 3- and 4-manifolds)

### Seiberg–Witten equations

Also: Monopole equations; Perturbed Seiberg–Witten equations.  
On a closed oriented Riemannian four-manifold with Spinᶜ structure s, the perturbed Seiberg–Witten equations for a unitary connection A on the determinant line and a positive spinor ψ are D_Aψ=0 and F_A⁺=q(ψ)+η, where q(ψ) is the trace-free part ψψ*−½|ψ|²Id of ψ⊗ψ*, read as an imaginary self-dual two-form through Clifford multiplication, and η is an imaginary self-dual perturbation. Numerical constants in q and in Clifford multiplication vary between sources.

Built on: Spinᶜ Dirac operator; Spinor bundle; Unitary connection; Spinᶜ structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SeibergWittenTheory §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (same).  
Needed by 1 paper (not checked):

- [David Baraglia, Hokuto Konno, *Irreducible 4-manifolds can admit exotic diffeomorphisms*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0040): as Seiberg–Witten equation (generic imaginary self-dual perturbation)

### Seiberg–Witten Floer homotopy type

Also: Seiberg–Witten Floer spectrum; SWF(Y,s); Manolescu's Floer spectrum; Equivariant Seiberg–Witten Floer homotopy type.  
For a rational homology 3-sphere Y with spinᶜ structure s and metric g, SWF(Y,s) is the S¹-equivariant stable homotopy type Σ^{−n(Y,s,g)C}Σ^{−V^0_λ}I^μ_λ, where I^μ_λ is the equivariant Conley index of the finite-dimensional approximation of the Seiberg–Witten gradient flow (the flow of l+c) on the span V^μ_λ of eigenvectors of l with eigenvalues in (λ,μ] in the global Coulomb slice, and the desuspensions make it independent of λ, μ and g. Additional symmetries (spin structures, or Z_p-actions preserving s and g) give Pin(2)- or (S¹×Z_p)-equivariant versions.

Built on: Conley index; Chern–Simons–Dirac functional; Spinᶜ structure; Homology sphere; Dirac operator; Cellular action.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: symplectic and contact topology and Floer theory: symplectic capacities and ellipsoid embeddings, Legendrian links and exact Lagrangian fillings, monopole Floer homology.  
Needed by 1 paper (not checked):

- [Sungkyung Kang, JungHwan Park, Masaki Taniguchi, *Exotic Dehn twists and homotopy coherent group actions*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01378-1): as Seiberg–Witten Floer homotopy type ((S¹×Z_p)-equivariant version for a Z_p-action preserving [s] and g; correction term omitted in the entry)

### Seiberg–Witten formal dimension

Also: Expected dimension of the Seiberg–Witten moduli space; d(s).  
For a Spinᶜ structure s on a closed oriented 4-manifold M, d(s)=(c₁(s)²−2χ(M)−3σ(M))/4, where c₁(s)² is the intersection-form square of c₁(det s) and σ(M) the signature. It is an integer because c₁(s) is characteristic, and by the Atiyah–Singer index theorem it equals the index of the linearized, gauge-fixed Seiberg–Witten equations, i.e. the expected dimension of the moduli space.

Built on: First Chern class; Intersection form; Euler characteristic; Spinᶜ structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SeibergWittenTheory §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (same); [SeibergWittenTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (same); [TaubesGromov §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TaubesGromov) (narrower).  
Needed by 1 paper (not checked):

- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Seiberg–Witten formal dimension (closed oriented 4-manifolds; only d(s)=0 used)

### Seiberg–Witten quadratic map

Also: Spinor quadratic form; σ(ψ); q(ψ).  
On a Spinᶜ 4-manifold, the quadratic map sends a positive spinor ψ to the trace-free Hermitian endomorphism (ψψ*)₀=ψ⊗ψ*−½|ψ|²Id of S⁺, identified through Clifford multiplication ρ:Λ⁺⊗ℂ≅sl(S⁺) with an imaginary-valued self-dual two-form σ(ψ)=ρ⁻¹((ψψ*)₀). It enters the curvature equation F_A⁺=σ(ψ) (plus a perturbation); normalization constants depend on whether A is a connection on the determinant line or on its formal square root.

Built on: Spinor bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SeibergWittenTheory §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (same); [SeibergWittenTheory §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SeibergWittenTheory) (narrower).  
Needed by 1 paper (not checked):

- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Seiberg–Witten quadratic map (fibrewise map S⁺→iΛ⁺ with normalization matched to F_A⁺=σ(ψ)+μ)

### Seifert genus

Also: Genus of a knot; Three-genus; g(K).  
The Seifert genus g(K) of a knot K in S³ is the minimum genus of a Seifert surface of K; it vanishes exactly for the unknot.

Built on: Seifert surface; Genus of a surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (wider).  
Needed by 1 paper (not checked):

- [John A. Baldwin, Steven Sivek, *Floer homology and non-fibered knot detection*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.28): as Seifert genus (knots in S³)

### Semi-Ricci-flat form

Also: Semi-Ricci-flat metric; Fibrewise Ricci-flat form.  
For a holomorphic submersion f:X°→B° with Calabi–Yau fibres and a Kähler form ω₀ on X, the semi-Ricci-flat form is the closed real (1,1)-form ω_SRF=ω₀+i∂∂̄ρ on X° whose restriction to each fibre X_z is the unique Ricci-flat Kähler metric in [ω₀|_{X_z}]; the fibrewise potential ρ is normalized (e.g. by zero fibrewise average) so that it depends smoothly on z. It need not be positive or semipositive on the total space.

Built on: Calabi–Yau manifold; Kähler potential; Kähler manifold.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexKahlerGeometry, after §6.1.  
Needed by 1 paper (not checked):

- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Semi-Ricci-flat form (smooth part of an Iitaka fibration)

### Semiample line bundle

Also: Semi-ample line bundle.  
A line bundle L on a compact complex manifold or projective variety is semiample if L^p is globally generated for some integer p≥1. Semiample bundles are nef but not conversely, and for semiample L the maps given by sections of L^p for sufficiently divisible p stabilize to a fibration with connected fibres.

Built on: Globally generated line bundle; Tensor power of a line bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [AlgebraicModuliForArithmeticGeometryPartII §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower).  
Status of the work: planned for ComplexKahlerGeometry, after §4.5.  
Needed by 1 paper (not checked):

- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Semiample line bundle (L=K_X of a compact Kähler manifold)

### Semipositive non-archimedean metric

Also: Continuous semipositive metric; Continuous psh metric on L^an.  
A continuous metric on L^an, L ample, is semipositive if it is a uniform limit of non-archimedean Fubini–Study metrics; its potential is then a continuous L-psh function. Some sources instead take uniform limits of semipositive model metrics (model metrics of nef model line bundles); for ample L the two agree (a theorem).

Built on: Non-archimedean Fubini–Study metric; Continuous metric on a non-archimedean line bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TropicalAndBerkovichArithmetic §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower); [ArithmeticDynamics §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §6.3.  
Needed by 1 paper (not checked):

- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Continuous semipositive metric (uniform limits of NA Fubini–Study metrics)
