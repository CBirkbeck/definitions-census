# Number theory: definitions 1001 to 1100 of 1838

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Dieudonné module

In the contravariant convention, the Dieudonné module of a p-divisible group H over a perfect field k is the evaluation of its Dieudonné crystal on W(k), a finite free W(k)-module M with σ-linear F and σ⁻¹-linear V satisfying FV=VF=p. It has pM⊂F(M)⊂M and morphisms of groups induce maps in the reverse direction; inverting p gives its contravariant rational Dieudonné isocrystal.

Built on: p-divisible group; Crystal; Rational Dieudonné module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.2.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (same); [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (narrower).  
Needed by 1 paper (not checked):

- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Dieudonné module (contravariant integral module of a p-divisible group over a perfect field)

### Differential field

Also: Partial differential field.  
A differential field is a field K equipped with a specified family of derivations, each an additive map D with D(ab)=aD(b)+bD(a). In the partial differential convention the derivations commute pairwise, and its field of constants is the common kernel of all the derivations; any designated coefficient field must embed in this kernel.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology); [FormalConnectionsOpers §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers); [PadicDifferentialEquationsAndRigidCohomology §RD.1.48](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology).  
Needed by 1 paper (not checked):

- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Differential field (characteristic zero with finitely many commuting derivations); Constant field (common constant subfield and fixed coefficient field)

### Differential form of bidegree

Also: Smooth form of type (p,q); Smooth form of bidegree.  
A smooth differential form of type (p,q) on a complex manifold X is a smooth section of Λ^p(T^(1,0)X)^*⊗Λ^q(T^(0,1)X)^*. With coefficients in a complex vector bundle E, tensor this bundle with E; the bidegree records the holomorphic and antiholomorphic cotangent factors.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ComplexKahlerGeometry §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry); [ComplexKahlerGeometry §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry); [ComplexKahlerGeometry §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry).  
Needed by 1 paper (not checked):

- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Smooth form of bidegree (smooth (0,0), (0,1), and (0,2) forms with holomorphic bundle coefficients)

### Differential irregularity

Also: Irregularity; Differential Swan conductor.  
For a solvable differential module over a Robba ring, differential irregularity is the sum of its differential break slopes, counted with their multiplicities. Normalize the slopes by the logarithmic behavior of generic radii as the annulus approaches its boundary, so regular singular modules have irregularity zero. In the Frobenius local-monodromy setting this equals the Swan conductor of the associated finite inertia representation.

Built on: Robba ring; Integrable connection; Swan conductor; Local monodromy representation of a p-adic differential equation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.1.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (same); [PadicDifferentialEquationsAndRigidCohomology §RD.6.52](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower); [PadicDifferentialEquationsAndRigidCohomology §RD.1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Irregularity (Frobenius differential modules at infinity)

### Differential jet

Also: Taylor jet of a differential point.  
For a characteristic-zero field K with d commuting derivations, the order-m Taylor homomorphism sends a to the sum of D^alpha(a)t^alpha/alpha! over |alpha|≤m in K[t_1,...,t_d]/(t)^(m+1). For a point of a variety defined over the common constants, composing its coordinate evaluation with this homomorphism gives its differential jet, independent of coordinates. The source dimension is the number of specified derivations; reducing it to a differential-rank presentation requires a separately chosen compatible local realization.

Built on: Differential field; Jet space.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Differential jet (truncated multivariate Taylor jet in characteristic zero)

### Differential rank of a point

Also: Differential rank.  
Let K have d specified commuting derivations with constant subfield C, and let p be a K-point of a C-variety X. The differential rank of p is the K-rank of the map p^*Omega^1_(X/C)→K^d sending df to (D_1(f(p)),...,D_d(f(p))); equivalently it is the rank of the derivative matrix of any affine coordinate generating set around p. It is independent of affine chart and generators, but depends on the given derivations.

Built on: Differential field; Kähler differential.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Differential rank (rank of the columns of coordinate derivatives over K)

### Differential-field homomorphism

Also: Differential-field embedding.  
For fields with equally indexed derivations, a differential-field homomorphism is a unital field homomorphism f satisfying f(D_i a)=D_i(f(a)) for each i and a; such a homomorphism is automatically injective. A meromorphic realization is one whose target is a differential field of meromorphic functions on a complex domain and whose derivations are coordinate partial derivatives, with a chosen map on the coefficient constants when required.

Built on: Differential field; Meromorphic function.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology); [PadicDifferentialEquationsAndRigidCohomology §RD.1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology).  
Needed by 1 paper (not checked):

- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Seidenberg embedding (Seidenberg meromorphic realization on a polydisk respecting chosen constants)

### Diophantine model

A Diophantine model of a structure M over a ring R is a Diophantine subset D⊂R^n together with a bijection M→D for which the transported relations and graphs of operations of M are Diophantine. For a ring this includes addition and multiplication; this injective coding convention does not include quotient interpretations.

Built on: Diophantine set.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LogicAndDefinabilityInNumberTheory §4.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (narrower); [LogicAndDefinabilityInNumberTheory §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (wider).  
Needed by 1 paper (not checked):

- [Levent Alpöge, Manjul Bhargava, Wei Ho, Ari Shnidman, *Rank stability in quadratic extensions and Hilbert's tenth problem for the ring of integers of a number field*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-3): as Diophantine model (a model of the ring Z over a number ring)

### Diophantine set

A subset D⊂R^n of a commutative ring is Diophantine over R if there are finitely many polynomials f_j over R such that x∈D exactly when there exists y∈R^m with f_j(x,y)=0 for all j. This finite-system convention works over general rings; replacement by one equation requires an additional argument.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LogicAndDefinabilityInNumberTheory §4.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheory) (same).  
Needed by 1 paper (not checked):

- [Levent Alpöge, Manjul Bhargava, Wei Ho, Ari Shnidman, *Rank stability in quadratic extensions and Hilbert's tenth problem for the ring of integers of a number field*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-3): as Diophantine set (general)

### Discrepancy of probability measures

Also: Interval discrepancy; Kolmogorov discrepancy.  
For two probability measures μ,ν on a measurable space and a specified family C of measurable test sets, their C-discrepancy is sup_(A∈C)|μ(A)−ν(A)|. On the real line the interval discrepancy uses all intervals, while the Kolmogorov distance uses initial intervals (−∞,t]; on [0,∞) these become [0,t]. The test family and endpoint convention are part of the definition, especially in the presence of atoms.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ArithmeticStatisticsPartVIII §Kolmogorov distance](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartVIII) (narrower); [ProbabilisticAndMetricNumberTheory §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProbabilisticAndMetricNumberTheory) (narrower).  
Needed by 1 paper (not checked):

- [Michael Lipnowski and Jacob Tsimerman, *How large is A_g(F_q)?*, Duke Mathematical Journal (2018)](https://www.math.toronto.edu/jacobt/): as Discrepancy of probability measures (probability measures on [0,∞); interval versus initial-interval convention unresolved)

### Discriminant locus of hypersurfaces

Also: Hypersurface discriminant locus.  
In the parameter space of degree-d homogeneous forms in n+1 variables, the discriminant locus is the reduced closed locus whose geometric points define singular projective hypersurfaces. It is the image of the projective incidence locus f=partial f/partial x_0=...=partial f/partial x_n=0 in parameter space times projective space; a scheme-theoretic discriminant divisor or equation requires an additional multiplicity convention.

Built on: Complete intersection subscheme; Projective space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [LefschetzPencilsAndVanishingCycles §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles) (narrower).  
Needed by 1 paper (not checked):

- [Brian Lawrence, Akshay Venkatesh, *Diophantine problems and p-adic period mappings*, Inventiones mathematicae 221 (2020)](https://arxiv.org/abs/1807.02721): as Discriminant locus (forms defining nonsmooth projective hypersurfaces, including residue characteristics)

### Discriminant of a binary form

For a homogeneous binary form f(x,y)=∏_{i=1}^n(u_i x+v_i y), its discriminant is Δ(f)=∏_{i<j}(u_i v_j−u_j v_i)². This expression is the universal integral polynomial of degree 2n−2 in the coefficients and defines the discriminant over arbitrary coefficient rings; for f(x,1)=a₀∏(x−r_i) it is a₀^(2n−2)∏_{i<j}(r_i−r_j)².

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticStatisticsPartI §0.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartI) (same).  
Needed by 1 paper (not checked):

- [Manjul Bhargava, Arul Shankar, Xiaoheng Wang, *Squarefree values of polynomial discriminants II*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Discriminant of a binary form (general)

### Discriminant quadratic algebra

Also: Quadratic resolvent algebra; Quadratic resolvent field.  
For a finite étale algebra over a field of characteristic different from two, its discriminant quadratic étale algebra is the degree-two étale algebra corresponding to the sign character of the Galois action on its embeddings. For a field with full symmetric Galois group this is the fixed field of the alternating subgroup in its normal closure, equivalently K(√disc) when the discriminant is nonsquare.

Built on: Discriminant of an order.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [PadicExtensionFamilies §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicExtensionFamilies) (narrower); [ArithmeticStatisticsPartV §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartV) (narrower).  
Needed by 1 paper (not checked):

- [Manjul Bhargava, Arul Shankar, Takashi Taniguchi, Frank Thorne, Jacob Tsimerman, Yongqiang Zhao, *Bounds on 2-torsion in class groups of number fields and integral points on elliptic curves*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Quadratic resolvent field (quadratic resolvent field of an S₄-quartic field)

### Distribution algebra

Also: Locally analytic distribution algebra.  
For a locally analytic p-adic group H, D(H,E) is the continuous strong dual of its E-valued locally analytic functions, with convolution dual to group multiplication. For noncompact H this dual corresponds to compactly supported distributions; the topology and the analytic ground field are part of the definition.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocallyAnalyticRepresentationsOfLocalGroups §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticRepresentationsOfLocalGroups) (same); [PadicLocalLanglandsForGL2Qp §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (narrower).  
Needed by 1 paper (not checked):

- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Distribution algebra (locally Q_p-analytic E-valued distributions on p-adic groups)

### Distribution on a profinite space

Also: Locally constant distribution.  
For a profinite space S and an abelian coefficient group A, an A-valued distribution is a homomorphism LC(S,Z)→A, equivalently a finitely additive A-valued function on the clopen subsets of S. It is the inverse limit of A-valued function groups on finite clopen partitions, with transition maps summing over fibers, and is equipped with the corresponding inverse-limit topology when A is topological.

Built on: Locally constant function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VStackSheavesAndLisseCategoriesPartII §10.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategoriesPartII) (narrower).  
Needed by 1 paper (not checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Locally constant distribution (integral or p-adic locally constant distributions on flag spaces)

### Divisorial valuation

Also: Prime-divisor valuation.  
For an integral function field F with a specified class of normal proper models over a base, a divisorial valuation is the normalized discrete valuation ord_D at a codimension-one point D of one of those models. Two model points defining the same valuation give one valuation, and the class of models determines whether both horizontal and vertical divisors are included.

Built on: Arithmetic model.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [MultiplierIdealsOfPairsAndPointSeparation §9.10a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/MultiplierIdealsOfPairsAndPointSeparation).  
Needed by 1 paper (not checked):

- [Philippe Gille, Raman Parimala, *A local-global principle for twisted flag varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Divisorial valuation (all normal proper models of a curve over a complete DVR, horizontal and vertical divisors)

### Dominant torus monoid

Also: Positive torus monoid.  
Fix a split reductive group over a discretely valued field, a split maximal torus T, and positive roots. The valuation cocharacter v(t) is defined by ⟨χ,v(t)⟩=v(χ(t)); the dominant monoid consists of t with ⟨α,v(t)⟩≥0 for every positive simple root, and strict dominance requires all these inequalities to be positive.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocallyAnalyticDistributions §4.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticDistributions) (narrower); [ReductiveGroupsPartII §RG2.4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [PotentialAutomorphyInfrastructure §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialAutomorphyInfrastructure) (narrower).  
Needed by 1 paper (not checked):

- [George Boxer, Vincent Pilloni, *Higher Hida theory for Siegel modular forms*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-1): as Positive torus monoid (GSp_2g dominant and strictly dominant valuation cones and w-conjugates)

### Drinfeld quotient

For a nonarchimedean local field k, a Drinfeld quotient is the rigid analytic quotient of Drinfeld upper half-space by a discrete subgroup of its projective linear automorphism group acting properly discontinuously. In the free cocompact case the quotient is smooth and proper; a representation of the acting group defines a local system by descent of the corresponding equivariant constant sheaf.

Built on: Drinfeld upper half-space; Locally constant sheaf.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [HilbertModularVarietiesAndShimuraCurves §R18.5.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Drinfeld quotient (free discrete cocompact quotient of Drinfeld upper half-space with descended coefficient systems)

### Dual lattice

For a nondegenerate sesquilinear pairing h on V over the fraction field K of a DVR O and a fractional ideal a, the a-dual of an O-lattice L is L^(#,a)={v:h(v,L) is contained in a}. The ordinary dual uses a=O; the maximal-ideal dual uses a=m_O and differs by multiplication by a uniformizer. A lattice sequence is self-dual when taking this dual reverses its index up to a specified integral shift.

Built on: Skew-Hermitian form.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [HermitianFormsAndLattices §4.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower); [ReductiveGroupsPartII §RG2.3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Jaime Lust and Shaun Stevens, *On depth zero L-packets for classical groups*, Proceedings of the London Mathematical Society 121 (2020), 1083–1120](https://arxiv.org/abs/1611.08421): as Dual lattice (maximal-ideal dual and shifted self-dual lattice sequences)

### Dual Levi subgroup

Fix dual based root data for G and its Langlands dual. The standard Levi subgroup of G specified by a subset of its simple roots has dual Levi the standard Levi in the dual group specified by the corresponding simple coroots. For a nonstandard Levi this defines a dual conjugacy class; rational descent and the pinned Galois action must be retained for an L-Levi.

Built on: Langlands dual group; Abstract root datum of a reductive group; L-group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroupsPartII §RG2.5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Needed by 1 paper (not checked):

- [David Treumann and Akshay Venkatesh, *Functoriality, Smith theory, and the Brauer homomorphism*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p04): as Dual Levi subgroup (standard dual Levi from the selected parabolic and based datum)

### Dynamical canonical measure

Also: Equilibrium measure of a rational map.  
For a rational self-map f of P^1 of degree d>1 over C or a complete algebraically closed nonarchimedean field, its canonical measure is the probability curvature measure of the canonical dynamical metric on O(1). In a fixed affine coordinate and homogeneous lift it is mu_f=Delta lambda_F+delta_infinity, and it satisfies f^*mu_f=d mu_f and f_*mu_f=mu_f. This curvature definition selects the continuous-potential measure rather than any exceptional atomic balanced measure.

Built on: Dynamical local height; Laplacian on the Berkovich projective line.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticDynamics §2.73](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower); [ArithmeticDynamics §2.66](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Canonical measure (Legendre Lattes measure; complex measure is the image of elliptic Haar probability)

### Dynamical local height

Also: Canonical local height for a rational map.  
For a degree-d endomorphism of P^1 with a chosen homogeneous lift F over a complete valued field, the local height for the infinity divisor in the affine coordinate x is lambda_F(x)=G_F(x,1). It extends as the corresponding Green function to the analytic affine line, and its additive constant is fixed by F; scaling the lift by a adds log|a|/(d-1).

Built on: Homogeneous escape-rate function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticDynamics §2.54](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (same); [ArithmeticDynamics §2.65](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Canonical local height (lambda_(t,v) from the exact homogeneous Legendre lift F_t)

### Eisenstein ideal

For a Hecke algebra H acting on automorphic forms, fix an Eisenstein eigencharacter or a family of Eisenstein eigencharacters, encoded by a homomorphism rho_Eis:H to A; the corresponding Eisenstein ideal is ker(rho_Eis). The Eisenstein data come from parabolic induction on a proper Levi and include the chosen level and character parameters; if one instead uses a quotient such as a cuspidal Hecke algebra, its Eisenstein ideal is the image of these relations. In the rank-one function-field setting a family can be encoded by the constant-term map to the group algebra of torus bundle classes.

Built on: Spherical Hecke algebra; Satake transform; Picard stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GlobalShtukasAndFunctionFieldLanglands §3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [CompletedCohomologyAndLocalGlobalCompatibility §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompletedCohomologyAndLocalGlobalCompatibility) (narrower).  
Needed by 1 paper (not checked):

- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Eisenstein ideal (Kernel of the rational Satake map followed by divisor-to-line-bundle class Q[Div(X minus Sigma)] to Q[Pic_X(k)])

### Eisenstein prime of an elliptic curve

A rational prime p is an Eisenstein prime for an elliptic curve E/Q in the residual-reducibility convention if the G_Q-representation E[p] over F_p is reducible. Equivalently E admits a Q-rational cyclic isogeny of degree p; oddness of p and good reduction at p are additional hypotheses often imposed in applications.

Built on: Tate-module Galois representation; Isogeny of abelian schemes; Residual representation.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [HeegnerPointEulerSystems §8b.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeegnerPointEulerSystems); [EllipticCurveModularity §Residual attachment of a curve to a newform](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurveModularity).  
Needed by 1 paper (not checked):

- [Francesc Castella, Giada Grossi, Jaehoon Lee, Christopher Skinner, *On the anticyclotomic Iwasawa theory of rational elliptic curves at Eisenstein primes*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-2): as Eisenstein prime (Odd prime of good reduction with reducible E[p])

### Eisenstein transform

Also: Eisenstein spectral transform.  
The Eisenstein transform of a suitable automorphic function is its family of spectral coefficients in normalized parabolically induced cuspidal representations, obtained by pairing against Eisenstein series and interpreted with the automorphic Plancherel measure. Its inverse forms the integral of those Eisenstein series over imaginary spectral parameters, with Weyl identifications, residual terms when present, and normalization fixed.

Built on: Eisenstein series; Petersson inner product; Cuspidal component of the automorphic spectrum; Unramified automorphic character.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [AutomorphicSpectralTheory §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Eisenstein spectral transform (spectral coefficient family in a regular cuspidal-support component, evaluated at zero)

### Ekedahl–Kottwitz–Oort–Rapoport stratum

Also: EKOR stratum.  
On the special fiber of a parahoric Shimura model equipped with its crystalline-tensor local-shtuka map, an Ekedahl–Kottwitz–Oort–Rapoport stratum is the inverse image of a point stratum in the stack of restricted local shtukas. The strata are indexed by {}^K Adm({μ}), using minimal left W_K-coset representatives, and can be defined on the perfection before descending the locally closed loci.

Built on: Restricted local shtuka; Admissible set; Perfection of a scheme; Dieudonné module.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [IgusaVarietiesAndTorsionConcentration §2.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IgusaVarietiesAndTorsionConcentration) (narrower).  
Needed by 1 paper (not checked):

- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as EKOR stratum (Hodge-type parahoric Shimura special fibers; KR at Iwahori and EO at hyperspecial level)

### Elementary fibration

An elementary fibration X→S is the restriction of a smooth proper relative curve Xbar→S with geometrically connected fibers after deleting a closed divisor D finite étale over S. Require the remaining fibers to be nonempty and affine, equivalently in this proper-curve setting that the boundary meets each geometric fiber. An elementary fibration in hyperbolic curves additionally requires those open fibers to be hyperbolic.

Built on: Smooth projective relative curve; Hyperbolic curve.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [AnabelianGeometryAndNonabelianChabauty §1.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower); [ComplexComparisonPartII §C6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower).  
Needed by 1 paper (not checked):

- [Alexander Schmidt, Jakob Stix, *Anabelian geometry with étale homotopy types*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p05): as Elementary fibration (general)

### Elliptic regular semisimple element

Also: Elliptic element.  
A regular semisimple element g of a reductive group G over a local field F is elliptic if its connected centralizer torus is anisotropic modulo the center of G. In the strongly regular case this means that the centralizer modulo the center has compact F-points; any requirement of strong regularity is imposed in addition.

Built on: Regular semisimple element; Maximal torus.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ReductiveGroupsPartIII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartIII) (narrower); [ReductiveGroupsPartIII §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartIII) (narrower).  
Needed by 1 paper (not checked):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Elliptic element (strongly regular locus over a nonarchimedean local field)

### Elliptic unit

For an imaginary quadratic field, elliptic units are units in its abelian extensions generated by suitable CM values of normalized elliptic functions, together with roots of unity and norms of these values. A precise integral subgroup requires an auxiliary modulus and a choice of the standard Robert or Siegel-unit normalization; exceptional prime-power conductors can first give S-units, whose norm combinations must be chosen to be units. In varying ray-class levels these values give norm-compatible systems.

Built on: CM point; CM Hecke character; Ray class tower.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NoncommutativeAndEquivariantIwasawa §Construction (elliptic units and the two-variable `𝔭`-adic measure)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (same); [NonordinaryCMSpecialValues §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonordinaryCMSpecialValues) (narrower); [ModularIwasawaMainConjecturesPartII §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularIwasawaMainConjecturesPartII) (narrower); [InertAnticyclotomicCMMainConjecture §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InertAnticyclotomicCMMainConjecture) (narrower).  
Needed by 1 paper (not checked):

- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as Elliptic unit (CM elliptic-unit system with the paper’s periods and Coates–Wiles normalization)

### Emerton–Gee stack

For a p-adic local field K and a coefficient DVR O, the Emerton–Gee stack is the formal moduli stack of finite projective étale (φ,Γ_K)-modules of fixed rank over the integral cyclotomic period ring with coefficients. On each nilpotent coefficient algebra it assigns the groupoid of such modules and structure-preserving isomorphisms, with the coefficient-completed weak topology, and is extended to p-adic coefficients by compatible reduction. Its reduced underlying algebraic stack is obtained by reducing its underlying special fiber.

Built on: Étale (φ,Γ)-module; Cyclotomic period ring; Formal algebraic stack; Reduced underlying algebraic stack.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [LocalGaloisDeformationRings §4.14.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings); [LocalGaloisDeformationRings §4.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings).  
Needed by 1 paper (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Emerton–Gee stack (rank n over a p-adic coefficient DVR, with its reduced underlying algebraic stack)

### Endo-class

Also: Endo-equivalence class.  
A potential simple character consists of simple characters in all realizations of one simple pair, compatible under transfer; two are endo-equivalent when their pairs have the same normalized level and parameter-field degree and suitable realizations in a common matrix algebra intertwine. An endo-class is an endo-equivalence class, with a separately adjoined trivial class; its degree and ramification index are those of a parameter field, and it is totally wild when these coincide and are a power of the residue characteristic. The endo-class of a supercuspidal representation is the class of any simple character it contains.

Built on: Transfer of simple characters; Intertwining of representations; Supercuspidal representation.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Colin J. Bushnell and Guy Henniart, *Higher ramification and the local Langlands correspondence*, Annals of Mathematics 185 (2017), no. 3](https://annals.math.princeton.edu/2017/185-3/p05): as Endo-class (potential simple characters at truncation level zero, including the trivial class); Totally wild endo-class (totally wild: parameter degree equals ramification index and is a p-power); Endo-class of a cuspidal representation (endo-class of a simple character contained in a supercuspidal representation)

### Endoscopic character

Also: Kappa character.  
For matching regular elements in an endoscopic correspondence with centralizer torus T, the endoscopic semisimple element supplies a component in the Galois-fixed dual torus. Tate–Nakayama duality evaluates this component against H^1(F,T) to give a character kappa, which is restricted to the stable-orbit kernel when summing rational orbits. Its convention follows the chosen endoscopic element, so inversion of that element inverts the character.

Built on: Endoscopic datum; Endoscopic matching; Tate–Nakayama isomorphism; Stable orbit invariant.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Needed by 1 paper (not checked):

- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Endoscopic character (unitary ordered blocks: trivial on a-factors and sign on b-factors)

### Equivariant arithmetic D-module

For an algebraic group H acting on X, an equivariant arithmetic D-module is an object M of the relevant arithmetic coefficient category with an isomorphism between its pullbacks by the action and projection H times X→X. The isomorphism is the identity along the unit and satisfies the action cocycle identity on H times H times X, using the category’s normalized pullbacks. For loop-group actions one imposes compatible equivariance on suitable finite-dimensional approximations.

Built on: Holonomic arithmetic D-module; Loop group.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [KloostermanSheavesAndBesselIsocrystals §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanSheavesAndBesselIsocrystals); [KloostermanSheavesAndBesselIsocrystals §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanSheavesAndBesselIsocrystals); [KloostermanSheavesAndBesselIsocrystals §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanSheavesAndBesselIsocrystals).  
Needed by 1 paper (not checked):

- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Equivariant arithmetic D-module (positive-loop equivariance on finite stages of the affine Grassmannian)

### Equivariant derived category

For a group scheme A acting on a space Y, the equivariant derived category is the derived category of sheaves on the quotient stack [Y/A], equivalently sheaf complexes with coherent descent along the simplicial action groupoid. Constructible, bounded and adic variants impose their conditions on the atlas, and proalgebraic actions use compatible finite-level or quotient-stack models.

Built on: Derived category; Algebraic stack; Adic coefficient complex.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GlobalShtukasAndFunctionFieldLanglands §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [SheafTheoreticSmithTheory §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafTheoreticSmithTheory) (narrower); [GlobalShtukasAndFunctionFieldLanglands §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower).  
Needed by 1 paper (not checked):

- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Equivariant derived category (algebraic or proalgebraic actions with constructible étale coefficients)

### Essentially compact distribution

A distribution z on a locally profinite group is essentially compact if z*f is a compactly supported locally constant function for every compactly supported locally constant function f. This uses a fixed Haar measure and the chosen convolution convention; testing compact-open idempotents is equivalent in the usual smooth Hecke algebra setting.

Built on: Convolution.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ExcursionOperatorsAndSpectralActionPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExcursionOperatorsAndSpectralActionPartII) (narrower).  
Needed by 1 paper (not checked):

- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Essentially compact distribution (general)

### Essentially smooth morphism

A morphism of schemes is essentially smooth if locally on source and target its affine ring map is a localization of a smooth finitely presented algebra. The localizations may invert arbitrary multiplicative subsets, so essential smoothness does not itself impose finite presentation.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [LefschetzPencilsAndVanishingCycles §7b.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles); [DeligneWeightsAndPurity §9.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity); [KTheoryFiniteLocalFields §5.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KTheoryFiniteLocalFields).  
Needed by 1 paper (not checked):

- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Essentially smooth morphism (localizations and henselian-trait base changes in étale specialization arguments)

### Euler characteristic of coherent cohomology

Also: Cohomological Euler characteristic; Length Euler characteristic.  
Let C be a complex of coherent sheaves on a scheme or formal scheme X over a field k or a local ring R, with only finitely many nonzero cohomology groups H^i(RGamma(X,C)). If those groups are finite-dimensional over k, define chi(X,C)=sum_i (-1)^i dim_k H^i(X,C); when they instead have finite R-length, use sum_i (-1)^i length_R H^i(X,C). The finiteness assumptions are part of the definition of this numerical invariant, and the cohomology here is hypercohomology for a complex.

Built on: Coherent sheaf; Perfect complex; Hypercohomology; Derived tensor product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeKTheoryOperationsPartII §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperationsPartII) (narrower); [SchemeKTheoryOperationsPartII §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperationsPartII) (narrower); [AlgebraicModuliForArithmeticGeometry §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Euler characteristic (Length over O_Fbreve of supported perfect complexes with proper scheme support, including derived intersections and their Tor spectral sequences)

### Euler semicharacteristic

Also: Semicharacteristic; Half Euler characteristic.  
For finite-dimensional cohomology in odd dimension 2m+1, the integer Euler semicharacteristic is Σ_{i=0}^m(−1)^i dim H^i. Its reduction modulo two is also commonly called the semicharacteristic; the integer version and the coefficient field must be specified.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SymplecticReidemeisterTorsionModSquares §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticReidemeisterTorsionModSquares) (same).  
Needed by 1 paper (not checked):

- [Amina Abdurrahman, Akshay Venkatesh, *Symplectic L-functions and symplectic Reidemeister torsion (mod squares)*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-3): as Euler semicharacteristic (general)

### Euler system

For a Galois representation T and a specified family of finite abelian extensions K(m), an Euler system is a collection of cohomology classes c_m whose corestrictions satisfy cor(c_(mℓ))=P_ℓ(Frob_ℓ^(-1))c_m at newly adjoined eligible primes, and the prescribed identity relation at already present primes. The cohomological degree, ramification set, Euler polynomial, Frobenius convention and allowed indices are part of the definition; classes may be linear maps from a fixed source by applying the relation pointwise.

Built on: Galois representation; Corestriction in group cohomology; Frobenius polynomial.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EulerSystemsAndKolyvaginSystems §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EulerSystemsAndKolyvaginSystems) (narrower); [AutomorphicCongruences §3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicCongruences) (narrower).  
Needed by 1 paper (not checked):

- [Kentaro Nakamura, *Zeta morphisms for rank two universal deformations*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Euler system (linear-map-valued cyclotomic Euler system for universal rank-two deformations)

### Euler–Poincaré measure

An Euler–Poincaré measure on a suitable locally compact group G is an invariant signed measure normalized by vol_mu(Gamma\G)=chi(Gamma) for torsion-free cocompact lattices Gamma of finite cohomological type. In the real reductive setting this fixes the usual Euler–Poincaré normalization, which can vanish when the relevant symmetric space has vanishing Euler characteristic.

Built on: Lattice in a locally compact group; Group Euler characteristic.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [AutomorphicSpectralTheory §6.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory); [LevelOneAutomorphicFormsForClassicalGroups §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LevelOneAutomorphicFormsForClassicalGroups); [EndoscopicTransferAndUnitaryTraceComparison §6.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison).  
Needed by 1 paper (not checked):

- [Gaëtan Chenevier, Olivier Taïbi, *Discrete series multiplicities for classical groups over Z and level 1 algebraic cusp forms*, Publications Mathématiques de l'IHÉS (2020)](https://pmihes.centre-mersenne.org/volume/PMIHES_2020__131_/): as Euler–Poincaré measure (signed real centralizer measures in trace-formula masses)

### Even quadratic lattice

Also: Even lattice.  
For a quadratic lattice L over Z with polarization B(x,y)=Q(x+y)-Q(x)-Q(y), evenness means Q(L)⊂Z, equivalently B has integral entries and even diagonal. Over the integers O_F of a number field one must specify the value ideal a and require Q(L)⊂a; the trace-even convention uses a=d_F^(-1), while O_F-integrality uses a=O_F.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [IntegralLattices §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralLattices) (narrower); [ThetaSeries §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ThetaSeries) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Needed by 1 paper (not checked):

- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Even lattice (O_F-lattices with Q(L)⊂the inverse different, hence an even trace lattice)

### Even stratification

Also: JMW stratification.  
Relative to a coefficient ring Λ, a stratification is even in the parity-sheaf sense if for all finite free local systems L,L′ on every stratum, Ext^i(L,L′) is a free Λ-module and vanishes for odd i. Equivariant versions take these Ext groups in the corresponding equivariant category; finite-rank hypotheses may additionally be imposed when required.

Built on: Stratification; Local system; Yoneda extension group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SheafTheoreticSmithTheory §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafTheoreticSmithTheory) (same).  
Needed by 1 paper (not checked):

- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as JMW stratification (JMW freeness and odd-Ext vanishing for finite free local systems)

### Exceptional ordinary representation

Let V be an ordinary local p-adic representation with a specified ordinary subrepresentation V-plus and quotient V-minus. In the rank-one-quotient convention, V is exceptional when V-minus is the trivial character; a global representation with such quotients is exceptional if this occurs at at least one place above p. For higher-rank quotients an invariant-vector condition is a separate possible convention and is not substituted for triviality here.

Built on: Ordinary Galois representation.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Exceptional ordinary representation (rank-two CM-twisted ordinary representation; trivial quotient at some w above p)

### Exceptional real zero

Also: Landau–Siegel zero; Siegel zero.  
For a real primitive Dirichlet character χ of conductor q, an exceptional real zero is a real zero β of L(s,χ) in the exceptional interval 1-c/log q<β<1, with c>0 fixed as part of a classical uniform zero-free-region convention. For quadratic K, the corresponding terminology for ζ_K refers to the zero of its real quadratic Dirichlet factor. A family-wide absence hypothesis uses the same constant throughout.

Built on: Dedekind zeta function; Hecke L-function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticNumberTheoryPartI §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartI) (same); [ZerosOfLFunctions §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZerosOfLFunctions) (wider).  
Needed by 1 paper (not checked):

- [Ilya Khayutin, *Joint equidistribution of CM points*, Annals of Mathematics 189 (2019), no. 1](https://annals.math.princeton.edu/2019/189-1/p04): as Exceptional Landau–Siegel zero (Landau–Siegel zero of a quadratic Dedekind zeta function)

### Exponential decay at a cusp

After choosing cusp coordinates and a positive cusp-height function H, a function has exponential decay there if |f|≤C exp(-cH) for some C,c>0 sufficiently far into a fundamental cusp neighborhood. Requiring the same property for a specified family of derivatives defines decay in the corresponding smooth topology; the height and directions in a higher-rank cusp must be stated.

Built on: Cusp of a modular curve.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [HilbertModularForms §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularForms); [MaassForms §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MaassForms); [BianchiModularForms §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BianchiModularForms).  
Needed by 1 paper (not checked):

- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Exponential decay at a cusp (Hilbert modular functions and specified derivatives on cusp neighborhoods)

### Exponential growth in vertical strips

Also: At most exponential cusp growth.  
A function F on the upper half-plane has at most exponential growth in vertical strips if, for every a<b and C>0, there are A,B>0 such that ||F(x+iy)||≤A exp(By) for a≤x≤b and y≥C. For finite-dimensional vector-valued functions any norm gives the same condition; the constants may depend on the strip and its lower height.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [QSeriesPartitionsAndMockModularForms §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QSeriesPartitionsAndMockModularForms) (narrower).  
Needed by 1 paper (not checked):

- [Frank Calegari, Vesselin Dimitrov, Yunqing Tang, *The unbounded denominators conjecture*, Journal of the American Mathematical Society (2025)](https://math.uchicago.edu/~fcale/research.html): as Moderate growth in vertical strips (The paper calls this moderate growth in vertical strips)

### Exponential polynomial

On a finite-dimensional real vector space, an exponential polynomial is a finite sum sum_lambda P_lambda(T) exp(lambda(T)) with complex linear functionals lambda and polynomial coefficients P_lambda. Combine equal exponents; its polynomial part is the coefficient P_0 of exponent zero, which need not be constant in general.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [LinearFormsInLogarithms §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LinearFormsInLogarithms) (narrower); [AutomorphicSpectralTheory §3.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Exponential polynomial (multivariate truncation asymptotics; zero-exponent part)

### Extended affine Weyl group

For a split connected reductive group with maximal torus T, its extended affine Weyl group is X_*(T)⋊W, acting on X_*(T)⊗R by translations and the finite Weyl action. The affine Weyl subgroup uses the coroot lattice instead of X_*(T), so central translations remain in the extended group. In a dual weight-space convention one uses X^*(T) and roots; a p-dot action rescales translations by p and conjugates the action by a chosen Weyl-vector shift.

Built on: Abstract root datum of a reductive group; Affine Weyl group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ReductiveGroupsPartII §RG2.4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [SmoothRepresentationsOfLocalGroups §SR.1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower); [ReductiveGroupsPartII §Decompositions for `GL_n`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [ReductiveGroupsPartII §RG2.4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Extended affine Weyl group (GL_n with full Z^n translations and p-dot action)

### Extended pure inner twist

Also: Extended pure inner form.  
In the B(G) formulation, an extended pure inner twist of G is inner-twist data refined by a basic G-isocrystal class, retaining its descent data rather than only the resulting inner form. For a representative b in G(F_breve), its associated group is J_b(R)={g∈G(R tensor_F F_breve):g b=b sigma(g)}, with the natural F-structure; for basic b this is an inner form of G.

Built on: Inner form; Kottwitz set; Isocrystal.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BunGAndNewtonStrata §1.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata) (narrower); [AdmissiblePairsAndPadicHodgeStructures §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdmissiblePairsAndPadicHodgeStructures) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Needed by 1 paper (not checked):

- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Extended pure inner form (basic unramified-isocrystal presentation via J_b)

### Extension of structure group

For a homomorphism H→G of group schemes and a right H-torsor P over X, extension of structure group is the right G-torsor P times^H G, the quotient of P times G by (p,g)h=(ph,h^(-1)g). In tensor-functor language it is precomposition with restriction Rep(G)→Rep(H). The torsor and quotient are interpreted in the topology appropriate to the group schemes.

Built on: Finite étale torsor; Algebraic representation; Group-valued coefficient object.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [RelativeFarguesFontaine §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontaine) (narrower).  
Needed by 1 paper (not checked):

- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Extension of structure group (general)

### Exterior epimorphism

Also: Outer epimorphism.  
An exterior epimorphism from a group Π to G is the orbit of a surjective homomorphism Π→G under postcomposition by inner automorphisms of G. For a free group with fixed ordered basis this is a generating tuple modulo simultaneous conjugation.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [InverseGaloisAndArithmeticFundamentalGroups §IG.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (narrower).  
Needed by 1 paper (not checked):

- [William Y. Chen, *Nonabelian level structures, Nielsen equivalence, and Markoff triples*, Annals of Mathematics 199 (2024), no. 1](https://annals.math.princeton.edu/2024/199-1/p05): as Exterior epimorphism (generating pairs modulo simultaneous target conjugation)

### Exterior power bidual

Also: Exterior bidual.  
For a module M over a commutative ring R and r≥0, its rth exterior bidual is cap_R^r M=Hom_R(wedge_R^r Hom_R(M,R),R). When M is a lattice and rational duality gives an embedding into its rational exterior power, this is the lattice of elements on which every determinant of r integral R-linear functionals has integral value.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [IntegralIwasawaTheory §12.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralIwasawaTheory) (wider); [EulerSystemsAndKolyvaginSystems §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EulerSystemsAndKolyvaginSystems) (narrower).  
Needed by 1 paper (not checked):

- [Samit Dasgupta, Mahesh Kakde, *On the Brumer–Stark conjecture*, Annals of Mathematics 197 (2023), no. 1](https://annals.math.princeton.edu/2023/197-1/p05): as Exterior power bidual (R=Z[G], torsion-free unit module, rational exterior-power model)

### F-isocrystal with coefficients

Also: F-isocrystal with coefficient field; F-isocrystal with algebraically closed coefficients.  
In a K-linear category of convergent or overconvergent F-isocrystals, an object with coefficients in a finite extension L/K is an object M with a unital K-algebra action L→End(M), and morphisms commute with that action. Extension to L′ uses M⊗_L L′; for an algebraic extension Ω/K use the filtered 2-colimit over finite intermediate fields, so objects and morphisms descend to some finite coefficient field.

Built on: Convergent F-isocrystal; Overconvergent F-isocrystal.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [PadicDifferentialEquationsAndRigidCohomologyPartII §MS.6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomologyPartII) (narrower).  
Needed by 1 paper (not checked):

- [Nobuo Tsuzuki, *Minimal slope conjecture of F-isocrystals*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-1): as F-isocrystal with coefficient field (finite coefficient extension; convergent and overconvergent categories); F-isocrystal with algebraically closed coefficients (algebraic closure as a filtered 2-colimit of finite coefficient extensions)

### Faltings metric

On the determinant of invariant differentials of a g-dimensional complex abelian variety, the Faltings metric is ||α||²=(i^{g²}/2^g)∫_{A(C)}α∧bar(α). For a Jacobian this is the determinant of the curve pairing (i/2)∫η_j∧bar(η_k).

Built on: Complex analytification; Hodge determinant line bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArakelovGeometryAndAbelianHeights §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (same); [ArakelovGeometryAndAbelianHeightsPartII §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Faltings metric (Jacobian Hodge determinant and curve L² pairing)

### Fano scheme of linear spaces

Also: Fano scheme.  
For a projective subscheme X⊂P^n, the Fano scheme F_r(X) is the closed subscheme of Gr(r+1,n+1) representing projective r-planes contained scheme-theoretically in X. Its scheme structure is defined by restriction of the equations of X to the universal subbundle; for quadrics these require the restricted quadratic forms to vanish.

Built on: Pencil of quadrics.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticStatisticsPartII §1.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartII) (narrower); [ArithmeticStatisticsPartVII §Ogr smooth projective](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartVII) (narrower).  
Needed by 1 paper (not checked):

- [Manjul Bhargava, Benedict H. Gross, Xiaoheng Wang, appendix by Tim Dokchitser and Vladimir Dokchitser, *A positive proportion of locally soluble hyperelliptic curves over Q have no point over any odd degree extension*, Journal of the American Mathematical Society (2017)](https://collaborate.princeton.edu/en/publications/a-positive-proportion-of-locally-soluble-hyperelliptic-curves-ove/): as Fano scheme ((g−1)-planes in a smooth intersection of two quadrics)

### Fargues–Fontaine annulus period ring

Also: B_I.  
For an interval I contained in (0,1), B_I is the separated completion of B^b for the family of Witt-vector Gauss norms with radius in I. A closed compact interval gives a Banach ring using the maximum of its endpoint norms, and B=B_(0,1) carries the resulting Fréchet topology; B+ denotes the closure of B^(b,+) in B.

Built on: Bounded Fargues–Fontaine period ring; Witt-vector Gauss norm; Fréchet space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RelativeFarguesFontainePartII §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontainePartII) (wider); [RelativeFarguesFontainePartII §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontainePartII) (same); [VectorBundlesAndIsocrystals §Relative annuli and their section rings](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (narrower); [PadicDifferentialEquationsAndRigidCohomology §RD.0.54](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as Period ring on an annulus (compact annuli, the full open annulus, and the closure-defined B+)

### Fiber product of formal schemes

Also: Formal fiber product.  
For morphisms X to S and Y to S of adic formal schemes, their fiber product is the formal scheme representing pairs of morphisms to X and Y whose composites to S agree. On affine adic charts Spf(B), Spf(C) over Spf(A), it is Spf(B completed-tensor_A C), completed for the topology generated by the two ideals of definition, whenever these charts lie in the chosen category. In the locally Noetherian setting one imposes the usual finiteness hypotheses ensuring the resulting formal scheme stays in that category.

Built on: Adic formal scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicSpacesPartIII §F0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (wider).  
Needed by 1 paper (not checked):

- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Fiber product of formal schemes (Products over Spf O_Fbreve and closed formal diagonals, graphs, intersections and fixed loci in unitary Rapoport–Zink spaces)

### Field of definition of a representation

Also: Realizability over a subfield; Rationality of a representation.  
For fields K⊂L and an L-representation V of a group, a K-form is a K-representation V_0 with an equivariant L-linear isomorphism L tensor_K V_0≅V. The field K is a field of definition when such a form exists, which is stronger than requiring the character values to lie in K.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [CharacterTheory §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/CharacterTheory) (narrower); [FiniteGroupInvariants §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteGroupInvariants) (narrower).  
Needed by 1 paper (not checked):

- [Tomoyuki Abe, *On the Serre conjecture for Artin characters in the geometric case*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Field of definition (Q_l-forms of representations over Q_lbar)

### Field of definition of an algebraic cycle

Also: Cycle defined over a field.  
An algebraic cycle on X over an extension L/k is defined over k if it is the base change of a cycle on X over k, with its multiplicities. In characteristic zero, for cycles over an algebraic closure this is equivalent to invariance under Gal(kbar/k); in particular a sum of closed-point conjugates may descend even when its individual geometric points do not.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [EffectiveDiophantineMethods §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EffectiveDiophantineMethods) (narrower).  
Needed by 1 paper (not checked):

- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Cycle defined over a field (finite CM zero-cycles on canonical characteristic-zero models)

### Field of moduli

For an algebraic object X over an algebraically closed extension Ω/k, its field of moduli relative to Ω/k is the fixed field of automorphisms σ∈Aut(Ω/k) for which the conjugate X^σ is isomorphic to X with all specified structures. In a coarse-moduli setting it is the residue field of the corresponding geometric isomorphism class under the usual descent hypotheses, and need not itself be a field of definition.

Built on: Galois conjugate of an algebraic object; Field of definition; Coarse moduli space of curves.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PELModuli §M6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower); [BelyiMaps §11.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (narrower); [InverseGaloisAndArithmeticFundamentalGroups §IG.3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (narrower); [HyperellipticCurves §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperellipticCurves) (narrower).  
Needed by 1 paper (not checked):

- [Jacob Tsimerman, *The André-Oort conjecture for A_g*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p02): as Field of moduli (polarized abelian varieties over Q̄; the CM embedding is not automatically marked)

### Field of norms

For an arithmetically profinite infinite extension L/K of local fields, the field of norms is the characteristic-p valued field whose multiplicative monoid consists of norm-compatible systems over the finite intermediate extensions. Multiplication is coordinatewise, addition is defined by the limit of norm operations from sufficiently high levels, and the valuation is induced by the compatible normalized valuations; the APF hypotheses are required for this construction.

Built on: Local field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FieldOfNorms §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FieldOfNorms) (same); [FieldOfNorms §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FieldOfNorms) (same).  
Needed by 1 paper (not checked):

- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Field of norms (cyclotomic tower K(μ_(p∞))/K)

### Figure-eight knot

Also: 4₁ knot.  
The figure-eight knot is the ambient-isotopy class of the closure of the three-strand braid (σ₁σ₂⁻¹)². It is the knot denoted 4₁ in standard knot tables; a particular embedded representative is not part of the invariant.

Built on: Knot.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same).  
Needed by 1 paper (not checked):

- [Uri Bader, David Fisher, Nicholas Miller, Matthew Stover, *Arithmeticity, superrigidity, and totally geodesic submanifolds*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.4): as Figure-eight knot (knot complement in the hyperbolic 3-manifold application)

### Filtered F-isocrystal

For a smooth p-adic formal scheme with special fiber and analytic generic fiber, a filtered F-isocrystal consists of a crystalline F-isocrystal on the special fiber together with an exhaustive separated locally split filtration on its convergent vector-bundle realization on the generic fiber. The realization carries its induced integrable connection and the filtration satisfies Griffiths transversality; morphisms respect Frobenius, connection and filtration.

Built on: F-crystal; Isocrystal; Filtered vector bundle with connection; Convergent connection; Adic generic fiber.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [CohomologyComparisonsPartII §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CohomologyComparisonsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Filtered F-isocrystal (coherent F-isocrystals on the reduced special fiber with convergent realization obtained by descent)

### Finite descent locus

Also: Finite étale descent obstruction locus.  
The finite descent locus of a variety is the set of adelic points surviving every torsor under a finite group scheme: for each such torsor some twist over the ground field has an adelic point mapping to the given one. In the finite étale version use finite étale torsors, and at archimedean places one may use connected components to define the modified locus.

Built on: Finite étale torsor; Modified adelic point; Twist of a torsor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GaloisSectionsPadicPeriodMaps §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaloisSectionsPadicPeriodMaps) (narrower); [HeightsRationalPointsAndObstructions §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower).  
Needed by 1 paper (not checked):

- [L. Alexander Betts, Jakob Stix, *Galois sections and p-adic period mappings*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.2): as Finite descent locus (modified adelic points of a proper curve)

### Finite holomorphic map

A morphism of complex analytic germs is finite if the source local analytic algebra is a finite module over the target local algebra. For sufficiently small representatives this is equivalent to a proper holomorphic map with finite fibers; the global definition is locally this finite-algebra condition.

Built on: Analytic germ.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [FuchsianOrbifolds §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifolds); [AnalyticStableMaps §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps); [NoncongruenceModularForms §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncongruenceModularForms).  
Needed by 1 paper (not checked):

- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Finite holomorphic map (finite holomorphic germs and proper finite representatives)

### Finite locally free group scheme

A finite locally free group scheme over S is a group object in S-schemes whose structure morphism is finite locally free. Its order is the locally constant rank of its coordinate algebra over the base; commutativity is an additional condition, imposed for Cartier duality and p-divisible torsion levels.

Built on: Finite locally free morphism.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ModularCurves §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurves); [FiniteFlatGroupsAndIntegralPadicHodgeTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory); [AbelianSchemesAndArithmeticModuli §A3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli).  
Needed by 1 paper (not checked):

- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Finite locally free group scheme (commutative finite flat torsion group schemes)

### Finite locally free morphism

A morphism f:X→S is finite locally free if it is affine and f_*O_X is a finite locally free O_S-module. Its degree at a point is the rank of that module near the point, and constant degree means this rank is constant. For an adic formal morphism use finite locally free complete algebras on affine formal charts, compatibly with the ideals of definition.

Built on: Adic formal scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ModularCurves §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurves) (narrower); [AdicSpacesPartIII §R3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower).  
Needed by 1 paper (not checked):

- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Finite locally free morphism (scheme and adic formal morphisms of constant degree q+1)

### Finite quadratic module

A finite quadratic module is a finite abelian group A with q:A→Q/Z such that q(nx)=n²q(x) and b(x,y)=q(x+y)-q(x)-q(y) is biadditive and nondegenerate. A discriminant example is L#/L with q induced by Q for an even lattice. Over O_F retain, when specified, its module structure and quadratic refinement to F/d_F^(-1), whose trace is the Q/Z-valued form.

Built on: Even quadratic lattice; Self-dual lattice.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [IntegralLattices §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralLattices); [LatticePackingsAndPerfectForms §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LatticePackingsAndPerfectForms); [Rank24LatticeConstructions §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Rank24LatticeConstructions).  
Needed by 1 paper (not checked):

- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Finite quadratic module (discriminant groups of trace-even lattices, with O_F refinement)

### Finite type morphism of algebraic spaces

Also: Algebraic space of finite type.  
A morphism of algebraic spaces is locally of finite type if, after choosing étale scheme charts on source and target, the resulting local scheme morphisms are locally of finite type. It is of finite type if it is also quasi-compact; this does not impose separatedness or properness.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [SchemeAndStackFoundations §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [SchemeAndStackFoundations §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Algebraic space of finite type (finite-type algebraic spaces over the coefficient base)

### Finite étale morphism of diamonds

Also: Finite étale cover of a diamond.  
A morphism of diamonds is finite étale if its pullback along every map from a perfectoid space to the target is represented by a finite étale morphism of perfectoid spaces. Its geometric fiber is the finite set obtained by pullback to Spa(C,C+) for an algebraically closed perfectoid field; surjectivity is an additional condition if cover means a covering family.

Built on: Diamond; Perfectoid space; Étale analytic morphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondsAndVStacks §D3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (wider).  
Needed by 1 paper (not checked):

- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Finite étale cover of a diamond (finite étale covers with fiber functors at geometric points)

### Finite-slope part

For a p-adic space or complex with commuting compact Hecke operators admitting slope decompositions, its finite-slope part is assembled from the finite-slope spectral pieces, on which the selected operators have nonzero eigenvalues, with the prescribed limit topology. For a contracting torus monoid one takes simultaneous finite slope so that its action extends to the torus group; in a Jacquet-type construction this is applied after invariants or derived invariants under a compact open unipotent subgroup. The analytic slope construction, its topology, and the derived enhancement are part of the definition and cannot in general be replaced by unrestricted algebraic localization.

Built on: Spherical Hecke algebra; Locally analytic vector.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicFamiliesPartII §7.1b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamiliesPartII) (narrower); [OverconvergentAutomorphicForms §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OverconvergentAutomorphicForms) (narrower).  
Needed by 1 paper (not checked):

- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Finite-slope part (Lambda-smooth B(Q_p)-complexes, contracting T^+ and compact unipotent invariants)

### Finitely presented smooth representation

A smooth representation over an Artinian coefficient ring is finitely presented in the compact-induction sense if it admits an exact sequence c-Ind_(K_1)^G W_1→c-Ind_(K_0)^G W_0→V→0, with K_i compact open and W_i finite coefficient modules. In the torsion-DVR convention use W_i of finite length; the ambient category and this generating class are part of the definition.

Built on: Compact induction; Smooth representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModpRepresentationsOfGL2OverLocalFields §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModpRepresentationsOfGL2OverLocalFields) (same).  
Needed by 1 paper (not checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Finitely presented smooth representation (torsion O_L coefficients with finite-length inducing representations)

### Firm algebra

Also: Quasi-unital algebra.  
An associative algebra R, not required to have an identity, is firm if its multiplication map R⊗_R R→R is an isomorphism. A left R-module M is firm if the action map R⊗_R M→M is an isomorphism; this is the smooth-module convention used for such an algebra.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower); [ExoticMonoidalStructuresAndAbstractAutomorphicity §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExoticMonoidalStructuresAndAbstractAutomorphicity) (narrower); [PerfectoidSpaces §P0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower).  
Needed by 1 paper (not checked):

- [Gal Dor, *Exotic Monoidal Structures and Abstractly Automorphic Representations for GL(2)*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Quasi-unital algebra (possibly nonunital quasi-unital algebra and its smooth/firm modules)

### First occurrence index for Bessel descent

Also: Bessel first occurrence index.  
For an automorphic realization C and the family of Bessel descents indexed by ell, its first occurrence index in the decreasing-dimension convention is the largest admissible ell for which a Bessel module is nonzero for at least one rational Bessel datum of that index. If the set is empty the index is left undefined unless a separate convention is imposed, and all larger-index modules vanish by definition.

Built on: Bessel module.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as First occurrence index (general)

### Fixed-point group scheme

For a group P acting by automorphisms on a group scheme G, the fixed-point group functor sends T to the elements of G(T) fixed by every element of P. When represented, it is the scheme-theoretic intersection of the equalizers of each automorphism with the identity; its identity component and component group are taken scheme-theoretically under the usual existence hypotheses.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ReductiveGroupsPartII §RG2.2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [ReductiveGroupsPartII §RG2.0a.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Fixed-point group scheme (finite automorphism group of a reductive group, with identity component and component group)

### Fixed-point ideal

Also: Difference ideal.  
For an automorphism sigma of a commutative ring A, the fixed-point ideal is generated by all a-sigma(a), a in A. The closed subscheme Spec(A/I_sigma) is the equalizer of sigma and the identity on Spec A; it is not the invariant subring.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularCurvesPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurvesPartII) (same); [ReductiveGroupsPartII §RG2.0a.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [PadicDifferentialEquationsAndRigidCohomology §RD.6.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Tomoyuki Abe, *On the Serre conjecture for Artin characters in the geometric case*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Fixed-point ideal (ring automorphism)

### Flat family of coherent sheaves

A flat family of coherent sheaves on X parametrized by T is a coherent sheaf F on X×T which is flat over T at every stalk. Its fiber at t is the pullback to X×Spec k(t), and conditions such as stability and fixed invariants are imposed on these fibers separately.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [StableReduction §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction); [AlgebraicModuliForArithmeticGeometry §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry); [SchemeAndStackFoundations §4.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations).  
Needed by 1 paper (not checked):

- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Flat family of coherent sheaves (stable-sheaf families with fixed Mukai vector)

### Flicker–Rallis period

Also: Linear distinguished period.  
For a quadratic extension E/F, a Flicker–Rallis period integrates an automorphic form on GL_n(A_E) over GL_n(F)\GL_n(A_F) against a specified character, usually eta_(E/F)^(n-1) composed with determinant. Remove the appropriate split central subgroup when needed for convergence, and use products of these periods for product groups and Levi blocks.

Built on: Automorphic form; Quadratic character of a global field extension; Tamagawa measure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GanGrossPrasadUnitaryGroups §6.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (same).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Flicker–Rallis period (quadratic-character distinguished global linear period)

### Fontaine homomorphism

Also: Fontaine projection; θ.  
For a perfectoid ring of integers O_C with tilt O_C^flat, Fontaine’s homomorphism θ:W(O_C^flat)→O_C sends a Teichmüller expansion Σ p^n[x_n] to Σ p^n x_n^sharp. It extends after inverting p and continuously to the de Rham period ring, whose positive subring has quotient C; relative perfectoid versions use the same formula.

Built on: Tilt of a perfectoid field; Fontaine period ring A_inf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (wider); [PerfectoidSpaces §P1.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (wider); [PadicPeriodRings §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicPeriodRings) (narrower); [PadicPeriodRings §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicPeriodRings) (narrower).  
Needed by 1 paper (not checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Fontaine projection (projection from B_st^+ through its chosen B_dR^+ embedding)

### Fontaine operator

On the unipotent cyclotomic part of a decompleted B_dR representation, the logarithmic infinitesimal Galois action defines a nilpotent Fontaine operator. For a flat filtered lift with two graded weights 0 and k, its off-diagonal map induces N:W₀→W_k(k), using the generalized zero-eigenspace and extending scalars back to C.

Built on: Filtered semilinear period module; Hodge–Tate representation; Relative de Rham period sheaf; Sen operator; de Rham period ring.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [TriangulineVarietyAndItsLocalModel §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TriangulineVarietyAndItsLocalModel); [TriangulineVarietyAndItsLocalModel §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TriangulineVarietyAndItsLocalModel); [TriangulineVarietyAndItsLocalModel §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TriangulineVarietyAndItsLocalModel).  
Needed by 1 paper (not checked):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Fontaine operator (two-weight finite representations and canonical LB period lifts)

### Fontaine–Laffaille torsion representation

Also: Crystalline torsion representation.  
For an unramified p-adic field and a specified Fontaine–Laffaille weight interval, a torsion crystalline representation in the subquotient convention is a finite torsion Galois module arising as a subquotient of a stable lattice in a crystalline representation whose Hodge–Tate weights lie in that interval. Integral objects are defined with the compatible lattice or inverse-limit convention. The interval and weight-sign convention are essential; an extension is called crystalline only when its middle term lies in this category.

Built on: Potentially crystalline representation; Invariant lattice; Hodge–Tate representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.P5a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (same); [LocalGaloisDeformationRings §6.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (same); [SelmerIwasawaCohomology §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SelmerIwasawaCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Akshay Venkatesh, *Derived Hecke algebra and cohomology of arithmetic groups*, Forum of Mathematics, Pi (2019)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/BADF0B03E07822811271129A9C7BEDED): as Fontaine–Laffaille crystalline torsion representation (Q_p; weights [-(p-3)/2,(p-3)/2] and crystalline extension classes)

### Fontaine–Messing period morphism

The Fontaine–Messing period morphism is the natural map from the crystalline syntomic complex to the étale nearby-cycle complex of the corresponding p-adic Tate coefficients. It is constructed by evaluating crystalline classes in period rings and using the fundamental syntomic period sequence, followed by Galois descent; the integral target and scaling depend on whether divided or undivided Frobenius is used.

Built on: Crystalline syntomic complex; Nearby-cycle cohomology; Crystalline period ring; Étale Tate twist.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CohomologyComparisonsPartII §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CohomologyComparisonsPartII) (wider).  
Needed by 1 paper (not checked):

- [Pierre Colmez, Wiesława Nizioł, *Syntomic complexes and p-adic nearby cycles*, Inventiones Mathematicae (2017)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Fontaine–Messing period morphism (α_(r,n):S_n(r)→i*Rj_* Z/p^n(r)′ with the paper’s normalized target)

### Form of an algebraic group

Also: Twisted form of an algebraic group.  
For an algebraic group G over a field k and a specified extension L/k, an L/k-form of G is a k-group H equipped with, or admitting, an isomorphism H_L ≅ G_L. Usually L is a separable closure; split and inner forms impose additional conditions on the group and on its descent cocycle, respectively.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [SchemeAndStackFoundations §1.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Ilya Khayutin, *Joint equidistribution of CM points*, Annals of Mathematics 189 (2019), no. 1](https://annals.math.princeton.edu/2019/189-1/p04): as Form of an algebraic group (Q-forms of PGL₂ defined by quaternion algebras)

### Formal algebraic space

An adic formal algebraic space is an étale sheaf admitting a representable étale surjective atlas by an adic formal scheme, with diagonal representable by formal schemes. Equivalently in the adic setting it is given by compatible algebraic-space thickenings with an ideal of definition, glued by an étale equivalence relation. Noetherianity and finite-type hypotheses are additional conditions.

Built on: Adic formal scheme.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [PELModuliPartII §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII).  
Needed by 1 paper (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Formal algebraic space (adic formal algebraic spaces used as smooth atlases)

### Formal algebraic stack

In the adic convention, a formal algebraic stack is a stack with diagonal representable by formal algebraic spaces and a representable smooth surjective atlas by an adic formal scheme. Locally an ideal of definition presents it as compatible algebraic-stack thickenings, with the induced adic topology; Noetherianity, finite type and flatness are additional conditions.

Built on: Stack in groupoids; Formal algebraic space; Adic formal scheme.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ModularCurvesPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurvesPartII).  
Needed by 1 paper (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Formal algebraic stack (adic p-adic stacks with finite-type and flat substacks)

### Formal complex multiplication

A one-dimensional p-divisible formal group over a mixed-characteristic p-adic valuation ring, with special-fiber height h, has formal complex multiplication by an order O in a degree-h extension of Q_p when it carries a faithful O-action extending integer multiplication. An elliptic curve over that valuation ring has formal CM when its completed formal group has such an action; this does not require the elliptic curve itself to have global CM.

Built on: Lubin–Tate formal module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LubinTateFormalModulesAndQuasiCanonicalLifts §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (wider).  
Needed by 1 paper (not checked):

- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as Formal complex multiplication (Height-two elliptic formal group with action of the unramified quadratic integers)

### Formal Gaussian integral

Also: Wick functional.  
For an invertible symmetric matrix Lambda over a characteristic-zero field, the normalized formal Gaussian functional is g↦[exp((h/2)sum_(i,j)(Lambda^−1)_(ij) partial_i partial_j)g]_(w=0). It sends 1 to 1 and evaluates monomials by Wick pairings with covariance h Lambda^−1; it extends to completed perturbative series whenever each coefficient receives finitely many contractions. This convention corresponds formally to the Gaussian with exponent −w^t Lambda w/(2h), with its determinant normalization divided out.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HabiroNahmSeries §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HabiroNahmSeries) (same); [HabiroNahmSeries §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HabiroNahmSeries) (narrower).  
Needed by 1 paper (not checked):

- [Stavros Garoufalidis, Peter Scholze, Campbell Wheeler and Don Zagier, *The Habiro ring of a number field*, arXiv:2412.04241](https://arxiv.org/abs/2412.04241): as Formal Gaussian integral (general)

### Formal group logarithm

Also: Formal logarithm.  
For a commutative d-dimensional formal group F over a characteristic-zero field, its normalized logarithm is the formal map log_F(X)=X+terms of degree at least two satisfying log_F(F(X,Y))=log_F(X)+log_F(Y). With a nonarchimedean norm it is evaluated only on its convergence domain; for a one-dimensional formal module it also intertwines scalar endomorphisms with their linear coefficients.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LubinTateFormalModulesAndQuasiCanonicalLifts §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (narrower).  
Needed by 1 paper (not checked):

- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as Formal logarithm (One-dimensional Lubin–Tate logarithm, derivative one at the origin)

### Formal hermitian module

For a quadratic extension E/F of nonarchimedean local fields, a formal hermitian module over a suitable nilpotent base is a p-divisible strict O_F-module with an O_E-action and a principal quasi-polarization in the relative strict-module duality. The induced Rosati involution must restrict to the nontrivial automorphism of E/F; dimensions, heights, signature conditions and a supersingularity requirement are additional specified moduli conditions.

Built on: Strict formal module; Quasi-polarization of a p-divisible group; Supersingular p-divisible group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PELModuliPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower); [PELModuliPartII §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower); [PELModuliPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower).  
Needed by 1 paper (not checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Formal hermitian module (supersingular ramified unitary module of relative dimension n and height 2n)

### Formal module

Also: Formal O_F-module.  
For a complete discrete valuation ring O with a specified map to a base ring R, a formal O-module is a commutative smooth formal group over R with an O-action whose action on the tangent space is scalar through O→R. When multiplication by a uniformizer is an isogeny, its O-height h is specified by the rank q^h of its uniformizer-torsion; extra endomorphisms and determinant conditions specify special formal modules. A special formal O_D-module additionally carries an action of the maximal order of a division algebra D/F with the rank-one condition on Lie eigenspaces for its maximal unramified subring; this is the separately indexed special case.

Built on: Formal group; p-divisible group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LubinTateFormalModulesAndQuasiCanonicalLifts §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (narrower); [PELModuliPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower); [HilbertModularVarietiesAndShimuraCurves §R18.5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §12.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Needed by 1 paper (not checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Formal module (formal O_F-modules; special O_D-action in the Drinfeld case)

### Formal smoothness

A ring map A→B is formally smooth if every A-algebra map B→C/J with J nilpotent lifts to an A-algebra map B→C. In the adic or deformation setting require continuity and test in the specified category of complete local or Artinian coefficient algebras; small square-zero extensions suffice for the usual Artinian lifting condition.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DeformationAndDerivedPatchingAlgebra §1.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra) (narrower); [SchemeAndStackFoundations §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 1 paper (not checked):

- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Formal smoothness (continuous local maps of complete coefficient algebras)

### Formally smooth morphism

A morphism of functors is formally smooth if for every square-zero extension A′→A the map F(A′)→F(A)×_{G(A)}G(A′) is surjective. For groupoid-valued functors use the fiber product up to isomorphism and essential surjectivity; iterating gives the lifting condition for nilpotent extensions.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [AlgebraicModuliForArithmeticGeometry §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (same); [FunctorOfPoints §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctorOfPoints) (narrower).  
Needed by 1 paper (not checked):

- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Formally smooth morphism (morphisms of deformation functors and groupoids on local Artinian L-algebras)

### Fourier support of an automorphic representation

Also: Fourier support of an automorphic realization; Maximal Fourier support.  
For a specified automorphic realization C, its nilpotent Fourier support is the set of geometric nilpotent orbits admitting a rational orbit whose associated Fourier coefficient is nonzero on some vector of C. Its maximal Fourier support consists of maximal members in orbit-closure order; for classical groups one may record the corresponding partitions and use dominance order with the required orbit refinements. The realization and rational data remain part of the definition, even when only geometric labels are reported.

Built on: Nilpotent Fourier coefficient; Nilpotent orbit; Nilpotent orbit label.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [TwistedAutomorphicDescents §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TwistedAutomorphicDescents); [TwistedAutomorphicDescents §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TwistedAutomorphicDescents); [TwistedAutomorphicDescents §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TwistedAutomorphicDescents).  
Needed by 1 paper (not checked):

- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Fourier support of an automorphic realization (support of a specified automorphic realization, recorded by relevant partitions); Maximal Fourier support (maximal support in dominance or geometric closure order)

### Fractional part

Also: Arithmetic diamond bracket.  
For a real number x, its fractional part is x-floor(x), the representative of its class in R/Z in [0,1). In the polynomial analogue, the fractional part of a Laurent series x in F((theta^(-1))) is the sum of its strictly negative powers of theta, equivalently the representative of x modulo F[theta] with no polynomial part. For F=F_q and |theta|=q, this representative has absolute value less than one.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ExponentialSumsAndCircleMethodPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExponentialSumsAndCircleMethodPartII); [Equidistribution §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Equidistribution); [RotationDiscrepancy §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RotationDiscrepancy).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Fractional part (rational functions modulo F_q[theta] and p-integral rationals modulo Z); Arithmetic diamond bracket (p-integral rational fractional part, with q-orbit arithmetic weight and its shifted variant)

### Frobenius action on a coefficient sheaf

Also: Frobenius action on a sheaf.  
For an adic sheaf over a finite field, or a Weil sheaf with specified descent, geometric Frobenius at a closed point acts on its geometric stalk through the corresponding descent automorphism. The action is defined up to conjugation under change of geometric lift, so its characteristic polynomial and eigenvalue multiset are intrinsic.

Built on: Geometric stalk; Lisse Weil sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DeligneWeightsAndPurity §5.2.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (same); [EtaleCohomologyFoundations §F.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [EtaleCohomologyFoundations §F.10.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [FourierDeligneTransform §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierDeligneTransform) (narrower).  
Needed by 1 paper (not checked):

- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Frobenius action on a sheaf (stalk Frobenius and its induced cohomological action)

### Frobenius character value

For a one-dimensional finite-order Galois character chi and a finite place v where chi is unramified, put chi(v)=chi(Frob_v^arith). At a place where chi is ramified set chi(v)=0, so that its Artin Euler factor is uniformly (1-chi(v)N(v)^(-s))^(-1).

Built on: Frobenius element; Artin L-function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticNumberTheoryPartI §2.18a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartI) (same); [ArtinRepresentations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArtinRepresentations) (narrower).  
Needed by 1 paper (not checked):

- [Samit Dasgupta, Mahesh Kakde, Kevin Ventullo, *On the Gross–Stark Conjecture*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p03): as Frobenius character value (character cutting out a cyclic CM extension; ramified-zero convention)

### Frobenius lift

For a ring A with an ideal I and A/I of characteristic p, a lift of q-power Frobenius, q=p^a, is a ring endomorphism φ:A→A preserving I whose reduction is x↦x^q. In the topological setting require continuity, and over a coefficient ring with Frobenius σ require φ to be σ-semilinear on coefficients.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower); [ColemanIntegration §L1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ColemanIntegration) (narrower); [PrismaticCohomology §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Nobuo Tsuzuki, *Minimal slope conjecture of F-isocrystals*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-1): as Frobenius lift (continuous q-power lifts on coefficient fields and smooth lift algebras)

### Frobenius morphism

Also: Frobenius endomorphism.  
For a scheme X of characteristic p, its absolute Frobenius is the identity on the underlying space and raises sections of its structure sheaf to their pth powers. The relative Frobenius X to X^(p) is its factorization over the Frobenius twist of the base; for X over F_q the iterated q-power Frobenius is an F_q-endomorphism.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DeligneWeightsAndPurity §1.1.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (narrower).  
Needed by 1 paper (not checked):

- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Frobenius endomorphism (q-power Frobenius of abelian varieties over finite fields and its realizations)

### Frobenius structure

For a coefficient object M on a scheme in characteristic p in a theory equipped with Frobenius pullback, a Frobenius structure is an isomorphism Phi:F^*M→M for a specified power F of absolute Frobenius. Pullback includes the chosen lift of Frobenius on the coefficient field, so Phi can be semilinear; in a connection category Phi must be horizontal. Morphisms of Frobenius objects commute with Phi.

Built on: Horizontal morphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.3.25](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower); [PadicDifferentialEquationsAndRigidCohomology §RD.1.43](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower); [KloostermanSheavesAndBesselIsocrystals §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanSheavesAndBesselIsocrystals) (narrower).  
Needed by 1 paper (not checked):

- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Frobenius structure (specified Frobenius power and coefficient lift, with sigma=id in the stated F_p case)

### Fréchet–Stein algebra

A Fréchet–Stein algebra is a Fréchet algebra A equipped with a countable projective system of noetherian Banach algebras A_n with dense transition maps and A≅lim_n A_n, such that A_n is flat over A_(n+1) on the required module side. One specifies left, right or two-sided noetherianity and flatness; for left-module coadmissibility the tensor transition requires right A_(n+1)-flatness.

Built on: Fréchet space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocallyAnalyticDistributionsPartII §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticDistributionsPartII) (same).  
Needed by 1 paper (not checked):

- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Fréchet–Stein algebra (coefficient algebras for distribution-theoretic admissibility)
