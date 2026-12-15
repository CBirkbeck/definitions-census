# Probability, combinatorics, dynamics & logic: definitions 501 to 600 of 1232

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Entropy of a function with respect to a measure

Also: Entropy functional; Ent_ν(f); Boltzmann entropy functional.  
For a probability measure ν and a measurable f ≥ 0 with f and f log f ν-integrable, Ent_ν(f) = ∫ f log f dν − (∫ f dν) log(∫ f dν), with 0 log 0 = 0 and natural logarithms. It is nonnegative by Jensen's inequality and positively homogeneous of degree one, and for a probability density f = dμ/dν it equals the relative entropy (Kullback–Leibler divergence) of μ with respect to ν.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [EntropyMethodAndProductConcentration §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EntropyMethodAndProductConcentration) (same); [RandomMatrices §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices) (narrower).  
Needed by 1 paper (not checked):

- [Yuansi Chen, Ronen Eldan, *Localization schemes: A framework for proving mixing bounds for Markov chains*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0063): as Entropy functional (nonnegative f with finite integrals)

### Equivariant cohomology

Also: Borel equivariant cohomology; H_G^*(X).  
For a topological group G acting on X, the (Borel) equivariant cohomology with coefficients R is H_G^*(X;R)=H^*(EG×_G X;R), a graded ring under cup product and an algebra over H_G^*(pt)=H^*(BG;R) via X→pt. For a torus of rank n, H_T^*(pt;ℤ)=ℤ[t₁,…,t_n] with deg t_i=2, the generators being (up to sign) first Chern classes of the character line bundles.

Built on: Borel construction.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [GeneralizedCohomology §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Status of the work: defined in GeneralizedCohomology §5.7.  
Needed by 1 paper (checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Equivariant cohomology (torus T_n, integer coefficients, t_i=−c₁^T(ℂ_{χ_i}))

### Equivariant Euler characteristic

Also: graded equivariant Euler characteristic; equivariant holomorphic Euler characteristic.  
For a coherent sheaf F with an action of a torus or Borel subgroup B on a proper variety X, the equivariant Euler characteristic is ∑_i(−1)^i char H^i(X,F), where char N=∑_α dim N_α x^α records the weight-space dimensions of a finite-dimensional B-module. For a graded family F_j (e.g. sections of the j-th symmetric power of a bundle) one forms the series ∑_{i,j}(−1)^iq^j char H^i(X,F_j).

Built on: Sheaf cohomology; Homogeneous vector bundle.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchubertGeometry §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchubertGeometry); [SchubertGeometry §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchubertGeometry); [QuantumGroupsAtRootsOfUnity §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumGroupsAtRootsOfUnity).  
Status of the work: planned for SchubertGeometry, after §3.3.  
Needed by 1 paper (not checked):

- [Jonah Blasiak, Jennifer Morse, Anna Pun, *Demazure crystals and the Schur positivity of Catalan functions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01237-5): as Graded equivariant Euler characteristic (degree-j bundles L(S^ju_Ψ*⊗ℂ_γ*) on Schubert varieties, followed by x^α↦x^{−α} and polynomial truncation)

### Equivariant fundamental class

Also: [Z]_T; equivariant cycle class.  
For a torus T=(ℂ^×)ⁿ acting on X and a T-invariant subvariety Z of pure dimension d, the equivariant fundamental class [Z]_T in degree 2d of equivariant (Borel–Moore) homology, or its image in H_T^*(X) for smooth X, is represented on the finite-dimensional approximations U_m×_T Z, U_m=(ℂ^{m+1}∖0)ⁿ, by their ordinary fundamental classes, which are compatible as m grows. It specialises to the ordinary fundamental class when T is trivial.

Built on: Fundamental class of a complex variety; Borel construction.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for EquivariantIntersectionTheory, after §2.1.  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Equivariant fundamental class (T_n-invariant projective subvarieties, via approximations over (P^m)^n)

### Equivariant integration

Also: equivariant degree; equivariant pushforward to a point; ∫_Z.  
For a torus T, a T-invariant compact (e.g. projective) complex subvariety Z⊆X of pure dimension d and a class f∈H_T^*(X), the equivariant integral ∫_Z f is the equivariant pushforward to a point of f|_Z capped with the equivariant fundamental class [Z]_T. It lies in H_T^*(pt)=ℤ[t] and lowers degree by 2d, and it can be computed by ordinary pushforward on the finite-dimensional approximations of the Borel construction. At t=0, for smooth Z, it is the ordinary pairing ⟨f,[Z]⟩.

Built on: Equivariant cohomology; Equivariant fundamental class.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [EquivariantIntersectionTheory §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantIntersectionTheory) (narrower).  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Equivariant degree (T-invariant projective subvarieties of the flag variety, via approximations Z_m over (P^m)^n)

### Equivariant vector bundle

Also: G-vector bundle; T-equivariant vector bundle; G-linearised vector bundle.  
For a group G acting on a space or variety X, a G-equivariant vector bundle is a vector bundle π:E→X with a G-action on E such that π is equivariant and each g acts by linear isomorphisms E_x→E_{gx}; in the algebraic setting the action G×E→E is a morphism (a G-linearisation). A character χ of a torus T gives the equivariant trivial line bundle ℂ_χ with t·z=χ(t)z.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [TopologicalKTheory §T6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalKTheory) (narrower); [EquivariantIntersectionTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantIntersectionTheory) (narrower); [GeneralizedCohomology §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Status of the work: planned for EquivariantIntersectionTheory, after §1.1.  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Equivariant vector bundle (complex torus-equivariant bundles, algebraic or continuous)

### Erdős–Szekeres number

Also: Erdős–Szekeres function; ES_d(n); happy ending number.  
For d≥2 and n≥3, ES_d(n) is the least N such that every set of N points in general position in ℝ^d contains n points in convex position, i.e. none in the convex hull of the others. Its existence follows from Ramsey’s theorem (Erdős–Szekeres).

Built on: Affine general position.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HellyTypeTheoremsAndPiercing, after Conventions.  
Needed by 1 paper (not checked):

- [Cosmin Pohoata, Dmitrii Zakharov, *Convex polytopes from fewer points*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0034): as Erdős–Szekeres number (general d≥2, input sizes N≥d+1)

### Ergodic decomposition

For a measurable map or flow T of a standard Borel space preserving a probability μ, an ergodic decomposition is a measurable, T-invariant, μ-a.e. defined assignment x↦μ_x of T-invariant ergodic probabilities with μ=∫μ_x dμ(x); it is unique μ-a.e. For continuous T on a compact metric space, μ_x can be taken as the weak* limit of the empirical measures (1/n)Σ_{k<n}δ_{Tᵏx}. The pushforward ê of μ under x↦μ_x is a probability on the space of invariant probabilities.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ArithmeticDynamics §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower); [GeometryOfNumbersAndQuadraticArithmetic §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower).  
Needed by 1 paper (not checked):

- [Pierre Berger, *Analytic pseudo-rotations*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.3): as Ergodic decomposition (area-preserving map; ê=e_*μ via a.e. empirical limits e(x))

### Ergodic stationary measure

Also: μ-ergodic measure; extremal stationary measure.  
A μ-stationary probability ν is μ-ergodic if it is an extreme point of the convex set of μ-stationary probabilities on the space.

Built on: Stationary measure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SubadditiveAndMultiplicativeErgodicTheorems, after §6.3.  
Needed by 1 paper (not checked):

- [Richard Aoun, Cagri Sert, *Stationary probability measures on projective spaces 2: The critical case*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0056): as Ergodic stationary measure (stationary measures on projective spaces)

### Ergodicity of a Markov process

Also: Ergodic Markov process; Convergence to equilibrium; Unique globally attracting stationary law.  
A time-homogeneous Markov process, in discrete or continuous time, is ergodic in the sense of convergence to equilibrium if it has a unique stationary distribution π and, for every initial distribution in a specified admissible class, the law of X_t converges to π as t → ∞. The mode of convergence must be specified: total variation in the classical theory, or weak convergence.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SimulatedAnnealing §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SimulatedAnnealing) (narrower).  
Status of the work: planned for MarkovChainsAndRenewal, after §3.5.  
Needed by 1 paper (not checked):

- [Guillaume Barraquand, Ivan Corwin, Zongrui Yang, *Stationary measures for integrable polymers on a strip*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01277-x): as Ergodicity (anchored-profile processes of the LPP, polymer and open KPZ models; convergence in distribution from every admissible initial law, integer time for discrete models)

### Escape probability

Also: Probability of no return; Non-return probability.  
For a Markov chain started at v, typically simple random walk on a graph, the escape probability is P_v(X_t ≠ v for all t ≥ 1). A connected locally finite graph is transient iff it is positive for some (equivalently every) vertex, and deg(v) times it equals the effective conductance from v to infinity with unit edge conductances.

Built on: Simple random walk on a graph.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [MarkovChainsAndRenewal §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovChainsAndRenewal) (wider); [SubadditiveAndMultiplicativeErgodicTheorems §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SubadditiveAndMultiplicativeErgodicTheorems) (narrower).  
Needed by 1 paper (not checked):

- [Philip Easo, Franco Severo, Vincent Tassion, *Counting minimal cutsets and $p_c<1$*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10011): as Escape probability (simple random walk)

### Escaping set

Also: I(f); escaping set of an entire function.  
For an entire function f (or a polynomial, or a meromorphic function with points whose orbits are defined), the escaping set I(f) is the set of z∈ℂ with fⁿ(z)→∞ as n→∞.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ArithmeticDynamics §3.18 Böttcher coordinates and unicritical external rays](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Status of the work: planned for ArithmeticDynamics, after §2.18.  
Needed by 1 paper (not checked):

- [David Martí-Pete, Lasse Rempe, James Waterman, *Eremenko’s conjecture, wandering Lakes of Wada, and maverick points*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1049): as Escaping set (entire functions)

### Essential minimum

Also: Essential minimum of a height.  
For an irreducible variety X over an algebraically closed field and a real-valued height function h on its points, the essential minimum is sup_{Z ⊊ X closed} inf_{x ∈ X\Z} h(x). Equivalently it is the infimum of real t for which {x : h(x) ≤ t} is Zariski dense, using extended real values and inf ∅ = +∞. Thus the definition measures the threshold for dense small points and does not assert density at the threshold itself.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (one reading). Places: [ArakelovGeometryAndAbelianHeightsPartII §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (narrower); [HeightsRationalPointsAndObstructions §5.17f](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower); [HeightsRationalPointsAndObstructions §5.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (narrower); [HeightsRationalPointsAndObstructionsPartII §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructionsPartII) (narrower).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Essential minimum (Critical height on irreducible Qbar-defined subvarieties of M_d)

### Essential subset of an annulus

Also: inessential set; essential set; essential simple closed curve; essential curve; set separating the ends.  
A subset of the open annulus A (more generally of a surface) is inessential if it is contained in an open topological disk in A, and essential otherwise. An essential simple closed curve is a subset homeomorphic to a circle that is essential, equivalently not null-homotopic in A, equivalently separating the two ends of A. For compact subsets of A, being essential is equivalent to separating the two ends.

Built on: Topological disk.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [PoincareBendixson §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PoincareBendixson) (narrower); [MathematicalBilliards §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalBilliards) (narrower).  
Needed by 1 paper (not checked):

- [Alejandro Passeggi, Fábio Armando Tal, *Conditions implying annular chaos*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01438-0): as Inessential set (subsets of the open annulus); Essential simple closed curve (essential simple closed curves)

### Even Kakutani equivalence

Also: even equivalence; evenly Kakutani equivalent transformations.  
Measure-preserving transformations S on (X,μ) and T on (Y,ν) of probability spaces are evenly Kakutani equivalent if there are A⊆X and B⊆Y with μ(A)=ν(B)>0 such that the induced maps S_A and T_B are isomorphic. It is an equivalence relation strictly between isomorphism and Kakutani equivalence.

Built on: First return map; Isomorphism of measure-preserving systems; Kakutani equivalence.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ClassicalErgodicTheory, after §3.3.  
Needed by 1 paper (not checked):

- [Marlies Gerber, Philipp Kunde, *Non-classifiability of ergodic flows up to time change*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01312-x): as Even Kakutani equivalence (general)

### Exact overlap

Also: Exact cylinder overlap.  
An iterated function system (f_j) has an exact overlap if there are distinct finite words ω ≠ ω′ of the same length n ≥ 1 in the indices with f_{ω₁}∘⋯∘f_{ωₙ} = f_{ω′₁}∘⋯∘f_{ω′ₙ} as maps. Equivalently for similarities with a common ratio, the semigroup generated by the f_j is not freely generated by them.

Built on: Iterated function system.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for FractalGeometry, after §1.4.  
Needed by 1 paper (not checked):

- [Ariel Rapaport, Péter P. Varjú, *Self-similar measures associated to a homogeneous system of three maps*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0019): as Exact overlap (homogeneous IFS: equality of finite translation sums)

### Expanding map of the circle

Also: smooth expanding circle map; uniformly expanding circle map; C^r expanding map of 𝕋.  
A C^r map f:𝕋→𝕋 (r≥1) of the circle 𝕋=ℝ/ℤ is expanding if |f′(θ)|≥λ>1 for all θ, f′ computed on a lift. It is then a covering map of degree |deg f|≥2, locally invertible on intervals of a uniform length. More generally, a C¹ map of a compact manifold is expanding if ‖Dfⁿv‖≥Cλⁿ‖v‖ for some C>0 and λ>1.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ProbabilisticAndMetricNumberTheory §Digit cylinders and expanding circle orbits](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProbabilisticAndMetricNumberTheory).  
Status of the work: planned for HyperbolicDynamicsAndThermodynamicFormalism, after §7.1.  
Needed by 1 paper (not checked):

- [Giovanni Canestrari, Carlangelo Liverani, Stefano Olla, *Heat equation from a deterministic dynamics*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01429-1): as Smooth expanding map of the circle (C^∞, orientation preserving, f′≥λ>1)

### Expansive homeomorphism

Also: Expansivity; Expansive set; Expansivity constant.  
A homeomorphism f of a metric space X, or its restriction to an invariant subset Λ, is expansive if there is c > 0 such that for any distinct x, y (in Λ) there is n ∈ ℤ with d(fⁿx, fⁿy) > c; c is an expansivity constant. Positive expansivity of a continuous map uses only n ≥ 0.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalErgodicTheory §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (wider).  
Needed by 1 paper (not checked):

- [Christian Bonatti, Katsutoshi Shinohara, *Aperiodic chain recurrence classes of \(C^{1}\)-generic diffeomorphisms*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01290-0): as Expansive homeomorphism (restriction of a diffeomorphism to a compact invariant set; both positive and negative iterates)

### Expansive motion

Also: expanding motion.  
A motion x:[t₀,∞)→Ω of the N-body problem is expansive if all mutual distances |r_i(t)−r_j(t)| tend to +∞ as t→+∞, equivalently U(x(t))→0. Expansive motions have an asymptotic velocity a=lim x(t)/t (a theorem going back to Chazy), and are hyperbolic, parabolic or hyperbolic–parabolic according as a∈Ω, a=0 or a∈Δ∖{0}.

Built on: Motion of the N-body problem; Newtonian potential of the N-body problem.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for NBodyProblemAndCentralConfigurations, after §3.1.  
Needed by 1 paper (not checked):

- [Davide Polimeni, Susanna Terracini, *On the existence of minimal expansive solutions to the \(N\)-body problem*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01289-7): as Expansive motion (general)

### Expectation threshold

Also: q(F); p-small family; Cover of a family; Kahn–Kalai expectation threshold.  
For families of subsets of a finite set X, G covers H if every member of H contains some member of G (H ⊆ ⟨G⟩, the up-closure). H is p-small if some cover G satisfies Σ_{S∈G} p^{|S|} ≤ 1/2, and the expectation threshold of a nontrivial increasing family F is q(F) = max{p ∈ [0, 1] : F is p-small}; one always has q(F) ≤ p_c(F).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BooleanFunctionAnalysis, after §5.3.  
Needed by 1 paper (not checked):

- [Jinyoung Park, Huy Pham, *A proof of the Kahn–Kalai conjecture*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1028): as Set-family cover (the covering relation between families (not necessarily subfamilies)); p-small family (p-smallness, for arbitrary hypergraphs, the empty set costing 1); Expectation threshold (q(F) for nontrivial increasing F)

### Explicit family of codes

Also: Explicit construction; Explicit code family.  
A family of codes (C_i) is explicit if a deterministic algorithm, given i or the blocklength n_i, outputs a description of C_i, such as a generator or parity-check matrix, in time polynomial in n_i. 'Strongly explicit' versions require each entry of the description to be computable in time polylogarithmic in n_i.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: computational complexity: probabilistic, oracle and quantum computation, counting complexity and approximate counting, and locally testable codes.  
Needed by 1 paper (not checked):

- [Irit Dinur, Shai Evra, Ron Livne, Alexander Lubotzky, Shahar Mozes, *Good Locally Testable Codes*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.3): as Explicit code family (binary linear codes; machine model not fixed in the paper)

### Exponential correlation length

Also: Correlation length; exponential correlation length; ξ(β).  
For a positive connected two-point function C in a fixed lattice direction e, define its decay rate m(e)=lim_(n→∞)−n⁻¹log C(0,ne), when this limit exists, and the correlation length ξ(e)=1/m(e). Use 1/0=∞ and 1/∞=0, with log 0=−∞; no existence of the directional limit is asserted by the definition.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConstructiveFieldTheoryPhi4 §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4); [ConstructiveFieldTheoryPhi4 §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ConstructiveFieldTheoryPhi4).  
Status of the work: planned for ConstructiveFieldTheoryPhi4, after §4.3.  
Needed by 1 paper (not checked):

- [Michael Aizenman, Hugo Duminil-Copin, *Marginal triviality of the scaling limits of critical 4D Ising and φ₄⁴ models*, Annals of Mathematics 194 (2021), no. 1](https://doi.org/10.4007/annals.2021.194.1.3): as Correlation length (coordinate-axis direction in a translation-invariant ferromagnet on ℤ⁴)

### Extended unstable manifold

Also: extended stable manifold; W^{uE}; W^{sE}; leading-direction invariant manifold.  
Let O be a hyperbolic fixed (or periodic) point whose stable multipliers split by modulus into leading and strong ones, E^s=E^ss⊕E^cs. An extended unstable manifold of O is a local C¹ invariant manifold through O that contains W^u_loc(O) and is tangent at O to E^u⊕E^cs; it is not unique, but all choices are tangent to one another along W^u_loc(O). The extended stable manifold is defined symmetrically (via f⁻¹): it contains W^s_loc(O) and is tangent to E^s⊕E^cu, E^cu the leading unstable directions.

Built on: Leading multiplier; Stable manifold; Hyperbolic periodic orbit.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HyperbolicDynamicsAndThermodynamicFormalism, after §8.2.  
Needed by 1 paper (not checked):

- [Dongchen Li, Dmitry Turaev, *Persistence of heterodimensional cycles*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01255-3): as Extended unstable manifold (extended unstable manifold at O₁, tangent to unstable plus centre-stable eigenspaces); Extended stable manifold (extended stable manifold at O₂, tangent to stable plus centre-unstable eigenspaces)

### External field

Also: Exponential tilt; λ-external field.  
Given a measure μ on the subsets of [n] and positive weights λ = (λ₁, …, λ_n), the measure μ with external field λ assigns to S the weight μ(S)∏_{i∈S} λ_i, normalized when a probability is wanted, so its generating polynomial becomes g_μ(λ₁x₁, …, λ_n x_n). In statistical mechanics this is the addition of a site-dependent field term Σ_i (log λ_i)η_i, in 0/1 occupation variables η, to −H.

Built on: Generating polynomial.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CurieWeissModel §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CurieWeissModel); [MarkovChainsAndRenewal §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovChainsAndRenewal); [GibbsMeasuresAndTheIsingModel §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GibbsMeasuresAndTheIsingModel).  
Status of the work: planned for MarkovChainMixing, after §6.1.  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as External field (positive weights on matroid ground elements)

### Face lattice of a convex polytope

Also: face poset; L(P); lattice of faces.  
A face of a convex polytope P⊆ℝ^d is ∅, P itself, or P∩H for a supporting hyperplane H (a hyperplane that meets P, with P on one side of it). The face lattice L(P) is the set of all faces ordered by inclusion. It is a finite graded lattice, graded by dimension (∅ has dimension −1), with bottom ∅ and top P.

Built on: Convex polytope.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings).  
Needed by 1 paper (not checked):

- [Alexey Garber, *Voronoi conjecture for five-dimensional parallelohedra*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01325-0): as Face lattice (general)

### Face of a map

Also: Face degree; Pentagonal face; Hexagonal face.  
A face of a map is a connected component of the complement of the embedded graph (an open disc), equivalently an orbit of the face permutation in the combinatorial model. Its degree is the length of its boundary walk, an edge being counted twice when both its sides lie on the face.

Built on: Map on a surface.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [TemperleyLiebOperatorAlgebras §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TemperleyLiebOperatorAlgebras) (narrower); [BelyiMaps §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BelyiMaps) (narrower); [GeometricTopology §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricTopology) (narrower).  
Needed by 1 paper (not checked):

- [Philip Engel, Peter Smillie, Jan Goedgebeur, *Exact enumeration of fullerenes*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0037): as Face of a map (maps on S²; pentagons and hexagons as faces of degree 5 and 6)

### Face-to-face tiling

Also: normal tiling; edge-to-edge tiling (in the plane); polytopal tiling; face poset of a tiling.  
A tiling of ℝ^d by convex polytopes is a locally finite family of d-dimensional convex polytopes (tiles) that covers ℝ^d and whose tiles have pairwise disjoint interiors. It is face-to-face if any two tiles meet in a common face of both, possibly empty. Its faces are the faces of its tiles; ordered by inclusion they form the face poset of the tiling, a locally finite polyhedral complex.

Built on: Convex polytope; Face lattice of a convex polytope; Translational tiling.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [RandomTessellations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomTessellations) (same).  
Status of the work: defined in RandomTessellations §1.1.  
Needed by 1 paper (not checked):

- [Alexey Garber, *Voronoi conjecture for five-dimensional parallelohedra*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01325-0): as Face-to-face tiling (tilings of ℝ^d by convex polytopes, in particular by translates of a parallelohedron)

### Factor of a measure-preserving system

Also: measure-theoretic factor; invariant sub-σ-algebra; factor map.  
A factor of a measure-preserving system (X,ℬ,μ,T) is a T-invariant sub-σ-algebra 𝒜⊆ℬ (T⁻¹𝒜=𝒜 mod μ) considered modulo null sets; equivalently, on standard spaces, a measure-preserving map π:X→Y onto another system intertwining the actions, or the closed T-invariant subspace L²(𝒜). The conditional expectation E(·|𝒜) is the orthogonal projection onto L²(𝒜).

Built on: Measure-preserving action; Standard probability space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ClassicalErgodicTheory §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (same); [ClassicalErgodicTheory §4.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalErgodicTheory) (same).  
Needed by 1 paper (not checked):

- [Nikos Frantzikinakis, Borys Kuca, *Joint ergodicity for commuting transformations and applications to polynomial sequences*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01313-w): as Measure-theoretic factor (invariant sub-σ-algebra mod null sets, or its closed L² subspace)

### Faithful quotient of a group action

Also: faithful quotient of a self-similar group; effective quotient; G/ker of an action.  
For an action of a group G on a set Y, the kernel is the normal subgroup K={g∈G: g·y=y for all y∈Y}, and the faithful quotient is G/K, which acts faithfully on Y. For a self-similar group (G,B) the action is the associated action on the tree X*. Its kernel does not depend on the basis X, since changing the basis conjugates the action.

Built on: Self-similar group.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HamiltonianReduction §R5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SymplecticGeometry/HamiltonianReduction).  
Status of the work: planned for a new roadmap: infinite groups: self-similar groups and their limit spaces, Röver–Nekrashevych groups, Jónsson and Shelah groups, and endorigid torsion-free abelian groups.  
Needed by 1 paper (not checked):

- [Nicolás Matte Bon, Volodymyr Nekrashevych, Tianyi Zheng, *Liouville property for groups and conformal dimension*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01360-x): as Faithful quotient of a self-similar group (self-similar groups acting on the tree X*)

### Farey interval

Also: Farey pair; Farey neighbours; Mediant; Farey tessellation; Stern–Brocot subdivision.  
A Farey interval is [p/q, r/s] with integers p, q, r, s, q, s > 0 and |ps − qr| = 1; its mediant (p+r)/(q+s) splits it into two Farey intervals, and every Farey interval arises from some [n, n+1] by finitely many such splittings (its level). The hyperbolic geodesics joining Farey neighbours, together with the vertical geodesics from the integers to ∞, form the Farey tessellation, an SL₂(ℤ)-orbit.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ClassicalArithmeticCompletion §2.36](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower); [ClassicalArithmeticCompletion §2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalArithmeticCompletion) (narrower); [NoncongruenceModularForms §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NoncongruenceModularForms) (narrower); [ModularSymbolsPadicLFunctions §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularSymbolsPadicLFunctions) (narrower).  
Needed by 1 paper (not checked):

- [Curtis T. McMullen, *The question mark function, welding, and complex dynamics*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-026-01405-9): as Farey interval (general, with levels and the Farey tessellation)

### Fatou component

Also: stable domain; component of the Fatou set; periodic Fatou component; preperiodic Fatou component.  
A Fatou component of a holomorphic dynamical system f (a rational map, an entire or a meromorphic function) is a connected component of its Fatou set; f maps each Fatou component into a Fatou component. A component U is periodic if f^p(U)⊆U for some p≥1, preperiodic if some f^q(U) lies in a periodic component, and wandering otherwise.

Built on: Julia set.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ArithmeticDynamics §2.27 Nonclassical finite grand orbits](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics).  
Status of the work: planned for ArithmeticDynamics, after §2.18.  
Needed by 1 paper (not checked):

- [David Martí-Pete, Lasse Rempe, James Waterman, *Eremenko’s conjecture, wandering Lakes of Wada, and maverick points*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1049): as Fatou component (transcendental entire functions)

### Fatou set of a foliation

Also: Fatou set; Fatou set of a holonomy pseudogroup.  
For a transversely holomorphic foliation, the Fatou set is the union of the leaves through points of a transversal at which the (compactly generated, reduced) holonomy pseudogroup is normal: points with a neighbourhood U on which all germs of the pseudogroup extend to maps defined on U forming a normal family. Its complement is the Julia set; the versions of Ghys–Gomez-Mont–Saludes and of Asuke agree under mild hypotheses.

Built on: Holonomy pseudogroup; Compactly generated pseudogroup; Leaf of a foliation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FoliationCStarAlgebras, after §1.3.  
Needed by 1 paper (not checked):

- [Aurélien Alvarez, Bertrand Deroin, *Stabilité structurelle du feuilletage de Jouanolou de degré 2*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00153-x): as Fatou set (singular holomorphic foliations of P², via a disc reduction of the holonomy pseudogroup)

### Feigenbaum map

Also: Infinitely renormalizable map of bounded type; Bounded combinatorics; Bounded type; Feigenbaum parameter.  
An infinitely renormalizable quadratic-like map has bounded combinatorics, of type p̄, if the relative periods p_n/p_{n−1} of its successive renormalizations are at most p̄, where p_n is the absolute period of the n-th renormalization and p₀ = 1. A Feigenbaum map is an infinitely renormalizable quadratic-like map of bounded combinatorics, and c ∈ ℂ is a Feigenbaum parameter if z² + c is one.

Built on: Infinitely renormalizable map; Quadratic-like renormalization.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: renormalization of interval maps, quadratic-like maps and dissipative disc maps.  
Needed by 1 paper (not checked):

- [Dzmitry Dudko, Mikhail Lyubich, *MLC at Feigenbaum points*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.2): as Bounded combinatorics (bounded combinatorics of type p̄: relative periods q_n = p_n/p_{n−1} ≤ p̄); Feigenbaum map (quadratic-like maps and Feigenbaum parameters of z² + c, with primitive, satellite and mixed combinatorics)

### Filled Julia set

Also: Non-escaping set; Filled-in Julia set; K(f).  
For a polynomial P of degree at least 2 the filled Julia set K(P) is the set of z ∈ ℂ whose forward orbit (Pⁿ(z))_{n≥0} is bounded. For a polynomial-like map f: U → V it is K(f) = {z ∈ U : fⁿ(z) ∈ U for all n ≥ 0}, a nonempty compact subset of U; for a polynomial, restriction to the preimage of a large disc gives a polynomial-like map with the same filled Julia set.

Built on: Polynomial-like map.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [ArithmeticDynamics §2.52](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Needed by 1 paper (not checked):

- [Dzmitry Dudko, Mikhail Lyubich, *MLC at Feigenbaum points*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.2): as Filled Julia set (quadratic-like maps and quadratic polynomials)

### Fine ideal

Also: fine filter (dual notion).  
An ideal I on P_κ(Y) (for instance P_ω₁(Y), the countable subsets of Y) is fine if for every y∈Y the set {σ∈P_κ(Y): y∉σ} belongs to I, i.e. the dual filter contains every set {σ: y∈σ}.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorial set theory: clubs, stationary sets, ideals on cardinals and generic ultrapowers.  
Needed by 1 paper (not checked):

- [Dominik Adolf, Grigor Sargsyan, Nam Trang, Trevor M. Wilson, Martin Zeman, *Ideals and strong axioms of determinacy*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1041): as Fine ideal (ideals on P_ω₁(Y))

### Finite first moment of a probability measure on GL(V)

Also: finite logarithmic first moment; log-moment condition.  
A Borel probability μ on GL(V), V a finite-dimensional real vector space, has a finite first moment if ∫log max(‖g‖,‖g⁻¹‖)dμ(g)<∞ for an operator norm; the condition does not depend on the norm. It is a logarithmic moment, not ∫‖g‖dμ<∞, and is the integrability hypothesis for the law of large numbers of random matrix products.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SubadditiveAndMultiplicativeErgodicTheorems §Layer 6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SubadditiveAndMultiplicativeErgodicTheorems) (same); [SubadditiveAndMultiplicativeErgodicTheorems §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SubadditiveAndMultiplicativeErgodicTheorems) (same).  
Needed by 1 paper (not checked):

- [Richard Aoun, Cagri Sert, *Stationary probability measures on projective spaces 2: The critical case*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0056): as Finite logarithmic first moment (general)

### Finite moment of a probability measure on a finitely generated group

Also: finite p-moment; finite β-moment; moment condition on a group.  
A probability measure μ on a finitely generated group G has finite p-th moment (p>0) if ∑_{g∈G}μ(g)|g|^p<∞, where |g| is the word length for a finite symmetric generating set. The condition does not depend on the generating set, since the word lengths of two finite generating sets are bi-Lipschitz equivalent.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for KestenAmenabilityAndSpectralRadius, after §3.4.  
Needed by 1 paper (not checked):

- [Nicolás Matte Bon, Volodymyr Nekrashevych, Tianyi Zheng, *Liouville property for groups and conformal dimension*, Inventiones mathematicae 242 (2025), no. 2](https://doi.org/10.1007/s00222-025-01360-x): as Finite moment of a measure on a group (general p>0)

### Finite sums set

Also: IP set; FS(b); Set of finite sums; Restricted finite sums; k-fold restricted sumset of a sequence.  
For a sequence (b_i) in a commutative semigroup, FS(b) = {Σ_{i∈F} b_i : F a nonempty finite set of indices}; a set containing some FS(b) (with b injective) is an IP set. The truncation to |F| ≤ k consists of all sums of at most k distinct terms.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ArithmeticRamseyTheory §From Mathlib](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticRamseyTheory); [ArithmeticRamseyTheory §4.1 Folkman's theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticRamseyTheory).  
Status of the work: planned for ArithmeticRamseyTheory, after §4.4.  
Needed by 1 paper (not checked):

- [Bryna Kra, Joel Moreira, Florian K. Richter, Donald Robertson, *The density finite sums theorem*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01371-8): as Restricted finite sums set (strictly increasing b: ℕ → ℕ, truncated to sums of at most k distinct terms)

### Finite-energy path

Also: H¹ path; Cameron–Martin path; Path of finite Dirichlet energy; Dirichlet path.  
A continuous path γ: [s,t] → ℝ^d has finite (Dirichlet) energy if it is absolutely continuous with ∫_s^t |γ′(r)|² dr < ∞, i.e. γ ∈ H¹([s,t]); the integral is its Dirichlet energy. Those with γ(s) = 0 form the Cameron–Martin space of Brownian motion on [s,t].

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [OptimalTransport §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport) (wider); [StochasticCalculus §Layer 8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StochasticCalculus) (narrower); [StochasticCalculus §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StochasticCalculus) (narrower); [OptimalTransport §13.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OptimalTransport) (narrower).  
Needed by 1 paper (not checked):

- [Sayan Das, Duncan Dauvergne, Bálint Virág, *Upper tail large deviations of the directed landscape*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0071): as Finite Dirichlet energy path (real-valued, characterized by |γ|_d > −∞ for the Dirichlet directed metric, with |γ|_d = −∫γ′²)

### Flag Plücker coordinates

Also: Plücker coordinates of a flag; flag minors; generalized Plücker coordinates; Plücker function.  
Represent a flag F∈GL_n/B by h∈GL_n whose first k columns span F_k. For a k-subset I⊆[n], Δ_I(h) is the minor of h with rows I and columns 1,…,k; replacing h by hb (b∈B) multiplies every k-minor by b₁₁⋯b_kk, so these give a well-defined embedding GL_n/B→∏_k P(Λ^kℂⁿ). For a dominant weight λ and w∈S_n, Pl_{λ,w}=∏_k Δ_{w({1,…,k})}^{λ_k−λ_{k+1}} (λ_{n+1}=0) are the extremal-weight coordinates of the embedding given by λ, all rescaled by the common factor ∏_i b_ii^{λ_i}.

Built on: Flag variety.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [GroebnerGeometry §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GroebnerGeometry) (narrower); [SchubertGeometry §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchubertGeometry) (narrower).  
Status of the work: planned for SchubertGeometry, after §3.5.  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Plücker function (products Pl_{λ,w} for dominant integral λ (negative λ_n allowed); Pl_w for λ=(n,n−1,…,1))

### Flow-up basis

Also: flow-up classes; canonical class basis; generating family.  
For an edge-labelled graph G with a partial order on its vertices, a flow-up class at v is a spline f_v in the GKM ring with f_v(w)=0 unless v≤w, and f_v(v)=±∏χ(uv) over the edges joining v to vertices u<v. A flow-up basis is a family (f_v) of such classes forming a basis of the GKM ring as a module over the label ring. For flag varieties ordered by Bruhat order, equivariant Schubert classes form one.

Built on: GKM ring; Bruhat order.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic topology: Goodwillie and orthogonal functor calculus, equivariant stable and global homotopy theory, GKM graphs and equivariant elliptic cohomology, and smoothing theory and pseudo-isotopy.  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Flow-up basis (graph ordered by restricted Bruhat order)

### Fock weights

Also: Fock dimer weights; Fock’s Kasteleyn operator.  
Given a minimal bipartite plane graph whose train tracks are labelled by points of a compact Riemann surface, a discrete Abel map η on faces and a point D of the Jacobian, Fock’s Kasteleyn matrix has entries K(w,b)=E(α,β)/[θ(η(f₁)+D)θ(η(f₂)+D)], where α,β label the two train tracks crossing wb, f₁,f₂ are the faces adjacent to wb, E is the prime form and θ the Riemann theta function. For real data on an M-curve and suitable D, the moduli of the entries are positive dimer weights up to gauge and the Kasteleyn condition holds.

Built on: Kasteleyn matrix; Prime form; Riemann theta function; Train track of a plane graph; M-curve.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: dimer models and lozenge tilings, part II — surface tension, variational limit shapes and phases.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Fock weight (square and honeycomb lattices with M-curve data)

### Focusing nonlinear Schrödinger equation

Also: focusing cubic NLS; fNLS; 1D cubic focusing NLS.  
The one-dimensional focusing cubic nonlinear Schrödinger equation is iψ_t+½ψ_xx+|ψ|²ψ=0 for complex ψ(x,t), x∈ℝ; the normalization iψ_t+ψ_xx+2|ψ|²ψ=0 is obtained by rescaling time by 2. A classical solution is C² in x and C¹ in t and satisfies it pointwise; the equation is integrable through the Zakharov–Shabat Lax pair.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [NonlinearSchrodingerEquations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonlinearSchrodingerEquations) (wider); [NonlinearSchrodingerEquations §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NonlinearSchrodingerEquations) (narrower); [SolitaryWavesAndBlowUp §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SolitaryWavesAndBlowUp) (wider).  
Needed by 1 paper (not checked):

- [Manuela Girotti, Tamara Grava, Kenneth D. T.-R. McLaughlin, Joseph Najnudel, *Law of Large Numbers and Central Limit Theorem for random sets of solitons of the focusing nonlinear Schrödinger equation*, Duke Mathematical Journal 175 (2026), no. 7](https://doi.org/10.1215/00127094-2025-0050): as Focusing nonlinear Schrödinger equation (paper’s normalization (1.1), t≥0)

### Foliation induced by a homogeneous polynomial vector field

Also: Projectivization of a homogeneous vector field; Projectivized vector field.  
A homogeneous polynomial vector field V on ℂ^{n+1} induces a singular holomorphic foliation by curves on Pⁿ: at [p] where V(p) is not collinear with p, the leaf direction is the line spanned by dΠ_p(V(p)), Π: ℂ^{n+1} ∖ {0} → Pⁿ, which by homogeneity does not depend on the representative p. Points where V(p) is collinear with p are singular, and V and V + gR, R the radial field and g homogeneous of degree deg V − 1, induce the same foliation.

Built on: Singular holomorphic foliation.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicFoliations, after §9.6.  
Needed by 1 paper (not checked):

- [Aurélien Alvarez, Bertrand Deroin, *Stabilité structurelle du feuilletage de Jouanolou de degré 2*, Publications mathématiques de l'IHÉS 141 (2025), no. 1](https://doi.org/10.1007/s10240-024-00153-x): as Projectivization of a homogeneous vector field (n = 2)

### Follower set

Also: F_X(w); predecessor set; P_X(w); right context; left context.  
For a subshift X and an allowed word w∈W(X), the follower set is F_X(w)={u∈W(X): wu∈W(X)} and the predecessor set is P_X(w)={u∈W(X): uw∈W(X)}. Some texts instead define the follower set of w as the set of right-infinite sequences that can follow w.

Built on: Language of a subshift; Subshift.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: dynamical systems: symbolic dynamics and Markov partitions, ample groupoids, rotation theory of surface homeomorphisms, caustics and billiards, secular theory of the N-body problem, and escaping sets of entire functions.  
Needed by 1 paper (not checked):

- [Wen Huang, Oliver Jenkinson, Leiye Xu, Yiwei Zhang, *Typical periodic optimization for dynamical systems: symbolic dynamics*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01411-x): as Follower set (word version, with predecessor sets)

### Forcing extension

Also: generic extension; M[G]; V[G].  
For a transitive model M, a forcing notion P∈M and an M-generic filter G, M[G] is the class of values of the P-names in M: names are sets of pairs (name, condition) built by ∈-recursion, and val(τ,G)={val(σ,G): (σ,p)∈τ, p∈G}. M[G] is the least transitive model of ZF containing M and G with the same ordinals; over V the construction is made precise by Boolean-valued models or countable transitive models.

Built on: Generic filter; Transitive class; Zermelo–Fraenkel set theory.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Forcing §Layer 4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Forcing) (same); [Forcing §Layer 3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Forcing) (same).  
Needed by 1 paper (not checked):

- [Dominik Adolf, Grigor Sargsyan, Nam Trang, Trevor M. Wilson, Martin Zeman, *Ideals and strong axioms of determinacy*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1041): as Forcing extension (V[G] for ideal quotient forcing)

### Forking independence

Also: Nonforking; Nonforking independence; Dividing; Forking.  
In a monster model, a formula φ(x,b) divides over A if there is an A-indiscernible sequence (b_i)_{i<ω} with b₀ = b such that {φ(x,b_i)} is inconsistent; it forks over A if it implies a finite disjunction of formulas each dividing over A. A type forks over A if it implies a formula forking over A, and a is independent from B over A, a ⫝_A B, if tp(a/AB) does not fork over A.

Built on: Indiscernible sequence; Saturated structure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: stable theories, forking, Morley rank, strongly minimal sets and stable groups.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Forking independence (general; for sequences of tuples, each entry independent from its predecessors over A)

### Frame flow

Also: Orthonormal frame flow.  
For an oriented Riemannian n-manifold, the frame flow Φ_t on the oriented orthonormal frame bundle FM sends a frame (x, v, e₂,…,e_n) to the frame at γ_{x,v}(t) whose first vector is γ̇_{x,v}(t) and whose remaining vectors are the parallel transports of e₂,…,e_n along the geodesic γ_{x,v}. It covers the geodesic flow on SM, commutes with the right SO(n−1)-action, and preserves the lift of the Liouville measure by Haar measure on the fibres.

Built on: Orthonormal frame bundle; Geodesic flow; Parallel transport; Liouville measure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for RiemannianGeometry, after §2.1.  
Needed by 1 paper (not checked):

- [Mihajlo Cekić, Thibault Lefeuvre, Andrei Moroianu, Uwe Semmelmann, *On the ergodicity of the frame flow on even-dimensional manifolds*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01297-7): as Frame flow (closed negatively curved manifolds)

### Free direction of a parallelohedron

Also: P is free in the direction v; free segment; free vector of a parallelohedron.  
A nonzero vector v (or the direction it spans) is free for a d-dimensional parallelohedron P⊆ℝ^d if, for some nondegenerate segment I parallel to v, the Minkowski sum P+I is again a d-dimensional parallelohedron. Then P+I′ is a parallelohedron for every segment I′ parallel to v. Grishukhin, and Dutour Sikirić–Grishukhin–Magazinov, characterised free directions combinatorially: every triangular dual 2-cell of the tiling by P has a side whose facet is parallel to v.

Built on: Parallelohedron.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Alexey Garber, *Voronoi conjecture for five-dimensional parallelohedra*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01325-0): as Free direction of a parallelohedron (general)

### Free lozenge tiling

A free lozenge tiling of a triangular-face domain R is a disjoint collection of lozenges covering every face of R exactly once, with each lozenge containing at least one face of R. A boundary lozenge may have its other face outside R; equivalently the collection is an ordinary tiling of its union R′⊇R with no tile disjoint from R.

Built on: Lozenge tiling.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DimerModelsAndLozengeTilings §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (wider); [DimerModelsAndLozengeTilings §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (same).  
Needed by 1 paper (not checked):

- [Amol Aggarwal, *Universality for lozenge tiling local statistics*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.1): as Free lozenge tiling (finite lattice domains with permitted boundary-crossing tiles)

### Free part of a group action

Also: free part; free locus; Free(X).  
For an action of a group Γ on a set X, the free part is {x∈X: γ·x=x implies γ=1}, the set of points with trivial stabiliser. It is invariant, and for a Borel action of a countable group on a standard Borel space it is Borel.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HilbertModularVarietiesAndShimuraCurves §H3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (narrower).  
Status of the work: planned for a new roadmap: descriptive set theory and second-order arithmetic: countable Borel equivalence relations and Borel graphs, Polish group actions and turbulence, the analytical hierarchy, recursive ordinals and subsystems of arithmetic.  
Needed by 1 paper (not checked):

- [Sebastian Brandt, Yi-Jun Chang, Jan Grebík, Christoph Grunau, Václav Rozhoň, Zoltán Vidnyánszky, *ON HOMOMORPHISM GRAPHS*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.8): as Free part (shift actions of free products of ℤ/2)

### Free-time minimizer

Also: free-time action minimizer at energy h; h-minimizer; geodesic ray of the Jacobi–Maupertuis metric.  
Given a Lagrangian L and a constant h, a curve γ:I→X is a free-time minimizer at energy h if for every [a,b]⊆I, ∫_a^b(L(γ,γ̇)+h)dt ≤ ∫_{a′}^{b′}(L(σ,σ̇)+h)dt for every absolutely continuous σ:[a′,b′]→X with the same endpoints and arbitrary duration b′−a′>0. Such curves solve the Euler–Lagrange equations with energy h on the interior of I; for the N-body problem with h≥0 they are reparametrised minimising geodesics of the Jacobi–Maupertuis metric, proportional to (h+U)‖dx‖²_M.

Built on: Lagrangian action; Energy of the N-body problem.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ClassicalCalculusOfVariations, after §3.3.  
Needed by 1 paper (not checked):

- [Davide Polimeni, Susanna Terracini, *On the existence of minimal expansive solutions to the \(N\)-body problem*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01289-7): as Free-time minimizer (N-body Lagrangian, curves on intervals of [0,∞))

### Frozen region

Also: frozen phase; quasi-frozen region; frozen zone.  
For a dimer model with limit shape h on a domain, a frozen region is a connected open set on which h is affine with slope a lattice point on the boundary of the Newton (slope) polygon, a frozen phase in the Kenyon–Okounkov–Sheffield classification. Finer terminology reserves “frozen” for slopes at vertices of the polygon and calls slopes at non-vertex boundary lattice points “quasi-frozen”.

Built on: Variational limit shape; Tiling slope; Liquid region of a tiling.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DimerModelsAndLozengeTilings §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings).  
Status of the work: planned for a new roadmap: dimer models and lozenge tilings, part II — surface tension, variational limit shapes and phases.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Frozen region (slope at a vertex of Δ_S; component adjacent to a corner); Quasi-frozen region (quasi-frozen: slope at a non-vertex boundary marked point of Δ_S)

### Fröhlich polaron path measure

Also: polaron path measure; Fröhlich polaron measure; P̂_{α,T}.  
For coupling α≥0 and T>0, the Fröhlich polaron path measure is the tilt of three-dimensional Wiener measure P on C([0,T];ℝ³) given by dP̂_{α,T}=Z_{α,T}⁻¹exp(αI_T(B))dP(B), with I_T the retarded Coulomb interaction and Z_{α,T} the (finite) partition function.

Built on: Wiener measure; Retarded Coulomb interaction; Partition function.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Mark Sellke, *Almost quartic lower bound for the Fröhlich polaron’s effective mass via Gaussian domination*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0064): as Polaron path measure (general)

### Full induced structure

Also: Induced structure; Induced structure on a definable set; Full induced structure on an interpretable set.  
For a structure M and a set D definable in M, or interpretable (definable in M^eq), the full induced structure on D has universe D and, for each n, a relation symbol for every subset of Dⁿ definable in M with parameters (in parameter-free variants, ∅-definable or A-definable for a fixed A). Its definable sets are exactly the traces on the powers of D of the sets definable in M (respectively M^eq).

Built on: Imaginary expansion.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LogicAndDefinabilityInNumberTheory, after §0.2.  
Needed by 1 paper (not checked):

- [Benjamin Castle, *Zilber’s restricted trichotomy in characteristic zero*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1037): as Induced structure (interpretable subsets of M^eq, all parameters allowed)

### Fullerene

Also: Fullerene graph; Buckyball; Oriented fullerene.  
A fullerene is a 3-regular map on the 2-sphere all of whose faces are pentagons or hexagons. By Euler's formula it has exactly 12 pentagons, and the number of vertices is even (fullerenes exist for 20 and for every even number ≥ 24 vertices). Equivalently its dual is a triangulation of S² with all valences 5 or 6, a convex triangulation with twelve vertices of curvature 1.

Built on: Map on a surface; Face of a map; Convex triangulation of the sphere; Planar dual graph.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PlanarMaps, after §1.5.  
Needed by 1 paper (not checked):

- [Philip Engel, Peter Smillie, Jan Goedgebeur, *Exact enumeration of fullerenes*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0037): as Fullerene (counted up to orientation-preserving isomorphism (oriented fullerenes))

### Fully polynomial-time randomized approximation scheme

Also: FPRAS.  
An FPRAS for a nonnegative function Z is a randomized algorithm that, given an input x and ε, δ ∈ (0, 1), outputs Ẑ with P((1 − ε)Z(x) ≤ Ẑ ≤ (1 + ε)Z(x)) ≥ 1 − δ in time polynomial in the size of x, 1/ε and log(1/δ). Some authors fix δ = 1/4, boosting by medians, or use the window e^{−ε}Z ≤ Ẑ ≤ e^{ε}Z.

Built on: Randomized polynomial-time algorithm.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: computational complexity: probabilistic, oracle and quantum computation, counting complexity and approximate counting, and locally testable codes.  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Fully polynomial-time randomized approximation scheme (nonnegative total weights such as numbers of matroid bases)

### Function of an even element of a Grassmann algebra

Also: Grassmann Taylor expansion; Body–soul expansion; Superfunction of even elements.  
In a Grassmann (exterior) algebra over ℝ or ℂ, an even element a = a₀ + n splits into its body a₀, a scalar, and a nilpotent even soul n. For f smooth near a₀ one sets f(a) = Σ_{k≥0} f^{(k)}(a₀) nᵏ/k!, a finite sum, and similarly for several commuting even elements by the multivariable Taylor expansion; this defines exponentials, square roots and inverses, e.g. √(1 − 2ξη) = 1 − ξη and (1 − ξη)⁻¹ = 1 + ξη for odd generators ξ, η.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Roland Bauerschmidt, Nicholas Crawford, Tyler Helmuth, *Percolation transition for random forests in \(d\geqslant 3\)*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01263-3): as Function of even Grassmann elements (exp, square root and inverse of even elements such as 1 − 2ξ_xη_x)

### Function of class C^{2,1}

Also: C^{2,1}_{x,t}; parabolic C²; C^{2,1} regularity.  
A function u(x,t) on an open subset of ℝ^d×ℝ is of class C^{2,1} if u, its spatial derivatives ∂_{x_i}u and ∂_{x_i}∂_{x_j}u, and its time derivative ∂_tu exist and are continuous; no further time or mixed derivatives are required. It is the natural regularity of classical solutions of second-order parabolic equations, one time derivative counting as two space derivatives.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (one reading). Places: [FinancialMathematics §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FinancialMathematics) (narrower).  
Needed by 1 paper (not checked):

- [Pablo Linares, Felix Otto, Markus Tempelmayr, Pavlos Tsatsoulis, *A diagram-free approach to the stochastic estimates in regularity structures*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01275-z): as Parabolic differentiability (d=1 on ℝ²; called C² in the paper)

### Fundamental class of a complex variety

Also: fundamental class; [Z]; topological cycle class.  
For a complex algebraic variety Z of pure dimension d, its fundamental class [Z]∈H_{2d}^{BM}(Z;ℤ) is the unique Borel–Moore class restricting to the orientation class of the complex manifold of smooth points of each irreducible component (summed over components). It lies in ordinary homology when Z is compact, and its pushforward to an ambient X is the cycle class of Z. For mixed-dimensional Z one sums component classes degree by degree.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [MotivesAndAlgebraicCycles §0.5a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower); [AffineMorseLefschetz §Layer 4 (A4.0), §4.3 Locally finite fundamental classes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AffineMorseLefschetz) (narrower).  
Status of the work: planned for MotivesAndAlgebraicCycles, after §0.5a.  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Fundamental class of a complex variety (pure-dimensional reduced complex varieties, component-wise for mixed dimension)

### Furstenberg–Kifer–Hennion filtration

Also: FKH filtration; deterministic Lyapunov filtration; Furstenberg–Kifer filtration.  
For a probability μ on GL(V) with finite first moment there is a unique deterministic flag of Γ_μ-invariant subspaces V=F₁⊋F₂⊋⋯⊋F_k⊋F_(k+1)=0 with exponents β₁>⋯>β_k such that, for every fixed v∈F_i∖F_(i+1), lim n⁻¹log‖L_n v‖=β_i almost surely; β_i is the top Lyapunov exponent of the restriction to F_i. Here Γ_μ is the closed semigroup generated by supp μ.

Built on: Random matrix product; Lyapunov exponent; Finite first moment of a probability measure on GL(V).  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SubadditiveAndMultiplicativeErgodicTheorems, after §6.3.  
Needed by 1 paper (not checked):

- [Richard Aoun, Cagri Sert, *Stationary probability measures on projective spaces 2: The critical case*, Duke Mathematical Journal 174 (2025), no. 7](https://doi.org/10.1215/00127094-2024-0056): as Furstenberg–Kifer–Hennion filtration (general; quotients F_i/F_(i+1) are critical)

### G-invariant of a matroid

Also: Derksen's G-invariant; G-invariant.  
For a matroid M on E with |E| = n, G(M) is the sum over all orderings (e₁,…,eₙ) of E of the word in noncommuting letters x, y whose i-th letter is y if rk{e₁,…,e_i} > rk{e₁,…,e_{i−1}} and x otherwise. Coefficients count the orderings giving each word, and Derksen's original form uses quasisymmetric functions indexed by these rank-jump sequences. It is the universal valuative invariant.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for TuttePolynomialAndArrangements, after §1.4.  
Needed by 1 paper (not checked):

- [Ben Elias, Dane Miyata, Nicholas Proudfoot, Lorenzo Vecchi, *CATEGORICAL VALUATIVE INVARIANTS OF POLYHEDRA AND MATROIDS*, Duke Mathematical Journal 174 (2025), no. 10](https://doi.org/10.1215/00127094-2024-0065): as G-invariant (noncommutative word form)

### Gaseous region

Also: gas region; gas bubble; gaseous phase; smooth phase.  
For a dimer model whose Newton polygon has interior lattice points, a gaseous region of a limit shape h is a connected open set, typically not meeting the boundary of the domain, on which h is affine with slope an interior lattice point of the Newton polygon (a smooth, or gaseous, phase in the Kenyon–Okounkov–Sheffield classification).

Built on: Variational limit shape; Tiling slope.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DimerModelsAndLozengeTilings §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings).  
Status of the work: planned for a new roadmap: dimer models and lozenge tilings, part II — surface tension, variational limit shapes and phases.  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Gas region (components associated with inner real ovals of the M-curve)

### Gauge equivalence of edge weights

Also: gauge equivalence; gauge transformation.  
Two edge-weight functions ν,ν′ on a bipartite graph are gauge equivalent if ν′(wb)=λ(w)ν(wb)λ(b) for nonzero vertex factors λ. A positive gauge leaves the dimer measure unchanged, since every perfect matching’s weight is multiplied by ∏_vλ(v). Face weights, the alternating products of edge weights around faces, are gauge invariant and determine the gauge class on planar graphs.

Built on: Dimer model.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [DimerModelsAndLozengeTilings §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DimerModelsAndLozengeTilings) (narrower).  
Needed by 1 paper (not checked):

- [Alexander I. Bobenko, Nikolai Bobenko, *Dimers and M-curves: Limit shapes from Riemann surfaces*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0068): as Gauge equivalence (positive and complex nonzero vertex factors)

### Gaussian binomial coefficient

Also: q-binomial coefficient; Gaussian polynomial; [m choose k]_q.  
For integers 0 ≤ k ≤ m, the Gaussian binomial coefficient is [m choose k]_q = ∏_{j=0}^{k−1} (1 − q^{m−j})/(1 − q^{j+1}), a polynomial in q with nonnegative integer coefficients, equal to 1 for k = 0 (and set to 0 for k > m). For q a prime power it is the number of k-dimensional subspaces of 𝔽_q^m, and at q = 1 it specializes to the binomial coefficient.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ArithmeticStatisticsPartIV §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartIV) (wider); [QuantumEnvelopingAlgebras §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumEnvelopingAlgebras) (narrower).  
Needed by 1 paper (not checked):

- [Shai Evra, Tali Kaufman, *Bounded degree cosystolic expanders of every dimension*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1019): as Gaussian binomial coefficient (q a prime power, counting k-subspaces of 𝔽_q^m)

### Generalized Demazure crystal

Also: affine generalized Demazure crystal; AGD crystal.  
A generalized Demazure crystal is a subset of a tensor product B(Λ_p)⊗⋯⊗B(Λ₁) of highest weight crystals of the form 𝔉_{w₁}(𝔉_{w₂}(⋯𝔉_{w_p}{u_{Λ_p}}⊗u_{Λ_{p−1}}⋯)⊗u_{Λ₁}), obtained by alternately applying Demazure operators on subsets and tensoring with highest weight elements (Lakshmibai–Littelmann–Magyar). In affine type A, the w_j can be taken in the extended affine 0-Hecke monoid; the instance's AGD crystals AGD(μ;w⃗) are a subclass of this form.

Built on: Demazure crystal; Tensor product of crystals; 0-Hecke monoid.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for KacMoodyPartII, after §3.5.  
Needed by 1 paper (not checked):

- [Jonah Blasiak, Jennifer Morse, Anna Pun, *Demazure crystals and the Schur positivity of Catalan functions*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01237-5): as Generalized Demazure crystal (affine type A AGD crystals AGD(μ;w⃗) built from multiples of Λ₁ and rotations τ)

### Generalized influence

Also: Generalised influence; I_S(f); Influence of a set of coordinates.  
For f on the p-biased cube and S ⊆ [n], the generalized influence is I_S(f) = E[(Σ_{a∈{0,1}^S} (−1)^{|S|−|a|} f_{S→a})²], where f_{S→a} fixes the coordinates in S to a and the expectation is over the remaining coordinates under μ_p; it is the squared L²-norm of the |S|-th order discrete derivative in the directions of S. Thus I_∅(f) = E[f²], I_{{i}} = I_i, and (p(1 − p))^{|S|} I_S(f) = ‖L_S f‖² for the coordinate Laplacians L_S.

Built on: Influence of a coordinate; Coordinate Laplacian.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BooleanFunctionAnalysis, after §6.3.  
Needed by 1 paper (not checked):

- [Peter Keevash, Noam Lifshitz, Eoin Long, Dor Minzer, *Hypercontractivity for global functions and sharp thresholds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1027): as Generalized influence (unnormalized, without the factor (p(1 − p))^{|S|})

### Generating polynomial

Also: Probability generating polynomial; Multivariate generating polynomial of a set distribution.  
The generating polynomial of a measure μ on the subsets of [n] is g_μ(x) = Σ_S μ(S)∏_{i∈S} x_i, a multiaffine polynomial with nonnegative coefficients. Properties of μ such as d-homogeneity (support on d-sets) or strong log-concavity are defined as the corresponding properties of g_μ.

Built on: Multiaffine polynomial; Strongly log-concave polynomial.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [ArithmeticLocallySymmetricSpacesPartII §0.1 Nonnegative proper-face polynomials](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpacesPartII) (narrower).  
Status of the work: planned for PointProcesses, after Layer 1.  
Needed by 1 paper (not checked):

- [Nima Anari, Kuikui Liu, Shayan Oveis Gharan, Cynthia Vinzant, *Log-concave polynomials II: High-dimensional walks and an FPRAS for counting bases of a matroid*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.4): as Generating polynomial (probability distributions on subsets of [n])

### Generic filter

Also: V-generic filter; M-generic filter; generic ultrafilter.  
For a partial order P in a ground model M, a filter G⊆P (nonempty, upward closed, any two members having a common lower bound in G) is M-generic if it meets every dense subset of P that belongs to M. For P the nonzero part of P(X)/I, G induces the M-ultrafilter {A∈P(X)^M: [A]∈G} on the ground-model subsets of X.

Built on: Quotient Boolean algebra by an ideal.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Forcing §Layer 0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Forcing) (wider); [Forcing §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Forcing) (same).  
Needed by 1 paper (not checked):

- [Dominik Adolf, Grigor Sargsyan, Nam Trang, Trevor M. Wilson, Martin Zeman, *Ideals and strong axioms of determinacy*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1041): as Generic filter (forcing with P(X)/I over V)

### Generic mixed p-spin model

Also: Generic mixture; Generic model.  
A mixture ξ(t) = Σ γ_p² t^p is generic if the linear span of the constants and the monomials t^p with γ_p ≠ 0 is dense in C([−1,1]). By the Müntz–Szász theorem this is equivalent to Σ_{p even, γ_p≠0} 1/p = ∞ and Σ_{p odd, γ_p≠0} 1/p = ∞.

Built on: Mixture of a mixed p-spin model.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: statistical mechanics of disordered systems: quenched free energies, spin glasses and directed polymers.  
Needed by 1 paper (not checked):

- [Eliran Subag, *Free energy landscapes in spherical spin glasses*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0033): as Generic mixed p-spin model (the two divergence conditions)

### Generic point property

Also: comeager orbit property for minimal flows.  
A topological group G has the generic point property if every minimal compact G-flow has a comeager orbit.

Built on: Compact G-flow.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for StructuralRamseyAndTopologicalDynamics, after §1.2.  
Needed by 1 paper (not checked):

- [Gianluca Basso, Alessandro Codenotti, Andrea Vaccaro, *Surfaces and other Peano continua with no generic chains*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0010): as Generic point property (Homeo(X) and Homeo_0(X) for surfaces and Peano continua)

### Generic rigidity matroid

Also: d-dimensional rigidity matroid; R_d(G); generic d-rigidity matroid.  
For a finite graph G and d≥1, the d-dimensional rigidity matroid R_d(G) is the row matroid, on the edge set E(G), of the rigidity matrix R(G,p) at a generic placement p (coordinates algebraically independent over ℚ); its rank function is written r_d. It does not depend on the generic p chosen, since a minor of R(G,p) vanishes at one generic point iff it vanishes identically as a polynomial with rational coefficients.

Built on: Rigidity matrix; Vector matroid.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Dániel Garamvölgyi, Tibor Jordán, Csaba Király, Soma Villányi, *Highly connected orientations from edge-disjoint rigid subgraphs*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.4): as Generic rigidity matroid (general, real generic frameworks)

### Generic type of a stable group

Also: Generic type; Generic element; Generic set.  
Let G be a type-definable group in a stable theory. A relatively definable subset X of G is (left) generic if finitely many left translates of X cover G, and a type of an element of G over A is generic if every relatively A-definable set in it is generic. Generic types exist, are left and right generic, and G is connected exactly when it has a unique generic type.

Built on: Type-definable group; Forking independence; Model-theoretic connected component.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: stable theories, forking, Morley rank, strongly minimal sets and stable groups.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Generic type of a stable group (connected stable groups with their unique generic over an algebraically closed base; independent generics)

### Generic ultrapower

Also: Ult(V,G); generic elementary embedding; j_G.  
For an ideal I on a set X and a V-generic filter G on the nonzero part of P(X)/I, let U be the induced V-ultrafilter on P(X)^V. In V[G], Ult(V,G) is the class of functions f: X→V lying in V modulo equality on a U-set, with [f]∈_U[g] iff {x: f(x)∈g(x)}∈U; Łoś's theorem holds and j_G(a)=[c_a] is an elementary embedding V→Ult(V,G). When ∈_U is well founded, Ult(V,G) is identified with its Mostowski collapse.

Built on: Ultrapower; Generic filter; Forcing extension; Quotient Boolean algebra by an ideal; Mostowski collapse.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: combinatorial set theory: clubs, stationary sets, ideals on cardinals and generic ultrapowers.  
Needed by 1 paper (not checked):

- [Dominik Adolf, Grigor Sargsyan, Nam Trang, Trevor M. Wilson, Martin Zeman, *Ideals and strong axioms of determinacy*, Journal of the American Mathematical Society 37 (2024), no. 4](https://doi.org/10.1090/jams/1041): as Generic ultrapower (ideals on ω₁ and on P_ω₁(ℝ), transitive collapse when well founded)

### Generically finite morphism

A morphism f: X → Y of varieties is generically finite if there is a dense open subset V of the closure of f(X) such that f has finite fibres over V; for Y irreducible this is the finiteness of the fibre over the generic point of the closure of the image. For a dominant morphism of integral varieties it is equivalent to the function field extension K(X)/K(Y) being finite, i.e. dim X = dim Y.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [AdicCoefficientsAndComparisonsPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisonsPartII) (narrower); [SchemeAndStackFoundations §4.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §4.16.  
Needed by 1 paper (not checked):

- [Artem Chernikov, Ya’acov Peterzil, Sergei Starchenko, *Model-theoretic Elekes–Szabó for stable and o-minimal hypergraphs*, Duke Mathematical Journal 173 (2024), no. 3](https://doi.org/10.1215/00127094-2023-0018): as Generically finite morphism (not necessarily dominant: finite fibres over a dense open subset of the image closure)

### Generically rigid graph

Also: d-rigid graph; generic d-rigidity; graph rigid in ℝ^d.  
A graph G on a finite vertex set V is (generically) rigid in ℝ^d if r_d(E(G))=r_d(E(K_V)), i.e. its edge set spans the d-dimensional rigidity matroid of the complete graph on V; equivalently generic frameworks (G,p) in ℝ^d are infinitesimally rigid. For |V|≥d+1 that rank is d|V|−binom(d+1,2), but the spanning formulation is the one valid for every vertex set.

Built on: Generic rigidity matroid.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings).  
Status of the work: planned for a new roadmap: discrete and Euclidean geometry: triangles, polygons and roulettes, translational tilings and aperiodic order, Apollonian circle packings, rigidity of frameworks, and periodic charge distributions on lattices.  
Needed by 1 paper (not checked):

- [Dániel Garamvölgyi, Tibor Jordán, Csaba Király, Soma Villányi, *Highly connected orientations from edge-disjoint rigid subgraphs*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.4): as Generic rigidity (general, including small vertex sets)

### Geodesic network

Also: Γ(p;q); Network graph; Union of geodesics.  
For a directed metric (such as the directed landscape) and endpoints p, q, the geodesic network Γ(p;q) is the union of the graphs of all geodesics from p to q; in the directed landscape it carries the structure of a finite directed planar graph, the network graph.

Built on: Geodesic in a directed metric; Directed landscape.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for the new roadmap KPZUniversalityClassDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Duncan Dauvergne, *The 27 geodesic networks in the directed landscape*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01355-8): as Geodesic network (directed landscape, (p;q) ∈ ℝ⁴_↑, union of graphs of all geodesics)

### Geodesic triangulation of a translation surface

Also: triangulation by saddle connections.  
A decomposition of a compact translation surface (M,Σ) into finitely many Euclidean triangles whose vertices are points of Σ and whose edges are saddle connections, glued edge to edge by translations. Every compact translation surface with Σ≠∅ has one (Masur–Smillie), which makes period coordinates well defined.

Built on: Saddle connection.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: being added to MathematicalBilliards (§10.11) in [pull request #6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303) (open).  
Needed by 1 paper (not checked):

- [Jon Chaika, John Smillie, Barak Weiss, *Tremors and horocycle dynamics on the moduli space of transition surfaces*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.1): as Geodesic triangulation of a translation surface (general)

### Geometric potential

For a differentiable invertible system with an invariant unstable bundle Eᵘ, its unstable geometric potential at parameter β is −β log Jᵘf(x), where Jᵘf is the absolute Jacobian of Df restricted to Eᵘ in the induced volume norms. The stable version uses −β log Jˢf⁻¹(x); for one-dimensional bundles Jacobians equal operator norms, and in the extended-valued convention set the potential to −∞ where the required Oseledets space is undefined.

Built on: Diffeomorphism; Dynamical potential; Oseledets splitting.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HyperbolicDynamicsAndThermodynamicFormalism §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperbolicDynamicsAndThermodynamicFormalism) (narrower).  
Status of the work: planned for HyperbolicDynamicsAndThermodynamicFormalism, after §11.1.  
Needed by 1 paper (not checked):

- [Jérôme Buzzi, Sylvain Crovisier, Omri Sarig, *Measures of maximal entropy for surface diffeomorphisms*, Annals of Mathematics 195 (2022), no. 2](https://doi.org/10.4007/annals.2022.195.2.2): as Geometric potential (one-dimensional Oseledets directions of a surface diffeomorphism)

### Geometric quotient

For an action of an algebraic group G on a scheme X over a base S, a geometric quotient is a G-invariant surjective morphism q:X → Y whose geometric fibers are precisely G-orbits, whose topology is the quotient topology, and for which O_Y = (q_*O_X)^G. We use the universal quotient-topology convention: every base change of q is submersive, meaning a subset of the target is open exactly when its inverse image is open.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 1 paper (not checked):

- [Laura DeMarco, Niki Myrto Mavraki, Hexi Ye, *Bounded geometry for PCF-special subvarieties*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/listing?aggs%5BproductJournalArticleTopic%5D%5Bfilters%5D=D9FE9DA61495B9129119121E83F5C56B): as Geometric quotient (Conjugation quotient Rat_d/PGL₂)

### Geometrically finite discrete group

Also: geometrically finite group; geometrically finite manifold; geometrical finiteness.  
A discrete group Γ of isometries of a pinched negatively curved Hadamard manifold H (e.g. a rank one symmetric space) is geometrically finite if the closed 1-neighbourhood of the convex core of H/Γ has finite volume; equivalently (Bowditch) every limit point is either conical (radial) or a bounded parabolic point.

Built on: Convex core; Parabolic limit point; Limit set of a discrete group of isometries.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [FuchsianOrbifoldsPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FuchsianOrbifoldsPartII).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Osama Khalil, *Exponential mixing via additive combinatorics*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1076): as Geometrically finite group (rank one symmetric spaces, possibly with torsion)

### Germ of a curve

Also: Regular germ of curve; Germ of a smooth curve; Regular germ of holomorphic curve; Non-linear germ.  
A regular C^k curve (k ≥ 1) in a manifold such as ℝP² is the image of a C^k embedding of an interval, or of a circle for a closed curve; the germ at a point O is its class under agreement on a neighbourhood of O. A regular germ of holomorphic curve in ℂP² is the germ of the image of an injective holomorphic immersion of a disc. A germ in a projective plane is non-linear if it is not contained in a projective line.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: dynamical systems: symbolic dynamics and Markov partitions, ample groupoids, rotation theory of surface homeomorphisms, caustics and billiards, secular theory of the N-body problem, and escaping sets of entire functions.  
Needed by 1 paper (not checked):

- [Alexey Glutsyuk, *On rationally integrable planar dual and projective billiards*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01422-8): as Smooth curve and germ of curve in the projective plane (C⁴ real curves and germs in ℝP², closed curves included); Regular germ of holomorphic curve (regular holomorphic germs in ℂP²)

### Gilbert–Varshamov bound

Also: Gilbert–Varshamov region; GV curve; Gilbert–Varshamov region (rate–distance).  
For alphabet size q the Gilbert–Varshamov function is ρ_GV(δ) = 1 − h_q(δ) for 0 ≤ δ ≤ 1 − 1/q, with h_q the q-ary entropy, and a rate–distance pair (ρ, δ) lies below the bound if ρ < 1 − h_q(δ); in the binary case this reads ρ + h(δ) < 1 with h the binary entropy. The Gilbert–Varshamov theorem asserts that codes attaining every such pair exist; the region itself is the numerical condition.

Built on: Shannon entropy; Rate of a code; Relative distance of a code.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [BoundsOnCodes §1.3 The Gilbert–Varshamov bound](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BoundsOnCodes); [BoundsOnCodes §1.4 The Gilbert–Varshamov bound for linear codes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BoundsOnCodes); [MathematicalStatisticsNonparametric §2.3 The Varshamov–Gilbert bound](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MathematicalStatisticsNonparametric).  
Status of the work: planned for a new roadmap: computational complexity: probabilistic, oracle and quantum computation, counting complexity and approximate counting, and locally testable codes.  
Needed by 1 paper (not checked):

- [Irit Dinur, Shai Evra, Ron Livne, Alexander Lubotzky, Shahar Mozes, *Good Locally Testable Codes*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.3): as Gilbert–Varshamov region (binary, ρ>0, 0<δ<1/2)

### Girth of a triple system

Also: Erdős girth; r-sparse triple system.  
The girth of a triple system is the smallest integer g ≥ 4 such that it contains a (g, g − 2)-configuration, that is g − 2 triples spanning at most g vertices, and is infinite if there is none. A triple system is r-sparse if its girth exceeds r + 2, i.e. it has no (j, j − 2)-configuration for 4 ≤ j ≤ r + 2.

Built on: (j,ℓ)-configuration.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SteinerTripleSystemsAndQuasigroups, after §1.2.  
Needed by 1 paper (not checked):

- [Matthew Kwan, Ashwin Sah, Mehtaab Sawhney, Michael Simkin, *High-girth Steiner triple systems*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.4): as Girth of a triple system (Erdős sense, for Steiner triple systems)

### GKM graph

Also: moment graph; GKM graph of a T-variety.  
Let a torus T act on a variety X with finitely many fixed points and finitely many one-dimensional orbits (a GKM space). Its GKM graph has the fixed points as vertices and an edge for each T-invariant P¹ (closure of a one-dimensional orbit) joining its two fixed points. Each edge is labelled by the character of T on the tangent line, a nonzero linear form in H_T^*(pt)=ℤ[t] defined up to sign. For the flag variety the edges are w—(ij)w with labels ±(t_i−t_j).

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic topology: Goodwillie and orthogonal functor calculus, equivariant stable and global homotopy theory, GKM graphs and equivariant elliptic cohomology, and smoothing theory and pseudo-isotopy.  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as GKM graph (torus-fixed points and invariant P¹'s of flag subvarieties, labels modulo sign)

### GKM ring

Also: graph cohomology ring; ring of generalized splines; ring of graph splines; H_T^*(G).  
For a finite graph G whose edges uv carry labels χ(uv) in a commutative ring R (for GKM graphs, nonzero linear forms in ℤ[t₁,…,t_n] up to sign), the ring of generalized splines is {f:V(G)→R : χ(uv) divides f(u)−f(v) for every edge uv}, with pointwise operations. It is an R-algebra via constant functions. For an equivariantly formal GKM space, restriction to fixed points identifies H_T^*(X) with this ring (GKM theorem).

Built on: GKM graph.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: algebraic topology: Goodwillie and orthogonal functor calculus, equivariant stable and global homotopy theory, GKM graphs and equivariant elliptic cohomology, and smoothing theory and pseudo-isotopy.  
Needed by 1 paper (not checked):

- [Nantel Bergeron, Lucas Gagnon, Philippe Nadeau, Hunter Spink, Vasu Tewari, *The quasisymmetric flag variety: A toric complex on noncrossing partitions*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10034): as Graph cohomology ring (labels in ℤ[t], linear forms up to sign)

### Glauber dynamics

Also: Heat-bath dynamics; Single-site Gibbs sampler; Block Glauber dynamics; k-Glauber dynamics; Uniform block dynamics.  
For a probability measure ν on a finite product space Ω^V, the (heat-bath) Glauber dynamics is the Markov chain on the support of ν that picks a site v ∈ V uniformly at random and resamples the spin at v from its conditional law under ν given all other spins. Its k-block version picks a uniformly random k-subset S ⊆ V and resamples σ_S jointly from its conditional law given σ_{V∖S}; both chains are reversible with respect to ν.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [MarkovChainMixing §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovChainMixing) (narrower); [MarkovRandomFieldsAndAutoModels §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MarkovRandomFieldsAndAutoModels) (narrower).  
Needed by 1 paper (not checked):

- [Yuansi Chen, Ronen Eldan, *Localization schemes: A framework for proving mixing bounds for Markov chains*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0063): as Glauber dynamics (single-site heat bath for laws on {−1,+1}ⁿ, restricted to the support); Block Glauber dynamics (uniform k-subset blocks (k-Glauber), update probabilities fixed by the ambient coordinate count even when spins are pinned)

### Good rate function

Also: Rate function; Lower semicontinuous function with compact sublevel sets.  
A rate function on a topological space X is a lower semicontinuous function I: X → [0,∞]; it is good if every sublevel set {x : I(x) ≤ a}, a ∈ [0,∞), is compact.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LargeDeviations §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LargeDeviations) (same); [LargeDeviations §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LargeDeviations) (same); [RandomMatrices §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices) (same).  
Needed by 1 paper (not checked):

- [Sayan Das, Duncan Dauvergne, Bálint Virág, *Upper tail large deviations of the directed landscape*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0071): as Good rate function (general)

### Gowers uniformity norm

Also: Gowers U^s-norm; Localised Gowers norm; U^1-seminorm.  
For s ≥ 1 and f on a finite abelian group G, ‖f‖_{U^s}^{2^s} = E_{x,h₁,…,h_s∈G} Δ_{h₁}⋯Δ_{h_s} f(x) with the multiplicative derivative Δ_h f(x) = f(x) · conj f(x + h); this is a seminorm for s = 1, where ‖f‖_{U¹} = |E f|, and a norm for s ≥ 2. For finitely supported f: ℤ → ℂ the averages are replaced by sums (counting measure), and the norm localised to a set S is ‖f · 1_S‖_{U^s}.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [GowersUniformityNorms §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GowersUniformityNorms) (narrower); [GowersUniformityNorms §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GowersUniformityNorms) (narrower).  
Needed by 1 paper (not checked):

- [Sarah Peluse, Sean Prendiville, *Quantitative bounds in the nonlinear Roth theorem*, Inventiones mathematicae 238 (2024), no. 3](https://doi.org/10.1007/s00222-024-01293-x): as Gowers uniformity norm (finitely supported f: ℤ → ℂ with unnormalised sums, localised to sets S; U¹ = |Σ f|)

### Graph minor

Also: minor; H-minor-free graph; model of H in G; K_t minor; minor containment.  
A graph H is a minor of a graph G if a graph isomorphic to H can be obtained from a subgraph of G by contracting edges (removing loops and parallel edges that arise); equivalently there are pairwise disjoint connected vertex sets X_v⊆V(G), v∈V(H), such that for every edge uv of H some edge of G joins X_u to X_v. G is H-minor-free if H is not a minor of G.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LaplacianSpectraAndSpanningTrees §11.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LaplacianSpectraAndSpanningTrees) (same).  
Needed by 1 paper (not checked):

- [Michelle Delcourt, Luke Postle, *Reducing linear Hadwiger’s conjecture to coloring small graphs*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1047): as Graph minor (finite simple graphs, H=K_t)

### Graph of polynomial growth

Also: polynomial volume growth; graph with polynomial growth.  
A connected locally finite graph has polynomial growth if, for a vertex o, the balls B(o,n) of radius n in the graph metric satisfy |B(o,n)|≤C·n^d for some constants C,d and all n≥1. The condition does not depend on o, since B(o,n)⊆B(o′,n+d(o,o′)). For a Cayley graph of a finitely generated group it is polynomial growth of the group.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [VonNeumannAlgebras §13.2 Semidiscreteness, approximation and classification (V13b)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Daniel Contreras, Sébastien Martineau, Vincent Tassion, *Supercritical percolation on graphs of polynomial growth*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0032): as Graph of polynomial growth (connected locally finite (vertex-transitive) graphs)

### Grassmannian over a tract

Also: Polygrassmannian; Gr(d,n)(F); PolyGr(d,n)(F); Hyperfield Grassmannian.  
For a tract F, Gr(d,n)(F) is the set of nonzero functions ρ on the d-subsets of [n] whose support is the set of bases of a matroid and which satisfy all Grassmann–Plücker relations (the formal sums lie in N_F), modulo a common nonzero scalar; weak versions impose only the three-term relations. The polygrassmannian allows functions on Δ_n^d with M-convex support; for a field it is the usual Grassmannian, for the tropical hyperfield the Dressian, and a topology on F induces the quotient topology.

Built on: Tract; M-convex set.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ModularCurves §0.7 Parameter spaces for subgroup schemes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurves) (narrower).  
Status of the work: planned for a new roadmap: matroids and arrangements: tracts, Grassmannians over tracts and Lorentzian polynomials, matroid base polytopes and valuative invariants, and wonderful models of subspace arrangements.  
Needed by 1 paper (not checked):

- [Matthew Baker, June Huh, Mario Kummer, Oliver Lorscheid, *Lorentzian polynomials and matroids over triangular hyperfields Part 1: Topological aspects*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10043): as Grassmannian over a tract (polymatroid generality, supports in Δ_n^d; varying support and zero coordinates allowed)

### Green current

Also: Green current of an endomorphism; Fibered Green current; Relative Green current.  
For an endomorphism f of Pᵏ of algebraic degree d ≥ 2, the Green current is T_f = lim_{n→∞} d^{−n}(fⁿ)*ω_FS, a positive closed (1,1)-current of mass 1 with continuous local potentials satisfying f*T_f = d T_f. For a holomorphic family F(z,t) = (f_t(z), t) on Pᵏ × S of degree d, the fibered Green current is T_F = lim_{n→∞} d^{−n}(Fⁿ)*π₁*ω_FS, a positive closed (1,1)-current on Pᵏ × S with continuous local potentials whose slices are the T_{f_t}.

Built on: Endomorphism of projective space; Fubini–Study form; Positive closed current; Plurisubharmonic function; Pushforward and pullback of currents; Algebraic family of endomorphisms of projective space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ArithmeticDynamics §2.66](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Status of the work: planned for ArithmeticDynamics, after §4.4.  
Needed by 1 paper (not checked):

- [Thomas Gauthier, Johan Taflin, Gabriel Vigny, *Sparsity of postcritically finite maps of $\mathbb{P}^k$ and beyond: A complex analytic approach*, Publications mathématiques de l'IHÉS 143 (2026)](https://doi.org/10.5802/pmihes.1): as Fibered Green current (fibered Green current of a holomorphic family over a parameter space S)

### Ground-state energy

Also: Ground state energy density; Maximal energy.  
For a random Hamiltonian H_N on a compact configuration space Σ_N, the ground-state energy (per site) is lim_N N⁻¹ E max_{σ∈Σ_N} H_N(σ) in the maximum convention (a minimum in the opposite sign convention), when the limit exists. For mean-field spin glasses it is also the almost-sure limit of N⁻¹ max H_N and the β → ∞ limit of F(β)/β.

Built on: Mixed p-spin Hamiltonian.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: statistical mechanics of disordered systems: quenched free energies, spin glasses and directed polymers.  
Needed by 1 paper (not checked):

- [Eliran Subag, *Free energy landscapes in spherical spin glasses*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0033): as Ground-state energy (spherical mixed p-spin, maximum over the sphere of radius √(Nq))

### Group of compactly supported diffeomorphisms isotopic to the identity

Also: Diff^r_c(V); Diff^r_c(M)_0; identity component of the compactly supported diffeomorphism group.  
For a Cʳ manifold V, possibly with boundary or corners, this is the group of Cʳ diffeomorphisms f of V for which there is a Cʳ isotopy (f_t)_{t∈[0,1]} with f₀=id and f₁=f whose supports all lie in one compact subset of the interior V∖∂V. For compact V without boundary it is the identity component Diff^r_0(V) of the diffeomorphism group.

Built on: Diffeomorphism; Support of a homeomorphism.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TeichmullerGeometry §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Status of the work: planned for GeometricTopology, after §3.3.  
Needed by 1 paper (not checked):

- [Pierre Berger, Nicolaz Gourmelon, Mathieu Helfter, *Every diffeomorphism is a total renormalization of a close to identity map*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01305-w): as Group of diffeomorphisms compactly isotopic to the identity (Cʳ, manifolds with corners, total support of the isotopy in a compact subset of the interior)

### Group of homeomorphisms isotopic to the identity

Also: Homeo_0(X); identity isotopy subgroup.  
For a space X, Homeo_0(X) is the subgroup of Homeo(X) consisting of homeomorphisms joined to the identity by an isotopy, i.e. by a continuous path t↦h_t in Homeo(X) with the compact-open topology; it carries the subspace topology. For compact X it is the path component of the identity.

Built on: Homeomorphism group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SurfaceGroupCharacterVarieties §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (same); [TeichmullerGeometry §0.0h](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TeichmullerGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Gianluca Basso, Alessandro Codenotti, Andrea Vaccaro, *Surfaces and other Peano continua with no generic chains*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0010): as Identity isotopy subgroup (closed surfaces)

### Group of self-homotopy equivalences

Also: E(X); self-homotopy equivalence group; group of homotopy automorphisms.  
For a space X, E(X) is the set of homotopy classes of homotopy equivalences X→X, a group under composition (pointed and unpointed versions are both used). It acts on the homotopy classes [X,P] by precomposition (as a left action via inverses), and the orbit set identifies maps differing by a self-equivalence of the source up to homotopy.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AlgebraicTopology, after §8.5.  
Needed by 1 paper (not checked):

- [Jeffrey Bergfalk, Martino Lupini, Aristotelis Panagiotopoulos, *The definable content of homological invariants II: Čech cohomology and homotopy classification*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.7): as Self-homotopy equivalence group (acting on [X,P] by precomposition)

### Group of volume-preserving diffeomorphisms

Also: Diff^∞(M,μ); volume-preserving diffeomorphism group; C^∞ topology.  
For a compact smooth manifold M, possibly with boundary, with a smooth volume measure μ, Diff^∞(M,μ) is the group of C^∞ diffeomorphisms of M preserving μ, with the C^∞ topology of uniform convergence of all derivatives in charts. It is a closed subgroup of Diff^∞(M) and a Polish group.

Built on: Diffeomorphism; Smooth measure.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [IncompressibleFluids §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids).  
Status of the work: planned for GeometricTopology, after §3.1.  
Needed by 1 paper (not checked):

- [Marlies Gerber, Philipp Kunde, *Non-classifiability of ergodic flows up to time change*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01312-x): as Space of volume-preserving C^infinity diffeomorphisms with the C^infinity topology (closed disk, closed annulus and 2-torus with Lebesgue area)

### H-group

Also: group-like H-space; homotopy group object; abelian H-group.  
An H-group is a pointed space P with based maps μ:P×P→P and ν:P→P such that the unit, associativity and inverse laws hold up to based homotopy: μ(e,−)≃id≃μ(−,e), μ∘(μ×id)≃μ∘(id×μ), μ∘(id,ν)≃const≃μ∘(ν,id). It is abelian if μ is homotopic to μ composed with the swap. For every pointed space X, the based homotopy classes [X,P]_* then form a group, abelian if P is.

Tau Ceti roadmaps: roadmaps use it without defining it (three readings). Places: [StableHomotopyKTheory §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory); [StableHomotopyKTheory §4.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory).  
Status of the work: planned for StableHomotopyKTheory, after §4.6.  
Needed by 1 paper (not checked):

- [Jeffrey Bergfalk, Martino Lupini, Aristotelis Panagiotopoulos, *The definable content of homological invariants II: Čech cohomology and homotopy classification*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.7): as H-group (general, with the abelian (homotopy commutative) case)

### H^{0|2} sigma model

Also: H^{0|2} model; Fermionic hyperbolic sigma model; 0-state Potts model.  
On a finite graph (Λ, E) with odd generators ξ_x, η_x, let z_x = √(1 − 2ξ_xη_x) = 1 − ξ_xη_x and u_x = (ξ_x, η_x, z_x), with super inner product u_x·u_y = −ξ_xη_y − ξ_yη_x − z_xz_y, so that u_x·u_x = −1. For β > 0 and h ≥ 0 the H^{0|2} model is the linear functional ⟨F⟩_{β,h} = Z⁻¹ ∫ Π_x dη_x dξ_x (1/z_x) exp(β Σ_{xy∈E}(u_x·u_y + 1) − h Σ_x (z_x − 1)) F on the Grassmann algebra, Z being the same integral with F = 1; its observables express connection probabilities of the arboreal gas.

Built on: Berezin integral; Function of an even element of a Grassmann algebra; Arboreal gas.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for UniformSpanningTreesAndTransferCurrents, after §1.1.  
Needed by 1 paper (not checked):

- [Roland Bauerschmidt, Nicholas Crawford, Tyler Helmuth, *Percolation transition for random forests in \(d\geqslant 3\)*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01263-3): as H^{0|2} model (finite graphs, in particular discrete tori, parameters β and h)
