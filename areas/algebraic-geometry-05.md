# Algebraic geometry: definitions 401 to 500 of 1332

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Almost Cartier divisor

Also: Generalized Cartier divisor.  
On an S₂ scheme that is Gorenstein in codimension one, an almost Cartier divisor is a rank-one reflexive fractional O_X-module that is invertible off a closed subset of codimension at least two. The group operation is tensor product followed by reflexive hull, and it is Q-Cartier when a positive reflexive tensor power is invertible.

Built on: Serre condition; Reflexive sheaf.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SchemeAndStackFoundations, after §3.4.  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Almost Cartier divisor (canonical fractional sheaves on S₂, G₁ schemes and their Q-Cartier powers)

### Almost commuting pair

Also: c-pair; Pairs with central commutator; Components Z^2_G(c).  
For a reductive group G with covering G̃=G^sc×Z(G)°→G and c in its finite central kernel (identified with π_1(G^der)), a c-pair is a pair (x,y) in G̃ with commutator c; commuting pairs in G whose lifts have commutator c form an open and closed part C^2_G(c) of the commuting scheme (and Z^2_G(c) of the commuting stack). For a semisimple c-pair, a maximal torus S_c of its simultaneous centralizer has conjugacy class independent of the pair (Borel–Friedman–Morgan), with L_c=C_G(S_c) a Levi subgroup.

Built on: Derived subgroup of an algebraic group; Commuting scheme; Derived commuting stack; Levi subgroup.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SurfaceGroupCharacterVarieties, after §4.3.  
Needed by 1 paper (not checked):

- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Almost commuting pair (components of the commuting stack and attached Levi data)

### Almost finite projective module

Also: Almost finitely generated projective module.  
Over an almost algebra A in a fixed almost setup (V,m), a module P is almost finite projective if for every η∈m there are a finite n and maps P→Aⁿ→P whose composite is η times the identity. Thus finite free factorizations are required only up to arbitrarily small scalar multiples in the distinguished ideal.

Built on: Almost algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P0.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same).  
Needed by 1 paper (not checked):

- [Yves André, *Le lemme d’Abhyankar perfectoïde*, Publications Mathématiques de l'IHÉS (2018)](https://pmihes.centre-mersenne.org/volume/PMIHES_2018__127_/): as Almost finite projective module (almost modules over the algebras in almost purity)

### Almost finitely presented module

Fix an almost setup (V,m) and an almost algebra A represented by an ordinary algebra R. In the approximation convention, an almost A-module M represented by N is almost finitely presented if for every ε∈m there is a finitely presented R-module P_ε and a map P_ε→N whose kernel and cokernel are annihilated by ε. This condition is interpreted modulo almost-zero modules and is independent of the representative in the usual almost setup.

Built on: Almost algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P0.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Perfectoid spaces*, Publications mathématiques de l'IHÉS 116 (2012), 245–313](https://arxiv.org/abs/1111.4914): as Almost finitely presented module (almost finite presentation via arbitrarily small kernel and cokernel errors)

### Almost flat module

For an almost algebra A, an almost A-module M is almost flat if the functor M⊗_A− on almost modules is exact. Equivalently its higher Tor objects vanish in the almost category. For ordinary representatives this means the corresponding Tor groups are annihilated by the defining almost ideal.

Built on: Almost algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P0.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Perfectoid spaces*, Publications mathématiques de l'IHÉS 116 (2012), 245–313](https://arxiv.org/abs/1111.4914): as Almost flat module (flatness internal to the almost module category)

### Almost unramified algebra

An almost A-algebra B is almost unramified, in the separable-algebra convention, if multiplication B⊗_A B→B identifies B with a direct algebra factor: B⊗_A B≅B×C with multiplication the projection. All tensor products and decompositions are in the fixed almost category.

Built on: Almost algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PerfectoidSpaces §P0.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same); [PerfectoidSpaces §P0.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same).  
Needed by 1 paper (not checked):

- [Yves André, *Le lemme d’Abhyankar perfectoïde*, Publications Mathématiques de l'IHÉS (2018)](https://pmihes.centre-mersenne.org/volume/PMIHES_2018__127_/): as Almost unramified algebra (separable-algebra convention in the almost category)

### Ample vector bundle

A vector bundle E of finite rank on a scheme X proper over a field (or a noetherian scheme) is ample if the tautological quotient line bundle O(1) on the projective bundle P(E)=Proj Sym E of rank-one quotients is ample; equivalently, for every coherent F, F⊗Sym^mE is globally generated for m≫0. In the convention where P(F) parametrizes lines, this is O(1) on P(E^∨).

Built on: Projective bundle; Vector bundle; Relatively ample divisor.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [VectorBundlesAndIsocrystals §Tensor global ampleness and rational-local ampleness](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §1.7.  
Needed by 1 paper (not checked):

- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Ample vector bundle (normal bundles N_{X/A} of subvarieties of abelian varieties)

### Analytic Banach ring

Also: Banach ring free of trivial spectrum.  
A commutative Banach ring A is analytic in the spectrum convention if every completed residue field H(x), for x∈M(A), is nondiscrete. This is a pointwise condition on the spectrum and does not require the existence of one globally chosen topologically nilpotent unit.

Built on: Berkovich spectrum; Completed residue field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCyclesPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII) (same); [TropicalAndBerkovichArithmetic §0.27](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Analytic Banach ring (general)

### Analytic ring

Also: Analytic ring in the sense of Clausen–Scholze.  
An analytic ring is a condensed ring A with a functor S↦A[S]^▷ from extremally disconnected profinite sets to condensed A-modules (the completed free modules), with natural maps A[S]→A[S]^▷, preserving finite products (empty set to 0), such that for every complex C of direct sums of modules A[T]^▷ the map RHom_A(A[S]^▷,C)→RHom_A(A[S],C) is an equivalence. Examples are the solid integers Z_■ and the analytic rings (A,A⁺)_■ attached to Huber pairs.

Built on: Derived infinity-category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VStackSheavesAndLisseCategories §Analytic measures and complete modules](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (same); [AnalyticStacks §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStacks) (same); [AnalyticStacks §2.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStacks) (same).  
Needed by 1 paper (not checked):

- [Veronika Ertl, Alberto Vezzani, *Berthelot’s conjecture via homotopy theory*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0021): as Analytic ring (the analytic ring attached to an affinoid Huber pair)

### Anisotropic variety

Also: p-anisotropic variety; p-isotropic variety (negation).  
Fix a prime p. A variety X over a field k (in practice smooth projective) is p-anisotropic if the degree [k(x):k] of every closed point x∈X is divisible by p, equivalently p divides the index ind(X), equivalently the degree map CH_0(X)/p→Z/p is zero; otherwise X is p-isotropic. The property depends on k and may be lost under field extension.

Built on: Index of a variety; Chow group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §0.7.  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Anisotropic variety (smooth projective varieties over the ground field, fixed prime p)

### Anticanonical model

Also: Proj of the anticanonical ring.  
For a normal projective variety X (or a projective morphism f:X→S) whose anticanonical ring R(X,−K_X)=⊕_{m≥0}H^0(X,O_X(−mK_X)) (relatively ⊕_m f_*O_X(−mK_{X/S})) is finitely generated, the anticanonical model is Proj of this ring with the induced rational map from X. When −K_X is big and semiample (e.g. on a weak Fano variety) it is a morphism, the contraction of the −K_X-trivial curves.

Built on: Section ring; Canonical divisor; Semiample divisor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §3.4.  
Needed by 1 paper (not checked):

- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Anticanonical model (blowup Ỹ of a nodal Fano threefold, absolute and relative; its anticanonical morphism is the contraction π:Ỹ→X)

### Area statistic of a rational Dyck path

Also: area.  
For a rational (a,b)-Dyck path P in the b×a rectangle, area(P) is the number of unit lattice squares lying entirely between P and the diagonal y=(a/b)x. For coprime a,b it ranges from 0 to (a−1)(b−1)/2.

Built on: Rational Dyck path.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MacdonaldParkingFunctions §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MacdonaldParkingFunctions).  
Status of the work: planned for MacdonaldParkingFunctions, after §1.1.  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Area statistic (general)

### Arithmetic locally symmetric variety

An arithmetic locally symmetric variety is an arithmetic quotient Γ\D of a Hermitian symmetric domain D, equipped with its canonical algebraic structure from the arithmetic quotient theorem. For neat Γ it is smooth, and choosing a connected domain and its stabilizing arithmetic subgroup gives the connected version.

Built on: Hermitian symmetric domain; Arithmetic subgroup; Neat subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraVarieties §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower); [ShimuraVarieties §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same); [ShimuraVarieties §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Arithmetic locally symmetric variety (neat arithmetic quotients of a connected Hermitian symmetric domain)

### Arithmetic quotient

For a connected semisimple real group G arising from a rational algebraic group, an arithmetic subgroup Γ and a compact subgroup M, an arithmetic quotient is Γ\G/M. It has its natural real analytic orbifold structure; when the action is free, for example for suitable torsion-free Γ, it is a real analytic manifold.

Built on: Arithmetic subgroup; Homogeneous space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AdelicAlgebraicGroups §4.4 Double cosets and level topology](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower).  
Status of the work: planned for AdelicAlgebraicGroups, after §3.6.  
Needed by 1 paper (not checked):

- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Arithmetic quotient (torsion-free arithmetic quotients with arbitrary compact isotropy M)

### Artin conductor of a constructible complex

Also: Artin conductor.  
For a constructible complex F on a smooth curve and a closed point y, its Artin conductor is a_y(F)=rank(F_generic)−rank(F_y)+Sw_y(F_generic), using the geometric generic point of the strict local curve and its inertia action. Ranks and Swan conductors are alternating for complexes; for the extension j_*V of a local system this recovers codim(V^I)+Sw(V).

Built on: Swan conductor; Rank of a perfect complex.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ArithmeticGaloisRepresentations §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower).  
Status of the work: planned for ArithmeticGaloisRepresentations, after §3.2.  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Artin conductor (general)

### Artin cone

Also: A_P.  
For a toric monoid P, the Artin cone is the quotient stack A_P=[Spec k[P]/Spec k[P^gp]] of the affine toric variety by its dense torus, with the log structure descended from the toric log structure; it has one point for each face of the cone Hom(P,R_{≥0}), and A_N=[A^1/G_m].

Built on: Toric monoid; Quotient stack; Toric variety; Logarithmic structure; Algebraic stack.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ToroidalEmbeddings, after §1.1.  
Needed by 1 paper (not checked):

- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Artin cone (over C)

### Artin–Mazur formal group

Also: Φ^n_X; Artin–Mazur formal Lie group; Formal Picard group (n=1); Formal Brauer group (n=2).  
For a proper scheme X over a field k and n≥1, Φ^n_X is the functor on Artinian local k-algebras S with residue field k given by S↦Ker(H^n_ét(X×_k S,G_m)→H^n_ét(X,G_m)). Under vanishing hypotheses (for instance H^0(X,O_X)=k, H^i(X,O_X)=0 for 0<i<n and H^{n+1}(X,O_X)=0) it is pro-representable by a commutative formal Lie group of dimension dim_k H^n(X,O_X); n=1 gives the formal Picard group and n=2 the formal Brauer group.

Built on: Étale cohomology; Multiplicative group sheaf; Formal Lie group.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [K3SurfacesAndSymplecticBoundedness §2.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3SurfacesAndSymplecticBoundedness); [K3SurfacesAndSymplecticBoundedness §6.0a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3SurfacesAndSymplecticBoundedness); [K3SurfacesAndSymplecticBoundedness §Part II §formal-Brauer.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/K3SurfacesAndSymplecticBoundedness).  
Status of the work: planned for CrystallineCohomologyPartII, after §0.8.  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Artin–Mazur formal group (proper X over an algebraically closed field of characteristic p with the stated vanishing; Calabi–Yau n-folds)

### Artin–Schreier sheaf

For a finite field k of characteristic p and nontrivial additive character ψ:k→Q_lbar×, l≠p, the Artin–Schreier sheaf L_ψ is the rank-one lisse summand of the pushforward of the constant sheaf under u↦u^{|k|}−u selected by ψ. Choose the character/eigensummand convention so that geometric Frobenius at x∈k_m has trace ψ(Tr_{k_m/k}x). Pullback along a function f gives the additive-character sheaf L_{ψ(f)}.

Built on: Finite locally constant étale sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FourierDeligneTransform §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierDeligneTransform) (same); [FourierDeligneTransform §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FourierDeligneTransform) (wider).  
Needed by 1 paper (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Artin–Schreier sheaf (rank-one additive-character sheaf on A^1 over F_p)

### Associated graded ring of a valuation

Also: gr_v R; Associated graded algebra of a valuation filtration.  
For a ring R with a real valuation v (more generally a decreasing multiplicative R-indexed filtration F^λ), the associated graded ring is gr_vR=⊕_{λ≥0}a_λ(v)/a_{>λ}(v) with multiplication induced from R, graded by the value semigroup. For a graded ring R=⊕R_m such as a section ring one filters each piece and obtains a bigraded algebra; finite generation of gr_vR is the key condition for degenerations.

Built on: Valuation ideal; Section ring.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GroebnerGeometry §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroebnerGeometry) (narrower).  
Status of the work: planned for LocalUniformization, after §0.3.  
Needed by 1 paper (not checked):

- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Associated graded algebra (valuation filtrations of local or affine rings and of section rings (section degree and valuation degree))

### Asymptotically conical Kähler metric

Also: AC Kähler metric; asymptotically conical Riemannian metric; asymptotic cone.  
A complete Kähler manifold (W,g,J) is asymptotically conical, with asymptotic cone a Kähler cone (C,g_0,J_0), if there are a compact K⊂W, R>0 and a diffeomorphism Φ:{r>R}→W∖K such that |∇^j_{g_0}(Φ^*g−g_0)|_{g_0}=O(r^{−λ−j}) and |∇^j_{g_0}(Φ^*J−J_0)|_{g_0}=O(r^{−λ'−j}) for all j≥0 and some rates λ,λ'>0. Authors differ on whether one rate or separate rates for g and J are used, and on the precise decay required.

Built on: Kähler cone metric; Complete Riemannian manifold; Kähler form.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PositiveMass §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PositiveMass) (narrower).  
Status of the work: planned for a new roadmap: Ricci-flat manifolds and special holonomy: Calabi–Yau cones and asymptotically conical and cylindrical Calabi–Yau manifolds, G₂-manifolds and twisted connected sums, and compact hyperkähler manifolds.  
Needed by 1 paper (not checked):

- [Chi Li, Zhengyi Zhou, *Kähler compactification of \(\mathbb{C}^{n}\) and Reeb dynamics*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01377-2): as Asymptotically conical Kähler metric (separate positive rates λ1, λ2 for g and J, all derivatives)

### Atlas of an algebraic stack

Also: smooth atlas; smooth presentation; étale atlas; presentation.  
An atlas (smooth presentation) of a stack X is a morphism U→X from a scheme (or algebraic space) U that is representable by algebraic spaces, smooth and surjective; it is an étale atlas if it is moreover étale. Surjectivity means that every field-valued point of X lifts to U after a field extension, equivalently that every base change U×_X T→T is surjective.

Built on: Representable morphism of stacks; Smooth morphism; Étale morphism; Algebraic stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 1 paper (not checked):

- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Atlas (smooth atlases by schemes; étale atlases for Deligne–Mumford stacks)

### Attracting set

Also: attracting locus Att_C(F); Białynicki-Birula cell; full attracting set; order on fixed components.  
For a torus A acting on X, a chamber C and a component F of X^A, Att_C(F)={x∈X: lim_{z→0}σ(z)·x exists and lies in F} for any cocharacter σ in C; for smooth X it is a locally closed affine bundle over F (Białynicki-Birula). The order on fixed components is generated by F′≤F when the closure of Att_C(F) meets F′, and the full attracting set of F consists of points joined to F by chains of closures of attracting sets.

Built on: Chamber of a torus action; Group scheme action.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CountingBundlesAndHallAlgebrasOfCurves §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Status of the work: planned for WeakFactorizationOfBirationalMaps, after §1.4.  
Needed by 1 paper (not checked):

- [Tommaso Maria Botta, Richárd Rimányi, *Bow varieties: Stable envelopes and their 3d mirror symmetry*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0002): as Attracting set (with the derived sets Att^{≤}_C(F), X^{≥F}, X^{>F})

### Attractive line bundle

Also: attracting line bundle; good line bundle; A-degree of a line bundle.  
For a torus A⊂T acting on X with a chamber C, a line bundle L on E_T(X) is attractive if for every component F of X^A the A-degree of i_F^*L (the part of its quadratic form quadratic in the A-directions) equals that of Θ(N^−_{F/X}), the elliptic Thom sheaf of the repelling part of the normal bundle. L is good if it agrees with an attractive line bundle up to line bundles pulled back from the base E_T(pt).

Built on: Elliptic Thom sheaf; K-theoretic polarization; Equivariant elliptic cohomology; Chamber of a torus action; Invertible sheaf.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: brane diagrams, bow varieties and attractive line bundles for elliptic stable envelopes.  
Needed by 1 paper (not checked):

- [Tommaso Maria Botta, Richárd Rimányi, *Bow varieties: Stable envelopes and their 3d mirror symmetry*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0002): as Attractive line bundle (good line bundles built from a polarization)

### Azumaya algebra

An Azumaya algebra on a scheme X is an O_X-algebra which étale-locally is a matrix algebra of positive finite rank. Equivalently, it is faithful and finite locally free as a module, and the map A⊗Aᵒᵖ→End_OX(A) induced by left and right multiplication is an isomorphism.

Built on: Vector bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §2.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Azumaya algebra (general)

### A¹ weak equivalence

Also: motivic weak equivalence; A¹-equivalence.  
A map F→G of (pointed) simplicial presheaves on Sm_k is an A¹ weak equivalence if Map_*(G,Z)→Map_*(F,Z) is a weak equivalence of simplicial sets for every A¹-local object Z. These are the weak equivalences of the A¹-localized model structure; they include the local weak equivalences and the projections U×A¹→U.

Built on: A¹-local object; Simplicial mapping space; Local weak equivalence.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchemeKTheoryOperations §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperations).  
Status of the work: planned for SchemeKTheoryOperations, after §6.9.  
Needed by 1 paper (not checked):

- [Jean Fasel, *Suslin’s cancellation conjecture in the smooth case*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0076): as A¹ weak equivalence (pointed simplicial presheaves on Sm_k)

### A¹-connected variety

Also: A¹-connectedness; A¹-chain connected variety.  
A smooth variety X over k is A¹-connected if its sheaf of A¹-connected components π_0^{A¹}(X), the Nisnevich sheaf associated with U↦[U,X]_{A¹} in the unstable A¹-homotopy category, is the point sheaf. For smooth proper X, Asok–Morel show this is equivalent to X(L)/R being a single point for every finitely generated separable extension L/k.

Built on: Unstable A¹-homotopy category; A¹-homotopy sheaf; R-equivalence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Jan Lange, Stefan Schreieder, *On the rationality problem for low degree hypersurfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10016): as A^1-connected variety (smooth proper varieties; characterized by separable R-triviality)

### A¹-homotopy sheaf

Also: unstable A¹-homotopy sheaf; motivic homotopy sheaf π_i^{A¹}.  
For a pointed simplicial presheaf Y on Sm_k and i≥0, π_i^{A¹}(Y) is the Nisnevich sheaf associated with U↦[S^i∧U_+,Y]_{A¹}, maps in the pointed unstable A¹-homotopy category; it is a sheaf of groups for i≥1 and of abelian groups for i≥2. Morel showed π_{n−1}^{A¹}(A^n∖0)≅K^{MW}_n for n≥2.

Built on: Unstable A¹-homotopy category; Pointed representable presheaf; Nisnevich topology.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Jean Fasel, *Suslin’s cancellation conjecture in the smooth case*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0076): as A¹-homotopy sheaf (π_d^{A¹}(A^d−0), d≥3, as a sheaf of abelian groups)

### A¹-local object

Also: A¹-local space; A¹-local simplicial presheaf.  
A (pointed) simplicial presheaf Z on Sm_k is A¹-local if it is fibrant in the Nisnevich-local injective model structure and for every U∈Sm_k the projection U×A¹→U induces a weak equivalence Z(U)→Z(U×A¹); equivalently Z is local, in Bousfield's sense, with respect to these projections.

Built on: Local injective model structure; Category of smooth schemes; Affine-line invariance; Simplicial mapping space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SchemeKTheoryOperations, after §6.9.  
Needed by 1 paper (not checked):

- [Jean Fasel, *Suslin’s cancellation conjecture in the smooth case*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0076): as A¹-local object (pointed simplicial presheaves on Sm_k)

### Baker–Campbell–Hausdorff formula

Also: BCH law; Baker–Campbell–Hausdorff law; Hausdorff series; BCH formula.  
The Baker–Campbell–Hausdorff (Hausdorff) series is the formal power series H(X,Y)=log(exp X·exp Y) in two non-commuting variables over Q; it is a Lie series, H(X,Y)=X+Y+½[X,Y]+(1/12)([X,[X,Y]]+[Y,[Y,X]])+⋯, each homogeneous term a rational combination of iterated brackets. For a Lie algebra over a complete normed field of characteristic zero it converges on a neighbourhood of 0 (over an ultrametric field on a suitable lattice ball) and defines a local group law.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [LieGroups §3.3 The Baker–Campbell–Hausdorff series](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups) (narrower); [ScatteringDiagrams §0.4 Algebraic exponential groups](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ScatteringDiagrams) (narrower).  
Status of the work: planned for LieGroups, after §3.3.  
Needed by 1 paper (not checked):

- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Baker–Campbell–Hausdorff law (convergent restriction to a small ball in a p-adic Lie algebra)

### Balancing condition

Also: tropical balancing condition; balanced polyhedral current; zero-tension condition.  
For weighted cells σ⊃τ with τ of codimension one in σ, the weight quotient μ_σ/μ_τ determines a normal vector n_{σ,τ}∈N_σ/N_τ pointing into σ. A polyhedral current Σ_σα_σ∧[σ,μ_σ] is balanced at τ if Σ_{σ⊃τ}(∂φ/∂n_{σ,τ})α_σ|_τ=0 for every linear function φ constant on τ; with constant coefficients this says Σ_{σ⊃τ}n_{σ,τ}∈N_τ, the classical balancing of tropical cycles (lattice normals and integer weights in the rational case).

Built on: Polyhedral current; Polyhedral weight; Polyhedral complex.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TropicalAndBerkovichArithmetic §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §4.4.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Balancing condition (polyhedral currents subordinate to a complex, with linear functions L)

### Balmer spectrum

Also: Tensor triangular spectrum; Spc(K).  
For an essentially small tensor triangulated category K, Spc(K) is the set of prime thick tensor ideals with the topology whose closed sets are Z(S)={P : S∩P=∅} for families S of objects; the supports supp(X)={P : X∉P} form a basis of closed sets. A tensor-exact functor F:K→L induces a continuous map Spc(L)→Spc(K), Q↦F^{-1}(Q).

Built on: Prime thick tensor ideal; Tensor triangulated category.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap TensorTriangularGeometryDictionary ([pull request #6567](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6567), open).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Balmer spectrum (spectra of compact motivic categories)

### Base change for higher direct images

Also: Cohomology and base change; Cohomology commuting with base change.  
For f:Y→S, a sheaf (or complex) F on Y and a cartesian square with g:S'→S and g':Y'=Y×_S S'→Y, there is a canonical base change map g^*R^qf_*F→R^qf'_*(g'^*F); R^qf_*F commutes with base change if this canonical map is an isomorphism for all g. For f proper and F coherent and flat over S this is governed by the cohomology and base change theorem, and holds in every degree when all R^qf_*F are locally free.

Built on: Derived direct image.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [JacobianChallenge §C.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallenge) (same); [SchemeAndStackFoundations §2.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 1 paper (not checked):

- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Cohomology and base change compatibility (R^qf_*Ω^p_{Y/S} for flat proper families, canonical map an isomorphism)

### Base change of a relative dualizing object

In a cartesian square with f:X→S and f′:X′→S′, the exceptional base-change transformation gives b_X^*f^!1_S→f′^!1_S′, hence b_X^*ω_f→ω_f′. Pulling back cohomology classes and composing with this map defines base change in relative dualizing cohomology, with supports pulled back as well; compatible specified triangles carry the induced map on their cofibers.

Built on: Relative dualizing object; Derived inverse image; Exceptional inverse image; Cofiber; Local cohomology of a quasi-coherent sheaf.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EtaleCohomologyFoundations §F.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations); [VStackSheavesAndLisseCategoriesPartII §7.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategoriesPartII).  
Status of the work: planned for EtaleCohomologyFoundations, after §F.5.  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Base change in dualizing cohomology (étale dualizing cohomology and compatible defect triangles)

### Base change of a rigid-analytic space

For a complete valued extension L/K and a rigid-analytic K-space X, base change X_L is the fiber product X×_{Spa(K,O_K)}Spa(L,O_L). It is constructed locally using completed tensor products of affinoid algebras and glued over affinoid charts.

Built on: Completed algebraic closure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GaloisActionOnEtaleCohomology §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaloisActionOnEtaleCohomology) (same); [AdicSpacesPartII §R0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (wider); [AdicEtaleGeometry §A1.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry) (same); [AdicSpacesPartIII §R2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower).  
Needed by 1 paper (not checked):

- [Bogdan Zavyalov, *Mod-p Poincaré Duality in p-adic analytic geometry*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.2): as Geometric base change of a rigid-analytic space (L=C, the completed algebraic closure)

### Base locus

Also: Base locus of a linear system; Bs|L|.  
For a line bundle L on a variety (or proper over a base S), the base locus Bs|L| is the closed subset where all global (resp. relative global) sections of L vanish, equivalently the intersection of all divisors of the complete linear system |L|; scheme-theoretically it is defined by the image of H⁰(X,L)⊗L^{-1}→O_X. L is globally generated exactly when the base locus is empty.

Built on: Invertible sheaf; Relatively globally generated line bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower); [EnriquesSurfaces §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfaces) (narrower); [HeightsRationalPointsAndObstructions §0.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §3.4.  
Needed by 1 paper (not checked):

- [Ryo Yamagishi, *Moduli of G-constellations and crepant resolutions II: The Craw–Ishii conjecture*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0028): as Base locus (line bundles on resolutions over the affine quotient V/G, where relative and global formulations agree)

### Basic punctured map

Also: Minimal punctured map; Basic stable log map; Minimal log map; Basic log structure.  
A punctured (or log) map over an fs log point with tropical type τ is basic if the natural map from the basic monoid Q_τ to the base characteristic monoid is an isomorphism, where Q_τ is the fine saturated monoid dual to the cone of all tropical maps of type τ (vertex positions in the prescribed cones, edge lengths in R_{≥0}, subject to h(v′)−h(v)=ℓ_e u_e and the puncture conditions); equivalently its base tropical family is universal for type τ. A family is basic if it is basic at every geometric point of the base.

Built on: Punctured map; Tropical map; Fine saturated log structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: toric, logarithmic and tropical geometry: toric stacks, toric degenerations and integral tropical manifolds, logarithmic and punctured Gromov–Witten theory, δ-forms and skeleta of Berkovich spaces.  
Needed by 1 paper (not checked):

- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Basic punctured map (basic stable punctured maps to Σ(X)-type targets)

### Batalin–Vilkovisky algebra

Also: BV algebra; BV operator Δ; dgBV algebra; differential graded Batalin–Vilkovisky algebra.  
A Batalin–Vilkovisky algebra is a graded commutative algebra (V,∧) with an operator Δ of odd degree (±1 by convention), Δ^2=0, Δ(1)=0, that is a differential operator of order two; the bracket [v,w]=(−1)^{|v|}(Δ(v∧w)−Δv∧w−(−1)^{|v|}v∧Δw) then makes V a Gerstenhaber algebra. A dgBV algebra has in addition a degree-one derivation ∂̄ of ∧ with ∂̄^2=0 and ∂̄Δ+Δ∂̄=0.

Built on: Poisson algebra.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DGFloer §Out of scope](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGFloer).  
Status of the work: planned for DGAInfinity, after §8.1.  
Needed by 1 paper (not checked):

- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Batalin-Vilkovisky algebra (polyvector-field BV and dgBV algebras, degree-one Δ)

### BCM-rational ring

Also: BCM-rationality; Perfectoid BCM-rationality.  
A complete noetherian local ring (R,m) of dimension d is BCM-rational if it is Cohen–Macaulay and H^d_m(R)→H^d_m(B) is injective for every perfectoid big Cohen–Macaulay R⁺-algebra B (BCM_B-rational for one fixed B). It is the mixed-characteristic analogue of F-rationality and of rational singularities.

Built on: Big Cohen–Macaulay algebra; Local cohomology of a quasi-coherent sheaf; F-rational ring.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: singularities in positive and mixed characteristic: tight closure and F-singularities, big Cohen–Macaulay test ideals, BCM- and plus-rationality, and perfectoid purity.  
Needed by 1 paper (not checked):

- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as BCM-rationality (complete local rings, all perfectoid BCM R⁺-algebras)

### BCM-regular pair

Also: BCM-regularity; Perfectoid BCM-regularity; BCM-regular ring.  
Let (R,m) be a complete normal local domain of dimension d and Δ an effective Q-divisor with K_R+Δ Q-Cartier. For a big Cohen–Macaulay R⁺-algebra B, (R,Δ) is BCM_B-regular if H^d_m(R(K_R))→H^d_m(R⁺(K_R+Δ)⊗_{R⁺}B) is injective, equivalently the BCM test ideal τ_B(R,Δ) is R; it is BCM-regular if this holds for every perfectoid big Cohen–Macaulay R⁺-algebra B, and R is BCM-regular if (R,0) is. It is the mixed-characteristic analogue of strong F-regularity and of klt singularities.

Built on: Big Cohen–Macaulay algebra; Big Cohen–Macaulay test ideal; Weakly BCM-regular ring; Q-Gorenstein scheme; Rational Cartier divisor; Canonical divisor; Local cohomology of a quasi-coherent sheaf.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: singularities in positive and mixed characteristic: tight closure and F-singularities, big Cohen–Macaulay test ideals, BCM- and plus-rationality, and perfectoid purity.  
Needed by 1 paper (not checked):

- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as BCM-regularity (pairs (R,Δ) with K_R+Δ Q-Cartier; for Q-Gorenstein R equal to weak BCM-regularity)

### Behrend function

Every scheme or algebraic stack X of finite type over C has a canonical constructible function ν_X:X(C)→Z (Behrend), the local Euler obstruction of the signed support cycle of its intrinsic normal cone. For X=Crit(f) in a smooth n-dimensional U, ν_X(x)=(−1)^n(1−χ(MF_x(f))); for smooth X of dimension n, ν_X=(−1)^n; and for a smooth morphism U→X of relative dimension d, ν_U=(−1)^dν_X|_U.

Built on: Constructible function; Critical locus; Milnor fiber; Intrinsic normal cone; Algebraic stack.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [S. Feyzbakhsh, R. P. Thomas, *Rank r DT theory from rank 0*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0050): as Behrend function (stack of coherent sheaves on a Calabi–Yau threefold, via local critical charts)

### Berkovich analytic space

Also: k-analytic space; Berkovich space; good k-analytic space.  
A k-analytic space is a locally Hausdorff topological space X with a net of compact subsets V, each identified with an affinoid space M(A_V), such that for V′⊂V in the net V′ is an affinoid domain of M(A_V) represented by A_{V′}; morphisms are locally given by bounded homomorphisms of the affinoid algebras (in the opposite direction), after passing to refinements of nets. X is good if every point has an affinoid neighbourhood; then X carries a structure sheaf O_X of analytic functions and is locally isomorphic to affinoid spaces.

Built on: Berkovich spectrum; Affinoid algebra; Affinoid domain.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §7.10.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (same).  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Berkovich analytic space (good Hausdorff k-analytic spaces, strict or not)

### Bernstein–Sato ideal

Also: Multivariate Bernstein–Sato ideal; Bernstein ideal; B_F.  
For a tuple F=(f_1,…,f_r) of holomorphic germs at x (or polynomials), B_{F,x}⊂C[s_1,…,s_r] is the ideal of b(s) with b(s)F^s=P(s)·F^{s+1} for some P(s)∈D_{X,x}[s], where F^{s+1}=f_1⋯f_r·F^s (simultaneous shift); equivalently B_{F,x}=Ann_{C[s]}(D_{X,x}[s]F^s/D_{X,x}[s]F^{s+1}). Shifts by other vectors give different ideals.

Built on: Module of formal powers; D-module.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SpringerResolutionAndCharacteristicCycles, after §9.1.  
Needed by 1 paper (not checked):

- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Bernstein–Sato ideal (local at 0 for a factorization of an arrangement equation, simultaneous shift)

### Big Cohen–Macaulay algebra

Also: BCM algebra; Balanced big Cohen–Macaulay algebra; Perfectoid big Cohen–Macaulay algebra.  
For a noetherian local ring (R,m) of dimension d, an R-algebra B (not necessarily noetherian) is big Cohen–Macaulay if some system of parameters x_1,…,x_d of R is a regular sequence on B, i.e. each x_i is a nonzerodivisor on B/(x_1,…,x_{i−1})B and mB≠B; it is balanced if every system of parameters of R is a regular sequence on B. The m-adic completion of a big Cohen–Macaulay algebra is balanced; in mixed characteristic, perfectoid big Cohen–Macaulay R⁺-algebras exist by André.

Built on: System of parameters; Absolute integral closure; Integral perfectoid ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DirectSummandsAndBigCohenMacaulay §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DirectSummandsAndBigCohenMacaulay) (same); [DirectSummandsAndBigCohenMacaulay §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DirectSummandsAndBigCohenMacaulay) (same).  
Needed by 1 paper (not checked):

- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as Big Cohen–Macaulay algebra (perfectoid R⁺-algebras, m-adically completed, balanced convention)

### Big Cohen–Macaulay closure

Also: BCM closure; B-closure.  
For a noetherian local ring R, an ideal I and a big Cohen–Macaulay R-algebra B, the B-closure of I is I^B=IB∩R, the contraction of its expansion. Variants take the union over a class of big Cohen–Macaulay algebras or a sufficiently large B; in mixed characteristic one uses perfectoid big Cohen–Macaulay R⁺-algebras, and comparisons of closures are often stated existentially in B.

Built on: Big Cohen–Macaulay algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: singularities in positive and mixed characteristic: tight closure and F-singularities, big Cohen–Macaulay test ideals, BCM- and plus-rationality, and perfectoid purity.  
Needed by 1 paper (not checked):

- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as BCM closure (IB∩R for perfectoid BCM R⁺-algebras; comparisons IB=JB for some B, not a fixed B)

### Big Cohen–Macaulay test ideal

Also: BCM test ideal; Plus test ideal.  
Let (R,m) be a complete normal local domain of dimension d with canonical module ω_R and effective Q-divisor Δ such that n(K_R+Δ)=div(f), choosing an effective canonical representative and an R⁺-algebra B containing f^{1/n}. Define the test submodule as the annihilator in ω_R of ker(H_m^d(R)→H_m^d(B)), where the map is inclusion followed by multiplication by f^{1/n}; its identification via ω_R=O_R(K_R) gives the pair test ideal τ_B(R,Δ).

Built on: Absolute integral closure; Canonical divisor; Matlis dual; Local cohomology of a quasi-coherent sheaf.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DirectSummandsAndBigCohenMacaulay §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DirectSummandsAndBigCohenMacaulay).  
Status of the work: planned for a new roadmap: singularities in positive and mixed characteristic: tight closure and F-singularities, big Cohen–Macaulay test ideals, BCM- and plus-rationality, and perfectoid purity.  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as BCM test ideal (B=R⁺ for complete normal local Q-Gorenstein rings and pairs)

### Big cohomology class

A real (1,1)-cohomology class on a compact Kähler manifold is big if it contains a closed current T with T≥εω for some Kähler form ω and ε>0. For a class with a smooth closed semipositive representative χ, bigness is equivalently ∫_Xχ^n>0.

Built on: Kähler form; Positive (1,1)-current; Semipositive (1,1)-form.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SingularHermitianMetricsAndL2Methods §References](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods).  
Status of the work: planned for SingularHermitianMetricsAndL2Methods, after §2.6.  
Needed by 1 paper (not checked):

- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as Big semipositive class (class of a smooth semipositive form)

### Binary contingency table

Also: BCT; 0-1 matrix with prescribed row and column sums; tie diagram.  
For r∈N^m and c∈N^n, a binary contingency table with margins (r,c) is an m×n matrix with entries in {0,1} whose row sums are r and column sums are c. By the Gale–Ryser theorem one exists iff Σr_i=Σc_j and the conjugate partition of r dominates c sorted decreasingly.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [SymmetricFunctions §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymmetricFunctions) (narrower).  
Status of the work: planned for SymmetricFunctions, after §1.3.  
Needed by 1 paper (not checked):

- [Tommaso Maria Botta, Richárd Rimányi, *Bow varieties: Stable envelopes and their 3d mirror symmetry*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0002): as Binary contingency table (margins the NS5 and D5 charge vectors; index the torus-fixed points of a bow variety via tie diagrams)

### Borcherds Lie algebra of a vertex algebra

Also: V/TV; Lie algebra of a vertex algebra.  
For a vertex (super)algebra V with translation operator T, the quotient V/TV carries a Lie (super)algebra bracket [ā,b̄]=class of a_{(0)}b (Borcherds), and V is a module over it via ā·v=a_{(0)}v. With Joyce’s grading (T of degree 2) one shifts so that V̌_•=V_{•+2}/TV_• is a graded Lie algebra.

Built on: Vertex algebra.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AffineLieAlgebras, after §A6.1.  
Needed by 1 paper (not checked):

- [Arkadij Bojko, Woonam Lim, Miguel Moreira, *Virasoro constraints for moduli of sheaves and vertex algebras*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01245-5): as Borcherds Lie algebra of a vertex algebra (graded version V_{•+2}/T(V_•) acting on V_• by a_{(0)})

### Borel transform

Also: formal Borel transform; Borel plane.  
The formal Borel transform is the linear map on formal power series sending ħ^{m+1} to ζ^m/m! (constant terms are treated separately, e.g. as a Dirac mass); it turns Gevrey-1 series into germs convergent at 0 in the Borel plane and products into convolutions.

Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [BorelSummabilityAndResurgence §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BorelSummabilityAndResurgence) (wider); [BorelSummabilityAndResurgence §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BorelSummabilityAndResurgence) (same).  
Status of the work: defined in BorelSummabilityAndResurgence §1.2.  
Needed by 1 paper (not checked):

- [Bertrand Eynard, Elba Garcia-Failde, Alessandro Giacchetto, Paolo Gregori, Danilo Lewanski, *Resurgent large genus asymptotics of intersection numbers*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10037): as Borel transform (the paper's convention ħ^m↦s^m/m!)

### Borel–Haefliger cycle class map

For a smooth variety X over a real closed field, the Borel–Haefliger class sends a codimension-k subvariety to the mod-two fundamental class of its real locus in H^k(X(R),F₂). Extend additively and pass to rational equivalence to obtain CH^k(X)→H^k(X(R),F₂), using semialgebraic cohomology over general real closed fields.

Built on: Chow group; Real algebraic locus; Semialgebraic cohomology; Fundamental class.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MotivesAndAlgebraicCycles §7.6b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (same).  
Needed by 1 paper (not checked):

- [Olivier Benoist, Olivier Wittenberg, *On the integral Hodge conjecture for real varieties, I*, Inventiones Mathematicae (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Borel–Haefliger cycle class (real loci over arbitrary real closed fields)

### Boson–fermion correspondence

Also: Bosonization; Fermion–boson correspondence.  
The boson–fermion correspondence is the isomorphism from charge-zero fermionic Fock space to bosonic Fock space (polynomials, or formal series, in times t_1,t_2,…) given by v↦⟨0|exp(Σ_{n≥1}t_nJ_n)v, where J_n=Σ_k:ψ_kψ^†_{k+n}: are the fermionic current modes. It sends the vacuum to 1, intertwines J_n with ∂_{t_n} (n>0) and multiplication by −nt_{−n} (n<0), and maps the decomposable wedge of a Sato Grassmannian point to its tau function; ℏ-scalings and sign conventions vary.

Built on: Fermionic Fock space; Heisenberg vertex algebra; Normal ordering; Sato Grassmannian.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AffineLieAlgebras, after §A7.1.  
Needed by 1 paper (not checked):

- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Boson–fermion correspondence (ℏ-scaled currents J_n=ℏ^{1/2}Σ:ψ_kψ^†_{k+n}: and τ_H(t)=⟨0|exp(Σℏ^{−1}t_nJ_n)|H⟩)

### Bott–Samelson bimodule

Let R=Sym(h^*) be the polynomial ring of a realization h of a Coxeter system, graded with h^* in degree 2. For a simple reflection s, B_s=R⊗_{R^s}R (usually shifted in grading by 1), and for a word (s_1,…,s_m) the Bott–Samelson bimodule is B_{s_1}⊗_R⋯⊗_R B_{s_m}, a graded R-bimodule.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Artin groups and Hecke categories: parabolic subgroups, Garside structures and the K(π,1) property, Soergel bimodules, Rouquier complexes and triply graded link homology.  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Bott–Samelson bimodule (reflection representation of a finite Weyl group, without the shift by 1)

### Boundary divisor of the moduli space of stable curves

Also: ∂M̄_{g,n}; boundary of M̄_{g,n}; Deligne–Mumford boundary.  
The boundary ∂M̄_{g,n}=M̄_{g,n}∖M_{g,n} is the reduced closed substack of stable curves with at least one node. It is a normal crossings divisor whose local branches at a point correspond to the nodes of the curve (via their smoothing parameters); its irreducible components are images of gluing morphisms of one-edge stable graphs, its strata are indexed by stable graphs, and it defines the divisorial log structure of M̄_{g,n}.

Built on: Moduli stack of stable curves; Moduli stack of smooth pointed curves; Gluing morphism of stable curves; Divisorial log structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableReductionPartII §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII) (narrower); [StableReductionPartII §2.252](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII) (same); [StableReductionPartII §3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII) (same); [StableReductionPartII §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII) (narrower).  
Needed by 1 paper (not checked):

- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Boundary divisor of the moduli space of curves (over C, with strata indexed by stable graphs)

### Boundary of a Berkovich analytic space

Also: analytic boundary; relative boundary ∂(X/Y); relative interior Int(X/Y); boundaryless (closed) analytic space.  
For a morphism φ:X→Y of k-analytic spaces, x lies in the relative interior Int(X/Y) if on affinoid neighbourhoods V of x and W of φ(x) with φ(V)⊂W there is an admissible surjection A_W{r^{-1}T}↠A_V with |T_i(x)|<r_i for all i (an inner presentation); ∂(X/Y)=X∖Int(X/Y). The analytic boundary is ∂X=∂(X/M(k)); X is boundaryless if ∂X=∅ (e.g. analytifications of varieties), while the Gauss point is the boundary of the closed unit disc.

Built on: Berkovich analytic space; Affinoid algebra; Affinoid domain.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ClassicalAdicEtaleCohomology §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology); [TropicalAndBerkovichArithmetic §0.30](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometry, after §7.10.2.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Analytic boundary (absolute analytic boundary ∂X=∂(X/M(k)))

### Bounded affine permutation

For 0≤k≤n, a bounded affine permutation of type (k,n) is a bijection f:Z→Z with f(i+n)=f(i)+n, i≤f(i)≤i+n for all i, and Σ_{i=1}^n(f(i)−i)=kn. They form a finite set B_{k,n}, which indexes the positroid varieties of Gr(k,n) and is ordered as a subposet of the affine Bruhat order.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: positroid combinatorics: plabic graphs, decorated and bounded affine permutations, pipe dreams.  
Needed by 1 paper (not checked):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Bounded affine permutation (general, with reduction to S_n and top element f_{k,n}(i)=i+k)

### Bow variety

Also: Cherkis bow variety; type A bow variety; X(D).  
For a brane diagram D, the bow variety X(D) is the quotient of a subvariety of the representation space M=⊕_{D5}M_A⊕⊕_{NS5}M_Z, built from spaces W_X of dimension d_X and lines C_A, by G=∏_X GL(W_X): one imposes the moment-map equations (valued in the space N) and the triangle conditions, restricts to the χ-stable locus and takes the GIT quotient for a fixed character. It is a smooth quasi-projective holomorphic-symplectic variety acted on by the D5 torus A and C^×_ħ; type A Nakajima quiver varieties are special cases.

Built on: Brane diagram; GIT quotient with respect to a character; Algebraic torus; Group scheme action.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: brane diagrams, bow varieties and attractive line bundles for elliptic stable envelopes.  
Needed by 1 paper (not checked):

- [Tommaso Maria Botta, Richárd Rimányi, *Bow varieties: Stable envelopes and their 3d mirror symmetry*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0002): as Bow variety (type A brane diagrams, as Hamiltonian reduction with a GIT quotient)

### BPS sheaf

Also: BPS cohomology sheaf; BPS Lie algebra sheaf.  
For a moduli stack of semistable objects in a 2-Calabi–Yau category (e.g. sheaves or Bridgeland-semistable objects on a K3 surface, generic stability), with good moduli spaces M(v), the BPS sheaves BPS_v are semisimple perverse sheaves on M(v) forming a Lie algebra object in perverse sheaves on ⊔_v M(v) with tensor product ⊕_*(−⊠−) along the direct-sum map; in the primitive-generated case they are the graded pieces of the free Lie algebra generated by intersection complexes of suitable moduli spaces. Their hypercohomology is BPS cohomology. For quivers with potential and 3-Calabi–Yau categories the BPS sheaf is defined instead via vanishing cycles and cohomological integrality (Davison–Meinhardt).

Built on: Intersection complex; Perverse t-structure; Free Lie algebra in a symmetric monoidal category; Moduli stack of semistable objects; Good moduli space; Derived global sections.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as BPS sheaf (K3/2CY case v=dv_0 with ⟨v_0,v_0⟩≥2: degree-d part of the free Lie algebra on IC(M(ev_0)), e≥1)

### Branchvariety

Also: branch variety; equidimensional branchvariety.  
For a projective scheme X over a field k with ample O_X(1), a branchvariety of X is a proper geometrically reduced k-scheme Y with a finite morphism f:Y→X, polarized by f^*O_X(1), whose Hilbert polynomial is taken with respect to that polarization. A family over T is a proper flat finitely presented T-scheme with geometrically reduced fibres and a finite T-morphism to X×T; the equidimensional variant requires the fibres to be equidimensional.

Built on: Hilbert polynomial; Very ample line bundle.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometry, after §2.1.  
Needed by 1 paper (not checked):

- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Branchvariety (equidimensional geometrically reduced projective sources; polarization pulled back from X)

### Brane diagram

Also: type A brane diagram; bow diagram; NS5, D5 and D3 branes; separated / co-separated brane diagram.  
A (type A) brane diagram is a finite word in two letters, NS5 branes (/) and D5 branes (\), together with a non-negative integer d_X (the multiplicity of the D3 brane X) on each interval between consecutive 5-branes and at the two ends, the two outermost being 0. It is the combinatorial datum of a Cherkis bow variety; it is separated if all NS5 branes lie left of all D5 branes and co-separated in the opposite case.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: brane diagrams, bow varieties and attractive line bundles for elliptic stable envelopes.  
Needed by 1 paper (not checked):

- [Tommaso Maria Botta, Richárd Rimányi, *Bow varieties: Stable envelopes and their 3d mirror symmetry*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0002): as Brane diagram (general)

### Brauer group

The Brauer group Br(X) of a scheme is the group of Morita equivalence classes of Azumaya O_X-algebras. Tensor product is the group operation, the class of O_X is the identity, and the opposite algebra gives the inverse.

Built on: Azumaya algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §2.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Brauer group (general)

### Bridgeland stability condition

Also: stability condition on a triangulated category; numerical stability condition; slicing; central charge.  
Let D be a triangulated category with a homomorphism v:K_0(D)→Λ to a finite-rank lattice (e.g. the numerical Grothendieck group). A stability condition is a pair (Z,P) of a homomorphism Z:Λ→C and a slicing P (full additive subcategories P(φ), φ∈R) with P(φ+1)=P(φ)[1], Hom(P(φ_1),P(φ_2))=0 for φ_1>φ_2, Z(v(E))∈R_{>0}e^{iπφ} for 0≠E∈P(φ), and finite Harder–Narasimhan filtrations of decreasing phases for every object. Equivalently, a heart A of a bounded t-structure with a stability function on A having the HN property; the support property asks ||v(E)||≤C|Z(v(E))| for all semistable E, and local finiteness asks the slices P((φ−ε,φ+ε)) to be of finite length.

Built on: Numerical Grothendieck group; Bounded derived category of coherent sheaves; Harder–Narasimhan filtration; Tilted heart.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [BridgelandStability §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BridgelandStability) (wider); [BridgelandStability §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BridgelandStability) (wider); [BridgelandStability §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BridgelandStability) (narrower); [BridgelandStability §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BridgelandStability) (narrower).  
Needed by 1 paper (not checked):

- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Bridgeland stability condition (numerical stability conditions on D^b of K3 and abelian surfaces, with support property and local finiteness)

### Brown–Peterson theory

Also: Algebraic Brown–Peterson theory; BP^*.  
For a prime p, algebraic Brown–Peterson theory is the free oriented theory BP^*(X)=Ω^*(X)⊗_L BP_* on smooth quasi-projective schemes over a field of characteristic zero, where L→BP_*=Z_(p)[v_1,v_2,…] classifies the universal p-typical formal group law; v_i has cohomological degree 1−p^i and v_0=p by convention. Equivalently it is the image of the Quillen p-typical idempotent on Ω^*⊗Z_(p).

Built on: Free oriented cohomology theory; p-typical formal group law; Algebraic cobordism.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Brown–Peterson theory (algebraic BP for a fixed prime p)

### Brown–Peterson theory modulo an invariant ideal

Also: P(m)-theory; BP/I(m)-theory; P(n).  
For a prime p and 1≤m≤∞, P(m)^*(X)=BP^*(X)⊗_{BP_*}BP_*/I(m), the free oriented theory with coefficient ring F_p[v_m,v_{m+1},…] for finite m. For m=∞ the coefficient ring is F_p and P(∞)^*=CH^*/p (using Levine–Morel's CH^*=Ω^*⊗_L Z, a theorem).

Built on: Brown–Peterson theory; Landweber ideal; Free oriented cohomology theory; Chow ring.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: in the new roadmap MotivicHomotopyAndCobordismDictionary ([pull request #6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633), open).  
Needed by 1 paper (not checked):

- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as P(m)-theory (1≤m≤∞, with P(∞)=CH/p)

### Burnside group of varieties

Also: Kontsevich–Tschinkel Burnside group; Birational Burnside group; Burn_n(k); Z[Bir_n/k].  
For a field k and n≥0, Burn_n(k)=Z[Bir_n/k] is the free abelian group on birational equivalence classes of integral n-dimensional k-varieties (equivalently, k-isomorphism classes of finitely generated field extensions of k of transcendence degree n); Burn(k) is the direct sum over n. Kontsevich and Tschinkel also give the graded group a ring structure from products.

Built on: Birational map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §4.20.  
Needed by 1 paper (not checked):

- [Hsueh-Yung Lin, Evgeny Shinder, *Motivic invariants of birational maps*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.6): as Burnside group (additive group only)

### Bédard sequence

Also: Combinatorial J-piece; S_J.  
For a (extended) Coxeter group W̃ with simple reflections I^a and J⊂I^a of finite type, a Bédard sequence is a sequence (J_n,J′_n,u_n)_{n≥0} with J_0=J′_0=J, where J_n and J′_n are obtained by intersecting J_{n−1} with the conjugates of J_{n−1} by the partial product u_0⋯u_{n−1} and its inverse, and each u_n is a minimal-length double-coset representative for (W_{J′_n},W_{J_n}) in W_{J_{n−1}}; the sequence stabilizes. The products u_0u_1⋯ identify the set S_J of such sequences with ^J W̃, and W_J-conjugacy classes in W̃ map onto S_J.

Built on: Minimal parabolic coset representative; Iwahori–Weyl group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RootSystems, after §3.5.  
Needed by 1 paper (not checked):

- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Bédard sequence (extended affine Weyl group, J of finite type)

### Cameral cover

For a reductive group with Cartan Lie algebra t and Weyl group W, a cameral cover associated to a section a of the twisted Chevalley base c_D is X_a=X×_{c_D}t_D. It has the induced Weyl action and is finite over X under the usual Chevalley-quotient hypotheses. For outer forms t, W and the twists are descended from the pinned split data.

Built on: Chevalley morphism; Hitchin base; Outer form of a reductive group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (same).  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Cameral cover (family of Weyl covers over X pulled back from a Hitchin section)

### Canonical cover of an Enriques surface

Also: K3-like covering; Canonical double cover.  
For an Enriques surface Y over an algebraically closed field, the canonical cover is the torsor under the Cartier dual of Pic^τ_{Y/k} determined by the inclusion Pic^τ_{Y/k}→Pic_{Y/k}. Its degree is two; in characteristic two it may be inseparable and is often called the K3-like cover, without requiring the covering surface to be smooth.

Built on: Enriques surface; Numerically trivial Picard subgroup; Picard scheme; Weil pairing.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EnriquesSurfacesAndIntegralNonexistence §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfacesAndIntegralNonexistence) (narrower); [EnriquesSurfacesAndIntegralNonexistence §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfacesAndIntegralNonexistence) (wider); [EnriquesSurfaces §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnriquesSurfaces) (narrower).  
Needed by 1 paper (not checked):

- [Stefan Schröer, *There is no Enriques surface over the integers*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.1): as Canonical cover (purely inseparable cover of a simply connected Enriques surface)

### Canonical divisor of a foliation

Also: K_F; Foliated canonical divisor; Gorenstein foliation; Q-Gorenstein foliation.  
For a foliation F of rank r on a normal variety X, a canonical divisor K_F is a Weil divisor with O_X(−K_F)≅det F:=(∧^rF)^{**}; it is defined up to linear equivalence. F is Gorenstein (resp. Q-Gorenstein) if K_F is Cartier (resp. Q-Cartier); for F=T_X one recovers K_X.

Built on: Foliation; Reflexive sheaf; Canonical divisor; Q-divisor; Rational Cartier divisor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Canonical divisor of a foliation (general)

### Canonical model

Also: Log canonical model.  
For a proper normal variety with Q-Cartier K_X, big canonical divisor and finitely generated canonical ring, its canonical model is Proj of that ring, computed using any sufficiently divisible Cartier Veronese. For a log pair use the log canonical ring of K_X+Δ, and relatively use relative Proj over the base. Finite generation and bigness are hypotheses here; the model is independent of the chosen Veronese.

Built on: Section ring; Log pair; Big divisor; Canonical divisor.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CanonicalModelsAndGonality §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CanonicalModelsAndGonality) (narrower).  
Status of the work: in the new roadmap MinimalModelProgramDictionary ([pull request #6482](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6482), open).  
Needed by 1 paper (not checked):

- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Canonical model (Proj of a finitely generated big canonical ring)

### Cartier dual of an affine group scheme

Also: Dual of an affine group scheme; G^∨; Cartier duality; Dual formal group.  
For an affine group scheme G=Spec R over a field k, its dual G^∨ is the linear dual R^*=lim_V V^* (V running over finite-dimensional subcoalgebras of R), a cocommutative linearly compact topological Hopf algebra with multiplication dual to the comultiplication of R, viewed as a formal group (object of the opposite category); it is commutative iff G is. Conversely a formal group E has dual E^∨ the affine group scheme of the continuous dual of its Hopf algebra. For commutative G this is Cartier duality between commutative affine group schemes and commutative formal groups over k, under which unipotent groups correspond to connected formal groups.

Built on: Linearly compact topological Hopf algebra; Formal Lie group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AnalyticStacks §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStacks) (narrower).  
Status of the work: planned for GroupSchemesOverABase, after §1.5.  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Dual of an affine group scheme (arbitrary, possibly non-commutative affine group schemes over a field; inverse for formal Lie groups)

### Castelnuovo–Mumford regularity

Also: Regularity; reg(M).  
For a finitely generated graded module M over a standard graded polynomial ring R=K[x_1,…,x_n] with homogeneous maximal ideal m, reg(M)=max_t(end(H^t_m(M))+t), where end(N)=sup{u : N_u≠0} (−∞ for N=0); equivalently max_i(b_i−i) with b_i the largest degree of a minimal i-th syzygy. For a coherent sheaf F on P^n, F is m-regular if H^i(F(m−i))=0 for all i>0.

Built on: Local cohomology of a quasi-coherent sheaf.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AlgebraicModuliForArithmeticGeometry §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower).  
Status of the work: planned for GroebnerGeometry, after §4.9.  
Needed by 1 paper (not checked):

- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Castelnuovo–Mumford regularity (graded R-modules via local cohomology, extended values with reg(0)=−∞)

### Categorical quotient

Also: Universal categorical quotient.  
For a group scheme G acting on a scheme (or algebraic space) X, a categorical quotient is a G-invariant morphism q:X→Y (q∘σ=q∘pr_2 on G×X) through which every G-invariant morphism X→Z factors uniquely; it is universal if this persists after every base change Y′→Y. For a finite group acting on a quasi-projective scheme the quotient X/G exists, is finite and surjective, is locally Spec of the invariant ring and is moreover a geometric quotient.

Built on: Invariant ring; Geometric quotient by a group scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 1 paper (not checked):

- [Jenia Tevelev, Sebastián Torres, *The BGMN conjecture via stable pairs*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0016): as Categorical quotient (finite group S_i on C^i and on C^i×M, quotient finite and flat after base change)

### Central hyperplane arrangement

Also: Central arrangement; Linear arrangement.  
A hyperplane arrangement whose hyperplanes all pass through a common point, conventionally the origin, so each hyperplane is the kernel of a linear form and the defining polynomial is homogeneous of degree |A|. Its centre is ⋂_{H∈A}H.

Built on: Hyperplane arrangement.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TuttePolynomialAndArrangements §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TuttePolynomialAndArrangements); [TuttePolynomialAndArrangements §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TuttePolynomialAndArrangements); [TuttePolynomialAndArrangements §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TuttePolynomialAndArrangements).  
Status of the work: planned for TuttePolynomialAndArrangements, after §3.1.  
Needed by 1 paper (not checked):

- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Central hyperplane arrangement (general)

### Centre of an algebraic group

Also: Z(G); Connected centre; Irr(Z(G)).  
The centre Z(G) of an algebraic group G is the scheme-theoretic centre, the closed subgroup scheme of points commuting with all points of G after any base change. For connected reductive G it is of multiplicative type, contained in every maximal torus T, with character group X^*(T)/ZΦ; Z(G)° is its identity component, and the character group X^*(Z(G)) is canonically π_1 of the Langlands dual group (similarly for Z(G)/Z(G)° and the dual of the derived group).

Built on: Langlands dual group.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [ReductiveGroups §9D.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower).  
Status of the work: defined in ReductiveGroups §9D.4.  
Needed by 1 paper (not checked):

- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Centre of an algebraic group (complex reductive group; characters of Z(G)/Z(G)°)

### Chamber of a torus action

Also: chamber; wall arrangement of normal weights; standard chamber; opposite chamber.  
For a torus A acting on a smooth quasi-projective variety X, the A-weights occurring in the normal bundles of the components of X^A define finitely many hyperplanes (walls) in Lie_R(A)=X_*(A)⊗R; a chamber is a connected component of the complement. Cocharacters in the same chamber have the same fixed locus as A and the same attracting sets.

Built on: Algebraic torus; Group scheme action; Fixed-point subscheme.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: brane diagrams, bow varieties and attractive line bundles for elliptic stable envelopes.  
Needed by 1 paper (not checked):

- [Tommaso Maria Botta, Richárd Rimányi, *Bow varieties: Stable envelopes and their 3d mirror symmetry*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0002): as Chamber of a torus action (D5 torus of a bow variety; chambers correspond to orderings of a_1,…,a_n)

### Character group of the fundamental group

Also: Group of characters of π₁; Rank-one local systems; Π(A,F).  
For a connected pointed space or scheme X and a coefficient field F (with its topology, e.g. ℓ-adic for F=Q̄_ℓ), the character group is Hom_cont(π₁(X,x),F^×) with pointwise multiplication; it is identified with the group of isomorphism classes of rank-one F-local systems L_χ under tensor product. For abelian varieties, characters of A^n are n-tuples of characters of A.

Built on: Étale fundamental group; Finite locally constant étale sheaf.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [SheafConvolutionOnAbelianVarieties §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties) (narrower); [SheafConvolutionOnAbelianVarieties §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties) (narrower).  
Status of the work: defined in SheafConvolutionOnAbelianVarieties §0.1.  
Needed by 1 paper (not checked):

- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Character group (characters of π₁ of an abelian variety, topological (F=C) or étale (F=Q̄_ℓ))

### Character sheaf

Also: Category of character sheaves; Sh_N(G/G); Nilpotent sheaves on the adjoint quotient.  
Lusztig’s character sheaves on a connected reductive group G are certain irreducible G-equivariant perverse sheaves on G (for conjugation). In the universally monodromic sheaf-theoretic version, the category of character sheaves is the full subcategory Sh_N(G/G) of sheaves on the adjoint quotient stack G/G whose singular support lies in G×N, N the nilpotent cone; for Levis the categories are related by parabolic induction.

Built on: Nilpotent cone; Microsupport of a sheaf; Quotient stack.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SpringerResolutionAndCharacteristicCycles, after §9.9.  
Needed by 1 paper (not checked):

- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Character sheaf category (universally monodromic category on G/G and its Levi versions)

### Character stack

Also: Betti moduli stack; Representation stack of a surface group.  
For a finitely generated group Γ and r≥0, the character stack is [Hom(Γ,GL_r)/GL_r], the quotient of the affine representation scheme by conjugation; for a closed oriented genus-g surface Hom(π_1Σ_g,GL_r)={(A_i,B_i)∈GL_r^{2g}:∏_i[A_i,B_i]=1}. Its good moduli space is the affine GIT quotient (character variety), whose points are semisimple representations.

Built on: Quotient stack; Good moduli space; Semisimple object.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LanglandsParameterStacks §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks).  
Status of the work: planned for LanglandsParameterStacks, after §4.10.  
Needed by 1 paper (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Character stack (closed oriented surface groups, GL_r)

### Characteristic Chow class of an étale complex

Also: Zero-dimensional characteristic class; Saito characteristic class.  
For a constructible finite-Tor étale complex F on a smooth pure-dimensional scheme X, its zero-dimensional characteristic Chow class is cc_X,0(F)=0_X^!CC(F)∈CH₀(X), using the zero section of T*X. For a smooth scheme with components of different dimensions perform the construction componentwise; the notation here specifies the zero-dimensional class rather than a total Chern-type class.

Built on: Characteristic cycle of an étale complex; Refined Gysin map; Cotangent bundle; Chow group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for EtaleDualityAndPerverseSheaves, after §1.3.  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Characteristic class of a constructible sheaf (zero-dimensional class on smooth schemes)

### Characteristic class map of a principal bundle

Also: Characteristic class map.  
A principal G-bundle P→X has a classifying map X→BG, and its characteristic class map with coefficients A is the induced pullback H*(BG,A)→H*(X,A). The map is independent of the classifying map up to homotopy; for a discrete finite G this identifies the source with group cohomology.

Built on: Torsor; Borel construction; Singular cohomology.  
Tau Ceti roadmaps: roadmaps use it without defining it (four readings). Places: [CharacteristicClasses §1.3 Finite faithful representations and finite smooth approximations (C1.3)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses); [CharacteristicClasses §1.4 Smooth representatives of reductions and isomorphisms (C1.4)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses).  
Status of the work: planned for CharacteristicClasses, after §1.1b.  
Needed by 1 paper (not checked):

- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Characteristic class map (G-covers and F_p cohomology of their complex realizations)

### Characteristic cycle of a D-module

Also: CC(M); characteristic cycle of a holonomic D-module.  
For a coherent D_X-module M on a smooth variety X over a field of characteristic zero with a good filtration, CC(M)=Σ_C m_C[C] is the cycle of the coherent sheaf gr M on T^*X, summed over the irreducible components C of the characteristic variety with m_C the length of gr M at the generic point of C; it does not depend on the good filtration. For a bounded complex with coherent cohomology CC(M)=Σ_i(−1)^iCC(H^iM); for holonomic modules it is a conic Lagrangian cycle, and it descends to smooth stacks by smooth descent.

Built on: Characteristic variety; Fundamental cycle of a scheme; Algebraic cycle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SpringerResolutionAndCharacteristicCycles §8.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles); [SpringerResolutionAndCharacteristicCycles §8.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles); [SheafConvolutionOnAbelianVarieties §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties) (narrower).  
Status of the work: planned for SpringerResolutionAndCharacteristicCycles, after §8.6.  
Needed by 1 paper (not checked):

- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Characteristic cycle (holonomic D-modules and complexes, on Bun_G with cycle groups completed over quasi-compact opens)

### Characteristic cycle of an étale complex

Also: Saito characteristic cycle; CC(F).  
For a constructible finite-Tor étale complex F on a smooth pure d-dimensional scheme over a perfect field with coefficients prime to the characteristic, CC(F) is the integral d-cycle on T*X supported on SS(F) characterized by the Milnor formula (CC(F),df)_x=−dimtot RΦ_x(F,f) at isolated characteristic test points, étale locally. The unshifted vanishing-cycle convention is used, so for a lisse sheaf of rank r one has CC(F)=(−1)^d r[T*_X X].

Built on: Singular support of an étale complex; Isolated characteristic point; Intersection number; Total dimension of a ramification representation; Nearby cycle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SheafConvolutionOnAbelianVarieties §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties) (narrower).  
Status of the work: planned for EtaleDualityAndPerverseSheaves, after §1.3.  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Characteristic cycle (general)

### Charge of a 5-brane

Also: charge vectors r and c; local charge; weight of a 5-brane.  
In a brane diagram, the charge of an NS5 brane Z is ch(Z)=d_{Z^+}−d_{Z^−}+#{D5 branes left of Z} and that of a D5 brane A is ch(A)=d_{A^−}−d_{A^+}+#{NS5 branes right of A}, where X^−, X^+ are the D3 branes immediately left and right of the 5-brane X. The charge vectors r=(ch(Z_i)) and c=(ch(A_j)) are invariant under Hanany–Witten transitions, and the local charge is |d_{X^+}−d_{X^−}|.

Built on: Brane diagram.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: brane diagrams, bow varieties and attractive line bundles for elliptic stable envelopes.  
Needed by 1 paper (not checked):

- [Tommaso Maria Botta, Richárd Rimányi, *Bow varieties: Stable envelopes and their 3d mirror symmetry*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0002): as Charge of a 5-brane (general)

### Chart of a log structure

Also: chart; logarithmic chart; chart of a log morphism; neat chart.  
For a log scheme (X,M_X) and a monoid P, a chart is a homomorphism P→Γ(X,M_X) whose associated log structure maps isomorphically to M_X, equivalently a strict morphism X→Spec Z[P]. A chart of a log morphism f:X→Y is a pair of charts P for Y and Q for X with a compatible θ:P→Q, inducing X→Y×_{Spec Z[P]}Spec Z[Q]. A chart is neat at x if θ^gp is injective and Q^gp/θ(P^gp)≅M̄^gp_{X/Y,x} (for a single log scheme: Q≅M̄_x); log structures are quasi-coherent, coherent, fine or fs if charts by arbitrary, finitely generated, fine or fs monoids exist étale locally.

Built on: Log structure; Fine saturated monoid; Fine saturated log structure; Strict morphism of log schemes.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [CrystallineCohomology §CR.5:log-algebra.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology); [CrystallineCohomology §CR.5:log-algebra.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology).  
Status of the work: planned for CrystallineCohomology, after §CR.5:log-algebra.2.  
Needed by 1 paper (not checked):

- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Chart of a log structure (charts over Q (Spec Q[P]) and morphism charts P→Q); Neat logarithmic chart (neat morphism charts and sharp exact charts at a point)

### Chow exterior product

Also: External product of Chow classes.  
The exterior product of cycles induces CH_i(X)⊗CH_j(Y)→CH_{i+j}(X×Y), using the fundamental cycle of each product with its generic multiplicities. It descends modulo rational equivalence and extends to algebraic stacks in their equivariant or intersection-theoretic Chow theory.

Built on: Chow group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [VirtualFundamentalClassPartII §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII); [SchemeAndStackFoundations §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [VirtualFundamentalClass §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §5.5.  
Needed by 1 paper (not checked):

- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Chow exterior product (rational exterior products for schemes and quotient-stratified stacks)

### Chow group supported in a given dimension

For a proper variety X, the group CH_i(X) is supported in dimension at most r if there is a closed subvariety Z⊂X of dimension at most r such that CH_i(Z)→CH_i(X) is surjective. A universal support condition requires the indicated surjectivity after every extension of the base field; the quantifier over Z and extensions must be specified.

Built on: Chow group; Chow functoriality.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [MotivesAndAlgebraicCycles §0.6 Universal support, diagonal decomposition, and coniveau](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower); [CrystallineCohomologyPartII §6.10 Universally CH_0-trivial varieties](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomologyPartII) (narrower).  
Status of the work: defined in MotivesAndAlgebraicCycles §0.6.  
Needed by 1 paper (not checked):

- [Olivier Benoist, Olivier Wittenberg, *On the integral Hodge conjecture for real varieties, I*, Inventiones Mathematicae (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Chow group supported in dimension two (CH₀ supported in dimension at most two, sometimes after every algebraically closed extension)

### Closed analytic subspace

Also: closed analytic subspace of a k-analytic space; V(f_1,…,f_r); Zariski-closed analytic subspace.  
A closed analytic subspace of a k-analytic space X is defined by a coherent ideal sheaf I⊂O_X: on each affinoid domain M(A) it is M(A/I(A)) with the quotient structure, glued along the net. Nilpotents are retained, so V(f_1,…,f_r) for analytic functions f_i carries the structure of the ideal they generate, including multiplicities.

Built on: Berkovich analytic space; Affinoid algebra; Affinoid domain.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TropicalAndBerkovichArithmetic §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic).  
Status of the work: planned for TropicalAndBerkovichArithmetic, after §0.21.  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Closed analytic subspace (subspaces defined locally by finitely generated ideals, e.g. V(f_1,…,f_r))

### Closed toric substack

Also: Closed toric subvariety; Toric subvariety.  
A closed toric substack of a toric stack X is a toric stack Y together with a toric morphism Y→X (induced by a morphism of stacky fans) that is a closed immersion; on tori it is a homomorphism T_Y→T_X, so Y need not be the closure of a T_X-orbit. For toric varieties this gives closed toric subvarieties, for instance the diagonal of a toric variety in its square.

Built on: Toric stack; Stacky fan; Closed immersion of algebraic stacks.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ShimuraCompactifications, after §0.17.  
Needed by 1 paper (not checked):

- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Closed toric substack (general, not restricted to torus-invariant orbit closures)

### Cluster chart

Also: Cluster torus; Seed torus.  
For a variety V with a cluster structure (a mutation class of seeds whose cluster variables are regular functions on V), each seed gives an open embedding of an algebraic torus (G_m)^m→V on which that seed's cluster variables are invertible coordinates; charts of seeds related by mutation are glued by the birational mutation maps. Every regular function on V restricts to a Laurent polynomial in the coordinates of any cluster chart.

Built on: Cluster seed.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ClusterAlgebras §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (narrower); [ClusterAlgebras §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClusterAlgebras) (narrower).  
Status of the work: planned for ClusterAlgebras, after §3.4.  
Needed by 1 paper (not checked):

- [Thomas Lam, Nicolas Templier, *The mirror conjecture for minuscule flag varieties*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0007): as Cluster chart (cluster tori in the open projected Richardson variety; constant term of the restricted potential)

### Coconnective derived commutative ring

Also: Cosimplicial commutative algebra; DAlg^ccn_A; Coconnective derived commutative algebra.  
Over a commutative ring A, the ∞-category DAlg^ccn_A is obtained from cosimplicial commutative A-algebras by inverting quasi-isomorphisms, i.e. maps inducing isomorphisms on the cohomology of the associated (normalized) cochain complexes, using Toën's model structure; equivalently, the coconnective objects among derived commutative A-algebras in the sense of Mathew–Mondal and Raksit. Each B has cohomology groups H^i(B) (i≥0) forming a graded-commutative A-algebra, and there is a limit-preserving forgetful functor to the derived ∞-category D(A).

Built on: ∞-category; Localization of an infinity-category; Derived category of an abelian category.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HabiroCohomologyFoundations §1.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HabiroCohomologyFoundations); [HabiroCohomologyFoundations §4.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HabiroCohomologyFoundations).  
Status of the work: planned for EnhancedDerivedSheaves, after §E5:animation.4.  
Needed by 1 paper (not checked):

- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Coconnective derived commutative ring (general, over a ring A; also augmented objects over a field k)

### Codimension

For an irreducible closed subset Z of a locally noetherian scheme X, its codimension is the dimension of O_{X,η_Z}, equivalently the supremum of lengths of chains of irreducible closed subsets from Z to an irreducible component of X. For a closed subset with several components take the minimum of their codimensions when writing a lower bound. On a locally noetherian algebraic stack compute codimension on a smooth atlas; smooth base change preserves this relative codimension.

Built on: Algebraic stack.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SchemeKTheoryOperationsPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperationsPartII) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §1.20.  
Needed by 1 paper (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Codimension (minimum component codimension of a closed substack in a smooth quotient stack)

### Codimension of a cylinder

Also: Codimension in an arc space.  
For X smooth of pure dimension n and a cylinder C=π_m^{-1}(B), codim C=(m+1)n−dim B. This does not depend on m, because the truncations L_{m+1}(X)→L_m(X) are A^n-bundles. The empty cylinder has codimension +∞, and for a finite union one takes the minimum over the pieces.

Built on: Cylinder in an arc space; Jet scheme.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [JetSchemesAndArcSpaces §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces) (narrower).  
Status of the work: planned for JetSchemesAndArcSpaces, after §7.2.  
Needed by 1 paper (not checked):

- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Codimension of an arc cylinder (smooth X; minimum over irreducible components; +∞ for the empty set)

### Cohen–Macaulay locus

For a coherent module M on a locally noetherian scheme X, its Cohen–Macaulay locus is the set of points x for which depth_{O_X,x}(M_x)=dim Supp(M_x). The zero stalk is included by convention; the locus of X means that of O_X, and an open subscheme is obtained only when openness is known.

Built on: Coherent sheaf.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DeformationAndDerivedPatchingAlgebraPartII §K0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebraPartII).  
Status of the work: planned for SchemeAndStackFoundations, after §0.19.  
Needed by 1 paper (not checked):

- [Kęstutis Česnavičius, *Macaulayfication of Noetherian schemes*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~kestutis.cesnavicius/): as Cohen–Macaulay locus (coherent modules, with openness under CM-quasi-excellence)

### Cohen–Macaulay scheme

Also: Cohen–Macaulay ring; Cohen–Macaulay formal scheme; CM scheme.  
A noetherian local ring (R,m) is Cohen–Macaulay if depth R=dim R, depth being the maximal length of an R-regular sequence in m; a noetherian ring is Cohen–Macaulay if all its localizations at primes (equivalently at maximal ideals) are. A locally noetherian scheme or formal scheme is Cohen–Macaulay if its local rings are, equivalently (for formal schemes) if the rings A of an affine cover by Spf A are Cohen–Macaulay.

Built on: Formal scheme; Regular-sequence depth along a closed subset.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeKTheoryOperationsPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperationsPartII) (same); [SchemeAndStackFoundations §0.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [SchemeAndStackFoundations §0.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [PurityForFlatCohomology §From Tau Ceti](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Andreas Mihatsch, *δ-Forms on Lubin–Tate spaces*, Duke Mathematical Journal 173 (2024), no. 14](https://doi.org/10.1215/00127094-2023-0069): as Cohen–Macaulay formal scheme (locally noetherian (special) formal schemes)

### Coherent component of a moduli space of G-constellations

Also: Coherent component; Distinguished component; Main component.  
For a finite group G⊂GL(V) and a generic stability parameter θ, the coherent component of the moduli space M_θ of θ-stable G-constellations is the irreducible component containing the locus of G-clusters O_Z of free G-orbits Z⊂V (equivalently the θ-quotient of the closure, in the space of G-constellation data, of the modules C[G·v] with trivial stabilizer). It maps projectively and birationally onto V/G.

Built on: G-constellation; King stability; Affine GIT quotient.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for McKaySkewGroup, after §7.4.  
Needed by 1 paper (not checked):

- [Ryo Yamagishi, *Moduli of G-constellations and crepant resolutions II: The Craw–Ishii conjecture*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0028): as Coherent component (reduced irreducible component of the constellation parameter scheme and its θ-quotient, for G⊂SL₃(C))

### Cohomological characteristic class

Also: Abbes–Saito characteristic class.  
For a separated finite-type morphism f:X→S and a constructible finite-Tor complex F that is ULA over S, the relative cohomological characteristic class is C_X/S(F)=Tr(id_F)∈H⁰(X,K_X/S), using the diagonal as a cohomological correspondence. Over a field this is the absolute Abbes–Saito characteristic class; it is a class on X, not the scalar trace on its global cohomology.

Built on: Lefschetz–Verdier trace; Relative dualizing object; Universal local acyclicity.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [VStackSheavesAndLisseCategoriesPartII §8.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategoriesPartII) (narrower); [EtaleDualityAndPerverseSheaves §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower).  
Status of the work: planned for EtaleDualityAndPerverseSheaves, after §6.3.  
Needed by 1 paper (not checked):

- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Cohomological characteristic class (general)

### Cohomological dynamical degree

Also: Cohomological spectral radius; Cohomological spectrum; α_j; χ_j.  
For a self-correspondence (e.g. a surjective endomorphism) f of a smooth projective variety X over a field k and ℓ invertible in k, the j-th cohomological dynamical degree is the spectral radius of f^* on H^j(X_k̄,Q_ℓ), with eigenvalues read in C through a chosen embedding (or isomorphism) Q̄_ℓ→C; the eigenvalue multiset is the cohomological spectrum. For dominant rational maps one uses lim‖(f^n)^*|H^j‖^{1/n} instead; for algebraic correspondences the characteristic polynomial has rational coefficients, so the complex multiset does not depend on the embedding.

Built on: Étale cohomology; Action of a correspondence; Algebraic correspondence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DynamicalDegreesOfRationalMaps, after §5.4.  
Needed by 1 paper (not checked):

- [Junyi Xie, *Numerical spectrums control cohomological spectrums*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0080): as Cohomological spectrum (eigenvalue multiset Sp_j(c) and spectral radius α_j(c) of c^* on H^j(X_k̄,Q_ℓ) via τ; minimum modulus for surjective f, j∈G(X))

### Cohomological Hall algebra

Also: CoHA.  
For a moduli stack M=⊔_γM_γ of objects in an abelian category (quiver representations, sheaves, objects of a 2CY or 3CY category) with stack of short exact sequences Ext_{γ′,γ″}, q:Ext→M_{γ′}×M_{γ″} and proper p:Ext→M_{γ′+γ″}, the CoHA is ⊕_γ of (twisted) Borel–Moore homology or equivariant cohomology of M_γ with product p_*∘q^!, where q^! is the (virtual) Gysin pullback; Euler-form shifts make the product graded and associative.

Built on: Borel–Moore homology; Refined Gysin map; Euler pairing; Stack of filtered quiver representations.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [MixedHodgeModulesAndIrregularHodgeTheory §References](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory).  
Status of the work: planned for the new roadmap DonaldsonThomasTheoryDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Cohomological Hall algebra (2CY categories, normalized Borel–Moore homology; relative version on the good moduli space)

### Commuting scheme

Also: Commuting variety; C^2_G; C^2_g.  
For an algebraic group G with Lie algebra g, the commuting scheme C^2_G⊂G×G is the scheme-theoretic fibre over 1 of the commutator map (g_1,g_2)↦g_1g_2g_1^{-1}g_2^{-1} (not necessarily reduced); the Lie algebra version C^2_g⊂g×g is the fibre over 0 of the bracket, and the mixed version is {(X,g)∈g×G : Ad_g X=X}. G acts by simultaneous conjugation.

Built on: Lie algebra of an algebraic group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SurfaceGroupCharacterVarieties §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (narrower); [SurfaceGroupCharacterVarieties §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (narrower).  
Status of the work: planned for GroupSchemesOverABase, after §0.1.  
Needed by 1 paper (not checked):

- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Commuting scheme (group, Lie algebra and mixed versions; invariant functions)

### Compact dual of a period domain

For a vector space with prescribed Hodge numbers and a polarizing bilinear form, the compact dual is the closed flag variety of filtrations of those dimensions satisfying the bilinear orthogonality relations. Opposedness to the conjugate filtration and Hodge positivity are omitted; imposing them selects the period domain as an open subset.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ShimuraData §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (narrower).  
Status of the work: planned for ShimuraData, after §3.8.  
Needed by 1 paper (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Flag variety and compact dual (polarized Hodge filtrations and the ball compact dual)
