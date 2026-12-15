# Number theory: definitions 1301 to 1400 of 2013

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Hecke orbit

For a point of an arithmetic or Shimura level space with its Hecke correspondences, the Hecke orbit is the set of points obtainable by finite chains of the allowed correspondences. Equivalently, where a compatible level tower exists, it is the projection of the orbit of a lift under the specified adelic group; the full finite-adelic orbit and the prime-to-p orbit use different acting groups and may meet multiple connected components.

Built on: Hecke correspondence action; PEL Shimura variety.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [ShimuraVarietiesPartII §4.11 Tensor detection on a prime-to-p Hecke orbit](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarietiesPartII).  
Status of the work: planned for PELModuli, after §M1.13.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Hecke orbit (all prime-to-p correspondences on a hyperspecial special fiber)

### Heegner–Drinfeld cycle

For a finite flat quadratic cover of smooth projective curves over a finite field, put T=(Res G_m)/G_m; pushforward of line bundles on the cover induces a morphism from the corresponding torus-shtuka stack to a PGL_2-shtuka stack, after matching the legs and any level and boundary data. A Heegner–Drinfeld cycle is the proper pushforward of the fundamental cycle of that torus-shtuka stack, with the leg signs and level choices specified as part of the cycle datum. When the source is proper it defines a Chow class with proper support, and its étale realization uses the cycle class map with its usual Tate twist.

Built on: Global G-shtuka; Picard stack; Fundamental cycle; Chow group; Proper pushforward of algebraic cycles; Étale cycle class map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GlobalShtukasAndFunctionFieldLanglands, after §2.4.  
Needed by 1 paper (not checked):

- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Heegner–Drinfeld cycle (Rank-one source with Iwahori and infinity data, chosen geometric infinity component xi, and rational proper-support pushforward; also its cohomological realization)

### Height of a rational subspace

Also: Schmidt height; H(v); covolume of the integer points of a rational subspace.  
For a k-dimensional rational subspace v⊂R^d (k≥1), H(v)=covol(v∩Z^d)=|v_1∧…∧v_k| for any Z-basis of v∩Z^d, with the Euclidean norm on Λ^k R^d; it is independent of the basis and equals the norm of the primitive integral Plücker vector of v. One has H(v)=H(v^⊥), and conventionally H({0})=1; more generally H_L(W)=covol(W∩L) for a lattice L.

Built on: Rational linear subspace.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [DiophantineApproximationAndTranscendence §2.5 Absolute twisted heights and subspace weights (paragraph on absoluteHeight2 and subspaceHeight)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiophantineApproximationAndTranscendence).  
Status of the work: defined in DiophantineApproximationAndTranscendence §2.5.  
Needed by 1 paper (not checked):

- [Nicolas de Saxcé, *Rational approximations to linear subspaces*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.2): as Height of a rational subspace (Euclidean norm; other norms give comparable heights)

### Height of a Weierstrass equation

A coefficient height of a Weierstrass equation is a specified size function on its coefficient tuple, formed from chosen local absolute values or an absolute projective Weil height and a specified parameter set. Common conventions are H(1:a1:a2:a3:a4:a6) and, for integral short equations y²=x³+Ax+B, max(|A|³,|B|²); the convention, scaling, and any minimality or isomorphism identification must be stated. A counting height is required to have finite bounded-height sets on the chosen parameter space.

Built on: Weighted coefficient height; Weil height for a line bundle; Density with respect to a height.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [EllipticCurves §Layer 8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurves) (narrower).  
Needed by 1 paper (not checked):

- [Ana Caraiani and James Newton, *On the modularity of elliptic curves over imaginary quadratic fields*, arXiv:2301.10509](https://arxiv.org/abs/2301.10509): as Height of a Weierstrass equation (Height ordering of Weierstrass equations; the paper does not specify which convention)

### Height regulator

For two rank-r lattices or locally free modules M,N equipped with a height pairing h:M×N→L, its regulator is the determinant pairing wedge^r M tensor wedge^r N→Sym^r L obtained by the signed sum of products of matrix entries. For a scalar-valued pairing this is a determinant up to units after choosing bases, or intrinsically the image ideal/module of the determinant pairing. On torsion-free Selmer sheaves use their locally free locus and the specified extension of this determinant module; rank one gives the height of two generators.

Built on: Nekovář p-adic height pairing.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ModularIwasawaMainConjectures §3.7 The cyclotomic p-adic height of an elliptic curve](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularIwasawaMainConjectures) (narrower).  
Status of the work: planned for SelmerIwasawaCohomology, after §3.14.  
Needed by 1 paper (not checked):

- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Height regulator (integral and family p-adic Selmer regulators with Gamma_F-valued heights)

### Hermitian matrix

Also: Herm_m; Hermitian form matrix.  
For a commutative ring R with involution σ, a matrix T∈M_m(R) is Hermitian if σ(T)^t=T; Herm_m(R) is the module of such matrices, functorial in R (for a quadratic algebra R/R_0 a subfunctor of the Weil restriction of M_m). Over C, Herm_m(C)_{>0} denotes the positive definite ones; Gram matrices of Hermitian forms are Hermitian.

Built on: Quadratic étale algebra.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [AdelicUnitaryGroupsAndAlgebraicModularForms §Conventions and notation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/AdelicUnitaryGroupsAndAlgebraicModularForms) (narrower); [EuclideanJordanAlgebras §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EuclideanJordanAlgebras) (narrower); [EndoscopicTransferAndUnitaryTraceComparisonPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparisonPartII) (narrower).  
Needed by 1 paper (not checked):

- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Hermitian matrix (m×m over F, O_F, C and F_0⊗F for imaginary quadratic or local quadratic F; positive definite complex ones)

### Hermitian modular form

Fix an arithmetic subgroup Γ of U(n,n), its matrix upper-half-space domain and an integer weight k. A smooth scalar Hermitian modular form in the smooth convention is a function f with f((az+b)(cz+d)^(−1))=det(cz+d)^k f(z) and the stipulated growth condition at every cusp; a character or vector-valued automorphy factor can be included as additional data. Holomorphic Hermitian modular forms additionally require holomorphy on the domain and at cusps, while smooth nonholomorphic forms need not satisfy that restriction.

Built on: Hermitian symmetric domain; Unitary group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AutomorphicBundles §11.1 Classical automorphic forms](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicBundles) (narrower).  
Status of the work: planned for AutomorphicBundles, after §11.3.  
Needed by 1 paper (not checked):

- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Hermitian modular form (possibly nonholomorphic scalar-weight n form for U(n,n))

### Hermitian space

Also: Hermitian form; Non-degenerate Hermitian module.  
For a quadratic étale algebra F/F_0 with nontrivial involution σ, a Hermitian space is a finite free F-module V with an F_0-bilinear pairing (·,·) that is F-linear in one variable, σ-semilinear in the other, and satisfies (y,x)=σ(x,y); it is nondegenerate if a Gram matrix is invertible. When F/F_0 is C/R (or at a real place of a CM extension) it has a signature (p,q).

Built on: Quadratic étale algebra; Gram matrix.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HermitianFormsAndLattices §Spaces.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (same); [HermitianFormsAndLattices §Invariants of a space.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower); [PELModuli §M0.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower).  
Needed by 1 paper (not checked):

- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Hermitian space over a quadratic extension (σ-linear in the first variable, imaginary quadratic F/Q of signature (n−1,1) containing a self-dual O_F-lattice, and local quadratic étale F/F_0)

### Higgs complex

For an L-twisted Higgs bundle (E,theta), its Higgs complex has degree-j term E tensor Omega_X^j tensor L^j and differential e tensor omega mapping to theta(e) wedge omega. It starts in degree zero, and integrability of theta makes the differential square zero; take L=O_X for the ordinary untwisted complex.

Built on: Higgs bundle; Kähler differential.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [HodgeTateAndCanonicalSubgroups §7.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower); [HodgeTateAndCanonicalSubgroups §7.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower).  
Needed by 1 paper (not checked):

- [Ben Heuer, *A p-adic Simpson correspondence for smooth proper rigid varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Higgs complex (degree-j term E tensor Omega^j(-j))

### Higher Chow group

Also: Bloch's higher Chow group; CH^q(X,p).  
For X equidimensional of finite type over a field k, z^q(X,p) is the free abelian group on integral closed subvarieties of codimension q in X×Δ^p that meet all faces properly, with Δ^p=Spec k[t_0,…,t_p]/(Σt_j−1). Alternating sums of face restrictions make z^q(X,•) a complex, and CH^q(X,p;A)=H_p(z^q(X,•)⊗A). CH^q(X,0)=CH^q(X), and CH_i(X,p)=CH^{dim X−i}(X,p).

Built on: Chow group; Algebraic cycle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [KTheoryFiniteLocalFields §3.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KTheoryFiniteLocalFields) (wider); [MotivicEtaleKTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicEtaleKTheory) (narrower).  
Needed by 1 paper (not checked):

- [Zhiyu Tian, *Local-global principle and integral Tate conjecture for certain varieties*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1054): as Higher Chow group with coefficients (with coefficients A, codimension and dimension indexing)

### Higher cycle class map

Also: Geisser–Levine cycle map; Étale cycle map on higher Chow groups.  
For X of finite type over a field k and m invertible in k, the higher cycle class map CH^q(X,p;Z/m)→H^{2q−p}_et(X,μ_m^{⊗q}) (X smooth), or CH_i(X,p;Z/m)→H^BM_{2i+p}(X,Z/m(i)) in general, compares motivic and étale cohomology; for p=0 it is the étale cycle class map. Over smooth X it is the map of Geisser–Levine obtained from comparing Zariski and étale motivic complexes.

Built on: Higher Chow group; Étale Borel–Moore homology; Étale Tate twist; Étale cycle class map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §4.8.  
Needed by 1 paper (not checked):

- [Zhiyu Tian, *Local-global principle and integral Tate conjecture for certain varieties*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1054): as Higher cycle class map (algebraically closed field, Z/m coefficients, Borel–Moore target)

### Higher Heegner cycle

A higher Heegner cycle on a Kuga–Sato variety is a cycle in a CM fiber obtained from graphs of CM endomorphisms, with horizontal and vertical corrections removing the nonprimitive cohomology, followed by the alternating projector on the fiber factors. In codimension κ, the conventional cycle is built from κ−1 corrected graph divisors, with normalization, orientation and level pushforward factors specified separately.

Built on: Kuga–Sato variety; Small CM cycle.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EulerSystemsAndKolyvaginSystems §3.8 Derivative classes of ring-class anticyclotomic Euler systems and their local conditions at `p`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EulerSystemsAndKolyvaginSystems); [EulerSystemsAndKolyvaginSystems §3.6 Uniform restriction control throughout the ring-class tower](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EulerSystemsAndKolyvaginSystems).  
Status of the work: planned for GrossZagierAndArithmeticHeights, after §8.8.  
Needed by 1 paper (not checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Higher Heegner cycle (codimension κ normalized CM cycles with self-intersection (−1)^(κ−1), level descent and m^((κ−1)/2) weights)

### Higman invariant

Also: Local monodromy conjugacy class; Nielsen type.  
For a tame G-cover and a marked branch point, choose a point above it with cyclic inertia I of order e and its faithful cotangent character χ:I→μ_e. After choosing compatible primitive roots of unity, the Higman invariant is the conjugacy class in G of χ^(−1)(ζ_e), independent of the chosen point above the marking.

Built on: Admissible G-cover; Stabilizer character of a line bundle.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [NonabelianLevelStructures §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonabelianLevelStructures) (narrower).  
Needed by 1 paper (not checked):

- [William Y. Chen, *Nonabelian level structures, Nielsen equivalence, and Markoff triples*, Annals of Mathematics 199 (2024), no. 1](https://annals.math.princeton.edu/2024/199-1/p05): as Higman invariant (monodromy conjugacy class at the sole marking of a genus-one G-cover)

### Hilbert modular newform

A Hilbert modular newform over a totally real field is a normalized cuspidal holomorphic Hilbert modular form of specified weight and central character which is a simultaneous Hecke eigenvector in the new subspace at its conductor level. The new subspace is the Petersson-orthogonal complement of the oldforms obtained from lower levels, and normalization fixes the first Fourier coefficient to one; in weight notation (k,r), k_tau>=2 and k_tau congruent to r modulo 2 fix the archimedean lowest weights and norm twist.

Built on: Cuspidal automorphic form; Petersson inner product; Central character; Newvector.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HilbertModularForms §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularForms).  
Needed by 1 paper (not checked):

- [Atsushi Ichino, Kartik Prasanna, *Hodge classes and the Jacquet–Langlands correspondence*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Hilbert modular newform (holomorphic cuspidal eigenform of weight (k,r), even k and r=0 in the main case)

### Hilbert p-class field

Also: Maximal unramified abelian p-extension.  
For a number field K and prime p, the Hilbert p-class field is the maximal abelian extension of K of p-power degree unramified at every place, inside a fixed algebraic closure. Under the ordinary class-field convention its Galois group is the p-primary quotient of the ideal class group; if only finite-place unramifiedness is required the convention at real places must instead be specified.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [IntegralIwasawaTheory §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralIwasawaTheory).  
Needed by 1 paper (not checked):

- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Maximal unramified abelian p-extension (maximal everywhere-unramified abelian p-extension of a cyclotomic number field)

### Hilbert scheme

For a projective morphism X→S with a chosen relatively ample line bundle and polynomial P, the Hilbert functor assigns to T→S the closed subschemes Z of X_T that are flat over T and have fiberwise Hilbert polynomial P. Its representing scheme, when it exists, is Hilb^P_(X/S); for a quasi-projective space one uses the corresponding locus of families in a projective compactification satisfying the required containment and properness conditions.

Built on: Hilbert polynomial; Projective morphism; Flat family of coherent sheaves.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry); [SchemeAndStackFoundations §4.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations).  
Needed by 1 paper (not checked):

- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Hilbert scheme (fixed-Hilbert-polynomial projective families; open/quasi-projective restrictions)

### Hilbert subset

A Hilbert subset of an integral k-variety Y is specified by a dense open Y_0 and finitely many integral finite etale covers W_i to Y_0. It consists of the scheme points y of Y_0 for which every fiber (W_i)_y is irreducible; restricting to k-rational points gives the rational-point version.

Built on: Étale site.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [InverseGaloisAndArithmeticFundamentalGroups §IG.2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups).  
Needed by 1 paper (not checked):

- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Hilbert subset (scheme points, including nonrational closed points and generic points)

### Hilbert symbol

Also: Norm residue symbol; Hilbert symbol of order m; (a,b)_m.  
For a local field L containing m distinct m-th roots of unity, the Hilbert symbol of order m is the pairing L^××L^×→μ_m, (a,b)=rec(a)(β)/β for any β with β^m=b, where rec is the local Artin reciprocity map. It is bimultiplicative, satisfies (a,1−a)=1 and (a,b)(b,a)=1, induces a perfect pairing on L^×/L^{×m}, and equals the cup product of Kummer classes followed by the local invariant; conventions differ by inversion or by swapping the arguments, and by the normalisation of rec.

Built on: Artin reciprocity map; Root-of-unity group scheme; Kummer symbol; Local Brauer invariant.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [ClassicalArithmeticCompletion §1.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower); [ClassicalArithmeticCompletion §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower); [K2SymbolsBrauerPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K2SymbolsBrauerPartII) (narrower); [QuadraticFormInvariants §6C](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuadraticFormInvariants) (narrower).  
Needed by 1 paper (not checked):

- [Alexander Smith, *The distribution of ℓ^{∞}-Selmer groups in degree ℓ twist families I*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1062): as Hilbert symbol of order m (μ_m-valued symbol on local fields with Neukirch's conventions)

### Hilbert's tenth problem

For an effectively presented ring R with a fixed effective coefficient encoding, Hilbert’s tenth problem over R asks for an algorithm deciding whether an input polynomial in finitely many variables has a zero in R. A negative solution means that this solvability predicate is not computable; the problem over a general R is a definition, not an assertion of undecidability.

Built on: Diophantine set.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LogicAndDefinabilityInNumberTheory §4.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory); [LogicAndDefinabilityInNumberTheory §4.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (narrower).  
Needed by 1 paper (not checked):

- [Levent Alpöge, Manjul Bhargava, Wei Ho, Ari Shnidman, *Rank stability in quadratic extensions and Hilbert's tenth problem for the ring of integers of a number field*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-3): as Hilbert's tenth problem (general)

### Hochschild–Serre filtration

For X over a field k and a coefficient sheaf with descent, the Hochschild–Serre spectral sequence E_2^(a,b)=H^a(G_k,H^b_et(X_kbar,F))⇒H^(a+b)_et(X,F) supplies its abutment with a decreasing filtration by Galois degree. Its associated graded pieces are E_∞^(a,b); the edge morphism from the first filtered piece has values in the appropriate surviving part of H^1(G_k,H^(n−1)_et), subject to the spectral-sequence differentials.

Built on: Galois action on étale cohomology; Étale cohomology of an adic space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GaloisActionOnEtaleCohomology §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaloisActionOnEtaleCohomology); [PadicFamilies §4.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies); [KatoEulerSystems §3a.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KatoEulerSystems).  
Status of the work: planned for GaloisActionOnEtaleCohomology, after §2.5.  
Needed by 1 paper (not checked):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Hochschild–Serre filtration (geometrically trivial absolute cycle classes projected to H^1(E,V_π))

### Hodge and Newton number

Also: Hodge number and Newton number.  
For a filtered Frobenius–monodromy module D over K_0 with filtered extension D_K, its Hodge number is t_H(D)=sum_i i dim_K gr^i(D_K) and its Newton number is t_N(D)=v_p(det Phi), computed from a matrix of the semilinear Frobenius with v_p(p)=1. Use degree t_H-t_N; for an f-fold Frobenius normalize its determinant valuation by dividing by f if retaining the one-step convention.

Built on: Filtered Frobenius–monodromy module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory).  
Needed by 1 paper (not checked):

- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as Hodge and Newton numbers (filtered Frobenius module with N=0, one-step Witt Frobenius)

### Hodge bundle

For an abelian scheme π:A→S with zero section e, its Hodge bundle is ω_A=e*Ω¹_(A/S), equivalently π_*Ω¹_(A/S), the locally free sheaf of invariant differentials of rank dim(A/S). On the moduli stack it is the bundle obtained from the universal abelian scheme; its determinant is the Hodge determinant line bundle.

Built on: Abelian scheme; Kähler differential.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AbelianSchemesAndArithmeticModuli §A1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli); [PELModuli §M6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower); [ShimuraCompactifications §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications).  
Needed by 1 paper (not checked):

- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Hodge bundle (rank-g invariant cotangent bundle on an abelian scheme and on A_g)

### Hodge cohomology

For a smooth algebraic or analytic space, ordinary Hodge cohomology is H^q(X,Omega^p). More generally, for a filtered flat bundle E satisfying Griffiths transversality, define the Hodge cohomology of bidegree (q,p) to be the degree-(p+q) hypercohomology of gr_F^p DR(E), where the degree-j filtration term in DR(E) is F^(p-j)E tensor Omega^j. With the trivial coefficient filtration this reduces to H^q(X,Omega^p).

Built on: Filtered vector bundle with connection; de Rham complex; Hypercohomology.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [HodgeTateAndCanonicalSubgroups §7.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower); [CohomologyOfFunctorsOnTestRings §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/CohomologyOfFunctorsOnTestRings) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Hodge cohomology (graded filtered de Rham hypercohomology with flat coefficients)

### Hodge conjecture

Also: Hodge conjecture for endomorphisms; algebraicity of Hodge classes.  
A smooth projective complex variety X satisfies the Hodge conjecture in codimension k if every rational Hodge class in H^{2k}(X^an,Q) is a Q-linear combination of cycle classes of codimension-k algebraic subvarieties. For a sub-Hodge structure V⊂H^w(X,Q) the endomorphism version requires every endomorphism of the Hodge structure V (a Hodge class in V^∨⊗V⊂H^{2n}(X×X,Q)(n), n=dim X, via Künneth and Poincaré duality) to be induced by an algebraic correspondence on X×X.

Built on: Hodge class; Cycle class map; Algebraic correspondence; Hodge realization of cohomology.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MotivesAndAlgebraicCycles §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §7.1.  
Needed by 1 paper (not checked):

- [David Urbanik, *Geometric G-functions and atypicality*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0079): as Hodge conjecture for endomorphisms (endomorphisms of the Hodge structure on primitive H^w of a fibre X_x, used as a hypothesis on x)

### Hodge filtration on a Dieudonné crystal

Also: Dieudonné Hodge filtration.  
The Hodge filtration of the contravariant Dieudonné crystal of a p-divisible group X evaluated on its base S is Fil^0=D(X)_S, Fil^1=ω_X and Fil^2=0, with quotient D(X)_S/Fil^1=Lie(X^∨). For an abelian scheme it identifies with the degree-one de Rham Hodge filtration. With specified tensors, being of type μ means that locally under tensor-preserving trivializations this filtration is the one induced by μ, with the weight convention fixed.

Built on: Dieudonné crystal; Algebraic de Rham cohomology; Cocharacter.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [AbelianSchemesAndArithmeticModuli §A4.CR.7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower); [FiniteFlatGroupsAndIntegralPadicHodgeTheoryPartII §2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheoryPartII) (narrower).  
Needed by 1 paper (not checked):

- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Hodge filtration (contravariant Fil^1=ω_X, quotient Lie(X^∨), and μ-type condition)

### Hodge filtration splitting

A splitting at degree zero of a filtered vector space D is a linear section s:D/Fil⁰D→D of the quotient map, equivalently a complement D=Fil⁰D⊕im(s). For a de Rham realization it is called a Hodge filtration splitting, and an equivariant splitting is required to commute with the stated endomorphism algebra.

Built on: Algebraic de Rham cohomology.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [AnabelianGeometryAndNonabelianChabauty §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower).  
Status of the work: planned for AnabelianGeometryAndNonabelianChabauty, after §6.1.  
Needed by 1 paper (not checked):

- [Jennifer S. Balakrishnan, Netan Dogra, J. Steffen Müller, Jan Tuitman and Jan Vonk, *Explicit Chabauty–Kim for the split Cartan modular curve of level 13*, Annals of Mathematics 189 (2019)](https://arxiv.org/abs/1711.05846): as Hodge filtration splitting (general)

### Hodge homomorphism

A Hodge homomorphism on a finite-dimensional real vector space V is a real algebraic group homomorphism h:Res_(C/R)G_m→GL(V). With the cohomological convention V_C=⊕V^(p,q), h(z) acts on V^(p,q) as z^(−p) z̄^(−q), with complex conjugation interchanging (p,q) and (q,p); a specified G-structure requires h to factor through G_R. Pure weight w requires p+q=w for every nonzero summand.

Built on: Deligne torus; Algebraic representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ShimuraVarieties §P.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same); [ShimuraData §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (same); [ShimuraVarieties §P.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Status of the work: defined in ShimuraVarieties §P.3.  
Needed by 1 paper (checked):

- [Jacob Tsimerman, *The André-Oort conjecture for A_g*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p02): as Hodge homomorphism (Siegel complex structures on real symplectic spaces)

### Hodge locus

Also: Noether–Lefschetz locus; positive-dimensional Hodge locus.  
For a polarizable integral variation of Hodge structure V on a connected complex manifold or smooth variety S, the Hodge locus is the set of s∈S at which some tensor space V_s^{⊗a}⊗(V_s^∨)^{⊗b} contains more Hodge classes than at a very general point, equivalently at which the Mumford–Tate group of V_s is strictly smaller than the generic one. It is a countable union of closed irreducible algebraic subvarieties (Cattani–Deligne–Kaplan), the strict special subvarieties; the positive-dimensional Hodge locus is the union of those of positive dimension.

Built on: Variation of Hodge structure; Mumford–Tate group; Hodge class.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [ShimuraData §3.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (narrower).  
Status of the work: planned for ShimuraData, after §3.19.  
Needed by 1 paper (not checked):

- [David Urbanik, *Geometric G-functions and atypicality*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0079): as Hodge locus (general, and its positive-dimensional part)

### Hodge structure with coefficients

Also: L-Hodge structure.  
Fix a coefficient field L embedded in C, a finite-dimensional L-vector space V, and a specified real structure on V_C=V tensor_L C when it is not canonically supplied by L contained in R. A pure Hodge structure of weight n in this selected-embedding sense is a finite decreasing filtration F on V_C with V_C=F^p direct-sum conjugate(F^q) whenever p+q=n+1; the morphisms in the filtration convention are L-linear maps whose complexifications preserve F.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [HodgeStructures §Core definitions (the chief deliverable)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/HodgeStructures) (wider).  
Status of the work: defined in HodgeStructures.  
Needed by 1 paper (not checked):

- [Atsushi Ichino, Kartik Prasanna, *Hodge classes and the Jacquet–Langlands correspondence*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Hodge structure with coefficients (selected-embedding L-filtration convention)

### Hodge–Newton decomposability

Also: Hodge–Newton indecomposability; HN-decomposable.  
Let G be connected reductive over a p-adic field with quasi-split inner form H. For [b]∈B(G) and a dominant rational cocharacter δ≥ν_b, the pair is Hodge–Newton decomposable if there is a proper standard Levi subgroup M of H containing the centralizer of ν_b such that δ−ν_b lies in the Q-span of the relative coroots of M; it is Hodge–Newton indecomposable if no such M exists. For acceptable sets B(G,μ) one takes δ=μ^♢.

Built on: Newton point; Dominance order; Levi quotient; Galois average of a cocharacter; Acceptable σ-conjugacy class.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BunGAndNewtonStrata, after §1.23.  
Needed by 1 paper (not checked):

- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Hodge–Newton decomposability (pairs ([b′],δ) with δ=ν_b+(−μ^♢)^dom for B(G,μ,b))

### Hodge–Pink realization of a dual t-motive

For a pure uniformizable dual t-motive M, its Hodge–Pink realization has underlying k-space H^M=Hom_{A_t}(H_B(M),k), where k=F_q(t), and its weight filtration has a single jump at -w(M). Under the Betti comparison, its Hodge–Pink lattice is q^M=Hom_{C_infinity[t]}(sigma M_C,C_infinity[[t-theta]]) inside C_infinity((t-theta)) tensor_k H^M, where M_C is the scalar extension of M to C_infinity[t]. Together these data define H(M).

Built on: Hodge–Pink structure; Pure dual t-motive; Uniformizable dual t-motive; Betti realization of a dual t-motive.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anderson motives, Hodge–Pink structures and CM periods over function fields.  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Hodge–Pink realization (pure uniformizable effective dual t-motives)

### Hodge–Pink structure

Put k=F_q(t), k_infinity=F_q((1/t)), C=C_infinity, and z=t-theta; a Hodge–Pink structure is a finite-dimensional k-space H with an exhaustive separated increasing rational weight filtration W and a full C[[z]]-lattice q in C((z)) tensor_k H, using t mapped to theta+z. For every k_infinity-subspace V of H tensor_k k_infinity, set q_V=q intersect (C((z)) tensor_{k_infinity} V) and p_V=C[[z]] tensor_{k_infinity} V, using the continuous Taylor-expansion embedding k_infinity into C[[z]] at theta; require dim_C(q_V/(q_V intersect p_V))-dim_C(p_V/(q_V intersect p_V)) <= sum_mu mu dim_{k_infinity} gr_mu^W V, with equality for V=(W_mu H) tensor_k k_infinity. Morphisms are k-linear maps preserving W and carrying q into the target lattice; a structure is pure when W has a single jump.

Built on: Completed algebraic closure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anderson motives, Hodge–Pink structures and CM periods over function fields.  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Hodge–Pink structure (locally semistable global function-field Hodge–Pink structures)

### Hodge–Pink structure with complex multiplication

Also: Full complex multiplication of a Hodge–Pink structure.  
A Hodge–Pink structure H over k=F_q(t) has full complex multiplication by a CM function field K/k when it is equipped with an injective unital k-algebra map K to End_HP(H) and dim_k H=[K:k]. The endomorphisms preserve both its weight filtration and its Hodge–Pink lattice, so the underlying k-space is one-dimensional over K.

Built on: Hodge–Pink structure; CM function field.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anderson motives, Hodge–Pink structures and CM periods over function fields.  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Full complex multiplication (full multiplication by a specified CM function field)

### Hodge–Pink substructure

A Hodge–Pink substructure of (H,W,q) is a k-subspace Hprime endowed with W_mu Hprime=Hprime intersect W_mu H and qprime=q intersect (C_infinity((z)) tensor_k Hprime), such that (Hprime,W,qprime) satisfies the local semistability condition for a Hodge–Pink structure. Thus the inclusion is strict for the induced filtration and lattice; an arbitrary subspace is not automatically a substructure.

Built on: Hodge–Pink structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anderson motives, Hodge–Pink structures and CM periods over function fields.  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Hodge–Pink substructure (substructures of Hodge–Pink realizations of pure uniformizable CM dual t-motives)

### Hodge–Pink type

Also: CM Hodge–Pink type.  
For a Hodge–Pink structure H with full complex multiplication by K, split the standard lattice p=C_infinity[[z]] tensor_k H and its Hodge–Pink lattice q into rank-one components indexed by embeddings xi:K to C_infinity extending the base embedding. Write q_xi=z^(-w_xi)p_xi with integers w_xi; the Hodge–Pink type is the formal embedding sum Phi_H=sum_xi w_xi xi. This convention permits negative coefficients and fixes the sign by the negative exponent in the lattice equation.

Built on: Hodge–Pink structure with complex multiplication.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Anderson motives, Hodge–Pink structures and CM periods over function fields.  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Hodge–Pink type (types of CM substructures of realizations of effective dual t-motives)

### Hodge–Tate cocharacter

For a de Rham representation with values in a reductive group, a labelled Hodge–Tate cocharacter is the conjugacy class of a homomorphism mu_tau:G_m→G over the coefficient closure whose weight decomposition in every algebraic representation records the Hodge–Tate grading at the embedding tau. Choose the sign so that the cyclotomic character has weight +1; the opposite cocharacter gives the opposite common weight convention. The cocharacter is regular when its centralizer is a maximal torus, equivalently no root pairs to zero with it.

Built on: de Rham representation; Hodge–Tate representation; Cyclotomic character; Reductive group scheme.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PadicHodgeTheory §4.6 The Hodge–Tate cocharacter of the image](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheory) (narrower).  
Status of the work: planned for PadicHodgeTheory, after §4.6.  
Needed by 1 paper (not checked):

- [Najmuddin Fakhruddin, Chandrashekhar Khare, Stefan Patrikis, *Lifting and automorphy of reducible mod p Galois representations over global fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Hodge–Tate cocharacter (labelled regular cocharacters of reductive-group de Rham lifts)

### Hodge–Tate cohomology

Prismatic Hodge–Tate cohomology is the reduced prismatic complex, obtained by deriving reduction of the prismatic structure sheaf modulo its invertible prism ideal and taking derived sections. For a quasiregular semiperfectoid ring it is Δ̄_R=Δ_R/I; twists are derived reductions of Δ_R{i}, with Δ̄_R{1}=I/I², extended to other rings by descent and animation.

Built on: Absolute prismatic cohomology; Breuil–Kisin twist; Derived tensor product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PrismaticCohomologyPartII §4.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (same); [PrismaticCohomology §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Hodge–Tate cohomology (reduced Δ and Breuil–Kisin twists for p-quasisyntomic rings)

### Hodge–Tate spectral sequence

For a smooth proper p-adic analytic space X over C, the Hodge–Tate spectral sequence is obtained from the truncation filtration on Rν_*Ô_X for the map from the pro-étale to the analytic site. With the standard Hodge–Tate identifications its E₂^(i,j)=H^i(X,Ω^j)(−j) abuts to H_et^(i+j)(X,Q_p)⊗C.

Built on: Pro-étale site; Integral pro-étale period sheaf; Derived direct image; Tate twist of a realization.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CohomologyComparisons §2.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CohomologyComparisons); [CohomologyComparisons §2.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CohomologyComparisons).  
Status of the work: planned for CohomologyComparisons, after §2.14.  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Hodge–Tate spectral sequence (smooth proper X/C, E₂ page with cyclotomic twists)

### Hodge–Tate stack

For a p-adic formal scheme X, its Hodge–Tate stack assigns to a p-nilpotent test ring S the groupoid of Hodge–Tate Cartier–Witt divisors I→W(S) together with a map Spec(W(S)//I)→X in the formal animated sense. The canonical quotient map to S defines its projection to X, and prismatic twists descend to invertible sheaves O{i} on this stack.

Built on: Cartier–Witt divisor; Adic formal scheme; Breuil–Kisin twist.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PrismaticCohomologyPartII §4.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (narrower); [RationalAnalyticPrismatization §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RationalAnalyticPrismatization) (narrower).  
Status of the work: planned for PrismaticCohomologyPartII, after §4.13.  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Hodge–Tate stack (relative Hodge–Tate stack of Spf R with its twist line bundles)

### Holomorphic function with values in a locally convex space

Also: vector-valued holomorphic function; weakly holomorphic vector-valued function; holomorphic family; analytic family.  
Let M be a complex manifold and E a Hausdorff locally convex complex topological vector space. A map f:M→E is weakly holomorphic if ℓ∘f is holomorphic for every continuous linear functional ℓ on E, and strongly holomorphic if near each point it is given by a convergent E-valued power series (equivalently, complex-differentiable in the topology of E). Strongly holomorphic maps are weakly holomorphic, and the two notions agree when E is quasi-complete (e.g. Fréchet or LF).

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AutomorphicSpectralTheory §0.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory); [BanachAlgebras §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BanachAlgebras).  
Status of the work: planned for LocallyConvexDuality, after §2.4.  
Needed by 1 paper (not checked):

- [Joseph Bernstein, Erez Lapid, *On the meromorphic continuation of Eisenstein series*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1020): as Holomorphic vector-valued function (weak definition, E Hausdorff locally convex (the growth spaces and their stages))

### Holomorphic line bundle

A holomorphic line bundle on a complex analytic space is a locally free rank-one module over its sheaf of holomorphic functions. Equivalently it is given by nowhere-zero holomorphic transition functions satisfying the cocycle rule; algebraicity is an additional condition outside the proper algebraic comparison setting.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexComparisonPartII §C1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (same); [ComplexManifolds §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexManifolds) (narrower).  
Needed by 1 paper (not checked):

- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Holomorphic line bundle (general)

### Holonomic arithmetic D-module

In the Frobenius-generated arithmetic coefficient theory, a holonomic arithmetic D-module on X is an object of the holonomic heart of the overholonomic arithmetic D-module category. Locally it is represented on a smooth formal frame by a coherent module over the overconvergent arithmetic differential operators with the prescribed support and boundary localization, in the subcategory generated by objects admitting a power of Frobenius. This uses the arithmetic holonomic convention and is distinct from ordinary algebraic D-module holonomicity.

Built on: Overholonomic arithmetic D-module; Holonomic t-structure; Arithmetic differential operator; Frame in rigid cohomology.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [KloostermanSheavesAndBesselIsocrystals §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanSheavesAndBesselIsocrystals); [KloostermanSheavesAndBesselIsocrystals §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanSheavesAndBesselIsocrystals).  
Status of the work: planned for PadicDifferentialEquationsAndRigidCohomology, after §RD.7.22.  
Needed by 1 paper (not checked):

- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Holonomic arithmetic D-module (general)

### Holonomic t-structure

The holonomic t-structure in arithmetic D-module theory is the t-structure locally induced by ordinary cohomological truncation on coherent arithmetic D-module realizations, with support and overconvergent boundary localization imposed. It descends across frames, and its heart is the holonomic arithmetic coefficient category; extension to ind-schemes uses compatible closed-immersion direct images. Under comparison with sheaf-like realizations, smooth isocrystals require the dimension shift of the chosen convention, so this is not the constructible cohomological t-structure.

Built on: Overholonomic arithmetic D-module; Derived category; Ind-scheme.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [KloostermanSheavesAndBesselIsocrystals §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanSheavesAndBesselIsocrystals).  
Status of the work: planned for PadicDifferentialEquationsAndRigidCohomology, after §RD.7.22.  
Needed by 1 paper (not checked):

- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Holonomic t-structure (Abe–Caro holonomic convention on schemes and ind-schemes)

### Homogeneous escape-rate function

Also: Homogeneous Green function.  
Let F:K^(N+1)→K^(N+1) be a homogeneous lift of degree d>1 of an endomorphism of P^N over a complete valued field, with no common nonzero zero of its coordinates. Its escape-rate function is G_F(z)=lim_(n→infinity) d^(-n) log ||F^n(z)|| for z nonzero, using a fixed norm, and it satisfies G_F(cz)=log|c|+G_F(z). Replacing F by aF adds log|a|/(d-1), so the lift normalization is part of the local datum.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [ArithmeticDynamics §2.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Homogeneous escape-rate function (max norm, N=1 and the specified degree-four homogeneous Legendre lift)

### Homotopy category of pro-spaces

Fix a category of pro-spaces and a specified class of weak equivalences. Its homotopy category is the localization obtained by formally inverting those weak equivalences; here use pro-simplicial sets and Isaksen homotopy-group weak equivalences. Its slice over a fixed pro-homotopy type is a slice after localization and must not be identified without justification with the homotopy category of the strict slice.

Built on: Pro-object; Weak equivalence of pro-spaces.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EtaleHomotopyTypes §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleHomotopyTypes) (same); [EtaleHomotopyTypes §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleHomotopyTypes) (same).  
Needed by 1 paper (not checked):

- [Alexander Schmidt, Jakob Stix, *Anabelian geometry with étale homotopy types*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p05): as Homotopy category of pro-spaces (slice over the étale homotopy type of the base field)

### Homotopy coherent group action

Also: Coherent group action.  
An action of a topological group G on an object of an infinity-category C is a functor BG→C, where BG is its classifying infinity-groupoid. The underlying object is its value at the basepoint, and functoriality records the action with all coherence data; restriction along subgroup inclusions gives subgroup actions.

Built on: Spectrum.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [RefinedTraceMethods §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower); [EnhancedDerivedSheaves §E5:presentability.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Circle action on a spectrum (circle action on THH and restriction to finite subgroups)

### Homotopy fixed point

Also: Homotopy fixed points; Homotopy orbit.  
For a homotopy coherent action X:BG→C, its homotopy fixed-point object is lim_BG X and its homotopy-orbit object is colim_BG X, whenever these exist. In spectra they are denoted X^{hG} and X_{hG}; these are derived invariants and coinvariants, not fixed points of an underlying set.

Built on: Homotopy coherent group action; Spectrum.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [RefinedTraceMethods §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower); [AInfCohomology §AI.7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower); [EnhancedDerivedSheaves §E5:presentability.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Homotopy fixed point (homotopy fixed points and homotopy orbits of a spectrum)

### Homotopy pro-local system

For a space or simplicial set X, its nth homotopy local system records pi_n(X,x) at every base point together with transport along paths; for n=1 this is interpreted through the fundamental groupoid and its conjugation action. For a pro-space (X_i), the compatible systems of these groupoids and local systems form its homotopy pro-local systems. Their isomorphisms are understood in the pro-category of local systems over the varying base groupoids, rather than at one selected compatible base point.

Built on: Pro-object; Local system.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EtaleHomotopyTypes §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleHomotopyTypes) (same).  
Needed by 1 paper (not checked):

- [Alexander Schmidt, Jakob Stix, *Anabelian geometry with étale homotopy types*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p05): as Homotopy pro-local system (Isaksen homotopy local systems of pro-simplicial sets)

### Homotopy-invariant presheaf

Also: Homotopy invariance.  
Fix a site with products and an interval object I. A presheaf or hypersheaf F is I-homotopy-invariant if pullback along X×I→X gives an equivalence F(X)→F(X×I) for every object X; the motivic interval is A¹ in algebraic geometry and the closed unit disc B¹ in the rigid convention here.

Built on: Hypersheaf.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [MotivesAndAlgebraicCycles §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower); [MotivesAndAlgebraicCyclesPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII) (narrower).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §4.5.  
Needed by 1 paper (not checked):

- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Homotopy invariance (A¹-invariance for schemes/formal schemes and B¹-invariance for rigid spaces)

### Horizontal morphism

A morphism f between modules or bundles with connection is horizontal if (f tensor 1) composed with the source connection equals the target connection composed with f. Horizontal morphisms between principal-group connections are the morphisms inducing horizontal maps in every algebraic representation. A horizontal isomorphism to a Frobenius pullback can thus serve as a Frobenius structure.

Built on: Integrable connection; Algebraic representation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [CrystallineCohomology §CR.1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Horizontal morphism (general)

### Hyperbolic distance

Also: hyperbolic metric distance; d(P_1,P_2).  
The hyperbolic distance on hyperbolic n-space is the Riemannian distance of its complete simply connected metric of constant curvature −1. In the upper half-space model H^3={z+rj: z∈C, r>0} with metric (|dz|^2+dr^2)/r^2 it satisfies cosh d(P_1,P_2)=(|z_1−z_2|^2+r_1^2+r_2^2)/(2r_1r_2); in the upper half-plane cosh d(z,w)=1+|z−w|^2/(2 Im z Im w).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [KleinianGroups §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KleinianGroups) (narrower); [SpecialFunctionsRankOneSymmetricSpaces §Real hyperbolic space.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsRankOneSymmetricSpaces) (same).  
Needed by 1 paper (not checked):

- [S. Herrero, Ö. Imamoḡlu, A.-M. von Pippich, M. Schwagenscheidt, *Special values of Green’s functions on hyperbolic 3-space*, Duke Mathematical Journal 174 (2025), no. 15](https://doi.org/10.1215/00127094-2025-0019): as Hyperbolic distance (hyperbolic 3-space, upper half-space model)

### Hyperbolic hermitian lattice

A hyperbolic hermitian plane over a quadratic extension with involution has a basis e,f with h(e,e)=h(f,f)=0 and h(e,f)=a nonzero, h(f,e)=bar(a). The lattice O_E e plus O_E f is specified together with the scale a; orthogonal sums give hyperbolic lattices, and different scales need not be isometric as lattices.

Built on: Hermitian lattice.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GrossZagierAndArithmeticHeightsPartII §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeightsPartII) (narrower).  
Status of the work: planned for HermitianFormsAndLattices, after §4.0.  
Needed by 1 paper (not checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Hyperbolic hermitian lattice (ramified hyperbolic plane scaled by pi^(-1), not integral)

### Hyperbolic plane

For epsilon-Hermitian forms over a field with involution, a hyperbolic plane is the two-dimensional space with basis e,f satisfying h(e,e)=h(f,f)=0, h(e,f)=1 and h(f,e)=epsilon. This uses semilinearity in the first variable; a hyperbolic space is an orthogonal sum of such planes.

Built on: Skew-Hermitian form.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [HermitianFormsAndLattices §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower); [SiegelWeilAndRallisFormulasOnUnitaryGroups §Spaces and groups](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/SiegelWeilAndRallisFormulasOnUnitaryGroups) (narrower); [DeterminantsOfThetaLiftChains §Conventions and notation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/DeterminantsOfThetaLiftChains) (narrower).  
Needed by 1 paper (not checked):

- [Jaime Lust and Shaun Stevens, *On depth zero L-packets for classical groups*, Proceedings of the London Mathematical Society 121 (2020), 1083–1120](https://arxiv.org/abs/1611.08421): as Hyperbolic plane (general)

### Hyperelliptic involution

For a smooth hyperelliptic curve of genus at least two with separable degree-two map to P^1, the hyperelliptic involution is the nonidentity automorphism over P^1. It is the deck involution of the quadratic function-field extension and is independent of the chosen hyperelliptic map.

Built on: Hyperelliptic curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HyperellipticCurves §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperellipticCurves) (same); [HyperellipticCurves §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperellipticCurves) (same).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Hyperelliptic involution (genus-two characteristic-zero curves)

### Hyperelliptic linear series

Also: Hyperelliptic class; g¹₂.  
For a specified degree-two map π:C→P¹, the hyperelliptic linear series is the base-point-free degree-two pencil obtained by pulling back O_(P¹)(1) and its two-dimensional section space. Its underlying Picard class is the hyperelliptic class; the same pullback construction applies to a singular curve equipped with such a map.

Built on: Hyperelliptic curve; Picard scheme.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HyperellipticCurves §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperellipticCurves); [NeronModelsAndSemistableAbelianVarieties §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarieties); [ArithmeticStatisticsPartI §0.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartI).  
Status of the work: planned for HyperellipticCurves, after §0.6.  
Needed by 1 paper (not checked):

- [Manjul Bhargava, Benedict H. Gross, Xiaoheng Wang, appendix by Tim Dokchitser and Vladimir Dokchitser, *A positive proportion of locally soluble hyperelliptic curves over Q have no point over any odd degree extension*, Journal of the American Mathematical Society (2017)](https://collaborate.princeton.edu/en/publications/a-positive-proportion-of-locally-soluble-hyperelliptic-curves-ove/): as Hyperelliptic class (degree-two class also pulled back to a nodal model)

### Ichino–Yamana truncation

For the standard Rankin–Selberg pair G=GL_n×GL_(n+1), H=GL_n, relative truncation restricts an automorphic function to H and subtracts its parabolic constant terms by an alternating sum over compatible standard parabolics and P_H(F)\H(F). The term for P has coefficient (-1)^(dim a_P-dim a_G) and the obtuse-cone indicator evaluated at the second-factor Harish-Chandra map minus the projected truncation parameter, applied to the corresponding second-factor constant term.

Built on: Constant term of an automorphic function; Harish-Chandra map; Positive Weyl chamber.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AutomorphicSpectralTheory, after §3.2.  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Ichino–Yamana truncation (Rankin–Selberg restriction GL_n×GL_(n+1) to diagonal GL_n)

### Idele norm

Also: idelic norm; idelic absolute value; adelic absolute value; content of an idele; |·|_A.  
For a global field F and an idele a=(a_v)∈A_F^×, its norm is |a|_A=∏_v|a_v|_v over all places, with normalized absolute values (|ϖ_v|_v=q_v^{-1} at finite places, the square of the usual absolute value at complex places). The product is finite since almost all a_v are units; |·|_A is a continuous homomorphism A_F^×→R_{>0} trivial on F^× (product formula), and composing it with rational characters gives the absolute values |χ(m)|_A on adelic points of algebraic groups.

Built on: Adèle ring.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AutomorphicSpectralTheory §1.10a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower); [AdelicUnitaryGroupsAndAlgebraicModularForms §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/AdelicUnitaryGroupsAndAlgebraicModularForms) (narrower).  
Needed by 1 paper (not checked):

- [Joseph Bernstein, Erez Lapid, *On the meromorphic continuation of Eisenstein series*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1020): as Idelic norm (general global field, including function fields)

### Identity component of the Lorentz group

Also: SO₀(n,1); Proper orthochronous Lorentz group.  
For q(x)=x₁²+⋯+x_n²−x_{n+1}², SO₀(n,1) is the identity component of the real determinant-one linear isometries of q. It preserves a chosen time orientation and acts as the connected orientation-preserving isometry group of real hyperbolic n-space.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpecialFunctionsRankOneSymmetricSpaces §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsRankOneSymmetricSpaces) (same); [SpecialFunctionsRankOneSymmetricSpaces §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsRankOneSymmetricSpaces) (same).  
Needed by 1 paper (not checked):

- [Uri Bader, David Fisher, Nicholas Miller, Matthew Stover, *Arithmeticity, superrigidity, and totally geodesic submanifolds*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.4): as SO_0(n,1) (SO₀(n,1) acting on real hyperbolic space)

### Igusa curve

An Igusa curve parametrizes ordinary elliptic curves with tame level and a trivialization of the chosen étale or multiplicative p-power part of their p-divisible group. Varying that level forms the Igusa tower over the ordinary locus, with the compatible finite-level automorphism actions.

Built on: Elliptic curve with level structure; Modular curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularCurvesPartII §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurvesPartII) (same); [HodgeTateAndCanonicalSubgroups §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (wider).  
Needed by 1 paper (not checked):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Igusa curve at tame level (ordinary components of integral modular curves at p-power level)

### Imaginary function field

For a global function field F with a specified place infinity, a finite extension K/F is imaginary relative to infinity when exactly one place of K lies above infinity. The condition refers to the number of places, so it allows ramification and does not require the extension at infinity to be unramified or inert.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GlobalFields, after §1.6.  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Imaginary function field (separable abelian subextensions of the Carlitz cyclotomic and constant-field compositum)

### Indecomposable vector bundle

Also: Geometrically indecomposable vector bundle.  
A nonzero vector bundle E is indecomposable if no isomorphism E≅E₁⊕E₂ exists with both summands nonzero. For a bundle on a scheme over a field k, geometric indecomposability means that its pullback to an algebraic closure of k is indecomposable.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CountingBundlesAndHallAlgebrasOfCurves §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (same).  
Needed by 1 paper (not checked):

- [Hongjie Yu, *Comptage des systèmes locaux ℓ-adiques sur une courbe*, Annals of Mathematics 197 (2023), no. 2](https://annals.math.princeton.edu/2023/197-2/p01): as Indecomposable vector bundle (algebraic vector bundles over the stated finite field); Geometrically indecomposable vector bundle (geometrically indecomposable bundles counted by base-field isomorphism classes)

### Index of a permutation

The index of a permutation g of an n-element set is n minus the number of cycles of g, including cycles of length one. Equivalently it is the sum of length−1 over all cycles; the underlying permutation action is part of the data.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticStatisticsPartV §3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartV) (same).  
Needed by 1 paper (not checked):

- [Manjul Bhargava, *Galois groups of random integer polynomials and van der Waerden's Conjecture*, Annals of Mathematics 201 (2025), no. 2](https://annals.math.princeton.edu/2025/201-2/p01): as Index of a permutation (general)

### Index of a permutation group

For a nontrivial subgroup G of the symmetric group on an n-element set, its permutation index is min_{g∈G, g≠1} ind(g). It depends on the specified permutation action, and is undefined for the trivial subgroup unless an extra convention is imposed.

Built on: Index of a permutation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ArithmeticStatisticsPartV §3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartV) (narrower).  
Needed by 1 paper (not checked):

- [Manjul Bhargava, *Galois groups of random integer polynomials and van der Waerden's Conjecture*, Annals of Mathematics 201 (2025), no. 2](https://annals.math.princeton.edu/2025/201-2/p01): as Index of a permutation group (general)

### Index of a variety

The index of a nonempty finite-type variety over a field is the positive generator of the subgroup of Z generated by the degrees of its closed points. Equivalently it is the gcd of degrees of finite field extensions over which the variety has a point; it is the least positive degree of a zero-cycle with integer coefficients, not necessarily an effective one.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [CanonicalModelsAndGonality §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality) (narrower); [KTheoryLowDegrees §12.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KTheoryLowDegrees) (narrower); [MotivesAndAlgebraicCycles §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Needed by 1 paper (not checked):

- [Manjul Bhargava, Benedict H. Gross, Xiaoheng Wang, appendix by Tim Dokchitser and Vladimir Dokchitser, *A positive proportion of locally soluble hyperelliptic curves over Q have no point over any odd degree extension*, Journal of the American Mathematical Society (2017)](https://collaborate.princeton.edu/en/publications/a-positive-proportion-of-locally-soluble-hyperelliptic-curves-ove/): as Index (gcd of closed-point degrees for curves over Q)

### Induced representation

For a subgroup H of G and an H-module V, algebraic induction is the G-module k[G] tensor_(k[H]) V. Equivalently it is realized by functions f:G→V with f(hg)=h f(g), supported on finitely many left H-cosets, with G acting by right translation; for topological groups impose the specified continuity or smoothness and use compact induction when support modulo H is compact. When H has finite index, the usual induction and coinduction function models coincide.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower); [ArithmeticGaloisRepresentations §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower).  
Needed by 1 paper (not checked):

- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Induced representation (finite-index local Weil subgroup, hence no support ambiguity)

### Infinite-level modular curve

Also: Perfectoid modular curve.  
The infinite-level modular curve at tame level K^p is the perfectoid tilde-limit of modular curves X_{K^pK_p} as the p-level shrinks. Its underlying topological space is the inverse limit of the finite-level spaces, and on compatible affinoids the finite-level coordinate rings have dense image in the limiting ring, with compatible projections and p-adic group action.

Built on: Modular curve; Perfectoid space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidShimuraVarieties §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidShimuraVarieties) (narrower); [PerfectoidShimuraVarieties §1.28](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidShimuraVarieties) (narrower); [PerfectoidShimuraVarieties §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidShimuraVarieties) (wider); [HodgeTateAndCanonicalSubgroups §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower).  
Needed by 1 paper (not checked):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Perfectoid space and infinite-level modular curve (fixed tame level K^p, compactified p-level tower)

### Infinite-level Shimura variety

Also: Shimura variety of infinite level at p; Sh_{K^p}.  
For a Shimura datum (G,X) with reflex field E and fixed tame level K^p⊂G(A_f^p), the infinite-level Shimura variety is Sh_{K^p}=lim_{K_p}Sh_{K^pK_p}, the inverse limit over compact open (neat) K_p⊂G(Q_p) along the finite étale affine transition maps, an E-scheme with G(Q_p)-action. Over a complete algebraically closed extension of Q_p one also uses the tilde-limit of the adic analytifications, which for Hodge- and abelian-type data is perfectoid; compactified variants fix a smooth toroidal (or minimal) compactification at one level and take normalizations in the deeper-level covers before passing to the limit.

Built on: Shimura variety; Toroidal compactification; Tilde-limit of adic spaces; Adic analytification; Infinite-level modular curve.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PerfectoidShimuraVarieties §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidShimuraVarieties) (narrower); [PerfectoidShimuraVarieties §0.general.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidShimuraVarieties) (narrower).  
Status of the work: planned for PerfectoidShimuraVarieties, after §0.2.  
Needed by 1 paper (not checked):

- [Tongmu He, *Perfectoidness via Sen theory and applications to Shimura varieties*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1060): as Infinite-level Shimura variety (scheme-theoretic limit over E, base changed to C or Q̄_p; normalized toroidal compactifications)

### Infinitesimal disk

Also: Truncated formal disk.  
The order-m infinitesimal disk of dimension r over a base ring A is Spec(A[t_1,...,t_r]/(t_1,...,t_r)^(m+1)), with its distinguished zero section. It is the mth infinitesimal neighborhood of the origin in affine r-space; all monomials of total degree above m vanish, and the quotient is not obtained by killing only the separate powers t_i^(m+1).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StackPointsAndResidualGerbes §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (wider); [StackPointsAndResidualGerbes §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (wider); [SchemeAndStackFoundations §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 1 paper (not checked):

- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Infinitesimal disk (order-k, g-variable complex disk with total-degree truncation)

### Infinitesimal symmetric space

Also: Isotropy representation of a symmetric pair.  
For an algebraic group G with involution theta over a field of characteristic different from two, its infinitesimal symmetric space is the (-1)-eigenspace of d(theta) on Lie(G). The fixed group, or its specified identity component, acts on this space by the adjoint action. For an orthogonal decomposition of a Hermitian space it is the off-diagonal block space, identified with Hom between the two summands.

Built on: Lie algebra of a group scheme; Unitary group.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparisonPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparisonPartII) (narrower); [RealSemisimpleLieGroups §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Needed by 1 paper (not checked):

- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Infinitesimal symmetric space (unitary off-diagonal blocks [[0,X],[-X^tau,0]])

### Infinitesimal weight of a character

Also: Weight of a character.  
For a locally analytic character δ of a p-adic Lie group with values in a coefficient algebra, its infinitesimal weight is its differential at the identity, a linear functional on the Lie algebra. For K× and a splitting coefficient field it is written dδ(x)=sum_tau wt_tau(δ) tau(x), with dδ(x)=d/dt δ(exp(tx)) at t=0 and no extra minus sign.

Built on: Locally analytic function.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [PhiGammaModulesAndIwasawaCohomology §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PhiGammaModulesAndIwasawaCohomology) (narrower); [LocallyAnalyticRepresentationsOfLocalGroups §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticRepresentationsOfLocalGroups) (narrower); [LocallyAnalyticRepresentationsOfLocalGroups §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticRepresentationsOfLocalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Weight of a character (embedding-indexed weights of characters K×→L×)

### Integral Apollonian circle packing

Also: Primitive integral Apollonian circle packing; Primitive packing; Root quadruple.  
An Apollonian circle packing is integral if one (equivalently every) of its Descartes quadruples is integral, in which case all its curvatures are integers; it is primitive if moreover the gcd of the entries of a quadruple, which does not depend on the quadruple, is 1. The root quadruple of an integral packing is its Descartes quadruple consisting of the four smallest curvatures.

Built on: Apollonian circle packing; Descartes quadruple; Apollonian group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Summer Haag, Clyde Kertzer, James Rickards, Katherine E. Stange, *The local-global conjecture for Apollonian circle packings is false*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.6): as Primitive integral Apollonian circle packing (primitive packings and their root quadruples)

### Integral Hasse principle

An integral model X over the ring of integers O_K satisfies the integral Hasse principle if the existence of points in X(O_(K_v)) at every finite place and in X(K_v) at every archimedean place implies X(O_K) is nonempty. An integral Hasse failure is a model with all those local points but no global integral point; this property depends on the chosen integral model.

Built on: Local solubility.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [ClassicalArithmeticCompletion §4.73](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower).  
Needed by 1 paper (not checked):

- [Amit Ghosh, Peter Sarnak, *Integral points on Markoff type cubic surfaces*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/229-2): as Integral Hasse principle (Markoff surfaces over Z; admissible parameters with empty integral locus are failures)

### Integral point group

Also: Integral points of an algebraic group.  
Given an affine group model H over a ring R, its integral point group is H(R). For an algebraic group over a number field with a chosen faithful matrix realization this is H(K)∩GL_N(O_K); its commensurability class is independent of the realization.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [AdelicAlgebraicGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower); [AdelicAlgebraicGroups §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower).  
Needed by 1 paper (not checked):

- [Uri Bader, David Fisher, Nicholas Miller, Matthew Stover, *Arithmeticity, superrigidity, and totally geodesic submanifolds*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.4): as Integral points of an algebraic group (faithful matrix models over number fields)

### Intermediate extension

Also: Goresky–MacPherson extension; middle extension; j_!*.  
For an open immersion j:U→X, in a setting with a perverse t-structure, and a perverse sheaf A on U, j_!*A is the image of the natural map ᵖH⁰(j_!A)→ᵖH⁰(j_*A) in the abelian category of perverse sheaves on X. It is the unique perverse extension of A with no nonzero subobject or quotient supported on X∖U.

Built on: Perverse sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EtaleDualityAndPerverseSheaves §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (wider); [EtaleDualityAndPerverseSheaves §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (same); [MixedHodgeModulesAndIrregularHodgeTheory §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (same); [SpringerResolutionAndCharacteristicCycles §9.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (same); [MixedHodgeModulesAndIrregularHodgeTheory §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (narrower).  
Needed by 1 paper (not checked):

- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Intermediate extension (open Schubert strata in v-sheaf Schubert varieties)

### Intertwining of representations

Also: Intertwining of characters.  
For representations rho_i of subgroups H_i⊂G, an element g intertwines them if Hom_(H_1∩gH_2g^(-1))(rho_1,rho_2 composed with Ad(g^(-1))) is nonzero. The representations intertwine if such a g exists; for one-dimensional characters this says their restrictions agree on the intersection.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.3a.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Colin J. Bushnell and Guy Henniart, *Higher ramification and the local Langlands correspondence*, Annals of Mathematics 185 (2017), no. 3](https://annals.math.princeton.edu/2017/185-3/p05): as Intertwining of characters (characters of compact open subgroups of GL(V))

### Intertwining period

For a distinguished pair (G,H) and a normalized representation induced from P=MN, an intertwining period integrates an inducing section, with the chosen character, over (H∩M)(F)(H∩N)(A)\H(A), removing split central directions as required. Weyl-translated versions compose this integral with a standard intertwining operator, and use meromorphic continuation when the defining integral does not converge.

Built on: Normalized parabolic induction; Normalized intertwining operator; Flicker–Rallis period.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GanGrossPrasadUnitaryGroups §6.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (narrower).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Flicker–Rallis intertwining period (Flicker–Rallis induced-model period and Weyl translates)

### Intrinsic normal cone

For a Deligne–Mumford stack X locally of finite type over a field, the intrinsic normal cone C_X is the cone stack over X given étale-locally, for an étale U→X and a closed embedding U→M into a smooth scheme, by the quotient [C_{U/M}/T_M|_U] of the normal cone by the tangent bundle; these local quotients glue canonically. It is pure of dimension 0, and a perfect obstruction theory E induces a closed embedding of C_X into the vector bundle stack h^1/h^0(E^∨).

Built on: Normal cone; Deligne–Mumford stack; Quotient stack; Tangent bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VirtualFundamentalClass §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (same); [VirtualFundamentalClass §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (same).  
Needed by 1 paper (not checked):

- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Intrinsic normal cone (Deligne–Mumford special-cycle stacks of Hermitian shtukas)

### Invariant distribution

Also: Conjugation-invariant distribution.  
A distribution on a locally compact group is a continuous linear functional on its chosen test-function space. It is conjugation invariant if D(f∘Ad(g))=D(f) for every group element g, equivalently if it factors through test functions modulo the span of conjugation differences; over a p-adic field the test functions are locally constant with compact support.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GanGrossPrasadUnitaryGroups §2.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (narrower); [GanGrossPrasadUnitaryGroups §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (narrower); [AdelicUnitaryGroupsAndAlgebraicModularForms §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/AdelicUnitaryGroupsAndAlgebraicModularForms) (narrower).  
Needed by 1 paper (not checked):

- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Invariant distribution (general)

### Invariant regular function

For an affine group scheme G acting on an affine scheme X over R with coaction δ:R[X]→R[X]⊗R R[G], an invariant regular function is an f with δ(f)=f⊗1. The invariant ring R[X]^G is thus defined scheme-theoretically; for simultaneous conjugation on G^n it consists of regular functions unchanged under that action on every test algebra.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [IntegralHeckeAndGaloisDeterminants §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralHeckeAndGaloisDeterminants) (narrower); [ReductiveGroups §10D](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower).  
Needed by 1 paper (not checked):

- [Gebhard Böckle, Michael Harris, Chandrashekhar Khare, Jack A. Thorne, *Ĝ-local systems on smooth projective curves are potentially automorphic*, Acta Mathematica (2019)](https://www.maths.cam.ac.uk/person/jat58?page=2): as Invariant regular function (simultaneous-conjugation invariants on G^n over integral coefficients)

### Invariant Riemannian metric on a Lie group

Also: right-invariant Riemannian metric; left-invariant Riemannian metric; invariant distance on a Lie group; quotient metric on G/Λ.  
Given an inner product on the Lie algebra g=T_eG of a real Lie group G, transporting it by right (resp. left) translations gives a right- (resp. left-) invariant Riemannian metric, whose distance satisfies d(gh,g'h)=d(g,g') (resp. d(hg,hg')=d(g,g')). For a discrete subgroup Λ, a right-invariant distance induces on G/Λ the distance d(gΛ,hΛ)=inf_{λ∈Λ}d(g,hλ), the Riemannian distance of the induced metric (with left-invariant metrics one uses Λ\G instead).

Built on: Arithmetic homogeneous space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RiemannianGeometry §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry); [GeometryOfNumbersAndQuadraticArithmetic §Linearization of singular homogeneous orbits.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic).  
Status of the work: planned for RiemannianGeometry, after §1.3.  
Needed by 1 paper (not checked):

- [Timothée Bénard, Weikun He, Han Zhang, *Khintchine dichotomy for self-similar measures*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1070): as Right-invariant Riemannian metric on a Lie group (SL_2(R), inner product making (e_-,e_0,e_+) orthonormal; balls B_ρ about the identity); Quotient metric on a homogeneous space (induced distance on X=G/Λ for a lattice Λ⊂SL_2(R))

### Invariant ring

Also: Invariant coordinate ring; Ring of invariants.  
For an affine group scheme H acting on an affine scheme Spec A over R, the invariant ring A^H is the subalgebra of elements whose coaction is a↦a tensor 1. If R is a domain, A embeds in A_K and only a generic-fiber action is specified, the integral invariant algebra is A intersect (A_K)^(H_K) inside A_K. This integral-intersection construction does not assert that taking invariants commutes with reduction modulo a prime.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ReductiveGroups §10D](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower); [IntegralHeckeAndGaloisDeterminants §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralHeckeAndGaloisDeterminants) (narrower).  
Needed by 1 paper (not checked):

- [Rodolphe Richard, Andrei Yafaev, *Generalised André-Pink-Zannier conjecture for Shimura varieties of Abelian type*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__141_/): as Invariant coordinate ring (right-translation invariants on G and their saturated integral subring)

### Inverse Tate twist of a set

Also: Tate twist of a set.  
Let T=Zhat^(p-prime)(1) be the prime-to-p Tate module of roots of unity, U=(Zhat^(p-prime))^times, and P its U-torsor of topological generators under exponentiation. For a set X with a U-action, its inverse Tate twist is X<-1>=Hom_U(P,X), consisting of maps satisfying f(u.p)=u.f(p); no additive or group structure on X is required. If a Galois group acts on T and on X compatibly with U, the induced action is (g.f)(p)=g(f(g^(-1).p)).

Built on: Cyclotomic character.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ProfiniteArithmetic, after §1.1.  
Needed by 1 paper (not checked):

- [Melanie Matchett Wood (appendix with Philip Matchett Wood), *Nonabelian Cohen–Lenstra moments*, Duke Mathematical Journal (2019)](https://people.math.harvard.edu/~mmwood/Publications/): as Inverse Tate twist of a set (prime-to-p power actions on sets, possibly underlying nonabelian groups)

### Inversion of an invertible ideal

For an invertible ideal I⊂A, localization away from I is M[1/I]=colim_n(M⊗_A I^{−n}), with transition maps induced by I⊂A. Locally where I=(d), this is M[1/d], and these localizations glue independently of the generator.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [PrismaticCohomologyPartIII §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartIII) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Inversion of an invertible ideal (localization of modules and complexes)

### Invertible sheaf on an algebraic stack

Also: Line bundle on an algebraic stack.  
An invertible sheaf on an algebraic stack is an O-module on its smooth-étale site which pulls back to a locally free rank-one sheaf on every smooth scheme over the stack. Equivalently it is a line bundle on a smooth atlas with descent isomorphisms satisfying the cocycle condition.

Built on: Algebraic stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [EquivariantIntersectionTheory §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantIntersectionTheory) (narrower); [EquivariantIntersectionTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantIntersectionTheory) (narrower).  
Needed by 1 paper (not checked):

- [William Y. Chen, *Nonabelian level structures, Nielsen equivalence, and Markoff triples*, Annals of Mathematics 199 (2024), no. 1](https://annals.math.princeton.edu/2024/199-1/p05): as Invertible sheaf on an algebraic stack (general)

### Irreducible compatible system

A compatible system is irreducible in the density-one convention if there is a Dirichlet-density-one set of rational primes ℓ such that every member r_λ above each such ℓ is irreducible. This quantifier is part of the convention; other literature may impose irreducibility at every λ.

Built on: Compatible system of Galois representations.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PotentialModularityAndCompatibleSystems §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialModularityAndCompatibleSystems) (same).  
Needed by 1 paper (not checked):

- [George Boxer, Frank Calegari, Toby Gee, James Newton and Jack A. Thorne, *The Ramanujan and Sato–Tate Conjectures for Bianchi modular forms*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Irreducible compatible system (general)

### Irreducible component

An irreducible component of a topological space is a maximal irreducible subset, necessarily closed. For a scheme or algebraic stack, use its underlying topological space and equip a component with its reduced induced closed structure when this exists in the chosen category; for locally Noetherian stacks the construction is local on smooth atlases.

Built on: Algebraic stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [VirtualFundamentalClassPartII §1.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (narrower).  
Needed by 1 paper (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Irreducible component (scheme and algebraic-stack components with reduced induced structure)

### Irreducible component of a complex analytic space

A nonempty complex analytic space is irreducible if its reduced space cannot be written as the union of two proper closed analytic subspaces. An irreducible component is a maximal irreducible closed analytic subspace, taken with its reduced structure; irreducibility here concerns analytic subsets, not the closed subsets of the ordinary Hausdorff topology.

Built on: Complex analytic space; Complex analytic set.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [ComplexComparisonPartII §C0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [ComplexKahlerGeometry §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Irreducible complex-analytic component (maximal irreducible reduced analytic subset)

### Irreducible holomorphic symplectic manifold

Also: Compact irreducible hyperkähler manifold.  
An irreducible holomorphic symplectic manifold is a compact simply connected Kähler manifold whose space of holomorphic two-forms is one-dimensional and generated by an everywhere nondegenerate form. It has even complex dimension, and projectivity is not required.

Built on: Kähler manifold; Differential form.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [K3Surfaces §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3Surfaces) (narrower).  
Status of the work: planned for K3Surfaces, after §2.1.  
Needed by 1 paper (not checked):

- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Irreducible holomorphic symplectic manifold (general)

### Irreducible rigid analytic space

Also: Rigid analytic irreducibility.  
A rigid analytic space is irreducible if it is nonempty and cannot be expressed as the union of two proper closed analytic subsets. It is geometrically irreducible if this remains true after complete scalar extension to an algebraically closed field, with the equivalent all-extension formulation when applicable; these conditions use the analytic Zariski topology.

Built on: Rigid analytic space; Zariski closure.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AdicSpacesPartV §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartV) (narrower).  
Needed by 1 paper (not checked):

- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Rigid analytic irreducibility (reduced rigid variety and geometric irreducibility)

### Isogeny class with tensors

Also: Isogeny class with G-structure; G-isogeny class.  
For abelian varieties equipped with specified compatible tensors in their rational realizations, tensor-preserving isogeny equivalence means the existence of a quasi-isogeny carrying every marked tensor to its counterpart. An isogeny class with tensors is an equivalence class for this relation, with realizations, variance and retained level identifications specified as part of the moduli problem.

Built on: Abelian scheme; Quasi-isogeny; Tate module; Rational Dieudonné module.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §8.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Status of the work: planned for ShimuraVarietiesPartII, after §4.8.  
Needed by 1 paper (not checked):

- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Isogeny class with G-structure (Hodge-type Shimura points with all prime-to-p étale and crystalline G-tensors)

### Isogeny Selmer group

Also: n-Selmer group.  
For an isogeny φ:A→B of abelian varieties over a global field K, Sel_φ(A/K) is the subgroup of H¹(K,ker φ) whose image in H¹(K_v,A) is zero at every place v. Equivalently its local restrictions lie in the images of B(K_v)/φA(K_v) under the Kummer connecting maps; fppf cohomology is used when the kernel is not étale.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [SelmerIwasawaCohomology §2.12a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SelmerIwasawaCohomology) (narrower); [ArithmeticStatisticsPartII §1.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartII) (narrower); [EllipticCurves §Layer 7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurves) (narrower).  
Needed by 1 paper (not checked):

- [Manjul Bhargava, Benedict H. Gross, Xiaoheng Wang, appendix by Tim Dokchitser and Vladimir Dokchitser, *A positive proportion of locally soluble hyperelliptic curves over Q have no point over any odd degree extension*, Journal of the American Mathematical Society (2017)](https://collaborate.princeton.edu/en/publications/a-positive-proportion-of-locally-soluble-hyperelliptic-curves-ove/): as 2-Selmer group (multiplication by 2 on a Jacobian over Q)

### Isotopy of an immersion

An isotopy through immersions of a fixed manifold M into N is a smooth family f_t:M→N, t∈[0,1], with each f_t an immersion and with the chosen endpoint maps. Properness may be required throughout; ambient isotopy instead requires a family of diffeomorphisms of N carrying one map to the other.

Built on: Dehn filling; Proper smooth immersion.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RiemannianGeometry §R5a.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry); [FourManifolds §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds); [SurfacesInFourManifolds §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfacesInFourManifolds).  
Status of the work: planned for GeometricTopology, after §3.3.  
Needed by 1 paper (not checked):

- [Uri Bader, David Fisher, Nicholas Miller, Matthew Stover, *Arithmeticity, superrigidity, and totally geodesic submanifolds*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.4): as Isotopy of the immersed surfaces under filling (immersed totally geodesic surfaces compared after filling)

### Isotypic decomposition of an abelian variety

Also: Isotypic decomposition.  
An isotypic decomposition of an abelian variety A over k is an isogeny A∼∏_i A_i^(n_i), where the A_i are nonzero k-simple abelian varieties, pairwise non-isogenous over k, and n_i are positive integers. The factors A_i^(n_i) are its isotypic factors; the simple isogeny classes and multiplicities are taken up to permutation, without a chosen canonical product isomorphism. Simplicity and isogeny are over k rather than an algebraic closure.

Built on: Isogeny factor of an abelian variety; Geometrically simple abelian variety.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [AbelianVarietiesOverFiniteFields §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianVarietiesOverFiniteFields) (narrower); [SatoTateGroups §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SatoTateGroups) (narrower).  
Needed by 1 paper (not checked):

- [Michael Lipnowski and Jacob Tsimerman, *How large is A_g(F_q)?*, Duke Mathematical Journal (2018)](https://www.math.toronto.edu/jacobt/): as Isotypic decomposition (decomposition up to ground-field isogeny, with multiplicities)

### Iwahori decomposition

Also: Iwahori factorization.  
For a reductive group over a nonarchimedean local field, choose opposite parabolics with common Levi M and unipotent radicals U and U⁻. A compact open subgroup K admits an Iwahori decomposition in the specified order if multiplication (K∩U)×(K∩M)×(K∩U⁻)→K is a homeomorphism; for a Borel, M=T.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (same).  
Needed by 1 paper (not checked):

- [George Boxer, Vincent Pilloni, *Higher Hida theory for Siegel modular forms*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-1): as Iwahori decomposition (Borel and opposite Borel decomposition, with Levi T)

### Iwahori level structure

For a polarized abelian scheme or p-divisible group with endomorphisms, an Iwahori level structure is a full flag of finite locally free subgroups in its p-torsion of the prescribed module ranks, stable under those endomorphisms and self-dual where a polarization is present. In a symplectic description it is enough to specify the isotropic half flag ending in a maximal isotropic subgroup; the ranks are fixed by the chosen local PEL datum.

Built on: p-divisible group; Weil pairing; PEL datum.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HilbertModularVarietiesAndShimuraCurves §H4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (narrower); [ShimuraCompactifications §7.35](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications) (narrower).  
Status of the work: planned for PELModuli, after §M4.5.  
Needed by 1 paper (not checked):

- [Stéphane Bijakowski, Vincent Pilloni, Benoît Stroh, *Classicité de formes modulaires surconvergentes*, Annals of Mathematics 183 (2016), no. 3](https://annals.math.princeton.edu/2016/183-3/p05): as Iwahori level structure (O_B-stable full flags and isotropic half flags of prescribed ranks)

### Iwasawa algebra

Also: Completed group algebra; Rational Iwasawa algebra.  
For a profinite group G and a complete discrete valuation ring O, its completed group algebra is O[[G]]=lim_(n,U)(O/ϖ^n)[G/U], over open normal subgroups U and coefficient exponents n. The rational Iwasawa algebra over K=Frac(O) is K⊗_O O[[G]], inverting the coefficient uniformizer after the integral completion.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [NoncommutativeAndEquivariantIwasawa §0.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (narrower); [NoncommutativeAndEquivariantIwasawa §3.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (narrower); [KatoEulerSystems §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KatoEulerSystems) (narrower); [PadicHodgeRegulators §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeRegulators) (narrower).  
Needed by 1 paper (not checked):

- [Weibo Fu, *Sharp bounds for multiplicities of Bianchi modular forms*, Annals of Mathematics 200 (2024), no. 1](https://annals.math.princeton.edu/2024/200-1/p03): as Rational Iwasawa algebra (rational Iwasawa algebra K⊗_O O[[G]], with uniformly bounded denominators)

### Iwasawa Galois module

Let K_infinity/K be a Galois p-adic tower with group Γ, and let M/K_infinity be the maximal abelian pro-p extension satisfying a Γ-stable ramification condition. The Iwasawa Galois module is X=Gal(M/K_infinity), viewed as a compact Z_p[[Γ]]-module using conjugation by lifts of Γ; the action is independent of the lifts because X is abelian. Common variants are everywhere-unramified and unramified-outside-p modules, and they must not be identified.

Built on: Restricted-ramification Galois group; Cyclotomic tower.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [IntegralIwasawaTheory §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralIwasawaTheory) (same); [SelmerIwasawaCohomology §4.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SelmerIwasawaCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Joaquín Rodrigues Jacinto and Chris Williams, *An introduction to p-adic L-functions*, arXiv:2309.15692](https://arxiv.org/abs/2309.15692): as Iwasawa Galois module (abelian pro-p extension unramified outside p over the plus cyclotomic tower)

### Iwasawa module of cyclotomic units

Also: Completed cyclotomic-unit module.  
In a cyclotomic tower, embed the global cyclotomic-unit groups in the corresponding local or semilocal unit groups and take their p-adic closures C_n. Their inverse limit under norms is the Iwasawa module of completed cyclotomic units, with the inherited continuous Galois action; specified principal-unit and plus-part conditions may be imposed at each level before taking the limit.

Built on: Cyclotomic unit; Cyclotomic tower; Norm-compatible unit.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [IntegralIwasawaTheory §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralIwasawaTheory) (narrower); [ColemanPowerSeries §4.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ColemanPowerSeries) (narrower).  
Needed by 1 paper (not checked):

- [Joaquín Rodrigues Jacinto and Chris Williams, *An introduction to p-adic L-functions*, arXiv:2309.15692](https://arxiv.org/abs/2309.15692): as Completed cyclotomic-unit module (norm limit of local closures of plus principal cyclotomic units)

### Iwasawa μ-invariant

Also: Iwasawa mu-invariant.  
For a finitely generated torsion module M over Λ=O[[T]], where O is a complete discrete valuation ring with uniformizer ϖ, its μ-invariant is the multiplicity of the height-one prime (ϖ) in its characteristic divisor. Equivalently it is the length of M_(ϖ) over Λ_(ϖ), or the exponent of ϖ in a characteristic power series; finite-character components are treated separately.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [PadicMeasuresIwasawaAlgebras §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicMeasuresIwasawaAlgebras) (narrower).  
Needed by 1 paper (not checked):

- [Kentaro Nakamura, *Zeta morphisms for rank two universal deformations*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Iwasawa μ-invariant (torsion O[[T]]-modules, componentwise for finite characters)

### Jacobi cusp form

Also: Siegel–Jacobi cusp form.  
A Jacobi form is a Jacobi cusp form if at every cusp its Fourier coefficients c(T,R) vanish unless the block matrix ((T/ν,R/2),(R^t/2,m)) is positive definite rather than merely semidefinite; for g=1 and level one this reads c(n,r)=0 unless 4nm−r²>0.

Built on: Jacobi form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MetaplecticAutomorphicForms §6.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (wider); [HalfIntegralWeightModularForms §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HalfIntegralWeightModularForms) (narrower).  
Needed by 1 paper (not checked):

- [Ana María Botero, José Ignacio Burgos Gil, David Holmes, Robin de Jong, *Rings of Siegel–Jacobi forms of bounded relative index are not finitely generated*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0059): as Siegel–Jacobi cusp form (degree g, scalar index m)
