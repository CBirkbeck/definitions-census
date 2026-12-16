# Number theory: definitions 1601 to 1700 of 2013

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### p-adic logarithm

For a complete nonarchimedean extension K of Q_p, the p-adic logarithm on 1+m_K is log(1+x)=sum_(n>=1)(-1)^(n+1)x^n/n for |x|<1. It is an additive-valued continuous group homomorphism on this domain; extension to a larger multiplicative group requires additional choices, such as a value on a uniformizer.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DirichletPadicLFunctions §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DirichletPadicLFunctions) (wider); [ColemanIntegration §L0.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ColemanIntegration) (same); [PadicFunctionalAnalysis §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFunctionalAnalysis) (wider).  
Needed by 1 paper (not checked):

- [Ben Heuer, *A p-adic Simpson correspondence for smooth proper rigid varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as p-adic logarithm (log:1+m_K to K for a complete algebraically closed nonarchimedean field)

### p-adic non-Liouville number

Fix a p-adic absolute value and x in a finite extension of Q_p; in the positive-radius convention, x is non-Liouville if liminf_(n→∞) |x−n|^(1/n)>0, with n running through positive integers. Equivalently the denominators x−n do not produce arbitrarily fast exponential growth of their reciprocals, with any single zero denominator omitted. Stronger conventions require this liminf to equal one, require the condition also for −x, or impose a polynomial lower bound; the convention must be part of the data.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PadicFamiliesPartII §Layer 7: Completed cohomology and Eichler–Shimura](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamiliesPartII); [PadicDifferentialEquationsAndRigidCohomology §RD.1.74](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology).  
Status of the work: planned for PadicDifferentialEquationsAndRigidCohomology, after §RD.1.73.  
Needed by 1 paper (not checked):

- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as p-adic non-Liouville number (One-sided positive-liminf convention, weaker than radius-one or polynomial-bound definitions)

### p-adic Rankin–Selberg L-function

For ordinary automorphic families and a specified p-adic character space, a p-adic Rankin–Selberg L-function is a rigid analytic or meromorphic function, equivalently a measure when bounded, interpolating the algebraic critical Rankin–Selberg L-values. Its normalization fixes complex and p-adic periods, removed Euler factors and the local p and archimedean interpolation multipliers, so a period-free uniqueness assertion is not intended. The cyclotomic one-variable function is its pullback along cyclotomic character twists.

Built on: Rankin–Selberg L-function; Hida family; Cyclotomic character; Automorphic period.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [AutomorphicCongruences §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicCongruences) (narrower); [BeilinsonFlach §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BeilinsonFlach) (narrower); [AutomorphicCongruences §2.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicCongruences) (narrower).  
Status of the work: planned for PadicFamilies, after §5.14.  
Needed by 1 paper (not checked):

- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as p-adic Rankin–Selberg L-function (ordinary Hilbert GL_2 times CM-character family; interpolation at s=0 in the V-normalization, then quaternionic pullback)

### p-curvature

For an integrable connection on a module over a smooth characteristic-p scheme, its p-curvature sends a relative derivation D to psi(D)=nabla_D^p-nabla_(D^[p]). It is linear in the module argument and Frobenius-semilinear in D, hence is equivalently an O_X-linear map E to E tensor F_(X/S)^*Omega^1_(X^(p)/S); after Frobenius pushforward it has the corresponding Higgs-field form.

Built on: Integrable connection; Restricted power of a derivation; Kähler differential.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [PCurvature §1.1 Definition and linearity](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PCurvature) (wider).  
Status of the work: planned for PCurvature, after §1.2.  
Needed by 1 paper (not checked):

- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as p-curvature (relative flat vector bundles and Frobenius-pushed Higgs form)

### p-ordinary CM type

Also: Ordinary CM type.  
Given a CM type Σ and an embedding of the algebraic closure into Cp, let Σ_p and bar(Σ)_p be the primes above p selected by the embeddings in the two halves. The CM type is p-ordinary if these two prime sets are disjoint, in which case they partition the primes over p.

Built on: CM type.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicPadicLFunctionsPartII §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicPadicLFunctionsPartII) (wider).  
Needed by 1 paper (not checked):

- [Guido Kings, Johannes Sprang, *Eisenstein–Kronecker classes, integrality of critical values of Hecke L-functions and p-adic interpolation*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.1): as p-ordinary CM type (lifted CM types with a fixed p-adic embedding)

### p-stabilization of a modular eigenform

Also: p-stabilization.  
For a weight-k Hecke eigenform f of level prime to p and nebentypus χ, let α,β be the roots of X²-a_pX+χ(p)p^(k-1). Its α p-stabilization is f_α(z)=f(z)-βf(pz), a form at level with p adjoined on which U_p has eigenvalue α; the chosen root specifies the stabilization.

Built on: Congruence subgroup; Hecke correspondence action.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [DirichletPadicLFunctions §5.3 Classical arithmetic normalization and stabilization](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DirichletPadicLFunctions) (narrower); [ModularSymbolsPadicLFunctions §1.3 `p`-stabilisation and the interpolation dictionary](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularSymbolsPadicLFunctions) (narrower).  
Status of the work: defined in DirichletPadicLFunctions §5.3.  
Needed by 1 paper (not checked):

- [Joaquín Rodrigues Jacinto and Chris Williams, *An introduction to p-adic L-functions*, arXiv:2309.15692](https://arxiv.org/abs/2309.15692): as p-stabilization (ordinary p-stabilization E_k(z)-p^(k-1)E_k(pz))

### Panchishkin condition

Also: Panchishkin subrepresentation.  
A de Rham p-adic representation V of a local Galois group satisfies the Panchishkin condition if it has a Galois-stable subrepresentation V^+ with quotient V^- such that Fil^0 D_dR(V^+)=0 and Fil^0 D_dR(V^-)=D_dR(V^-). This formulation fixes the Hodge-filtration convention directly, avoiding a sign ambiguity in Hodge–Tate weight labels.

Built on: de Rham representation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [NoncommutativeAndEquivariantIwasawa §7.16 Dabrowski–Panchishkin representations and their Selmer complexes (BV §6.2, Lemma 6.2)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (narrower).  
Status of the work: planned for NoncommutativeAndEquivariantIwasawa, after §7.16.  
Needed by 1 paper (not checked):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Panchishkin condition (crystalline representations whose selected submodule complements Fil^0 after scalar extension)

### Pappas wedge condition

Also: Wedge condition; Spin condition; Exotic smooth conditions.  
For an abelian scheme or p-divisible group with an action ι of O_F (F/F_0 quadratic, ramified at the relevant prime) and signature (n−r,r), the wedge condition requires ∧^{r+1}(ι(a)−a)=0 and ∧^{n−r+1}(ι(a)−σ(a))=0 on Lie for all a∈O_F. In signature (n−1,1) the spin condition additionally requires that at every geometric point ι(a)−a acts nontrivially on Lie for some a∈O_F; together they cut out the flat closure of the generic fibre in the Kottwitz moduli problem.

Built on: Kottwitz determinant condition; Unitary abelian scheme.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [PELModuliPartII §3.1 Relative exotic unitary modules](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower).  
Status of the work: planned for PELModuliPartII, after §0.3.  
Needed by 1 paper (not checked):

- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Pappas wedge condition and spin condition (signature (n−1,1): ∧²(ι(a)−a)=0, ∧^n(ι(a)−a^σ)=0, plus the spin condition)

### Parabolic cohomology

For an arithmetic group Γ and a coefficient module V, parabolic cohomology is the kernel of the restriction map H^i(Γ,V)→∏_P H^i(Γ∩P,V), with the specified rational cusp parabolics P. In geometric settings with a suitable boundary compactification it is identified with the corresponding interior cohomology, the image of compactly supported cohomology in ordinary cohomology.

Built on: Compactly supported cohomology.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings). Places: [BianchiModularForms §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BianchiModularForms) (narrower); [BianchiModularForms §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BianchiModularForms) (narrower); [ModularSymbolsPadicLFunctions §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularSymbolsPadicLFunctions) (narrower); [ArithmeticLocallySymmetricSpaces §ALS.5b.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (wider).  
Status of the work: defined in BianchiModularForms §1.2.  
Needed by 1 paper (not checked):

- [George Boxer, Frank Calegari, Toby Gee, James Newton and Jack A. Thorne, *The Ramanujan and Sato–Tate Conjectures for Bianchi modular forms*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Parabolic cohomology (degree-one Bianchi parabolic cohomology with algebraic coefficient module)

### Parabolic structure on a vector bundle

Also: Quasi-parabolic structure; Iwahori level structure.  
For a vector bundle E on a curve and a finite collection of marked points, an unweighted parabolic structure of specified flag type is a flag of subbundles in the restriction of E to each marked point, with locally free successive quotients. In families the flags are on the marked divisors times the base; a complete flag is an Iwahori level structure and is equivalently a periodic chain between E(-D) and E, whose successive quotients have rank one on D. Numerical weights are extra data for a weighted parabolic bundle and are not included in this convention.

Built on: Vector subbundle; Periodic lattice chain.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CountingBundlesAndHallAlgebrasOfCurves §11.1 quasi-parabolic bundles and absolute counts](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower); [MappingClassGroupsAndCanonicalRepresentations §5.2 Parabolic Deligne extensions and semistability](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MappingClassGroupsAndCanonicalRepresentations) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §3.3.  
Needed by 1 paper (not checked):

- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Iwahori level structure on a vector bundle (Rank-two complete flags E(-x) contained in E(-x/2) contained in E; relative line quotients at every level point)

### Parahoric type

After choosing an alcove and its affine simple reflections S_aff, a standard parahoric type is a subset K⊂S_aff for which the subgroup W_K generated by K is finite. It labels the facet where precisely the corresponding walls meet, and hence the standard parahoric containing the chosen Iwahori; descent to the original local field requires the type to be Frobenius-stable.

Built on: Iwahori–Weyl group; Bruhat–Tits building; Parahoric subgroup.  
Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [ReductiveGroupsPartII §RG2.3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII); [ReductiveGroupsPartII §RG2.4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII).  
Status of the work: planned for ReductiveGroupsPartII, after §RG2.4.2.  
Needed by 1 paper (not checked):

- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Parahoric type (σ-stable subsets of affine simple reflections; Iwahori type empty)

### Parameter centralizer

For a parameter phi into an L-group, its parameter centralizer S_phi is the algebraic subgroup of the dual group consisting of elements commuting with every element of the image of phi in the semidirect product. The associated component group is pi_0(S_phi), with quotients by the Galois-fixed dual center specified separately when required.

Built on: Local Langlands parameter; Langlands dual group; L-group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [GanGrossPrasadUnitaryGroups §3.1 Epsilon characters and central multiplicities](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (narrower).  
Status of the work: planned for LanglandsParametersAndPacketsDictionary.  
Needed by 1 paper (not checked):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Parameter centralizer (centralizer of both Weil and SL_2 images)

### Paramodular subgroup

For a four-dimensional symplectic space over a nonarchimedean local field, the paramodular group of level pi^m is the compact subgroup of symplectic similitudes preserving a lattice whose alternating form has elementary divisors 1 and pi^m. Equivalently choose a symplectic basis with such a lattice and take its stabilizer, with unit multiplier; its conjugacy class is determined by this lattice type. The level-one case m=0 is hyperspecial and m=1 gives the standard prime-level paramodular group.

Built on: Similitude group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SiegelModularForms §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SiegelModularForms) (narrower).  
Status of the work: planned for SiegelModularForms, after §0.7.  
Needed by 1 paper (not checked):

- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Paramodular subgroup (GSp4(Q_x) stabilizer of Z_x e1+Z_x e2+Z_x e3+x Z_x e4)

### Partial zeta function

Also: partial zeta function of a ray class; ζ_S(σ,s); S-depleted T-smoothed partial zeta function.  
For a finite abelian extension H/F of number fields with group G, a finite set S of places containing the infinite and ramified ones, and σ∈G, ζ_S(σ,s)=Σ N(a)^{−s} over nonzero integral ideals a prime to S with Artin symbol σ_a=σ, for Re s>1, continued meromorphically; then L_S(χ,s)=Σ_σ χ(σ)ζ_S(σ,s). The T-smoothed version ζ_{S,T}(σ,s) is characterised by Θ_{S,T}(s)=Σ_σ ζ_{S,T}(σ,s)σ^{−1}.

Built on: Depleted and smoothed Artin L-function; Artin reciprocity map; Frobenius element; Stickelberger element.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [LFunctions §2.1 The continued partial zeta function](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LFunctions) (narrower); [NoncommutativeAndEquivariantIwasawa §6.19 Partial zeta values and the smoothed values `Δ^u_P`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (narrower).  
Status of the work: planned for LFunctions, after §2.1.  
Needed by 1 paper (not checked):

- [Samit Dasgupta, Mahesh Kakde, *Brumer–Stark units and explicit class field theory*, Duke Mathematical Journal 173 (2024), no. 8](https://doi.org/10.1215/00127094-2023-0039): as Partial zeta function (ray classes modulo n (H=F(n)) and Galois elements; S-depleted and T-smoothed)

### Pell equation

Also: Generalized Pell equation; Negative Pell equation.  
For a positive nonsquare integer d and a specified nonzero integer m, the generalized Pell equation is x²-dy²=m with x,y∈Z. The classical positive and negative Pell equations use m=1 and m=-1 respectively; if square d is allowed it is treated as a degenerate case under the same integral-solvability predicate.

Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings). Places: [ClassicalArithmeticCompletion §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (wider); [ClassicalArithmeticCompletion §4.39](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (same).  
Status of the work: defined in ClassicalArithmeticCompletion §4.8.  
Needed by 1 paper (not checked):

- [Peter Koymans, Carlo Pagano, *On Stevenhagen's conjecture*, Acta Mathematica](https://webspace.science.uu.nl/~koyma001/publications.html): as Negative Pell equation (negative Pell equation with integer solutions)

### Pencil of quadrics

A pencil of quadrics in projective space is a two-dimensional linear system of quadratic forms, parametrized by P¹. Its base scheme is the common zero scheme of a spanning pair; regularity of the pencil can be imposed by requiring the binary determinant det(xA−yB) to have distinct roots.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [ArithmeticStatisticsPartI §0.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartI) (narrower); [HeightsRationalPointsAndObstructions §3.18a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower).  
Status of the work: defined in ArithmeticStatisticsPartI §0.22.  
Needed by 1 paper (not checked):

- [Manjul Bhargava, Benedict H. Gross, Xiaoheng Wang, appendix by Tim Dokchitser and Vladimir Dokchitser, *A positive proportion of locally soluble hyperelliptic curves over Q have no point over any odd degree extension*, Journal of the American Mathematical Society (2017)](https://collaborate.princeton.edu/en/publications/a-positive-proportion-of-locally-soluble-hyperelliptic-curves-ove/): as Pencil of quadrics (regular pencil in 2g+2 variables, squarefree determinant)

### Perfect obstruction theory

Also: POT.  
For a Deligne–Mumford (or algebraic) stack X over a base with cotangent complex L_X, a perfect obstruction theory is a morphism φ:E→L_X (or to its truncation τ_{≥−1}L_X) in the derived category, with E perfect of amplitude [−1,0] (locally a two-term complex E^{−1}→E^0 of vector bundles), such that h^0(φ) is an isomorphism and h^{−1}(φ) is surjective. Its virtual dimension is rank E^0 − rank E^{−1}.

Built on: Cotangent complex; Deligne–Mumford stack; Vector bundle on an algebraic stack; Perfect complex.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [VirtualFundamentalClass §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower); [VirtualFundamentalClass §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower); [VirtualFundamentalClass §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower).  
Status of the work: defined in VirtualFundamentalClass §6.4.  
Needed by 1 paper (not checked):

- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Perfect obstruction theory (canonical theory on special cycles of Hermitian shtukas induced by their derived moduli)

### Period domain

Also: Griffiths period domain; compact dual.  
Given a lattice (or Q-vector space) V with a nondegenerate (−1)^w-symmetric bilinear form Q and Hodge numbers h^{p,q} (p+q=w), the period domain D is the set of Hodge structures of weight w on V with these Hodge numbers polarized by Q, equivalently of the corresponding Hodge filtrations on V_C. It is an open subset of its compact dual Ď, a flag variety of Aut(V_C,Q), and is homogeneous: D=G(R)/H for G=Aut(V,Q) (or the similitude group) with H the compact stabilizer of a point.

Built on: Pure Hodge structure; Hodge homomorphism; Similitude group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [HodgeStructures §L3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/HodgeStructures) (narrower); [ShimuraData §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (narrower); [K3Surfaces §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3Surfaces) (narrower).  
Status of the work: planned for ShimuraData, after §3.8.  
Needed by 1 paper (not checked):

- [David Urbanik, *Geometric G-functions and atypicality*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0079): as Period domain (polarized Hodge structures of weight w on Z^m; points as homomorphisms h of the Deligne torus)

### Period lattice of an Anderson module

For a generic-characteristic Anderson A-module E over C_infinity, let exp_E:Lie(E)(C_infinity) to E(C_infinity) be its normalized entire exponential. Its period lattice is Lambda_E=ker(exp_E), with the A-action induced by the differentials dE_a; a period is an element of this kernel. The module E is uniformizable when exp_E is surjective.

Built on: Anderson module; Anderson exponential.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DrinfeldModulesAndTModulesPartII §Carlitz exponential and logarithm](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DrinfeldModulesAndTModulesPartII) (narrower).  
Status of the work: planned for DrinfeldModulesAndTModulesPartII.  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Period lattice (abelian t-modules, including scalar periods of Drinfeld modules)

### Period map

Also: lifted period map; Griffiths period map.  
For a polarized integral variation of Hodge structure V of rank m on a connected complex manifold S, with period domain D for its Hodge numbers and polarization and monodromy group Γ⊂Aut(V_{s_0},Q), the period map φ: S→Γ\D sends s to the Hodge structure of V_s transported to V_{s_0} along a path. It lifts to a holomorphic, horizontal (Griffiths-transversal) map φ̃: S̃→D on the universal cover, equivariant for the monodromy representation.

Built on: Period domain; Variation of Hodge structure; Monodromy representation of a local system.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SheafConvolutionOnAbelianVarieties §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties) (narrower); [SheafConvolutionOnAbelianVarieties §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties) (narrower); [MordellLawrenceVenkatesh §3.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (narrower).  
Status of the work: planned for ShimuraData, after §3.4.  
Needed by 1 paper (not checked):

- [David Urbanik, *Geometric G-functions and atypicality*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0079): as Period map (lift φ̃ on the universal cover S̃→S^an with a framing of the pulled-back local system)

### Pfaffian

For an alternating matrix of even size over a commutative ring, its Pfaffian is the signed sum over perfect matchings of the ordered index set, multiplying the corresponding matrix entries for each matching. Normalize Pf([[0,a],[-a,0]])=a and Pf of the empty matrix to be 1; this integral polynomial has square equal to the determinant.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [QuadraticMajoranaHamiltonians §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuadraticMajoranaHamiltonians) (wider).  
Needed by 1 paper (not checked):

- [Zhengyu Mao, Chen Wan, Lei Zhang, *Relative Langlands duality for some strongly tempered spherical varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-3): as Pfaffian (general)

### Place of a global field

Also: Completion at a place; K_v.  
A place of a global field K is an equivalence class of nontrivial absolute values on K. Archimedean places correspond to real embeddings and conjugate pairs of complex embeddings; nonarchimedean places correspond to nonzero primes of O_K for a number field, or to discrete valuations trivial on the constant field (closed points of the smooth projective model curve) for a function field. The completion K_v is a local field.

Built on: Local field.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings). Places: [GlobalFields §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalFields) (same); [AlgebraicCurves §12B](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicCurves) (narrower).  
Status of the work: defined in GlobalFields §0.1.  
Needed by 1 paper (not checked):

- [Zhiyu Tian, *Local-global principle and integral Tate conjecture for certain varieties*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1054): as Place of a global field and completion at a place (global function field; places as closed points of the model curve B)

### Plancherel measure

For a unimodular type-I locally compact group with fixed Haar measure, its Plancherel measure is the measure on the unitary dual specifying the direct-integral decomposition of the regular representation, normalized by f(1)=∫tr π(f)dμ(π) for appropriate test functions. For reductive local groups it is supported on the tempered dual; changing Haar normalization changes this measure accordingly.

Built on: Tempered representation; Distribution character.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [VonNeumannAlgebras §11.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Status of the work: planned for SmoothRepresentationsOfLocalGroupsPartII, after §0.6.  
Needed by 1 paper (not checked):

- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Plancherel measure (tempered dual of a reductive local group, including compact real factors)

### Plurisubharmonic metric with toroidal singularities

Also: Toroidal plurisubharmonic metric; Psh metric with toroidal singularities.  
Let X be a smooth complex variety with a simple normal crossings divisor D. A psh metric on a line bundle, locally bounded on X∖D, has toroidal singularities along D if near each point, in a polydisc where D={z_1⋯z_r=0}, some local frame satisfies −log‖s‖=γ(z)+g(−log|z_1|,…,−log|z_r|) with γ bounded and g convex and Lipschitz on [c,∞)^r, subject to the growth condition fixed in the source.

Built on: Singular Hermitian metric; Simple normal crossings divisor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SingularHermitianMetricsAndL2Methods, after §5.5.  
Needed by 1 paper (not checked):

- [Ana María Botero, José Ignacio Burgos Gil, David Holmes, Robin de Jong, *Rings of Siegel–Jacobi forms of bounded relative index are not finitely generated*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0059): as Toroidal plurisubharmonic metric (g convex, Lipschitz and bounded above on [c,∞)^r as stated in the instance)

### Plus space of modular forms with quadratic character

Also: S_k^+(Γ_0(|D|),χ_D); Bruinier–Bundschuh plus space; Hecke plus space.  
For a fundamental discriminant D, the quadratic character χ_D=(D/·) and an integer weight k with χ_D(−1)=(−1)^k, the plus space M_k^+(Γ_0(|D|),χ_D) (resp. S_k^+) is the subspace of forms f=Σa(n)q^n in M_k(Γ_0(|D|),χ_D) (resp. cusp forms) with a(n)=0 whenever χ_D(n)=−1; the minus space uses χ_D(n)=+1. It is mainly used for prime discriminants D.

Built on: Nebentypus; Quadratic character of a global field extension.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ModularForms, after §3.1.  
Needed by 1 paper (not checked):

- [S. Herrero, Ö. Imamoḡlu, A.-M. von Pippich, M. Schwagenscheidt, *Special values of Green’s functions on hyperbolic 3-space*, Duke Mathematical Journal 174 (2025), no. 15](https://doi.org/10.1215/00127094-2025-0019): as Plus space (cusp forms of odd weight k on Γ_0(|D|) for a prime discriminant D<0)

### Poincaré pairing

Given a coefficient pairing L⊗M→R on an oriented d-dimensional space, the Poincaré pairing sends (a,b) to the trace of a∪b in degree d, with complementary degrees and compact supports where necessary. For a smooth d-dimensional variety the étale version uses total degree 2d and trace coefficients R(d); cup products use the sign (−1)^(ij) in degrees i,j.

Built on: Compactly supported cohomology; Tate twist of a realization.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [SymplecticReidemeisterTorsionModSquares §0.8 Cellular Poincaré pairing](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticReidemeisterTorsionModSquares) (narrower); [ModularCurvesPartII §14.11 Parabolic Poincaré pairing](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurvesPartII) (narrower); [EtaleDualityAndPerverseSheaves §0.5 Global duality and torsion pairings](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower).  
Status of the work: defined in SymplecticReidemeisterTorsionModSquares §0.8.  
Needed by 1 paper (not checked):

- [Amina Abdurrahman, Akshay Venkatesh, *Symplectic L-functions and symplectic Reidemeister torsion (mod squares)*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-3): as Poincaré pairing (local coefficients on oriented surfaces and 3-manifolds, and étale cohomology of curves)

### Poissonian spacing statistics

Also: Poissonian gap statistics; Poisson spacing statistics; Poissonian nearest-neighbour spacing.  
A sequence of growing finite configurations has Poissonian (one-)gap statistics if its empirical spacing distributions converge to the exponential law e^{-s}ds on [0,∞), i.e. the mass of every fixed interval converges; it has Poissonian ℓ-gap statistics if the ℓ-consecutive spacing distributions converge on rectangles to the product law e^{-(s_1+⋯+s_ℓ)}ds for every ℓ. These are the spacing statistics of a rate-one Poisson point process.

Built on: Empirical spacing distribution.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ArithmeticStatisticsPartVIII.  
Needed by 1 paper (not checked):

- [Pär Kurlberg, Stephen Lester, *Poisson spacing statistics for lattice points on circles*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01324-1): as Poisson spacing statistics (one-gap and all joint ℓ-gap versions, along a density-one subsequence of radii)

### Polarized endomorphism

Also: polarized dynamical system; split polarized endomorphism.  
A polarized endomorphism is a triple (X,f,L) of a projective variety X over a field, a (surjective) endomorphism f: X→X and an ample line bundle L with f^*L≅L^{⊗d} for an integer d>1. Example: a split map (f_1,…,f_ℓ) on (P^1)^ℓ with all f_i rational maps of the same degree d≥2, polarized by O(1,…,1)=⊗_i pr_i^*O(1).

Built on: Ample line bundle; Projective morphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArakelovGeometryAndAbelianHeightsPartII §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (wider); [ArithmeticDynamics §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Niki Myrto Mavraki, Harry Schmidt, *On the dynamical Bogomolov conjecture for families of split rational maps*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0041): as Polarized endomorphism (general); Split polarized endomorphism (split maps (f_1,…,f_ℓ) on (P^1)^ℓ of common degree d≥2 with O(1,…,1))

### Polarized Galois representation

For a CM field F with involution c, a polarization of a representation R with multiplier χ is a G_F-equivariant isomorphism Ξ:R^c→R^∨⊗χ, together with a specified symmetry under conjugate duality. After fixing c and the identifications on χ, write Ξ^(c,∨)⊗χ=εΞ with ε∈{1,-1}; integral lattices require the pairing to be perfect over the coefficient ring.

Built on: Galois representation; Conjugate self-dual representation; Contragredient representation; Tate twist of a realization.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticGaloisRepresentations §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (wider).  
Needed by 1 paper (not checked):

- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Polarized Galois representation (j-polarizations of conjugate-self-dual lattices over a CM field)

### Polarized isogeny

Also: isogeny of polarized abelian varieties; prime-to-p polarized isogeny.  
For polarized abelian varieties (A,λ_A),(B,λ_B) over a field (or abelian schemes), a polarized isogeny is an isogeny φ: A→B with φ^∨∘λ_B∘φ=n·λ_A for some positive integer n. It is prime-to-p if its degree is prime to p; prime-to-p polarized isogenies of principally polarized abelian varieties give the prime-to-p Hecke correspondences on A_g.

Built on: Isogeny of abelian schemes; Polarization of an abelian scheme; Dual abelian scheme; Principal polarization.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [PELModuli §M1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower); [PELModuli §M1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower).  
Status of the work: defined in PELModuli §M1.8.  
Needed by 1 paper (not checked):

- [Ananth N. Shankar, Jacob Tsimerman, *Abelian varieties not isogenous to Jacobians over global fields*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0016): as Polarized isogeny (principally polarized abelian varieties; prime-to-p degree)

### Polylogarithm

Also: Formal polylogarithm.  
For an integer s the polylogarithm is the formal power series Li_s(z)=sum_(n≥1) z^n/n^s over a characteristic-zero field, also defining an analytic function on |z|<1 over C. It obeys z dLi_s/dz=Li_(s−1), with Li_1=−log(1−z), Li_0=z/(1−z) and rational functions at negative indices; analytic continuations require a domain and branch convention.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ColemanIntegration §L0.F](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ColemanIntegration) (same); [PolylogarithmFunctions §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PolylogarithmFunctions) (narrower); [ColemanIntegration §L2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ColemanIntegration) (narrower).  
Needed by 1 paper (not checked):

- [Stavros Garoufalidis, Peter Scholze, Campbell Wheeler and Don Zagier, *The Habiro ring of a number field*, arXiv:2412.04241](https://arxiv.org/abs/2412.04241): as Formal polylogarithm (formal characteristic-zero power series for all integer indices)

### Polynomial sequence in a filtered group

Also: Poly(Z,G_•); Leibman polynomial sequence; Polynomial map Z→G.  
For a filtered group G_•, a map g:Z→G is a polynomial sequence if ∂_{h_1}⋯∂_{h_i}g takes values in G_i for all i≥0 and h_1,…,h_i∈Z, where ∂_hg(n)=g(n+h)g(n)^{-1}. When the filtration has degree ≤d this is equivalent to a Taylor expansion g(n)=g_0g_1^{\binom n1}⋯g_d^{\binom nd} with g_i∈G_i; the set Poly(Z,G_•) is a group under pointwise multiplication (Lazard–Leibman).

Built on: Filtered group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Kaisa Matomäki, Maksym Radziwiłł, Xuancheng Shao, Terence Tao, Joni Teräväinen, *Higher uniformity of arithmetic functions in short intervals II. Almost all intervals*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01408-6): as Polynomial sequence in a filtered group (Taylor-coefficient form g_0g_1^{binom(n,1)}⋯g_d^{binom(n,d)})

### Polynomial-time computation

Relative to an explicitly chosen computational model and input-size function, a computation is polynomial-time if its number of elementary steps is bounded by a fixed polynomial in that size. For exact algebraic enumeration one must specify the encodings, arithmetic-operation costs and how output size is charged; polynomial dependence on numeric parameters is distinct from polynomial dependence on their bit lengths.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [SatisfiabilityComplexity §4.1 Polynomial-time computable functions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SatisfiabilityComplexity) (narrower).  
Status of the work: planned for SatisfiabilityComplexity, after §4.1.  
Needed by 1 paper (not checked):

- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Polynomial-time computation (exact algebraic enumeration, with the computational cost model unresolved)

### Poonen–Stoll class

Also: Poonen–Stoll obstruction class.  
For a principally polarized abelian variety over a global field, or more generally a Galois module with an alternating (polarization-type) structure and Selmer local conditions, the Poonen–Stoll class is the canonical class c, killed by 2 and lying in the relevant Selmer (or Tate–Shafarevich) group, such that the Cassels–Tate self-pairing satisfies ⟨x,x⟩=⟨x,c⟩ for all x. Hence the Cassels–Tate pairing is alternating exactly when c pairs trivially with everything, in particular when c=0.

Built on: Cassels–Tate pairing.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HeightsRationalPointsAndObstructions §3.18c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower).  
Status of the work: planned for SelmerIwasawaCohomology, after §4.29.  
Needed by 1 paper (not checked):

- [Alexander Smith, *The distribution of ℓ^{∞}-Selmer groups in degree ℓ twist families I*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1062): as Poonen-Stoll class (Morgan–Smith generalization for modules with alternating structure, class in an N[2]-type Selmer group; required to vanish)

### Positive coroot monoid of a parabolic

Also: Λ^pos_{G,P}; Λ_{G,P}.  
For a connected reductive group G with parabolic P and Levi quotient M, let Λ_{G,P} be the lattice indexing components of Bun_M: the coweight lattice modulo the coroots of M (π_1(M)), or in the Galois-twisted setting X_*(M^ab)_Γ or π_1(M)_Γ. Λ^pos_{G,P}⊂Λ_{G,P} is the submonoid generated by the images of the simple coroots of G not in M (in the non-split case, by their Galois orbits).

Built on: Levi quotient; Abstract root datum of a reductive group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ReductiveGroupsPartII, after §RG2.1.5.  
Needed by 1 paper (not checked):

- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as Positive coroot monoid Lambda^pos_{G,P} (X_*(M^ab)_Γ, free monoid on Galois orbits of fundamental coroots)

### Postnikov filtration

The Postnikov filtration of a spectrum X is the tower of connective covers tau_(≥m)X, whose homotopy agrees with X in degrees at least m and vanishes below m. Its successive layers are Sigma^m H(pi_m X), and any reindexing or sheafification of the tower is an additional specified operation.

Built on: Spectrum; Eilenberg–Mac Lane spectrum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [RefinedTraceMethods §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RefinedTraceMethods) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Postnikov filtration (sheafified even connective covers of THH-type spectra)

### Potential automorphy

A Galois representation or compatible system over a global field is potentially automorphic if, after restriction to a finite extension, it is associated to an automorphic representation under a specified automorphic–Galois correspondence. Requirements that the extension be Galois or CM, or that the resulting automorphic representation be cuspidal, are additional conditions and must be stated.

Built on: Automorphic Galois representation; Isobaric automorphic representation.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ModularityAndLanglandsExtensions §2.39](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularityAndLanglandsExtensions); [KloostermanMomentsAndPotentialAutomorphy §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanMomentsAndPotentialAutomorphy).  
Status of the work: planned for PotentialModularityAndCompatibleSystems, after §1.6.  
Needed by 1 paper (not checked):

- [Patrick B. Allen, Frank Calegari, Ana Caraiani, Toby Gee, David Helm, Bao V. Le Hung, James Newton, Peter Scholze, Richard Taylor, Jack A. Thorne, *Potential automorphy over CM fields*, Annals of Mathematics 197 (2023), no. 3](https://annals.math.princeton.edu/2023/197-3/p02): as Potential automorphy (Galois representations and elliptic-curve symmetric powers; isobaric sums allowed in CM cases)

### Potentially crystalline deformation ring

Fix a residual representation, a labeled Hodge type and a finite inertial type over a sufficiently large p-adic coefficient field. Its framed potentially crystalline deformation ring is the reduced coefficient-ring-flat quotient of the universal framed deformation ring characterized by characteristic-zero points giving potentially crystalline lifts of those types. The inertial type is read from the associated Weil–Deligne representation, with its covariant or contravariant convention fixed.

Built on: Framed local deformation ring; Potentially crystalline representation; Inertial type; Hodge–Tate representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicLocalLanglandsForGL2Qp §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (same); [LocalGaloisDeformationRings §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (same); [LocalGaloisDeformationRings §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (wider); [LocalGaloisDeformationRings §6.30](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (narrower).  
Needed by 1 paper (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Potentially crystalline deformation ring (GL_3, parallel weights (2,1,0), covariant inertial type tau)

### Potentially good reduction

A variety over a discretely valued field has potentially good reduction if it acquires good reduction after a finite field extension, using the stipulated class of smooth models. For a variety over a global field, everywhere potentially good reduction means this local property at each finite place; a single finite global extension carrying a smooth projective model everywhere is a separately specified stronger model condition.

Built on: Good reduction.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [EllipticCurves §4.1 The reduction predicates](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurves) (narrower).  
Status of the work: planned for StableReduction, after §3.2.  
Needed by 1 paper (not checked):

- [Ananth N. Shankar, Arul Shankar, Yunqing Tang, Salim Tayou, *Exceptional jumps of Picard ranks of reductions of K3 surfaces over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Potentially good reduction (finite places; distinguish the stronger single global smooth projective model assumption)

### Potentially semistable deformation ring

For a residual local Galois representation with coefficient DVR O, fix a Hodge type and an inertial type. Its framed potentially semistable deformation ring is the O-flat reduced quotient of the universal framed deformation ring cut out by the characteristic-zero potentially semistable locus of that type, when this locus has the requisite closed realization. Additional monodromy constraints must specify a closed condition or the reduced closure of an exact-monodromy stratum; requiring N=0 gives the potentially crystalline variant.

Built on: Framed local deformation ring; Potentially semistable representation; Inertial type; Weil–Deligne inertial type; Hodge cocharacter.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicLocalLanglandsForGL2Qp §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (same); [LocalGaloisDeformationRings §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (same); [LocalGaloisDeformationRings §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (wider).  
Needed by 1 paper (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Potentially semistable deformation ring (framed lifts with labelled Hodge–Tate data and the stated Weil–Deligne inertial data)

### Power residue symbol

Also: n-th power residue symbol; Quartic residue symbol; Biquadratic residue symbol; [α/β].  
Let K be a number field containing the n-th roots of unity. For a prime ideal p of O_K not dividing n and α∈O_K prime to p, (α/p)_n is the unique n-th root of unity ζ with α^((Np−1)/n)≡ζ mod p; for an ideal b prime to nα, (α/b)_n is the product of (α/p_j)_n over the prime factorization b=∏p_j. For n=4, K=Q(i) and odd β∈Z[i] one writes [α/β]=(α/(β))_4 (quartic or biquadratic residue symbol); n=2 gives the quadratic residue symbol.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalArithmeticCompletion §1.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (same); [ClassicalArithmeticCompletion §1.33](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (same).  
Needed by 1 paper (not checked):

- [Summer Haag, Clyde Kertzer, James Rickards, Katherine E. Stange, *The local-global conjecture for Apollonian circle packings is false*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.6): as Quartic residue symbol (n=4 over Z[i]; odd β, the symbol of a unit set to 1)

### Pre-perfectoid field

Also: Preperfectoid field.  
A pre-perfectoid field is a field K with a nondiscrete rank-one (real-valued) valuation, residue characteristic p and |p|<1, such that Frobenius x↦x^p is surjective on O_K/pO_K. Completeness is not assumed; since O_K/p equals O_K̂/p, K is pre-perfectoid exactly when its completion K̂ is a perfectoid field.

Built on: Perfectoid space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P7.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (wider).  
Needed by 1 paper (not checked):

- [Tongmu He, *Perfectoidness via Sen theory and applications to Shimura varieties*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1060): as Pre-perfectoid field (general; residue characteristic p, completion perfectoid)

### Prekimberlite

A prekimberlite is a specializing small v-sheaf X over Spd Z_p whose reduction X^red is represented by a perfect scheme Z and for which the counit Z^⋄→X is a closed immersion. Its analytic locus is the open sub-v-sheaf X^an = X ∖ Z^⋄, and it carries a continuous specialization map sp: |X^an|→|Z|.

Built on: Specializing v-sheaf; Reduction of a v-sheaf; Perfection of a scheme; Associated diamond.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondsAndVStacksPartII §D9.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacksPartII) (same).  
Needed by 1 paper (not checked):

- [Ian Gleason, João Lourenço, *Tubular neighborhoods of local models*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0028): as Prekimberlite (general)

### Pretentious distance

Also: Granville–Soundararajan distance; D(f,g;x).  
For arithmetic functions f,g with |f|,|g|≤1 (typically multiplicative) and x≥2, D(f,g;x)=(Σ_{p≤x}(1−Re(f(p)ḡ(p)))/p)^{1/2}, summed over primes. It satisfies the triangle inequality and is a pseudometric that sees only prime values; f is said to pretend to be g when D(f,g;x) stays bounded.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AnalyticNumberTheoryPartI §3.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartI) (same).  
Needed by 1 paper (not checked):

- [Miguel N. Walsh, *Stability under scaling in the local phases of multiplicative functions*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01343-y): as Pretentious distance (1-bounded multiplicative f,h with cutoff Y≥2)

### Primary Eisenstein integer

Also: element ≡ 1 (mod 3); normalised element; primary element of Z[ω].  
In Z[ω], ω a primitive cube root of unity, an element c prime to 3 is primary (in the convention used here) if c≡1 modulo 3Z[ω]. The six units are pairwise incongruent modulo 3 and represent (Z[ω]/3)^×, so every ideal prime to 3 has exactly one primary generator.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [QuasiRiemannHypothesis §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuasiRiemannHypothesis) (same); [ClassicalArithmeticCompletion §1.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower).  
Needed by 1 paper (not checked):

- [Alexander Dunn, Maksym Radziwiłł, *Bias in cubic Gauss sums: Patterson’s conjecture*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.3): as Primary Eisenstein integer (c≡1 (mod 3))

### Primary field extension

An extension of fields F/K is primary if K is separably algebraically closed in F: every element of F that is algebraic and separable over K belongs to K. Purely inseparable algebraic constants are permitted, so primary must not be replaced by regular over an imperfect base.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HeightsRationalPointsAndObstructions §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions).  
Status of the work: planned for a new roadmap: fields and their Galois cohomology: primary, purely transcendental and locally finite extensions, differential fields, essential dimension, and Kato's ramification of Galois cohomology classes.  
Needed by 1 paper (not checked):

- [Uwe Jannsen, *Hasse principles for higher-dimensional fields*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p01): as Primary field extension (general)

### Primitive CM type

A CM type Φ on a CM field E is primitive if it is not induced from a CM type on any proper CM subfield E₀⊊E. Induction from Φ₀ means that Φ consists exactly of the embeddings E→C whose restriction to E₀ lies in Φ₀.

Built on: CM type.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraVarieties §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same).  
Needed by 1 paper (not checked):

- [Jacob Tsimerman, *The André-Oort conjecture for A_g*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p02): as Primitive CM type (CM fields of degree 2g)

### Primitive Dirichlet character

Also: Primitive character; Conductor of a Dirichlet character.  
A Dirichlet character modulo g, i.e. a homomorphism (A/gA)^×→C^× for A=Z or F_q[T] extended by zero to non-units, is primitive if it does not factor through the reduction map to (A/hA)^× for any proper divisor h of g (taken monic over F_q[T]). Its conductor is the smallest such modulus through which it factors, and χ is primitive iff its conductor is g.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RiemannHypothesisStatementsAndConsequences §10.3 The bundled primitive Dirichlet character](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/RiemannHypothesisStatementsAndConsequences).  
Status of the work: planned for PolynomialsOverFiniteFields, after §1.2.  
Needed by 1 paper (not checked):

- [Will Sawin, *Square-root cancellation for sums of factorization functions over squarefree progressions in $\mathbb{F}_q[t]$*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a3): as Primitive character (characters modulo a polynomial g in F_q[t]; monic proper divisors)

### Primitive local density polynomial

For fixed lattices L,M and a hyperbolic plane H, the primitive density polynomial Pden(M,L,X) is the polynomial whose value at X=q^(-2k) is the local representation density into M orthogonal H^k with the count restricted to primitive representations. Use the same dimension factor q^(-d(2n(m+2k)-n^2)) and fractional-pairing congruence conventions as the unrestricted density, where n=rank L and m=rank M.

Built on: Primitive representation of a lattice; Local representation density; Hyperbolic hermitian lattice.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GeometryOfNumbersAndQuadraticArithmetic, after §3.2.  
Needed by 1 paper (not checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Primitive local density polynomial (primitive hermitian representations into M orthogonal H^k; X=q^(-2k))

### Primitive representation

A finite-dimensional representation is primitive in the induction sense if it is not isomorphic to a representation induced from any proper finite-index subgroup. For a profinite group and continuous representations, use proper open subgroups and continuous induction, so for an absolute Galois group these correspond to proper finite separable extensions.

Built on: Induced representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PotentialAutomorphyInfrastructurePartII §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialAutomorphyInfrastructurePartII) (same).  
Needed by 1 paper (not checked):

- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Primitive representation (residual Galois representation, excluding induction from a proper finite extension)

### Primitive representation of a lattice

A form-preserving map of lattices over a discrete valuation ring is primitive if its reduction modulo the maximal ideal is injective on the source residue vector space. For an actual map between finite free lattices this says that the image is a direct summand, equivalently that the cokernel is torsion-free; the same full-residue-rank condition defines primitive congruence representations.

Built on: Hermitian representation scheme.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings). Places: [GeometryOfNumbersAndQuadraticArithmetic §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (same); [HermitianFormsAndLattices §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (same).  
Status of the work: defined in GeometryOfNumbersAndQuadraticArithmetic §3.2.  
Needed by 1 paper (not checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Primitive representation (hermitian isometry modulo a uniformizer power or between actual lattices)

### Principal bundle

Also: G-torsor.  
A principal G-bundle over X is a sheaf P with a right G-action that is locally isomorphic to G_X with its right translation action for a specified topology, here the fppf topology. Equivalently P→X is locally inhabited and P×G→P×_X P, (p,g)↦(p,pg), is an isomorphism; representability is imposed or follows in the group-scheme situations used here.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 1 paper (not checked):

- [Gebhard Böckle, Michael Harris, Chandrashekhar Khare, Jack A. Thorne, *Ĝ-local systems on smooth projective curves are potentially automorphic*, Acta Mathematica (2019)](https://www.maths.cam.ac.uk/person/jat58?page=2): as Principal bundle (general)

### Prismatic crystal in perfect complexes

A prismatic crystal in perfect complexes on X is a homotopy-coherent family E_A of perfect A-complexes indexed by prisms (A,I) over X, with compatible equivalences E_A tensor_A^L B to E_B for every prism morphism. An F-crystal additionally has a compatible equivalence Phi*E[1/I] to E[1/I], with the prescribed completion convention when used.

Built on: Absolute prismatic site; Perfect complex; Derived tensor product; Inversion of an invertible ideal.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PrismaticCohomologyPartIII §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartIII) (same); [PrismaticCohomologyPartIII §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartIII) (same).  
Needed by 1 paper (not checked):

- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Prismatic crystal in perfect complexes (integral perfect prismatic complexes and Frobenius isomorphisms after inversion of the prism ideal)

### Pro-finite étale morphism

Also: Pro-finite-étale morphism; Profinite étale cover.  
A morphism X→Y of schemes is pro-finite étale if X is isomorphic over Y to the limit of a cofiltered inverse system of finite étale Y-schemes, equivalently X is the relative spectrum of a filtered colimit of finite étale O_Y-algebras. It is stronger than being pro-étale (limits of arbitrary étale maps) or weakly étale; the analogue for adic spaces is used in the pro-étale site.

Built on: Pro-étale site.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AdicEtaleGeometry §A1.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §0.13.  
Needed by 1 paper (not checked):

- [Tongmu He, *Perfectoidness via Sen theory and applications to Shimura varieties*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1060): as Pro-finite étale morphism (general (schemes))

### Pro-Kummer-étale site

Also: X_prokét; Pro-Kummer-étale torsor.  
For a locally Noetherian fs log adic space X, the pro-Kummer-étale site X_prokét has as objects pro-systems lim U_i in X_két whose transition maps are eventually finite Kummer étale surjective (over a Kummer étale U_0→X), with coverings defined as in Scholze's pro-étale site, and ν:X_prokét→X_két is the projection. For trivial log structure it is the pro-étale site; a pro-Kummer-étale G-torsor for a profinite group G is an inverse limit of finite Kummer étale Galois covers with groups the finite quotients of G.

Built on: Kummer étale site; Pro-étale site; Pro-object.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HodgeTateAndCanonicalSubgroups §6.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (same); [HodgeTateAndCanonicalSubgroups §6.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (same); [HodgeTateAndCanonicalSubgroups §6.25](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (same); [AutomorphicBundles §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicBundles) (narrower).  
Needed by 1 paper (not checked):

- [Juan Rodríguez Camargo, *Locally analytic completed cohomology*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1077): as Pro-Kummer-etale site (general, with pro-Kummer-étale torsors)

### Pro-object

A pro-object of a category C is a small cofiltered diagram X:I→C. Morphisms from (X_i) to (Y_j) are given by lim_j colim_i Hom_C(X_i,Y_j), so a pro-object is not simply its inverse limit in C. The resulting category is denoted Pro(C).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicSpacesPartII §R0.19.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (same).  
Needed by 1 paper (not checked):

- [Alexander Schmidt, Jakob Stix, *Anabelian geometry with étale homotopy types*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p05): as Pro-object (pro-simplicial sets)

### Pro-étale fundamental group

For a connected locally topologically Noetherian scheme X with geometric point x, the pro-étale fundamental group is the automorphism group of the fiber functor on geometric coverings of X, with the topology generated by stabilizers of fiber elements. Geometric coverings are étale morphisms satisfying the valuative criterion of properness without a finite-type requirement; the resulting Noohi group need not be profinite.

Built on: Étale fundamental group; Pro-étale site.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [InverseGaloisAndArithmeticFundamentalGroups §IG.0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (same).  
Needed by 1 paper (not checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Pro-étale fundamental group (possibly nonnormal Newton strata and noncompact images in J_b(Q_p))

### Pro-étale vector bundle

A pro-etale vector bundle on an analytic space X is a finite locally free module over its completed analytic structure sheaf on X_proet. Morphisms are linear maps over that completed sheaf, and tensor products, duals and exactness are those in the corresponding category of sheaf modules.

Built on: Completed analytic structure sheaf; Pro-étale site.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [DiamondsAndVStacks §D2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower).  
Status of the work: planned for DiamondsAndVStacks, after §D2.9.  
Needed by 1 paper (not checked):

- [Ben Heuer, *A p-adic Simpson correspondence for smooth proper rigid varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Pro-étale vector bundle (finite locally free O-hat_X-module)

### Projective fan

Also: Projective cone decomposition.  
A rational polyhedral fan is projective relative to its support if it admits a rational strictly convex piecewise-linear support function whose domains of linearity are its cones. In arithmetic toroidal constructions the functions and decompositions must also satisfy the prescribed group invariance and compatibility between cusps.

Built on: Rational polyhedral fan; Torus embedding.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraCompactifications §0.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications) (same).  
Needed by 1 paper (not checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Projective cone decomposition (arithmetic cusp-compatible decompositions)

### Projective space

For a scheme S, projective n-space P^n_S is Proj_S of the polynomial algebra O_S[x_0,...,x_n] with each variable in degree one. In the quotient convention it represents invertible quotients of O_S^(n+1), modulo isomorphism of the quotient line bundle.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §1.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (same); [AdicSpacesPartIII §F0.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (same); [FunctorOfPoints §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctorOfPoints) (narrower).  
Needed by 1 paper (not checked):

- [Brian Lawrence, Akshay Venkatesh, *Diophantine problems and p-adic period mappings*, Inventiones mathematicae 221 (2020)](https://arxiv.org/abs/1807.02721): as Projective space (projective space over number rings and fields)

### Proper smooth immersion

A smooth immersion is a smooth map whose differential is injective at every point. It is proper if the inverse image of every compact set is compact; for orbifolds the immersion condition is imposed in compatible local charts.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FourManifolds §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourManifolds); [YangMillsConnectionsAndCaloricGauge §10.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge).  
Status of the work: planned for Orbifolds, after §1.2.  
Needed by 1 paper (not checked):

- [Uri Bader, David Fisher, Nicholas Miller, Matthew Stover, *Arithmeticity, superrigidity, and totally geodesic submanifolds*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.4): as Proper map and smooth immersion (maps of manifolds and orbifolds)

### Properly immersed totally geodesic subspace

Also: Totally geodesic suborbifold.  
A properly immersed totally geodesic subspace of a hyperbolic orbifold is the image of a proper isometric immersion whose lift to universal covers is a totally geodesic embedding. Equivalently ambient geodesics initially tangent to the lifted subspace remain in it, or its second fundamental form vanishes.

Built on: Hyperbolic orbifold; Proper smooth immersion.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RealSemisimpleLieGroups §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Status of the work: planned for RealSemisimpleLieGroups, after §5.6.  
Needed by 1 paper (not checked):

- [Uri Bader, David Fisher, Nicholas Miller, Matthew Stover, *Arithmeticity, superrigidity, and totally geodesic submanifolds*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.4): as Properly immersed totally geodesic subspace (complete hyperbolic submanifolds and suborbifolds)

### Prüfer group

Also: Quasicyclic group; Z(ℓ^∞); Q_ℓ/Z_ℓ.  
For a prime ℓ, the Prüfer ℓ-group is Z(ℓ^∞)=Z[1/ℓ]/Z≅Q_ℓ/Z_ℓ≅colim_n Z/ℓ^n, the union of cyclic groups of order ℓ^n (abstractly isomorphic to μ_{ℓ^∞}). It is the unique indecomposable divisible ℓ-primary abelian group, every divisible ℓ-primary group of finite corank is a finite power of it, and it is the Pontryagin dual of Z_ℓ.

Built on: Pontryagin dual; Corank of a discrete module.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (narrower).  
Status of the work: planned for LocallyCompactAbelianGroups, after §3.2.  
Needed by 1 paper (not checked):

- [Alexander Smith, *The distribution of ℓ^{∞}-Selmer groups in degree ℓ twist families II*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1063): as Prüfer group (discrete group Q_ℓ/Z_ℓ; underlying groups of twistable modules are finite powers)

### Pseudo-Eisenstein series

A pseudo-Eisenstein series is obtained by summing a suitable rapidly decaying section induced from cuspidal data over P(F)\G(F). Equivalently one first Fourier-inverts a Paley–Wiener family along the split Levi directions and then performs this parabolic sum, with support and growth conditions ensuring the intended L² realization.

Built on: Cuspidal datum; Normalized parabolic induction; Paley–Wiener function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicSpectralTheory §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (same).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Pseudo-Eisenstein series (Paley–Wiener families of cuspidal inducing data)

### Pullback of a differential form

Also: Pullback of forms.  
For a smooth map f:X→Y of manifolds and a k-form ω on Y, f^*ω is the k-form (f^*ω)_x(v_1,…,v_k)=ω_(f(x))(df_x v_1,…,df_x v_k); for holomorphic f it preserves bidegree. For a holomorphic map of reduced complex spaces and forms given locally by ambient representatives, f^*ω is obtained by pulling back an ambient representative along a local lift of f, and is independent of the choices.

Built on: Differential form; Differential form of bidegree; Holomorphic map of complex analytic spaces.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SobolevMapsBetweenManifolds §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevMapsBetweenManifolds) (same).  
Needed by 1 paper (not checked):

- [Junyi Xie, Xinyi Yuan, *Partial heights, entire curves, and the geometric Bombieri-Lang conjecture*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n2): as Pullback of a differential form (holomorphic maps into singular spaces, including into the singular locus; forms with local ambient representatives)

### Pullback of a fundamental-group section

Also: Base change of a section; Specialization of a section.  
Given an exact extension 1→N→E→Q→1 of profinite groups, a section s, and a continuous map Q′→Q, its pullback is q′↦(q′,s(q′)) in E×_Q Q′, with s evaluated on the image of q′. When a geometric base-change or fiber theorem identifies this extension with a fundamental-group sequence, it defines the base-changed or specialized section, modulo kernel conjugacy.

Built on: Fundamental-group section.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GaloisSectionsPadicPeriodMaps §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaloisSectionsPadicPeriodMaps) (narrower); [AnabelianGeometryAndNonabelianChabauty §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnabelianGeometryAndNonabelianChabauty) (narrower).  
Status of the work: planned for AnabelianGeometryAndNonabelianChabauty, after §7.1.  
Needed by 1 paper (not checked):

- [Giulio Bresciani, *On the birational section conjecture with strong birationality assumptions*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-1): as Base change of a Galois section (extension of the ground field); Specialization of a fundamental-group section (pullback along a rational point of the base of a family)

### Pure compatible system

A compatible system is pure of weight w at its unramified places if every root α of Q_v is algebraic and satisfies |ι(α)|=q_v^(w/2) for every complex embedding ι. In the Hodge-symmetric convention used here its labelled weights also satisfy H_{cτ}={w−h:h∈H_τ}, with multiplicities, for every complex conjugation c.

Built on: Compatible system of Galois representations.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PotentialModularityAndCompatibleSystems §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialModularityAndCompatibleSystems) (same).  
Needed by 1 paper (not checked):

- [George Boxer, Frank Calegari, Toby Gee, James Newton and Jack A. Thorne, *The Ramanujan and Sato–Tate Conjectures for Bianchi modular forms*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Pure compatible system (general)

### Pure dual t-motive

For a nonzero dual t-motive M over L, extend scalars to L((1/t)) and extend sigma semilinearly. It is pure if a full L[[1/t]]-lattice Lambda in that space satisfies t^u Lambda=sigma^v Lambda for integers u and v with v>0; in the effective positive-dimensional case considered here u>0. With inverse Frobenius sigma, the weight is w(M)=-u/v, equal in this t-finite effective case to -rank_{L[sigma]}(M)/rank_{L[t]}(M).

Built on: Dual Anderson motive.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DrinfeldModulesAndTModulesPartII.  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Pure dual t-motive (effective dual t-motives, with negative weight convention)

### Pure Frobenius module

Also: Isoclinic Frobenius module.  
For a phi^a-module over a Robba-type period ring, purity of slope c/d, where d is a positive multiple of a, means that an appropriate bounded integral model has a finite locally free lattice on which p^c Phi^(d/a) has invertible linearization. In a family, purity at a point requires such a model after a rational localization containing the point, and purity means this at every point; slope zero is the etale case and a rank-zero fiber is pure of every slope.

Built on: Frobenius module; Robba ring; Completed residue field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VectorBundlesAndIsocrystals §Pure models and purity loci](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (same); [PadicDifferentialEquationsAndRigidCohomology §RD.1.36](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Kiran S. Kedlaya and Ruochuan Liu, *Relative p-adic Hodge theory: foundations*, Astérisque 371 (2015)](https://arxiv.org/abs/1301.0792): as Pure Frobenius module (relative extended Robba phi^a-module; local pure models at every point)

### Pure inner twist

Also: Pure inner form.  
A pure inner twist of G over k is an inner twist psi:G_ksep to H_ksep together with a cocycle z in Z^1(k,G) such that psi^(-1) sigma(psi)=Int(z_sigma). Equivalently a G-torsor T determines the pure inner form Aut_G(T), obtained by twisting G under conjugation; retaining the torsor or cocycle is extra data beyond the inner form alone.

Built on: Inner form; Principal G-bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BunGAndNewtonStrata §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata) (wider).  
Needed by 1 paper (not checked):

- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Pure inner form (locally trivial torsors and adelic identifications)

### Pure motive for absolute Hodge cycles

Also: Absolute Hodge motive.  
A pure motive for absolute Hodge cycles is an object of the additive idempotent-complete tensor category generated by smooth projective varieties with absolute Hodge correspondences, with Tate objects inverted. It can be represented by a variety, an idempotent correspondence and a Tate twist, with coefficients extended to a specified field and the associated Betti and de Rham realizations.

Built on: Absolute Hodge cycle; Algebraic de Rham cohomology; Tate twist of a realization.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PerfectoidShimuraVarieties §6.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidShimuraVarieties).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §1.7.  
Needed by 1 paper (not checked):

- [Guido Kings, Johannes Sprang, *Eisenstein–Kronecker classes, integrality of critical values of Hecke L-functions and p-adic interpolation*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.1): as Pure motive for absolute Hodge cycles (coefficient-field motives from CM abelian varieties)

### Pure stratum

A stratum [A,n,r,beta] in End_F(V) consists of a hereditary order A with radical P, integers n>r≥0, and beta in P^(-n); two strata with the same A,n,r are equivalent if their beta terms differ by P^(-r). It is pure if E=F[beta] is a field, E^× normalizes A and the A-valuation of beta is exactly -n.

Built on: Hereditary order.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SmoothRepresentationsOfLocalGroups, after §SR.5.2.  
Needed by 1 paper (not checked):

- [Colin J. Bushnell and Guy Henniart, *Higher ramification and the local Langlands correspondence*, Annals of Mathematics 185 (2017), no. 3](https://annals.math.princeton.edu/2017/185-3/p05): as Pure stratum (Bushnell–Kutzko strata in split matrix algebras)

### Pure Weil representation

Fix a local field with residue cardinality q and geometric Frobenius, and a finite-dimensional Weil representation with finite inertia image over an algebraically closed characteristic-zero coefficient field. It is pure of weight w if its Frobenius eigenvalues are algebraic numbers whose every complex embedding has absolute value q^(w/2), without requiring algebraic integrality unless stated. A group-valued Weil parameter is pure relative to a specified algebraic representation when its composition has this property.

Built on: Weil number; Local Weil group; Algebraic representation; Local Langlands parameter.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticGaloisRepresentations §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (wider); [DeligneWeightsAndPurityPartII §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurityPartII) (wider).  
Needed by 1 paper (not checked):

- [Wee Teck Gan, Michael Harris, Will Sawin, Raphaël Beuzart-Plessis, *Local parameters of supercuspidal representations*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Pure Weil parameter (purity of a group-valued Weil parameter tested in a specified faithful algebraic representation)

### Pure Weil–Deligne representation

Also: Weil–Deligne purity.  
A Weil–Deligne representation (r,N) is pure of weight w if it has an exhaustive separated r-stable filtration W whose gr_i has algebraic geometric-Frobenius eigenvalues of complex absolute value q^(i/2) under every embedding, N lowers W by two, and N^j:gr_(w+j)→gr_(w−j) is an isomorphism for all j≥0. Purity of a local Galois representation means purity of its associated parameter, and all-place purity of a strictly compatible system uses these local conditions at every finite place.

Built on: Weil–Deligne representation; Weil–Deligne representation associated to a Galois representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticGaloisRepresentations §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (same); [GlobalShtukasAndFunctionFieldLanglandsPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglandsPartII) (narrower); [PotentialModularityAndCompatibleSystems §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialModularityAndCompatibleSystems) (narrower).  
Needed by 1 paper (not checked):

- [George Boxer, Frank Calegari, Toby Gee, Vincent Pilloni, *Abelian surfaces over totally real fields are potentially modular*, arXiv:1812.09269](https://arxiv.org/abs/1812.09269): as Purity (general)

### Pythagoras number

The Pythagoras number p(F) of a field F is the least nonnegative integer m such that every element that is a sum of finitely many squares in F is a sum of at most m squares. If no such bound exists it is infinity; for a nonzero field any finite value is at least one, and zero summands make the at-most and exactly-m conventions equivalent.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [PositivstellensatzAndHilbertSeventeenth §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositivstellensatzAndHilbertSeventeenth) (wider).  
Status of the work: defined in PositivstellensatzAndHilbertSeventeenth §5.1.  
Needed by 1 paper (not checked):

- [Uwe Jannsen, *Hasse principles for higher-dimensional fields*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p01): as Pythagoras number (general)

### q-adic digit expansion

Also: Base-q expansion of a p-adic integer.  
For a prime p and q=p^e with e>=1, the base-q digits of y in Z_p are the integers y_i in {0,...,q-1} characterized by y=sum_{i>=0} y_i q^i in the p-adic topology. Equivalently, for every n the partial sum through i=n-1 is the unique integer in [0,q^n) congruent to y modulo q^n; these are ordinary integer digits, not Teichmuller representatives.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ClassicalArithmeticCompletion §2.6 The p-adic digit expansion](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower).  
Status of the work: planned for ClassicalArithmeticCompletion, after §2.6.  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as q-adic digit expansion (q=p^e, including e>1)

### Q-curve

A Q-curve is an elliptic curve over Qbar isogenous over Qbar to each of its conjugates under Gal(Qbar/Q). A model over a number field is completely defined over that field when the relevant conjugacy isogenies can be chosen over it, a stronger requirement than being a Q-curve.

Built on: Isogeny of abelian schemes; Abelian scheme with complex multiplication.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EllipticCurveModularityPartIIGL2TypeAbelianVarieties §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurveModularityPartIIGL2TypeAbelianVarieties) (same); [InertAnticyclotomicCMMainConjecture §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InertAnticyclotomicCMMainConjecture) (narrower).  
Needed by 1 paper (not checked):

- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as Q-curve (Gross CM Q-curve over H with norm-descending Hecke character)

### q-de Rham complex

Also: q-differential complex.  
For a framed algebra with coordinates T_i and q near one, let γ_i scale T_i by q and fix the other coordinates, and set ∇_{q,i}=(γ_i−1)/((q−1)T_i). The q-de Rham complex is the completed cohomological Koszul complex of these commuting q-derivatives, with the symbols dT_i; at q=1 it recovers the ordinary de Rham complex.

Built on: Adically completely smooth algebra; Kähler differential.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PrismaticCohomologyPartII §5.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (same).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as q-de Rham complex (p-completely étale coordinate framings)

### q-Pochhammer symbol

Also: q-shifted factorial.  
For n≥0 the q-Pochhammer symbol is (a;q)_n=product_(j=0)^(n−1)(1−aq^j), with empty product one. The infinite symbol is the convergent product when |q|<1, or formally the unique element of 1+a Q(q)[[a]] whose logarithm is −sum_(r≥1)a^r/(r(1−q^r)); these are distinct interpretations with compatible expansions.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [HabiroCyclotomicCompletions §1.1 Elementary q-calculus and its consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HabiroCyclotomicCompletions) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §4.3 Oppenheim and Duke](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Status of the work: defined in HabiroCyclotomicCompletions §1.1.  
Needed by 1 paper (not checked):

- [Stavros Garoufalidis, Peter Scholze, Campbell Wheeler and Don Zagier, *The Habiro ring of a number field*, arXiv:2412.04241](https://arxiv.org/abs/2412.04241): as q-Pochhammer symbol (general)

### Quadratic étale algebra

Also: Étale quadratic algebra; Quadratic étale extension; Degree-2 étale algebra with involution.  
A quadratic étale algebra over a field F_0 is a finite étale F_0-algebra F of dimension 2: either a separable quadratic field extension (over a local field, unramified or ramified) or the split algebra F_0×F_0. It carries a unique nontrivial F_0-automorphism σ, with trace and norm; over a local or global field its ring of integers O_F is the integral closure of O_{F_0}.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HermitianFormsAndLattices §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (same).  
Needed by 1 paper (not checked):

- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Quadratic etale algebra over a local field (non-archimedean local F_0: inert, ramified (odd residue characteristic) or split)

### Quantitative van der Corput function

Also: Van der Corput constant; γ_H(N).  
For a set H of positive integers and N≥1, consider the real cosine polynomials T(x)=a_0+Σ_{h∈H,h≤N}a_h cos(2πhx) with T≥0 on R and T(0)=1; γ_H(N) is the infimum of their constant terms a_0. It lies in [0,1], is nonincreasing in N, and H is a van der Corput set exactly when γ_H(N)→0.

Built on: Shifted prime.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ProbabilisticAndMetricNumberTheory, after §2.5.  
Needed by 1 paper (not checked):

- [Ben Green, *On Sárközy’s theorem for shifted primes*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1036): as Van der Corput extremal function (H = shifted primes p−1, p≤N)

### Quasi-canonical lifting cycle

Also: Z(M♭)°; Primitive horizontal cycle.  
On a unitary Rapoport–Zink space N of signature (n−1,1), for an integral O_F-lattice M♭ of rank n−1 in the space of special quasi-homomorphisms with type t(M♭)≤1, the quasi-canonical lifting cycle Z(M♭)° is the closed formal subscheme isomorphic to Spf O_{breve E_s} (s determined by the valuation of M♭; two copies when F/Q_p is ramified) over which the universal p-divisible group is X_0^{n−2}×(X_s⊗O_F), X_s the level-s quasi-canonical lift. The flat part of Z(L♭) is the union of Z(M♭)° over integral M♭⊇L♭ with t(M♭)≤1.

Built on: Quasi-canonical lift; Kudla–Rapoport cycle; Rapoport–Zink space; Fundamental invariant of a hermitian lattice; Flat part; Space of special quasi-homomorphisms.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GrossZagierAndArithmeticHeightsPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeightsPartII) (narrower); [GrossZagierAndArithmeticHeightsPartII §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeightsPartII) (narrower).  
Status of the work: planned for GrossZagierAndArithmeticHeightsPartII, after §5.6.  
Needed by 1 paper (not checked):

- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Quasi-canonical lifting cycle (exotic smooth unitary RZ space, s=val'(M♭))

### Quasi-nilpotent connection

Also: Topologically quasi-nilpotent connection.  
An integrable connection on a module over a smooth scheme over a p-nilpotent base is quasi-nilpotent if, in local étale coordinates, every local section is killed by all sufficiently high total-order products of the coordinate covariant derivatives. Over a p-adically complete formal base, topological quasi-nilpotence means this condition holds modulo every power of p on a separated complete module.

Built on: Integrable connection; Adic formal scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CrystallineCohomology §CR.1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (same).  
Needed by 1 paper (not checked):

- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as Quasi-nilpotent connection (smooth W_n(k)-lifts and their p-adic formal limits)

### Quasi-period of an Anderson module

Also: Anderson quasi-period.  
For an abelian t-module E in generic characteristic, a biderivation delta:A to Hom_{F_q}(E,G_a) with zero differential satisfies delta_{ab}=iota(a)delta_b+delta_a composed with E_b. Its normalized quasi-periodic function F_delta is the entire F_q-linear function with zero linear term satisfying F_delta(dE_a z)=iota(a)F_delta(z)+delta_a(exp_E(z)); the quasi-periods are its values F_delta(lambda) on lambda in Lambda_E. Modulo strictly inner biderivations this yields the de Rham–period pairing, and over an algebraic coefficient field the quasi-period space is the span of these values over that field.

Built on: Abelian Anderson module; Anderson exponential; Period lattice of an Anderson module; Period pairing.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DrinfeldModulesAndTModulesPartII.  
Needed by 1 paper (not checked):

- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Quasi-period (abelian t-modules over bar k; bar k-span of all de Rham–period values)

### Quasi-smooth morphism

Also: Quasi-smooth derived morphism; Derived lci morphism.  
A morphism f:X→Y of derived stacks, locally of finite presentation, is quasi-smooth if its relative cotangent complex L_{X/Y} is perfect of Tor-amplitude [−1,0] in cohomological indexing for derived schemes or Deligne–Mumford-type morphisms ([−1,1] for derived Artin stacks). Equivalently, locally X is the derived zero locus of a section of a vector bundle on a smooth Y-scheme. Its virtual dimension is the rank of L_{X/Y}.

Built on: Derived algebraic stack; Cotangent complex; Perfect complex; Morphism locally of finite presentation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic curves and their moduli: quasi-smooth derived stacks, compactified Jacobians and double ramification, stable quasimaps, Severi varieties and tropical plane curves, the prime form and real algebraic curves.  
Needed by 1 paper (not checked):

- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Quasi-smooth morphism (derived Deligne–Mumford special cycles, amplitude [−1,0])

### Quasicoherent cohomological dimension

The quasicoherent cohomological dimension of a scheme or stack X is the least d such that H^q(X,F)=0 for every quasicoherent sheaf F in degree zero and all q>d, or infinity if no such d exists. Relative dimension is defined similarly using higher direct images; the coefficient category is essential to the definition.

Built on: Quasicoherent sheaf; Hypercohomology.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SchemeAndStackFoundations §1.22a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §1.22a.  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Cohomological dimension (vanishing for all degree-zero quasicoherent sheaves on a stack)

### Quaternionic Shimura curve

Let F be totally real, let B/F be a quaternion algebra split at exactly one real place tau, and let U be a compact open subgroup of B_f^times. The quaternionic Shimura curve at level U is the canonical model over the reflex field F of B^times backslash ((C minus R) times B_f^times/U), using the split real place tau and the usual compactification when cusps occur; finite stabilizers are retained as stack data when required. For totally definite incoherent quaternion data, its tau-complex fiber is given by the coherent algebra B(tau) obtained by changing the invariant at tau alone, and the levels form a tower with right finite-adelic action.

Built on: Quaternion algebra with maximal order; Incoherent quaternion algebra; Canonical model of a Shimura variety.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings). Places: [HilbertModularVarietiesAndShimuraCurves §R18.1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (same); [HilbertModularVarietiesAndShimuraCurves §R18.1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (same).  
Status of the work: defined in HilbertModularVarietiesAndShimuraCurves §R18.1.3.  
Needed by 1 paper (not checked):

- [Xinyi Yuan, Shou-Wu Zhang, *On the averaged Colmez conjecture*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p04): as Quaternionic Shimura curve (tower associated with totally definite incoherent quaternion data)

### Quillen plus construction

Also: Plus construction.  
For a connected pointed CW complex X and a perfect normal subgroup P of pi_1(X), the plus construction is a map X→X_P^+ inducing the quotient pi_1(X)/P on fundamental groups and an isomorphism on homology with every local coefficient system pulled back from X_P^+. It is characterized up to homotopy under X by these properties, and can be constructed by adjoining two- and three-cells.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableHomotopyKTheory §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (wider); [StableHomotopyKTheory §3.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (same).  
Needed by 1 paper (not checked):

- [Stavros Garoufalidis, Peter Scholze, Campbell Wheeler and Don Zagier, *The Habiro ring of a number field*, arXiv:2412.04241](https://arxiv.org/abs/2412.04241): as Quillen plus construction (general)

### Quotient v-sheaf

Also: Diamond quotient.  
For a group v-sheaf H acting on a v-sheaf X, the quotient v-sheaf X/H is the v-sheafification of the presheaf of orbit sets S mapping to X(S)/H(S). A continuous locally profinite group action is interpreted through its associated group sheaf, and the quotient is called a diamond quotient when representable by a diamond; it is distinct from the quotient stack which remembers stabilizers.

Built on: v-stack; Diamond.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondsAndVStacks §D0.26](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (wider); [DiamondsAndVStacks §D4.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (same); [PerfectoidTowers §P8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidTowers) (narrower).  
Needed by 1 paper (not checked):

- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Diamond quotient (diamond quotient by a locally profinite group, including semilinear level actions)

### Radical filtration

Also: Descending Loewy filtration; Cosocle filtration.  
For a finite-length module M, define rad^0(M)=M and rad^(i+1)(M)=rad(rad^i(M)). Its radical or descending Loewy filtration has successive layers rad^i(M)/rad^(i+1)(M), with the cosocle as layer zero.

Built on: Socle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModpRepresentationsOfGL2OverLocalFields §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModpRepresentationsOfGL2OverLocalFields) (same).  
Needed by 1 paper (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Radical filtration (general)

### Random Euler product

Also: Random multiplicative zeta function; Euler-product measure μ_ep.  
For a random multiplicative function f (for instance Steinhaus), the random Euler product is L_f(s)=∏_p(1−f(p)p^{−s})^{−1}=Σ_n f(n)n^{−s}, a random Dirichlet series; over F_q[t] it is L_ξ(z)=∏_π(1−ξ(π)z^{deg π})^{−1}=Σ_{f monic}ξ(f)z^{deg f}, a random formal power series whose coefficients are finite sums. Its law on a space of Dirichlet or (normalized) power series models the distribution of families of L-functions.

Built on: Steinhaus random multiplicative function.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ProbabilisticAndMetricNumberTheory, after §5.3.  
Needed by 1 paper (not checked):

- [Will Sawin, *A refined random matrix model for function field L-functions*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0049): as Random Euler product (formal power series over F_q[t] and its law μ_ep on the normalized series space)

### Rank of a coherent sheaf

The rank of a coherent sheaf on an integral scheme is the dimension of its generic stalk over the function field. On a reducible scheme one specifies ranks at each generic point, while torsion-freeness on an integral scheme means that its sections inject locally into the generic stalk.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchemeKTheoryOperationsPartII §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperationsPartII); [GlobalShtukasAndFunctionFieldLanglands §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands).  
Status of the work: planned for SchemeAndStackFoundations, after §0.6.  
Needed by 1 paper (not checked):

- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Rank of a coherent sheaf (torsion-free sheaves on integral smooth surfaces)

### Rank over an Ore domain

Also: Skew-field rank; Ore rank.  
Let A be a domain satisfying the Ore hypotheses that give a division ring of fractions D. The rank of a left A-module M is dim_D(D⊗_A M), and for right modules one instead uses dim_D(M⊗_A D) on the right; these need not be commutative tensor products.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [NoncommutativeAndEquivariantIwasawa §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncommutativeAndEquivariantIwasawa) (narrower); [ArithmeticLocallySymmetricSpacesPartII §From TauCetiRoadmap.NoncommutativeAndEquivariantIwasawa](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpacesPartII) (narrower); [CompletedCohomologyPartII §F.5 Leading rank in a regular congruence filtration](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompletedCohomologyPartII) (narrower).  
Status of the work: defined in NoncommutativeAndEquivariantIwasawa §1.15.  
Needed by 1 paper (not checked):

- [Weibo Fu, *Sharp bounds for multiplicities of Bianchi modular forms*, Annals of Mathematics 200 (2024), no. 1](https://annals.math.princeton.edu/2024/200-1/p03): as Skew-field rank (finitely generated left modules over noetherian Iwasawa domains)

### Rank-one (φ,Γ)-module

A rank-one (φ,Γ)-module is a (φ,Γ)-module whose underlying projective module has rank one. In the cyclotomic Robba theory the character module R_{A,K}(δ) is attached to a continuous character δ:K×→A× using local reciprocity, normalized here to send a uniformizer to geometric Frobenius; for K=Q_p its standard generator satisfies φ(e)=δ(p)e and γ(e)=δ(epsilon(γ))e.

Built on: (φ,Γ)-module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PhiGammaModulesAndIwasawaCohomology §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PhiGammaModulesAndIwasawaCohomology) (same); [PhiGammaModulesAndIwasawaCohomology §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PhiGammaModulesAndIwasawaCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Rank-one (phi,Gamma)-module (character δ:K×→A×; geometric-Frobenius reciprocity convention)

### Rankin–Cohen bracket

For sufficiently differentiable weight-k and weight-l modular functions f,g, the jth Rankin–Cohen bracket in the convention used here is sum_{s=0}^j (−1)^s binom(k+j−1,s)binom(l+j−1,j−s) D^{j−s}f⊗D^s g, where D=(2πi)^{−1}∂_τ. It has weight k+l+2j, is holomorphic when the inputs are holomorphic, and uses multiplication instead of tensor product for scalar coefficients.

Built on: Vector-valued modular form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for QSeriesPartitionsAndMockModularForms, after §8.2.  
Needed by 1 paper (not checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Rankin–Cohen bracket (representation-valued forms with tensor-product coefficients)

### Rational boundary component

Also: Rational boundary component of the Siegel space.  
For Λ=Z^(2g) with its standard symplectic pairing, the rational boundary components of the Siegel upper half-space correspond to Q-subspaces η⊂Λ_Q with η^⊥⊂η, equivalently to isotropic subspaces η^⊥; the associated quotient lattice is X_η=Λ/(Λ∩η). Components of all ranks are included and Sp(2g,Q) permutes them.

Built on: Hermitian symmetric domain.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ShimuraVarieties §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (wider).  
Status of the work: planned for ShimuraVarieties, after §2.1.  
Needed by 1 paper (not checked):

- [Ana María Botero, José Ignacio Burgos Gil, David Holmes, Robin de Jong, *Rings of Siegel–Jacobi forms of bounded relative index are not finitely generated*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0059): as Rational boundary component (coisotropic η⊂Q^(2g) with quotient lattice X_η, all ranks)

### Rational cohomology of an algebraic group

Also: Algebraic group cohomology.  
For an affine group scheme G over a field and a rational G-module M, its rational cohomology H^i(G,M) is the ith right derived functor of invariants in the abelian category of O(G)-comodules. Equivalently it is the cohomology of the corresponding quasicoherent sheaf on BG; it uses algebraic coactions, not the discrete group of field-valued points.

Built on: Algebraic representation; Quotient stack; Hypercohomology.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroups §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (wider).  
Needed by 1 paper (not checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Algebraic group cohomology (rational modules of reductive algebraic groups)

### Rational curve

A rational curve over a field k is an integral curve whose function field is k-isomorphic to k(t), equivalently a curve k-birational to P¹. Geometric rationality means this property after algebraic closure; for a proper curve over an algebraically closed field its normalization is then P¹.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GeometricFreyMazur §10.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricFreyMazur); [AlgebraicCurves §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicCurves); [CrystallineCohomologyPartII §6.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomologyPartII).  
Status of the work: planned for AlgebraicCurves, after §5.2.  
Needed by 1 paper (not checked):

- [Ananth N. Shankar, Arul Shankar, Yunqing Tang, Salim Tayou, *Exceptional jumps of Picard ranks of reductions of K3 surfaces over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Rational curve (integral closed curves on a projective variety over an algebraically closed field)

### Rational endomorphism algebra

Also: Endomorphism algebra up to isogeny.  
For an abelian variety A over k, its rational endomorphism algebra is End_k^0(A)=End_k(A)⊗Z Q. Addition comes from the commutative group law on A and multiplication is composition, with the identity endomorphism as unit. This is the endomorphism algebra in the k-isogeny category; extending the ground field can enlarge it.

Built on: Abelian scheme; Quasi-isogeny.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AbelianSchemesAndArithmeticModuli §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (same); [EllipticCurveModularityPartIIGL2TypeAbelianVarieties §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EllipticCurveModularityPartIIGL2TypeAbelianVarieties) (same); [SatoTateGroups §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SatoTateGroups) (same).  
Needed by 1 paper (not checked):

- [Michael Lipnowski and Jacob Tsimerman, *How large is A_g(F_q)?*, Duke Mathematical Journal (2018)](https://www.math.toronto.edu/jacobt/): as Rational endomorphism algebra (End_k(A)⊗Z Q, with a CM-field condition on simple factors)

### Rational equivalence of algebraic cycles

Also: Rational equivalence.  
Two k-dimensional algebraic cycles on a locally Noetherian scheme are rationally equivalent when their difference is a finite sum of pushforwards of principal divisors div_W(f), where W is an integral closed subscheme of dimension k+1 and f is a nonzero rational function on W. The quotient by this relation is the Chow group; on Deligne–Mumford stacks the same construction uses the stack divisor and pushforward theory, with rational coefficients when stabilizer denominators occur. With proper support, take the relation inside proper closed supports, equivalently in the direct limit over those supports.

Built on: Algebraic cycle; Proper pushforward of algebraic cycles; Deligne–Mumford stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [VirtualFundamentalClassPartII §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (narrower); [VirtualFundamentalClass §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower).  
Status of the work: planned for VirtualFundamentalClassPartII, after §2.2.  
Needed by 1 paper (not checked):

- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Rational equivalence (Rational cycles on Deligne–Mumford stacks, with rational equivalences preserving proper support)
