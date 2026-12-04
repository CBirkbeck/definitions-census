# Number theory: definitions 801 to 900 of 1838

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Arithmetic gamma function over a function field

Also: Arithmetic gamma function; Function-field arithmetic gamma function.  
Let q=p^e, A=F_q[theta], and |theta|=q at infinity; put Dbar_0=1 and Dbar_i=product_{0<=j<i}(1-theta^(q^j)/theta^(q^i)) for i>=1. For y=sum_i y_i q^i in Z_p define Pi_ari(y)=product_{i>=0} Dbar_i^(y_i), converging in F_q((1/theta)), and define Gamma_ari(y)=Pi_ari(y-1). This convention uses normalized Carlitz factors Dbar_i, rather than the unnormalized factorial factors D_i.

Built on: q-adic digit expansion; Carlitz factorial.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Arithmetic gamma function (general)

### Arithmetic subgroup

For a linear algebraic group G over a number field k, choose a faithful k-representation and a full O_k-lattice in its representation space. A subgroup of G(k) is arithmetic if it is commensurable with the subgroup preserving that lattice, meaning their intersection has finite index in both; this commensurability condition is independent of the choices.

Built on: Integral point group; Algebraic representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdelicAlgebraicGroups §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (wider); [SiegelModularForms §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SiegelModularForms) (narrower); [BallQuotientsAndComplexHyperbolicLattices §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (narrower); [ArithmeticFuchsianGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticFuchsianGroups) (narrower).  
Needed by 1 paper (not checked):

- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Arithmetic subgroup (finite-index subgroup of a rational integral-point group preserving a Hermitian component)

### Arthur truncated trace

For a reductive adelic quotient with chosen Haar measures and test function f, form k_P(x,x)=Σ_(γ∈M_P(F))∫_(N_P(A))f(x⁻¹γnx)dn for each standard parabolic P. Arthur truncation replaces the diagonal kernel by k^T(x,x)=Σ_P(−1)^dim(a_P^G)Σ_(δ∈P(F)\G(F))τ̂_P^G(H_P(δx)−T_P)k_P(δx,δx). Its integral over the specified central quotient or function-field degree component, when convergent, is the truncated trace J^T(f).

Built on: Harish–Chandra map; Arthur truncation cone; Adele ring; Parabolic subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicSpectralTheory §6.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower); [AutomorphicSpectralTheory §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Needed by 1 paper (not checked):

- [Hongjie Yu, *Comptage des systèmes locaux ℓ-adiques sur une courbe*, Annals of Mathematics 197 (2023), no. 2](https://annals.math.princeton.edu/2023/197-2/p01): as Arthur truncated trace (test function 1_(GL_n(O)), fixed degree e, T=0 or general T)

### Arthur truncation characteristic function

Also: Arthur cutoff.  
Fix reduction-theoretic Siegel sets for a reductive group over a global field and a minimal parabolic. Arthur’s truncation characteristic function F^G(x,T) indicates whether some rational translate of x lies in the prescribed Siegel set with all relevant fundamental-weight coordinates of H_0(x)-T nonpositive; the analogous functions for parabolics use their projected data.

Built on: Adelic quotient; Harish-Chandra map; Positive Weyl chamber.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [AutomorphicSpectralTheory §6.22c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Arthur truncation characteristic function (cutoff from fixed Siegel data and truncation parameter)

### Arthur truncation cone

Also: Dual positive truncation chamber.  
Choose a minimal parabolic and, for P⊂Q, let a_P^Q be the quotient of their real Harish–Chandra spaces with its simple coroots and dual fundamental weights. The dual truncation cone is the set of H for which every such fundamental weight is strictly positive, and its characteristic function is denoted τ̂_P^Q. For GL_n with block sizes n₁,…,n_r and coordinates H_j, the weights are Σ_(j≤i)H_j−(n₁+⋯+n_i)/n·Σ_jH_j, restricted to Σ_jH_j=0 for a_P^G.

Built on: Harish–Chandra map; Parabolic subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicSpectralTheory §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (same); [AutomorphicSpectralTheory §3.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Needed by 1 paper (not checked):

- [Hongjie Yu, *Comptage des systèmes locaux ℓ-adiques sur une courbe*, Annals of Mathematics 197 (2023), no. 2](https://annals.math.princeton.edu/2023/197-2/p01): as Arthur truncation cone (strict fundamental-weight inequalities in a_P^G for GL_n)

### Artin character

Also: Higher-dimensional Artin character; Serre Artin character.  
For a finite group G acting on a Noetherian local ring A, suppose the ideal I_g generated by a-g(a) has finite colength for every g≠1; define a_G(g)=-length_A(A/I_g) off the identity and a_G(1)=sum_(g≠1) length_A(A/I_g). This conjugacy-invariant integer-valued function is the length-formula Artin character, recovering the ramification-theoretic character for the usual totally ramified discrete valuation setting.

Built on: Fixed-point ideal.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Tomoyuki Abe, *On the Serre conjecture for Artin characters in the geometric case*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Artin character (finite group actions on higher-dimensional local rings with isolated fixed points)

### Atkin–Lehner eigenvalue

Also: Atkin–Lehner sign.  
An Atkin–Lehner eigenvalue is the scalar w in Wv=wv on an eigenline of a specified Atkin–Lehner operator W, for a modular form or a local representation with level structure. The operator, its representative and its slash-action or scalar normalization are part of the convention; only an involutively normalized operator forces w to be a sign. Locally for PGL_2(F), the element represented by [[0,1],[varpi,0]] normalizes the standard Iwahori subgroup and defines this scalar on a one-dimensional Iwahori-fixed space.

Built on: Steinberg representation; Parahoric subgroup.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [HilbertModularForms §7.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularForms) (narrower); [BianchiModularForms §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BianchiModularForms) (narrower); [ModularForms §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularForms) (narrower); [MaassForms §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MaassForms) (narrower).  
Needed by 1 paper (not checked):

- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Atkin–Lehner eigenvalue (The sign on the Iwahori-fixed line of an unramified Steinberg twist of PGL_2, also after twisting by the quadratic character)

### Aubert involution

Also: Aubert–Zelevinsky involution; Aubert dual; Zelevinsky dual.  
On the Grothendieck group of finite-length smooth representations of a reductive nonarchimedean group G, the Aubert operator is sum_P (-1)^(dim A_M-dim A_G) [i_P^G r_P^G], over standard parabolics P=MN, with normalized induction and Jacquet restriction. For an irreducible representation its image is an irreducible class up to sign, and the unsigned isomorphism class is its Aubert dual.

Built on: Normalized parabolic induction; Jacquet module; Split component of a reductive group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroupsPartII §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroupsPartII) (same); [SmoothRepresentationsOfLocalGroups §SR.5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Dan Ciubotaru, Michael Harris, *On the generalized Ramanujan and Arthur conjectures over function fields*, Annals of Mathematics 204 (2026), no. 2](https://annals.math.princeton.edu/2026/204-2/p03): as Aubert–Zelevinsky involution (irreducible Aubert–Zelevinsky dual for reductive p-adic groups)

### Augmentation derivative

Also: Derivative at the augmentation.  
For a completed group algebra R[[Γ]] of an abelian p-adic group, let I be the kernel of evaluation at the trivial character. If f∈I, its augmentation derivative is its class in I/I²; over a p-adic coefficient field L this identifies with Γ⊗_(Z_p)L, and more generally the initial term of f∈I^m is its class in I^m/I^(m+1).

Built on: p-adic weight space.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Augmentation derivative (vector-valued first derivative of a p-adic L-function at the trivial character)

### Augmentation filtration

Also: Augmentation-ideal filtration.  
The augmentation ideal of a group algebra or completed group algebra R[[H]] is the kernel of the map sending every group element to 1. Its powers define the descending ideal and module filtrations I^j and I^jM, while the annihilator filtration on a representation is M[I^j]={v:I^jv=0}; these opposite-direction filtrations must be distinguished.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModpRepresentationsOfGL2OverLocalFields §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModpRepresentationsOfGL2OverLocalFields) (narrower).  
Needed by 1 paper (not checked):

- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Augmentation filtration (completed group algebras of pro-p compact subgroups and their smooth modules)

### Augmentation ideal

For a group G and a commutative coefficient ring R, the augmentation ideal is ker(ε:R[G]→R), where ε(Σa_g[g])=Σa_g. For a profinite group and complete coefficients use the continuous augmentation of the completed group ring; in its measure interpretation this is the total-mass map.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [CongruencesOfTwistedThetaLifts §8.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/CongruencesOfTwistedThetaLifts) (narrower).  
Needed by 1 paper (not checked):

- [Joaquín Rodrigues Jacinto and Chris Williams, *An introduction to p-adic L-functions*, arXiv:2309.15692](https://arxiv.org/abs/2309.15692): as Augmentation ideal (completed group rings and the total-mass map on p-adic measures)

### Automorphic compatible system

A compatible system is automorphic if there are an automorphic representation π and a coefficient embedding into C for which its common unramified Frobenius polynomials equal those of the prescribed local Langlands parameters of π at every place outside its exceptional set. Cuspidality, regular algebraicity and the Tate normalization are specified as part of the variant; potential automorphy imposes this after a finite base extension.

Built on: Compatible system of Galois representations; Automorphic Galois representation; Local Langlands correspondence; Potential automorphy.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PotentialModularityAndCompatibleSystems §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialModularityAndCompatibleSystems) (narrower); [PotentialAutomorphyInfrastructure §2.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialAutomorphyInfrastructure) (narrower).  
Needed by 1 paper (not checked):

- [George Boxer, Frank Calegari, Toby Gee, James Newton and Jack A. Thorne, *The Ramanujan and Sato–Tate Conjectures for Bianchi modular forms*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Automorphic compatible system (general)

### Automorphic kernel

For an integrable test function f on G(A_F), the kernel of right convolution on the automorphic quotient, when the sum converges, is K_f(x,y)=sum_(gamma in G(F)) f(x^(-1)gamma y). Composing convolution with a specified spectral projection defines the projected automorphic kernel by its integral-operator identity, with analogous constructions on parabolic quotients.

Built on: Adelic quotient; Convolution; Cuspidal component of the automorphic spectrum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicSpectralTheoryPartII §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheoryPartII) (wider); [AutomorphicSpectralTheory §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower); [GanGrossPrasadUnitaryGroups §6.2a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (narrower).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Automorphic kernel (convolution kernels with cuspidal-support spectral projection)

### Automorphic L² space

For a unitary automorphic character ω on a central subgroup Z, the automorphic L² space is the Hilbert space of functions satisfying f(zγg)=ω(z)f(g) whose squared absolute value is integrable on Z(A_F)G(F)\G(A_F). It carries right translation, and its cuspidal subspace is the closed subspace with all proper-parabolic constant terms zero.

Built on: Adelic point group; Central character; Cuspidal automorphic form.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [GL2AutomorphicRepresentationsAndTransfer §R16.1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GL2AutomorphicRepresentationsAndTransfer) (narrower); [AutomorphicSpectralTheoryPartII §4.2a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheoryPartII) (narrower).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Automorphic L² space (fixed split-central character and cuspidal subspace)

### Automorphic mass measure

For a nonzero square-integrable automorphic form valued in a Hermitian bundle over a measured quotient Y, its mass measure is dμ_f=||f||²dvol/∫_Y||f||²dvol. The norm is required to descend under the compact-equivariance law, and the probability measure is unchanged by rescaling f or the invariant Hermitian norm.

Built on: Automorphic form.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [George Boxer, Frank Calegari, Toby Gee, James Newton and Jack A. Thorne, *The Ramanujan and Sato–Tate Conjectures for Bianchi modular forms*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Automorphic mass measure (probability mass of vector-valued level-one Bianchi eigenforms)

### Automorphic period

An automorphic period is a comparison scalar or period line relating specified rational or integral structures on an automorphic representation and its cohomological realization, often extracted from an invariant pairing with the contragredient. If the pairing of the chosen lattices spans a rank-one fractional module, a generator is a period defined up to a coefficient-ring unit; choosing a positive generator or a complex embedding is additional normalization. Character twists change the rational structures and can introduce CM periods.

Built on: Automorphic representation; Contragredient representation; Complex CM period.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ModularSymbolsPadicLFunctions §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularSymbolsPadicLFunctions) (narrower); [PadicFamilies §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamilies) (narrower).  
Needed by 1 paper (not checked):

- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Automorphic period (chi-twisted normalized Serre-pairing eigenlattices; Q_[pi,chi]=c(pi,chi)Q_(pi,chi) and P=Q^(-1))

### Automorphic Schwartz space

For an automorphic quotient with a chosen polynomial height, its Schwartz space consists of adelically smooth functions f such that sup_x ||x||^r |R(D)f(x)| is finite for every r≥0 and archimedean invariant differential operator D. At a fixed compact open finite level these bounds define seminorms, and the full space carries their locally convex inductive-limit topology over levels.

Built on: Adelic quotient; Adelic height on an algebraic group; Locally convex inductive limit.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicSpectralTheoryPartII §2.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheoryPartII) (wider).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Automorphic Schwartz space (rapid decay on [G], with level inductive-limit topology)

### Automorphism-stable representation

Also: Sigma-fixed representation.  
For a group automorphism sigma, a representation pi is sigma-stable if pi is isomorphic to pi composed with sigma. An extension to G semidirect <sigma> additionally chooses an intertwiner A implementing sigma with the prescribed finite-order relation. For an absolutely irreducible representation over an algebraically closed field of characteristic p and sigma of order p, Schur scalar endomorphisms give a unique normalization A^p=1 when pi is sigma-stable.

Built on: Irreducible representation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [AutomorphicSpectralTheory §7.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Needed by 1 paper (not checked):

- [David Treumann and Akshay Venkatesh, *Functoriality, Smith theory, and the Brauer homomorphism*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p04): as Sigma-fixed representation (irreducible admissible characteristic-p representations with canonical order-p intertwiner)

### B-pair

A B-pair over K is a pair (W_e,W_dR⁺) where W_e is finite free over B_e=B_cris^(φ=1) with continuous semilinear G_K-action and W_dR⁺ is a G_K-stable B_dR⁺-lattice in B_dR⊗_(B_e)W_e. With a coefficient field E, use the tensor coefficient rings and require the E-action to commute with Galois; no étaleness condition is part of the definition.

Built on: Crystalline period ring; de Rham period ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PhiGammaModulesAndIwasawaCohomology §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PhiGammaModulesAndIwasawaCohomology) (same); [PadicHodgeTheory §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheory) (same).  
Needed by 1 paper (not checked):

- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as B-pair (E-coefficients and continuous semilinear G_K action)

### Balanced action at a node

A branch-preserving tame action at a geometric node is balanced if its cyclic stabilizer acts faithfully on the two cotangent lines through inverse characters. In suitable coordinates uv=0, a chosen generator acts as (u,v)↦(ζu,ζ^(−1)v); branch-interchanging actions are excluded from this convention.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [InverseGaloisAndArithmeticFundamentalGroups §IG.5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (same).  
Needed by 1 paper (not checked):

- [William Y. Chen, *Nonabelian level structures, Nielsen equivalence, and Markoff triples*, Annals of Mathematics 199 (2024), no. 1](https://annals.math.princeton.edu/2024/199-1/p05): as Balanced action at a node (tame finite-group actions on nodal curves)

### Banach–Colmez dimension

Also: Banach–Colmez dimension; Banach–Colmez height.  
For a Banach–Colmez presentation with finite-dimensional constant spaces U,V and analytic term V_d, define dim(W)=d and ht(W)=dim_Qp U−dim_Qp V. The ordered pair (dim,ht) is the Banach–Colmez dimension invariant; it is independent of the presentation and additive in exact sequences.

Built on: Banach–Colmez space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VectorBundlesAndIsocrystals §Finite-Dimensional Banach–Colmez presentations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (same); [VectorBundlesAndIsocrystals §Dimension and the abelian BC category](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (same).  
Needed by 1 paper (not checked):

- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Banach–Colmez dimension (ordered Dimension pair of BC objects)

### Banach–Colmez space

Also: BC space.  
Write V_d for the sheaf of C-analytic vector spaces whose value on a suitable C-algebra Λ is Λ^d. A Banach–Colmez space is a geometrized Q_p-vector space W admitting a presentation 0→U→Y→V_d→0 and 0→V→Y→W→0, where U,V are finite-dimensional constant Q_p-vector spaces; exactness is in the sheaf category, or on the specified sympathetic test algebras. Morphisms are morphisms of these geometrized objects.

Built on: Sheaf of p-adic vector spaces on perfectoid spaces; Sympathetic algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VectorBundlesAndIsocrystals §Finite-Dimensional Banach–Colmez presentations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (same); [VectorBundlesAndIsocrystals §Abstract Banach–Colmez category](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (wider).  
Needed by 1 paper (not checked):

- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Banach–Colmez space (finite-dimensional Banach–Colmez objects)

### Beauville–Bogomolov form

Also: Beauville–Bogomolov–Fujiki form.  
For an irreducible holomorphic symplectic manifold of dimension 2n, the Beauville–Bogomolov form is the primitive integral quadratic form q on H^2, chosen positive on Kähler classes and satisfying integral α^{2n}=c_X q(α)^n with c_X>0. For varieties in characteristic p admitting the relevant compatible smooth lifts or Mukai cohomological realization, the corresponding form is transported to l-adic degree-two cohomology with that normalization; its existence and integrality are additional results, not automatic for arbitrary symplectic varieties.

Built on: Irreducible holomorphic symplectic manifold; Étale cohomology of an adic space; Mukai vector.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Beauville–Bogomolov form (primitive integral complex form; canonical l-adic/lifted form on K3 sheaf moduli in characteristic p)

### Beilinson–Kato zeta element

Also: Kato Euler-system class.  
A Beilinson–Kato zeta element is the norm-compatible Galois cohomology class obtained from etale regulators of the modular-unit symbols on modular curves, projected to the Galois representation of a specified cuspidal eigenform. After the prescribed auxiliary-factor normalizations, these classes give Kato’s zeta-element map from the cohomological realization of the form to its first cyclotomic Iwasawa cohomology; the image of a vector gamma is denoted z_gamma(f). The level, coefficient embeddings, cohomological dual convention and auxiliary normalization are part of this construction.

Built on: Iwasawa cohomology; Galois representation attached to a cuspidal eigenform; Modular curve; ℓ-adic étale cohomology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [KatoEulerSystems §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KatoEulerSystems) (same); [KatoEulerSystems §2.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KatoEulerSystems) (narrower).  
Needed by 1 paper (not checked):

- [Ashay A. Burungale, Ye Tian, *A rank zero p-converse to a theorem of Gross–Zagier, Kolyvagin and Rubin*, Annals of Mathematics 203 (2026), no. 1](https://annals.math.princeton.edu/2026/203-1/p01): as Beilinson–Kato zeta element (Kato’s zeta-element map for V_(F_lambda)(f) with the normalization cited in the extraction)

### Berkovich projective line

For a complete nonarchimedean field K, the Berkovich affine line is the space of multiplicative real-valued seminorms on K[T] extending the given absolute value, with the topology of pointwise convergence. Glue two such affine charts by T↦1/T to obtain the Berkovich projective line; in a uniform treatment of global places use the complex projective line at archimedean places.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TropicalAndBerkovichArithmetic §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (same).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Berkovich projective line (completed algebraic closures C_v, with complex P^1 at infinity)

### Berkovich spectrum

The Berkovich spectrum M(A) of a commutative Banach ring A is the set of bounded multiplicative seminorms on A, with the weakest topology making evaluation at every element of A continuous. For a Banach algebra over a specified complete valued field, require the seminorm to extend the field absolute value; seminorms with nonzero kernel are included.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TropicalAndBerkovichArithmetic §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (wider); [AdicSpacesPartIII §R3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (same); [DiamondsAndVStacks §D5.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower).  
Needed by 1 paper (not checked):

- [Kiran S. Kedlaya and Ruochuan Liu, *Relative p-adic Hodge theory: foundations*, Astérisque 371 (2015)](https://arxiv.org/abs/1301.0792): as Berkovich spectrum (bounded multiplicative seminorms on a Banach ring)

### Bernstein center restriction

Also: Restriction of the Bernstein center to a Levi subgroup.  
For a Levi subgroup M of a reductive local group G, restriction of the Bernstein center is the algebra homomorphism r_M:Z(G)→Z(M) characterized by z acting on normalized induction i_P^G(pi) through the action of r_M(z) on pi. This characterization uses normalized parabolic induction and yields the same map for different parabolics with Levi M.

Built on: Bernstein center; Normalized parabolic induction; Levi quotient.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ExcursionOperatorsAndSpectralActionPartII §0.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExcursionOperatorsAndSpectralActionPartII); [ExcursionOperatorsAndSpectralActionPartII §From TauCetiRoadmap.SmoothRepresentationsOfLocalGroups](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExcursionOperatorsAndSpectralActionPartII); [GeometricSatakeAndFusionPartII §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusionPartII).  
Needed by 1 paper (not checked):

- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Restriction of the Bernstein center to a Levi subgroup (general)

### Bernstein central character

A Bernstein central character of a smooth representation V is a coefficient-algebra character χ of the Bernstein center such that every natural central endomorphism z acts on V as χ(z) times the identity. For an irreducible admissible representation over a splitting algebraically closed field this gives its scalar central action; over other fields the endomorphism division algebra must be taken into account.

Built on: Bernstein center; Admissible representation.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups); [SmoothRepresentationsOfLocalGroups §SR.0d.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups); [GlobalShtukasAndFunctionFieldLanglands §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands).  
Needed by 1 paper (not checked):

- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Central character (scalar character of the categorical center on an irreducible admissible k-representation)

### Bernstein function

Also: Bernstein central element.  
In an affine Hecke algebra with its normalized Bernstein commutative subalgebra, the Bernstein central element attached to a cocharacter orbit is the Weyl-invariant sum of its Bernstein monomials. Its parahoric Bernstein function is the corresponding central transfer to the parahoric Hecke algebra, normalized with Haar volume of the parahoric equal to one; for minuscule mu and d=<2rho,mu>, its spherical transfer is q^(-d/2) times the characteristic function of K mu(pi) K.

Built on: Bernstein center; Spherical Hecke algebra; Affine Weyl group; Parahoric subgroup; Minuscule cocharacter.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricSatakeAndFusionPartII §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusionPartII) (same); [SmoothRepresentationsOfLocalGroups §SR.1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Mark Kisin, Georgios Pappas, *Integral models of Shimura varieties with parahoric level structure*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Bernstein function (minuscule z_(mu,r) at parahoric level)

### Bernstein–Zelevinsky duality

Also: Derived smooth dual; Homological duality.  
For a locally profinite group H, the derived smooth or homological dual sends a suitable complex A of smooth Lambda-representations to RHom_H(A,C_c^infinity(H,Lambda)) in the derived smooth bimodule formalism, with the remaining right regular action converted to a left action by inversion. In a sheaf-theoretic extension with a specified coinvariant pushforward pi_natural, it is the representing object D_BZ A for the identity RHom(A,B)=pi_natural(D_BZ A tensor^L B), on the domain where that object exists.

Built on: Smooth representation; Derived infinity-category; Derived tensor product; Compact object.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VStackSheavesAndLisseCategories §VS5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (same); [VStackSheavesAndLisseCategories §VS4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (narrower).  
Needed by 1 paper (not checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Bernstein–Zelevinsky duality (compact objects on Bun_G, restricting to smooth homological duality on basic strata)

### Bertolini–Darmon–Prasanna p-adic L-function

Also: BDP p-adic L-function.  
For a weight-two newform f, an imaginary quadratic field K satisfying the chosen Heegner hypotheses and a split prime p, the Bertolini–Darmon–Prasanna anticyclotomic p-adic L-function is the p-adic measure constructed from CM evaluations of p-adic differential operators applied to f. Fixing embeddings, a CM differential and its complex and p-adic periods specifies its normalization; the square convention interpolates the normalized critical Rankin–Selberg values for algebraic anticyclotomic characters, with their gamma, conductor and p-Euler factors. Some authors call the unsquared measure the BDP p-adic L-function, so the square convention must be included explicitly.

Built on: Rankin–Selberg L-function; Complex CM period; p-adic CM period; CM point; Anticyclotomic extension; Completed maximal unramified extension.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GrossZagierAndArithmeticHeights §9.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (same).  
Needed by 1 paper (not checked):

- [Francesc Castella, Giada Grossi, Jaehoon Lee, Christopher Skinner, *On the anticyclotomic Iwasawa theory of rational elliptic curves at Eisenstein primes*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-2): as Bertolini–Darmon–Prasanna p-adic L-function (Squared BDP measure L_E in Lambda^ur, with the interpolation formula of Theorem 2.1.1)

### Bessel functional

Also: Local Bessel functional.  
For local Bessel data R=H⋉U and a character psi_U extended trivially across H, a Bessel functional for representations pi and sigma is an element of Hom_R(pi tensor sigma,psi_U), with H acting diagonally through its specified embeddings. Equivalently it is a linear form satisfying ell((pi(hu) tensor sigma(h))v)=psi_U(u)ell(v), interpreted in the smooth category at finite places and continuously on the chosen admissible globalizations at archimedean places.

Built on: Bessel subgroup; Bessel character; Admissible representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GanGrossPrasadUnitaryGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (narrower); [TwistedAutomorphicDescents §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TwistedAutomorphicDescents) (narrower).  
Needed by 1 paper (not checked):

- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Local Bessel functional (general)

### Bessel module

For a specified automorphic realization C and Bessel datum (U,psi_U,H), its Bessel module is the span of the functions h↦integral_(U(F)\U(A))phi(uh)psi_U(u)^−1 du for phi in C, under right translation by H(A). The datum includes the rational orbit and connected stabilizer, and the resulting module depends on the realization, not necessarily only on its abstract isomorphism class.

Built on: Nilpotent Fourier coefficient; Bessel stabilizer; Bessel character; Automorphic form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TwistedAutomorphicDescents §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TwistedAutomorphicDescents) (same).  
Needed by 1 paper (not checked):

- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Bessel module (general)

### Bessel stabilizer

For a Bessel character on the unipotent subgroup associated to an isotropic flag and a nondegenerate vector w in the residual quadratic or Hermitian space, its connected stabilizer in the specified Levi is the Bessel stabilizer. It is the connected isometry group of w-perpendicular in that residual space, embedded by the identity on the outer isotropic blocks; it is the reductive factor of the Bessel subgroup, not the whole semidirect product.

Built on: Bessel character; Bessel subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [TwistedAutomorphicDescents §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TwistedAutomorphicDescents) (same).  
Needed by 1 paper (not checked):

- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Bessel stabilizer (general)

### Bessel subgroup

Let V=X⊕W⊕D⊕X* be a nondegenerate quadratic or Hermitian space, where X and X* are paired isotropic spaces and D is a nondegenerate line, and let N be the unipotent radical stabilizing a complete flag in X. The Bessel subgroup is H⋉N with H the isometry group of W acting trivially on X⊕D⊕X*, embedded in H×G(V) by projection and inclusion; special orthogonal rather than full orthogonal groups are used in the orthogonal Gan–Gross–Prasad convention.

Built on: Unitary group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GanGrossPrasadUnitaryGroups §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (narrower); [TwistedAutomorphicDescents §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TwistedAutomorphicDescents) (narrower).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Bessel subgroup (unitary Gan–Gross–Prasad pair with dimension difference 2r+1)

### Betti map

For a complex abelian scheme over a simply connected analytic open U, choose a local integral basis of its period lattice. A point of a fiber can be written modulo that lattice as Σ_i b_iω_i with b_i∈R, and its Betti map is (b_i) modulo Z^(2g) in the real torus; it is real analytic and a group isomorphism on each fiber.

Built on: Abelian scheme; Period lattice of an abelian variety; Complex analytification.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AbelianSchemesAndArithmeticModuliPartII §B0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuliPartII) (narrower).  
Needed by 1 paper (not checked):

- [Vesselin Dimitrov, Ziyang Gao, Philipp Habegger, *Uniformity in Mordell–Lang for curves*, Annals of Mathematics 194 (2021), no. 1](https://annals.math.princeton.edu/2021/194-1/p04): as Betti map (local Betti coordinates and differential rank in families)

### Betti realization

The Betti realization of a complex algebraic variety is its singular cohomology or homology, with the coefficient ring and degree specified; for a smooth proper variety it carries its natural Hodge structure. For a smooth proper family these groups form local systems with their Hodge filtrations, and a realization of a projector-defined tensor object is the corresponding direct summand of the tensor construction.

Built on: Complex analytification; Variation of Hodge structure; Absolute Hodge cycle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MotivesAndAlgebraicCycles §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower); [ComplexComparisonPartII §C5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [AbelianSchemesAndArithmeticModuli §A5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower); [AbelianSchemesAndArithmeticModuli §A5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower); [MotivesAndAlgebraicCycles §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Needed by 1 paper (not checked):

- [Ananth N. Shankar, Arul Shankar, Yunqing Tang, Salim Tayou, *Exceptional jumps of Picard ranks of reductions of K3 surfaces over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Betti realization (integral first homology of complex abelian schemes and Clifford-equivariant tensor summands)

### Betti realization of a dual t-motive

Also: Betti module of a dual t-motive.  
Let M be a dual t-motive over L contained in C_infinity, let A_t=F_q[t], and let T=C_infinity<t> be the Tate algebra of series whose coefficients tend to zero. Extend sigma to T tensor_{L[t]} M by coefficientwise q-th roots on T and its given inverse-Frobenius action on M; the Betti realization is H_B(M)=(T tensor_{L[t]} M)^(sigma=1), an A_t-module. Its rational version is H_B(M) tensor_{A_t} F_q(t).

Built on: Dual Anderson motive; Completed algebraic closure.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Betti module (algebraic coefficient field L=bar k in the main theorems)

### Białynicki–Birula map for the de Rham Grassmannian

Also: Trace-filtration map.  
Given two B_dR^+-lattices M,L in the same B_dR-module and a generator xi of ker(theta), their trace filtration on M/xi M is Fil^i=im(xi^i L intersect M to M/xi M), equivalently (xi^i L intersect M)/(xi^i L intersect xi M). Applying this construction in every representation defines the Bialynicki–Birula map from the locus of the de Rham Grassmannian where the resulting filtrations are exact and locally direct summands to the cocharacter flag space. With lattice type represented by mu(xi), this convention gives filtration type mu^(-1).

Built on: de Rham period lattice; de Rham affine Grassmannian; Twisted flag variety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdmissiblePairsAndPadicHodgeStructures §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdmissiblePairsAndPadicHodgeStructures) (wider); [AdmissiblePairsAndPadicHodgeStructures §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdmissiblePairsAndPadicHodgeStructures) (same); [GeometricSatakeAndFusion §0.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower).  
Needed by 1 paper (not checked):

- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Białynicki–Birula map (trace filtration on the good exact-type cell, with inversion of cocharacter type)

### Bielliptic curve

A smooth projective geometrically connected curve of genus at least two is bielliptic if it admits a separable degree-two morphism to a smooth genus-one curve, with the ground field specified. When the target has a chosen rational point it is an elliptic curve; over an algebraically closed field this distinction disappears.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CanonicalModelsAndGonality §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality) (same).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Bielliptic curve (genus two over characteristic zero, with elliptic target)

### Big adelic line bundle

An adelic line bundle is big if its adelic volume is positive, where the model-volume normalization is limsup_{m→∞} d! ĥ⁰(mL̄)/m^d and ĥ⁰ is log of the number of small sections in the arithmetic case or dimension of sections in the geometric case, extended to the adelic setting. For a nef adelic line bundle this is equivalently positivity of its top adelic self-intersection, with the dimension and base normalization fixed.

Built on: Adelic intersection number; Adelic line bundle; Nef adelic line bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArakelovGeometryAndAbelianHeightsPartII §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (same); [ArakelovGeometryAndAbelianHeightsPartII §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (same).  
Needed by 1 paper (not checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Bigness of a nef adelic line bundle (nef adelic line bundles)

### Big divisor

Also: Big line bundle.  
A Cartier divisor D on a projective variety of dimension d is big if limsup_{m→∞}h^0(X,O_X(mD))/m^d is positive. For a rational Cartier divisor apply this condition to a positive integral multiple; the definition is independent of that multiple.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower); [ArakelovGeometryAndAbelianHeightsPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (same).  
Needed by 1 paper (not checked):

- [Jerson Caro, Hector Pasten, *A Chabauty–Coleman bound for surfaces*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-3): as Big divisor (Cartier divisors on projective varieties)

### Big Heegner class

Also: Universal Heegner class.  
For an ordinary family, a big Heegner class is the Galois cohomology or extended Selmer class with coefficients in the family representation obtained from a compatible tower of ordinary projections of Heegner Abel–Jacobi classes. Its definition includes the norm or trace transition maps, the chosen ordinary stabilization and any character twist; classical specialization recovers the corresponding Heegner classes with the specified interpolation factors. A version paired with an automorphic multiplicity module is equivalently a linear map from that module to the family Selmer group.

Built on: Heegner cycle; Hida family; Galois representation in a Hida family; Ordinary projector; Selmer complex.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Universal Heegner class (universal Heegner functional on a quaternionic Hida family, with trace variant for GL_2)

### Big subgroup

For a finite subgroup H⊂GL(V) over a finite field k of characteristic p, H is big in the CHT convention if it has no nontrivial p-power-order quotient, H^0(H,ad^0 V)=H^1(H,ad^0 V)=0, and the following simple-eigenvalue condition holds. For every irreducible H-submodule W of End_k(V), there are h∈H, a simple eigenvalue alpha∈k, and w∈W such that pr_alpha composed with w composed with i_alpha is nonzero, where i_alpha includes the alpha-eigenline and pr_alpha projects to it along the other generalized eigenspaces. Here ad^0 denotes trace-zero endomorphisms with conjugation action.

Built on: Adjoint representation.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [AutomorphyLiftingBeyondTaylorWiles §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphyLiftingBeyondTaylorWiles); [AutomorphyLiftingBeyondTaylorWiles §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphyLiftingBeyondTaylorWiles); [AutomorphyLiftingBeyondTaylorWiles §From TauCetiRoadmap.ArithmeticGaloisRepresentations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphyLiftingBeyondTaylorWiles).  
Needed by 1 paper (not checked):

- [Frank Calegari, David Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Inventiones Mathematicae (2018)](https://math.uchicago.edu/~fcale/research.html): as Big subgroup (Specified residual image or its cyclotomic restriction)

### Birational boundedness

A collection of varieties over a field is birationally bounded if there is a projective family over a finite-type parameter scheme such that each member of the collection is birational to a fiber over an allowed field-valued point. The base field and whether fibers and birational maps are geometric must be specified; here both are over C.

Built on: Projective morphism.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Birational boundedness (complex projective varieties with a single finite-type parametrizing family)

### Birational Galois section

Also: Birational section.  
For a geometrically integral variety X over k, a birational Galois section is a continuous splitting of G_{k(X)}→G_k, modulo conjugation by its kernel G_{kbar(X)}. Compatible separable closures are understood, and passage from the generic point to an open subscheme induces the corresponding arithmetic fundamental-group section.

Built on: Galois section.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnabelianGeometryAndNonabelianChabauty §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (wider).  
Needed by 1 paper (not checked):

- [Giulio Bresciani, *On the birational section conjecture with strong birationality assumptions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-1): as Birational Galois section (general)

### Birational morphism

A morphism f:X→Y of integral schemes is birational if it is dominant and induces an isomorphism of function fields. For integral varieties this is equivalent to f restricting to an isomorphism between dense open subsets; properness is an additional condition, as in a resolution morphism.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DynamicalDegreesOfRationalMaps §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (same).  
Needed by 1 paper (not checked):

- [Uwe Jannsen, *Hasse principles for higher-dimensional fields*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p01): as Birational morphism (general)

### Birationally liftable section

Also: b.l. section.  
A Galois section of a geometrically integral variety X/k is birationally liftable if its geometric-conjugacy class lies in the image of the map from birational Galois sections of k(X)/k. Equivalently it admits a continuous birational splitting lifting it, with compatible basepoints understood.

Built on: Galois section; Birational Galois section.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Giulio Bresciani, *On the birational section conjecture with strong birationality assumptions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-1): as Birationally liftable section (general)

### Bloch group

For a field F, form the pre-Bloch group on symbols [z], z∈F\{0,1}, modulo the five-term relation [x]−[y]+[y/x]−[(1−x^−1)/(1−y^−1)]+[(1−x)/(1−y)] for nondegenerate x,y. In the exterior-square convention the Bloch group is the kernel of [z]↦z∧(1−z) into the exterior square of F×. Integral variants replace that target by an antisymmetric tensor quotient or adjust small torsion, so the convention and any primes inverted must be specified.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [K3BlochGroups §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3BlochGroups) (same); [K3BlochGroups §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3BlochGroups) (wider); [K3BlochGroups §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3BlochGroups) (wider).  
Needed by 1 paper (not checked):

- [Stavros Garoufalidis, Peter Scholze, Campbell Wheeler and Don Zagier, *The Habiro ring of a number field*, arXiv:2412.04241](https://arxiv.org/abs/2412.04241): as Bloch group (general)

### Bloch–Kato dual exponential

For a de Rham p-adic representation V of a local field K, the Bloch–Kato dual exponential exp*_V:H¹(K,V)→Fil⁰D_dR(V) is the transpose, under local Tate and de Rham duality, of the Bloch–Kato exponential D_dR(V^∨(1))/Fil⁰→H¹(K,V^∨(1)). The latter is the connecting map from Fontaine’s fundamental period exact sequence; fix the local invariant and trace normalization in these dualities.

Built on: de Rham representation; Fontaine period ring; Local Tate pairing; Tate twist of a realization.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicHodgeRegulators §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeRegulators) (wider).  
Needed by 1 paper (not checked):

- [Kentaro Nakamura, *Zeta morphisms for rank two universal deformations*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Bloch–Kato dual exponential (local p-adic maps after cyclotomic specialization and twisting)

### Block of representations

Also: Ext block.  
In a length abelian category, two simple objects are in the same block if they are linked by a chain of pairs with nonzero Ext¹ in at least one direction. The block subcategory consists of objects all of whose composition factors belong to that class; any enlargement to locally finite-length objects is stated separately.

Built on: Yoneda extension group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicLocalLanglandsForGL2Qp §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (narrower).  
Needed by 1 paper (not checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Block of smooth representations (finite-length smooth representations with fixed central character and Galois descent of coefficient fields)

### Bockstein differential

For a d-torsion-free complex K, the connecting morphism of 0→K/d→K/d²→K/d→0 gives a degree-one map β on H*(K/d), called the Bockstein differential. It satisfies β²=0 and the graded Leibniz rule for differential graded algebras; an invertible ideal requires the corresponding conormal line twists.

Built on: Conormal twist.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [QWittVectors §gap:dga-bockstein](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QWittVectors) (same); [AInfCohomology §AI.1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower); [SpectralSequencesAndConvergencePartII §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpectralSequencesAndConvergencePartII) (narrower); [PrismaticCohomology §1.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomology) (narrower); [QWittVectors §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QWittVectors) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Bockstein differential (reduction of torsion-free differential graded complexes)

### Borel–Serre boundary

The Borel–Serre compactification of a symmetric space for a reductive rational group is the manifold with corners obtained by adjoining boundary faces indexed by proper rational parabolic subgroups, retaining their unipotent and Levi symmetric-space directions. Its arithmetic quotient gives a compactification of the corresponding arithmetic locally symmetric space, and the Borel–Serre boundary is the complement of its interior, with local coefficient systems restricted to it. Torsion levels require the orbifold interpretation.

Built on: Arithmetic locally symmetric space; Levi quotient.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticLocallySymmetricSpaces §ALS.2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (same); [ArithmeticLocallySymmetricSpaces §ALS.2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (same).  
Needed by 1 paper (not checked):

- [Frank Calegari, David Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Inventiones Mathematicae (2018)](https://math.uchicago.edu/~fcale/research.html): as Borel–Serre boundary (Localized boundary cohomology of arithmetic quotients)

### Bott class

Also: Bott element.  
The complex Bott class β∈π_2(ku) corresponds to the reduced K-theory class [L]−1 on S²≅CP¹, with L chosen so that its first Chern class evaluates to +1 on the chosen orientation. Its image in periodic KU is invertible, and this choice fixes the sign of the periodicity generator.

Built on: Complex topological K-theory; Chern class; Stable homotopy group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [TopologicalKTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalKTheory) (narrower); [GeneralizedCohomology §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Bott class (degree-two generator of ku paired to +1 by c₁)

### Boundary topology

Fix a strictly effective boundary divisor E on a projective model of U and put ||D||_E=inf{ε∈Q_{>0}:−εE≤D≤εE} on model rational divisors. The resulting topology on their direct limit is the boundary topology; changing to another boundary with the same support gives the same topology.

Built on: Arithmetic Cartier divisor; Projective model with boundary; Rational line bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArakelovGeometryAndAbelianHeightsPartII §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (same); [ArithmeticDynamics §4.3a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Boundary topology (model arithmetic divisors)

### Bounded denominators

A family of elements (a_i) of the fraction field K of a domain R has bounded denominators over R if there is a nonzero d in R such that d a_i lies in R for every i. For modular q-expansions over a number field take R=O_K and all coefficients of the expansion; allowing arbitrary powers of a fixed prime in denominators is a weaker condition.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularFormsPartII §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularFormsPartII) (narrower); [NoncongruenceModularForms §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncongruenceModularForms) (narrower).  
Needed by 1 paper (not checked):

- [Frank Calegari, Vesselin Dimitrov, Yunqing Tang, *The unbounded denominators conjecture*, Journal of the American Mathematical Society (2025)](https://math.uchicago.edu/~fcale/research.html): as Bounded denominators (Rational or fixed-number-field Fourier coefficients)

### Bounded Fargues–Fontaine period ring

Also: B^b.  
For a perfect complete rank-one valued field F of characteristic p containing F_q and a local coefficient field E, set A=W_(O_E)(O_F). The bounded period ring B^b is A[1/pi,1/[varpi]] for a nonzero topologically nilpotent varpi in F, equivalently the Laurent Teichmüller series sum [x_n]pi^n with n bounded below and bounded coefficients in F; its integral-coefficient subring B^(b,+) is A[1/pi].

Built on: Ramified Witt vector.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RelativeFarguesFontainePartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontainePartII) (same); [PadicDifferentialEquationsAndRigidCohomology §RD.0.54](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as Bounded period ring (absolute bounded period ring and its plus subring)

### Bounded vector

Also: G-bounded vector.  
In a continuous representation of a topological group G on a topological vector space V, a vector v is bounded if its orbit Gv is a bounded subset of V. Here bounded means that for every zero-neighborhood U there is a scalar neighborhood A of zero with A(Gv) contained in U; over a nonarchimedean valued field this is the usual absorption condition.

Built on: Locally convex nonarchimedean vector space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicLocalLanglandsForGL2QpPartII §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2QpPartII) (narrower).  
Needed by 1 paper (not checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Bounded vector (locally convex Q_p-representations)

### Brauer homomorphism

Let a group of order p act on a locally finite convolution problem and take coefficients of characteristic p. Restriction of invariant convolution kernels to the fixed-point set defines the Brauer homomorphism when the fixed-set convolution is defined: contributions of nonfixed p-orbits vanish. In the Hecke setting with a sigma-plain compact open K, the fixed cosets identify with G^sigma/K^sigma and this gives H(G,K;k)^sigma→H(G^sigma,K^sigma;k).

Built on: Spherical Hecke algebra; Convolution.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need. Places: [ModularCharactersAndBlocks §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularCharactersAndBlocks) (same).  
Needed by 1 paper (checked):

- [David Treumann and Akshay Venkatesh, *Functoriality, Smith theory, and the Brauer homomorphism*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p04): as Brauer homomorphism (general)

### Brauer–Manin principle for degree-one zero-cycles

Also: Condition (E_1).  
A proper variety X over a global field satisfies the Brauer–Manin principle for degree-one zero-cycles if every adelic family of degree-one zero-cycles orthogonal to Br(X) implies the existence of a global zero-cycle of degree one. The cycles may have negative coefficients, so this principle does not assert existence of a rational point.

Built on: Adelic zero-cycle; Brauer–Manin pairing; Degree of a zero-dimensional Deligne–Mumford stack.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Degree-one zero-cycle local-global condition (condition (E_1))

### Brauer–Manin weak approximation property

Also: Brauer–Manin approximation property.  
A variety X over a global field has the Brauer–Manin weak approximation property if the diagonal image of X(K) is dense in its Brauer-orthogonal adelic set X(A_K)^Br(X), with the induced adelic topology. A subgroup version replaces Br(X) by a specified subgroup B; this is a property of X, not an assertion that it holds for every variety.

Built on: Brauer–Manin obstruction; Adelic point group; Local-field topology on rational points.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HeightsRationalPointsAndObstructions §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower).  
Needed by 1 paper (not checked):

- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Brauer–Manin approximation property (density conjecture for smooth proper rationally connected varieties)

### Breuil–Kisin cohomology

For a smooth formal O_K-scheme and S=W(k)[[u]] with u specializing to a chosen uniformizer, Breuil–Kisin cohomology is the integral S-valued theory obtained by quasisyntomic descent from THH relative to the sphere polynomial algebra. In its topological construction one descends sufficiently high Nygaard pieces of relative π₀TP, tensors with the inverse power of the prism ideal, and uses the Frobenius-descent S-module structure, obtaining a complex with semilinear Frobenius independent of the sufficiently high index.

Built on: Adic formal scheme; Frobenius twist; Negative topological cyclic homology; Nygaard filtration; Quasisyntomic site; Topological periodic cyclic homology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AInfCohomology §AI.7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (same); [PrismaticCohomologyPartIV §8.58](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartIV) (wider).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Breuil–Kisin cohomology (smooth formal O_K-schemes, S=W(k)[[u]])

### Brill–Noether locus

Also: Effective divisor locus.  
For a smooth projective curve C and integers d,r with r≥0, the Brill–Noether locus W_d^r(C)⊂Pic^d(C) consists of line bundles L with h^0(C,L)≥r+1. It has a natural determinantal closed-subscheme structure, or its reduced structure when specified; W_d^0 is the effective divisor-class locus and is empty for d<0.

Built on: Picard scheme; Smooth projective relative curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CanonicalModelsAndGonality §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality) (narrower); [CanonicalModelsAndGonality §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality) (narrower); [JacobianChallenge §E.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallenge) (narrower).  
Needed by 1 paper (not checked):

- [Vivek Shende and Jacob Tsimerman, *Equidistribution in Bun_2(P^1)*, Duke Mathematical Journal (2017)](https://www.math.toronto.edu/jacobt/): as Effective divisor locus (reduced W_d^0 in Pic^d; negative degree empty; hyperelliptic parity identifications)

### Bruhat cell

Also: Bruhat stratum; Schubert cell.  
For a connected split reductive group G, a Borel B and a standard parabolic P with Levi Weyl group W_M, the Bruhat cell indexed by w in the minimal representatives of W_M\W is the locally closed right B-orbit P\PwB in P\G. It is an affine cell of dimension length(w), and its closure is the corresponding Schubert variety; the G/P convention uses left B-orbits and inverse indexing.

Built on: Isotropic flag variety; Kostant representative.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraData §3.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (wider); [PerfectoidShimuraVarieties §6.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidShimuraVarieties) (narrower).  
Needed by 1 paper (not checked):

- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Bruhat stratum (Siegel flag variety; overconvergent analytic germs along its Bruhat cells)

### Bruhat order

For a Coxeter system (W,S), the Bruhat order is defined by u≤w when a reduced expression of w has a subword representing u. For an extended affine Weyl group W_aff⋊Ω, with Ω of length zero, set uω≤vω′ precisely when ω=ω′ and u≤v in W_aff; the length is the Coxeter length of the affine component.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroupsPartII §RG2.4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Bruhat order (Coxeter order and extension to the Iwahori–Weyl group)

### Burns–Kurihara–Sano Selmer module

Also: Integral multiplicative-group Selmer module.  
For a global field L and finite disjoint sets S,T containing the required infinite places in S, put L_T^times={x in L^times : x congruent to 1 at T}. The integral Selmer module Sel_S^T(L) is the cokernel of product_(w outside S union T) Z → Hom_Z(L_T^times,Z), sending (a_w) to the functional x↦sum_w a_w ord_w(x). Each evaluation is finite although the source is a product, and a Galois action on L induces the contragredient action on this cokernel.

Built on: Principal congruence subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [IntegralIwasawaTheory §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralIwasawaTheory) (narrower).  
Needed by 1 paper (not checked):

- [Samit Dasgupta, Mahesh Kakde, *On the Brumer–Stark conjecture*, Annals of Mathematics 197 (2023), no. 1](https://annals.math.princeton.edu/2023/197-1/p05): as Burns–Kurihara–Sano Selmer module (equivariant CM extension with depletion sets Sigma,Sigma-prime)

### C-algebraic automorphic representation

An automorphic representation is C-algebraic if its archimedean infinitesimal-character parameters belong to the algebraic character lattice shifted by the half-sum of positive roots, with respect to a chosen torus and positive roots. For GL_n this means that the characters z^{a_i}bar(z)^{b_i} obtained by restricting each archimedean Langlands parameter to C× have a_i,b_i∈(n−1)/2+Z; repeated exponents are permitted.

Built on: Local Langlands parameter; Infinitesimal character.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicFormsOnReductiveGroups §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (same).  
Needed by 1 paper (not checked):

- [George Boxer, Frank Calegari, Toby Gee, Vincent Pilloni, *Abelian surfaces over totally real fields are potentially modular*, arXiv:1812.09269](https://arxiv.org/abs/1812.09269): as C-algebraic automorphic representation (GL_n C-algebraicity, allowing repeated exponents)

### C-group

Also: Buzzard–Gee C-group.  
For a connected reductive group H with pinned dual H-dual, let e=2rho-dual(-1), the central element obtained by evaluating the sum of positive coroots of H-dual at -1. The connected C-group is (H-dual times G_m)/mu_2, where u maps to (2rho-dual(u),u), and the full C-group is its semidirect product with the chosen Weil or Galois group through the pinned action. The map d:[h,z]↦z^2 is its canonical multiplier and the quotient is taken as a group-scheme quotient, including in residue characteristic two.

Built on: Langlands dual group; L-group; Group scheme quotient; Pinning.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Vytautas Paškūnas and Julian Quast, *On local Galois deformation rings: generalised reductive groups*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as C-group (integral finite-Galois-quotient C-group over O)

### Canonical adelic metric

For a rigidified symmetric line bundle L on an abelian variety, the canonical adelic metric is characterized by making the rigidified isomorphism [m]*L≅L^{⊗m²}, |m|>1, an isometry. It is obtained by the limit m⁻²ⁿ[mⁿ]*L̄₀ from an initial adelic metric; the same construction applies to the relative abelian-scheme setting when the model limit is defined.

Built on: Abelian scheme; Adelic line bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArakelovGeometryAndAbelianHeightsPartII §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (wider); [ArakelovGeometryAndAbelianHeightsPartII §8.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (narrower); [HeightsRationalPointsAndObstructions §5.17g](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (same); [HeightsRationalPointsAndObstructions §0.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (wider).  
Needed by 1 paper (not checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Canonical adelic metric on the twice-theta bundle (rigidified symmetric twice-theta bundle on a relative Jacobian)

### Canonical compactification of an adic space

The canonical relative compactification of a suitably separated analytic adic space X over S is a partially proper S-space containing X openly and universal for extension of maps from X to partially proper S-spaces. In the valuative construction it adjoins the specializations required by this extension property.

Built on: Partially proper morphism of adic spaces.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondEtaleCohomology §C4.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondEtaleCohomology) (wider); [ClassicalAdicEtaleCohomology §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Canonical compactification of an adic space (perfectoid spaces over Spa(C,O_C))

### Canonical dimension of a module

Also: Auslander dimension.  
For an Auslander-Gorenstein ring A of finite self-injective dimension d and a nonzero finitely generated A-module M, set j_A(M)=inf{i:Ext_A^i(M,A)≠0} and dim_A(M)=d-j_A(M). For an admissible smooth representation of a p-adic analytic group use the compact dual as a module over a suitable completed group algebra, with any fixed central quotient specified.

Built on: Admissible representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NoncommutativeAndEquivariantIwasawa §0.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (narrower); [ModpRepresentationsOfGL2OverLocalFields §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModpRepresentationsOfGL2OverLocalFields) (narrower); [NoncommutativeAndEquivariantIwasawa §F.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (narrower).  
Needed by 1 paper (not checked):

- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Gelfand–Kirillov dimension (Gelfand–Kirillov dimension of admissible mod-p GL₂ representations via Iwasawa-algebra grade)

### Canonical lift of a height-one formal module

Also: Canonical deformation of a height-one formal module.  
Let K be a nonarchimedean local field of mixed characteristic and let H be a one-dimensional formal O_K-module of relative height one over an algebraic closure of its residue field. Its canonical lift is its universal deformation, with marked special fiber and with the O_K-action on the Lie module prescribed by the structural embedding, over the ring of integers of the completed maximal unramified extension of K. Height one gives a deformation ring equal to that valuation ring with no formal parameters, so the lift is unique up to isomorphism respecting the deformation data.

Built on: p-divisible group; Adic formal scheme; Completed maximal unramified extension; Lie algebra of a group scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [LubinTateFormalModulesAndQuasiCanonicalLifts §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (wider); [GrossZagierAndArithmeticHeights §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (narrower).  
Needed by 1 paper (not checked):

- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Canonical lift of a height-one formal module (The auxiliary formal O_F-module of signature (1,0), absolute p-height two, with its compatible principal quasi-polarization; conjugation gives signature (0,1))

### Canonical lifting in Kato cohomology

For a henselian discrete valuation field K with residue field F, Kato’s lifting map iota_n^q:H_n^q(F)→H_n^q(K) is the canonical unramified lift compatible with inflation in degree one and with the symbol description of higher cohomology. For n prime to the residue characteristic it is induced through étale cohomology of O_K, while the p-primary map uses the logarithmic-symbol construction rather than a choice of field section F→O_K.

Built on: Kato cohomology; Kummer symbol.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Martin Bright, Rachel Newton, *Evaluating the wild Brauer group*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-2): as Canonical lifting in Kato cohomology (residue-field classes and their unramified lift into a henselian discretely valued field)

### Canonical torus of a reductive group

Also: Universal Cartan torus; Canonical torus.  
For a connected reductive group over a separable closure, identify the quotients B/R_u(B) for all Borel subgroups by conjugation. The induced quotient map does not depend on the conjugator, so these quotients define an abstract torus with canonical Galois descent, called the canonical or universal Cartan torus. An embedded maximal torus identifies with it after choosing a containing Borel.

Built on: Abstract root datum of a reductive group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocalGaloisDeformationRings §1.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (wider).  
Needed by 1 paper (not checked):

- [David Treumann and Akshay Venkatesh, *Functoriality, Smith theory, and the Brauer homomorphism*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p04): as Canonical torus (general)

### CAP representation

Also: Cuspidal associated to a parabolic.  
A cuspidal automorphic representation is CAP if it is nearly equivalent to an irreducible constituent of parabolic induction from a cuspidal automorphic representation of a proper Levi subgroup. More generally the CAP condition can be imposed on any admissible adelic representation by the same near-equivalence test, with any permitted inner forms and places specified.

Built on: Cuspidal automorphic representation; Near equivalence; Normalized parabolic induction.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicSpectralTheoryPartII §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheoryPartII) (same); [AutomorphicSpectralTheoryPartII §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheoryPartII) (same).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as CAP representation (near-equivalence condition also applied to nonautomorphic representations)

### Carlitz cyclotomic function field

Also: Carlitz torsion field.  
Let C be the Carlitz module over F_q(t), given by C_t(z)=tz+z^q, and let n in F_q[t] be nonzero monic. Its n-th cyclotomic function field is K_n=F_q(t)(C[n]), equivalently the field generated by one primitive n-torsion point in a fixed algebraic closure. Constant-field extensions are recorded separately as K_{n,ell}=K_n F_{q^ell}; the compositum over n and ell contains all Carlitz torsion and all finite constant-field extensions.

Built on: Anderson module.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Carlitz cyclotomic function field (K_n, its constant-field extensions, and their full compositum)

### Carlitz factorial

Also: Carlitz gamma value.  
For A=F_q[theta], put D_0=1 and D_i=product_(j=0)^(i−1)(theta^(q^i)−theta^(q^j)) for i≥1. If n=sum_i n_i q^i with 0≤n_i<q, the Carlitz factorial of n is n!_C=product_i D_i^(n_i), also denoted Gamma_(n+1). Thus Gamma_s=(s−1)!_C for positive s, and these are different polynomials from the Carlitz logarithm denominators L_d.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DrinfeldModulesAndTModulesPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DrinfeldModulesAndTModulesPartII) (same).  
Needed by 1 paper (not checked):

- [Chieh-Yu Chang, Yen-Tsung Chen, Yoshinori Mishiba, *On Thakur's basis conjecture for multiple zeta values in positive characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Carlitz factorial (Products of Gamma_(s_i) in the multiple-zeta normalization)

### Carlitz period

Also: Fundamental Carlitz period.  
For A=F_q[theta], the Carlitz module C_theta(z)=theta z+z^q has exponential kernel A pi_tilde, and a generator pi_tilde is called a Carlitz period. With alpha^(q-1)=-theta, one normalization is pi_tilde=alpha^q product_{i>=1}(1-theta/theta^(q^i))^(-1) in C_infinity. Changing alpha multiplies the period by an element of F_q^times.

Built on: Anderson module; Anderson exponential; Completed algebraic closure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DrinfeldModulesAndTModulesPartII §0.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DrinfeldModulesAndTModulesPartII) (same).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Carlitz period (the alpha^q product normalization)

### Cartier operator

Also: Inverse Cartier operator.  
For a smooth scheme X over a perfect field of characteristic p, inverse Cartier is the O_{X^(p)}-linear isomorphism Ω^r_{X^(p)}→H^r(F_*Ω_X^•) characterized, after the scalar twist, by a_0 da_1 wedge ... wedge da_r mapping to the class of a_0^p prod_i a_i^{p−1} da_1 wedge ... wedge da_r. The Cartier operator is its inverse on closed forms modulo exact forms; over a general characteristic-p base use the corresponding relative Frobenius formulation.

Built on: de Rham complex.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CrystallineCohomology §CR.5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (wider); [DerivedDeRhamCohomology §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (narrower); [DerivedDeRhamCohomology §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (narrower); [KTheoryFiniteLocalFields §3.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KTheoryFiniteLocalFields) (narrower); [CrystallineCohomology §CR.4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Martin Bright, Rachel Newton, *Evaluating the wild Brauer group*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-2): as Cartier operator (ordinary differential forms, with Witt analogue in the boundary sequence)

### Cartier–Witt divisor

On a p-nilpotent ring S, a Cartier–Witt divisor consists of an invertible W(S)-module I and a linear map α:I→W(S) whose zeroth-coordinate image in S is nilpotent and whose local generators have distinguished image (δ a unit). The Hodge–Tate condition requires the zeroth-coordinate map to vanish; the quotient W(S)//I is animated and α need not be injective.

Built on: δ-ring; Animated ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PrismaticCohomologyPartII §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (same); [PrismaticCohomologyPartII §4.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Cartier–Witt divisor (p-nilpotent test rings, including Hodge–Tate divisors)

### Casimir element

For a finite-dimensional Lie algebra g with a nondegenerate invariant symmetric bilinear form B, its quadratic Casimir element is Σ_i x_i x^i in U(g), where the two bases are B-dual; it is independent of the chosen bases and central. For sl₂ with [h,e]=2e, [h,f]=−2f and [e,f]=h, the trace-form normalization B(h,h)=2 and B(e,f)=1 gives Ω=(1/2)h²+ef+fe.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocallyAnalyticDistributionsPartII §Casimir and central characters](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticDistributionsPartII) (narrower); [LocallyAnalyticDistributionsPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticDistributionsPartII) (narrower); [AutomorphicFormsOnReductiveGroups §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower); [HolomorphicDiscreteSeriesOfUnitaryGroups §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/HolomorphicDiscreteSeriesOfUnitaryGroups) (narrower); [ThetaKernelsForUnitaryDualPairs §3.47b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/ThetaKernelsForUnitaryDualPairs) (narrower).  
Needed by 1 paper (not checked):

- [Weibo Fu, *Sharp bounds for multiplicities of Bianchi modular forms*, Annals of Mathematics 200 (2024), no. 1](https://annals.math.princeton.edu/2024/200-1/p03): as Casimir element (one element (1/2)h²+ef+fe for each sl₂ factor)

### Center of a group scheme

The center of a group scheme G is the subfunctor assigning to a scheme T those g in G(T) whose pullbacks commute with every element of G(T-prime) for every T-prime→T. When represented this is the center group scheme; testing only commutation in G(T) can give an incorrect functor.

Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ReductiveGroups §Layer 6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups); [ReductiveGroups §Layer 9D](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups); [AdelicAlgebraicGroups §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups).  
Needed by 1 paper (not checked):

- [Vytautas Paškūnas and Julian Quast, *On local Galois deformation rings: generalised reductive groups*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Center of a group scheme (closed center for the flat finitely presented group schemes in the paper)

### Central isogeny

A central isogeny of reductive group schemes is a finite faithfully flat surjective homomorphism whose scheme-theoretic kernel is contained in the center. Over a field it is the central-kernel version of an isogeny of connected reductive algebraic groups; inseparable or nonreduced kernels are allowed.

Built on: Center of a group scheme.  
Tau Ceti roadmaps: roadmaps use it without defining it (one reading). Places: [ReductiveGroups §Layer 6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups); [ReductiveGroups §Layer 9D](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups); [ClassicalGroupsPartII §CG.0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalGroupsPartII).  
Needed by 1 paper (not checked):

- [Vytautas Paškūnas and Julian Quast, *On local Galois deformation rings: generalised reductive groups*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Central isogeny (semisimple group schemes over O)

### Centroid of an algebra

Also: Centroid operator; Two-sided multiplier.  
The centroid of an algebra A consists of linear maps T:A→A satisfying T(ab)=T(a)b=aT(b) for all a,b. Neither a unit nor continuity is required; composition gives the algebra of these central multipliers.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SmoothRepresentationsOfLocalGroups §SR.1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Multiplier of an algebra (linear two-sided multipliers of a convolution algebra)

### Character twist of an endo-class

For a smooth character chi:F^×→C^× and an endo-class Theta, define chi Theta to be the endo-class of (chi composed with det) tensor pi for a supercuspidal representation pi having endo-class Theta. Equivalently twist a compatible simple-character realization by chi composed with determinant, using the standard transfer identifications; the resulting class is independent of pi.

Built on: Endo-class; Supercuspidal representation.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Colin J. Bushnell and Guy Henniart, *Higher ramification and the local Langlands correspondence*, Annals of Mathematics 185 (2017), no. 3](https://annals.math.princeton.edu/2017/185-3/p05): as Character twist of an endo-class (smooth multiplicative characters of F^×)

### Chern character

The Chern character of a complex vector bundle with formal Chern roots x_j is ch(E)=Σ_j exp(x_j) in the product ∏_(m≥0) H^(2m)(X,Q). Its degree-2m part is ch_m(E)=Σ_j x_j^m/m!, and the construction extends additively to virtual bundles and multiplicatively for tensor products.

Built on: Chern class; Complex topological K-theory.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CharacteristicClasses §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (same); [SchemeAndStackFoundations §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Chern character (rational topological character, with ch_m equal to the Newton sum divided by m!)

### Chevalley involution

For a split reductive group with a pinning and compatible negative root homomorphisms, the Chevalley involution inverts the pinned maximal torus and interchanges each positive simple-root subgroup with the corresponding negative-root subgroup. A choice of signs for those homomorphisms fixes its precise representative; composing with inner conjugation gives the variants used in tensor and contragredient conventions.

Built on: Reductive group scheme; Maximal torus; Abstract root datum of a reductive group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricSatakeAndFusion §4.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower); [KacMoody §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody) (narrower).  
Needed by 1 paper (not checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Chevalley involution (integral Langlands dual group; Satake swap uses an additional specified inner conjugation)

### Chow form

For an effective pure m-dimensional projective cycle in P^n, its Chow form is the multihomogeneous polynomial, up to nonzero scalar, defining the incidence divisor of (m+1)-tuples of hyperplanes whose intersection meets the cycle. Components occur with their cycle multiplicities, so the form of a sum is the product of their forms; its projective coefficient point gives Chow coordinates.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower); [ChowFormsAndHeightsOfSubvarieties §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/ChowFormsAndHeightsOfSubvarieties) (narrower); [MultiplierIdealsOfPairsAndPointSeparation §9.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/MultiplierIdealsOfPairsAndPointSeparation) (narrower).  
Needed by 1 paper (not checked):

- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Chow form (projective closures and the cycle/product convention)

### Chow height

Fix a projective embedding and a normalization of the absolute logarithmic projective height. The Chow height of an effective projective cycle is the height of the coefficient point of its Chow form; for an affine variety it means the height of the projective closure in the chosen embedding.

Built on: Chow form; Weil height for a line bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (one reading). Places: [ChowFormsAndHeightsOfSubvarieties §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/ChowFormsAndHeightsOfSubvarieties) (narrower).  
Needed by 1 paper (not checked):

- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Chow height (absolute logarithmic coefficient height in the fixed embedding)

### Class module of an Anderson module

Also: Taelman class module.  
For an integral Anderson module E over O_L, its class module is H(E/O_L)=E(L_∞)/(E(O_L)+exp_E(Lie_E(L_∞))). It is an A-module, and in the arithmetic setting where it is finite its zeroth Fitting ideal is the class-module factor in class formulas.

Built on: Anderson exponential; Anderson module.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Bruno Anglès, Tuan Ngo Dac, Floric Tavares Ribeiro, *A class formula for admissible Anderson modules*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/229-2): as Class module (general)

### Class-preserving automorphism relative to a subgroup

Also: Class-preserving automorphism by a subgroup.  
For a normal subgroup H of G, an automorphism phi of G is H-class-preserving if for each g in G there exists h in H with phi(g)=hgh^(-1). It induces the identity on G/H, and the condition descends to automorphism classes modulo conjugation by H. The conjugator is allowed to depend on g.

Built on: Outer homomorphism over a group.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Alexander Schmidt, Jakob Stix, *Anabelian geometry with étale homotopy types*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p05): as Class-preserving automorphism by a subgroup (profinite arithmetic group extensions with geometric subgroup)

### Classical point of a rigid analytic space

Also: Rigid point.  
For a rigid analytic space locally of finite type over a complete nonarchimedean field k, a classical point is an affinoid maximal-ideal point, whose residue field is a finite extension of k. In the associated adic space it is the corresponding rank-one point with that residue field; a geometric point above it additionally chooses a separably closed extension and the compatible valuation data needed for an étale stalk.

Built on: Rigid analytic space; Residue field of a point; Geometric stalk.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicSpacesPartII §R1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (same); [AdicSpacesPartV §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartV) (same); [AdicSpacesPartII §R1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (narrower); [RigidAnalyticGeometry §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RigidAnalyticGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as Classical point (finite residue-field point and a chosen geometric point above it)

### Classifying space

Also: BG.  
For a topological group G, its classifying space BG is the homotopy realization of the nerve with n-simplices G^n and faces and degeneracies given by multiplication, omission and insertion of identities. Equivalently, under the usual well-pointed or replacement conventions, it is the base of a universal numerable principal G-bundle with contractible total space; for discrete G it is a K(G,1).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CharacteristicClasses §1.1b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (narrower); [AlgebraicTopology §8.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (narrower).  
Needed by 1 paper (not checked):

- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Classifying space (discrete arithmetic symplectic groups and topological unitary/symplectic groups)

### Classifying v-stack

For a group sheaf H on the v-site, its classifying v-stack BH assigns to each test perfectoid space the groupoid of H-torsors for the v-topology. It is the stack quotient of the terminal sheaf by H, and arrows are equivariant torsor isomorphisms.

Built on: v-stack; v-topology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VStackSheavesAndLisseCategoriesPartII §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategoriesPartII) (narrower); [DiamondsAndVStacks §D4.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower).  
Needed by 1 paper (not checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Classifying v-stack (locally profinite groups G_b(E) and automorphism group diamonds)

### Closed geodesic

Also: Modular closed geodesic.  
A closed geodesic on a Riemannian manifold or orbifold is a nonconstant periodic locally geodesic curve, considered with the specified orientation and parametrization or up to the stated reparametrizations. It is primitive if it is not a positive multiple iterate of a shorter closed geodesic, and simple if its underlying circle map is an embedding. In a hyperbolic quotient, an oriented hyperbolic group element determines one by projecting its oriented axis, with primitivity corresponding to the primitive stabilizer generator.

Built on: Hyperbolic orbifold.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AnalyticNumberTheoryPartI §2.1c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartI) (narrower).  
Needed by 1 paper (not checked):

- [W. Duke, Ö. Imamoḡlu, Á. Tóth, *Geometric invariants for real quadratic fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p08): as Closed geodesic (hyperbolic quotient; multiplicity, simplicity and primitivity retained); Modular closed geodesic (modular geodesic attached to a real quadratic narrow ideal class, directed toward x and generated by its positive norm-one unit)

### Closed immersion of v-stacks

A morphism of v-stacks is a closed immersion if its pullback along every map from a totally disconnected perfectoid space is represented by a closed immersion of perfectoid spaces. In this perfectoid convention the latter is a closed embedding on underlying spaces and locally has a dense restriction map on the complete affinoid function rings, rather than requiring an algebraic surjection.

Built on: v-stack; Totally disconnected perfectoid space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondsAndVStacks §D3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Closed immersion of v-stacks (perfectoid closed immersions tested on totally disconnected spaces)

### CM abelian t-module

Also: Abelian t-module with complex multiplication.  
Let E be an abelian t-module of generic characteristic over an algebraically closed coefficient field and let M_HJ(E) be its Hartl–Juschka dual t-motive. The t-module has complex multiplication of generalized type (K,Xi) when M_HJ(E), with its induced O_K-action, is a CM dual t-motive of that type. Full multiplication imposes [K:F_q(t)]=rank(E); the type may have weight greater than one.

Built on: Abelian Anderson module; Dual Anderson motive; CM dual t-motive.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as CM abelian t-module (type (K,Xi); weight one only for the specified theorem)

### CM dual t-motive

Also: Dual t-motive with complex multiplication.  
Let K/F_q(t) be a CM function field, O_K the integral closure of F_q[t], and L an algebraically closed coefficient field containing the images of K under embeddings extending t to theta. A CM dual t-motive of generalized type Xi=sum_xi m_xi xi is a pure dual t-motive M with an O_K-action by endomorphisms, rank_{L[t]} M=[K:F_q(t)], and rank one projective over L tensor_{F_q} O_K, such that sigma M=(product_xi P_xi^(m_xi))M, where P_xi is the kernel of c tensor a mapping to c xi(a). The multiplicities are a nonzero nonnegative balanced CM type and sigma is inverse Frobenius.

Built on: CM function field; CM type; Pure dual t-motive.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as CM dual t-motive (L=bar k, with the prescribed generalized CM type)

### CM function field

Also: Function-field CM field.  
Let F be a global function field with distinguished place infinity, and let K/F be finite separable with maximal totally real intermediate field K^+. In the function-field CM convention, K is CM if every place of K^+ over infinity has exactly one place of K above it. The condition neither requires [K:K^+]=2 nor excludes the case K=K^+.

Built on: Totally real function field.  
Tau Ceti roadmaps: no roadmap defines it (one reading).  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as CM field (F=F_q(t), with the infinity-splitting convention)

### CM Hecke character

For a CM abelian variety over a number field on which the CM endomorphisms are defined, its CM Hecke character or character system is the algebraic Hecke data whose values at good primes give the CM Frobenius endomorphisms, with infinity type prescribed by the CM type. Choose the coefficient embeddings and reciprocity convention so that the local factors agree with the specified Tate or cohomological realization; descent of a character through a field norm is additional data.

Built on: Abelian scheme with complex multiplication; CM type; Hecke L-function; Tate-module Galois representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexMultiplicationAndExplicitReciprocity §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexMultiplicationAndExplicitReciprocity) (same); [ComplexMultiplicationAndExplicitReciprocity §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexMultiplicationAndExplicitReciprocity) (narrower); [ArithmeticStatisticsPartVII §CM Hecke character](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartVII) (narrower).  
Needed by 1 paper (not checked):

- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as CM Hecke character (Type-(1,0) character of an imaginary quadratic K whose norm pullback is attached to E/H)
