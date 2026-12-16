# Analysis & PDE: definitions 401 to 500 of 924

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Fourier multiplier on a group von Neumann algebra

Also: Fourier L_p-multiplier; Noncommutative Fourier multiplier; T_m.  
Let G be a locally compact group, 1<p<∞ and m:G→C bounded and measurable. m is a Fourier L_p-multiplier if λ(f)↦λ(mf) (precisely F_q(f)↦F_q(mf) for p≥2, and the transposed map for p≤2) extends to a bounded operator T_m on L_p(LG). It is completely bounded if T_m is. For abelian G this is, through Pontryagin duality, the classical L_p Fourier multiplier on the dual group.

Built on: Noncommutative L^p space; L^p Fourier transform on a locally compact group; Completely bounded map.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [SchattenClassesAndSchurMultipliers §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchattenClassesAndSchurMultipliers).  
Status of the work: planned for NoncommutativeIntegration, after §3.5.  
Needed by 1 paper (not checked):

- [Javier Parcet, Mikael de la Salle, Eduardo Tablate, *The local geometry of idempotent Schur multipliers*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.6): as Fourier multiplier on a group von Neumann algebra (general locally compact G, including Hilbert transforms along homomorphisms to R)

### Fourier partial sum operator

Also: Sharp Fourier truncation; Dirichlet projection; Spectral truncation; Π_N.  
For a distribution u on T^d and a finite set Λ⊂Z^d, the Fourier partial sum S_Λu=∑_{k∈Λ}û(k)e^{ik·x} is the L²-orthogonal projection onto trigonometric polynomials with frequencies in Λ, extended to distributions. Typical choices of Λ are balls {|k|≤N} or {⟨k⟩≤N} (spherical sums) and cubes (square sums); unlike Littlewood–Paley projections the cutoff is sharp.

Built on: Fourier coefficient; Distribution.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ParabolicAndSpectralGalerkinMethods §5.1 Bernstein's inequality in `L²`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ParabolicAndSpectralGalerkinMethods) (narrower).  
Status of the work: planned for ClassicalApproximationSpaces, after §CA-C01.  
Needed by 1 paper (not checked):

- [Yu Deng, Andrea R. Nahmod, Haitian Yue, *Invariant Gibbs measures and global strong solutions for nonlinear Schrödinger equations in dimension two*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.1): as Sharp Fourier truncation (T², Λ={k: ⟨k⟩≤N})

### Fourier quasicrystal

Also: FQ-set; Fourier quasicrystal with unit masses.  
A Fourier quasicrystal is a complex measure μ=Σ_{λ∈Λ}a_λδ_λ on R^d with locally finite support whose distributional Fourier transform is also a measure μ̂=Σ_{s∈S}b_sδ_s with locally finite support S, both |μ| and |μ̂| being tempered (mass in B_R at most CR^m). A locally finite set Λ is a Fourier quasicrystal with unit masses if its counting measure is one, i.e. Σ_{λ∈Λ}f̂(λ)=Σ_{s∈S}b_sf(s) for all Schwartz f with all b_s≠0; S is its spectrum.

Built on: Complex Radon measure; Schwartz distribution.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SamplingAndDiscreteFourierAnalysis, after §5.1.  
Needed by 1 paper (not checked):

- [Lior Alon, Mario Kummer, Pavel Kurasov, Cynthia Vinzant, *Higher dimensional Fourier quasicrystals from Lee–Yang varieties*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01307-8): as Fourier quasicrystal (unit masses (sets), with |Λ∩B_R|+Σ_{ξ∈S∩B_R}|c_ξ|≤CR^m)

### Fourier support

Also: Frequency support; Spectrum of a function.  
The Fourier support of a tempered distribution f on R^d is the support of its Fourier transform, a closed set. For f∈L² the condition 'Fourier support in Y' means that f̂ vanishes almost everywhere outside Y; it does not depend on the representative of f, and for closed Y it is equivalent to supp f̂⊂Y.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ClassicalApproximationSpaces §CA-D01 Band-limited functions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalApproximationSpaces) (narrower); [SamplingAndDiscreteFourierAnalysis §6.1 Band-limited functions and sampling sums](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SamplingAndDiscreteFourierAnalysis) (narrower).  
Status of the work: planned for ClassicalApproximationSpaces, after §CA-D01.  
Needed by 1 paper (not checked):

- [Alex Cohen, *Fractal uncertainty in higher dimensions*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.4): as Fourier support (L² functions on R^d)

### Fourier–Bessel expansion

Also: Corner Bessel expansion.  
A Fourier–Bessel expansion represents a function in separated polar modes: angular eigenfunctions multiplied by radial Bessel functions solving the corresponding radial equation. For a finite-energy Helmholtz solution −Δu=λu on a planar wedge 0<θ<β containing its vertex, homogeneous Neumann sides give u(r,θ)=∑_{n≥0}c_n J_{nπ/β}(√λ r)cos(nπθ/β) for λ>0, while Dirichlet sides use sine modes with n≥1.

Built on: Neumann eigenfunction.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [TimeHarmonicScattering §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TimeHarmonicScattering) (narrower); [TimeHarmonicScattering §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TimeHarmonicScattering) (narrower).  
Status of the work: planned for EllipticProblemsOnNonsmoothDomains, after §4.2.  
Needed by 1 paper (not checked):

- [Chris Judge, Sugata Mondal, *Euclidean triangles have no hot spots*, Annals of Mathematics 191 (2020), no. 1](https://doi.org/10.4007/annals.2020.191.1.3): as Fourier–Bessel expansion (second Neumann eigenfunction near a triangle vertex)

### Fourier–Gevrey space

Also: Fourier Gevrey norm; Gevrey norm with Sobolev correction; Gevrey–Sobolev space.  
For λ>0, 0<s≤1 and σ∈R, the Fourier–Gevrey space on R^n (or on a product of tori and lines) consists of f with ‖f‖²=∫|f̂(ξ)|²exp(2λ|ξ|^s)⟨ξ⟩^{2σ}dξ finite, the integral becoming a sum over discrete frequencies. Its elements are Gevrey of class 1/s, λ measuring the radius of regularity; s=1 gives functions analytic in a strip.

Built on: Gevrey class; Japanese bracket; Fourier transform on a locally compact abelian group.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for LinearHyperbolicCauchyProblems, after §11.1.  
Needed by 1 paper (not checked):

- [Nader Masmoudi, Weiren Zhao, *Nonlinear inviscid damping for a class of monotone shear flows in a finite channel*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.3): as Fourier Gevrey norm (T×R after zero extension in y, s∈(1/2,1), |k|+|η| as frequency length, σ=0 in the main theorem)

### Fractal uncertainty principle

Also: FUP; Fractal uncertainty estimate.  
Families of sets X_h,Y_h⊂R^d, h∈(0,1], satisfy a fractal uncertainty principle with exponent β>0 if there is C with ‖1_{X_h}f‖_{L²}≤Ch^β‖f‖_{L²} for all h and all f∈L²(R^d) with Fourier support in Y_h. Equivalently ‖1_{X_h}F^{-1}1_{Y_h}‖_{L²→L²}≤Ch^β for the unitary Fourier transform F.

Built on: Fourier support.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for SamplingAndDiscreteFourierAnalysis, after §6.1.  
Needed by 1 paper (not checked):

- [Alex Cohen, *Fractal uncertainty in higher dimensions*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.4): as Fractal uncertainty principle (X_h⊂[−1,1]^d, Y_h⊂[−h^{-1},h^{-1}]^d with the unscaled Fourier transform)

### Fractional moment bound

Also: Fractional moment condition; Aizenman–Molchanov bound; Fractional-moment localization.  
A random operator H_ω on ℓ²(Z^d) satisfies a fractional moment bound on an energy interval J if there are s∈(0,1) and C,μ>0 with E|⟨δ_x,(H_ω−E−iη)^{−1}δ_y⟩|^s≤Ce^{−μ|x−y|} for all E∈J, η≠0 and all x,y, often required uniformly for all finite-volume restrictions with a suitable distance. It implies spectral and dynamical localization in J.

Built on: Random operator; Compression of an operator.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete ergodic and quasi-periodic Schrödinger operators.  
Needed by 1 paper (not checked):

- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Fractional-moment localization (uniform over all Θ⊂Z^d with the boundary-collapsed distance |x−y|_Θ)

### Fractional Sobolev space vanishing outside a domain

Also: H^s_Ω(R^d); Sobolev space with zero exterior condition.  
For an open Ω⊂R^d and 0<s<1, H^s_Ω(R^d)={v∈H^s(R^d): v=0 a.e. on R^d∖Ω}, with the norm of H^s(R^d); it is the test-function space of the weak nonlocal Dirichlet problem. For bounded Lipschitz Ω it is the closure of C_c^∞(Ω) in H^s(R^d).

Built on: Sobolev–Slobodeckij space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [FunctionSpacesOnDomainsAndBoundaries §8.1 Hardy's inequality and density of test functions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionSpacesOnDomainsAndBoundaries) (narrower); [FunctionSpacesOnDomainsAndBoundaries §9.4 Duality and the spaces `H̃^s`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionSpacesOnDomainsAndBoundaries) (narrower).  
Status of the work: planned for FunctionSpacesOnDomainsAndBoundaries, after §9.4.  
Needed by 1 paper (not checked):

- [Moritz Kassmann, Marvin Weidner, *The parabolic Harnack inequality for nonlocal equations*, Duke Mathematical Journal 173 (2024), no. 17](https://doi.org/10.1215/00127094-2024-0008): as Fractional Sobolev space of functions vanishing outside a domain (s=α/2, test functions of the weak formulation)

### Fraenkel asymmetry

Also: Fraenkel asymmetry index; Asymmetry index.  
For a measurable Ω⊂R^n with 0<|Ω|<∞, A(Ω)=inf{|Ω△B(x,r)|/|Ω|: x∈R^n, |B(x,r)|=|Ω|}, |·| Lebesgue measure, △ symmetric difference and B(x,r) the Euclidean ball; it vanishes exactly when Ω is a ball up to a null set and measures the L¹ distance from the closest ball of the same volume.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for Isoperimetry, after §4.3.  
Needed by 1 paper (not checked):

- [Jaime Gómez, André Guerra, João P. G. Ramos, Paolo Tilli, *Stability of the Faber-Krahn inequality for the short-time Fourier transform*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01248-2): as Fraenkel asymmetry (n=2d, sets of finite measure in phase space R^{2d})

### Frame

Also: Hilbert space frame; Frame in a Hilbert space.  
A family (v_i)_{i∈I} in a Hilbert space H is a frame if there are constants 0<A≤B<∞ with A‖f‖²≤Σ_{i∈I}|⟨f,v_i⟩|²≤B‖f‖² for every f∈H; A and B are frame bounds, and the frame is tight if one can take A=B. The index set may be infinite.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [HeisenbergImprimitivity §5.1 Spectral invariance and smooth frames](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModules/HeisenbergImprimitivity) (narrower).  
Status of the work: planned for ExponentialRieszBasesAndKadec, after §1.1.  
Needed by 1 paper (not checked):

- [Laurent Bétermin, Markus Faulhuber, Stefan Steinerberger, *A variational principle for Gaussian lattice sums*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10040): as Frame (countable lattice-indexed families in L²(R))

### Frame operator

Also: S_Λ; Gabor frame operator.  
For a frame (v_i) of a Hilbert space H, the frame operator is Sf=Σ_i⟨f,v_i⟩v_i (inner product linear in the first argument; ⟪v_i,f⟫v_i in Mathlib's convention), the series converging unconditionally in H. S is bounded, self-adjoint, positive and invertible, with A·I≤S≤B·I for frame bounds A,B.

Built on: Frame.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PrincipalAngles §PA-A04 — Frame operator.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/PrincipalAngles) (narrower).  
Status of the work: planned for ExponentialRieszBasesAndKadec, after §1.1.  
Needed by 1 paper (not checked):

- [Laurent Bétermin, Markus Faulhuber, Stefan Steinerberger, *A variational principle for Gaussian lattice sums*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10040): as Frame operator (Gabor frames (π(λ)g)_{λ∈Λ} in L²(R))

### Fredholm determinant

For a trace-class operator K on a separable complex Hilbert space, det(I+K)=∏_j(1+λ_j(K)), the absolutely convergent product over the eigenvalues of K repeated with algebraic multiplicity; equivalently Σ_{k≥0}Tr(Λ^kK), the unique trace-norm continuous extension of the determinant from finite-rank operators. I+K is invertible iff det(I+K)≠0.

Built on: Generalized eigenspace.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [RandomMatrices §8.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RandomMatrices) (same).  
Needed by 1 paper (not checked):

- [Alexander Pushnitski, Alexander Sobolev, *Hankel operators with band spectra and elliptic functions*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0043): as Fredholm determinant (det(I−λ^{-1}H(s)) for trace-class fiber operators, and limits of Fourier-truncation determinants)

### Free product of tracial von Neumann algebras

Also: Tracial free product; Reduced free product; (M,τ_M)*(Q,τ_Q).  
For tracial von Neumann algebras (M_i,τ_i), their free product (M,τ)=*_i(M_i,τ_i) is the tracial von Neumann algebra, unique up to trace-preserving isomorphism, generated by trace-preserving copies of the M_i that are freely independent: τ(x₁⋯x_n)=0 whenever x_j∈M_{i_j}, τ(x_j)=0 and i_j≠i_{j+1}. It is realized on the free product of the Hilbert spaces (L²(M_i),1̂).

Built on: Tracial von Neumann algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FreeProbability §3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeProbability) (wider); [FreeProbability §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeProbability) (wider).  
Needed by 1 paper (not checked):

- [Milan Donvil, Stefaan Vaes, *\(\mathrm{W}^{*}\)-Superrigidity for cocycle twisted group von Neumann algebras*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01320-5): as Tracial free product (two tracial algebras)

### Frequency envelope

Also: Admissible frequency envelope; Slowly varying frequency envelope.  
Given a Littlewood–Paley decomposition with geometric base b>1 and u∈H^s, a frequency envelope for u in H^s is a positive sequence (c_k)_{k≥0} with ‖P_ku‖_{H^s}≤c_k and ‖c‖_{ℓ²}≈‖u‖_{H^s}, slowly varying in the sense c_j/c_k≤b^{δ|j−k|} for a fixed small δ>0. Asymmetric variants allow b^{−δ|j−k|}≤c_j/c_k≤b^{A|j−k|} for j<k; envelopes transfer frequency-localized bounds from data to solutions.

Built on: Littlewood–Paley projection; Bessel potential space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [YangMillsConnectionsAndCaloricGauge §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge) (narrower); [GeometricWaveEquations §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricWaveEquations) (narrower).  
Status of the work: planned for PDE, after §7.1.  
Needed by 1 paper (not checked):

- [Mihaela Ifrim, Daniel Tataru, *Global solutions for 1D cubic dispersive equations, part III: the quasilinear Schrödinger flow*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01356-7): as Frequency envelope (normalized envelope for ε^{-1}u₀ with Σc_k²≈1 and ‖P_ku₀‖_{H^s}≤εc_k; asymmetric variant for higher regularity)

### Full binary tree

Also: Infinite rooted binary tree; Dyadic tree; B.  
The infinite rooted binary tree has as vertices the finite words over {0,1}, with the empty word or a fixed root symbol as root; each word is joined to its two one-letter extensions, its children. Its ancestors are its prefixes, and vertices correspond to dyadic subintervals of [0,1]. A subtree is a connected subgraph containing the path from each of its vertices up to its root, and B^N is the truncation at height N.

Built on: Dyadic interval.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ArithmeticDynamics §5.9 The complete rooted d-ary tree T^d](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Status of the work: planned for ArithmeticDynamics, after §5.9.  
Needed by 1 paper (not checked):

- [Paul Hagelstein, Blanca Radillo-Murguia, Alexander Stokolos, *Probabilistic construction of Kakeya-type sets in R2 associated to separated sets of directions*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0025): as Full binary tree (words 0j₁…j_k rooted at 0; truncations B^N; subtrees encode direction sets)

### Function of a measure

Also: Goffman–Serrin integral; Reshetnyak functional; Integral of a positively homogeneous function of a measure; ∫f(σ).  
Let σ be a finite measure with values in a finite-dimensional normed space V and f:V→R a Borel function, positively 1-homogeneous (f(tA)=tf(A) for t≥0) and bounded on the unit sphere, typically convex (sublinear) or a norm. Then ∫f(σ):=∫f(dσ/dθ)dθ for any positive measure θ with |σ|≪θ; positive homogeneity makes this independent of θ, and θ=|σ| gives ∫f(dσ/d|σ|)d|σ|.

Built on: Radon–Nikodym derivative of a vector measure.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for BochnerSpaces, after §7.1.  
Needed by 1 paper (not checked):

- [Karol Bołbotowski, Guy Bouchitté, *KANTOROVICH–RUBINSTEIN DUALITY THEORY FOR THE HESSIAN*, Duke Mathematical Journal 175 (2026), no. 11](https://doi.org/10.1215/00127094-2025-0065): as Goffman–Serrin integral (f=ρ⁰ convex and positively 1-homogeneous on symmetric matrices, σ a symmetric-matrix-valued Radon measure on R^d)

### Functional derivative

Also: Variational derivative; L² gradient; δF/δq.  
For a functional F on a space X of real functions on a measure space (X continuously embedded in L²), differentiable at q, the functional derivative δF/δq is the function, when it exists in a specified class, with dF_q(f)=∫(δF/δq)(x)f(x)dx for all f in X (or all test directions); that is, the L²-representative (gradient) of the derivative.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [IntegrableDispersiveEquations §7.4 Gardner's bracket and the KdV hierarchy](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegrableDispersiveEquations) (narrower); [LocalVariationalFieldTheory §3.4 Actual integral functionals and their derivative](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalVariationalFieldTheory) (narrower).  
Status of the work: planned for VariationalMethods, after §2.1.  
Needed by 1 paper (not checked):

- [Rowan Killip, Thierry Laurens, Monica Vişan, *Sharp well-posedness for the Benjamin–Ono equation*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01250-8): as Functional derivative (real functions on R or on the circle)

### Fundamental group of a II₁ factor

Also: F(M); Murray–von Neumann fundamental group.  
For a II₁ factor M, F(M)={t>0 : M^t≅M}; it is a subgroup of the multiplicative group R_{>0}, because (M^s)^t≅M^{st}.

Built on: Amplification of a II₁ factor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FactorRigidity §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FactorRigidity) (same).  
Needed by 1 paper (not checked):

- [Ionuţ Chifan, Adrian Ioana, Denis Osin, Bin Sun, *Wreath-like products of groups and their von Neumann algebras II: Outer automorphisms*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0028): as Fundamental group of a II_1 factor (general)

### Gabor system

Also: Weyl–Heisenberg system; Gaussian Gabor system; Gabor frame.  
For a window g∈L²(R^d) and a discrete set Λ⊂R^{2d}, usually a lattice, the Gabor system G(g,Λ) is the family (π(λ)g)_{λ∈Λ} of its time-frequency shifts; it is a Gabor frame if it is a frame for L²(R^d). The Gaussian Gabor system uses g(t)=e^{−πt²}, possibly L²-normalised.

Built on: Time-frequency shift; Frame.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [TimeFrequencyAnalysis §Scope and ownership](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TimeFrequencyAnalysis); [HeisenbergImprimitivity §5.1 Spectral invariance and smooth frames](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModules/HeisenbergImprimitivity).  
Status of the work: planned for TimeFrequencyAnalysis, after §1.4.  
Needed by 1 paper (not checked):

- [Laurent Bétermin, Markus Faulhuber, Stefan Steinerberger, *A variational principle for Gaussian lattice sums*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10040): as Gabor system (Gaussian window g(t)=e^{−πt²}, lattices Λ⊂R²)

### Gap label

Also: Gap labelling; Labelled gap; Dry Ten Martini property.  
For a quasi-periodic operator with irrational frequency α, the integrated density of states is constant on each gap of the spectrum, with value in (Zα+Z)∩[0,1] (gap labelling theorem). The label of a gap is the k∈Z with N≡kα mod 1 on it. The dry Ten Martini property ('all gaps are open') holds if every k∈Z∖{0} labels a nonempty gap.

Built on: Integrated density of states; Gap of the spectrum.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete ergodic and quasi-periodic Schrödinger operators.  
Needed by 1 paper (not checked):

- [Rui Han, Wilhelm Schlag, *Nonperturbative localization on the strip and Avila’s almost reducibility conjecture*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10038): as Gap label (all gaps predicted by gap labelling are open, for the operators of the paper)

### Gap of the spectrum

Also: Spectral gap (component of the resolvent set); Open gap; Gap of σ(H).  
For a bounded self-adjoint operator H, a gap of its spectrum is a bounded connected component of R∖σ(H); some authors include the two unbounded components. A gap predicted by gap labelling is open if it is nonempty and closed (collapsed) if empty.

Built on: Spectrum of an operator; Self-adjoint operator.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [UnboundedOperators §1.8 Calculus comparison adapters (UO-A08)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/UnboundedOperators); [AutomorphicSpectralTheory §2.19 Weight-zero resolvent kernel](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory).  
Status of the work: planned for UnboundedOperators, after §3.1.  
Needed by 1 paper (not checked):

- [Rui Han, Wilhelm Schlag, *Nonperturbative localization on the strip and Avila’s almost reducibility conjecture*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10038): as Spectral gap (bounded components of R∖σ(H_α))

### Gardner Poisson bracket

Also: Gardner bracket; Gardner–Zakharov–Faddeev bracket; Poisson structure ∂_x.  
On a space of real functions q on R or a circle, for functionals F,G possessing functional derivatives, the Gardner bracket is {F,G}(q)=∫(δF/δq)(x)∂_x(δG/δq)(x)dx. It is a degenerate Poisson bracket (Casimir ∫q); the Hamiltonian flow of H is ∂_tq=∂_x(δH/δq), so that d/dt F(q(t))={F,H}; the KdV and Benjamin–Ono equations are Hamiltonian for it.

Built on: Functional derivative.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [IntegrableDispersiveEquations §7.4 Gardner's bracket and the KdV hierarchy](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IntegrableDispersiveEquations) (narrower).  
Status of the work: planned for IntegrableDispersiveEquations, after §7.4.  
Needed by 1 paper (not checked):

- [Rowan Killip, Thierry Laurens, Monica Vişan, *Sharp well-posedness for the Benjamin–Ono equation*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01250-8): as Gardner Poisson bracket (real functions on R and on T)

### Gauge equivalence

Two connections on a fixed principal bundle are gauge equivalent if a bundle automorphism covering the identity carries one connection to the other. In a trivialization this means A′=OAO^{-1}−(dO)O^{-1} for an admissible G-valued map O; associated electric data transform by e′=OeO^{-1}.

Built on: Connection form; Gauge transformation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [YangMillsConnectionsAndCaloricGauge §3.1 Rough bundles, connections and curvature](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/YangMillsConnectionsAndCaloricGauge) (narrower); [SmoothBundlesConnections §B4.2 The gauge group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (narrower).  
Status of the work: planned for YangMillsConnectionsAndCaloricGauge, after §3.2.  
Needed by 1 paper (not checked):

- [Sung-Jin Oh, Daniel Tataru, *The threshold conjecture for the energy critical hyperbolic Yang–Mills equation*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.1): as Gauge equivalence (finite-energy Yang–Mills connections and initial pairs with Sobolev gauges)

### Gauge function

Also: Dimension function; Hausdorff gauge.  
A gauge (dimension) function is a nondecreasing h:[0,δ)→[0,∞) with h(0)=0, often also right-continuous and positive on (0,δ). It defines the Hausdorff h-measure H^h(E)=lim_{ε→0}inf{∑h(diam U_i): E⊂⋃U_i, diam U_i<ε}; power gauges s^t give t-dimensional Hausdorff measure, and logarithmic gauges such as (log(1/s))^{−t} measure sets of Hausdorff dimension zero.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [ProbabilisticAndMetricNumberTheory §3.8 Gauges and disjoint expanded coverings](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProbabilisticAndMetricNumberTheory) (narrower).  
Status of the work: defined in ProbabilisticAndMetricNumberTheory §3.8.  
Needed by 1 paper (not checked):

- [Artur Avila, Yoram Last, Mira Shamis, Qi Zhou, *On the abominable properties of the almost Mathieu operator with well-approximated frequencies*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0022): as Gauge function (logarithmic gauges ω_t on [0,1] and power gauges s^t, t∈(0,1])

### Gaussian Brascamp–Lieb constant

Also: Gaussian BL constant; Gaussian inverse Brascamp–Lieb constant; I_g.  
For a Brascamp–Lieb datum (B,c,Q), the Gaussian Brascamp–Lieb constant is the supremum of BL(B,c,Q;f) over centered Gaussian inputs f_i with arbitrary positive definite (anisotropic) covariance, and the Gaussian inverse constant is the corresponding infimum; since BL is homogeneous of degree 0 in each f_i, the normalization of the Gaussians is irrelevant. Lieb's theorem and its inverse analogue (Barthe–Wolff) identify them, under nondegeneracy hypotheses, with the constants over all inputs.

Built on: Brascamp–Lieb functional.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: integral geometry and geometric tomography: star bodies and intersection bodies, Brascamp–Lieb data, smooth valuations and Crofton measures, and simple manifolds for geodesic X-ray transforms.  
Needed by 1 paper (not checked):

- [Shohei Nakamura, Hiroshi Tsuji, *A generalized Legendre duality relation and Gaussian saturation*, Inventiones mathematicae 243 (2026), no. 2](https://doi.org/10.1007/s00222-025-01382-5): as Gaussian inverse Brascamp–Lieb constant (inverse (infimum) version I_g(n,c,Q) over anisotropic centered Gaussians, coordinate datum with c_i>0)

### Generalized circle

Also: Round circle in the Riemann sphere; Circline; Generalised circle.  
A generalized circle is a subset of the Riemann sphere that is either a Euclidean circle in C or a straight line in C together with ∞; equivalently the image of the unit circle under a Möbius transformation, or the stereographic image of a circle on S². The closed round disks of Ĉ are the closures of the two complementary components of a generalized circle.

Built on: Riemann sphere; Möbius transformation.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ConformalMapping §4.2 Reflection across analytic arcs](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/ConformalMapping).  
Status of the work: planned for ConformalMapping, after §4.2.  
Needed by 1 paper (not checked):

- [Christina Karafyllia, Dimitrios Ntalampekos, *Uniformization of Gromov hyperbolic domains by circle domains*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0076): as Generalized circle (boundary circles of circle domains)

### Generalized cross product

Also: (n−1)-fold vector product; Hodge dual of an (n−1)-fold wedge.  
For vectors w₁,…,w_{n−1}∈R^n, their generalized cross product is the unique vector v with ⟨u,v⟩=det(u,w₁,…,w_{n−1}) for all u∈R^n, i.e. the Hodge star of w₁∧⋯∧w_{n−1}. It is orthogonal to every w_j, its length is the (n−1)-volume of the parallelepiped they span, it vanishes iff they are linearly dependent, and for n=3 it is the ordinary cross product.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DifferentialGeometry, after §12.4.  
Needed by 1 paper (not checked):

- [Shaoming Guo, Hong Wang, Ruixiang Zhang, *A dichotomy for Hörmander-type oscillatory integral operators*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01288-8): as Generalized cross product (general, written as a wedge product)

### Generalized indefinite string

Also: Indefinite string; Krein string; Nonnegative string.  
A generalized indefinite string is a triple (L,ω,υ) with 0<L≤∞, ω a real distribution in H^{-1}_loc[0,L) and υ a positive Borel measure on [0,L) that is finite on compact subsets of [0,L); it is associated with the spectral problem −f″=zωf+z²υf on [0,L). The case υ=0 with ω a positive Borel measure is a Krein string (a classical string with mass distribution ω), whose equation −f″=zωf is linear in z.

Built on: Local Sobolev space of negative order.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: operator theory: canonical systems and Krein strings, and sectorial operators and analytic semigroups.  
Needed by 1 paper (not checked):

- [Jonathan Eckhardt, Aleksey Kostenko, *Trace formulas and inverse spectral theory for generalized indefinite strings*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01287-9): as Generalized indefinite string (general triple (L,ω,υ)); Krein string (Krein string: ω a positive Borel measure and υ=0; the instance writes (L,υ) for the single mass measure)

### Generalized Wannier basis

Also: Wannier basis; Generalized Wannier functions.  
For an orthogonal projection P on ℓ²(Z^d) (or L²(R^d)), a generalized Wannier basis is an orthonormal basis (ψ_i) of Ran P with centres x_i such that each ψ_i is uniformly localized about x_i, e.g. |ψ_i(x)|≤Ce^{−c|x−x_i|}, with locally finitely many centres. No periodicity is assumed; in the periodic case the classical Wannier functions are translates of finitely many functions.

Built on: Quasi-local operator.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete ergodic and quasi-periodic Schrödinger operators.  
Needed by 1 paper (not checked):

- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Generalized Wannier basis (finite-rank P, exponential localization, P=∑|ψ_i⟩⟨ψ_i|)

### Geodesic metric space

Also: Geodesic space.  
A metric space X is geodesic if any two points x,y are joined by a geodesic segment, an isometric embedding γ:[0,d(x,y)]→X with γ(0)=x and γ(d(x,y))=y. It is uniquely geodesic if this segment is always unique.

Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [HopfRinow §Metric geodesic-space API:](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/HopfRinow) (same).  
Status of the work: defined in HopfRinow.  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Geodesic metric space (general)

### Gevrey class

Also: Gevrey regularity; Gevrey space G^σ.  
For σ≥1 and an open set U⊂R^n, the Gevrey class G^σ(U) consists of smooth f such that for each compact K⊂U there are C,R with sup_K|∂^αf|≤CR^{|α|}(α!)^σ for all multi-indices α. σ=1 gives the real-analytic functions and σ>1 contains compactly supported functions; uniform versions require the bound on all of U.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [LinearHyperbolicCauchyProblems §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LinearHyperbolicCauchyProblems) (same).  
Status of the work: planned for LinearHyperbolicCauchyProblems, after §11.1.  
Needed by 1 paper (not checked):

- [Nader Masmoudi, Weiren Zhao, *Nonlinear inviscid damping for a class of monotone shear flows in a finite channel*, Annals of Mathematics 199 (2024), no. 3](https://doi.org/10.4007/annals.2024.199.3.3): as Gevrey class (order 1/s>1 on [0,1], uniform bound with an extra factor (m+1)^{-2} on the derivatives of u″)

### Global conservative solution of the Camassa–Holm equation

Also: Conservative weak solution; Conservative Camassa–Holm flow; Global conservative solution of the two-component Camassa–Holm system.  
Write the Camassa–Holm system as u_t+uu_x+P_x=0, µ_t+(uµ)_x=(u³−2Pu)_x with P−P_xx=(u²dx+µ)/2, where u(·,t)∈H¹_loc is real and µ_t is a positive Borel measure with µ_t≥(u²+u_x²)dx; for the scalar equation µ_t=(u²+u_x²)dx for almost every t, the singular part recording energy concentration at wave breaking, while the two-component system allows an arbitrary positive excess. A global conservative weak solution is a curve t↦(u(·,t),µ_t), t∈R, continuous in the phase-space topology, with the prescribed initial pair, satisfying both equations in distributions on R²; the conservative flow maps the initial pair to it.

Built on: Local Sobolev space; Schwartz distribution.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for IntegrableDispersiveEquations, after §9.4.  
Needed by 1 paper (not checked):

- [Jonathan Eckhardt, Aleksey Kostenko, *Trace formulas and inverse spectral theory for generalized indefinite strings*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01287-9): as Conservative Camassa–Holm flow (flow defined spectrally on the step-like phase space D_κ by dρ_t=exp(−t/(2λ))dρ_0; that it yields weak solutions is a theorem of the paper); Global conservative weak solution (two-component system, global in t∈R, step-like data in D_κ)

### Global solution of the obstacle problem

Also: Global obstacle-problem solution; Entire solution of the obstacle problem.  
A global solution of the classical zero-obstacle problem in R^N is a nonnegative u∈C^{1,1}_loc(R^N) with Δu=1_{u>0} in the sense of distributions (equivalently almost everywhere); its coincidence set is {u=0}. Classes of global solutions often also impose a bound on D²u or 0 in the free boundary, and the trivial solution u≡0 is excluded or treated separately.

Built on: Hölder space; Poisson equation; Coincidence set.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [CoulombAndRieszGases §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CoulombAndRieszGases) (wider).  
Status of the work: defined in CoulombAndRieszGases §1.6.  
Needed by 1 paper (not checked):

- [Simon Eberle, Alessio Figalli, Georg S. Weiss, *Complete classification of global solutions to the obstacle problem*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.3): as Global solution of the obstacle problem (R^N, normalization Δu=1 on {u>0})

### Globally hyperbolic development

Also: GHD; Development of initial data.  
For initial data on a manifold Σ for a hyperbolic system whose causal structure is determined by the solution (Einstein equations, compressible Euler with its acoustic metric), a globally hyperbolic development is a spacetime M carrying a solution together with an embedding ι:Σ→M such that the solution induces the given data on ι(Σ) and ι(Σ) is a Cauchy hypersurface for the solution's causal structure. Developments are compared by embeddings that preserve the solution and commute with the embeddings of Σ.

Built on: Cauchy hypersurface; Classical solution; Cauchy data.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [CompressibleEulerEquations §8.1 Initial data sets and developments](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquations) (narrower).  
Status of the work: defined in CompressibleEulerEquations §8.1.  
Needed by 1 paper (not checked):

- [Steve Shkoller, Vlad Vicol, *The geometry of maximal development and shock formation for the Euler equations in multiple space dimensions*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01269-x): as Globally hyperbolic development (smooth solutions of the 2D isentropic Euler equations on T² with the acoustic causal structure)

### Graded Hilbert C*-module

A Z/2-graded Hilbert module over a trivially graded C*-algebra B is an orthogonal decomposition E=E⁰⊕E¹ into closed Hilbert submodules, equivalently an adjointable self-adjoint involution ε. An adjointable operator is even if it commutes with the grading and odd if it anticommutes; for graded B the grading must also satisfy ε(ξb)=ε(ξ)γ_B(b).

Built on: Adjointable operator.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (three readings). Places: [OperatorKTheory §4.2 The module index and graded Fredholm pairs](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory) (narrower).  
Status of the work: defined in OperatorKTheory §4.2.  
Needed by 1 paper (not checked):

- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as Graded Hilbert C*-module (trivially graded A and B in Kasparov cycles)

### Gradient

Also: ∇f; Perpendicular gradient ∇^⊥; Distributional gradient.  
For a differentiable function f on an open subset of R^n or on a flat torus, ∇f=(∂_1f,…,∂_nf); on a Riemannian manifold ∇f is the vector field metrically dual to df. For f∈L¹_loc or a distribution, ∇f is the vector of distributional partial derivatives (on a torus the Fourier multiplier ik, ∂_j↔ik_j); in two dimensions the perpendicular gradient is ∇^⊥=(−∂_2,∂_1), some authors using the opposite rotation (∂_2,−∂_1).

Built on: Schwartz distribution.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DifferentialGeometry §12.2 Gradient.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry); [IncompressibleFluids §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IncompressibleFluids).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [William Cooperman, Keefer Rowan, *Exponential scalar mixing for the 2D Navier–Stokes equations with degenerate stochastic forcing*, Inventiones mathematicae 243 (2026), no. 3](https://doi.org/10.1007/s00222-025-01384-3): as Gradient (scalars on T², Fourier multiplier ik, extended to periodic distributions; ∇^⊥=(−∂₂,∂₁))

### Gradient catastrophe

Also: Gradient blow-up; Shock formation; Pre-shock; First singularity.  
A classical solution of a hyperbolic system undergoes a gradient catastrophe at a point of the boundary of its domain of classical existence if the solution stays bounded and extends continuously there while some first derivatives become unbounded; for Burgers- and Euler-type flows it comes from the compression of a characteristic family, i.e. the vanishing of the Jacobian of the characteristic map. The pre-shock is the set of first gradient catastrophes (points where that Jacobian first reaches zero), where a shock discontinuity is about to form; it is distinct from amplitude blow-up and from an already formed shock.

Built on: Characteristic hypersurface; Classical solution; Maximal solution.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [CompressibleEulerEquations §Downstream consumers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquations); [CompressibleEulerEquations §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompressibleEulerEquations).  
Status of the work: planned for HyperbolicSystemsOfConservationLaws, after §3.1.  
Needed by 1 paper (not checked):

- [Steve Shkoller, Vlad Vicol, *The geometry of maximal development and shock formation for the Euler equations in multiple space dimensions*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01269-x): as Pre-shock (pre-shock curve Ξ*={J_g=0}∩{∂₁J_g=0} of the fast acoustic characteristics of 2D Euler, first time and limiting minimizer); Gradient catastrophe (normal derivatives n·∂_nu, div u, ∂_nσ→−∞ while tangential derivatives and curl u stay bounded)

### Grand-canonical hard-sphere ensemble

Also: Hard-core grand-canonical law.  
For hard spheres in a finite spatial volume, activity z>0, and a nonnegative one-particle weight f, the grand-canonical law assigns the N-particle sector density Z^{-1}z^N/N! times ∏_{i=1}^N f(z_i) times the nonoverlap indicator. The partition function sums these integrals over N≥0, including the empty-sector term 1, and is required to be finite.

Built on: Hard-sphere phase space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HardSphereDynamicsAndKineticLimits §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HardSphereDynamicsAndKineticLimits) (same).  
Needed by 1 paper (not checked):

- [Thierry Bodineau, Isabelle Gallagher, Laure Saint-Raymond, Sergio Simonella, *Statistical dynamics of a hard sphere gas: fluctuating Boltzmann equation and large deviations*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.3): as Grand-canonical hard-sphere ensemble (torus, f=f₀, activity μ_ε=ε^{−(d−1)})

### Green function with pole at infinity

Also: Green function of the complement of a compact set; Green's function of C∖K; g_K.  
For a compact K⊂C of positive logarithmic capacity, the Green function of the unbounded component Ω of Ĉ∖K with pole at ∞ is g(z)=∫log|z−t|dμ_K(t)−log cap(K); equivalently it is the unique function harmonic and positive on Ω with g(z)−log|z| bounded near ∞ and g(z)→0 at quasi-every boundary point. It is often extended by 0 to the rest of C.

Built on: Logarithmic capacity.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [AsymptoticsAndPotentialTheoryOfOrthogonalPolynomials §2.1 The Green function with pole at infinity](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AsymptoticsAndPotentialTheoryOfOrthogonalPolynomials) (same).  
Status of the work: defined in AsymptoticsAndPotentialTheoryOfOrthogonalPolynomials §2.1.  
Needed by 1 paper (not checked):

- [Artur Avila, Yoram Last, Mira Shamis, Qi Zhou, *On the abominable properties of the almost Mathieu operator with well-approximated frequencies*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0022): as Green function of a planar domain with pole at infinity (K⊂R a spectrum, so C∖K is connected)

### Gromov hyperbolic domain

Also: Quasihyperbolically Gromov hyperbolic domain.  
A domain Ω with nonempty boundary in R^n or in the Riemann sphere is Gromov hyperbolic if the metric space (Ω,k_Ω), with its quasihyperbolic metric, is Gromov hyperbolic. In the Riemann sphere the quasihyperbolic metric is built from the spherical metric.

Built on: Quasihyperbolic metric; Gromov hyperbolic space; Spherical metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quasiconformal geometry of metric spaces: quasisymmetric invariants, conformal dimension and uniform domains.  
Needed by 1 paper (not checked):

- [Christina Karafyllia, Dimitrios Ntalampekos, *Uniformization of Gromov hyperbolic domains by circle domains*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0076): as Gromov hyperbolic domain (domains in the Riemann sphere, spherical quasihyperbolic metric)

### Groupoid 2-cocycle

Also: Scalar 2-cocycle on a groupoid; T-valued 2-cocycle; Normalized 2-cocycle.  
A (normalized, T-valued) 2-cocycle on a Borel groupoid 𝒢 is a Borel function ω on the composable pairs with values in T such that ω(g,h)ω(gh,k)=ω(h,k)ω(g,hk) for composable triples and ω(g,s(g))=ω(t(g),g)=1; in the measured setting the identities may be required almost everywhere. For a group (one unit) these are the scalar 2-cocycles that serve as multipliers of projective representations.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [OperatorAlgebraDynamics §D1.BorelPrefix. Polish unitary groups, automatic continuity and Borel circle extensions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (narrower); [OperatorAlgebraDynamics §D1.CentralTwists. Continuous central multiplier cocycles](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (narrower).  
Status of the work: planned for VonNeumannAlgebras, after §11.15.  
Needed by 1 paper (not checked):

- [Milan Donvil, Stefaan Vaes, *\(\mathrm{W}^{*}\)-Superrigidity for cocycle twisted group von Neumann algebras*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01320-5): as Groupoid 2-cocycle (Borel groupoids, values in the circle group)

### Growth indicator function

Also: Quint's growth indicator; ψ_Γ:a→R∪{−∞}.  
Let Γ<G be discrete. For an open cone C⊂a, let τ_C be the abscissa of convergence of Σ_{γ∈Γ, μ(γ)∈C}e^{−s‖μ(γ)‖}. Set ψ_Γ(u)=‖u‖ inf_{C∋u}τ_C, the infimum over open cones C containing u, and ψ_Γ(0)=0. The following are theorems of Quint: ψ_Γ is positively homogeneous and upper semicontinuous, it does not depend on the chosen norm, and it equals −∞ outside the limit cone.

Built on: Cartan projection.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: nonpositive curvature and discrete groups: discrete subgroups of semisimple Lie groups, CAT(κ) spaces with their ideal boundaries and Patterson–Sullivan measures, and Tits buildings.  
Needed by 1 paper (not checked):

- [Christopher Lutsko, Tobias Weich, Lasse L. Wolf, *Polyhedral bounds on the joint spectrum and temperedness of locally symmetric spaces*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2026-0003): as Growth indicator function (general discrete Γ<G)

### Grunsky operator

Also: Grunsky coefficients; Grunsky matrix; a_{kl}; b_{kl}.  
For a normalized exterior conformal map g of {|z|>1} with g(z)=rz+O(1) at ∞, the Grunsky coefficients a_{kl}, k,l≥1, are defined by log((g(ζ)−g(z))/(ζ−z))=log r−Σ_{k,l≥1}a_{kl}ζ^{−k}z^{−l} for |z|,|ζ|>1, and the Grunsky operator is B=(√(kl)a_{kl})_{k,l≥1} on ℓ²(Z_+). The Grunsky inequality gives ‖B‖≤1; ‖B‖<1 exactly for quasicircles and B is Hilbert–Schmidt exactly for Weil–Petersson quasicircles.

Built on: Riemann map.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: the universal Teichmüller space, the Weil–Petersson class and the universal Liouville action.  
Needed by 1 paper (not checked):

- [Kurt Johansson, Fredrik Viklund, *Coulomb gas and the Grunsky operator on a Jordan domain with corners*, Inventiones mathematicae 245 (2026), no. 1](https://doi.org/10.1007/s00222-026-01417-5): as Grunsky coefficients (normalized exterior map of a Jordan domain; B enters det(I−BB*))

### Gårding cone

Also: Hyperbolicity cone; Gårding hyperbolicity cone.  
For a polynomial p hyperbolic in the direction e, the Gårding cone Γ(p,e) is the connected component of {x∈V:p(x)≠0} containing e; equivalently the set of x for which every root of t↦p(x+te) is strictly negative. It is an open convex cone on which p has the sign of p(e).

Built on: Hyperbolic polynomial.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ComplexHessianEquations §2.2 Hyperbolic polynomials and the Gårding cones](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations).  
Status of the work: defined in ComplexHessianEquations §2.2.  
Needed by 1 paper (checked):

- [F. Reese Harvey, H. Blaine Lawson, Jr., *A definitive determinant majorization result for nonlinear operators*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0003): as Gårding cone (V=S(n), e=I, open cone)

### Gårding–Dirichlet polynomial

Also: Dirichlet–Gårding polynomial; Gårding–Dirichlet operator; Gårding–Dirichlet polynomial operator.  
A Gårding–Dirichlet polynomial is a homogeneous real polynomial g of positive degree on the space S(n) of real symmetric n×n matrices that is hyperbolic in the direction of the identity I and whose Gårding cone contains the cone of positive definite matrices. It defines the fully nonlinear operator u↦g(D²u) studied by Harvey–Lawson.

Built on: Hyperbolic polynomial; Gårding cone.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for ComplexHessianEquations, after §2.2.  
Needed by 1 paper (not checked):

- [F. Reese Harvey, H. Blaine Lawson, Jr., *A definitive determinant majorization result for nonlinear operators*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0003): as Gårding–Dirichlet polynomial (polynomial on S(n), no function or manifold involved)

### Haar unitary

Also: Haar unitary element.  
In a C*-probability space (A,φ), a unitary u is a Haar unitary if φ(u^k)=0 for every nonzero integer k, i.e. its distribution with respect to φ is Haar measure on the circle; when φ is faithful, C*(u) is isomorphic to C*_r(Z)≅C(T) with φ the canonical trace.

Built on: State on a C*-algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [FreeProbability §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FreeProbability) (same).  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Haar unitary (general)

### Hajłasz gradient

Also: Hajłasz upper gradient; Generalized gradient in the sense of Hajłasz.  
For a function f on a metric measure space (X,d,μ), a nonnegative measurable g is a Hajłasz gradient of f if there is a μ-null set N with |f(x)−f(y)|≤d(x,y)(g(x)+g(y)) for all x,y∈X∖N. Unlike an upper gradient it is a pointwise two-point condition, not a condition along curves.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FunctionSpacesOnDomainsAndBoundaries, after §2.1.  
Needed by 1 paper (not checked):

- [Mihalis Mourgoglou, Xavier Tolsa, *The regularity problem for the Laplace equation in rough domains*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0044): as Hajłasz upper gradient (on the boundary (∂Ω,σ) of an AD-regular domain, Borel g)

### Hajłasz–Sobolev space

Also: Hajłasz Sobolev space; Metric Sobolev space M^{1,p}; M^{1,p}(X).  
For 1≤p<∞ and a metric measure space (X,d,μ), the homogeneous Hajłasz–Sobolev space Ṁ^{1,p}(X) consists of measurable f admitting a Hajłasz gradient in L^p(μ), with seminorm inf‖g‖_{L^p(μ)} over such g; the inhomogeneous space M^{1,p}=Ṁ^{1,p}∩L^p is normed by ‖f‖_p+inf‖g‖_p, modulo μ-a.e. equality. On R^n with p>1 it coincides with W^{1,p}.

Built on: Hajłasz gradient.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for FunctionSpacesOnDomainsAndBoundaries, after §2.1.  
Needed by 1 paper (not checked):

- [Mihalis Mourgoglou, Xavier Tolsa, *The regularity problem for the Laplace equation in rough domains*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0044): as Hajłasz Sobolev space (on n-AD-regular boundaries, written Ẇ^{1,p}, W^{1,p}; on bounded Σ the norm diam(Σ)^{-1}‖f‖_p+inf‖g‖_p)

### Half-sum of positive restricted roots

Also: ρ; Weyl vector; ρ=½Σ_{α∈Σ⁺}m_αα.  
ρ=½Σ_{α∈Σ⁺}m_αα∈a*, the half-sum of the positive restricted roots counted with multiplicity. Its norm is taken in the inner product induced by the Killing form.

Built on: Restricted root system.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [AutomorphicFormsOnReductiveGroups §2.17 Bounded Langlands exponents of unitary modules](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (wider).  
Needed by 1 paper (not checked):

- [Christopher Lutsko, Tobias Weich, Lasse L. Wolf, *Polyhedral bounds on the joint spectrum and temperedness of locally symmetric spaces*, Duke Mathematical Journal 175 (2026), no. 16](https://doi.org/10.1215/00127094-2026-0003): as Half-sum of positive roots (general)

### Hall conductance

Also: Kubo–Středa formula; Kubo conductance; Avron–Seiler–Simon formula.  
For a Fermi projection P on ℓ²(Z²) (or L²(R²)) and switch functions Λ_1,Λ_2 in the two coordinate directions, the Hall conductance is σ_H=i tr(P[[P,Λ_1],[P,Λ_2]]) in units e=ħ=1, when the operator inside is trace class (e.g. when E_F is in a spectral or mobility gap); 2πσ_H is then an integer, the Chern number. Factors of ±i and 2π depend on the convention.

Built on: Fermi projection; Switch function; Trace of a trace-class operator.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: discrete ergodic and quasi-periodic Schrödinger operators.  
Needed by 1 paper (not checked):

- [Wojciech De Roeck, Alexander Elgart, Martin Fraas, *Derivation of Kubo’s formula for disordered systems at zero temperature*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01227-z): as Kubo–Středa conductance (σ_H=tr(P_F[[P_F,Λ₁],[P_F,Λ₂]]) as printed, possibly missing a factor i)

### Hamiltonian vector field

Also: Hamiltonian flow; Symplectic gradient.  
On a symplectic manifold or symplectic vector space (M,ω), possibly infinite-dimensional (e.g. L²(R;C) with ω(u,v) a multiple of Im∫u v̄), the Hamiltonian vector field of a function H is the vector field X_H determined by dH(u)[v]=ω(v,X_H(u)), sign conventions (ι_{X_H}ω=±dH) varying. In infinite dimensions X_H is usually defined only on a dense domain, e.g. X_H=−iδH/δū on Schwartz functions, and the Hamiltonian flow solves ∂_tu=X_H(u).

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for IntegrableDispersiveEquations, after §7.4.  
Needed by 1 paper (not checked):

- [Herbert Koch, Daniel Tataru, *Multisolitons for the cubic NLS in 1-d and their stability*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00148-8): as Hamiltonian vector field (real functionals on Schwartz functions with the L² symplectic form, X_H=(1/i)δH/δū)

### Hankel operator

Also: Hankel integral operator; Continuous Hankel operator; Hankel matrix.  
For a kernel h on (0,∞), the Hankel integral operator on L²(0,∞) is (H_hf)(t)=∫_0^∞h(t+s)f(s)ds, understood as the bounded operator (when one exists) whose sesquilinear form on compactly supported functions is ∬h(t+s)f(s)conj(g(t))ds dt; the discrete analogue on ℓ²(Z_{≥0}) is the matrix (a_{j+k}). Via the Fourier–Laplace transform these correspond to Hankel operators P_−M_φ on Hardy space, and a real kernel gives a self-adjoint operator.

Built on: Self-adjoint operator.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ToeplitzOperators §2.2 Hankel products](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/ToeplitzOperators) (narrower); [ToeplitzOperators §5.1 Reflection, classical Hankel operators and the section algebra](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/ToeplitzOperators) (narrower).  
Status of the work: planned for ToeplitzOperators, after §5.1.  
Needed by 1 paper (not checked):

- [Alexander Pushnitski, Alexander Sobolev, *Hankel operators with band spectra and elliptic functions*, Duke Mathematical Journal 174 (2025), no. 4](https://doi.org/10.1215/00127094-2024-0043): as Hankel operator (real kernels with |h(t)|≤C/t on L²(0,∞), smooth periodic in log t)

### Hard-sphere flow

Also: Hard-sphere dynamics.  
The hard-sphere flow is the particle evolution on the nonoverlap phase space given by free straight motion between contacts and the elastic collision law at each binary contact, with specular wall reflection if walls are present. It is defined on the regular trajectories avoiding singular multiple or accumulating collisions; the standard measure-theoretic flow is taken on a full-measure regular set and velocities at impacts are chosen right-continuously.

Built on: Elastic binary collision; Hard-sphere phase space.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [HardSphereDynamicsAndKineticLimits §7.1 The flow](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HardSphereDynamicsAndKineticLimits) (narrower); [HardSphereDynamicsAndKineticLimits §7.5 The grand canonical phase space](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HardSphereDynamicsAndKineticLimits) (narrower).  
Status of the work: defined in HardSphereDynamicsAndKineticLimits §7.1.  
Needed by 1 paper (not checked):

- [Thierry Bodineau, Isabelle Gallagher, Laure Saint-Raymond, Sergio Simonella, *Statistical dynamics of a hard sphere gas: fluctuating Boltzmann equation and large deviations*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.3): as Hard-sphere flow (equal spheres on a flat torus, sectorwise for random N)

### Hard-sphere phase space

Also: Exclusion configuration space; Grand-canonical hard-sphere phase space.  
For N spheres with diameter ε and center space D, the interior phase space is {(x_i,v_i)_{i=1}^N∈(D×R^d)^N:dist(x_i,x_j)>ε for i≠j}, with any wall-clearance conditions also imposed. Contact states lie on its boundary, while the grand-canonical phase space is the disjoint union of the sectors N≥0, including a one-point empty sector.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [HardSphereDynamicsAndKineticLimits §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HardSphereDynamicsAndKineticLimits) (narrower); [HardSphereDynamicsAndKineticLimits §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HardSphereDynamicsAndKineticLimits) (same).  
Needed by 1 paper (not checked):

- [Thierry Bodineau, Isabelle Gallagher, Laure Saint-Raymond, Sergio Simonella, *Statistical dynamics of a hard sphere gas: fluctuating Boltzmann equation and large deviations*, Annals of Mathematics 198 (2023), no. 3](https://doi.org/10.4007/annals.2023.198.3.3): as Hard-sphere phase space (D=T^d and identical spheres)

### Hardy space

Also: H^p space; H²(C₊); L²_+; Positive-frequency subspace; H^s_+.  
For 0<p≤∞, the Hardy space H^p(C₊) of the upper half-plane consists of holomorphic F with sup_{y>0}∫|F(x+iy)|^pdx<∞ (sup norm for p=∞), and H^p of the disc is defined with circles. For p=2 the boundary-value map is an isometric isomorphism of H²(C₊) onto L²_+(R)={f∈L²(R): supp f̂⊂[0,∞)}, with inverse F(z)=(2π)^{−1/2}∫_0^∞e^{izξ}f̂(ξ)dξ (unitary Fourier transform), and on the circle H²={f∈L²(T): f̂(k)=0 for k<0}; the Sobolev analogues H^s_+ are the positive-frequency subspaces of H^s.

Built on: Bessel potential space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [DiracScatteringAndNonlinearFourierTransform §2.6 Hardy spaces of the half-plane](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiracScatteringAndNonlinearFourierTransform) (narrower); [ToeplitzOperators §1.1 Boundary Hardy space and multipliers](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/ToeplitzOperators) (narrower); [ToeplitzOperators §1.2 Analytic model, least majorants and uniqueness](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorTheory/ToeplitzOperators) (narrower).  
Status of the work: planned for DiracScatteringAndNonlinearFourierTransform, after §2.6.  
Needed by 1 paper (not checked):

- [Rowan Killip, Thierry Laurens, Monica Vişan, *Sharp well-posedness for the Benjamin–Ono equation*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01250-8): as Hardy space (p=2: L²_+(R), L²_+(T) and H^s_+); Holomorphic extension of a Hardy function (the holomorphic extension f(z)=(2π)^{−1/2}∫_0^∞e^{iξz}f̂(ξ)dξ of f∈L²_+(R) to the upper half-plane)

### Harmonic conjugate

Also: Conjugate harmonic function.  
For a real harmonic function u on a planar domain Ω, a real function v is a harmonic conjugate of u if u+iv is holomorphic, i.e. v_x=−u_y and v_y=u_x. On a simply connected domain a harmonic conjugate exists and is unique up to a real additive constant.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [DiracScatteringAndNonlinearFourierTransform §2.2 Positive harmonic functions on the half-plane](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiracScatteringAndNonlinearFourierTransform); [StochasticCalculus §6.5 harmonic measure](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StochasticCalculus).  
Status of the work: planned for GlobalHolomorphicFunctions, after §0.2.  
Needed by 1 paper (not checked):

- [Diego Córdoba, Alberto Enciso, Nastasia Grubic, *Finite-time singularity formation for angle-crested water waves*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0063): as Harmonic conjugate (simply connected water region; the conjugate of v₁ is −v₂ for the holomorphic v₁−iv₂)

### Harmonic map heat flow

Also: HMHF; Heat flow of harmonic maps; Eells–Sampson flow.  
The harmonic map heat flow is the evolution ∂_tu=τ(u), u(0)=u₀, for maps u(t):M→N, the L²-gradient flow of the Dirichlet energy; for maps into S²⊂R³ it reads ∂_tu=Δu+|∇u|²u. The solution class (classical, or for two-dimensional domains Struwe's energy class) must be specified.

Built on: Tension field; Integral functional; Maximal solution.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [SingularRicciFlows §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SingularRicciFlows) (narrower).  
Status of the work: planned for the new roadmap HarmonicMapsDictionary (in preparation).  
Needed by 1 paper (not checked):

- [Jacek Jendrej, Andrew Lawrie, Wilhelm Schlag, *Continuous in time bubble decomposition for the harmonic map heat flow*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.15): as Harmonic map heat flow (maps R²→S², Struwe energy-class solutions)

### Harmonic representative

For a de Rham cohomology class on a closed oriented Riemannian manifold, its harmonic representative is the unique smooth closed and coclosed form belonging to that class. This defines a degree-preserving real-linear choice of representative through Hodge theory, and does not assert preservation of wedge products.

Built on: Harmonic differential form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexKahlerGeometry §5.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (same).  
Needed by 1 paper (not checked):

- [Susanna Heikkilä, Pekka Pankka, *De Rham algebras of closed quasiregularly elliptic manifolds are Euclidean*, Annals of Mathematics 201 (2025), no. 2](https://doi.org/10.4007/annals.2025.201.2.3): as Harmonic representative (real de Rham classes)

### Harnack chain condition

An open set Ω⊂R^{n+1} satisfies the Harnack chain condition if there is M≥1 such that any x,x′∈Ω can be joined by balls B_1,…,B_N⊂Ω with x∈B_1, x′∈B_N, B_k∩B_{k+1}≠∅ and M^{-1}diam(B_k)≤dist(B_k,∂Ω)≤M diam(B_k), where N is bounded in terms of M and Λ=|x−x′|/min(dist(x,∂Ω),dist(x′,∂Ω)) only. In Jerison–Kenig's formulation N grows logarithmically in Λ.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: harmonic measure on rough domains: corkscrews, Harnack chains, NTA, chord-arc and John domains.  
Needed by 1 paper (not checked):

- [Mihalis Mourgoglou, Xavier Tolsa, *The regularity problem for the Laplace equation in rough domains*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0044): as Harnack chain condition (bounded domains in R^{n+1}, N depending on M and Λ)

### Heat equation

Also: Caloric function; Adjoint heat equation; Backward heat equation; Adjoint-caloric function.  
For u on an open subset of R^n_X×R_t, the heat equation is ∂_tu−Δ_Xu=0, Δ_X acting in the spatial variables; its solutions are caloric functions, classically C^{2,1} and then smooth. The adjoint (backward) heat equation −∂_tu−Δ_Xu=0 is its formal adjoint and is carried to it by t↦−t.

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [PDE §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (narrower); [PDE §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PDE) (narrower); [HeatEquationOnTheLineAndWidder §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeatEquationOnTheLineAndWidder) (narrower).  
Status of the work: planned for PDE, after §6.5.  
Needed by 1 paper (not checked):

- [Simon Bortz, Steve Hofmann, José María Martell, Kaj Nyström, *Solvability of the \(\mathrm{L}^{p}\) Dirichlet problem for the heat equation is equivalent to parabolic uniform rectifiability in the case of a parabolic Lipschitz graph*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01300-1): as Heat equation (forward heat operator L=∂_t−Δ_X in domains of R^n×R); Adjoint heat equation (adjoint operator L*=−∂_t−Δ_X)

### Height in a rooted tree

Also: Vertex depth; Level of a vertex; Tree height; Tree truncation.  
For a vertex v of a rooted tree, its height (depth, level) h(v) is its graph distance from the root; in the binary tree it is the word length k. The height of a tree is the supremum of its vertex heights, possibly ∞, and the truncation T^N keeps the vertices of height ≤N.

Built on: Full binary tree.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [BienaymeGaltonWatsonTrees §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BienaymeGaltonWatsonTrees) (narrower); [BienaymeGaltonWatsonTrees §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BienaymeGaltonWatsonTrees) (narrower); [ArithmeticDynamics §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticDynamics) (narrower).  
Status of the work: planned for BienaymeGaltonWatsonTrees, after §1.3.  
Needed by 1 paper (not checked):

- [Paul Hagelstein, Blanca Radillo-Murguia, Alexander Stokolos, *Probabilistic construction of Kakeya-type sets in R2 associated to separated sets of directions*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0025): as Tree height (subtrees of the binary tree; truncations T^N)

### Herglotz function

Also: Nevanlinna function; Pick function; Nevanlinna–Pick function.  
A Herglotz function is a holomorphic function on the upper half-plane C₊ with values in C₊ (strict version) or in its closure, the closed version adding only real constants. Some compactified classes also include the constant ∞, viewing these as maps into the closed upper half of the Riemann sphere.

Built on: Riemann sphere.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [JacobiOperatorsAndIndeterminateMomentProblems §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobiOperatorsAndIndeterminateMomentProblems) (same).  
Status of the work: defined in JacobiOperatorsAndIndeterminateMomentProblems (Conventions).  
Needed by 1 paper (not checked):

- [Benjamin Eichinger, Milivoje Lukić, Brian Simanek, *An approach to universality using Weyl $m$-functions*, Annals of Mathematics 203 (2026), no. 2](https://doi.org/10.4007/annals.2026.203.2.2): as Herglotz function (strict version, enlarged by constants in R∪{∞} for canonical-system limits)

### Herglotz representation measure

Also: Nevanlinna measure; Spectral measure of a Weyl function; Representing measure of a Herglotz function.  
Every Herglotz function m has a unique representation m(z)=a+bz+∫_R[(λ−z)^{-1}−λ/(1+λ²)]dρ(λ) with a∈R, b≥0 and ρ a positive Borel measure on R with ∫(1+λ²)^{-1}dρ<∞; ρ is its representing measure, recovered from the boundary values by Stieltjes inversion. For a half-line spectral problem the spectral measure is the representing measure of its Weyl–Titchmarsh function; it is a scalar measure, distinct from a projection-valued spectral measure.

Built on: Herglotz function; Weyl–Titchmarsh function.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AutomorphicSpectralTheory §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (same); [DiracScatteringAndNonlinearFourierTransform §6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiracScatteringAndNonlinearFourierTransform) (narrower).  
Needed by 1 paper (not checked):

- [Jonathan Eckhardt, Aleksey Kostenko, *Trace formulas and inverse spectral theory for generalized indefinite strings*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01287-9): as Spectral measure (Weyl function of a generalized indefinite string; the atom 1/L at 0 is written separately as −1/(Lz), so ρ({0})=0)

### Hessian of a functional

Also: Second variation; Pekar Hessian; Hessian at a critical point.  
For a real functional F on a real Hilbert space that is twice differentiable at φ, the Hessian is the bounded self-adjoint operator H_φ with ⟨h,H_φk⟩=D²F(φ)[h,k]. Some authors, e.g. in polaron theory, instead normalize ⟨h,Hh⟩=lim_{t→0}(F(φ+th)−F(φ))/t² at a critical point, half the second derivative. Complex Hilbert spaces are treated as real, or H is complexified.

Built on: Pekar functional; Self-adjoint operator.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings).  
Status of the work: planned for VariationalMethods, after §2.2.  
Needed by 1 paper (not checked):

- [Morris Brooks, Robert Seiringer, *The Fröhlich polaron at strong coupling: Part II — Energy-momentum relation and effective mass*, Publications mathématiques de l'IHÉS 140 (2024), no. 1](https://doi.org/10.1007/s10240-024-00150-0): as Pekar Hessian (Pekar functional at φ_Pek, half-normalized, complexified real operator with I−√H trace class)

### Hexagonal lattice

Also: Triangular lattice; A₂ lattice; Equilateral lattice.  
The hexagonal lattice of covolume V>0 in R² is Λ=c(Z(1,0)+Z(1/2,√3/2)) with c=√(2V/√3), up to rotation; each point has six nearest neighbours at distance c. It is the triangular point lattice, not the two-coset honeycomb point set.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [LatticePackingsAndPerfectForms §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LatticePackingsAndPerfectForms); [SphericalCodesAndKissingNumbers §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SphericalCodesAndKissingNumbers); [GeometryOfNumbersAndQuadraticArithmetic §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic).  
Status of the work: planned for LatticePackingsAndPerfectForms, after §0.3.  
Needed by 1 paper (not checked):

- [Laurent Bétermin, Markus Faulhuber, Stefan Steinerberger, *A variational principle for Gaussian lattice sums*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10040): as Hexagonal lattice (covolume one, other densities by scaling)

### Hilbert bimodule over von Neumann algebras

Also: Correspondence; Connes correspondence; Von Neumann algebra correspondence; Hilbert A–B-bimodule.  
For von Neumann algebras A and B, a Hilbert A–B-bimodule (correspondence) is a Hilbert space H with a unital normal *-representation of A and a unital normal *-representation of the opposite algebra B^op (a normal right action of B) whose images commute; one writes aξb. It is nonzero if H≠0 and faithful if both representations are injective.

Built on: Normal positive map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [Subfactors §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Subfactors) (same); [FactorRigidity §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FactorRigidity) (same).  
Needed by 1 paper (not checked):

- [Milan Donvil, Stefaan Vaes, *\(\mathrm{W}^{*}\)-Superrigidity for cocycle twisted group von Neumann algebras*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01320-5): as Hilbert bimodule (general, with nonzero and faithful variants)

### Hilbert module L²(G,A)

Also: Square-integrable Hilbert module; L²(G,A).  
For a locally compact group G with left Haar measure μ and a C*-algebra A, L²(G,A) is the right Hilbert A-module completing C_c(G,A) for the A-valued inner product ⟨f,g⟩=∫_G f(t)*g(t)dμ(t) with right action (fa)(t)=f(t)a; it is the exterior tensor product L²(G)⊗A. An action α of G on A induces the action ᾱ_g(f)(t)=α_g(f(g^{-1}t)).

Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [OperatorAlgebraDynamics §D2.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (narrower).  
Status of the work: planned for OperatorAlgebraDynamics, after §D2.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Square-integrable Hilbert module (general, with the induced action)

### Hilbert transform for a strip

Also: Periodic Hilbert transform on a strip; Strip Hilbert transform.  
For h>0 and period L (ν=2π/L), the periodic Hilbert transform for the strip R×(−h,0) acts on zero-mean L-periodic functions as the Fourier multiplier with symbol −i coth(kνh) on the mode e^{ikνx}, k≠0; its inverse has symbol i tanh(kνh). It maps the trace on y=0 of a harmonic function v that is periodic and vanishes on y=−h to the trace of its harmonic conjugate, and tends to the periodic Hilbert transform (symbol −i sgn k) as h→∞.

Built on: Fourier coefficient; Hölder space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for HilbertTransformAndLittlewoodPaleyTheory, after §2.2.  
Needed by 1 paper (not checked):

- [Erik Wahlén, Jörg Weber, *Large-amplitude steady gravity water waves with general vorticity and critical layers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0054): as Periodic Hilbert transform on a strip (acting on zero-mean periodic Hölder spaces C^{0,α}_{per,0})

### Hilbert–Schmidt integral operator

Also: Kernel operator; Integral operator with L² kernel.  
For σ-finite measure spaces (X,μ),(Y,ν) and K∈L²(X×Y), define T_K:L²(X)→L²(Y) by (T_Kf)(y)=∫_XK(x,y)f(x)dμ(x). Then T_K is Hilbert–Schmidt with ‖T_K‖_{S₂}=‖K‖_{L²}, and K↦T_K is a unitary of L²(X×Y) onto S₂(L²(X),L²(Y)) (theorem).

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchattenClassesAndSchurMultipliers §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchattenClassesAndSchurMultipliers) (same); [AutomorphicSpectralTheory §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Needed by 1 paper (not checked):

- [Javier Parcet, Mikael de la Salle, Eduardo Tablate, *The local geometry of idempotent Schur multipliers*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.6): as Hilbert-Schmidt integral operator (general σ-finite spaces)

### Holomorphic separability

Also: Holomorphically separable complex space.  
A complex space X is holomorphically separable if for any two distinct points x,y∈X there is a global holomorphic function f∈O(X) with f(x)≠f(y).

Built on: Reduced complex space; Sheaf of holomorphic functions.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [RealAnalyticGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealAnalyticGeometry) (narrower).  
Status of the work: planned for ComplexComparisonPartII, after §C1.5.  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Holomorphic separability (complex manifolds and reduced complex spaces)

### Holomorphic submersion

A holomorphic map π:Y→B of reduced complex spaces is a holomorphic submersion if every point of Y has a neighbourhood that is biholomorphic, over an open U⊂B, to a projection U×V→U with V open in some C^r. Between complex manifolds this is equivalent to surjectivity of the complex differential at every point.

Built on: Holomorphic map of complex spaces; Reduced complex space.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [ComplexComparisonPartII §C5.2 Families, Ehresmann and the Gauss–Manin connection](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII); [ComplexTori §2.3 The projection, its fibres and the smooth trivialisation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexTori).  
Status of the work: planned for ComplexComparisonPartII, after §C-1.1.  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Holomorphic submersion (local-product definition, base possibly a singular reduced complex space)

### Holomorphic vector field

Also: Holomorphic derivation; Holomorphic vector field on a complex space; Vertical holomorphic vector field.  
On a complex manifold a holomorphic vector field is a holomorphic section of the holomorphic tangent bundle; on a reduced complex space Y it is a global C-linear derivation O_Y→O_Y of the structure sheaf, which remains meaningful at singular points. For a holomorphic map π:Y→B a field is vertical if it annihilates all functions pulled back from O_B.

Built on: Reduced complex space; Sheaf of holomorphic functions.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ComplexCurveModuli §3.3 First-order deformations and automorphisms of a prestable curve](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexCurveModuli) (narrower).  
Status of the work: planned for ComplexComparisonPartII, after §C-1.1.  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Holomorphic vector field on a complex space (reduced complex spaces, with verticality)

### Holomorphically convex complex space

Also: Holomorphic convexity.  
A complex space X is holomorphically convex if the O(X)-convex hull of every compact subset of X is compact. (A compact K with K̂_{O(X)}=K is called O(X)-convex; see O(X)-convex set.)

Built on: Holomorphically convex hull.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [RealAnalyticGeometry §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealAnalyticGeometry) (narrower).  
Status of the work: planned for ComplexComparisonPartII, after §C1.5.  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Holomorphic convexity (reduced complex spaces; the entry also defines O(X)-convexity of compact sets via the same hull)

### Holomorphically convex hull

Also: O(X)-hull; Holomorphic hull; O(X)-convex hull.  
For a complex space X and a compact K⊂X, the O(X)-convex hull is K̂_{O(X)}={x∈X: |f(x)|≤sup_K|f| for all f∈O(X)}; it is closed and contains K, and the hull of the empty set is empty. For X=C^n it equals the polynomial hull.

Built on: Reduced complex space; Sheaf of holomorphic functions.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SteinFunctionAlgebras §0.1 The holomorphic hull](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SteinFunctionAlgebras) (narrower).  
Status of the work: planned for ComplexComparisonPartII, after §C1.5.  
Needed by 1 paper (not checked):

- [Yuta Kusakabe, *Oka properties of complements of holomorphically convex sets*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.7): as Holomorphic hull (complex manifolds and reduced complex spaces)

### Homogeneous set

Also: Carleson homogeneous set; Homogeneous in the sense of Carleson.  
A closed set K⊂R is homogeneous in the sense of Carleson if there are ε₀>0 and τ∈(0,1] such that |(E−ε,E+ε)∩K|≥τε for every E∈K and every 0<ε≤ε₀, with |·| Lebesgue measure. Variants allow ε up to diam K.

Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for AsymptoticsAndPotentialTheoryOfOrthogonalPolynomials, after §2.1.  
Needed by 1 paper (not checked):

- [Artur Avila, Yoram Last, Mira Shamis, Qi Zhou, *On the abominable properties of the almost Mathieu operator with well-approximated frequencies*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0022): as Homogeneous set (subsets of R, typically spectra)

### Homogenized coefficient matrix

Also: Homogenized matrix; Effective coefficient ā; Effective conductivity.  
For a stationary ergodic uniformly elliptic random coefficient field a on R^d, the homogenized matrix ā is the deterministic constant matrix with āe=E[∫_{[0,1)^d}a(e+∇φ_e)dx] for every e∈R^d (for R^d-stationary fields, the expectation of a(e+∇φ_e) at any point), where φ_e is the first-order corrector. Solutions of −∇·a(x/ε)∇u_ε=f then converge as ε→0 to the solution of −∇·ā∇u=f.

Built on: Stationary random field; Uniformly elliptic coefficient field; Corrector; Triadic cube.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: partial differential equations: nonlocal operators with jump kernels, elliptic homogenization, the hyperbolic Yang–Mills equation and soliton resolution for critical waves.  
Needed by 1 paper (not checked):

- [Scott Armstrong, Tuomo Kuusi, *Renormalization group and elliptic homogenization in high contrast*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01370-9): as Homogenized matrix (ā=s̄+k̄ obtained as the limit of coarse-grained matrices on triadic cubes □_n, for possibly degenerate non-symmetric fields)

### Homotopy of Cuntz pairs

Also: Anchored Cuntz pair.  
Two Cuntz pairs from A to B are homotopic if they are the evaluations at 0 and 1 of a Cuntz pair from A to B[0,1]=C([0,1])⊗B (with the pointwise action in the equivariant case). In the equivariant cocycle picture a cocycle pair has zero algebra maps, and a pair is anchored when its pair of cocycles is homotopic to (1,1).

Built on: Cuntz pair.  
Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [OperatorKTheory §6.3 The KK-category, split exactness and quasihomomorphisms](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorKTheory).  
Status of the work: planned for OperatorKTheory, after §7.1.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Homotopy of equivariant Cuntz pairs (G-equivariant pairs, including cocycle pairs and anchored pairs)

### Husimi function

Also: Husimi Q-function; Lower symbol; Covariant symbol.  
For a density operator ρ on a Hilbert space with a family of coherent states (e_z)_z, the Husimi function is u_ρ(z)=⟨e_z,ρe_z⟩∈[0,1]. For SU(N) coherent states in ⊗^M_sym C^N, e_R=(Rv₀)^{⊗M}, it is a function on SU(N) constant on fibres over CP^{N−1}, with integral 1/dim(⊗^M_sym C^N) against Haar probability measure; for Glauber coherent states it is the classical Q-function on phase space.

Built on: Density operator; SU(N) coherent state; Symmetric tensor power of a Hilbert space.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for a new roadmap: mathematical quantum theory: Pekar and Fröhlich polaron models, conformal nets, coherent states and Wehrl entropies, and Grassmann integration.  
Needed by 1 paper (not checked):

- [Fabio Nicola, Federico Riccardi, Paolo Tilli, *The Wehrl-type entropy conjecture for symmetric SU(N) coherent states: Cases of equality and stability*, Duke Mathematical Journal 175 (2026), no. 12](https://doi.org/10.1215/00127094-2025-0070): as Husimi function (SU(N) coherent states in H_M, as a function on SU(N) (or CP^{N−1}))

### Hyperbolic polynomial

Also: Gårding hyperbolic polynomial; Polynomial hyperbolic in a direction; I-hyperbolic polynomial.  
A homogeneous real polynomial p of degree m≥1 on a finite-dimensional real vector space V is hyperbolic in the direction e∈V if p(e)≠0 (normalized p(e)>0) and for every x∈V the one-variable polynomial t↦p(x+te) has only real roots. Examples are det on real symmetric matrices with e=I and the elementary symmetric functions of eigenvalues.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ComplexHessianEquations §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexHessianEquations) (same).  
Needed by 1 paper (not checked):

- [F. Reese Harvey, H. Blaine Lawson, Jr., *A definitive determinant majorization result for nonlinear operators*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0003): as Hyperbolic polynomial (V=S(n) real symmetric matrices, e=I)

### Hyperbolic Yang–Mills equation

Also: Yang–Mills wave equation.  
On a Lorentzian manifold the source-free hyperbolic Yang–Mills equation for a connection A is D_A^α F_{αβ}=0 for every β. The covariant derivative includes the background tensor connection, and contraction uses the Lorentzian inverse metric, with signature (−,+,…,+) here.

Built on: Connection form; Covariant derivative; Curvature form; Minkowski space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [LocalVariationalFieldTheory §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalVariationalFieldTheory) (wider); [LocalVariationalFieldTheory §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalVariationalFieldTheory) (wider).  
Needed by 1 paper (not checked):

- [Sung-Jin Oh, Daniel Tataru, *The threshold conjecture for the energy critical hyperbolic Yang–Mills equation*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.1): as Hyperbolic Yang–Mills equation (Minkowski R^{1+4}, energy-critical scaling)

### Hyperbolically embedded collection of subgroups

Also: {H_i} ↪_h (G,X); Hyperbolically embedded subgroup.  
A family {H_i} of subgroups of G is hyperbolically embedded in G with respect to X⊂G if G is generated by the alphabet A=X⊔⊔_iH_i, the Cayley graph Γ(G,A) is Gromov hyperbolic, and for every i the extended metric d̂_i on H_i is locally finite: every ball {h∈H_i: d̂_i(1,h)≤n} is finite. The family is hyperbolically embedded in G if this holds for some X.

Built on: Cayley graph; Gromov hyperbolic space; Relative metric on a hyperbolically embedded subgroup.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: Coarse geometry, hyperbolic groups and convergence boundaries.  
Needed by 1 paper (not checked):

- [Ionuţ Chifan, Adrian Ioana, Denis Osin, Bin Sun, *Wreath-like products of groups and their von Neumann algebras II: Outer automorphisms*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0028): as Hyperbolically embedded collection of subgroups (general)

### Hyperfinite von Neumann algebra

Also: Approximately finite-dimensional von Neumann algebra.  
A von Neumann algebra is hyperfinite if it is the strong-operator closure of a directed increasing union of finite-dimensional unital *-subalgebras. A sequence suffices in the separable setting; the separably acting hyperfinite type II₁ factor is conventionally denoted R, with its identification up to isomorphism supplied by a uniqueness theorem.

Built on: Type II₁ factor.  
Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [VonNeumannAlgebras §13.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Status of the work: defined in VonNeumannAlgebras §13.2.  
Needed by 1 paper (not checked):

- [Christopher Schafhauser, *Subalgebras of simple AF-algebras*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.1): as Hyperfinite von Neumann algebra (separably acting algebras and the factor R)

### Hyperrigid set

Also: Hyperrigidity; Hyperrigid operator system.  
A set G generating a C*-algebra B is hyperrigid if for every faithful nondegenerate *-representation B⊆B(K) and every sequence of UCP maps φ_n:B(K)→B(K), ‖φ_n(g)−g‖→0 for all g∈G implies ‖φ_n(b)−b‖→0 for all b∈B. For separable operator systems Arveson showed this is equivalent to every *-representation of B having the unique extension property on the operator system generated by G.

Built on: Unique extension property; Operator system.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CStarAlgebras, after §4.2.  
Needed by 1 paper (not checked):

- [Boris Bilich, Adam Dor-On, *Arveson’s hyperrigidity conjecture is false*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10041): as Hyperrigidity (G=A a unital operator algebra)

### Hypersurface of class C^{k,α}

Also: C^{k,α} hypersurface; C^{1,β} regular hypersurface; Embedded hypersurface of class C^{k,α}.  
For k≥1 and 0≤α≤1, a relatively closed set F in an open Ω⊂R^n is a hypersurface of class C^{k,α} (C^k when α=0) if every x₀∈F has a neighbourhood U in which, after a rigid motion, F∩U={x_n=φ(x′)}∩U for a function φ of n−1 variables of class C^{k,α}. Equivalently F is a relatively closed embedded (n−1)-dimensional submanifold of Ω of class C^{k,α}.

Built on: Hölder space.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for PDE, after §1.7.  
Needed by 1 paper (not checked):

- [Shibing Chen, Jiakun Liu, *Regularity of singular set in optimal transportation*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01353-w): as C^{k,α} hypersurface (k=1 (exponent β) and k=2 (exponent α), singular set F inside Ω)

### Hörmander non-degeneracy conditions

Also: Carleson–Sjölin conditions; (H1) and (H2) conditions; Hörmander-type phase; (H2+) positive-definite condition.  
A smooth phase φ on a neighbourhood of the support of an amplitude a in R^n×R^{n−1} satisfies (H1) if rank ∇_x∇_ξφ(x,ξ)=n−1 everywhere, and (H2) if, with G₀(x,ξ) the generalized cross product of ∂_{ξ_1}∇_xφ,…,∂_{ξ_{n−1}}∇_xφ, the ξ-Hessian of ⟨∇_xφ(x,ξ),G₀(x,ξ₀)⟩ at ξ=ξ₀ is nondegenerate for all (x,ξ₀)∈supp a; (H2+) asks it to be positive definite. They are the variable-coefficient analogues of the curvature of the paraboloid, satisfied by φ=⟨x′,ξ⟩+x_n|ξ|².

Built on: Generalized cross product.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for DispersiveHarmonicAnalysis, after §6.1.  
Needed by 1 paper (not checked):

- [Shaoming Guo, Hong Wang, Ruixiang Zhang, *A dichotomy for Hörmander-type oscillatory integral operators*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01288-8): as Hormander conditions on a phase function (phases on B^n×B^{n−1}, both (H2) and (H2+))

### Hörmander symbol

Also: Symbol of order m; S^m_{1,0} symbol; Kohn–Nirenberg symbol; Standard symbol class.  
For m∈R, the symbol class S^m(R^n×R^N) consists of smooth a(x,ξ) with |∂_x^β∂_ξ^αa(x,ξ)|≤C_{αβ}⟨ξ⟩^{m−|α|} for all multi-indices; an x-independent symbol is a smooth function on R^N whose αth derivatives are O(⟨ξ⟩^{m−|α|}). Finite-regularity versions impose these bounds only for |α|+|β|≤M.

Built on: Japanese bracket.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [PseudodifferentialOperators §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PseudodifferentialOperators) (narrower); [SemilinearWaveEquations §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SemilinearWaveEquations) (narrower).  
Status of the work: planned for PseudodifferentialOperators, after §2.1.  
Needed by 1 paper (not checked):

- [Alex Cohen, *Fractal uncertainty in higher dimensions*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.4): as Kohn–Nirenberg symbol (x-independent, order 1 on R^d, derivatives through order three only, coordinatewise maximum of partial derivatives)

### Hörmander-type oscillatory integral operator

Also: Oscillatory integral operator; T^λ; Variable-coefficient Fourier extension operator; Carleson–Sjölin operator.  
For a phase φ and a smooth compactly supported amplitude a on R^n×R^{n−1} satisfying the Hörmander conditions and λ≥1, T^λf(x)=∫_{R^{n−1}}e^{iλφ(x,ξ)}a(x,ξ)f(ξ)dξ for x∈R^n (often rescaled as e^{iλφ(x/λ,ξ)}a(x/λ,ξ)). For φ=⟨x′,ξ⟩+x_n|ξ|² it is the Fourier extension operator of the paraboloid; L^p→L^q bounds for T^λ are the variable-coefficient restriction problem.

Built on: Hörmander non-degeneracy conditions.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [DispersiveHarmonicAnalysis §6.1 Restriction, extension and the trace lemma](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DispersiveHarmonicAnalysis) (narrower).  
Status of the work: planned for DispersiveHarmonicAnalysis, after §6.1.  
Needed by 1 paper (not checked):

- [Shaoming Guo, Hong Wang, Ruixiang Zhang, *A dichotomy for Hörmander-type oscillatory integral operators*, Inventiones mathematicae 238 (2024), no. 2](https://doi.org/10.1007/s00222-024-01288-8): as Hormander-type oscillatory integral operator (T_N with parameter N≥1, a supported in B^n×B^{n−1}, unrescaled form)

### ICC group

Also: Infinite conjugacy class group; i.c.c. group.  
A group G is ICC if the conjugacy class {hgh^{-1}:h∈G} of every element g≠e is infinite; a subgroup is called ICC if it is ICC as a group. For a countable discrete group G, the group von Neumann algebra L(G) is a factor exactly when G is ICC.

Built on: Group von Neumann algebra.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [VonNeumannAlgebras §Layer 8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (same).  
Needed by 1 paper (not checked):

- [Ionuţ Chifan, Adrian Ioana, Denis Osin, Bin Sun, *Wreath-like products of groups and their von Neumann algebras II: Outer automorphisms*, Duke Mathematical Journal 175 (2026), no. 2](https://doi.org/10.1215/00127094-2025-0028): as ICC group (countable groups and subgroups)

### Ideal magnetohydrodynamics equations

Also: Ideal MHD; Incompressible ideal MHD; Planar ideal MHD equations.  
The incompressible ideal MHD equations for velocity u, magnetic field B and total pressure p are ∂_tu+(u·∇)u−(B·∇)B+∇p=0, ∂_tB+(u·∇)B−(B·∇)u=0, div u=div B=0. In two dimensions, with u=∇^⊥ψ, B=∇^⊥φ, ω=−Δψ and J=−Δφ, they become ∂_tφ={ψ,φ}, ∂_tω={ψ,ω}+{J,φ} for the canonical Poisson bracket (sign conventions vary); weak solutions satisfy these equations in distributions.

Built on: Incompressible Euler equation; Stream function; Divergence-free vector field.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: fluid mechanics and kinetic theory: axisymmetric flows and vortex dynamics, steady Euler flows and shear-flow stability, scalar mixing and convection, Arnold's geometric hydrodynamics, and Boltzmann and Landau equations.  
Needed by 1 paper (not checked):

- [Shasha Liao, Zhiwu Lin, Hao Zhu, *On the stability and instability of Kelvin–Stuart cat’s-eye flows*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01426-4): as Planar ideal MHD equations (2D potential/vorticity form on the periodic strip); Weak solution of the planar MHD equations (global distributional solutions (ω̃,φ̃) of the 2D potential form, assumed to stay in prescribed perturbation spaces)

### Implosion singularity

Also: Implosion; Isolated implosion.  
For the compressible Euler equations, an implosion is a finite-time singularity of a smooth solution in which the fluid concentrates at a point (the center of symmetry) and the density, velocity and sound speed become unbounded there as t↑T, while the solution stays smooth with bounded derivatives away from that point up to T.

Built on: Isentropic compressible Euler equations; Maximal solution.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for CompressibleEulerEquations, after §8.4.  
Needed by 1 paper (not checked):

- [Jiajie Chen, Giorgio Cialdea, Steve Shkoller, Vlad Vicol, *Vorticity blowup in 2D compressible Euler equations*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0061): as Implosion (2D isentropic Euler, single singular point at the origin, density diverging)

### Inclusion with expectation

Also: Subalgebra with expectation; Inclusion of von Neumann algebras with expectation.  
A unital inclusion N⊂M of von Neumann algebras is with expectation if there is a faithful normal conditional expectation E:M→N. The weaker notion 'with expectations' asks only for a faithful family of normal conditional expectations onto N.

Built on: Conditional expectation onto an operator subalgebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [CategoricalOperatorAlgebras §CA5. Discrete inclusions and internal-algebra realization](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CategoricalOperatorAlgebras) (narrower).  
Status of the work: planned for VonNeumannAlgebras, after §11.8.  
Needed by 1 paper (not checked):

- [Amine Marrakchi, *Kadison’s problem for type III subfactors and the bicentralizer conjecture*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01299-5): as Inclusion with expectation (general)

### Induced boundary orientation

Also: Stokes orientation; Positively oriented boundary; Oriented boundary frame; Positive unit tangent.  
For an oriented manifold M with boundary, the induced (Stokes) orientation of ∂M declares an ordered basis (v_1,…,v_{n−1}) of T∂M positive when (N_out,v_1,…,v_{n−1}) is positive in TM, N_out outward-pointing. For a planar domain with the standard orientation the outer boundary is then traversed counterclockwise and inner boundaries clockwise; the positive unit tangent τ satisfies det(N_out,τ)>0, equivalently det(τ,ν)>0 for the inward unit normal ν.

Built on: Outward unit normal.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DifferentialGeometry §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry) (same); [DifferentialGeometry §5.5b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry) (wider); [RiemannianGeometry §R4.9.6a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannianGeometry) (narrower).  
Needed by 1 paper (not checked):

- [Søren Fournais, Rupert L. Frank, Magnus Goffeng, Ayman Kachmar, Mikael Sundqvist, *Counting negative eigenvalues for the magnetic Pauli operator*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0029): as Oriented boundary frame (smooth bounded multiply connected planar domain; frame (τ,ν) with inward normal ν)

### Induced map on classifying spaces

Also: Bf; Classifying map of an action.  
A continuous homomorphism f:G→H of topological groups induces, functorially through Milnor's construction, a map Bf:BG→BH, well defined up to homotopy, which classifies the principal H-bundle EG×_G H. For an action α:G→Aut(A) on a C*-algebra this gives Bα:BG→BAut(A), considered up to unbased homotopy.

Built on: Classifying space; Automorphism group of a C*-algebra.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (three readings). Places: [StableHomotopyKTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableHomotopyKTheory) (narrower).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Classifying map of an action (f=α:G→Aut(A), up to unbased homotopy)

### Inductive limit of C*-algebras

Also: Direct limit of C*-algebras; C*-inductive limit.  
For a sequence (or directed system) of C*-algebras A_n with *-homomorphisms φ_n:A_n→A_{n+1}, the inductive limit is the completion of the algebraic direct limit, after quotienting its null space, for the C*-seminorm ‖[a]‖=lim_m‖φ_{m,n}(a)‖. It is characterized by the universal property for compatible families of *-homomorphisms.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [CStarAlgebras §C5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarAlgebras) (wider).  
Needed by 1 paper (not checked):

- [Tattwamasi Amrutam, David Gao, Srivatsav Kunnawalkam Elayavalli, Gregory Patchell, *Strict comparison in reduced group \(C^{*}\)-algebras*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01366-5): as Inductive limit of C*-algebras (sequences)

### Infinite tensor product of tracial von Neumann algebras

Also: Tracial infinite tensor product; (A₀,τ₀)^I; Bernoulli tensor algebra.  
For tracial von Neumann algebras (A_i,τ_i), i∈I, the tensor product ⊗̄_i(A_i,τ_i) is the von Neumann algebra generated in the GNS representation of the product state ⊗τ_i on the C*- (or algebraic) infinite tensor product; it is tracial with τ(⊗a_i)=Πτ_i(a_i) on finite elementary tensors, and the copies of the A_i commute and generate it. (A₀,τ₀)^I denotes the case of equal factors.

Built on: Tracial von Neumann algebra; Infinite tensor product of unital C*-algebras.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [VonNeumannAlgebras §Layer 6: Tracial standard form and semifinite factors](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VonNeumannAlgebras) (narrower).  
Status of the work: planned for VonNeumannAlgebras, after Layer 6.  
Needed by 1 paper (not checked):

- [Milan Donvil, Stefaan Vaes, *\(\mathrm{W}^{*}\)-Superrigidity for cocycle twisted group von Neumann algebras*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01320-5): as Infinite tensor product of tracial von Neumann algebras (I=Γ countable, all factors (A₀,τ₀))

### Infinite tensor product of unital C*-algebras

Also: Infinite tensor power; D^{⊗∞}; Infinite tensor power action.  
For unital C*-algebras D_n, the infinite minimal tensor product ⊗_{n≥1}D_n is the C*-inductive limit of the finite minimal tensor products D₁⊗⋯⊗D_n under the unital isometric embeddings x↦x⊗1; the infinite tensor power D^{⊗∞} takes all D_n=D. Actions γ_n induce the product action, given on finite elementary tensors by γ_{1,g}⊗⋯⊗γ_{n,g}.

Built on: Minimal C*-tensor product; Tensor product action.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [OperatorAlgebraDynamics §D9. Quantum spin systems and the thermodynamic limit](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/OperatorAlgebraDynamics) (narrower); [CStarAlgebras §5.4 Direct sums, products, inductive limits and the universal unitary algebra (C5.4)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarAlgebras) (narrower).  
Status of the work: planned for CStarAlgebras, after §5.4.  
Needed by 1 paper (not checked):

- [James Gabe, Gábor Szabó, *The dynamical Kirchberg–Phillips theorem*, Acta Mathematica 232 (2024), no. 1](https://doi.org/10.4310/acta.2024.v232.n1.a1): as Infinite tensor power action (infinite tensor power γ^{⊗∞} of one action)

### Inner diameter metric

Also: Mazurkiewicz metric; Mazurkiewicz distance; Internal diameter distance.  
For a domain Ω in a metric space (X,d), ρ_Ω(x,y) is the infimum of diam_d(E) over connected sets E⊂Ω containing x and y; for open sets in R^n one may equivalently take E to be the trace of a path in Ω joining x to y. It is a metric on Ω with d≤ρ_Ω≤λ_Ω.

Built on: Inner length metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quasiconformal geometry of metric spaces: quasisymmetric invariants, conformal dimension and uniform domains.  
Needed by 1 paper (not checked):

- [Christina Karafyllia, Dimitrios Ntalampekos, *Uniformization of Gromov hyperbolic domains by circle domains*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0076): as Inner diameter metric (planar domains, Euclidean diameters of path traces)

### Inner length metric

Also: Inner metric; Intrinsic metric; Induced length metric; Path metric.  
For a path-connected subset Ω of a metric space (X,d), typically a domain in R^n or the Riemann sphere, the inner length metric λ_Ω(x,y) is the infimum of the d-lengths of rectifiable paths in Ω joining x to y. It satisfies d≤λ_Ω, is finite on domains of R^n, and in general differs from the restriction of d.

Tau Ceti roadmaps: roadmaps use it without defining it (two readings). Places: [HopfRinow §Layer 0: the reconciled Riemannian distance](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/HopfRinow).  
Status of the work: planned for a new roadmap: length spaces, metric cones and pointed Gromov–Hausdorff limits.  
Needed by 1 paper (not checked):

- [Christina Karafyllia, Dimitrios Ntalampekos, *Uniformization of Gromov hyperbolic domains by circle domains*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0076): as Inner metric (planar domains with Euclidean length; spherical length for spherical inner uniformity)

### Inner uniform domain

Also: Inner A-uniform domain; Euclidean inner uniform domain.  
A domain Ω with nonempty boundary is inner A-uniform (A≥1) if any two points x,y∈Ω are joined by a rectifiable curve in Ω that is A-uniform relative to the inner length metric λ_Ω, i.e. ℓ(γ)≤Aλ_Ω(x,y) together with the cigar condition; it is inner uniform if some A works. Every uniform domain is inner uniform.

Built on: Uniform curve; Inner length metric.  
Tau Ceti roadmaps: no roadmap defines it (two readings).  
Status of the work: planned for a new roadmap: quasiconformal geometry of metric spaces: quasisymmetric invariants, conformal dimension and uniform domains.  
Needed by 1 paper (not checked):

- [Christina Karafyllia, Dimitrios Ntalampekos, *Uniformization of Gromov hyperbolic domains by circle domains*, Duke Mathematical Journal 175 (2026), no. 13](https://doi.org/10.1215/00127094-2025-0076): as Inner uniform domain (planar domains, Euclidean lengths and Euclidean boundary distance)
