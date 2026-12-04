# Number theory: definitions 1801 to 1838 of 1838

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Weakly special closure

For an irreducible subset Y of a pure Shimura variety or of its uniformizing domain, its weakly special closure, when defined, is the smallest weakly special subvariety containing Y. Containment is ordered by inclusion, and upstairs one uses the corresponding irreducible domain lifts; in the usual irreducible analytic setting the minimal closure is uniquely determined.

Built on: Weakly special subvariety of a Shimura variety.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [AbelianSchemesAndArithmeticModuliPartII §B3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuliPartII); [AbelianSchemesAndArithmeticModuliPartII §B3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuliPartII).  
Needed by 1 paper (not checked):

- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Weakly special closure (irreducible analytic subset of a Shimura domain)

### Weierstrass point

On a smooth projective curve of genus g≥2 over an algebraically closed field of characteristic zero, a point is Weierstrass if its sequence of pole-order gaps differs from 1,2,...,g, equivalently some nonconstant rational function has its only pole there of order at most g. On a hyperelliptic curve these points are exactly the ramification points of the degree-two map to P^1.

Built on: Hyperelliptic curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicCurves §11.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicCurves) (same); [HyperellipticCurves §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperellipticCurves) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Weierstrass point (the six ramification points of a genus-two hyperelliptic curve)

### Weierstrass polydisc

For a pure m-dimensional analytic set X in a neighborhood of a closed polydisc Δ_z×Δ_w with dim z=m, a Weierstrass polydisc is one for which X avoids the vertical boundary closure(Δ_z)×∂Δ_w. The induced projection X∩(Δ_z×Δ_w)→Δ_z is finite proper; its degree counts fibers with analytic multiplicity.

Built on: Complex analytic set; Finite holomorphic map.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ComplexKahlerGeometry §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry).  
Needed by 1 paper (not checked):

- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Weierstrass polydisc (leaf-ball polydiscs with unitary changes of the chosen coordinates)

### Weight filtration of a mixed adic sheaf

Also: Weight filtration of an ℓ-adic sheaf.  
For a mixed adic sheaf with integral weights, a weight filtration is a finite increasing filtration W by subsheaves such that Gr_i^W is pointwise pure of weight i. In the lisse setting the filtration is required to have lisse terms and graded pieces; a morphism is strict for W if its image of W_i equals its image intersected with W_i of the target.

Built on: Mixed adic sheaf; Lisse ℓ-adic sheaf; Frobenius purity.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DeligneWeightsAndPurity §8.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (narrower).  
Needed by 1 paper (not checked):

- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Weight filtration (lisse ι-mixed sheaves with integer weights)

### Weight filtration of a mixed Hodge structure

A rational mixed Hodge structure on H consists of an increasing rational filtration W and a decreasing filtration F on H⊗C such that Gr_n^W with its induced F is a pure Hodge structure of weight n. Its weight filtration is W; for an algebraic variety the canonical mixed Hodge structure on singular cohomology supplies this filtration, with purity meaning a decomposition into types (p,q) satisfying p+q=n.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MotivicEtaleKTheory §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicEtaleKTheory) (narrower); [MixedHodgeModulesAndIrregularHodgeTheory §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (wider).  
Needed by 1 paper (not checked):

- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Weight filtration on singular cohomology (canonical rational W on H^i(X(C),Q), characterized through good finite-field specializations)

### Weight of an algebraic representation

Also: Torus weight.  
For a split torus T acting algebraically on a finite-dimensional vector space V, a weight is a character chi:T→G_m whose weight subspace V_chi={v:tv=chi(t)v} is nonzero. Its multiplicity is dim V_chi; for a representation of a reductive group one restricts to a maximal torus over a splitting field and records the weights with their character-lattice identification and Weyl/Galois actions as appropriate.

Built on: Algebraic torus; Algebraic representation; Maximal torus.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroups §10A](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (same); [ClassicalGroups §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ClassicalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Rodolphe Richard, Andrei Yafaev, *Generalised André-Pink-Zannier conjecture for Shimura varieties of Abelian type*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__141_/): as Weight of a representation (finite set of geometric maximal-torus weights, ignoring multiplicities)

### Weight-k hyperbolic Laplacian

Also: Hyperbolic Laplacian; Weight-k Laplacian.  
On the upper half-plane z=x+iy in the unitary weight-k convention, the weight-k hyperbolic Laplacian is Delta_k=-y^2(partial_x^2+partial_y^2)+i k y partial_x. It acts on functions with the compatible weight-k automorphy factor; for k=0 it is the nonnegative-sign Laplace–Beltrami operator of the metric (dx^2+dy^2)/y^2.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MaassForms §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MaassForms) (same); [MetaplecticAutomorphicForms §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [AutomorphicSpectralTheory §1.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Needed by 1 paper (not checked):

- [W. Duke, Ö. Imamoḡlu, Á. Tóth, *Geometric invariants for real quadratic fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p08): as Hyperbolic Laplacian (weights 0 and 1/2; eigenvalues 1/4+r^2 and 1/4+r^2/4)

### Weighted coefficient height

For a coefficient vector (a₁,…,a_n) with positive weights w_i and a specified absolute value, its weighted coefficient height is max_i |a_i|^(1/w_i). For a monic polynomial x^n+a₁x^(n−1)+⋯+a_n the standard root-scaling weights are w_i=i; this is a local coefficient height, not the absolute projective Weil height.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ArithmeticStatisticsPartI §0.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartI) (narrower); [ClassicalArithmeticCompletion §3.37](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower).  
Needed by 1 paper (not checked):

- [Manjul Bhargava, Arul Shankar, Xiaoheng Wang, *Squarefree values of polynomial discriminants I*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Weighted coefficient height (general)

### Weil group of a scheme

For a connected scheme X over F_q with geometric basepoint, W(X) is the inverse image of the subgroup generated by arithmetic Frobenius in Gal(F̄_q/F_q) under π₁^et(X)→Gal(F̄_q/F_q). Its geometric kernel has the profinite topology and its image in Z has the discrete topology; geometric Frobenius is the inverse convention.

Built on: Arithmetic fundamental exact sequence; Frobenius element.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DeligneWeightsAndPurity §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (same); [EtaleCohomologyFoundations §F.0.A2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (same).  
Needed by 1 paper (not checked):

- [Tomoyuki Abe, *Langlands correspondence for isocrystals and the existence of crystalline companions for curves*, Journal of the American Mathematical Society (2018)](https://www.ams.org/jams/2018-31-04/S0894-0347-2018-00898-7/): as Weil group of a scheme (connected finite-field schemes, componentwise when disconnected)

### Weil parameter variety

Also: Parameter variety; Variety of semisimple Weil parameters.  
Fix a dual reductive group with pinned Weil action and a finite inertial quotient compatible with that action. The corresponding Weil-parameter scheme parametrizes cocycles with that inertial data and a variable Frobenius satisfying the Weil conjugation relations; its affine quotient by dual-group conjugation has closed points represented by completely reducible parameters. Allowing all admissible finite inertial data gives the componentwise parameter space, with regular functions interpreted compatibly with the chosen union or limit model.

Built on: L-group; Local Weil group; Local Langlands parameter.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [LanglandsParameterStacks §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (narrower); [SmoothRepresentationsOfLocalGroups §SR.6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 1 paper (not checked):

- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Parameter variety (characteristic-zero parameter space, componentwise over bounded inertial data)

### Weil restriction

Also: Restriction of scalars.  
For a morphism S′→S and an S′-scheme X, the Weil restriction is the functor on S-schemes T↦Hom_(S′)(T×_S S′,X). When representable it denotes the representing S-scheme, carrying induced group structure if X is a group scheme; representability is a hypothesis, not automatic for arbitrary X.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (wider); [AbelianSchemesAndArithmeticModuli §A6.30](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (same); [ReductiveGroupsPartII §RG2.0a.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [ReductiveGroupsPartII §RG2.0a.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Restriction of scalars (restriction of scalars for GL_m over E/F)

### Weil–Deligne inertial type

Fix a local Weil norm, here |Frob_arith|=q. A Weil–Deligne inertial type is a simultaneous conjugacy class of pairs (τ,N), where τ is a finite-dimensional inertia representation with open kernel and N is nilpotent, such that some extension r to the Weil group satisfies r(w)Nr(w)^(−1)=|w|N. Its underlying inertial type forgets N, and the zero-monodromy variant has N=0.

Built on: Inertial type; Weil–Deligne representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocalGaloisDeformationRings §2.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (same); [PadicHodgeTheory §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheory) (narrower); [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.4.27](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (narrower).  
Needed by 1 paper (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Weil–Deligne inertial type (tame rank-n pairs with arithmetic-Frobenius norm p^f)

### Weil–Deligne realization of a differential Frobenius module

For a Robba-ring differential Frobenius module with quasi-unipotent local monodromy, choose a finite extension over which it is unipotent and take horizontal solutions after adjoining a logarithm. Frobenius and descent define the Weil action and differentiation in the logarithmic variable defines monodromy, normalized to satisfy r(w)Nr(w)^−1=|w|N; the resulting Weil–Deligne isomorphism class is independent of the choices.

Built on: Differential Frobenius module; Weil–Deligne representation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.2.34](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower); [PadicDifferentialEquationsAndRigidCohomology §RD.6.51](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Tomoyuki Abe, *Langlands correspondence for isocrystals and the existence of crystalline companions for curves*, Journal of the American Mathematical Society (2018)](https://www.ams.org/jams/2018-31-04/S0894-0347-2018-00898-7/): as Local monodromy realization of an isocrystal (local realizations of overconvergent F-isocrystals on curves)

### Weil–Deligne representation associated to a potentially semistable representation

Also: WD(V).  
For a potentially semistable p-adic representation V, choose a finite Galois extension L/K over which it is semistable and form D_st,L(V) with Frobenius, monodromy and descent. If a(w) is the arithmetic Frobenius exponent of w∈W_K and the residue degree of K/Q_p is f, the product of descent by w with φ^(−f a(w)) cancels semilinearity; after choosing a coefficient embedding of L_0 this gives the Weil action on an E-vector space, with the inherited N. Use Nφ=pφN and |Frob_arith|=p^f; retain the resulting isomorphism class, without imposing Frobenius semisimplification unless specified.

Built on: Potentially semistable representation; Semistable period ring; Weil–Deligne representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NoncommutativeAndEquivariantIwasawa §F.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (same); [PadicHodgeTheory §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheory) (same); [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.4.27](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (narrower).  
Needed by 1 paper (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Weil–Deligne representation of a potentially semistable representation (covariant period realization, arithmetic-Frobenius norm p^f)

### Weil–Deligne representation of a Frobenius–monodromy module

For a Frobenius–monodromy module with smooth G_K descent, restrict descent to W_K and cancel its semilinear unramified action by the corresponding inverse powers of φ to obtain a linear Weil action, then descend coefficients; the monodromy operator is retained. With arithmetic Frobenius acting by σ^f on the maximal unramified field, use r(w)=g_w φ^(−fν(w)) and |w|=q^(ν(w)), so that r(w)Nr(w)^(−1)=|w|N.

Built on: Frobenius–monodromy module; Weil–Deligne representation; Local Weil group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.4.27](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (narrower); [NoncommutativeAndEquivariantIwasawa §F.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (narrower).  
Needed by 1 paper (not checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Associated Weil–Deligne representation (WD(D_pst(V)[1])=WD(D_pst(V))⊗|·|^(−1))

### Weyl discriminant

For a regular semisimple group element gamma with torus centralizer S, the algebraic Weyl discriminant is det(1-Ad(gamma) on Lie(G)/Lie(S)). For a regular semisimple Lie-algebra element X use det(ad(X) on Lie(G)/Lie(S)); over a local field specify separately whether the term used is this scalar, its absolute value, or its positive square root.

Built on: Strongly regular semisimple element; Lie algebra of a group scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AutomorphicSpectralTheory §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower); [LieGroups §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups) (narrower).  
Needed by 1 paper (not checked):

- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Weyl discriminant (group discriminant; absolute square root of the G/H quotient)

### Whittaker coefficient

For an automorphic function f and a character ψ of N(F)\N(A_F), its global Whittaker coefficient is W_ψ(f)(g)=∫_{N(F)\N(A_F)}f(ng)ψ(n)⁻¹dn, with the Haar normalization specified. A nonzero such coefficient for a nondegenerate ψ realizes global genericity; replacing ψ⁻¹ by ψ relabels the coefficient by the inverse character.

Built on: Generic character; Automorphic form; Adele ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicFormsOnReductiveGroups §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (same); [AutomorphicLFunctionsAndLocalFactors §AL.3.4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [GL2AutomorphicRepresentationsAndTransfer §R16.4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GL2AutomorphicRepresentationsAndTransfer) (narrower).  
Needed by 1 paper (not checked):

- [Gebhard Böckle, Michael Harris, Chandrashekhar Khare, Jack A. Thorne, *Ĝ-local systems on smooth projective curves are potentially automorphic*, Acta Mathematica (2019)](https://www.maths.cam.ac.uk/person/jat58?page=2): as Whittaker coefficient (general)

### Whittaker function

Also: Whittaker W-function.  
For complex kappa,mu, the Whittaker function W_(kappa,mu)(x) is the solution on x>0 of u-double-prime+(-1/4+kappa/x+(1/4-mu^2)/x^2)u=0 normalized by u(x) asymptotic to exp(-x/2)x^kappa as x tends to positive infinity. Its usual complex-argument version is the continuation with the standard branch cut along the nonpositive real axis.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpecialFunctionsConfluent §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpecialFunctionsConfluent) (same); [AutomorphicSpectralTheory §0.26](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Needed by 1 paper (not checked):

- [W. Duke, Ö. Imamoḡlu, Á. Tóth, *Geometric invariants for real quadratic fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p08): as Whittaker function (kappa=plus or minus 1/4 and mu=ir/2, positive argument)

### Wild inertia subgroup

Also: Wild inertia.  
For a local field of residue characteristic p, wild inertia is the kernel of inertia acting on the maximal tamely ramified extension. It is the unique maximal pro-p subgroup of inertia and is the positive right limit G^{0+} of the upper ramification filtration.

Built on: Local Weil group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RamificationOfCompleteDiscretelyValuedFields §4a.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RamificationOfCompleteDiscretelyValuedFields) (wider); [PadicExtensionFamilies §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicExtensionFamilies) (narrower).  
Needed by 1 paper (not checked):

- [Colin J. Bushnell and Guy Henniart, *Higher ramification and the local Langlands correspondence*, Annals of Mathematics 185 (2017), no. 3](https://annals.math.princeton.edu/2017/185-3/p05): as Wild inertia subgroup (wild inertia of a nonarchimedean local field)

### Witt decomposition

A Witt decomposition of a finite-dimensional nondegenerate quadratic or Hermitian space is an orthogonal decomposition into r hyperbolic planes and an anisotropic subspace. Equivalently it is V=X⊕V_an⊕X_prime with X and X_prime dual maximal isotropic subspaces; r is the Witt index and the anisotropic summand is determined up to isometry.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HermitianFormsAndLattices §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower); [QuadraticFormInvariantsPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuadraticFormInvariantsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Witt decomposition (general)

### Witt tower

A Witt tower of nondegenerate quadratic or epsilon-Hermitian spaces consists of the spaces obtained from a fixed anisotropic space by adjoining any number of hyperbolic planes. Equivalently these spaces have a fixed anisotropic kernel, and any chosen member determines the ascending part of the tower by V_n=V_0 orthogonal-sum H^n.

Built on: Witt decomposition; Hyperbolic plane.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MetaplecticAutomorphicForms §3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [ThetaKernelsForUnitaryDualPairs §3.9a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/ThetaKernelsForUnitaryDualPairs) (narrower).  
Needed by 1 paper (not checked):

- [Jaime Lust and Shaun Stevens, *On depth zero L-packets for classical groups*, Proceedings of the London Mathematical Society 121 (2020), 1083–1120](https://arxiv.org/abs/1611.08421): as Witt tower (ascending classical-group tower with Levi GL_n times G_0)

### Witt-vector Gauss norm

Also: Gauss norm on ramified Witt vectors.  
On the bounded Fargues–Fontaine period ring, fix the absolute value of F and a real number 0<rho<1. The Witt-vector Gauss norm is |sum [x_n]pi^n|_rho=sup_n |x_n|rho^n; it is extended to completions using this multiplicative norm, with q-Frobenius acting by x_n to x_n^q.

Built on: Bounded Fargues–Fontaine period ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.0.54](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (same); [RelativeFarguesFontainePartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontainePartII) (same); [RelativeFarguesFontaine §0.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontaine) (same).  
Needed by 1 paper (not checked):

- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as Witt-vector Gauss norm (ramified Witt vectors and equal-characteristic Laurent-series analogue)

### Yoneda extension group

Also: Extension group; Yoneda Ext.  
In an abelian or exact category, Ext¹(M,N) is the group of equivalence classes of admissible short exact sequences 0→N→E→M→0, where equivalences induce the identity on the endpoints. Its addition is Baer sum; higher Yoneda Ext uses longer exact extensions and their equivalence relation, and agrees with derived Ext when the usual hypotheses hold.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArtinAlgebras §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ArtinAlgebras) (narrower).  
Needed by 1 paper (not checked):

- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Extension group (Ext¹ for (φ,Γ)-modules and admissible analytic representations)

### z-extension

A z-extension of a connected reductive group G over a field k is a central exact sequence 1→Z→G′→G→1 with G′ connected reductive, G′_der simply connected, and Z an induced k-torus. Induced means that the character lattice has a Galois-permuted basis, equivalently Z is a product of restrictions of scalars of G_m from finite separable extensions.

Built on: Reductive group scheme; Simply connected cover; Algebraic torus.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroupsPartII §RG2.1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as z-extension (connected reductive local-field groups used in the Kottwitz construction)

### Zagier lift

For j≥0 and a fundamental discriminant d with (−1)^j d<0, the negative-weight Zagier lift maps appropriate weight −2j weakly holomorphic or harmonic Maass forms to weight 1/2−j forms, with principal part |d|^{−j/2} sum_{m>0}c_f^+(−m) sum_{a|m}(d/a)a^j q^{−|d|m²/(4a²)} phi_{dm²/a² mod 2}. The target uses the dual Weil representation for even j and the original for odd j, with the specified harmonic or weakly holomorphic target-space normalization. This prescription defines the lift in spaces where the principal part and those normalizations determine a unique form; other weights and discriminant conventions require their corresponding prescriptions.

Built on: Harmonic weak Maass form; Fourier principal part; Weil representation.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Zagier lift (discriminant-d lift from weight −2j to 1/2−j, with parity-selected Weil representation)

### Zero-cycle local-global exactness property

Also: Condition (E).  
A smooth proper variety X over a number field satisfies the zero-cycle local-global exactness property when CH_0(X)^hat to CH_(0,A)(X)^hat to Hom(Br(X),Q/Z) is exact at the middle term. The first map is simultaneous local base change and the second is the Brauer–Manin pairing extended to completion modulo integers; exactness asserts that every completed orthogonal family comes from a completed global class.

Built on: Chow group; Modified adelic Chow group; Completion modulo integers; Brauer–Manin pairing; Flat pullback of cycles.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Zero-cycle local-global exactness condition (condition (E) for smooth proper varieties over number fields)

### Zero-cycle with local coefficients

Also: Tate zero-cycle.  
For a variety X over a field and an etale local system W, the module of zero-cycles with coefficients in W is the direct sum over closed points x of H^0(x,W). Elements are finite sums of points with Galois-invariant coefficient vectors, and the homologically trivial subgroup is the kernel of the appropriate geometric cycle-class map. Rational equivalence is an additional quotient, not part of this cycle module.

Built on: Cycle class map; ℓ-adic étale cohomology.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Tate zero-cycle (Tate zero-cycles on Shimura curves with algebraic-weight etale coefficients)

### Étale Borel–Moore homology

For a finite-type space or stack f:Y→Spec k in an étale six-functor theory with ℓ invertible, define H_i^BM(Y,Q_ℓ)=H^(−i)(Y,Rf^!Q_ℓ). This uses ordinary cohomology of the dualizing complex, with proper pushforward; for smooth pure d-dimensional Y it is H^(2d−i)(Y,Q_ℓ(d)), and under finiteness duality it is the dual of H_c^i(Y,Q_ℓ).

Built on: Six-functor formalism; Verdier duality; Étale cohomology of an adic space; Étale Tate twist.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [LogicAndDefinabilityInNumberTheoryPartII §1.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheoryPartII) (narrower); [MotivicStructuresInModuliOfCurves §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves) (narrower).  
Needed by 1 paper (not checked):

- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Étale Borel–Moore homology (rational ℓ-adic homology of finite-type stacks and proper supporting substacks)

### Étale Chern class

For a vector bundle E on X and an integer n invertible on X, the étale Chern classes are c_i(E)∈H_et^(2i)(X,μ_n^⊗i). The first class of a line bundle is its Kummer boundary, and the higher classes are characterized by the splitting principle as elementary symmetric polynomials in the first classes of line-bundle quotients; the construction also applies on quotient stacks or equivariant étale sites.

Built on: Roots-of-unity sheaf; Equivariant sheaf cohomology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EtaleDualityAndPerverseSheaves §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [KTheoryFiniteLocalFields §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KTheoryFiniteLocalFields) (narrower); [EtaleCohomologyFoundations §0.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Amina Abdurrahman, Akshay Venkatesh, *Symplectic L-functions and symplectic Reidemeister torsion (mod squares)*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-3): as Second étale Chern class (second Chern class modulo 2, including equivariant bundles); First étale Chern class (first Chern class modulo 2)

### Étale cohomological dimension

The étale cohomological dimension of X with coefficients of a specified type is the least d such that H^i(X_et,F)=0 for every sheaf F of that type and all i>d, or infinity if there is no bound. The input uses all sheaves of F_p-vector spaces, not only constant coefficients.

Built on: Derived global sections.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [PrismaticCohomologyPartIII §6.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartIII); [ClassicalAdicEtaleCohomology §11.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology); [SchemeAndStackFoundations §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Étale cohomological dimension (F_p coefficients)

### Étale coordinate system

Also: Algebraic local coordinate system.  
On a smooth n-dimensional variety over a field, an étale coordinate system on an open set U is a tuple of regular functions z_1,...,z_n whose map U→A^n is étale. Equivalently their differentials are a basis of the cotangent sheaf there; over C the map is a local holomorphic coordinate chart after restricting analytically, and rational coordinates are treated on their regularity domain.

Built on: Kähler differential; Complex analytification.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CohomologyOfFunctorsOnTestRings §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/CohomologyOfFunctorsOnTestRings) (narrower); [AbelianSchemesWithThetaStructuresAndTheirCohomology §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/AbelianSchemesWithThetaStructuresAndTheirCohomology) (narrower); [CohomologyOfFunctorsOnTestRings §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/CohomologyOfFunctorsOnTestRings) (narrower).  
Needed by 1 paper (not checked):

- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Algebraic coordinate system (algebraic local coordinates on the compact dual restricted to the domain)

### Étale Euler characteristic

When geometric ell-adic cohomology is finite dimensional and vanishes in high degrees, the ordinary étale Euler characteristic of X is sum_i (-1)^i dim_(Q_ell) H^i_et(X_kbar,Q_ell). The compact-support version replaces H^i by H_c^i and must be specified separately. For a smooth curve of completion genus g with r geometric punctures, the ordinary value is 2-2g-r.

Built on: Étale cohomology of an adic space; Compactly supported cohomology.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [NeronModelsAndSemistableAbelianVarieties §5.3c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarieties) (narrower); [EtaleCohomologyFoundations §F.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Alexander Schmidt, Jakob Stix, *Anabelian geometry with étale homotopy types*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p05): as Étale Euler characteristic (ordinary geometric cohomology of curves, ell invertible in k)

### Étale K(π,1) space

Also: Étale K(pi,1).  
A connected space with an étale site and geometric base point is an étale K(pi,1) for a specified class of finite locally constant abelian coefficient sheaves if, for every such sheaf L, the natural comparison from continuous cohomology of pi_1^et with coefficients L_x to H^i_et(X,L) is an isomorphism in every degree. The coefficient class, such as p-primary torsion or all finite torsion, is part of the condition and must be fixed.

Built on: Étale fundamental group; Étale site; Locally constant sheaf; Étale cohomology of an adic space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [AnabelianGeometryAndNonabelianChabauty §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Étale K(π,1) (connected analytic space with specified finite local coefficient class)

### Étale p-divisible group

A p-divisible group is étale if every finite torsion level G[p^n] is étale over the base. Over a connected base its compatible geometric torsion points are described by a finite free Z_p local system.

Built on: p-divisible group.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory); [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.1.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory); [PELModuli §M2.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli).  
Needed by 1 paper (not checked):

- [Stéphane Bijakowski, Vincent Pilloni, Benoît Stroh, *Classicité de formes modulaires surconvergentes*, Annals of Mathematics 183 (2016), no. 3](https://annals.math.princeton.edu/2016/183-3/p05): as Étale p-divisible group (general)

### Étale path torsor

For two geometric points b,x of a connected scheme, the étale path torsor is the sheaf of isomorphisms between their fiber functors on finite étale covers, with its commuting fundamental-group actions. With unipotent local systems use tensor isomorphisms of the corresponding fiber functors, and push this torsor to any chosen nilpotent quotient; rational points give Galois-equivariant torsors.

Built on: Étale fundamental group; Unipotent étale fundamental group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [EtaleCohomologyFoundations §F.0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [AnabelianGeometryAndNonabelianChabauty §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower); [AnabelianGeometryAndNonabelianChabauty §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower).  
Needed by 1 paper (not checked):

- [Jennifer S. Balakrishnan, Netan Dogra, J. Steffen Müller, Jan Tuitman and Jan Vonk, *Explicit Chabauty–Kim for the split Cartan modular curve of level 13*, Annals of Mathematics 189 (2019)](https://arxiv.org/abs/1711.05846): as Étale path torsor (general)

### Étale sheaf

An étale sheaf on a scheme is a sheaf on its small étale site, with a specified category of values such as sets, abelian groups or modules; the same definition applies to a Deligne–Mumford stack using its étale site. An adic coefficient sheaf is specified by a compatible inverse system of torsion coefficient sheaves with reduction isomorphisms, with the chosen constructibility or finiteness conditions stated separately. Rational ell-adic coefficients for ell invertible on the base are obtained in the adic coefficient formalism by inverting ell and extending scalars; they are not identified with a discrete constant Q_ell sheaf.

Built on: Étale site; Deligne–Mumford stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [EtaleCohomologyFoundations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [EtaleCohomologyFoundations §F.4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [EtaleCohomologyFoundations §F.4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [GlobalShtukasAndFunctionFieldLanglands §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [DeligneWeightsAndPurity §8.24](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (narrower).  
Needed by 1 paper (not checked):

- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Étale sheaf (Étale sheaves on Deligne–Mumford stacks and compatible Z/ell^n coefficient systems, then rational and algebraic coefficient extension)

### Étale trace map

For a smooth separated d-dimensional scheme over a separably closed field and prime-to-characteristic coefficients Λ, the étale trace is H_c^(2d)(X,Λ(d))→Λ, normalized to send a rational point class to 1 on each connected component. Over a finite field, composition of this geometric trace with Hochschild–Serre and evaluation of H¹(Gal(kbar/k),Λ) at a chosen Frobenius gives the arithmetic trace H_c^(2d+1)(X,Λ(d))→Λ for constant coefficients.

Built on: Compactly supported cohomology; Tate twist of a realization; Frobenius element.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [EtaleDualityAndPerverseSheaves §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [EtaleDualityAndPerverseSheaves §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower).  
Needed by 1 paper (not checked):

- [Amina Abdurrahman, Akshay Venkatesh, *Symplectic L-functions and symplectic Reidemeister torsion (mod squares)*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-3): as Étale trace (arithmetic trace H³(X,A(1))→A for a proper connected curve over a finite field)

### χ-data L-embedding

Also: Langlands–Shelstad torus embedding.  
Given a maximal F-torus S in a reductive group G and chi-data for its roots, the Langlands–Shelstad construction corrects pinned Weyl representatives by the chi-data cochains to extend the dual-torus embedding to an L-embedding L(S)→L(G). The result is taken up to dual-group conjugacy and depends on the chi-data; it is not the collection of all extensions of the dual-torus embedding.

Built on: χ-data; Pinning; L-homomorphism.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison); [EndoscopicTransferAndUnitaryTraceComparison §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison).  
Needed by 1 paper (not checked):

- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as χ-data L-embedding (general)
