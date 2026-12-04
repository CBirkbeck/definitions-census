# Number theory: definitions 1101 to 1200 of 1838

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Fuchsian group of the second kind

A Fuchsian group is a discrete subgroup of PSL_2(R), and is of the second kind if its limit set is a proper subset of the boundary of the upper half-plane. Being nonelementary is an additional condition, meaning its limit set has more than two points.

Built on: Limit set and convex core.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FuchsianOrbifoldsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII) (same).  
Needed by 1 paper (not checked):

- [W. Duke, Ö. Imamoḡlu, Á. Tóth, *Geometric invariants for real quadratic fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p08): as Fuchsian group of the second kind (nonelementary finitely generated group)

### Function-field Shimura period symbol

Also: Period symbol of a CM function field.  
For a CM function field K, a nonnegative generalized CM type Xi, and an embedding xi of K into C_infinity extending the fixed base embedding, choose a uniformizable CM dual t-motive of type Xi, a nonzero algebraic O_K-eigendifferential for xi, and a nonzero Betti vector. Its period under the de Rham–Betti pairing defines P_K(xi,Xi) in C_infinity^times/bar k^times; the symbol is the class independent of these choices. Extend multiplicatively in the embedding variable and the balanced type variable, and then to rational combinations using rational powers in this quotient.

Built on: CM dual t-motive; Uniformizable dual t-motive; Period pairing; de Rham realization of a dual t-motive; Betti realization of a dual t-motive.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Period symbol (CM function fields and rational extensions of the period symbol)

### Function-field shuffle product

Also: q-shuffle product; Thakur shuffle product.  
For q=p^e, take the free module over a characteristic-p coefficient field on finite tuples of positive integers, with empty tuple as unit and [a,w] denoting prefix concatenation extended linearly. Define the bilinear product recursively by (a,u)*(b,v)=[a,u*(b,v)]+[b,(a,u)*v]+[a+b,u*v]+sum_(1≤j<a+b) Delta(a,b;j)[a+b−j,(j)*(u*v)], where Delta is zero unless q−1 divides j and otherwise equals (−1)^(a−1) binom(j−1,a−1)+(−1)^(b−1) binom(j−1,b−1), reduced to F_p. This is the q-dependent shuffle law on formal indices used for positive-characteristic multiple zeta values, not the ordinary characteristic-zero stuffle product.

Built on: Thakur multiple zeta value.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DrinfeldModulesAndTModulesPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DrinfeldModulesAndTModulesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Chieh-Yu Chang, Yen-Tsung Chen, Yoshinori Mishiba, *On Thakur's basis conjecture for multiple zeta values in positive characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as q-shuffle product (Bilinear product on the formal index space over k)

### Fundamental alcove

Also: Base alcove; Fundamental p-alcove.  
For an affine root hyperplane arrangement, an alcove is a connected component of the complement of all its reflecting hyperplanes. A choice of positive roots and scale p>0 selects the fundamental alcove in weight space by 0<〈x,α∨〉<p for every positive root α; the shifted or dot-action version replaces x by λ+η for a chosen Weyl-vector shift. The central directions of a reductive root datum are unrestricted.

Built on: Abstract root datum of a reductive group; Affine Weyl group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocalGaloisDeformationRingsPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRingsPartII) (narrower); [LocalGaloisDeformationRingsPartII §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRingsPartII) (narrower); [SmoothRepresentationsOfLocalGroupsPartII §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroupsPartII) (narrower); [PotentialAutomorphyInfrastructure §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialAutomorphyInfrastructure) (narrower).  
Needed by 1 paper (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Base alcove (shifted fundamental p-alcove for GL_n)

### Fundamental cycle

Also: Associated cycle.  
For a coherent sheaf F on a Noetherian scheme, its fundamental cycle is the sum over generic points η of its support of length_{O_{X,η}}(F_η) times the integral closed subscheme closure(η). In a fixed-dimensional cycle group retain the components of that dimension; a closed subscheme is treated through its structure sheaf.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicLocalLanglandsForGL2Qp §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (narrower); [VirtualFundamentalClassPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (narrower).  
Needed by 1 paper (not checked):

- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Fundamental cycle (finite modules over Noetherian deformation rings)

### Fundamental invariant of a hermitian lattice

Also: Hermitian elementary-divisor invariant.  
For a hermitian lattice over a discrete valuation ring, its fundamental invariants are the ordered elementary-divisor valuations of a Gram matrix, with multiplicity and with the chosen uniformizer valuation. In the ramified odd-residue-characteristic normal form, a line block beta pi^(2b) contributes 2b and a plane block with off-diagonal entries pi^(2c+1), -pi^(2c+1) contributes 2c+1 twice; the number of positive entries is the type in this convention.

Built on: Hermitian lattice.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower); [HermitianFormsAndLattices §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower).  
Needed by 1 paper (not checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Fundamental invariant (ramified odd-residue-characteristic normal blocks and the count of positive exponents)

### Fundamental rank of a real reductive group

Also: Cohomological defect; Fundamental rank.  
For a real reductive Lie group with maximal compact subgroup K and Lie algebras g and k, its fundamental rank is delta=rank_C(g_C)-rank_C(k_C). These are absolute Lie ranks, not real split ranks; with symmetric-space dimension d the associated lower cohomological degree is q_0=(d-delta)/2. Any quotient by a split center must be made consistently in both Lie algebras and dimension.

Built on: Maximal compact subgroup; Lie algebra of a group scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ArithmeticLocallySymmetricSpaces §ALS.F.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower); [PotentialAutomorphyInfrastructure §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialAutomorphyInfrastructure) (narrower).  
Needed by 1 paper (not checked):

- [Akshay Venkatesh, *Derived Hecke algebra and cohomology of arithmetic groups*, Forum of Mathematics, Pi (2019)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/BADF0B03E07822811271129A9C7BEDED): as Cohomological defect (delta and q_0 for the arithmetic cohomology range)

### Fundamental unit of norm one

For a real quadratic field K with a chosen real embedding, its positive fundamental unit of norm one is the smallest epsilon>1 in O_K^times with Norm_(K/Q)(epsilon)=1. It generates the totally positive unit group; if a smallest positive fundamental unit has norm -1, the norm-one generator is its square.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FuchsianOrbifoldsPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII) (same); [ArithmeticStatisticsPartV §Siegel count of indefinite binary quadratic forms](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartV) (wider); [AnalyticNumberTheoryPartI §2.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartI) (same).  
Needed by 1 paper (not checked):

- [W. Duke, Ö. Imamoḡlu, Á. Tóth, *Geometric invariants for real quadratic fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p08): as Fundamental unit of norm one (real quadratic maximal order with fixed positive embedding)

### Fundamental-group section

Also: π₁ section.  
For a morphism with an exact profinite fundamental-group sequence 1→N→pi_1(X)→pi_1(S)→1, a fundamental-group section is a continuous right inverse to the last map, considered modulo conjugation by N. When N is identified with a geometric fiber group, this uses compatible geometric basepoints and that specified exact sequence.

Built on: Étale fundamental group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [AnabelianGeometryAndNonabelianChabauty §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower).  
Needed by 1 paper (not checked):

- [Giulio Bresciani, *On the birational section conjecture with strong birationality assumptions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-1): as Fundamental-group section (smooth punctured-curve family over an affine characteristic-zero curve)

### Fusion product

In a factorizable family such as the Beilinson–Drinfeld Grassmannian, take the external product of sheaves over the locus of disjoint groups of legs and its specified universal-locally-acyclic perverse extension across collisions. Pullback of that extension to a collision diagonal, with the shifts dictated by the relative perversity convention, is the fusion product; existence and uniqueness of the extension are hypotheses of this construction.

Built on: de Rham affine Grassmannian; Relative perverse sheaf; Convolution of sheaves.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricSatakeAndFusion §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower).  
Needed by 1 paper (not checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Fusion product (ULA relative perverse sheaves on multileg Hecke stacks, agreeing with convolution)

### G-extension

Also: Marked G-extension.  
Fix a transitive permutation group G acting on a finite set B and a ground field k with separable closure. A G-extension is a finite separable extension L/k whose Galois closure acts on Emb_k(L,L_normal) as the permutation group G; in the marked version an isomorphism of groups and an equivariant bijection with B are included. Counting marked objects and counting unmarked k-isomorphism classes are different conventions.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ArithmeticStatisticsPartV §Malle conjecture](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartV) (narrower); [ArithmeticStatisticsPartIV §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartIV) (narrower); [ArithmeticStatisticsPartVII §Cohen lenstra martinet average conjecture](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartVII) (narrower).  
Needed by 1 paper (not checked):

- [Robert Lemke Oliver, Jiuya Wang, Melanie Matchett Wood, *The average size of 3-torsion in class groups of 2-extensions*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as G-extension (marked transitive permutation G-extensions of number fields, especially 2-groups)

### Galois action on a ray class group

For a finite Galois extension L/K and a Gal(L/K)-stable modulus m of L, the ray class group Cl_m(L) carries the action sigma·[a]=[sigma(a)]. Stability of the modulus preserves both ideals prime to m and ray principal ideals, including positivity conditions at real places, and therefore gives a Z[Gal(L/K)]-module.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [CyclotomicClassGroupsAndStickelberger §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CyclotomicClassGroupsAndStickelberger) (narrower).  
Needed by 1 paper (not checked):

- [Samit Dasgupta, Mahesh Kakde, *On the Brumer–Stark conjecture*, Annals of Mathematics 197 (2023), no. 1](https://annals.math.princeton.edu/2023/197-1/p05): as Galois action on a ray class group (finite T-ray class group in an abelian CM extension)

### Galois cohomology corestriction

Also: Galois cohomology transfer.  
For a finite separable extension L_prime/L, corestriction is the group-cohomological transfer from the open subgroup G_(L_prime) to G_L, with the coefficient identifications prescribed by the twist. For finite inseparable extensions in theories of twisted field cohomology, extension to a trace map uses étale invariance and the degree normalization for prime-to-characteristic coefficients, and the logarithmic de Rham–Witt trace for p-primary coefficients. These choices must be fixed so that the resulting maps agree with residue-field transfers in cycle complexes.

Built on: Twisted Galois cohomology.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ProfiniteCohomology §10.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProfiniteCohomology) (narrower); [ProfiniteCohomology §13.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProfiniteCohomology) (narrower); [ProfiniteCohomology §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProfiniteCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Uwe Jannsen, *Hasse principles for higher-dimensional fields*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p01): as Galois cohomology corestriction (general)

### Galois cohomology residue

Also: Cohomological residue.  
For a discretely valued field L with residue field k and invertible coefficient order n, the residue map H^i(L,Z/n(j))→H^(i−1)(k,Z/n(j−1)) is the localization boundary followed by the purity identification, after henselization. Normalize it by sending the Kummer class of a uniformizer in H¹(L,mu_n) to 1 in H⁰(k,Z/n). For characteristic-p p-primary twists use the corresponding logarithmic de Rham–Witt residue in the degrees and valuation settings where the Kato construction defines it.

Built on: Twisted Galois cohomology; Logarithmic de Rham–Witt sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ArithmeticGaloisDuality §R02.2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisDuality) (narrower); [PurityForFlatCohomology §8.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Uwe Jannsen, *Hasse principles for higher-dimensional fields*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p01): as Galois cohomology residue (general)

### Galois cohomology restriction

A field embedding L→L_prime and compatible separable closures induce a homomorphism G_(L_prime)→G_L, and restricting continuous cochains along it gives the restriction map on cohomology with compatible coefficients. Changes of closures give the same map after the canonical identifications; logarithmic de Rham–Witt coefficients use their functorial pullback and the cohomological shift of the twist.

Built on: Twisted Galois cohomology.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [QuadraticFormInvariantsPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuadraticFormInvariantsPartII) (narrower); [ProfiniteCohomology §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProfiniteCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Uwe Jannsen, *Hasse principles for higher-dimensional fields*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p01): as Galois cohomology restriction (general)

### Galois conjugate modular form

For a modular eigenform f=Σa_nq^n with algebraic coefficients and a coefficient-field embedding σ into C, its Galois conjugate is f^σ=Σσ(a_n)q^n. The level is retained and the nebentypus is conjugated; modularity and preservation of newness are properties of this construction.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularForms §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularForms) (narrower); [BianchiModularForms §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BianchiModularForms) (narrower).  
Needed by 1 paper (not checked):

- [Christopher Skinner, *A converse to a theorem of Gross, Zagier, and Kolyvagin*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.1): as Galois conjugate modular form (normalized weight-two newforms)

### Galois conjugate of an algebraic object

Also: Galois conjugation.  
For a k-algebra automorphism σ of a field extension Ω and an algebraic object X over Ω, its σ-conjugate is the base change X^σ=X×_(Spec Ω,Spec σ)Spec Ω, including the same base change on all marked structures and morphisms. This construction induces an action on isomorphism classes, with the left-versus-right notation fixed by this fiber-product convention.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [BelyiMaps §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (narrower).  
Needed by 1 paper (not checked):

- [Jacob Tsimerman, *The André-Oort conjecture for A_g*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p02): as Galois conjugation (polarized abelian varieties and their isomorphism-class orbits)

### Galois deformation ring

Also: Universal deformation ring.  
For a continuous residual representation of a profinite group and a complete local coefficient ring, the unframed deformation functor classifies continuous lifts to local Artinian coefficient algebras modulo conjugation by matrices congruent to the identity. When prorepresentable, its universal deformation ring is the complete local algebra representing this functor; local conditions, a fixed determinant and restricted global ramification define corresponding subfunctors or quotients when representable.

Built on: Lift of a residual representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicLocalLanglandsForGL2Qp §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (same); [LocalGaloisDeformationRings §F.2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (same); [GlobalGaloisDeformations §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalGaloisDeformations) (narrower).  
Needed by 1 paper (not checked):

- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Galois deformation ring (unframed local/global deformations with ramification and determinant constraints)

### Galois L-parameter

Also: Admissible L-group representation.  
For a finite-quotient L-group G-dual semidirect Gal(E/F) over a coefficient ring A, a Galois L-parameter is a continuous homomorphism rho:G_F→L(G)(A) whose component-group projection is the prescribed restriction G_F→Gal(E/F). The same projection condition defines the C-group variant. The fixed component projection is often called admissibility here and does not mean admissibility of a smooth representation or impose the Weil–Deligne conditions of a complex Langlands parameter.

Built on: L-group; C-group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [LanglandsParameterStacks §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (narrower); [LanglandsParameterStacks §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (narrower); [GlobalShtukasAndFunctionFieldLanglands §5.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower).  
Needed by 1 paper (not checked):

- [Vytautas Paškūnas and Julian Quast, *On local Galois deformation rings: generalised reductive groups*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Admissible L-group representation (integral and residual parameters into finite-quotient L- and C-groups)

### Galois representation in a Hida family

Also: Big Galois representation; Universal Galois representation over a Hida family.  
For a Hida family X, a Galois representation over X is a locally free coefficient sheaf V with a continuous global Galois action whose fibers at classical points are the Galois representations attached to the corresponding automorphic eigensystems in a fixed normalization. It is defined on a locus where such a vector-bundle realization exists, with specified ordinary subbundles at p; twisting by a line bundle from X with trivial Galois action may leave all fiber isomorphism classes unchanged. The word universal here denotes interpolation on the family, not a claim that X represents the unrestricted Galois deformation functor.

Built on: Hida family; Automorphic Galois representation; Ordinary Galois representation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [PadicFamilies §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (narrower); [PadicFamilies §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (narrower); [OrdinaryAutomorphicFormsAndModularityLiftingPartII §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OrdinaryAutomorphicFormsAndModularityLiftingPartII) (narrower).  
Needed by 1 paper (not checked):

- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Universal Galois representation (rank two over a suitable Hida-family open; ordinary lines and selfdual pairing on the selfdual locus)

### Gan–Gross–Prasad pair

Also: GGP pair.  
For a nondegenerate orthogonal or hermitian space V and a nondegenerate line ke, put W=e^⊥ and embed the connected isometry group H of W in the connected isometry group G of V by fixing e. The resulting pair (G,H), with the forms and embedding retained, is the codimension-one Gan–Gross–Prasad pair; quadratic étale split forms include the corresponding general-linear pair.

Built on: Classical algebraic group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups) (same); [GanGrossPrasadUnitaryGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (narrower).  
Needed by 1 paper (not checked):

- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Gan–Gross–Prasad pair (codimension-one orthogonal and unitary pairs, including split forms)

### Gaudin spacing distribution

Also: GUE spacing distribution; Gaudin–Mehta distribution.  
The Gaudin spacing distribution is the nearest-neighbor spacing law seen from a typical point of the stationary determinantal sine process of intensity one, whose kernel is sin(π(x−y))/(π(x−y)) with diagonal value one. Equivalently it is the limiting distribution of an adjacent GUE bulk eigenvalue gap after multiplication by the local mean eigenvalue density. For the σ=1 GUE scaling and indices j_N/N→1/2 this factor is N/π; the distribution has mean one and is not the Wigner-surmise approximation.

Built on: Gaussian unitary ensemble.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ArithmeticStatisticsPartVIII §5.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartVIII); [RandomMatrices §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices).  
Needed by 1 paper (not checked):

- [Michael Lipnowski and Jacob Tsimerman, *How large is A_g(F_q)?*, Duke Mathematical Journal (2018)](https://www.math.toronto.edu/jacobt/): as GUE spacing distribution (GUE unfolded bulk nearest-neighbor gaps, mean spacing one)

### Gaussian unitary ensemble

Also: GUE.  
The size-N Gaussian unitary ensemble with variance scale σ² is the probability distribution on Hermitian matrices H with density proportional to exp(−N tr(H²)/(2σ²)) relative to Lebesgue measure on their independent real coordinates. Diagonal entries are independent N(0,σ²/N), and real and imaginary parts above the diagonal are independent N(0,σ²/(2N)), with the lower triangle fixed by conjugation. The normalized convention is σ=1.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RandomMatrices §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices) (narrower).  
Needed by 1 paper (not checked):

- [Michael Lipnowski and Jacob Tsimerman, *How large is A_g(F_q)?*, Duke Mathematical Journal (2018)](https://www.math.toronto.edu/jacobt/): as Gaussian unitary ensemble (N×N Hermitian matrices with semicircle support [−2,2] in the large-N limit)

### Generalized eigenspace

Also: Maximal-ideal-primary component; Generalized weight space.  
Let A be a commutative algebra over a field and M an A-module; for a maximal ideal m define M[m^infinity] to be the union over n>=1 of {v in M : m^n v=0}. For a character lambda:A to E, first use the E-coefficient algebra and module when necessary and take m=ker(lambda); this is its simultaneous generalized eigenspace. The condition uses one power annihilating the vector for the entire ideal, and does not assert a direct-sum decomposition or a canonical projection without further hypotheses.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [GlobalShtukasAndFunctionFieldLanglands §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower).  
Needed by 1 paper (not checked):

- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Generalized eigenspace (Maximal-ideal-primary parts for the whole unramified Hecke algebra on shtuka cohomology)

### Generalized Hecke orbit

Also: Generalised Hecke orbit.  
For a point [x_0,g_0] of a pure Shimura variety and M=MT(x_0), its generalized Hecke orbit consists of the points [phi composed with x_0,g] for rational algebraic-group homomorphisms phi:M→G for which phi composed with x_0 lies in the Shimura domain, and for all g in G(A_f). The homomorphism need not be an inclusion or an inner conjugate of one; this is the homomorphism convention for generalized Hecke orbits.

Built on: Mumford–Tate group; PEL Shimura variety; Shimura datum.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Rodolphe Richard, Andrei Yafaev, *Generalised André-Pink-Zannier conjecture for Shimura varieties of Abelian type*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__141_/): as Generalised Hecke orbit (all rational homomorphisms from the Mumford–Tate group and all finite-adelic coordinates)

### Generalized Jacobian

For a smooth proper geometrically connected curve C and an effective modulus m, the generalized Jacobian J_m is the connected commutative algebraic group of degree-zero divisors away from m modulo principal divisors div(f) with f≡1 along m. Equivalently it parametrizes line bundles rigidified along m modulo the scalar rigidification; for reduced m it is an extension of the ordinary Jacobian by a torus, and nonreduced m may add a unipotent part.

Built on: Jacobian scheme; Picard scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnabelianGeometryAndNonabelianChabauty §Generalized Jacobian of a reduced boundary](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.3.10.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [NeronModelsAndSemistableAbelianVarieties §4.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarieties) (narrower); [MotivesAndAlgebraicCyclesPartII §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Manjul Bhargava, Benedict H. Gross, Xiaoheng Wang, appendix by Tim Dokchitser and Vladimir Dokchitser, *A positive proportion of locally soluble hyperelliptic curves over Q have no point over any odd degree extension*, Journal of the American Mathematical Society (2017)](https://collaborate.princeton.edu/en/publications/a-positive-proportion-of-locally-soluble-hyperelliptic-curves-ove/): as Generalized Jacobian (reduced degree-two modulus and a nodal curve)

### Generalized Riemann hypothesis

Also: GRH.  
For a specified class of L-functions with unitary functional-equation center 1/2, the generalized Riemann hypothesis asserts that every nontrivial zero has real part 1/2. For meromorphic completed functions, specify zeros after gamma-trivial zeros have been canceled by completion and distinguish zeros from poles; the class of L-functions is part of the hypothesis.

Built on: Automorphic L-function; Rankin–Selberg L-function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RiemannHypothesisStatementsAndConsequences §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/RiemannHypothesisStatementsAndConsequences) (same); [LocalFactorsOfTwistsAndTypes §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/LocalFactorsOfTwistsAndTypes) (narrower); [LocalFactorsOfTwistsAndTypes §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/LocalFactorsOfTwistsAndTypes) (narrower); [ZerosOfLFunctions §Layer 9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZerosOfLFunctions) (narrower).  
Needed by 1 paper (not checked):

- [Gaëtan Chenevier, Olivier Taïbi, *Discrete series multiplicities for classical groups over Z and level 1 algebraic cusp forms*, Publications Mathématiques de l'IHÉS (2020)](https://pmihes.centre-mersenne.org/volume/PMIHES_2020__131_/): as Generalized Riemann hypothesis (completed Rankin–Selberg functions of all level-one algebraic cuspidal PGL pairs)

### Generalized Speh representation

Also: Speh representation.  
For unitary generic τ on GL_k and c≥1, the generalized Speh representation ρ_c(τ) is the unique irreducible quotient of normalized induction of τ|det|^{(c−1)/2},…,τ|det|^{−(c−1)/2}. For general generic τ use its ordered tempered Langlands data and induce the corresponding twisted Speh representations; globally cuspidal τ gives the associated residual automorphic representation.

Built on: Generic representation; Langlands quotient; Normalized parabolic induction.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicLFunctionsAndLocalFactorsPartII §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactorsPartII) (same); [AutomorphicSpectralTheory §4.14a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower); [AutomorphicSpectralTheory §7.0b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Needed by 1 paper (not checked):

- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Generalized Speh representation (GL_k generic local data and global residual representations)

### Generating subvariety of an abelian variety

A nonempty geometrically irreducible subvariety X of an abelian variety A is generating in the difference convention if the smallest abelian subvariety containing all differences x-y of geometric points of X is A. This is invariant under translation of X, and for an irreducible X is equivalent to X not being contained in a coset of a proper abelian subvariety.

Built on: Abelian subvariety; Coset of an abelian subvariety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeightsRationalPointsAndObstructionsPartII §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructionsPartII) (narrower); [HeightsRationalPointsAndObstructions §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower); [AbelianSchemesAndArithmeticModuli §A6.35](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower).  
Needed by 1 paper (not checked):

- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Generating subvariety (irreducible subvariety generating by X-X)

### Generic character

Also: Nondegenerate Whittaker character.  
For a split reductive group with chosen Borel and unipotent radical N, a character of N over a local field, or of N(F)\N(A_F), is generic if its restriction to every simple-root summand of N/[N,N] is nontrivial. The coefficient field and continuity are specified; in integral ℓ-adic settings one can require values in coefficient units.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Gebhard Böckle, Michael Harris, Chandrashekhar Khare, Jack A. Thorne, *Ĝ-local systems on smooth projective curves are potentially automorphic*, Acta Mathematica (2019)](https://www.maths.cam.ac.uk/person/jat58?page=2): as Generic character (general)

### Generic Langlands parameter

Also: Generic local parameter.  
A local Langlands parameter for a quasi-split group is generic if its packet contains a representation having a Whittaker model for a Whittaker datum of that group. The chosen Whittaker datum fixes the normalized generic member when such a normalization is needed; genericity does not imply boundedness of the Weil image.

Built on: Local L-packet; Generic representation; Quasi-split reductive group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicSpectralTheory §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.1.4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower).  
Needed by 1 paper (not checked):

- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Generic local parameter (unitary generic classical parameters, including non-tempered localizations)

### Generically finite morphism

A finite-type morphism f:X→Y is generically finite onto its image if it is quasi-finite on a dense open subset of X. For integral schemes this means that the induced function-field extension over the closure of its image is finite; if dominance is part of the convention it must be required separately.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [AdicCoefficientsAndComparisonsPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisonsPartII) (narrower); [SchemeAndStackFoundations §4.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Generically finite morphism (not necessarily dominant onto the stated target)

### Genuine representation

For a central extension 1→C→G_tilde→G→1 and a fixed faithful character chi of C, a representation of G_tilde is genuine relative to chi if every c in C acts by chi(c) times the identity. For a metaplectic double cover the standard choice sends −1 to −1, and genuine functions satisfy f(cg)=chi(c)f(g).

Built on: Metaplectic group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MetaplecticAutomorphicForms §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [MetaplecticAutomorphicForms §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower).  
Needed by 1 paper (not checked):

- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Genuine representation (general)

### Genus character

For a fundamental discriminant Δ and an integral binary quadratic form Q=[a,b,c] of discriminant D such that Δ divides D and D/Δ is a quadratic discriminant, the genus character is χ_Δ(Q)=(Δ/n) for any integer n represented by Q and coprime to Δ, provided gcd(a,b,c,Δ)=1. It is zero when that gcd is not one, and in the admissible setting the Kronecker value is independent of the represented n; compatible local Hilbert-symbol expressions give the adelic version.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MetaplecticAutomorphicForms §7.20a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [MultiquadraticPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MultiquadraticPartII); [AnalyticNumberTheoryPartI §2.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartI) (narrower).  
Needed by 1 paper (not checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Genus character (possibly nonprimitive quadratic forms and adelic extension)

### Genus of a quadratic lattice

Also: Genus of a lattice.  
Two nondegenerate quadratic lattices over the ring of integers of a number field have the same genus if they become isometric at every finite completion and their quadratic spaces have the same isometry types at every archimedean place. In a fixed global quadratic space a genus is the orbit of a lattice under the finite adelic orthogonal group.

Built on: Adelic point group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (same).  
Needed by 1 paper (not checked):

- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Genus of a lattice (O_F quadratic lattices with fixed real signatures)

### Geometric diamond bracket

For A=F_q[theta] and x modulo A in F_q((1/theta))/A, write its fractional part as sum_{i>=1} epsilon_i theta^(-i). Define <x>_N to be 1 when epsilon_1,...,epsilon_N are zero and epsilon_{N+1}=1, and 0 otherwise, and define <x>_geo=sum_{N>=0}<x>_N. Thus the geometric diamond bracket is 1 exactly when the first nonzero coefficient of the fractional part is 1, and is 0 for zero or any other leading coefficient.

Built on: Fractional part.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Geometric diamond bracket (rational functions x in F_q(theta)/F_q[theta])

### Geometric gamma function over a function field

Also: Geometric gamma function; Thakur geometric gamma function.  
Let A=F_q[theta] and let C_infinity be the completed algebraic closure at infinity, with |theta|=q. The geometric gamma function is Gamma_geo(x)=x^(-1) product_{a in A monic}(1+x/a)^(-1) for x outside {0} union {-a:a monic}; the product includes the monic constant 1 and is taken by increasing degree. It also defines a meromorphic function on C_infinity with this pole convention.

Built on: Completed algebraic closure.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Geometric gamma function (general)

### Geometric Hecke correspondence

Also: Hecke modification correspondence.  
For a group scheme G on a curve, the geometric Hecke correspondence classifies a point of the curve, two G-bundles, and an isomorphism between them away from that point. A bounded correspondence imposes a specified dominant-coweight bound on their relative position in the affine Grassmannian. Its two projections to the bundle moduli stack and its projection to the modification point supply the representation-indexed Hecke functors.

Built on: Moduli stack of principal bundles; Affine Grassmannian.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GlobalShtukasAndFunctionFieldLanglands §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [GlobalShtukasAndFunctionFieldLanglands §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [GlobalShtukasAndFunctionFieldLanglands §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower).  
Needed by 1 paper (not checked):

- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Hecke correspondence (moving-point modifications with affine-Grassmannian Schubert bounds)

### Geometric Hecke orbit

For a Shimura point with Mumford–Tate subgroup M⊂G, its geometric Hecke orbit is the portion of its generalized Hecke orbit obtained from homomorphisms phi:M→G that are defined over Q and G(Qbar)-conjugate to the given inclusion. All finite-adelic coordinates are allowed, and the conjugating element itself is not required to be Q-rational.

Built on: Generalized Hecke orbit; Mumford–Tate group.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Rodolphe Richard, Andrei Yafaev, *Generalised André-Pink-Zannier conjecture for Shimura varieties of Abelian type*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__141_/): as Geometric Hecke orbit (Q-defined embeddings geometrically conjugate to the Mumford–Tate inclusion)

### Geometric monodromy group

For a representation ρ of π₁^et(X) with X geometrically connected over k, its geometric monodromy is the image of π₁^et(X_kbar). For an algebraic-group target one also uses the Zariski closure of that image, called the algebraic geometric monodromy group; surjectivity to a finite target refers to the actual image, not merely density.

Built on: Étale fundamental group; Zariski closure.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [DeligneWeightsAndPurity §8.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (narrower); [DeligneWeightsAndPurity §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (narrower).  
Needed by 1 paper (not checked):

- [Amina Abdurrahman, Akshay Venkatesh, *Symplectic L-functions and symplectic Reidemeister torsion (mod squares)*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-3): as Geometrically surjective representation (geometric monodromy equals the full finite symplectic target)

### Geometric stalk

The geometric stalk of an étale sheaf at a geometric point xbar is the filtered colimit of its sections over pointed étale neighborhoods of xbar. For an adic sheaf take finite-level geometric stalks first, then the compatible inverse limit and the specified coefficient extension.

Built on: Étale site; Constructible adic sheaf.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [EtaleCohomologyFoundations §F.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations); [ClassicalAdicEtaleCohomology §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology); [InverseGaloisAndArithmeticFundamentalGroups §IG.0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups).  
Needed by 1 paper (not checked):

- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Geometric stalk (torsion and adic sheaves on algebraic spaces)

### Geometrically connected space

Also: Geometrically connected variety.  
A space X over a field k is geometrically connected if its base change to every field extension is connected, using complete extensions and completed analytic base change in nonarchimedean geometry. For finite-type schemes one may test over an algebraic closure, and for rigid analytic varieties over a complete rank-one field one may test over a completed algebraic closure; connected means that there is no nontrivial decomposition into two open-and-closed subspaces.

Built on: Completed scalar extension; Completed algebraic closure.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [AdmissiblePairsAndPadicHodgeStructures §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdmissiblePairsAndPadicHodgeStructures); [ModularCurves §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurves); [AbelianSchemesAndArithmeticModuli §A0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli).  
Needed by 1 paper (not checked):

- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as Geometrically connected variety (rigid analytic variety over a p-adic field)

### Geometrically finite hyperbolic manifold

A complete hyperbolic manifold is geometrically finite if some fixed positive-radius neighborhood of its convex core has finite hyperbolic volume. This allows cusp ends and specializes to convex cocompactness when the convex core is compact.

Built on: Limit set and convex core.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [FuchsianOrbifoldsPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII).  
Needed by 1 paper (not checked):

- [Uri Bader, David Fisher, Nicholas Miller, Matthew Stover, *Arithmeticity, superrigidity, and totally geodesic submanifolds*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.4): as Geometrically finite hyperbolic manifold (complete real hyperbolic manifolds, including cusps)

### Gieseker stability

Also: Gieseker–Maruyama stability.  
A nonzero pure coherent sheaf F on a polarized projective scheme is Gieseker stable if every nonzero proper subsheaf E has reduced Hilbert polynomial strictly less than that of F for sufficiently large arguments. Semistability replaces the strict inequality by a weak one, and geometric stability means stability after extending to an algebraic closure.

Built on: Hilbert polynomial.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Gieseker stability (geometrically stable torsion-free sheaves on a polarized K3 surface)

### Global Arthur packet

For a global Arthur parameter and a specified inner form of a classical group, its global Arthur packet consists of compatible restricted tensor products of representations in the localized local Arthur packets, with spherical choices at almost all unramified places. A separate global multiplicity formula selects those packet members occurring in the automorphic discrete spectrum; membership alone does not assert automorphy or cuspidality. For generic Arthur parameters the local Arthur packets are the associated local L-packets.

Built on: Global Arthur parameter; Localization of an Arthur parameter; Local L-packet; Restricted tensor product representation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ModularityAndLanglandsExtensions §3.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularityAndLanglandsExtensions) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §11.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Needed by 1 paper (not checked):

- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Global Arthur packet (generic classical parameters on a fixed pure inner form)

### Global Artin reciprocity map

Also: Artin reciprocity map; Number-field Artin reciprocity map.  
For a global field K, the global Artin map is the continuous homomorphism A_K^×/K^×→Gal(K^ab/K) whose finite abelian quotients are characterized by local reciprocity at every place. Fix arithmetic normalization, sending a local uniformizer at an unramified finite place to arithmetic Frobenius, or consistently take its inverse for geometric normalization. It induces the class-field-theory isomorphism after profinite completion of the idele class group.

Built on: Adele ring; Local reciprocity map; Frobenius element.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [IdelicReciprocityCountsAndCyclotomicClassGroups §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/IdelicReciprocityCountsAndCyclotomicClassGroups) (narrower); [MordellLawrenceVenkatesh §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (narrower).  
Needed by 1 paper (not checked):

- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Artin reciprocity map (finite-idelic reciprocity for imaginary quadratic CM fields)

### Global Vogan packet

For a fixed global parameter and a quasi-split classical group, the global Vogan packet is the union of the associated global packets over the specified pure inner twists, with the form retained as part of each member. For a product relevant pair, restrict this union to compatible relevant pure inner pairs; automorphic and cuspidal occurrence are separate conditions.

Built on: Global Arthur packet; Pure inner form; Relevant pair of classical groups.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ModularityAndLanglandsExtensions §3.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularityAndLanglandsExtensions); [TwistedAutomorphicDescents §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TwistedAutomorphicDescents); [ModularityAndLanglandsExtensions §3.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularityAndLanglandsExtensions).  
Needed by 1 paper (not checked):

- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Global Vogan packet (general)

### Good filtration

Also: Costandard filtration.  
A rational module for a reductive algebraic group over an algebraically closed field has a good filtration if it admits an exhaustive increasing filtration whose successive quotients are costandard modules of dominant highest weight. One may use the equivalent multiplicity formulation with direct sums of such modules when the filtration and size conventions permit refinement.

Built on: Algebraic representation; Algebraic induced highest-weight module; Reductive group scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LanglandsParameterStacks §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (wider).  
Needed by 1 paper (not checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Good filtration (rational modules and restriction to the identity component of a fixed-point group)

### Good prime for a root system

Also: Good prime.  
A prime is good for a reduced root system if it divides none of the coefficients of the highest root in any irreducible component, expressed in the simple-root basis. For a reductive group apply this condition to its root system, so it is vacuous for a torus; a separately imposed oddness condition is not part of goodness.

Built on: Abstract root datum of a reductive group.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Good prime (good prime, with an additional oddness requirement)

### Governing field

For an arithmetic invariant a(p) of a family indexed by primes of a global field, a governing field is a finite Galois extension M together with a function on its conjugacy classes such that a(p) equals that function of Frob_p for every eligible unramified prime, or outside a specified finite exceptional set. The invariant, eligible primes, and exceptional-set convention are part of the datum.

Built on: Frobenius element; Prime-power rank.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticStatisticsPartV §3.30](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartV) (narrower).  
Needed by 1 paper (not checked):

- [Peter Koymans, Djordjo Milovic, *Joint distribution of spins*, Duke Mathematical Journal (2021)](https://webspace.science.uu.nl/~koyma001/publications.html): as Governing field (higher 2-ranks of quadratic narrow class groups in a prime-parameter family)

### Graded determinant line

Also: Determinant of a perfect complex; Determinant of cohomology.  
For a bounded complex C of finite projective modules, its graded determinant is ⊗_i(det C^i)^((-1)^i), with degree the Euler rank and the commutativity sign (−1)^(ab) for degrees a,b; exponent −1 means the dual line. This extends to perfect complexes by the determinant functor and identifies with the determinant of cohomology whenever those cohomology modules are finite projective.

Built on: Perfect complex.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicMeasuresIwasawaAlgebras §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicMeasuresIwasawaAlgebras) (same).  
Needed by 1 paper (not checked):

- [Amina Abdurrahman, Akshay Venkatesh, *Symplectic L-functions and symplectic Reidemeister torsion (mod squares)*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-3): as Graded determinant line (general)

### Graded-commutative algebra

A graded-commutative algebra is an associative unital graded algebra with xy=(−1)^{ij}yx for homogeneous x,y of degrees i,j. Strict graded commutativity additionally imposes x²=0 in odd degree, which is an extra condition when 2 is not invertible.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DerivedDeRhamCohomology §2.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (same); [RationalHomotopyModels §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RationalHomotopyModels) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Graded-commutative algebra (integer grading and strict de Rham convention)

### Gram matrix

Also: Moment matrix.  
For a bilinear or sesquilinear pairing h and an ordered tuple (x_1,…,x_m), its Gram matrix is (h(x_i,x_j))_(i,j). In the hermitian convention used here h is linear in its first variable and conjugate-linear in its second, so the matrix is hermitian; positivity is tested at each stipulated real or complex embedding.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HermitianFormsAndLattices §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower); [SiegelModularForms §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SiegelModularForms) (narrower); [HolomorphicDiscreteSeriesOfUnitaryGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/HolomorphicDiscreteSeriesOfUnitaryGroups) (narrower).  
Needed by 1 paper (not checked):

- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Moment matrix (hermitian moment matrix of an ordered tuple)

### Greenberg Selmer group

For a global Galois module M unramified outside S and chosen submodules M_v-plus at places v above p, impose at p the kernel of H^1(F_v,M)→H^1(F_v,M/M_v-plus). The Greenberg Selmer group is the subgroup of H^1(G_(F,S),M) whose localizations satisfy these conditions and the stated conditions at all other places, commonly unramified or strict zero conditions. With strict local conditions everywhere encoded by plus modules, it is the kernel of H^1(G_(F,S),M)→direct-sum_(v in S) H^1(F_v,M/M_v-plus), including the specified treatment of infinite places.

Built on: Restricted-ramification Galois group; Ordinary Galois representation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [NoncommutativeAndEquivariantIwasawa §F.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (narrower); [SelmerIwasawaCohomology §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SelmerIwasawaCohomology) (narrower); [HeegnerPointEulerSystems §8.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegnerPointEulerSystems) (narrower); [PadicFamilies §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (narrower).  
Needed by 1 paper (not checked):

- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Greenberg Selmer group (strict zero condition away from p; chartwise ordinary family version)

### Gross normalization factor

Also: Gross motive factor.  
For a reductive group G over a global field and a set R containing its bad places, the unramified Gross normalization factor is the Euler product Δ_G^(R)=∏_(v∉R)q_v^(dim G)/#G_model(F_(q_v)), interpreted through the associated group motive L-function when continuation or regularization is needed. Equivalently its local factors are those from Frobenius on the graded generators of Weyl-invariant polynomials; for split semisimple G with invariant degrees d_i the partial factor is ∏_i ζ_F^(R)(d_i).

Built on: Arithmetic model; Langlands dual group; Dedekind zeta function.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Needed by 1 paper (not checked):

- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Gross motive factor (partial group-normalizing L-value for classical groups, omitting R)

### Gross p-adic regulator

For a totally odd character of a CM extension and its minus p-unit isotypic space U_chi, let o_chi:U_chi→X_chi be the equivariant valuation isomorphism and ell_chi:U_chi→X_chi the equivariant map formed from negative local logarithmic norms. The Gross regulator is det(ell_chi composed with o_chi^(-1)), equivalently the determinant of logarithmic values divided by the valuation determinant in compatible bases. For zero-dimensional X_chi its value is 1, and the isotypic and valuation normalizations must be kept fixed.

Built on: Totally odd character; Principal congruence subgroup; Minus part; Local logarithmic norm.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [IntegralIwasawaTheoryPartII §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralIwasawaTheoryPartII) (same).  
Needed by 1 paper (not checked):

- [Samit Dasgupta, Mahesh Kakde, Kevin Ventullo, *On the Gross–Stark Conjecture*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p03): as Gross p-adic regulator (r split p-primes; numerator det(-log_p Norm(u_j)), denominator det(ord(u_j)))

### Grothendieck simultaneous resolution

For a reductive group G with Borel B and Lie algebra g, the Grothendieck simultaneous resolution is g_tilde=G×^B Lie(B), equivalently the pairs (B′,x) with x∈Lie(B′). It maps to g by forgetting B′, and its fiber square over g parametrizes two Borel flags preserved by the same Lie-algebra element.

Built on: Isotropic flag variety; Lie algebra of a group scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpringerResolutionAndCharacteristicCycles §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (same); [SpringerResolutionAndCharacteristicCycles §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (same).  
Needed by 1 paper (not checked):

- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Grothendieck simultaneous resolution (products of GL_n, including its fiber square over the Lie algebra)

### Group Euler characteristic

For a group Gamma whose rational cohomology is finite dimensional in each degree and zero in sufficiently high degrees, its cohomological Euler characteristic is chi(Gamma)=sum_i (-1)^i dim_Q H^i(Gamma,Q). For virtually torsion-free groups one may instead use the virtual Euler characteristic chi(Gamma′)/[Gamma:Gamma′] for a finite-index torsion-free subgroup under the usual finiteness hypotheses, stating that convention explicitly.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FinitenessAndDualityOfGroups §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FinitenessAndDualityOfGroups) (same); [FinitenessAndDualityOfGroups §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FinitenessAndDualityOfGroups) (same).  
Needed by 1 paper (not checked):

- [Gaëtan Chenevier, Olivier Taïbi, *Discrete series multiplicities for classical groups over Z and level 1 algebraic cusp forms*, Publications Mathématiques de l'IHÉS (2020)](https://pmihes.centre-mersenne.org/volume/PMIHES_2020__131_/): as Group Euler characteristic (torsion-free cocompact lattices with rational coefficients)

### Group of type G₂

A group of type G₂ over a field is a connected absolutely simple algebraic group whose absolute root system is G₂. In characteristic zero its forms are the automorphism groups of octonion algebras, with the split form obtained from the split octonion algebra; the simply connected and adjoint isogeny types coincide.

Built on: Absolutely almost simple group; Abstract root datum of a reductive group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ExceptionalThetaCorrespondencesForG2 §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExceptionalThetaCorrespondencesForG2) (narrower).  
Needed by 1 paper (not checked):

- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Group of type G_2 (split group and its seven-dimensional trace-zero octonion representation)

### Group scheme quotient

For a group scheme G and a flat normal subgroup scheme N, the quotient G/N is the fppf sheafification of the presheaf T↦G(T)/N(T). When representable it denotes the resulting group scheme, whose map from G is the quotient torsor in the stated setting; its rational points need not be the pointwise quotient. Representability, flatness and affineness are hypotheses or theorems, not part of a naive pointwise definition.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ReductiveGroups §Layer 3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups); [ReductiveGroups §Native quotient and isometry interfaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups); [GroupSchemesOverABase §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroupSchemesOverABase).  
Needed by 1 paper (not checked):

- [Vytautas Paškūnas and Julian Quast, *On local Galois deformation rings: generalised reductive groups*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Group scheme quotient (affine quotients of generalized reductive group schemes)

### Group-completion spectrum

Also: Segal group-completion spectrum.  
A symmetric monoidal groupoid, possibly topologically enriched, gives an E_∞-space by its nerve and realization; its group completion is a grouplike E_∞-space and therefore the infinite loop space of a connective spectrum. The Segal Γ-space construction specifies this spectrum and its functorial deloopings, with π_0 the group completion of the monoid of isomorphism classes.

Built on: Spectrum; Classifying space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableHomotopyKTheory §4.25](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (same); [GeneralizedCohomology §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [StableHomotopyKTheory §4.24](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (narrower).  
Needed by 1 paper (not checked):

- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Segal group-completion spectrum (Segal construction for symmetric monoidal groupoids)

### Group-valued coefficient object

Also: G-valued coefficient object.  
Let C be a coefficient-field-linear rigid symmetric tensor category and G an affine algebraic group over that field. A G-valued coefficient object in C is an exact tensor functor Rep(G)→C, with isomorphisms given by tensor isomorphisms. Taking C to be connections, isocrystals, F-isocrystals or local systems gives the corresponding group-valued objects, with all additional structures respected by the functor.

Built on: Algebraic representation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AdmissiblePairsAndPadicHodgeStructures §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdmissiblePairsAndPadicHodgeStructures) (narrower); [AdmissiblePairsAndPadicHodgeStructures §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdmissiblePairsAndPadicHodgeStructures) (narrower); [RelativeFarguesFontaine §Twists, graded algebra and modifications](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontaine) (narrower).  
Needed by 1 paper (not checked):

- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Group-valued coefficient object (general)

### Harder–Narasimhan polygon

Also: Slope polygon.  
For an object of rank n with Harder–Narasimhan slopes mu_1>=...>=mu_n counted with rank multiplicities, its Harder–Narasimhan polygon is the piecewise-linear graph starting at (0,0) with slope mu_i on [i-1,i]. It is concave and ends at (n,degree); lower semicontinuity in a family means lower semicontinuity of its height at every fixed horizontal coordinate.

Built on: Slope of a vector bundle; Newton slope; Slope filtration of an isocrystal.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VectorBundlesAndIsocrystals §Rank-normalized Harder–Narasimhan polygon](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (same); [PadicDifferentialEquationsAndRigidCohomology §RD.1.26](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Kiran S. Kedlaya and Ruochuan Liu, *Relative p-adic Hodge theory: foundations*, Astérisque 371 (2015)](https://arxiv.org/abs/1301.0792): as Slope polygon (concave polygon of Frobenius slopes in decreasing order, endpoint (rank,degree))

### Harish-Chandra spherical function

Also: Xi function.  
Fix a minimal parabolic P and compatible maximal compact subgroup K of a reductive local group. Harish-Chandra’s Xi function is the matrix coefficient <i_P^G(1)(g)v_K,v_K> of the K-fixed unit vector in the normalized spherical principal series, so Xi(1)=1.

Built on: Normalized parabolic induction; Matrix coefficient.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups); [QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups); [GanGrossPrasadUnitaryGroups §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Harish-Chandra spherical function (normalized Xi function of a reductive local group)

### Harish–Chandra parameter

For a real reductive group admitting discrete series, choose a compact Cartan T and positive compact roots. A Harish–Chandra parameter for a discrete-series representation is a regular analytically integral shifted weight λ on the Cartan, considered modulo the compact Weyl group; its full Weyl orbit gives the infinitesimal character. Here shifted integrality means λ−ρ is the differential of a character of T for the positive roots selected by λ, and fixing the holomorphic chamber selects the holomorphic discrete series.

Built on: Essentially square-integrable representation; Harish–Chandra module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicFormsOnReductiveGroups §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (same); [HolomorphicDiscreteSeriesOfUnitaryGroups §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/HolomorphicDiscreteSeriesOfUnitaryGroups) (narrower).  
Needed by 1 paper (not checked):

- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Harish–Chandra parameter (holomorphic discrete series of U(r,r) with prescribed scalar lowest K-type)

### Harmonic Whittaker form

For a totally real field, a finite quadratic module, and a compatible Hilbert weight κ with κ₁<1, a harmonic Whittaker form is a finite linear combination of translation-equivariant seeds [Γ(1-κ₁)-Γ(1-κ₁,4πm₁v₁)]exp(4πm₁v₁)e(-Tr(m bar(τ)))e_μ, indexed by totally positive Fourier indices in the coset prescribed by μ. Nonzero scalar normalizations of the seeds must be fixed when identifying coefficients with principal parts; these seeds are not required to be modular under the full Hilbert modular group.

Built on: Hilbert modular form; Finite quadratic module; Upper incomplete gamma function; Fourier expansion at a cusp.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Harmonic Whittaker form (Hilbert weight (1-s,1+s,…,1+s), s=n/2>1)

### Healthy regular scheme

Over a mixed-characteristic discrete valuation ring R, a regular flat R-scheme Y is healthy regular if every abelian scheme on an open U containing Y over the fraction field and all codimension-one points of Y extends to an abelian scheme on Y. The extension is required to be unique up to unique isomorphism compatible with the given restriction; the test base and any finiteness assumptions are fixed in the integral-model convention.

Built on: Abelian scheme.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Mark Kisin, *Mod p points on Shimura varieties of abelian type*, Journal of the American Mathematical Society (2017)](https://people.math.harvard.edu/~kisin/preprints.html): as Healthy regular scheme (local reflex base)

### Hecke eigensheaf

For a reductive group G on a curve and a dual-group local system E, a Hecke eigensheaf is an object A on the moduli stack of G-bundles equipped, for every representation V of the dual group, with an isomorphism H_V(A)≅A external-tensor E_V. These isomorphisms must be compatible with tensor products, units and the multiple-point or fusion Hecke operations. Level structures restrict where modifications occur and are part of the moduli problem.

Built on: Hecke functor; Moduli stack of principal bundles; Local system; Langlands dual group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [KloostermanSheavesAndBesselIsocrystals §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanSheavesAndBesselIsocrystals) (narrower).  
Needed by 1 paper (not checked):

- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Hecke eigensheaf (arithmetic coefficient sheaves with prescribed levels at 0 and infinity)

### Hecke functor

Given a moduli stack of G-bundles and the Hecke correspondence classifying modifications at specified legs, the Hecke functor with kernel K is the integral transform F↦h_(2,!)(h_1^*F tensor K). For kernels supplied by geometric Satake, K is the sheaf attached to a dual-group representation, with the relative shifts and Tate twists fixed by the Satake normalization; fusion provides the multiple-leg versions.

Built on: Moduli stack of principal bundles; Geometric Satake equivalence; Exceptional direct image; Derived inverse image; Derived tensor product; Affine Grassmannian.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicGaloisRepresentationsPartII §Bundle strata, lisse categories and the geometric Hecke action](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicGaloisRepresentationsPartII) (narrower); [HeckeStacksAndLocalShtukas §HS1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (narrower); [KloostermanSheavesAndBesselIsocrystals §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanSheavesAndBesselIsocrystals) (narrower).  
Needed by 1 paper (not checked):

- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Hecke functor (multi-leg modifications on the relative Fargues–Fontaine curve)

### Hecke measure

Also: Hecke-correspondence measure.  
Let Γ be a lattice in a unimodular locally compact group G, K a compact open subgroup and g∈G, with H=K∩gKg⁻¹. The Hecke measure for KgK is the pushforward of normalized quotient Haar measure on Γ\G/H under xH↦(xK,xgK) to (Γ\G/K)². In a finite-field moduli interpretation this is the normalized counting measure on the Hecke correspondence weighted by reciprocal automorphism-group orders, provided the total mass is finite and nonzero.

Built on: Invariant measure on a lattice quotient; Hecke stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticStatisticsPartI §0.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartI) (narrower).  
Needed by 1 paper (not checked):

- [Vivek Shende and Jacob Tsimerman, *Equidistribution in Bun_2(P^1)*, Duke Mathematical Journal (2017)](https://www.math.toronto.edu/jacobt/): as Hecke measure (PGL_2 over the function field of P¹; divisor-D modifications with inverse-automorphism weights)

### Hecke modification functor

A Hecke modification correspondence has a source-bundle map h_1 and a target-bundle-and-legs map h_2, and parametrizes bundles identified away from the specified divisors with specified relative-position bounds. For a Satake kernel S_V its Hecke functor is A mapping to Rh_2!(h_1^*A tensor^L S_V), with the chosen shifts and Tate twists incorporated in S_V; reversing the orientation changes the convention.

Built on: Moduli stack of principal bundles; Modification of a principal bundle; Relative position of a modification; Geometric Satake sheaf; Six-functor formalism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicGaloisRepresentationsPartII §Bundle strata, lisse categories and the geometric Hecke action](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicGaloisRepresentationsPartII) (narrower); [HeckeStacksAndLocalShtukas §HS1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (narrower).  
Needed by 1 paper (not checked):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Hecke modification functor (Satake-tensored pull-push on Bun_G at untilt legs)

### Hecke motive

The Hecke motive attached to an algebraic Hecke character χ is its rank-one motive over the ground number field with a suitable coefficient field, characterized by the associated Frobenius eigenvalues and Hodge type. It may be realized in the category generated by absolute Hodge cycles on CM abelian varieties and finite-order twists, with L-function normalized to L(χ,s).

Built on: Hecke L-function; Pure motive for absolute Hodge cycles.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [PeriodsAndSpecialValues §PS.1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PeriodsAndSpecialValues) (narrower).  
Needed by 1 paper (not checked):

- [Guido Kings, Johannes Sprang, *Eisenstein–Kronecker classes, integrality of critical values of Hecke L-functions and p-adic interpolation*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.1): as Hecke motive (rank-one motives of algebraic Hecke characters)

### Hecke orbit

For a point of an arithmetic or Shimura level space with its Hecke correspondences, the Hecke orbit is the set of points obtainable by finite chains of the allowed correspondences. Equivalently, where a compatible level tower exists, it is the projection of the orbit of a lift under the specified adelic group; the full finite-adelic orbit and the prime-to-p orbit use different acting groups and may meet multiple connected components.

Built on: Hecke correspondence action; PEL Shimura variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ShimuraVarieties §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Needed by 1 paper (not checked):

- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Hecke orbit (all prime-to-p correspondences on a hyperspecial special fiber)

### Heegner–Drinfeld cycle

For a finite flat quadratic cover of smooth projective curves over a finite field, put T=(Res G_m)/G_m; pushforward of line bundles on the cover induces a morphism from the corresponding torus-shtuka stack to a PGL_2-shtuka stack, after matching the legs and any level and boundary data. A Heegner–Drinfeld cycle is the proper pushforward of the fundamental cycle of that torus-shtuka stack, with the leg signs and level choices specified as part of the cycle datum. When the source is proper it defines a Chow class with proper support, and its étale realization uses the cycle class map with its usual Tate twist.

Built on: Global G-shtuka; Picard stack; Fundamental cycle; Chow group; Proper pushforward of algebraic cycles; Étale cycle class map.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Heegner–Drinfeld cycle (Rank-one source with Iwahori and infinity data, chosen geometric infinity component xi, and rational proper-support pushforward; also its cohomological realization)

### Height of a Weierstrass equation

A coefficient height of a Weierstrass equation is a specified size function on its coefficient tuple, formed from chosen local absolute values or an absolute projective Weil height and a specified parameter set. Common conventions are H(1:a1:a2:a3:a4:a6) and, for integral short equations y²=x³+Ax+B, max(|A|³,|B|²); the convention, scaling, and any minimality or isomorphism identification must be stated. A counting height is required to have finite bounded-height sets on the chosen parameter space.

Built on: Weighted coefficient height; Weil height for a line bundle; Density with respect to a height.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EllipticCurves §Layer 8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurves) (narrower).  
Needed by 1 paper (not checked):

- [Ana Caraiani and James Newton, *On the modularity of elliptic curves over imaginary quadratic fields*, arXiv:2301.10509](https://arxiv.org/abs/2301.10509): as Height of a Weierstrass equation (Height ordering of Weierstrass equations; the paper does not specify which convention)

### Height regulator

For two rank-r lattices or locally free modules M,N equipped with a height pairing h:M×N→L, its regulator is the determinant pairing wedge^r M tensor wedge^r N→Sym^r L obtained by the signed sum of products of matrix entries. For a scalar-valued pairing this is a determinant up to units after choosing bases, or intrinsically the image ideal/module of the determinant pairing. On torsion-free Selmer sheaves use their locally free locus and the specified extension of this determinant module; rank one gives the height of two generators.

Built on: Nekovář p-adic height pairing.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ModularIwasawaMainConjectures §3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularIwasawaMainConjectures) (narrower); [NoncommutativeAndEquivariantIwasawa §7.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (narrower); [HeightsRationalPointsAndObstructions §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower).  
Needed by 1 paper (not checked):

- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Height regulator (integral and family p-adic Selmer regulators with Gamma_F-valued heights)

### Hermitian form on a vector bundle

Also: Hermitian bundle map; Hermitian bundle.  
Let X carry an involution sigma and let L be a line bundle with a sigma-linearization whose square is the identity. An L-valued Hermitian form on a vector bundle E is a bilinear pairing E tensor sigma*E to L equal to its sigma-transpose; it is nondegenerate if its adjoint E to (sigma*E) dual tensor L is an isomorphism, and generically nondegenerate if that adjoint is an isomorphism at generic points.

Built on: Serre dual bundle; Finite étale torsor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [GeometryOfNumbersAndQuadraticArithmetic §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower); [HermitianFormsAndLattices §Spaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower).  
Needed by 1 paper (not checked):

- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Hermitian bundle (nondegenerate omega_Xprime-valued Hermitian bundle for an étale double cover); Hermitian bundle map (possibly degenerate omega_Xprime-valued Hermitian bundle map; nonsingular means generically invertible)

### Hermitian metric

A Hermitian metric on a complex vector bundle assigns a positive-definite Hermitian form to each fiber, varying smoothly in local trivializations. We take the form linear in the first variable and conjugate-linear in the second, so the induced norm satisfies norm(v)^2=h(v,v); continuous metrics replace smooth dependence by continuity.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothBundlesConnections §B2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections); [SmoothBundlesConnections §B2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections).  
Needed by 1 paper (not checked):

- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Hermitian metric (smooth metric on a complex line bundle)

### Hermitian modular form

Fix an arithmetic subgroup Γ of U(n,n), its matrix upper-half-space domain and an integer weight k. A smooth scalar Hermitian modular form in the smooth convention is a function f with f((az+b)(cz+d)^(−1))=det(cz+d)^k f(z) and the stipulated growth condition at every cusp; a character or vector-valued automorphy factor can be included as additional data. Holomorphic Hermitian modular forms additionally require holomorphy on the domain and at cusps, while smooth nonholomorphic forms need not satisfy that restriction.

Built on: Hermitian symmetric domain; Unitary group.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [AutomorphicCongruences §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicCongruences); [HermitianFormsAndLattices §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices); [ThetaLiftsForDefiniteUnitaryGroups §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/ThetaLiftsForDefiniteUnitaryGroups).  
Needed by 1 paper (not checked):

- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Hermitian modular form (possibly nonholomorphic scalar-weight n form for U(n,n))

### Higgs complex

For an L-twisted Higgs bundle (E,theta), its Higgs complex has degree-j term E tensor Omega_X^j tensor L^j and differential e tensor omega mapping to theta(e) wedge omega. It starts in degree zero, and integrability of theta makes the differential square zero; take L=O_X for the ordinary untwisted complex.

Built on: Higgs bundle; Kähler differential.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HodgeTateAndCanonicalSubgroups §7.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower); [HodgeTateAndCanonicalSubgroups §7.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower).  
Needed by 1 paper (not checked):

- [Ben Heuer, *A p-adic Simpson correspondence for smooth proper rigid varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Higgs complex (degree-j term E tensor Omega^j(-j))

### Higher Heegner cycle

A higher Heegner cycle on a Kuga–Sato variety is a cycle in a CM fiber obtained from graphs of CM endomorphisms, with horizontal and vertical corrections removing the nonprimitive cohomology, followed by the alternating projector on the fiber factors. In codimension κ, the conventional cycle is built from κ−1 corrected graph divisors, with normalization, orientation and level pushforward factors specified separately.

Built on: Kuga–Sato variety; Small CM cycle.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Higher Heegner cycle (codimension κ normalized CM cycles with self-intersection (−1)^(κ−1), level descent and m^((κ−1)/2) weights)

### Higman invariant

Also: Local monodromy conjugacy class; Nielsen type.  
For a tame G-cover and a marked branch point, choose a point above it with cyclic inertia I of order e and its faithful cotangent character χ:I→μ_e. After choosing compatible primitive roots of unity, the Higman invariant is the conjugacy class in G of χ^(−1)(ζ_e), independent of the chosen point above the marking.

Built on: Admissible G-cover; Stabilizer character of a line bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NonabelianLevelStructures §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonabelianLevelStructures) (narrower).  
Needed by 1 paper (not checked):

- [William Y. Chen, *Nonabelian level structures, Nielsen equivalence, and Markoff triples*, Annals of Mathematics 199 (2024), no. 1](https://annals.math.princeton.edu/2024/199-1/p05): as Higman invariant (monodromy conjugacy class at the sole marking of a genus-one G-cover)

### Hilbert modular form

For a totally real field F of degree d, a congruence subgroup Γ, weight κ=(k_τ), and coefficient representation ρ, a Hilbert modular form satisfies f(γz)=∏_τ(c_τz_τ+d_τ)^(k_τ)ρ(γ)f(z) on H^d, with the chosen multiplier when needed. Holomorphic forms are holomorphic in all variables and at cusps, cusp forms have zero constant terms at every cusp, and real-analytic variants impose their stated smoothness and growth conditions instead. Parallel weight means all k_τ agree.

Built on: Congruence subgroup; Fourier expansion at a cusp; Cusp of a modular curve.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [HilbertModularForms §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularForms) (narrower); [HilbertModularForms §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularForms) (narrower); [HilbertModularForms §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularForms) (narrower); [AutomorphicBundles §12.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicBundles) (narrower).  
Needed by 1 paper (not checked):

- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Hilbert modular form (real-analytic, holomorphic, and cuspidal vector-valued forms for a totally real field)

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

### Hilbert's tenth problem

For an effectively presented ring R with a fixed effective coefficient encoding, Hilbert’s tenth problem over R asks for an algorithm deciding whether an input polynomial in finitely many variables has a zero in R. A negative solution means that this solvability predicate is not computable; the problem over a general R is a definition, not an assertion of undecidability.

Built on: Diophantine set.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LogicAndDefinabilityInNumberTheory §4.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory); [LogicAndDefinabilityInNumberTheory §4.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (narrower).  
Needed by 1 paper (not checked):

- [Levent Alpöge, Manjul Bhargava, Wei Ho, Ari Shnidman, *Rank stability in quadratic extensions and Hilbert's tenth problem for the ring of integers of a number field*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-3): as Hilbert's tenth problem (general)

### Hochschild–Serre filtration

For X over a field k and a coefficient sheaf with descent, the Hochschild–Serre spectral sequence E_2^(a,b)=H^a(G_k,H^b_et(X_kbar,F))⇒H^(a+b)_et(X,F) supplies its abutment with a decreasing filtration by Galois degree. Its associated graded pieces are E_∞^(a,b); the edge morphism from the first filtered piece has values in the appropriate surviving part of H^1(G_k,H^(n−1)_et), subject to the spectral-sequence differentials.

Built on: Galois action on étale cohomology; Étale cohomology of an adic space.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [GaloisActionOnEtaleCohomology §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaloisActionOnEtaleCohomology); [SchemeAndStackFoundations §2.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations); [TopologicalMirrorSymmetryForHitchinSystems §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems).  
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
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HodgeTateAndCanonicalSubgroups §7.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower); [CohomologyOfFunctorsOnTestRings §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/CohomologyOfFunctorsOnTestRings) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Hodge cohomology (graded filtered de Rham hypercohomology with flat coefficients)

### Hodge filtration on a Dieudonné crystal

Also: Dieudonné Hodge filtration.  
The Hodge filtration of the contravariant Dieudonné crystal of a p-divisible group X evaluated on its base S is Fil^0=D(X)_S, Fil^1=ω_X and Fil^2=0, with quotient D(X)_S/Fil^1=Lie(X^∨). For an abelian scheme it identifies with the degree-one de Rham Hodge filtration. With specified tensors, being of type μ means that locally under tensor-preserving trivializations this filtration is the one induced by μ, with the weight convention fixed.

Built on: Dieudonné crystal; Algebraic de Rham cohomology; Cocharacter.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AbelianSchemesAndArithmeticModuli §A4.CR.7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower); [FiniteFlatGroupsAndIntegralPadicHodgeTheoryPartII §2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheoryPartII) (narrower).  
Needed by 1 paper (not checked):

- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Hodge filtration (contravariant Fil^1=ω_X, quotient Lie(X^∨), and μ-type condition)

### Hodge filtration splitting

A splitting at degree zero of a filtered vector space D is a linear section s:D/Fil⁰D→D of the quotient map, equivalently a complement D=Fil⁰D⊕im(s). For a de Rham realization it is called a Hodge filtration splitting, and an equivariant splitting is required to commute with the stated endomorphism algebra.

Built on: Algebraic de Rham cohomology.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [AnabelianGeometryAndNonabelianChabauty §Nekovář's local heights](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower); [AnabelianGeometryAndNonabelianChabauty §Specialized local height formula](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower).  
Needed by 1 paper (not checked):

- [Jennifer S. Balakrishnan, Netan Dogra, J. Steffen Müller, Jan Tuitman and Jan Vonk, *Explicit Chabauty–Kim for the split Cartan modular curve of level 13*, Annals of Mathematics 189 (2019)](https://arxiv.org/abs/1711.05846): as Hodge filtration splitting (general)

### Hodge homomorphism

A Hodge homomorphism on a finite-dimensional real vector space V is a real algebraic group homomorphism h:Res_(C/R)G_m→GL(V). With the cohomological convention V_C=⊕V^(p,q), h(z) acts on V^(p,q) as z^(−p) z̄^(−q), with complex conjugation interchanging (p,q) and (q,p); a specified G-structure requires h to factor through G_R. Pure weight w requires p+q=w for every nonzero summand.

Built on: Deligne torus; Algebraic representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [ShimuraVarieties §P.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same).  
Needed by 1 paper (checked):

- [Jacob Tsimerman, *The André-Oort conjecture for A_g*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p02): as Hodge homomorphism (Siegel complex structures on real symplectic spaces)

### Hodge structure with coefficients

Also: L-Hodge structure.  
Fix a coefficient field L embedded in C, a finite-dimensional L-vector space V, and a specified real structure on V_C=V tensor_L C when it is not canonically supplied by L contained in R. A pure Hodge structure of weight n in this selected-embedding sense is a finite decreasing filtration F on V_C with V_C=F^p direct-sum conjugate(F^q) whenever p+q=n+1; the morphisms in the filtration convention are L-linear maps whose complexifications preserve F.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [HodgeClassesForJacquetLanglands §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeClassesForJacquetLanglands) (narrower).  
Needed by 1 paper (not checked):

- [Atsushi Ichino, Kartik Prasanna, *Hodge classes and the Jacquet–Langlands correspondence*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Hodge structure with coefficients (selected-embedding L-filtration convention)

### Hodge–Pink realization of a dual t-motive

For a pure uniformizable dual t-motive M, its Hodge–Pink realization has underlying k-space H^M=Hom_{A_t}(H_B(M),k), where k=F_q(t), and its weight filtration has a single jump at -w(M). Under the Betti comparison, its Hodge–Pink lattice is q^M=Hom_{C_infinity[t]}(sigma M_C,C_infinity[[t-theta]]) inside C_infinity((t-theta)) tensor_k H^M, where M_C is the scalar extension of M to C_infinity[t]. Together these data define H(M).

Built on: Hodge–Pink structure; Pure dual t-motive; Uniformizable dual t-motive; Betti realization of a dual t-motive.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Hodge–Pink realization (pure uniformizable effective dual t-motives)

### Hodge–Pink structure

Put k=F_q(t), k_infinity=F_q((1/t)), C=C_infinity, and z=t-theta; a Hodge–Pink structure is a finite-dimensional k-space H with an exhaustive separated increasing rational weight filtration W and a full C[[z]]-lattice q in C((z)) tensor_k H, using t mapped to theta+z. For every k_infinity-subspace V of H tensor_k k_infinity, set q_V=q intersect (C((z)) tensor_{k_infinity} V) and p_V=C[[z]] tensor_{k_infinity} V, using the continuous Taylor-expansion embedding k_infinity into C[[z]] at theta; require dim_C(q_V/(q_V intersect p_V))-dim_C(p_V/(q_V intersect p_V)) <= sum_mu mu dim_{k_infinity} gr_mu^W V, with equality for V=(W_mu H) tensor_k k_infinity. Morphisms are k-linear maps preserving W and carrying q into the target lattice; a structure is pure when W has a single jump.

Built on: Completed algebraic closure.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Hodge–Pink structure (locally semistable global function-field Hodge–Pink structures)

### Hodge–Pink structure with complex multiplication

Also: Full complex multiplication of a Hodge–Pink structure.  
A Hodge–Pink structure H over k=F_q(t) has full complex multiplication by a CM function field K/k when it is equipped with an injective unital k-algebra map K to End_HP(H) and dim_k H=[K:k]. The endomorphisms preserve both its weight filtration and its Hodge–Pink lattice, so the underlying k-space is one-dimensional over K.

Built on: Hodge–Pink structure; CM function field.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Full complex multiplication (full multiplication by a specified CM function field)

### Hodge–Pink substructure

A Hodge–Pink substructure of (H,W,q) is a k-subspace Hprime endowed with W_mu Hprime=Hprime intersect W_mu H and qprime=q intersect (C_infinity((z)) tensor_k Hprime), such that (Hprime,W,qprime) satisfies the local semistability condition for a Hodge–Pink structure. Thus the inclusion is strict for the induced filtration and lattice; an arbitrary subspace is not automatically a substructure.

Built on: Hodge–Pink structure.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Hodge–Pink substructure (substructures of Hodge–Pink realizations of pure uniformizable CM dual t-motives)
