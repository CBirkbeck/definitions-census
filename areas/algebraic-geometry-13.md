# Algebraic geometry: definitions 1201 to 1300 of 1332

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Symmetric tensor object

Also: Symmetric object.  
An object T in a symmetric monoidal infinity-category is symmetric in the stabilization convention if the cyclic permutation of the three tensor factors of T⊗T⊗T is homotopic to the identity. This is an extra property of T and does not assert that every permutation on every tensor power acts trivially.

Built on: Symmetric monoidal infinity-category.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [EnhancedDerivedSheaves §E5:presentability.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower); [MotivesAndAlgebraicCycles §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Symmetric tensor object (general)

### Symplectic frame bundle

Also: Principal Sp(2d)-frame bundle.  
For a symplectic 2d-manifold (M,ω), the principal Sp(2d,R)-bundle whose fibre over x is the set of linear symplectic isomorphisms (R^{2d},ω_0)→(T_xM,ω_x), with Sp(2d,R) acting by precomposition.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SmoothBundlesConnections §B2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections).  
Status of the work: planned for SmoothBundlesConnections, after §B2.5.  
Needed by 1 paper (not checked):

- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Symplectic frame bundle (general)

### Symplectic homology

Also: SH_*(W); Floer homology of a Liouville domain; symplectic cohomology.  
For a Liouville domain W with completion Ŵ, symplectic homology SH_*(W) is the direct limit, along continuation maps, of the Hamiltonian Floer homologies HF_*(H) of Hamiltonians on Ŵ that are linear at infinity with slopes tending to +∞ (avoiding the action spectrum of ∂W). With field coefficients it is graded by Conley–Zehnder indices of 1-periodic orbits: Z-graded when c_1(TW)=0 and Q-graded when c_1^Q(TW)=0, after choosing a trivialisation of (a power of) det_C TW; the cohomological version (symplectic cohomology) reverses the grading.

Built on: Liouville domain; Conley–Zehnder index; Chern class.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [DGFloer §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer) (narrower).  
Needed by 1 paper (not checked):

- [Chi Li, Zhengyi Zhou, *Kähler compactification of \(\mathbb{C}^{n}\) and Reeb dynamics*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01377-2): as Symplectic homology (rational coefficients, Q-graded when c_1^Q(W)=0)

### Symplectic parallel transport

Also: Symplectic monodromy.  
For a fiberwise symplectic form ω on a submersion p:M→B, every vector field on B has a unique horizontal lift (ω-orthogonal to the vertical bundle); parallel transport along a path is the flow of the lift of its velocity, which where defined gives symplectomorphisms between fibres, and around a loop gives the symplectic monodromy.

Built on: Fiberwise symplectic form.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SymplecticGeometry, after §S0.  
Needed by 1 paper (not checked):

- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Symplectic parallel transport (general; monodromy over a circle)

### Symplectic reduction

Also: Marsden–Weinstein quotient; symplectic quotient; Hamiltonian reduction.  
For a Hamiltonian action of a compact Lie group K on a symplectic manifold (M,ω) with moment map μ:M→k^*, and a coadjoint-fixed value η that is regular for μ and at which K acts freely on μ^{-1}(η), the reduced space μ^{-1}(η)/K is a smooth manifold carrying a unique symplectic form whose pullback to μ^{-1}(η) is the restriction of ω. With locally free actions the quotient is a symplectic orbifold.

Built on: Moment map; Symplectic manifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HamiltonianReduction §R3.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction) (wider); [HamiltonianReduction §R3.0e](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction) (wider).  
Needed by 1 paper (not checked):

- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Symplectic reduction (subtori K⊆(S^1)^N acting on C^N at a regular level, giving a smooth compact toric quotient)

### Symplectic similitude group

Also: General symplectic group; GSp.  
For a finite-dimensional vector space V over a field with nondegenerate alternating form ψ, GSp(V,ψ) is the algebraic group of invertible linear maps g with ψ(gv,gw)=c(g)ψ(v,w) for an invertible scalar c(g). The multiplier c is a group character and its kernel is the symplectic group.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroups §9B.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (wider); [ArithmeticGaloisRepresentations §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (wider); [ClassicalGroupsPartII §CG.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalGroupsPartII) (same); [PELModuli §M0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (wider).  
Needed by 1 paper (not checked):

- [David Masser, Umberto Zannier, *Abelian varieties isogenous to no Jacobian*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.7): as Symplectic similitude group (rational GSp_{2g})

### Symplectization

Also: Symplectification.  
For a contact manifold (Y,ξ) with ξ=ker α, α valued in L=TY/ξ, the symplectization γ:Ỹ→Y is the complement of the zero section in the total space of L^∨ (the nonzero covectors annihilating ξ), a principal R_{>0}- (real, after choosing a coorientation) or C^×-bundle (holomorphic), with the tautological 1-form α̃ and the exact symplectic form ω̃=±dα̃, homogeneous of weight one for the fibre scaling. For trivial L in the real case it is (R×Y, d(e^tα)).

Built on: Holomorphic contact manifold; Holomorphic symplectic manifold; Torsor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ContactGeometry §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/ContactGeometry) (narrower).  
Status of the work: planned for ContactGeometry, after §4.1.  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Symplectization (holomorphic: nonzero total space of O_Y(−1), principal C^×-bundle, ω̃=−dα̃; square roots of canonical bundles transported along γ)

### Syntomic morphism

A morphism of schemes is syntomic if it is flat, locally of finite presentation, and a local complete intersection morphism. Locally it admits a presentation by a smooth algebra followed by a regular immersion, with the resulting algebra flat over the base.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [PerfectoidQuotientsPartII §Q7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidQuotientsPartII) (narrower); [DerivedDeRhamCohomology §0.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (narrower); [PrismaticCohomology §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Syntomic morphism (ordinary affine syntomic algebras and their filtered colimits)

### Tame algebraic stack

Also: Tame stack.  
An algebraic stack with finite inertia is tame when its geometric stabilizer group schemes are linearly reductive, meaning that taking invariants on their representations is exact. Equivalently, in the usual finite-inertia finite-presentation setting, pushforward to the coarse space is exact on quasi-coherent sheaves. For Deligne–Mumford stacks this is equivalent to stabilizer orders prime to the residue characteristic.

Built on: Algebraic stack; Inertia stack; Coarse moduli space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Tame stack (Deligne–Mumford stacks with finite stabilizers of invertible order)

### Tame extension of valued fields

Also: Tame extension.  
An algebraic extension L/K with a chosen prolongation of the valuation is tame if the induced extension L^h/K^h is tame. For henselian K this means that every finite intermediate extension is defectless, has separable residue-field extension, and has ramification index prime to the residue characteristic exponent p (with p=1 in residue characteristic zero).

Built on: Henselization of a valued field; Defectless extension.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocalFieldsRamificationPartII §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalFieldsRamificationPartII) (same); [ClassicalArithmeticCompletion §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower).  
Needed by 1 paper (not checked):

- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as Tame extension (general)

### Tame group action

An action of a finite group G on a scheme X is tame if, for every point x, the inertia subgroup I_x={g∈G:g(x)=x and g acts trivially on κ(x)} has order invertible in κ(x). Equivalently the stabilizers at geometric points have order prime to their residue characteristic; the setwise stabilizer of an ordinary point can be larger.

Built on: Stabilizer group scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicCoefficientsAndComparisonsPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisonsPartII) (same); [LefschetzPencilsAndVanishingCycles §0.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles) (narrower).  
Needed by 1 paper (not checked):

- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as Tame group action (finite constant group acting on a scheme)

### Tame valued field

Also: Tame field.  
In the valuation convention allowing nonhenselian fields, a valued field K is tame if every algebraic extension with a prolongation of the valuation is tame after henselization. The common henselian convention additionally requires K to be henselian, equivalently in that setting its algebraic closure is its maximal tame extension.

Built on: Tame extension of valued fields.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocalFieldsRamificationPartII §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalFieldsRamificationPartII) (same).  
Needed by 1 paper (not checked):

- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as Tame field (general)

### Tangent sheaf

Also: T_X; Sheaf of derivations; Vector fields; Reflexive differentials Ω^[p].  
For a scheme X over S, the tangent sheaf is T_{X/S}=Hom_{O_X}(Ω^1_{X/S},O_X), the sheaf of O_S-linear derivations of O_X, with the Lie bracket of derivations; its sections are vector fields. It is reflexive on normal varieties and locally free (the tangent bundle) when X→S is smooth. On a normal variety the sheaves of reflexive differentials are Ω^[p]_X=(∧^pΩ^1_X)^{**}.

Built on: Sheaf of Kähler differentials; Reflexive sheaf; Cotangent bundle.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings).  
Needed by 1 paper (not checked):

- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Tangent sheaf (normal complex varieties, with reflexive differentials Ω^[p])

### Tangent space

For a k-scheme X and a k-valued point x, its relative Zariski tangent space is Hom_k(x^*Ω_{X/k}^1,k), equivalently lifts of x to Spec k[ε]/(ε²). At a rational point this is dual to m_x/m_x²; over general residue fields the relative differential formulation fixes the base. On a smooth Deligne–Mumford stack it is computed on an etale atlas and carries the natural automorphism-group action.

Built on: Cotangent bundle; Deligne–Mumford stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StackPointsAndResidualGerbes §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (same); [FunctorOfPoints §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctorOfPoints) (narrower); [AlgebraicModuliForArithmeticGeometry §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (same).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Tangent space (relative Zariski tangent space with stabilizer action at a smooth geometric point)

### Tangential projection

Also: q-tangential projection; General tangential projection.  
For X⊂P^N and q general points x_1,…,x_q of X, the q-tangential projection is the linear projection with centre the span of the embedded tangent spaces T_{x_1}X,…,T_{x_q}X, restricted to X; its image X_q is the closure of the image.

Built on: Linear projection; Embedded projective tangent space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Alex Massarenti, Massimiliano Mella, *Bronowski’s conjecture and the identifiability of projective varieties*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2023-0072): as Tangential projection (q=h−1 or r(h−1))

### Tannakian subcategory generated by an object

Also: Tensor-generated subcategory; ⟨X⟩.  
For an object X of a rigid symmetric monoidal abelian category C, ⟨X⟩ is the smallest full abelian subcategory containing X, closed under finite direct sums, tensor products, duals and subquotients; equivalently its objects are subquotients of finite sums of X^{⊗a}⊗(X^∨)^{⊗b}. If C is Tannakian, so is ⟨X⟩, and its Tannaka group is the image of that of C in GL(ω(X)).

Built on: Neutral Tannakian category.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [SheafConvolutionOnAbelianVarieties §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties) (narrower); [PadicDifferentialEquationsAndRigidCohomology §RD.6.65](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower); [AdmissiblePairsAndPadicHodgeStructures §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdmissiblePairsAndPadicHodgeStructures) (narrower); [PadicHodgeTheoryPartII §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheoryPartII) (narrower).  
Needed by 1 paper (not checked):

- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Tensor-generated subcategory (⟨P⟩ inside the perverse quotient by negligible sheaves)

### Tempered part of a spherical module category

Also: temperedness; tempered spherical ideal; anti-tempered object; tempered D-module; D(Bun_G)^temp.  
Under derived Satake, H^sph_x is identified with (sheared) IndCoh_{Nilp}((pt×_{g^∨}pt)/G^∨), and the tempered spherical ideal H^{sph,temp}_x is the monoidal ideal corresponding to QCoh((pt×_{g^∨}pt)/G^∨), i.e. objects with zero singular support; it has an idempotent unit, the tempered projector. For a category C with an H^sph_x-action, C^anti-temp is the full subcategory annihilated by H^{sph,temp}_x, and the tempered part C^temp=C/C^anti-temp is also a full subcategory via the left adjoint of the quotient functor; for C=D(Bun_G) these do not depend on x.

Built on: Spherical Hecke category; Ind-coherent sheaf; Singular support of a coherent complex; Localization of an infinity-category; Langlands dual group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: representation theory: Lusztig families and unipotent characters, inductive McKay conditions, rational Cherednik algebras, quivers with potential, and D-modules for categorical geometric Langlands.  
Needed by 1 paper (not checked):

- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Tempered spherical ideal (the tempered monoidal ideal of H^sph_x and its projector); Anti-tempered object (anti-tempered subcategory of a spherical module category, e.g. D(Bun_G) and Shv_Nilp); Tempered category (tempered quotient C^temp=C/C^anti-temp, e.g. D(Bun_G)^temp)

### Tensor triangulated category

Also: tt-category; Symmetric monoidal triangulated category.  
A tensor triangulated category is a triangulated category K with a symmetric monoidal structure (⊗,1) that is exact in each variable, with natural isomorphisms X[1]⊗Y≅(X⊗Y)[1] compatible with the triangulation and the symmetry (with the usual signs). Balmer's spectrum is defined for essentially small ones, typically the compact parts of compactly generated ones.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MotivesAndAlgebraicCycles §4.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles); [EnhancedDerivedSheaves §E5:abstract.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves).  
Status of the work: planned for the new roadmap TensorTriangularGeometryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Tensor triangulated category (compact parts of motivic categories (essentially small))

### Tensor zero-divisor

Also: Tensor zero-divisor on morphisms.  
In an additive monoidal category with zero object, a nonzero object X is a tensor zero-divisor if X⊗Y≅0 for some nonzero object Y; a nonzero morphism f is a tensor zero-divisor if f⊗g=0 for some nonzero morphism g. A tensor category has no tensor zero-divisors if neither kind occurs.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap TensorTriangularGeometryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Tensor zero-divisor (objects and morphisms of motivic tensor categories)

### Terminal singularity

A normal Q-Gorenstein variety X has terminal singularities if every prime divisor E exceptional over X has discrepancy a(E,X,0)>0, equivalently log discrepancy A(E,X,0)>1. The condition is imposed on all exceptional divisorial valuations and is local on X. Divisors already on X are not required to have log discrepancy greater than one.

Built on: Log discrepancy; Q-Gorenstein scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for LogCalabiYauPairs, after §2.3.  
Needed by 1 paper (not checked):

- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Terminal singularity (terminal normal Q-Gorenstein varieties with zero boundary)

### Thick tensor ideal

Also: Thick ⊗-ideal; tt-ideal.  
In a tensor triangulated category K, a thick tensor ideal is a full subcategory J that is triangulated (closed under isomorphisms, shifts and cones), thick (closed under direct summands) and a tensor ideal (X⊗Y∈J for X∈K, Y∈J). It is radical if X^{⊗n}∈J implies X∈J.

Built on: Tensor triangulated category.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [EnhancedDerivedSheaves §E5:abstract.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Thick tensor ideal (general)

### Tian α-invariant

For a compact Kähler manifold (X,ω), the analytic α-invariant is the supremum of α>0 for which there exists C_α<∞ with ∫_X exp(−αu)ω^n≤C_α for every ω-plurisubharmonic u normalized by sup_Xu=0. An exponential estimate uses a particular exponent below this threshold and a valid uniform constant, with the convention dd^c=i∂∂̄.

Built on: Hermitian volume form; Kähler form; ω-plurisubharmonic function.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ComplexHessianEquations §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations).  
Status of the work: planned for ComplexHessianEquations, after §7.2.  
Needed by 1 paper (not checked):

- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as α-invariant exponential bound (uniform exponential bound for normalized Kähler potentials)

### Tilt of a ring

For a ring A with an element ϖ such that A/ϖ has characteristic p, its tilt relative to this presentation is A♭=lim_{x↦x^p}A/ϖ, a perfect characteristic-p ring. Under perfectoid hypotheses on the ϖ-adic completion this recovers the usual tilt and supplies a compatible element ϖ♭ and a reduction comparison A♭/(ϖ♭)≅A/(ϖ).

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [EtaleDualityAndPerverseSheavesPartII §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheavesPartII) (narrower); [PerfectoidQuotientsPartII §Q5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidQuotientsPartII) (narrower); [PerfectoidSpaces §P1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Generalized tilt (not necessarily complete ϖ-Henselian rings with perfectoid completion)

### Tilt stability

Also: ν_{b,w}-stability; Tilt semistability.  
On a smooth projective threefold X with ample class H, for b∈R and w>b^2/2, the tilt slope of E∈Coh^b(X) is ν_{b,w}(E)=(ch_2(E)·H−w·ch_0(E)H^3)/(ch_1(E)·H^2−b·ch_0(E)H^3), with value +∞ when the denominator vanishes. E is ν_{b,w}-semistable (resp. stable) if ν(F)≤ν(E/F) (resp. <) for every nonzero proper subobject F in Coh^b(X); objects of D^b(X) are treated through shifts into the heart. Bayer–Macrì–Toda use an equivalent (α,β) parametrization with twisted Chern characters.

Built on: Tilted heart; Chern character; Intersection number.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [S. Feyzbakhsh, R. P. Thomas, *Rank r DT theory from rank 0*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0050): as Tilt semistability ((b,w)-parametrization with w>b^2/2)

### Topological Euler characteristic

Also: Euler characteristic of a constructible complex; Euler–Poincaré characteristic.  
For a variety X and a bounded constructible complex K (with coefficients in a field F, classical over C or ℓ-adic over an algebraically closed field), χ(X,K)=Σ_i(−1)^i dim_F H^i(X,K), and e(X)=χ(X,F_X). For smooth proper complex X it equals the Euler characteristic of X(C); in characteristic zero it does not depend on ℓ or on the model.

Built on: Derived global sections; Bounded constructible derived category.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SheafConvolutionOnAbelianVarieties §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties) (narrower); [EtaleCohomologyFoundations §F.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [NeronModelsAndSemistableAbelianVarieties §5.3c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarieties) (narrower).  
Needed by 1 paper (not checked):

- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Topological Euler characteristic (smooth proper subvarieties of abelian varieties and constructible complexes, ℓ-adic or complex)

### Topological quotient by a group scheme

Also: Topological quotient.  
For a group scheme acting on X over S, a topological quotient is an invariant morphism q:X→Z that is universally submersive and induces a bijection from geometric orbits to the geometric points of Z over every algebraically closed test field. In the algebraic-space convention used here q is additionally locally of finite type.

Built on: Universally submersive morphism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SchemeAndStackFoundations, after §1.17.  
Needed by 1 paper (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Topological quotient (general)

### Topological recursion

Also: Eynard–Orantin topological recursion; EO recursion.  
Given a spectral curve (Σ,x,y,B) with simple ramification points α_i and local involutions σ_i, topological recursion defines symmetric multidifferentials ω_{g,n} on Σ^n by ω_{0,1}=y dx, ω_{0,2}=B and, for 2g−2+n>0, ω_{g,n}(z_1,z_J)=Σ_iRes_{z=α_i}K_i(z_1,z)[ω_{g−1,n+1}(z,σ_i(z),z_J)+Σ′ω_{g_1,|I|+1}(z,z_I)ω_{g_2,|J′|+1}(σ_i(z),z_{J′})], with kernel K_i(z_1,z)=∫_{σ_i(z)}^zB(z_1,·)/(2(y(z)−y(σ_i(z)))dx(z)) and Σ′ over g_1+g_2=g, I⊔J′=J={2,…,n} excluding factors of type (0,1). For 2g−2+n>0 the ω_{g,n} have poles only at ramification points; their symmetry is a theorem.

Built on: Spectral curve for topological recursion; Residue of a meromorphic differential; Meromorphic multidifferential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integrable hierarchies and cohomological field theories: the KP hierarchy and the Sato Grassmannian, Frobenius manifolds, Givental–Teleman actions and topological recursion.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Eynard–Orantin topological recursion (simple ramification points, stable (g,n), negative genus terms zero)

### Topologically p-torsion subgroup

Also: Ĝ; Topologically p-torsion subsheaf.  
For a commutative rigid-analytic group G over S (residue characteristic p), the topologically p-torsion subgroup Ĝ⊂G is the maximal open subgroup on which [p^n] tends to the identity uniformly on quasi-compact opens; as a v-sheaf it is Hom_cts(Z_p,G) evaluated at 1, i.e. the sections x for which n↦x^n extends continuously to Z_p. It contains the p-power torsion G[p^∞]; e.g. Ĝ_m is the open unit disc around 1 and Ĝ_a=G_a.

Built on: Rigid-analytic group; v-sheaf; p-power torsion subsheaf.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AdicSpacesPartII, after §R1.8.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Topologically p-torsion subgroup (commutative smooth relative groups J over X×A)

### Tor-unital ring

For a possibly nonunital associative ring I, form its unitization I+=Z⊕I with multiplication (n,x)(m,y)=(nm,ny+mx+xy). The ring I is Tor-unital if the augmentation induces an equivalence Z⊗^L_{I+}Z→Z, equivalently Tor_i^{I+}(Z,Z)=0 for every i>0.

Built on: Derived tensor product.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralAlgebraicKTheory §8.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralAlgebraicKTheory) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Tor-unital ring (general)

### Toric blowup of a log Calabi–Yau surface

Also: Corner blow-up; Toric blowup; Non-toric blowup; Interior blow-up.  
For a log Calabi–Yau surface (Y,D) with D a cycle of curves, a toric (corner) blowup is a birational morphism (Y',D')→(Y,D) obtained by blowing up nodes of D, with D' the reduced total transform; the exceptional curves lie in D', K_{Y'}+D' stays trivial and Y∖D is unchanged. The companion non-toric (interior) blowup blows up a smooth point of D and takes D' to be the strict transform of D.

Built on: Log Calabi–Yau pair; Strict transform.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [LogCalabiYauPairs §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (same); [LogCalabiYauPairs §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (wider).  
Status of the work: defined in LogCalabiYauPairs §6.2.  
Needed by 1 paper (not checked):

- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Corner blow-up and interior blow-up (both corner (toric) and interior (non-toric) blowups of log Calabi–Yau surfaces)

### Toric bundle

Also: toric fibration; fibrewise toric reduction.  
Let X=C^N//K be a toric manifold obtained by symplectic reduction by a subtorus K⊆(S^1)^N, and let L_1,…,L_N be complex line bundles over a base B. The toric bundle E→B is obtained by performing the same reduction fibrewise on L_1⊕…⊕L_N; equivalently E=P×_{(C^×)^N}X for the principal (C^×)^N-bundle P of frames of the L_i. It is a fibre bundle with fibre X and a fibrewise action of T=(C^×)^N, holomorphic when the L_i are.

Built on: Symplectic reduction; Toric variety; Vector bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ConvexityToric, after §5.1.  
Needed by 1 paper (not checked):

- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Toric bundle (fibrewise reduction of a sum of N line bundles over a compact Kähler base)

### Toric Deligne–Mumford stack

Also: Toric stack; Stacky fan; Toric DM stack of a stacky fan.  
For a stacky fan (N,Σ,β), with Σ a simplicial fan in N_R and β:Z^n→N sending the standard basis to nonzero lattice points on the rays, the toric Deligne–Mumford stack is the quotient stack [Z_Σ/G_Σ] of the open subset Z_Σ⊂A^n determined by Σ by the diagonalizable group G_Σ Gale-dual to β (Borisov–Chen–Smith). Its coarse moduli space is the simplicial toric variety X_Σ.

Built on: Toric variety; Deligne–Mumford stack; Coarse moduli space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Toric Deligne–Mumford stack of a stacky fan (data of a finite-index sublattice per cone, glued from quotient stacks of affine toric varieties by finite groups)

### Toric Frobenius morphism

Also: Toric Frobenius; Multiplication-by-ℓ map; F_ℓ.  
For a toric variety X_Σ (or a toric stack) and a positive integer ℓ, the toric Frobenius F_ℓ:X_Σ→X_Σ is the toric morphism induced by multiplication by ℓ on N (and on L for a stacky fan), which preserves every cone; on the chart Spec k[σ^∨∩M] it is χ^m↦χ^{ℓm}, on the torus t↦t^ℓ, and on P^n it is [x_i]↦[x_i^ℓ]. It is defined over any base, in particular in characteristic zero; in characteristic p with ℓ=p it is the k-linear Frobenius of the F_p-structure, not the absolute Frobenius.

Built on: Toric variety; Stacky fan; Toric stack.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AnalyticToricGeometryPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticToricGeometryPartII) (narrower).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Toric Frobenius morphism (toric stacks in characteristic zero)

### Toric monoid

Also: Torsion-free fs monoid; Affine normal monoid; Sharp toric monoid.  
A toric monoid is a commutative monoid P that is finitely generated, integral (P→P^gp injective), saturated (x∈P^gp with nx∈P for some n≥1 implies x∈P) and with P^gp torsion-free; equivalently P≅σ^∨∩M for a rational polyhedral cone σ and a lattice M. It is sharp if 0 is its only unit; Spec K[P] is then a normal affine toric variety.

Built on: Toric variety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [ToroidalEmbeddings §Toric monoids.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalEmbeddings) (narrower); [ToroidalEmbeddings §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalEmbeddings) (same).  
Status of the work: defined in ToroidalEmbeddings §1.3.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Toric monoid (with optional sharpness)

### Toric stack

Also: Geraschenko–Satriano toric stack.  
For a stacky fan (Σ,β:L→N), let X_Σ be the normal toric variety of Σ with torus T_L=L⊗G_m and G_β=ker(T_L→T_N), a diagonalizable group; the toric stack is the quotient stack [X_Σ/G_β], containing the torus [T_L/G_β]≅T_N as a dense open substack acting on it. Toric morphisms are those induced by morphisms of stacky fans; toric stacks may be non-separated and have non-finite stabilizers.

Built on: Stacky fan; Toric variety; Quotient stack.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Toric stack (general; smooth-chart hypothesis imposed separately)

### Torsion order of a variety

Also: Tor(X); Λ-torsion order Tor^Λ(X,W); Chatzistamatiou–Levine torsion order.  
The torsion order Tor(X) of a variety X over k is the smallest positive integer e such that e[Δ_X]=[z×X]+[Z] in CH_{dim X}(X×_kX) with z a zero-cycle and Z supported on X×D for a proper closed D⊊X (equivalently e·δ_X lies in the image of CH_0 of a zero-dimensional closed subset base-changed to k(X)), and ∞ if there is none. For a coefficient ring Λ and a closed W⊆X, Tor^Λ(X,W) is the order of the image of δ_X in coker(CH_0(W_{k(X)},Λ)→CH_0(X_{k(X)},Λ)).

Built on: Decomposition of the diagonal; Diagonal point; Chow group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §0.6.  
Needed by 1 paper (not checked):

- [Jan Lange, Stefan Schreieder, *On the rationality problem for low degree hypersurfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10016): as Torsion order of a variety (Tor(X) and the relative Λ-torsion order Tor^Λ(X,W))

### Torsion pair

Also: Torsion theory.  
A torsion pair in an abelian category A is a pair (T,F) of full subcategories with Hom(T,F)=0 for all T∈T and F∈F, such that every object E fits into a short exact sequence 0→T→E→F→0 with T∈T and F∈F; then F=T^⊥ and T=^⊥F.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EtaleDualityAndPerverseSheaves §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (same).  
Needed by 1 paper (not checked):

- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Torsion pair (T the zero-dimensional coherent sheaves on a surface, F=T^⊥)

### Torsion-free sheaf

A coherent sheaf F on an integral noetherian scheme X is torsion-free if no nonzero local section is killed by a nonzero local function, i.e. F→F⊗K(X) is injective; equivalently F is zero or pure of dimension dim X. Its rank is dim_{K(X)}F_η at the generic point η.

Built on: Pure sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Torsion-free sheaf (rank-one torsion-free sheaves on integral curves)

### Torsor of square roots

Also: Orientation torsor; Z/2-torsor of square roots; Sign local system.  
Given line bundles L,M and an isomorphism φ:L^{⊗2}≅M^{⊗2} (e.g. two square roots of the same line bundle), the sheaf of isomorphisms ψ:L→M with ψ^{⊗2}=φ is a Z/2-torsor; tensoring a sheaf with it means tensoring with the associated rank-one sign local system. For a nondegenerate quadratic vector bundle (E,q), det q trivializes (det E)^{⊗2} and its square roots form the orientation torsor of (E,q).

Built on: Square root of a line bundle; Torsor; Invertible sheaf.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RealSurfacePeriodIndex §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSurfacePeriodIndex); [ModularCurves §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurves).  
Status of the work: planned for SchemeAndStackFoundations, after §2.11.  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Orientation torsor (critical-chart torsors Q_{R,U,f,i} comparing a square root of K^{vir} with i*K_U, and normal-Hessian torsors P_Ξ)

### Torsor under a Picard stack

Also: P-torsor; Picard-stack torsor.  
For a strictly commutative Picard stack P over a site, a P-torsor is a stack in groupoids F with an action P×F→F (with coherent associativity and unit isomorphisms) such that F is locally nonempty and (p,x)↦(p·x,x) is an equivalence P×F→F×F. It is split if it has a global object, which gives an equivalence P≃F; non-split means no global object exists.

Built on: Strictly commutative Picard stack; Torsor.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TopologicalMirrorSymmetryForHitchinSystems §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems); [EndoscopicTransferAndUnitaryTraceComparison §3.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison).  
Status of the work: planned for SchemeAndStackFoundations, after §3.7.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Torsor under a Picard stack (torsors under Picard v-stacks of Ĵ-torsors; split and non-split cases)

### Total descendant potential

Also: Gromov–Witten partition function; descendant partition function; D_X.  
For a Gromov–Witten theory (or cohomological field theory) of X with genus-g descendant potentials F^g_X(t), the total descendant potential is D_X=exp(Σ_{g≥0}ħ^{g−1}F^g_X), a formal (asymptotic) function of the descendant variables t=(t_0,t_1,…) with Novikov coefficients. After the dilaton shift q(z)=t(z)−z it is regarded as an asymptotic element of the Fock space of the Givental symplectic loop space.

Built on: Gromov–Witten potential; Dilaton shift; Fock space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GromovWittenTheory, after §8.3.  
Needed by 1 paper (not checked):

- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Total descendant potential (descendant potentials of compact Kähler targets; tensor products of copies for torus-fixed loci)

### Total dimension of a ramification representation

Also: Total rank.  
For a finite-dimensional local Galois representation V with Swan conductor, its total dimension is dimtot(V)=dim(V)+Sw(V). Extend both terms by alternating sums to bounded complexes, using derived residue-field reduction for perfect complexes over finite local coefficient rings.

Built on: Swan conductor; Rank of a perfect complex.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ArithmeticGaloisRepresentations, after §3.2.  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Total dimension (general)

### Totally geodesic subvariety

In a smooth complex ball quotient, a positive-dimensional irreducible closed algebraic subvariety is totally geodesic if its regular locus is totally geodesic for the complex hyperbolic metric, equivalently its second fundamental form vanishes there. For quotients with finite stabilizers the condition is imposed on the regular loci of analytic components of its inverse image in the ball.

Built on: Complex analytic subset; Complex ball quotient; Complex hyperbolic metric.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BallQuotientsAndComplexHyperbolicLattices §12.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BallQuotientsAndComplexHyperbolicLattices) (same).  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Complex totally geodesic subvariety (torsion-free ball quotients; singular subvarieties allowed)

### Trace-free Ext group

Also: Traceless Ext group; Ext^i(I,I)_0.  
For a perfect complex E on a scheme or stack Y, evaluation E^∨⊗E→O_Y induces the trace tr:Ext^i(E,E)→H^i(Y,O_Y), and Ext^i(E,E)_0 is its kernel (RHom(E,E)_0 the fibre of RHom(E,E)→RΓ(O_Y), split by the identity when the rank is invertible). For an ideal sheaf on a threefold, Ext^1(I,I)_0 and Ext^2(I,I)_0 are the deformation and obstruction spaces of DT theory.

Built on: Perfect complex; Derived Hom; Derived global sections.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VirtualFundamentalClass, after §3.2.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Trace-free Ext group (ideal sheaves on expanded threefolds)

### Transgression of a gerbe to inertia

Also: Transgression of a gerbe.  
For an A-banded gerbe G→X with commutative band, its transgression to I_X is the A-torsor of lifts of the universal automorphism. More explicitly, above (x,g) choose locally an object y of the gerbe over x; the lifts of g to y form an A-torsor, and changing y canonically identifies these torsors so that they descend. A character of A turns this torsor into a rank-one local system on inertia.

Built on: Gerbe; Inertia stack; Torsor; Finite locally constant étale sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [AlgebraicModuliForArithmeticGeometry §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Transgression of a gerbe (root-of-unity gerbes transgressed to coefficient torsors on inertia sectors)

### Translation action on a cohomological field theory

Also: Givental translation; T-action; Shift action on CohFTs.  
For a CohFT Ω on (V,η) and T(z)∈z^2V[[z]], the translated CohFT is (TΩ)_{g,n}(v_1,…,v_n)=Σ_{m≥0}(1/m!)(p_m)_*Ω_{g,n+m}(v_1,…,v_n,T(ψ_{n+1}),…,T(ψ_{n+m})), where p_m:M̄_{g,n+m}→M̄_{g,n} forgets the last m markings; the sum is finite in each degree because T vanishes to order two. Together with the R-matrix action it generates the Givental–Teleman group action; composing the R-action with T(z)=z(1−R^{−1}(z)1) preserves a flat unit.

Built on: Cohomological field theory; Cotangent line class; Stabilization morphism; Cohomological Gysin map; Givental R-matrix action.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integrable hierarchies and cohomological field theories: the KP hierarchy and the Sato Grassmannian, Frobenius manifolds, Givental–Teleman actions and topological recursion.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Translation action on a cohomological field theory (T∈u²V[[u]]; composites RTw applied to a topological field theory w)

### Triangular subgroup of the automorphism group of affine space

Also: de Jonquières subgroup; standard Borel subgroup of Aut(A^n); B_n∩Aut(A^n).  
The triangular (de Jonquières) subgroup of Aut(A^n) consists of the automorphisms (x_1,…,x_n)↦(a_1x_1+p_1,a_2x_2+p_2(x_1),…,a_nx_n+p_n(x_1,…,x_{n−1})) with a_i∈k^× and p_i polynomials in the earlier variables (p_1 constant). It is a closed connected solvable subgroup of derived length n+1, equals B_n∩Aut(A^n), and is a Borel subgroup of the ind-group Aut(A^n) (Furter–Poloni).

Built on: Ind-variety; Borel subgroup; Standard Borel subgroup of the Cremona group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Andriy Regeta, Christian Urech, Immanuel van Santen, *Group theoretical characterizations of rationality*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01348-7): as Triangular subgroup of the automorphism group of affine space (general)

### Tropical curve

Also: abstract tropical curve; metric graph with legs and genus function; stable tropical curve; weightless tropical curve.  
An abstract tropical curve is a finite connected graph G with ordered legs (unbounded half-edges of infinite length), a length function ℓ:E(G)→R_{>0} on bounded edges and a genus (weight) function g:V(G)→Z_{≥0}, regarded as a metric space or one-dimensional polyhedral complex; its genus is b_1(G)+Σ_v g(v). It is weightless if all g(v)=0 and stable if 2g(v)−2+val(v)>0 at every vertex; isomorphisms preserve lengths, weights and leg labels.

Built on: First Betti number of a graph; Morphism of stable graphs.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [TropicalAndBerkovichArithmetic §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower).  
Needed by 1 paper (not checked):

- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as Tropical curve (graphs with ordered legs, positive edge lengths and vertex genera; weightless and stable curves)

### Tropical map

Also: Family of tropical maps; Tropical type; Type of a tropical map.  
A family of tropical maps to a cone complex Σ over a cone ω consists of a finite connected graph G with vertex genera, legs and edges, edge lengths ℓ_e given by integral linear functions on ω positive on its interior, and for each point of ω a map from the resulting metric graph to Σ that is integral affine on edges and legs with slopes u_e, satisfying h(v′)−h(v)=ℓ_e u_e; legs are infinite rays or, for punctures, bounded segments. Its type records G, the genera, the cones of Σ containing the images of vertices, edges and legs, and the slopes.

Built on: Cone complex; Contact order.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Tropical map (families over a parameter cone with finite or infinite legs, target Σ(X))

### Tropical vertex group

Also: tropical vertex; tropical vertex Lie algebra; sheaf of tropical vertex Lie algebras.  
For a lattice M with dual N and a coefficient ring R complete for an ideal I (e.g. C[[t]] or C[q]/q^{k+1}), the tropical vertex Lie algebra is spanned over I by the derivations z^m∂_n (m∈M, n∈N, ⟨m,n⟩=0) of R[M], the log vector fields preserving the standard volume form; the tropical vertex group is the associated pro-unipotent group exp(I·h) of volume-preserving automorphisms. Sheafified versions over an integral affine manifold use the local systems Λ and Λ^*.

Built on: Differential graded Lie algebra; Integral affine manifold with singularities.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ScatteringDiagrams §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ScatteringDiagrams) (narrower).  
Status of the work: planned for ScatteringDiagrams, after §4.1.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Tropical vertex group (sheaf on W_0 of semi-flat divergence-free relative log vector fields over C[q]/q^{k+1}, and exp(q·kh))

### Tropicalization map

Also: toric coordinates; moment map (Chambert-Loir–Ducros); t_f.  
For a k-analytic space X and invertible analytic functions f=(f_1,…,f_r) on X, equivalently a morphism X→(G_m^r)^an, the tropicalization map is t_f:X→R^r, x↦(v(f_1(x)),…,v(f_r(x))) with v=−log|·|. For compact X its image is a compact polyhedral subset of R^r of dimension at most dim X (Berkovich, Ducros).

Built on: Berkovich analytic space; Algebraic torus.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [TropicalAndBerkovichArithmetic §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower).  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Toric coordinate (finite tuples of invertible analytic functions with valuation convention v=−log|·|)

### Tropicalization of a Berkovich analytic space

Also: weighted tropicalization; T(X,f); weighted tropical image.  
For toric coordinates f on a compact k-analytic space X pure of dimension n, the tropicalization T(X,f) is the purely n-dimensional part of t_f(X)⊂R^r, made into a weighted polyhedral set by pushing forward the skeleton weights: a top cell receives the sum of the transported weights (with local analytic degrees) of the top cells of Σ(X,f) mapping onto it. For noncompact spaces one uses compatible local versions.

Built on: Tropicalization map; Skeleton of a Berkovich analytic space; Polyhedral weight; Polyhedral complex.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TropicalAndBerkovichArithmetic §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower); [TropicalAndBerkovichArithmetic §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §4.4.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Weighted tropicalization (compact pure-dimensional X, with local versions for noncompact domains)

### Tropicalization of a log scheme

Also: Tropicalization; Cone complex of a log scheme; Σ(X); Integral tropical point.  
For an fs log scheme X, its tropicalization Σ(X) is the cone complex with one cone σ_x=Hom(M̄_{X,x},R_{≥0}), with lattice Hom(M̄^gp_{X,x},Z), for each logarithmic stratum (x its generic point), glued along the face maps dual to the generization maps of characteristic monoids; Σ(X)(Z) is its set of integral points. A morphism of fs log schemes induces a morphism of cone complexes by duality; for the divisorial log structure of an snc divisor it is the cone over the dual complex of the boundary, and for a non-Zariski log structure monodromy produces a generalized cone complex.

Built on: Log structure; Fine saturated log structure; Logarithmic stratum; Cone complex.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ToroidalEmbeddings §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalEmbeddings) (narrower); [ToroidalEmbeddings §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalEmbeddings) (narrower); [ToroidalEmbeddings §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalEmbeddings) (narrower).  
Status of the work: planned for ToroidalEmbeddings, after §3.5.  
Needed by 1 paper (not checked):

- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Tropicalization of a log scheme (Zariski fs log schemes with globally generated M̄^gp⊗Q; Σ(S) a point or R_{≥0})

### Tropicalization of a logarithmic scheme

Also: Artin fan of a log scheme; tropicalization map X→A_X; cone stack Σ_X; tropicalization of a log stack.  
For an fs log algebraic stack X (typically log smooth), a tropicalization is an Artin fan A_X with a strict morphism X→A_X (with connected nonempty fibres in the Abramovich–Chen–Marcus–Wise construction); its cone stack Σ_X is glued from the dual cones Hom(M̄_{X,x},R_{≥0}) of the characteristic monoids along generizations. The ACMW Artin fan is canonical when it exists, but other tropicalizations (e.g. Σ_{M̄_{g,n}}) are also used.

Built on: Artin fan; Cone stack; Log structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ToroidalEmbeddings, after §8.1.  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Tropicalization of a logarithmic stack (log smooth algebraic stacks with fs log structure; not unique)

### Tropicalization of a simple normal crossings pair

Also: Cone over the dual complex; Cone complex of a toroidal embedding; Σ_X.  
For a smooth variety X with snc divisor D=⋃E_i, Σ_(X,D) is the cone complex with one cone σ_W=Hom(M̄_W,R_{≥0})≅R_{≥0}^I for each stratum W (component of ⋂_{i∈I}E_i), glued along the face maps induced by inclusions of strata, with the zero cone for X∖D; it is the cone over the dual intersection complex of D. Its integral monoids are the characteristic monoids of the divisorial log structure.

Built on: Simple normal crossing divisor; Stratum of a simple normal crossings divisor; Cone complex; Divisorial log structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [LogCalabiYauPairs §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (wider); [ToroidalEmbeddings §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalEmbeddings) (wider).  
Status of the work: defined in LogCalabiYauPairs §3.1.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Tropicalization of a simple normal crossings pair (snc pairs with connected intersections, giving a subfan of R_{≥0}^k)

### Truncated morphism

Also: Zero-truncated morphism; 0-truncated morphism.  
A morphism f:X→Y in an infinity-topos is n-truncated if every homotopy fiber, after arbitrary test-object base change, is an n-truncated object. In particular 0-truncated morphisms have set-valued homotopy fibers, so they have no positive homotopy groups; they need not be representable by schemes or spaces of a chosen geometric class.

Built on: Infinity-categorical sheaf; Limit in an infinity category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Zero-truncated morphism (0-truncated morphisms of anima-valued Banach arc-sheaves)

### Truncated symmetric power

Also: T_pSym^d; Reduced symmetric power; Restricted symmetric power.  
Over a field of characteristic p, T_pSym^d is the homogeneous polynomial functor of degree d given by the degree-d part of Sym(V)/(v^p : v∈V), i.e. the cokernel of multiplication F^p⊗Sym^{d−p}→Sym^d where F^p⊂Sym^p is the Frobenius twist.

Built on: Symmetric power; Frobenius twist functor; Polynomial functor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ModularSchurWeyl, after Layer 2.  
Needed by 1 paper (not checked):

- [Claudiu Raicu, Keller VandeBogert, *Stable sheaf cohomology on flag varieties*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1071): as Truncated symmetric power (general)

### Truncation morphism of jet schemes

Also: Arc truncation morphism; Jet truncation; π_m; π_{m,m'}.  
For m≥m', the morphisms π_{m,m'}:L_m(X)→L_{m'}(X) and π_m:L(X)→L_m(X) induced by the reductions A[[t]]→A[t]/(t^{m+1})→A[t]/(t^{m'+1}). They form the inverse system whose limit is the arc space, and π_0 sends an arc to its centre.

Built on: Arc space; Jet scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [JetSchemesAndArcSpaces §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces) (narrower); [JetSchemesAndArcSpaces §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces) (same); [JetSchemesAndArcSpaces §Directions of maps.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces).  
Status of the work: defined in JetSchemesAndArcSpaces §4.4.  
Needed by 1 paper (not checked):

- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Arc truncation morphism (general)

### Twist by a finite-order automorphism

Also: Frobenius twist by an automorphism.  
For an object X over F_q and a finite-order F_q-automorphism σ, the twist X^σ is the form obtained by replacing its Galois descent action on X_Fqbar by the action for which geometric Frobenius acts as σ composed with the original geometric Frobenius. This uses effective descent in the relevant category, with the opposite cocycle convention if arithmetic Frobenius is used.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [MotivicStructuresInModuliOfCurves §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves) (narrower); [WeilConjectures §1.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeilConjectures) (narrower).  
Status of the work: defined in MotivicStructuresInModuliOfCurves §1.1.  
Needed by 1 paper (not checked):

- [Jonas Bergström, Carel Faber, Sam Payne, *Polynomial point counts and odd cohomology vanishing on moduli spaces of stable curves*, Annals of Mathematics 199 (2024), no. 3](https://annals.math.princeton.edu/2024/199-3/p07): as Twisted form (forms of pointed-curve stacks twisted by permutations and geometric Frobenius)

### Twist of an equivariant sheaf by a character

Also: Character twist; Tensoring with a character.  
For an algebraic group G acting on Y, a character χ:G→G_m and a G-equivariant sheaf E, the twist E⊗χ is E with its equivariant structure multiplied by χ, i.e. E tensored with the pullback of the one-dimensional representation k(χ). A central subgroup acting on E through z↦z^w has central weight w; grading twists (1) use an extra G_m-character.

Built on: Equivariant coherent sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [EquivariantIntersectionTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantIntersectionTheory) (narrower); [EquivariantIntersectionTheory §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantIntersectionTheory) (narrower).  
Needed by 1 paper (not checked):

- [Tudor Pădurariu, Yukinobu Toda, *Categorical and K-theoretic Donaldson–Thomas theory of C3 (part I)*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0048): as Character twist (GL_d characters and grading twists)

### Twisted coherent sheaf

Also: α-twisted coherent sheaf; Twisted sheaf.  
Let α be a Brauer class represented by a Čech 2-cocycle (α_{ijk}) of G_m on an étale (or analytic) cover {U_i}. An α-twisted coherent sheaf is a family of coherent sheaves F_i on U_i with isomorphisms φ_{ij}:F_j|_{U_ij}→F_i|_{U_ij} such that φ_ii=id, φ_ij=φ_ji^{-1} and φ_ij∘φ_jk∘φ_ki=α_{ijk}·id; morphisms are compatible families of maps. Equivalently: weight-one coherent sheaves on the associated G_m-gerbe, or coherent modules over an Azumaya algebra of class α.

Built on: Coherent sheaf; Cohomological Brauer group; Gerbe; Azumaya algebra.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [HeightsRationalPointsAndObstructions §2.6a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower).  
Needed by 1 paper (not checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, Ruxuan Zhang, *The \(D\)-equivalence conjecture for hyper-Kähler varieties via hyperholomorphic bundles*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01339-8): as Twisted coherent sheaf (étale Čech cocycles on smooth projective complex varieties)

### Twisted Gromov–Witten class

For a smooth target X, a vector bundle E on X and a multiplicative characteristic class c, the twisted Gromov–Witten class is c(Rπ_*f*E)∩[M̄_{g,n}(X,β)]^vir. Equivariant localization permits inverse Euler classes when the relevant weights are invertible, and several bundles or characteristic factors can be combined multiplicatively.

Built on: Derived category; Euler class; Moduli stack of stable maps; Vector bundle; Virtual fundamental class.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integrable hierarchies and cohomological field theories: the KP hierarchy and the Sato Grassmannian, Frobenius manifolds, Givental–Teleman actions and topological recursion.  
Needed by 1 paper (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Twisted Gromov–Witten class (equivariant inverse-Euler quintic twists and Hodge-twisted point theory)

### Twisted loop group

Also: symplectic loop group; Givental loop group.  
For a module H with nondegenerate pairing, the twisted loop group consists of End(H)-valued series M(z) acting on the Givental space ℋ by multiplication, hence commuting with multiplication by z, and preserving the symplectic form Ω; equivalently M(−z)^*M(z)=1, with ^* the adjoint for the pairing. Its Lie algebra consists of a(z) with a(−z)^*=−a(z); the subgroups of series in z and in z^{-1} act on the Fock space by quantization.

Built on: Givental symplectic loop space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GromovWittenTheory, after §8.4.  
Needed by 1 paper (not checked):

- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Twisted loop group (operators on the symplectic loop space commuting with z and preserving Ω, with completions)

### Twisted support of a Coxeter group element

Also: Frobenius support; Sigma-support.  
For a Coxeter system (W,S), the support supp(w) is the set of simple reflections occurring in a reduced expression of w, independent of that expression. If σ permutes S preserving the Coxeter system, define supp_σ(w)=⋃_{n∈Z}σ^n(supp(w)). Full twisted support means this union is all of S, not merely that the ordinary support is nonempty.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [HeckeStacksAndLocalShtukasPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukasPartII) (narrower).  
Needed by 1 paper (not checked):

- [Xuhua He, *Cordial elements and dimensions of affine Deligne–Lusztig varieties*, Forum of Mathematics, Pi (2021)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A0F34FDF4105CBC68BD961812700E85E): as Frobenius support (sigma-saturated support of finite Weyl elements)

### Two-dimensional topological field theory

Also: TFT; 2D TQFT; Degree-zero cohomological field theory.  
A two-dimensional closed topological field theory with state space V is a symmetric monoidal functor from oriented two-dimensional cobordisms to vector spaces with value V on the circle; equivalently a unital commutative Frobenius algebra (V,•,η). In cohomological-field-theory language it is a CohFT all of whose classes lie in H^0(M̄_{g,n}), i.e. symmetric multilinear forms w_{g,n} satisfying the gluing axioms; the degree-zero part of any CohFT is such a theory, possibly without unit.

Built on: Cohomological field theory.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [Foams §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Foams) (narrower).  
Status of the work: planned for GromovWittenTheory, after §7.1.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Topological field theory (degree-zero CohFT on stable (g,n); the degree-zero part of a CohFT; no unit required)

### Type of a polarization

Also: Polarization type; Type (d_1,…,d_g).  
For a polarization λ of a g-dimensional abelian variety over an algebraically closed field of characteristic not dividing deg λ, the type is the unique tuple (d_1,…,d_g) of positive integers with d_i | d_{i+1} and ker λ≅(⊕_i Z/d_i)²; then deg λ=(∏d_i)². Over C it is the tuple of elementary divisors of the alternating form c_1(L) on H_1(A,Z).

Built on: Polarization of an abelian variety.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [AbelianSchemesAndArithmeticModuli §A5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower).  
Needed by 1 paper (not checked):

- [Aitor Iribar López, *Noether-Lefschetz cycles on the moduli space of abelian varieties*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10018): as Polarization type (complex abelian varieties; induced type on abelian subvarieties)

### Uniform inverse limit

Also: Uniform limit.  
For an inverse system of uniform Banach algebras over a fixed complete nonarchimedean field K with bounded transition maps, the uniform inverse limit consists of compatible tuples whose spectral norms have finite supremum, with that supremum norm. Its unit ball is the inverse limit of the power-bounded subrings, and for a fixed topologically nilpotent unit ϖ its underlying algebra is (lim A_i°)[1/ϖ].

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpacesPartII §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpacesPartII) (same).  
Needed by 1 paper (not checked):

- [Yves André, *Le lemme d’Abhyankar perfectoïde*, Publications Mathématiques de l'IHÉS (2018)](https://pmihes.centre-mersenne.org/volume/PMIHES_2018__127_/): as Uniform inverse limit (inverse system of uniform Banach K-algebras with spectral supremum norm)

### Unimodal sequence

Also: Unimodal polynomial.  
A finite sequence a_0,…,a_d of real numbers is unimodal if a_0≤⋯≤a_m≥a_{m+1}≥⋯≥a_d for some index m; a polynomial is unimodal if its coefficient sequence is. For polynomials in several variables the condition is applied to specified rows of coefficients, e.g. those of fixed total degree.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PeckOrdersAndGaussianUnimodality §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PeckOrdersAndGaussianUnimodality) (narrower).  
Status of the work: planned for PeckOrdersAndGaussianUnimodality, after §1.1.  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Unimodal sequence (applied to fixed-total-degree rows of a two-variable polynomial (q,t-unimodality))

### Unipotent fundamental group scheme

Also: Unipotent Nori fundamental group scheme; π_1^U(X,x); π_1^{U,N}(X,x); Unipotent part of Nori's fundamental group scheme.  
For a scheme X of finite type over a field k with H^0(X,O_X)=k and a point x∈X(k), the unipotent fundamental group scheme is the affine group scheme Tannaka dual to the neutral Tannakian category of unipotent vector bundles on X with fibre functor V↦x^*V. It is unipotent, and the universal pointed torsor (P,p)→(X,x) under it is initial among pointed torsors over (X,x) under unipotent affine group schemes.

Built on: Unipotent vector bundle; Neutral Tannakian category; Unipotent group scheme; Torsor.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AnabelianGeometryAndNonabelianChabauty, after §2.2.  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Unipotent Nori fundamental group scheme (finite-type k-schemes with H^0(X,O)=k and a rational point)

### Unipotent group scheme

Also: Unipotent affine group scheme; Pro-unipotent group scheme; Coconnected Hopf algebra.  
An affine group scheme G over a field k is unipotent if every non-zero linear representation of G (comodule over its Hopf algebra O(G)) has a non-zero G-fixed vector; equivalently O(G) is coconnected (its coradical is k). No finite-type or smoothness hypothesis is imposed: G_a, α_p, Z/p in characteristic p, W[F] and infinite products of G_a are unipotent, and every unipotent G is a limit of unipotent algebraic groups.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [CohomologyOfGroupSchemesAndCurrentAlgebras §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CohomologyOfGroupSchemesAndCurrentAlgebras) (same).  
Status of the work: defined in CohomologyOfGroupSchemesAndCurrentAlgebras §1.4.  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Unipotent group scheme (general affine group schemes over a field, not of finite type)

### Unipotent vector bundle

Also: Iterated extension of trivial bundles; Unipotent bundle.  
A vector bundle V on a scheme X over a field k is unipotent if it has a finite filtration 0=V_0⊂V_1⊂…⊂V_r=V by subbundles with each V_i/V_{i−1}≅O_X. When H^0(X,O_X)=k and X has a rational point, unipotent bundles form a k-linear abelian rigid tensor category, neutral Tannakian via the fibre at the point.

Built on: Vector bundle; Subbundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicVectorBundles, after §3.2.  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Unipotent vector bundle (schemes over a field with H^0(X,O)=k)

### Universal family of smooth projective hypersurfaces

Also: Universal smooth hypersurface family; U_{n,d}.  
For n≥0 and d≥1 over a field k, let U_{n,d}⊂P(H^0(P^{n+1},O(d))) be the Zariski-open set of degree-d forms F, up to scalars, whose zero scheme V(F)⊂P^{n+1} is smooth. The universal family is the incidence subscheme {([F],x): F(x)=0}⊂U_{n,d}×P^{n+1} with its projection to U_{n,d}, a smooth projective morphism whose fibre over [F] is V(F).

Built on: Algebraic hypersurface; Smooth morphism; Projective morphism.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [MordellLawrenceVenkateshPartII §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkateshPartII) (narrower).  
Needed by 1 paper (not checked):

- [Gregorio Baldi, Bruno Klingler, Emmanuel Ullmo, *On the distribution of the Hodge locus*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01226-0): as Universal family of smooth hypersurfaces (over C)

### Universal Higgs bundle

Also: Universal PGL_n bundle; Universal family of Higgs bundles.  
On C×M, for M a moduli stack of (twisted) Higgs bundles on a curve C, the universal Higgs bundle is the tautological family (U,θ_U) whose pullback along the classifying map T→M of any family is that family. On the GL_n stack it is a vector bundle with Higgs field; on a coarse or rigidified space a universal vector bundle exists in general only up to twisting by line bundles, so for PGL_n moduli one uses the universal PGL_n-torsor.

Built on: Moduli stack of Higgs bundles; Higgs bundle; Torsor; Coarse moduli space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TopologicalMirrorSymmetryForHitchinSystems §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems).  
Status of the work: planned for TopologicalMirrorSymmetryForHitchinSystems, after §3.3.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Universal Higgs bundle (universal PGL_n-torsor on C×[M̃_Dol/Pic^0(C)[n]])

### Universal local acyclicity

Also: ULA.  
A morphism f:X→Y is universally locally acyclic relative to an étale complex F if for every base change Y′→Y the map X×_Y Y′→Y′ is locally acyclic relative to the pullback of F. A complex with this property is called ULA over Y, with respect to the specified structure map.

Built on: Local acyclicity; Derived inverse image.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [EtaleCohomologyFoundations §F.2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [ClassicalAdicEtaleCohomology §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology) (narrower); [VStackSheavesAndLisseCategories §VS1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (wider); [VStackSheavesAndLisseCategories §VS1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (wider).  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Universal local acyclicity (general)

### Universal pro-finite-étale cover

Also: Pro-finite-étale universal cover; X̃ (universal cover).  
For a connected rigid-analytic (or algebraic) space X with geometric base point x, the universal pro-finite-étale cover is the inverse limit X̃=lim(X′,x′) over pointed connected finite étale covers, formed as a diamond (v-sheaf), or as a pro-object; it is a pro-étale π₁^ét(X,x)-torsor over X.

Built on: Étale fundamental group; Diamond; Pro-étale morphism of perfectoid spaces; Galois cover.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AdicEtaleGeometry §A4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry) (narrower).  
Status of the work: planned for AdicEtaleGeometry, after §A1.13.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Universal pro-finite-étale cover (smooth projective curves over K, as a diamond)

### Universally catenary scheme

A locally noetherian scheme X is universally catenary if every scheme locally of finite type over X is catenary. Catenarity means that all saturated chains of specializations with specified endpoints have the same finite length; affine schemes give the corresponding ring notion.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchemeAndStackFoundations §0.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations).  
Status of the work: planned for SchemeAndStackFoundations, after §0.16.  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, *Macaulayfication of Noetherian schemes*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Universally catenary scheme (locally noetherian schemes in the Macaulayfication setting)

### Universally effective epimorphism

In a category with fiber products, a morphism Y→X is an effective epimorphism if X with its map from Y is the coequalizer of Y×_X Y⇉Y. It is universally effective if this remains true after every base change in that category.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [ArcTopologyAndDescent §7.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArcTopologyAndDescent) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as Universally effective epimorphism (qcqs perfect F_p-schemes)

### Universally Japanese scheme

A ring R is universally Japanese if every finitely generated R-algebra A that is a domain has finite integral closure in every finite extension of Frac(A). A scheme is universally Japanese when its affine coordinate rings have this property; the term Nagata additionally incorporates the usual noetherian convention.

Built on: Normalization.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SchemeAndStackFoundations §0.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as Universally Japanese scheme (general)

### Unmixed ideal

Also: Pure-height ideal.  
An ideal I in a noetherian ring is unmixed of height h if every associated prime of R/I has height h. This excludes embedded associated primes of larger height; the instance uses height one in a normal domain.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchemeAndStackFoundations §0.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations); [DeformationAndDerivedPatchingAlgebra §3.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra).  
Status of the work: planned for SchemeAndStackFoundations, after §0.17.  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Pure-height ideal (height-one ideals without embedded associated primes)

### Unobstructed deformation functor

Also: Smooth functor of Artin rings; Unobstructed deformations.  
A functor of Artin rings F (e.g. Def_Y) is unobstructed (smooth) if F(A')→F(A) is surjective for every surjection A'→A of local Artinian k-algebras; it suffices to check small extensions, whose kernel is annihilated by the maximal ideal (or is one-dimensional). If F has a hull, this means the hull is a formal power series ring.

Built on: Deformation functor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [DeformationAndDerivedPatchingAlgebra §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra) (same).  
Needed by 1 paper (not checked):

- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Unobstructed deformation functor (deformations of proper complex varieties)

### Unramified Brauer class

For a regular integral scheme X with function field K, a Brauer class over K is unramified along X if it extends over each codimension-one local ring of X. Where Brauer purity applies this is equivalent to belonging to the image of Br(X)→Br(K), and over a smooth proper variety over a field it gives the usual unramified Brauer subgroup.

Built on: Brauer group; Cohomological Brauer group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [RealSurfacePeriodIndex §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSurfacePeriodIndex) (narrower); [HeightsRationalPointsAndObstructions §2.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower); [HeightsRationalPointsAndObstructions §2.17a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower).  
Needed by 1 paper (not checked):

- [Olivier Benoist, *The period-index problem for real surfaces*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Unramified Brauer class (image of Br(S) in Br(k(S)) for a smooth projective surface)

### Unramified regular local ring

A regular local ring (R,m) is unramified if it is equicharacteristic or is of mixed characteristic (0,p) with p∉m². Equivalently R/pR is regular with p the residue characteristic and with p=0 in residue characteristic zero.

Built on: Mixed-characteristic local ring; Equicharacteristic ring.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [PerfectoidQuotientsPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidQuotientsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, *Grothendieck–Serre in the quasi-split unramified case*, Forum of Mathematics, Pi (2022)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Unramified regular local ring (regular local rings with R/pR regular)

### Valuation ideal

Also: a_λ(v); Graded sequence of valuation ideals.  
For a real valuation v centered at a point x of an integral scheme X and λ∈R_{≥0}, the valuation ideals are a_λ(v)={f∈O_{X,x}:v(f)≥λ} and a_{>λ}(v)={f:v(f)>λ}; they form a decreasing filtration with a_λa_μ⊂a_{λ+μ}, by m_x-primary ideals for λ>0 when x is closed and v>0 on m_x. On affine X one also uses their contractions to the coordinate ring.

Built on: Center of a valuation.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [LocalUniformization §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalUniformization) (narrower).  
Status of the work: planned for LocalUniformization, after §0.3.  
Needed by 1 paper (not checked):

- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Valuation ideal (a_λ(v) and a_{>λ}(v) in O_{X,x} and their contractions to R)

### Valuation retraction

Also: Retraction onto quasi-monomial valuations; Retraction to the dual complex; r_{Y,E}.  
For a log smooth pair (Y,E) over X, the retraction r_{Y,E} sends a valuation v centered on Y to the quasi-monomial valuation at the generic point of the smallest stratum of E containing its center, monomial in local equations z_i of the components through that point with weights v(z_i). It is continuous with r_{Y,E}(v)≤v, compatible with refinement of models, and v is the supremum (limit) of r_{Y,E}(v) over all log smooth models.

Built on: Monomial valuation; Center of a valuation; Simple normal crossing divisor; Resolution of singularities.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Valuation retraction (log smooth models, compatible under refinement)

### Variation of Hodge structure of a smooth projective family

Also: Geometric variation of Hodge structure; Variation of geometric origin; Cohomological variation of Hodge structures.  
For a smooth projective morphism f:X→S of complex varieties, the local system R^kf_*Z modulo torsion, the holomorphic bundle R^kf_*C⊗O_{S^an} with its Gauss–Manin connection, and the Hodge filtration by the subbundles F^p induced fibrewise from the Hodge filtrations of H^k(X_s) form a polarizable integral variation of Hodge structure of weight k. Using a relatively ample class one restricts to primitive cohomology, polarized fibrewise by the Hodge–Riemann form.

Built on: Polarized variation of Hodge structure; Gauss–Manin connection; Derived direct and inverse image; Primitive cohomology; Mixed Hodge structure on algebraic cohomology.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [MordellLawrenceVenkateshPartII §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkateshPartII) (narrower); [MordellLawrenceVenkateshPartII §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkateshPartII) (narrower); [RealSurfacePeriodIndex §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSurfacePeriodIndex) (narrower); [SheafConvolutionOnAbelianVarieties §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties) (narrower); [AbelianSchemesAndArithmeticModuli §A5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower).  
Needed by 1 paper (not checked):

- [Gregorio Baldi, Bruno Klingler, Emmanuel Ullmo, *On the distribution of the Hodge locus*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01226-0): as Cohomological variation of Hodge structures (primitive middle cohomology modulo torsion of the universal smooth hypersurface family)

### Variety of minimal degree

A nondegenerate irreducible projective variety X⊂P^N always satisfies deg X≥codim X+1; it is of minimal degree when deg X=codim X+1=N−dim X+1. P^N itself (degree 1) is of minimal degree.

Built on: Projective degree; Nondegenerate projective variety.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Alex Massarenti, Massimiliano Mella, *Bronowski’s conjecture and the identifiability of projective varieties*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2023-0072): as Variety of minimal degree (general)

### Variety with nondegenerate Gauss map

Also: Nondegenerate Gauss map; Tangentially nondegenerate variety.  
An embedded variety X⊂P^N has nondegenerate Gauss map if its Gauss map, sending a smooth point to its embedded tangent space in G(n,N), is generically finite, i.e. its general fibre is zero-dimensional, equivalently its image has dimension dim X. It does not mean that the image spans the Grassmannian.

Built on: Gauss map; Embedded projective tangent space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Alex Massarenti, Massimiliano Mella, *Bronowski’s conjecture and the identifiability of projective varieties*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2023-0072): as Nondegenerate Gauss map (characteristic zero)

### Vector bundle stack

Also: h¹/h⁰(E^∨); Vector bundle stack of a perfect complex.  
For a perfect complex E of Tor-amplitude [−1,0] on an algebraic stack F, with local presentation E=[E^{−1}→E^0] by locally free sheaves, the vector bundle stack h¹/h⁰(E^∨) is the quotient stack [(E^{−1})^∨/(E^0)^∨] of the total space of (E^{−1})^∨ by the additive action of (E^0)^∨ through the dual differential. Different presentations give canonically equivalent stacks, which glue to a Picard stack over F.

Built on: Perfect complex; Quotient stack; Vector bundle; Algebraic stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VirtualFundamentalClass §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (same); [VirtualFundamentalClass §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (same); [VirtualFundamentalClass §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (wider); [VirtualFundamentalClass §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (wider).  
Needed by 1 paper (not checked):

- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Vector bundle stack (two-term perfect obstruction complexes on moduli stacks)

### Vertex-splitting differential

Also: δ_split; Kontsevich graph complex differential; dual of edge contraction.  
On a graph complex spanned by oriented graphs with internal vertices of valence at least 3 (possibly with external legs), the vertex-splitting differential sends a graph to the sum over its vertices v and over all ways of replacing v by two vertices joined by a new edge and distributing the half-edges at v between them, both new vertices of valence at least 3, of the resulting graphs with the induced orientation (the new edge placed first). It squares to zero and is dual to edge contraction.

Built on: Orientation of a graph.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic operads, quadratic presentations and Koszul duality.  
Needed by 1 paper (not checked):

- [Sam Payne, Thomas Willwacher, *Weight 2 compactly supported cohomology of moduli spaces of curves*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0003): as Vertex splitting differential (graphs with labelled external vertices; new edge first in the ordering)

### Very special parahoric group scheme

A parahoric group scheme over the valuation ring of a nonarchimedean local field is very special if its base change to the completed maximal unramified extension is the parahoric attached to a special vertex there. This is a geometric specialness condition and is stronger than merely being a maximal compact subgroup over the original field.

Built on: Bruhat–Tits building; Parahoric group scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ReductiveGroupsPartII §RG2.3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same).  
Needed by 1 paper (not checked):

- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as Very special parahoric (very special parahoric models over Z_p)

### Virasoro constraint

Also: Virasoro conjecture; Virasoro constraints of Eguchi–Hori–Xiong.  
The Gromov–Witten theory of a target X satisfies the Virasoro constraints if its total descendant potential is annihilated by all Virasoro operators, L_kD_X=0 for every k≥−1. The k=−1 equation is the string equation and k=0 the grading (degree/dilaton) constraint; the Virasoro conjecture asserts the constraints for all smooth projective (compact Kähler) targets.

Built on: Virasoro operator; Total descendant potential.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GromovWittenTheory, after §8.4.  
Needed by 1 paper (not checked):

- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Virasoro constraint (nonequivariant total descendant potentials of compact Kähler targets)

### Virasoro operator

Also: Virasoro operators L_k; Givental Virasoro operators.  
In Givental's formalism, put l_{−1}=z^{-1}, l_0 the grading operator and l_k=l_0(zl_0)^k for k≥1; these infinitesimal symplectic operators satisfy Virasoro commutation relations. The Virasoro operators are their quantizations corrected by central constants, L_k=l̂_k+δ_{k,0}·(1/4)str(1/4−μ^2), acting on the Fock space and satisfying [L_m,L_n]=(m−n)L_{m+n} for m,n≥−1, up to the sign convention.

Built on: Grading operator; Quantization of a quadratic Hamiltonian; Fock space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for GromovWittenTheory, after §8.4.  
Needed by 1 paper (not checked):

- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Virasoro operator (k≥−1, c_k=0 for k≠0, c_0=χ(X)/16+str(μμ^*)/4)

### Virtual canonical bundle of a d-critical locus

Also: Canonical bundle of a d-critical locus; K_{X,s}; K_X^{vir}.  
For a d-critical locus (X,s), K_{X,s} is the line bundle on X_red, unique up to canonical isomorphism, with isomorphisms K_{X,s}|_{R_red}≅i^*(K_U^{⊗2})|_{R_red} for each critical chart (R,U,f,i), compatible with embeddings of charts through the squared determinant of the normal bundle and the determinant of the nondegenerate normal Hessian. An orientation of (X,s) is a square root of K_{X,s}.

Built on: d-critical locus; Canonical bundle; Square root of a line bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Virtual canonical bundle (analytic d-critical loci; on Lagrangian intersections K≅(K_L⊗K_M)|_{X_red})

### Virtual dimension of a local ring

Also: vdim.  
For a noetherian local ring R with completion Q/I and Q a complete regular local ring, its virtual dimension is vdim(R)=dim Q−μ_Q(I), where μ is the minimal number of ideal generators. This is independent of the regular presentation and can be negative, unlike Krull dimension.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PurityForFlatCohomology §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology) (same).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Virtual dimension (general)

### Virtual pullback

Also: Virtual Gysin map; Virtual pull-back; Manolache virtual pullback.  
Let f:F→G be a Deligne–Mumford type morphism of algebraic stacks with a perfect relative obstruction theory φ:E→L_{F/G}. For G′→G with F′=F×_G G′, the virtual pullback f^!_E:A_k(G′)→A_{k+r}(F′), r=rank E, specializes a cycle to the normal cone C_{F′/G′} inside the pulled-back relative intrinsic normal cone, embeds it via φ into the vector bundle stack h¹/h⁰(E^∨), and intersects with the zero section (inverse of flat pullback along the vector bundle stack). It uses Kresch Chow groups and gives the virtual class as f^![G] when G is pure-dimensional.

Built on: Intrinsic normal cone; Vector bundle stack; Chow group; Perfect obstruction theory; Refined Gysin map; Normal cone.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VirtualFundamentalClass, after §9.2.  
Needed by 1 paper (not checked):

- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Virtual pullback (pullback along the punctured-map moduli over the Artin-fan moduli)

### Virtual resolution

Also: Virtual resolution of a graded module.  
For a smooth toric variety X with Cox ring S and irrelevant ideal B, and a finitely generated Pic(X)-graded S-module M, a virtual resolution of M is a complex 0←F_0←F_1←⋯←F_n←0 of finitely generated graded free S-modules whose sheafification is a locally free resolution of the sheaf M̃ on X; equivalently, its homology in positive degrees and the discrepancy between H_0 and M in degree zero are B-torsion. Its length is the largest i with F_i≠0.

Built on: Cox ring; Irrelevant ideal; Sheafification of a Cox-graded module; Saturation of a module with respect to an ideal.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Virtual resolution (Pic(X)-graded free Cox-ring complexes on toric varieties and stacks)

### Virtual tangent bundle

Also: Virtual tangent class; Tangent class of an lci scheme.  
For a scheme X admitting a regular closed embedding into a smooth scheme Y (an lci scheme), its virtual tangent bundle is the class T_X=[T_Y|_X]−[N_{X/Y}] in the Grothendieck group K^0(X) of vector bundles. It is independent of the embedding and equals [T_X] for smooth X; relative versions T_f are defined in the same way for lci morphisms.

Built on: Regular immersion; Normal cone; Vector bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [StableReductionPartII §5.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII) (narrower).  
Status of the work: planned for VirtualFundamentalClass, after §7.6.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Virtual tangent bundle (lci fibre products M^∨×_B M of smooth-over-smooth maps: p_1^*T_{M^∨}+p_2^*T_M−q^*T_B)

### Voevodsky category of effective motives

Also: DM^eff(k;R); Effective motivic category; Triangulated category of effective motives.  
For a field k (usually perfect) and a ring R, DM^eff(k;R) is the localization of the derived category of Nisnevich sheaves of R-modules with transfers on Sm_k at the maps R_tr(X×A¹)→R_tr(X) for smooth X (equivalently, the full subcategory of A¹-local complexes), a tensor triangulated category with R_tr(X)⊗R_tr(Y)=R_tr(X×Y). The motive of a smooth X is M(X)=R_tr(X).

Built on: Presheaf with transfers; Nisnevich topology; Derived infinity-category; Affine-line invariance.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCycles §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (same).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Effective motivic category (coefficients R, Nisnevich topology)

### Volume of a valuation

Also: vol(v); Volume of a graded sequence of ideals.  
For an n-dimensional normal singularity x∈X and a real valuation v centered at x, vol(v)=limsup_{m→∞}ℓ(O_{X,x}/a_m(v))/(m^n/n!), with ℓ the length; the limsup is a limit and equals the multiplicity of the graded sequence a_•(v). It is homogeneous of degree −n, vol(cv)=c^{−n}vol(v).

Built on: Valuation ideal; Center of a valuation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: birational and projective geometry: varieties of minimal degree and Gauss maps, numerical cycle classes and b-divisors, Cremona groups, motivic integration on arc spaces, and algebraic K-stability.  
Needed by 1 paper (not checked):

- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Volume of a valuation (valuations centered at a closed point of a normal variety)

### W-constraints

Also: W-algebra constraints; Virasoro constraints (r=2); String equation.  
A partition function Z (a formal series in times with a genus expansion) satisfies W-constraints for a representation of a W-algebra by differential operators on formal series if Z is annihilated by a specified half of the modes, W^i_kZ=0 for 1≤i≤r and k≥k_0(i) (for r=2 the Virasoro constraints L_kZ=0, k≥−1); the lowest mode of the top generator gives the string equation. Typically these constraints determine Z uniquely among genus-expansion series.

Built on: W-algebra; Dilaton shift; Genus expansion; Heisenberg vertex algebra.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [GromovWittenTheory §8.4 String, dilaton and divisor equations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory).  
Status of the work: planned for GromovWittenTheory, after §8.4.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as W-constraint (H^i_kZ=0 for 1≤i≤r, k≥−i+2, with dilaton-shifted twisted modes; string equation H^r_{−r+2}Z=μZ)
