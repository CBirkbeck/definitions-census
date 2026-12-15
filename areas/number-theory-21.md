# Number theory: definitions 2001 to 2013 of 2013

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Zagier lift

For j≥0 and a fundamental discriminant d with (−1)^j d<0, the negative-weight Zagier lift maps appropriate weight −2j weakly holomorphic or harmonic Maass forms to weight 1/2−j forms, with principal part |d|^{−j/2} sum_{m>0}c_f^+(−m) sum_{a|m}(d/a)a^j q^{−|d|m²/(4a²)} phi_{dm²/a² mod 2}. The target uses the dual Weil representation for even j and the original for odd j, with the specified harmonic or weakly holomorphic target-space normalization. This prescription defines the lift in spaces where the principal part and those normalizations determine a unique form; other weights and discriminant conventions require their corresponding prescriptions.

Built on: Harmonic weak Maass form; Fourier principal part; Weil representation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for QSeriesPartitionsAndMockModularForms, after §8.6.  
Needed by 1 paper (not checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Zagier lift (discriminant-d lift from weight −2j to 1/2−j, with parity-selected Weil representation)

### Zero-cycle with local coefficients

Also: Tate zero-cycle.  
For a variety X over a field and an etale local system W, the module of zero-cycles with coefficients in W is the direct sum over closed points x of H^0(x,W). Elements are finite sums of points with Galois-invariant coefficient vectors, and the homologically trivial subgroup is the kernel of the appropriate geometric cycle-class map. Rational equivalence is an additional quotient, not part of this cycle module.

Built on: Cycle class map; ℓ-adic étale cohomology.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §7.18.  
Needed by 1 paper (not checked):

- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Tate zero-cycle (Tate zero-cycles on Shimura curves with algebraic-weight etale coefficients)

### Zero-density counting function

Also: N(σ,T).  
For 1/2≤σ≤1 and T>0, N(σ,T) is the number of zeros ρ=β+iγ of the Riemann zeta function, counted with multiplicity, with β≥σ and |γ|≤T. Analogous counts N(σ,T,χ) are formed for other L-functions; sources differ on |γ|≤T versus 0<γ≤T and on strict versus non-strict inequalities.

Built on: Dedekind zeta function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticNumberTheoryPartI §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartI) (wider); [ExplicitZetaBounds §Layer 8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExplicitZetaBounds) (narrower); [ExplicitPrimeCounting §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExplicitPrimeCounting) (narrower).  
Needed by 1 paper (not checked):

- [Larry Guth, James Maynard, *New large value estimates for Dirichlet polynomials*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.6): as Zero-density counting function (Riemann zeta; β≥σ and |γ|≤T, both inclusive)

### Étale Chern class

For a vector bundle E on X and an integer n invertible on X, the étale Chern classes are c_i(E)∈H_et^(2i)(X,μ_n^⊗i). The first class of a line bundle is its Kummer boundary, and the higher classes are characterized by the splitting principle as elementary symmetric polynomials in the first classes of line-bundle quotients; the construction also applies on quotient stacks or equivariant étale sites.

Built on: Roots-of-unity sheaf; Equivariant sheaf cohomology.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [EtaleDualityAndPerverseSheaves §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [KTheoryFiniteLocalFields §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KTheoryFiniteLocalFields) (narrower); [EtaleCohomologyFoundations §0.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Amina Abdurrahman, Akshay Venkatesh, *Symplectic L-functions and symplectic Reidemeister torsion (mod squares)*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-3): as Second étale Chern class (second Chern class modulo 2, including equivariant bundles); First étale Chern class (first Chern class modulo 2)

### Étale coordinate system

Also: Algebraic local coordinate system.  
On a smooth n-dimensional variety over a field, an étale coordinate system on an open set U is a tuple of regular functions z_1,...,z_n whose map U→A^n is étale. Equivalently their differentials are a basis of the cotangent sheaf there; over C the map is a local holomorphic coordinate chart after restricting analytically, and rational coordinates are treated on their regularity domain.

Built on: Kähler differential; Complex analytification.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [CohomologyOfFunctorsOnTestRings §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/CohomologyOfFunctorsOnTestRings) (narrower); [AbelianSchemesWithThetaStructuresAndTheirCohomology §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/AbelianSchemesWithThetaStructuresAndTheirCohomology) (narrower); [CohomologyOfFunctorsOnTestRings §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/CohomologyOfFunctorsOnTestRings) (narrower).  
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
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AnabelianGeometryAndNonabelianChabauty §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower).  
Status of the work: planned for ClassicalAdicEtaleCohomology, after §1.4.  
Needed by 1 paper (not checked):

- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Étale K(π,1) (connected analytic space with specified finite local coefficient class)

### Étale p-divisible group

A p-divisible group is étale if every finite torsion level G[p^n] is étale over the base. Over a connected base its compatible geometric torsion points are described by a finite free Z_p local system.

Built on: p-divisible group.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory); [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.1.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory); [AbelianSchemesAndArithmeticModuli §A4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli).  
Status of the work: planned for FiniteFlatGroupsAndIntegralPadicHodgeTheory, after §R07.1.8.  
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
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EtaleCohomologyFoundations §0.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower).  
Status of the work: planned for EtaleCohomologyFoundations, after §0.11.  
Needed by 1 paper (not checked):

- [Amina Abdurrahman, Akshay Venkatesh, *Symplectic L-functions and symplectic Reidemeister torsion (mod squares)*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-3): as Étale trace (arithmetic trace H³(X,A(1))→A for a proper connected curve over a finite field)

### χ-data L-embedding

Also: Langlands–Shelstad torus embedding.  
Given a maximal F-torus S in a reductive group G and chi-data for its roots, the Langlands–Shelstad construction corrects pinned Weyl representatives by the chi-data cochains to extend the dual-torus embedding to an L-embedding L(S)→L(G). The result is taken up to dual-group conjugacy and depends on the chi-data; it is not the collection of all extensions of the dual-torus embedding.

Built on: χ-data; Pinning; L-homomorphism.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison).  
Status of the work: planned for EndoscopicTransferAndUnitaryTraceComparison, after §2.2.  
Needed by 1 paper (not checked):

- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as χ-data L-embedding (general)

### ψ-approximable number

Also: psi-approximable number; W(ψ); Khintchine set; ψ-well approximable number.  
Given an approximation function ψ:N→R_{>0}, a real number s is ψ-approximable if |qs−p|<ψ(q) for infinitely many pairs (p,q)∈Z×N, and W(ψ) denotes the set of such s. By Khintchine's theorem, for nonincreasing ψ the set W(ψ) has Lebesgue measure zero or full according as Σ_q ψ(q) converges or diverges.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ProbabilisticAndMetricNumberTheory §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProbabilisticAndMetricNumberTheory).  
Status of the work: planned for ProbabilisticAndMetricNumberTheory, after §3.1.  
Needed by 1 paper (not checked):

- [Timothée Bénard, Weikun He, Han Zhang, *Khintchine dichotomy for self-similar measures*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1070): as psi-approximable number (strict inequality |qs−p|<ψ(q), p,q not required coprime; ψ nonincreasing in the theorem)
