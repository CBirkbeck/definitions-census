# Number theory: definitions 1401 to 1500 of 2013

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Jacobi form

Also: Siegel–Jacobi form; Siegel–Jacobi modular form; Jacobi form of degree g.  
For g≥1, a finite-index subgroup Γ⊂Sp(2g,Z), an integral weight k and an integral index m≥0, a Jacobi form is a holomorphic f:H_g×C^(1×g)→C invariant under the slash actions |_(k,m) of Γ and of H_Z^(g,1), such that after slashing by every M∈Sp(2g,Z) its Fourier expansion Σc(T,R)e(tr(TZ)/ν)e(WR) has c(T,R)=0 unless the block matrix ((T/ν,R/2),(R^t/2,m)) is positive semidefinite, where ν>0 depends on Γ, T is half-integral and R∈Z^(g×1). J_(k,m)(Γ) is the complex vector space of Jacobi forms; for g=1 and Γ=SL_2(Z) the condition reads c(n,r)=0 unless 4nm−r²≥0.

Built on: Jacobi slash operator; Half-integral symmetric matrix; Jacobi group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MetaplecticAutomorphicForms §6.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (wider); [MetaplecticAutomorphicForms §8.21a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [HalfIntegralWeightModularForms §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HalfIntegralWeightModularForms) (narrower).  
Needed by 1 paper (not checked):

- [Ana María Botero, José Ignacio Burgos Gil, David Holmes, Robin de Jong, *Rings of Siegel–Jacobi forms of bounded relative index are not finitely generated*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0059): as Siegel–Jacobi form (degree g, scalar index m, finite-index Γ⊂Sp(2g,Z); cusp condition at all cusps)

### Jacobi group

Also: Siegel–Jacobi group; G^J.  
For g≥1 and R=Z or R, the Jacobi group of degree g is the semidirect product Sp(2g,R)⋉H_R^(g,1) of the symplectic group with the Heisenberg group of triples (λ,μ,x), λ,μ∈R^(1×g), x∈R, embedded in Sp(2g+2,R). It acts on H_g×C^(1×g) by (M,(λ,μ,x))·(Z,W)=((AZ+B)(CZ+D)^(−1),(W+λZ+μ)(CZ+D)^(−1)); for Γ⊂Sp(2g,Z) the discrete group is Γ⋉H_Z^(g,1).

Built on: Heisenberg group; Hermitian symmetric domain.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MetaplecticAutomorphicForms §6.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [MetaplecticAutomorphicForms §8.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower).  
Needed by 1 paper (not checked):

- [Ana María Botero, José Ignacio Burgos Gil, David Holmes, Robin de Jong, *Rings of Siegel–Jacobi forms of bounded relative index are not finitely generated*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0059): as Jacobi group (degree g, scalar index; real and integral versions)

### Jacobi slash operator

Also: Slash operator |_(k,m).  
For a weight k and index m, the Jacobi slash action on functions f:H_g×C^(1×g)→C is (f|_(k,m)M)(Z,W)=det(CZ+D)^(−k) e(−mW(CZ+D)^(−1)CW^t) f(M·Z,W(CZ+D)^(−1)) for M=(A B;C D)∈Sp(2g,R), and (f|_m(λ,μ,x))(Z,W)=e(m(λZλ^t+2λW^t+x+μλ^t)) f(Z,W+λZ+μ) for Heisenberg elements, with e(z)=exp(2πiz). Together they give a right action of the Jacobi group.

Built on: Jacobi group.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MetaplecticAutomorphicForms §8.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower).  
Status of the work: planned for MetaplecticAutomorphicForms, after §8.17.  
Needed by 1 paper (not checked):

- [Ana María Botero, José Ignacio Burgos Gil, David Holmes, Robin de Jong, *Rings of Siegel–Jacobi forms of bounded relative index are not finitely generated*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0059): as Jacobi slash operator (degree g, scalar index m)

### Jacquet's Whittaker function

Also: Jacquet–Whittaker function; class-one Whittaker function for GL_n(R); W_μ.  
For GL_n(R) and a spectral parameter μ (Σμ_j=0; ν_j=(μ_j−μ_{j+1})/n), Jacquet's Whittaker function is W(g)=∫_{U(R)} I_ν(w_l u g) \overline{ψ(u)} du, where U is the upper triangular unipotent group, w_l the long Weyl element, ψ a nondegenerate character of U(R) and I_ν the K-fixed power function in Iwasawa coordinates; the integral converges in a cone and is analytically continued. It is, up to scalar, the unique moderate-growth K-fixed function with W(ug)=ψ(u)W(g) that is a joint eigenfunction of the invariant differential operators with the eigencharacter of I_ν.

Built on: Iwasawa decomposition; Generic character; Invariant differential operator; Infinitesimal character.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [AutomorphicSpectralTheory §1.15b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory).  
Status of the work: planned for AutomorphicLFunctionsAndLocalFactors, after §AL.R.2.  
Needed by 1 paper (not checked):

- [Edgar Assing, Valentin Blomer, *The density conjecture for principal congruence subgroups*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0040): as Jacquet-Whittaker function (uncompleted W_μ on R_{>0}^{n−1} (differs from the completed one by a product of Gamma factors))

### Jacquet–Rallis smooth transfer

Fix a quadratic extension E/F, its norm character eta, a coordinate volume on F^m and compatible Haar measures. Enhanced test functions f and f_V transfer if for each regular matching (x,v,l),(y,w), the eta(det[v,xv,...,x^(m-1)v])-weighted integral of f(gxg^(-1),gv,lg^(-1)) eta(det g) over GL_m(F) equals the integral of f_V(hyh^(-1),hw) over U(V)(F). The block Lie-algebra version uses embedded GL_(n-1) and U(V), with transfer factor eta(det[e_n,Xe_n,...,X^(n-1)e_n]) and the corresponding fixed last diagonal scalar.

Built on: Jacquet–Rallis matching; Quadratic character of a global field extension; Test function; Unitary group.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparisonPartII §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparisonPartII); [EndoscopicTransferAndUnitaryTraceComparisonPartII §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparisonPartII).  
Status of the work: planned for EndoscopicTransferAndUnitaryTraceComparisonPartII, after §1.4.  
Needed by 1 paper (not checked):

- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Jacquet–Rallis enhanced transfer (enhanced linear and Hermitian spaces); Jacquet–Rallis Lie algebra transfer (rank-n block Lie-algebra spaces, acting groups of rank n-1)

### Jacquet–Rallis transfer factor

Also: Transfer factor (Jacquet–Rallis); ω_L.  
Let F/F0 be a quadratic extension of local fields with quadratic character η of F0^×. On regular semisimple points (γ,u1,u2) of the Jacquet–Rallis symmetric-space side (or the linear side), the transfer factor is the sign ω(γ,u1,u2)=η(det[u1,γu1,…,γ^{n−1}u1]), the determinant being taken in a fixed basis; in the group version u1 is replaced by the distinguished vector e. It is nonzero exactly on the regular semisimple locus and transforms under the acting group by a power of η(det h); to make it well defined one fixes the basis up to changes of unit determinant (e.g. an O-basis of a self-dual lattice when F/F0 is unramified).

Built on: Quadratic character of a global field extension; Relative regular semisimple point; Algebraic symmetric space; Hermitian lattice.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GrossZagierAndArithmeticHeightsPartII §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeightsPartII) (narrower); [EndoscopicTransferAndUnitaryTraceComparisonPartII §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparisonPartII) (narrower).  
Status of the work: planned for EndoscopicTransferAndUnitaryTraceComparisonPartII, after §1.4.  
Needed by 1 paper (not checked):

- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Transfer factor (semi-Lie and group versions for unramified F/F0, basis of a self-dual lattice L)

### Jet space

Also: Finite jet space; Jet scheme.  
For an S-space X and the order-m infinitesimal r-disk D_m^r, the jet functor assigns to T the maps T×_S D_m^r→X; its representing space, when it exists, is J_m^r X, and the analytic version parametrizes germs modulo equality of Taylor coefficients through total order m. Postcomposition by X→Y induces J_m^r X→J_m^r Y, while restriction of disks gives order-truncation maps and the base-point projection J_m^r X→X. Based jets compose by substitution of representatives whose source and target base points match, followed by truncation, using compatible source orders; this composition is independent of representatives.

Built on: Infinitesimal disk.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ReductiveGroupsPartII §RG2.3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [LocalVariationalFieldTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalVariationalFieldTheory) (narrower); [FormalLaurentPuiseux §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalLaurentPuiseux) (narrower).  
Needed by 1 paper (not checked):

- [Ngaiming Mok, Jonathan Pila, Jacob Tsimerman, *Ax-Schanuel for Shimura varieties*, Annals of Mathematics 189 (2019), no. 3](https://annals.math.princeton.edu/2019/189-3/p07): as Jet space (g-variable finite-order algebraic and analytic jets); Jet prolongation (postcomposition functor and order-truncation maps); Jet composition (composition of based jets followed by total-order truncation)

### Jordan block

For d≥1 and a scalar lambda, the Jordan block J_d(lambda) has lambda on the diagonal, ones immediately above the diagonal, and zero entries elsewhere. A nilpotent Jordan block is J_d(0); the largest block size of a nilpotent operator is its nilpotency index.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MatrixFunctionsAndMatrixEquations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MatrixFunctionsAndMatrixEquations) (same).  
Needed by 1 paper (not checked):

- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Jordan block (nilpotent blocks and a lower bound on their largest length)

### Jordan set of a discrete-series representation

Also: Jordan set; Jordan blocks of a discrete-series representation.  
For a classical local group and a discrete-series parameter, its Jordan set records the pairs (rho,a) whose summands in the standard representation of the parameter are phi_rho tensor Sym^(a-1)(C^2), with rho a self-dual or conjugate-self-dual supercuspidal representation of a general linear group. For cuspidal representations in the reducibility-point description, the set consists of a≥1 satisfying 2s_pi(rho)-(a+1) in 2Z_(≥0), for each rho. These are representation-theoretic parameter blocks, not matrix Jordan blocks.

Built on: Local Langlands parameter; Local Langlands correspondence; Reducibility point; Conjugate self-dual representation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Langlands parameters, relevance, packets and Arthur parameters.  
Needed by 1 paper (not checked):

- [Jaime Lust and Shaun Stevens, *On depth zero L-packets for classical groups*, Proceedings of the London Mathematical Society 121 (2020), 1083–1120](https://arxiv.org/abs/1611.08421): as Jordan set (classical cuspidal Jordan set reconstructed from reducibility points)

### k-fold divisor function

Also: Divisor function; Generalized divisor function; Piltz divisor function; d_k.  
For an integer k≥1, d_k(n) is the number of ordered k-tuples (n_1,…,n_k) of positive integers with n_1⋯n_k=n; over F_q[T] the same count is taken over ordered k-tuples of monic polynomials with product a given monic f. Factors equal to 1 are allowed, d_1=1, and d_k is multiplicative with generating Dirichlet series ζ^k.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AnalyticNumberTheoryPartIII §11.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticNumberTheoryPartIII) (narrower).  
Status of the work: planned for PolynomialsOverFiniteFields, after §1.2.  
Needed by 1 paper (not checked):

- [Will Sawin, *Square-root cancellation for sums of factorization functions over squarefree progressions in $\mathbb{F}_q[t]$*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a3): as Divisor function (ordered k-tuples of monic polynomials over F_q)

### k-fold irreducible polynomial

Also: k-fold irreducible polynomial; k-transitive polynomial.  
A separable degree-n polynomial over K is k-fold irreducible, for 1≤k≤n, if its Galois group acts k-transitively on its distinct roots. Equivalently, after adjoining any ordered j distinct roots with 0≤j<k, the polynomial remaining after removing their linear factors is irreducible over the resulting field.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PolynomialGaloisGroupsPartII §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PolynomialGaloisGroupsPartII) (same).  
Needed by 1 paper (not checked):

- [Lior Bary-Soroker, Dimitris Koukoulopoulos, Gady Kozma, *Irreducibility of random polynomials: general measures*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/233-3): as k-fold irreducibility (k-fold irreducibility over Q)

### Kappa orbital integral

Also: κ-orbital integral.  
For a regular rational point x with connected torus stabilizer and a character kappa of its stable-orbit cohomology kernel, define O_x^kappa(f) as the sum of kappa(inv(x,x-prime)) O_(x-prime)(f) over rational orbits in its stable orbit. Use compatible stabilizer measures and the stated sign of inv; the trivial character gives the stable orbital integral. The same definition applies to relative group actions when those orbit invariants and integrals are defined.

Built on: Orbital integral; Stable orbit invariant; Stable orbital integral.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EndoscopicTransferAndUnitaryTraceComparison §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (same); [EndoscopicTransferAndUnitaryTraceComparisonPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparisonPartII) (narrower).  
Needed by 1 paper (not checked):

- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Kappa orbital integral (ordinary and relative unitary orbital sums)

### Kato cohomology

For q≥1, Kato cohomology with n-torsion coefficients is H_n^q(R)=H^q_et(R,(Z/n)(q−1)), with hypercohomology understood for logarithmic characteristic-p coefficient complexes. Its torsion version is the direct limit over n under the standard coefficient maps; over a field the degree-two group is the Brauer group.

Built on: Étale Tate twist; Hypercohomology.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [QuadraticFormInvariantsPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuadraticFormInvariantsPartII) (narrower).  
Status of the work: planned for a new roadmap: fields and their Galois cohomology: primary, purely transcendental and locally finite extensions, differential fields, essential dimension, and Kato's ramification of Galois cohomology classes.  
Needed by 1 paper (not checked):

- [Martin Bright, Rachel Newton, *Evaluating the wild Brauer group*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-2): as Kato cohomology (general)

### Kato complex

For a scheme X with a dimension function and twisted field cohomology admitting compatible residues and transfers, the Kato complex has degree a term direct_sum_(x∈X_a) H^(r+a)(k(x),Z/n(s+a)). Its differential from y to a codimension-one specialization x is the sum of residues at the points above x in the normalization of the closure of y, followed by corestriction to k(x), and is zero for other pairs. Use the residue/transfer sign convention in which these maps form a homological complex, so d lowers a and d²=0.

Built on: Twisted Galois cohomology; Galois cohomology residue; Galois cohomology corestriction.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [LogicAndDefinabilityInNumberTheoryPartII §1.1a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogicAndDefinabilityInNumberTheoryPartII) (narrower); [MotivesAndAlgebraicCycles §0.5b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Needed by 1 paper (not checked):

- [Uwe Jannsen, *Hasse principles for higher-dimensional fields*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p01): as Kato complex (dimension-indexed C^(r,s), with (r,s)=(2,1),(1,0),(0,0))

### Kato ramification filtration

Also: Kato filtration; Swan conductor filtration.  
For a henselian discretely valued field K with uniformizer π, fil_n H^q(K), n≥0, consists of classes χ for which {χ,1+π^{n+1}T} vanishes in the nearby-cycle cohomology of O_K[T]. Equivalently one tests cup products with 1+π^{n+1}O_L after all henselian valuation extensions with maximal ideal generated by π; the condition is independent of π.

Built on: Kato cohomology; Nearby-cycle cohomology; Kummer symbol.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fields and their Galois cohomology: primary, purely transcendental and locally finite extensions, differential fields, essential dimension, and Kato's ramification of Galois cohomology classes.  
Needed by 1 paper (not checked):

- [Martin Bright, Rachel Newton, *Evaluating the wild Brauer group*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-2): as Kato filtration (henselian DVR, all cohomological degrees; pullback to Br(X) at the generic point of the special fiber)

### Kato residue map

For a henselian discretely valued field K with residue field F, the residue map on fil_0 H^q(K) is the projection onto H^{q−1}(F) under χ=iota^q(a)+iota^{q−1}(b) cup {π}. Although the splitting uses a uniformizer π, the residue b does not; a residue on a scheme is viewed in its unramified cohomology when it extends from the function field.

Built on: Kato ramification filtration; Canonical lifting in Kato cohomology; Kummer symbol.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HeightsRationalPointsAndObstructions §2.16b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower).  
Status of the work: planned for a new roadmap: fields and their Galois cohomology: primary, purely transcendental and locally finite extensions, differential fields, essential dimension, and Kato's ramification of Galois cohomology classes.  
Needed by 1 paper (not checked):

- [Martin Bright, Rachel Newton, *Evaluating the wild Brauer group*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-2): as Kato residue map (residue of fil_0 Brauer classes, with unramified extension to the smooth special fiber)

### Kato Swan conductor

Also: Swan conductor.  
The Kato Swan conductor of a class χ in H^q(K) of a henselian discretely valued field is the least integer n≥0 such that χ∈fil_n H^q(K). This uses Kato’s exhaustive ramification filtration; in particular classes in fil_0 have conductor zero, including the zero class in this convention.

Built on: Kato ramification filtration.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ArithmeticGaloisRepresentations §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower).  
Status of the work: planned for a new roadmap: fields and their Galois cohomology: primary, purely transcendental and locally finite extensions, differential fields, essential dimension, and Kato's ramification of Galois cohomology classes.  
Needed by 1 paper (not checked):

- [Martin Bright, Rachel Newton, *Evaluating the wild Brauer group*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-2): as Swan conductor (possibly imperfect residue field and higher Kato cohomology)

### Kimberlite

Also: v-sheaf analogue of a formal scheme.  
A kimberlite is a prekimberlite X that is valuative (satisfies the valuative extension property relative to its formal base, i.e. is partially proper in Gleason's sense) and whose analytic locus X^an is a locally spatial diamond with quasicompact specialization map sp: |X^an|→|X^red|. Kimberlites play for v-sheaves the role of formal schemes: they have reductions, analytic loci, tubes and nearby cycles.

Built on: Prekimberlite; Locally spatial diamond.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondsAndVStacksPartII §D11.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacksPartII) (same).  
Needed by 1 paper (not checked):

- [Ian Gleason, João Lourenço, *Tubular neighborhoods of local models*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0028): as Kimberlite (general)

### Kirillov model

For an irreducible generic representation π of GL₂(F) and a nontrivial additive character ψ, its Kirillov model is the image of its Whittaker model under W↦(y↦W(diag(y,1))) on F×. The GL₂-action is transported from π, and its restriction to the mirabolic subgroup sends f(y) to ψ(by)f(ay) for the matrix with top row (a,b) and bottom row (0,1).

Built on: Generic representation; Mirabolic subgroup.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [GL2AutomorphicRepresentationsAndTransfer §R16.2.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GL2AutomorphicRepresentationsAndTransfer).  
Needed by 1 paper (not checked):

- [Gal Dor, *Exotic Monoidal Structures and Abstractly Automorphic Representations for GL(2)*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Kirillov model (generic irreducible smooth GL₂(F), with P-action f(y)↦ψ(by)f(ay))

### Kirillov–Kostant–Souriau measure

Also: KKS measure.  
On a real coadjoint orbit through ξ, the Kirillov–Kostant–Souriau form is ω_ξ(ad*X ξ,ad*Y ξ)=ξ([X,Y]); in the imaginary-dual convention replace the right side by ξ([X,Y])/i. On a 2d-dimensional orbit the normalized KKS measure is the positive Liouville density |ω^d|/((2π)^d d!), and for a finite disjoint union of orbits sum the measures.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantitativeOrbitMethodAndMicrolocalAnalysisOnLieGroups) (same); [HamiltonianReduction §R2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction) (narrower).  
Needed by 1 paper (not checked):

- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Kirillov–Kostant–Souriau measure (regular coadjoint multiorbits in i g* with the (2π)^(-d) normalization)

### Knot

A knot is a smooth or tame embedding of S¹ into S³, considered up to ambient isotopy. Its complement is S³ minus its image, and it is a hyperbolic knot when that complement admits a complete finite-volume hyperbolic metric.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeometricTopology §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (same); [GeometricTopology §Knots have no privileged type.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (wider).  
Needed by 1 paper (not checked):

- [Uri Bader, David Fisher, Nicholas Miller, Matthew Stover, *Arithmeticity, superrigidity, and totally geodesic submanifolds*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.4): as Knot in the three-sphere and its complement (smooth or tame knots in S³ and hyperbolic complements)

### Kodaira–Spencer map

Also: Kodaira–Spencer isomorphism; KS.  
For a filtered vector bundle with integrable connection (E,∇,Fil^•) on a smooth (or log smooth) space S satisfying Griffiths transversality, the Kodaira–Spencer map is the O_S-linear map gr^pE→gr^{p−1}E⊗Ω¹_S(log) induced by ∇; for a smooth proper family it recovers the classical map T_S→R¹f_*T_{X/S}, and for an abelian scheme it is ω_A⊗ω_{A^∨}→Ω¹_S. On Shimura varieties of Hodge or abelian type it yields the Kodaira–Spencer isomorphism between the automorphic bundle attached to g/p_μ (or n^∨ via the Killing form) and Ω¹(log), with p-adic forms obtained by pullback along the Hodge–Tate period map.

Built on: Filtered vector bundle with connection; Gauss–Manin connection; Logarithmic differential module; Automorphic vector bundle; Hodge–Tate period map; Tangent bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PELModuli §M2.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower).  
Status of the work: planned for GaussManinAndKatzPCurvature, after §3.4.  
Needed by 1 paper (not checked):

- [Juan Rodríguez Camargo, *Locally analytic completed cohomology*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1077): as Kodaira-Spencer isomorphism (K_p-equivariant isomorphism π_HT^{tor,*}(g^{c,0}/p^{c,0}_μ)≅π_{K_p}^*Ω¹_Sh(log)(−1) on the infinite-level toroidal Shimura variety)

### Kohnen plus space

For half-integral weight k+1/2 with k an integer and the compatible theta multiplier at level 4N, N odd, the Kohnen plus space consists of forms whose Fourier coefficients vanish unless (-1)^k n is congruent to 0 or 1 modulo 4. Specify whether the ambient space consists of holomorphic forms, cusp forms or Maass forms and retain any nebentypus and spectral parameter; the residue condition also applies to negative Fourier indices.

Built on: Maass cusp form; Theta multiplier.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [MetaplecticAutomorphicForms §7.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [HalfIntegralWeightModularForms §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HalfIntegralWeightModularForms) (narrower); [HalfIntegralWeightModularForms §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HalfIntegralWeightModularForms) (narrower).  
Needed by 1 paper (not checked):

- [W. Duke, Ö. Imamoḡlu, Á. Tóth, *Geometric invariants for real quadratic fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p08): as Kohnen plus space (weight 1/2 Maass cusp forms at level 4; n=0 or 1 modulo 4)

### Kottwitz–Rapoport stratum

Also: KR stratum.  
For an integral moduli space with a local-model diagram, a Kottwitz–Rapoport stratum is the locally closed locus where the associated lattice modification has a fixed parahoric relative position. Equivalently, pull back a Schubert orbit in the special-fiber local model through the diagram and descend the invariant locus; admissible positions label the strata in the Shimura setting.

Built on: Perfect local model; Schubert cell; Admissible set.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ShimuraVarietiesPartII §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarietiesPartII) (narrower).  
Status of the work: planned for ShimuraVarietiesPartII, after §6.1.  
Needed by 1 paper (not checked):

- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Kottwitz–Rapoport stratum (parahoric Shimura models with an admissible local-model diagram)

### Krämer model

Also: Unitary Rapoport–Zink space with Krämer level.  
For a ramified quadratic local extension and a fixed supersingular hermitian framing module, the Kramer Rapoport–Zink model is the formal moduli space of formal hermitian modules with a framing quasi-isogeny and a Lie filtration satisfying the Kramer signature condition. The quasi-isogeny is specified on the uniformizer-zero fiber, and height, polarization or similitude compatibility and the equivalence relation are fixed as part of the moduli datum; the unitary signature-(n-1,1) version uses a height-zero framing and identifies polarizations up to allowed base-field units.

Built on: Formal hermitian module; Krämer signature condition; Quasi-isogeny; Adic formal scheme.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [PELModuliPartII §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower).  
Needed by 1 paper (not checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Krämer model (ramified unitary Rapoport–Zink space of signature (n-1,1))

### Krämer signature condition

Also: Kramer filtration condition.  
For a rank-n Lie bundle with an action of a quadratic local integer ring O_E, the Kramer signature condition of type (n-1,1) includes an O_E-stable locally direct-summand subbundle F of rank n-1. O_E acts on F by the conjugate structural embedding and on Lie/F by the structural embedding; the filtration is additional moduli data, not just equality of characteristic polynomials.

Built on: Formal hermitian module; Lie algebra of a group scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PELModuliPartII §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (same).  
Needed by 1 paper (not checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Krämer signature condition (rank n-1 conjugate-eigen subbundle and rank-one structural quotient)

### Kudla Green function

On the symmetric domain of negative lines in a hermitian space, let R(x,z) be the nonnegative majorant from minus the norm of the projection of x onto z. The Kudla divisor Green function is beta_1(2 pi R(x,z)), where beta_1(t)=integral_1^infinity exp(-tu) du/u; automorphic versions sum this kernel over special vectors with the specified Schwartz weights, and tuples use the associated Green-current product with the positive-definite parameter scaling.

Built on: Green function for a divisor; Hermitian symmetric domain; Schwartz–Bruhat function; Special cycle on a unitary Shimura variety; Star product of Green currents.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [GrossZagierAndArithmeticHeightsPartII §12.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeightsPartII) (narrower); [GrossZagierAndArithmeticHeightsPartII §13.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeightsPartII) (narrower).  
Status of the work: defined in GrossZagierAndArithmeticHeightsPartII §12.3.  
Needed by 1 paper (not checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Kudla Green function (unitary special cycles and the exponential-integral kernel)

### Kuga–Sato variety

A Kuga–Sato variety is a smooth projective desingularization of a fiber power of the universal elliptic curve over a modular curve, after extending the family over its cusps. One chooses a sufficiently fine level for the universal family and specifies the compactification and resolution; the power is part of the data.

Built on: Modular curve; Resolution of singularities.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [WeightsInEtaleCohomology §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeightsInEtaleCohomology) (same); [WeightsInEtaleCohomology §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/WeightsInEtaleCohomology) (same).  
Needed by 1 paper (not checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Kuga–Sato variety (desingularized (2κ−2)-fold universal elliptic-curve fiber product at fine level)

### Kummer quotient of an elliptic curve

Also: Standard projection of an elliptic curve.  
For an elliptic curve E, the Kummer quotient is the quotient morphism E→E/{1,[-1]}, whose target is the genus-zero curve identified with P^1 by a Weierstrass x-coordinate. In characteristic different from two it is a separable degree-two map branched at the images of E[2], and the origin maps to infinity in the usual coordinate.

Built on: Elliptic curve with level structure.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [ArithmeticDynamics §6.57](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower); [ArithmeticDynamics §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Standard projection of an elliptic curve (Legendre x-projection with branch values 0,1,t,infinity)

### Kuznetsov orbital integral

For a reductive local group with maximal unipotent U and generic character psi, a Kuznetsov orbital integral is a Whittaker-weighted integral of a test function along a U times U double orbit, using a quotient by its stabilizer when needed. In the SL_2 convention u(x)=[[1,x],[0,1]], w(a)=[[0,-a^(-1)],[a,0]], it is integral f(u(x)w(a)u(y))psi(x+y)dxdy for a nonzero; the singular central orbits give integral f(±u(x))psi(x)dx. Measures and inversion of either character are part of the convention.

Built on: Test function; Whittaker datum; Self-dual Haar measure.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [PairsOfFramesAtOnePlace §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/PairsOfFramesAtOnePlace); [BesselPoincareSeriesAndGramBounds §5.17c](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/BesselPoincareSeriesAndGramBounds).  
Status of the work: planned for AutomorphicSpectralTheory, after §6.19.  
Needed by 1 paper (not checked):

- [Zhengyu Mao, Chen Wan, Lei Zhang, *Relative Langlands duality for some strongly tempered spherical varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-3): as Kuznetsov orbital integral (SL_2 regular and singular Whittaker orbital integrals; positive psi exponents)

### L-parabolic subgroup

Also: Parabolic subgroup of an L-group.  
For an algebraic L-group Ĝ⋊Γ, an L-parabolic is a subgroup, up to Ĝ-conjugacy, of the form P̂⋊Γ for a Γ-stable parabolic P̂ in a compatible pinned realization. An L-Levi in it is similarly M̂⋊Γ for a compatible Γ-stable Levi factor M̂ of P̂; these are the subgroups used in the L-complete-reducibility test.

Built on: L-group; Levi quotient.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LanglandsParameterStacks §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (wider); [ReductiveGroupsPartII §Standard Levi subgroups on field-valued points.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as L-parabolic subgroup (parabolics and corresponding Levi subgroups in an algebraic L-group over k)

### Lafforgue pseudocharacter

Also: G-pseudocharacter.  
For an affine group scheme G with specified identity component G^0 and a group Gamma, a G-pseudocharacter over A is a family of algebra maps Theta_n:O[G^n]^(G^0)→Maps(Gamma^n,A), for simultaneous conjugation invariants. These commute with substitutions of variables by maps of finite index sets and with multiplying the last two variables, so a representation induces Theta_n(f)(gamma_1,...,gamma_n)=f(rho(gamma_1),...,rho(gamma_n)). For topological Gamma and A require each resulting function to be continuous.

Built on: Identity component of a group scheme; Affine invariant-theory quotient.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [LanglandsParameterStacks §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (narrower); [IntegralHeckeAndGaloisDeterminants §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralHeckeAndGaloisDeterminants) (narrower).  
Needed by 1 paper (not checked):

- [Vytautas Paškūnas and Julian Quast, *On local Galois deformation rings: generalised reductive groups*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Lafforgue pseudocharacter (general)

### Lagrangian subbundle

Also: Maximal isotropic subbundle.  
Let G be a vector bundle of rank 2m on a scheme X, equipped with a nondegenerate line-bundle-valued alternating, skew-Hermitian or other ε-Hermitian pairing (for Hermitian types, relative to an involution σ of X). A Lagrangian subbundle is a subbundle E⊂G (locally a direct summand) of rank m on which the pairing vanishes identically; equivalently E equals its own orthogonal, and the form identifies G/E with the twisted dual of σ*E.

Built on: Hermitian form on a vector bundle; Isotropic flag variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [MordellLawrenceVenkatesh §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (narrower); [PELModuliPartII §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower); [ArithmeticStatisticsPartVII §Ogr smooth projective](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartVII) (narrower).  
Status of the work: planned for AlgebraicVectorBundles, after §3.3.  
Needed by 1 paper (not checked):

- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Lagrangian subbundle (rank-m subbundle of a rank-2m twisted skew-Hermitian bundle on a curve with étale double cover)

### Laplacian on the Berkovich projective line

On the Berkovich projective line over a complete algebraically closed nonarchimedean field, the potential-theoretic Laplacian of a piecewise affine function on a finite subtree is the measure whose mass at a vertex is the sum of its outgoing slopes, extended to functions with a measure or distributional Laplacian. Fix the sign and normalization by Delta log^+|z|=delta_Gauss-delta_infinity; in the complex analogue use dd^c=(i/pi) partial bar-partial, giving unit-circle probability measure minus delta_infinity. Logarithmic singularities and boundary terms at classical points are included by this distributional extension.

Built on: Berkovich projective line.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticDynamics §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (same); [ArithmeticDynamics §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (same); [TropicalAndBerkovichArithmetic §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TropicalAndBerkovichArithmetic) (narrower); [ArithmeticDynamics §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Laplacian on the Berkovich projective line (local potential theory for Legendre Lattes maps at all places)

### Lattice over a global function ring

Also: Function-field lattice.  
Let A be a function ring regular away from ∞ and let K_∞ be its fraction field completed at ∞, allowing a specified extension of its constant field. An A-lattice in a finite-dimensional K_∞-space V is a finitely generated A-submodule that is discrete in V and whose K_∞-span is V; full lattices have rank dim V.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ArithmeticStatisticsPartIII §2.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartIII) (narrower).  
Status of the work: planned for GlobalFields, after §3.2.  
Needed by 1 paper (not checked):

- [Bruno Anglès, Tuan Ngo Dac, Floric Tavares Ribeiro, *A class formula for admissible Anderson modules*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/229-2): as Lattice (general)

### Lattès map

A Lattès map is a rational self-map f of P^1 obtained from a finite quotient pi:E→P^1 of an elliptic curve and an affine endomorphism a:E→E of degree greater than one satisfying pi composed with a=f composed with pi. The quotient and endomorphism are specified as data; for pi the quotient by [-1] and a=[m], the resulting degree is m^2 when m is prime to the characteristic.

Built on: Kummer quotient of an elliptic curve.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [ArithmeticDynamics §6.66](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower); [ArithmeticDynamics §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower); [ArithmeticDynamics §6.35](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower); [ArithmeticDynamics §6.54](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Lattès map (duplication on the Legendre curve; f_t(x)=(x^2-t)^2/(4x(x-1)(x-t)))

### Laurent F-crystal

On the prismatic site, put R_Delta=(O_Delta[1/I_Delta]) completed p-adically. A Laurent F-crystal is a pullback-compatible sheaf of finite projective R_Delta-modules with an isomorphism Phi*E to E; the derived variant uses perfect complexes, derived p-completion and coherent derived base-change equivalences.

Built on: Absolute prismatic site; Prismatic structure sheaf; Inversion of an invertible ideal; Derived adic completion; Perfect complex.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PrismaticCohomologyPartIII §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartIII) (same).  
Needed by 1 paper (not checked):

- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Laurent F-crystal (finite projective and perfect-complex Laurent coefficients with invertible Frobenius)

### Leaf germ

For an integrable holomorphic tangent distribution of rank r near a regular point x, its leaf germ at x is the germ of the connected r-dimensional integral manifold through x tangent to the distribution. Equivalence is agreement on a sufficiently small neighborhood of x; only the nonsingular locus is used.

Built on: Algebraic foliation; Analytic germ.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexKahlerGeometry, after §1.3.  
Needed by 1 paper (not checked):

- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Leaf germ (complex leaves at regular points of the chosen vector fields)

### Lebesgue measure class on a smooth manifold

Also: smooth measure class; Lebesgue null sets on a manifold; almost every point of a manifold.  
On a C¹ manifold M of dimension n, a subset is null if its image in every chart has Lebesgue measure zero in R^n. The Lebesgue measure class is the class of measures with exactly these null sets, e.g. the volume of any Riemannian metric or of any smooth positive density; 'almost every x∈M' refers to it.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SobolevMapsBetweenManifolds §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SobolevMapsBetweenManifolds) (same).  
Needed by 1 paper (not checked):

- [Nicolas de Saxcé, *Rational approximations to linear subspaces*, Annals of Mathematics 203 (2026), no. 3](https://doi.org/10.4007/annals.2026.203.3.2): as Lebesgue measure on the real Grassmannian (the Grassmannian X_l(R), represented by the O(d)-invariant probability measure; only the class matters)

### Left Kan extension

The left Kan extension of F:C→D along u:C→E is a functor Lan_uF:E→D with the universal natural transformation F→(Lan_uF)∘u. When the relevant colimits exist, its value at e is colim_{(u(c)→e)}F(c); in infinity-categories these are homotopy-coherent colimits.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GeneralizedCohomology §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (same); [EnhancedDerivedSheaves §E3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower); [EnhancedDerivedSheaves §E5:animation.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Left Kan extension (derived extension from polynomial or smooth algebras)

### Lelong number

For a plurisubharmonic function φ near x∈C^n, ν(φ,x)=sup{γ≥0: φ(z)≤γ log|z−x|+O(1) near x}, equivalently liminf_(z→x)φ(z)/log|z−x|. For a singular metric with psh weights one uses φ=−log‖s‖ in a local frame; along a prime divisor P one takes the generic, equivalently minimal, Lelong number on P, which is independent of coordinates and frames.

Built on: Plurisubharmonic function; Singular Hermitian metric.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [SingularHermitianMetricsAndL2Methods §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods) (same); [SingularHermitianMetricsAndL2Methods §Lelong numbers.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods) (same).  
Needed by 1 paper (not checked):

- [Ana María Botero, José Ignacio Burgos Gil, David Holmes, Robin de Jong, *Rings of Siegel–Jacobi forms of bounded relative index are not finitely generated*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0059): as Lelong number (psh functions and psh metrics; generic value along prime divisors of models)

### Level of distribution

Also: Distribution level; Bombieri–Vinogradov exponent.  
An arithmetic function f (on integers, or on monic polynomials in F_q[T]) has level of distribution θ if its sums over residue classes a modulo g are approximated by the expected main term for all moduli up to X^θ, where X is the length of the sum (X=q^n for degree-n polynomials). In the averaged (Bombieri–Vinogradov) form the sum over g≤X^θ of max over (a,g)=1 of the error is ≪X(log X)^(−A); in the individual power-saving form, for every such modulus and every class the error is at most C(X/|g|)^(1−δ) with C,δ uniform.

Built on: Arithmetic progression; Euler totient function.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SieveMethodsAndPrimePatterns §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SieveMethodsAndPrimePatterns) (narrower); [SieveMethodsAndPrimePatterns §Level of distribution of a sieve family.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SieveMethodsAndPrimePatterns) (narrower).  
Status of the work: planned for SieveMethodsAndPrimePatterns, after §3.1.  
Needed by 1 paper (not checked):

- [Will Sawin, *Square-root cancellation for sums of factorization functions over squarefree progressions in $\mathbb{F}_q[t]$*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a3): as Level of distribution (individual-modulus power-saving form over F_q[t] for squarefree moduli of degree ≤θn, error C q^((n−m)(1−δ)))

### LF-space

Also: LF space.  
An LF-space over a complete valued field is a countable inductive limit of Fréchet spaces in the category of locally convex vector spaces. A strict LF-space additionally requires the transition maps to identify each term topologically with a closed subspace of the next; strictness is not implicit here.

Built on: Fréchet space; Locally convex nonarchimedean vector space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.5.41](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower); [LocallyConvexDuality §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyConvexDuality) (narrower).  
Status of the work: planned for LocallyAnalyticDistributions, after §0.0.  
Needed by 1 paper (not checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as LF space (nonarchimedean inductive limits, especially dagger-algebra Banach presentations)

### Lie algebra homology

For a Lie algebra g over a field and a left g-module M, Lie algebra homology is H_i(g,M)=Tor_i^(U(g))(k,M), where k is the trivial right module. It is computed by the Chevalley–Eilenberg chain complex with term M tensor wedge^i g in homological degree i, or cohomological degree −i; the dual derived construction RHom_(U(g))(k,M) gives cohomology. For a specified completed enveloping algebra and solid coefficients, use the corresponding continuous completed derived tensor and Hom rather than the algebraic ones.

Built on: Arens–Michael envelope; Solid vector space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [PadicFamiliesPartII §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicFamiliesPartII) (narrower).  
Needed by 1 paper (not checked):

- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Lie algebra homology (Algebraic and solid completed homology for p-adic Lie algebras)

### Lie algebroid

Also: Lie–Rinehart algebra.  
A Lie algebroid on a ringed space or scheme X over a base k is an O_X-module A (usually quasi-coherent or locally free) with a k-bilinear Lie bracket on local sections and an O_X-linear anchor a:A→T_X that is a Lie algebra homomorphism, such that [x,fy]=f[x,y]+a(x)(f)y. Over an affine base this is a Lie–Rinehart algebra; examples are T_X itself and action algebroids O_X⊗g for a Lie algebra g acting on X.

Built on: Tangent bundle.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [LieGroupoidsPoisson §G1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LieGroupoidsPoisson) (narrower); [FormalConnectionsOpers §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers) (narrower).  
Status of the work: planned for FormalConnectionsOpers, after §7.1.  
Needed by 1 paper (not checked):

- [Juan Rodríguez Camargo, *Locally analytic completed cohomology*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1077): as Lie algebroid (quasi-coherent Lie algebroids, e.g. equivariant ones on the flag variety)

### Lie module of an Anderson module

For an Anderson A-module E over R, its Lie module is Lie(E)=R^d with A acting through the constant coefficient ∂E_a of E_a. After scalar extension to an R-algebra S this gives Lie_E(S); over the completion at infinity in generic characteristic, the differential action extends to the completed fraction field.

Built on: Anderson module.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DrinfeldModulesAndTModulesPartII §Anderson t-modules and logarithmic subspaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DrinfeldModulesAndTModulesPartII).  
Status of the work: planned for DrinfeldModulesAndTModulesPartII, after §0.0.  
Needed by 1 paper (not checked):

- [Bruno Anglès, Tuan Ngo Dac, Floric Tavares Ribeiro, *A class formula for admissible Anderson modules*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/229-2): as Lie module (general)

### Lindelöf hypothesis

Also: Lindelöf hypothesis for L(s,φ); Lindelöf conjecture.  
For an L-function L(s,π) normalised to have critical line Re s=1/2, with analytic conductor C(π,s), the Lindelöf hypothesis is the bound |L(1/2+iτ,π)| ≪_ε C(π,1/2+iτ)^ε for every ε>0, uniformly in the stated aspects (t, level, spectral). For ζ it reads ζ(1/2+it) ≪_ε (1+|t|)^ε; it follows from the generalized Riemann hypothesis.

Built on: Automorphic L-function.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [RiemannHypothesisStatementsAndConsequences §9.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/RiemannHypothesisStatementsAndConsequences).  
Status of the work: planned for RiemannHypothesisStatementsAndConsequences, after §9.7.  
Needed by 1 paper (not checked):

- [Haseo Ki, *$L^4$-norms and sign changes of Maass forms*, Annals of Mathematics 204 (2026), no. 2](https://doi.org/10.4007/annals.2026.204.2.5): as Lindelöf hypothesis for an L-function (L(1/2+iτ,φ) ≪_ε ((1+|τ|)(1+t_φ))^ε for level-one Hecke–Maass forms)

### Linear Mahler system

Also: T-Mahler system; Mahler system.  
Let T be an n×n matrix of nonnegative integers acting on z=(z_1,…,z_n) by the monomial map Tz=(z^{t_1},…,z^{t_n}), t_i the rows of T. A vector f of (convergent) power series satisfies the T-Mahler system with matrix A∈GL_m(K(z)) if f(Tz)=A(z)f(z). Multivariate Mahler functions are the coordinates of such solutions; n=1, T=(q) recovers q-Mahler functions.

Built on: Ring of convergent power series; Mahler function.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DiophantineApproximationAndTranscendence §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiophantineApproximationAndTranscendence) (narrower).  
Status of the work: planned for DiophantineApproximationAndTranscendence, after §5.5.  
Needed by 1 paper (not checked):

- [Boris Adamczewski, Colin Faverjon, *Mahler’s method in several variables and finite automata*, Annals of Mathematics 204 (2026), no. 2](https://doi.org/10.4007/annals.2026.204.2.1): as Linear Mahler system (convergent series over Q̄, A invertible over Q̄(z))

### Lipschitz norm

Also: Bounded Lipschitz norm; ‖F‖_Lip.  
For a complex function F on a metric space (X,d), ‖F‖_Lip=sup_x|F(x)|+sup_{x≠y}|F(x)−F(y)|/d(x,y); F is Lipschitz when this is finite. Some authors take the maximum of the two terms instead of the sum, which gives an equivalent norm.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Kaisa Matomäki, Maksym Radziwiłł, Xuancheng Shao, Terence Tao, Joni Teräväinen, *Higher uniformity of arithmetic functions in short intervals II. Almost all intervals*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01408-6): as Lipschitz norm (functions on a filtered nilmanifold with its Mal'cev metric)

### Lisse derived category of a v-stack

For a small v-stack in the Fargues–Scholze sheaf formalism and ell invertible on the base, its lisse derived category is the category of coefficient complexes obtained by the lisse descent construction using smooth charts and the associated étale coefficient categories. Integral ell-adic coefficients are imposed by derived completion and rational coefficients by inverting ell, with any extension to Qbar_ell specified. On a classifying stack of a locally profinite group this gives the derived category of smooth representations in the coefficient convention.

Built on: v-stack; Adic coefficient complex; Smooth representation.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [VStackSheavesAndLisseCategories §VS3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (narrower); [VStackSheavesAndLisseCategories §VS3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (narrower).  
Needed by 1 paper (not checked):

- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Lisse derived category (Fargues–Scholze D_lis(Bun_G,Qbar_ell))

### Local Bessel period

For local Bessel data, the matrix-coefficient period is obtained from the functional f↦integral_B f(b)psi_B(b)db on compactly supported smooth functions. In the tempered setting define its regularized value on matrix coefficients through the canonical continuous extension to the weak Harish-Chandra Schwartz space, whenever the local Bessel extension theorem applies, using the specified Haar measures.

Built on: Bessel subgroup; Bessel character; Weak Harish-Chandra Schwartz space; Matrix coefficient.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GanGrossPrasadUnitaryGroups §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (narrower); [GanGrossPrasadUnitaryGroups §3.2a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (wider); [GanGrossPrasadUnitaryGroups §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GanGrossPrasadUnitaryGroups) (narrower).  
Needed by 1 paper (not checked):

- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Local Bessel period (continuous regularization on tempered matrix coefficients)

### Local Brauer invariant

Also: Hasse invariant of a central simple algebra.  
For a nonarchimedean local field K, the local Brauer invariant is the isomorphism inv_K:Br(K)→Q/Z, normalized so that the cyclic algebra for the unramified degree-n extension, arithmetic Frobenius σ and parameter π^a has invariant a/n modulo Z. This algebra has a generator u with ux=σ(x)u and u^n=π^a; the invariant is attached to its central-simple-algebra Brauer class.

Built on: Local field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassFieldTheory §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassFieldTheory) (same); [ClassFieldTheory §C.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassFieldTheory) (same).  
Needed by 1 paper (not checked):

- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Hasse invariant (division algebra with invariant 1/n and arithmetic Frobenius)

### Local EL datum

Also: EL Rapoport–Zink datum; EL datum.  
A local EL datum consists of a semisimple finite-dimensional algebra B over Q_p, a faithful finite B-module V, a minuscule cocharacter class for G=GL_B(V) with weights 0 and 1, and an acceptable isocrystal class in B(G,{μ}) in the bσ convention. An integral datum additionally fixes an order O_B and a periodic O_B-lattice chain whose automorphism model is specified, usually required to be parahoric; the reflex field is that of {μ}.

Built on: Local Shimura datum; Periodic lattice chain; Parahoric group scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [PELModuliPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower); [HeckeStacksAndLocalShtukas §HS3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeckeStacksAndLocalShtukas) (narrower).  
Needed by 1 paper (not checked):

- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as EL datum (semisimple Q_p-algebra, maximal order and periodic lattice chain; inverse μ convention)

### Local field

A local field is a nondiscrete locally compact topological field, including R, C, finite extensions of Q_p and finite extensions of F_q((t)). For an affine algebraic variety over it, the topology on rational points is induced by affine coordinates and is independent of the chosen embedding.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ProfiniteCohomologyPartII §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProfiniteCohomologyPartII) (same); [ReductiveGroupsPartII §RG2.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (wider).  
Needed by 1 paper (not checked):

- [Uri Bader, David Fisher, Nicholas Miller, Matthew Stover, *Arithmeticity, superrigidity, and totally geodesic submanifolds*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.4): as Local field and topology on rational points (all nondiscrete locally compact fields and rational-point topology)

### Local fundamental class

For a finite Galois extension E/F of nonarchimedean local fields, its fundamental class is the element of H^2(Gal(E/F),E^×) whose Brauer invariant is 1/[E:F] in Q/Z. The same convention for C/R selects its nonzero order-two class; normalize the invariant so that the unramified cyclic algebra for arithmetic Frobenius and a uniformizer has positive invariant 1/[E:F].

Built on: Local field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassFieldTheory §C.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassFieldTheory) (wider); [ClassFieldTheory §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassFieldTheory) (same); [ClassFieldTheory §10.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassFieldTheory) (narrower).  
Needed by 1 paper (not checked):

- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Local fundamental class (general)

### Local fundamental gerbe

Also: Local fundamental gerb.  
For a nonarchimedean local field F, the local fundamental gerbe is the compatible proalgebraic Galois extension assembled from relative local class-field fundamental classes over finite Galois extensions L/F, with kernel given by the slope protorus after passage to the limit. In the convention with local uniformizers corresponding to geometric Frobenius, the unramified degree-n cyclic presentation has a Frobenius lift d with d^n=pi^(-1); over R the corresponding extension of Gal(C/R) by C^times has a conjugation lift w with w^2=-1.

Built on: Galois gerbe; Protorus; Artin reciprocity map; Maximal unramified extension.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AutomorphicFormsOnReductiveGroups §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower).  
Status of the work: planned for ClassFieldTheory, after §9.1.  
Needed by 1 paper (not checked):

- [Mark Kisin, *Mod p points on Shimura varieties of abelian type*, Journal of the American Mathematical Society (2017)](https://people.math.harvard.edu/~kisin/preprints.html): as Local fundamental gerb (p-adic inverse-limit gerbe, real gerbe, and trivial auxiliary localizations)

### Local intersection multiplicity

For subvarieties or analytic subspaces meeting properly at an isolated point in a smooth ambient space, the local intersection multiplicity is the coefficient of that point in their intersection cycle. In the algebraic regular-local formulation it is the alternating sum of lengths of Tor groups, and for a complete intersection cut out on a smooth n-dimensional germ by f₁,…,f_n it is length O/(f₁,…,f_n).

Built on: Analytic germ; Complete intersection subscheme.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SchemeAndStackFoundations §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [EtaleDualityAndPerverseSheaves §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [ZeroDimensionalIdeals §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ZeroDimensionalIdeals) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §5.6.  
Needed by 1 paper (not checked):

- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Local intersection multiplicity (isolated intersections with a smooth leaf, including non-complete-intersections)

### Local logarithmic norm

For a finite extension K/Q_p, its logarithmic norm is the homomorphism ell_K:K^times→Q_p given by ell_K(x)=log_p(Norm_(K/Q_p)(x)), using log_p(p)=0. When such maps are assembled into a regulator one must specify any minus sign and whether the valuation is normalized by a uniformizer or by p.

Built on: Iwasawa logarithm.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [IntegralIwasawaTheoryPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralIwasawaTheoryPartII) (narrower); [IntegralIwasawaTheoryPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegralIwasawaTheoryPartII) (narrower).  
Needed by 1 paper (not checked):

- [Samit Dasgupta, Mahesh Kakde, Kevin Ventullo, *On the Gross–Stark Conjecture*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p03): as Local logarithmic norm (completion H_P; regulator coordinates use -ell_(H_P))

### Local model datum

Also: Local model triple.  
A local model datum consists of a connected reductive group G over a nonarchimedean local field F, a geometric conjugacy class {mu} of cocharacters, and a parahoric group scheme Gcal over O_F with generic fiber G. In the minuscule mixed-characteristic setting one takes F of characteristic zero and mu minuscule; a quasi-parahoric version allows a specified smooth stabilizer model between the connected parahoric and the full fixer.

Built on: Reductive group scheme; Cocharacter; Parahoric group scheme; Bruhat–Tits stabilizer group scheme.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [GeometricSatakeAndFusionPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusionPartII) (narrower).  
Needed by 1 paper (not checked):

- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Local model triple (minuscule class and quasi-parahoric model over a p-adic field)

### Local monodromy of a differential equation

For a linear analytic differential equation or flat connection on a punctured complex disk, its local monodromy is the automorphism of a solution fiber obtained by analytic continuation around a positively oriented generator of the punctured disk’s fundamental group. It is defined up to conjugacy after changing the base point or basis, and finite local monodromy means that this automorphism has finite order.

Built on: Integrable connection; Algebraic differential operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexComparisonPartII §C5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (wider); [ComplexComparisonPartII §C5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [ConformalMappingPartII §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConformalMappingPartII) (narrower).  
Needed by 1 paper (not checked):

- [Frank Calegari, Vesselin Dimitrov, Yunqing Tang, *The unbounded denominators conjecture*, Journal of the American Mathematical Society (2025)](https://math.uchicago.edu/~fcale/research.html): as Local monodromy of a differential equation (Rational equations with specified punctures and finite local monodromy)

### Local monodromy representation of a p-adic differential equation

Also: p-adic differential local monodromy representation.  
For a differential module with Frobenius over a Robba ring in the p-adic local-monodromy setting, pass to a finite local extension on which it becomes unipotent and take its horizontal realization with a logarithmic variable adjoined. Descent gives a finite-image inertia representation and a nilpotent monodromy operator commuting with inertia; the latter records logarithmic monodromy, with its sign fixed by the logarithmic-derivation convention. This construction is tensor-functorial and therefore applies to group-valued differential equations representation by representation.

Built on: Robba ring; Integrable connection; Frobenius structure; Group-valued coefficient object.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicDifferentialEquationsAndRigidCohomology §RD.2.34](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (same); [PadicDifferentialEquationsAndRigidCohomology §RD.2.37](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (same).  
Needed by 1 paper (not checked):

- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Local monodromy representation (Robba-ring restriction at infinity and its inertia/monodromy package)

### Local ring class field

For a quadratic extension K/F of nonarchimedean local fields and an O_F-order O in K, its local ring class extension is the finite abelian extension of K corresponding by local class field theory to the subgroup F^× O^×⊂K^×. When K/F is unramified and O=O_F+pi_F^s O_K, its Galois group is O_K^×/O^×, equivalently (O_K/pi_F^s O_K)^×/(O_F/pi_F^s O_F)^× for s≥1. This convention removes the valuation direction; specifying only the unit norm subgroup would leave an unramified extension ambiguity.

Built on: Local field; Order.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [LubinTateFormalModulesAndQuasiCanonicalLifts §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (narrower); [LubinTateFormalModulesAndQuasiCanonicalLifts §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (narrower); [LubinTateFormalModulesAndQuasiCanonicalLifts §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (narrower).  
Needed by 1 paper (not checked):

- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as Local ring class field (K=Phi unramified quadratic over Q_p, order Z_p+p^s O, degree p^(s−1)(p+1))

### Local Shimura correspondence

Also: Theta correspondence for Mp and odd SO.  
For a local field of characteristic zero and a fixed nontrivial additive character psi, the local Shimura correspondence assigns to an irreducible genuine representation of Mp_(2n) its nonzero small theta lift to the appropriate special orthogonal group of dimension 2n+1 and trivial discriminant. The target runs over the relevant quadratic spaces, and the correspondence includes this target form as well as the representation; its normalization depends on psi.

Built on: Local theta lift; Metaplectic group; Genuine representation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MetaplecticAutomorphicForms §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [MetaplecticAutomorphicForms §3.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [MetaplecticAutomorphicForms §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower).  
Needed by 1 paper (not checked):

- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Local Shimura correspondence (Mp_(2n) and all odd SO forms of dimension 2n+1 with trivial discriminant)

### Localization of an Arthur parameter

For a formal global Arthur parameter sum_i tau_i ⊠ S_(b_i), its localization at a place v is obtained by replacing each tau_i by the local Langlands parameter of tau_(i,v) and retaining the auxiliary Arthur SL_2 representation S_(b_i). The standard L-embedding and the self-duality, sign and determinant constraints identify this sum with a local Arthur parameter of the classical group, with the required outer-orbit convention in even orthogonal type. In the generic case the auxiliary factor is trivial and the result is a local Langlands parameter, which need not be tempered.

Built on: Global Arthur parameter; Local Langlands correspondence; L-homomorphism; Local Langlands parameter.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ModularityAndLanglandsExtensions §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularityAndLanglandsExtensions) (same).  
Needed by 1 paper (not checked):

- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Localization of an Arthur parameter (generic global parameter, so every Arthur SL_2 block has dimension one)

### Locally algebraic character

Also: Q_p-algebraic character.  
A character of the points of an algebraic group over a p-adic field is locally algebraic if on an open neighborhood of the identity it equals an algebraic character (using restriction of scalars when appropriate). For K× with a splitting coefficient field this means δ(z)=prod_tau tau(z)^{k_tau} times a locally constant character, with all k_tau integral.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [PhiGammaModulesAndIwasawaCohomology §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PhiGammaModulesAndIwasawaCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Locally algebraic character (characters of K×; generic parameter ratios and pairwise distinct embedding weights)

### Locally algebraic representation

For the local points of an algebraic group, a locally algebraic representation is generated by images of representations L⊗W, with L finite-dimensional algebraic and W smooth. In a given representation V, its locally algebraic vectors are the sum of the images of all equivariant maps L⊗W→V; the algebraic ground field and any restriction of scalars must be specified.

Built on: Smooth representation; Highest weight.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [LocallyAnalyticRepresentationsOfLocalGroups §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticRepresentationsOfLocalGroups) (narrower); [PadicLocalLanglandsForGL2Qp §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (narrower).  
Needed by 1 paper (not checked):

- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Locally algebraic representation (smooth generic GL_n principal series tensored with an algebraic highest-weight representation)

### Locally analytic character

A locally analytic character is a locally analytic group homomorphism from a p-adic analytic group to the additive or multiplicative group of the coefficient field, with the choice of target stated. For a K-analytic group and embedding σ:K→E, a character is locally σ-analytic when its differential is σ-linear; a smooth character is locally constant.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocallyAnalyticRepresentationsOfLocalGroups §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticRepresentationsOfLocalGroups) (narrower); [LocallyAnalyticRepresentationsOfLocalGroups §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticRepresentationsOfLocalGroups) (wider); [PadicHodgeParametersInLocallyAnalyticRepresentations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeParametersInLocallyAnalyticRepresentations) (narrower).  
Needed by 1 paper (not checked):

- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Locally analytic character (additive Q_p-analytic characters of T(K), with σ-analytic subclasses)

### Locally analytic function

A function between analytic manifolds over a complete valued field is locally analytic if around each point it is represented in coordinates by a convergent power series. For locally convex vector-valued functions one specifies the coefficient-space convergence topology, and Q_p-analyticity on a K-manifold uses its underlying Q_p charts.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [PadicLocalLanglandsForGL2Qp §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (narrower); [LocallyAnalyticRepresentationsOfLocalGroups §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticRepresentationsOfLocalGroups) (narrower); [CompletedCohomologyPartII §F.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompletedCohomologyPartII) (narrower).  
Needed by 1 paper (not checked):

- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Locally analytic function (locally Q_p-analytic functions on p-adic manifolds with locally convex coefficients)

### Locally analytic Jacquet module

Also: Emerton Jacquet module.  
For an essentially admissible locally analytic representation V and a parabolic P=MN, the locally analytic Jacquet module is obtained from V^{N_0}, for a suitable compact open N_0⊂N, by taking the finite-slope part for the contracting positive center monoid of M. The monoid acts by translation followed by the normalized averaging operator, and its finite-slope action extends to the full relevant Levi action; in the Borel case this is a T-representation.

Built on: Locally analytic vector; Dominant torus monoid.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OverconvergentAutomorphicForms §0.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OverconvergentAutomorphicForms) (same).  
Needed by 1 paper (not checked):

- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Locally analytic Jacquet module (Emerton J_B for B=TN, with averaging-normalized Hecke action)

### Locally analytic representation

A locally analytic representation of a p-adic Lie group G over a coefficient field E is a continuous action on a Hausdorff locally convex E-space for which every orbit map is locally analytic over a specified ground field. In the compact-type convention used for admissible representations, its strong dual is required to be coadmissible over D(H,E) for a compact open subgroup H; this is the additional condition called admissibility.

Built on: LB-space; Distribution algebra; Coadmissible module; Locally analytic vector.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocallyAnalyticRepresentationsOfLocalGroups §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticRepresentationsOfLocalGroups) (same); [PadicLocalLanglandsForGL2Qp §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (same); [LocallyAnalyticRepresentationsOfLocalGroups §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticRepresentationsOfLocalGroups) (same).  
Needed by 1 paper (not checked):

- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Locally analytic representation (locally Q_p-analytic representations on spaces of compact type); Admissible locally analytic representation (admissible: coadmissible strong dual over compact-open distribution algebras)

### Locally closed subdiamond

Let Y be a locally spatial diamond and D a locally closed subset of its underlying space stable under generalization. The associated locally closed subdiamond is the sub-v-sheaf sending a perfectoid test object S to maps S to Y whose underlying topological image is contained in D; the subset and its induced v-sheaf structure are part of the construction.

Built on: Diamond; Locally spatial diamond; v-stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondsAndVStacks §D5.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (same).  
Needed by 1 paper (not checked):

- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Locally closed subdiamond (locally closed generalizing subsets of a locally spatial diamond)

### Locally constant function

A function f:X→A is locally constant if every point has an open neighborhood on which f is constant. On a profinite X it factors through a finite discrete quotient; when A is a topological coefficient module, LC(X,A) can be equipped with the locally convex direct-limit topology of these finite-level function modules, which is not generally the uniform topology.

Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [ProetaleCohomologyOfPAdicCurvesAndTowers §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProetaleCohomologyOfPAdicCurvesAndTowers).  
Status of the work: planned for PadicFunctionalAnalysis, after §3.1.  
Needed by 1 paper (not checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Locally constant function (profinite flag spaces and finite-level direct-limit coefficient topology)

### Locally integral scheme

A scheme is locally integral if each point has an open neighborhood that is an integral scheme. For locally noetherian schemes this is equivalent to being reduced and locally irreducible; the definition is by integral open neighborhoods, not merely by asking for domain local rings without further hypotheses.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ShimuraVarietiesPartII §4.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarietiesPartII); [ShimuraVarietiesPartII §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarietiesPartII); [ShimuraCompactifications §7.36](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications).  
Status of the work: planned for SchemeAndStackFoundations, after §0.30.  
Needed by 1 paper (not checked):

- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Locally integral scheme (locally noetherian Shimura special fibers)

### Log affinoid perfectoid object

Also: Log affinoid perfectoid.  
For a locally Noetherian fs log adic space X over a p-adic field, an object U=lim U_i of X_prokét is log affinoid perfectoid if it has a presentation by affinoids U_i=(Spa(R_i,R_i^+),M_i) with compatible global charts P_i such that the completion (R,R^+) of colim(R_i,R_i^+) is a perfectoid affinoid algebra and the colimit monoid colim P_i is n-divisible for every n≥1. Such objects form a basis of X_prokét and are the log analogue of affinoid perfectoid objects of the pro-étale site.

Built on: Pro-Kummer-étale site; Perfectoid space; Fine saturated monoid.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HodgeTateAndCanonicalSubgroups §6.27](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (wider).  
Needed by 1 paper (not checked):

- [Juan Rodríguez Camargo, *Locally analytic completed cohomology*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1077): as Log affinoid perfectoid (general)

### Log fiber product

The fiber product of log schemes is the ordinary scheme fiber product with the log structure associated to the pushout of the two pulled-back log structures over the base log structure. In the integral or fine saturated category apply the corresponding integralization or saturation, including any induced change of underlying scheme; formal versions use completed underlying fiber products.

Built on: Log structure.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [CrystallineCohomology §CR.5:log-algebra.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower); [HodgeTateAndCanonicalSubgroups §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower).  
Needed by 1 paper (not checked):

- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Log fiber product (integral log (formal) fiber products)

### Log-crystalline equivariant vector bundle

For a G_K-equivariant vector bundle E on the Fargues–Fontaine curve with its chosen untilt point infinity, let M be its sections away from infinity over B_e=(B[1/t])^(Phi=1). It is log-crystalline if D_log(E)=(M tensor_(B_e) B_log[1/t])^G_K has K_0-dimension equal to rank E; it is potentially log-crystalline if this holds after restriction to G_L for some finite extension L/K, with the corresponding Hodge base.

Built on: Equivariant vector bundle; Fargues–Fontaine curve; Logarithmic Fargues–Fontaine period ring; Cyclotomic period.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VectorBundlesAndIsocrystalsPartII, after §1.8.  
Needed by 1 paper (not checked):

- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as Log-crystalline equivariant vector bundle (continuous G_K-equivariant bundles, condition on restriction away from infinity); Potentially log-crystalline equivariant vector bundle (potential condition after a finite extension L/K)

### Logarithmic differential boundary map

Also: Differential boundary map.  
For a smooth characteristic-p algebra, use the étale exact sequence 0→W_sΩ^r_log→W_sΩ^r→W_sΩ^r/dV^{s−1}Ω^{r−1}→0, with final map C^{−1}−1 in the chosen Cartier convention. Projection of a Witt differential to the last quotient followed by the connecting homomorphism gives δ_s:W_sΩ^r→H^1_et(W_sΩ^r_log)=H_{p^s}^{r+1}.

Built on: Logarithmic Hodge–Witt sheaf; de Rham–Witt complex; Cartier operator; Kato cohomology.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fields and their Galois cohomology: primary, purely transcendental and locally finite extensions, differential fields, essential dimension, and Kato's ramification of Galois cohomology classes.  
Needed by 1 paper (not checked):

- [Martin Bright, Rachel Newton, *Evaluating the wild Brauer group*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-2): as Differential boundary map (length-s de Rham–Witt boundary; s=1 for the refined conductor)

### Logarithmic energy

For a compactly supported finite positive Borel measure μ on C, its logarithmic energy is I(μ)=∫U^μ(z)dμ(z)=∫∫-log|z-w|dμ(z)dμ(w). It is permitted to equal +∞, including for nonzero atomic measures, and uses the same negative-log convention as the potential.

Built on: Logarithmic potential.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [AsymptoticsAndPotentialTheoryOfOrthogonalPolynomials §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AsymptoticsAndPotentialTheoryOfOrthogonalPolynomials) (same).  
Status of the work: defined in AsymptoticsAndPotentialTheoryOfOrthogonalPolynomials (Conventions).  
Needed by 1 paper (not checked):

- [Alexander Smith, *Algebraic integers with conjugates in a prescribed distribution*, Annals of Mathematics 200 (2024), no. 1](https://annals.math.princeton.edu/2024/200-1/p02): as Logarithmic energy (extended-real energy of compactly supported positive measures)

### Logarithmic Fargues–Fontaine period ring

Also: B_log.  
For a mixed-characteristic Hodge datum with tilt F and period ring B, let L on O_F^times be the logarithm of Teichmüller representatives, extended by zero on the constant-field Teichmüller units. Its logarithmic period ring is B tensor_(Sym_Z O_F^times) Sym_Z F^times; with a chosen valuation-one element x it is B[u], where u=L(x), Phi(u)=pu, N(u)=1 and g(u)=u+L(g(x)/x).

Built on: Fargues–Fontaine annulus period ring.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for VectorBundlesAndIsocrystalsPartII, after §1.8.  
Needed by 1 paper (not checked):

- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as Logarithmic period ring (Chapter 10 logarithmic ring over B for a discretely valued Hodge base)

### Logarithmic Hodge–Witt residue-kernel sheaf

For a pure-dimensional characteristic-p scheme Y with the required residue maps, ν^r_(Y,n) is the kernel of the boundary from the direct sum of W_nΩ^r_log at generic points to the direct sum of W_nΩ^(r−1)_log at codimension-one points, pushed to Y. Residues include normalization branches and traces; negative-degree sheaves are zero, and this is distinct from simply taking logarithmic differential forms on a singular Y.

Built on: Logarithmic Hodge–Witt sheaf; Residue map in Milnor K-theory.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [CrystallineCohomology §CR.6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower).  
Needed by 1 paper (not checked):

- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Logarithmic Hodge–Witt residue-kernel sheaf (normal-crossing special fiber, generic-to-codimension-one residues)

### Logarithmic potential

For a compactly supported finite positive Borel measure μ on C, its logarithmic potential in the negative-log convention is U^μ(z)=∫-log|z-w|dμ(w), with -log 0=+∞. The kernel is bounded below on the support for each fixed z, so the value is well defined in R∪{+∞}; noncompact or signed variants require explicit integrability conditions.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [RandomMatrices §10.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices) (narrower); [ArithmeticDynamics §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Alexander Smith, *Algebraic integers with conjugates in a prescribed distribution*, Annals of Mathematics 200 (2024), no. 1](https://annals.math.princeton.edu/2024/200-1/p02): as Logarithmic potential (compactly supported finite positive measures in C)

### Lubin–Tate extension

For a Lubin–Tate formal module F for a uniformizer pi of K, the Lubin–Tate extension is the union K_pi=union_(m≥1) K(F[pi^m]) inside a fixed algebraic closure. Its Galois group acts on the rank-one O_K Tate module through the Lubin–Tate character chi_pi:Gal(K_pi/K)≅O_K^×, with finite quotients (O_K/pi^m)^×. The uniformizer fixes the totally ramified abelian tower and the reciprocity normalization.

Built on: Lubin–Tate formal module; Tate module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LubinTateFormalModulesAndQuasiCanonicalLifts §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (same); [LubinTateFormalModulesAndQuasiCanonicalLifts §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LubinTateFormalModulesAndQuasiCanonicalLifts) (narrower); [RelativeFarguesFontaine §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontaine) (same).  
Needed by 1 paper (not checked):

- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as Lubin–Tate extension (Phi_n=Phi(F[pi^(n+1)]), with Phi_(−1)=Phi)

### Maass raising operator

For τ=u+iv the Maass raising operator on weight-k functions is R_k=2i∂/∂τ+k/v. It raises the weight by two, and R_k^j means R_{k+2j−2} composed through R_k, acting componentwise for vector-valued functions.

Built on: Vector-valued modular form; Dolbeault operator.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [QSeriesPartitionsAndMockModularForms §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QSeriesPartitionsAndMockModularForms) (same).  
Status of the work: defined in QSeriesPartitionsAndMockModularForms §8.2.  
Needed by 1 paper (not checked):

- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Maass raising operator (iterated operator R_k^j on representation-valued forms)

### Mahler function

Also: q-Mahler function; M-function; Mq-function.  
For an integer q≥2 and a field K (usually Q̄), a power series f∈K[[z]] is q-Mahler if there are polynomials p_0,…,p_m∈K[z], not all zero, with Σ_{j=0}^m p_j(z) f(z^{q^j})=0; equivalently the series f(z^{q^j}), j≥0, span a finite-dimensional K(z)-space. An M-function is a series that is q-Mahler for some q.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [DiophantineApproximationAndTranscendence §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiophantineApproximationAndTranscendence) (narrower).  
Needed by 1 paper (not checked):

- [Boris Adamczewski, Colin Faverjon, *Mahler’s method in several variables and finite automata*, Annals of Mathematics 204 (2026), no. 2](https://doi.org/10.4007/annals.2026.204.2.1): as Mahler function (one variable over Q̄; no condition p_0≠0)

### Mal'cev basis

Also: Malcev basis; Mal'cev basis adapted to a filtration.  
For a connected simply connected nilpotent Lie group G of dimension D with a cocompact lattice Γ and a filtration G_•, a Mal'cev basis adapted to G_• is a basis X_1,…,X_D of the Lie algebra such that each span(X_{j+1},…,X_D) is an ideal (so [X_i,X_j]=Σ_{k>max(i,j)}c_{ijk}X_k), the map (t_1,…,t_D)↦exp(t_1X_1)⋯exp(t_DX_D) is a diffeomorphism R^D→G carrying Z^D onto Γ, and each G_i is the image of {0}^{D−dim G_i}×R^{dim G_i}. Its rationality is measured by the heights of the structure constants c_{ijk}.

Built on: Filtered group; Lattice in a locally compact group; Lie group exponential map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Kaisa Matomäki, Maksym Radziwiłł, Xuancheng Shao, Terence Tao, Joni Teräväinen, *Higher uniformity of arithmetic functions in short intervals II. Almost all intervals*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01408-6): as Mal'cev basis (general, with rational structure constants)

### Mal'cev metric on a nilmanifold

Also: d_G; d_{G/Γ}; Green–Tao metric on a nilmanifold.  
Given a Mal'cev basis of G with coordinate map ψ:G→R^D, d_G is the largest right-invariant metric on G with d_G(g,1)≤|ψ(g)|_∞ for all g; the induced metric on G/Γ is d(xΓ,yΓ)=inf_{γ,γ'∈Γ}d_G(xγ,yγ'). It depends on the Mal'cev basis, but bases of bounded complexity give comparable metrics.

Built on: Mal'cev basis; Filtered nilmanifold.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Kaisa Matomäki, Maksym Radziwiłł, Xuancheng Shao, Terence Tao, Joni Teräväinen, *Higher uniformity of arithmetic functions in short intervals II. Almost all intervals*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01408-6): as Metric on a filtered nilmanifold (general)

### Mapping torus

For a self-homeomorphism f:X→X, the mapping torus is (X×[0,1])/((x,1)∼(f(x),0)), with its map to the circle. An isomorphism f*L≅L glues a local system L over X to one on the mapping torus; orientations are induced from those of X and the interval when f preserves orientation.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [SymplecticGeometry §S0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry) (narrower).  
Status of the work: defined in GraphsOfSpaces §6.3.  
Needed by 1 paper (not checked):

- [Amina Abdurrahman, Akshay Venkatesh, *Symplectic L-functions and symplectic Reidemeister torsion (mod squares)*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-3): as Mapping torus (general)

### Markoff graph

For a commutative ring R and a fixed Markoff equation, the Markoff graph has its chosen solution set as vertices and an undirected edge for each coordinate Vieta involution. Keep one generator-labelled edge per involution, including loops at fixed points and parallel edges if different moves agree, unless the simple-graph convention is explicitly requested.

Built on: Markoff–Hurwitz variety; Vieta involution.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [ArithmeticDynamicsPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamicsPartII) (narrower); [ClassicalArithmeticCompletion §4.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower).  
Needed by 1 paper (not checked):

- [Daniel E. Martin, *A new proof of Chen's theorem for Markoff graphs*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Markoff graph (nonzero solutions over F_p, coordinate-labelled moves and loops)

### Markoff number

Also: Markov number; Markoff sequence; Markoff numbers with multiplicity; Markoff triple.  
A Markoff triple is a solution (x,y,z) in positive integers of x²+y²+z²=3xyz; a Markoff number is a positive integer occurring as a coordinate of some Markoff triple (1, 2, 5, 13, 29, 34, 89, …). The Markoff sequence is the multiset of the maxima max(x,y,z) of Markoff triples taken up to permutation; Frobenius' uniqueness conjecture asserts that it has no repetitions, i.e. that the largest coordinate determines the triple.

Built on: Markoff surface.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [ClassicalArithmeticCompletion §4.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower).  
Status of the work: planned for LagrangeAndMarkovSpectra, after §5.1.  
Needed by 1 paper (not checked):

- [Jean Bourgain, Alexander Gamburd, Peter Sarnak, *Strong approximation and Diophantine properties of Markoff triples*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1061): as Markoff number (general); Markoff sequence (Markoff numbers counted with multiplicity via maxima of unordered triples)

### Markoff surface

Also: Generalized Markoff surface; Markoff-type cubic surface.  
For a coefficient ring R and parameters a,c∈R, a Markoff-type cubic surface is the affine R-scheme x²+y²+z²−a xyz=c. The normalized Markoff surface has a=1,c=0 and the generalized normalized family has a=1 with arbitrary c; the classical Markoff equation uses a=3,c=0.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalArithmeticCompletion §4.38](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (wider); [ClassicalArithmeticCompletion §4.58](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower); [ClassicalArithmeticCompletion §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower).  
Needed by 1 paper (not checked):

- [William Y. Chen, *Nonabelian level structures, Nielsen equivalence, and Markoff triples*, Annals of Mathematics 199 (2024), no. 1](https://annals.math.princeton.edu/2024/199-1/p05): as Markoff surface (integral equation x²+y²+z²−xyz=0; punctured F_p points omit only (0,0,0)); Generalized Markoff surface (general parameter c=t+2 over a field)

### Massey product

Also: Higher cohomology product.  
In a differential graded algebra, an n-fold Massey defining system for classes alpha_0,...,alpha_(n−1) consists of cochains a_ij for 0≤i<j≤n except (0,n), representing adjacent classes, of degree sum_(k=i)^(j−1)deg(alpha_k)−(j−i−1), and satisfying d a_ij=sum_(i<k<j) (−1)^deg(a_ik) a_ik a_kj. The Massey product is the set of cohomology classes of sum_(0<k<n)(−1)^deg(a_0k) a_0k a_kn over all such systems; it is defined if this set is nonempty and vanishes if it contains zero. The same definition applies to complexes of coefficient systems A_ij with associative degree-preserving pairings A_ik tensor A_kj→A_ij and the Leibniz rule, including group cochains with paired Galois modules.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [ProfiniteCohomologyPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProfiniteCohomologyPartII) (narrower); [ProfiniteCohomologyPartII §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProfiniteCohomologyPartII) (narrower).  
Needed by 1 paper (not checked):

- [Yonatan Harpaz and Olivier Wittenberg, *The Massey vanishing conjecture for number fields*, Duke Mathematical Journal (2023)](https://www.math.univ-paris13.fr/~wittenberg/): as Massey defining system (defining systems for degree-one cohomology classes, Kraines signs); Massey product (n-fold degree-one product in H²); Massey product with coefficient systems (paired coefficient systems, especially Hom modules with composition)

### Maximal Cohen–Macaulay module

A nonzero finite module M over a Noetherian local ring A is maximal Cohen–Macaulay if depth_A(M)=dim(A). Being Cohen–Macaulay on its support instead means depth_A(M)=dim(A/Ann_A(M)); this is a weaker condition when the support has smaller dimension.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DeformationAndDerivedPatchingAlgebra §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra) (same); [StablePeriodicCurved §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StablePeriodicCurved) (narrower); [DirectSummandsAndBigCohenMacaulay §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DirectSummandsAndBigCohenMacaulay) (wider).  
Needed by 1 paper (not checked):

- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Maximal Cohen–Macaulay module (general)

### Maximal extension unramified outside a set of places

Also: Maximal S-ramified extension.  
For a global field K, a set S of nonarchimedean places and a fixed separable closure, K_S is the compositum of all finite extensions unramified at finite places outside S. Its Galois group G_(K,S) has the Krull topology; conditions at archimedean places are additional and are not implicit in this finite-place convention.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [ArithmeticGaloisDuality §R02.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisDuality) (narrower); [ArithmeticGaloisDuality §R02.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisDuality) (narrower).  
Needed by 1 paper (not checked):

- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Maximal extension unramified outside p (Q with S={p}; no imposed condition at the real place)

### Maximal pro-p quotient

For a profinite group G and prime p, its maximal pro-p quotient is G divided by the intersection of kernels of all continuous homomorphisms from G to finite p-groups. It carries the quotient topology and is universal for continuous maps from G to pro-p groups; for an absolute Galois group its fixed field is the compositum of finite Galois extensions of p-power degree.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [ProfiniteProPGroups §Layer 3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/ProfiniteProPGroups) (same).  
Status of the work: defined in ProfiniteProPGroups (Layer 3).  
Needed by 1 paper (not checked):

- [Peter Koymans, Carlo Pagano, *On Stevenhagen's conjecture*, Acta Mathematica](https://webspace.science.uu.nl/~koyma001/publications.html): as Maximal pro-2 quotient (maximal pro-2 quotient of the absolute Galois group of Q)

### Maximal slope quotient

For a nonzero Frobenius isocrystal possessing a slope filtration with fixed ordered slopes, its maximal slope quotient is the quotient by the filtration term containing all slopes strictly below the largest one. It is isoclinic of that largest slope; for a decreasing-index filtration M=M^0⊋M^1⊋⋯ with quotient slopes strictly decreasing it is M/M^1.

Built on: Slope filtration of an isocrystal; Newton slope.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [PadicDifferentialEquationsAndRigidCohomologyPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomologyPartII) (same).  
Needed by 1 paper (not checked):

- [Nobuo Tsuzuki, *Minimal slope conjecture of F-isocrystals*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-1): as Maximal slope quotient (largest-slope quotient of a convergent F-isocrystal with decreasing-index slope filtration)

### Maximal split torus

Also: Maximal F-split torus; Maximal k-split torus.  
For a connected reductive group G over a field k, a maximal k-split torus is a k-split torus subgroup A⊂G not properly contained in another k-split torus. All of them are G(k)-conjugate and their common dimension is the k-rank; the centralizer of A is a Levi subgroup of a minimal k-parabolic, and it is a maximal torus exactly when G is quasi-split.

Built on: Algebraic torus.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [ReductiveGroupsPartII §RG2.1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [AdelicAlgebraicGroups §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower).  
Needed by 1 paper (not checked):

- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Maximal split torus (in the quasi-split inner form H, with centralizer a maximal torus T)

### Maximal torus

A maximal torus of a reductive algebraic group is a torus subgroup whose geometric fibers are maximal torus subgroups. A split maximal torus is isomorphic to a product of copies of G_m; its characters and cocharacters define the weight and coweight lattices after choosing this torus.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [GroupSchemesOverABase §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroupSchemesOverABase) (wider); [ClassicalGroupsPartII §CG.0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalGroupsPartII) (narrower).  
Needed by 1 paper (not checked):

- [George Boxer, Vincent Pilloni, *Higher Hida theory for Siegel modular forms*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-1): as Weight torus (diagonal split torus of GSp_2g including the similitude coordinate)

### Maximal totally geodesic subspace

A proper totally geodesic subspace is maximal if it is not properly contained in any other proper totally geodesic subspace of the ambient space. In the immersed setting specify whether containment is of images; the input counts distinct images, so multiple covers do not give new subspaces.

Built on: Properly immersed totally geodesic subspace.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RealSemisimpleLieGroups, after §5.6.  
Needed by 1 paper (not checked):

- [Uri Bader, David Fisher, Nicholas Miller, Matthew Stover, *Arithmeticity, superrigidity, and totally geodesic submanifolds*, Annals of Mathematics 193 (2021), no. 3](https://doi.org/10.4007/annals.2021.193.3.4): as Maximal totally geodesic subspace (proper immersed hyperbolic suborbifolds, counted by image)

### Maximal variation

Also: Maximal variation of moduli.  
A family with a coarse moduli map has maximal variation if the dimension of its moduli image equals the dimension of its base, componentwise as appropriate. For a finite-type family over an integral base this is equivalent to its moduli map being generically finite onto its image.

Built on: Coarse moduli space of curves; Generically finite morphism; Smooth projective relative curve.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [StableReductionPartII §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII) (narrower).  
Needed by 1 paper (not checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Maximal variation of a family of curves (families of smooth curves)

### Mazur–Tate element

Also: Theta element; Modular element; θ_{n,j}(f); Stickelberger element of a modular form.  
Let f be a newform of weight k with canonical periods Ω_f^± and coefficient ring O (via a fixed embedding into Q̄_p). For n≥0 and 0≤j≤k−2 put φ(f,z^j;a,p^n)=λ^+(f,z^j;a,p^n)/Ω_f^+ + λ^−(f,z^j;a,p^n)/Ω_f^−. The Mazur–Tate element is θ_{n,j}(f)=Σ_{a∈(Z/p^n)^×}φ(f,z^j;a,p^n)σ_a^{−1}∈O[Gal(Q(μ_{p^n})/Q)], where σ_a(ζ)=ζ^a; Mazur–Tate allow any modulus m in place of p^n. Using σ_a instead of σ_a^{−1} changes it by the canonical involution of the group ring.

Built on: Modular symbol of a cusp form; Automorphic period.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ModularSymbolsPadicLFunctions, after §1.2.  
Needed by 1 paper (not checked):

- [Matthew Emerton, Robert Pollack, Tom Weston, *EXPLICIT RECIPROCITY LAWS AND IWASAWA THEORY FOR MODULAR FORMS*, Duke Mathematical Journal 174 (2025), no. 11](https://doi.org/10.1215/00127094-2024-0073): as Mazur-Tate element (modulus p^n, twist 0≤j≤k−2, with σ_a^{−1})
