# Number theory: definitions 701 to 800 of 2013

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Iwasawa cohomology

For a Galois tower K_infinity/K with finite layers K_n, a finite set S containing ramified places and primes above p, and a continuous p-adic lattice T, Iwasawa cohomology is H^i_Iw(K_infinity/K,T)=lim_n H^i(G_(K_n,S),T) with corestriction transition maps. Its derived version uses the derived inverse limit of the cochain complexes, and the Galois action gives a module over O[[Gal(K_infinity/K)]]. For V=T tensor_O E, rational Iwasawa cohomology is obtained by inverting the coefficient uniformizer in the integral theory.

Built on: Restricted-ramification Galois group; ℓ-adic étale cohomology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SelmerIwasawaCohomology §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SelmerIwasawaCohomology) (wider); [ModularIwasawaMainConjectures §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularIwasawaMainConjectures) (narrower).  
Needed by 2 papers (not checked):

- [Ashay A. Burungale, Ye Tian, *A rank zero p-converse to a theorem of Gross–Zagier, Kolyvagin and Rubin*, Annals of Mathematics 203 (2026), no. 1](https://annals.math.princeton.edu/2026/203-1/p01): as Iwasawa cohomology (Cyclotomic tower and étale cohomology of Spec Z[zeta_(p^n),1/p])
- [Kentaro Nakamura, *Zeta morphisms for rank two universal deformations*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Iwasawa cohomology (global and local cyclotomic towers, inverse-action deformation coefficients)

### Iwasawa decomposition

Also: Iwasawa coordinates; generalized upper half-plane; G = NAK.  
For a connected real reductive Lie group G with maximal compact subgroup K and a minimal parabolic subgroup with Langlands decomposition MAN, multiplication N×A×K→G is a diffeomorphism (G=NAK); over a nonarchimedean local field with K a special maximal compact subgroup one has G=PK (not unique). For GL_n(R) every g is uniquely x·y·k·a with x unipotent upper triangular, y positive diagonal with last entry 1, k∈O_n(R) and a>0 scalar, giving coordinates on H^n=SL_n(R)/SO_n(R) with invariant measure dx d^*y.

Built on: Maximal compact subgroup; Cartan involution; Parabolic subgroup.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [LieGroupsPartII §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieGroupsPartII) (narrower); [ReductiveGroupsPartII §RG2.4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [ProbabilisticAndMetricNumberTheory §4.9b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProbabilisticAndMetricNumberTheory) (narrower).  
Needed by 2 papers (not checked):

- [Edgar Assing, Valentin Blomer, *The density conjecture for principal congruence subgroups*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0040): as Iwasawa decomposition (GL_n(R): Iwasawa coordinates on SL_n(R)/SO_n(R), measure dx d^*y with d^*y=y^{−2η}Π dy_j/y_j)
- [Radu Toma, *The sup-norm problem for newforms of large level on \(\operatorname{PGL}(n)\)*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01409-5): as Generalized upper half-plane (H_n=SL_n(R)/SO(n) with unique representatives (upper unitriangular)×(positive diagonal, det 1); also GL_n(R)/(R^×O(n))); Iwasawa coordinate (Iwasawa coordinates z=u(x)a(y) on H_n with a(y)=d·diag(y_1⋯y_{n-1},…,y_1,1), d^nΠy_j^{n-j}=1)

### Jacquet–Rallis matching

Also: Jacquet–Rallis enhanced matching.  
For a quadratic extension E/F, an enhanced linear datum (x,v,l) in End_F(F^m) times F^m times (F^m)^* matches a Hermitian datum (y,w) if x and y have equal characteristic polynomials and l(x^i v)=h(w,y^i w) for 0≤i<m. Regularity requires the Hankel matrix (l(x^(i+j)v))_(0≤i,j<m) to be invertible, with the analogous Hermitian Gram condition. The block-matrix version adds the same final scalar to both data and is the equivalent Lie-algebra matching for the embedded rank-(n-1) groups.

Built on: Skew-Hermitian form.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparisonPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparisonPartII); [EndoscopicTransferAndUnitaryTraceComparisonPartII §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparisonPartII); [GanGrossPrasadUnitaryGroups §6.3a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups).  
Needed by 2 papers (not checked):

- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Jacquet–Rallis enhanced matching (enhanced triples, with both Hermitian isometry classes allowed)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Matching of relative orbits (semi-Lie data (g,u) versus (γ,u1,u2) with γ in the symmetric space, and group versions with a fixed distinguished line; each regular orbit matches exactly one of V and the nearby space)

### Kummer symbol

When n is invertible, the Kummer sequence 1→μ_n→G_m→G_m→1 assigns a unit u its connecting class (u) in H¹(−,μ_n). The degree-r Kummer symbol {u₁,…,u_r} is the cup product of these classes in H^r(−,μ_n^⊗r), with the degree-zero symbol equal to the unit; in relative nearby cycles this construction is sheafified.

Built on: Root-of-unity group scheme; Étale cohomology of an adic space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ClassicalAdicEtaleCohomology §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology) (narrower); [PadicFamilies §4.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (narrower); [K2SymbolsBrauerPartII §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K2SymbolsBrauerPartII) (narrower).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Kummer symbol (unit cup-product symbols into R^i j_* μ_(p^n)^⊗i)
- [Martin Bright, Rachel Newton, *Evaluating the wild Brauer group*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-2): as Kummer symbol and cup product (successive cup products of a Kato class with unit symbols in generic-fiber cohomology)

### Kummer étale site

Also: X_két; Kummer étale topology; Finite Kummer étale morphism; Kummer étale morphism; Kummer log étale morphism.  
A morphism Y→X of fs log schemes (or locally Noetherian fs log adic spaces) is Kummer étale if, étale locally, it has a chart P→Q by fs monoids that is Kummer (injective, every element of Q has a positive multiple in the image of P, with index invertible on X) such that the induced map Y→X×_{Z[P]}Z[Q] is strict étale. The Kummer étale site X_két consists of Kummer étale maps to X with jointly surjective coverings; for trivial log structure it is the étale site.

Built on: Logarithmic structure; Fine saturated monoid; Étale site; Strict log morphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PrismaticCohomologyPartIV §8.59](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartIV) (same); [PrismaticCohomologyPartIV §8.60](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartIV) (same); [HodgeTateAndCanonicalSubgroups §6.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (same); [HodgeTateAndCanonicalSubgroups §6.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (same).  
Needed by 2 papers (not checked):

- [Juan Rodríguez Camargo, *Locally analytic completed cohomology*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1077): as Kummer etale site (log adic spaces with normal crossings boundary)
- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Kummer étale morphism (characteristic zero, all positive root indices invertible)

### L-homomorphism

Also: Admissible L-homomorphism.  
An L-homomorphism between L-groups over a common Weil or Galois group is a continuous group homomorphism commuting with projection to that group and algebraic on the connected dual groups. It is considered up to target dual-group conjugacy; the base-change map for H→Res_(E/F)H_E has diagonal dual-group part with the induced permutation and Galois actions on the factors.

Built on: L-group; Weil restriction.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [GlobalShtukasAndFunctionFieldLanglandsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglandsPartII) (narrower).  
Needed by 2 papers (not checked):

- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Admissible L-homomorphism (admissible homomorphisms over a common Galois quotient); Base-change L-homomorphism (cyclic base change to Res_(E/F)H_E; diagonal dual-group map)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Standard L-embedding (standard endoscopic embedding; unitary sign kappa=+1)

### Langlands quotient

A Langlands quotient is the unique irreducible quotient of a standard module obtained by normalized parabolic induction from a tempered representation twisted by a character with real exponent in the positive chamber. The chamber and ordering are fixed by the chosen standard parabolic, so the convention specifies a quotient rather than the oppositely ordered subrepresentation.

Built on: Normalized parabolic induction; Tempered representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (same); [AutomorphicFormsOnReductiveGroups §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (same).  
Needed by 2 papers (not checked):

- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Langlands quotient (local factors of classical-group representations)
- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Langlands quotient (quotient of a positively ordered standard module)

### LB-space

Also: Hausdorff LB-space.  
An LB-space is a locally convex topological vector space expressible as a countable locally convex inductive limit of Banach spaces. The input requires Hausdorffness but does not assume the transition system is strict unless explicitly stated.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocallyAnalyticDistributions §0.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticDistributions) (wider); [LocallyAnalyticRepresentationsOfLocalGroups §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticRepresentationsOfLocalGroups) (narrower); [VectorBundlesAndIsocrystalsPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystalsPartII) (narrower); [PadicDifferentialEquationsAndRigidCohomology §RD.5.41](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (wider).  
Needed by 2 papers (not checked):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Hausdorff LB-space (Hausdorff locally convex p-adic spaces)
- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Locally convex space of compact type (compact type: Hausdorff countable Banach inductive limit with compact transition maps)

### Legendre family

Also: Legendre elliptic curve.  
Over a base where 2 is invertible, the Legendre family is the smooth projective elliptic curve over the λ-line with λ and 1−λ inverted, given affinely by y²=x(x−1)(x−λ), with the point at infinity as identity. The points with x=0,1,λ provide the ordered nonzero 2-torsion data; fiber powers carry the corresponding tautological elliptic points.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularCurves §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurves) (same); [EllipticLegendreCharacterInterfaces §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticLegendreCharacterInterfaces) (wider); [ArithmeticDynamics §6.35](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 2 papers (not checked):

- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Legendre family (characteristic-zero family and its self-fiber product)
- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Legendre elliptic curve (characteristic-zero parameter t)

### Legendre function of the second kind

Also: Legendre Q-function.  
The Legendre function Q_ν is the second solution of (1−z²)y″−2zy′+ν(ν+1)y=0, with branch and scale fixed on t>1 by Q_{s−1}(t)=integral_0^∞(t+sqrt(t²−1)cosh u)^{−s}du for Re(s)>0. It is continued analytically from this domain with the usual cut convention; this specifies the order-zero function used in Green kernels.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicSpectralTheory §0.35](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (same); [SpecialFunctionsLegendre §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsLegendre) (wider).  
Needed by 2 papers (not checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Legendre function of the second kind (order zero on t>1, degree s−1)
- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Legendre function of the second kind (real argument t>1 and degree r≥1)

### Lie group exponential map

Also: Exponential map of a Lie group.  
For a finite-dimensional real Lie group G, exp(X) is the value at time one of the one-parameter subgroup with tangent vector X at the identity. Near zero it is a smooth local diffeomorphism; after matching tangent Lebesgue and Haar normalizations, the pulled-back Haar measure is j(X)dX with j(0)=1.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [LieGroups §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups); [QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups §Cutoffs and densities.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups).  
Needed by 2 papers (not checked):

- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Exponential map (real reductive group and a local identity chart with Haar Jacobian)
- [Kaisa Matomäki, Maksym Radziwiłł, Xuancheng Shao, Terence Tao, Joni Teräväinen, *Higher uniformity of arithmetic functions in short intervals II. Almost all intervals*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01408-6): as Exponential map of a Lie group (simply connected nilpotent Lie group, where exp is a global diffeomorphism with inverse log)

### Lisse Weil sheaf

Also: Smooth ℓ-adic Weil sheaf.  
On a scheme X over F_q, a lisse Weil sheaf is a finite-rank lisse ℓ-adic sheaf on X over the algebraic closure, with an isomorphism to its Frobenius pullback defining Weil descent. Equivalently it is a representation of W(X) continuous on the geometric fundamental group; with algebraic ℓ-adic coefficients one requires a finite coefficient field of definition.

Built on: Weil group of a scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DeligneWeightsAndPurity §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (wider).  
Needed by 2 papers (not checked):

- [Tomoyuki Abe, *Langlands correspondence for isocrystals and the existence of crystalline companions for curves*, Journal of the American Mathematical Society (2018)](https://www.ams.org/jams/2018-31-04/S0894-0347-2018-00898-7/): as Smooth ℓ-adic Weil sheaf (finite-rank Q̄_ℓ coefficients and Weil descent over a finite field)
- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Weil sheaf (constructible Weil sheaf, possibly non-lisse, with a Frobenius descent isomorphism)

### Local Euler factor of a Hecke character

For a Hecke character χ unramified at a prime q, its local Euler factor is (1−χ(q)N(q)⁻ˢ)⁻¹. At conductor primes the ideal-character convention sets it to 1, and an imprimitive L-function also deletes specified additional factors.

Built on: Hecke L-function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticNumberTheoryPartI §2.3a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartI) (same); [IntegralIwasawaTheory §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralIwasawaTheory) (narrower).  
Needed by 2 papers (not checked):

- [Guido Kings, Johannes Sprang, *Eisenstein–Kronecker classes, integrality of critical values of Hecke L-functions and p-adic interpolation*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.1): as Euler factor (ramified-prime omission and interpolation corrections)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Local L-factor (Tate local factor L(s,ξ) of a quasi-character ξ of F_0^× (powers of η), 1 if ramified)

### Local functional-equation gamma factor

Also: Local gamma factor.  
For a local representation or parameter and additive character ψ, its local functional-equation factor is the meromorphic function γ(s)=ε(s)L(1−s,π∨)/L(s,π), with all measures and duality conventions fixed. In zeta-integral constructions it is the scalar relating the original integral to its dual integral after the chosen normalization of the intertwining operator.

Built on: Local L-factor; Normalized intertwining operator; Rankin–Selberg local factor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicLFunctionsAndLocalFactorsPartII §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactorsPartII) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.3.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.1.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.2.1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [GlobalShtukasAndFunctionFieldLanglands §7.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower).  
Needed by 2 papers (not checked):

- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Local gamma factor (classical-group × GL_k factors from generalized doubling)
- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Local gamma factor (standard GL_r gamma factor with the chosen additive character and normalization)

### Local functorial transfer

Given an L-homomorphism r:{}^LG→{}^LH, local functorial transfer assigns a representation or packet of H whose parameter is r composed with the parameter of the original representation. At unramified places it sends the Satake parameter through r, and for target GL_N this determines a unique irreducible local representation where the local correspondence is available.

Built on: Langlands dual group; Local Langlands correspondence; Local Langlands parameter; Satake parameter.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ModularityAndLanglandsExtensions §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularityAndLanglandsExtensions) (narrower); [AutomorphicLFunctionsAndLocalFactorsPartII §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactorsPartII) (narrower); [AutomorphicLFunctionsAndLocalFactorsPartII §10.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactorsPartII) (narrower).  
Needed by 2 papers (not checked):

- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Local functorial transfer (unramified finite and archimedean places, target GL_N)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Local base change (cyclic base change via the diagonal L-homomorphism; a parameter-defined packet relation)

### Local reciprocity map

For a local field F, local reciprocity is the canonical homomorphism Art_F:F^×→G_F^ab, or its Weil-group abelianization version, normalized by a specified Frobenius direction. Here choose Art_F(uniformizer) to be arithmetic Frobenius; the geometric convention is its inverse. For nonarchimedean fields the Galois map has dense image whereas F^× identifies topologically with W_F^ab; the archimedean versions are the usual reciprocity maps for R and C.

Built on: Local Weil group; Frobenius element.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassFieldTheory §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassFieldTheory) (same); [ClassFieldTheory §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassFieldTheory) (narrower); [ClassFieldTheory §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassFieldTheory) (narrower).  
Needed by 2 papers (not checked):

- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Local reciprocity map (general)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Local reciprocity map (geometric-Frobenius normalization for inertia weights)

### Local Shimura datum

Also: Local Shimura–Hodge datum.  
A local Shimura datum is a triple (G,[b],{μ}) over a nonarchimedean local field, where G is connected reductive, {μ} is a minuscule cocharacter class and [b] belongs to B(G,{μ}), so the Kottwitz invariant agrees and the Newton point is bounded by the averaged μ. An unramified Hodge-type realization additionally chooses a reductive integral model and a faithful lattice representation cut out by tensors, with μ-weights 0 and 1 in the chosen convention. The Frobenius and tensor data must admit a Dieudonné lattice of that Hodge type; choosing such a realization specifies a framing p-divisible object.

Built on: Reductive group scheme; Minuscule cocharacter; Acceptable σ-conjugacy class; Crystalline Tate tensor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AutomorphicGaloisRepresentationsPartII §Minuscule local Shimura spaces and their Hecke realization](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicGaloisRepresentationsPartII) (narrower); [IgusaVarietiesAndTorsionConcentration §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IgusaVarietiesAndTorsionConcentration) (narrower).  
Needed by 2 papers (not checked):

- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Local unramified Shimura–Hodge datum (unramified Hodge-type datum with Clifford representation, basic b and minuscule μ)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Local Shimura datum (Q_p, minuscule μ, inverse convention b∈B(G,μ⁻¹))

### Local Vogan packet

Also: Vogan L-packet.  
A local Vogan packet for a fixed parameter is the union of its local L-packets over a specified family of inner twists of a quasi-split group, with each member retaining the twist on which it lives. The usual pure-inner version ranges over pure inner twists, and a refined parametrization uses the appropriate unquotiented or enhanced component group together with the central character prescribed by the twist.

Built on: Local L-packet; Pure inner form; Component group of an Arthur parameter.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ModularityAndLanglandsExtensions §3.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularityAndLanglandsExtensions) (narrower); [TwistedAutomorphicDescents §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TwistedAutomorphicDescents) (narrower).  
Needed by 2 papers (not checked):

- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Vogan L-packet (general)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Local Vogan packet (general)

### Locally convex nonarchimedean vector space

Also: Nonarchimedean locally convex space.  
Over a nonarchimedean valued field K, a topological K-vector space is locally convex if zero has a neighborhood basis of O_K-submodules, equivalently a defining family of nonarchimedean seminorms. Hausdorffness is an additional condition, and morphisms are continuous K-linear maps.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocallyAnalyticDistributions §0.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticDistributions) (same); [PadicDifferentialEquationsAndRigidCohomology §RD.5.41](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (same).  
Needed by 2 papers (not checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Locally convex nonarchimedean vector space (possibly non-Hausdorff spaces and topological cohomology)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Nonarchimedean locally convex space (possibly non-Hausdorff spaces and topological cohomology)

### Locally spatial diamond

A diamond is spatial if it is quasi-compact and quasi-separated and its underlying topological space has a basis consisting of the underlying spaces of quasi-compact open subdiamonds. It is locally spatial if it admits an open cover by spatial diamonds; the basis condition refers to actual open subdiamonds.

Built on: Diamond.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondsAndVStacks §D5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (wider).  
Needed by 2 papers (not checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Locally spatial diamond (locally spatial diamonds and their spectral spatial charts)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Spatial diamond (spatial diamonds and open covers by spatial diamonds)

### Log regular scheme

Also: Regular fs log scheme; Log-regular log scheme; Logarithmically regular scheme; log regular scheme; toroidal scheme (characteristic zero).  
An fs log scheme (X,M) with X locally Noetherian is log regular at a (geometric) point x if, writing I(M,x) for the ideal of O_{X,x} generated by the images of the nonunits of M_x, the ring O_{X,x}/I(M,x) is regular and dim O_{X,x}=dim O_{X,x}/I(M,x)+rank_Z(M_x/O_{X,x}^×)^gp; it is log regular if this holds at every point. Regular schemes with the divisorial log structure of a strict normal crossings divisor and toric varieties with their toric log structure are examples.

Built on: Logarithmic structure; Quasicoherent log structure; Fine saturated monoid; Regular scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CrystallineCohomology §CR.5:log-algebra.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (same); [AdicCoefficientsAndComparisonsPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisonsPartII) (narrower).  
Needed by 2 papers (not checked):

- [Tongmu He, *Perfectoidness via Sen theory and applications to Shimura varieties*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1060): as Log regular scheme (étale fs log schemes, condition at geometric points)
- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Logarithmically regular scheme (fs log schemes and DM stacks)

### Logarithmic differential module

Also: Log Kähler differentials; Sheaf of log differentials; Ω¹(log); Logarithmic differentials.  
For a morphism of prelog rings (A,M)→(B,N), Ω¹_{(B,N)/(A,M)} is the quotient of Ω¹_{B/A}⊕(B⊗_Z N^gp) by the submodule generated by dα(n)−α(n)⊗n (n∈N) and 1⊗m (m in the image of M); writing dlog n for 1⊗n, it is the universal target of log derivations. For log schemes or log adic spaces one sheafifies on the étale (or Kummer étale) site; for X smooth with a normal crossings divisor D={t_1⋯t_r=0} and its divisorial log structure, Ω¹_X(log D) is locally free with basis dt_1/t_1,…,dt_r/t_r,dt_{r+1},…,dt_n.

Built on: Logarithmic structure; Kähler differential; Normal crossings divisor; Kummer étale site.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CrystallineCohomology §CR.5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (same); [HodgeTateAndCanonicalSubgroups §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (same); [HodgeTateAndCanonicalSubgroups §6.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (same); [ComplexComparisonPartII §C5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower).  
Needed by 2 papers (not checked):

- [Tongmu He, *Perfectoidness via Sen theory and applications to Shimura varieties*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1060): as Logarithmic differential module (relative log differentials of log rings, sheafified on the étale site; normal crossings case)
- [Juan Rodríguez Camargo, *Locally analytic completed cohomology*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1077): as Sheaf of log differentials (Ω¹_X(log) on the Kummer étale site of a log smooth adic space with normal crossings boundary)

### Lubin–Tate formal module

Let K be a nonarchimedean local field with integer ring O_K, uniformizer π and residue cardinality q. A Lubin–Tate formal O_K-module is a one-dimensional commutative formal group over O_K with strict O_K-action whose uniformizer endomorphism satisfies [π](X)≡πX modulo X² and [π](X)≡X^q modulo π. Choosing a Lubin–Tate power series specifies such a module and its relative height-one π-divisible group.

Built on: Strict formal module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LubinTateFormalModulesAndQuasiCanonicalLifts §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (same); [LubinTateFormalModulesAndQuasiCanonicalLifts §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (same).  
Needed by 2 papers (not checked):

- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Lubin–Tate formal module (relative height-one dualizing O_K-module)
- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as Lubin–Tate formal module (Unramified quadratic extension of Q_p, q=p² and pi=−p)

### Maass lowering operator

For τ=u+iv the Maass lowering operator on weight-k functions is L_k=−2iv²∂/∂barτ. It lowers the transformation weight by two despite its formula being independent of k, and acts componentwise for vector-valued functions.

Built on: Vector-valued modular form; Dolbeault operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [QSeriesPartitionsAndMockModularForms §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QSeriesPartitionsAndMockModularForms) (same).  
Needed by 2 papers (not checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Maass lowering operator (general)
- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Maass lowering operator (each variable of a Hilbert modular form)

### Markoff group

For the Markoff family x²+y²+z²−a xyz=c, the Markoff group in the Vieta convention is the subgroup of polynomial automorphisms of affine three-space generated by coordinate permutations and the involution (x,y,z)↦(x,y,a xy−z). It preserves each parameter fiber; optional even sign-change generators define a larger variant and are not included here.

Built on: Markoff surface.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticDynamicsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamicsPartII) (narrower); [NonabelianLevelStructures §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonabelianLevelStructures) (narrower).  
Needed by 2 papers (not checked):

- [William Y. Chen, *Nonabelian level structures, Nielsen equivalence, and Markoff triples*, Annals of Mathematics 199 (2024), no. 1](https://annals.math.princeton.edu/2024/199-1/p05): as Markoff group (coordinate permutations and Vieta moves only, no extra sign changes)
- [Jean Bourgain, Alexander Gamburd, Peter Sarnak, *Strong approximation and Diophantine properties of Markoff triples*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1061): as Markoff group (group generated by the three Vieta involutions R₁,R₂,R₃ only (no permutations) for x²+y²+z²=3xyz, acting on X(R); also its extension by even sign changes)

### Maximal integral quadratic lattice

Let (V,Q) be a quadratic space over the fraction field of a Dedekind domain R. An integral lattice is a full finitely generated R-lattice L with Q(L)⊂R, and it is maximal integral if no larger lattice has this property.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic); [ComplexMultiplicationAndExplicitReciprocityPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexMultiplicationAndExplicitReciprocityPartII).  
Needed by 2 papers (not checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Maximal integral lattice (maximal Q-integral Z-lattices in rational quadratic spaces)
- [Ananth N. Shankar, Arul Shankar, Yunqing Tang, Salim Tayou, *Exceptional jumps of Picard ranks of reductions of K3 surfaces over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Maximal integral lattice (maximal integer-valued lattices in rational quadratic spaces)

### Maximal unramified extension

For a henselian discretely valued field K in a chosen separable closure, its maximal unramified extension K^nr is the union of all finite unramified subextensions. It retains its extended valuation and residue-field Galois action; its completion is a different object, denoted separately.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RamificationOfCompleteDiscretelyValuedFields §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RamificationOfCompleteDiscretelyValuedFields) (narrower); [ReductiveGroupsPartII §RG2.0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [RamificationOfCompleteDiscretelyValuedFields §4a.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RamificationOfCompleteDiscretelyValuedFields) (narrower).  
Needed by 2 papers (not checked):

- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Maximal unramified extension (F^nr for F=W(k)[1/p], without completing it)
- [Mark Kisin, *Mod p points on Shimura varieties of abelian type*, Journal of the American Mathematical Society (2017)](https://people.math.harvard.edu/~kisin/preprints.html): as Maximal unramified extension (Q_p^ur, with its completion distinguished)

### Meromorphic function

The sheaf of meromorphic functions on a reduced complex analytic space is the sheaf of total quotient rings of its holomorphic structure sheaf, obtained locally by inverting holomorphic non-zero-divisors. Thus a meromorphic function is locally a quotient of holomorphic functions, with two fractions identified when they agree where both denominators are invertible; on an irreducible reduced open set a denominator must be nonzero.

Built on: Complex analytic space.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ComplexComparisonPartII §C1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII); [ComplexKahlerGeometry §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry); [QDifferenceIsomonodromy §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QDifferenceIsomonodromy).  
Needed by 2 papers (not checked):

- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Meromorphic function (several variables on a reduced irreducible analytic space)
- [Will Sawin, *A refined random matrix model for function field L-functions*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0049): as Meromorphic continuation (meromorphic continuation of a holomorphic function of several complex variables from an initial domain)

### Minimally ramified lift

Also: Minimal ramification.  
For a residual local Galois representation at a place away from the coefficient prime, a minimally ramified lift is a lift preserving the residual inertial structure under the chosen minimal deformation condition. In the usual tame-block description one lifts the finite prime-to-coefficient-characteristic inertial constituents and preserves the Jordan-block sizes of the remaining unipotent tame action, rather than allowing additional ramification. The corresponding minimal inertial type fixes the local coefficient representation used in minimal-level automorphic forms.

Built on: Lift of a residual representation; Inertial type.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocalGaloisDeformationRings §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (same); [LocalGaloisDeformationRings §2.28](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (wider).  
Needed by 2 papers (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Minimal ramification (CHT08 minimal local type at ramified places away from p)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Minimally ramified lift (fixed-similitude local lifts away from ℓ in a delegated deformation condition)

### Mirabolic subgroup

The standard mirabolic subgroup of GL_n over a field is the stabilizer of the last coordinate covector under right multiplication, equivalently the matrices with last row (0,…,0,1). It is GL_(n-1)⋉G_a^(n-1), with the trivial group in dimension one, and is not a parabolic subgroup of GL_n.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FiniteReductiveGroups §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/FiniteReductiveGroups) (same); [PadicLocalLanglandsForGL2Qp §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (narrower); [SmoothRepresentationsOfLocalGroups §SR.5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (same).  
Needed by 2 papers (not checked):

- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Mirabolic subgroup (last-row convention in GL_m over F or E)
- [Gal Dor, *Exotic Monoidal Structures and Abstractly Automorphic Representations for GL(2)*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Mirabolic subgroup (GL₂, matrices with bottom row (0,1))

### Modified Bessel function of the second kind

Also: Macdonald function; Bessel K-function.  
For x>0 and complex nu, the modified Bessel function K_nu(x) is the integral from 0 to infinity of exp(-x cosh t) cosh(nu t) dt. It is the solution of x^2 u-double-prime+x u-prime-(x^2+nu^2)u=0 with asymptotic sqrt(pi/(2x)) exp(-x) on the positive real axis, extended in x by the standard principal-branch analytic continuation.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpecialFunctionsBessel §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsBessel) (wider); [AnalyticNumberTheoryPartI §2.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartI) (narrower).  
Needed by 2 papers (not checked):

- [W. Duke, Ö. Imamoḡlu, Á. Tóth, *Geometric invariants for real quadratic fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p08): as Modified Bessel function of the second kind (nu=ir and x positive)
- [Alexandru Pascadi, *Large sieve inequalities for exceptional Maass forms and the greatest prime factor of $n^2+1$*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10025): as K-Bessel function (K_ν(y)=(1/2)∫_0^∞exp(−y(t+1/t)/2)t^{ν−1}dt with ν=iκ_j, κ_j real or purely imaginary)

### Modular parametrization

A modular parametrization of an elliptic curve E/Q of conductor N is a nonconstant Q-morphism X_0(N)→E associated with its weight-two eigenform, normalized to send the cusp at infinity to the origin. Choices include the curve in its isogeny class, the quotient of the modular Jacobian, and composition with isogenies or multiplication maps; an optimal parametrization imposes an additional connected-kernel condition on the Jacobian quotient.

Built on: Modular curve; Jacobian scheme; Modular abelian variety attached to a newform.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EllipticCurveModularity §The morphism from X₀ at the conductor](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurveModularity) (same); [EllipticCurvePeriodsAndModularParametrizations §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurvePeriodsAndModularParametrizations) (narrower); [EllipticCurveModularityPartIIGL2TypeAbelianVarieties §3.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurveModularityPartIIGL2TypeAbelianVarieties) (wider); [GrossZagierAndArithmeticHeights §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (narrower).  
Needed by 2 papers (not checked):

- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as Modular parametrization (Strong Weil curve followed by multiplication by #E(F_(p²)))
- [Francesc Castella, Giada Grossi, Jaehoon Lee, Christopher Skinner, *On the anticyclotomic Iwasawa theory of rational elliptic curves at Eisenstein primes*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-2): as Modular parametrization (Fixed cusp-preserving map for the Heegner-point construction)

### Modular polynomial

For N>1, the classical modular polynomial Φ_N(X,Y)∈Z[X,Y] is the standard symmetric primitive polynomial, monic in each variable, whose zero locus parametrizes pairs of elliptic j-invariants linked by a cyclic N-isogeny. It is characterized with this normalization by Φ_N(j(τ),j(Nτ))=0; for N=1 set Φ_1(X,Y)=X−Y.

Built on: Cyclic isogeny.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularCurvesPartII §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurvesPartII) (same).  
Needed by 2 papers (not checked):

- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Modular polynomial (cyclic-isogeny polynomial Φ_N in characteristic zero)
- [Christopher Daw, Martin Orr, *Zilber–Pink in a product of modular curves assuming multiplicative degeneration*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0011): as Modular polynomial (classical Φ_N(X,Y)∈Z[X,Y] for N≥1, cyclic N-isogeny relation)

### Moduli stack of principally polarized abelian varieties

Also: Siegel moduli stack.  
The moduli stack A_g over a specified base assigns to S the groupoid of abelian schemes A/S of relative dimension g with a principal polarization, with morphisms the isomorphisms preserving that polarization. Product of abelian schemes with product polarizations gives A_g×A_h→A_(g+h); an added level structure changes the moduli problem and is not implicit.

Built on: Algebraic stack; Abelian scheme; Principal polarization.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PELModuli §M6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower); [ArithmeticKTheoryPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticKTheoryPartII) (narrower); [PELModuli §M5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower); [PELModuli §M3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower).  
Needed by 2 papers (not checked):

- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Moduli stack of principally polarized abelian varieties (A_g over Q, with product maps and complex realization)
- [Ananth N. Shankar, Jacob Tsimerman, *Abelian varieties not isogenous to Jacobians over global fields*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0016): as Moduli space of principally polarized abelian varieties (its coarse moduli space A_g; geometric points = isomorphism classes of principally polarized abelian varieties)

### Monodromy purity

Also: Quasi-purity; Weight-monodromy condition.  
A finite-dimensional (φ,N)-module with nilpotent N is monodromy-pure of weight w if gr_j^M for the monodromy filtration centered at zero is Frobenius-pure of weight w+j for every j. This is a property of the module with its two operators, not the assertion that a particular geometric cohomology module has it.

Built on: (φ,N)-module; Monodromy filtration; Frobenius purity.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticGaloisRepresentations §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower); [DeligneWeightsAndPurityPartII §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurityPartII) (narrower); [DeligneWeightsAndPurityPartII §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurityPartII) (narrower); [PadicHodgeTheory §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheory) (narrower).  
Needed by 2 papers (not checked):

- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Quasi-purity (quasi-pure (φ,N)-modules of weight w)
- [Peter Scholze, *Perfectoid spaces*, Publications mathématiques de l'IHÉS 116 (2012), 245–313](https://arxiv.org/abs/1111.4914): as Weight-monodromy condition (all geometric cohomology degrees over a local field with zero-centered monodromy filtration)

### Montreal functor

Also: Colmez Galois functor; Colmez functor.  
Colmez’s Montreal functor sends the appropriate finite-length smooth representations of GL₂(Q_p) with central character to continuous finite-length coefficient-module representations of G_Q_p, by constructing an étale (φ,Γ)-module and applying Fontaine’s Galois realization. Its Banach extension uses compatible reductions of a stable lattice, inverse limits and inversion of p; fix the covariant convention V(Π(V))=V, with the compact-dual version defined by the corresponding dualities.

Built on: Étale (φ,Γ)-module; Invariant lattice; Admissible unitary Banach representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicLocalLanglandsForGL2Qp §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (same).  
Needed by 2 papers (not checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Colmez Galois functor (inverse-limit extension from stable lattices to unitary Banach representations)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Montreal functor (covariant exact finite-length functor and its compact-dual convention)

### Mu-ordinary locus

Also: μ-ordinary locus.  
For a family of G-isocrystals with fixed Hodge cocharacter class {mu}, its mu-ordinary locus is the Newton stratum where the class is mu-ordinary, that is, where the Newton point equals mu^diamond and the Kottwitz invariant equals mu^natural. It is given the induced reduced locally closed structure when Newton strata have such structures; the locus may be empty unless existence is known.

Built on: Newton stratum; Mu-ordinary sigma-conjugacy class.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraVarietiesPartII §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarietiesPartII) (narrower); [BunGAndNewtonStrata §1.26](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata) (narrower); [ShimuraVarietiesPartII §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarietiesPartII) (narrower).  
Needed by 2 papers (not checked):

- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Mu-ordinary locus (Hodge-type special fiber, inverse Hodge convention)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Mu-ordinary locus (Hodge-type Shimura integral model, inverse Hodge convention)

### Near equivalence

Two irreducible admissible adelic representations are nearly equivalent if their local components are isomorphic outside a finite set of places. No equality is required at the exceptional places, including the archimedean ones.

Built on: Local component of an automorphic representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicSpectralTheoryPartII §4.2a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheoryPartII) (same).  
Needed by 2 papers (not checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Near equivalence (admissible adelic representations, including nonautomorphic ones)
- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Near equivalence (adelic representations and their full discrete-spectrum summands)

### Negative topological cyclic homology

Also: TC⁻.  
Negative topological cyclic homology of a ring spectrum R is TC⁻(R)=THH(R)^{hS¹}, the homotopy fixed points of the circle action. Apply p-completion for TC⁻(R;Z_p), and use relative THH for the relative theory; it has the canonical and cyclotomic-Frobenius maps to TP.

Built on: Spectrum; Topological Hochschild homology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AInfCohomology §AI.7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (same); [RefinedTraceMethods §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (same); [RefinedTraceMethods §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower); [RefinedTraceMethods §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Negative topological cyclic homology (p-completed absolute and relative TC⁻)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Negative cyclic homology (algebraic HC-minus via relative THH over HR, then p-completion); Negative topological cyclic homology (p-completed THH homotopy fixed points)

### Newform

Also: Hecke newform; Primitive form; Newform of level N; Automorphic newform; Primitive automorphic form; Global newform.  
For GL_2 over Q, or an inner form PB^× with level given by an Eichler order R, the new subspace of cusp forms of level R (classically Γ_0(N)) is the Petersson-orthogonal complement of the forms coming from strictly larger levels (Eichler overorders R′⊋R; classically the oldforms f(dz) from levels M|N, M<N). A newform is a cusp form in the new subspace that is an eigenform of all Hecke operators away from the level; classically it is normalized by a_1=1, but L²-normalization is also used. Holomorphic and Maass forms are treated alike.

Built on: Hecke correspondence action; Petersson inner product; Eichler order; Cuspidal automorphic form; Maass cusp form.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [MaassForms §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MaassForms) (narrower); [ModularForms §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularForms) (narrower); [HilbertModularForms §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularForms) (narrower); [BianchiModularForms §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BianchiModularForms) (narrower).  
Needed by 2 papers (not checked):

- [Ilya Khayutin, Paul D. Nelson, Raphael S. Steiner, *Theta functions, fourth moments of eigenforms and the sup-norm problem II*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.9): as Newform (quaternionic Eichler-order newspace, holomorphic or Maass, L²-normalized, trivial central character)
- [Radu Toma, *The sup-norm problem for newforms of large level on \(\operatorname{PGL}(n)\)*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01409-5): as Newform (spherical cuspidal Hecke–Maaß form on Γ0(N)\SL_n(R)/SO(n), N prime, trivial central character, ‖φ‖_2=1)

### Nilpotent cone

Also: Nilpotent element of a reductive Lie algebra; Nilpotent element.  
For a reductive Lie algebra in characteristic zero, the nilpotent cone is the zero fiber of its adjoint invariant quotient. Using a chosen nondegenerate invariant pairing it identifies with the corresponding coadjoint zero fiber; for the classical matrix Lie algebras this consists of nilpotent matrices, with regular elements those having minimal centralizer dimension.

Built on: Affine invariant quotient.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [LanglandsParameterStacks §1.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (wider); [NilpotentOrbits §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentOrbits) (narrower); [SpringerResolutionAndCharacteristicCycles §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (same).  
Needed by 2 papers (not checked):

- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Nilpotent cone (coadjoint null fiber for classical groups in characteristic zero)
- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Nilpotent element (algebraic nilpotent cone in good characteristic)

### Nilpotent orbit

A nilpotent orbit is an orbit of a reductive group acting adjointly on the nilpotent cone of its Lie algebra, with geometric or rational orbits distinguished by the field of acting points. In characteristic zero nilpotence can be tested in a faithful algebraic representation, and an invariant nondegenerate pairing identifies adjoint and coadjoint versions when available. For a simple Lie algebra the subregular orbit, when it exists, has codimension two in the nilpotent cone, whereas the minimal nonzero orbit is minimal among nonzero geometric orbits in closure order.

Built on: Algebraic representation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [NilpotentOrbits §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentOrbits) (narrower); [NilpotentOrbits §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentOrbits) (narrower); [NilpotentOrbits §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentOrbits) (narrower); [LieHighestWeightPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieHighestWeightPartII) (narrower).  
Needed by 2 papers (not checked):

- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Nilpotent orbit (general)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Nilpotent orbit (general); Subregular nilpotent orbit (subregular geometric orbit in classical characteristic-zero Lie algebras)

### Nilpotent orbit label

Also: Bala–Carter label.  
A nilpotent orbit label records an adjoint orbit of nilpotent elements in a specified reductive Lie algebra and characteristic, using the appropriate classification convention. In characteristic zero, classical labels use Jordan partitions with odd parts of even multiplicity for symplectic Lie algebras and even parts of even multiplicity for orthogonal Lie algebras, with two special-orthogonal orbits for very even partitions; Bala–Carter labels record a Levi subalgebra and a distinguished nilpotent orbit in it, with the standard refinements for exceptional types.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [LieHighestWeightPartII §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieHighestWeightPartII) (narrower); [NilpotentOrbits §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentOrbits) (narrower); [NilpotentOrbits §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentOrbits) (narrower); [LieHighestWeightPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieHighestWeightPartII) (narrower).  
Needed by 2 papers (not checked):

- [Dan Ciubotaru, Michael Harris, *On the generalized Ramanujan and Arthur conjectures over function fields*, Annals of Mathematics 204 (2026), no. 2](https://annals.math.princeton.edu/2026/204-2/p03): as Nilpotent orbit label (classical partitions and exceptional Bala–Carter labels)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Orthogonal partition (orthogonal Jordan partitions with even-part parity and very-even refinement)

### Normal analytic space

Also: Normal rigid analytic space; Normal complex space; Normal complex analytic space.  
An analytic space is normal if its local analytic rings are integrally closed domains. In the locally Noetherian nonarchimedean setting this can equivalently be checked on a covering by affinoid algebras that are normal rings, allowing their finite products of normal domains.

Built on: Rigid analytic space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicSpacesPartV §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartV); [RigidAnalyticGeometry §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RigidAnalyticGeometry) (narrower).  
Needed by 2 papers (not checked):

- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Normal rigid analytic space (rigid analytic spaces and their affinoid neighborhoods)
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Normal complex analytic space (pure-dimensional)

### Normal cone

For a closed immersion Z→Y with ideal sheaf I, its normal cone is C_ZY=Spec_Z(⊕_(n≥0) I^n/I^(n+1)). For a regular immersion this graded algebra is Sym_(O_Z)(I/I²), giving the normal bundle with sheaf of sections (I/I²)∨; the construction descends through étale charts for Deligne–Mumford stacks.

Built on: Complete intersection subscheme; Deligne–Mumford stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations); [VirtualFundamentalClass §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (wider).  
Needed by 2 papers (not checked):

- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Normal cone (closed immersions of schemes and DM stacks, regular case a normal bundle)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Normal cone (closed immersions of schemes and DM stacks)

### Normalization of a scheme

For an integral scheme X and an algebraic extension L of its function field, normalization in L is obtained by replacing affine coordinate rings by their integral closures in L and gluing. Normalization of a reduced scheme uses the product of its component function fields; for algebraic stacks use compatible smooth or étale local constructions where normalization descends.

Built on: Deligne–Mumford stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (same); [ModularCurvesPartII §3.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurvesPartII) (wider); [ModularCurves §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurves) (narrower); [RelativeJacobiansAndIntegralCurveModels §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeJacobiansAndIntegralCurveModels) (narrower); [AlgebraicCurves §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicCurves) (narrower).  
Needed by 2 papers (not checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Normalization (integral closure in generic finite algebras, descended on étale stack charts)
- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Normalization (normalization of a Deligne–Mumford stack in a finite generic cover)

### Normalized intertwining operator

A standard intertwining operator between parabolically induced representations is initially an integral over the relevant unipotent subgroup and is continued meromorphically in the inducing character. A normalized intertwiner multiplies it by a specified meromorphic scalar; the Whittaker normalization is characterized by λ(s)=λ(1−s)∘M*(s).

Built on: (k,c)-model; Normalized parabolic induction.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicLFunctionsAndLocalFactorsPartII §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactorsPartII); [AutomorphicSpectralTheory §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Needed by 2 papers (not checked):

- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Normalized intertwining operator (long Weyl element and degenerate Whittaker normalization)
- [Joseph Bernstein, Erez Lapid, *On the meromorphic continuation of Eisenstein series*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1020): as Standard intertwining operator (unnormalized global operator M(w,λ):A_P→A_Q for w∈W(P,Q), adelic unipotent integral in the convergence region)

### Normalized local Gan–Gross–Prasad period

Also: Ichino–Ikeda local factor.  
For a tempered local representation of a Gan–Gross–Prasad pair, its matrix-coefficient period is α_v(φ)=∫_H⟨π(h)φ,φ⟩/⟨φ,φ⟩ dh. Its normalized version divides by the prescribed local L-value ratio ℒ_v(1/2,π), choosing local measures compatibly with Tamagawa measure so unramified spherical data give value one.

Built on: Adjoint L-function; Matrix coefficient; Quadratic character of a global field extension; Rankin–Selberg L-function; Tamagawa measure; Tempered representation; Unitary group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GanGrossPrasadUnitaryGroups §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (narrower); [GrossZagierAndArithmeticHeights §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (narrower); [GanGrossPrasadUnitaryGroups §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (narrower).  
Needed by 2 papers (not checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Normalized local period (tempered unitary pairs and unramified normalization)
- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Toric period pairing (quaternionic torus pair; bilinear local periods and their normalized global product)

### One-level density

Also: 1-level density; Low-lying zero statistic.  
For an L-function f with analytic conductor c_f and an even test function φ whose Fourier transform has compact support, D(f;φ)=Σ_γ φ(γ log c_f/(2π)), summed over the nontrivial zeros 1/2+iγ with multiplicity. The one-level density of a family is the (possibly weighted) average of D(f;φ) over the members of conductor up to X; Katz–Sarnak predict its limit as ∫φ(x)W(x)dx for a symmetry-type density W.

Built on: Nontrivial zero of an L-function; Paley–Wiener function.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 2 papers (not checked):

- [Arul Shankar, Anders Södergren, Nicolas Templier, *Central values of zeta functions of non-Galois cubic fields*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01373-6): as One-level density (smoothed family of cubic Artin L-functions with local specifications; average log-discriminant scaling)
- [Will Sawin, *Square-root cancellation for sums of factorization functions over squarefree progressions in $\mathbb{F}_q[t]$*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a3): as One-level density (primitive odd characters modulo degree-m polynomials over F_q[t]; zeros on Re s=1/2 by Weil; periodic translates included; unnormalized family sum)

### Opposite parabolic subgroup

Two parabolic subgroups P and Q of a connected reductive group are opposite if their intersection is a Levi subgroup of both. Equivalently they have complementary unipotent radicals relative to that common Levi and their product is open in the group; an opposite is unique once P and a Levi subgroup of P are fixed.

Built on: Parabolic subgroup; Reductive group scheme.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups); [AutomorphicBundles §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicBundles); [RealSemisimpleLieGroups §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups).  
Needed by 2 papers (not checked):

- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Opposite parabolic subgroup (opposite complex parabolic and its unipotent big cell)
- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as Opposite parabolic subgroup (P^- with P∩P^-=M, dynamic P(λ^{-1}))

### Order

Let R be a Dedekind domain with fraction field K and let B be a finite-dimensional K-algebra. An R-order in B is an R-subalgebra containing 1 that is finite and torsion-free as an R-module and spans B over K; the number-theory instances use R=Z and B finite étale over Q.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalArithmeticCompletion §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (wider); [HilbertModularVarietiesAndShimuraCurves §R18.5.16a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (narrower); [PELModuli §M0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower).  
Needed by 2 papers (not checked):

- [Manjul Bhargava, Arul Shankar, Xiaoheng Wang, *Squarefree values of polynomial discriminants II*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Order (orders over Z in finite étale Q-algebras)
- [Ilya Khayutin, *Joint equidistribution of CM points*, Annals of Mathematics 189 (2019), no. 1](https://annals.math.princeton.edu/2019/189-1/p04): as Quaternion order (unital full Z-orders in quaternion algebras)

### Ordinary part

Also: Ordinary projector.  
For a module or complex with a specified endomorphism U, its U-invertible part is the derived localization M⊗^L_(A[U])A[U,U^−1], performed in the chosen algebraic or solid module category. For finite modules over an Artinian ring it is the Fitting summand where U is invertible, and the integral p-adic ordinary part is obtained by compatible inverse limits of these parts modulo p^n; the operator normalization is part of the data.

Built on: Derived tensor product; Derived inverse limit; Solid module.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [IntegralHeckeAndGaloisDeterminants §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralHeckeAndGaloisDeterminants) (narrower); [PadicFamilies §0a.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (narrower); [PadicFamilies §0a.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (narrower); [PadicFamilies §0a.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (narrower); [PadicFamilies §0a.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (narrower).  
Needed by 2 papers (not checked):

- [George Boxer, Vincent Pilloni, *Higher Hida theory for Siegel modular forms*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-1): as Ordinary part (solid derived U-localization and integral p-adic ordinary cohomology)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Ordinary projector (adically complete unit-root projector lim T^(n!); integral operator normalization)

### Ordinary projector

Also: Hida ordinary idempotent.  
For an endomorphism U of a finite module over a complete discrete valuation ring with finite residue field, the ordinary projector is e_ord=lim_(n→infinity) U^(n!), the idempotent onto the summand where U is invertible. For commuting integral Hecke operators use their product and the specified weight normalization; compatible projectors extend to the corresponding inverse limits and coefficient fields.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicFamilies §0a.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (narrower); [PadicFamilies §0a.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (wider); [PadicFamilies §0a.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (same); [PadicFamilies §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (narrower); [PadicFamilies §0a.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (same).  
Needed by 2 papers (not checked):

- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Ordinary projector (normalized U_(p-infinity) on integral cohomology/homology)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Ordinary projector (product of weight-normalized unitary-group U_(w,j,kappa))

### Outer automorphism group

The outer automorphism group of a group H is Out(H)=Aut(H)/Inn(H). Its action on homomorphisms modulo target inner conjugation is induced by precomposition, using inverses for a left action.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TeichmullerGeometry §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (same); [SurfaceGroupCharacterVarieties §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (same); [FiniteGroupInvariants §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteGroupInvariants) (narrower); [SurfaceGroupCharacterVarieties §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (same).  
Needed by 2 papers (not checked):

- [William Y. Chen, *Nonabelian level structures, Nielsen equivalence, and Markoff triples*, Annals of Mathematics 199 (2024), no. 1](https://annals.math.princeton.edu/2024/199-1/p05): as Outer automorphism group (action on exterior epimorphisms by precomposition)
- [Yonatan Harpaz and Olivier Wittenberg, *Zéro-cycles sur les espaces homogènes et problème de Galois inverse*, Journal of the American Mathematical Society (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Outer automorphism group (finite group)

### p-adic coefficient sheaf

Also: Topological constant p-adic sheaf; Completed p-adic constant sheaf.  
On a pro-etale or v-site admitting the relevant topological coefficient construction, the coefficient sheaf attached to a p-adically complete ring Lambda assigns continuous Lambda-valued functions to the underlying test spaces. For integral finite extensions of Z_p it is lim_n underline(Lambda/p^n), and the rational coefficient sheaf is obtained by inverting p as a sheaf; it is distinct from the constant sheaf for the discrete topology on a p-adic field.

Built on: Pro-étale site; v-stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalAdicEtaleCohomology §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology) (narrower); [EnhancedDerivedSheaves §E4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (wider); [PadicHodgeTheory §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheory) (narrower); [ClassicalAdicEtaleCohomologyPartII §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomologyPartII) (narrower).  
Needed by 2 papers (not checked):

- [Kiran S. Kedlaya and Ruochuan Liu, *Relative p-adic Hodge theory: foundations*, Astérisque 371 (2015)](https://arxiv.org/abs/1301.0792): as p-adic coefficient sheaf (topological Z_(p^d) and Q_(p^d) coefficients on the pro-etale site)
- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as p-adic coefficient sheaf (Z_hat_p and Q_hat_p on the analytic pro-étale site)

### Paley–Wiener function

A Paley–Wiener function on the complexified dual of a real vector space is the Fourier–Laplace transform of a compactly supported smooth function, possibly with values in a finite-dimensional vector space. Equivalently it is entire with exponential-type bounds controlled by the support and rapid decay along the imaginary directions, using the chosen Fourier sign convention.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicSpectralTheory §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (same).  
Needed by 2 papers (not checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Paley–Wiener function (vector-valued Fourier–Laplace transforms of cuspidal data)
- [Arul Shankar, Anders Södergren, Nicolas Templier, *Central values of zeta functions of non-Galois cubic fields*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01373-6): as Band-limited test function (even one-variable test function with compactly supported Fourier transform and its entire extension)

### Perfect local model

For a parahoric type K and cocharacter class {μ}, the perfect local model is the closed reduced perfect subspace of the Witt-vector affine flag variety formed by the union of Schubert strata indexed by Adm({μ})_K. In settings where an integral local model has this admissible special fiber, it is the perfection of that special fiber, retaining the chosen parahoric level and cocharacter bound.

Built on: Affine flag variety; Schubert cell; Admissible set; Perfection of a scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricSatakeAndFusion §0.37](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (same); [GeometricSatakeAndFusion §4.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (same); [GeometricSatakeAndFusionPartII §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusionPartII) (narrower).  
Needed by 2 papers (not checked):

- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Perfect local model (minuscule μ, perfection of the parahoric integral local-model special fiber)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as μ-admissible locus (μ-admissible locus A_{𝒢,μ}: union of Schubert strata ≤ the translations λ_I(π), general μ)

### Perfect pairing of complexes

A pairing of complexes over A with target A[−d] is a morphism C⊗^L_A D→A[−d]. It is perfect if the induced maps C→RHom_A(D,A)[−d] and D→RHom_A(C,A)[−d] are equivalences; shifts use H^i(C[n])=H^(i+n)(C).

Built on: Derived tensor product; Perfect complex.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalAdicEtaleCohomologyPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomologyPartII) (same).  
Needed by 2 papers (not checked):

- [George Boxer, Vincent Pilloni, *Higher Hida theory for Siegel modular forms*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-1): as Perfect pairing of complexes (Λ-linear duality with target Λ[−d] and Hecke adjoints)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Perfect pairing of complexes (perfect complexes with pairing valued in an arbitrary invertible shifted object)

### Periodic lattice chain

For a discretely valued field F with uniformizer pi and a finite-dimensional F-vector space V, a periodic lattice chain is a nonempty totally ordered collection of full valuation-ring lattices in V stable under multiplication by pi and pi^(-1). A grading c is strictly decreasing with respect to lattice inclusion, so Lambda strictly contained in Lambda-prime implies c(Lambda)>c(Lambda-prime), and satisfies c(pi^n Lambda)=c(Lambda)+n.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroupsPartII §RG2.2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same); [GeometricSatakeAndFusionPartII §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusionPartII) (wider); [FiniteFlatGroupsAndIntegralPadicHodgeTheoryPartII §2.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheoryPartII) (narrower).  
Needed by 2 papers (not checked):

- [Mark Kisin, Georgios Pappas, *Integral models of Shimura varieties with parahoric level structure*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Periodic lattice chain (graded lattice chains in the GL(V) building)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Periodic lattice chain (O_B-stable chain; self-dual polarized chains and families of a fixed type)

### Picard stack

A Picard stack is a stack in groupoids with a coherently associative and symmetric monoidal product in which every object is tensor-invertible. For X→S the line-bundle Picard stack assigns to T the groupoid of invertible sheaves on X_T and their isomorphisms, with tensor product; unlike the Picard sheaf it retains automorphisms and does not divide objects by line bundles from T.

Built on: Stack in groupoids.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower); [SchemeAndStackFoundations §3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [VirtualFundamentalClass §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower); [GlobalShtukasAndFunctionFieldLanglands §0.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower).  
Needed by 2 papers (not checked):

- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Picard stack (stack of line bundles on X, retaining scalar automorphisms)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Picard stack (Line bundles on X times the test scheme, with scalar automorphisms retained)

### Poincaré line bundle

Also: Poincaré bundle.  
The Poincaré bundle on A×_S A∨ is the universal family of algebraically trivial line bundles on an abelian scheme A. Its rigidifications along both zero sections normalize it uniquely and encode its biextension structure.

Built on: Dual abelian scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AbelianSchemesAndArithmeticModuli §A2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (same); [JacobianChallengePartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallengePartII) (narrower).  
Needed by 2 papers (not checked):

- [Guido Kings, Johannes Sprang, *Eisenstein–Kronecker classes, integrality of critical values of Hecke L-functions and p-adic interpolation*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.1): as Poincaré bundle (CM abelian schemes, rigidified on both zero sections)
- [Michael Lipnowski and Jacob Tsimerman, *How large is A_g(F_q)?*, Duke Mathematical Journal (2018)](https://www.math.toronto.edu/jacobt/): as Poincaré line bundle (universal line bundle rigidified along both zero sections)

### Point-theoretic Galois section

Also: Point-theoretic section; Geometric section.  
A rational point x∈X(K) induces a splitting of the arithmetic fundamental exact sequence by functoriality from Spec K→X. Transporting its basepoint with an étale path gives a representative section, whose conjugacy class modulo the geometric fundamental group is independent of the path.

Built on: Galois section.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnabelianGeometryAndNonabelianChabauty §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (same); [AnabelianGeometryAndNonabelianChabauty §Path transport of an endpoint section](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (same).  
Needed by 2 papers (not checked):

- [L. Alexander Betts, Jakob Stix, *Galois sections and p-adic period mappings*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.2): as Point-theoretic section (global and local rational points of a curve)
- [Giulio Bresciani, *On the birational section conjecture with strong birationality assumptions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-1): as Geometric section (general)

### Positive (1,1)-form

Also: Strictly positive (1,1)-form; Semipositive (1,1)-form.  
A real (1,1)-form ω=iΣh_(jk)dz_j∧dz̄_k on a complex manifold is semipositive if the Hermitian matrix (h_(jk)) is positive semidefinite at every point, and strictly positive if it is positive definite. On a singular reduced complex space a form is strictly positive if near every point it is represented by a strictly positive form on a local ambient complex manifold.

Built on: Differential form of bidegree.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ComplexHessianEquations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower); [ComplexHessianEquations §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower); [ComplexHessianEquations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (narrower).  
Needed by 2 papers (not checked):

- [Junyi Xie, Xinyi Yuan, *Partial heights, entire curves, and the geometric Bombieri-Lang conjecture*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n2): as Strictly positive (1,1)-form (singular reduced analytic varieties, positivity via ambient representatives; pairs (D,ω) positive near π^(−1)(closure of D))
- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as Semipositive background and degeneration (closed χ and ω_t=χ+tω_X, 0<t≤1)

### Positive Weyl chamber

Also: Positive chamber.  
For a based root system with simple roots Delta, the open positive chamber consists of vectors H with alpha(H)>0 for every alpha in Delta, and its closure uses weak inequalities. The dual or obtuse cone used in truncation is instead defined by positivity against the fundamental weights dual to the simple coroots; one must specify which cone and which boundary convention is used.

Built on: Relative root system.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicSpectralTheory §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (same); [AdelicAlgebraicGroups §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower).  
Needed by 2 papers (not checked):

- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Positive chamber (relative positive and obtuse cones for truncation)
- [Joseph Bernstein, Erez Lapid, *On the meromorphic continuation of Eisenstein series*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1020): as Positive Weyl chamber (open chamber in a_P^* given by ⟨ν,α∨⟩>0 for α∈Δ_P, and in a₀ given by ⟨α,H⟩>0)

### Prime-power rank

Also: Higher p-rank.  
For a finite abelian group A, a prime p, and k≥1, the p^k-rank is dim_(F_p)(p^(k-1)A/p^kA). Equivalently it counts cyclic p-primary invariant factors of order at least p^k; it is not the dimension of A[p^k] over F_p when k>1.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticStatisticsPartIV §3.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartIV) (same).  
Needed by 2 papers (not checked):

- [Peter Koymans, Djordjo Milovic, *Joint distribution of spins*, Duke Mathematical Journal (2021)](https://webspace.science.uu.nl/~koyma001/publications.html): as Prime-power rank (16-rank of finite narrow ideal class groups)
- [Alexander Smith, *The distribution of ℓ^{∞}-Selmer groups in degree ℓ twist families I*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1062): as Higher class ranks (2^k-class ranks of class groups of imaginary quadratic fields and ω^k-class ranks for cyclic degree-ℓ extensions)

### Primitive cohomology

For a smooth projective complex variety X of dimension d and an ample class L, the primitive degree-k rational cohomology for k<=d is the kernel of L^(d-k+1):H^k(X,Q) to H^(2d-k+2)(X,Q). In middle degree this is ker(L cup -), and it carries the induced Hodge structure and the restricted Lefschetz pairing.

Built on: Hodge realization of cohomology; Cup product in sheaf cohomology; Ample divisor class.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [DeligneWeightsAndPurity §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (narrower); [EtaleDualityAndPerverseSheaves §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [DeligneWeightsAndPurity §9.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (narrower).  
Needed by 2 papers (not checked):

- [Brian Lawrence, Akshay Venkatesh, *Diophantine problems and p-adic period mappings*, Inventiones mathematicae 221 (2020)](https://arxiv.org/abs/1807.02721): as Primitive cohomology (primitive middle cohomology of smooth hypersurfaces)
- [David Urbanik, *Geometric G-functions and atypicality*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0079): as Primitive cohomology (primitive part of H^w(Y,Q) for w ≤ dim Y, and the primitive local subsystem of R^w f_*Q of a projective family with relatively ample class)

### Primitive Witt vector

For A=W_(O_E)(O_F), write a=sum_(n>=0)[a_n]pi^n. It is primitive of degree d if a_0 is nonzero and d is the least index with a_d a unit of O_F; a positive-degree primitive is irreducible primitive if it has no factorization into two positive-degree primitives.

Built on: Ramified Witt vector.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RelativeFarguesFontainePartII §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontainePartII) (same); [PerfectoidSpaces §P1.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower).  
Needed by 2 papers (not checked):

- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as Primitive Witt vector (arbitrary finite degree, including degree-zero units with nonzero constant coefficient)
- [Kiran S. Kedlaya and Ruochuan Liu, *Relative p-adic Hodge theory: foundations*, Astérisque 371 (2015)](https://arxiv.org/abs/1301.0792): as Primitive Witt vector (degree-one primitive Witt vector over a perfect uniform ring with specified norm scaling)

### Principal polarization

A polarization of an abelian scheme A/S is a homomorphism λ:A→A∨ which on geometric fibres is induced by an ample line bundle L through a↦t_a*L⊗L^(−1). It is principal if λ is an isomorphism; a chosen global L is not part of the datum, and an isomorphism of polarized schemes must respect λ.

Built on: Abelian scheme; Dual abelian scheme; Ample line bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [AbelianSchemesAndArithmeticModuli §A2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (same); [JacobianChallenge §E.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallenge) (narrower).  
Needed by 2 papers (checked):

- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Principal polarization (isomorphism A→A∨ induced fibrewise by an ample line bundle, without a globally chosen bundle)
- [Ananth N. Shankar, Jacob Tsimerman, *Abelian varieties not isogenous to Jacobians over global fields*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0016): as Principal polarization (principal polarization of an abelian variety over a field; polarization as moduli datum, not a chosen L)

### Prismatic structure sheaf

On the absolute prismatic site the structure sheaf O_Δ assigns A to a prism (A,I), the ideal sheaf I_Δ assigns I, and the reduced structure sheaf assigns A/I. The δ-ring Frobenius gives the Frobenius of O_Δ; these constructions are sheafified with the prismatic topology and retain their natural multiplicative structures.

Built on: Absolute prismatic site.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PrismaticCohomologyPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (same); [PrismaticCohomology §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomology) (narrower); [PrismaticCohomology §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomology) (narrower).  
Needed by 2 papers (not checked):

- [Johannes Anschütz, Arthur-César Le Bras, *Prismatic Dieudonné Theory*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Prismatic structure sheaf (O_Δ, I_Δ and Ō_Δ with Frobenius)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Prismatic structure sheaf (structure, ideal and reduced sheaves on absolute prisms)

### Projective multiplicative group of a central simple algebra

Also: PGL_1 of a central simple algebra.  
For a finite-dimensional central simple F-algebra A, PGL_1(A) is the fppf quotient of the unit group GL_1(A) by its central scalar subgroup G_m. It identifies with the algebraic automorphism group of A and is an inner form of PGL_n for n the degree of A; its F-points are A×/F×.

Built on: Inner form.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison); [GeometricSatakeAndFusionPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusionPartII); [ArithmeticFuchsianGroups §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticFuchsianGroups).  
Needed by 2 papers (not checked):

- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Projective multiplicative group of a central simple algebra (degree-three division algebra and its PGL_3 inner form)
- [Ilya Khayutin, Paul D. Nelson, Raphael S. Steiner, *Theta functions, fourth moments of eigenforms and the sup-norm problem II*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.9): as Projective multiplicative group of an algebra (G=PB^× for a quaternion algebra B over Q, an inner form of PGL_2)

### Proper formal morphism

An adic morphism of formal schemes is proper if its reductions modulo compatible ideals of definition are proper scheme morphisms. In the usual adic finite-type setting it suffices to check a defining reduction, and the condition is independent of the chosen ideal.

Built on: Adic formal scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicSpacesPartIII §F0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower); [PrismaticCohomology §1.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomology) (narrower).  
Needed by 2 papers (not checked):

- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Proper formal morphism (properness of all finite p-adic reductions)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Proper morphism (finite-type formal morphism whose reduced scheme morphism is proper)

### Proper morphism of algebraic spaces

A morphism of algebraic spaces is proper if it is separated, of finite type and universally closed. These properties are tested after arbitrary scheme base change, and the definition includes proper morphisms of schemes as a special case.

Built on: Separated morphism of algebraic spaces; Finite type morphism of algebraic spaces.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 2 papers (not checked):

- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Proper morphism of algebraic spaces (proper supports and families in étale cohomology)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Proper morphism (proper morphisms of schemes and proper 1-cycles over the arithmetic base; formal analogue via the adic notion)

### Proper morphism of v-stacks

A morphism of small v-stacks is proper if it is quasi-compact and separated and is universally closed on underlying topological spaces. Universal closedness is tested after pullback along every small v-sheaf mapping to the target, with the underlying-space construction on those pullbacks; quasi-compactness is likewise the relative, base-change-tested condition.

Built on: v-stack; Small v-sheaf; Separated morphism of v-stacks; Underlying topological space of a small v-sheaf; Quasi-compact quasi-separated morphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondsAndVStacks §D4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (same).  
Needed by 2 papers (not checked):

- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Proper morphism of v-stacks (quasi-compact separated universally closed maps)
- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as Proper and partially proper morphism of v-stacks (proper and partially proper maps of v-stacks, representable in locally spatial diamonds)

### Protorus

A protorus over a field is an inverse limit of algebraic tori, interpreted as an affine group scheme or its functor of points, with the inverse system specified. Over a separable closure its character group is the direct limit of the character lattices; the split slope protorus D is characterized by X*(D)=Q and can be presented using power maps between copies of G_m.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BunGAndNewtonStrata §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata) (narrower); [ShimuraVarieties §7.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Needed by 2 papers (not checked):

- [Mark Kisin, *Mod p points on Shimura varieties of abelian type*, Journal of the American Mathematical Society (2017)](https://people.math.harvard.edu/~kisin/preprints.html): as Protorus (split protorus D with character group Q)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Protorus (slope protorus D with character group Q)

### Pullback of an isocrystal

Also: Restriction of an isocrystal.  
For a morphism of schemes over the crystalline base, pullback of an isocrystal is induced by pullback of crystals and inversion of p. For overconvergent isocrystals it is constructed on compatible frame realizations by pullback of the modules and stratifications, then descent, and it retains Frobenius when present.

Built on: Isocrystal; Overconvergent isocrystal; Frame in rigid cohomology.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.3.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (same); [PadicDifferentialEquationsAndRigidCohomology §RD.3.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower); [PadicDifferentialEquationsAndRigidCohomology §RD.3.25](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower).  
Needed by 2 papers (not checked):

- [Marco D’Addezio, *Parabolicity conjecture of F-isocrystals*, Annals of Mathematics 198 (2023), no. 2](https://annals.math.princeton.edu/2023/198-2/p03): as Restriction of an isocrystal (restriction to a smooth locally closed subvariety and the generated tensor subcategory)
- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as Scalar extension of an isocrystal (finite residue-field extension, together with extension to algebraic p-adic coefficient fields)

### Pure Hodge structure

A rational pure Hodge structure of weight w is a finite-dimensional Q-vector space H with H_C=⊕_{p+q=w}H^{p,q} and conjugation exchanging H^{p,q} and H^{q,p}. In a fixed sign convention, a polarization is a nondegenerate (−1)^w-symmetric rational form Q pairing only complementary types such that h(v,w)=Q(v,C bar(w)) is positive Hermitian, where C acts as i^(p−q) on H^{p,q}; in weight one this gives ψ(Ju,Jv)=ψ(u,v) and ψ(u,Ju)>0 when J has i-eigenspace H^{1,0}.

Built on: Algebraic de Rham cohomology.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [PELModuli §M0.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli); [ComplexComparisonPartII §C5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII); [AbelianSchemesAndArithmeticModuli §A5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli).  
Needed by 2 papers (not checked):

- [Stéphane Bijakowski, Vincent Pilloni, Benoît Stroh, *Classicité de formes modulaires surconvergentes*, Annals of Mathematics 183 (2016), no. 3](https://annals.math.princeton.edu/2016/183-3/p05): as Polarized Hodge datum (polarized weight-one PEL datum via a complex structure)
- [George Boxer, Frank Calegari, Toby Gee, Vincent Pilloni, *Abelian surfaces over totally real fields are potentially modular*, arXiv:1812.09269](https://arxiv.org/abs/1812.09269): as Geometric Hodge structure (cohomology of a smooth projective complex variety with Lefschetz polarization)

### Pure inner form

A pure inner form of an algebraic group G over F is the twist of G under its conjugation action by a G-torsor, equivalently by a cocycle c∈Z¹(F,G). Its descent action is γ*g=c_γ γ(g)c_γ^(−1); retaining the torsor class distinguishes pure inner twist data from the resulting inner form alone.

Built on: Twist of a torsor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AnabelianGeometryAndNonabelianChabauty §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower); [PELModuli §M3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower); [PELModuli §M0.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower).  
Needed by 2 papers (not checked):

- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Pure inner form (twists from locally trivial G-torsors, indexed by ker¹(F,G))
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Pure inner form (inner twist with cocycle in G, not just G_ad)

### Quasi-canonical lift

For a one-dimensional height-two formal group in characteristic p with a specified quadratic CM structure, a quasi-canonical lift of conductor p^s is a characteristic-zero deformation whose specified quadratic endomorphisms lift precisely through the order Z_p+p^s O_K. Relative to a canonical lift with full O_K-action, it can be constructed by a finite isogeny corresponding to a lattice of that multiplier order; s=0 is the canonical case. The embedding of the order and the identification of the special fiber are retained as deformation data.

Built on: Formal complex multiplication; Isogeny of abelian schemes.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LubinTateFormalModulesAndQuasiCanonicalLifts §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (wider); [LubinTateFormalModulesAndQuasiCanonicalLifts §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (wider); [GrossZagierAndArithmeticHeights §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (wider).  
Needed by 2 papers (not checked):

- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as Quasi-canonical lift (Unramified quadratic CM and lattice T_s=p^(-s) Z_p t+T)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Quasi-canonical lifting (level-s quasi-canonical lifts X_s with End(X_s)≅O_{F,s}=Z_p+p^sO_F over O_{breve E_s})

### Quasi-compact quasi-separated morphism

A morphism of schemes or analytic spaces is quasi-compact if the inverse image of every quasi-compact open is quasi-compact. It is quasi-separated if its diagonal is quasi-compact; a qcqs morphism has both properties, relative to the chosen geometric category.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RigidAnalyticGeometry §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RigidAnalyticGeometry) (narrower); [PerfectoidSpaces §P4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower); [AdicSpacesPartII §R0.19.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (wider); [DiamondsAndVStacks §D2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower); [VStackSheavesAndLisseCategories §VS2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (narrower).  
Needed by 2 papers (not checked):

- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Quasi-compact quasi-separated morphism (relative qcqs morphisms of rigid analytic spaces)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Quasicompact and quasiseparated v-stack (objects and morphisms of v-stacks; recursive stack diagonal convention)

### Quasi-Stein rigid analytic space

Also: Rigid quasi-Stein space; Stein rigid space.  
A quasi-Stein rigid analytic space has an increasing countable admissible affinoid covering X_1⊂X_2⊂⋯ such that O(X_(n+1))→O(X_n) has dense image. Its global functions carry the projective-limit locally convex topology; stronger Stein conventions may additionally require relative compactness of the exhaustion.

Built on: Rigid analytic space; Fréchet space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicSpacesPartIII §R3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (same).  
Needed by 2 papers (not checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Stein space (rigid curves with suitable affinoid exhaustions)
- [Gabriel Dospinescu, Arthur-César Le Bras, *Revêtements du demi-plan de Drinfeld et correspondance de Langlands p-adique*, Annals of Mathematics 186 (2017), no. 2](https://annals.math.princeton.edu/2017/186-2/p01): as Stein rigid space (dense restriction maps along a countable affinoid exhaustion)

### Quasicoherent log structure

A log structure is quasicoherent if étale-locally it is associated to a map from a constant monoid P into the multiplicative structure sheaf. It is integral if its stalk monoids are cancellative, and fine if it admits finitely generated integral charts; quasicoherence alone imposes no finite-generation condition.

Built on: Log structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CrystallineCohomology §CR.5:log-algebra.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower); [CrystallineCohomology §CR.5:log-algebra.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower).  
Needed by 2 papers (not checked):

- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Quasi-coherent log structure (integral quasicoherent charts without fineness)
- [Tongmu He, *Perfectoidness via Sen theory and applications to Shimura varieties*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1060): as Fine saturated log scheme (fs log schemes: étale-locally charted by fine saturated monoids)

### Rational line bundle

Also: Q-line bundle.  
A rational line bundle is a formal rational tensor power of a line bundle, with isomorphism classes forming Pic(X)⊗Q. At the level of objects and isomorphisms, clear a common denominator by a positive tensor power; metrics or rigidifications are treated compatibly.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArakelovGeometryAndAbelianHeightsPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (same); [ArakelovGeometryAndAbelianHeights §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (narrower).  
Needed by 2 papers (not checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Rational line bundle (rational model bundles with integral restriction on U)
- [Xinyi Yuan, Shou-Wu Zhang, *On the averaged Colmez conjecture*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p04): as Rational line bundle (Pic(X) tensor Q and its groupoid via common tensor powers, with Hermitian metrics)

### Rational linear subspace

Also: lattice subspace; lattice-rational subspace; subspace defined over a subfield; rational point of the Grassmannian; X_k(Q).  
Let V be a finite-dimensional real vector space with a k-structure V_k (k⊂R a subfield, V=V_k⊗_k R), e.g. V_Q=Q^d⊂R^d or V_Q=Q·L for a lattice L spanning V. A linear subspace W⊂V is k-rational (defined over k) if it is spanned by vectors of V_k, i.e. W=(W∩V_k)⊗_k R. For k=Q and V_Q=Q·L this is equivalent to W∩L being a lattice of rank dim W in W.

Built on: Lattice in a locally compact group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [NilpotentLieHeightsAndFiltrations §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentLieHeightsAndFiltrations) (narrower); [NilpotentLieHeightsAndFiltrations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NilpotentLieHeightsAndFiltrations) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Needed by 2 papers (not checked):

- [Oded Regev, Noah Stephens-Davidowitz, *A reverse Minkowski theorem*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.1): as Lattice subspace (subspaces of span_R L spanned by vectors of a lattice L, including {0})
- [Nicolas de Saxcé, *Rational approximations to linear subspaces*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.2): as Rational subspace (Q-rational subspaces of R^d); Subspace defined over the algebraic numbers (subspaces of R^d defined over the real algebraic numbers)

### Rationally connected variety

Also: Rational connectedness.  
A variety over an algebraically closed field is rationally connected if a family of rational curves has a dominant two-point evaluation map to X times X, so a general pair of geometric points lies on one member. Over an arbitrary field the geometric condition is imposed after algebraic closure, and in positive characteristic separable rational connectedness additionally requires a separable dominant evaluation map.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [HeightsRationalPointsAndObstructions §2.20a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions); [InverseGaloisAndArithmeticFundamentalGroups §IG.4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups); [MotivesAndAlgebraicCycles §7.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles).  
Needed by 2 papers (not checked):

- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Rational connectedness (smooth proper variety in characteristic zero)
- [Zhiyu Tian, *Local-global principle and integral Tate conjecture for certain varieties*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1054): as Separably rationally connected variety (separably rationally connected: existence of a very free rational curve)

### Real-analytic Eisenstein series

Also: Nonholomorphic Eisenstein series.  
For a cofinite Fuchsian group Gamma, a cusp a and a scaling matrix sigma_a of cusp width one, the weight-zero Eisenstein series is E_a(z,s)=sum_(gamma in Gamma_a backslash Gamma) Im(sigma_a^(-1) gamma z)^s for Re(s)>1. Values elsewhere are given by meromorphic continuation; completed series multiply by the explicitly chosen gamma and L-factors. At the full modular group and cusp infinity, E(z,s)=(1/2) sum_(gcd(c,d)=1) y^s/|cz+d|^(2s).

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AnalyticNumberTheoryPartI §2.1b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartI) (narrower); [AutomorphicSpectralTheory §1.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower); [QuasiRiemannHypothesis §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuasiRiemannHypothesis) (narrower).  
Needed by 2 papers (not checked):

- [W. Duke, Ö. Imamoḡlu, Á. Tóth, *Geometric invariants for real quadratic fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p08): as Real-analytic Eisenstein series (level one; E^*(z,s)=pi^(-s) Gamma(s) zeta(2s) E(z,s))
- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Hilbert Eisenstein series (holomorphic Hilbert Eisenstein series normalized as an adelic theta genus average)

### Reduced norm

For a central simple algebra A of dimension d^2 over a field F, the reduced norm is the polynomial map Nrd:A→F whose extension to any splitting field becomes determinant on M_d. It is independent of the splitting identification and is multiplicative; its restriction to units maps A^×→F^×.

Built on: Reduced characteristic polynomial.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [IntegralHeckeAndGaloisDeterminants §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralHeckeAndGaloisDeterminants) (wider); [QuadraticFormInvariants §Layer 2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuadraticFormInvariants) (narrower).  
Needed by 2 papers (not checked):

- [Akshay Venkatesh, *Derived Hecke algebra and cohomology of arithmetic groups*, Forum of Mathematics, Pi (2019)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/BADF0B03E07822811271129A9C7BEDED): as Reduced norm (general)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Reduced norm (central simple local algebra; subgroup with unit reduced norm)

### Reduction of structure group

For a homomorphism H to G of group schemes and a G-torsor P over S, a reduction of its structure group to H is an H-torsor Q with an isomorphism Q contracted-product_H G to P. When H is a subgroup and G/H exists as a sheaf, reductions correspond to sections of the associated quotient bundle P/H.

Built on: Principal G-bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [SmoothBundlesConnections §B2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (narrower).  
Needed by 2 papers (not checked):

- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Reduction of structure group (reduction to a connected adjoint parahoric)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Reduction of structure group (G-bundles reduced to a parabolic P, with the associated Levi bundle)

### Regular scheme

A locally Noetherian scheme is regular if every local ring is regular, meaning that its Krull dimension equals the dimension of its maximal ideal modulo its square over the residue field. For a locally Noetherian adic formal scheme, require its local Noetherian affine formal charts to be regular in the corresponding formal-scheme sense, equivalently regular completed local rings at its points. Regularity of an algebraic stack is tested on smooth scheme atlases.

Built on: Adic formal scheme; Algebraic stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [StackPointsAndResidualGerbes §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (narrower); [ResolutionOfSingularitiesCharacteristicZero §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ResolutionOfSingularitiesCharacteristicZero) (narrower).  
Needed by 2 papers (not checked):

- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Regular scheme (locally Noetherian schemes and adic formal schemes, tested also on étale stack charts)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Regular scheme (locally noetherian schemes and formal schemes with regular local rings)

### Regularized theta lift

A regularized theta lift pairs an automorphic input with a theta kernel and integrates over a truncated automorphic quotient, inserting a complex convergence parameter when the ordinary integral diverges. The value is the constant Laurent coefficient at the specified parameter after analytic continuation, with truncation, measure and parameter factors fixed as part of the definition.

Built on: Siegel theta kernel.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [MetaplecticAutomorphicForms §5.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower).  
Needed by 2 papers (not checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Regularized theta lift (orthogonal theta lift, v^(−s) regulator and constant term at zero)
- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Regularized theta lift (j raised input, factor (4pi)^(−j), constant term with v^(−s) regulator)

### Relative regular semisimple point

Also: Relative regular semisimple element.  
Fix an action of an algebraic group H on a variety X over a field k. In the trivial-stabilizer convention, a point is relatively regular if its stabilizer after base change to an algebraic closure is the identity group, and relatively semisimple if its geometric H-orbit is Zariski closed; relatively regular semisimple means both. The acting group and action are part of the definition, rather than the ambient matrix group alone.

Built on: Zariski closure.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups) (narrower); [EndoscopicTransferAndUnitaryTraceComparisonPartII §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparisonPartII) (narrower).  
Needed by 2 papers (not checked):

- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Relative regular semisimple element (Adjacent unitary conjugation actions and Jacquet–Rallis symmetric and enhanced spaces over a p-adic field)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Relative regular semisimple element (trivial stabilizer and closed orbit for the semi-Lie and group Jacquet–Rallis actions of GL(V0) and U(V); unitary criterion that u,gu,…,g^{n−1}u span V)

### Resolution of singularities

A resolution of singularities of a reduced finite-type scheme X is a proper birational morphism Y→X with Y regular, taken componentwise if necessary. A strong resolution additionally is an isomorphism over the regular locus; over a perfect field a regular finite-type source is smooth.

Tau Ceti roadmaps: roadmaps define the cases these papers need. Places: [ResolutionOfSingularitiesCharacteristicZero §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ResolutionOfSingularitiesCharacteristicZero) (narrower); [NashBlowups §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups) (narrower); [NashBlowups §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NashBlowups) (narrower).  
Needed by 2 papers (checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Resolution of singularities (the chosen Kuga–Sato fiber-product resolution)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Small resolution (small resolution: regular source, fibres of dimension ≥r only over loci of codimension >2r (here P¹-fibres over codimension ≥3))

### Rigid analytic Stein space

Also: Nonarchimedean Stein space.  
In the relatively compact exhaustion convention, a rigid analytic Stein space is a separated rigid space with an admissible increasing countable affinoid exhaustion U_i, with U_i relatively compact in U_(i+1) and dense restriction maps on analytic functions. For dagger spaces use dagger affinoid exhaustions and the corresponding relatively compact completed inclusions.

Built on: Rigid analytic space; Dagger space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicSpacesPartIV §F1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIV) (same); [AdicSpacesPartIII §R3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower).  
Needed by 2 papers (not checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Stein space (strict overconvergent affinoid inclusions U_i⊂†U_(i+1))
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Stein analytic variety (interior exhaustion and dense restriction maps, including dagger spaces)

### Rigid cohomology

Rigid cohomology of a variety over a perfect field of characteristic p is the cohomology of the overconvergent de Rham complex on tubes in a suitable formal embedding over the Witt vectors, independent of the embedding. With boundary data a logarithmic variant uses forms with the prescribed logarithmic poles, and towers are treated by compatible limits in level.

Built on: Algebraic de Rham cohomology; Overconvergent modular form.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.4.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (wider); [CrystallineCohomology §CR.6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower); [CrystallineCohomology §CR.6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower).  
Needed by 2 papers (not checked):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Rigid cohomology of the Igusa tower (ordinary Igusa curves, logarithmic complexes and level limits)
- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Log rigid cohomology (logarithmic variant using log-smooth weak formal embeddings)

### Root number

For an L-function in unitary normalization, its root number is the unit-modulus constant in its completed functional equation, after the conductor power has been separated. Locally it is epsilon(1/2,V,psi)/|epsilon(1/2,V,psi)|, and globally it is the product of the compatible local constants at 1/2, independent of the global additive character; for a self-dual unitary object it is a sign.

Built on: Local epsilon factor; Automorphic L-function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicLFunctionsAndLocalFactors §AL.3.9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (wider); [ArithmeticGaloisRepresentations §Root-number product formula](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower); [HypergeometricMotives §5.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HypergeometricMotives) (narrower).  
Needed by 2 papers (not checked):

- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Root number (global cuspidal GL representation; self-dual symplectic sign)
- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as Root number (Self-dual CM Hecke L-function, sign ±1 and center s=1)

### Rubin–Stark element

Also: Rubin–Brumer–Stark element.  
For an abelian extension with depletion and smoothing data and ordered split places, the Rubin–Stark element is the exterior unit element on the specified character component whose equivariant regulator equals the corresponding leading coefficient of the equivariant L-function at zero. In the usual logarithmic construction the element first lies in a real exterior power, with rationality and Rubin-lattice membership additional assertions, and the regulator/component data are chosen so the inverse is defined. In the rational Brumer–Stark valuation variant with added split primes w_j, use lambda_j(u)=sum_(g in G) ord_(w_j)(g u) g^(-1), and require the determinant of these maps to send the element to Theta_(S,T)(0), retaining the chosen primes and their order.

Built on: Stickelberger element; Rubin lattice; Principal congruence subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [IntegralIwasawaTheory §12.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralIwasawaTheory) (narrower).  
Needed by 2 papers (not checked):

- [Samit Dasgupta, Mahesh Kakde, *On the Brumer–Stark conjecture*, Annals of Mathematics 197 (2023), no. 1](https://annals.math.princeton.edu/2023/197-1/p05): as Rubin–Brumer–Stark element (r added split primes, minus congruence units, valuation regulator inverse of Theta_(S,T)(0))
- [Samit Dasgupta, Mahesh Kakde, *Brumer–Stark units and explicit class field theory*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0039): as Brumer-Stark unit (r=1: Brumer–Stark p-unit u_p for one split prime p, with ord_G(u_p)=Θ_{S,T})

### Satake category

For a reductive group and an affine Grassmannian, the Satake category consists of positive-loop-equivariant middle-perverse coefficient complexes with bounded Schubert support, with coefficient-flatness imposed when tensor products are to remain perverse. In a relative or diamond setting require universal local acyclicity over the base; the monoidal product is convolution through the twisted product Grassmannian, and fusion supplies the symmetric constraint with its chosen normalization.

Built on: de Rham affine Grassmannian; Loop group; Relative perverse sheaf; Convolution of sheaves; Fusion product; Universally locally acyclic complex.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GeometricSatakeAndFusion §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (same); [GlobalShtukasAndFunctionFieldLanglands §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [GeometricSatakeAndFusion §4.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower).  
Needed by 2 papers (not checked):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Satake category (B_dR local Hecke stack, bounded Schubert support, torsion-flat ULA coefficients)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Satake category (L⁺G-equivariant perverse sheaves with k or O coefficients)

### Selmer complex

For a global Galois representation V unramified outside a finite set S and maps of local-condition complexes U_v^+→C^•(G_v,V), the Selmer complex is Cone(C^•(G_(F,S),V)⊕⊕_(v∈S)U_v^+→⊕_(v∈S)C^•(G_v,V))[−1]. The arrow is restriction minus the local-condition maps; its cohomology gives extended Selmer groups, with any archimedean modifications and topological coefficient formalism specified as part of the data.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SelmerIwasawaCohomology §2.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SelmerIwasawaCohomology) (same); [NoncommutativeAndEquivariantIwasawa §7.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (narrower); [HeegnerPointEulerSystems §8.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegnerPointEulerSystems) (narrower); [PadicFamilies §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (narrower).  
Needed by 2 papers (not checked):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Selmer complex (local finite/Panchishkin conditions and universal-character coefficient deformation)
- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Selmer complex (ordinary plus complexes at p and zero complexes elsewhere; extended degrees one and two)

### Semiorthogonal decomposition

A finite ordered collection of full stable subcategories C_1,...,C_n is a semiorthogonal decomposition of C if Hom(C_j,C_i) vanishes for j>i in every degree and every object has a finite filtration by exact triangles with pieces in the C_i. For an infinite stratification the analogous assertion must specify compatible decompositions or recollements on an exhaustion, together with a support or convergence condition.

Built on: Stable infinity-category.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [VStackSheavesAndLisseCategories §VS4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories); [VStackSheavesAndLisseCategories §VS3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories); [RefinedTraceMethods §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods).  
Needed by 2 papers (not checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Semiorthogonal decomposition (iterated open/closed recollement along quasi-compact opens for an infinite stratification)
- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as Semiorthogonal decomposition (two-term semiorthogonal and orthogonal decompositions)

### Semisimple element of an algebraic group

Also: Semisimple element.  
An element of a linear algebraic group is semisimple if its image in a faithful finite-dimensional representation becomes diagonalizable over an algebraic closure. This is independent of the faithful representation; the semisimple part of an element is its commuting semisimple factor in multiplicative Jordan decomposition.

Built on: Algebraic representation.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ReductiveGroups §Layer 4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups); [ArithmeticGaloisRepresentations §1.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations); [EndoscopicTransferAndUnitaryTraceComparison §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison).  
Needed by 2 papers (not checked):

- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Semisimple element (semisimple parts defining the conjugation quotient)
- [Hiraku Atobe, Masao Oi, Seidai Yasuda, *Local newforms for generic representations of unramified odd unitary groups and the Fundamental Lemma*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0057): as Semisimple twisted element (elements δ⋊θ of the non-identity component of G⋊⟨θ⟩)

### Semisimple L-parameter

A Weil L-parameter is semisimple in the complete-reducibility sense if whenever its image lies in a parabolic of the L-group that surjects to the Weil group, it lies in a Levi subgroup of that parabolic. Over algebraically closed coefficients in the usual parameter setting this is the closed dual-group-orbit condition; it does not assert only semisimplicity of a Frobenius matrix.

Built on: Local Langlands parameter; Parabolic subgroup; Levi quotient.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LanglandsParameterStacks §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (same); [ArithmeticGaloisRepresentations §Complete reducibility and closed tuples](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower); [LanglandsParameterStacks §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (wider).  
Needed by 2 papers (not checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Semisimple L-parameter (semisimple continuous Weil parameters in the Fargues–Scholze convention)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Complete reducibility (complete reducibility of a subgroup of the dual group or disconnected L-group; l-adic and modular coefficients)
