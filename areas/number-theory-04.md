# Number theory: definitions 301 to 400 of 2013

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Congruence subgroup

For an integral model G over an arithmetic ring R, a congruence subgroup of G(R) is a subgroup containing the kernel of reduction modulo some nonzero ideal I. Specifying a subgroup of G(R/I) gives its inverse-image congruence subgroup; Γ₁(I) for GL₂ imposes lower-left entry zero and lower-right entry one modulo I.

Built on: Principal congruence subgroup.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [AdelicAlgebraicGroups §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower); [HilbertModularForms §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularForms) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.3.3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [ModularCurvesPartII §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurvesPartII) (narrower).  
Status of the work: planned for AdelicAlgebraicGroups, after §1.5.  
Needed by 4 papers (not checked):

- [George Boxer, Frank Calegari, Toby Gee, James Newton and Jack A. Thorne, *The Ramanujan and Sato–Tate Conjectures for Bianchi modular forms*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Congruence subgroup (GL₂ Γ₁(n), its adelic K₁(n), and full-level SL₂(O_F))
- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Congruence subgroup (SL₂ over a totally real ring of integers)
- [James Rickards, Katherine E. Stange, *Reciprocity obstructions in semigroup orbits in SL(2,Z)*, Duke Mathematical Journal 174 (2025), no. 15](https://doi.org/10.1215/00127094-2025-0017): as Profinite congruence subgroup (Γ_1(4)(Ẑ)⊂SL_2(Ẑ): diagonal ≡1 and lower-left ≡0 mod 4, with the profinite topology)
- [Radu Toma, *The sup-norm problem for newforms of large level on \(\operatorname{PGL}(n)\)*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01409-5): as Hecke congruence subgroup (Hecke congruence subgroup Γ0(N)⊂SL_n(Z): last row ≡(0,…,0,*) mod N); Newvector subgroup (local K_1(p^m) and K_0(p^m) in GL_n(Z_p), last-row convention)

### Constant term of an automorphic function

Also: Parabolic constant term; Constant term.  
For a reductive group G over a global field and a rational parabolic P=MN, the constant term of f along P is f_P(g)=integral_(N(F)\N(A_F)) f(ng) dn. Normalize this unipotent quotient to have volume one; no modulus factor is included in this convention.

Built on: Adelic quotient.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ArithmeticLocallySymmetricSpaces §ALS.F.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower); [AutomorphicFormsOnReductiveGroups §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (same); [FunctionFieldArithmetic §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionFieldArithmetic) (narrower); [AutomorphicSpectralTheory §0.51](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Status of the work: planned for AutomorphicFormsOnReductiveGroups, after §4.3.  
Needed by 4 papers (not checked):

- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Constant term (parabolic P=MN)
- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Constant term (smooth adelic automorphic functions)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Constant term of an automorphic form (integration along a rational parabolic unipotent radical)
- [Joseph Bernstein, Erez Lapid, *On the meromorphic continuation of Eisenstein series*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1020): as Constant term (C_{P,Q} for standard Q⊆P on smooth functions on X_P, volume-one quotient; zero if Q⊄P)

### Convolution

For a locally compact group with left Haar measure, convolution is (f*g)(x)=∫f(y)g(y⁻¹x)dy whenever the integral exists. On a unimodular group this also equals ∫f(xh⁻¹)g(h)dh, the convention used by the input.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SpecialFunctionsGroupModels §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsGroupModels) (same); [AlmostPeriodicityAndBohrSets §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlmostPeriodicityAndBohrSets) (narrower); [SmoothRepresentationsOfLocalGroups §SR.1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower); [ExcursionOperatorsAndSpectralActionPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExcursionOperatorsAndSpectralActionPartII) (narrower).  
Status of the work: defined in SpecialFunctionsGroupModels §5.1.  
Needed by 4 papers (checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Convolution (Haar convolution on unimodular reductive groups)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Convolution (locally constant test functions, distributions, and transpose action)
- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Hecke module convolution (Hecke algebra action on functions on a group space by convolution)
- [Hongjie Yu, *Comptage des systèmes locaux ℓ-adiques sur une courbe*, Annals of Mathematics 197 (2023), no. 2](https://annals.math.princeton.edu/2023/197-2/p01): as Convolution (Haar convolution and compatible right action)

### Coset of an abelian subvariety

Also: Translate of an abelian subvariety; Torsion coset.  
For an abelian subvariety B of A and a point a over a specified extension field, a coset is the translate a+B. It is a torsion coset if it has a representative a that is torsion, equivalently if it contains a torsion point over that field; B=0 is allowed unless positive dimension is explicitly required.

Built on: Abelian subvariety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeightsRationalPointsAndObstructions §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (same).  
Needed by 4 papers (not checked):

- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Coset (arbitrary translates, including points)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Torsion coset (translates by torsion points)
- [Junyi Xie, Xinyi Yuan, *Geometric Bogomolov conjecture in arbitrary characteristics*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/229-2): as Torsion subvariety (torsion cosets over an algebraic closure)
- [Niki Myrto Mavraki, Harry Schmidt, *On the dynamical Bogomolov conjecture for families of split rational maps*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0041): as Algebraic coset (translates a+H of closed algebraic subgroups H of G_f×G_g with G_f,G_g∈{G_m, elliptic curves}; one-dimensional image)

### Degree of a vector bundle

On a curve equipped with its divisor-degree homomorphism Pic(X)→Z, the degree of a vector bundle E is the degree of its determinant line bundle det E. For a proper curve over k this degree sends a closed point to its residue degree over k; on the Fargues–Fontaine curve it is normalized by deg O(1)=1 and Pic(X)≅Z.

Built on: Fargues–Fontaine curve.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [VectorBundlesAndIsocrystals §Rank, determinant degree and rational slope](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (narrower); [VectorBundlesAndIsocrystals §Picard group of the geometric curve](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 4 papers (not checked):

- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Degree of a vector bundle (determinant degree on the algebraic Fargues–Fontaine curve)
- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as Degree of a vector bundle (weighted divisor degree on a complete curve)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Degree of a vector bundle (Fargues–Fontaine geometric fibers, deg O(1)=1)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Degree of a line bundle (line bundles on the Fargues–Fontaine curve, deg O(1)=1)

### Determinant of a coefficient object

For a locally free coefficient object E of rank r, its determinant is the rank-one object ∧^r E, with the induced connection, descent and Frobenius structures whenever present. The rank is the local coefficient-module rank, and the determinant has finite order if some positive tensor power is isomorphic to the tensor unit.

Built on: Overconvergent isocrystal.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ArithmeticGaloisRepresentations §The determinant character](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower); [PadicMeasuresIwasawaAlgebras §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicMeasuresIwasawaAlgebras) (narrower); [AlgebraicVectorBundles §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicVectorBundles) (narrower); [PadicDifferentialEquationsAndRigidCohomology §RD.1.40](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower).  
Status of the work: planned for PadicDifferentialEquationsAndRigidCohomology, after §RD.3.25.  
Needed by 4 papers (checked):

- [Tomoyuki Abe, *Langlands correspondence for isocrystals and the existence of crystalline companions for curves*, Journal of the American Mathematical Society (2018)](https://www.ams.org/jams/2018-31-04/S0894-0347-2018-00898-7/): as Rank and determinant of an isocrystal (overconvergent isocrystals over specified coefficient fields)
- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Determinant of a coherent sheaf (torsion-free coherent sheaves on smooth surfaces and alternating determinants of locally free resolutions)
- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as Determinant (vector bundles, flat bundles, local systems and Frobenius isocrystals)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Determinant of a perfect complex (perfect complexes; alternating tensor of determinant lines)

### Differential form

A differential p-form on a smooth manifold is a section of the pth exterior power of its cotangent bundle, with real or complex coefficients as specified. On a complex manifold forms decompose into bidegrees, and a holomorphic p-form is a holomorphic section of the holomorphic cotangent exterior power.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AdicSpacesPartIII §R3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower); [AdicSpacesPartIV §F1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIV) (narrower); [AdicSpacesPartII §R0.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 4 papers (checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Differential form (smooth complex-valued forms and (p,q)-forms)
- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Differential form (holomorphic forms, including nondegenerate holomorphic two-forms)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Analytic differential form (continuous analytic and overconvergent forms with their global-section topology)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Complex differential form (smooth complex-valued forms and their (p,q)-decomposition)

### Discrete automorphic spectrum

Also: Square-integrable automorphic spectrum.  
The discrete automorphic spectrum is the Hilbert direct sum of all irreducible closed invariant subrepresentations of the automorphic L² space, counted with their multiplicities. Its smooth representation consists of smooth vectors in that sum, with a unitary central character and central quotient specified when necessary; rational or integral structures require additional data.

Built on: Automorphic L² space; Smooth vector.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AutomorphicSpectralTheory §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Status of the work: planned for AutomorphicSpectralTheory, after §4.4.  
Needed by 4 papers (not checked):

- [Dan Ciubotaru, Michael Harris, *On the generalized Ramanujan and Arthur conjectures over function fields*, Annals of Mathematics 204 (2026), no. 2](https://annals.math.princeton.edu/2026/204-2/p03): as Discrete automorphic spectrum (smooth vectors in discrete L² for semisimple groups over function fields)
- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Automorphic discrete spectrum (genuine metaplectic spectrum, and SO or GL with central quotient)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Discrete automorphic spectrum (quotient using G(A)^1)
- [Edgar Assing, Valentin Blomer, *The density conjecture for principal congruence subgroups*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0040): as Discrete automorphic spectrum of a Levi subgroup (standard Levi M of GL_n, discrete part of L^2(Z_M^+ M(Q)\M(A)))

### Divisorial valuation

Also: Prime-divisor valuation; Prime divisor over a variety; Divisor over X.  
For an integral function field F with a specified class of normal proper models over a base, a divisorial valuation is the normalized discrete valuation ord_D at a codimension-one point D of one of those models. Two model points defining the same valuation give one valuation, and the class of models determines whether both horizontal and vertical divisors are included.

Built on: Arithmetic model.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [LogCalabiYauPairs §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower); [IntegralClosureOfIdealsAndReductionsPartII §12.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralClosureOfIdealsAndReductionsPartII) (narrower).  
Status of the work: defined in LogCalabiYauPairs §2.2.  
Needed by 4 papers (not checked):

- [Philippe Gille, Raman Parimala, *A local-global principle for twisted flag varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Divisorial valuation (all normal proper models of a curve over a complete DVR, horizontal and vertical divisors)
- [Yusuke Nakamura, Kohsuke Shibata, *A counterexample to the PIA conjecture for minimal log discrepancies*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0057): as Prime divisor over a variety (normal varieties, divisors identified by their normalized divisorial valuations)
- [Lukas Braun, Daniel Greb, Kevin Langlois, Joaquín Moraga, *Reductive quotients of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01280-2): as Prime divisor over a variety (prime divisors on normal projective birational models, identified by valuations; centre c_X(E))
- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Divisorial valuation (divisorial valuations c·ord_E (c>0) of prime divisors on normal proper birational models)

### Drinfeld tower

For a p-adic field F and the division algebra D/F of invariant 1/n, begin with the formal moduli of special formal O_D-modules, of dimension n and O_F-height n², equipped with a quasi-isogeny from a fixed framing object; the tower over its analytic generic fibre is given by compatible finite O_D-linear torsion-frame covers. Quasi-isogeny height decomposes this tower into open-and-closed pieces, but higher-level geometric connected components can refine the height decomposition. For n=2 the height-zero level-zero space is the Drinfeld upper half-plane after the usual unramified base extension, and the level covers trivialize the corresponding finite quotients of its Tate local system.

Built on: Adic generic fiber; Drinfeld upper half-space; Special formal O_D-module; Tate module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §12.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison); [ProetaleCohomologyOfPAdicCurvesAndTowers §Layer 7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProetaleCohomologyOfPAdicCurvesAndTowers) (narrower).  
Status of the work: defined in EndoscopicTransferAndUnitaryTraceComparison §12.4.  
Needed by 4 papers (checked and corrected):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Drinfeld tower and height-zero component (height-zero component for the quaternion division algebra over Q_p)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Drinfeld tower (quaternionic tower at full uniformizer-power level, with GL₂, D× and Weil actions)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Drinfeld tower (quaternionic tower at full uniformizer-power level, with GL₂, D× and Weil actions)
- [Gabriel Dospinescu, Arthur-César Le Bras, *Revêtements du demi-plan de Drinfeld et correspondance de Langlands p-adique*, Annals of Mathematics 186 (2017), no. 2](https://annals.math.princeton.edu/2017/186-2/p01): as Drinfeld tower (quaternionic tower over Q_p; p^n=uniformizer_D^(2n) level)

### Décalage functor

Also: Lη functor.  
For a nonzerodivisor d and a d-torsion-free representative complex (K,∂), define (η_dK)^i={x∈d^iK^i:∂x∈d^{i+1}K^{i+1}} inside K[1/d]. The inherited differential gives Lη_d on the derived category, and the local constructions glue for an invertible ideal I.

Built on: Derived category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [AInfCohomology §AI.1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (same); [AInfCohomology §AI.1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower); [AInfCohomology §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower).  
Status of the work: defined in AInfCohomology §AI.1.2.  
Needed by 4 papers (checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Décalage functor (invertible ideals and derived complexes)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Décalage functor (Lη_f on complexes and sheaves)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Décalage functor (Lη_f on complexes for a non-zero-divisor; f=μ)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Décalage functor (nonzerodivisor décalage L eta_f)

### Endoscopic datum

In the ordinary extension-form convention, an endoscopic datum consists of a quasi-split connected reductive H, a semisimple s in Ghat, a split topological extension Hcal of W_F by Hhat inducing the outer action prescribed by H, and a continuous embedding Hcal into the L-group of G over W_F, algebraic on Hhat and identifying it with Cent(s,Ghat)^0; the resulting central cocycle is required to have trivial class. Isomorphism identifies the embedded extensions by Ghat-conjugation and identifies s only modulo Z(Ghat). A refined datum additionally specifies the central covering group and a compatible lift of s, retaining the refinement in its equivalence relation.

Built on: Langlands dual group; L-group; Quasi-split reductive group; Refined parameter centralizer.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §1.4 Endoscopic data, twisted endoscopic data and their isomorphisms](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison).  
Status of the work: planned for EndoscopicTransferAndUnitaryTraceComparison, after §1.4.  
Needed by 4 papers (checked and corrected):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Endoscopic datum (parameter-induced datum and its refined lift sdot)
- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Endoscopic datum (untwisted extension-form datum with central equivalence)
- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Elliptic endoscopic datum (elliptic unitary datum U(a) times U(b), with ordered blocks)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Endoscopic group (quasi-split endoscopic groups for unitary groups)

### Endoscopic matching

For an endoscopic datum, strongly regular rational elements h in H and g in G match if an admissible identification of their centralizer tori sends h to g. Admissibility is the conjugacy class of torus identifications dual to the embedding of Hhat in Ghat, so it remembers the endoscopic root embedding; for a z-pair first project h_1 to H.

Built on: Endoscopic datum; Regular semisimple element; Maximal torus; Langlands dual group; z-pair.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §1.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (wider); [EndoscopicTransferAndUnitaryTraceComparisonPartII §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparisonPartII) (narrower).  
Needed by 4 papers (not checked):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Endoscopic matching (strongly regular elements of H_1 and G, via the image in H)
- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Admissible torus isomorphism (admissible torus maps, z-pairs and strongly regular group elements)
- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Matching regular orbit (unitary Lie-algebra block matching and its relative contraction)
- [Hiraku Atobe, Masao Oi, Seidai Yasuda, *Local newforms for generic representations of unramified odd unitary groups and the Fundamental Lemma*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0057): as Norm correspondence (base-change norm: γ∈U_N matches δ⋊θ when γ is geometrically conjugate to δθ(δ))

### Endoscopic transfer factor

For an endoscopic datum and matching strongly regular elements, the Langlands–Shelstad transfer factor is the scalar formed from the splitting-invariant pairing, the root factors supplied by a-data and chi-data, the torus-cohomology pairing and the square root of the ratio of Weyl discriminants. A Whittaker datum fixes the absolute normalization through the associated local epsilon factor, and for a rigid inner form the factor is corrected by pairing its rigid invariant with the refined endoscopic element. The factor is zero for nonmatching pairs; choices of reciprocity, geometric versus arithmetic normalization and the direction of transfer must be fixed together.

Built on: Endoscopic datum; Endoscopic matching; Whittaker datum; Rigid inner twist; a-data; chi-data; Tate–Nakayama pairing; Local epsilon factor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §2.5 The Langlands–Shelstad transfer factor](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §2.12 The transfer factor for unitary Lie algebras](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Status of the work: planned for EndoscopicTransferAndUnitaryTraceComparison, after §2.5.  
Needed by 4 papers (in doubt):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Endoscopic transfer factor (Whittaker- and rigid-inner-twist-normalized Langlands–Shelstad factor)
- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Absolute transfer factor (absolute factors with scalar normalization and rigid-inner-twist transport); Whittaker-normalized transfer factor (Whittaker-normalized Delta-prime and positive rigid-pairing exponent)
- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Endoscopic transfer factor (unitary Lie-algebra factor eta(D)|D| times kappa(inv), and relative pullback)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Transfer factor (normalized unitary transfer factors on matching strongly regular classes)

### Equidistribution

Also: Equidistributed sequence; Uniformly distributed sequence.  
Let x_i lie in a space X with probability measure μ, and let finite sets I_T exhaust the index set with sizes tending to infinity. The family is equidistributed with respect to μ along I_T if |I_T|⁻¹Σ_{i∈I_T}f(x_i) tends to ∫f dμ for every bounded continuous test function; for conjugacy classes of a compact group it suffices to use continuous class functions.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [ProbabilisticAndMetricNumberTheory §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProbabilisticAndMetricNumberTheory) (narrower); [SatoTateGroups §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SatoTateGroups) (narrower); [SatoTateGroups §10.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SatoTateGroups) (narrower); [SatoTateGroups §10.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SatoTateGroups) (narrower).  
Status of the work: defined in ProbabilisticAndMetricNumberTheory §2.1.  
Needed by 4 papers (not checked):

- [Patrick B. Allen, Frank Calegari, Ana Caraiani, Toby Gee, David Helm, Bao V. Le Hung, James Newton, Peter Scholze, Richard Taylor, Jack A. Thorne, *Potential automorphy over CM fields*, Annals of Mathematics 197 (2023), no. 3](https://annals.math.princeton.edu/2023/197-3/p02): as Equidistribution by prime norm (good prime ideals ordered by residue norm, on [−1,1])
- [George Boxer, Frank Calegari, Toby Gee, James Newton and Jack A. Thorne, *The Ramanujan and Sato–Tate Conjectures for Bianchi modular forms*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Equidistribution (prime-indexed conjugacy classes, tested by continuous class functions)
- [Frank Calegari, David Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Inventiones Mathematicae (2018)](https://math.uchicago.edu/~fcale/research.html): as Sato–Tate property (Normalized elliptic Frobenius traces with the appropriate CM or non-CM Sato–Tate measure)
- [Adam Kanigowski, Mariusz Lemańczyk, Maksym Radziwiłł, *Prime number theorem for analytic skew products*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.2): as Equidistribution (𝕋 or 𝕋² with Haar measure; orbits along the primes)

### Essentially self-dual automorphic representation

Also: Essentially self-dual representation.  
An automorphic representation π is essentially self-dual if π≅π∨⊗χ for a Hecke character χ. In the RAESDC convention it is additionally regular algebraic and cuspidal, χ is algebraic, and χ_v(−1) is independent of the real place v.

Built on: Contragredient representation; Regular algebraic automorphic representation.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [AutomorphicGaloisRepresentationsPartII §AG2.0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicGaloisRepresentationsPartII) (same); [PotentialAutomorphyInfrastructurePartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialAutomorphyInfrastructurePartII) (narrower).  
Status of the work: defined in AutomorphicGaloisRepresentationsPartII §AG2.0.3.  
Needed by 4 papers (not checked):

- [James Newton, Jack A. Thorne, *Symmetric power functoriality for Hilbert modular forms*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.4): as Essentially self-dual representation (regular algebraic cuspidal GL_n over totally real fields)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Essentially self-dual automorphic representation (RAESDC pair with pi-dual = pi tensor chi; chi is inverse to canonical multiplier convention)
- [Kojiro Matsumoto, *On the potential automorphy and the local-global compatibility for the monodromy operators at p≠l over CM fields*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0079): as Essentially self-dual automorphic representation (π≅π^∨⊗(χ∘N_{F/F+}∘det) over a CM field, χ algebraic of F+ with χ_v(−1) independent of v)
- [George Boxer, Frank Calegari, Toby Gee, *Cuspidal cohomology classes for GL_{h}(𝐙)*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1050): as Self-dual representation (χ trivial: π≅π^∨ for cuspidal GL_n over Q)

### Essentially square-integrable representation

Also: Essentially discrete series representation.  
An irreducible unitary representation of a reductive local group is square-integrable modulo the center if its matrix coefficients have square-integrable absolute values on the quotient by the center, with its Haar measure. An irreducible admissible representation is essentially square-integrable if twisting by a character makes it unitary and square-integrable modulo the center; for noncomplex characteristic-zero coefficients use a specified comparison with complex coefficients.

Built on: Admissible representation; Matrix coefficient; Central character.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AutomorphicFormsOnReductiveGroups §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.3.3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [SmoothRepresentationsOfLocalGroups §SR.3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Status of the work: planned for SmoothRepresentationsOfLocalGroups, after §SR.3.3.  
Needed by 4 papers (checked):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Essentially square-integrable representation (essentially square-integrable smooth representation over Qbar_ell, interpreted via complex coefficients)
- [Atsushi Ichino, Kartik Prasanna, *Hodge classes and the Jacquet–Langlands correspondence*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Discrete series representation (unitary discrete series modulo the center, at local places)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Discrete series representation (unitary real discrete series, holomorphic member of U(r,r) with lowest K-type κ^r)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Essentially square-integrable representation (real GL_2 discrete series up to twist, allowing mixed parity)

### Fargues–Fontaine bundle of a filtered Frobenius module

Also: Vector bundle associated to a filtered Frobenius module.  
For a finite-dimensional Frobenius–monodromy module, form its Frobenius-descended vector bundle on the Fargues–Fontaine curve away from the untilt point, using N-horizontal semistable periods. A full B_dR^+-lattice in the B_dR realization specifies its modification at that point: glue the outside bundle to the lattice along the punctured formal neighborhood.

Built on: Fargues–Fontaine curve; Filtered Frobenius–monodromy module; Semistable period ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CstConjectureForDaggerVarieties §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CstConjectureForDaggerVarieties) (same); [CstConjectureForDaggerVarieties §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CstConjectureForDaggerVarieties) (same); [VectorBundlesAndIsocrystals §The exact tensor isocrystal-to-bundle functor](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (narrower); [AdmissiblePairsAndPadicHodgeStructures §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdmissiblePairsAndPadicHodgeStructures) (narrower).  
Needed by 4 papers (not checked):

- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Vector bundle associated to a filtered Frobenius module (bundle E(M,M_dR^+) attached to a finite-rank period pair)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Isocrystal bundle (unfiltered G-isocrystal bundle E_b by Frobenius descent)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Isocrystal vector bundle (unfiltered isocrystal vector bundle; representationwise G-version)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Bundle associated to an isocrystal (unfiltered G-bundle E_b from b∈G(breve F) by Frobenius descent)

### Finite vector

Also: K-finite vector; Compact-finite vector; Z-finite vector.  
For a group or algebra acting linearly on V, a vector is finite if the subspace generated by its orbit, or cyclic algebra module, is finite dimensional. In particular K-finite means dim span(Kv)<infinity, whereas Z-finite refers to the cyclic module for the center of an enveloping algebra; the acting object must always be specified.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [CompactGroupsPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/CompactGroupsPartII); [NoncompactQuantumSymmetry §Layer 3: M0 — Smooth vectors, compact types and semisimple representation bridges](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncompactQuantumSymmetry) (narrower).  
Status of the work: defined in CompactGroupsPartII §2.1.  
Needed by 4 papers (checked):

- [George Boxer, Frank Calegari, Toby Gee, *Cuspidal cohomology classes for GL_n(Z)*, Journal of the American Mathematical Society (2025)](https://math.uchicago.edu/~fcale/research.html): as Compact-finite vector (K=O(n) compact-finite vectors)
- [Gaëtan Chenevier, Olivier Taïbi, *Discrete series multiplicities for classical groups over Z and level 1 algebraic cusp forms*, Publications Mathématiques de l'IHÉS (2020)](https://pmihes.centre-mersenne.org/volume/PMIHES_2020__131_/): as Finite vector (K-finite and Z(U(g))-finite automorphic vectors)
- [Weibo Fu, *Sharp bounds for multiplicities of Bianchi modular forms*, Annals of Mathematics 200 (2024), no. 1](https://annals.math.princeton.edu/2024/200-1/p03): as K-finite vector (K∞-finite vectors); Z-finite vector (finite under the center of the archimedean enveloping algebra)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Finite vector (maximal compact and enveloping-algebra center actions)

### Fontaine integral period ring

Also: A_inf; Period sheaf A_inf; Fontaine period ring A_inf.  
For an integral perfectoid ring R with tilt R^flat=lim_(x↦x^p) R/p, set A_inf(R)=W(R^flat), with Witt Frobenius and the Fontaine map theta(sum p^i[x_i])=sum p^i x_i^sharp. On a perfectoid or pro-étale analytic site apply this construction to the completed integral structure sheaf, with its natural functorial actions.

Built on: Pro-étale site; Perfectoid space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [AInfCohomology §AI.3.1 Integral period sheaves](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower); [AInfCohomology §Conventions; AI.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology).  
Status of the work: defined in AInfCohomology (Conventions).  
Needed by 4 papers (checked):

- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Period sheaf A_inf (pro-étale sheaf A_inf of a generic fiber)
- [Gebhard Böckle, Ashwin Iyengar, Vytautas Paškūnas, *On local Galois deformation rings*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Fontaine integral period ring (A_inf=W(O_Cp^flat) with Fontaine map)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Fontaine period ring A_inf (weak (p,μ)-adic topology for a cyclotomic μ)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Fontaine ring (W(O_Cp^flat), with Fontaine θ and the compatible-root cyclotomic period)

### Fourier coefficient along a unipotent subgroup

Also: Unipotent Fourier coefficient; Siegel Fourier coefficient.  
For an automorphic function f on G(A_F), a unipotent subgroup N over F and a unitary character psi of N(F) backslash N(A_F), its psi-Fourier coefficient is integral_(N(F) backslash N(A_F)) f(ng) psi(n)^(-1) dn. The Haar measure and the sign of the additive pairing defining psi are fixed as part of the convention; meromorphic families are treated by continuation when necessary.

Built on: Automorphic form; Automorphic additive character; Adelic point group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [TwistedAutomorphicDescents §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TwistedAutomorphicDescents) (same); [AutomorphicFormsOnReductiveGroups §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower); [FunctionFieldArithmetic §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionFieldArithmetic) (narrower); [SiegelWeilAndRallisFormulasOnUnitaryGroups §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/SiegelWeilAndRallisFormulasOnUnitaryGroups) (narrower).  
Status of the work: planned for AutomorphicFormsOnReductiveGroups, after §4.3.  
Needed by 4 papers (not checked):

- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Siegel Fourier coefficient (Siegel coefficient for Hermitian parameter T, character psi_0(Res Tr(Tb)), quotient volume one)
- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Hermitian Fourier coefficient (Siegel-unipotent coefficient indexed by a hermitian matrix; negative Fourier sign)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Constant term (constant term: trivial character on the parabolic unipotent radical)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Fourier coefficient of a Siegel Eisenstein series (T-th Fourier coefficient (T∈Herm_m(Q)) of the Hermitian Siegel Eisenstein series, classical integral over Herm_m(Z)\Herm_m(R) with Euclidean measure and factor 2^{m(m−1)/2}|Δ|^{−m(m−1)/4})

### Fourier expansion at a cusp

Also: q-expansion; Fourier expansion; Fourier expansion of a modular form.  
For a function periodic under a translation lattice Λ, its Fourier expansion is the expansion in the characters of the dual lattice, using e(t)=exp(2πit). For holomorphic functions at a modular cusp this is a Laurent or power series in q=exp(2πiτ/w), where w is the cusp width; over a totally real field use e(Tr_(F/Q)(mτ)) with m in the trace-dual lattice or the coset specified by the multiplier. Coefficient integrality requires a fixed coefficient lattice or basis.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [HilbertModularForms §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularForms) (narrower); [MaassForms §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MaassForms) (narrower); [QSeriesPartitionsAndMockModularForms §8.4a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QSeriesPartitionsAndMockModularForms) (narrower).  
Status of the work: planned for HilbertModularForms, after §2.1.  
Needed by 4 papers (not checked):

- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Fourier expansion (scalar modular and discriminant-module-valued Hilbert expansions)
- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Fourier expansion (Weil-representation components and harmonic holomorphic/nonholomorphic decomposition)
- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Fourier expansion (unitary Siegel Fourier expansion indexed by Hermitian matrices, with Tamagawa volume one)
- [Alexandru Pascadi, *Large sieve inequalities for exceptional Maass forms and the greatest prime factor of $n^2+1$*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10025): as Fourier coefficient of a Maass cusp form at a cusp (Fourier–Whittaker expansion u(σ_a z)=y^{1/2}Σ_{n≠0}ρ_a(n)K_{iκ}(2π|n|y)e(nx), Deshouillers–Iwaniec normalization)

### Fundamental character of tame inertia

Also: Fundamental character; Serre fundamental character; Fundamental character of inertia.  
Let K have residue field F_q and choose a uniformizer π and a (q^m−1)st root α of π in a separable closure. The reduction of g(α)/α for g∈I_K, followed by a chosen embedding of F_(q^m), is a fundamental character of niveau m relative to F_q. These characters kill wild inertia; choosing another residue embedding Frobenius-conjugates the character, and the characteristic-zero version is its Teichmüller lift.

Built on: Inertia subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [PadicLocalLanglandsForGL2Qp §0.3 Coefficient-linear duality and the residual ramification dictionary](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (same).  
Status of the work: defined in PadicLocalLanglandsForGL2Qp §0.3.  
Needed by 4 papers (checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Fundamental character (unramified K of residue degree f, higher niveaux and Teichmüller lifts)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (II)*, Inventiones mathematicae 178 (2009), 505–586](https://www.math.ucla.edu/~shekhar/papers/proofs.pdf): as Fundamental character (K=Q_q, levels one and two, with Teichmuller lifts transported to other coefficient fields)
- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Fundamental character (unramified local extensions and residue embeddings; geometric reciprocity)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Fundamental character (unramified K/Q_p; specified residue embeddings and Teichmuller lifts)

### Generalized Riemann hypothesis

Also: GRH.  
For a specified class of L-functions with unitary functional-equation center 1/2, the generalized Riemann hypothesis asserts that every nontrivial zero has real part 1/2. For meromorphic completed functions, specify zeros after gamma-trivial zeros have been canceled by completion and distinguish zeros from poles; the class of L-functions is part of the hypothesis.

Built on: Automorphic L-function; Rankin–Selberg L-function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RiemannHypothesisStatementsAndConsequences §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/RiemannHypothesisStatementsAndConsequences) (same); [LocalFactorsOfTwistsAndTypes §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/LocalFactorsOfTwistsAndTypes) (narrower); [LocalFactorsOfTwistsAndTypes §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/LocalFactorsOfTwistsAndTypes) (narrower); [ZerosOfLFunctions §Layer 9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZerosOfLFunctions) (narrower).  
Needed by 4 papers (not checked):

- [Gaëtan Chenevier, Olivier Taïbi, *Discrete series multiplicities for classical groups over Z and level 1 algebraic cusp forms*, Publications Mathématiques de l'IHÉS (2020)](https://pmihes.centre-mersenne.org/volume/PMIHES_2020__131_/): as Generalized Riemann hypothesis (completed Rankin–Selberg functions of all level-one algebraic cuspidal PGL pairs)
- [Alexander Dunn, Maksym Radziwiłł, *Bias in cubic Gauss sums: Patterson’s conjecture*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.3): as Generalized Riemann Hypothesis for Hecke L-functions (the class of Hecke L-functions of unitary Größencharaktere of K=Q(ω); zeros in the strip 0<Re s<1)
- [Miguel N. Walsh, *Stability under scaling in the local phases of multiplicative functions*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01343-y): as Generalized Riemann hypothesis (primitive Dirichlet L-functions)
- [Radu Toma, *The sup-norm problem for newforms of large level on \(\operatorname{PGL}(n)\)*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01409-5): as Grand Riemann hypothesis (Rankin–Selberg L(s,π×π̃) for cuspidal GL_n(A_Q) representations, zeros in 0<Re s<1)

### Global G-shtuka

Also: Global shtuka.  
Let S be an F_q-scheme and let σ_S be its q-power absolute Frobenius. A global G-shtuka with ordered legs x_i:S→C consists of G-torsors E_0,…,E_r on C×_(F_q)S, isomorphisms E_(i−1)≅E_i off the graph of x_i, and an isomorphism E_r≅(id_C×σ_S)^*E_0. Bounds, levels, Hermitian structures and any terminal boundary twist are separate specified data.

Built on: Principal G-bundle; Modification of a principal bundle; Hermitian form on a vector bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GlobalShtukasAndFunctionFieldLanglands §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (same); [GlobalShtukasAndFunctionFieldLanglands §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.3.10.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower).  
Status of the work: being added to GlobalShtukasAndFunctionFieldLanglands (§2.4a) in [pull request #6292](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6292) (open).  
Needed by 4 papers (checked and corrected):

- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Hermitian shtuka (unitary/Hermitian shtukas, with paired elementary modifications and omega-valued Hermitian forms)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Global G-shtuka (multi-leg, bounded global shtukas with level and ordered modifications)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Drinfeld shtuka (iterated GL_n shtukas with base Frobenius, n=1,2)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Shtuka with Iwahori level structure (PGL_2 shtukas with Iwahori flags and prescribed fractional boundary twist in the terminal Frobenius identification); T-shtuka (Torus shtukas from line-bundle chains on a quadratic cover, modulo Pic_X(k), with prescribed infinity twist)

### Harish–Chandra map

Also: Harish-Chandra degree map; Harish-Chandra map; Logarithmic Harish-Chandra map.  
For a reductive group M over a global field, put a_M=Hom_Z(X_F^*(M),R) and define H_M by ⟨χ,H_M(m)⟩=log|χ(m)|_A. For a parabolic P=MN and a compatible maximal compact subgroup, extend by H_P(nmk)=H_M(m) using Iwasawa decomposition; over a function field one may normalize logarithms to base q, giving the negative valuation degrees of the determinant blocks for GL_n.

Built on: Adele ring; Parabolic subgroup; Degree of an idele.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AdelicAlgebraicGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower); [AdelicAlgebraicGroups §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower); [AutomorphicSpectralTheory §1.10a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Status of the work: planned for FunctionFieldArithmetic, after §6.3.  
Needed by 4 papers (not checked):

- [Hongjie Yu, *Comptage des systèmes locaux ℓ-adiques sur une courbe*, Annals of Mathematics 197 (2023), no. 2](https://annals.math.princeton.edu/2023/197-2/p01): as Harish-Chandra degree map (GL_n parabolic block degrees with logarithms to base q)
- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Harish-Chandra map (adelic parabolic map and positive split-central subgroup)
- [Edgar Assing, Valentin Blomer, *The density conjecture for principal congruence subgroups*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0040): as Harish-Chandra height function (GL_n over Q: H_P: GL_n(A)→a_P with |χ(m)|_A=e^{⟨χ,H_P(nmk)⟩}; ρ_P and positive chamber a_P^+)
- [Joseph Bernstein, Erez Lapid, *On the meromorphic continuation of Eisenstein series*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1020): as Harish-Chandra homomorphism (H_M:M(A)→a_M and M(A)¹=ker H_M; image a_M (number fields) or a full lattice (function fields)); Iwasawa projection (H_P(g)=H_M(m) for g=muk, and the class m_P(g)∈M(A)/M(A)¹)

### Hecke stack

Also: Hecke modification; Hecke correspondence of bundles; Modification of G-bundles; Geometric Hecke correspondence; Hecke modification correspondence.  
For a group scheme G on a smooth curve X and prescribed relative-position bounds, a Hecke stack classifies ordered legs x_i:T→X, a chain of G-bundles E₀,…,E_r on X_T, and isomorphisms between successive bundles away from the graphs of the corresponding legs satisfying those bounds. Its endpoint maps remember E₀ and E_r; exact-position strata replace inequalities by equality, and coincident legs retain the ordered chain.

Built on: Moduli stack of principal bundles; Modification of a principal bundle; Relative position of a modification.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GlobalShtukasAndFunctionFieldLanglands §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (same); [HeckeStacksAndLocalShtukas §HS0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (narrower); [GeometricSatakeAndFusion §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower).  
Needed by 4 papers (not checked):

- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Hecke stack (ordered chains of elementary GL_n modifications with signs, and the PGL_2 quotient)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Hecke stack (Iterated signed GL_n modifications with Iwahori level, and the PGL_2 Picard quotient with sign-independent presentation)
- [Thomas Lam, Nicolas Templier, *The mirror conjecture for minuscule flag varieties*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0007): as Hecke modification (G-bundles on P^1 with level structures at 0,∞, modifications at x∈G_m, minuscule bound)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Hecke correspondence (moving-point modifications with affine-Grassmannian Schubert bounds)

### Heisenberg group

For a symplectic vector space (W,B) over a field of characteristic different from two, the Heisenberg group is W×F with multiplication (w,t)(w_prime,t_prime)=(w+w_prime,t+t_prime+B(w,w_prime)/2). Its central F subgroup has quotient W and commutator B, and the symplectic group acts by automorphisms fixing the center.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MetaplecticAutomorphicForms §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (wider); [MetaplecticAutomorphicFormsPartII §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicFormsPartII) (same).  
Needed by 4 papers (not checked):

- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Heisenberg group (general)
- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Heisenberg group (general)
- [Zhengyu Mao, Chen Wan, Lei Zhang, *Relative Langlands duality for some strongly tempered spherical varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-3): as Heisenberg group (symplectic Heisenberg group with cocycle omega/2)
- [Ana María Botero, José Ignacio Burgos Gil, David Holmes, Robin de Jong, *Rings of Siegel–Jacobi forms of bounded relative index are not finitely generated*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0059): as Heisenberg group (H_R^(g,1) over R=Z and R with cocycle λμ′ᵗ−μλ′ᵗ)

### Higgs bundle

Also: Higgs sheaf; Higgs pair.  
On a smooth algebraic or analytic space X, a Higgs bundle is a finite locally free sheaf E with an O_X-linear map theta:E to E tensor Omega_X^1 satisfying theta wedge theta=0. One may fix an invertible coefficient line L and use an L-twisted field valued in Omega_X^1 tensor L instead; morphisms intertwine the fields and tensor products have field theta_E tensor 1 plus 1 tensor theta_F.

Built on: Kähler differential; Coherent sheaf.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.7 Boundedness of Higgs sheaves through a good pair of line bundles](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [AutomorphicSpectralTheory §6.22b Higgs pairs and invariant flags](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower); [HodgeTateAndCanonicalSubgroups §7.17 Filtered period log connections and Higgs reduction](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower); [RationalAnalyticPrismatization §11.5 The geometric Hodge–Tate stack, Higgs fields and geometric Sen operators](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RationalAnalyticPrismatization) (narrower).  
Status of the work: defined in EndoscopicTransferAndUnitaryTraceComparison §3.7.  
Needed by 4 papers (not checked):

- [Ben Heuer, *A p-adic Simpson correspondence for smooth proper rigid varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Higgs bundle (rigid analytic Higgs field valued in Omega^1(-1))
- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as Higgs bundle (analytic vector bundle with a Tate-twisted Higgs field)
- [Hongjie Yu, *Comptage des systèmes locaux ℓ-adiques sur une courbe*, Annals of Mathematics 197 (2023), no. 2](https://annals.math.princeton.edu/2023/197-2/p01): as Higgs bundle (canonical-line-valued Higgs fields on curves)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Higgs sheaf (ω_C-twisted, torsion (rank zero) Higgs sheaves allowed)

### Highest weight

For a reductive group over an algebraically closed characteristic-zero field with a chosen maximal torus and Borel, a highest weight of a representation is a torus character occurring on a vector fixed by the Borel’s unipotent radical and maximal in the positive-root order. Irreducible finite-dimensional algebraic representations are classified by dominant integral highest weights; for the upper triangular Borel of GL_g these are tuples k_1≥⋯≥k_g and equal entries k give det^k.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroups §10B](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (wider); [ClassicalGroups §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ClassicalGroups) (narrower); [LieHighestWeight §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieHighestWeight) (narrower); [LevelOneAutomorphicFormsForClassicalGroups §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LevelOneAutomorphicFormsForClassicalGroups) (narrower).  
Needed by 4 papers (not checked):

- [Gaëtan Chenevier, Olivier Taïbi, *Discrete series multiplicities for classical groups over Z and level 1 algebraic cusp forms*, Publications Mathématiques de l'IHÉS (2020)](https://pmihes.centre-mersenne.org/volume/PMIHES_2020__131_/): as Highest weight (dominant integral GL_g weights and standard classical-group weights)
- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Highest-weight representation (irreducible algebraic representations of Res_(K/Q_p) GL_n with prescribed dominant highest weight)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Highest-weight representation (simple rational modules of dominant highest weight in characteristic p)
- [Kojiro Matsumoto, *On the potential automorphy and the local-global compatibility for the monodromy operators at p≠l over CM fields*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0079): as Highest weight of an irreducible algebraic representation of GL_n (GL_n with upper-triangular Borel, tuples a_1≥…≥a_n, and tuples indexed by Hom(F,C))

### Highest weight representation

Also: Irreducible representation of highest weight; Highest-weight representation; Γ_G(χ).  
For a reductive group over an algebraically closed characteristic-zero field with chosen Borel and torus, the irreducible highest weight representation V_λ is the irreducible rational representation containing a line of dominant integral weight λ fixed by the unipotent radical of the Borel. For GL_n, λ is an integer tuple λ₁≥⋯≥λ_n; the choice of Borel fixes the dominance and dual conventions.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroups §10B](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (wider); [PotentialAutomorphyInfrastructure §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialAutomorphyInfrastructure) (same).  
Needed by 4 papers (not checked):

- [George Boxer, Frank Calegari, Toby Gee, James Newton and Jack A. Thorne, *The Ramanujan and Sato–Tate Conjectures for Bianchi modular forms*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Highest weight representation (GL_n and restriction of scalars, with one dominant tuple per embedding)
- [Ana Caraiani and James Newton, *On the modularity of elliptic curves over imaginary quadratic fields*, arXiv:2301.10509](https://arxiv.org/abs/2301.10509): as Highest weight representation (Restriction-of-scalars GL_n and integral dual Weyl lattices)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Highest-weight representation (V_μ of Ĝ extended to ^LG over the field E, Galois acting trivially on the pinned highest-weight line)
- [Tudor Pădurariu, Yukinobu Toda, *Categorical and K-theoretic Donaldson–Thomas theory of C3 (part I)*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0048): as Highest-weight representation (GL_d over C)

### Holomorphic discrete series representation

Also: Holomorphic discrete series.  
For a real reductive group of Hermitian type and a choice of positive complex structure on its symmetric domain, a holomorphic discrete series is an irreducible unitary representation realized by square-integrable holomorphic sections of a homogeneous holomorphic vector bundle on that domain. Its lowest K-type and the chosen holomorphic chamber determine the parameter convention; square-integrability is modulo the center when necessary.

Built on: Hermitian symmetric domain; Admissible representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [DiscreteSeriesCoefficientsAndAutomorphicMetrics §6.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/DiscreteSeriesCoefficientsAndAutomorphicMetrics) (same); [AutomorphicFormsOnReductiveGroups §6.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower); [AutomorphicFormsOnReductiveGroups §2.6 Explicit GL₂ modules and the generic unitary dual](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower).  
Status of the work: defined in DiscreteSeriesCoefficientsAndAutomorphicMetrics §6.8.  
Needed by 4 papers (checked):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Holomorphic discrete series (specified holomorphic Harish–Chandra parameter for real unitary groups)
- [Atsushi Ichino, Kartik Prasanna, *Hodge classes and the Jacquet–Langlands correspondence*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Holomorphic discrete series representation (GL_2(R) lowest weight, full-group holomorphic/antiholomorphic pair and norm twist)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Holomorphic discrete series (U(r,r), scalar lowest K-type κ^r)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Holomorphic discrete series (unitary similitude group with specified K_h and lowest algebraic type)

### Homotopy limit

Also: Derived limit; Limit in an infinity category; Infinity-categorical limit; Homotopy coherent limit.  
The homotopy limit of a diagram of spaces or spectra is its limit in the corresponding infinity-category, retaining all coherence homotopies. In a model-category presentation it is the right derived limit, computed after an appropriate fibrant replacement; the dual left derived colimit is the homotopy colimit, which gives mapping telescopes for sequential diagrams.

Built on: Spectrum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (wider); [GeneralizedCohomology §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower); [StableHomotopyKTheory §2.26](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (narrower); [GeneralizedCohomology §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Needed by 4 papers (not checked):

- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Homotopy limit (homotopy-invariant limits of spaces or spectra; dual homotopy colimits for telescopes)
- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as Limit in an ∞-category (coherent limits and colimits in descent statements)
- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Infinity-categorical limit (limits and colimits)
- [Veronika Ertl, Alberto Vezzani, *Berthelot’s conjecture via homotopy theory*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0021): as Limit of infinity-categories (limits of diagrams of ∞-categories (limits in Cat_∞))

### Hyodo–Kato comparison morphism

Also: Hyodo–Kato comparison map; ι_HK.  
Let K be a complete discretely valued field of characteristic zero with perfect residue field k of characteristic p, and K₀=Frac W(k); for a proper semistable logarithmic model, a uniformizer π specifies the map RΓ_HK⊗ᴸ_{K₀}K → RΓ_log-dR of its generic fibre. The target is ordinary de Rham when the generic log structure is trivial, as for a model with only vertical boundary. Analytic and overconvergent variants must specify the semistable descent realization, coefficient embeddings and derived completed scalar extension to K, C or B_dR⁺, retaining the comparison normalization.

Built on: Hyodo–Kato cohomology; Algebraic de Rham cohomology; Completed scalar extension; de Rham period ring.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (four readings). Places: [CrystallineCohomology §CR.6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower); [LocallyAnalyticDistributions §0.CR.6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticDistributions) (narrower); [CohomologyComparisons §4.9a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CohomologyComparisons) (narrower).  
Status of the work: defined in CrystallineCohomology §CR.6.2.  
Needed by 4 papers (checked and corrected):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Hyodo–Kato comparison map (uniformizer-dependent topological comparison and projection by θ)
- [Pierre Colmez, Wiesława Nizioł, *Syntomic complexes and p-adic nearby cycles*, Inventiones Mathematicae (2017)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Hyodo–Kato comparison map (semistable logarithmic comparison)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Hyodo–Kato comparison map (geometric completed derived comparison over C or B_dR^+)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Hyodo–Kato comparison map (completed scalar extension to C and comparison on tower multiplicity spaces)

### Incoherent hermitian space

For a separable quadratic extension E/F of global fields, take nondegenerate hermitian spaces V_v of one fixed dimension over E⊗_F F_v at every place, standard/unramified at almost all finite places, with their actual real signatures. The collection is incoherent if no hermitian E-space has these localizations. With the usual local determinant/norm signs ε_v, global compatibility requires ∏_v ε_v=1, and an incoherent collection has product −1; one must not impose this global compatibility on its determinant data in advance.

Built on: Hermitian lattice; Discriminant sign of a hermitian space.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [HermitianFormsAndLattices §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §2a.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Status of the work: defined in HermitianFormsAndLattices §3.4.  
Needed by 4 papers (checked and corrected):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Incoherent hermitian space (finite localizations of a global space but positive definite at every real place)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Incoherent hermitian space (totally positive definite adelic collection with product of local signs −1)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Incoherent Hermitian space (totally positive definite adelic collection with product of local signs −1)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Incoherent hermitian space (totally positive definite adelic collection with product of local signs −1)

### Induced torus

Also: Quasi-trivial torus.  
An algebraic torus over a field F is induced if it is isomorphic to a finite product of Res_(E_i/F)G_m for finite separable extensions E_i/F. Equivalently its character lattice has a basis permuted by Gal(Fbar/F).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroupsPartII §RG2.1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same); [OrbitMeasuresOnAdelicGroups §3.4a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/OrbitMeasuresOnAdelicGroups) (narrower).  
Needed by 4 papers (not checked):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Induced torus (finite product of restrictions of G_m from separable extensions)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Induced torus (product of restriction-of-scalars tori)
- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Induced torus (general)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Induced torus (general)

### Isocrystal

An isocrystal on a crystalline site is an object of the isogeny category of coherent crystals, obtained by inverting p in the morphism groups and taking the prescribed rational coefficient category. Its realizations have p inverted, and no Frobenius structure is included unless one is specified separately.

Built on: Crystal.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [CrystallineCohomology §CR.1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology); [VectorBundlesAndIsocrystals §Finite isocrystals over the completed maximal unramified coefficient field](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (narrower); [IgusaVarietiesAndTorsionConcentration §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IgusaVarietiesAndTorsionConcentration) (narrower); [BunGAndNewtonStrata §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata) (narrower).  
Status of the work: defined in CrystallineCohomology §CR.1.2.  
Needed by 4 papers (checked):

- [Marco D’Addezio, *Parabolicity conjecture of F-isocrystals*, Annals of Mathematics 198 (2023), no. 2](https://annals.math.princeton.edu/2023/198-2/p03): as Isocrystal (crystalline isocrystals on smooth characteristic-p varieties)
- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as Isocrystal (coherent crystalline coefficients on a smooth proper variety over k)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Isocrystal (coherent crystalline coefficients with p inverted in morphisms)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Isocrystal (E_breve-vector space with bijective q-Frobenius-semilinear map, and G-structured version)

### Kuga–Satake abelian scheme

For a polarized rational Hodge structure of K3 type, the chosen full- or even-Clifford spin construction gives a polarizable weight-one Hodge structure and, after compatible integral lattice and polarization choices, an abelian variety. In families one works on a suitable GSpin Shimura cover with sufficiently small level, where this realization gives an abelian scheme carrying the specified Clifford action and grading. Extension to an integral canonical model is additional data under its stated integral hypotheses; the weight-minus-one homology convention is dual to weight-one cohomology.

Built on: Abelian scheme; Orthogonal Shimura variety.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ComplexMultiplicationAndExplicitReciprocityPartII §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexMultiplicationAndExplicitReciprocityPartII).  
Status of the work: planned for ComplexMultiplicationAndExplicitReciprocityPartII, after §4.1.  
Needed by 4 papers (checked and corrected):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Kuga–Satake abelian scheme (full Clifford module, right action, parity grading and integral extension)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Kuga–Satake abelian scheme (universal polarized Clifford family over the GSpin integral canonical model)
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Kuga–Satake abelian scheme (full Clifford representation and extension over the integral model)
- [Ananth N. Shankar, Arul Shankar, Yunqing Tang, Salim Tayou, *Exceptional jumps of Picard ranks of reductions of K3 surfaces over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Kuga–Satake abelian scheme (full-Clifford representation, parity splitting and integral abelian-scheme extension)

### Local doubling zeta integral

For a classical group G, its doubling embedding ι:G×G→G^□, a matrix coefficient c of π and a section f_s of the Siegel degenerate principal series of G^□, the local doubling integral is Z(s,c,f_s)=∫_G c(g)f_s(δ·ι(g,1)) dg. Here δ specifies the open-orbit representative and dg is fixed; the integral is initially taken in a domain of convergence and otherwise interpreted by its meromorphic continuation.

Built on: Matrix coefficient; Normalized parabolic induction; Siegel parabolic subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [MetaplecticAutomorphicForms §6.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (same).  
Status of the work: defined in MetaplecticAutomorphicForms §6.11.  
Needed by 4 papers (checked):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Local doubling zeta integral (unitary doubling with the specified w_r, dual-vector pairing and vol(K_r,v)=1)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Doubling zeta integral (unitary doubling integral of a matrix coefficient and Siegel section, fixed open-orbit representative and measure)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Local doubling zeta integral (unitary doubling integral of a matrix coefficient and Siegel section, fixed open-orbit representative and measure)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Local doubling zeta integral (unitary doubling integral, split p-place GL_n coordinates and specified local pairings)

### Local representation density

Also: Hermitian local density.  
For lattices L,M over a quadratic local extension, the local hermitian representation density is the limit of normalized counts of form-preserving maps from L into M modulo increasing powers of the base uniformizer. For ranks n,m and base residue cardinality q, the integral nonsingular normalization is q^(-d(2mn-n^2)) times the count modulo pi_0^d; with fractional-pairing clearing exponent a and inverse-different congruences use maps modulo pi_0^(d+a) and the factor q^(-[2(d+a)mn-dn^2]).

Built on: Hermitian representation scheme; Hermitian lattice.  
Tau Ceti roadmaps: two readers disagree on whether the roadmaps cover it (two readings). Places: [GeometryOfNumbersAndQuadraticArithmetic §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Status of the work: planned for GeometryOfNumbersAndQuadraticArithmetic, after §3.2.  
Needed by 4 papers (in doubt):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Local representation density (hermitian lattices, including fractional pairings)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Local representation density (hermitian form-preserving maps modulo base uniformizer powers, divided by q^(level times generic dimension))
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Local representation density (hermitian form-preserving maps modulo base uniformizer powers, divided by q^(level times generic dimension))
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Local representation density (quadratic lattice density with generic dimension n(2m−n−1)/2)

### Local representation density polynomial

Also: Hermitian density polynomial.  
Fix a local hermitian density normalization and a hyperbolic plane H. The density polynomial Den(M,L,X), when it exists, is the polynomial characterized by Den(M,L,q^(-2k))=Den(M orthogonal H^k,L) for every nonnegative integer k. A derived density must specify its scalar normalization; in the present convention it is -2 times the derivative at X=1.

Built on: Local representation density; Hyperbolic hermitian lattice.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GrossZagierAndArithmeticHeightsPartII §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeightsPartII) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Status of the work: planned for GeometryOfNumbersAndQuadraticArithmetic, after §3.2.  
Needed by 4 papers (not checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Local density polynomial (Den(M,L,q^(-2k))=Den(M orthogonal H^k,L); derivative -2 at X=1)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Normalized local Siegel series (normalized quadratic Siegel series; X=q^(−k) for rank increment 2k and the specified denominator)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Local Siegel series (normalized unramified hermitian Siegel series; X=(−q)^(−k), target rank n+k, self-dual denominator)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Hermitian local density polynomial (Laurent polynomials Den(X,L)_n, Den*(X,L)_n interpolating normalized local Whittaker functions W*_T(s+s_0)°_n at X=q^{-2s})

### Local Tate pairing

Also: Local Tate duality pairing.  
For a finite Galois module M killed by n over a nonarchimedean local field F with n invertible in F, let M^D=Hom(M,mu_n) with its natural Galois action. Evaluation cup product followed by the local Brauer invariant defines H^i(F,M) times H^(2-i)(F,M^D)→(1/n)Z/Z; identify this target with Z/n by sending 1/n to 1 when that normalization is desired. Integral versions use compatible finite-level reductions and limits.

Built on: Local field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticGaloisDuality §R02.4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisDuality) (same); [ClassFieldTheory §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassFieldTheory) (same).  
Needed by 4 papers (not checked):

- [Akshay Venkatesh, *Derived Hecke algebra and cohomology of arithmetic groups*, Forum of Mathematics, Pi (2019)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/BADF0B03E07822811271129A9C7BEDED): as Local Tate pairing (degree-one p^n-torsion modules at q different from p; target Z/p^n)
- [Kentaro Nakamura, *Zeta morphisms for rank two universal deformations*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Local Tate pairing (E-valued degree-one cohomology of a p-adic local field)
- [Alexander Smith, *The distribution of ℓ^{∞}-Selmer groups in degree ℓ twist families I*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1062): as Local Tate duality pairing (finite G_v-modules at every place, cup product into H^2(G_v,μ)=Q/Z, and ℓ-adic vector spaces by limits)
- [Alexander Smith, *The distribution of ℓ^{∞}-Selmer groups in degree ℓ twist families II*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1063): as Local Tate pairing (Q/Z-valued pairing on H^1 with rational Tate-module coefficients V(N^χ), V((N^∨)^χ))

### Local-field topology on rational points

Also: Topology on rational points.  
For a finite-type scheme X over a local field K, give each affine chart its K-point topology as a subspace of K^n via a closed embedding, and glue over affine opens. The resulting topology is independent of charts and embeddings and makes morphisms continuous.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ReductiveGroupsPartII §RG2.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (wider).  
Status of the work: defined in ReductiveGroupsPartII §RG2.0.1.  
Needed by 4 papers (checked):

- [Jerson Caro, Hector Pasten, *A Chabauty–Coleman bound for surfaces*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-3): as Topology on rational points (p-adic points of varieties and abelian varieties)
- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Topology on local points (real, complex and nonarchimedean local points)
- [Yonatan Harpaz and Olivier Wittenberg, *Zéro-cycles sur les espaces homogènes et problème de Galois inverse*, Journal of the American Mathematical Society (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Local-point topology (local points of a variety over a number-field completion)
- [David Treumann and Akshay Venkatesh, *Functoriality, Smith theory, and the Brauer homomorphism*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p04): as Topology on local points (general)

### Locally convex inductive limit

Also: Locally convex direct limit.  
The locally convex inductive limit of a directed system of locally convex vector spaces is its algebraic colimit with the finest locally convex topology making the structure maps continuous. An LF-space is a countable such limit of Fréchet spaces, and a strict LF-limit has closed topological embeddings between successive stages; Hausdorffness is imposed separately when necessary.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [LocallyAnalyticDistributions §Locally convex limits](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticDistributions) (narrower); [LocallyConvexDuality §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyConvexDuality) (narrower); [LocallyConvexDuality §Inductive sequence, step, LF-space.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyConvexDuality) (narrower).  
Status of the work: defined in LocallyAnalyticDistributions.  
Needed by 4 papers (not checked):

- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Locally convex inductive limit (LF spaces and strict finite-level limits)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Direct limit (cohomology colimit along pullbacks, with final locally convex topology)
- [Gabriel Dospinescu, Arthur-César Le Bras, *Revêtements du demi-plan de Drinfeld et correspondance de Langlands p-adique*, Annals of Mathematics 186 (2017), no. 2](https://annals.math.princeton.edu/2017/186-2/p01): as Locally convex inductive limit (analytic vectors and smooth invariant-space colimits with their locally convex topologies)
- [Joseph Bernstein, Erez Lapid, *On the meromorphic continuation of Eisenstein series*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1020): as Locally convex inductive limit (unions over growth exponents and finite levels of spaces of functions of moderate growth)

### Log smooth morphism

For fine log schemes, a morphism is log smooth if étale-locally it has a chart P→Q whose group-completion kernel and torsion cokernel are finite of invertible orders and whose induced map to the toric base change is smooth. In the broader quasicoherent integral convention, require local realization as the integral log base change of a fine log-smooth morphism over a fine sub-log-structure; formal versions use the corresponding formal charts.

Built on: Log structure; Quasicoherent log structure; Log fiber product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CrystallineCohomology §CR.5:log-algebra.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (same); [CrystallineCohomology §CR.5:log-algebra.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (same); [HodgeTateAndCanonicalSubgroups §6.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower).  
Needed by 4 papers (not checked):

- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Log smooth morphism (fine log smoothness and the non-fine integral base-change convention)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Logarithmic smoothness (fine log smoothness for semistable embeddings and their formal variants)
- [Pierre Colmez, Wiesława Nizioł, *Syntomic complexes and p-adic nearby cycles*, Inventiones Mathematicae (2017)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Log-smooth morphism (fine log smoothness for semistable embeddings and their formal variants)
- [Tongmu He, *Perfectoidness via Sen theory and applications to Shimura varieties*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1060): as Log smooth morphism (general: fine log schemes, chart criterion with finite invertible kernel and cokernel torsion)

### Logarithmic de Rham–Witt sheaf

Also: Logarithmic Hodge–Witt sheaf.  
For a characteristic-p scheme X, W_r Omega^n_(X,log) is the additive étale subsheaf of W_r Omega_X^n generated locally by dlog[u_1]∧⋯∧dlog[u_n] for units u_i. Its infinite-level version on the specified site is lim_r W_r Omega^n_(X,log) under restriction; placing it in degree n means the shift [-n] in cohomological indexing.

Built on: de Rham–Witt complex.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [CrystallineCohomology §CR.4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower); [PrismaticCohomologyPartIII §6.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartIII) (narrower).  
Status of the work: planned for CrystallineCohomology, after §CR.4.8.  
Needed by 4 papers (checked):

- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Logarithmic de Rham–Witt sheaf (étale logarithmic forms and pro-étale inverse limit)
- [Uwe Jannsen, *Hasse principles for higher-dimensional fields*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p01): as Logarithmic de Rham–Witt sheaf (geometric stalks as Galois modules)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Logarithmic Hodge–Witt sheaf (étale logarithmic forms modulo p^n, including degree zero)
- [Martin Bright, Rachel Newton, *Evaluating the wild Brauer group*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-2): as Logarithmic de Rham–Witt sheaf (étale W_s Omega^r_log on smooth characteristic-p schemes)

### Nygaard filtration

The Nygaard filtration measures divisibility of prismatic Frobenius by powers of the prism ideal: on a quasiregular semiperfectoid ring, N^{≥j}Δ consists of elements x with φ(x)∈I^jΔ. Relatively it is a filtration on the Frobenius base change Δ^(1), defined using linearized Frobenius and extended by quasisyntomic descent; a generator d of I gives the divided Frobenius φ_j=φ/d^j.

Built on: Filtered complex; Frobenius twist; Quasiregular semiperfectoid ring; Quasisyntomic site.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [PrismaticCohomologyPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (narrower); [PrismaticCohomologyPartII §3.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (narrower); [PrismaticCohomologyPartII §3.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (narrower); [PrismaticCohomologyPartII §3.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (narrower); [PrismaticCohomologyPartII §4.25](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (narrower); [AInfCohomology §AI.7.2 — Quasisyntomic unfolding of the trace coefficient sheaf](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower).  
Status of the work: defined in PrismaticCohomologyPartII §3.1.  
Needed by 4 papers (checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Nygaard filtration (absolute qrsp and relative Frobenius-twisted complexes)
- [Johannes Anschütz, Arthur-César Le Bras, *Prismatic Dieudonné Theory*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as First Nygaard ideal (first ideal φ^−1(I) and its quasisyntomic pushforward)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Nygaard filtration (absolute uncompleted filtration, twists and reduced descent); Divided prismatic Frobenius (divided Frobenius on twists and associated gradeds)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Nygaard filtration (abutment filtration on TC-minus and its quasisyntomic descent)

### Néron–Severi group

Also: NS group.  
The geometric Néron–Severi group of a proper variety X/k is Pic(X_kbar)/Pic⁰(X_kbar), the group of line bundles modulo algebraic equivalence. Classes defined over k, classes of k-line bundles, and Galois-invariant geometric classes are related but need not coincide.

Built on: Algebraic equivalence of line bundles.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [AbelianSchemesAndArithmeticModuli §A2.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower); [K3SurfacesAndSymplecticBoundedness §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3SurfacesAndSymplecticBoundedness) (narrower); [AlgebraicModuliForArithmeticGeometryPartII §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [K3SurfacesAndSymplecticBoundedness §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3SurfacesAndSymplecticBoundedness) (narrower); [AnabelianGeometryAndNonabelianChabauty §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower).  
Status of the work: defined in AbelianSchemesAndArithmeticModuli §A2.10.  
Needed by 4 papers (checked):

- [Brian Lawrence, Will Sawin, *The Shafarevich conjecture for hypersurfaces in abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.1): as Néron–Severi group (geometric divisor classes of abelian varieties)
- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Néron–Severi group (classes of line bundles over the stated field modulo numerical equivalence on a K3 surface)
- [Jennifer S. Balakrishnan, Netan Dogra, J. Steffen Müller, Jan Tuitman and Jan Vonk, *Explicit Chabauty–Kim for the split Cartan modular curve of level 13*, Annals of Mathematics 189 (2019)](https://arxiv.org/abs/1711.05846): as Picard number (Picard number: rank of Q-defined classes on the Jacobian); Néron–Severi group (Q-defined classes; rational Galois invariants after tensoring with Q)
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Picard lattice (geometric K3 Picard lattice with integral intersection form and discriminant)

### Ordinary abelian variety

An abelian variety of dimension g over a perfect field of characteristic p is ordinary if its geometric p-torsion has p^g points, equivalently if its p-rank is g. Equivalently its rational crystalline H¹ has g slopes zero and g slopes one; good ordinary reduction means that a good reduction special fiber is ordinary.

Built on: Abelian scheme; p-divisible group; Crystalline cohomology; Good reduction.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HodgeTateAndCanonicalSubgroups §0.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (wider); [AbelianVarietiesOverFiniteFields §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianVarietiesOverFiniteFields) (narrower); [AbelianVarietiesOverFiniteFields §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianVarietiesOverFiniteFields) (narrower); [EllipticCurves §Layer 4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurves) (narrower); [EllipticCurves §Layer 3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurves) (narrower).  
Needed by 4 papers (not checked):

- [George Boxer, Frank Calegari, Toby Gee, Vincent Pilloni, *Abelian surfaces over totally real fields are potentially modular*, arXiv:1812.09269](https://arxiv.org/abs/1812.09269): as Ordinary abelian variety (ordinary reduction of an abelian variety, especially an abelian surface)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Ordinary abelian variety (Ordinary abelian varieties and good ordinary reduction of Jacobians)
- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Ordinary abelian variety (Good ordinary abelian surface; genericity of unit roots is additional)
- [Ananth N. Shankar, Jacob Tsimerman, *Abelian varieties not isogenous to Jacobians over global fields*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0016): as Ordinary abelian variety (g-dimensional abelian variety in characteristic p with p-rank g (ordinary points of A_g))

### Orthogonal Shimura variety

For a rational quadratic space of signature (n,2), the GSpin Shimura datum has domain the oriented negative definite real two-planes. At compact open level K its Shimura variety has complex points GSpin(V)(Q)\(D×GSpin(V)(A_f)/K) and is understood with its canonical model over the reflex field; stack quotients retain stabilizers.

Built on: Split general spin group; Hermitian symmetric domain; Adelic point group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GrossZagierAndArithmeticHeights §6.20a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (narrower).  
Status of the work: planned for GrossZagierAndArithmeticHeights, after §6.20a.  
Needed by 4 papers (checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Orthogonal Shimura variety (GSpin canonical Q-model at the specified Clifford level)
- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Orthogonal Shimura variety (signature (n,2) GSpin datum with discriminant-kernel level)
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as GSpin Shimura variety (GSpin canonical model for signature (b,2))
- [Ananth N. Shankar, Arul Shankar, Yunqing Tang, Salim Tayou, *Exceptional jumps of Picard ranks of reductions of K3 surfaces over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as GSpin Shimura variety (GSpin canonical Q-model at lattice level as a Deligne–Mumford stack)

### Overconvergent F-isocrystal

Fix a power q of the residue characteristic and a compatible Frobenius lift on the coefficient field. An overconvergent F-isocrystal is an overconvergent isocrystal E with a horizontal isomorphism F_q^*E→E, where pullback includes that coefficient Frobenius.

Built on: Overconvergent isocrystal.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.3.25](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (same); [PadicDifferentialEquationsAndRigidCohomology §RD.3.32](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower).  
Status of the work: defined in PadicDifferentialEquationsAndRigidCohomology §RD.3.25.  
Needed by 4 papers (checked):

- [Tomoyuki Abe, *Langlands correspondence for isocrystals and the existence of crystalline companions for curves*, Journal of the American Mathematical Society (2018)](https://www.ams.org/jams/2018-31-04/S0894-0347-2018-00898-7/): as Overconvergent F-isocrystal (q=p^s Frobenius, with the specified coefficient lift)
- [Marco D’Addezio, *Parabolicity conjecture of F-isocrystals*, Annals of Mathematics 198 (2023), no. 2](https://annals.math.princeton.edu/2023/198-2/p03): as Overconvergent Frobenius isocrystal (F^n-pullback isomorphism for any positive n)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Overconvergent F-isocrystal (general)
- [Nobuo Tsuzuki, *Minimal slope conjecture of F-isocrystals*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-1): as Overconvergent F-isocrystal (q-Frobenius and weak-completion connection presentation with Taylor descent)

### Partially proper morphism of adic spaces

In Huber’s convention, a morphism of analytic adic spaces is partially proper if it is locally of +weakly finite type, separated and universally specializing, without requiring quasi-compactness. Under the hypotheses of the analytic valuative criterion this is equivalent to unique extension over the target from Spa(K,K°) to Spa(K,K⁺), for complete analytic valued fields and open valuation subrings K⁺ of K°. For locally spatial diamonds use the separate separated valuative-extension definition with perfectoid test objects, without importing Huber’s finiteness condition.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [AdicSpacesPartII §R0.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII); [AdicEtaleGeometry §A2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry); [DiamondEtaleCohomology §C4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondEtaleCohomology) (narrower).  
Status of the work: defined in AdicSpacesPartII §R0.10.  
Needed by 4 papers (checked and corrected):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Partially proper morphism of adic spaces (analytic adic spaces and canonical relative compactification)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Partially proper analytic morphism (separated analytic valuative criterion without quasi-compactness)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Partially proper morphism (locally spatial diamonds and perfectoid valued-field tests)
- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as Partially proper analytic morphism (finite-type analytic valuative criterion without quasi-compactness)

### Period lattice of an abelian variety

Also: CM period lattice.  
The period lattice of a complex abelian variety A is the kernel Λ of its analytic exponential map Lie(A)→A(C). Integration identifies Λ with H₁(A(C),Z); a chosen invariant differential basis identifies it with a full lattice in C^g, stable under any prescribed endomorphism order.

Built on: Abelian scheme; Complex analytification; Period pairing.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AbelianSchemesAndArithmeticModuli §A5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (same); [ComplexMultiplicationAndExplicitReciprocity §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexMultiplicationAndExplicitReciprocity) (narrower); [EllipticCurvePeriodsAndModularParametrizations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurvePeriodsAndModularParametrizations) (narrower); [AbelianSchemesAndArithmeticModuli §A5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (wider).  
Needed by 4 papers (not checked):

- [Guido Kings, Johannes Sprang, *Eisenstein–Kronecker classes, integrality of critical values of Hecke L-functions and p-adic interpolation*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.1): as CM period lattice (O_L-stable CM lattice in C^Σ)
- [Vesselin Dimitrov, Ziyang Gao, Philipp Habegger, *Uniformity in Mordell–Lang for curves*, Annals of Mathematics 194 (2021), no. 1](https://annals.math.princeton.edu/2021/194-1/p04): as Period lattice (complex abelian scheme with a locally chosen integral period basis)
- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as Period lattice (Complex elliptic curve and specified invariant differential)
- [Ziyang Gao, Philipp Habegger, *The relative Manin–Mumford conjecture*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01443-3): as Period lattice (fibrewise period lattices of a complex abelian scheme with a holomorphic period basis over a simply connected Δ⊂S^an)

### Principal G-bundle

Also: G-bundle.  
A principal G-bundle over X is a G-torsor for the specified topology, conventionally the fppf topology for an affine algebraic group G. For reductive G it can also be encoded by the exact tensor functor sending an algebraic representation to its associated vector bundle, with the usual tensor-functor reconstruction hypotheses.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [RelativeFarguesFontaine §7.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontaine) (narrower); [RelativeFarguesFontaine §Twists, graded algebra and modifications](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontaine) (narrower); [SchemeAndStackFoundations §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 4 papers (not checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as G-bundle (bundles on the Fargues–Fontaine curve)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Principal bundle (right G-torsor on the relative adic curve)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Group scheme torsor (fppf torsor for a group scheme; level trivialization on a divisor)
- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as G-bundle on the Fargues-Fontaine curve (G-bundles on the relative Fargues–Fontaine curve (exact tensor functors / torsors); F_b)

### Pro-étale cohomology

For a space X with its specified pro-étale site and a coefficient complex F, pro-étale cohomology is RΓ(X_proet,F) and its cohomology groups. Analytic p-adic coefficients use the inverse-limit sheaf Z_p=lim Z/p^n and its sheafwise rationalization Q_p, while dagger cohomology uses overconvergent direct limits on affinoid presentations followed by descent; topological or sheaf-valued refinements are retained when required.

Built on: Pro-étale site; Hypercohomology; Dagger space; Étale Tate twist.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ProetaleCohomologyOfPAdicCurvesAndTowers §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProetaleCohomologyOfPAdicCurvesAndTowers) (narrower); [ClassicalAdicEtaleCohomology §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology) (narrower); [ClassicalAdicEtaleCohomology §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology) (narrower).  
Status of the work: planned for ProetaleCohomologyOfPAdicCurvesAndTowers, after §1.1.  
Needed by 4 papers (checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Pro-étale cohomology of a rigid space (analytic Q_p(r), locally rationalized coefficients and locally convex topology)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Pro-étale cohomology (dagger overconvergent cohomology and its geometrization on Perf_C)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as p-adic etale cohomology (lisse p-adic coefficients or bounded lisse complexes on adic generic fibers)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Proétale cohomology of a rigid analytic space (completed Q_p(1) coefficients on rigid Stein curves and their exhaustion topology)

### Quasiregular semiperfectoid ring

Also: QRSP ring.  
A quasiregular semiperfectoid ring is a semiperfectoid ring S with bounded p-primary torsion such that L_{S/Z_p}[−1] is p-completely flat. Equivalently its p-completed cotangent complex has the single-degree amplitude appropriate to a quasiregular quotient.

Built on: Adically completely flat algebra; Bounded primary torsion; Cotangent complex; Semiperfectoid ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [DerivedDeRhamCohomology §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (same).  
Status of the work: defined in DerivedDeRhamCohomology §5.2.  
Needed by 4 papers (checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Quasiregular semiperfectoid ring (p-adic descent basis)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Quasiregular semiperfectoid ring (initially p-torsion-free, then general by descent/animation)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Quasiregular semiperfect ring (characteristic-p quasiregular semiperfect ring)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Quasiregular semiperfectoid ring (quasisyntomic quotients of perfectoid rings)

### Quasisyntomic site

Fix p and let QSyn consist of p-complete rings with bounded p-primary torsion whose cotangent complex over Z_p has p-complete Tor amplitude [-1,0]; on its opposite, covers are generated by p-completely faithfully flat quasisyntomic maps. For a base R, the big slice consists of maps R→A with A in QSyn, whereas for R in QSyn the small relative site consists of relative quasisyntomic R-algebras. QRSP covers give the usual basis and descent on the absolute site and its appropriate slices, with these object and complete-flatness hypotheses retained.

Built on: Quasisyntomic ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [DerivedDeRhamCohomology §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (same); [DerivedDeRhamCohomology §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (narrower); [DerivedDeRhamCohomology §1.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology).  
Status of the work: defined in DerivedDeRhamCohomology §5.1.  
Needed by 4 papers (checked and corrected):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Quasisyntomic site (p-complete bases and descent from qrsp algebras)
- [Johannes Anschütz, Arthur-César Le Bras, *Prismatic Dieudonné Theory*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Quasisyntomic site (small and big sites)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Quasisyntomic site (small and big sites)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Quasisyntomic site (absolute site and relative sites of algebras)

### Quotient stack

Also: Quotient algebraic stack.  
For a group scheme H acting on an S-scheme or algebraic space X, the quotient stack [X/H] assigns to T the groupoid of H-torsors P on T equipped with an H-equivariant morphism P to X. Arrows are compatible torsor isomorphisms and descent uses the fppf topology; the classifying stack BH is the case X=S.

Built on: Principal G-bundle; Stack in groupoids.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SchemeAndStackFoundations §1.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [VirtualFundamentalClass §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower); [VirtualFundamentalClass §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §3.7.  
Needed by 4 papers (checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Quotient algebraic stack (algebraic quotient parameter stacks and BG for affine algebraic groups)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Quotient stack (étale sheaf group actions, including σ-conjugation)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Picard-stack quotient (action of a Picard group stack; 2-quotient under the stated stabilizer-injectivity condition)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Quotient stack (quotient [V/G] and vector bundle stacks [E_1/E_0] of two-term complexes)

### Ramified Witt vector

Also: O_E-Witt vector.  
Let E be a nonarchimedean local field with residue field F_q and uniformizer pi, and let R be a perfect F_q-algebra. In mixed characteristic its ring of O_E-Witt vectors is W(R) tensor_(W(F_q)) O_E, with its pi-adic topology, multiplicative Teichmüller representatives and O_E-linear Frobenius lifting x to x^q; in equal characteristic it is R[[pi]] with coefficientwise q-Frobenius.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VectorBundlesAndIsocrystals §Ramified coefficient rings and coefficient changes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (wider); [VectorBundlesAndIsocrystals §Mixed-characteristic supplier comparison](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (narrower); [SchemeKTheoryOperations §3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperations) (narrower); [PELModuliPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower).  
Needed by 4 papers (not checked):

- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as Ramified Witt vector (perfect input rings, both mixed and equal characteristic)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Ramified Witt vector (perfect F_q-algebras for relative Fargues–Fontaine curves)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Ramified Witt vector (ramified coefficients O_F)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Ramified Witt vector (W_(O_F)(R^+) for perfect F_q-algebras R^+)

### Rankin–Selberg local factor

Rankin–Selberg local L- and gamma factors for GL_m×GL_k are the factors of the tensor product of the two local parameters, equivalently the standard normalized Whittaker zeta-integral factors in their domain. At a finite place L=P(q⁻ˢ)⁻¹ with P(0)=1 generates the fractional ideal of integrals, and the normalized dual functional equation defines γ; general data are handled multiplicatively by Langlands classification.

Built on: Langlands quotient; Local Langlands parameter; Rankin–Selberg zeta integral.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [AutomorphicLFunctionsAndLocalFactors §AL.3.2.3 The Rankin–Selberg local L-factor](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.3.3.2 The local Rankin–Selberg functional equation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §10.29 Analytic factors for segments and Langlands quotients](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Status of the work: defined in AutomorphicLFunctionsAndLocalFactors §AL.3.2.3.  
Needed by 4 papers (not checked):

- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Rankin–Selberg local factor (local GL_m×GL_k, including nongeneric Langlands data)
- [Tomoyuki Abe, *Langlands correspondence for isocrystals and the existence of crystalline companions for curves*, Journal of the American Mathematical Society (2018)](https://www.ams.org/jams/2018-31-04/S0894-0347-2018-00898-7/): as Local L-factor of a pair (tensor of isocrystal or automorphic parameters; geometric Frobenius, T=Z^deg(x))
- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Rankin–Selberg local factor (GL_m times GL_n, extended via Langlands inducing data)
- [Kojiro Matsumoto, *On the potential automorphy and the local-global compatibility for the monodromy operators at p≠l over CM fields*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0079): as Local L- and epsilon-factors of pairs (L- and ε-factors of pairs for GL_n×GL_m and of tensor products of Weil–Deligne representations)

### Reductive group scheme

A reductive group scheme over S is a smooth affine group scheme of finite presentation whose geometric fibers are connected reductive algebraic groups, meaning their geometric unipotent radicals are trivial. A reductive model of a group over a function field includes a chosen identification of its generic fiber with that group.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [ReductiveGroups §9D.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower); [ReductiveGroupsPartII §RG2.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [ReductiveGroups §9D.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups).  
Status of the work: defined in ReductiveGroups §9D.7.  
Needed by 4 papers (checked):

- [Philippe Gille, Raman Parimala, *A local-global principle for twisted flag varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Reductive group scheme (reductive extension of a field group over a curve model)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Reductive group scheme (smooth affine integral GSpin model with connected reductive geometric fibers)
- [Najmuddin Fakhruddin, Chandrashekhar Khare, Stefan Patrikis, *Lifting and automorphy of reducible mod p Galois representations over global fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Reductive group scheme (split reductive identity component over coefficients; ambient smooth group may have prime-to-p component group)
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Reductive group scheme (bases Z_(p) and Z_p)

### Refined Gysin pullback

Also: Refined Gysin homomorphism.  
For a regular closed immersion i:X to Y of codimension c and any morphism Yprime to Y, the refined Gysin map sends CH_k(Yprime) to CH_(k-c)(X times_Y Yprime). It is defined by specializing cycles to the normal cone and then using the zero-section pullback of the pulled-back normal bundle; the regularity of i, not of its arbitrary base change, is required.

Built on: Complete intersection subscheme; Chow group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [VirtualFundamentalClass §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower); [VirtualFundamentalClassPartII §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (narrower).  
Needed by 4 papers (not checked):

- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Refined Gysin pullback (regular embeddings of schemes and DM stacks, especially smooth diagonals)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Refined Gysin homomorphism (rational Chow groups of DM stacks and arbitrary base change of a regular immersion)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Refined Gysin map (regular closed embeddings, applied to zero sections of obstruction bundle stacks)
- [Zhiyu Tian, *Local-global principle and integral Tate conjecture for certain varieties*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1054): as Gysin pullback to a point of a smooth parameter variety (pullback along a rational point t of smooth T: CH_{m+r}(X×T)→CH_r(X))

### Relative Lie algebra cohomology

Also: (g,K)-cohomology.  
For a (g,K)-module V, relative Lie algebra cohomology H^q(g,K;V) is the cohomology of Hom_K(Λ^q(g/k),V) with the Chevalley–Eilenberg differential, the alternating Lie-action and bracket-insertion terms. Equivariance is with respect to the whole specified group K, so it need not equal the relative Lie-algebra-pair version when K is disconnected.

Built on: (g,K)-module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticLocallySymmetricSpaces §ALS.F.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (same).  
Needed by 4 papers (not checked):

- [George Boxer, Frank Calegari, Toby Gee, *Cuspidal cohomology classes for GL_n(Z)*, Journal of the American Mathematical Society (2025)](https://math.uchicago.edu/~fcale/research.html): as Relative Lie algebra cohomology ((sl_n(C),O(n)), including disconnected compact components)
- [Weibo Fu, *Sharp bounds for multiplicities of Bianchi modular forms*, Annals of Mathematics 200 (2024), no. 1](https://annals.math.princeton.edu/2024/200-1/p03): as Relative Lie algebra cohomology (archimedean SL₂ factors with maximal compact subgroup and algebraic coefficients)
- [Akshay Venkatesh, *Derived Hecke algebra and cohomology of arithmetic groups*, Forum of Mathematics, Pi (2019)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/BADF0B03E07822811271129A9C7BEDED): as Relative Lie algebra cohomology (relative cohomology with trivial algebraic coefficients)
- [George Boxer, Frank Calegari, Toby Gee, *Cuspidal cohomology classes for GL_{h}(𝐙)*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1050): as Relative Lie algebra cohomology (g=sl_n(C), K=O(n) (disconnected), relative Chevalley–Eilenberg complex)

### Robba ring

For a complete nonarchimedean field K and a parameter t, the Robba ring consists of Laurent series over K converging on some annulus r<|t|<1 with r<1 depending on the series. It has the continuous derivation d/dt; a Frobenius lift, when required, is additional specified data.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.0.1 Laurent, Robba and Amice coefficient carriers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology); [PhiGammaModulesAndIwasawaCohomology §1.1 Components and affinoid annuli](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PhiGammaModulesAndIwasawaCohomology).  
Status of the work: defined in PadicDifferentialEquationsAndRigidCohomology §RD.0.1.  
Needed by 4 papers (checked):

- [Tomoyuki Abe, *Langlands correspondence for isocrystals and the existence of crystalline companions for curves*, Journal of the American Mathematical Society (2018)](https://www.ams.org/jams/2018-31-04/S0894-0347-2018-00898-7/): as Robba ring (one-variable Robba ring with chosen q-Frobenius lift)
- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Robba ring (relative cyclotomic Robba ring R_{A,K} with affinoid coefficients)
- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Robba ring (cyclotomic coefficient Robba ring R_(K,E))
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Robba ring (local Robba ring at infinity)

### Satake transform

Also: Normalized Satake isomorphism.  
For an unramified reductive group over a nonarchimedean local field, choose a hyperspecial K and a Borel B=TU and normalize Haar measure so K and U intersect K have volume one. The normalized Satake transform is S(f)(t)=delta_B(t)^(1/2) integral_U f(tu) du, identifying the spherical Hecke algebra with Weyl-invariant torus data, equivalently invariant functions on the dual Frobenius coset; a square root of the residue cardinality is part of the coefficient convention.

Built on: Spherical Hecke algebra; Quasi-split reductive group; Langlands dual group; Parabolic modulus character; Hyperspecial subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SmoothRepresentationsOfLocalGroups §SR.4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (same).  
Status of the work: defined in SmoothRepresentationsOfLocalGroups §SR.4.1.  
Needed by 4 papers (checked):

- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Satake transform (unramified places of a function field; split and pinned nonsplit Satake)
- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Satake transform (GL_n(E), symmetric Laurent polynomials with Z_i=q_F^(-2s_i))
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Satake transform (unramified unitary spherical Hecke algebras with square-root residue-cardinality coefficients)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Satake transform (Rational rank-one constant term for PGL_2, tensorized to Q[Div(X minus Sigma)]; retain the paper’s normalization)

### Self-dual Haar measure

Also: Self-dual additive measure.  
For a local field K and a nontrivial unitary additive character psi, the self-dual Haar measure is the positive Haar measure dx for which F_psi f(y)=integral_K f(x)psi(xy)dx satisfies F_psi² f(x)=f(-x). On a vector space use a specified nondegenerate symmetric pairing to identify it with its dual and impose the same Fourier-inversion normalization.

Built on: Local field; Schwartz–Bruhat function.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [AnalyticNumberTheoryPartII §5.3g Local characters, self-dual measures and Fourier inversion.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartII) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.0.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [AnalyticNumberTheoryPartII §5.3h Adelic Schwartz–Bruhat functions and Poisson summation.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartII) (narrower).  
Status of the work: defined in AnalyticNumberTheoryPartII §5.3g.  
Needed by 4 papers (not checked):

- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Self-dual additive measure (local additive characters and their adelic product)
- [Zhengyu Mao, Chen Wan, Lei Zhang, *Relative Langlands duality for some strongly tempered spherical varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-3): as Self-dual Haar measure (additive local measure for Fourier inversion f-hat-hat(x)=f(-x))
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Self-dual Haar measure (matrix-space Fourier transform with the fixed additive character and trace pairing)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Self-dual Haar measure (Haar measure on Herm_m(F_0) self-dual for ψ(tr(bb')), ψ unramified)

### Selmer group of an abelian variety

For an abelian variety A over a global field K and a positive integer n, Sel_n(A/K) is the subgroup of H_fppf¹(K,A[n]) whose restriction at each place v belongs to the image of A(K_v)/nA(K_v) under the local Kummer map. If n is prime to the characteristic this is ordinary Galois cohomology; the flat-cohomology convention includes inseparable torsion.

Built on: Abelian scheme; Kummer map.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [SelmerIwasawaCohomology §2.12a Abelian Kummer and Sha interfaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SelmerIwasawaCohomology) (narrower); [SelmerIwasawaCohomology §2.12 Passage from finite elliptic Selmer groups to `p^∞`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SelmerIwasawaCohomology) (narrower); [NoncommutativeAndEquivariantIwasawa §F.4 Selmer mapping fibres, Iwasawa cochains and control](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (narrower).  
Status of the work: defined in SelmerIwasawaCohomology §2.12a.  
Needed by 4 papers (checked):

- [Manjul Bhargava, Arul Shankar, Takashi Taniguchi, Frank Thorne, Jacob Tsimerman, Yongqiang Zhao, *Bounds on 2-torsion in class groups of number fields and integral points on elliptic curves*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Selmer group of an abelian variety (2-Selmer group over Q)
- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as Selmer group (Rational p-adic Selmer group of an elliptic curve over K_n)
- [Ashay A. Burungale, Ye Tian, *A rank zero p-converse to a theorem of Gross–Zagier, Kolyvagin and Rubin*, Annals of Mathematics 203 (2026), no. 1](https://annals.math.princeton.edu/2026/203-1/p01): as p-primary Selmer group (p-primary direct-limit Selmer group of an elliptic curve)
- [Francesc Castella, Giada Grossi, Jaehoon Lee, Christopher Skinner, *On the anticyclotomic Iwasawa theory of rational elliptic curves at Eisenstein primes*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-2): as p-primary Selmer group (p-primary Selmer groups over number fields and restriction limit over K_infinity)

### Shimura datum of abelian type

Also: Abelian-type Shimura datum.  
A Shimura datum (G,X) is of abelian type if there is a Shimura datum (G1,X1) of Hodge type and a central isogeny G1^der to G^der inducing an isomorphism of their adjoint Shimura data. The compatibility includes the adjoint conjugacy classes, not merely an isomorphism of adjoint algebraic groups.

Built on: Shimura datum; Shimura datum of Hodge type; Adjoint group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ShimuraVarieties §P.1 Pure data and special pairs](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same).  
Status of the work: defined in ShimuraVarieties §P.1.  
Needed by 4 papers (checked):

- [Mark Kisin, *Mod p points on Shimura varieties of abelian type*, Journal of the American Mathematical Society (2017)](https://people.math.harvard.edu/~kisin/preprints.html): as Abelian-type Shimura datum (general)
- [Mark Kisin, Georgios Pappas, *Integral models of Shimura varieties with parahoric level structure*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Shimura datum of abelian type (general)
- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Shimura datum of abelian type (general)
- [Rodolphe Richard, Andrei Yafaev, *Generalised André-Pink-Zannier conjecture for Shimura varieties of Abelian type*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__141_/): as Shimura datum of abelian type (pure datum admitting a Hodge-type derived central-isogeny cover)

### Siegel–Weil section

For a classical reductive dual pair with chosen Weil representation, evaluation at zero gives the Siegel–Weil map from Schwartz functions to the degenerate principal series at its distinguished parameter: Φ↦(g↦(ω(g)Φ)(0)). The inducing character and the distinguished parameter are those determined by the covariance of this function under the Siegel parabolic; extending it to a family in the induction parameter additionally chooses a standard section.

Built on: Weil representation; Siegel parabolic subgroup; Normalized parabolic induction; Schwartz–Bruhat function.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [MetaplecticAutomorphicForms §6.2 Siegel–Weil section](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [FunctionFieldArithmetic §7.5 Local Whittaker functions and densities](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionFieldArithmetic) (narrower).  
Status of the work: defined in MetaplecticAutomorphicForms §6.2.  
Needed by 4 papers (checked):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Siegel–Weil section (unitary doubling group and its central parameter)
- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Siegel–Weil section (unitary dual pair; center normalized to s=0)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Siegel–Weil section (evaluation at zero in the Weil representation and extension constant on the chosen maximal compact)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Siegel–Weil section (evaluation at zero in the Weil representation and extension constant on the chosen maximal compact)

### Skew-Hermitian form

For a left module over an algebra A with involution *, a skew-Hermitian form is biadditive and satisfies h(ax,by)=a h(x,y)b* and h(y,x)=-h(x,y)*; nondegeneracy is imposed separately. Over a commutative field this is linearity in the first variable and conjugate-linearity in the second. If A has a specified involution-invariant F-linear trace τ to a central fixed field F of characteristic different from two, then τ∘h is alternating; for a quadratic étale extension use its field/algebra trace.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [HermitianFormsAndLattices §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower); [HermitianFormsAndLattices §1.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower).  
Status of the work: defined in HermitianFormsAndLattices (Conventions).  
Needed by 4 papers (checked and corrected):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Skew-Hermitian form (split forms over a CM field)
- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Skew-Hermitian space (nondegenerate split skew-Hermitian space of dimension 2r)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Skew-Hermitian form (split rank-2n form with matrix [[0,I],[-I,0]])
- [Jaime Lust and Shaun Stevens, *On depth zero L-packets for classical groups*, Proceedings of the London Mathematical Society 121 (2020), 1083–1120](https://arxiv.org/abs/1611.08421): as Hermitian form (epsilon-Hermitian forms, epsilon=+1 or -1; semilinearity in the first variable)

### Smooth representation

A representation of a totally disconnected locally compact group is smooth if every vector has an open stabilizer. For a Lie group on a suitable locally convex space it is smooth if all orbit maps are smooth with the specified smooth representation topology; admissibility and moderate growth are additional conditions.

Built on: Smooth vector.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (same); [AutomorphicFormsOnReductiveGroups §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (same).  
Needed by 4 papers (not checked):

- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Smooth representation (totally disconnected groups and real Fréchet globalizations)
- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Smooth representation (locally profinite groups)
- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Smooth representation (totally disconnected p-adic groups)
- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as Smooth representation (smooth Λ-representations of G(E), G_b(E) and their derived category)

### Special divisor on an orthogonal Shimura variety

Also: Heegner divisor.  
For an integral orthogonal Shimura datum with lattice L and its Kuga–Satake family, Z(m,μ) parametrizes special quasi-endomorphisms in the discriminant coset μ∈L∨/L with quadratic norm m>0. These moduli cycles define divisors (with stack multiplicities), and linear combinations are formed using specified coefficients; the indexing uses the same quadratic-form normalization as L.

Built on: Orthogonal Shimura variety; Special endomorphism; Cartier divisor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ComplexMultiplicationAndExplicitReciprocityPartII §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexMultiplicationAndExplicitReciprocityPartII) (narrower); [GrossZagierAndArithmeticHeights §6.20a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (narrower).  
Status of the work: planned for GrossZagierAndArithmeticHeights, after §6.20a.  
Needed by 4 papers (checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Special divisor (positive norm m and discriminant coset μ, including integral models)
- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Special divisor (analytic positive-norm-vector cycles Z(m,mu) and Schwartz-weighted sums)
- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Special divisor (Schwartz-weighted divisors Z(m,φ) and discriminant-coset divisors Z(m,μ))
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Special divisor (positive integral norm m; moduli stack and its Cartier divisor image)

### Split classical group

A split classical reductive group is the split group scheme associated to a classical root datum, realized in the standard cases by GL_n or SL_n, by the isometry group of a perfect alternating form, or by the split special orthogonal group of a split quadratic form. Over Z use the smooth reductive Chevalley model for the chosen isogeny type; in residue characteristic two it must not be replaced without care by a naive determinant-one orthogonal matrix functor.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [ReductiveGroups §9B.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower); [ReductiveGroups §9B.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower); [HermitianFormsAndLattices §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower).  
Status of the work: defined in ReductiveGroups §9B.6.  
Needed by 4 papers (checked):

- [Gaëtan Chenevier, Olivier Taïbi, *Discrete series multiplicities for classical groups over Z and level 1 algebraic cusp forms*, Publications Mathématiques de l'IHÉS (2020)](https://pmihes.centre-mersenne.org/volume/PMIHES_2020__131_/): as Split classical group (split symplectic and special orthogonal integral models)
- [Wee Teck Gan, Michael Harris, Will Sawin, Raphaël Beuzart-Plessis, *Local parameters of supercuspidal representations*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Classical group (possibly nonsplit unramified symplectic, special orthogonal and unitary forms)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Special orthogonal group (arbitrary quadratic forms: special orthogonal group in characteristic zero)
- [Jaime Lust and Shaun Stevens, *On depth zero L-packets for classical groups*, Proceedings of the London Mathematical Society 121 (2020), 1083–1120](https://arxiv.org/abs/1611.08421): as Classical group (all classical isometry forms, including nonsplit unitary and orthogonal forms)

### Stable curve

Also: Stable relative curve; Stable model.  
A stable curve of genus g>1 over S is a proper flat finitely presented family with geometrically connected nodal fibers of arithmetic genus g and relatively ample dualizing sheaf. Equivalently every genus-zero component of the normalization has at least three special branches and every genus-one component at least one; a stable model is such a family with an identified generic fiber.

Built on: Ample line bundle; Projective morphism; Relative dualizing sheaf of a curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableReduction §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (same); [StableReduction §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (wider); [StableReduction §8.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (same).  
Needed by 4 papers (not checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Stable relative curve and stable model (unpointed relative genus g>1 and stable models)
- [William Y. Chen, *Nonabelian level structures, Nielsen equivalence, and Markoff triples*, Annals of Mathematics 199 (2024), no. 1](https://annals.math.princeton.edu/2024/199-1/p05): as Stable pointed curve (stable n-pointed genus-g curves for 2g−2+n>0)
- [David Urbanik, *Geometric G-functions and atypicality*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0079): as Stable curve (general: stable curves of genus g≥2 over algebraically closed fields and stable families)
- [Ananth N. Shankar, Jacob Tsimerman, *Abelian varieties not isogenous to Jacobians over global fields*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0016): as Stable curve of compact type (stable curves of compact type (dual graph a tree), genus ≥ 2)

### Strict formal module

Also: Strict O-module.  
Let O be the integer ring of a nonarchimedean local field and S an O-scheme with locally nilpotent uniformizer. A strict O-module is a p-divisible group, or its formal-group version, with O-action whose induced action on Lie agrees with the structural scalar action O to O_S; its O-height is its p-height divided by [Frac(O):Q_p] in mixed characteristic.

Built on: p-divisible group; Lie algebra of a group scheme.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [PELModuliPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower); [HilbertModularVarietiesAndShimuraCurves §R18.5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (narrower).  
Status of the work: defined in PELModuliPartII §0.1.  
Needed by 4 papers (not checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Strict module (p-divisible O_F0-module with structural action on Lie)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Strict local-integer module (strict O_F action on the tangent module; relative height and dimension conventions)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Formal O-module (strict O_F action on the tangent module; relative height and dimension conventions)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Strict formal module (strict O_F0-modules with an O_F-action extending the O_F0-action, relative height 2n and dimension n)

### Supersingular p-divisible group

A p-divisible group in characteristic p is supersingular if at every geometric point its rational Dieudonne isocrystal is isoclinic of slope 1/2 in the convention where the multiplicative group has slope 1. For a strict O-module use the relative Frobenius and the normalization v(pi_O)=1, so a standard slope-one-half block has F(e_1)=e_2 and F(e_2)=pi_O e_1.

Built on: p-divisible group; Rational Dieudonné module; Newton slope; Strict formal module.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [PELModuliPartII §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower); [AbelianVarietiesOverFiniteFields §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianVarietiesOverFiniteFields) (narrower).  
Status of the work: defined in PELModuliPartII §0.4.  
Needed by 4 papers (checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Supersingular p-divisible group (strict O_F0-module, relative slope 1/2 with v(pi_0)=1)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Supersingular p-divisible group (slope-one-half framing object in the specified relative Dieudonné normalization)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Supersingular formal module (strict formal O_F0-module with relative slope 1/2; absolute slope 1/(2[F_0:Q_p]))
- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Supersingular p-divisible group (Supersingular height-2n, dimension-n framing groups over an algebraically closed residue field)

### Symmetric monoidal infinity-category

Also: Symmetric monoidal ∞-category.  
A symmetric monoidal infinity-category is an infinity-category with a tensor product and unit together with coherently associative, unital and symmetric equivalences. Equivalently it is specified by the standard coCartesian-fibration description over finite pointed sets satisfying the Segal conditions; all coherence is part of the structure.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [EnhancedDerivedSheaves §E5:abstract.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (wider).  
Needed by 4 papers (not checked):

- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Symmetric monoidal infinity category (tensor structure on rational derived motive categories)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Monoidal infinity-category (associative monoidal categories, their actions, and symmetric refinements)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Symmetric monoidal infinity-category (homotopy coherent symmetric tensor categories)
- [Manuel Krannich, Alexander Kupers, *The Disc-structure space*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.25): as Symmetric monoidal infinity-category (Disc_d under disjoint union; presheaves under Day convolution)

### Symmetric-power automorphic lift

Also: Symmetric power lifting.  
A symmetric-power lift of an automorphic representation of GL₂ is an automorphic representation of GL_{m+1} whose local parameters at every place are the mth symmetric powers of the original parameters. For a Weil–Deligne pair (r,N) this means (Sym^m r,d Sym^m(N)); existence and cuspidality are additional assertions.

Built on: Automorphic representation; Local Langlands correspondence; Local component of an automorphic representation; Weil–Deligne representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [ModularityAndLanglandsExtensions §1.10 Symmetric power lifts `Sym^{n−1}π` over a number field](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularityAndLanglandsExtensions).  
Status of the work: defined in ModularityAndLanglandsExtensions §1.10.  
Needed by 4 papers (checked):

- [James Newton, Jack A. Thorne, *Symmetric power functoriality for Hilbert modular forms*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.4): as Symmetric power lifting (cuspidal lifts from GL₂ to GL_{m+1})
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Symmetric-power automorphic lift (cuspidal symmetric power; Galois characterization in algebraic case and finite-place parameters in mixed-parity case)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Symmetric power lifting (matching local parameters at every place)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms, II*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Symmetric power lifting (all-place symmetric power lift over a number field)

### Underlying topological space of a small v-sheaf

Also: Underlying topological space of a diamond; Underlying topological space of a v-sheaf.  
For a small v-sheaf Y, its underlying point set consists of maps Spa(C,C+)→Y from algebraically closed perfectoid fields, modulo the equivalence generated by common valued extensions over Y. Its topology is the quotient topology induced by a surjective perfectoid presentation X→Y; for a diamond X/R this is |X|/|R|.

Built on: Small v-sheaf; Diamond; Perfectoid space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondsAndVStacks §D4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (wider); [DiamondsAndVStacks §D4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower).  
Needed by 4 papers (not checked):

- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Underlying topological space of a diamond (diamond: quotient topology from a pro-étale presentation); Underlying topological space of a small v-sheaf (general small v-sheaf)
- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Underlying space of a v-sheaf (underlying topological space of a small v-sheaf)
- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Underlying topological space of a diamond (diamond presentation quotient); Underlying topological space of a small v-sheaf (small v-sheaves)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Underlying topological space of a v-stack (small v-stacks such as Bun_G and Gr_G)

### Unitary similitude group

Also: General unitary group.  
The unitary similitude group of a hermitian module consists of its linear automorphisms g together with a base scalar c such that h(gx,gy)=c h(x,y). For an integral lattice use the corresponding group functor on base algebras, specifying whether the multiplier is in the base or in a restriction-of-scalars torus.

Built on: Self-dual lattice; Similitude group; Skew-Hermitian form; Unitary group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PELModuli §M0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (wider); [IgusaVarietiesAndTorsionConcentration §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IgusaVarietiesAndTorsionConcentration) (narrower); [HodgeClassesForJacquetLanglands §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeClassesForJacquetLanglands) (narrower); [PELModuli §M0.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower); [ReductiveGroupsPartIII §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartIII) (narrower); [PotentialAutomorphyDworkMotivesPartII §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialAutomorphyDworkMotivesPartII) (narrower).  
Needed by 4 papers (not checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Unitary similitude group (one common multiplier over the base Z)
- [Atsushi Ichino, Kartik Prasanna, *Hodge classes and the Jacquet–Langlands correspondence*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Unitary similitude group (hermitian space over a CM extension)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Unitary similitude group (restriction of scalars with rational common similitude multiplier)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Unitary similitude group (GU(V) with multiplier in F0^×, and the rational group with multiplier in Q^×)

### Unramified reductive group

A connected reductive group over a nonarchimedean local field F is unramified if it is quasi-split over F and splits over a finite unramified extension. Equivalently it admits a reductive model over the valuation ring; splitting over an unramified extension alone does not impose quasi-splitness.

Built on: Quasi-split reductive group; Reductive group scheme; Hyperspecial subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ReductiveGroupsPartII §RG2.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same).  
Status of the work: defined in ReductiveGroupsPartII §RG2.3.1.  
Needed by 4 papers (checked):

- [Mark Kisin, Georgios Pappas, *Integral models of Shimura varieties with parahoric level structure*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Unramified reductive group (groups over Q_p)
- [Dan Ciubotaru, Michael Harris, *On the generalized Ramanujan and Arthur conjectures over function fields*, Annals of Mathematics 204 (2026), no. 2](https://annals.math.princeton.edu/2026/204-2/p03): as Unramified reductive group (groups over nonarchimedean local function fields)
- [Wee Teck Gan, Michael Harris, Will Sawin, Raphaël Beuzart-Plessis, *Local parameters of supercuspidal representations*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Unramified reductive group (nonarchimedean local field)
- [Stéphane Bijakowski, Vincent Pilloni, Benoît Stroh, *Classicité de formes modulaires surconvergentes*, Annals of Mathematics 183 (2016), no. 3](https://annals.math.princeton.edu/2016/183-3/p05): as Unramified reductive group (unramified reductive group over Q_p)

### Vector-valued modular form

Fix a finite-dimensional complex representation of a finite-index modular subgroup or its metaplectic lift, and a compatible integral or half-integral weight; require the stated transformation law and holomorphy on the upper half-plane. At each cusp choose a normalized logarithm of its monodromy, with eigenvalue real parts in [0,1), and use the resulting generalized q-expansion, allowing polynomial logarithmic factors: weak holomorphy means a finite principal part, holomorphy means no negative-real-exponent terms and bounded zero-real-exponent terms, and cuspidality means decay to zero. A convention requiring only exponential growth, such as the specified PSL2(Z) case, must be labelled separately from holomorphy at cusps.

Built on: Metaplectic group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [QSeriesPartitionsAndMockModularForms §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QSeriesPartitionsAndMockModularForms) (same); [ModularFormsPartII §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularFormsPartII) (narrower).  
Status of the work: defined in QSeriesPartitionsAndMockModularForms §8.1.  
Needed by 4 papers (checked and corrected):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Vector-valued modular form (Weil-representation coefficients, including half-integral weights)
- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Weakly holomorphic modular form (weakly holomorphic scalar and Weil-representation-valued forms); Cusp form (cusp forms, including half-integral weights); Vector-valued slash operator (weight-k slash action phi^(−2k) rho^(−1) on representation-valued functions)
- [Frank Calegari, Vesselin Dimitrov, Yunqing Tang, *The unbounded denominators conjecture*, Journal of the American Mathematical Society (2025)](https://math.uchicago.edu/~fcale/research.html): as Vector-valued modular form (PSL2(Z), semisimple rho(T), and exponential growth in vertical strips; image need not be finite)
- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Vector-valued weakly holomorphic modular form (weakly holomorphic forms of conjugate Weil type, including metaplectic weights)

### Vertex lattice

Also: Almost self-dual lattice.  
For a hermitian space over a local field extension and a chosen uniformizer pi, an integral vertex lattice is a lattice Lambda with pi Lambda-sharp contained in Lambda contained in Lambda-sharp. Its type is the dimension of Lambda-sharp/Lambda over the residue field; the dual convention instead uses pi Lambda contained in Lambda-sharp contained in Lambda, and must be stated when adopted.

Built on: Hermitian lattice.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (same); [PELModuliPartII §3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower).  
Needed by 4 papers (not checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Vertex lattice (ramified unitary integral convention; type dim_kappa(Lambda-sharp/Lambda))
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Vertex lattice (πL^∨⊂L⊂L^∨, type length(L^∨/L))
- [Jaime Lust and Shaun Stevens, *On depth zero L-packets for classical groups*, Proceedings of the London Mathematical Society 121 (2020), 1083–1120](https://arxiv.org/abs/1611.08421): as Almost self-dual lattice (general)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Vertex lattice (unramified unitary case L⊂L^∨⊂π^{-1}L (equivalently πL^∨⊂L⊂L^∨), type t=dim_{F_{q²}}(L^∨/L), 0≤t≤n)

### Weight of a reductive group

Also: Algebraic weight; Character weight.  
For a split reductive group with maximal torus T, an algebraic weight is a character in X*(T), and its differential is a linear functional on Lie(T); scalar extension of the weight lattice allows nonintegral Lie-algebra weights. A choice of Borel fixes positive roots and dominance by nonnegative simple-coroot pairings, while the shifted Weyl action is w dot lambda=w(lambda+rho)−rho with rho half the positive roots. Integral highest weights and arbitrary scalar-valued weights must be distinguished.

Built on: Abstract root datum of a reductive group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ReductiveGroups §10A](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower); [LieHighestWeight §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieHighestWeight) (narrower); [ShimuraData §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (narrower); [LieHighestWeight §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieHighestWeight) (narrower); [ArithmeticLocallySymmetricSpaces §ALS.F.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower); [PotentialAutomorphyInfrastructure §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialAutomorphyInfrastructure) (narrower); [GL2AutomorphicRepresentationsAndTransfer §R16.6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GL2AutomorphicRepresentationsAndTransfer) (narrower); [HigherHidaAndColemanTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HigherHidaAndColemanTheory) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 4 papers (checked):

- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Weight (GSp4 triples (k1,k2;c), parity c=k1+k2 mod 2, and the paper’s opposite G-dominance convention)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Highest weight (dominant integral GL_n tuples at each embedding; upper-triangular Borel)
- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Cohomological weight (cohomological GL_2 and CM-torus weights with parity and determinant-twist conventions)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Dominant weight (dominant integral Hodge-Levi weight using opposite Borel)

### Weil index

Also: Weil constant.  
For a nondegenerate quadratic form Q over a local field of characteristic different from two and a nontrivial unitary additive character ψ, set B(x,y)=Q(x+y)−Q(x)−Q(y). With B-self-dual measure and Fourier kernel ψ(B(x,y)), the Weil index γ(Q,ψ) is the unit-modulus constant in the distributional identity Fourier(ψ∘Q)(y)=γ(Q,ψ)ψ(−Q(y)). Normalized one-dimensional ratios such as γ(aQ,ψ)/γ(Q,ψ), and products over places, must be specified separately.

Built on: Automorphic additive character; Schwartz–Bruhat function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [MetaplecticAutomorphicForms §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (same).  
Status of the work: defined in MetaplecticAutomorphicForms §2.1.  
Needed by 4 papers (checked):

- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Weil index (trace quadratic form of a hermitian space, prescribed Weyl-action normalization)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Weil index (scalar fixed by the unitary Fourier-transform law)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Weil index (quadratic Gaussian factors and their normalized ratios)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Weil index (hermitian trace form with the cited local normalization and adelic product)

### 2-fiber product of stacks

Also: 2-fibre product; Fibre product of stacks; Fiber product of stacks; 2-pullback; Cartesian diagram of stacks.  
For morphisms f:X→Z and g:Y→Z of stacks in groupoids over a site, the 2-fibre product X×_Z Y is the stack whose objects over U are triples (x,y,α) with x∈X(U), y∈Y(U) and α:f(x)≅g(y) in Z(U), and whose morphisms are pairs of morphisms compatible with α. It is the 2-categorical pullback, defined up to equivalence, and is algebraic when X, Y and Z are algebraic stacks.

Built on: Stack in groupoids; Algebraic stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [DiamondsAndVStacks §D0.26](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower); [CountingBundlesAndHallAlgebrasOfCurves §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Needed by 3 papers (not checked):

- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Fiber product of stacks (base change of stacks, including restriction to a leg base)
- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Fiber product of stacks (general)
- [Jakub Witaszek, *Relative semiampleness in mixed characteristic*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0053): as Homotopy fibre of a functor of groupoids (2-fibre A×_B{b} of a functor of groupoids over an object b)

### Abelian subvariety

An abelian subvariety of an abelian variety A over a field k is a closed subgroup scheme B that is itself an abelian variety over k. Equivalently it is a smooth geometrically connected proper subgroup; connected reduced subgroups in characteristic zero satisfy these conditions, while reducedness alone over imperfect fields is not a substitute for smoothness.

Built on: Abelian scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [AbelianSchemesAndArithmeticModuli §A6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (same); [AbelianSchemesAndArithmeticModuli §A6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (same).  
Status of the work: defined in AbelianSchemesAndArithmeticModuli §A6.3.  
Needed by 3 papers (checked):

- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Abelian subvariety (closed connected reduced subgroup in characteristic zero)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Abelian subvariety (closed connected subgroup variety with its induced abelian structure)
- [Alexander Smith, *Algebraic integers with conjugates in a prescribed distribution*, Annals of Mathematics 200 (2024), no. 1](https://annals.math.princeton.edu/2024/200-1/p02): as Abelian subvariety (abelian subvarieties defined over the finite ground field)

### Absolute prismatic site

For a p-adic formal scheme X, the absolute prismatic site has bounded prisms (A,I) with a map Spf(A/I)→X, contravariantly in prism morphisms. Covers are generated by derived (p,I)-completely faithfully flat prism maps (A,I)→(B,IB), with the target complete; for X=Spf R the structure map is R→A/I.

Built on: Bounded prism; Adic formal scheme; Adically completely flat algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [PrismaticCohomologyPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (same); [PrismaticCohomology §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomology) (narrower).  
Status of the work: defined in PrismaticCohomologyPartII §4.1.  
Needed by 3 papers (checked):

- [Johannes Anschütz, Arthur-César Le Bras, *Prismatic Dieudonné Theory*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Absolute prismatic site (absolute site over p-complete affine R)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Absolute prismatic site (absolute prismatic site over a p-complete ring)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Prismatic site (bounded absolute site and relative slice over a fixed prism)

### Adequate subgroup

A finite subgroup G⊂GL(V) over an algebraically closed field k of characteristic p is adequate in the original sense if H⁰(G,ad⁰V)=H¹(G,ad⁰V)=H¹(G,k)=0 and its semisimple elements span End_k(V). Here ad⁰V is the trace-zero endomorphism module with conjugation action.

Built on: Semisimplification of a representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticGaloisRepresentations §7.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (wider).  
Needed by 3 papers (not checked):

- [James Newton, Jack A. Thorne, *Symmetric power functoriality for Hilbert modular forms*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.4): as Adequate subgroup (finite characteristic-p subgroups in dimensions prime to p)
- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Adequate subgroup (modified adequacy of Thorne Definition 2.20, permitting p to divide n)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Adequate subgroup (original adequacy; characteristic l not dividing dimension)

### Affine Schubert variety

In an affine Grassmannian LG/L+G, the affine Schubert variety associated to a dominant cocharacter mu is the reduced closure of the positive-loop orbit of mu(t). More generally affine flag Schubert varieties are the reduced orbit closures indexed by the appropriate affine Weyl double cosets; choose the fpqc, perfect, or v-sheaf realization to match the loop geometry.

Built on: de Rham affine Grassmannian; Loop group; Cocharacter; Affine Weyl group.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [GeometricSatakeAndFusion §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower).  
Status of the work: defined in GeometricSatakeAndFusion §0.6.  
Needed by 3 papers (not checked):

- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Affine Schubert variety (minuscule generic Schubert locus and its integral closure)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Witt vector Schubert variety (reduced perfect Schubert varieties and finite unions of them in the Witt-vector affine flag variety, descended to finite residue fields)
- [Ian Gleason, João Lourenço, *Tubular neighborhoods of local models*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0028): as Affine Schubert variety (B_dR^+ Schubert diamond Gr_{G,μ}⊂Gr_{G,E} over Spd E (relative position ≤ μ at every geometric point); classical affine Schubert variety in equal characteristic)

### Algebraic modular form

Also: Algebraic automorphic form.  
Let G be a reductive group over a number field compact at the archimedean places modulo its center, let K be a compact open finite-adelic subgroup, and let W be a coefficient module with a specified K-action. An algebraic modular form of level K and weight W is a function f:G(A_f)→W satisfying f(γgk)=k^(−1)f(g) for γ∈G(F), with the stipulated central-character condition if needed. Varying the level at a prime and taking the direct limit gives the locally constant function realization at fixed tame level, with right translation and Hecke actions.

Built on: Compact open level subgroup; Spherical Hecke algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicFormsOnReductiveGroups §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (same); [PotentialAutomorphyInfrastructurePartII §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialAutomorphyInfrastructurePartII) (narrower); [AdelicUnitaryGroupsAndAlgebraicModularForms §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/AdelicUnitaryGroupsAndAlgebraicModularForms) (narrower).  
Needed by 3 papers (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Algebraic modular form (mod-p scalar-valued forms at fixed tame level on a totally definite unitary group)
- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Algebraic automorphic form (definite quaternionic forms of trivial weight with residual coefficients)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Algebraic automorphic form (definite unitary groups; coefficient modules acted on by the finite level)

### Ample line bundle

A line bundle L on a scheme is ample if the nonvanishing loci of sections of positive tensor powers of L that are affine form a basis for its topology. Relative ampleness means this property over affine opens of the base; on a projective scheme over a field it is equivalent to some positive tensor power being very ample.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [DynamicalDegreesOfRationalMaps §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (narrower).  
Status of the work: defined in AlgebraicModuliForArithmeticGeometryPartII §1.7.  
Needed by 3 papers (not checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Ample line bundle (relative projective schemes)
- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Polarization (polarization of a projective variety, with no primitivity assumption)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Relatively ample line bundle (relative ampleness over the base curve)

### Anderson module

Also: Anderson A-module; Drinfeld module in dimension one.  
Let A be the ring of functions on a smooth projective curve over F_q regular away from a fixed point ∞ and let ι:A→R be a field-valued structural map; an Anderson A-module is an action E:A→End_{F_q}(G_a^d)=M_d(R){τ}, not entirely of τ-degree zero, with ∂E_a−ι(a)I nilpotent for every a. Its R′-points are (R′)^d with a acting by the corresponding additive polynomial E_a; dimension one gives a Drinfeld module, and generic characteristic means ι is injective.

Built on: Skew power series ring.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [DrinfeldModulesAndTModulesPartII §Anderson t-modules and logarithmic subspaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DrinfeldModulesAndTModulesPartII) (narrower).  
Status of the work: planned for DrinfeldModulesAndTModulesPartII, after §0.0.  
Needed by 3 papers (not checked):

- [Bruno Anglès, Tuan Ngo Dac, Floric Tavares Ribeiro, *A class formula for admissible Anderson modules*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/229-2): as Anderson module (dimension d, generic characteristic, coefficients integral over A); Drinfeld module (dimension one: Drinfeld module); Anderson-module points (functor of points with the induced A-action)
- [Chieh-Yu Chang, Yen-Tsung Chen, Yoshinori Mishiba, *On Thakur's basis conjecture for multiple zeta values in positive characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as t-module (Anderson F_q[t]-module in generic characteristic t maps to theta)
- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Carlitz module (Carlitz module over F_q(t): dimension one, C_t=t+tau); Drinfeld module (dimension-one generic-characteristic Drinfeld module, including full CM by O_K of degree equal to rank)

### Anisotropic reductive group

Also: Anisotropic group; Anisotropic algebraic group; Anisotropic torus.  
A connected reductive group over F is anisotropic if it contains no nontrivial F-split torus, equivalently its F-split rank is zero. This includes the center; anisotropic modulo center is the different condition that its adjoint group have F-split rank zero.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [AdditivePolynomialsAndWoundUnipotentGroups §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdditivePolynomialsAndWoundUnipotentGroups) (narrower); [BallQuotientsAndComplexHyperbolicLattices §11.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (narrower).  
Status of the work: planned for ReductiveGroups, after §7.3.  
Needed by 3 papers (not checked):

- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Anisotropic group (general)
- [Ilya Khayutin, *Joint equidistribution of CM points*, Annals of Mathematics 189 (2019), no. 1](https://annals.math.princeton.edu/2019/189-1/p04): as Anisotropic torus (one-dimensional tori over Q or R)
- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Anisotropic group (connected reductive groups over a number field)

### Archimedean L-factor

Also: Archimedean gamma factor.  
The archimedean L-factor of a Weil parameter is the product of gamma factors determined by its irreducible summands and their exponents. The normalization is Γ_R(s)=π^{−s/2}Γ(s/2) and Γ_C(s)=2(2π)^{−s}Γ(s), with the appropriate shifts for each summand.

Built on: Local Weil group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicLFunctionsAndLocalFactors §AL.1.4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (same); [LevelOneAutomorphicFormsForClassicalGroups §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LevelOneAutomorphicFormsForClassicalGroups) (narrower); [PeriodsAndSpecialValues §PS.1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PeriodsAndSpecialValues) (wider); [AutomorphicLFunctionsAndLocalFactors §AL.1.4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower).  
Needed by 3 papers (not checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Gamma factor (Weil parameters at real and complex places)
- [Gaëtan Chenevier, Olivier Taïbi, *Discrete series multiplicities for classical groups over Z and level 1 algebraic cusp forms*, Publications Mathématiques de l'IHÉS (2020)](https://pmihes.centre-mersenne.org/volume/PMIHES_2020__131_/): as Archimedean L-factor (real Weil parameters I_w, including I_0=1 plus sign)
- [George Boxer, Frank Calegari, Toby Gee, Vincent Pilloni, *Abelian surfaces over totally real fields are potentially modular*, arXiv:1812.09269](https://arxiv.org/abs/1812.09269): as Gamma factor (Hasse–Weil gamma factors from Hodge types and real conjugation; alternating product for zeta)

### Arithmetic Cartier divisor

An arithmetic Cartier divisor on an arithmetic variety consists of a Cartier divisor D and a conjugation-invariant Green function g_D such that g_D+log|f| extends continuously where f is a local equation of D. In the norm convention g_div(s)=−log||s||, effectivity requires both D≥0 and g_D≥0, and strict effectivity adds strict positivity at infinity.

Built on: Complex analytification; Hermitian algebraic line bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArakelovGeometryAndAbelianHeightsPartII §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (same); [ArakelovGeometryAndAbelianHeightsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (same); [ArakelovGeometryAndAbelianHeightsPartII §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (same); [ArakelovGeometryAndAbelianHeights §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (narrower).  
Needed by 3 papers (not checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Arithmetic Cartier divisor (continuous Green functions, rational coefficients)
- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Arithmetic divisor (smooth Green function in the squared-norm convention)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Arithmetic divisor (Q-linear combinations (Z,(g_{Z,ν})_ν) on a regular arithmetic RSZ model, Green functions with logarithmic singularities)

### Arithmetic Chow group

For a regular arithmetic variety, an arithmetic cycle of codimension p consists of a codimension-p algebraic cycle and a Green current whose dd^c plus the cycle current is smooth. The arithmetic Chow group quotients these pairs by arithmetic rational equivalences and the standard ∂- and ∂̄-exact current relations; in codimension one this is divisors with smooth Green functions modulo (div f,−log|f|²).

Built on: Arithmetic Cartier divisor; Green function for a divisor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeightsRationalPointsAndObstructions §5.17a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (same); [ArakelovGeometryAndAbelianHeights §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (narrower).  
Needed by 3 papers (not checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Arithmetic Chow group (codimension one on arithmetic stacks, squared-norm principal pairs)
- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Arithmetic cycle (arithmetic cycle representatives before passage to rational equivalence)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Arithmetic Chow group (codimension one, Q-coefficients, modulo (div f,(−log|f|_ν²)_ν); admissible and vertical subgroups)

### Arithmetic fundamental exact sequence

For a geometrically connected scheme X over K under the usual hypotheses for the homotopy exact sequence, its pointed étale fundamental groups form 1→π₁(X_Kbar)→π₁(X)→G_K→1. The maps are induced by geometric base change and the structure morphism, with compatible geometric basepoints.

Built on: Étale fundamental group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EtaleCohomologyFoundations §F.0.A2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (same).  
Needed by 3 papers (not checked):

- [L. Alexander Betts, Jakob Stix, *Galois sections and p-adic period mappings*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.2): as Arithmetic fundamental exact sequence (smooth projective geometrically connected curves)
- [Giulio Bresciani, *On the birational section conjecture with strong birationality assumptions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-1): as Arithmetic fundamental exact sequence (general)
- [Alexander Schmidt, Jakob Stix, *Anabelian geometry with étale homotopy types*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p05): as Arithmetic fundamental group augmentation (augmentation to G_k and geometric fundamental kernel)

### Arithmetic height pairing

Also: Beilinson–Bloch height pairing.  
For homologically trivial cycles of complementary codimensions p and d+1−p on a smooth projective d-fold over a number field, the arithmetic height pairing is the arithmetic degree of the product of suitable arithmetic extensions, using normalized Green currents at infinity and intersection terms at finite places. Proper intersection or a moving construction and the chosen archimedean normalization are part of the definition; it is extended bilinearly where defined.

Built on: Arithmetic Chow group; Arithmetic intersection number; Green function for a divisor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MotivesAndAlgebraicCycles §7.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §7.17.  
Needed by 3 papers (not checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Arithmetic height pairing (Gillet–Soulé pairing of normalized higher Heegner cycles with extra (−1)^κ sign)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Beilinson height pairing (Beilinson–Bloch ℓ-adic height on the specified homologically trivial subgroup, C⊗Q Q_ℓ-valued Hermitian extension)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Beilinson–Bloch height pairing (Beilinson–Bloch ℓ-adic height on the specified homologically trivial subgroup, C⊗Q Q_ℓ-valued Hermitian extension)

### Arithmetic homogeneous space

Also: space of lattices; Γ\G(R) for an arithmetic lattice; X_n=PGL_n(Z)\PGL_n(R).  
For a linear algebraic group G over Q and an arithmetic subgroup Γ⊂G(Q), the arithmetic homogeneous space is the coset space Γ\G(R) with the quotient topology and the right action of G(R); when Γ is a lattice it carries the G(R)-invariant probability measure. Example: X_n=PGL_n(Z)\PGL_n(R), the space of full-rank lattices in R^n up to homothety (SL_n(Z)\SL_n(R): unimodular lattices).

Built on: Arithmetic subgroup; Lattice in a locally compact group; Invariant measure on a lattice quotient.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ProbabilisticAndMetricNumberTheory §4.9a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProbabilisticAndMetricNumberTheory) (wider); [ProbabilisticAndMetricNumberTheory §4.9b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProbabilisticAndMetricNumberTheory) (narrower); [AdelicAlgebraicGroups §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower); [SmoothBundlesConnections §B1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (wider).  
Needed by 3 papers (not checked):

- [Robert J. Lemke Oliver, Jesse Thorner, Asif Zaman, *An approximate form of Artin’s holomorphy conjecture and non-vanishing of Artin \(L\)-functions*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01232-2): as Arithmetic homogeneous space (X_n=PGL_n(Z)\PGL_n(R) with right PGL_n(R)-action)
- [Sam Chow, Lei Yang, *Effective equidistribution for multiplicative Diophantine approximation on lines*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01233-1): as Space of unimodular lattices (SL(3,R)/SL(3,Z) identified with the space X_3 of unimodular lattices in R^3 via gΓ↦gZ^3 (left-coset convention))
- [Timothée Bénard, Weikun He, Han Zhang, *Khintchine dichotomy for self-similar measures*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1070): as Smooth manifold structure on a quotient of a Lie group by a discrete subgroup (G/Λ for a (not necessarily arithmetic) lattice Λ in SL_2(R), with the quotient smooth structure)
